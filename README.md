# Book Catalog API

A layered REST API for a library's book catalog, built with **ASP.NET Core Minimal APIs on .NET 10**.
It started with in-memory storage and was migrated to **EF Core + SQL Server** with database-level integrity rules.

![.NET 10](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-14-239120?logo=csharp&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-EF%20Core-CC2927?logo=microsoftsqlserver&logoColor=white)
![Tests](https://img.shields.io/badge/tests-xUnit-5C2D91)

---

## ✨ Highlights

- **Layered architecture:** `Domain` → `Infrastructure` → `Api`, enforced by project references (the domain has zero external dependencies)
- **EF Core + SQL Server:** 4-entity relational model (`Book`, `Author`, `Member`, `Loan`) configured with the Fluent API:
  - unique ISBN index
  - check constraints on publication year and price
  - `Restrict` delete behaviour on relationships
  - **filtered unique index:** a book can have only one open (unreturned) loan at a time
- **Validation:** FluentValidation request validators
- **Error handling:** centralized RFC 7807 `ProblemDetails` via `IExceptionHandler`, so no stack traces leak to clients
- **Querying:** search, year filter and pagination through a typed `PagedResponse<T>`
- **API docs:** OpenAPI with Scalar and Swagger UI
- **Tests:** xUnit, NSubstitute and FluentAssertions covering service logic, validator edge cases and the exception handler

---

## 🗂️ Project structure

```text
BookCatalog/
├── src/
│   ├── BookCatalog.Domain/          # Entities, repository contracts, query models (no dependencies)
│   ├── BookCatalog.Infrastructure/  # EF Core DbContext, configurations, migrations, repositories
│   └── BookCatalog.Api/             # Minimal API endpoints, DTOs, validators, exception handler
├── tests/
│   └── BookCatalog.UnitTests/       # Services, validators, error pipeline
└── DESIGN_NOTE.md                   # Architecture decisions and trade-offs
```

---

## 🚀 Getting started

### Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- SQL Server. The quickest way is Docker:

```bash
docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=Your_password123" \
  -p 1433:1433 -d mcr.microsoft.com/mssql/server:2022-latest
```

The connection string lives in `src/BookCatalog.Api/appsettings.json`.

### Run

```bash
# 1. Create the database
dotnet ef database update --project src/BookCatalog.Infrastructure --startup-project src/BookCatalog.Api

# 2. Run the API
dotnet run --project src/BookCatalog.Api

# 3. Run the tests
dotnet test
```

### Interactive API docs

The port may differ, so check the console output:

- **Scalar:** `https://localhost:5191/scalar/v1`
- **Swagger UI:** `https://localhost:5191/swagger`

---

## 📡 Endpoints

| Method | Endpoint | Description | Status codes |
| :--- | :--- | :--- | :--- |
| `GET` | `/books?search=&year=&page=&pageSize=` | Paginated, filterable list | `200` |
| `GET` | `/books/{id}` | Book by id (GUID) | `200`, `404` |
| `POST` | `/books` | Create a book | `201`, `400` |
| `PUT` | `/books/{id}` | Update a book | `204`, `400`, `404` |
| `DELETE` | `/books/{id}` | Delete a book | `204`, `404` |

---

## 📝 Design notes

See [DESIGN_NOTE.md](DESIGN_NOTE.md) for architecture decisions, trade-offs and lessons learned.
