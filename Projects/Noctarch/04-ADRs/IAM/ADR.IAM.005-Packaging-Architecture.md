# ADR.IAM.005 | Package Structure and Distribution

## Document Information

| Attribute | Value |
|---|---|
| Decision ID | ADR.IAM.005 |
| Title | Package Structure and Distribution |
| Version | 1.0.0 |
| Status | Proposed |
| Author | Kevin Weigel |
| Created | 2026-12-14 |
| UpdatedAt | 2026-12-14 |
| Module | Noctarch.Identity |

## 1. Context

Noctarch.Identity is developed as an independent software module following a Domain-Centric Clean Architecture with Ports and Adapters.

The module is organized into separate .NET projects to enforce architectural boundaries, maintain separation of concerns and enable independent testing of its internal components.

The Noctarch Backend consumes the Identity module as an in-process dependency through NuGet.

A standardized packaging and distribution strategy is required to ensure consistent module integration, controlled versioning, reproducible releases and automated package publication.

The distribution strategy must preserve the internal architecture without introducing unnecessary package management complexity for consuming applications.

## 2. Decision Drivers

The following decision drivers have been identified:

- Preservation of internal architectural boundaries.
- Simplified module consumption.
- Controlled public API exposure.
- Consistent module versioning.
- Automated package distribution.
- Traceability between source code and published artifacts.
- Separation of continuous integration and continuous delivery.
- Prevention of unvalidated package releases.
- Reusability of CI/CD workflows across Noctarch modules.
- Support for future public distribution.

## 3. Considered Alternatives

### 3.1 Separate NuGet Packages

Each architectural layer is distributed as an individual NuGet Package.

| Package |
|---|
| Noctarch.Identity.Domain |
| Noctarch.Identity.Application |
| Noctarch.Identity.Infrastructure |
| Noctarch.Identity.Integration |
| Noctarch.Identity.Shared |

**Advantages**

- Independent package versioning.
- Individual consumption of architectural components.
- Independent package publication.

**Disadvantages**

- Increased package management complexity.
- Additional dependency version coordination.
- Potential compatibility conflicts between architectural layers.
- Unnecessary distribution boundaries within a cohesive module.
- Increased release management overhead.

### 3.2 Consolidated NuGet Package

All production assemblies are distributed within a single NuGet Package.

The internal project and assembly boundaries remain unchanged.

**Advantages**

- Simplified module consumption.
- Consistent versioning of all internal components.
- Reduced package management complexity.
- Coordinated publication of the complete module.
- Preservation of internal architectural boundaries.

**Disadvantages**

- Requires explicit packaging configuration.
- Individual architectural layers cannot be independently consumed as NuGet Packages.
- Changes to individual components require publication of a new module version.
- Assembly dependencies and external package dependencies must be explicitly verified.

## 4. Decision

### 4.1 Package Structure

Noctarch.Identity shall be distributed as a single consolidated NuGet Package.

| Attribute | Value |
|---|---|
| Package ID | Noctarch.Identity |
| Package Count | 1 |
| Production Assembly Count | 5 |
| Package Ownership | Integration Layer |
| Distribution Format | NuGet |

The package shall contain the following production assemblies:

- Noctarch.Identity.Domain.dll
- Noctarch.Identity.Application.dll
- Noctarch.Identity.Infrastructure.dll
- Noctarch.Identity.Integration.dll
- Noctarch.Identity.Shared.dll

The separation into individual assemblies shall be preserved.

Package consolidation must not alter the architectural dependency rules defined in ADR.IAM.001.

Test assemblies and test-specific dependencies shall not be included in the distributed package.

### 4.2 Package Ownership

The Integration Layer shall be responsible for the packaging of the Identity module.

The following project acts as the package entry point:

`Noctarch.Identity.Integration.csproj`

The packaging configuration shall ensure that all required production assemblies are included within the generated NuGet Package.

Project references must not result in unresolved dependencies on separately published Noctarch.Identity layer packages.

External dependencies required by the production assemblies must be correctly represented in the generated package metadata.

A dedicated packaging project shall not be introduced at the current stage.

### 4.3 Public Package Interface

The Noctarch Backend shall consume the module through explicitly exposed public contracts.

The Integration Layer shall provide the public module registration mechanism:

`AddNoctarchIdentity()`

Application input ports and their associated request and result contracts shall be publicly accessible where required by the consuming host.

Concrete service implementations and infrastructure components should remain internal wherever technically feasible.

Access between internal assemblies may be enabled through explicitly configured assembly visibility.

Assembly visibility shall not be considered a security boundary.

The Noctarch Backend remains responsible for defining HTTP endpoints and invoking the exposed application input ports.

The Integration Layer shall remain responsible for module composition and service registration.

### 4.4 Package Registry

GitHub Packages shall be used as the initial NuGet Package Registry.

Published packages shall be associated with the Noctarch project and made available to authorized consuming applications.

Package publication shall be performed through GitHub Actions.

Authentication and authorization shall be configured according to the principle of least privilege.

Public distribution through NuGet.org is outside the initial implementation scope but may be introduced in a future release.

### 4.5 Versioning Strategy

Noctarch.Identity shall follow Semantic Versioning 2.0.0.

The versioning format shall be:

`MAJOR.MINOR.PATCH`

| Version Component | Responsibility |
|---|---|
| MAJOR | Incompatible changes to the public contract |
| MINOR | Backward-compatible functionality |
| PATCH | Backward-compatible corrections |

Prerelease identifiers shall be supported to distinguish development and release candidate versions from stable releases.

Examples:

| Version | Classification |
|---|---|
| 0.1.0-alpha.1 | Initial development release |
| 0.1.0-beta.1 | Beta release |
| 1.0.0-rc.1 | Release candidate |
| 1.0.0 | Stable release |

Versions below 1.0.0 represent initial development and may contain incompatible changes.

All production assemblies shall be distributed as part of the same versioned module.

The initial package version is proposed to be:

`0.1.0-alpha.1`

### 4.6 Version Source

Git version tags shall represent the authoritative source of the NuGet Package version.

Git tags shall follow the following naming convention:

`vMAJOR.MINOR.PATCH`

Prerelease identifiers shall be supported.

Examples:

- v0.1.0-alpha.1
- v1.0.0-rc.1
- v1.0.0
- v1.1.0
- v2.0.0

The package version shall be automatically derived from the Git tag by removing the leading `v` prefix.

Package versions shall not require manual synchronization between Git tags and project files.

Every published package version must be traceable to the source commit identified by its corresponding Git tag.

### 4.7 Continuous Integration

Continuous Integration shall validate changes to the module independently of package publication.

The CI workflow shall be executed for applicable repository events, including:

- Push events.
- Pull requests.
- Manual workflow execution.

The CI workflow shall include:

1. Dependency restoration.
2. Solution compilation.
3. Domain Unit Tests.
4. Application Unit Tests, where available.
5. Infrastructure Integration Tests, where available.
6. Module Integration Tests.
7. Architecture Tests.

A failed validation shall result in an unsuccessful CI workflow execution.

The CI workflow shall not publish NuGet Packages.

### 4.8 Continuous Delivery

Package publication shall be performed through a dedicated release workflow.

The release workflow shall be triggered by the push of a valid version tag.

The workflow shall perform the following operations:

1. Check out the source commit associated with the Git tag.
2. Validate the version tag.
3. Derive the NuGet Package version.
4. Restore the required dependencies.
5. Build the solution.
6. Execute all applicable automated tests.
7. Generate the consolidated NuGet Package.
8. Validate the generated package.
9. Publish the package to GitHub Packages.

Package publication shall only occur after all required validation steps have completed successfully.

A failed build, test execution or package validation shall prevent publication.

Previously published package versions shall not be overwritten.

### 4.9 Artifact Management

The generated NuGet Package shall represent an immutable, versioned software artifact.

Consuming applications shall reference explicitly defined package versions.

Published package versions shall not be modified after publication.

Corrections to an existing package shall be distributed through a new package version.

The validated package artifact shall be published without rebuilding it between package validation and publication.

The Build Once, Deploy Many principle shall be applied wherever applicable.

Package publication shall remain independent of backend deployment.

Publishing a new Identity package version shall not automatically modify or deploy consuming applications.

### 4.10 Reusable CI/CD Workflows

CI/CD workflows should be centrally maintained within the shared Noctarch Infrastructure repository.

Reusable workflows shall provide standardized validation and package publication capabilities across Noctarch modules.

Individual module repositories shall reference these reusable workflows and provide module-specific configuration through defined workflow inputs.

Potential workflow inputs include:

| Input | Responsibility |
|---|---|
| solution | Path to the solution file |
| project | Path to the package-producing project |
| dotnet-version | Required .NET SDK version |
| configuration | Build configuration |
| package-version | Version derived from the Git tag |

Reusable workflows shall remain independent of Identity-specific business logic.

The exact workflow interfaces and implementation shall be specified during the implementation of the release pipeline.

## 5. Rationale

The consolidated package approach reflects the architectural role of Noctarch.Identity as a cohesive software module.

Its internal layers represent architectural boundaries rather than independently distributed products.

Distributing the module as a single NuGet Package reduces dependency management complexity while preserving the benefits of separate assemblies.

Assigning package ownership to the Integration Layer provides a natural entry point for module composition and distribution.

GitHub Packages enables integration with the existing GitHub development environment without introducing an additional package registry during the initial development stage.

Tag-based publication provides explicit release control and establishes traceability between source code, package versions and generated artifacts.

Separating CI from package publication ensures that source code validation can occur continuously without generating unnecessary package releases.

Reusable workflows reduce duplication and establish consistent engineering practices across future Noctarch modules.

## 6. Consequences

### 6.1 Positive Consequences

- Consuming applications require only one Identity NuGet dependency.
- Internal architectural boundaries remain preserved.
- All module components are released together.
- Package versions are explicitly controlled.
- Published artifacts are traceable to source commits.
- Release validation is automated.
- CI/CD workflows can be reused across multiple modules.
- Future public distribution remains possible.

### 6.2 Negative Consequences

- Additional packaging configuration is required to consolidate multiple assemblies.
- External dependencies must be correctly resolved and represented.
- The complete module must be republished when individual components change.
- GitHub Packages authentication must be configured for consuming applications.
- Release publication depends on the availability of the package registry.
- Changes to public application contracts require compatibility assessment and appropriate versioning.

## 7. Open Design Decisions

| Decision | Description |
|---|---|
| Assembly Packaging Mechanism | Define how referenced production assemblies are included in the consolidated NuGet Package. |
| External Dependency Management | Define how external dependencies are collected and represented in package metadata. |
| Assembly Versioning | Define AssemblyVersion, FileVersion and InformationalVersion policies. |
| Package Validation | Define automated checks for package contents, dependency resolution and host integration. |
| Registry Visibility | Define the visibility and access permissions of published packages. |
| Registry Authentication | Define authentication mechanisms for package publication and consumption. |
| Release Branch Policy | Define whether publication is restricted to commits contained in the main branch. |
| Tag Protection | Define authorization and protection rules for release tags. |
| Workflow Versioning | Define how consuming repositories reference and version reusable CI/CD workflows. |
| Package Signing | Evaluate requirements for package signing and artifact integrity verification. |
| Artifact Provenance | Evaluate SBOM generation, provenance attestations and supply chain security controls. |
| Package Retention | Define retention policies for prerelease and stable package versions. |
| Public Distribution | Define the conditions for future publication through NuGet.org. |

## 8. Traceability

| Reference | Relationship |
|---|---|
| NOC.VS.001 | Modular architecture and deployment autonomy |
| NOC.ARCH.HLSD.001 | Module distribution and versioning strategy |
| NOC.IAM.LLD.001 | Identity module project structure and technical design |
| ADR.IAM.001 | Internal software architecture |
| ADR.IAM.004 | Backend integration and public interfaces |
| ADR.IAM.006 | Testing strategy |

## 9. References

- Semantic Versioning 2.0.0
- NuGet Package Management
- MSBuild Package Configuration
- GitHub Packages
- GitHub Actions
- Git Tagging
- Build Once, Deploy Many
- Continuous Integration and Continuous Delivery

## 10. Revision History

| Version | Date | Author | Description |
|---|---|---|---|
| 1.0.0 | 2026-12-14 | Kevin Weigel | Initial architecture decision for consolidated package distribution, package ownership, registry selection, versioning and automated release management. |