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
```

## docker-compose.yml — What Each Section Does
```dockerfile
version: '3.8'   # docker-compose file format version
services:         # define each container here
order-service:                  # name you give this container
    build:
      context: .                  # look for Dockerfile starting HERE
      dockerfile: OrderService/Dockerfile   # which Dockerfile to use
    container_name: smartcommerce-order     # friendly name in docker ps
    ports:
      - "5001:8080"               # HOST:CONTAINER
                                  # your laptop:5001 → container:8080
environment:                  # inject config as env variables
      - ASPNETCORE_ENVIRONMENT=Development
      - AWS__ServiceURL=http://dynamodb-local:8000
      # Notice: "dynamodb-local" is the SERVICE NAME below
      # Docker resolves this automatically — like a hostname
depends_on:
      dynamodb-local:
        condition: service_healthy   # wait until DynamoDB passes health check
                                     # before starting OrderService
dynamodb-local:                 # second container
    image: amazon/dynamodb-local  # use this pre-built image (no Dockerfile needed)
    ports:
      - "8000:8000"
    command: ["-jar", "DynamoDBLocal.jar", "-sharedDb", "-inMemory"]
    #                                        ↑              ↑
    #                               one shared DB      store in RAM
    #                               file for all       (resets on restart)
    #                               containers
healthcheck:                  # how to know if DynamoDB is ready
      test: ["CMD-SHELL", "curl -f http://localhost:8000/shell || exit 1"]
      interval: 5s                # check every 5 seconds
      timeout: 3s                 # fail if no response in 3 seconds
      retries: 5                  # try 5 times before giving up
dynamodb-admin:                 # visual UI for DynamoDB
    image: aaronshaf/dynamodb-admin
    ports:
      - "8001:8001"
    environment:
      - DYNAMO_ENDPOINT=http://dynamodb-local:8000
      # again using service name "dynamodb-local" as hostname
networks:
  smartcommerce-net:
    driver: bridge                # all services share this private network
                                  # they can talk to each other by service name
                                  # but are isolated from outside