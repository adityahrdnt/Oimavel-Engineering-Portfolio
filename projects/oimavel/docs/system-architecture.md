# Oimavel System Architecture

> **Engineering portfolio documentation**  
> Product name: **Oimavel** | Internal solution and namespaces: **SpendMate**  
> Status: **MVP** | Review basis: repository tree, project files, dependency injection configuration, API startup, expense domain/service/repository/tests, and the supplied project README. This is a static review, not a deployment certification.

## 1. System Overview

Oimavel is a family-oriented expense management web application. It supports personal and shared family workspaces, expense recording and review, date-range filtering, and dashboard summaries. The current chat-like expense-entry screen is a **simulation**, not a live messaging-platform or AI integration.

The application combines a Vue 3/TypeScript frontend with an ASP.NET Core Minimal API backend and PostgreSQL persistence. The backend is organized as a modular monolith with separate API, Application, Domain, and Infrastructure projects.

## 2. Technology Inventory

| Concern | Technology | Evidence |
| --- | --- | --- |
| Web frontend | Vue 3, TypeScript, Vite | Project README and frontend tree |
| Frontend tests | Vitest; Playwright browser E2E | README and test/configuration filenames |
| API | .NET 10, ASP.NET Core Minimal APIs | API project file, `Program.cs`, README |
| Domain and application | C# on .NET 10 | Project files and reviewed source |
| Persistence | EF Core 10, Npgsql, PostgreSQL 17 | Project files, repository implementation, README |
| Backend tests | xUnit, Moq, ASP.NET Core integration tests, Testcontainers | README, reviewed tests and test tree |
| Packaging and delivery | Docker Compose, Dockerfiles, Nginx, GitHub Actions | Repository tree; operational behavior not independently verified |

## 3. Architectural Boundaries

### API (`SpendMate.Api`)

The HTTP entry point configures dependency injection, database access, cookie authentication, authorization, antiforgery validation, rate-limiting policies, health endpoints, error handling, and route mappings for authentication, expenses, families, and invitations.

### Application (`SpendMate.Application`)

Application services coordinate use cases and depend on abstractions such as `IExpenseRepository`, `IFamilyMembershipRepository`, and `ICurrentUser`. The reviewed `ExpenseService` implements list, create, update, and delete operations and checks family membership before repository access.

### Domain (`SpendMate.Domain`)

Domain entities hold business data and validation. `Expense.Create()` and `Expense.Update()` validate amount, category, description, and expense date. The Domain project file declares no direct package or project references. Public entity setters remain a known encapsulation limitation.

### Infrastructure (`SpendMate.Infrastructure`)

Infrastructure implements repository contracts and integrations. `ExpenseRepository` uses EF Core; its read queries scope records by family ID. Dependency injection binds interfaces to concrete repositories, password hashing, phone-verification components, and link builders.

### Dependency direction

- API references Application and Infrastructure.
- Application references Domain.
- Infrastructure references Application and Domain.
- Domain declares no direct project references.

These declared dependencies are consistent with Clean Architecture-style separation. They do not, by themselves, prove all runtime behavior or architectural rules.

## 4. Expense Request Lifecycle

For a typical expense operation, the intended flow is:

1. The Vue client sends an API request in the context of a selected family workspace.
2. The API pipeline handles authentication and applicable request protections; endpoint-specific policy attachment still requires review.
3. `ExpenseService` validates the family identifier, authenticated user identifier, and family membership.
4. The service applies domain behavior through `Expense.Create()` or `Expense.Update()`, or requests a read/deletion.
5. `IExpenseRepository` delegates persistence to the EF Core implementation.
6. The service maps the resulting entity to `ExpenseResponse` where applicable.

The repository's `GetByFamilyAsync` filters by `FamilyId` and uses `AsNoTracking()`. `GetByIdAsync` filters by both `FamilyId` and expense ID. The update path relies on EF Core tracking of the entity retrieved by `GetByIdAsync`.

## 5. Identity, Authorization, and Workspace Scoping

The supplied README describes personal and shared family workspaces, persistent active-family selection, and fallback to the personal workspace after removal from an active shared family. The reviewed expense service enforces membership checks before expense operations; the repository additionally scopes reads by family.

`Program.cs` configures cookie authentication with `HttpOnly`, `SameSite=Lax`, and secure cookies outside Development. It registers authorization and applies antiforgery validation to state-changing `/api` requests. Authentication-related rate-limiting policies are configured. **Actual endpoint policy attachment and complete security behavior require endpoint and integration-test review.**

Membership currently authorizes all reviewed expense service operations; role-specific restrictions are not visible in that service.

## 6. Data and Persistence

The README identifies users, families, family memberships, and expenses as core data concepts, with `ActiveFamilyId` on users. The repository tree also includes invitation and phone-verification entities and migrations.

EF Core migrations manage schema evolution. The reviewed startup code automatically runs migrations in Testing and E2E environments, not in Production. Production migration procedures must be checked against deployment documentation before publication as a verified operational claim.

The expense entity stores a positive decimal amount with at most two decimal places, a category of up to 50 characters, an optional description of up to 500 characters, a date, and creation/update timestamps.

## 7. Operational Configuration

The API startup contains production-specific checks for allowed hosts, frontend URLs, database connection configuration, Data Protection key persistence and certificate protection, and a trusted reverse proxy. It exposes `/health` for liveness and `/health/ready` for database readiness.

The supplied README still describes production deployment and operational hardening as work in progress. Therefore, this portfolio should **not** claim a completed production rollout, uptime target, or validated disaster recovery.

Phone OTP uses an unavailable provider by default in Infrastructure; Development and E2E replace that provider. No Production replacement was visible in the reviewed startup code, so production SMS delivery should not be advertised as operational.

## 8. Testing Strategy and Evidence

- **Domain unit tests:** `ExpenseTests` exercises valid creation, invalid amounts, decimal precision, field boundaries, IDs, dates, and one invalid update scenario.
- **Application unit tests:** `ExpenseServiceTests` uses Moq to exercise CRUD behavior, membership denials, missing records, and repository outcomes.
- **Integration tests:** The repository tree includes authentication, expense, family, configuration, and error-handling test suites. The README states that Testcontainers for PostgreSQL is used.
- **Frontend tests:** The tree includes Vitest-style component, composable, and API client tests, plus Playwright E2E scenarios for authentication, expenses, and family workflows.

These are source-level observations. Test execution results, coverage percentages, and CI success have **not** been independently verified here.

## 9. Engineering Trade-offs and Open Questions

| Area | Current observation | Follow-up |
| --- | --- | --- |
| Domain integrity | `Expense` validates factory/update methods but has public setters | Consider controlled mutation compatible with EF Core |
| Authorization | Expense operations check family membership | Confirm whether roles should restrict edits/deletions |
| Data isolation | Family filters are present in reviewed repository queries | Verify against a real PostgreSQL instance with cross-family tests |
| Concurrency | No concurrency token was reviewed | Evaluate optimistic concurrency for conflicting edits |
| Pagination | Expense listing orders by date and creation timestamp | Add a unique tie-breaker if stable pagination is introduced |
| Phone OTP | Production provider replacement not observed | Document as unavailable until implemented and tested |
| Deployment | Production configuration checks exist | Validate deployment runbooks and release readiness independently |

## 10. Portfolio Publication Boundary

This document describes verified code structure and clearly labels unverified behavior. It intentionally excludes connection strings, credentials, production secret files, private infrastructure identifiers, and user data. Any source-code excerpts or screenshots added later must undergo a separate security and licensing review.

### Internal technical naming

The public product is **Oimavel**. Names such as `SpendMate.Api`, `SpendMateDbContext`, and `SpendMate.slnx` are retained when referring to the actual implementation; no source-code rebranding is implied.

---

*Evidence: materials supplied by the project owner in the Copilot conversation. No automated build, test run, deployment verification, or full repository scan was performed for this document.*
