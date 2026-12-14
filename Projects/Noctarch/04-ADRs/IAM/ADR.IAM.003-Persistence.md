# ADR.IAM.003 | Database and Persistence Technology

## Document Information

| Attribute | Value |
|---|---|
| ADR ID | ADR.IAM.003 |
| Module | Noctarch.Identity |
| Author | Kevin Weigel |
| Version | 1.0.0 |
| Status | Proposed |
| Created At | 2026-12-07 |
| Updated At | 2026-12-07 |

## 1. Context

Noctarch.Identity requires persistent storage for technical identities, authentication and authorization protocol data, and the IAM domain model.

Persistence must support relational integrity, atomic operations across multiple persistence contexts, controlled schema evolution, and reliable execution of external side effects.

The module follows the architecture defined in ADR.IAM.001 and the framework selection defined in ADR.IAM.002.

Noctarch is designed for self-hosted deployment with a single active backend process per installation. Horizontal backend scaling is not a requirement.

## 2. Decision Drivers

- Relational integrity and ACID transactions.
- Compatibility with ASP.NET Core Identity and OpenIddict.
- Separation of technical and domain responsibilities.
- Low implementation and operational complexity.
- Versioned database migrations and predictable startup behavior.
- Independence of the Application and Domain layers from persistence technologies.
- Reliable processing of external side effects.
- Suitability for containerized self-hosted deployments.

## 3. Considered Alternatives

### 3.1 Database Technology

| Alternative | Evaluation |
|---|---|
| PostgreSQL | Selected. Relational integrity, transactions, container support and permissive licensing. |
| Microsoft SQL Server | Viable relational alternative. No additional benefit identified for the current requirements. |
| MySQL | Viable relational alternative. No compelling reason to prefer it over PostgreSQL. |
| MongoDB | Supports transactions but is less aligned with the relational structure and integrity constraints of IAM. |

### 3.2 Persistence Technology

| Alternative | Evaluation |
|---|---|
| Npgsql with manually written SQL | Full SQL control, but substantial custom persistence and migration logic. |
| Dapper with custom stores and migrations | Lightweight mapping and explicit SQL control, but increased implementation and maintenance effort. |
| Dapper with a dedicated migration tool | Reduces migration effort but still requires custom framework stores. |
| Entity Framework Core | Selected. Provides mapping, change tracking, migrations and standard framework store integrations. |

### 3.3 Database Organization

| Alternative | Evaluation |
|---|---|
| One database and one schema | Simple configuration, but weaker logical separation. |
| One database and three schemas | Selected. Separates responsibilities while retaining shared database transactions. |
| Three separate databases | Stronger physical separation, but increased deployment and transaction coordination complexity. |

### 3.4 External Side Effects

| Alternative | Evaluation |
|---|---|
| Send email inside the database transaction | SMTP cannot participate in database rollback. |
| Send email immediately after commit | A process failure between commit and delivery can lose the dispatch request. |
| Transactional Outbox | Selected. Persists dispatch requests atomically with the associated state changes. |

## 4. Decision

### 4.1 Technology Stack

| Component | Selected Technology |
|---|---|
| Database | PostgreSQL |
| Database Driver | Npgsql |
| ORM | Entity Framework Core |
| EF Core Provider | Npgsql.EntityFrameworkCore.PostgreSQL |
| Identity Persistence | ASP.NET Core Identity EF Core Stores |
| Protocol Persistence | OpenIddict EF Core Stores |
| Domain Persistence | EF Core repositories |
| Transaction Coordination | Application-defined Unit of Work |
| Database Migrations | EF Core Migrations |
| Reliable Dispatch | Transactional Outbox Pattern |

Manually written, parameterized SQL may be used where justified.

Dapper and custom framework stores are not part of the selected baseline.

### 4.2 Database Structure

A single logical IAM database, referred to as `IdentityDB`, contains three PostgreSQL schemas.

| Schema | Responsibility |
|---|---|
| `identity` | Technical user accounts, credential hashes, identity claims and framework-managed identity data. |
| `openiddict` | Protocol applications, authorizations, scopes and tokens. |
| `domain` | IAM users, roles, permissions, ownership, environments, devices, sessions and IAM outbox records. |

The IAM domain is authoritative for business authorization and ownership.

Technical identity records must be associated with the corresponding domain identity through a stable identifier.

Framework-managed roles or claims must not become an independent source of business authorization.

Relational constraints, including primary keys, foreign keys and uniqueness constraints, shall protect data integrity where applicable.

Role assignments and permission assignments use many-to-many relationships.

Schema separation does not itself enforce normalization or access isolation.

### 4.3 Persistence Contexts

Each schema has a dedicated EF Core DbContext.

| DbContext | Schema | Responsibility |
|---|---|---|
| IdentityDbContext | `identity` | ASP.NET Core Identity stores |
| OpenIddictDbContext | `openiddict` | OpenIddict stores |
| DomainDbContext | `domain` | IAM repositories and outbox persistence |

Each context owns its mappings and migrations.

Contexts are configured in the Integration layer and implemented or integrated in the Infrastructure layer.

Neither the Application nor the Domain layer depends on EF Core or Npgsql.

```mermaid
flowchart TB
    subgraph APP[Application Layer]
        UC[Application Use Cases]
        PORT[Output Ports and IUnitOfWork]
        UC --> PORT
    end

    subgraph INF[Infrastructure Layer]
        AD[Identity Adapter]
        REP[Domain Repositories]
        UOW[Unit of Work Implementation]
        OP[Outbox Processor]
        IS[ASP.NET Core Identity Stores]
        OS[OpenIddict Stores]

        IC[IdentityDbContext]
        OC[OpenIddictDbContext]
        DC[DomainDbContext]

        EF[Entity Framework Core and Npgsql Provider]

        AD --> IS --> IC
        OS --> OC
        REP --> DC
        OP --> DC

        UOW --> IC
        UOW --> OC
        UOW --> DC

        IC --> EF
        OC --> EF
        DC --> EF
    end

    HTTP[OpenIddict Protocol Handling] --> OS

    PORT --> AD
    PORT --> REP
    PORT --> UOW

    INT[Integration Layer] -.->|Registers dependencies| INF

    subgraph DB[PostgreSQL: IdentityDB]
        S1[identity schema]
        S2[openiddict schema]
        S3[domain schema]
    end

    EF --> S1
    EF --> S2
    EF --> S3

    OP --> SMTP[SMTP Server]
```

The diagram represents logical persistence responsibilities, not an exhaustive runtime call graph.

### 4.4 Transaction Management

The Application layer defines transaction boundaries according to the requirements of each use case.

An application-defined Unit of Work abstraction exposes the required transaction operations.

Its Infrastructure implementation manages the technical transaction lifecycle.

When a use case modifies multiple contexts atomically, the participating contexts must share the same physical database connection and database transaction.

Successful framework or repository operations alone do not constitute a commit of the overall use case.

All relevant operation results, including unsuccessful Identity framework results that do not throw exceptions, must be checked before commit.

A failed operation requires rollback of the complete uncommitted database transaction.

A DbContext and its transaction must not be shared concurrently across unrelated requests.

External network operations must not be treated as participants in a database transaction.

### 4.5 Database Migrations

Each DbContext maintains version-controlled EF Core migrations and a dedicated migration history table in its corresponding schema.

| DbContext | Migration History Table |
|---|---|
| IdentityDbContext | `identity.__EFMigrationsHistory` |
| OpenIddictDbContext | `openiddict.__EFMigrationsHistory` |
| DomainDbContext | `domain.__EFMigrationsHistory` |

The initial deployment strategy is to apply pending migrations during backend startup, sequentially and in dependency order, before accepting requests or starting background processors.

The following principles apply:

- The backend must fail startup if a required migration fails.
- Transactional migration operations must be rolled back on failure. Previously committed migrations are not automatically undone.
- Applied migrations must not be modified; subsequent changes require new migrations.
- Migrations must be reviewed and tested before release.
- Concurrent migration execution must be prevented.
- Use a compatible EF Core and Npgsql version with built-in migration locking rather than developing a custom lock mechanism.
- The deployment procedure must prevent multiple active backends from using the same IAM database.

EF Core migration history records applied migration identifiers, not content checksums.

Automated checksum verification is not part of the current baseline.

Nontransactional migration operations require explicit recovery planning.

### 4.6 Transactional Outbox

External side effects that require reliable dispatch, such as verification email delivery, are represented by durable outbox records.

The associated business state and outbox record are persisted within the same database transaction.

The outbox processor reads committed records and executes external operations independently of the original request.

```mermaid
sequenceDiagram
    participant A as Application Use Case
    participant U as Unit of Work
    participant I as IdentityDbContext
    participant D as DomainDbContext
    participant P as Outbox Processor
    participant S as SMTP Server

    A->>U: Begin shared transaction

    A->>I: Create technical account via identity adapter
    A->>D: Create domain user and default role assignment
    A->>D: Persist verification dispatch request

    alt All operations succeed
        A->>U: Commit
        U-->>A: Transaction committed
    else Any operation fails
        A->>U: Rollback
        U-->>A: Transaction rolled back
    end

    opt Committed outbox request exists
        P->>D: Read eligible pending records
        P->>S: Send verification email

        alt SMTP accepts message
            P->>D: Mark record as processed
        else Temporary delivery failure
            P->>D: Persist attempt and next retry time
        end
    end
```

This sequence is illustrative; the application accesses persistence through its output ports rather than referencing DbContexts directly.

### 4.7 Delivery and Retry Strategy

The outbox uses at-least-once processing semantics with bounded retries.

Duplicate email submissions are acceptable; successful delivery to the recipient is not guaranteed by SMTP acceptance.

| Mechanism | Decision |
|---|---|
| Processing | Asynchronous background processor |
| Batch Processing | Sequential batches with configurable size |
| Retry Strategy | Linear Backoff |
| Retry State | Persisted attempt count and next eligible execution time |
| Retry Limit | Configurable maximum attempts |
| Terminal Failure | Persist failure status for diagnosis and controlled recovery |
| Duplicate Handling | Reuse the same still-valid verification challenge for the same dispatch request |

An expired, superseded or already completed verification challenge must not be dispatched again.

Sensitive verification data must be protected and excluded from diagnostic logs.

The exact payload representation and recovery procedure remain implementation decisions.

### 4.8 Deployment Architecture

Each Noctarch installation supports exactly one active backend process connected to its IAM database.

One active outbox processing loop handles committed messages independently of user sessions and connected clients.

Horizontal backend scaling, distributed outbox coordination and backend failover are outside the current scope.

This does not remove the need for database constraints, transaction isolation or safe handling of concurrent API requests.

## 5. Rationale

PostgreSQL provides the relational foundation required by the IAM domain.

Entity Framework Core reduces custom infrastructure work and allows the standard ASP.NET Core Identity and OpenIddict stores to be reused.

Separate schemas and DbContexts establish logical ownership of persistence models while retaining atomic operations within one database.

The Unit of Work abstraction preserves the architectural dependency boundaries.

The Transactional Outbox addresses the failure window between database commit and execution of external operations.

The single active backend model avoids distributed coordination complexity that is not justified by the current requirements.

## 6. Consequences

### 6.1 Positive

- Reduced implementation effort through existing framework integrations.
- Explicit separation of persistence responsibilities.
- Atomic cross-context database operations when required.
- Version-controlled database evolution.
- Durable dispatch requests that survive backend restarts.
- Reduced deployment complexity.

### 6.2 Negative

- Dependence on EF Core and the PostgreSQL provider in Infrastructure.
- Additional configuration and coordination for three DbContexts.
- Migration ordering and partial upgrade recovery must be managed.
- Outbox processing is eventually consistent and may submit duplicate messages.
- The backend is a single point of failure and does not support horizontal scaling.

### 6.3 Mitigations

- Isolate persistence dependencies behind application-defined ports.
- Test cross-context transaction rollback and migration recovery.
- Enforce relational constraints and review generated migration SQL.
- Persist retry state and monitor terminal outbox failures.
- Maintain documented backup, restore and deployment procedures.

## 7. Open Design Decisions

| Topic | Pending Decision |
|---|---|
| Database model | Concrete tables, identifiers, relationships, indexes and constraints. |
| Framework versions | Compatible supported .NET, EF Core, Npgsql, Identity and OpenIddict versions. |
| Migration orchestration | Exact dependency order, startup implementation, database permissions and recovery procedure. |
| Migration integrity | Whether stronger content verification beyond EF Core history is required. |
| Unit of Work | Exact interface, lifetime, connection sharing and retry behavior. |
| Outbox | Table structure, payload protection, batch size, polling interval, backoff configuration and terminal recovery. |
| Database security | Database roles, least privilege and credential management. |
| Database operations | Backup, restore and retention policies. |

## 8. Traceability

| Reference | Relationship |
|---|---|
| NOC.IAM.REQ.001 | Persistence foundation for IAM requirements. |
| NOC.IAM.LLD.001 | Defines the corresponding detailed IAM design. |
| ADR.IAM.001 | Internal software architecture and dependency boundaries. |
| ADR.IAM.002 | Authentication and identity framework selection. |
| DA.NOC.001 | Addresses the IAM-specific portion of database architecture. |
| DA.NOC.009 | Addresses the IAM-specific portion of database migration strategy. |

The database decisions in this ADR apply to Noctarch.Identity.

They do not determine the persistence technology or physical database topology of every other Noctarch module.

## 9. References

- [PostgreSQL: Schemas](https://www.postgresql.org/docs/current/ddl-schemas.html)
- [Npgsql EF Core Provider](https://www.npgsql.org/efcore/)
- [EF Core: Transactions](https://learn.microsoft.com/en-us/ef/core/saving/transactions)
- [EF Core: Migrations](https://learn.microsoft.com/en-us/ef/core/managing-schemas/migrations/)
- [EF Core: Applying Migrations](https://learn.microsoft.com/en-us/ef/core/managing-schemas/migrations/applying)
- [OpenIddict: Entity Framework Core Integration](https://documentation.openiddict.com/integrations/entity-framework-core)

## 10. Revision History

| Version | Date | Author | Description |
|---|---|---|---|
| 1.0.0 | 2026-12-07 | Kevin Weigel | Initial persistence architecture decision, including schema separation, transaction management, migrations and reliable dispatch. |