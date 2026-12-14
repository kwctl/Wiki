# ADR.IAM.004 | Backend Integration and Public Interfaces

## Document Information

| Attribute | Value |
|---|---|
| ADR ID | ADR.IAM.004 |
| Module | Noctarch.Identity |
| Author | Kevin Weigel |
| Version | 1.0.0 |
| Status | Proposed |
| Created At | 2026-12-07 |
| Updated At | 2026-12-07 |

## 1. Context

Noctarch.Identity is developed as an independently maintained software module that provides identity and access management capabilities to the Noctarch Backend.

Although the module has its own repository, internal architecture, dependencies and release lifecycle, it requires a host application to execute its functionality and expose external interfaces.

The integration architecture must preserve module encapsulation, prevent unnecessary coupling and allow the backend to consume IAM capabilities without requiring knowledge of internal implementation details.

The selected integration approach must comply with the architectural boundaries defined in ADR.IAM.001, the authentication framework selection defined in ADR.IAM.002 and the persistence architecture defined in ADR.IAM.003.

## 2. Decision Drivers

- Independent module development and versioning.
- Explicit public integration contracts.
- Separation of hosting and domain responsibilities.
- Encapsulation of internal implementation details.
- Dependency inversion.
- Low integration and operational complexity.
- Avoidance of unnecessary network communication.
- Compatibility with ASP.NET Core Dependency Injection.
- Maintainability and testability.
- Compatibility with the single-instance backend architecture.

## 3. Considered Alternatives

### 3.1 Independently Hosted IAM Service

Noctarch.Identity is deployed as an independent service exposing its functionality through REST or gRPC interfaces.

The backend consumes the service through a dedicated client SDK.

Advantages:

- Independent deployment.
- Process-level isolation.
- Explicit network boundaries.
- Independent service lifecycle.

Disadvantages:

- Additional hosting and operational complexity.
- Network communication overhead.
- Additional service authentication requirements.
- Distributed failure scenarios.
- Increased integration and testing effort.

This alternative is not selected because independent IAM deployment and horizontal backend scaling are not current requirements.

### 3.2 Direct Backend Integration Without a Module Integration Layer

The backend directly references the internal IAM projects and registers all required services, repositories and framework dependencies.

Advantages:

- Simple initial integration.
- Direct access to implementation components.

Disadvantages:

- Tight coupling between the backend and IAM implementation.
- Exposure of internal module dependencies.
- Reduced encapsulation.
- Increased maintenance effort when internal components change.
- Integration responsibilities distributed across the host application.

This alternative is not selected.

### 3.3 In-Process Module Integration

Noctarch.Identity is distributed through NuGet and integrated into the backend through a dedicated Integration layer.

The Integration layer provides module registration functionality and encapsulates the composition of internal IAM components.

The backend consumes IAM functionality through explicitly defined public contracts.

Advantages:

- Independent module development and versioning.
- Explicit integration boundaries.
- Low runtime communication overhead.
- Centralized module registration.
- Reduced operational complexity.
- No additional network dependency.

Disadvantages:

- Shared process lifecycle.
- No process-level fault isolation.
- Module updates require a backend release and deployment.
- Compatibility between module versions must be maintained.

This alternative is selected.

## 4. Decision

### 4.1 Integration Architecture

Noctarch.Identity shall be integrated into the Noctarch Backend as an in-process software module.

The backend follows a Modular Monolith architecture in which independently maintained modules execute within a shared application process.

Noctarch.Identity shall not require:

- An independently hosted application.
- A dedicated HTTP server.
- A separate container.
- A dedicated dependency injection container.
- A remote client SDK for internal backend communication.

The module shall be consumed through versioned NuGet packages.

The exact package structure and distribution model are defined separately in ADR.IAM.005.

### 4.2 Architecture Overview

```mermaid
flowchart TB
    CLIENT[Noctarch Clients]

    subgraph HOST[Noctarch Backend Process]
        HTTP[ASP.NET Core HTTP Layer]
        ROOT[Composition Root]

        subgraph BACKEND[Noctarch Backend]
            BI[Backend Integration Layer]
            BA[Backend Application Components]
        end

        subgraph IAM[Noctarch.Identity Module]
            II[Identity Integration Layer]
            CONTRACTS[Public Application Contracts]
            APP[Application Layer]
            DOM[Domain Layer]
            INF[Infrastructure Layer]

            II -.->|Registers components| APP
            II -.->|Registers components| INF
            APP --> DOM
            INF --> APP
            INF --> DOM
            APP --> CONTRACTS
        end

        DI[Shared Dependency Injection Container]

        ROOT --> BI
        BI -->|Module registration| II

        II -.->|Service registrations| DI

        HTTP -->|Consumes| CONTRACTS
        BA -->|Consumes| CONTRACTS

        DI -.->|Resolves implementations| HTTP
        DI -.->|Resolves implementations| BA
    end

    DB[(PostgreSQL)]

    CLIENT -->|HTTPS| HTTP
    INF --> DB
```

The diagram represents logical integration responsibilities,
registration relationships and runtime consumption.

It does not represent an exhaustive compile-time dependency graph.

### 4.3 Backend Responsibilities

The Noctarch Backend is responsible for:

- Hosting the application process.
- Providing the ASP.NET Core HTTP server.
- Maintaining the root application configuration.
- Building the shared dependency injection container.
- Selecting and registering required modules.
- Exposing external HTTP endpoints.
- Configuring HTTP middleware.
- Integrating authentication and authorization middleware.
- Managing application startup and shutdown.
- Coordinating module initialization.
- Providing host-level logging and observability.
- Managing the application deployment lifecycle.

The backend shall not implement internal IAM domain logic or directly manipulate IAM persistence models.

### 4.4 IAM Integration Layer Responsibilities

The Noctarch.Identity Integration layer is responsible for composing the internal components required by the IAM module.

Its responsibilities include:

- Registering IAM application services.
- Registering Infrastructure implementations.
- Configuring IAM database contexts.
- Registering repository implementations.
- Registering the Unit of Work implementation.
- Configuring ASP.NET Core Identity dependencies.
- Configuring OpenIddict dependencies.
- Registering IAM background services.
- Binding and validating module-specific configuration.
- Providing explicit module registration entry points.

The Integration layer acts as a module-specific composition boundary.

It does not represent an additional runtime processing layer through which every IAM operation must pass.

The Integration layer shall not contain:

- Domain rules.
- Business use case implementations.
- Direct business data manipulation.
- HTTP endpoint implementations.
- An independently constructed root service provider.

### 4.5 Dependency Injection Strategy

The Noctarch Backend shall maintain one shared root dependency injection container.

Individual modules contribute their service registrations to the shared IServiceCollection before the root service provider is constructed.

The Integration layer itself is not injected into the dependency injection container.

Instead, the backend references the module and invokes its public registration functionality.

The IAM Integration layer shall expose a registration entry point through an IServiceCollection extension method.

The proposed registration method is:

```csharp
AddNoctarchIdentity()
```

The exact method signature remains an implementation detail.

#### 4.5.1 IAM Module Registration

The following example illustrates the registration approach:

```csharp
public static class DependencyInjection
{
    public static IServiceCollection AddNoctarchIdentity(
        this IServiceCollection services,
        IConfiguration configuration)
    {
        services.AddIdentityApplication();
        services.AddIdentityInfrastructure(configuration);

        return services;
    }
}
```

The internal registration methods encapsulate the registration of application services and Infrastructure components.

The example is illustrative and does not define the final implementation contract.

#### 4.5.2 Backend Module Registration

The Backend Integration layer invokes the registration entry points of the modules required by the backend.

```csharp
public static class DependencyInjection
{
    public static IServiceCollection AddNoctarchBackend(
        this IServiceCollection services,
        IConfiguration configuration)
    {
        services.AddNoctarchIdentity(configuration);

        return services;
    }
}
```

The Backend Integration layer delegates module-specific registration responsibilities to the corresponding module.

It shall not manually reproduce internal IAM service registrations.

#### 4.5.3 Composition Root

The backend composition root initiates application composition.

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddNoctarchBackend(
    builder.Configuration);

var app = builder.Build();

// Execute required initialization procedures.
// Configure authentication and authorization middleware.
// Map external HTTP endpoints.

app.Run();
```

The composition root owns the final construction of the service provider.

The IAM module shall not invoke BuildServiceProvider to construct an independent root container during service registration.

#### 4.5.4 Registration Sequence

```mermaid
sequenceDiagram
    participant H as Backend Composition Root
    participant B as Backend Integration
    participant I as Identity Integration
    participant S as IServiceCollection
    participant D as Service Provider

    H->>B: AddNoctarchBackend()
    B->>I: AddNoctarchIdentity()

    I->>S: Register application services
    I->>S: Register infrastructure components
    I->>S: Register persistence contexts
    I->>S: Register authentication frameworks
    I->>S: Register background services

    I-->>B: Return IServiceCollection
    B-->>H: Return IServiceCollection

    H->>D: Build application service provider
```

Module registration occurs during application composition,
before the backend starts processing incoming requests.

### 4.6 Service Lifetime Management

Service lifetimes shall be selected according to component responsibilities, state management and thread-safety requirements.

| Lifetime | Intended Usage |
|---|---|
| Scoped | Request-specific use cases, repositories, DbContexts and Unit of Work implementations. |
| Transient | Lightweight stateless components where appropriate. |
| Singleton | Thread-safe shared components that do not retain request-specific state. |
| Hosted Service | Background processing components such as the Outbox Processor. |

Scoped services shall not be directly retained by singleton components.

Background services requiring scoped dependencies shall create an explicit service scope for each appropriate processing operation.

EF Core DbContexts shall not be shared concurrently across unrelated operations.

Components participating in a shared database transaction must use compatible service scopes and transaction lifetimes.

The exact lifetime of each component shall be defined during detailed design and implementation.

### 4.7 Public Application Contracts

The backend shall consume IAM functionality through explicitly exposed application contracts.

These contracts represent the supported entry points into IAM use cases.

Public application contracts may include:

- Service interfaces.
- Commands.
- Queries.
- Request models.
- Response models.
- Application result types.
- Public identifiers and value representations.

Public contracts shall not expose internal persistence or framework implementation details.

Potential public service interfaces include:

| Interface | Responsibility |
|---|---|
| IRegistrationService | User registration. |
| IAuthenticationService | Application-level authentication operations. |
| IAuthorizationService | IAM domain authorization decisions. |
| IInitializationService | IAM initialization and system ownership establishment. |
| IUserManagementService | User management operations. |
| IOwnershipService | System ownership management. |
| ISessionService | Session management. |
| IEnvironmentService | Environment management. |
| IDeviceService | Device management. |

The listed interfaces are preliminary design candidates.

Their final names, responsibilities and signatures shall be derived from the IAM requirements and documented in the Low Level Design.

Naming conflicts with ASP.NET Core framework interfaces must be avoided.

### 4.8 Contract Encapsulation

Public application contracts shall remain independent of:

- EF Core DbContexts.
- Npgsql connections and transactions.
- Infrastructure repository implementations.
- ASP.NET Core Identity persistence models.
- OpenIddict persistence models.
- Internal database entities.
- HTTP-specific request and response types.

Internal Domain entities shall not be exposed as mutable integration contracts.

Where information must cross the module boundary,
explicit request and response models shall be preferred.

Only components intentionally designed for external consumption shall form part of the supported public module API.

The exact assembly structure and visibility restrictions are defined in ADR.IAM.005.

### 4.9 Runtime Dependency Injection

After application composition, backend components consume IAM functionality through constructor injection or other explicitly supported ASP.NET Core injection mechanisms.

The Integration layer is not involved in normal runtime use case execution.

The following example illustrates constructor injection:

```csharp
public sealed class RegistrationController : ControllerBase
{
    private readonly IRegistrationService _registrationService;

    public RegistrationController(
        IRegistrationService registrationService)
    {
        _registrationService = registrationService;
    }
}
```

The shared service provider resolves the registered implementation and its required dependencies.

```mermaid
sequenceDiagram
    participant C as Client
    participant H as Backend HTTP Endpoint
    participant D as Dependency Injection Container
    participant A as IAM Application Service
    participant R as IAM Repository
    participant P as PostgreSQL

    C->>H: Registration request

    Note over H,D: Request activation and dependency resolution

    D-->>H: Provide application service

    H->>A: Execute registration use case
    A->>R: Persist required domain state
    R->>P: Execute persistence operations
    P-->>R: Persistence result
    R-->>A: Operation result
    A-->>H: Application result
    H-->>C: HTTP response
```

The sequence illustrates the integration boundary rather than the complete registration workflow.

Transaction coordination and reliable email dispatch follow ADR.IAM.003.

### 4.10 HTTP and Protocol Integration

The ASP.NET Core HTTP Layer belongs to the backend host.

The backend is responsible for exposing IAM functionality to external clients through appropriate HTTP endpoints.

This includes:

- Registration endpoints.
- Account management endpoints.
- Authentication endpoints.
- OpenID Connect protocol endpoints.
- OAuth 2.0 protocol endpoints.
- Protected IAM resource endpoints.

The IAM module provides the underlying application functionality and required framework dependencies.

OpenIddict handles the supported authentication and authorization protocol operations.

The backend configures the required HTTP pipeline and protocol endpoint integration.

Framework-managed protocol operations may interact directly with their corresponding Infrastructure stores, as defined in ADR.IAM.001 and ADR.IAM.002.

Such interactions must not bypass IAM domain authorization rules or ownership invariants.

### 4.11 Cross-Module Communication

Other Noctarch modules may consume IAM functionality through its public application contracts.

Modules shall not directly access:

- IAM database tables.
- IAM DbContexts.
- Internal IAM repositories.
- IAM Infrastructure implementations.
- Internal IAM domain state.

A module requiring an IAM authorization decision shall invoke the corresponding public IAM contract.

```mermaid
flowchart LR
    subgraph CONSUMERS[Backend and Consumer Modules]
        BACKEND[Backend Application]
        APPROVAL[Approval Module]
        OTHER[Other Modules]
    end

    subgraph IAM[Noctarch.Identity]
        CONTRACT[Public Application Contracts]
        APP[Application Services]
        DOMAIN[Domain Model]
        INF[Infrastructure]
    end

    BACKEND --> CONTRACT
    APPROVAL --> CONTRACT
    OTHER --> CONTRACT

    CONTRACT -->|Runtime dispatch| APP
    APP --> DOMAIN
    APP -->|Output ports| INF
```

These are logical runtime interactions.

Compile-time dependencies shall continue to follow the dependency inversion rules defined in ADR.IAM.001.

Cross-module communication shall not require HTTP or gRPC when the participating components execute within the same backend process.

### 4.12 Module Configuration

The backend supplies the root application configuration.

Each module is responsible for interpreting and validating its own configuration.

IAM configuration may include:

- Database connection settings.
- Identity framework options.
- OpenIddict options.
- Email delivery settings.
- Outbox processing settings.
- Security-related configuration.
- Module initialization settings.

Strongly typed configuration objects shall be preferred where appropriate.

Invalid mandatory configuration must be detected during startup rather than deferred until the first affected request.

Sensitive configuration values shall not be exposed through logs or public application contracts.

The exact configuration schema and secret management strategy remain open design decisions.

### 4.13 Application Lifecycle Integration

The backend owns the application lifecycle.

The IAM module contributes the initialization and background processing functionality required for its operation.

The following lifecycle stages shall be distinguished:

1. Service registration.
2. Service provider construction.
3. Configuration validation and startup initialization.
4. Database migration.
5. Application readiness.
6. Runtime request and background processing.
7. Graceful application shutdown.

Required database migrations must complete successfully before IAM requests and outbox processing are permitted.

A failed mandatory initialization operation must prevent the backend from entering its ready state.

Application startup initialization must not be confused with IAM domain bootstrap.

IAM domain bootstrap establishes the initial system ownership state and is addressed separately in ADR.IAM.007.

### 4.14 Integration Boundaries

| Component | Responsibility |
|---|---|
| Backend Composition Root | Final application composition and lifecycle ownership. |
| Backend Integration Layer | Selection and registration of required modules. |
| IAM Integration Layer | Composition of IAM-specific components. |
| IAM Public Application Contracts | Supported functional module entry points. |
| IAM Application Layer | Execution and coordination of IAM use cases. |
| IAM Domain Layer | Domain rules and invariants. |
| IAM Infrastructure Layer | Technical implementation of persistence and external dependencies. |
| Shared DI Container | Resolution and lifecycle management of registered services. |

The Integration layer shall not act as a mandatory intermediary for normal use case execution.

## 5. Rationale

The selected approach preserves independent module development without introducing unnecessary distributed system complexity.

NuGet-based integration allows Noctarch.Identity to maintain its own repository, release lifecycle and implementation boundaries.

A dedicated Integration layer prevents the backend from becoming responsible for the internal composition of the IAM module.

A shared dependency injection container provides consistent dependency resolution and service lifetime management across the backend process.

Explicit public application contracts establish a controlled communication boundary and prevent consuming modules from depending on IAM persistence and framework implementation details.

The architecture is compatible with the selected single-instance deployment model and provides a foundation for future module evolution.

Independent service extraction may be considered in the future if justified by operational or architectural requirements.

Such an extraction would require additional design work and is not guaranteed by the current architecture.

## 6. Consequences

### 6.1 Positive

- Clear separation between host and module responsibilities.
- Independent module development and versioning.
- Reduced operational complexity.
- No unnecessary internal network communication.
- Centralized dependency injection.
- Encapsulated module registration.
- Explicit and testable integration contracts.
- Reduced coupling between consumer modules and IAM implementation details.
- Consistent application lifecycle management.

### 6.2 Negative

- All modules share the same application process.
- A critical module failure may affect the complete backend.
- Module deployment requires an updated backend deployment.
- Dependency version conflicts must be managed centrally.
- Service registration conflicts may occur within the shared container.
- Public contract changes may affect multiple consuming modules.
- Module isolation is enforced through software architecture rather than process boundaries.

### 6.3 Mitigations

- Define explicit public application contracts.
- Restrict direct access to internal implementation components.
- Validate service registrations and configuration.
- Maintain compatible dependency versions.
- Use semantic versioning for public packages.
- Test public contract compatibility.
- Introduce automated architecture tests.
- Validate module startup behavior.
- Prevent conflicting or duplicate service registrations.

## 7. Open Design Decisions

| Topic | Pending Decision |
|---|---|
| Public contracts | Final interfaces, methods, request and response models. |
| Package structure | Assembly boundaries, NuGet packages and dependency visibility. |
| Service lifetimes | Final component-specific lifetime definitions. |
| Configuration | Configuration sections, option types and validation rules. |
| HTTP integration | Concrete endpoint definitions and middleware configuration. |
| Module initialization | Startup ordering and initialization orchestration. |
| Contract compatibility | Supported compatibility guarantees and deprecation strategy. |
| Error handling | Application result types and HTTP error mapping. |
| Testing | Integration, architecture and public contract testing strategy. |
| Domain bootstrap | Initial ownership establishment and initialization workflow. |

## 8. Traceability

| Reference | Relationship |
|---|---|
| NOC.VS.001 | Modular architecture and independent module development. |
| NOC.ARCH.HLSD.001 | Backend architecture and integration boundaries. |
| NOC.IAM.REQ.001 | Functional and security requirements for IAM capabilities. |
| NOC.IAM.LLD.001 | Detailed module and interface design. |
| ADR.IAM.001 | Internal software architecture. |
| ADR.IAM.002 | Authentication and identity framework. |
| ADR.IAM.003 | Database and persistence technology. |
| ADR.IAM.005 | Package structure and distribution. |
| ADR.IAM.006 | Testing strategy. |
| ADR.IAM.007 | Identity domain bootstrap. |
| IA.NOC.001 | Client and backend communication boundary. |
| DEP.NOC.004 | IAM-specific NuGet integration and distribution approach. |

This ADR defines the integration architecture of Noctarch.Identity.

It does not finalize the public interfaces or package structure of every Noctarch module.

## 9. References

- [Microsoft: Dependency Injection in .NET](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection)
- [Microsoft: Dependency Injection in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection)
- [Microsoft: Dependency Injection Guidelines](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection-guidelines)
- [Microsoft: Options Pattern in .NET](https://learn.microsoft.com/en-us/dotnet/core/extensions/options)
- [Microsoft: Hosted Services](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/host/hosted-services)

## 10. Revision History

| Version | Date | Author | Description |
|---|---|---|---|
| 1.0.0 | 2026-12-07 | Kevin Weigel | Initial backend integration architecture, module composition, dependency injection strategy and public application contracts. |