# ADR.IAM.002 | Authentication and Identity Framework

## Document Information

| Attribute | Value |
|---|---|
| Decision ID | ADR.IAM.002 |
| Version | 1.0.0 |
| Status | Accepted |
| Author | Kevin Weigel |
| Created | 2026-12-02 |
| Module | Noctarch.Identity |

## 1. Context

Noctarch requires a centralized identity management
and authentication mechanism to support multiple
users, client applications, devices and environments.

The system must support local user accounts
independently of external identity providers.

Noctarch.Identity is developed as an independent
module and integrated into the Noctarch Backend.

An authentication and identity framework must
be selected to provide established security
mechanisms while maintaining control over
Noctarch-specific business rules.

The selected solution must comply with the
architectural principles defined in ADR.IAM.001.

## 2. Decision Drivers

- Local identity management.
- Standardized authentication and authorization protocols.
- Support for multiple client platforms.
- Support for multifactor authentication.
- Support for access and refresh tokens.
- Support for token and session revocation.
- Integration into the Noctarch Backend.
- Independence from external identity providers.
- Compatibility with open-source distribution.
- Framework independence of the domain model.
- Reduced implementation of security-critical mechanisms.
- Reduced deployment and operational complexity.

## 3. Considered Alternatives

### 3.1 ASP.NET Core Identity

ASP.NET Core Identity provides technical identity
management and authentication capabilities.

Advantages:

- Native integration into ASP.NET Core.
- Established user and credential management.
- Support for password hashing.
- Support for multifactor authentication.
- Low integration and deployment complexity.

Disadvantages:

- Does not provide a complete OAuth 2.0
  and OpenID Connect server.
- Built-in bearer tokens use a proprietary format.
- Limited protocol interoperability when used
  as a standalone solution.

### 3.2 ASP.NET Core Identity and OpenIddict

Combines the identity management capabilities
of ASP.NET Core Identity with the standardized
protocol capabilities provided by OpenIddict.

Advantages:

- Native integration into the .NET ecosystem.
- Support for OAuth 2.0 and OpenID Connect.
- Support for access, refresh and identity tokens.
- Integration into the existing backend process.
- Explicit control over token claims.
- Compatibility with custom identity domain rules.
- Open-source licensing.
- No separate authentication server required.

Disadvantages:

- Additional framework dependencies.
- Required implementation of login workflows.
- Required configuration of authentication endpoints.
- Required definition of token and session policies.
- Responsibility for secure framework configuration.

### 3.3 ASP.NET Core Identity and Duende IdentityServer

Combines ASP.NET Core Identity with the
OAuth 2.0 and OpenID Connect capabilities
provided by Duende IdentityServer.

Advantages:

- Standardized authentication protocols.
- Established .NET integration.
- Extensive authentication capabilities.
- Commercial support options.

Disadvantages:

- Licensing considerations for production use.
- Potential licensing costs.
- Redistribution requirements must be evaluated.

### 3.4 Keycloak

Keycloak provides a standalone identity and
access management server.

Advantages:

- Established identity management solution.
- Built-in authentication interfaces.
- Built-in administration interface.
- Support for OAuth 2.0 and OpenID Connect.
- Configurable authentication workflows.
- Reduced implementation effort for standard
  identity management capabilities.

Disadvantages:

- Requires a separate application process.
- Introduces an additional deployment component.
- Introduces an additional system boundary.
- Requires coordination between technical
  identities and Noctarch domain identities.
- Requires additional mechanisms to protect
  Noctarch-specific domain invariants.

### 3.5 Custom Implementation

Implements identity management and authentication
mechanisms independently within Noctarch.

Advantages:

- Full control over the implementation.
- No dependency on an identity framework.

Disadvantages:

- High implementation complexity.
- Increased security risks.
- Increased testing and maintenance effort.
- Responsibility for implementing established
  security protocols correctly.

## 4. Decision

Noctarch.Identity shall use ASP.NET Core Identity
in combination with OpenIddict.

ASP.NET Core Identity shall provide technical
identity management and credential verification.

OpenIddict shall provide OAuth 2.0 and OpenID
Connect protocol processing and token management.

Both frameworks shall operate within the
Noctarch Backend process.

A separately deployed identity provider shall
not be required for local authentication.

### 4.1 ASP.NET Core Identity

ASP.NET Core Identity shall provide technical
capabilities for:

- User account management.
- Password hashing.
- Credential verification.
- Password recovery.
- Account verification.
- Multifactor authentication.
- Technical identity persistence.

Noctarch-specific identity management policies
shall remain under the control of the
Application and Domain Layers.

### 4.2 OpenIddict

OpenIddict shall provide technical capabilities for:

- OAuth 2.0 protocol processing.
- OpenID Connect protocol processing.
- OAuth client management.
- Authorization code processing.
- Access token issuance.
- Refresh token issuance and processing.
- Identity token issuance.
- Access token validation.
- Technical token and authorization persistence.
- Token and authorization revocation mechanisms.

OpenIddict shall not be responsible for
Noctarch-specific business authorization.

### 4.3 Noctarch Identity Domain

Noctarch.Identity shall remain responsible
for application-specific identity and access
management capabilities.

These capabilities include:

- Identity domain initialization.
- System Ownership.
- Domain-specific roles.
- Domain-specific permissions.
- Environment management.
- Device management.
- Personal sessions.
- Environment sessions.
- Account lifecycle policies.
- Resource-specific authorization.
- Domain-specific session policies.

The Noctarch identity domain shall remain
the authoritative source of application-specific
identity and authorization rules.

### 4.4 Architectural Integration

The selected frameworks shall be integrated
according to ADR.IAM.001.

#### 4.4.1 HTTP Layer

The HTTP Layer shall be responsible for:

- Authentication endpoints.
- Protected REST API endpoints.
- OAuth 2.0 protocol integration.
- OpenID Connect protocol integration.
- Technical access token validation.
- Invocation of application use cases.

OpenIddict protocol handlers shall be integrated
into the ASP.NET Core HTTP pipeline.

#### 4.4.2 Integration Layer

The Integration Layer shall be responsible for:

- ASP.NET Core Identity registration.
- OpenIddict registration.
- Framework configuration.
- Dependency injection.
- Registration of infrastructure adapters.
- Integration of the module into its host.

#### 4.4.3 Application Layer

The Application Layer shall be responsible for:

- Coordination of authentication use cases.
- Coordination of authorization use cases.
- Application-specific account validation.
- Evaluation of authentication eligibility.
- Evaluation of resource access.
- Coordination of session management.
- Invocation of domain operations.
- Interaction with infrastructure through
  defined output ports.

The Application Layer shall remain independent
of concrete authentication frameworks.

#### 4.4.4 Domain Layer

The Domain Layer shall be responsible for:

- Identity domain entities.
- Business rules.
- Domain invariants.
- Domain-specific authorization rules.
- Valid domain state transitions.

The Domain Layer shall not depend on
ASP.NET Core Identity or OpenIddict.

#### 4.4.5 Infrastructure Layer

The Infrastructure Layer shall provide:

- ASP.NET Core Identity adapters.
- OpenIddict stores and persistence integration.
- Domain repositories.
- Technical credential management.
- Technical identity persistence.
- Technical token and authorization persistence.

### 4.5 Framework Internal Interactions

Application-specific business operations shall
be coordinated through the Application Layer.

Technical framework-internal operations may
access their dedicated infrastructure components
without passing through the Application Layer.

OpenIddict may access its dedicated stores for:

- Token issuance.
- Authorization code management.
- Refresh token processing.
- Token validation where required.
- Token and authorization revocation.
- OAuth client and scope management.

Such interactions must not bypass Noctarch-specific
business rules or authorization policies.

HTTP endpoint handlers must not access domain
repositories directly to execute business operations.

### 4.6 Authentication

OpenID Connect shall be used to provide a
standardized authentication mechanism for
interactive Noctarch clients.

ASP.NET Core Identity shall provide the
technical credential verification required
during authentication.

Noctarch-specific authentication eligibility
shall be evaluated through the Application Layer.

Following successful authentication and the
required protocol processing, OpenIddict shall
issue the applicable tokens.

The proposed authentication flow for native
client applications is the Authorization Code
Flow with Proof Key for Code Exchange (PKCE).

The detailed authentication flows shall be
specified in the Low Level Design.

### 4.7 Authorization

OAuth 2.0 access tokens shall be used to
access protected backend resources.

The technical validity of an access token
shall be evaluated before protected endpoint
execution.

Application-specific access decisions shall
be evaluated according to the authorization
rules of Noctarch.Identity.

A valid access token shall not automatically
grant access to every protected resource.

### 4.8 Token Management

The authentication architecture shall support
the following token types:

| Token | Standard | Purpose |
|---|---|---|
| ID Token | OpenID Connect | Provides authentication information to the client |
| Access Token | OAuth 2.0 | Enables access to protected resources |
| Refresh Token | OAuth 2.0 | Enables the request of new tokens |

Noctarch.Identity shall control which claims
are exposed through issued tokens.

Domain-specific roles, permissions and
resource access shall remain under the
control of the Noctarch identity domain.

Security-critical authorization decisions
shall not rely exclusively on potentially
outdated token claims.

### 4.9 External Identity Providers

The architecture shall support future
integration with external identity providers.

External identity providers shall remain optional.

Externally authenticated identities shall be
associated with stable internal Noctarch identities.

External identity providers shall not determine
Noctarch-specific roles, permissions or ownership.

The concrete federation mechanisms shall be
defined separately.

## 5. Rationale

ASP.NET Core Identity provides established
identity management capabilities and reduces
the need to implement security-critical
credential management mechanisms independently.

OpenIddict complements ASP.NET Core Identity
by providing standardized OAuth 2.0 and
OpenID Connect capabilities.

The combination supports the authentication
requirements of multiple Noctarch client
applications while maintaining control over
application-specific business rules.

Both frameworks can operate within the
Noctarch Backend process.

This avoids the additional deployment and
system boundaries introduced by a standalone
identity management server.

The selected approach supports independent
local authentication, standardized client
integration and future external identity
provider integration.

The architectural separation also allows
the Noctarch identity domain to evolve
independently of concrete authentication
frameworks.

## 6. Consequences

### 6.1 Positive Consequences

- Standardized authentication protocols.
- Reduced custom security implementation.
- Support for multiple client platforms.
- Independent local identity management.
- Integrated backend deployment.
- Explicit control over business authorization.
- Reduced operational complexity.
- Framework independence of the domain model.
- Support for future identity provider integration.

### 6.2 Negative Consequences

- Additional framework dependencies.
- Required implementation of authentication workflows.
- Required security configuration.
- Additional technical persistence requirements.
- Required coordination of token and session lifecycle.
- Required framework maintenance and updates.
- Authentication availability is coupled to
  backend availability.

### 6.3 Mitigation

Framework-specific implementations shall be
encapsulated within the appropriate technical
architecture components.

Authentication and authorization mechanisms
shall be covered by automated security and
integration tests.

Framework dependencies shall be maintained
and regularly updated.

Security-critical configurations and protocol
flows shall be documented in the Low Level Design.

## 7. Open Design Decisions

The following implementation details are not
determined by this ADR:

- Framework and package versions.
- Database and persistence technology.
- Authentication endpoint definitions.
- Login interface design.
- Authentication flow per client type.
- Access token format.
- Token claims and scopes.
- Access token lifetime.
- Refresh token lifetime.
- Refresh token rotation.
- Token validation strategy.
- Session revocation policies.
- Signing and encryption key management.
- Multifactor authentication configuration.
- External identity provider configuration.

These decisions shall be addressed through
subsequent architecture decisions and the
Low Level Design.

## 8. Traceability

| Reference | Description |
|---|---|
| SA.NOC.001 | Authentication Framework |
| SA.NOC.003 | Token and Session Revocation |
| SA.NOC.011 | MFA Lifecycle |
| ADR.IAM.001 | Internal Software Architecture |
| ADR.IAM.003 | Database and Persistence Technology |
| ADR.IAM.004 | Backend Integration and Public Interfaces |
| NOC.IAM.REQ.001 | Identity and Access Management Requirements |
| NOC.IAM.LLD.001 | IAM Low Level Design |
| KEV-26 | IAM Architecture and Technology Decisions |

SA.NOC.001 is resolved by this architecture decision.

SA.NOC.003 and SA.NOC.011 remain open.

## 9. References

- https://learn.microsoft.com/aspnet/core/security/authentication/identity
- https://learn.microsoft.com/aspnet/core/security/authentication/identity-api-authorization
- https://documentation.openiddict.com/
- https://www.keycloak.org/documentation
- https://docs.duendesoftware.com/

## 10. Revision History

| Version | Date | Author | Description |
|---|---|---|---|
| 1.0.0 | 2026-12-02 | Kevin Weigel | Initial accepted architecture decision. |