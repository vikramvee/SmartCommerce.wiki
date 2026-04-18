# Handler Registry & Event Dispatcher — SmartCommerce Wiki

## The Problem We're Solving

Before this change, `SqsEventConsumer` contained this method:

```csharp
private static async Task DispatchEventAsync(
    IServiceScope scope,
    string eventType,
    string payload,
    CancellationToken ct)
{
    switch (eventType)
    {
        case "order.placed":
        {
            var domainEvent = JsonSerializer.Deserialize<OrderPlacedEvent>(payload, _jsonOptions);
            if (domainEvent is not null)
            {
                var handler = scope.ServiceProvider
                    .GetRequiredService<IEventHandler<OrderPlacedEvent>>();
                await handler.HandleAsync(domainEvent, ct);
            }
            break;
        }

        case "order.cancelled":
        {
            var domainEvent = JsonSerializer.Deserialize<OrderCancelledEvent>(payload, _jsonOptions);
            if (domainEvent is not null)
            {
                var handler = scope.ServiceProvider
                    .GetRequiredService<IEventHandler<OrderCancelledEvent>>();
                await handler.HandleAsync(domainEvent, ct);
            }
            break;
        }

        default:
            break;
    }
}
```

This works for two event types. But SmartCommerce will eventually have:

```
order.placed
order.cancelled
order.shipped
order.refunded
order.returned
inventory.reserved
inventory.released
notification.sent
payment.captured
payment.failed
```

---

## What Happens If We Don't Make This Change

### Problem 1 — Open/Closed Principle Violation

Every time a new event type is added, a developer must:

1. Open `SqsEventConsumer.cs`
2. Add a new `case` block
3. Add deserialization logic
4. Add handler resolution logic
5. Register the handler in `Program.cs` separately

`SqsEventConsumer` is being **modified** for every new business event — a class that should never need to change. It becomes a **merge conflict hotspot** when multiple engineers are working on different event types simultaneously.

### Problem 2 — Knowledge Coupling

`SqsEventConsumer` now knows about:
- `OrderPlacedEvent`
- `OrderCancelledEvent`
- `OrderPlacedEventHandler`
- `OrderCancelledEventHandler`
- How to deserialize each event type

The consumer is an **infrastructure** concern. It should know nothing about specific domain events. Knowing about domain types means every domain change potentially touches infrastructure code.

### Problem 3 — Deserialization Logic is Duplicated

Every `case` block repeats the same pattern:
```csharp
var domainEvent = JsonSerializer.Deserialize<SpecificEvent>(payload, _jsonOptions);
if (domainEvent is not null)
{
    var handler = scope.ServiceProvider.GetRequiredService<IEventHandler<SpecificEvent>>();
    await handler.HandleAsync(domainEvent, ct);
}
```

With 10 event types, this block is copy-pasted 10 times. A bug fix or change to this pattern requires 10 edits.

### Problem 4 — Runtime Failures Instead of Startup Failures

With the switch pattern, if you forget to add a `case` for a new event type, the message is silently swallowed — it hits `default: break` and disappears with no error. You only discover this in production when events stop flowing.

With the registry, if you forget to register a handler, the dispatcher logs a warning immediately — making the gap visible.

---

## The Solution — Handler Registry Pattern

### Core Idea

Move all event-type-to-handler mappings into a **registry** (a dictionary). The consumer asks the registry "who handles this event type?" and the registry resolves and invokes the correct handler — without the consumer knowing any specific types.

```
Before:
SqsEventConsumer knows about OrderPlacedEvent, OrderCancelledEvent, etc.

After:
SqsEventConsumer knows only about IEventDispatcher
IEventDispatcher knows only about IEventHandlerWrapper
IEventHandlerWrapper<T> knows about the specific TEvent
```

Each layer knows only what it needs to.

---

## The Wrapper Pattern — Why It's Needed

This is the trickiest part to understand. Consider this:

```csharp
// You want to store handlers in a dictionary
Dictionary<string, IEventHandler<???>> _registry;
```

`IEventHandler<OrderPlacedEvent>` and `IEventHandler<OrderCancelledEvent>` are **different types** in C#. You cannot store them in the same dictionary because there is no common non-generic base type.

This is the **generic type erasure problem**. The solution is a wrapper that hides the generic:

```csharp
// Non-generic interface — can be stored in a dictionary
public interface IEventHandlerWrapper
{
    Task HandleAsync(string payload, IServiceScope scope, CancellationToken ct);
}

// Generic implementation — knows the specific type
public sealed class EventHandlerWrapper<TEvent> : IEventHandlerWrapper
    where TEvent : class, IDomainEvent
{
    public async Task HandleAsync(string payload, IServiceScope scope, CancellationToken ct)
    {
        // Deserialization happens here — once, for all event types
        var domainEvent = JsonSerializer.Deserialize<TEvent>(payload);

        var handler = scope.ServiceProvider.GetRequiredService<IEventHandler<TEvent>>();
        await handler.HandleAsync(domainEvent, ct);
    }
}
```

Now the dictionary can hold wrappers:
```csharp
Dictionary<string, IEventHandlerWrapper> _registry = new()
{
    ["order.placed"]    = new EventHandlerWrapper<OrderPlacedEvent>(),
    ["order.cancelled"] = new EventHandlerWrapper<OrderCancelledEvent>()
};
```

The consumer calls `_registry["order.placed"].HandleAsync(payload, scope, ct)` — it never touches `OrderPlacedEvent` directly.

---

## Files Added / Modified

```
OrderService/
├── Application/
│   ├── Interfaces/
│   │   ├── IEventHandlerWrapper.cs   ← new
│   │   └── IEventDispatcher.cs       ← new
│   └── Dispatching/
│       ├── EventHandlerWrapper.cs    ← new
│       ├── EventDispatcher.cs        ← new
│       └── EventDispatcherBuilder.cs ← new
├── Infrastructure/
│   └── Sqs/
│       └── SqsEventConsumer.cs       ← modified
└── Program.cs                        ← modified
```

---

## Changes Made

### 1. `IEventHandlerWrapper.cs` — Non-generic contract

```csharp
public interface IEventHandlerWrapper
{
    Task HandleAsync(string payload, IServiceScope scope, CancellationToken ct);
}
```

This is the **type-erased interface** that allows different generic handlers to be stored in the same collection. It accepts raw `string payload` because at this level we don't know the concrete type yet — deserialization happens inside the wrapper implementation.

---

### 2. `EventHandlerWrapper<TEvent>.cs` — Generic implementation

```csharp
public sealed class EventHandlerWrapper<TEvent> : IEventHandlerWrapper
    where TEvent : class, IDomainEvent
{
    public async Task HandleAsync(string payload, IServiceScope scope, CancellationToken ct)
    {
        var domainEvent = JsonSerializer.Deserialize<TEvent>(payload, _jsonOptions);
        if (domainEvent is null)
            throw new InvalidOperationException(
                $"Failed to deserialize payload into {typeof(TEvent).Name}.");

        var handler = scope.ServiceProvider.GetRequiredService<IEventHandler<TEvent>>();
        await handler.HandleAsync(domainEvent, ct);
    }
}
```

**What changed from the old switch:**
- Deserialization is now **generic** — one implementation handles all event types
- Handler resolution is **generic** — `GetRequiredService<IEventHandler<TEvent>>()`
- `throws` on null deserialization instead of silently swallowing

**The `where TEvent : class, IDomainEvent` constraint:**
- `class` — required because `JsonSerializer.Deserialize<T>` needs a reference type
- `IDomainEvent` — ensures only domain events can be registered, not arbitrary types

---

### 3. `IEventDispatcher.cs` — Dispatcher contract

```csharp
public interface IEventDispatcher
{
    Task DispatchAsync(string eventType, string payload, IServiceScope scope, CancellationToken ct);
}
```

The consumer depends on this abstraction — not on any concrete dispatcher or specific event type. This also makes `SqsEventConsumer` **unit testable** — you can mock `IEventDispatcher` without needing DynamoDB, SNS, or real handlers.

---

### 4. `EventDispatcher.cs` — Registry lookup

```csharp
public sealed class EventDispatcher : IEventDispatcher
{
    private readonly Dictionary<string, IEventHandlerWrapper> _registry;
    private readonly ILogger<EventDispatcher> _logger;

    public EventDispatcher(
        IEnumerable<KeyValuePair<string, IEventHandlerWrapper>> registrations,
        ILogger<EventDispatcher> logger)
    {
        _registry = registrations.ToDictionary(r => r.Key, r => r.Value);
        _logger   = logger;
    }

    public async Task DispatchAsync(
        string eventType,
        string payload,
        IServiceScope scope,
        CancellationToken ct)
    {
        if (!_registry.TryGetValue(eventType, out var wrapper))
        {
            _logger.LogWarning(
                "No handler registered for event type: {EventType}", eventType);
            return;
        }

        await wrapper.HandleAsync(payload, scope, ct);
    }
}
```

**Why `IEnumerable<KeyValuePair<...>>` in the constructor?**
The registrations are built by `EventDispatcherBuilder` at startup and injected as a collection. This keeps `EventDispatcher` free of any knowledge about specific event types — it's configured from outside.

**Why log a warning instead of throwing on unknown event type?**
In a multi-service system, new event types can be published before all consumers are updated. A warning allows the system to continue running and the message to flow to a DLQ if needed, rather than crashing the consumer.

---

### 5. `EventDispatcherBuilder.cs` — Fluent registration

```csharp
public sealed class EventDispatcherBuilder
{
    private readonly IServiceCollection _services;
    private readonly List<KeyValuePair<string, IEventHandlerWrapper>> _registrations = [];

    public EventDispatcherBuilder(IServiceCollection services)
        => _services = services;

    public EventDispatcherBuilder Register<TEvent, THandler>(string eventType)
        where TEvent : class, IDomainEvent
        where THandler : class, IEventHandler<TEvent>
    {
        _services.AddScoped<IEventHandler<TEvent>, THandler>();
        _registrations.Add(new KeyValuePair<string, IEventHandlerWrapper>(
            eventType,
            new EventHandlerWrapper<TEvent>()));
        return this;
    }

    public void Build()
    {
        var registrations = _registrations;
        _services.AddSingleton<IEventDispatcher>(sp =>
            new EventDispatcher(
                registrations,
                sp.GetRequiredService<ILogger<EventDispatcher>>()));
    }
}
```

**Why a builder?**
Without the builder, `Program.cs` would need to manually construct wrappers and call `AddScoped` for each handler separately — two steps per event type, easy to get out of sync. The builder ensures handler registration in DI and registry registration always happen together as one atomic operation.

**Why does `Register<TEvent, THandler>` do two things?**
1. `_services.AddScoped<IEventHandler<TEvent>, THandler>()` — registers the handler in DI so `GetRequiredService<IEventHandler<TEvent>>()` works inside the wrapper
2. `_registrations.Add(...)` — adds the event-type-to-wrapper mapping to the registry

If you did only one and forgot the other, you'd get either a DI resolution failure or a silent no-op. The builder makes both happen together.

**Why `return this`?**
Enables method chaining — the fluent API style.

---

### 6. `Program.cs` — Registration

Before:
```csharp
builder.Services.AddScoped<IEventHandler<OrderPlacedEvent>, OrderPlacedEventHandler>();
builder.Services.AddScoped<IEventHandler<OrderCancelledEvent>, OrderCancelledEventHandler>();
```

After:
```csharp
new EventDispatcherBuilder(builder.Services)
    .Register<OrderPlacedEvent, OrderPlacedEventHandler>("order.placed")
    .Register<OrderCancelledEvent, OrderCancelledEventHandler>("order.cancelled")
    .Build();
```

**The benefit:** Every event type the system handles is visible in one place, in one consistent format. A new engineer can read this and immediately understand the full event landscape.

---

### 7. `SqsEventConsumer.cs` — Simplified consumer

Before:
```csharp
// Consumer knew about specific event types
await DispatchEventAsync(scope, eventType, envelope.Message, ct);

private static async Task DispatchEventAsync(...) { /* 30 lines of switch */ }
```

After:
```csharp
// Consumer knows only about IEventDispatcher
await _dispatcher.DispatchAsync(eventType, envelope.Message, scope, ct);
```

The entire `DispatchEventAsync` method is deleted. `SqsEventConsumer` goes from knowing about `OrderPlacedEvent`, `OrderCancelledEvent`, and their handlers — to knowing about none of them.

---

## Adding a New Event Type — Before vs After

### Before (required changes in 2 files):

**`SqsEventConsumer.cs`** — add a new case:
```csharp
case "order.shipped":
{
    var domainEvent = JsonSerializer.Deserialize<OrderShippedEvent>(payload, _jsonOptions);
    if (domainEvent is not null)
    {
        var handler = scope.ServiceProvider
            .GetRequiredService<IEventHandler<OrderShippedEvent>>();
        await handler.HandleAsync(domainEvent, ct);
    }
    break;
}
```

**`Program.cs`** — add handler registration:
```csharp
builder.Services.AddScoped<IEventHandler<OrderShippedEvent>, OrderShippedEventHandler>();
```

### After (required changes in 1 line):

**`Program.cs`** only:
```csharp
new EventDispatcherBuilder(builder.Services)
    .Register<OrderPlacedEvent, OrderPlacedEventHandler>("order.placed")
    .Register<OrderCancelledEvent, OrderCancelledEventHandler>("order.cancelled")
    .Register<OrderShippedEvent, OrderShippedEventHandler>("order.shipped")  // ← just this
    .Build();
```

`SqsEventConsumer.cs` is **never touched again**.

---

## Design Principles Applied

| Principle | How It's Applied |
|---|---|
| Open/Closed | `SqsEventConsumer` is closed for modification, open for extension via registry |
| Single Responsibility | Consumer handles polling/acking. Dispatcher handles routing. Wrapper handles deserialization. Handler handles business logic. |
| Dependency Inversion | Consumer depends on `IEventDispatcher` abstraction, not concrete dispatcher or event types |
| DRY | Deserialization + handler resolution logic written once in `EventHandlerWrapper<T>` |

---

## Key Concepts

| Concept | Explanation |
|---|---|
| Generic type erasure | C# generics are reified at runtime, but you can't store `IFoo<A>` and `IFoo<B>` in the same collection. A non-generic wrapper interface solves this. |
| Fluent builder | A class that accumulates configuration via chained method calls and applies it all at once in `Build()` |
| `where T : class, IDomainEvent` | Generic constraint — enforces at compile time that only reference types implementing `IDomainEvent` can be registered |
| `AddSingleton` for dispatcher | The registry dictionary is built once at startup and never changes — singleton lifetime is correct |
| `AddScoped` for handlers | Handlers may depend on scoped services (e.g. repositories). Scoped lifetime ensures they're created fresh per message processing scope |

---

## What Stays the Same

- `IEventHandler<T>` interface — unchanged
- `OrderPlacedEventHandler` and `OrderCancelledEventHandler` — unchanged
- The SQS polling, correlation ID, and idempotency logic — unchanged

The registry pattern is purely a **routing concern** — it changes how the consumer finds and invokes handlers, not what the handlers do.

---

*SmartCommerce — Week 3, Day 4*
