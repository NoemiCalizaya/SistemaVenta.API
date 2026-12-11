# SistemaVenta.API — Sales System REST API

REST API for a point-of-sale system: users and roles, product catalogue, categories, sales registration, sales history, reports and a dashboard summary. It is the backend for the Angular front end in [AppSistemaVenta](https://github.com/NoemiCalizaya/AppSistemaVenta).

**Stack:** C# · ASP.NET Core 8 · Entity Framework Core 8 (SQL Server) · AutoMapper · Swagger / OpenAPI · Docker

## Architecture

The solution is split into layers, each in its own project:

| Project | Responsibility |
|---|---|
| `SistemaVenta.API` | Controllers, CORS, Swagger, app startup |
| `SistemaVenta.BLL` (folder `SistemaVenta.DLL`) | Business logic services, each behind an interface (`Contrato/`) |
| `SistemaVenta.DAL` | `DbContext` and repositories (generic repository + sales repository) |
| `SistemaVenta.DTO` | Data transfer objects returned by the API |
| `SistemaVenta.Model` | EF Core entities |
| `SistemaVenta.IOC` | Dependency injection wiring (`InyectarDependencias`) |
| `SistemaVenta.Utility` | AutoMapper profile between entities and DTOs |

```
Controller → Service (BLL) → Repository (DAL) → EF Core → SQL Server
              ↕ AutoMapper (Model ⇄ DTO)
```

## Endpoints

All routes start with `/api/{controller}`.

| Resource | Method and route |
|---|---|
| Usuario | `GET Lista` · `POST IniciarSesion` · `POST Guardar` · `PUT Editar` · `DELETE Eliminar/{id}` |
| Product | `GET Lista` · `POST Guardar` · `PUT Editar` · `DELETE Eliminar/{id}` |
| Categoria | `GET Lista` |
| Rol | `GET Lista` |
| Menu | `GET Lista` |
| Venta | `POST Registrar` · `GET Historial` · `GET Reporte` |
| DashBoard | `GET Resumen` |

Every response is wrapped in a common `Response<T>` object (`SistemaVenta.API/Utility/Response.cs`).

## Run locally

Requirements: .NET 8 SDK and SQL Server with a database named `DBVENTA`.

1. Set the connection string `cadenaSQL` in `SistemaVenta.API/appsettings.json`.
2. Run the API:

```bash
dotnet restore
dotnet run --project SistemaVenta.API
```

3. In development, open Swagger UI at `/swagger` to try the endpoints.

### With Docker

```bash
docker build -t sistemaventa-api .
docker run -p 8080:8080 sistemaventa-api
```

The container listens on port 8080. Point the connection string to a SQL Server instance the container can reach.

## Author

Noemi Isabel Calizaya Uño — [GitHub](https://github.com/NoemiCalizaya) · [LinkedIn](https://www.linkedin.com/in/noemi-calizaya-642098406)
