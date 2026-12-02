# ADR.IAM.001 | Internal Software Architecture

## Document Information

| Attribute | Value |
|---|---|
| Decision ID | ADR.IAM.001 |
| Version | 1.0.0 |
| Status | Proposed |
| Author | Kevin Weigel |
| Created | 2026-12-02 |
| Module | Noctarch.Identity |

## 1. Context

Noctarch.Identity is responsible for the identity
and access management capabilities of Noctarch.

The module contains business rules related to user
management, system ownership, authentication,
authorization, environments, devices and sessions.

The module is developed independently and integrated
into the Noctarch Backend through a NuGet package.

An internal software architecture is required to
separate business logic from technical implementation
details and establish clear component responsibilities.

## 2. Decision Drivers

- Separation of concerns
- Maintainability
- Testability
- Framework independence of business logic
- Extensibility
- Explicit dependency management
- Independent module development
- Controlled integration into the backend

## 3. Considered Alternatives

### 3.1 Layered Architecture

Organizes the software into layers with distinct
responsibilities.

Advantages:

- Simple architecture structure
- Low initial implementation complexity

Disadvantages:

- Potential coupling between business logic and
  technical implementation details
- Requires additional dependency rules to protect
  the domain model

### 3.2 Clean Architecture

Organizes the software around business rules and
enforces dependencies towards the application core.

Advantages:

- Clear dependency rules
- High testability
- Separation of business logic and infrastructure

Disadvantages:

- Additional abstraction layers
- Increased initial development effort

### 3.3 Hexagonal Architecture

Separates the application core from external
systems through ports and adapters.

Advantages:

- Explicit integration contracts
- Replaceable technical adapters
- Independent testing of application behavior

Disadvantages:

- Additional interface definitions
- Potential abstraction overhead

### 3.4 Onion Architecture

Places the domain model at the center of the
software architecture.

Advantages:

- Strong domain encapsulation
- Protection of business rules from technical
  dependencies

Disadvantages:

- Increased modeling effort
- Potential complexity for simple use cases

## 4. Decision

Noctarch.Identity adopts a Domain-Centric Clean
Architecture with Ports and Adapters.

The detailed architecture is documented in
NOC.IAM.LLD.001, Section 3 (Internal Architecture).

The selected architecture combines principles
from Clean Architecture, Hexagonal Architecture
and Onion Architecture.

### 4.1 Clean Architecture Principles

Clean Architecture establishes the separation of
responsibilities and the direction of source code
dependencies.

### 4.2 Hexagonal Architecture Principles

Input and output ports establish explicit
contracts between the application core and
its surrounding technical components.

Infrastructure adapters implement the required
output ports.

### 4.3 Onion Architecture Principles

The domain model represents the innermost
architectural core.

Business rules and domain behavior remain
independent of technical implementation details.

### 4.4 Architectural Layers

The architecture consists of four logical layers:

- Integration Layer
- Application Layer
- Domain Layer
- Infrastructure Layer

### 4.5 Dependency Rules

The following source code dependencies are permitted:

| Source | Target |
|---|---|
| Integration | Application |
| Integration | Domain |
| Integration | Infrastructure |
| Application | Domain |
| Infrastructure | Application |
| Infrastructure | Domain |

The Domain Layer must not depend on other
architectural layers.

The Application Layer must not depend on the
Infrastructure Layer or Integration Layer.

Circular dependencies are not permitted.

The Integration Layer is responsible for module
composition, configuration and service registration.

## 5. Rationale

Noctarch.Identity contains business rules that must
remain consistent independently of the selected
persistence and authentication technologies.

Clean Architecture establishes explicit dependency
rules and separates technical implementation
details from application behavior.

Hexagonal Architecture enables technical
integrations through well-defined contracts.

Onion Architecture emphasizes the protection and
encapsulation of the domain model.

Combining these principles provides an architecture
that supports the functional complexity and
expected evolution of Noctarch.Identity.

The selected architecture represents a single
coherent architectural approach rather than three
independently implemented architectures.

## 6. Consequences

### 6.1 Positive Consequences

- Improved testability of business rules
- Reduced coupling to infrastructure technologies
- Explicit integration contracts
- Clear component responsibilities
- Improved maintainability
- Controlled dependency structure

### 6.2 Negative Consequences

- Increased initial development effort
- Additional interface and adapter implementations
- Increased architectural complexity
- Additional effort to maintain dependency rules

### 6.3 Mitigation

Abstractions are introduced only where they
provide identifiable architectural value.

The architecture is implemented incrementally
according to the requirements of Noctarch.Identity.

## 7. Related Documents

| Document ID | Document |
|---|---|
| NOC.VS.001 | Vision and Scope |
| NOC.ARCH.HLSD.001 | High Level Solution Design |
| NOC.IAM.REQ.001 | IAM Requirements |
| NOC.IAM.LLD.001 | IAM Low Level Design |

Related work item: KEV-26