# ADR.IAM.006 | Testing Strategy

## Document Information

| Attribute | Value |
|---|---|
| ADR ID | ADR.IAM.006 |
| Module | Noctarch.Identity |
| Author | Kevin Weigel |
| Version | 1.0.0 |
| Status | Proposed |
| Created At | 2026-12-08 |
| Updated At | 2026-12-08 |

## 1. Context

Noctarch.Identity provides security-critical functionality, including
identity management, authentication, authorization, system ownership,
and access control.

The correctness of these capabilities must be continuously verified
through automated tests.

The testing strategy must support the architectural boundaries defined
in ADR.IAM.001, the authentication framework selected in ADR.IAM.002,
the persistence architecture defined in ADR.IAM.003, and the integration
architecture defined in ADR.IAM.004.

Testing shall be an integral part of the development process rather
than a separate activity performed after implementation.

## 2. Decision Drivers

- Reliability of security-critical functionality.
- Early detection of implementation defects.
- Verification of domain invariants.
- Prevention of regressions.
- Independent testing of architectural layers.
- Automated verification of acceptance criteria.
- Reproducible test execution.
- Integration with CI pipelines.
- Low testing and maintenance complexity.
- Independence from external production systems.

## 3. Considered Alternatives

### 3.1 Testing Framework

| Framework | Evaluation |
|---|---|
| xUnit | Selected. Established .NET testing framework supporting isolated and parameterized tests. |
| NUnit | Viable alternative with extensive testing capabilities. |
| MSTest | Viable alternative with native Microsoft tooling integration. |

### 3.2 Development Methodology

| Approach | Evaluation |
|---|---|
| Test Last Development | Tests are implemented after production code. May delay the discovery of design defects. |
| Test Driven Development | Selected. Tests guide the incremental implementation of functionality. |
| Manual Testing | Suitable for supplementary exploratory testing, but insufficient as the primary verification strategy. |

## 4. Decision

### 4.1 Testing Technology Stack

| Technology | Responsibility |
|---|---|
| xUnit | Unit and integration testing |
| NSubstitute | Substitution of external dependencies |
| Testcontainers | Containerized infrastructure testing |
| NetArchTest | Automated architecture verification |
| Coverlet | Code coverage measurement |
| GitHub Actions | Automated test execution |

Additional testing dependencies shall only be introduced when required.

The initial Domain test project requires xUnit but does not require
mocking, database containers or external services.

Compatible framework and package versions shall be selected during
implementation.

### 4.2 Test Driven Development

Noctarch.Identity shall follow Test Driven Development for new
domain rules and application functionality where practical.

The development process follows the Red, Green and Refactor cycle.

```mermaid
flowchart TD
    A[Define Expected Behavior]
    B[Write Automated Test]
    C[Execute Test]
    D[Test Fails: RED]
    E[Implement Minimum Required Behavior]
    F[Execute Tests]
    G[Test Passes: GREEN]
    H[Refactor Production and Test Code]
    I[Execute Regression Tests]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> A

    classDef red fill:#FEE2E2,stroke:#DC2626,color:#991B1B
    classDef green fill:#DCFCE7,stroke:#16A34A,color:#166534
    classDef blue fill:#DBEAFE,stroke:#2563EB,color:#1E40AF

    class D red
    class G green
    class H blue
```

The following principles apply:

1. Define the expected behavior.
2. Write an automated test.
3. Verify that the test fails for the expected reason.
4. Implement the minimum functionality required to pass the test.
5. Execute the test and relevant regression tests.
6. Refactor the implementation without changing its behavior.

Existing functionality implemented before the adoption of TDD shall
be covered by retrospective tests.

Such tests shall not be classified as test-first development.

### 4.3 Test Architecture

Testing projects shall be separated from production projects.

Each test project focuses on the responsibilities of the corresponding
architectural layer.

```mermaid
flowchart LR
    subgraph TESTS[Test Projects]
        DT[Domain.Tests]
        AT[Application.Tests]
        IT[Infrastructure.Tests]
        INT[Integration.Tests]
        ART[Architecture.Tests]
    end

    subgraph PRODUCTION[Production Projects]
        D[Domain]
        A[Application]
        I[Infrastructure]
        IN[Integration]
    end

    DT --> D
    AT --> A
    AT --> D
    IT --> I
    INT --> IN

    ART --> D
    ART --> A
    ART --> I
    ART --> IN
```

Production projects shall not reference testing projects or testing
frameworks.

### 4.4 Project Structure

```text
noctarch-identity/
├── src/
│   ├── Noctarch.Identity.Domain/
│   ├── Noctarch.Identity.Application/
│   ├── Noctarch.Identity.Infrastructure/
│   └── Noctarch.Identity.Integration/
├── tests/
│   ├── Noctarch.Identity.Domain.Tests/
│   │   ├── Entities/
│   │   ├── ValueObjects/
│   │   └── Services/
│   ├── Noctarch.Identity.Application.Tests/
│   │   ├── Registration/
│   │   ├── Authentication/
│   │   └── Authorization/
│   ├── Noctarch.Identity.Infrastructure.Tests/
│   │   ├── Persistence/
│   │   ├── Transactions/
│   │   └── Outbox/
│   ├── Noctarch.Identity.Integration.Tests/
│   └── Noctarch.Identity.Architecture.Tests/
└── Noctarch.Identity.sln
```

Test projects and directories shall be introduced incrementally.

Empty projects and directories are not required before their
corresponding functionality is implemented.

### 4.5 Test Levels

| Test Level | Responsibility |
|---|---|
| Unit Tests | Verify isolated domain rules and application behavior. |
| Integration Tests | Verify interactions with persistence and external framework components. |
| Architecture Tests | Verify architectural dependencies and boundaries. |
| Contract Tests | Verify public module interfaces and integration compatibility. |
| End-to-End Tests | Verify complete workflows through the backend host. |

The IAM module owns its unit, infrastructure integration,
architecture and public module contract tests.

End-to-end tests requiring a complete backend deployment belong
to the backend or system-level testing strategy.

### 4.6 Domain Layer Testing

Domain tests shall verify business rules, entity behavior,
value objects and domain invariants.

Domain tests shall not require:

- PostgreSQL.
- Entity Framework Core.
- ASP.NET Core Identity.
- OpenIddict.
- Dependency injection containers.
- Network connections.
- External services.

Real domain entities and value objects shall be preferred over
substitutes when testing domain behavior.

Relevant domain test scenarios include:

- Entity creation.
- Constructor argument validation.
- Invalid state transitions.
- Collection encapsulation.
- Duplicate role assignments.
- Permission assignments.
- Protected system roles.
- System ownership invariants.
- Email verification state transitions.

Only rules supported by the requirements and implemented domain
model shall be treated as mandatory behavior.

### 4.7 Application Layer Testing

Application tests shall verify the coordination and execution
of use cases.

External dependencies shall be substituted through their
application-defined interfaces.

NSubstitute shall be used where dependency substitution is required.

Potential substituted dependencies include:

- IUserRepository.
- IRoleRepository.
- IIdentityService.
- IUnitOfWork.
- IEmailSender.
- Time providers.

Relevant test scenarios include:

- Successful use case execution.
- Input validation.
- Authorization decisions.
- Repository interactions.
- Transaction coordination.
- Error handling.
- Rollback initiation.
- Restricted identity states.

Application unit tests shall verify transaction coordination behavior.

Actual database atomicity shall be verified through infrastructure
integration tests.

### 4.8 Infrastructure Layer Testing

Infrastructure integration tests shall verify the actual behavior
of technical components.

Testcontainers shall be used to provide isolated PostgreSQL
instances for database integration tests.

Database tests shall use the selected production database technology
rather than replacing PostgreSQL with EF Core's InMemory provider
for relational behavior verification.

Relevant scenarios include:

- Entity Framework Core mappings.
- Repository implementations.
- Database constraints.
- Unique identifiers.
- Schema separation.
- Database migrations.
- Cross-context transactions.
- Transaction rollback.
- ASP.NET Core Identity persistence.
- OpenIddict persistence.
- Transactional Outbox persistence.
- Outbox retry behavior.
- Concurrent database operations.

External SMTP communication shall be simulated or performed against
a dedicated test mail server.

Production services and production credentials shall not be used.

### 4.9 Integration Layer Testing

Integration tests shall verify that Noctarch.Identity can be
correctly integrated into its host application.

Relevant scenarios include:

- Module registration.
- Dependency injection configuration.
- Service resolution.
- Service lifetime compatibility.
- Configuration validation.
- Public application contract availability.
- Module startup behavior.
- Background service registration.

Where practical, a dedicated test host shall be used to verify
module integration independently of the complete Noctarch Backend.

### 4.10 Architecture Testing

Automated architecture tests shall verify the dependency rules
defined in ADR.IAM.001.

NetArchTest is selected as the initial architecture testing library,
subject to compatibility validation.

| Layer | Allowed Internal Dependencies |
|---|---|
| Domain | None |
| Application | Domain |
| Infrastructure | Application, Domain |
| Integration | Application, Infrastructure, Domain |

Architecture tests shall verify that:

- Domain does not depend on Infrastructure or Application.
- Application does not depend on Infrastructure or Integration.
- Infrastructure does not depend on Integration.
- Circular project dependencies are prohibited.
- Domain does not depend on persistence or authentication frameworks.
- Application does not expose Infrastructure implementation details.

The exact architecture test rules shall be aligned with the final
assembly boundaries defined in ADR.IAM.005.

### 4.11 Test Structure

Automated tests shall follow the Arrange, Act and Assert pattern.

| Phase | Responsibility |
|---|---|
| Arrange | Prepare test data and required dependencies. |
| Act | Execute the behavior under test. |
| Assert | Verify the expected result. |

Example:

```csharp
[Fact]
public void Constructor_WithValidArguments_CreatesUser()
{
    // Arrange
    var userName = "Kevin";
    var email = "kevin@example.com";
    var roles = new List<Role>();

    // Act
    var user = new User(userName, email, roles);

    // Assert
    Assert.NotEqual(Guid.Empty, user.Id);
    Assert.Equal(userName, user.UserName);
    Assert.Equal(email, user.Email);
    Assert.False(user.IsEmailVerified);
}
```

The example illustrates the current User entity structure.

It does not establish that an empty role collection is valid
under the final domain invariants.

### 4.12 Test Naming Convention

Test names shall communicate the tested operation, the relevant
condition and the expected behavior.

The following convention is selected:

```text
MethodName_Condition_ExpectedBehavior
```

Examples:

```text
Constructor_WithValidArguments_CreatesUser

Constructor_WithEmptyUserName_ThrowsArgumentException

Constructor_WithNullRoles_ThrowsArgumentNullException

AssignRole_WithExistingRole_DoesNotDuplicateAssignment

MarkEmailAsVerified_WhenCalled_UpdatesVerificationState
```

xUnit Fact shall be used for individual test scenarios.

xUnit Theory shall be used for scenarios requiring multiple
input combinations.

### 4.13 Test Isolation

Automated tests shall be independently executable.

Tests shall not:

- Depend on the execution order of other tests.
- Share uncontrolled mutable state.
- Depend on production infrastructure.
- Require production credentials.
- Depend on real-time delays where deterministic alternatives exist.

Test data and external resources shall be initialized and cleaned
up according to the requirements of the respective test level.

Parallel test execution shall only be enabled where test isolation
can be guaranteed.

### 4.14 Requirements Traceability

Automated tests shall provide evidence that relevant requirements
and acceptance criteria are satisfied.

```mermaid
flowchart TD
    R[Functional Requirement]
    US[User Story]
    AC[Acceptance Criteria]
    TAC[Technical Acceptance Criteria]
    T[Automated Tests]
    CI[CI Test Execution]
    RESULT[Verification Evidence]

    R --> US
    US --> AC
    US --> TAC
    AC --> T
    TAC --> T
    T --> CI
    CI --> RESULT
```

Multiple tests may verify a single acceptance criterion.

A single test may also contribute to the verification of
multiple requirements.

Test implementation shall remain aligned with the corresponding
requirements and Linear work items.

Automated test results constitute verification evidence.

They do not replace stakeholder validation of the requirements.

### 4.15 Continuous Integration

Automated tests shall be integrated into the GitHub Actions
CI pipeline.

The proposed pipeline includes:

1. Restore dependencies.
2. Build the solution.
3. Execute unit tests.
4. Execute architecture tests.
5. Execute integration tests.
6. Collect code coverage.
7. Publish test results.
8. Build the NuGet packages.

A release package shall not be published if mandatory tests fail.

The exact pipeline configuration and package publication process
shall be defined in ADR.IAM.005 and the corresponding CI implementation.

### 4.16 Code Coverage

Coverlet shall be used to collect code coverage metrics.

Code coverage provides information about which production code
has been executed by automated tests.

Code coverage alone does not demonstrate correctness,
requirements completeness or test quality.

Particular attention shall be given to:

- Domain invariants.
- Authentication.
- Authorization.
- System ownership.
- Transaction rollback.
- Error handling.
- Security-related failure scenarios.

A mandatory numerical coverage threshold has not yet been defined.

Coverage targets shall be established after an initial baseline
is available.

## 5. Rationale

xUnit provides a suitable foundation for automated .NET testing.

Test Driven Development supports incremental implementation and
encourages explicit definition of expected behavior before
production code is written.

Separating test projects according to architectural responsibilities
preserves the module's dependency boundaries.

NSubstitute enables application-level dependency substitution,
while Testcontainers enables verification against the actual
database technology.

Architecture tests provide automated verification of structural
constraints that would otherwise depend exclusively on manual review.

Continuous Integration ensures that test execution becomes a
repeatable part of the development and release process.

## 6. Consequences

### 6.1 Positive

- Earlier detection of implementation defects.
- Increased confidence in domain invariants.
- Improved regression protection.
- Independently testable architectural components.
- Improved requirements traceability.
- Reproducible infrastructure verification.
- Automated enforcement of architectural boundaries.
- Reduced risk of publishing defective packages.

### 6.2 Negative

- Additional implementation effort for automated tests.
- Maintenance effort when requirements evolve.
- Increased CI execution time.
- Additional container runtime requirements.
- Dependency management for testing libraries.

### 6.3 Mitigations

- Introduce testing dependencies incrementally.
- Prefer deterministic and isolated tests.
- Avoid unnecessary mocking.
- Keep tests focused on observable behavior.
- Execute fast unit tests frequently.
- Reserve infrastructure integration tests for technical behavior.
- Review test quality alongside production code.

## 7. Open Design Decisions

| Topic | Pending Decision |
|---|---|
| Framework versions | Compatible versions of the selected testing libraries. |
| Code coverage | Minimum coverage targets and quality gates. |
| CI pipeline | Exact workflow configuration and execution triggers. |
| Test database lifecycle | Container reuse and database isolation strategy. |
| SMTP testing | Selection of a dedicated test mail server. |
| Security testing | Threat-based test cases and additional security verification. |
| End-to-end testing | Backend-level testing strategy. |
| Performance testing | Relevant performance requirements and measurement procedures. |
| Architecture testing | Exact dependency and assembly visibility rules. |

## 8. Traceability

| Reference | Relationship |
|---|---|
| NOC.IAM.REQ.001 | Requirements verification. |
| NOC.IAM.LLD.001 | Detailed test architecture and component behavior. |
| NOC.ARCH.HLSD.001 | System architecture and quality objectives. |
| ADR.IAM.001 | Architectural dependency verification. |
| ADR.IAM.002 | Authentication and identity framework testing. |
| ADR.IAM.003 | Persistence, transaction and outbox testing. |
| ADR.IAM.004 | Module integration and public contract testing. |
| ADR.IAM.005 | Package structure and CI integration. |
| ADR.IAM.007 | System initialization and ownership testing. |

## 9. References

- [xUnit](https://xunit.net/)
- [NSubstitute](https://nsubstitute.github.io/)
- [Testcontainers for .NET](https://dotnet.testcontainers.org/)
- [NetArchTest](https://github.com/BenMorris/NetArchTest)
- [Coverlet](https://github.com/coverlet-coverage/coverlet)
- [Microsoft: Unit Testing Best Practices](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)
- [GitHub Actions](https://docs.github.com/en/actions)

## 10. Revision History

| Version | Date | Author | Description |
|---|---|---|---|
| 1.0.0 | 2026-12-08 | Kevin Weigel | Initial testing strategy, framework selection, TDD, test architecture and automated verification principles. |