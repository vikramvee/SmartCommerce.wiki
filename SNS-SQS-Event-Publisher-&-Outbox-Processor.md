# Step 5 — SNS/SQS Event Publisher & Outbox Processor

> **Wiki Note | SmartCommerce Project | Week 2 — Step 5**  
> Tags: `SNS` `SQS` `Outbox Pattern` `LocalStack` `IHostedService` `Event-Driven` `Staff Engineer`

---

## The Big Picture

Step 5 completes the event pipeline. After Step 4, the `OrderPlacedEvent` was sitting safely in the DynamoDB Outbox table — written atomically with the order but never sent anywhere. Step 5 adds the two missing pieces:

1. **SnsEventPublisher** — publishes a domain event to an SNS topic
2. **OutboxProcessor** — a background service that polls the Outbox and drives publication

```
┌─────────────────────────────────────────────────────────────────────┐
│                        ORDER SERVICE                                 │
│                                                                      │
│  POST /api/orders                                                    │
│       │                                                              │
│       ▼                                                              │
│  PlaceOrderCommandHandler                                            │
│       │                                                              │
│       ├── Order.Create()  ──► OrderPlacedEvent (in memory)          │
│       │                                                              │
│       └── Repository.SaveAsync()                                     │
│               │                                                      │
│               ├── DynamoDB: SmartCommerce_Orders  ✅ (atomic write)  │
│               └── DynamoDB: SmartCommerce_Outbox  ✅ (atomic write)  │
│                                                                      │
│  ┌─────────────────────────────────────────────┐                    │
│  │  OutboxProcessor (BackgroundService)         │                    │
│  │  Polls every 10 seconds                      │                    │
│  │       │                                      │                    │
│  │       ├── Query OUTBOX#UNPUBLISHED           │                    │
│  │       ├── Deserialize event payload          │                    │
│  │       ├── SnsEventPublisher.PublishAsync()   │                    │
│  │       └── Mark as OUTBOX#PUBLISHED (atomic) │                    │
│  └─────────────────────────────────────────────┘                    │
└─────────────────────────────────────────────────────────────────────┘
         │
         ▼
    SNS Topic: smartcommerce-orders
         │
         ▼
    SQS Queue: smartcommerce-orders-queue
         │
         ├──► InventoryService (future)
         ├──► NotificationService (future)
         └──► AnalyticsService (future)
```

---

## Why Not Publish Directly From the Handler?

A common question. Here's the risk if you publish SNS directly from `PlaceOrderCommandHandler`:

```
PlaceOrderCommandHandler
    │
    ├── Save Order to DynamoDB  ✅ succeeds
    └── Publish to SNS          ❌ network timeout / SNS down
```

The order is saved but the event is **lost forever**. Inventory never gets reserved. Customer never gets notified.

With the Outbox pattern:

```
PlaceOrderCommandHandler
    │
    └── Save Order + Outbox Message (single DynamoDB transaction)
            ✅ both succeed or both fail — atomically

OutboxProcessor (retries independently)
    └── Publish to SNS  ❌ fails → retries on next poll cycle
                        ✅ succeeds → marks message as PUBLISHED
```

The event is **never lost** because it's durable in DynamoDB until successfully published.

---

## Infrastructure Components

### LocalStack

LocalStack is a local AWS cloud simulator. It runs SNS and SQS locally inside Docker so you don't need a real AWS account during development.

```
LocalStack (port 4566)
  ├── SNS — same API as real AWS SNS
  └── SQS — same API as real AWS SQS
```

LocalStack always uses account ID `000000000000` for ARNs:
```
arn:aws:sns:us-east-1:000000000000:smartcommerce-orders
```

### SNS Topic

SNS (Simple Notification Service) is a **pub/sub fanout** service. One message published to a topic gets delivered to all subscribers simultaneously.

```
Publisher (OrderService)
    │
    └── SNS Topic: smartcommerce-orders
            │
            ├── SQS Queue (InventoryService)
            ├── SQS Queue (NotificationService)
            └── SQS Queue (AnalyticsService)
```

### SQS Queue

SQS (Simple Queue Service) is a **durable message queue**. Each consumer service has its own queue subscribed to the SNS topic. Messages sit in the queue until the consumer processes them.

```
smartcommerce-orders-queue     ← main queue (consumers poll this)
smartcommerce-orders-dlq       ← dead-letter queue (failed messages land here)
```

The **Dead Letter Queue (DLQ)** receives messages that fail processing after a configured number of retries. This prevents poison messages from blocking the main queue forever.

---

## Key Classes

### IEventPublisher (Application/Interfaces)

```csharp
public interface IEventPublisher
{
    Task PublishAsync(IDomainEvent domainEvent, CancellationToken ct = default);
}
```

Lives in the **Application layer** — it's a Port. The implementation (SnsEventPublisher) lives in Infrastructure. The Application layer never knows about SNS directly.

---

### SnsEventPublisher (Infrastructure/Sns)

Serializes the domain event to JSON and publishes it to SNS with message attributes for routing:

```csharp
var request = new PublishRequest
{
    TopicArn = _settings.OrdersTopicArn,
    Message  = JsonSerializer.Serialize(domainEvent, domainEvent.GetType()),
    MessageAttributes = new Dictionary<string, MessageAttributeValue>
    {
        ["EventType"] = new() { DataType = "String", StringValue = domainEvent.EventType },
        ["TenantId"]  = new() { DataType = "String", StringValue = tenantId }
    }
};
```

**Message Attributes** are metadata attached to the SNS message. Consumers can use them for **message filtering** — e.g., InventoryService subscribes only to `EventType = order.placed`.

---

### OutboxProcessor (Infrastructure/Outbox)

A `BackgroundService` (IHostedService) that runs continuously in the background:

```csharp
protected override async Task ExecuteAsync(CancellationToken stoppingToken)
{
    while (!stoppingToken.IsCancellationRequested)
    {
        await ProcessOutboxAsync(stoppingToken);   // poll and publish
        await Task.Delay(TimeSpan.FromSeconds(10), stoppingToken);  // wait
    }
}
```

**Processing flow per message:**

```
1. Query DynamoDB: PK = "OUTBOX#UNPUBLISHED"
2. Deserialize payload → IDomainEvent
3. SnsEventPublisher.PublishAsync(domainEvent)
4. Atomic DynamoDB transaction:
   - DELETE from OUTBOX#UNPUBLISHED
   - PUT    into OUTBOX#PUBLISHED (with ProcessedAt timestamp)
```

Step 4 is critical — if SNS publish succeeds but the DynamoDB update fails, the processor will retry and publish again. This gives **at-least-once delivery** semantics. Consumers must be **idempotent** (handle duplicate messages gracefully).

---

### ITenantEvent

A marker interface that lets the publisher extract `TenantId` from any domain event without knowing its concrete type:

```csharp
public interface ITenantEvent
{
    string TenantId { get; }
}

// Both events implement it
public sealed record OrderPlacedEvent : DomainEvent, ITenantEvent { ... }
public sealed record OrderCancelledEvent : DomainEvent, ITenantEvent { ... }
```

---

## Outbox Table Key Design

| State | PK | SK |
|---|---|---|
| Unpublished | `OUTBOX#UNPUBLISHED` | `<timestamp>#<messageId>` |
| Published | `OUTBOX#PUBLISHED` | `<timestamp>#<messageId>` |

Querying `PK = OUTBOX#UNPUBLISHED` returns only messages pending publication — efficient and no filtering needed. The SK timestamp prefix ensures messages are processed in order.

---

## Local Infrastructure Setup

### Docker Services

| Service | Port | Purpose |
|---|---|---|
| DynamoDB Local | 8000 | Orders + Outbox storage |
| DynamoDB Admin | 8001 | Visual browser for DynamoDB |
| LocalStack | 4566 | SNS + SQS simulation |

### Startup Order

```bash
bash scripts/start-dev.sh
```
Then start the service and place an order:
```bash
dotnet run --project OrderService
```

Internally this:
1. Starts DynamoDB Local + LocalStack
2. Waits for both to be healthy
3. Creates DynamoDB tables
4. Seeds test data
5. Creates SNS topic + SQS queues + subscription

### Verify Resources

```bash
# SNS topics
aws sns list-topics --endpoint-url http://localhost:4566 --region us-east-1

# SQS queues
aws sqs list-queues --endpoint-url http://localhost:4566 --region us-east-1

# Read a message from SQS (after placing an order)
aws sqs receive-message \
  --queue-url http://localhost:4566/000000000000/smartcommerce-orders-queue \
  --endpoint-url http://localhost:4566 \
  --region us-east-1
```

---

## End-to-End Test Flow

```bash
# 1. Place an order
curl -X POST http://localhost:5201/api/orders \
  -H "Content-Type: application/json" \
  -H "X-Tenant-Id: tenant-alpha" \
  -d '{
    "customerId": "customer-001",
    "items": [{ "productId": "prod-001", "productName": "Widget Pro", "quantity": 2, "unitPrice": 49.99 }]
  }'

# 2. Wait ~10 seconds for OutboxProcessor to fire

# 3. Check logs for:
#    "OutboxProcessor found 1 messages to process."
#    "Published event order.placed to SNS. MessageId: ..."
#    "Outbox message <id> (order.placed) published successfully."

# 4. Verify SQS received the message
aws sqs receive-message \
  --queue-url http://localhost:4566/000000000000/smartcommerce-orders-queue \
  --endpoint-url http://localhost:4566 \
  --region us-east-1

# 5. Check DynamoDB Admin (http://localhost:8001)
#    SmartCommerce_Outbox → PK should now be OUTBOX#PUBLISHED
```

---

## Delivery Guarantees

| Guarantee | Mechanism |
|---|---|
| **No event loss** | Outbox written atomically with the Order in DynamoDB |
| **At-least-once delivery** | Processor retries on failure; SNS publish is idempotent |
| **Ordered processing** | SK timestamp prefix ensures FIFO within a tenant |
| **Failure isolation** | DLQ catches poison messages; main queue keeps flowing |
| **Observability** | ProcessedAt timestamp on every published message |

---

## Staff/Principal Interview Angles

| Question | What They're Really Asking |
|---|---|
| "How do you guarantee event delivery?" | Do you know the Outbox pattern and why direct SNS publish is risky? |
| "What's at-least-once delivery?" | Can you explain idempotency and why consumers must handle duplicates? |
| "Why poll instead of event-driven trigger?" | Trade-off: polling is simpler, DynamoDB Streams trigger is more real-time but complex |
| "How would you scale the OutboxProcessor?" | Competing consumers, partition by tenant, DynamoDB Streams + Lambda |
| "What happens if the processor crashes mid-publish?" | Message stays UNPUBLISHED, processor retries on restart — no loss |
| "How do consumers filter by event type?" | SNS Message Attributes + SQS filter policies |

---

## Evolution Path (Future Weeks)

```
Current (Week 2):   Poll-based OutboxProcessor (10s interval)
Week 3:             DynamoDB Streams → Lambda trigger (near real-time)
Week 4:             SQS filter policies per consumer service
Week 5:             InventoryService + NotificationService consuming events
Week 6+:            Bedrock integration triggered by domain events
```

---

*SmartCommerce Project Wiki — Updated Week 2, Step 5*
