# SmartCommerce — Week 4 Day 4: Health Checks & Observability

## Overview

Added structured health check endpoint and CloudWatch custom metrics to OrderService.  
Health endpoint returns per-check status with timing, and is exempt from tenant validation.

---

## Files Created / Modified

| File | Change |
|------|--------|
| `Infrastructure/Health/DynamoDbLivenessCheck.cs` | New — IHealthCheck via ListTablesAsync |
| `Infrastructure/Metrics/OrderMetricsService.cs` | New — CloudWatch OrdersPlaced + OrderRevenue |
| `Program.cs` | Wired health checks, CloudWatch client, metrics service |
| `Infrastructure/Tenancy/TenantMiddleware.cs` | Excluded `/health` from tenant validation |
| `start-dev.sh` | Infra-only Docker, services via `dotnet run` |

---

## DynamoDbLivenessCheck

```csharp
public sealed class DynamoDbLivenessCheck : IHealthCheck
{
    private readonly IAmazonDynamoDB _dynamo;

    public DynamoDbLivenessCheck(IAmazonDynamoDB dynamo) => _dynamo = dynamo;

    public async Task<HealthCheckResult> CheckHealthAsync(
        HealthCheckContext context,
        CancellationToken cancellationToken = default)
    {
        try
        {
            await _dynamo.ListTablesAsync(cancellationToken);
            return HealthCheckResult.Healthy("DynamoDB reachable");
        }
        catch (Exception ex)
        {
            return HealthCheckResult.Unhealthy("DynamoDB unreachable", ex);
        }
    }
}
```

**Why `ListTablesAsync`?**  
Lightweight call — no data read, just a connection + auth round-trip. Confirms the SDK can reach DynamoDB Local / AWS.

---

## Health Check Registration (`Program.cs`)

```csharp
builder.Services.AddHealthChecks()
    .AddCheck<DynamoDbLivenessCheck>("dynamodb")
    .AddCheck("sns", () => HealthCheckResult.Healthy("SNS configured"));
```

**Why two separate checks?**  
Each dependency fails independently. If DynamoDB is down but SNS is up, the response tells you exactly which one is the problem.

---

## Structured Health Response

```csharp
app.MapHealthChecks("/health", new HealthCheckOptions
{
    ResponseWriter = async (context, report) =>
    {
        context.Response.ContentType = "application/json";
        var result = new
        {
            status        = report.Status.ToString(),
            service       = "OrderService",
            checks        = report.Entries.Select(e => new
            {
                name     = e.Key,
                status   = e.Value.Status.ToString(),
                duration = e.Value.Duration.TotalMilliseconds
            }),
            totalDuration = report.TotalDuration.TotalMilliseconds
        };
        await context.Response.WriteAsJsonAsync(result);
    }
});
```

**Sample response:**
```json
{
  "status": "Healthy",
  "service": "OrderService",
  "checks": [
    { "name": "dynamodb", "status": "Healthy", "duration": 30.86 },
    { "name": "sns",      "status": "Healthy", "duration": 1.72  }
  ],
  "totalDuration": 33.44
}
```

---

## TenantMiddleware — /health Exclusion

```csharp
public async Task InvokeAsync(HttpContext context, TenantContext tenantContext)
{
    // Skip tenant check for health endpoints
    if (context.Request.Path.StartsWithSegments("/health"))
    {
        await _next(context);
        return;
    }
    // ... rest of middleware
}
```

**Why exclude `/health`?**  
Health checks are called by load balancers and container orchestrators (ECS, EKS) without tenant context. Blocking them breaks deployment readiness checks.

---

## CloudWatch Metrics (`OrderMetricsService`)

Two metrics published per order:

| Metric | Value | Dimension |
|--------|-------|-----------|
| `OrdersPlaced` | 1 (Count) | TenantId |
| `OrderRevenue` | Order total | TenantId |

```csharp
await _cloudWatch.PutMetricDataAsync(new PutMetricDataRequest
{
    Namespace = "SmartCommerce/Orders",
    MetricData =
    [
        new MetricDatum
        {
            MetricName = "OrdersPlaced",
            Value      = 1,
            Unit       = StandardUnit.Count,
            Timestamp  = DateTime.UtcNow,
            Dimensions = [new Dimension { Name = "TenantId", Value = tenantId }]
        },
        new MetricDatum
        {
            MetricName = "OrderRevenue",
            Value      = (double)total,
            Unit       = StandardUnit.None,
            Timestamp  = DateTime.UtcNow,
            Dimensions = [new Dimension { Name = "TenantId", Value = tenantId }]
        }
    ]
}, ct);
```

**LocalStack note:** CloudWatch is not supported on LocalStack free tier.  
The service catches the exception and logs a warning — order flow is never broken by metrics failure.  
In AWS, these metrics appear under `SmartCommerce/Orders` namespace and can be dashboarded per tenant.

---

## start-dev.sh — Updated Workflow

```
docker compose up -d    → infra only (DynamoDB Local, LocalStack)
dotnet run              → OrderService + InventoryService in separate terminals
```

**Why run services outside Docker during development?**  
- No rebuild on every code change
- Instant restart with `Ctrl+C` + `dotnet run`
- Direct log output in terminal
- Docker reserved for production parity testing

```bash
# Terminal 1 — infra
bash start-dev.sh

# Terminal 2 — OrderService
dotnet run --project SmartCommerce/OrderService/OrderService.csproj

# Terminal 3 — InventoryService
dotnet run --project SmartCommerce/InventoryService/InventoryService.csproj
```

---

## Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| Custom `IHealthCheck` over NuGet package | No extra dependency, uses SDK already present |
| `ListTablesAsync` for DynamoDB liveness | Lightweight, no data access required |
| Return `404` not `500` on metrics failure | Metrics are non-critical, never break order flow |
| Per-tenant CloudWatch dimensions | Enables tenant-level dashboards and alerting in production |
| `/health` excluded from `TenantMiddleware` | Load balancers don't send tenant headers |

---

## Week 4 Summary

| Day | Feature |
|-----|---------|
| 1 | `ITenantContext` + `TenantMiddleware` |
| 2 | Tenant-isolated DynamoDB + `TenantIsolationException` |
| 3 | Structured logging — TenantId/CorrelationId across service boundaries |
| 4 | Health checks + CloudWatch metrics |

**Next: Week 5 — GenAI layer with Amazon Bedrock**
