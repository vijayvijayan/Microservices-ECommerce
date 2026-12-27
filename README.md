# Microservices E-Commerce (.NET 9)

A learning project: an online shop split into six ASP.NET Core Web API services with an ASP.NET Core web front end.

## Services

| Project | Responsibility |
|---|---|
| `Shop.Services.AuthAPI` | Registration, login, roles, JWT (ASP.NET Core Identity) |
| `Shop.Services.ProductAPI` | Product catalogue (changes restricted to admins) |
| `Shop.Services.CouponAPI` | Discount coupons, synced with Stripe |
| `Shop.Services.ShoppingCartAPI` | Shopping cart |
| `Shop.Services.OrderAPI` | Orders and payment with Stripe Checkout |
| `Shop.Services.EmailAPI` | Consumes messages from Azure Service Bus |
| `Shop.MessageBus` | Shared library for publishing to Azure Service Bus |
| `Shop.Web` | Web front end that calls the APIs |

## Tech stack

C#, .NET 9, ASP.NET Core Web API, Entity Framework Core, SQL Server, AutoMapper, JWT, Stripe, Azure Service Bus, Swagger

## Getting started

### Requirements

- .NET 9 SDK
- SQL Server
- A Stripe account (test mode)
- An Azure Service Bus namespace with a queue named `emailshoppingcart`

### Configuration

Set these values for each service (for example with `dotnet user-secrets` or in `appsettings.Development.json`, without committing them):

- `ConnectionStrings:DefaultDbConnection`
- `ApiSettings:Secret` (the same value in all services that validate tokens)
- `Stripe:SecretKey` (CouponAPI and OrderAPI)
- `ServiceBusConnectionString` (EmailAPI)
- The connection string in `Shop.MessageBus/MessageBus.cs`

### Run

Open `Shop.sln` in Visual Studio, set the APIs and `Shop.Web` as startup projects, and run. Most services apply their database migrations on startup. For the others, run `dotnet ef database update`.

| Service | Local URL |
|---|---|
| ProductAPI | https://localhost:7000 |
| CouponAPI | https://localhost:7001 |
| AuthAPI | https://localhost:7002 |
| ShoppingCartAPI | https://localhost:7003 |
| OrderAPI | https://localhost:7004 |
| Shop.Web | https://localhost:7181 |

## Planned improvements

- Unit tests
- Docker support
- Move the Service Bus connection string into configuration
