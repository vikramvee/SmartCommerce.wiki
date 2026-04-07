# 1. Start from Microsoft's official .NET 10 image
# Like saying "start with a clean Windows Server that has .NET pre-installed"
FROM mcr.microsoft.com/dotnet/sdk:10.0-preview AS build
# 2. Set working directory inside the container
# Like doing: mkdir /src && cd /src
WORKDIR /src
# 3. Copy ONLY the .csproj files first
# Why? Docker caches each step. If only code changes (not packages),
# Docker skips the restore step → much faster builds
COPY ["OrderService/OrderService.csproj", "OrderService/"]
COPY ["SmartCommerce.Contracts/SmartCommerce.Contracts.csproj", "SmartCommerce.Contracts/"]
# 4. Download all NuGet packages
# This step is CACHED unless .csproj files change
RUN dotnet restore "OrderService/OrderService.csproj"
# 5. Now copy ALL your source code
# Separated from step 3 intentionally — code changes more often than packages
COPY . .
# 6. Build and publish a release version
# Output goes to /app/publish folder
RUN dotnet publish "OrderService/OrderService.csproj" \
    -c Release -o /app/publish
# 7. Switch to a SMALLER base image for running
# sdk image = 700MB (has compiler, tools)
# aspnet image = 200MB (just the runtime)
# This is called a multi-stage build — keeps your final image small
FROM mcr.microsoft.com/dotnet/aspnet:10.0-preview AS runtime
WORKDIR /app
# 8. Copy compiled output from build stage into runtime stage
COPY --from=build /app/publish .
# 9. Tell Docker which port your app listens on (documentation only)
EXPOSE 8080
# 10. Command to run when container starts
ENTRYPOINT ["dotnet", "OrderService.dll"]
