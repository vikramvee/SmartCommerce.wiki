# Idempotency Guard — SmartCommerce Wiki

## What is Idempotency?

An operation is **idempotent** if performing it multiple times produces the same result as performing it once.

In distributed systems, idempotency is essential because message brokers like SQS guarantee **at-least-once delivery** — the same message can and will arrive more than once under certain conditions.

---

## Why SQS Delivers Duplicates

| Scenario | What Happens |
|---|---|
| Consumer crashes after processing, before deleting | SQS visibility timeout expires → message reappears |
| Visibility timeout too short | Message reappears while still being processed |
| SQS internal retry | Rare but guaranteed to happen at scale |
| Consumer deleted message, SQS didn't acknowledge | Message redelivered |

Without a guard:
```
OrderPlacedEvent received → reserve inventory ✅
OrderPlacedEvent received → reserve inventory again ❌ duplicate charge/reservation
```

---

## The Strategy

Before processing any SQS message, check a DynamoDB **idempotency table**:

```
SQS Message arrives
    │
    ▼
Check DynamoDB: has MessageId been processed?
    ├── YES → delete from SQS, log as duplicate, return
    └── NO  → write MessageId to DynamoDB (with TTL)
                    │
                    ▼
             process normally
```

The key insight: **use the SNS MessageId as the dedup key** — it is stable across redeliveries of the same logical message.

---

## Architecture

```
SqsEventConsumer.ProcessMessageAsync()
    │
    ▼
IdempotencyGuard.IsDuplicateAsync(messageId, eventType)
    │
    ▼
DynamoDB PutItem (conditional write)
    ├── attribute_not_exists(PK) passes → new message → process
    └── ConditionalCheckFailedException → duplicate → skip + delete
```

---

## Files Added / Modified

```
OrderService/
├── Infrastructure/
│   └── Idempotency/
│       ├── IdempotencySettings.cs   ← new
│       └── IdempotencyGuard.cs      ← new
├── Infrastructure/
│   └── Sqs/
│       └── SqsEventConsumer.cs      ← modified
├── appsettings.json                 ← modified
└── Program.cs                       ← modified

scripts/
└── create-tables.sh                 ← modified
```

---

## Changes Made

### 1. `create-tables.sh` — New Idempotency Table

```bash
aws dynamodb create-table \
  --endpoint-url $ENDPOINT \
  --region $REGION \
  --table-name SmartCommerce_Idempotency \
  --attribute-definitions \
    AttributeName=PK,AttributeType=S \
  --key-schema \
    AttributeName=PK,KeyType=HASH \
  --provisioned-throughput ReadCapacityUnits=5,WriteCapacityUnits=5
```

**Why no sort key or GSI?**
Idempotency lookups are always single-key — "has this MessageId been seen?" A simple hash key table is the most efficient and cheapest design for this access pattern.

---

### 2. `IdempotencySettings.cs`

```csharp
public sealed class IdempotencySettings
{
    public const string SectionName = "Idempotency";
    public string TableName { get; init; } = "SmartCommerce_Idempotency";
    public int TtlDays { get; init; } = 7;
}
```

`TtlDays = 7` — records auto-expire after 7 days. Covers any realistic SQS retry window (max visibility timeout is 12 hours).

---

### 3. `IdempotencyGuard.cs` — The Core Logic

```csharp
public async Task<bool> IsDuplicateAsync(string messageId, string eventType, CancellationToken ct)
{
    var pk  = $"MSG#{messageId}";
    var ttl = DateTimeOffset.UtcNow.AddDays(_settings.TtlDays).ToUnixTimeSeconds();

    try
    {
        await _dynamo.PutItemAsync(new PutItemRequest
        {
            TableName           = _settings.TableName,
            ConditionExpression = "attribute_not_exists(PK)",
            Item = new Dictionary<string, AttributeValue>
            {
                ["PK"]          = new() { S = pk },
                ["MessageId"]   = new() { S = messageId },
                ["EventType"]   = new() { S = eventType },
                ["ProcessedAt"] = new() { S = DateTime.UtcNow.ToString("O") },
                ["TTL"]         = new() { N = ttl.ToString() }
            }
        }, ct);

        return false; // new message
    }
    catch (ConditionalCheckFailedException)
    {
        _logger.LogWarning(
            "Duplicate message detected and skipped. MessageId: {MessageId}, EventType: {EventType}",
            messageId, eventType);
        return true; // duplicate
    }
}
```

---

## The Critical Design Decision — Why Not Get-Then-Put?

A naive approach would be:

```csharp
// ❌ WRONG — race condition
var existing = await _dynamo.GetItemAsync(...);
if (existing.Item.Count > 0) return true; // duplicate

await _dynamo.PutItemAsync(...); // write as processed
return false;
```

**The problem:** Two consumers can both execute the `GetItem` simultaneously, both read "not exists", and both proceed to process the message. You've lost idempotency.

```
Consumer A: GetItem → not found ✅
Consumer B: GetItem → not found ✅
Consumer A: PutItem → writes ✅
Consumer B: PutItem → writes ✅ (overwrites!)
Consumer A: processes ✅
Consumer B: processes ✅ ← DUPLICATE
```

**The correct approach — conditional write:**

```csharp
// ✅ CORRECT — atomic
ConditionExpression = "attribute_not_exists(PK)"
```

DynamoDB evaluates the condition and performs the write **atomically**. Only one writer wins. The loser gets `ConditionalCheckFailedException`.

```
Consumer A: PutItem (conditional) → succeeds ✅
Consumer B: PutItem (conditional) → ConditionalCheckFailedException ❌ → duplicate detected
```

This is the correct pattern for **distributed idempotency** — no race condition possible.

---

## TTL — Why It Matters

```csharp
["TTL"] = new() { N = ttl.ToString() }  // Unix epoch seconds
```

Without TTL, the idempotency table grows **forever** — every processed message stays in DynamoDB indefinitely. At scale this becomes expensive and slow.

DynamoDB TTL:
- Automatically deletes records after the epoch time stored in the `TTL` attribute
- Deletion happens within 48 hours of expiry (eventually consistent)
- **Zero throughput cost** — TTL deletes don't consume read/write capacity units
- Must be stored as `N` (Number) type in **Unix epoch seconds** — this is a hard DynamoDB requirement

```csharp
// Correct — Unix epoch seconds
var ttl = DateTimeOffset.UtcNow.AddDays(7).ToUnixTimeSeconds();

// Wrong — this is not Unix epoch seconds
var ttl = DateTime.UtcNow.AddDays(7).Ticks;
```

---

### 4. `SqsEventConsumer.cs` — Wire in the Guard

```csharp
using (Serilog.Context.LogContext.PushProperty("CorrelationId", correlationId))
{
    var guard = scope.ServiceProvider.GetRequiredService<IdempotencyGuard>();
    if (await guard.IsDuplicateAsync(envelope.MessageId, eventType, ct))
    {
        // Duplicate — delete from SQS to stop redelivery, then stop
        await sqs.DeleteMessageAsync(_settings.OrdersQueueUrl, message.ReceiptHandle, ct);
        return;
    }

    // new message — process normally
    await DispatchEventAsync(scope, eventType, envelope.Message, ct);
    await sqs.DeleteMessageAsync(_settings.OrdersQueueUrl, message.ReceiptHandle, ct);
}
```

**Why delete the duplicate from SQS?**
If you don't delete it, the message returns to the queue after the visibility timeout and the consumer processes it again — an infinite loop of duplicates. Always delete, whether it's new or duplicate.

**Why resolve `IdempotencyGuard` from scope?**
`SqsEventConsumer` is a singleton `BackgroundService`. `IdempotencyGuard` is scoped (holds a scoped `IAmazonDynamoDB`). Resolving from `IServiceScope` is the correct pattern for singletons consuming scoped services.

---

### 5. `Program.cs` — Register

```csharp
builder.Services.Configure<IdempotencySettings>(
    builder.Configuration.GetSection(IdempotencySettings.SectionName));

builder.Services.AddScoped<IdempotencyGuard>();
```

---

### 6. `appsettings.json` — Configuration

```json
"Idempotency": {
  "TableName": "SmartCommerce_Idempotency",
  "TtlDays": 7
}
```

---

## Expected Log Output

**First delivery (new message):**
```
[16d1617c] Processing SQS message. EventType: order.placed, SNS MessageId: fdd6c522
[16d1617c] OrderPlaced received. OrderId: 64e383be...
[16d1617c] SQS message processed and deleted. EventType: order.placed
```

**Second delivery (duplicate):**
```
[16d1617c] Duplicate message detected and skipped. MessageId: fdd6c522, EventType: order.placed
```

---

## Key Concepts

| Concept | Explanation |
|---|---|
| At-least-once delivery | SQS guarantees every message is delivered at least once, but possibly more |
| Idempotency key | The SNS `MessageId` — stable across redeliveries of the same message |
| Conditional write | DynamoDB `attribute_not_exists(PK)` — atomic check-and-write, no race condition |
| `ConditionalCheckFailedException` | Thrown when the condition fails — means the record already exists (duplicate) |
| DynamoDB TTL | Auto-expires records after a given Unix epoch timestamp — zero throughput cost |
| Scoped from singleton | `BackgroundService` (singleton) must resolve scoped services via `IServiceScope` |

---

## DynamoDB Table Design

```
Table: SmartCommerce_Idempotency
    PK (Hash): MSG#<messageId>

Attributes:
    MessageId   — the SNS MessageId
    EventType   — e.g. "order.placed"
    ProcessedAt — ISO 8601 timestamp
    TTL         — Unix epoch seconds (auto-expiry)
```

No sort key, no GSI — intentionally minimal. The only access pattern is "does this key exist?" — a hash-only table serves this optimally.

---

*SmartCommerce — Week 3, Day 3*
