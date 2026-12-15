# StockFlow API
Warehouse and stock management REST API built with C# and .NET 10.

> 🚧 Work in progress

## Planned features
- Products, warehouses and locations
- Batches with expiry dates and traceability
- Stock movements: receipts, issues and transfers (transactional)
- Stock per product, warehouse and batch, with low-stock alerts
- PDF reports

## Tech stack
C# · .NET 10 · ASP.NET Core Web API · SQL Server · EF Core · Dapper · xUnit · Docker · GitHub Actions

## Run locally
```
dotnet run --project src/StockFlow.Api --launch-profile https
```

## API documentation
The API is described with OpenAPI. In the Development environment, an interactive
Swagger UI is available to explore and try every endpoint:

- Swagger UI: https://localhost:7017/swagger
- OpenAPI document: https://localhost:7017/openapi/v1.json

Running the project from Visual Studio (F5) opens Swagger UI automatically.