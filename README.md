Book Catalog API
A layered REST API for a library's book catalog, built with ASP.NET Core Minimal APIs on
.NET 10. It started with in-memory storage and was migrated to EF Core + SQL Server
with database-level integrity rules.
Highlights
Layered architecture: Domain → Infrastructure → Api, enforced by project references
(the domain has zero external dependencies)
EF Core + SQL Server: 4-entity relational model (Book, Author, Member, Loan) configured
with the Fluent API:
unique ISBN index
check constraints on publication year and price
Restrict delete behaviour on relationships
filtered unique index: a book can have only one open (unreturned) loan at a time
Validation: FluentValidation request validators
Error handling: centralized RFC 7807 ProblemDetails via IExceptionHandler, so no stack
traces leak to clients
Querying: search, year filter and pagination through a typed PagedResponse<T>
API docs: OpenAPI with Scalar and Swagger UI
Tests: xUnit, NSubstitute and FluentAssertions covering service logic, validator edge
cases and the exception handler
Project structure
BookCatalog/
├── src/
│   ├── BookCatalog.Domain/          # Entities, repository contracts, query models (no dependencies)
│   ├── BookCatalog.Infrastructure/  # EF Core DbContext, configurations, migrations, repositories
│   └── BookCatalog.Api/             # Minimal API endpoints, DTOs, validators, exception handler
├── tests/
│   └── BookCatalog.UnitTests/       # Services, validators, error pipeline
└── DESIGN_NOTE.md                   # Architecture decisions and trade-offs
​
Getting started
Prerequisites: .NET 10 SDK and SQL Server.
The quickest way to get SQL Server is Docker:
docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=Your_password123" \
  -p 1433:1433 -d mcr.microsoft.com/mssql/server:2022-latest
​
The connection string lives in src/BookCatalog.Api/appsettings.json.
# create the database
dotnet ef database update --project src/BookCatalog.Infrastructure --startup-project src/BookCatalog.Api

# run the API
dotnet run --project src/BookCatalog.Api

# run the tests
dotnet test
​
Interactive docs (the port may differ, check the console output):
Scalar: https://localhost:5191/scalar/v1
Swagger UI: https://localhost:5191/swagger
Endpoints
Method
Endpoint
Description
Status codes
GET
/books?search=&year=&page=&pageSize=
Paginated, filterable list
200
GET
/books/{id}
Book by id (GUID)
200, 404
POST
/books
Create a book
201, 400
PUT
/books/{id}
Update a book
204, 400, 404
DELETE
/books/{id}
Delete a book
204, 404
See DESIGN_NOTE.md for architecture decisions, trade-offs and lessons learned.
