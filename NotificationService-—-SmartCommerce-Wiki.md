# NotificationService — SmartCommerce Wiki

## What We Built

Wired `NotificationService` as an independent microservice that:
- Listens to its **own dedicated SQS queue**
- Subscribes to the same **SNS orders topic** as OrderService
- Receives `order.placed` events via SNS fanout
- Logs a simulated order confirmation email (real SES email in a later week)

---

## Architecture — SNS Fanout

Before Day 5, one SNS topic fed one SQS queue:

```
SNS: smartcommerce-orders
    └── smartcommerce-orders-queue → OrderService SqsEventConsumer
```

After Day 5, the same SNS topic fans out to multiple independent queues:

```
SNS: smartcommerce-orders
    ├── smartcommerce-orders-queue        → OrderService SqsEventConsumer
    └── smartcommerce-notifications-queue → NotificationService ✅
```

This is the **pub/sub fanout pattern** — the publisher (OrderService) doesn't know or care how many subscribers exist. Adding a new subscriber requires zero changes to OrderService.

---

## Why Each Service Gets Its Own Queue

| Approach | Problem |
|---|---|
| Shared queue | First consumer to receive the message deletes it — other services never see it |
| One queue per service | Each service processes every message independently at its own pace |

A shared queue would mean either OrderService **or** NotificationService processes the event — never both. Individual queues guarantee both services always receive every event.

---

## Files Added / Modified

```
SmartCommerce.Contracts/
└── Events/
    └── OrderPlacedEvent.cs              ← new (shared contract)

NotificationService/
├── Program.cs                           ← replaced (was default template)
├── appsettings.json                     ← replaced
├── Infrastructure/
│   ├── SqsSettings.cs                   ← new
│   └── SnsEnvelope.cs                   ← new
├── Handlers/
│   └── OrderNotificationHandler.cs      ← new
└── Workers/
    └── NotificationConsumerWorker.cs    ← new

scripts/
└── create-sns-sqs.sh                    ← modified (added notifications queue)
```

---

## Changes Made

### 1. `SmartCommerce.Contracts` — Shared Event Contracts

`OrderPlacedEvent` is defined in a shared `SmartCommerce.Contracts` class library referenced by both `OrderService` and `NotificationService`. This avoids duplicating the event definition in each service.

```csharp
namespace SmartCommerce.Contracts.Events;

public sealed record OrderPlacedEvent
{
    public Guid EventId { get; init; }
    public string EventType => "order.placed";
    public DateTime OccurredAt { get; init; }
    public string CorrelationId { get; init; } = string.Empty;
    public string OrderId { get; init; } = string.Empty;
    public string TenantId { get; init; } = string.Empty;
    public string CustomerId { get; init; } = string.Empty;
    public decimal TotalAmount { get; init; }
    public DateTime PlacedAt { get; init; }
    public List<OrderLineItem> Items { get; init; } = [];
}
```

**Why a shared contracts library?**
If `OrderPlacedEvent` is defined separately in each service, they can drift out of sync — one service adds a field the other doesn't know about and deserialization silently fails. A shared library enforces a single source of truth at compile time.

---

### 2. `create-sns-sqs.sh` — Notifications Queue

Added a dedicated SQS queue and SNS subscription for NotificationService:

```bash
# Create notifications queue
aws sqs create-queue \
  --queue-name smartcommerce-notifications-queue

# Get its ARN
NOTIFICATIONS_QUEUE_ARN=$(aws sqs get-queue-attributes \
  --queue-url $NOTIFICATIONS_QUEUE_URL \
  --attribute-names QueueArn \
  --query Attributes.QueueArn \
  --output text)

# Subscribe to the same SNS topic
aws sns subscribe \
  --topic-arn $TOPIC_ARN \
  --protocol sqs \
  --notification-endpoint $NOTIFICATIONS_QUEUE_ARN
```

SNS delivers a copy of every published message to **all** subscribed queues automatically.

---

### 3. `SqsSettings.cs` — Configuration

```csharp
public sealed class SqsSettings
{
    public const string SectionName = "Sqs";
    public string NotificationsQueueUrl { get; init; } = default!;
    public string ServiceURL { get; init; } = default!;
}
```

---

### 4. `SnsEnvelope.cs` — SNS Message Wrapper

When SNS delivers a message to SQS, it wraps the original payload in an envelope:

```json
{
  "Type": "Notification",
  "MessageId": "abc-123",
  "Message": "{...original payload...}",
  "MessageAttributes": {
    "EventType": { "Type": "String", "Value": "order.placed" },
    "CorrelationId": { "Type": "String", "Value": "8fd6309a..." }
  }
}
```

The `SnsEnvelope` record deserializes this wrapper so we can extract `EventType`, `CorrelationId`, and the inner `Message` payload:

```csharp
public sealed class SnsEnvelope
{
    public string Type { get; init; } = default!;
    public string MessageId { get; init; } = default!;
    public string Message { get; init; } = default!;
    public Dictionary<string, SnsMessageAttribute>? MessageAttributes { get; init; }
}

public sealed class SnsMessageAttribute
{
    public string Type { get; init; } = default!;
    public string Value { get; init; } = default!;
}
```

---

### 5. `OrderNotificationHandler.cs` — Business Logic

```csharp
public Task HandleOrderPlacedAsync(OrderPlacedEvent orderPlaced, CancellationToken ct)
{
    // Week 7: replace with real email via SES
    _logger.LogInformation(
        "[Notification] Order confirmation email sent. " +
        "OrderId: {OrderId}, CustomerId: {CustomerId}, " +
        "TenantId: {TenantId}, Total: {Total}",
        orderPlaced.OrderId,
        orderPlaced.CustomerId,
        orderPlaced.TenantId,
        orderPlaced.TotalAmount);

    return Task.CompletedTask;
}
```

Intentionally simple for now. Week 7 replaces the log with a real Amazon SES call.

---

### 6. `NotificationConsumerWorker.cs` — SQS Consumer

A `BackgroundService` that long-polls the notifications queue:

```csharp
protected override async Task ExecuteAsync(CancellationToken stoppingToken)
{
    while (!stoppingToken.IsCancellationRequested)
    {
        await PollAndProcessAsync(stoppingToken);
    }
}
```

**Message processing flow:**

```csharp
private async Task ProcessMessageAsync(Message message, CancellationToken ct)
{
    // 1. Deserialize SNS envelope
    var envelope = JsonSerializer.Deserialize<SnsEnvelope>(message.Body);

    // 2. Extract EventType and CorrelationId from MessageAttributes
    var eventType     = envelope.MessageAttributes["EventType"].Value;
    var correlationId = envelope.MessageAttributes["CorrelationId"].Value;

    // 3. Push CorrelationId into Serilog LogContext
    using (Serilog.Context.LogContext.PushProperty("CorrelationId", correlationId))
    {
        // 4. Route to handler based on event type
        if (eventType == "order.placed")
        {
            var orderPlaced = JsonSerializer.Deserialize<OrderPlacedEvent>(envelope.Message);
            await _handler.HandleOrderPlacedAsync(orderPlaced, ct);
        }

        // 5. Delete from queue only after successful processing
        await _sqs.DeleteMessageAsync(_settings.NotificationsQueueUrl, message.ReceiptHandle, ct);
    }
}
```

**Key decisions:**
- Delete only after successful processing — if handler throws, message returns to queue after visibility timeout
- `CorrelationId` pushed to `LogContext` before any logging — all log lines carry the same ID as OrderService
- Long poll (`WaitTimeSeconds = 20`) — reduces empty responses and SQS API costs

---

### 7. `Program.cs` — Bootstrap

```csharp
// SQS client pointing to LocalStack
builder.Services.AddSingleton<IAmazonSQS>(_ =>
{
    var config = new AmazonSQSConfig { RegionEndpoint = Amazon.RegionEndpoint.USEast1 };
    if (!string.IsNullOrEmpty(settings?.ServiceURL))
        config.ServiceURL = settings.ServiceURL;
    return new AmazonSQSClient("local", "local", config);
});

// Handler and worker
builder.Services.AddSingleton<OrderNotificationHandler>();
builder.Services.AddHostedService<NotificationConsumerWorker>();
```

**Why `AddSingleton` for `OrderNotificationHandler`?**
The handler has no scoped dependencies — it only logs. Singleton lifetime is appropriate and avoids unnecessary allocations per message.

---

### 8. `appsettings.json`

```json
{
  "Serilog": {
    "WriteTo": [{
      "Name": "Console",
      "Args": {
        "outputTemplate": "[{Timestamp:HH:mm:ss} {Level:u3}] [{CorrelationId}] {Message:lj}{NewLine}{Exception}"
      }
    }]
  },
  "Sqs": {
    "ServiceURL": "http://localhost:4566",
    "NotificationsQueueUrl": "http://localhost:4566/000000000000/smartcommerce-notifications-queue"
  }
}
```

---

## End-to-End Log Trace

**OrderService:**
```
[8fd6309a] Placing order for tenant tenant-alpha, customer customer-001
[8fd6309a] Order 7421dd3b placed successfully
[8fd6309a] Outbox message published successfully
```

**NotificationService:**
```
[8fd6309a] NotificationService processing event: order.placed
[8fd6309a] [Notification] Order confirmation email sent. OrderId: 7421dd3b, CustomerId: customer-001
```

Same `CorrelationId` (`8fd6309a`) flowing across two independent services — full distributed trace.

---

## Key Concepts

| Concept | Explanation |
|---|---|
| SNS Fanout | One SNS topic delivers to multiple SQS queues simultaneously |
| Per-service queue | Each service owns its queue — independent scaling, retry, and DLQ configuration |
| Shared contracts | Event types defined once in a shared library — compile-time sync between services |
| `BackgroundService` | ASP.NET Core hosted service — runs alongside the web host, started and stopped with the app |
| Long polling | `WaitTimeSeconds = 20` — SQS holds the connection open up to 20s waiting for messages, reducing empty responses and API cost |
| Delete after processing | Never delete before processing — ensures at-least-once delivery guarantee |

---

## What's Next

- **Week 7** — Replace the log statement with a real Amazon SES email call
- **Future** — Add idempotency guard to NotificationService (same DynamoDB pattern as OrderService)
- **Future** — Add DLQ monitoring and alerting

---

*SmartCommerce — Week 3, Day 5*
