# Oimavel: Engineering Decisions & Trade-offs

> Engineering portfolio case study | Product: **Oimavel** | Internal codebase: **SpendMate**
>
> **Interpretation note:** These decisions are inferred from the supplied implementation and README. They are not presented as original architectural decision records (ADRs) or as verbatim statements of the developer's intent.

## 1. Context

Oimavel is an MVP for tracking household expenses in personal and shared family workspaces. Its backend is described as a modular monolith, with .NET 10, ASP.NET Core Minimal APIs, EF Core and PostgreSQL. The frontend uses Vue 3, TypeScript and Vite.

The implementation emphasizes separable application logic, family-scoped data access, explicit validation and automated testing. This document records observed choices, their practical benefits and their limits.

## 2. Decision Register

| ID | Observed choice | Benefit | Trade-off / remaining verification |
| --- | --- | --- | --- |
| D-01 | Modular monolith with API, Application, Domain and Infrastructure projects | Clear code ownership and dependency direction without distributed services | Requires discipline to maintain boundaries |
| D-02 | Repository abstractions in Application | Services can be unit-tested with mocks | Database behavior still needs integration tests |
| D-03 | Domain factory and update methods | Business validation is centralized | Public entity setters can bypass validation |
| D-04 | Family membership check before expense operations | Rejects nonmembers before repository calls | No role-specific expense policy visible in reviewed service |
| D-05 | Family ID included in repository lookups | Reinforces family-scoped reads | Must be tested against real PostgreSQL and across routes |
| D-06 | Cookie-based authentication and antiforgery middleware | Supports browser session flows with state-changing request checks | Token issuance and endpoint coverage require review |
| D-07 | Fixed-window authentication rate limits | Constrains repeated requests on configured policies | Endpoint attachment and proxy/IP behavior need verification |
| D-08 | EF Core migrations and PostgreSQL | Versioned relational schema changes | Production migration procedure not verified |
| D-09 | Environment-specific configuration and fail-fast checks | Reduces accidental startup with missing production settings | Does not prove a completed production deployment |
| D-10 | Unit, integration and browser E2E test layers | Multiple levels of regression detection | Actual pass rates and coverage not verified |

## 3. Architectural Boundary: D-01 and D-02

`SpendMate.Application` references `SpendMate.Domain` and does not directly reference `SpendMate.Infrastructure`. Infrastructure references Application and Domain; API references Application and Infrastructure. The Domain project declares no direct package or project references.

The reviewed dependency injection extensions register application services separately from repository implementations. For example, `IExpenseRepository` is mapped to `ExpenseRepository` in Infrastructure.

**Practical rationale:** This arrangement keeps expense use cases testable without loading the persistence implementation into the application layer. The trade-off is additional interfaces and project structure for an MVP.

## 4. Domain Validation: D-03

`Expense.Create()` and `Expense.Update()` reject nonpositive amounts, excessive decimal precision, blank or oversized categories, oversized descriptions and default dates. Creation also rejects empty family and creator IDs.

**Limit:** Properties still expose public setters, so the invariant boundary is not absolute. Controlled mutation would improve consistency but must be checked against EF Core mapping and materialization requirements.

## 5. Family-Scoped Access: D-04 and D-05

`ExpenseService` calls `EnsureMembershipAsync()` before every reviewed expense operation. `ExpenseRepository` filters list results by family and individual lookups by family plus expense ID.

This is a useful combination of application authorization and persistence scoping. However, membership alone is the permission criterion visible in the service; the correct role model must be established from product requirements. PostgreSQL-backed cross-family tests are recommended.

## 6. Session and Request Protection: D-06 and D-07

The reviewed API startup configures secure cookie options outside Development, antiforgery validation on state-changing `/api` requests, and six fixed-window authentication rate-limit policies. It also returns 401/403 for cookie authentication failures rather than browser redirects.

**Trade-off:** Centralized middleware simplifies consistent policy definition, but configuration does not guarantee correct application to each endpoint. Endpoint implementations, frontend CSRF handling and integration tests remain the next evidence sources.

## 7. Data and Deployment: D-08 and D-09

The API uses EF Core with Npgsql. The README describes PostgreSQL 17 and database schema migrations. Startup runs automatic migrations in Testing/E2E; the reviewed Production path does not automatically apply them.

Production startup validates hosts, frontend URLs, database secret-file configuration, Data Protection key storage/certificate, and trusted reverse proxy settings. The README nevertheless identifies production deployment and operational hardening as ongoing work.

**Trade-off:** Fail-fast configuration protects against certain misconfigurations, but it is not equivalent to operational readiness. Backup/restore drills, deployment verification and release evidence should be reviewed separately.

## 8. Quality Engineering: D-10

The repository tree and README identify xUnit, Moq, ASP.NET Core integration tests, PostgreSQL Testcontainers, Vitest, Playwright and GitHub Actions. Reviewed expense unit tests exercise domain validation, CRUD behavior, membership denials and missing records.

**Trade-off:** Unit tests isolate business logic but cannot validate EF Core query semantics. Integration and E2E tests broaden confidence at higher maintenance and runtime cost. No coverage percentage or successful pipeline result is claimed here.

## 9. Open Decisions

- Should family members have identical permissions for editing and deleting expenses, or should roles differ?
- Should entity setters be restricted to enforce invariants more strictly?
- Is optimistic concurrency needed for simultaneous expense edits?
- What is the verified Production database migration and rollback procedure?
- When will a real Production phone OTP provider replace the unavailable default?
- Which source examples can be published after security and licensing review?

## 10. Portfolio Summary

Oimavel demonstrates deliberate boundaries between HTTP delivery, application use cases, domain rules and persistence. Its strongest reviewed examples are the expense module's family-scoped access checks, repository abstraction and domain tests. The next engineering step is to turn static observations into verified evidence through integration tests, operational review and safe source-code publication.

---

*Evidence basis: project README, repository tree, `.csproj` files, dependency injection code, API startup, expense domain/service/repository and tests supplied by the project owner. This document does not claim independent runtime verification.*
