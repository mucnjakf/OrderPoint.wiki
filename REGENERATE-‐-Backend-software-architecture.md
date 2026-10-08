## Solution structure
```
OrderPoint/
├── OrderPoint.slnx                        # Solution file
├── host/
│   ├── OrderPoint.AppHost/                # .NET Aspire orchestration host
│   └── OrderPoint.ServiceDefaults/        # Shared Aspire service defaults
│
└── src/
    ├── OrderPoint.Api/                    # Presentation layer (Minimal API)
    ├── OrderPoint.Application/            # Application layer (CQRS, DTOs)
    ├── OrderPoint.Domain/                 # Domain layer (Entities, rules)
    └── OrderPoint.Infrastructure/         # Infrastructure layer (EF Core, DB)
```

## Architectural style
OrderPoint follows **Clean Architecture** and **Domain-Driven Design**. The core principle is that:
- Domain has zero external dependencies - it is the innermost layer.
- Application depends only on Domain (defines repository interfaces, orchestrates use-cases).
- Infrastructure depends on Application (implements the repository interfaces, implements third party services).
- API depends on Application (sends commands/queries via MediatR) and Infrastructure (registered via DI).

This makes domain logic completely isolated, independently testable, and free from framework coupling.

<img width="711" height="771" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/7465a7f0-465e-4429-ad63-804ed72a27db" />

## Layer breakdown

### Domain layer - `OrderPoint.Domain`
The heart of the system. Contains all business rules and domain concepts. Has no dependency on any framework.

| Folder         | Contents |
|----------------|---------- |
| `Entities/`    | Domain entities |
| `Enumerations/` | Domain enumerations |
| `Errors/`      | Static error factories per aggregate |
| `Outcomes/`    | Result pattern |

**Key design choices:**
- All entities have **private constructors** and expose a static `Create(...)` factory method.
- Constructors are called only from factories, keeping the entity in a valid state from birth.
- All mutation methods return `Result` or `Result<T>`, indicating success or failure.
- Collections are exposed as `IReadOnlyList<T>` - internal backing lists are `private readonly`.
- IDs are **UUIDv7** (`Guid.CreateVersion7()`), which are time-sortable and database index-friendly.

### Application layer - `OrderPoint.Application`
Orchestrates use-cases. No EF Core, no HTTP, no framework details.

| Folder       | Contents |
|--------------|----------|
| `Commands/`  | CQRS command records + their handlers (per aggregate) |
| `Queries/`   | CQRS query records + their handlers (per aggregate) |
| `Mediator/`  | Mediator pattern |
| `Data/`      | Repository interfaces |
| `Dtos/`      | Response DTO records |
| `Dtos/Mappers/` | Static extension mappers |
| `Dtos/Pagination/` | Pagination support |

**Key design choices:**
- All command and query handler types are `internal` - only command and query records are `public`.

### Infrastructure layer - `OrderPoint.Infrastructure`
Implements application interfaces using ORM and database, and implements third party services.

| Folder                        | Contents |
|-------------------------------|----------|
| `EfCore/`                     | Database context |
| `EfCore/Repositories/`        | Concrete repositories |
| `EfCore/EntityTypeConfiguration/` | Fluent API configurations per entity |
| `EfCore/Migrations/`          | EF Core migration history |

**Key design choices:**
- Migrations are applied automatically at startup via `app.ApplyMigrations()`.

### API layer - `OrderPoint.Api`
Handles HTTP concerns. Uses **ASP.NET Core Minimal APIs**.

| Folder          | Contents |
|-----------------|----------|
| `Endpoints/`    | One class per endpoint, grouped by aggregate |
| `Exceptions/`   | Exception handlers |
| `Extensions/`   | Endpoint extensions (auto-discovery), Result extensions (Result to ProblemDetails), Database extensions (migration helper), etc. |
| `Program.cs`    | Application bootstrap |

### Host - Aspire
**`Codex.AppHost`** - .NET Aspire orchestration host. Declares and connects all infrastructure resources.

**`Codex.ServiceDefaults`** - Shared Aspire defaults injected into every service:
- OpenTelemetry (traces, metrics, logs)
- Service Discovery
- HTTP resilience (standard resilience pipeline)
- Health checks - `/health`, `/alive`

## Patterns and techniques

### Result Pattern

A custom Railway-Oriented Programming.

```
Result
  ├── IsSuccess: bool
  ├── IsFailure: bool
  └── Error: Error (code, description, ErrorType)
```

**Error types:**
| `ErrorType`         | HTTP Mapping        |
|---------------------|---------------------|
| `Failure`           | 500 Internal Server Error |
| `RequestValidation` | 400 Bad Request     |
| `Validation`        | 400 Bad Request     |
| `NotFound`          | 404 Not Found       |
| `Conflict`          | 409 Conflict        |

The `ResultExtensions.ToProblemDetails()` method converts any failing `Result` into an RFC 7807-compliant `ProblemDetails` response.

### CQRS with MediatR

Commands and queries are separated from the beginning:

```
ICommand            - IRequest<Result>
ICommand<TResponse> - IRequest<Result<TResponse>>
IQuery<TResponse>   - IRequest<Result<TResponse>>
```

Each has a corresponding handler interface that wraps MediatR's `IRequestHandler`:

```
ICommandHandler<TCommand>            - IRequestHandler<TCommand, Result>
ICommandHandler<TCommand, TResponse> - IRequestHandler<TCommand, Result<TResponse>>
IQueryHandler<TQuery, TResponse>     - IRequestHandler<TQuery, Result<TResponse>>
```

All commands and queries are **records** — immutable, value-equality by default.

Commands and queries are dispatched from its endpoint via `ISender.Send(...)`. MediatR is registered in `ApplicationModule` and auto-discovers all handlers via assembly scanning.

### Repository & Unit of Work

The Application layer defines repository interfaces.

```
IBaseRepository (marker)
  ├── IOrderRepository
  └── IUserRepository

IUnitOfWork
  └── SaveChangesAsync(CancellationToken): Task<int>
```

Infrastructure provides EF Core implementations. `ApplicationDbContext` implements `IUnitOfWork` directly.

All repositories are registered as **scoped** services. The Unit of Work is committed explicitly after all repository mutations in a handler.

### Minimal API endpoints
Each endpoint implements the `IEndpoint` interface:
```csharp
internal interface IEndpoint
{
    void MapEndpoint(IEndpointRouteBuilder app);
}
```

`EndpointExtensions` auto-discovers all `IEndpoint` implementations in the executing assembly via reflection and registers them, then maps them during startup. This keeps `Program.cs` clean and makes each endpoint fully self-contained.

Each endpoint class typically contains:
- `Request` record
- `Response` record
- `MapEndpoint(...)` method
- `Handler(...)` static method
- `RequestValidator` inner class (FluentValidation)

### Request validation
`FluentValidation` is used for HTTP request validation. Each endpoint defines its own `RequestValidator : AbstractValidator<Request>` as a nested class.

Validators are registered automatically via `AddValidatorsFromAssemblyContaining<Program>()`.

In handlers, `validator.ValidateAndThrowAsync(...)` throws a `ValidationException` on failure, which is caught by `RequestValidationExceptionHandler` and transformed into a `400 Bad Request` ProblemDetails response.

### Error handling
Two exception handlers are registered in order:

| Handler | Catches | Returns |
|---------|---------|---------|
| `RequestValidationExceptionHandler` | `FluentValidation.ValidationException` | `400 Bad Request` with error details |
| `GlobalExceptionHandler` | Any unhandled `Exception` | `500 Internal Server Error` |

Both use `IProblemDetailsService` to write RFC 7807-compliant JSON responses.

Domain-level failures (from `Result.IsFailure`) are converted at the endpoint level via `result.ToProblemDetails()` - no exceptions involved.

### DTOs and Mappers
DTOs are **records** defined. They are used as output models for queries and command responses - never directly exposed as entity types.

Mapping from entity to DTO is done via **static extension methods**:

```csharp
// OrderMapper.cs
extension(Order order)
{
    internal OrderDto ToOrderDto() => new(...);
}
```

This keeps mapping logic co-located with each type, without external mapping libraries.

### Pagination
Paginated list responses use `PaginationDto<T>`:

```
PaginationDto<T>
  ├── Items: IReadOnlyList<T>
  ├── PageNumber: int
  ├── PageSize: int
  ├── TotalCount: int
  ├── TotalPages: int (computed)
  ├── HasPreviousPage: bool (computed)
  └── HasNextPage: bool (computed)
```

### Module registration pattern
Instead of deeply nested DI registration in `Program.cs`, each layer exposes a static extension method on `IServiceCollection`:

```csharp
services.AddApplicationModule(configuration);    // Registers MediatR
services.AddInfrastructureModule(configuration); // Registers EF Core + Repositories
```

This keeps bootstrap code clean and each layer responsible for registering its own services.

## Conventions & design decisions

| Convention | Details |
|------------|---------|
| **Sealed classes** | Virtually all concrete types are `sealed` to prevent unintended inheritance |
| **Private constructors** | Entities use private constructors; creation flows through static `Create(...)` factory methods |
| **Records for immutable data** | Commands, queries, DTOs, and domain events are C# `record` types |
| **Internal by default** | Handlers, mappers, validators, and repository implementations are `internal`; public API surface is minimal |
| **IReadOnlyList for collections** | Entity collections are exposed as `IReadOnlyList<T>` — no external mutation |
| **Result instead of exceptions** | All expected failures are represented as `Result.Failure(error)`, not exceptions |
| **UUIDv7 IDs** | Time-sortable, application-generated GUIDs — no round-trips to DB for ID generation |
| **Module pattern** | Each layer owns its own DI registration via extension methods |
| **Extension-based mappers** | Extension blocks for mapping instead of AutoMapper or Mapster |