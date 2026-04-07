# Docker Guide — SmartCommerce

## Overview
Two files work together to run SmartCommerce locally:
- **Dockerfile** — recipe to build a single container image
- **docker-compose.yml** — orchestrates multiple containers together

---

## Dockerfile — What Each Section Does

### Multi-Stage Build
```dockerfile
# Stage 1 — Build (700MB SDK image)
FROM mcr.microsoft.com/dotnet/sdk:10.0-preview AS build
# Compiles the code, restores packages

# Stage 2 — Runtime (200MB image)
FROM mcr.microsoft.com/dotnet/aspnet:10.0-preview AS runtime
# Only runs the compiled output — no compiler, no source code
Ships only the compiled output to production — smaller, faster, more secure.

Step 1. FROM Base  #image to start from
Step 2. WORKDIR  #Set working directory
Step 3. COPY *.csproj #Copy project files first
Step 4. RUN dotnet restore  #Download NuGet packages (cached)
Step 5. COPY . .  #Copy source code
Step 6. RUN dotnet publish #Compile and publish
Step 7. EXPOSE #Document the port
Step 8. ENTRYPOINT #Command to run on start

The Multi-Stage Build — Why It Matters
Stage 1 (build)          Stage 2 (runtime)
┌─────────────────┐      ┌─────────────────┐
│ sdk:10.0           │      │ aspnet:10.0     │
│ 700MB              │  →   │ 200MB           │
│ Has compiler       │      │ Runtime only    │
│ Has dotnet CLI     │      │ Your app DLL    │
│ Source code        │      │ Nothing else    │
└─────────────────┘      └─────────────────┘
     builds here              runs here

docker-compose.yml — What Each Section Does
Ports
ports:
  - "5001:8080"   # HOST:CONTAINER
Left side = port on YOUR machine
Right side = port INSIDE the container
depends_on
depends_on:
  dynamodb-local:
    condition: service_healthy
OrderService waits for DynamoDB to pass health check before starting.
Networks
networks:
  smartcommerce-net:
    driver: bridge
All containers share a private network. They talk to each other
using service names as hostnames e.g. http://dynamodb-local:8000
