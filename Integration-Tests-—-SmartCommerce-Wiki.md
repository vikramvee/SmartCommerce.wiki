# Integration Tests — SmartCommerce Wiki

## What We Built

An automated end-to-end integration test suite that verifies the full order placement pipeline — from HTTP request through DynamoDB, Outbox, SNS, and SQS — without mocking any infrastructure.

---

## What Are Integration Tests?

Integration tests verify that multiple components work correctly **together**. Unlike unit tests which test a single class in isolation, integration tests exercise real code paths against real infrastructure.

| Type | Scope | Infrastructure | Speed |
|---|---|---|---|
| Unit Test | Single class | Mocked | Milliseconds |
| Integration Test | Multiple components | Real (local) | Seconds |
| E2E Test | Full system | Real (production-like) | Minutes |

SmartCommerce integration tests sit in the middle — they use real DynamoDB Local and LocalStack, but run the HTTP server in-process via `WebApplicationFactory`.

---

## Architecture

```
xUnit Test Runner
    │
    ▼
TestFixture (IAsyncLifetime)
    ├── WebApplicationFactory<Program>  → OrderService running in-process
    ├── AmazonDynamoDBClient            → DynamoDB Local (localhost:8000)
    └── AmazonSQSClient                 → LocalStack (localhost:4566)
            │
            ▼
PlaceOrderIntegrationTests
    ├── POST /api/orders via HttpClient
    ├── Poll DynamoDB → verify order saved
    ├── Poll SQS orders queue → verify SNS published
    ├── Poll SQS notifications queue → verify fanout
    └── Poll SQS inventory queue → verify fanout
```

---

## Key Design Decisions

### 1. `WebApplicationFactory<Program>` — In-Process HTTP Server

Instead of starting a real HTTP server on a port, `WebApplicationFactory<Program>` starts the entire OrderService **inside the test process**:

```csharp
_factory   = new WebApplicationFactory<Program>();
HttpClient = _factory.CreateClient();
```

Benefits:
- No port conflicts
- No network overhead
- Full DI container available for overrides
- Automatically disposed after tests

Requirement — `Program` must be visible to the test project. This requires adding at the bottom of `OrderService/Program.cs`:

```csharp
public partial class Program { }
```

**Why `partial`?** `Program.cs` uses top-level statements which the compiler wraps in an implicit `Program` class. The `partial` keyword extends that implicit class to make it accessible from other assemblies.

---

### 2. `IAsyncLifetime` — Async Setup and Teardown

xUnit's `IAsyncLifetime` allows async initialization and cleanup:

```csharp
public sealed class TestFixture : IAsyncLifetime
{
    public async Task InitializeAsync()
    {
        // runs before first test
        _factory   = new WebApplicationFactory<Program>();
        HttpClient = _factory.CreateClient();
        DynamoDb   = new AmazonDynamoDBClient(...);
        Sqs        = new AmazonSQSClient(...);
    }

    public async Task DisposeAsync()
    {
        // runs after last test
        HttpClient.Dispose();
        DynamoDb.Dispose();
        Sqs.Dispose();
        await _factory.DisposeAsync();
    }
}
```

`IClassFixture<TestFixture>` ensures one `TestFixture` instance is shared across all tests in the class — the factory starts once, all tests share it, then it's disposed.

---

### 3. `BasicAWSCredentials` + `UseHttp` — Local AWS Clients

AWS SDK v4 requires explicit configuration to hit local endpoints:

```csharp
private static readonly BasicAWSCredentials FakeCredentials = new("local", "local");

DynamoDb = new AmazonDynamoDBClient(
    FakeCredentials,
    new AmazonDynamoDBConfig
    {
        ServiceURL           = "http://localhost:8000",
        UseHttp              = true,
        AuthenticationRegion = "us-east-1"
    });
```

**Why `BasicAWSCredentials`?**
Without explicit credentials, the SDK runs its **credential provider chain** — checking environment variables, `~/.aws/credentials`, EC2 instance metadata, etc. In Codespaces, this chain may find real AWS credentials and try to authenticate against real AWS, causing `InvalidSecurityToken` errors even though you're pointing at localhost.

**Why `UseHttp = true`?**
Local endpoints use HTTP not HTTPS. Without this, the SDK may attempt TLS handshakes that fail against local services.

**Why `AuthenticationRegion`?**
AWS SDK v4 requires a region for request signing even for local endpoints.

---

### 4. `WaitUntilAsync` — Polling with Timeout

Async operations (Outbox processing, SNS delivery) don't happen instantly. Tests must poll until the expected state is reached or timeout:

```csharp
public static async Task<bool> WaitUntilAsync(
    Func<Task<bool>> condition,
    TimeSpan? timeout  = null,
    TimeSpan? interval = null)
{
    var deadline = DateTime.UtcNow.Add(timeout ?? TimeSpan.FromSeconds(30));
    var delay    = interval ?? TimeSpan.FromSeconds(2);

    while (DateTime.UtcNow < deadline)
    {
        if (await condition()) return true;
        await Task.Delay(delay);
    }

    return false;
}
```

Usage:
```csharp
var orderSaved = await TestHelpers.WaitUntilAsync(
    () => TestHelpers.OrderExistsAsync(_fixture.DynamoDb, orderId),
    timeout: TimeSpan.FromSeconds(10));
```

This polls every 2 seconds for up to 10 seconds. If the condition is never true, it returns `false` and the assertion fails with a meaningful message.

---

### 5. Response Deserialization — `OrderResponse`

The `POST /api/orders` endpoint returns a JSON object, not a plain string:

```json
{
  "orderId": "92088a33-...",
  "tenantId": "tenant-alpha",
  "total": 99.98,
  "status": "Pending"
}
```

**Wrong approach:**
```csharp
var orderId = (await response.Content.ReadAsStringAsync()).Trim('"');
// orderId = '{"orderId":"92088a33..."}' ← entire JSON object!
```

**Correct approach:**
```csharp
var body = await response.Content.ReadAsStringAsync();
var result = JsonSerializer.Deserialize<OrderResponse>(body, _jsonOptions);
var orderId = result!.OrderId;
```

This was a critical bug that caused all DynamoDB queries to fail — the `SK` was being built as `ORDER#{"orderId":"92088a33..."}` instead of `ORDER#92088a33-...`.

---

### 6. Outbox Test Strategy — Why We Don't Query `OUTBOX#PUBLISHED`

Initial approach: query `OUTBOX#PUBLISHED` for the orderId after placing an order.

**Why it failed:** The OutboxProcessor runs every 10 seconds. By the time the test queries DynamoDB, the message has already been processed, moved to `OUTBOX#PUBLISHED`, and... the OutboxProcessor deletes it completely. There's no persistent `PUBLISHED` record to query.

**Correct strategy:** Verify the **downstream effect** of outbox processing instead:

```csharp
// Instead of checking OUTBOX#PUBLISHED (gone too fast)
// Check that the message arrived in the orders SQS queue (proves SNS publish happened)
var delivered = await TestHelpers.WaitUntilAsync(
    () => TestHelpers.QueueReceivedOrderAsync(
        _fixture.Sqs,
        "http://localhost:4566/000000000000/smartcommerce-orders-queue",
        orderId),
    timeout: TimeSpan.FromSeconds(30));
```

If the message is in the SQS queue, the Outbox must have published to SNS — you're verifying the observable outcome rather than an internal implementation detail.

---

### 7. SQS Queue Tests — Stop Other Services While Testing

`PlaceOrder_ShouldDeliverToNotificationsQueue` and `PlaceOrder_ShouldDeliverToInventoryQueue` check for messages in those queues. If `NotificationService` or `InventoryService` are running in separate terminals, they will **consume and delete** the messages before the test can read them.

**Rule:** Stop all other services before running integration tests:
```bash
# Stop NotificationService and InventoryService terminals
# Then run tests
dotnet test --logger "console;verbosity=normal"
```

In CI/CD, this is handled automatically since services run as separate jobs.

---

## Files Created

```
SmartCommerce.IntegrationTests/
├── SmartCommerce.IntegrationTests.csproj
├── Infrastructure/
│   ├── IntegrationTestSettings.cs
│   ├── TestFixture.cs
│   └── TestHelpers.cs
└── Tests/
    └── PlaceOrderIntegrationTests.cs
```

---

## Code Walkthrough

### `IntegrationTestSettings.cs`

```csharp
public static class IntegrationTestSettings
{
    public const string DynamoDbEndpoint      = "http://localhost:8000";
    public const string LocalStackEndpoint    = "http://localhost:4566";
    public const string OrdersTableName       = "SmartCommerce_Orders";
    public const string OutboxTableName       = "SmartCommerce_Outbox";
    public const string NotificationsQueueUrl = "http://localhost:4566/000000000000/smartcommerce-notifications-queue";
    public const string InventoryQueueUrl     = "http://localhost:4566/000000000000/smartcommerce-inventory-queue";
    public const string TenantId              = "tenant-alpha";
    public const string CustomerId            = "customer-001";
}
```

Central place for all test configuration — avoids magic strings scattered across test files.

---

### `TestHelpers.cs` — Key Methods

**`PlaceOrderAndGetIdAsync`** — Places an order and extracts the OrderId:
```csharp
public static async Task<string> PlaceOrderAndGetIdAsync(HttpClient client)
{
    var request = new { tenantId, customerId, items = [...] };
    var response = await client.PostAsJsonAsync("/api/orders", request);
    var body = await response.Content.ReadAsStringAsync();
    var result = JsonSerializer.Deserialize<OrderResponse>(body, _jsonOptions);
    return result!.OrderId;
}
```

**`OrderExistsAsync`** — Queries DynamoDB by exact PK/SK:
```csharp
public static async Task<bool> OrderExistsAsync(IAmazonDynamoDB dynamo, string orderId)
{
    var response = await dynamo.QueryAsync(new QueryRequest
    {
        TableName              = IntegrationTestSettings.OrdersTableName,
        KeyConditionExpression = "PK = :pk AND SK = :sk",
        ExpressionAttributeValues = new Dictionary<string, AttributeValue>
        {
            [":pk"] = new() { S = $"TENANT#{IntegrationTestSettings.TenantId}" },
            [":sk"] = new() { S = $"ORDER#{orderId}" }
        }
    });
    return response.Items.Count > 0;
}
```

**`QueueReceivedOrderAsync`** — Checks if SQS queue has a message containing the orderId:
```csharp
public static async Task<bool> QueueReceivedOrderAsync(
    IAmazonSQS sqs, string queueUrl, string orderId)
{
    var response = await sqs.ReceiveMessageAsync(new ReceiveMessageRequest
    {
        QueueUrl            = queueUrl,
        MaxNumberOfMessages = 10,
        WaitTimeSeconds     = 5,
        MessageAttributeNames = ["All"]
    });

    if (response?.Messages is null || response.Messages.Count == 0)
        return false;

    return response.Messages.Any(m => m.Body.Contains(orderId));
}
```

Note: `WaitTimeSeconds = 5` uses SQS long polling — holds the connection open for up to 5 seconds waiting for messages, reducing empty responses.

---

### `PlaceOrderIntegrationTests.cs` — Test Cases

```csharp
// Test 1 — Order saved to DynamoDB
[Fact]
public async Task PlaceOrder_ShouldSaveOrderToDynamoDB()
{
    var orderId = await TestHelpers.PlaceOrderAndGetIdAsync(_fixture.HttpClient);
    Assert.False(string.IsNullOrEmpty(orderId));

    var orderSaved = await TestHelpers.WaitUntilAsync(
        () => TestHelpers.OrderExistsAsync(_fixture.DynamoDb, orderId),
        timeout: TimeSpan.FromSeconds(10));

    Assert.True(orderSaved, $"Order {orderId} was not found in DynamoDB.");
}

// Test 2 — Outbox published to SNS (verified via orders queue)
[Fact]
public async Task PlaceOrder_ShouldPublishOutboxMessage()
{
    var orderId = await TestHelpers.PlaceOrderAndGetIdAsync(_fixture.HttpClient);

    var delivered = await TestHelpers.WaitUntilAsync(
        () => TestHelpers.QueueReceivedOrderAsync(
            _fixture.Sqs,
            "http://localhost:4566/000000000000/smartcommerce-orders-queue",
            orderId),
        timeout: TimeSpan.FromSeconds(30));

    Assert.True(delivered, $"Outbox message for order {orderId} was not published.");
}

// Test 3 — SNS fanout to notifications queue
[Fact]
public async Task PlaceOrder_ShouldDeliverToNotificationsQueue() { ... }

// Test 4 — SNS fanout to inventory queue
[Fact]
public async Task PlaceOrder_ShouldDeliverToInventoryQueue() { ... }

// Test 5 — Correlation ID returned in response header
[Fact]
public async Task PlaceOrder_ShouldReturnCorrelationIdHeader()
{
    var response = await _fixture.HttpClient
        .PostAsJsonAsync("/api/orders", BuildPlaceOrderRequest());

    Assert.True(
        response.Headers.Contains("X-Correlation-Id"),
        "Response is missing X-Correlation-Id header.");
}
```

---

## Bugs Discovered and Fixed During Testing

### Bug 1 — `Items: []` in OrderPlacedEvent
**Symptom:** InventoryService received orders with empty items list.
**Root Cause:** `Order.Create()` raised `OrderPlacedEvent` without mapping items.
**Fix:** Added `Items` and `CustomerId` mapping in `Order.Create()`.
**Lesson:** Always inspect the raw wire format (SQS message body) before assuming the consumer is wrong.

### Bug 2 — Wrong orderId extraction
**Symptom:** All DynamoDB queries returning 0 results despite orders existing.
**Root Cause:** `ReadAsStringAsync().Trim('"')` returned entire JSON object instead of just the GUID. The SK was built as `ORDER#{"orderId":"abc..."}`.
**Fix:** Deserialize response into `OrderResponse` record and extract `OrderId` property.
**Lesson:** Always deserialize API responses into typed objects — never assume the response shape.

### Bug 3 — `InvalidSecurityToken` from AWS SDK
**Symptom:** All AWS SDK calls failing with security token error.
**Root Cause:** AWS SDK credential provider chain finding real AWS credentials in environment, overriding local config.
**Fix:** Pass `BasicAWSCredentials("local", "local")` explicitly + set `UseHttp = true` + `AuthenticationRegion`.
**Lesson:** Always pass explicit credentials for local AWS testing — never rely on implicit credential resolution.

### Bug 4 — Outbox records not found
**Symptom:** `PlaceOrder_ShouldPublishOutboxMessage` timing out despite outbox processing visible in logs.
**Root Cause:** Outbox records are deleted after processing — by the time the test queries, the record is gone.
**Fix:** Verify downstream effect (SQS queue receipt) instead of internal state (outbox record).
**Lesson:** Test observable outcomes, not internal implementation details.

---

## Running Tests

```bash
# Run all tests
cd /workspaces/SmartCommerce/SmartCommerce
dotnet test SmartCommerce.IntegrationTests --logger "console;verbosity=normal"

# Run specific test
dotnet test --filter "PlaceOrder_ShouldSaveOrderToDynamoDB"

# Run with detailed output
dotnet test --logger "console;verbosity=detailed"
```

**Prerequisites:**
```bash
# Ensure Docker stack is running
docker-compose up -d

# Ensure tables and queues exist
./scripts/create-tables.sh
./scripts/create-sns-sqs.sh

# Stop NotificationService and InventoryService (they consume test messages)
```

---

## Test Results

```
✅ PlaceOrder_ShouldSaveOrderToDynamoDB          (2s)
✅ PlaceOrder_ShouldPublishOutboxMessage          (12s)
✅ PlaceOrder_ShouldDeliverToNotificationsQueue   (14s)
✅ PlaceOrder_ShouldDeliverToInventoryQueue       (14s)
✅ PlaceOrder_ShouldReturnCorrelationIdHeader     (1s)

Total: 8 tests, 8 passed — 37s
```

---

## Key Concepts

| Concept | Explanation |
|---|---|
| `WebApplicationFactory<Program>` | Starts the full ASP.NET Core app in-process — no real HTTP server needed |
| `IAsyncLifetime` | xUnit interface for async setup/teardown — `InitializeAsync` before tests, `DisposeAsync` after |
| `IClassFixture<T>` | Shares one fixture instance across all tests in a class — avoids restarting the app per test |
| `BasicAWSCredentials` | Explicit fake credentials — prevents SDK from finding real AWS credentials |
| `UseHttp = true` | Disables HTTPS for local endpoint connections |
| `WaitUntilAsync` | Polling helper — retries a condition until true or timeout |
| Long polling | `WaitTimeSeconds > 0` on SQS — holds connection open waiting for messages |
| Observable outcomes | Test what the system produces (SQS message), not how it produces it (outbox record) |

---

## What's Next

- **Refactor:** Remove `Debug_OrderQuery` and `Debug_DynamoDbConnection` tests — they were diagnostic only
- **CI/CD:** Add `dotnet test` step to GitHub Actions pipeline
- **Week 8:** Add integration tests for inventory reservation flow
- **Future:** Add tests for `OrderCancelledEvent` and idempotency verification

---

*SmartCommerce — Week 3, Day 7*
