# Correlation ID — SmartCommerce Wiki

## What is a Correlation ID?

A Correlation ID is a unique identifier stamped onto a request at entry point and propagated through every component that handles it. It allows you to trace a single business transaction (e.g. "place order") across multiple log lines, services, and async boundaries.

Without it:
```
[INF] Order placed. OrderId: abc
[INF] Outbox message published.
[INF] OrderPlaced received. OrderId: abc
```
With 50 concurrent orders, these lines are interleaved and impossible to correlate.

With it:
```
[16d1617c] Order placed. OrderId: abc
[16d1617c] Outbox message published.
[16d1617c] OrderPlaced received. OrderId: abc
```
One ID — full trace.

---

## Architecture Overview

```
HTTP POST /api/orders
    │
    ▼
CorrelationIdMiddleware
    │  reads X-Correlation-Id header (or generates new)
    │  sets CorrelationIdAccessor.CorrelationId
    │  pushes to Serilog LogContext
    ▼
PlaceOrderCommandHandler
    │  injects CorrelationIdAccessor
    │  calls order.StampCorrelationId(correlationId)
    ▼
DomainEvent.CorrelationId = "16d1617c..."
    │
    ▼
DynamoDbOrderRepository
    │  writes OutboxMessage with CorrelationId stored as DynamoDB attribute
    ▼
OutboxProcessor (BackgroundService)
    │  reads CorrelationId from DynamoDB item
    │  pushes to Serilog LogContext via using()
    │  publishes to SNS with CorrelationId as MessageAttribute
    ▼
SqsEventConsumer (BackgroundService)
    │  reads CorrelationId from SNS envelope MessageAttributes
    │  pushes to Serilog LogContext via using()
    ▼
OrderPlacedEventHandler
    │  inherits LogContext — logs carry CorrelationId automatically
```

---

## Changes Made

### 1. `IDomainEvent.cs` — Add `CorrelationId` to contract

```csharp
public interface IDomainEvent
{
    Guid EventId { get; }
    DateTime OccurredAt { get; }
    string EventType { get; }
    string CorrelationId { get; }  // ← added
}
```

---

### 2. `DomainEvent.cs` — Add `init` property on base record

```csharp
public abstract record DomainEvent : IDomainEvent
{
    public Guid EventId { get; init; } = Guid.NewGuid();
    public DateTime OccurredAt { get; init; } = DateTime.UtcNow;
    public abstract string EventType { get; }
    public string CorrelationId { get; init; } = string.Empty;  // ← added
}
```

**Why `init` not `set`?**
`init` allows the property to be set only during object construction or via `with` expressions on records. After construction it is immutable — preventing accidental mutation downstream.

**Why not `=>`?**
Expression-bodied properties (`=> string.Empty`) are computed and read-only — they cannot participate in `with` expressions, which is how `StampCorrelationId` works.

---

### 3. `AggregateRoot.cs` — `StampCorrelationId` method

```csharp
public void StampCorrelationId(string correlationId)
{
    for (int i = 0; i < _domainEvents.Count; i++)
    {
        if (_domainEvents[i] is DomainEvent e)
            _domainEvents[i] = e with { CorrelationId = correlationId };
    }
}
```

**Why a separate stamp method?**
The aggregate raises events during `Order.Place()` — before the HTTP layer has had a chance to inject a `CorrelationId`. The handler calls `StampCorrelationId` after construction, before saving. This keeps the aggregate free of infrastructure concerns.

**Why `with`?**
Records are immutable. `with` creates a new copy of the record with the specified property changed — it uses `init` setters internally.

**Why `for` loop not `foreach`?**
`foreach` cannot modify the collection being iterated. `for` with index allows in-place replacement.

---

### 4. `CorrelationIdAccessor.cs` — Scoped holder

```csharp
public sealed class CorrelationIdAccessor
{
    public string CorrelationId { get; private set; } = Guid.NewGuid().ToString();

    public void Set(string correlationId)
    {
        if (!string.IsNullOrWhiteSpace(correlationId))
            CorrelationId = correlationId;
    }
}
```

Registered as `Scoped` in DI — one instance per HTTP request. Middleware sets it, command handler reads it.

---

### 5. `CorrelationIdMiddleware.cs` — HTTP entry point

```csharp
public sealed class CorrelationIdMiddleware
{
    private const string HeaderName = "X-Correlation-Id";
    private readonly RequestDelegate _next;

    public CorrelationIdMiddleware(RequestDelegate next) => _next = next;

    public async Task InvokeAsync(HttpContext context, CorrelationIdAccessor accessor)
    {
        var correlationId = context.Request.Headers[HeaderName].FirstOrDefault()
                            ?? Guid.NewGuid().ToString();

        accessor.Set(correlationId);

        context.Response.OnStarting(() =>
        {
            context.Response.Headers[HeaderName] = correlationId;
            return Task.CompletedTask;
        });

        using (Serilog.Context.LogContext.PushProperty("CorrelationId", correlationId))
        {
            await _next(context);
        }
    }
}
```

**What it does:**
- Reads `X-Correlation-Id` from the incoming request header
- Generates a new GUID if the header is absent (first entry point)
- Sets it on `CorrelationIdAccessor` so downstream services can read it
- Echoes it back on the response header (so callers can log it too)
- Pushes it into Serilog `LogContext` for the duration of the request

---

### 6. `PlaceOrderCommandHandler.cs` — Stamp events before saving

```csharp
public async Task<string> Handle(PlaceOrderCommand command, CancellationToken ct)
{
    var order = Order.Place(command.TenantId, command.CustomerId, command.Items);

    order.StampCorrelationId(_correlationIdAccessor.CorrelationId);  // ← added

    await _repository.SaveAsync(order, ct);
    return order.OrderId;
}
```

---

### 7. `OutboxMessage.cs` — Store `CorrelationId`

```csharp
public string CorrelationId { get; set; } = string.Empty;

public static OutboxMessage Create(
    string tenantId, string eventType, string payload, string correlationId) =>
    new()
    {
        // ... existing fields
        CorrelationId = correlationId  // ← added
    };
```

---

### 8. `OutboxMapper.cs` — Map through to DynamoDB model

```csharp
return new OutboxDynamoDbModel
{
    // ... existing fields
    CorrelationId = message.CorrelationId  // ← added
};
```

---

### 9. `AttributeValueMapper.cs` — Persist to DynamoDB

```csharp
["CorrelationId"] = new() { S = m.CorrelationId }  // ← added to ToOutboxAttributeMap
```

---

### 10. `OutboxProcessor.cs` — Read back and push to LogContext

```csharp
var correlationId = item.TryGetValue("CorrelationId", out var cid)
                    ? cid.S : Guid.NewGuid().ToString();

using (Serilog.Context.LogContext.PushProperty("CorrelationId", correlationId))
{
    // all processing inside here
}
```

**Why `using` here?**
`OutboxProcessor` is a long-running `BackgroundService`. Without scoping, `PushProperty` would leak the first message's `CorrelationId` into all subsequent messages' logs. The `using` block ensures the property is removed from `LogContext` the moment processing of that message ends.

Under the hood `using` compiles to:
```csharp
var handle = LogContext.PushProperty("CorrelationId", correlationId);
try { ... }
finally { handle.Dispose(); }  // always runs, even on exception
```

---

### 11. `SnsEventPublisher.cs` — Add as SNS MessageAttribute

```csharp
["CorrelationId"] = new MessageAttributeValue
{
    DataType    = "String",
    StringValue = domainEvent.CorrelationId
}
```

SNS MessageAttributes travel alongside the message body through the SNS→SQS fanout. The consumer reads them without deserializing the full payload.

---

### 12. `SqsEventConsumer.cs` — Read from envelope and push to LogContext

```csharp
var correlationId = envelope.MessageAttributes
    ?.GetValueOrDefault("CorrelationId")?.Value
    ?? Guid.NewGuid().ToString();

using (Serilog.Context.LogContext.PushProperty("CorrelationId", correlationId))
{
    _logger.LogInformation("Processing SQS message...");
    await DispatchEventAsync(...);
    await sqs.DeleteMessageAsync(...);
    _logger.LogInformation("SQS message processed and deleted...");
}
```

All log lines — including inside `DispatchEventAsync` and the event handlers — automatically inherit the `CorrelationId` from `LogContext`.

---

### 13. `Program.cs` — Register and wire up

```csharp
// Register accessor as scoped
builder.Services.AddScoped<CorrelationIdAccessor>();

// Add middleware (order matters — before request logging)
app.UseMiddleware<CorrelationIdMiddleware>();

// Enrich Serilog request log with CorrelationId
app.UseSerilogRequestLogging(opts =>
{
    opts.MessageTemplate =
        "HTTP {RequestMethod} {RequestPath} → {StatusCode} ({Elapsed:0.0000}ms)";
    opts.EnrichDiagnosticContext = (diagCtx, httpCtx) =>
    {
        diagCtx.Set("CorrelationId",
            httpCtx.Response.Headers["X-Correlation-Id"].FirstOrDefault() ?? string.Empty);
    };
});
```

---

### 14. `appsettings.json` — Output template includes `CorrelationId`

```json
"WriteTo": [
  {
    "Name": "Console",
    "Args": {
      "outputTemplate": "[{Timestamp:HH:mm:ss} {Level:u3}] [{CorrelationId}] {Message:lj}{NewLine}{Exception}"
    }
  }
]
```

---

## Key Concepts

| Concept | Explanation |
|---|---|
| `init` property | Settable only at construction or via `with`. Immutable after. |
| `with` expression | Creates a copy of a record with specified properties changed. Requires `init`. |
| `LogContext.PushProperty` | Enriches all Serilog log lines within the `using` scope with a named property. |
| `IDisposable` + `using` | Guarantees cleanup via `finally` — even if an exception is thrown mid-scope. |
| SNS MessageAttributes | Key-value metadata on SNS messages. Survives SNS→SQS fanout. Readable without deserializing the body. |
| Scoped DI | `CorrelationIdAccessor` lives for one HTTP request lifetime — shared between middleware and handler, but not leaked across requests. |

---

## Propagation Summary

| Leg | Mechanism |
|---|---|
| HTTP → Handler | `CorrelationIdMiddleware` → `CorrelationIdAccessor` → `StampCorrelationId` |
| Handler → DynamoDB | `DomainEvent.CorrelationId` → `OutboxMessage` → `AttributeValueMapper` |
| DynamoDB → SNS | `OutboxProcessor` reads attribute → `SnsEventPublisher` sets MessageAttribute |
| SNS → SQS → Handler | `SqsEventConsumer` reads MessageAttribute → `LogContext.PushProperty` |

---

*SmartCommerce — Week 3, Day 2*
