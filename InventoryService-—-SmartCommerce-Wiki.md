# InventoryService — SmartCommerce Wiki

## What We Built

Wired `InventoryService` as an independent microservice that:
- Listens to its **own dedicated SQS queue**
- Subscribes to the same **SNS orders topic** as OrderService and NotificationService
- Receives `order.placed` events via SNS fanout
- Logs a simulated stock reservation per order item (real DynamoDB inventory in Week 8)

---

## Architecture — Three-Way SNS Fanout

After Day 6, one SNS topic fans out to three independent queues:

```
POST /api/orders
    └── OrderService saves order + publishes to SNS topic
                │
                ▼
    SNS: smartcommerce-orders
        ├── smartcommerce-orders-queue        → OrderService SqsEventConsumer
        ├── smartcommerce-notifications-queue → NotificationService
        └── smartcommerce-inventory-queue     → InventoryService ✅
```

Each service is completely independent:
- Different codebases
- Different queues
- Different processing logic
- Different failure domains — one service crashing doesn't affect the others

---

## Bug Fixed — `Items: []` in OrderPlacedEvent

During Day 6 we discovered that `InventoryService` was receiving `Items: []` — an empty list despite the order having items. This was a bug in `Order.Create()`.

### Root Cause

`OrderPlacedEvent` was raised without mapping the items:

```csharp
// BEFORE — bug
order.RaiseDomainEvent(new OrderPlacedEvent
{
    OrderId     = order.OrderId,
    TenantId    = order.TenantId,
    TotalAmount = order.Total
    // Items missing!
    // CustomerId missing!
});
```

The aggregate raised the event before the items were mapped into it. The event payload serialized to `"Items":[]` and `"CustomerId":null` — confirmed by inspecting the raw SQS message via AWS CLI.

### How We Diagnosed It

Rather than guessing, we read the **raw SQS message directly**:

```bash
aws sqs receive-message \
  --queue-url http://localhost:4566/000000000000/smartcommerce-inventory-queue \
  --endpoint-url http://localhost:4566 \
  --region us-east-1 \
  --output json
```

The raw payload showed `"Items":[]` at the source — proving the problem was in serialization, not deserialization. This is a key debugging technique: always inspect the wire format before assuming the consumer is wrong.

### Fix — `Order.Create()` in `Order.cs`

```csharp
// AFTER — fixed
order.RaiseDomainEvent(new OrderPlacedEvent
{
    OrderId     = order.OrderId,
    TenantId    = order.TenantId,
    CustomerId  = order.CustomerId,
    TotalAmount = order.Total,
    Items       = order._items.Select(i => new Orders.Events.OrderLineItem
    {
        ProductId   = i.ProductId,
        ProductName = i.ProductName,
        Quantity    = i.Quantity,
        UnitPrice   = i.UnitPrice
    }).ToList()
});
```

### Fix — `OrderLineItem` in `SmartCommerce.Contracts`

The shared contract was also missing `ProductName` — aligned to match `OrderItem` exactly:

```csharp
public sealed record OrderLineItem
{
    public string ProductId   { get; init; } = string.Empty;
    public string ProductName { get; init; } = string.Empty;
    public int    Quantity    { get; init; }
    public decimal UnitPrice  { get; init; }
}
```

**Lesson:** The shared contract must exactly mirror what the publisher serializes. Any missing or extra property causes silent data loss during deserialization — no exception, just a default value (`null`, `0`, `[]`).

---

## Files Added / Modified

```
SmartCommerce.Contracts/
└── Events/
    └── OrderPlacedEvent.cs              ← modified (added ProductName to OrderLineItem)

OrderService/
└── Domain/
    └── Entities/
        └── Order.cs                     ← modified (fixed OrderPlacedEvent mapping)
    └── Orders/
        └── Events/
            └── OrderPlacedEvent.cs      ← modified (added ProductName to OrderLineItem)

InventoryService/
├── Program.cs                           ← replaced (was default template)
├── appsettings.json                     ← replaced
├── Infrastructure/
│   ├── SqsSettings.cs                   ← new
│   └── SnsEnvelope.cs                   ← new
├── Handlers/
│   └── InventoryReservationHandler.cs   ← new
└── Workers/
    └── InventoryConsumerWorker.cs       ← new

scripts/
└── create-sns-sqs.sh                    ← modified (added inventory queue)
```

---

## Changes Made

### 1. `create-sns-sqs.sh` — Inventory Queue

```bash
# Create inventory queue
aws sqs create-queue \
  --queue-name smartcommerce-inventory-queue

# Get its ARN
INVENTORY_QUEUE_ARN=$(aws sqs get-queue-attributes \
  --queue-url $INVENTORY_QUEUE_URL \
  --attribute-names QueueArn \
  --query Attributes.QueueArn \
  --output text)

# Subscribe to the same SNS topic
aws sns subscribe \
  --topic-arn $TOPIC_ARN \
  --protocol sqs \
  --notification-endpoint $INVENTORY_QUEUE_ARN
```

---

### 2. `SqsSettings.cs`

```csharp
public sealed class SqsSettings
{
    public const string SectionName = "Sqs";
    public string InventoryQueueUrl { get; init; } = default!;
    public string ServiceURL { get; init; } = default!;
}
```

---

### 3. `SnsEnvelope.cs`

Identical structure to NotificationService — SNS always wraps messages in the same envelope format regardless of subscriber.

---

### 4. `InventoryReservationHandler.cs` — Business Logic

```csharp
public Task HandleOrderPlacedAsync(OrderPlacedEvent orderPlaced, CancellationToken ct)
{
    // Week 8: replace with real DynamoDB inventory check and reservation
    foreach (var item in orderPlaced.Items)
    {
        _logger.LogInformation(
            "[Inventory] Reserving stock. " +
            "OrderId: {OrderId}, ProductId: {ProductId}, " +
            "Quantity: {Quantity}, TenantId: {TenantId}",
            orderPlaced.OrderId,
            item.ProductId,
            item.Quantity,
            orderPlaced.TenantId);
    }

    _logger.LogInformation(
        "[Inventory] Reservation complete. OrderId: {OrderId}, Items: {ItemCount}",
        orderPlaced.OrderId,
        orderPlaced.Items.Count);

    return Task.CompletedTask;
}
```

Logs one line per item — important for tracing which specific products were reserved for a given order. Week 8 replaces this with a real DynamoDB conditional write that checks available stock before reserving.

---

### 5. `InventoryConsumerWorker.cs`

Identical pattern to `NotificationConsumerWorker`:
- `BackgroundService` long-polling SQS
- Unwraps SNS envelope
- Extracts `EventType` and `CorrelationId` from `MessageAttributes`
- Pushes `CorrelationId` to Serilog `LogContext`
- Routes to handler based on `EventType`
- Deletes message only after successful processing

```csharp
private async Task ProcessMessageAsync(Message message, CancellationToken ct)
{
    var envelope      = JsonSerializer.Deserialize<SnsEnvelope>(message.Body);
    var eventType     = envelope.MessageAttributes["EventType"].Value;
    var correlationId = envelope.MessageAttributes["CorrelationId"].Value;

    using (Serilog.Context.LogContext.PushProperty("CorrelationId", correlationId))
    {
        if (eventType == "order.placed")
        {
            var orderPlaced = JsonSerializer.Deserialize<OrderPlacedEvent>(envelope.Message);
            await _handler.HandleOrderPlacedAsync(orderPlaced, ct);
        }

        await _sqs.DeleteMessageAsync(_settings.InventoryQueueUrl, message.ReceiptHandle, ct);
    }
}
```

---

### 6. `appsettings.json`

```json
{
  "Sqs": {
    "ServiceURL": "http://localhost:4566",
    "InventoryQueueUrl": "http://localhost:4566/000000000000/smartcommerce-inventory-queue"
  }
}
```

---

## End-to-End Log Trace — All Three Services

**OrderService:**
```
[57790eca] Placing order for tenant tenant-alpha, customer customer-001
[57790eca] Order f7c674ad placed successfully
[57790eca] Outbox message published successfully
```

**NotificationService:**
```
[57790eca] NotificationService processing event: order.placed
[57790eca] [Notification] Order confirmation email sent. OrderId: f7c674ad
```

**InventoryService:**
```
[57790eca] InventoryService processing event: order.placed
[57790eca] [Inventory] Reserving stock. OrderId: f7c674ad, ProductId: prod-001, Quantity: 2
[57790eca] [Inventory] Reservation complete. OrderId: f7c674ad, Items: 1
```

Same `CorrelationId` (`57790eca`) flowing across three independent services — full distributed trace.

---

## Key Debugging Technique — Inspect the Wire Format

When a consumer receives unexpected data, always inspect the **raw SQS message** before assuming the consumer code is wrong:

```bash
aws sqs receive-message \
  --queue-url http://localhost:4566/000000000000/smartcommerce-inventory-queue \
  --endpoint-url http://localhost:4566 \
  --region us-east-1 \
  --output json
```

This shows exactly what was published — if the data is wrong at the source, fixing the consumer won't help. In our case `"Items":[]` in the raw payload confirmed the bug was in `Order.Create()`, not in `InventoryService`.

---

## Shared Contracts — Design Rules

| Rule | Reason |
|---|---|
| Contracts must exactly mirror publisher's serialized output | Missing properties deserialize silently as defaults — no exception |
| Never add consumer-only fields to contracts | Contracts represent the publisher's intent, not the consumer's needs |
| Version contracts carefully | Removing or renaming a field is a breaking change for all consumers |
| Use `init` properties | Prevents accidental mutation after deserialization |

---

## Key Concepts

| Concept | Explanation |
|---|---|
| SNS Fanout | One publish → multiple independent queues receive a copy simultaneously |
| Independent failure domains | InventoryService crashing doesn't affect NotificationService or OrderService |
| Per-item logging | Log one line per item — enables tracing which products were involved in a reservation |
| Wire format inspection | Always check raw SQS payload when debugging deserialization issues |
| Shared contracts library | Single source of truth for event schemas across all services |

---

## What's Next

- **Week 8** — Real inventory reservation with DynamoDB conditional writes
- **Week 8** — Publish `InventoryReserved` / `InventoryReservationFailed` events back to SNS
- **Future** — Add idempotency guard to InventoryService
- **Future** — Add DLQ monitoring and alerting

---

*SmartCommerce — Week 3, Day 6*
