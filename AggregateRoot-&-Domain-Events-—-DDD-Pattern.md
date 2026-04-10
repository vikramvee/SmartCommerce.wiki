# AggregateRoot & Domain Events — DDD Pattern

> **Wiki Note | SmartCommerce Project | Week 2**  
> Tags: `DDD` `Domain-Driven Design` `AggregateRoot` `Domain Events` `Outbox Pattern` `Staff Engineer`

---

## The Problem It Solves

When an order is placed, several things need to happen downstream:
- Inventory gets reserved
- Customer gets notified
- Analytics gets updated

**Naive approach:** Call all those services directly from `OrderService`.  
**Problem:** Tight coupling — every service knows about every other service.

**DDD approach:** The Order itself *announces what happened*, and other parts of the system react to it independently.

---

## What Is AggregateRoot?

`AggregateRoot` is a base class that acts as a **collector bag for domain events**. Nothing more.

```csharp
public abstract class AggregateRoot
{
    private readonly List<IDomainEvent> _domainEvents = [];

    public IReadOnlyList<IDomainEvent> DomainEvents => _domainEvents.AsReadOnly();

    protected void RaiseDomainEvent(IDomainEvent domainEvent)
        => _domainEvents.Add(domainEvent);

    public void ClearDomainEvents()
        => _domainEvents.Clear();
}
```

When something significant happens inside `Order`, it drops an event into that bag:

```csharp
public static Order Create(string tenantId, string customerId, IEnumerable<OrderItem> items)
{
    var order = new Order { ... };

    // Order announces what just happened
    order.RaiseDomainEvent(new OrderPlacedEvent
    {
        OrderId = order.OrderId,
        TenantId = order.TenantId,
        Total = order.Total
    });

    return order;
}
```

---

## Who Picks Up The Events?

The **Repository**, after saving the aggregate:

```csharp
public async Task SaveAsync(Order order)
{
    // 1. Save order to DynamoDB
    await SaveOrderToDynamo(order);

    // 2. Pick up domain events and write to Outbox (same transaction)
    foreach (var domainEvent in order.DomainEvents)
    {
        await SaveToOutbox(domainEvent);
    }

    // 3. Clear events — they've been handed off
    order.ClearDomainEvents();
}
```

This is where the **Outbox Pattern plugs in** — instead of publishing directly to SNS (which could fail independently of the DB write), you write the event to the Outbox table **in the same transaction**. A background processor then reliably publishes to SNS.

---

## Full Flow

```
HTTP Request
    │
    ▼
PlaceOrderCommand (MediatR)
    │
    ▼
Order.Create()              ← business logic executes
    │                       ← OrderPlacedEvent added to _domainEvents
    ▼
OrderRepository.SaveAsync()
    │
    ├── Write Order      ─┐
    │                     ├── DynamoDB Transaction (atomic)
    └── Write Outbox msg ─┘
          │
          ▼
    order.ClearDomainEvents()
          │
          ▼
    OutboxProcessor (IHostedService — background)
          │
          ▼
    SNS → SQS → Consumers (Inventory, Notifications, Analytics...)
```

---

## Two Different "Order" Classes

A common point of confusion — there are intentionally **two separate Order classes**:

| Class | Layer | Purpose | Lives In |
|---|---|---|---|
| `Order : AggregateRoot` | Domain | Business rules, domain events | `Domain/Entities/` |
| `OrderDynamoDbModel` | Infrastructure | DynamoDB persistence, PK/SK mapping | `Infrastructure/DynamoDB/` |

The **Repository** maps between them. The Domain model never knows about DynamoDB attributes.

```
Order (domain) ──► OrderDynamoDbModel (persistence) ──► DynamoDB
DynamoDB ──► OrderDynamoDbModel (persistence) ──► Order (domain)
```

This is the **Anti-Corruption Layer** pattern.

---

## Key Design Principles

### 1. Domain Stays Pure
The `Order` aggregate has **zero AWS SDK references**. It doesn't know about DynamoDB, SNS, or SQS. This is **Dependency Inversion Principle** applied at the architecture level.

### 2. Behaviour Lives on the Aggregate
No anemic models. Business rules and guard clauses live on the aggregate:

```csharp
public void Cancel(string reason)
{
    if (Status is OrderStatus.Shipped or OrderStatus.Delivered)
        throw new InvalidOperationException($"Cannot cancel an order in '{Status}' status.");

    Status = OrderStatus.Cancelled;
    RaiseDomainEvent(new OrderCancelledEvent { ... });
}
```

### 3. Private Constructors
All entities have a `private Order() { }` constructor. This forces all creation through the `Order.Create()` factory method, which ensures invariants are always enforced.

### 4. Atomicity via Outbox
The Order save and event capture happen **together or not at all**. No dual-write risk. This guarantees at-least-once delivery to downstream consumers.

---

## Why This Matters at Staff/Principal Level

Interviewers probe this pattern to verify:

| Question | What They're Really Asking |
|---|---|
| "How do you ensure events are never lost?" | Do you know the Outbox pattern? |
| "Why not just publish to SNS directly after save?" | Do you understand dual-write risk? |
| "How do you test order creation without AWS?" | Is your domain isolated from infrastructure? |
| "Where do business rules live?" | Do you avoid anemic domain models? |

---

## Unit Test Pattern

Domain events are fully testable without any infrastructure:

```csharp
[Fact]
public void Create_ShouldRaise_OrderPlacedEvent()
{
    var items = new[] { OrderItem.Create("prod-1", "Widget", 2, 49.99m) };

    var order = Order.Create("tenant-alpha", "customer-1", items);

    var domainEvent = order.DomainEvents
        .OfType<OrderPlacedEvent>()
        .SingleOrDefault();

    Assert.NotNull(domainEvent);
    Assert.Equal("tenant-alpha", domainEvent.TenantId);
    Assert.Equal(99.98m, domainEvent.Total);
}
```

No Docker. No DynamoDB. No AWS. Pure, fast, isolated.

---

## Related Patterns

- **Outbox Pattern** — guarantees event delivery without dual-write risk
- **Anti-Corruption Layer** — separates domain model from persistence model
- **CQRS** — Commands mutate aggregates; Queries bypass the domain layer entirely
- **Saga Pattern** — coordinates multi-step workflows across aggregates using domain events

---

*SmartCommerce Project Wiki — Updated Week 2*
