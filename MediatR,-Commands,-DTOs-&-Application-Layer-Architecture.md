# MediatR, Commands, DTOs & Application Layer Architecture

> **Wiki Note | SmartCommerce Project | Week 2 — Step 4**  
> Tags: `MediatR` `CQRS` `Commands` `DTOs` `Clean Architecture` `Mediator Pattern` `Staff Engineer`

---

## 1. What is MediatR?

MediatR is a library that implements the **Mediator pattern**. Instead of classes calling each other directly, everything goes through a central **mediator**.

### Without MediatR — Tightly Coupled
```csharp
public class OrdersController : ControllerBase
{
    private readonly IOrderRepository _repository;
    private readonly IInventoryService _inventory;
    private readonly INotificationService _notifications;
    private readonly IAnalyticsService _analytics;

    // Controller knows about EVERYTHING
    public async Task<IActionResult> PlaceOrder(...)
    {
        var order = Order.Create(...);
        await _repository.SaveAsync(order);
        await _inventory.ReserveAsync(order);
        await _notifications.SendAsync(order);
        await _analytics.TrackAsync(order);
    }
}
```

### With MediatR — Loosely Coupled
```csharp
public class OrdersController : ControllerBase
{
    private readonly IMediator _mediator;

    // Controller knows about ONE thing — the mediator
    public async Task<IActionResult> PlaceOrder(PlaceOrderRequest request)
    {
        var result = await _mediator.Send(new PlaceOrderCommand(...));
        return Ok(result);
    }
}
```

The controller fires a command and walks away. It has no idea who handles it or what happens next. That's the point.

---

## 2. Command vs DTO — Why Two Classes?

A common source of confusion. Here's the mental model:

### `PlaceOrderRequest` — API Contract (outside world)
```csharp
// Shaped for the API consumer
public sealed record PlaceOrderRequest(
    string CustomerId,
    List<OrderItemRequest> Items
);
```

### `PlaceOrderCommand` — Application Contract (inside world)
```csharp
// Shaped for your domain
public sealed record PlaceOrderCommand(
    string TenantId,   // ← extracted from JWT, NOT from request body
    string CustomerId,
    List<OrderItemDto> Items
) : IRequest<PlaceOrderResult>;
```

### Why the difference?

`TenantId` is in the Command but NOT in the Request. The client never sends their own TenantId — that would be a **security hole**. The controller extracts it from the authenticated JWT token and injects it into the command.

```
HTTP Request Body          Controller enriches          Command sent to handler
──────────────────         ───────────────────          ──────────────────────
{                    ───►  TenantId from JWT token ───► PlaceOrderCommand(
  customerId: "...",        +                              tenantId: "tenant-alpha",  ← secure
  items: [...]              Request body                   customerId: "...",
}                                                          items: [...]
                                                         )
```

This separation keeps your **API contract** decoupled from your **application logic**.

---

## 3. The Full Request Flow

What happens end to end when a client calls `POST /orders`:

```
Client
  │
  │  POST /orders
  │  { customerId, items }
  ▼
OrdersController
  │  Extracts TenantId from JWT
  │  Builds PlaceOrderCommand
  │  Calls _mediator.Send(command)
  ▼
MediatR (the mediator)
  │  Looks up: "who handles PlaceOrderCommand?"
  │  Finds: PlaceOrderCommandHandler
  ▼
PlaceOrderCommandHandler
  │  Calls Order.Create(tenantId, customerId, items)
  │    └── Order raises OrderPlacedEvent internally
  │  Calls _repository.SaveAsync(order)
  │    └── Writes Order + Outbox atomically to DynamoDB
  │    └── Clears domain events
  │  Returns PlaceOrderResult(orderId, total)
  ▼
OrdersController
  │  Returns 201 Created with orderId
  ▼
Client
```

No class in this chain directly depends on any other class. The controller doesn't know about the handler. The handler doesn't know about the controller. MediatR is the only shared dependency.

---

## 4. Why Does the Application Layer Own Commands?

Think of your architecture as concentric rings:

```
┌─────────────────────────────────┐
│         Infrastructure          │  DynamoDB, SNS, SQS, HTTP
│  ┌───────────────────────────┐  │
│  │       Application         │  │  Commands, Queries, Interfaces
│  │  ┌─────────────────────┐  │  │
│  │  │       Domain        │  │  │  Order, OrderItem, Events
│  │  └─────────────────────┘  │  │
│  └───────────────────────────┘  │
└─────────────────────────────────┘
```

**The Dependency Rule:** arrows only point inward.
- Infrastructure depends on Application
- Application depends on Domain
- Domain depends on nothing

Commands live in Application because:
- They orchestrate domain objects (`Order.Create`)
- They call repository **interfaces** (`IOrderRepository`) — not implementations
- They know nothing about DynamoDB, HTTP, or SNS

| If commands lived in... | Problem |
|---|---|
| Infrastructure | Commands would know about DynamoDB — wrong direction |
| Domain | Domain would know about MediatR — wrong direction |
| Application ✅ | Commands orchestrate domain, call interfaces — correct |

---

## 5. Putting It All Together

```
PlaceOrderRequest        ← API contract (what the client sends)
      │
      │  Controller maps + enriches (adds TenantId from JWT)
      ▼
PlaceOrderCommand        ← Application contract (what the handler receives)
      │
      │  Handler orchestrates
      ▼
Order.Create()           ← Domain logic (pure business rules, raises events)
      │
      │  Repository persists
      ▼
DynamoDbOrderRepository  ← Infrastructure (DynamoDB details, Outbox write)
```

Each layer only knows about the layer directly inside it.

---

## 6. Key Vocabulary

| Term | Meaning |
|---|---|
| **Mediator Pattern** | Objects communicate through a central hub, not directly with each other |
| **Command** | An intent to change state — `PlaceOrderCommand`, `CancelOrderCommand` |
| **Query** | An intent to read state — `GetOrderQuery`, `ListOrdersQuery` |
| **Handler** | The class that processes a specific Command or Query |
| **IRequest\<T\>** | MediatR marker interface — `T` is the return type |
| **DTO** | Data Transfer Object — carries data across layer boundaries |
| **Dependency Rule** | Dependencies always point inward toward the domain |
| **Port** | An interface in Application layer — `IOrderRepository` |
| **Adapter** | The implementation in Infrastructure — `DynamoDbOrderRepository` |

---

## 7. Staff/Principal Interview Angles

| Question | What They're Really Asking |
|---|---|
| "Why use MediatR over direct service injection?" | Do you understand coupling and single responsibility? |
| "Why are Command and Request separate classes?" | Do you understand security boundaries and layer separation? |
| "Where do validation concerns live?" | MediatR pipeline behaviours — pre-handler validation via `IPipelineBehavior` |
| "How would you add cross-cutting concerns like logging?" | MediatR pipeline behaviours — no controller changes needed |
| "What's the difference between Command and Event?" | Command is an intent (can be rejected). Event is a fact (already happened) |

---

## 8. MediatR Pipeline Behaviours (Bonus)

One of MediatR's most powerful features — add cross-cutting concerns without touching handlers:

```csharp
// Logging behaviour — wraps every command automatically
public class LoggingBehaviour<TRequest, TResponse>
    : IPipelineBehavior<TRequest, TResponse>
{
    public async Task<TResponse> Handle(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken ct)
    {
        _logger.LogInformation("Handling {Command}", typeof(TRequest).Name);
        var response = await next();
        _logger.LogInformation("Handled {Command}", typeof(TRequest).Name);
        return response;
    }
}
```

Register once in `Program.cs` — applies to every command and query automatically. No controller or handler changes needed.

---

*SmartCommerce Project Wiki — Updated Week 2, Step 4*
