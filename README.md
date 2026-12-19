# Purchases API

REST API for products, people and purchases, built with .NET 6 in a layered architecture, with JWT authentication.

## Stack

- C# and .NET 6, ASP.NET Core Web API
- Entity Framework Core with SQL Server
- JWT bearer authentication
- FluentValidation and AutoMapper
- Swagger

## Architecture

```
ApiCompras.Api           controllers and authentication
ApiCompras.Application   services, DTOs, validation and mapping
ApiCompras.Domain        entities and repository contracts
ApiCompras.Infra.Data    EF Core context and repositories
ApiCompras.Infra.IoC     dependency injection
```

## Endpoints

| Route | Description |
|---|---|
| POST /v1/user/token | Sign in and get a JWT |
| /v1/produto | Product CRUD |
| /v1/person | People CRUD |
| /v1/person-image | Upload a person's image by URL or Base64 |
| /v1/purchase | Purchase CRUD, with a paged list at /v1/purchase/paged |

## How to run

1. Set `ConnectionStrings:DefaultConnection` in `ApiCompras.Api/appsettings.json`.
2. Create the database and start the API:

```bash
dotnet ef migrations add Initial --project ApiCompras.infra.Data --startup-project ApiCompras.Api
dotnet ef database update --project ApiCompras.infra.Data --startup-project ApiCompras.Api
dotnet run --project ApiCompras.Api
```

Swagger is available at `https://localhost:7099/swagger`.
