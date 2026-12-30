# Bookstore API

ASP.NET Core 9 Web API for a bookstore: books, orders, users and login.

## What is in it

- Books, orders, users and registration over EF Core and SQL Server
- A repository per entity behind its own interface
- JWT bearer authentication, with passwords hashed by BCrypt
- Redis caching on reads
- Swagger UI for trying the endpoints

Controllers: `BookControllers`, `OrdersController`, `UsersController`, `LoginController`, `RigstrationController`.

## Run it

```
dotnet restore
dotnet ef database update --project BookSTOER
dotnet run --project BookSTOER
```

Swagger is at `/swagger`.

Set the `DefaultConnection` connection string and the `jwt` section in `BookSTOER/appsettings.json` before running.
