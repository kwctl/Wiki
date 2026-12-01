# Noctarch | High Level Solution Design

## Document Information

| Attribute | Value |
|---|---|
| Document ID | NOC.ARCH.HLSD.001 |
| Version | 0.1.0 |
| Status | Draft |
| Author | Kevin Weigel |
| Created | 2026-12-01 |
| UpdatedAt | 2026-12-01 |
| Product | Noctarch |

## 1. Purpose

This document describes the high-level solution
architecture of Noctarch.

It defines the architectural boundaries, component
responsibilities, dependencies and interactions
within the Noctarch platform.

The document establishes a common architectural
foundation for the independent development and
integration of individual software modules.

Detailed implementation decisions, internal component
structures, interfaces and data models are documented
within the corresponding Low Level Design documents
and Architecture Decision Records.

## 2. Architectural Drivers

Architectural drivers represent requirements,
objectives and constraints that significantly
influence the architecture of Noctarch.

### 2.1 Functional Drivers

| ID | Driver | Description |
|---|---|---|
| FD.NOC.001 | Local Execution | Agents, tools and workflows are executed within the client environment. |
| FD.NOC.002 | Central Identity Management | User identities, roles, permissions, devices and sessions are managed by the backend. |
| FD.NOC.003 | Device-specific Configuration | Each client environment maintains its own configuration of available models, agents, tools and workflows. |
| FD.NOC.004 | Central Resource Provisioning | Tools and workflows can be centrally provided to authorized clients. |
| FD.NOC.005 | Agent Environment Initialization | An executable agent environment is constructed from the client configuration. |
| FD.NOC.006 | Controlled Configuration Activation | Configuration changes become effective only after ongoing executions have completed and the updated environment has been successfully initialized. |
| FD.NOC.007 | Controlled Execution | Agent, tool and workflow executions are subject to applicable permissions, policies and approval requirements. |
| FD.NOC.008 | Central Approval Management | Approval requests and decisions are managed centrally and associated with individually authenticated users. |
| FD.NOC.009 | Provider Independence | Multiple language model providers can be integrated through standardized interfaces. |
| FD.NOC.010 | Execution Attribution | Every execution remains attributable to its initiating user. |
| FD.NOC.011 | Shared Environments | Multiple registered devices can operate within a shared active user context. |

### 2.2 Quality Drivers

| ID | Driver | Description |
|---|---|---|
| QD.NOC.001 | Security | Unauthorized access to resources and execution capabilities must be prevented within the applicable trust boundaries. |
| QD.NOC.002 | Privacy | Personal data, memories and execution contexts must remain isolated between users unless explicitly shared. |
| QD.NOC.003 | Maintainability | Individual components should be independently understandable, maintainable and testable. |
| QD.NOC.004 | Extensibility | Additional models, agents, tools and workflows should be integrated without substantial modifications to the core architecture. |
| QD.NOC.005 | Modularity | Components should expose explicit contracts and encapsulate their internal implementation details. |
| QD.NOC.006 | Consistency | Agent executions operate within a consistent active configuration. |
| QD.NOC.007 | Traceability | Relevant executions, authorization decisions and approval decisions should be attributable to the responsible user. |
| QD.NOC.008 | Deployability | Noctarch should support independently operated and self-hosted instances. |
| QD.NOC.009 | Reliability | Failed initialization and configuration changes must not leave the system in an inconsistent state. |

Quantitative quality targets have not yet been defined.

### 2.3 Architectural Constraints

| ID | Constraint | Description |
|---|---|---|
| AC.NOC.001 | Execution Location | The Agent Harness operates within the client environment. |
| AC.NOC.002 | Identity Integration | Noctarch.Identity is integrated into the backend as a NuGet package rather than deployed as an independent service. |
| AC.NOC.003 | Local Configuration | Device-specific configurations are maintained within the client environment. |
| AC.NOC.004 | Central Authorization Authority | Local configuration changes must not extend permissions granted by the central IAM module. |
| AC.NOC.005 | Local Governance | Execution governance is enforced within the client environment. |
| AC.NOC.006 | Central Approval Authority | Approval decisions are managed by the backend. |
| AC.NOC.007 | Development Platform | The primary implementation platform is C# and .NET. |
| AC.NOC.008 | Package Distribution | Suitable software modules are distributed as independently versioned NuGet packages. |
| AC.NOC.009 | Identity Independence | Noctarch must support authentication independently of external identity providers. |
| AC.NOC.010 | Instance Isolation | Independently deployed Noctarch instances maintain separate identity and access management domains. |

## 3. Architecture Principles

### AP.NOC.001 | Separation of Responsibilities

Each component has an explicitly defined responsibility.

Identity management, configuration management,
initialization, orchestration, governance and execution
are treated as separate architectural responsibilities.

**Rationale**

Combining unrelated responsibilities increases coupling
and makes individual components more difficult to
maintain, replace and test.

### AP.NOC.002 | Central Management and Local Execution

The backend manages shared platform capabilities,
including identities, permissions, environments,
resource provisioning and approval decisions.

The client environment manages device-specific
configuration, initialization and local execution.

**Rationale**

Central management provides a consistent administrative
authority across registered devices, while local
execution allows individual devices to operate with
their own configured capabilities and resources.

### AP.NOC.003 | Contract-based Integration

Components interact through explicitly defined
interfaces and contracts rather than relying on
internal implementation details.

**Rationale**

Explicit contracts reduce dependencies on internal
implementations and allow components to evolve
independently.

### AP.NOC.004 | Identity and Authorization Independence

Authentication and authorization are independent
of agent planning and orchestration.

The Agent Harness must not determine or modify
the permissions of a user.

**Rationale**

Language model decisions are not a trustworthy
source of authorization.

User permissions must originate from an authoritative
identity and access management domain.

### AP.NOC.005 | Deterministic Governance

Execution decisions are evaluated against explicitly
defined policies, permissions and approval requirements.

Language models cannot override these controls.

**Rationale**

Language model outputs are probabilistic and may
contain incorrect, manipulated or unauthorized
execution instructions.

Execution controls therefore require deterministic
enforcement independent of model behavior.

### AP.NOC.006 | Configuration and Execution Separation

The client application manages the active device
configuration and coordinates the initialization
of the agent environment.

The Agentic System Initializer constructs the
agent environment from the configuration supplied
by the client application.

The Agent Harness uses the initialized environment
provided by the client application.

The Agentic System Initializer is not involved in
regular agent executions.

**Rationale**

Separating environment construction from execution
prevents the Agent Harness from becoming responsible
for resource initialization, installation and
configuration management.

### AP.NOC.007 | Consistent Configuration Activation

Configuration changes do not immediately modify
the active agent environment.

A changed configuration becomes effective only
after ongoing executions have completed and the
updated agent environment has been successfully
initialized.

Security-related permission revocations remain
independent of this configuration lifecycle.

**Rationale**

Changing the available models, tools or workflows
during an execution could invalidate execution
assumptions and produce inconsistent results.

### AP.NOC.008 | Data Ownership and Encapsulation

Each component is responsible for the consistency
and controlled access of its own data.

Other components access this data through defined
interfaces.

**Rationale**

Direct access to data owned by another component
can bypass domain rules and introduce unintended
dependencies on internal storage structures.

### AP.NOC.009 | Provider Abstraction

Provider-specific implementations are encapsulated
behind standardized interfaces.

The Agent Harness is independent of individual
language model providers.

**Rationale**

Direct dependencies on specific providers increase
the effort required to integrate alternative models
and make the platform dependent on provider-specific
interfaces.

### AP.NOC.010 | User Context Isolation

Personal resources, memories, permissions and
execution contexts remain associated with the
corresponding user.

Changing the active user of an environment does
not change the ownership of ongoing executions.

**Rationale**

Shared client environments must not compromise
the separation of personal resources or the
attribution of previously initiated executions.

### AP.NOC.011 | Independent Module Development

Suitable software modules are developed, tested
and versioned independently and integrated
through NuGet packages.

Independent package distribution does not imply
independent runtime deployment.

**Rationale**

Independent packages support modular development
and explicit dependency management without
requiring the operational complexity of a
distributed microservice architecture.

## 4. Architecture Overview

Noctarch follows a client-server architecture with
centralized management and local execution.

**Backend**

The backend is responsible for centralized data
persistence, resource provisioning, approval management
and identity and access management (IAM).

- **Persistence:** User accounts, permissions, environments,
  devices, approvals, tools and workflows are stored centrally.

- **Provisioning:** Tools, workflows, environment information
  and authenticated user contexts are provided to authorized
  client applications.

- **Approval Management:** Approval requests and decisions
  are managed centrally. Approval decisions are associated
  with individually authenticated users and provided to
  the corresponding client environment.

- **Identity and Access Management:** User identities,
  authentication, roles, permissions, registered devices,
  environments and sessions are managed centrally.

**Client Environment**

The client environment is responsible for device-specific
configuration, agent environment initialization, local
execution, governance and local data persistence.

- **Configuration:** Each client application maintains
  an individual configuration that determines which
  language models, agents, tools and workflows are
  available on the respective device.

- **Initialization:** The agent environment is constructed
  based on the configuration provided by the client
  application. The initialized environment is subsequently
  made available to the client application and used
  by the Agent Harness.

- **Configuration Activation:** Configuration changes
  become effective only after ongoing executions have
  completed and the updated agent environment has been
  successfully initialized.

- **Local Execution:** Agents, tools and workflows are
  executed within the client environment using the
  currently active agent environment.

- **Governance:** Execution requests are evaluated against
  applicable permissions, execution policies and approval
  requirements before the corresponding actions are
  performed.

- **Local Persistence:** Device-specific configurations,
  installed tools, workflows and locally maintained
  memories are stored within the client environment.
  Personal data remains isolated between users.

**Communication**

The client application communicates with the backend
through defined interfaces to obtain authorized resources,
establish authenticated user contexts, synchronize
environment sessions and exchange approval requests
and decisions.

The backend does not orchestrate local agent executions.

**External System Integration**

External language model providers and tool-related
services are accessed from the client environment.

External identity providers and email services are
integrated through the backend where required.

Provider-specific implementations are encapsulated
behind defined interfaces to reduce dependencies
on individual external systems.

### 4.1 High Level Component Diagram
The following diagram illustrates the overall architecture of Noctarch, including its major components, dependencies and architectual boundaries.

| Element | Description |
|---|---|
| Component | Represents a software component with a defined responsibility. |
| Boundary | Represents a logical architectural boundary. |
| Database | Represents a persistent data storage. |
| Dependency | Represents a dependency between components. |
| Component Decomposition | Represents the internal structure of a component. |
| External System | Represents a system outside the Noctarch system boundary. |

![High Level Solution Design](./assets/Backend-Client-Architecture.png)

## 5. Component Responsibilities

This chapter describes the responsibilities and
architectural boundaries of the individual components
within the Noctarch platform.

Each component encapsulates a defined responsibility
and exposes its capabilities through defined interfaces.

### 5.1 Noctarch Backend

The backend contains the components responsible for
centralized management, resource provisioning,
identity management and approval management.

![Backend](./assets/Backend.png)

#### 5.1.1 Backend API

The Backend API provides the central communication
interface between client applications and the
Noctarch Backend.

**Responsibilities**

- Expose backend capabilities to client applications.
- Validate incoming requests.
- Enforce applicable authentication and authorization
  requirements.
- Forward requests to the responsible backend components.
- Provide standardized responses to client applications.

The Backend API does not contain agent orchestration
or local execution logic.

#### 5.1.2 Identity and Access Management

The Identity and Access Management module provides
the central identity and authorization capabilities
of the Noctarch platform.

It is developed as an independently versioned NuGet
package and integrated directly into the backend.

**Responsibilities**

- Identity domain initialization.
- User registration and account management.
- User authentication.
- User authorization.
- Role and permission management.
- System ownership management.
- Device registration and management.
- Environment management.
- Personal and environment session management.
- Provisioning of authenticated user contexts.
- Revocation of permissions and sessions.

The IAM module represents the authoritative source
of user identities and permissions within a
Noctarch instance.

Detailed requirements are documented in
NOC.IAM.REQ.001.

#### 5.1.3 Environment Provider Service

The Environment Provider Service provides authorized
client applications with environment-related information.

**Responsibilities**

- Provide available environments to client applications.
- Provide information about registered environment devices.
- Provide the current environment session context.
- Support synchronization of the active user context
  across registered environment devices.

The Environment Provider Service obtains identity
and environment information through the IAM module.

It does not independently manage user identities,
permissions or environment ownership.

#### 5.1.4 Workflow Provider Service

The Workflow Provider Service is responsible for
the centralized provisioning of workflows.

**Responsibilities**

- Provide available workflow definitions.
- Provide workflow metadata and version information.
- Restrict workflow provisioning according to
  applicable user permissions.
- Provide requested workflows to authorized clients.

Workflow initialization and execution are performed
within the client environment.

#### 5.1.5 Tool Provider Service

The Tool Provider Service is responsible for the
centralized provisioning of tools.

**Responsibilities**

- Provide available tools.
- Provide tool metadata and version information.
- Provide tool packages to authorized clients.
- Restrict tool provisioning according to applicable
  user permissions.

Tool installation, initialization and execution
are performed within the client environment.

#### 5.1.6 Approval Service

The Approval Service manages approval requests
and approval decisions centrally.

**Responsibilities**

- Receive approval requests from client environments.
- Provide pending approval requests to authorized users.
- Validate the identity and authorization of the
  responding user through IAM.
- Store approval decisions.
- Associate approval decisions with the corresponding
  execution plan or action.
- Provide approval results to the requesting
  client environment.

Approval decisions may only be submitted through
individually authenticated personal sessions.

The Approval Service does not execute tools,
workflows or agents.

The local Governance Engine determines whether
an execution requires approval according to the
applicable policies.

#### 5.1.7 Email Service

The Email Service provides email delivery capabilities
to backend components.

**Responsibilities**

- Deliver email verification codes.
- Deliver account recovery messages.
- Provide email delivery results to requesting
  backend components.

The Email Service does not independently manage
user accounts, verification states or authentication
decisions.


### 5.2 Noctarch Client Environment

The client environment contains the components
responsible for device-specific configuration,
resource installation, agent environment
initialization and local execution.

![Client](./assets/Client.png)

#### 5.2.1 Client Application

The Client Application represents the primary
interaction and coordination component within
the client environment.

**Responsibilities**

- Provide user interaction capabilities.
- Communicate with the Noctarch Backend.
- Manage the authenticated user context.
- Coordinate device-specific configuration changes.
- Coordinate resource provisioning and installation.
- Provide configurations to the Agentic System
  Initializer.
- Manage the initialized agent environment.
- Provide the active agent environment to the
  Agent Harness.
- Present execution results to the user.

The Client Application manages the lifecycle of the
agent environment but does not implement the
agent orchestration logic itself.

#### 5.2.2 Configuration Service

The Configuration Service manages the device-specific
configuration of the client environment.

**Responsibilities**

- Create and modify device-specific configurations.
- Manage configured language models.
- Manage configured agents.
- Manage enabled tools and workflows.
- Manage execution-related settings.
- Persist and retrieve local configurations.
- Distinguish between active and pending configurations.

The Configuration Service does not initialize or
execute agents, tools or workflows.

Local configurations must not extend permissions
granted by the central IAM module.

#### 5.2.3 LLM Provider Service

The LLM Provider Service provides a standardized
integration mechanism for external language
model providers.

**Responsibilities**

- Provide access to configured language models.
- Encapsulate provider-specific communication.
- Translate standardized model requests into
  provider-specific requests.
- Translate provider-specific responses into
  standardized responses.
- Handle provider-specific communication errors.

The LLM Provider Service does not manage agent
orchestration or make authorization decisions.

#### 5.2.4 Agentic System Initializer

The Agentic System Initializer constructs an
executable agent environment from the configuration
provided by the Client Application.

**Responsibilities**

- Receive the configuration from the Client Application.
- Validate the provided configuration.
- Initialize configured language models and agents.
- Prepare configured tools and workflows.
- Initialize required runtime components.
- Construct the executable agent environment.
- Return the initialized environment to the
  Client Application.

The Agentic System Initializer is invoked during
initial environment construction and following
configuration changes.

It is not involved in regular agent executions.

The Client Application activates the updated
configuration only after ongoing executions have
completed and the updated agent environment has
been successfully initialized.

#### 5.2.5 Agent Harness

The Agent Harness is responsible for the orchestration
of agent executions within the client environment.

**Responsibilities**

- Process user execution requests.
- Manage the agent execution lifecycle.
- Manage execution contexts.
- Coordinate language model interactions.
- Process model-generated function calls.
- Coordinate delegation between agents.
- Coordinate tool and workflow executions.
- Interact with the Memory component.
- Respect applicable governance decisions.
- Return execution results to the Client Application.

The Agent Harness uses the initialized agent environment
provided by the Client Application.

It does not construct the agent environment,
manage user identities or modify user permissions.

#### 5.2.6 Tool Receiver

The Tool Receiver is responsible for retrieving
authorized tool packages from the backend.

**Responsibilities**

- Request available tool packages.
- Retrieve requested tool packages.
- Retrieve associated tool metadata.
- Report provisioning failures.
- Provide retrieved tool packages to the
  Tool Installer.

The Tool Receiver does not install or execute tools.

#### 5.2.7 Tool Installer

The Tool Installer is responsible for preparing
received tool packages for local usage.

**Responsibilities**

- Validate received tool packages.
- Install tools within the client environment.
- Prepare required tool dependencies.
- Persist installed tool resources and metadata.
- Report installation results.

Installing a tool does not automatically grant
permission to execute it.

#### 5.2.8 Tool Runtime

The Tool Runtime is responsible for executing
initialized tools within the client environment.

**Responsibilities**

- Provide a standardized tool execution mechanism.
- Validate tool execution inputs.
- Verify that applicable authorization and governance
  conditions are satisfied before execution.
- Execute authorized tool operations.
- Process tool execution results.
- Handle tool execution failures.
- Return execution results to the requesting component.

The Tool Runtime can be used by both the Agent Harness
and the Workflow Engine.

#### 5.2.9 Workflow Initializer

The Workflow Initializer prepares provisioned workflow
definitions for local execution.

**Responsibilities**

- Receive workflow definitions.
- Validate workflow structures.
- Identify required tools and dependencies.
- Prepare workflow definitions for the executable
  agent environment.
- Report initialization results.

The Workflow Initializer does not execute workflows.

#### 5.2.10 Workflow Engine

The Workflow Engine is responsible for the controlled
execution of initialized workflows.

**Responsibilities**

- Process workflow execution requests.
- Manage the workflow execution lifecycle.
- Coordinate individual workflow steps.
- Manage execution state and intermediate results.
- Coordinate required tool executions through
  the Tool Runtime.
- Respect applicable governance decisions.
- Handle workflow execution failures.
- Return workflow execution results.

The Workflow Engine must not bypass authorization
or approval requirements when executing workflow steps.

#### 5.2.11 Governance Engine

The Governance Engine evaluates the conditions under
which agents, tools and workflows may be executed.

**Responsibilities**

- Evaluate applicable user permissions.
- Evaluate execution policies.
- Determine whether approval is required.
- Request required approvals through the backend.
- Verify the validity and applicability of
  approval decisions.
- Reject unauthorized or unapproved execution requests.
- Provide deterministic execution decisions to
  requesting runtime components.

The Governance Engine does not assign user permissions
or independently grant approvals.

User permissions originate from IAM, while approval
decisions originate from the central Approval Service.

The corresponding runtime component is responsible
for enforcing the governance decision immediately
before execution.

#### 5.2.12 Memory

The Memory component provides access to information
retained across agent interactions and executions.

**Responsibilities**

- Store relevant user-related information.
- Retrieve information relevant to an execution.
- Associate stored information with the
  corresponding user.
- Restrict access according to applicable permissions.
- Provide relevant information to the Agent Harness.

Memory must remain isolated between users unless
access has been explicitly authorized.

The memory storage model, retention policies and
retrieval mechanisms will be defined separately.

## 6. Component Interactions

The detailed interactions between components will
be specified incrementally during the design and
implementation of the corresponding modules.

The following interaction scenarios are currently
planned for documentation.

| ID | Interaction Scenario | Status |
|---|---|---|
| CI.NOC.001 | Client and Backend Communication | TODO |
| CI.NOC.002 | Identity Domain Initialization | TODO |
| CI.NOC.003 | User Registration and Authentication | TODO |
| CI.NOC.004 | Agent Environment Initialization | TODO |
| CI.NOC.005 | Configuration Activation | TODO |
| CI.NOC.006 | Agent Execution | TODO |
| CI.NOC.007 | Tool Provisioning and Installation | TODO |
| CI.NOC.008 | Tool Execution | TODO |
| CI.NOC.009 | Workflow Provisioning and Initialization | TODO |
| CI.NOC.010 | Workflow Execution | TODO |
| CI.NOC.011 | Approval Process | TODO |
| CI.NOC.012 | Environment Session Synchronization | TODO |

Relevant interactions will be documented using
UML sequence diagrams.

## 7. Data Architecture

The data architecture of Noctarch distinguishes
between centrally managed platform data and locally
maintained client data.

Each component is responsible for the consistency,
integrity and controlled access of its associated data.

### 7.1 Backend Data Storage

The backend maintains data that requires centralized
management, consistent access control or availability
across multiple client applications.

#### 7.1.1 IdentityDB

The IdentityDB contains data associated with the
Identity and Access Management module.

**Stored Data**

- User accounts
- Authentication data
- Roles and permissions
- System ownership information
- Identity domain initialization state
- Registered devices
- Environments
- Environment memberships
- Personal sessions
- Environment sessions
- External identity associations

**Data Owner**

Identity and Access Management (Noctarch.Identity).

Other backend components access identity-related
information through the interfaces provided by IAM.

Direct access to IAM data by unrelated components
is not permitted.

#### 7.1.2 SuperPowersDB

The SuperPowersDB contains centrally managed
resources that can be provisioned to authorized
client applications.

**Stored Data**

- Tool definitions
- Tool metadata
- Tool version information
- Workflow definitions
- Workflow metadata
- Workflow version information
- Resource ownership information
- Resource availability information

**Data Owners**

- Tool Provider Service
- Workflow Provider Service

Each service is responsible for its corresponding
logical data domain.

The physical storage mechanism for executable tool
packages remains to be defined.

#### 7.1.3 Approval Storage

The Approval Storage contains data associated
with approval requests and decisions.

**Stored Data**

- Approval requests
- Approval decisions
- Approval status
- Requesting user references
- Approving user references
- Execution references
- Execution plan or action references
- Approval timestamps
- Approval validity information

**Data Owner**

Approval Service.

Approval decisions must be associated with the
specific execution plan or action for which they
were granted.

### 7.2 Client Data Storage

The client environment maintains data required
for device-specific configuration, resource
installation and local execution.

#### 7.2.1 Local Storage

The Local Storage contains persistent data
associated with the individual client installation.

**Stored Data**

- Device-specific configurations
- Active configuration
- Pending configuration
- Installed tools
- Tool metadata
- Local workflow definitions
- Workflow metadata
- Agent configurations
- Language model configurations
- Execution settings
- Client preferences

The corresponding client components are responsible
for managing their respective logical data areas.

Local Storage does not represent an authoritative
source of user identities or permissions.

#### 7.2.2 Memory Storage

The Memory Storage contains persistent information
retained across agent interactions and executions.

**Stored Data**

- User-related memories
- Interaction-related information
- Execution-related information retained as memory
- Memory ownership information
- Memory metadata

**Data Owner**

Memory component.

Stored memories must remain associated with their
respective owners.

The concrete memory storage technology, retrieval
mechanism and retention policies remain to be defined.

#### 7.2.3 Runtime State

The client application maintains the runtime state
required to coordinate the active agent environment.

**Runtime Data**

- Initialized agent environment
- Active execution contexts
- Agent execution state
- Workflow execution state
- Intermediate execution results
- Active user context

Runtime state is not necessarily persisted.

The persistence and recovery requirements for
interrupted executions remain to be defined.

### 7.3 Data Ownership

Each logical data domain has a defined owner
responsible for its consistency and controlled
modification.

| Data Domain | Responsible Component | Location |
|---|---|---|
| User identities | IAM | Backend |
| Authentication data | IAM | Backend |
| Roles and permissions | IAM | Backend |
| Devices and environments | IAM | Backend |
| Personal and environment sessions | IAM | Backend |
| Tool resources | Tool Provider Service | Backend |
| Workflow resources | Workflow Provider Service | Backend |
| Approval data | Approval Service | Backend |
| Device configuration | Configuration Service | Client |
| Installed tools | Tool Installer | Client |
| Local workflows | Workflow Initializer | Client |
| Agent environment state | Client Application | Client |
| Agent execution state | Agent Harness | Client |
| Workflow execution state | Workflow Engine | Client |
| User memories | Memory | Client |

Logical data ownership does not imply that every
component requires an independent physical database.

Components may share physical storage infrastructure
while maintaining explicitly separated data domains.

### 7.4 Data Isolation

#### 7.4.1 Instance Isolation

Each Noctarch instance maintains its own identity,
resource and configuration domains.

User identities and permissions belonging to one
Noctarch instance must not implicitly grant access
to another instance.

#### 7.4.2 User Isolation

Personal resources, memories and execution contexts
must remain isolated between users unless access
has been explicitly authorized.

Administrative privileges do not implicitly grant
access to personal user data.

#### 7.4.3 Device Isolation

Device-specific configurations and locally installed
resources are maintained within the corresponding
client environment.

A configuration change on one device does not
automatically modify the configuration of another
device.

#### 7.4.4 Execution Isolation

Every agent and workflow execution remains associated
with its initiating user.

Changing the active user of a shared environment
must not transfer ownership of existing executions
or expose their protected execution data.

### 7.5 Sensitive Data

Sensitive data requires protection against
unauthorized access, modification and disclosure.

This includes:

- Password hashes
- Authentication tokens
- Multi-factor authentication secrets
- Email verification codes
- Language model provider credentials
- External service credentials
- Personal user information

Sensitive credentials must not be stored as
unprotected values within ordinary device
configuration files.

Detailed credential protection and secret management
mechanisms are addressed in the Security Architecture.

### 7.6 Open Data Architecture Decisions

| ID | Topic | Status |
|---|---|---|
| DA.NOC.001 | Physical backend database architecture | TODO |
| DA.NOC.002 | Local storage technology | TODO |
| DA.NOC.003 | Memory storage and retrieval technology | TODO |
| DA.NOC.004 | Tool package storage mechanism | TODO |
| DA.NOC.005 | Data retention and deletion policies | TODO |
| DA.NOC.006 | Backup and recovery strategy | TODO |
| DA.NOC.007 | Execution state persistence and recovery | TODO |
| DA.NOC.008 | Secret storage mechanism | TODO |
| DA.NOC.009 | Database migration strategy | TODO |

## 8. Security Architecture

The security architecture of Noctarch separates
identity management, authorization, execution governance
and approval management.

Security decisions must remain independent of
language model outputs.

### 8.1 Identity and Authentication

The Identity and Access Management module represents
the central identity authority of a Noctarch instance.

Noctarch supports local authentication independently
of external identity providers.

External identity providers may be integrated as
additional authentication mechanisms.

Multi-factor authentication is mandatory for the
System Owner and administrators and optional for
regular users.

External identity providers must not determine
internal Noctarch roles or permissions.

Detailed identity and authentication requirements
are documented in NOC.IAM.REQ.001.

### 8.2 Authorization

IAM manages user roles, permissions and authenticated
sessions centrally.

Access to protected resources is restricted according
to the permissions of the authenticated user.

The device configuration determines which capabilities
are locally available but must not extend the
permissions granted by IAM.

Backend components must independently enforce
authorization requirements for protected backend
resources.

### 8.3 Governance and Execution Control

The Governance Engine operates within the client
environment and evaluates concrete execution requests.

Execution decisions are based on:

- Authenticated user context.
- Applicable user permissions.
- Active device configuration.
- Execution policies.
- Approval requirements.
- Valid approval decisions.

The Agent Harness, Tool Runtime and Workflow Engine
must not bypass applicable governance decisions.

Governance decisions must be enforced immediately
before the corresponding protected action is executed.

Language models must not assign permissions,
grant approvals or override execution restrictions.

### 8.4 Approval Management

Approval requests and decisions are managed centrally
by the Approval Service.

The local Governance Engine determines whether
a proposed execution requires approval according
to the applicable policies.

Approval decisions may only be submitted through
individually authenticated personal sessions.

An approval must be associated with the specific
execution plan or action for which it was granted.

Material changes to an approved execution plan
require renewed approval.

The corresponding runtime component must verify
that the required approval is valid before execution.

### 8.5 Trust Boundaries

The architecture distinguishes between the following
trust boundaries:

| Trust Boundary | Description |
|---|---|
| Backend Boundary | Protects centrally managed identities, permissions, approvals and resources. |
| Client Boundary | Contains the local configuration, agent environment and execution components. |
| User Boundary | Separates personal resources, memories and execution contexts. |
| Instance Boundary | Separates independently deployed Noctarch instances. |
| External System Boundary | Separates Noctarch from external model providers, identity providers and tool-related services. |

Client applications must not be implicitly trusted
by the backend.

Language model responses and externally retrieved
content must be treated as untrusted input.

Locally enforced security controls depend on the
integrity of the client environment.

The backend cannot guarantee the enforcement of
local execution restrictions on a compromised device.

The isolation of executable tools and the protection
of the local runtime remain subject to further
architectural decisions.

### 8.6 Secret Management

Sensitive credentials must be protected against
unauthorized access and disclosure.

Relevant secrets include:

- User authentication credentials.
- Authentication and refresh tokens.
- Multi-factor authentication secrets.
- Language model provider API keys.
- External service credentials.
- Backend service credentials.

Secrets must not be included in source code,
public repositories or unprotected configuration files.

Access to secrets must be restricted to the
components and users requiring them.

The concrete secret storage and credential protection
mechanisms will be defined separately.

### 8.7 Security Logging and Traceability

Security-relevant events must be attributable to
the corresponding authenticated identity where
applicable.

Relevant events include:

- Authentication attempts.
- Permission changes.
- Administrative actions.
- System ownership changes.
- Approval requests and decisions.
- Authorization failures.
- Agent and workflow executions.

Security logs must not expose passwords, tokens,
API keys or other protected credentials.

The logging architecture, storage mechanism and
retention requirements remain to be defined.

## 9. Deployment Architecture

Noctarch follows a distributed client-server
deployment architecture.

A centrally operated backend provides shared
management capabilities, while registered client
applications maintain their own local execution
environments.

### 9.1 Backend Deployment

The Noctarch Backend is deployed as an independently
operated application.

The backend contains the following logical components:

- Backend API.
- Identity and Access Management.
- Environment Provider Service.
- Tool Provider Service.
- Workflow Provider Service.
- Approval Service.
- Email Service.

The backend initially follows a modular monolithic
architecture.

Logical components may be developed and versioned
independently without requiring separate runtime
deployments.

The backend requires access to persistent data
storage and the external services necessary for
its configured capabilities.

Noctarch is intended to support self-hosted
backend deployments.

The concrete hosting infrastructure and container
configuration will be defined separately.

### 9.2 Client Deployment

A Noctarch client application is deployed on
an individual device.

Each client installation maintains its own
device-specific configuration and local resources.

The client environment contains the components
required for:

- Configuration management.
- Resource provisioning and installation.
- Agent environment initialization.
- Agent orchestration.
- Tool execution.
- Workflow execution.
- Local governance.
- Memory management.

Multiple client applications may communicate with
the same Noctarch Backend.

A registered device may belong to a logical
environment managed by IAM.

A logical environment may contain multiple devices,
but each device maintains its own local configuration
and execution environment.

The deployment of a client application does not
implicitly grant administrative privileges.

### 9.3 NuGet Package Integration

Suitable software components are developed and
distributed as independently versioned NuGet packages.

NuGet packages are integrated into their corresponding
host applications.

| Component | Target Host |
|---|---|
| Noctarch.Identity | Backend |
| Agent Harness | Client Application |
| Governance Engine | Client Application |
| Tool Runtime | Client Application |
| Workflow Engine | Client Application |

Noctarch.Identity is integrated directly into
the backend and is not deployed as an independent
network service.

Independent package versioning does not imply
independent runtime deployment.

The final package boundaries, dependency structure
and package distribution strategy remain to be
defined.

### 9.4 Instance Deployment

Each independently deployed Noctarch Backend
represents a separate Noctarch instance.

Each instance maintains its own:

- Identity and access management domain.
- System ownership.
- Registered users and devices.
- Environments.
- Resource domains.
- Approval data.

User identities and permissions are scoped to
their corresponding Noctarch instance.

### 9.5 Deployment Diagram

TODO

The detailed deployment diagram will be created
once the hosting infrastructure, supported client
platforms and physical storage architecture have
been defined.

## 10. Architecture Decisions

Architecturally significant decisions are documented
using Architecture Decision Records (ADRs).

Each Architecture Decision Record describes the
decision context, considered alternatives, selected
solution, rationale and resulting consequences.

Architecture decisions are maintained independently
of this document to preserve their individual
decision history.

### 10.1 Architecture Decision Register

| ID | Decision | Status |
|---|---|---|
| ADR.NOC.001 | Central Management and Local Execution | Planned |
| ADR.NOC.002 | Modular Monolithic Backend | Planned |
| ADR.NOC.003 | NuGet-based Module Integration | Planned |
| ADR.NOC.004 | Device-specific Configuration | Planned |
| ADR.NOC.005 | Agent Environment Initialization | Planned |
| ADR.NOC.006 | Deferred Configuration Activation | Planned |
| ADR.NOC.007 | Local Governance and Central Approval Management | Planned |
| ADR.NOC.008 | Logical Data Ownership | Planned |
| ADR.NOC.009 | Language Model Provider Abstraction | Planned |

### 10.2 Module-specific Architecture Decisions

Decisions that exclusively affect an individual
module are documented within the corresponding
module architecture documentation.

The initial module-specific decisions concern
Noctarch.Identity.

| ID | Decision | Status |
|---|---|---|
| ADR.IAM.001 | Internal Software Architecture | Planned |
| ADR.IAM.002 | Authentication and Identity Framework | Planned |
| ADR.IAM.003 | Database and Persistence Technology | Planned |
| ADR.IAM.004 | Backend Integration and Public Interfaces | Planned |
| ADR.IAM.005 | Package Structure and Distribution | Planned |
| ADR.IAM.006 | Testing Strategy | Planned |
| ADR.IAM.007 | Identity Domain Bootstrap Mechanism | Planned |

### 10.3 Decision Lifecycle

Architecture Decision Records may have the
following statuses:

| Status | Description |
|---|---|
| Proposed | A decision has been formulated but not yet accepted. |
| Accepted | The decision has been reviewed and accepted. |
| Rejected | The proposed decision has been rejected. |
| Superseded | The decision has been replaced by another architecture decision. |

Planned Architecture Decision Records have not
yet been created.

Accepted decisions remain documented to preserve
the architectural decision history.

If an accepted decision is replaced, the
corresponding replacement decision must be
referenced.

## 11. Risks and Open Decisions

This chapter documents known architectural risks
and unresolved architecture decisions.

The identified risks and open decisions will be
reviewed continuously throughout the development
of Noctarch.

### 11.1 Architectural Risks

| ID | Risk | Potential Impact | Proposed Mitigation |
|---|---|---|---|
| AR.NOC.001 | Compromised Client Environment | Local authorization and governance controls may be bypassed. | Enforce backend authorization independently and evaluate local runtime isolation mechanisms. |
| AR.NOC.002 | Unauthorized Agent Actions | An agent may attempt to perform unauthorized or harmful operations. | Apply deterministic governance and authorization checks before execution. |
| AR.NOC.003 | Malicious Tool Packages | Installed tools may contain unauthorized or harmful behavior. | Establish package integrity verification and execution isolation mechanisms. |
| AR.NOC.004 | User Context Leakage | Personal resources or memories may become accessible to another user. | Enforce user-specific data and execution isolation. |
| AR.NOC.005 | Configuration Inconsistency | Configuration changes may invalidate ongoing executions. | Activate updated configurations only after execution completion and successful initialization. |
| AR.NOC.006 | External Provider Dependency | Changes or outages of external providers may affect platform capabilities. | Encapsulate provider-specific behavior behind standardized interfaces. |
| AR.NOC.007 | Backend Unavailability | Clients may be unable to validate current permissions or obtain required approvals. | Define explicit offline behavior and deny protected operations when required authorization cannot be established. |
| AR.NOC.008 | Module Dependency Complexity | Independently versioned packages may introduce incompatible dependencies. | Establish explicit contracts, compatibility testing and package versioning rules. |
| AR.NOC.009 | Credential Exposure | Unauthorized access to stored credentials may compromise users or external services. | Define protected secret storage and credential handling mechanisms. |
| AR.NOC.010 | Architectural Scope Growth | Excessive architectural complexity may delay usable development increments. | Develop individual modules incrementally according to their current requirements. |
| AR.NOC.011 | Prompt Injection | Untrusted content may manipulate agent planning or proposed actions. | Treat model outputs and external content as untrusted input and enforce independent execution controls. |

### 11.2 Open Architecture Decisions

#### 11.2.1 Data Architecture

| ID | Topic | Status |
|---|---|---|
| DA.NOC.001 | Physical backend database architecture | Open |
| DA.NOC.002 | Local storage technology | Open |
| DA.NOC.003 | Memory storage and retrieval technology | Open |
| DA.NOC.004 | Tool package storage mechanism | Open |
| DA.NOC.005 | Data retention and deletion policies | Open |
| DA.NOC.006 | Backup and recovery strategy | Open |
| DA.NOC.007 | Execution state persistence and recovery | Open |
| DA.NOC.008 | Secret storage mechanism | Open |
| DA.NOC.009 | Database migration strategy | Open |

#### 11.2.2 Security Architecture

| ID | Topic | Status |
|---|---|---|
| SA.NOC.001 | Authentication framework | Open |
| SA.NOC.002 | Identity domain bootstrap authorization | Open |
| SA.NOC.003 | Token management and session revocation | Open |
| SA.NOC.004 | Tool package integrity verification | Open |
| SA.NOC.005 | Tool execution isolation | Open |
| SA.NOC.006 | Client runtime integrity protection | Open |
| SA.NOC.007 | Governance policy distribution | Open |
| SA.NOC.008 | Offline authorization and governance behavior | Open |
| SA.NOC.009 | Approval validity and verification mechanism | Open |
| SA.NOC.010 | Security logging and audit architecture | Open |
| SA.NOC.011 | Privileged MFA enrollment lifecycle | Open |

#### 11.2.3 Integration Architecture

| ID | Topic | Status |
|---|---|---|
| IA.NOC.001 | Client and backend communication protocols | Open |
| IA.NOC.002 | Environment session synchronization | Open |
| IA.NOC.003 | Approval notification mechanism | Open |
| IA.NOC.004 | Language model provider contracts | Open |
| IA.NOC.005 | Standardized tool contract | Open |
| IA.NOC.006 | Workflow definition format | Open |
| IA.NOC.007 | Environment Provider Service boundary | Open |
| IA.NOC.008 | Approval request and response contracts | Open |

#### 11.2.4 Deployment Architecture

| ID | Topic | Status |
|---|---|---|
| DEP.NOC.001 | Backend hosting infrastructure | Open |
| DEP.NOC.002 | Container deployment architecture | Open |
| DEP.NOC.003 | Supported client platforms | Open |
| DEP.NOC.004 | NuGet package distribution strategy | Open |
| DEP.NOC.005 | Module compatibility and versioning strategy | Open |
| DEP.NOC.006 | Deployment and update mechanism | Open |
| DEP.NOC.007 | Monitoring and observability infrastructure | Open |

### 11.3 Decision Management

Open architecture decisions are evaluated when
they become relevant to the design or implementation
of the corresponding module.

Architecturally significant decisions are documented
using Architecture Decision Records.

Once a decision has been made, the corresponding
entry is updated and linked to the relevant ADR.

Affected architecture documents and requirements
must be reviewed and updated where necessary.

Security-critical decisions must be resolved
before the affected functionality is enabled
for operational use.

## 12. Related Documents

The following documents provide additional
information regarding the product vision,
requirements, architecture and implementation
of Noctarch.

| Document ID | Document | Scope | Status |
|---|---|---|---|
| NOC.VS.001 | Vision and Scope | Noctarch | Draft |
| NOC.IAM.REQ.001 | Identity and Access Management Requirements | IAM | Draft |
| TBD | Identity and Access Management Low Level Design | IAM | Planned |
| TBD | Agent Harness Requirements | Agent Harness | Planned |
| TBD | Agent Harness Low Level Design | Agent Harness | Planned |
| TBD | Governance Requirements | Governance | Planned |
| TBD | Governance Low Level Design | Governance | Planned |
| TBD | Tool Runtime Requirements | Tool Runtime | Planned |
| TBD | Workflow Engine Requirements | Workflow Engine | Planned |
| TBD | Architecture Decision Records | Architecture | Planned |
| TBD | Test Specifications | Quality Assurance | Planned |

Related documents are maintained within the
corresponding project documentation structure.

Detailed module requirements remain the authoritative
source for the required functional behavior.

The High Level Solution Design defines the
architectural solution and must remain consistent
with the applicable requirements.

## 13. Revision History

| Version | Date | Author | Description |
|---|---|---|---|
| 0.1.0 | 2026-12-01 | Kevin Weigel | Initial draft of the High Level Solution Design, including architectural drivers, architecture principles, component architecture, data architecture, security architecture and deployment architecture. |