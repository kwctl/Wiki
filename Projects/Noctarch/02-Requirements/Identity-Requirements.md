#Noctarch | Identity & Access Management

## Document Information

| Attribute | Value |
|---|---|
| Document ID | NOC.IAM.REQ.001 |
| Version | 0.2.0 |
| Status | Draft |
| Author | Kevin Weigel |
| Created | 2026-12-01 |
| Module | Noctarch.Identity |
| UpdatedAt | 2026-12-01 |

## 1. Purpose and Objectives

The purpose of the Identity and Access Management module is to ensure that the system can reliably identify and authenticate the user interacting with the Noctarch platform.

Based on the authenticated user identity and associated permissions, the Agent Harness shall only access authorized information, tools, workflows, data, and registered LLM providers.

This ensures that execution contexts, resource usage, incurred costs, and performed actions are correctly attributed to the respective user.

### 1.1 Objectives

- Reliable user identification and authentication.
- Controlled access to system resources and capabilities.
- Isolation of personal data and execution contexts.
- Accurate attribution of resource usage and costs.
- Traceability of user actions and approval decisions.
- Consistent user identity across registered environment devices.
- Secure initialization of the Noctarch identity domain.
- Controlled establishment and transfer of system ownership.
- Controlled assignment and revocation of administrative privileges.
- Isolation of user identities and permissions between Noctarch instances.

## 2. Scope

The Identity and Access Management is responsible for managing user identities, access permission, registered devices and user sessions within the Noctarch platform.

### 2.1 In Scope

- User Registration
- User Authentication
- User Authorization
- Role and Permissions
- Device Registration
- Environment management
- Personal session management
- Environment session management
- Synchronization of the active user accross environment devices
- Provision of authenticated user identities to other Noctarch modules
- Revocation of access permissions and sessions
- Identity domain initialization
- System ownership management
- Administrative role assignment and revocation
- Instance-specific identity and access management

### 2.2 Out of Scope

- Agent Orchestration
- Tool registration and execution
- LLM provider management
- Cost calculation and billing
- Approval process orchestration
- Notification management

## 3. Stakeholder

|ID|Stakeholder|Description|Interest|
|---|---|---|---|
|ST.IAM.001|Administrator|Person responsible for managing the Noctarch platform|Secure and controlled management of users, devices, roles and permissions|
|ST.IAM.002|Registered User| Person using the Noctarch Platform|Secure access to authorized resources, personal data and execution contexts.|
|ST.IAM.003|Environment Owner|Person responsible for managing an environment.| Contoll over the environment devices and authorized users and active sessions|
|ST.IAM.004|Developer|Person responsible for developing and maintaining Noctarch.| Maintainability, extenseability and secure integration of the IAM Module|
| ST.IAM.005 | System Owner | Person holding the highest administrative authority within a Noctarch instance. | Secure system initialization, ownership management and controlled assignment of administrative privileges. |

## 4. System Kontext

The IAM Module operates within the Noctarch platform and provides identity, authorization, device management and session management capabilities.

The module interacts with users, client applications and other Noctarch modules to establish authenticated identies and controll access to protected resources.

### 4.1 System Boundary

The following capabilities are located within the system boundary:

- User Identity Management
- Authentication
- Authorization
- Role and Permission Management
- Device Management
- Environment Management
- Personal Session Management
- Environment Session Management
- Identity Domain Initialization
- System Ownership Management

### 4.2 Context Elements

| ID | Context Element | Interaction |
|---|---|---|
| CTX.IAM.001 | Registered User | Authenticates and accesses authorized resources. |
| CTX.IAM.002 | Administrator | Manages system identities and permissions. |
| CTX.IAM.003 | Environment Owner | Manages environments, members and registered devices. |
| CTX.IAM.004 | Personal Client | Establishes individual user sessions. |
| CTX.IAM.005 | Environment Client | Participates in a shared environment session. |
| CTX.IAM.006 | Agent Harness | Consumes authenticated user identities and authorization information. |
| CTX.IAM.007 | Governance | Consumes identity and permission information for execution and approval decisions. |
| CTX.IAM.008 | Configurator | Provides administrative access to IAM capabilities. |
| CTX.IAM.009 | Workflow Engine | Consumes identity and authorization information for workflow execution. |
| CTX.IAM.010 | System Owner | Initializes the identity domain, manages administrative role assignments and transfers system ownership. |


The following diagram illustrates the system boundary of the IAM module and its interactiosn with relevant context elements.

![IAM System Context Diagram](./assets/IAM-System-Context-Boundary.png)


## 5. Domain Requirements

Domain requirements describe the business rules and principles that govern identity and access management within the Noctarch platform, independently of their technical implementation.

| ID | Version | Status | Domain Requirement |
|---|---|---|---|
| DR.IAM.001 | 2.1 | Draft | Only the System Owner and administrators are permitted to create environments. |
| DR.IAM.002 | 1.0 | Draft | An environment may have at most one active user at any given time. |
| DR.IAM.003 | 1.0 | Draft | All shared devices assigned to the same environment operate within the same active user context. |
| DR.IAM.004 | 1.0 | Draft | Personal user sessions are independent of environment sessions. |
| DR.IAM.005 | 1.0 | Draft | Users may only access resources for which they have authorization. |
| DR.IAM.006 | 1.0 | Draft | Every agent and workflow execution is attributable to its initiating user. |
| DR.IAM.007 | 1.0 | Draft | Changing the active user of an environment does not affect the ownership of ongoing executions. |
| DR.IAM.008 | 1.0 | Draft | Approval decisions may only be performed through individually authenticated personal sessions. |
| DR.IAM.009 | 1.0 | Draft | Users may register independently without an invitation from an administrator. |
| DR.IAM.010 | 2.1 | Draft | The System Owner and administrators may create multiple environments. |
| DR.IAM.011 | 1.0 | Draft | Registered users may access environments without requiring an individual invitation, subject to applicable access permissions. |
| DR.IAM.012 | 1.0 | Draft | Users may share their personal resources with other registered users. |
| DR.IAM.013 | 1.0 | Draft | Every environment must have exactly one active user. |
| DR.IAM.014 | 1.0 | Draft | Global administrators are permitted to manage environments regardless of ownership. |
| DR.IAM.015 | 1.0 | Draft | A registered device may be assigned to at most one environment at a time. |
| DR.IAM.016 | 1.0 | Draft | An environment may contain multiple registered devices. |
| DR.IAM.017 | 2.1 | Draft | The System Owner and administrators may create environments for individual devices. |
| DR.IAM.018 | 1.0 | Draft | Registered users may view environments they are authorized to access. |
| DR.IAM.019 | 1.0 | Draft | Registered users may register their own devices within authorized environments. |
| DR.IAM.020 | 1.0 | Draft | Every initialized Noctarch instance must have exactly one System Owner. |
| DR.IAM.021 | 1.0 | Draft | Newly registered users receive the User role by default. |
| DR.IAM.022 | 1.0 | Draft | Only the System Owner may assign the Administrator role. |
| DR.IAM.023 | 1.0 | Draft | Only the System Owner may revoke the Administrator role. |
| DR.IAM.024 | 1.0 | Draft | The System Owner may transfer system ownership to another registered user. |
| DR.IAM.025 | 1.0 | Draft | Users may not elevate their own privileges without authorization. |
| DR.IAM.026 | 1.0 | Draft | Administrative privileges do not implicitly grant access to personal resources of other users. |
| DR.IAM.027 | 1.0 | Draft | User identities and role assignments are scoped to a Noctarch instance. |
| DR.IAM.028 | 1.0 | Draft | Multiple users may access the same Noctarch instance through separate client applications. |
| DR.IAM.029 | 1.0 | Draft | Installing a client application does not grant administrative privileges. |
| DR.IAM.030 | 1.0 | Draft | Each Noctarch instance maintains its own identity and access management domain. |
| DR.IAM.031 | 1.0 | Draft | The initial System Owner may only be established through an authorized initialization process. |
| DR.IAM.032 | 1.0 | Draft | Initial system ownership establishment may only occur once per Noctarch instance. |
| DR.IAM.033 | 1.0 | Draft | Users may not determine their own role during regular account registration. |
| DR.IAM.034| 1.0 | Draft | Local user registration requires an email address, a password and a username.|
| DR.IAM.035| 1.0 | Draft| Users must verify their email adress.|
| DR.IAM.036| 1.0 | Draft| Users may delete their own user accounts.|
| DR.IAM.037| 1.0 | Draft| System owners may delete their own user account after assigning a new user the system owner role.|
| DR.IAM.038| 1.0 | Draft| System owners and administrators may deactivate registered user accounts except the system owner account.|
| DR.IAM.039| 1.0 | Draft| Users must be able to recover their access to their local accounts if they forgot their password.|
| DR.IAM.040 | 0.1.1 | Draft | An existing registered user may become the initial System Owner through an authorized initialization process. |
| DR.IAM.041| 1.0 | Draft| Regular user registration and authentication must be available before identity domain initialization|
| DR.IAM.042 | 0.1.0 | Draft | Regular user capabilities other than registration and authentication must remain unavailable until identity domain initialization is completed. |
| DR.IAM.043 | 0.1.0 | Draft | Multi-factor authentication is mandatory for the System Owner and administrators. |
| DR.IAM.044 | 0.1.0 | Draft | Multi-factor authentication is optional for regular users. |
| DR.IAM.045 | 0.1.0 | Draft | Users must be able to authenticate independently of external identity providers. |
| DR.IAM.046 | 0.1.0 | Draft | Users may authenticate through configured external identity providers. |
| DR.IAM.047 | 0.1.0 | Draft | Every user must have a unique internal identity within a Noctarch instance, regardless of the authentication method. |
| DR.IAM.048 | 0.1.0 | Draft | External identity providers must not determine internal Noctarch roles or permissions. |
| DR.IAM.049 | 0.1.0 | Draft | Multiple authentication methods may be associated with the same internal user identity. |
| DR.IAM.050 | 0.1.0 | Draft | Email addresses must be unique within a Noctarch instance. |
| DR.IAM.051 | 0.1.0 | Draft | Usernames must be unique within a Noctarch instance. |
| DR.IAM.052 | 0.1.0 | Draft | Local account passwords must contain at least 15 characters. |
| DR.IAM.053 | 0.1.0 | Draft | Known compromised passwords must not be accepted. |
| DR.IAM.054 | 0.1.0 | Draft | Passwords must not be subject to mandatory character composition rules. |
| DR.IAM.055 | 0.1.0 | Draft | Passwords may contain spaces and Unicode characters. |
| DR.IAM.056 | 0.1.0 | Draft | Unverified users may only access functionality required for email verification. |
| DR.IAM.057 | 0.1.0 | Draft | Email verification must be performed using a verification code delivered to the registered email address. |
| DR.IAM.058 | 0.1.0 | Draft | Email verification codes are valid for 24 hours after issuance. |
| DR.IAM.059 | 0.1.0 | Draft | Users may request a new email verification code. |
| DR.IAM.060 | 0.1.0 | Draft | Issuing a new email verification code invalidates all previously issued verification codes for the same verification process. |
| DR.IAM.061 | 0.1.0 | Draft | A changed email address must be verified again. |
| DR.IAM.062 | 0.1.0 | Draft | The initial System Owner must have a verified email address before identity domain initialization can be completed. |
| DR.IAM.063 | 0.1.0 | Draft | Usernames must contain at least 5 and at most 20 characters. |
| DR.IAM.064 | 0.1.0 | Draft | Each permission must have a permission key and a description containing at least one non-whitespace character. |
| DR.IAM.065 | 0.1.0 | Draft | Permission keys must contain at least 5 and at most 20 characters and must not contain whitespace. |
| DR.IAM.066 | 0.1.0 | Draft | Permission descriptions must contain at least 10 and at most 50 characters. |
| DR.IAM.067 | 0.1.0 | Draft | Only the System Owner and users with the Administrator role may register new permissions. |

## 6. Functional Requirements

Functional requirements describe the observable behavior
and capabilities that the IAM module shall provide.

## 6. Functional Requirements

Functional requirements describe the observable behavior
and capabilities that the IAM module shall provide.

## 6. Functional Requirements

Functional requirements describe the observable behavior
and capabilities that the IAM module shall provide.

### 6.1 System Initialization

#### FR.IAM.001 | Initialization Status

| Attribute | Value |
|---|---|
| Version | 0.1.0 |
| Status | Draft |
| Priority | Must Have |
| Source | DR.IAM.020, DR.IAM.032 |
| Author | Kevin Weigel |
| Created | 2026-12-01 |
| Updated | 2026-12-01 |
| Dependencies | None |

**Requirement**

The system shall provide the current initialization
status of the Noctarch identity domain.

**Rationale**

Distinguish between an uninitialized identity domain
and an identity domain ready for regular operation.

**Acceptance Criteria**

Scenario 1: Uninitialized instance

- Given a newly installed Noctarch instance.
- When the initialization status is requested.
- Then the system reports the instance as uninitialized.

Scenario 2: Initialized instance

- Given a successfully initialized Noctarch instance.
- When the initialization status is requested.
- Then the system reports the instance as initialized.

Scenario 3: System restart

- Given an initialized Noctarch instance.
- When the system is restarted.
- Then the initialization status remains unchanged.


#### FR.IAM.002 | Initialization Authorization

| Attribute | Value |
|---|---|
| Version | 0.2.0 |
| Status | Draft |
| Priority | Must Have |
| Source | DR.IAM.031, DR.IAM.025 |
| Author | Kevin Weigel |
| Created | 2026-12-01 |
| Updated | 2026-12-01 |
| Dependencies | FR.IAM.001 |

**Requirement**

The system shall permit identity domain initialization
only to authorized individuals.

**Rationale**

Prevent unauthorized individuals from establishing
initial system ownership or elevating their privileges.

**Acceptance Criteria**

Scenario 1: Authorized initialization

- Given an uninitialized Noctarch instance.
- And an individual authorized to initialize the instance.
- When the individual requests initialization.
- Then the system permits the initialization process.

Scenario 2: Unauthorized initialization

- Given an uninitialized Noctarch instance.
- And an unauthorized individual.
- When the individual requests initialization.
- Then the system rejects the request.
- And no System Owner role is assigned.

Scenario 3: Registered user without initialization authorization

- Given an uninitialized Noctarch instance.
- And an authenticated registered user.
- And the user is not authorized to initialize the instance.
- When the user requests initialization.
- Then the system rejects the request.
- And the existing role assignments remain unchanged.


#### FR.IAM.003 | Initial System Owner Establishment

| Attribute | Value |
|---|---|
| Version | 0.4.0 |
| Status | Draft |
| Priority | Must Have |
| Source | DR.IAM.020, DR.IAM.031, DR.IAM.040 |
| Author | Kevin Weigel |
| Created | 2026-12-01 |
| Updated | 2026-12-01 |
| Dependencies | FR.IAM.002 |

**Requirement**

The system shall allow the initial System Owner
to be established using either a newly created
user account or an existing registered user account
during authorized identity domain initialization.

**Rationale**

Establish the initial administrative authority
while allowing existing registered users to
become the initial System Owner without requiring
the creation of an additional user account.

**Acceptance Criteria**

Scenario 1: Establishment using a new user account

- Given an uninitialized identity domain.
- And an authorized initialization request.
- When valid account data is submitted.
- And the applicable account verification requirements
  are fulfilled.
- Then the system creates a new user account.
- And assigns the System Owner role to the account.

Scenario 2: Establishment using an existing user account

- Given an uninitialized identity domain.
- And an authorized initialization request.
- And an existing registered user account.
- When control of the existing account is successfully
  verified.
- And the applicable account verification requirements
  are fulfilled.
- Then the system assigns the System Owner role
  to the existing user account.
- And no additional user account is created.

Scenario 3: Invalid account data

- Given an uninitialized identity domain.
- And an authorized initialization request.
- When invalid account data is submitted for a new account.
- Then the system rejects the submitted data.
- And no System Owner role is assigned.

Scenario 4: Missing account data

- Given an uninitialized identity domain.
- And an authorized initialization request.
- When required account data for a new account is missing.
- Then the system rejects the request.
- And no System Owner role is assigned.

Scenario 5: Failed account verification

- Given an uninitialized identity domain.
- And an authorized initialization request.
- When control of the selected existing user account
  cannot be verified.
- Then the system rejects the request.
- And the existing role assignments remain unchanged.


#### FR.IAM.004 | Initialization Completion

| Attribute | Value |
|---|---|
| Version | 0.2.0 |
| Status | Draft |
| Priority | Must Have |
| Source | DR.IAM.020, DR.IAM.032, DR.IAM.062 |
| Author | Kevin Weigel |
| Created | 2026-12-01 |
| Updated | 2026-12-01 |
| Dependencies | FR.IAM.003, FR.IAM.012 |

**Requirement**

The system shall mark the identity domain as
initialized only after the initial System Owner
has been successfully established and the
System Owner's email address has been verified.

**Rationale**

An initialized identity domain requires an
established administrative authority.

An unverified email address could compromise
the recovery of the System Owner account,
potentially resulting in the loss of access
to the highest administrative authority.

**Acceptance Criteria**

Scenario 1: Successful initialization

- Given an authorized initialization process.
- And the initial System Owner has been
  successfully established.
- And the System Owner's email address is verified.
- When all applicable initialization conditions
  are satisfied.
- Then the system marks the identity domain
  as initialized.

Scenario 2: Missing System Owner

- Given an initialization process in which
  the initial System Owner could not be established.
- When initialization completion is requested.
- Then the system rejects the completion request.
- And the identity domain remains uninitialized.

Scenario 3: Unverified System Owner email address

- Given a successfully established initial
  System Owner with an unverified email address.
- When initialization completion is requested.
- Then the system rejects the completion request.
- And the identity domain remains uninitialized.


#### FR.IAM.005 | Reinitialization Prevention

| Attribute | Value |
|---|---|
| Version | 0.1.0 |
| Status | Draft |
| Priority | Must Have |
| Source | DR.IAM.020, DR.IAM.032 |
| Author | Kevin Weigel |
| Created | 2026-12-01 |
| Updated | 2026-12-01 |
| Dependencies | FR.IAM.001, FR.IAM.004 |

**Requirement**

The system shall reject subsequent initialization
requests after successful identity domain initialization.

**Rationale**

Prevent unauthorized replacement or duplication
of the initial System Owner.

**Acceptance Criteria**

Scenario 1: Repeated initialization

- Given an initialized Noctarch instance.
- When another initialization is requested.
- Then the system rejects the request.
- And the existing System Owner remains unchanged.

Scenario 2: Concurrent initialization

- Given an uninitialized Noctarch instance.
- When multiple valid initialization requests are
  submitted concurrently.
- Then at most one initialization request succeeds.
- And exactly one System Owner exists if initialization
  succeeds.


#### FR.IAM.006 | Remote Initialization

| Attribute | Value |
|---|---|
| Version | 0.2.0 |
| Status | Draft |
| Priority | Must Have |
| Source | Stakeholder Decision, DR.IAM.031 |
| Author | Kevin Weigel |
| Created | 2026-12-01 |
| Updated | 2026-12-01 |
| Dependencies | FR.IAM.002, FR.IAM.005 |

**Requirement**

The system shall allow authorized individuals to
initialize the identity domain from a remote client.

**Rationale**

Enable secure initialization of remotely hosted
Noctarch instances without requiring local access.

**Acceptance Criteria**

Scenario 1: Authorized remote initialization

- Given an uninitialized identity domain.
- And an authorized individual using a remote client.
- When the individual submits a valid initialization request.
- Then the system permits the initialization process.

Scenario 2: Unauthorized remote initialization

- Given an uninitialized identity domain.
- And an unauthorized individual using a remote client.
- When the individual requests initialization.
- Then the system rejects the request.
- And no System Owner role is assigned.
- And existing role assignments remain unchanged.

Scenario 3: Remote reinitialization

- Given an initialized identity domain.
- When an individual requests initialization from
  a remote client.
- Then the system rejects the request.
- And the existing System Owner remains unchanged.


#### FR.IAM.007 | Initialization Rollback

| Attribute | Value |
|---|---|
| Version | 0.2.0 |
| Status | Draft |
| Priority | Must Have |
| Source | Stakeholder Decision, DR.IAM.020, DR.IAM.040 |
| Author | Kevin Weigel |
| Created | 2026-12-01 |
| Updated | 2026-12-01 |
| Dependencies | FR.IAM.003, FR.IAM.004 |

**Requirement**

The system shall revert all identity domain state
changes performed by an unsuccessful initialization
attempt.

**Rationale**

Prevent inconsistent identity domain states and
enable subsequent initialization attempts without
affecting user accounts that existed before
initialization.

**Acceptance Criteria**

Scenario 1: Initialization failure using a new account

- Given an ongoing initialization process.
- And a new user account has been created as part
  of the initialization process.
- When the initialization process fails.
- Then the system removes the newly created user account.
- And reverts all associated role assignments.
- And the identity domain remains uninitialized.

Scenario 2: Initialization failure using an existing account

- Given an ongoing initialization process.
- And an existing registered user account has been
  assigned the System Owner role.
- When the initialization process fails.
- Then the system revokes the assigned System Owner role.
- And restores the role assignments that existed
  before the initialization attempt.
- And preserves the existing user account.
- And the identity domain remains uninitialized.

Scenario 3: Initialization retry

- Given a successfully reverted initialization attempt.
- When a new authorized initialization request is submitted.
- Then the system permits a new initialization attempt.

Scenario 4: Existing user preservation

- Given registered users existing before initialization.
- When an initialization attempt fails.
- Then the system preserves all previously existing
  user accounts.
- And reverts any changes made to these accounts
  by the failed initialization attempt.

Scenario 5: Initialization interruption

- Given an ongoing initialization process.
- When the system is interrupted before initialization
  has been successfully completed.
- Then the system restores a consistent uninitialized
  identity domain state upon recovery.
- And permits a subsequent authorized initialization attempt.


### 6.2 User Management

#### FR.IAM.008 | User Registration

| Attribute | Value |
|---|---|
| Version | 0.1.0 |
| Status | Draft |
| Priority | Must Have |
| Source | DR.IAM.009 |
| Author | Kevin Weigel |
| Created | 2026-12-01 |
| Updated | 2026-12-01 |
| Dependencies | None |

**Requirement**

The system shall allow individuals to create a user
account without requiring an invitation from an
administrator.

**Rationale**

Enable independent registration of new users within
the Noctarch platform.

**Acceptance Criteria**

Scenario 1: Successful registration

- Given an individual without a registered account.
- When the individual submits valid registration data.
- Then the system creates a user account.

Scenario 2: Invalid registration data

- Given an individual without a registered account.
- When the individual submits invalid registration data.
- Then the system rejects the registration request.
- And no user account is created.

Scenario 3: Registration without invitation

- Given an individual without an administrator invitation.
- When the individual submits valid registration data.
- Then the system creates a user account.


#### FR.IAM.009 | Registration Before Initialization

| Attribute | Value |
|---|---|
| Version | 0.1.0 |
| Status | Draft |
| Priority | Must Have |
| Source | Stakeholder Decision, DR.IAM.009, DR.IAM.021 |
| Author | Kevin Weigel |
| Created | 2026-12-01 |
| Updated | 2026-12-01 |
| Dependencies | FR.IAM.001, FR.IAM.008 |

**Requirement**

The system shall permit regular user registration
regardless of the initialization status of the
identity domain.

**Rationale**

Allow individuals to establish user identities
before the initial System Owner has been established.

**Acceptance Criteria**

Scenario 1: Registration before initialization

- Given an uninitialized identity domain.
- When an individual submits valid registration data.
- Then the system creates a regular user account.
- And the identity domain remains uninitialized.

Scenario 2: Registration after initialization

- Given an initialized identity domain.
- When an individual submits valid registration data.
- Then the system creates a regular user account.
- And the identity domain remains initialized.

Scenario 3: Privilege isolation

- Given an uninitialized identity domain.
- When an individual successfully registers a regular
  user account.
- Then the account does not receive the System Owner
  or Administrator role.

#### FR.IAM.010 | Required Registration Data
| Attribute | Value |
|---|---|
| Version | 0.1.0 |
| Status | Draft |
| Priority | Must Have |
| Source | DR.IAM.034 |
| Author | Kevin Weigel |
| Created | 2026-12-01 |
| Updated | 2026-12-01 |
| Dependencies | FR.IAM.008 |

**Requirement**
The System shall require an email address, a username
and a password

**Rationale**
An email address is required because Noctarch uses
email verification and account recovery.

A username allows users to be recognized within
the platform.

A password is required because Noctarch supports
local authentication independently of external
identity providers.

**Acceptance Criteria**

Scenario 1: Complete registration data

- Given an individual requesting local user registration.
- When the individual submits a valid email address,
  username and password.
- Then the mandatory registration data requirement
  is satisfied.

Scenario 2: Incomplete registration data

- Given an individual requesting local user registration.
- When at least one mandatory registration field is missing.
- Then the system rejects the registration request.
- And no user account is created.

#### FR.IAM.011 | Registration Data Validation

| Attribute | Value |
|---|---|
| Version | 0.1.0 |
| Status | Draft |
| Priority | Must Have |
| Source | DR.IAM.034, DR.IAM.050, DR.IAM.051, DR.IAM.052, DR.IAM.053, DR.IAM.054, DR.IAM.055, DR.IAM.063 |
| Author | Kevin Weigel |
| Created | 2026-12-01 |
| Updated | 2026-12-08 |
| Dependencies | FR.IAM.008, FR.IAM.010 |

**Requirement**

The system shall validate local user registration
data against the applicable email address, username
and password requirements before creating a user
account.

**Rationale**

Duplicate email addresses and usernames can lead
to ambiguity in user identification and account
recovery.

Short or previously compromised passwords increase
the risk of unauthorized account access.

Mandatory character composition rules can encourage
predictable password patterns, whereas supporting
spaces and Unicode characters allows users to
choose more diverse passwords and passphrases.

**Acceptance Criteria**

Scenario 1: Valid registration data

- Given an individual requesting local user registration.
- When the individual submits a unique and valid email
  address, a unique and valid username and a password
  satisfying all applicable password requirements.
- Then the system accepts the registration data.

Scenario 2: Duplicate email address

- Given an existing registered user account.
- When another individual submits the same email address
  during local user registration.
- Then the system rejects the registration request.
- And no additional user account is created.

Scenario 3: Duplicate username

- Given an existing registered user account.
- When another individual submits the same username
  during local user registration.
- Then the system rejects the registration request.
- And no additional user account is created.

Scenario 4: Password below minimum length

- Given an individual requesting local user registration.
- When the submitted password contains fewer than
  15 characters.
- Then the system rejects the registration request.
- And no user account is created.

Scenario 5: Password meeting minimum length

- Given an individual requesting local user registration.
- When the submitted password contains exactly
  15 characters.
- And all other applicable password requirements
  are satisfied.
- Then the system accepts the password.

Scenario 6: Compromised password

- Given an individual requesting local user registration.
- When the submitted password is known to be compromised.
- Then the system rejects the registration request.
- And no user account is created.

Scenario 7: Password without character composition

- Given an individual requesting local user registration.
- When the submitted password contains no uppercase
  letters, numbers or special characters.
- And all other applicable password requirements
  are satisfied.
- Then the system accepts the password.

Scenario 8: Password containing spaces

- Given an individual requesting local user registration.
- When the submitted password contains spaces.
- And all other applicable password requirements
  are satisfied.
- Then the system accepts the password.

Scenario 9: Password containing Unicode characters

- Given an individual requesting local user registration.
- When the submitted password contains Unicode characters.
- And all other applicable password requirements
  are satisfied.
- Then the system accepts the password.

Scenario 10: Username outside the allowed length range

- Given an individual requesting local user registration.
- And all other registration data is valid.
- When the submitted username contains fewer than
  5 characters or more than 20 characters.
- Then the system rejects the registration request.
- And no user account is created.

#### FR.IAM.012 | Email Verification

| Attribute | Value |
|---|---|
| Version | 0.1.0 |
| Status | Draft |
| Priority | Must Have |
| Source | DR.IAM.035, DR.IAM.056, DR.IAM.057, DR.IAM.058, DR.IAM.059, DR.IAM.060, DR.IAM.061 |
| Author | Kevin Weigel |
| Created | 2026-12-01 |
| Updated | 2026-12-01 |
| Dependencies | FR.IAM.008, FR.IAM.010, FR.IAM.011 |

**Requirement**

The system shall verify a user's email address
using a verification code delivered to the
corresponding email address.

The system shall restrict authenticated users
with unverified email addresses to functionality
required for email verification.

**Rationale**

An email address provided during registration
does not demonstrate that the user has access
to the corresponding mailbox.

Without verification, users could register
accounts using email addresses belonging to
other individuals, potentially compromising
account recovery and account integrity.

The limited validity of verification codes
reduces the period during which an intercepted
code could be misused.

Invalidating previously issued codes prevents
multiple verification codes from remaining
valid simultaneously.

**Acceptance Criteria**

Scenario 1: Verification code issuance

- Given a successfully registered local user account
  with an unverified email address.
- When the registration process is completed.
- Then the system sends a verification code to
  the registered email address.
- And the email address remains unverified.

Scenario 2: Successful email verification

- Given an authenticated user with an unverified
  email address and a valid verification code.
- When the user submits the correct verification code
  before its expiration.
- Then the system marks the email address as verified.

Scenario 3: Incorrect verification code

- Given an authenticated user with an unverified
  email address.
- When the user submits an incorrect verification code.
- Then the system rejects the verification attempt.
- And the email address remains unverified.

Scenario 4: Expired verification code

- Given a verification code issued at least
  24 hours ago.
- When the user submits the verification code.
- Then the system rejects the verification attempt.
- And the email address remains unverified.

Scenario 5: Requesting a new verification code

- Given an authenticated user with an unverified
  email address.
- When the user requests a new verification code.
- Then the system issues and sends a new
  verification code.
- And all previously issued codes for the same
  verification process become invalid.
- And the new code is valid for 24 hours.

Scenario 6: Authentication before verification

- Given a registered user with an unverified
  email address.
- When the user successfully authenticates.
- Then the system grants access exclusively to
  functionality required for email verification.

Scenario 7: Unauthorized functionality access

- Given an authenticated user with an unverified
  email address.
- When the user attempts to access functionality
  unrelated to email verification.
- Then the system denies access.

Scenario 8: Email address modification

- Given a user with a verified email address.
- When the registered email address is
  successfully changed.
- Then the new email address is marked as unverified.
- And the system requires verification of the
  new email address.

Scenario 9: Verification completion

- Given an authenticated user with an unverified
  email address.
- When the user successfully verifies the email address.
- Then the system removes the restrictions
  resulting from the unverified email address.
- And all other applicable access restrictions
  remain in effect.

#### FR.IAM.013 | Permission Registration

| Attribute | Value |
|---|---|
| Version | 0.1.0 |
| Status | Draft |
| Priority | Must Have |
| Source | DR.IAM.064, DR.IAM.065, DR.IAM.066, DR.IAM.067 |
| Author | Kevin Weigel |
| Created | 2026-12-01 |
| Updated | 2026-12-08 |
| Dependencies | FR.IAM.001, FR.IAM.002, FR.IAM.003 |


**Requirement**

The system shall validate the permission key and description
before registering a permission.

A permission key shall contain at least 5 and at most
20 characters and shall not contain whitespace.

A permission description shall contain at least 10 and at most
50 characters, including at least one non-whitespace character.

The system shall permit permission registration only by
the authenticated System Owner or an authenticated user
with the Administrator role.

**Rationale**

Consistent permission keys and descriptions support clear
permission definitions.

Restricting registration to the System Owner and administrators
provides controlled management of the permission catalog.

**Acceptance Criteria**

Scenario 1: Successful registration by the System Owner

- Given an authenticated System Owner.
- When the System Owner submits a permission key containing
  5 to 20 characters without whitespace and a description
  containing 10 to 50 characters, including at least one
  non-whitespace character.
- Then the system registers the permission.

Scenario 2: Successful registration by an administrator

- Given an authenticated user with the Administrator role.
- When the administrator submits a valid permission key
  and description.
- Then the system registers the permission.

Scenario 3: Accepted length boundaries

- Given an authenticated System Owner or administrator.
- And a description containing at least one non-whitespace character.
- When a permission is submitted with a key without whitespace
  and the following key and description lengths.
- Then the system registers the permission for each combination.

| Permission key length | Description length |
|---|---|
| 5 characters | 10 characters |
| 5 characters | 50 characters |
| 20 characters | 10 characters |
| 20 characters | 50 characters |

Scenario 4: Permission key outside the allowed length range

- Given an authenticated System Owner or administrator.
- And a valid description.
- When the submitted permission key contains fewer than
  5 characters or more than 20 characters.
- Then the system rejects the registration request.
- And no permission is registered.

Scenario 5: Permission key containing whitespace

- Given an authenticated System Owner or administrator.
- And a valid description.
- When the submitted permission key contains whitespace,
  including spaces, tabs or line breaks, at any position.
- Then the system rejects the registration request.
- And no permission is registered.

Scenario 6: Description outside the allowed length range

- Given an authenticated System Owner or administrator.
- And a valid permission key.
- When the submitted description contains fewer than
  10 characters or more than 50 characters.
- Then the system rejects the registration request.
- And no permission is registered.

Scenario 7: Missing or empty permission key

- Given an authenticated System Owner or administrator.
- And a valid description.
- When the permission key is missing or empty.
- Then the system rejects the registration request.
- And no permission is registered.

Scenario 8: Missing or empty description

- Given an authenticated System Owner or administrator.
- And a valid permission key.
- When the description is missing or empty.
- Then the system rejects the registration request.
- And no permission is registered.

Scenario 9: Registration without an authorized role

- Given an authenticated user who is neither the System Owner
  nor an administrator.
- When the user submits a valid permission key and description.
- Then the system rejects the registration request.
- And no permission is registered.

Scenario 10: Unauthenticated registration

- Given an unauthenticated individual.
- When the individual submits a valid permission key
  and description.
- Then the system rejects the registration request.
- And no permission is registered.

Scenario 11: Description containing only whitespace

- Given an authenticated System Owner or administrator.
- And a valid permission key.
- When the submitted description contains 10 to 50 characters
  consisting solely of whitespace.
- Then the system rejects the registration request.
- And no permission is registered.

### 6.3 Authentication


### 6.4 Authorization


### 6.5 Role and Permission Management


### 6.6 System Ownership Management


### 6.7 Environment Management


### 6.8 Device Management


### 6.9 Personal Session Management


### 6.10 Environment Session Management


### 6.11 Identity Provisioning


### 6.12 Resource Access Management
