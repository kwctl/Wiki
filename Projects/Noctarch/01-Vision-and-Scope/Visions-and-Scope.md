# Noctarch | Vision and Scope

## Document Information

| Attribute | Value |
|---|---|
| Document ID | NOC.VS.001 |
| Version | 0.1.0 |
| Status | Draft |
| Author | Kevin Weigel |
| Created | 2026-12-01 |
| UpdatedAt | 2026-12-01 |
| Product | Noctarch |

## 1. Background and Problem Statement

Agent-based applications can combine language models, tools
and automated workflows to perform complex tasks. However,
integrating these capabilities into a consistent system
requires coordination between model providers, execution
mechanisms, user identities, permissions and human
approval processes.

When these responsibilities are not explicitly separated,
it becomes difficult to control which resources an agent
may access, determine who authorized an action, attribute
an execution to a user or change the underlying model
provider without affecting the application.

Shared devices introduce an additional challenge:
multiple individuals may interact with the same environment,
while their personal resources, permissions and ongoing
executions must remain attributable to the correct user.

Noctarch addresses these challenges through a modular,
self-hostable agent platform with explicit identity,
orchestration, execution and governance responsibilities.

## 2. Product Vision

Noctarch aims to provide an open-source, modular platform
that enables individuals and developers to configure,
orchestrate and execute AI agents, tools and workflows
across multiple language model providers while retaining
control over identities, resource access and execution
decisions.

The platform is intended to combine the flexibility of
AI-driven task planning with deterministic authorization
and execution controls.

Users should be able to interact with agents through
personal or shared clients without losing control over
their personal data, permissions or ongoing executions.

Noctarch is designed to reduce dependence on individual
model providers and external workflow orchestration
platforms through standardized interfaces and independently
maintained components.

## 3. Product Objectives

| ID | Objective | Intended outcome |
|---|---|---|
| OBJ.NOC.001 | Provider Independence | Multiple language model providers can be integrated without embedding provider-specific logic into the core orchestration process. |
| OBJ.NOC.002 | Controlled Agent Execution | Agents can plan and execute tasks within explicitly authorized boundaries. |
| OBJ.NOC.003 | Extensible Automation | Developers can integrate tools and workflows through standardized contracts. |
| OBJ.NOC.004 | Human Oversight | Users retain control over proposed execution plans and actions requiring explicit approval. |
| OBJ.NOC.005 | Identity and Access Control | Users, permissions, sessions and protected resources are managed consistently across the platform. |
| OBJ.NOC.006 | Personal and Shared Interaction | Multiple devices can participate in shared environments while personal sessions remain independent. |
| OBJ.NOC.007 | Traceability | Executions, actions, approval decisions and resource usage can be attributed to their responsible users. |
| OBJ.NOC.008 | Modular Architecture | Components can evolve independently and suitable libraries can be distributed as NuGet packages. |
| OBJ.NOC.009 | Deployment Autonomy | Users can operate their own Noctarch instances without relying on a mandatory centrally hosted Noctarch service. |

## 4. Target Groups and Stakeholders

| Stakeholder | Description | Primary Interest |
|---|---|---|
| End User | Individual interacting with Noctarch through a client application. | Convenient and controlled execution of personal tasks. |
| System Owner | Individual holding the highest administrative authority within a Noctarch instance. | Secure initialization, ownership and administrative control. |
| Administrator | Individual responsible for authorized platform administration. | Management of users, configurations, environments and permissions. |
| Environment Owner | Individual responsible for an assigned environment within the applicable permissions. | Controlled management of shared devices and sessions. |
| Developer | Individual developing, extending or integrating Noctarch. | Stable interfaces, maintainability, extensibility and reusable components. |

The initial target group consists of individuals and
developers operating personal or shared self-hosted
environments.

Broader commercial or enterprise target groups have
not yet been defined.

## 5. Product Scope

### 5.1 In Scope

| Capability | Description |
|---|---|
| Identity and Access Management | Manage identities, authentication, authorization, roles, permissions, devices, environments and sessions. |
| Agent Harness | Manage agent execution, context, model interactions, function calls and delegation between agents. |
| Model Integration | Integrate configured language model providers through standardized provider interfaces and model selection mechanisms. |
| Tool Runtime | Register and execute tools through standardized contracts under applicable authorization and execution controls. |
| Workflow Engine | Define and execute workflows, including workflows proposed by agents and approved by users. |
| Governance | Evaluate execution policies, enforce authorization boundaries and manage approval requirements independently of model decisions. |
| Configuration Management | Manage platform configurations, agents, tools, models, workflows and policies. |
| Client Integration | Support individually authenticated personal clients and shared environment clients. |
| Notifications and Approvals | Deliver relevant execution notifications and enable approval decisions through individually authenticated personal sessions. |
| Execution Traceability | Associate execution records, relevant actions and resource usage with the initiating user. |

### 5.2 Out of Scope

- Development or training of foundation language models.
- Replacement of external applications and services
  accessed through tools.
- Unrestricted autonomous execution that bypasses
  authorization or approval requirements.
- A mandatory dependency on a single language model
  provider or an external workflow engine.
- Commercial billing, marketplace functionality and
  centrally managed hosting services.
- Generalization of Noctarch.Identity into a standalone,
  application-independent IAM framework.

The future inclusion of additional commercial capabilities
or independently maintained generic frameworks remains
undecided.

## 6. Product Principles

### 6.1 Human Control

Agent-generated execution plans require user approval
before execution.

Critical actions require individual approval, and
material changes to approved plans require renewed
approval.

### 6.2 Deterministic Governance

Authorization and approval requirements are enforced
by the platform and cannot be overridden by a
language model.

### 6.3 Identity Isolation

Personal resources, permissions and sessions remain
associated with the relevant user and Noctarch instance.

Administrative privileges do not implicitly grant
access to personal resources belonging to other users.

### 6.4 Execution Attribution

Every agent and workflow execution remains attributable
to its initiating user.

Changing the active user of a shared environment does
not transfer ownership of existing executions.

### 6.5 Provider Independence

Provider-specific behavior is encapsulated behind
defined interfaces.

The core platform is designed independently of
individual language model providers.

### 6.6 Modularity

Responsibilities are separated through explicit
module boundaries and contracts.

Suitable software components may be distributed
and maintained as independently versioned
NuGet packages.

### 6.7 Self-Hosting

Independent Noctarch instances maintain their own
identity and configuration domains.

Users retain control over their deployment environment.

### 6.8 Open Source Development

Source code and engineering documentation are intended
to be publicly accessible.

The specific open-source license remains to be selected.

## 7. Initial Development Scope

### 7.1 First Development Increment

| Attribute | Value |
|---|---|
| Module | Noctarch.Identity |
| Status | In Development |
| Requirements Specification | NOC.IAM.REQ.001 |
| Release Version | TBD |

Noctarch.Identity provides the identity and access
management foundation required by the other Noctarch
modules.

It is initially developed for Noctarch rather than
as a generic identity and access management framework.

The initial implementation increment covers:

- Establishment of the software project structure.
- Identity persistence.
- Local user registration.
- Registration data validation.
- Email verification.
- Secure identity domain initialization.
- Establishment of the initial System Owner.
- Authentication.
- Authorization controls required to protect these
  capabilities.

The broader Identity and Access Management scope includes:

- User account lifecycle management.
- Role and permission management.
- Administrative privilege management.
- System ownership transfer.
- Multi-factor authentication.
- External identity provider integration.
- Resource access management.
- Device registration and management.
- Environment management.
- Personal session management.
- Environment session management.
- Identity provisioning to other Noctarch modules.

These capabilities will be refined and implemented
incrementally.

The initial implementation increment is not equivalent
to a production-ready Identity and Access Management
release.

Privileged access must not be enabled without the
required multi-factor authentication and authorization
controls.

### 7.2 Subsequent Development Increments

The following modules remain within the overall
product vision:

- Agent Harness.
- Model Integration.
- Tool Runtime.
- Workflow Engine.
- Governance.
- Configuration Management.
- Client Applications.
- Notification Management.

Their detailed requirements, implementation scope
and release sequence will be defined separately.

No committed release dates are established by
this document.

## 8. Success Criteria

The following proposed success criteria describe
observable outcomes of the product vision.

Detailed acceptance criteria are defined within
the corresponding module requirements specifications.

| ID | Success Criterion |
|---|---|
| SC.NOC.001 | An independently deployed instance can establish an authorized System Owner and authenticate local users without requiring an external identity provider. |
| SC.NOC.002 | Users cannot access protected resources without the required permissions. |
| SC.NOC.003 | Users can select between configured language model providers without changing core orchestration logic. |
| SC.NOC.004 | Registered tools can be integrated through standardized tool contracts and executed subject to applicable authorization. |
| SC.NOC.005 | An agent-proposed workflow cannot execute before the required plan approval, and critical actions cannot bypass individual approval. |
| SC.NOC.006 | Changing the active user of a shared environment does not change ownership of ongoing executions. |
| SC.NOC.007 | Approval decisions can only be submitted through individually authenticated personal sessions. |
| SC.NOC.008 | Relevant execution records identify the initiating user. |

## 9. Assumptions, Dependencies and Constraints

### 9.1 Assumptions

- Noctarch is intended to support self-hosted deployments.
- Users retain control over their Noctarch instances.
- External identity providers are optional.
- The platform is developed incrementally.
- Suitable software components may be distributed
  as NuGet packages.
- Product-level engineering documentation is maintained
  within a central documentation repository.

### 9.2 Dependencies

- External language model APIs may require network
  access, credentials and provider-specific usage fees.
- Email verification and password recovery require
  a configured email delivery mechanism.
- External integrations depend on the interfaces
  and availability of the corresponding providers.
- Individual Noctarch modules depend on explicitly
  defined integration contracts.

### 9.3 Constraints

- Authentication and security mechanisms should rely
  on established standards and libraries rather
  than custom cryptographic implementations.
- External identity providers must not determine
  internal Noctarch roles or permissions.
- Language models must not bypass deterministic
  authorization or governance mechanisms.
- The current implementation direction is C# and .NET.
- Concrete technology decisions are documented
  through Architecture Decision Records.
- Package boundaries and repository boundaries
  are treated as separate architectural decisions.

## 10. Risks and Open Decisions

| ID | Topic | Description | Status |
|---|---|---|---|
| RISK.NOC.001 | Scope Growth | The breadth of the platform may delay a usable first release unless development increments remain focused. | Open |
| RISK.NOC.002 | Agent Security | Model-generated plans and function calls represent untrusted inputs requiring appropriate governance and execution controls. | Open |
| RISK.NOC.003 | IAM Initialization | The bootstrap authorization mechanism and exact timing of mandatory privileged MFA remain undecided. | Open |
| RISK.NOC.004 | Email Verification | Verification code length, attempt limits, resend limits and single-use behavior require specification. | Open |
| RISK.NOC.005 | Environment Sessions | Existing domain requirements concerning exactly one active user and at most one active user require reconciliation with logout and inactive environments. | Open |
| RISK.NOC.006 | Resource Isolation | Detailed permission semantics and cross-module enforcement contracts remain to be specified. | Open |
| RISK.NOC.007 | Packaging | Final NuGet package boundaries, versioning and public API contracts remain open. | Open |
| RISK.NOC.008 | Licensing | The open-source license has not yet been selected. | Open |
| RISK.NOC.009 | Quality Objectives | Quantitative security, performance, availability and scalability targets have not yet been established. | Open |

## 11. Related Documents

| Document | Reference | Status |
|---|---|---|
| Identity and Access Management Requirements | NOC.IAM.REQ.001 | Draft |
| System Architecture | TBD | In Development |
| Architecture Decision Records | TBD | Planned |
| Agent Harness Requirements | TBD | Planned |
| Governance Requirements | TBD | Planned |
| Workflow Engine Requirements | TBD | Planned |
| Tool Runtime Requirements | TBD | Planned |
| Test Specifications | TBD | Planned |

## 12. Revision History

| Version | Date | Author | Description |
|---|---|---|---|
| 0.1.0 | 2026-12-01 | Kevin Weigel | Initial draft of the product vision, scope, objectives and first development increment. |