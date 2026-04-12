# SmartCommerce API Testing Guide

> **Wiki Note | SmartCommerce Project | Week 2**  
> Tags: `API` `Testing` `curl` `DynamoDB Admin`

---

## Prerequisites

Make sure the dev environment is running before testing:

```bash
cd /workspaces/SmartCommerce/SmartCommerce
bash scripts/start-dev.sh
dotnet run --project OrderService
```

> **Note:** App runs on port **5201** in Codespaces (check the Ports tab in VS Code for the forwarded URL).

---

## DynamoDB Admin UI

Visual browser for inspecting table data:

```
http://localhost:8001
```

Open via the **Ports tab** in VS Code → click 🌐 next to port 8001.

---

## Health Check

Verify the service is up:

```bash
curl http://localhost:5201/api/orders/health-check
```

Expected response:
```json
{
  "service": "OrderService",
  "status": "Healthy",
  "time": "2026-04-12T00:00:00Z"
}
```

---

## Place an Order

```bash
curl -X POST http://localhost:5201/api/orders \
  -H "Content-Type: application/json" \
  -H "X-Tenant-Id: tenant-alpha" \
  -d '{
    "customerId": "customer-001",
    "items": [
      {
        "productId": "prod-001",
        "productName": "Widget Pro",
        "quantity": 2,
        "unitPrice": 49.99
      }
    ]
  }'
```

Expected response `201 Created`:
```json
{
  "orderId": "<guid>",
  "tenantId": "tenant-alpha",
  "total": 99.98,
  "status": "Pending"
}
```

---

## Test Validation — Empty Items

Should return `400 Bad Request`:

```bash
curl -X POST http://localhost:5201/api/orders \
  -H "Content-Type: application/json" \
  -H "X-Tenant-Id: tenant-alpha" \
  -d '{
    "customerId": "customer-001",
    "items": []
  }'
```

---

## Test Validation — Invalid Unit Price

Should return `400 Bad Request`:

```bash
curl -X POST http://localhost:5201/api/orders \
  -H "Content-Type: application/json" \
  -H "X-Tenant-Id: tenant-alpha" \
  -d '{
    "customerId": "customer-001",
    "items": [
      {
        "productId": "prod-001",
        "productName": "Widget Pro",
        "quantity": 1,
        "unitPrice": -10
      }
    ]
  }'
```

---

## Test Multi-Tenant Isolation

Place an order for a different tenant:

```bash
curl -X POST http://localhost:5201/api/orders \
  -H "Content-Type: application/json" \
  -H "X-Tenant-Id: tenant-beta" \
  -d '{
    "customerId": "customer-002",
    "items": [
      {
        "productId": "prod-002",
        "productName": "Gadget Plus",
        "quantity": 1,
        "unitPrice": 299.99
      }
    ]
  }'
```

Then verify in DynamoDB Admin that:
- `tenant-alpha` orders only show under `PK: TENANT#tenant-alpha`
- `tenant-beta` orders only show under `PK: TENANT#tenant-beta`

---

## Verify Outbox Entry

After placing any order, switch to the `SmartCommerce_Outbox` table in DynamoDB Admin and confirm:

| Field | Expected Value |
|---|---|
| `PK` | `OUTBOX#UNPUBLISHED` |
| `EventType` | `order.placed` |
| `TenantId` | matches the tenant from the request |
| `ProcessedAt` | empty (not yet published to SNS) |

---

## Swagger UI

Full interactive API docs available at:

```
http://localhost:5201
```

> Swagger is served at the root in Development mode.

---

*SmartCommerce Project Wiki — Updated Week 2, Step 4*
