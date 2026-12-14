# Noctarch | Identity and Access Management | Low Level Design

## Document Information

| Attribute | Value |
|---|---|
| Document ID | NOC.IAM.LLD.001 |
| Version | 0.5.0 |
| Status | Draft |
| Author | Kevin Weigel |
| Created | 2026-12-01 |
| UpdatedAt | 2026-12-07 |
| Module | Noctarch.Identity |

## 1. Purpose

This document describes the detailed technical design of the Noctarch.Identity module.

It defines the internal software architecture, component responsibilities, technical interfaces, domain models and implementation constraints.

The Low Level Design will be developed incrementally alongside the implementation of the module.

This document reflects the current design described in ADR.IAM.001 through ADR.IAM.004.

ADR.IAM.002 is accepted. ADR.IAM.001, ADR.IAM.003 and ADR.IAM.004 are proposed; their architectural, persistence and integration choices are documented here as the target design pending acceptance.

Open implementation details remain explicitly identified and do not become decided through their inclusion in this document.

## 2. Technology Stack

The technology stack reflects the architectural constraints and the current architecture decisions, including the proposed persistence baseline in ADR.IAM.003.

| Category | Technology | Reference |
|---|---|---|
| Programming Language | C# | NOC.ARCH.HLSD.001 |
| Runtime | .NET | NOC.ARCH.HLSD.001 |
| HTTP Host | ASP.NET Core | ADR.IAM.002 |
| Backend Architecture | Modular Monolith with in-process IAM integration | ADR.IAM.004 |
| Service Composition | ASP.NET Core Dependency Injection with one shared root container | ADR.IAM.004 |
| Identity Management | ASP.NET Core Identity | ADR.IAM.002 |
| Authentication Protocol | OpenID Connect (OIDC) | ADR.IAM.002 |
| Authorization Protocol | OAuth 2.0 | ADR.IAM.002 |
| Authorization Server | OpenIddict Server | ADR.IAM.002 |
| Access Token Validation | OpenIddict Validation | ADR.IAM.002 |
| Transport Security | HTTPS / TLS | Authentication architecture |
| Database | PostgreSQL | ADR.IAM.003 |
| Database Driver | Npgsql | ADR.IAM.003 |
| Persistence Framework | Entity Framework Core | ADR.IAM.003 |
| EF Core Provider | Npgsql.EntityFrameworkCore.PostgreSQL | ADR.IAM.003 |
| Technical Identity Persistence | ASP.NET Core Identity EF Core Stores | ADR.IAM.003 |
| Protocol Persistence | OpenIddict EF Core Stores | ADR.IAM.003 |
| Domain Persistence | EF Core repositories | ADR.IAM.003 |
| Transaction Coordination | Application-defined Unit of Work | ADR.IAM.003 |
| Database Migrations | EF Core Migrations | ADR.IAM.003 |
| Reliable Dispatch | Transactional Outbox | ADR.IAM.003 |
| Package Distribution | Versioned NuGet packages (package boundaries TBD) | ADR.IAM.004 / ADR.IAM.005 |
| Testing Framework | TBD | ADR.IAM.006 |

The concrete framework versions, package dependencies and deployment configuration will be specified during detailed design and implementation.

## 3. Internal Architecture

### 3.1 Architecture Style

Noctarch.Identity follows a Domain-Centric Clean Architecture with Ports and Adapters.

The architecture combines principles from:

- Clean Architecture
- Hexagonal Architecture
- Onion Architecture

Clean Architecture defines the separation of responsibilities and the direction of source code dependencies.

Hexagonal Architecture establishes explicit communication contracts through input ports, output ports and technical adapters.

Onion Architecture places the domain model and its business rules at the center of the module.

These principles constitute a single coherent software architecture.

The architectural decision and its rationale are documented in ADR.IAM.001.

### 3.2 Architecture Overview

```mermaid
flowchart TB
    subgraph HOST[Noctarch Backend Process]
        ROOT[Backend Composition Root]
        BI[Backend Integration Layer]
        DI[Shared Dependency Injection Container]
        HTTP[HTTP Input Adapters]
        CONSUMERS[Backend Application Components and Other Modules]

        subgraph IAM[Noctarch.Identity]
            INT[Integration Layer: Composition and Registration]

            subgraph APP[Application Layer]
                INPUT[Input Ports]
                UC[Application Use Cases]
                OUTPUT[Output Ports and IUnitOfWork]
                INPUT --> UC --> OUTPUT
            end

            DOM[Domain Layer: Entities, Rules and Invariants]

            subgraph INF[Infrastructure Layer]
                AD[Identity Adapters, Domain Repositories and Unit of Work]
                PERSIST[EF Core DbContexts and Framework Stores]
                OUTBOX[Outbox Processor and Email Adapter]
                AD --> PERSIST
                OUTBOX --> PERSIST
            end

            UC --> DOM
            OUTPUT --> AD
            INT -.-> APP
            INT -.->|Domain services| DOM
            INT -.-> INF
        end

        ROOT --> BI
        BI -->|Module registration| INT
        INT -.->|Service registrations| DI
        DI -.->|Resolves dependencies| HTTP
        DI -.->|Resolves dependencies| CONSUMERS
        HTTP --> INPUT
        CONSUMERS --> INPUT
    end

    PERSIST --> DB[PostgreSQL: IdentityDB]
    OUTBOX --> SMTP[SMTP Server]
```

The diagram represents logical responsibilities, registration relationships and runtime communication. Dotted arrows indicate composition, service registration and dependency resolution.

Service registrations are contributed to the shared IServiceCollection before the backend composition root builds the root service provider. The Integration Layer is not an intermediary for runtime use case calls.

Source code dependencies are defined in Section 3.8. The authentication framework interactions are detailed in Section 3.10, and the persistence structure is detailed in Chapter 8.

The architecture consists of four logical layers:

- Integration Layer
- Application Layer
- Domain Layer
- Infrastructure Layer

The Domain Layer represents the innermost architectural core.

The Application Layer coordinates application use cases and defines the contracts required to interact with the application core and external technical components.

The Infrastructure Layer provides concrete technical implementations of the required output ports.

The Integration Layer represents the outermost module composition boundary and is responsible for integrating Noctarch.Identity into its host application.

### 3.3 Integration Layer

The Integration Layer is responsible for the technical composition and host integration of Noctarch.Identity.

#### 3.3.1 Responsibilities

- Dependency injection registration.
- Module configuration.
- Application service registration.
- Infrastructure service registration.
- Domain service registration where required.
- Binding of interfaces to implementations.
- Configuration of service lifetimes.
- Database context, repository and Unit of Work registration.
- IAM background service registration.
- Binding and validation of module-specific configuration.
- Provision of public module registration entry points.
- Integration into the Noctarch Backend.

#### 3.3.2 Architectural Boundaries

The Integration Layer may reference the Application, Domain and Infrastructure Layers to compose the module.

It must not contain business rules, application use case implementations, direct business data manipulation or HTTP endpoint implementations.

The Integration Layer contributes the required service registrations to the backend's shared IServiceCollection before the root service provider is constructed.

The layer itself is not registered as an injectable service. The backend invokes its public registration functionality.

The IAM module must not construct an independent root container or invoke BuildServiceProvider during service registration.

The dependency injection container is responsible for resolving and injecting registered dependencies.

Domain entities and value objects are not registered as dependency injection services.

The Integration Layer does not participate in the regular execution of application use cases solely for the purpose of service registration.

### 3.4 Application Layer

The Application Layer is responsible for coordinating and executing the use cases of Noctarch.Identity.

It represents the boundary between external callers, the domain model and required technical capabilities.

#### 3.4.1 Responsibilities

- Application use case implementation.
- Application workflow coordination.
- Context-dependent authorization.
- Application-level validation.
- Interaction with the domain model.
- Coordination of domain operations.
- Definition of input ports.
- Definition of output ports.
- Coordination of persistence operations.
- Coordination of external service interactions.
- Coordination of transaction boundaries.
- Transformation of application results.

#### 3.4.2 Application Use Cases

The Application Layer contains use cases associated with the functional capabilities of Noctarch.Identity.

Examples include:

- Determine Initialization Status
- Initialize Identity Domain
- Register User
- Verify Email Address
- Authenticate User
- Delete User
- Transfer System Ownership
- Assign Administrator Role
- Register Device
- Create Environment
- Change Active Environment User

The detailed design of individual use cases will be specified in Chapter 5.

#### 3.4.3 Architectural Boundaries

The Application Layer may depend on the Domain Layer.

It must not depend on concrete infrastructure implementations or the Integration Layer.

Interactions with technical capabilities are performed through defined output ports.

The Application Layer coordinates business operations but must not duplicate business rules owned by the Domain Layer.

### 3.5 Domain Layer

The Domain Layer represents the framework-independent business core of Noctarch.Identity.

It contains the domain model, business rules, domain behavior and invariants required to maintain valid identity domain states.

#### 3.5.1 Responsibilities

- Representation of domain entities.
- Representation of value objects.
- Definition of domain services.
- Definition of domain policies.
- Enforcement of business rules.
- Enforcement of domain invariants.
- Management of valid domain state transitions.
- Representation of domain-specific errors.

#### 3.5.2 Domain Concepts

The domain model includes concepts associated with identity and access management.

Initial domain concepts include:

- User
- System Ownership
- Role
- Permission
- Environment
- Device
- Personal Session
- Environment Session
- Identity Domain

The detailed domain model, entity boundaries, value objects and relationships will be specified in Chapter 6.

#### 3.5.3 Domain Rules

The Domain Layer represents business rules that must remain valid independently of application workflows and technical implementation details.

Examples include:

- An initialized identity domain must have exactly one System Owner.
- System Ownership must not be removed without establishing a valid successor.
- A System Owner must not delete their account before transferring System Ownership.
- A device must not be assigned to more than one environment simultaneously.
- An environment must not have more than one active user simultaneously.

The enforcement of domain invariants that depend on multiple persisted objects or concurrent operations may additionally require application coordination and infrastructure guarantees.

The complete set of business rules is defined in NOC.IAM.REQ.001.

#### 3.5.4 Architectural Boundaries

The Domain Layer must not depend on:

- Application Layer
- Infrastructure Layer
- Integration Layer
- Database implementations
- HTTP or REST APIs
- Dependency injection frameworks
- External authentication providers
- Persistence frameworks

Domain entities and domain services must not perform direct infrastructure operations.

The Domain Layer must remain independently testable.

### 3.6 Infrastructure Layer

The Infrastructure Layer is responsible for implementing technical capabilities required by the application core.

It connects Noctarch.Identity to persistence mechanisms, authentication frameworks and external technical services.

#### 3.6.1 Responsibilities

- Database integration.
- Persistence implementation.
- Repository implementation.
- Authentication framework integration.
- Credential protection mechanisms.
- External identity provider integration.
- Email service integration.
- Technical transaction management.
- EF Core context implementation, mappings and migrations.
- Implementation of the application-defined Unit of Work.
- Outbox persistence and background processing.
- Implementation of output ports.

#### 3.6.2 Infrastructure Adapters

The Infrastructure Layer includes the following adapters and persistence components in the target design:

| Adapter | Responsibility |
|---|---|
| Domain Repositories | Persistence and retrieval of IAM domain data using EF Core |
| Identity Adapter | Technical identity management and credential verification using ASP.NET Core Identity |
| Identity EF Core Stores | Technical identity persistence through IdentityDbContext |
| OpenIddict EF Core Stores | Protocol persistence through OpenIddictDbContext |
| DomainDbContext | Domain mappings, repositories and outbox persistence |
| Unit of Work | Technical transaction lifecycle and shared connection and transaction coordination |
| Outbox Processor | Background processing of committed dispatch requests with persisted retry state |
| Email Adapter | Integration with email delivery capabilities |
| External Identity Provider Adapter | Optional future integration with external identity providers |

ASP.NET Core Identity has been selected for the Identity Adapter according to ADR.IAM.002.

The persistence components use PostgreSQL, EF Core and the Npgsql provider according to the proposed ADR.IAM.003.

Framework versions and detailed adapter interfaces remain open. The persistence responsibilities and constraints are described in Chapter 8.

#### 3.6.3 Architectural Boundaries

The Infrastructure Layer may depend on the Application Layer and Domain Layer.

It implements the output ports defined by the application core.

The Infrastructure Layer must not own business rules or independently coordinate application use cases.

Technical implementations must support the consistent enforcement of applicable domain invariants.

### 3.7 Ports and Adapters

Communication between the application core and its surrounding components follows the Ports and Adapters principle.

Ports define communication contracts.

Adapters connect concrete technical components to these contracts.

Abstractions are introduced only where they provide identifiable architectural value, as defined in ADR.IAM.001.

#### 3.7.1 Input Ports

Input ports define the capabilities exposed by the Application Layer.

They provide an explicit contract through which external callers can invoke application use cases.

Potential input ports include:

| Input Port | Responsibility |
|---|---|
| IRegistrationService | User registration |
| IInitializationService | Identity domain initialization |
| IAuthenticationService | User authentication |
| IAuthorizationService | Application-specific access decisions |
| ISessionService | Session management |
| IUserManagementService | User account management |
| IOwnershipService | System Ownership management |
| IEnvironmentService | Environment management |
| IDeviceService | Device management |

Input port implementations are located within the Application Layer.

The Noctarch Backend invokes the exposed application capabilities through the corresponding input ports.

Backend application components and other modules may consume the supported public input ports through the shared dependency injection container.

The interface names and responsibilities are provisional. Naming conflicts with ASP.NET Core framework interfaces, including the candidate IAuthorizationService name, must be avoided when finalizing the contracts.

The exact interface definitions will be specified in Chapter 7.

#### 3.7.2 Output Ports

Output ports define the technical capabilities required by the application core.

They establish contracts independently of concrete infrastructure implementations.

Potential output ports include:

| Output Port | Responsibility |
|---|---|
| IUserRepository | User persistence operations |
| IEnvironmentRepository | Environment persistence operations |
| IDeviceRepository | Device persistence operations |
| IEmailSender | External email delivery used by the outbox processor for reliable dispatch |
| IOutboxWriter | Persistence of reliable dispatch requests within the associated business transaction |
| IUnitOfWork | Application-controlled transaction boundaries without exposing EF Core or Npgsql types |
| IIdentityStore | Identity-related technical operations |
| IPasswordHasher | Password hashing and verification |
| ICredentialVerifier | Technical credential verification |
| ISessionRepository | Session persistence |

Output ports are defined within the Application Layer and implemented by the Infrastructure Layer.

Use cases requiring reliable email dispatch persist an outbox request through an output port rather than sending the email within the business transaction.

The concrete implementation is selected and registered during module composition.

The interface names and responsibilities are provisional.

The exact interface definitions will be specified in Chapter 7.

#### 3.7.3 Input Adapters

Input adapters translate external requests into application use case invocations.

The Noctarch Backend API acts as the primary input adapter.

Other input adapters may be introduced where required without modifying the underlying domain model.

#### 3.7.4 Output Adapters

Output adapters implement the capabilities required by the application core.

They translate application-level operations into concrete technical operations.

Examples include database access, email delivery and authentication framework integration.

Output adapters are located within the Infrastructure Layer.

### 3.8 Dependency Rules

Source code dependencies must be directed towards the application core.

The following dependencies are permitted:

| Source Layer | Target Layer |
|---|---|
| Integration | Application |
| Integration | Domain |
| Integration | Infrastructure |
| Application | Domain |
| Infrastructure | Application |
| Infrastructure | Domain |

The Domain Layer must not depend on any other architectural layer.

The Application Layer must not depend on the Infrastructure or Integration Layer.

The Infrastructure Layer must not depend on the Integration Layer.

Circular dependencies are not permitted.

The runtime invocation of an infrastructure implementation through an output port does not constitute a source code dependency on that implementation.

The Noctarch Backend is the host and provides the HTTP input adapters.

It consumes the public module registration entry point and the supported public application contracts according to ADR.IAM.004.

Backend components and other modules must not depend on internal IAM repositories, DbContexts, persistence models or Infrastructure implementations to execute IAM operations.

The concrete project references, assembly structure, visibility restrictions and public package boundaries remain subject to ADR.IAM.005.

Application-specific business operations must be coordinated through the Application Layer.

HTTP endpoint handlers must not access domain repositories directly to execute business operations.

Technical framework-internal operations may access their dedicated infrastructure components without passing through the Application Layer, as defined in ADR.IAM.002.

OpenIddict may therefore access its own stores for protocol processing and token management.

These interactions must not bypass Noctarch-specific business rules or authorization policies.

### 3.9 Module Composition

Noctarch.Identity is an independently maintained and versioned module integrated into the Noctarch Backend process through NuGet packages, as specified in the proposed ADR.IAM.004.

The backend follows a Modular Monolith architecture. IAM shares the backend process, application lifecycle and root dependency injection container.

IAM does not require independent hosting, a dedicated HTTP server or container, a separate root service provider or a remote client SDK for internal backend communication.

Module updates require an updated backend release and deployment. Shared dependency versions and public contract compatibility must be maintained.

#### 3.9.1 Composition and Host Responsibilities

| Component | Responsibility |
|---|---|
| Backend Host | HTTP server, root configuration, logging and observability, external endpoints, middleware, startup, shutdown and deployment |
| Backend Composition Root | Final application composition and construction of the single root service provider |
| Backend Integration Layer | Selection of required modules and invocation of their public registration entry points |
| IAM Integration Layer | Composition of IAM services, persistence contexts, repositories, Unit of Work, authentication frameworks and background services; binding and validation of IAM configuration |
| Shared DI Container | Resolution of registered implementations and management of their service lifetimes |

The Backend Integration Layer delegates IAM registration to the IAM Integration Layer. It must not reproduce internal IAM service registrations.

The backend must not implement internal IAM domain logic or directly manipulate IAM persistence models.

#### 3.9.2 Registration and Runtime Resolution

Application composition follows this registration sequence:

1. The backend composition root establishes the shared service collection and root configuration.
2. The composition root invokes backend registration through the proposed AddNoctarchBackend entry point.
3. The Backend Integration Layer invokes the proposed AddNoctarchIdentity entry point.
4. The IAM Integration Layer registers its application services, Infrastructure implementations, DbContexts, authentication frameworks, background services and applicable domain services.
5. The backend composition root builds the application and its single root service provider after module registration.

The proposed entry point names illustrate the registration approach. Their final signatures remain open; the module registration contract is described in Section 7.1.

During runtime, the shared service provider supplies IAM public application contracts to endpoint handlers, backend components and consumer modules through constructor injection or other explicitly supported ASP.NET Core injection mechanisms.

The IAM Integration Layer does not participate in normal use case execution. The resolved application service coordinates the use case through domain operations and output ports.

#### 3.9.3 Service Lifetimes and Scopes

| Lifetime or Registration Kind | Intended Usage |
|---|---|
| Scoped | Request-specific use cases, repositories, DbContexts and Unit of Work implementations |
| Transient | Lightweight stateless components where appropriate |
| Singleton | Thread-safe shared components that do not retain request-specific state |
| Hosted Service | Background processing components such as the Outbox Processor |

Singleton components must not directly retain scoped services.

Background services requiring scoped dependencies create an explicit service scope for each appropriate processing operation. The exact processing scope boundaries remain to be defined.

DbContexts must not be shared concurrently across unrelated operations. Components participating in a shared database transaction require compatible service scopes and transaction lifetimes, as described in Section 8.3.

Final component-specific lifetimes remain subject to detailed design.

#### 3.9.4 Module Configuration

The backend supplies the root application configuration. IAM interprets, binds and validates its module-specific settings.

Configuration may include database connections, Identity and OpenIddict options, email delivery, outbox processing, security and module initialization settings.

Strongly typed configuration objects are preferred where appropriate.

Invalid mandatory configuration must be detected during startup before the affected runtime operations are permitted. Sensitive configuration values must not be exposed through logs or public application contracts.

Configuration sections, option types, validation rules and secret management remain open.

#### 3.9.5 Application Lifecycle

The backend owns application startup, readiness and graceful shutdown. IAM contributes its required initialization and background processing functionality.

| Stage | Required Behavior |
|---|---|
| 1. Service Registration | Register required modules and their components in the shared service collection |
| 2. Service Provider Construction | Build the single root service provider in the backend composition root |
| 3. Configuration Validation and Startup Initialization | Validate mandatory configuration and execute required startup initialization |
| 4. Database Migration | Complete required IAM migrations sequentially and in dependency order according to Section 8.4 |
| 5. Application Readiness | Enter the ready state only after required initialization and migrations succeed |
| 6. Runtime Processing | Permit IAM requests and the single active outbox processing loop |
| 7. Graceful Shutdown | Coordinate application and background service shutdown through the backend host |

A failed mandatory initialization operation must prevent the backend from entering its ready state.

Module registration and application startup initialization are distinct from IAM domain bootstrap. They do not establish a System Owner or grant administrative privileges.

Domain bootstrap follows NOC.IAM.REQ.001 and remains subject to ADR.IAM.007.

The deployment uses one active backend process and one active outbox processing loop per installation according to ADR.IAM.003. Exact module startup ordering, initialization orchestration and shutdown procedures remain open.

### 3.10 Authentication and Authorization Architecture

The authentication and authorization architecture is based on ADR.IAM.002.

ASP.NET Core Identity provides technical identity management and credential verification.

OpenIddict provides OAuth 2.0 and OpenID Connect protocol processing and token management.

Noctarch.Identity remains responsible for application-specific authentication eligibility, authorization and session policies.

Both frameworks operate within the Noctarch Backend process.

Local authentication does not require a separately deployed identity provider.

#### 3.10.1 Architecture Overview

![Authentication and Authorization Architecture](./assets/Authentication-and-Authorization-Architecture.png)

The diagram represents a simplified request flow across the architectural components.

It separates HTTP protocol processing, application use case coordination, domain rules and technical persistence.

The authentication branch represents the overall login and token issuance process, which may span multiple HTTP requests and browser redirects.

The API branch represents the processing of a protected resource request.

An addressed endpoint is not equivalent to an executed endpoint handler. Technical authentication and applicable middleware authorization occur before protected handler execution.

Connections to the OpenIddict Stores represent framework-internal interactions.

Store access during token validation depends on the selected validation strategy.

The diagram does not define source code dependencies or imply that all components execute during every request.

Detailed interaction sequences will be specified in Chapter 9.

#### 3.10.2 Client Communication

Noctarch supports two primary client types:

- Personal Client
- Environment Client

Both client types communicate with the Noctarch Backend through HTTPS.

OpenID Connect provides standardized interactive user authentication.

OAuth 2.0 access tokens enable access to protected backend resources.

Authentication flows and session behavior for each client type will be specified separately.

The Authorization Code Flow with PKCE is the proposed flow for interactive native clients.

Environment-specific identity and session synchronization remain subject to detailed design.

#### 3.10.3 ASP.NET Core HTTP Layer

The HTTP Layer is part of the Noctarch Backend host and is not an additional internal layer of Noctarch.Identity.

It integrates HTTP routing, protocol handlers, authentication and authorization middleware, and application-specific endpoint handlers.

##### Authentication Endpoints

The Authentication Endpoints represent the HTTP entry points for login and token-related operations.

This is a logical grouping, not a single endpoint.

Their responsibilities include:

- Receiving authentication-related requests.
- Integration with OpenIddict protocol handlers.
- Providing application-specific login and protocol endpoint handlers.
- Invoking application input ports where authentication eligibility, credential verification or session policies must be evaluated.
- Returning protocol-compliant responses using OpenIddict where applicable.

The actual login endpoint is distinct from the OAuth authorization endpoint and token endpoint.

Exact routes and request contracts will be specified in Chapter 7.

##### OpenIddict Server

OpenIddict Server provides the technical implementation of OAuth 2.0 and OpenID Connect.

Its responsibilities include:

- Protocol request validation.
- OAuth client validation.
- Scope validation and management.
- Authorization code processing.
- Access token issuance.
- Refresh token issuance and processing.
- ID token issuance.
- Technical authorization management.
- Technical token lifecycle management.
- Token and authorization revocation mechanisms.

OpenIddict does not independently verify user credentials or determine Noctarch-specific business permissions.

Application-specific handlers connect protocol processing to the authentication use cases.

OpenIddict performs the technical token issuance after the applicable protocol and application checks have succeeded.

##### Protected REST API

The Protected REST API exposes backend capabilities that require authentication and authorization.

The requested route identifies the endpoint.

Its protected handler executes only after the configured authentication and middleware authorization checks succeed.

The API invokes application input ports for the relevant business operation.

Application-specific resource access must be evaluated before executing a protected business operation.

Endpoint handlers must not bypass the Application Layer by accessing domain repositories directly.

##### Token Validation

OpenIddict Validation evaluates the technical validity of received access tokens.

Its responsibilities include:

- Token integrity verification.
- Token expiration validation.
- Issuer validation.
- Intended recipient validation.
- Evaluation of applicable token validity requirements.
- Establishment of the authenticated principal.

Depending on configuration, token validation may also check persisted token or authorization entries.

A valid access token does not establish that the caller may execute every Noctarch operation.

#### 3.10.4 Integration Layer

The Integration Layer is responsible for composing and configuring the authentication and authorization components.

Its responsibilities include:

- Registration of ASP.NET Core Identity.
- Registration of OpenIddict.
- Registration of authentication adapters.
- Registration of persistence adapters.
- Configuration of framework services.
- Registration of application services.
- Binding of application output ports to their implementations.
- Contribution of required services to the host dependency injection container.

The host configures the HTTP pipeline.

The Integration Layer does not independently orchestrate individual authentication or authorization requests.

#### 3.10.5 Application Layer

The Application Layer coordinates Noctarch-specific authentication and authorization operations.

##### Authentication

Authentication use cases coordinate the application-specific login process.

Their responsibilities include:

- Retrieval of the relevant user information.
- Evaluation of account eligibility.
- Evaluation of applicable account and session policies.
- Coordination of credential verification.
- Coordination of multifactor authentication.
- Evaluation of applicable domain rules.
- Provision of authentication results to the invoking handler.

Credential verification and multifactor authentication mechanisms are invoked through the appropriate output ports.

The association between successful authentication, token issuance and personal session establishment will be specified in the detailed interaction design.

The technical creation and issuance of OAuth and OpenID Connect tokens remain the responsibility of OpenIddict.

##### Authorization

Authorization use cases evaluate application-specific access decisions.

Their responsibilities include:

- Evaluation of applicable roles.
- Evaluation of applicable permissions.
- Evaluation of System Ownership.
- Evaluation of session restrictions.
- Evaluation of resource-specific access rules.
- Evaluation of applicable domain authorization rules.

The Application Layer must ensure that protected business operations are authorized.

Security-critical authorization decisions must not rely exclusively on potentially outdated token claims.

##### Framework Independence

The Application Layer remains independent of concrete ASP.NET Core Identity and OpenIddict types.

Technical protocol responses and token issuance are handled by the HTTP integration and OpenIddict.

#### 3.10.6 Domain Layer

The Domain Layer defines the applicable identity domain rules and invariants.

Relevant domain concepts include:

- Users
- System Ownership
- Roles
- Permissions
- Personal Sessions
- Environment Sessions

The domain model defines the rules required to maintain valid identity and authorization states, including account lifecycle rules, ownership, permissions and session behavior.

These rules remain independent of:

- ASP.NET Core Identity.
- OpenIddict.
- HTTP communication.
- OAuth 2.0 protocol processing.
- OpenID Connect protocol processing.
- Token formats.
- Persistence frameworks.

Rules involving multiple persisted entities or concurrent operations may require application coordination and infrastructure guarantees.

The domain model will be detailed in Chapter 6.

#### 3.10.7 Infrastructure Layer

The Infrastructure Layer provides concrete technical implementations of the capabilities required by the application and authentication frameworks.

##### Identity Adapter

The Identity Adapter encapsulates technical identity management using ASP.NET Core Identity.

Its responsibilities include:

- Technical user account management.
- Credential verification.
- Password hashing.
- Account verification mechanisms.
- Password recovery mechanisms.
- Multifactor authentication mechanisms.
- Technical identity persistence.

The Identity Adapter provides these capabilities through the applicable output ports.

Noctarch-specific lifecycle and validation rules remain under application and domain control.

##### OpenIddict Stores

The OpenIddict Stores persist technical protocol data associated with:

- Tokens
- Authorizations
- Applications
- Scopes

OpenIddict Server accesses these stores for its technical protocol and token lifecycle operations.

These operations may include:

- Authorization code management.
- Token issuance.
- Refresh token processing.
- Token revocation.
- Authorization revocation.
- Authorization management.
- OAuth client management.
- Scope management.

Token Validation may access the stores when the selected validation strategy requires persisted token or authorization checks.

These framework-internal interactions are permitted under ADR.IAM.002.

They do not authorize bypassing Noctarch business rules.

##### Domain Repositories

Domain Repositories provide persistence of Noctarch-specific identity domain data through application output ports.

Their responsibilities include:

- Retrieval of domain entities.
- Persistence of domain entities.
- Persistence of domain relationships.
- Support for consistent domain state transitions.

Domain Repositories must not own application workflows or domain rules.

#### 3.10.8 Identity Database

IdentityDB represents the logical persistence boundary of Noctarch.Identity.

It encompasses data associated with:

- Technical user accounts.
- Credential management.
- Technical authentication data.
- OAuth applications.
- OAuth scopes.
- OAuth authorizations.
- Tokens.
- Domain entities.
- Roles and permissions.
- Sessions.
- System Ownership.

Technical identities must be associated with stable internal Noctarch identities.

The proposed ADR.IAM.003 specifies one logical PostgreSQL database with the schemas `identity`, `openiddict` and `domain`, each managed through a dedicated EF Core DbContext.

The diagram shows the shared logical database boundary. Schema ownership, cross-context transactions, migrations and outbox processing are specified in Chapter 8.

#### 3.10.9 Authentication Request Flow

The following describes the proposed successful interactive login flow at a conceptual level.

1. The client initiates an OpenID Connect authorization request over HTTPS.

2. OpenIddict processes and validates the applicable protocol request.

3. If user authentication is required, the application-specific handler initiates the login workflow. The login request invokes the Authentication Use Case.

4. The Application Layer coordinates account eligibility, credential verification and any required multifactor authentication through the Identity Adapter and applicable domain rules.

5. After successful authentication, the protocol flow resumes. OpenIddict issues an authorization code when the applicable authorization and protocol requirements are satisfied.

6. The client exchanges the authorization code for the applicable tokens at the token endpoint. For the proposed native client flow, the client supplies the PKCE verifier.

7. OpenIddict manages the corresponding technical records in its dedicated stores according to the configured persistence policy.

8. The client validates the ID token and establishes its local authenticated user context. It uses the access token for protected API requests.

This is not a single HTTP request.

Redirects, cookies, error handling, session binding, account eligibility during token exchange and the exact protocol sequence will be defined in Chapters 7, 9 and 10.

#### 3.10.10 Protected API Request Flow

The following describes the conceptual processing of a protected API request.

1. The client sends an HTTPS request to a protected API endpoint with an access token.

2. ASP.NET Core identifies the requested endpoint and processes the applicable authentication and authorization middleware.

3. OpenIddict Validation validates the access token and establishes the authenticated principal. Dedicated store access may occur according to the selected validation strategy.

4. If the required technical and middleware checks succeed, the endpoint handler invokes the relevant application input port.

5. The Application Layer evaluates the required Noctarch-specific authorization context and domain rules.

6. If access is permitted, the requested use case is executed. Any required domain persistence is performed through application output ports.

7. The backend returns the application result or the appropriate error response.

Authentication failure and authorization failure must be distinguished.

The detailed error mapping will be defined in Chapter 11.

#### 3.10.11 Token Lifecycle

The authentication architecture supports the following token types:

| Token | Standard | Intended Recipient | Purpose |
|---|---|---|---|
| ID Token | OpenID Connect | Client | Provides authentication information |
| Access Token | OAuth 2.0 | Resource Server | Enables protected API access |
| Refresh Token | OAuth 2.0 | Authorization Server | Enables requests for new tokens |

OpenIddict provides technical issuance, renewal and revocation mechanisms.

Noctarch controls application-specific eligibility and session policies.

Noctarch also controls which claims are exposed through issued tokens. Framework-managed roles and claims must not become an independent source of Noctarch business authorization.

Token renewal must not bypass account, session or authorization restrictions.

Token lifetimes, claims, scopes, rotation, revocation and validation strategies remain open for detailed security design.

External identity provider integration is optional and will be specified separately.

External identities must be associated with stable internal Noctarch identities and must not determine Noctarch-specific roles, permissions or ownership.

## 4. Project Structure

The Integration, Application, Domain and Infrastructure Layers describe logical responsibilities rather than final project, assembly or package boundaries.

The host consumes the intentionally exposed module registration functionality and public application contracts. Internal implementation components remain encapsulated.

Concrete project names, assembly references, visibility restrictions and NuGet package boundaries remain subject to ADR.IAM.005.

## 5. Component Design

TODO

## 6. Domain Model

TODO

## 7. Interface Design

The integration and public contract target design follows the proposed [ADR.IAM.004](../04-ADRs/IAM/ADR.IAM.004-Backend-Integration.md).

### 7.1 Module Registration Contract

The IAM Integration Layer exposes an IServiceCollection extension method, provisionally named `AddNoctarchIdentity`.

This entry point contributes IAM registrations to the host's shared service collection and encapsulates internal application, Infrastructure and framework registration.

ADR.IAM.004 illustrates passing the host IConfiguration and returning the IServiceCollection. The final parameter list, options and method signature remain implementation details.

The proposed backend registration entry point, `AddNoctarchBackend`, delegates IAM registration to `AddNoctarchIdentity` rather than reproducing individual IAM service registrations.

The backend composition root constructs the root service provider after registration. Registration must not construct an independent root provider or require an injectable Integration Layer instance.

The registration and runtime resolution stages are described in Section 3.9.2.

### 7.2 Public Application Contracts

Public application contracts expose the supported IAM use cases to backend components and other modules.

The potential input ports listed in Section 3.7.1 are preliminary service interface candidates. Their final names, responsibilities and signatures must be derived from the IAM requirements and avoid naming conflicts with ASP.NET Core interfaces.

The contract surface may include:

| Contract Element | Purpose |
|---|---|
| Service Interfaces | Supported application use case entry points |
| Commands and Queries | Explicit descriptions of requested operations or information |
| Request and Response Models | Data exchanged across the module boundary |
| Application Result Types | Application outcomes independent of HTTP response types |
| Public Identifiers and Value Representations | Stable representations intentionally exposed to consumers |

Public contracts remain independent of:

- EF Core DbContexts and internal database entities.
- Npgsql connections and transactions.
- Infrastructure repository implementations.
- ASP.NET Core Identity and OpenIddict persistence models.
- HTTP-specific request and response types.

Internal Domain entities must not be exposed as mutable integration contracts. Explicit request and response models are preferred for information crossing the module boundary.

Only components intentionally designed for external consumption form part of the supported public module API. Internal output ports and repositories are not alternative integration entry points.

Public packages use semantic versioning and require contract compatibility testing. Exact compatibility guarantees and deprecation policies remain open.

### 7.3 HTTP and Protocol Boundary

The ASP.NET Core HTTP Layer belongs to the backend host. The IAM Integration Layer does not implement HTTP endpoints.

The backend exposes registration, account management, authentication, OpenID Connect, OAuth 2.0 and protected IAM resource endpoints.

The host owns endpoint mapping, HTTP middleware and protocol endpoint integration. Endpoint handlers translate transport-specific requests into public application contract invocations and map application results to HTTP responses.

IAM provides the underlying application functionality and required framework dependencies. OpenIddict performs the supported protocol operations, with dedicated store access permitted under Sections 3.8 and 3.10.

Framework-internal operations must preserve IAM authorization rules and ownership invariants.

Concrete routes, HTTP request and response models, middleware configuration and application result-to-HTTP mappings remain open. Error handling will be specified in Chapter 11.

### 7.4 Cross-Module Communication

Backend application components and other Noctarch modules consume IAM through its supported public application contracts within the shared backend process.

A module requiring an IAM authorization decision invokes the corresponding public IAM contract.

Consumers must not access IAM database tables, DbContexts, internal repositories, Infrastructure implementations or internal domain state directly.

In-process module communication does not require HTTP, gRPC or a remote client SDK. Runtime injection and contract invocation do not alter the source code dependency rules in Section 3.8.

### 7.5 Remaining Integration Design Decisions

The following details remain open under ADR.IAM.004:

| Topic | Pending Design |
|---|---|
| Public Contracts | Final service interfaces, methods, request and response models, and public identifiers |
| Package Structure | Assembly boundaries, NuGet packages and dependency visibility under ADR.IAM.005 |
| Service Lifetimes | Final component-specific lifetime and scope definitions |
| Configuration | Configuration sections, option types, validation rules and secret management |
| HTTP Integration | Endpoint definitions, transport models and middleware configuration |
| Module Initialization | Exact startup ordering and initialization orchestration |
| Contract Compatibility | Supported compatibility guarantees and deprecation strategy |
| Error Handling | Application result types and HTTP error mapping |
| Testing | Integration, architecture and public contract testing strategy under ADR.IAM.006 |
| Domain Bootstrap | Initial ownership establishment and initialization workflow under ADR.IAM.007 |

## 8. Database Design

The persistence target design follows the proposed [ADR.IAM.003](../04-ADRs/IAM/ADR.IAM.003-Persistence.md).

### 8.1 Database and Schema Ownership

Noctarch.Identity uses one logical PostgreSQL database, `IdentityDB`, with three schemas and dedicated persistence contexts.

| Schema | DbContext | Owned Data |
|---|---|---|
| `identity` | IdentityDbContext | Technical user accounts, credential hashes, identity claims and framework-managed identity data |
| `openiddict` | OpenIddictDbContext | Protocol applications, authorizations, scopes and tokens |
| `domain` | DomainDbContext | IAM users, roles, permissions, ownership, environments, devices, sessions and IAM outbox records |

Technical identities are associated with their corresponding Noctarch domain identities through stable identifiers.

The IAM domain remains authoritative for business authorization and ownership. Framework-managed roles or claims must not establish a separate source of business permissions.

Role assignments and permission assignments use many-to-many relationships.

Primary keys, foreign keys and uniqueness constraints protect relational integrity where applicable. Schema separation alone does not establish normalization or access isolation.

Concrete tables, identifier types, mappings, indexes and constraints remain subject to detailed modeling.

These decisions apply to Noctarch.Identity and do not prescribe the persistence technology or database topology of other Noctarch modules.

### 8.2 Persistence Integration

The Infrastructure Layer implements or integrates the three DbContexts, their mappings and their migrations.

The Integration Layer configures the contexts and registers persistence services and adapters.

ASP.NET Core Identity uses its standard EF Core stores through IdentityDbContext. OpenIddict uses its standard EF Core stores through OpenIddictDbContext.

Domain repositories and outbox persistence use DomainDbContext.

EF Core accesses PostgreSQL through `Npgsql.EntityFrameworkCore.PostgreSQL` and Npgsql.

The Application and Domain Layers remain independent of DbContext, EF Core and Npgsql types. Application use cases invoke persistence capabilities through output ports.

OpenIddict may access its dedicated stores for framework-internal operations according to Section 3.8. This does not bypass Noctarch-specific business rules or grant HTTP handlers direct access to domain repositories.

Manually written, parameterized SQL may be used where justified. Dapper and custom framework stores are outside the selected baseline.

### 8.3 Transaction Management

The Application Layer defines the transaction boundary required by each use case through an application-defined Unit of Work abstraction.

The Infrastructure implementation manages the technical transaction lifecycle.

When a use case requires atomic changes across multiple DbContexts, all participating contexts share the same physical database connection and database transaction.

Successful individual framework or repository operations do not commit the overall use case.

The coordinated operation follows these constraints:

1. Establish the transaction for the persistence operations that must succeed atomically.
2. Execute technical identity operations and domain changes through their output ports, including any associated outbox write.
3. Check every relevant operation result before commit, including unsuccessful Identity framework results that do not throw exceptions.
4. Commit only after all required operations have succeeded.
5. Roll back the complete uncommitted transaction if an operation fails.

A DbContext or transaction must not be shared concurrently across unrelated requests.

External network operations do not participate in the database transaction. Reliable dispatch is handled through the outbox described in Section 8.5.

The Unit of Work interface, lifetime, connection sharing implementation, retry behavior and concrete isolation and concurrency mechanisms remain open.

### 8.4 Database Migrations and Startup

Each DbContext owns version-controlled EF Core migrations and a dedicated migration history table in its schema.

| DbContext | Migration History Table |
|---|---|
| IdentityDbContext | `identity.__EFMigrationsHistory` |
| OpenIddictDbContext | `openiddict.__EFMigrationsHistory` |
| DomainDbContext | `domain.__EFMigrationsHistory` |

During backend startup, pending migrations are applied sequentially and in dependency order. The exact context ordering remains to be defined from the concrete schema dependencies.

The backend accepts requests and starts background processors only after all required migrations have completed successfully.

The following constraints apply:

- A required migration failure causes backend startup to fail.
- Transactional migration operations are rolled back on failure. Previously committed migrations are not automatically undone.
- Applied migrations are immutable; later schema changes require new migrations.
- Migrations are reviewed and tested before release.
- Concurrent migration execution is prevented through built-in migration locking in a compatible EF Core and Npgsql version.
- The deployment procedure prevents multiple active backends from using the same IAM database.
- Nontransactional migration operations require explicit recovery planning.

Migration history records applied migration identifiers rather than content checksums. Automated checksum verification is outside the current baseline.

Migration orchestration, database permissions and partial upgrade recovery procedures remain open implementation details.

The surrounding registration, configuration validation and readiness stages follow Section 3.9.5.

### 8.5 Transactional Outbox and Reliable Dispatch

External side effects requiring reliable dispatch, such as verification email delivery, are represented by durable outbox records in the `domain` schema.

The application persists the dispatch request and its associated business state within the same database transaction. The outbox processor reads committed records and executes the external operation independently of the original request.

For user registration, the conceptual transaction includes technical account creation through the Identity Adapter, domain user creation and the applicable default role assignment, and persistence of the verification dispatch request.

If any required operation fails, none of these uncommitted changes may remain persisted. SMTP delivery starts only from a committed outbox request.

| Mechanism | Required Behavior |
|---|---|
| Processing | One asynchronous background processing loop, independent of user sessions and connected clients |
| Batches | Sequential batches with configurable size |
| Semantics | At-least-once processing with bounded retries; duplicate submissions are possible |
| Retry Strategy | Linear backoff |
| Retry State | Persisted attempt count and next eligible execution time |
| Retry Limit | Configurable maximum attempts |
| Success | Persist processing success after SMTP acceptance |
| Terminal Failure | Persist failure status for diagnosis and controlled recovery |
| Duplicate Handling | Reuse the same still-valid verification challenge for the same dispatch request |

SMTP acceptance does not guarantee delivery to the recipient.

Expired, superseded or already completed verification challenges must not be dispatched again.

Sensitive verification data is protected and excluded from diagnostic logs.

Outbox table structure, payload representation and protection, batch size, polling interval, backoff configuration, attempt limit and terminal recovery procedure remain open.

### 8.6 Deployment and Concurrency

Each installation supports exactly one active backend process connected to its IAM database and one active outbox processing loop.

Horizontal backend scaling, distributed outbox coordination and backend failover are outside the current scope.

Concurrent API requests still require relational constraints, appropriate transaction isolation and safe handling of competing state changes.

The single active backend model does not replace these integrity guarantees.

### 8.7 Remaining Persistence Design Decisions

The following details remain open under ADR.IAM.003:

| Topic | Pending Design |
|---|---|
| Database Model | Concrete tables, identifiers, relationships, mappings, indexes and constraints |
| Framework Versions | Compatible supported .NET, EF Core, Npgsql, Identity and OpenIddict versions |
| Unit of Work | Exact interface, lifetime, connection sharing, transaction isolation and retry behavior |
| Migration Orchestration | Dependency order, startup implementation, database permissions and recovery procedures |
| Migration Integrity | Whether content verification beyond EF Core history is required |
| Outbox | Payload protection, processing configuration and terminal recovery procedures |
| Database Security | Roles, least privilege and credential management |
| Database Operations | Backup, restore and retention policies |

## 9. Sequence Diagrams

TODO

The detailed sequence diagrams will be derived from the conceptual flows described in Sections 3.10.9 and 3.10.10.

Planned authentication-related sequences:

- Interactive authentication and authorization code exchange.
- Protected API request and resource authorization.
- Refresh token processing.
- Session and token revocation.
- Multifactor authentication enrollment and verification.

The flows for identity domain initialization, registration, account verification and other IAM use cases remain to be specified.

Planned persistence-related sequences derived from ADR.IAM.003:

- User registration with atomic identity, domain and outbox persistence.
- Cross-context rollback after an unsuccessful framework or repository operation.
- Startup migrations before HTTP request acceptance and background processing.
- Outbox dispatch, retry, challenge validity checks and terminal failure handling.

Planned integration-related sequences derived from ADR.IAM.004:

- Composition root, backend registration, IAM registration and construction of the shared root service provider.
- Runtime dependency resolution and public contract invocation by endpoints and consumer modules.
- Configuration validation, mandatory initialization, migration and readiness, including startup failure.
- Backend-managed graceful shutdown of IAM background processing.

## 10. Security Design

### 10.1 Established Design Constraints

The following security design constraints are derived from ADR.IAM.002:

- Local authentication uses ASP.NET Core Identity and OpenIddict.
- Client communication uses HTTPS.
- Protected API access requires technical authentication and applicable application-specific authorization.
- The Noctarch identity domain remains authoritative for domain-specific roles, permissions, ownership and resource access.
- Security-critical authorization must not rely exclusively on potentially outdated token claims.
- Token renewal and framework-internal operations must not bypass application-specific account and session policies.

The proposed ADR.IAM.003 adds the following persistence constraints:

- Framework-managed identity data must not become an independent authority for Noctarch business authorization.
- Database integrity is protected through applicable relational constraints and transaction coordination.
- Sensitive outbox verification data is protected and excluded from diagnostic logs.
- Expired, superseded or completed verification challenges are excluded from dispatch.

The proposed ADR.IAM.004 adds the following integration constraints:

- Public application contracts exclude internal persistence models, framework persistence types and HTTP-specific request and response types.
- Backend components and consumer modules access IAM business operations through supported public contracts.
- Invalid mandatory configuration prevents startup readiness, and sensitive configuration values are excluded from logs and public contracts.
- Service scopes and lifetimes preserve request isolation and safe use of scoped dependencies by background services.

### 10.2 Open Security Design Decisions

TODO

The following security design decisions remain open:

| Topic | Description | Reference |
|---|---|---|
| Authentication Flows | Authentication flow per client type and PKCE configuration | ADR.IAM.002 |
| Token Format | Selection and configuration of token formats | ADR.IAM.002 |
| Token Claims | Definition of claims and claim destinations | ADR.IAM.002 |
| OAuth Scopes | Definition of supported scopes | ADR.IAM.002 |
| Token Lifetime | Access and refresh token validity periods | ADR.IAM.002 |
| Refresh Token Rotation | Token renewal and rotation policies | SA.NOC.003 |
| Token Validation | Selection of the token validation strategy | SA.NOC.003 |
| Session Revocation | Session invalidation and token revocation policies | SA.NOC.003 |
| Key Management | Signing and encryption key management | ADR.IAM.002 |
| MFA Lifecycle | Enrollment, verification and recovery mechanisms | SA.NOC.011 |
| Identity Domain Bootstrap | Authorization of identity domain initialization | ADR.IAM.007 |
| Credential Policies | Credential validation and protection mechanisms | NOC.IAM.REQ.001 |
| Verification Policies | Verification mechanisms, attempt limits and rate limits | NOC.IAM.REQ.001 |
| External Identity Providers | External authentication and internal identity association | ADR.IAM.002 |
| Database Security | Database roles, least privilege, credentials and outbox payload protection | ADR.IAM.003 |
| Module Configuration | Configuration validation rules and protection of sensitive settings | ADR.IAM.004 |

The selected authentication frameworks resolve SA.NOC.001.

The remaining security design decisions are not resolved by the technology selection alone.

## 11. Error Handling

Public application result types and their mapping to HTTP errors remain open under ADR.IAM.004.

Application results must remain independent of HTTP-specific response types. The backend HTTP handlers perform the transport mapping.

Detailed error categories, result contracts and status mappings will be specified during interface and component design.

## 12. Testing Strategy

The testing framework and detailed test organization remain subject to ADR.IAM.006.

The following validation areas are required by the current architecture decisions:

- Independent tests of domain rules and framework-independent application behavior.
- Security and integration tests of authentication workflows, application authorization and token and session policies.
- Cross-context commit and rollback tests, including unsuccessful Identity framework results that do not throw exceptions.
- Relational integrity and concurrent request tests for applicable domain invariants.
- Migration ordering and recovery tests, including failed startup and previously committed migrations.
- Verification that requests and background processors remain inactive until required migrations complete.
- Outbox durability across backend restarts, persisted retry state, bounded retries and terminal failure handling.
- Duplicate dispatch handling, verification challenge validity checks and protection of sensitive diagnostic data.
- Validation of shared-container service registrations, dependencies and lifetime scopes, including conflicting or duplicate registrations.
- Startup and readiness tests for invalid mandatory configuration and failed required initialization.
- Automated architecture tests for public contract encapsulation and permitted cross-module dependencies.
- Public contract compatibility tests for versioned module packages.

Concrete test cases will be defined alongside the corresponding component and persistence designs.

## 13. Architecture Decisions

| Decision ID | Title | Status |
|---|---|---|
| [ADR.IAM.001](../04-ADRs/IAM/ADR.IAM.001-Internal-Software-Architecture.md) | Internal Software Architecture | Proposed |
| [ADR.IAM.002](../04-ADRs/IAM/ADR.IAM.002-Authentication-and-Identity-Framework.md) | Authentication and Identity Framework | Accepted |
| [ADR.IAM.003](../04-ADRs/IAM/ADR.IAM.003-Persistence.md) | Database and Persistence Technology | Proposed |
| [ADR.IAM.004](../04-ADRs/IAM/ADR.IAM.004-Backend-Integration.md) | Backend Integration and Public Interfaces | Proposed |
| ADR.IAM.005 | Package Structure and Distribution | Planned |
| ADR.IAM.006 | Testing Strategy | Planned |
| ADR.IAM.007 | Identity Domain Bootstrap Mechanism | Planned |

## 14. Related Documents

| Document ID | Document |
|---|---|
| NOC.VS.001 | Vision and Scope |
| NOC.ARCH.HLSD.001 | High Level Solution Design |
| NOC.IAM.REQ.001 | Identity and Access Management Requirements |
| [ADR.IAM.001](../04-ADRs/IAM/ADR.IAM.001-Internal-Software-Architecture.md) | Internal Software Architecture |
| [ADR.IAM.002](../04-ADRs/IAM/ADR.IAM.002-Authentication-and-Identity-Framework.md) | Authentication and Identity Framework |
| [ADR.IAM.003](../04-ADRs/IAM/ADR.IAM.003-Persistence.md) | Database and Persistence Technology |
| [ADR.IAM.004](../04-ADRs/IAM/ADR.IAM.004-Backend-Integration.md) | Backend Integration and Public Interfaces |

## 15. Revision History

| Version | Date | Author | Description |
|---|---|---|---|
| 0.1.0 | 2026-12-01 | Kevin Weigel | Initial document structure. |
| 0.2.0 | 2026-12-02 | Kevin Weigel | Added internal architecture, architectural layers, responsibilities, ports and adapters, dependency rules and module composition. |
| 0.3.0 | 2026-12-02 | Kevin Weigel | Updated the technology stack and internal architecture; added authentication and authorization architecture, framework interaction rules, conceptual request flows and security design constraints based on ADR.IAM.002. |
| 0.4.0 | 2026-12-07 | Kevin Weigel | Aligned the LLD with the current status of ADR.IAM.001–003; documented PostgreSQL and EF Core persistence, schema and context ownership, cross-context transactions, startup migrations, transactional outbox processing and validation requirements. |
| 0.5.0 | 2026-12-07 | Kevin Weigel | Aligned the LLD with proposed ADR.IAM.004; documented in-process module integration, shared dependency injection, host and module responsibilities, service lifetimes, configuration validation, lifecycle stages and public contract boundaries. |
