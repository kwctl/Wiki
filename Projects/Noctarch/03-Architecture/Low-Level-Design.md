# Noctarch | Identity and Access Management | Low Level Design

## Document Information

| Attribute | Value |
|---|---|
| Document ID | NOC.IAM.LLD.001 |
| Version | 0.3.0 |
| Status | Draft |
| Author | Kevin Weigel |
| Created | 2026-12-01 |
| UpdatedAt | 2026-12-02 |
| Module | Noctarch.Identity |

## 1. Purpose

This document describes the detailed technical design of the Noctarch.Identity module.

It defines the internal software architecture, component responsibilities, technical interfaces, domain models and implementation constraints.

The Low Level Design will be developed incrementally alongside the implementation of the module.

## 2. Technology Stack

The technology stack is defined incrementally based on the architectural constraints and accepted architecture decisions.

| Category | Technology | Reference |
|---|---|---|
| Programming Language | C# | NOC.ARCH.HLSD.001 |
| Runtime | .NET | NOC.ARCH.HLSD.001 |
| HTTP Host | ASP.NET Core | ADR.IAM.002 |
| Identity Management | ASP.NET Core Identity | ADR.IAM.002 |
| Authentication Protocol | OpenID Connect (OIDC) | ADR.IAM.002 |
| Authorization Framework | OAuth 2.0 | ADR.IAM.002 |
| Authorization Server | OpenIddict Server | ADR.IAM.002 |
| Access Token Validation | OpenIddict Validation | ADR.IAM.002 |
| Transport Security | HTTPS / TLS | Authentication architecture |
| Database | TBD | ADR.IAM.003 |
| Persistence Framework | TBD | ADR.IAM.003 |
| Package Distribution | NuGet (package boundaries TBD) | ADR.IAM.005 |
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

![Noctarch Identity Architecture](./assets/IAM-Clean-Centralized-Architecture.png)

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
- Integration into the Noctarch Backend.

#### 3.3.2 Architectural Boundaries

The Integration Layer may reference the Application, Domain and Infrastructure Layers to compose the module.

It must not contain business rules or implement application use cases.

The Integration Layer registers the required services within the dependency injection container.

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
- Implementation of output ports.

#### 3.6.2 Infrastructure Adapters

The Infrastructure Layer may contain adapters such as:

| Adapter | Responsibility |
|---|---|
| Persistence Adapter | Persistence and retrieval of IAM data |
| Identity Adapter | Technical identity management and credential verification using ASP.NET Core Identity |
| OpenIddict Stores | Dedicated framework persistence for tokens, authorizations, applications and scopes |
| Email Adapter | Integration with email delivery capabilities |
| External Identity Provider Adapter | Integration with external identity providers |

ASP.NET Core Identity has been selected for the Identity Adapter according to ADR.IAM.002.

OpenIddict Stores provide dedicated persistence integration for technical protocol data.

Other technologies and concrete adapter implementations remain subject to the corresponding architecture decisions.

#### 3.6.3 Architectural Boundaries

The Infrastructure Layer may depend on the Application Layer and Domain Layer.

It implements the output ports defined by the application core.

The Infrastructure Layer must not own business rules or independently coordinate application use cases.

Technical implementations must support the consistent enforcement of applicable domain invariants.

### 3.7 Ports and Adapters

Communication between the application core and its surrounding components follows the Ports and Adapters principle.

Ports define communication contracts.

Adapters connect concrete technical components to these contracts.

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

The interface names and responsibilities are provisional.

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
| IEmailSender | Email delivery |
| IIdentityStore | Identity-related technical operations |
| IPasswordHasher | Password hashing and verification |
| ICredentialVerifier | Technical credential verification |
| ISessionRepository | Session persistence |

Output ports are defined within the Application Layer and implemented by the Infrastructure Layer.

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

It may reference the module registration interface and the public application contracts.

The concrete project references and public package boundaries remain subject to ADR.IAM.004 and ADR.IAM.005.

Application-specific business operations must be coordinated through the Application Layer.

HTTP endpoint handlers must not access domain repositories directly to execute business operations.

Technical framework-internal operations may access their dedicated infrastructure components without passing through the Application Layer, as defined in ADR.IAM.002.

OpenIddict may therefore access its own stores for protocol processing and token management.

These interactions must not bypass Noctarch-specific business rules or authorization policies.

### 3.9 Module Composition

Noctarch.Identity is integrated directly into the Noctarch Backend process.

The Integration Layer provides the mechanism required to register and configure the module.

During backend initialization, the required application services, infrastructure adapters and applicable domain services are registered within the dependency injection container.

The dependency injection container resolves the corresponding implementations when application services are requested.

Module composition is independent of the functional identity domain initialization process described in NOC.IAM.REQ.001.

Registering the IAM module does not establish a System Owner or grant administrative privileges.

The Integration Layer also registers and configures ASP.NET Core Identity and OpenIddict.

The host owns the ASP.NET Core HTTP pipeline and integrates the required authentication and authorization middleware and protocol handlers.

The detailed module integration interface will be specified in Chapter 7.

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

The storage model, consistency guarantees, physical database topology and persistence technology will be specified under ADR.IAM.003 and Chapter 8.

The diagram does not require a particular database engine or a single physical database.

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

Token renewal must not bypass account, session or authorization restrictions.

Token lifetimes, claims, scopes, rotation, revocation and validation strategies remain open for detailed security design.

External identity provider integration is optional and will be specified separately.

External identities must be associated with stable internal Noctarch identities and must not determine Noctarch-specific roles, permissions or ownership.

## 4. Project Structure

TODO

## 5. Component Design

TODO

## 6. Domain Model

TODO

## 7. Interface Design

TODO

## 8. Database Design

TODO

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

## 10. Security Design

### 10.1 Established Design Constraints

The following security design constraints are derived from ADR.IAM.002:

- Local authentication uses ASP.NET Core Identity and OpenIddict.
- Client communication uses HTTPS.
- Protected API access requires technical authentication and applicable application-specific authorization.
- The Noctarch identity domain remains authoritative for domain-specific roles, permissions, ownership and resource access.
- Security-critical authorization must not rely exclusively on potentially outdated token claims.
- Token renewal and framework-internal operations must not bypass application-specific account and session policies.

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

The selected authentication frameworks resolve SA.NOC.001.

The remaining security design decisions are not resolved by the technology selection alone.

## 11. Error Handling

TODO

## 12. Testing Strategy

TODO

## 13. Architecture Decisions

| Decision ID | Title | Status |
|---|---|---|
| ADR.IAM.001 | Internal Software Architecture | Proposed |
| ADR.IAM.002 | Authentication and Identity Framework | Accepted |
| ADR.IAM.003 | Database and Persistence Technology | Planned |
| ADR.IAM.004 | Backend Integration and Public Interfaces | Planned |
| ADR.IAM.005 | Package Structure and Distribution | Planned |
| ADR.IAM.006 | Testing Strategy | Planned |
| ADR.IAM.007 | Identity Domain Bootstrap Mechanism | Planned |

## 14. Related Documents

| Document ID | Document |
|---|---|
| NOC.VS.001 | Vision and Scope |
| NOC.ARCH.HLSD.001 | High Level Solution Design |
| NOC.IAM.REQ.001 | Identity and Access Management Requirements |
| ADR.IAM.001 | Internal Software Architecture |
| ADR.IAM.002 | Authentication and Identity Framework |

## 15. Revision History

| Version | Date | Author | Description |
|---|---|---|---|
| 0.1.0 | 2026-12-01 | Kevin Weigel | Initial document structure. |
| 0.2.0 | 2026-12-02 | Kevin Weigel | Added internal architecture, architectural layers, responsibilities, ports and adapters, dependency rules and module composition. |
| 0.3.0 | 2026-12-02 | Kevin Weigel | Updated the technology stack and internal architecture; added authentication and authorization architecture, framework interaction rules, conceptual request flows and security design constraints based on ADR.IAM.002. |