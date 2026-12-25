# Oimavel: Engineering Evidence & Verification

> **Portfolio evidence register** | Public product: **Oimavel** | Internal solution: **SpendMate**
>
> **Status:** Evidence collection in progress. No successful test run, coverage percentage, or deployment result is claimed in this document.

## 1. Purpose

This register links engineering claims to reviewable artifacts and distinguishes source-level observations from executed verification. It complements the [Testing Strategy](testing-strategy.md) and [System Architecture](system-architecture.md).

## 2. Evidence Matrix

| Area | Evidence available from review | Verification still required | Status |
| --- | --- | --- | --- |
| Layered backend | `.csproj` references and dependency injection excerpts | Build and architectural boundary checks | Source reviewed |
| Expense domain rules | `Expense.cs`, `ExpenseTests.cs` | Run domain unit tests | Source reviewed |
| Family-scoped expense service | `ExpenseService.cs`, `ExpenseServiceTests.cs` | Run service tests and inspect endpoints | Source reviewed |
| EF Core family scoping | `ExpenseRepository.cs` | PostgreSQL-backed cross-family integration tests | Source reviewed |
| API security configuration | `Program.cs` | Endpoint-level authentication, CSRF and rate-limit tests | Configuration reviewed |
| Frontend tests | Vitest test filenames and README commands | Run test suite and capture output | Not executed here |
| Browser E2E | Playwright specs and workflow filenames | Run against isolated E2E environment | Not executed here |
| CI/CD | `.github/workflows/ci.yml` and `playwright-e2e.yml` identified | Inspect workflow definitions and capture actual run status | Not verified |
| Production operations | Production config checks and deployment docs identified | Review deployment, migration and recovery evidence | Not verified |

## 3. Local Verification Procedure

Run these commands **in the private SpendMate source repository**, not in the public portfolio repository. Do not paste secrets or raw connection strings into public logs.

### Backend

```powershell
dotnet restore .\SpendMate.slnx
dotnet build .\SpendMate.slnx --configuration Release --no-restore
dotnet test .\SpendMate.slnx --configuration Release --no-build
```

Integration tests use PostgreSQL Testcontainers according to the source README and require a working Docker-compatible runtime.

### Frontend

From `src/frontend/spendmate-web`:

```powershell
npm ci
npm run test
npm run build
```

### Browser E2E

The source repository includes `scripts/run-e2e.ps1`, `scripts/validate-e2e-env.ps1`, and Playwright configuration. Review these scripts and the dedicated E2E documentation before executing them; do not guess environment variables or run against production data.

## 4. Evidence Capture Template

Complete this table **only after running** the relevant checks:

| Check | Source commit SHA | Environment | Result | Public-safe evidence |
| --- | --- | --- | --- | --- |
| Backend build | Pending | Pending | Not run for this review | Pending |
| Backend unit tests | Pending | Pending | Not run for this review | Pending |
| Backend integration tests | Pending | Pending | Not run for this review | Pending |
| Frontend tests | Pending | Pending | Not run for this review | Pending |
| Frontend build | Pending | Pending | Not run for this review | Pending |
| Playwright E2E | Pending | Pending | Not run for this review | Pending |
| GitHub Actions CI | Pending | Pending | Not independently checked | Pending |

Recommended evidence: a redacted test summary with test counts and failures, a CI run link where publicly accessible, and the exact source commit SHA. Do not report coverage percentages without a generated coverage report.

## 5. High-Value Verification Scenarios

- A nonmember cannot list, create, update or delete a family's expenses.
- An expense from Family B cannot be accessed through Family A's expense routes.
- Invalid expense amounts and dates are rejected without unintended state changes.
- Missing or invalid antiforgery tokens reject state-changing API requests.
- Rate-limiting policies are attached to the intended authentication endpoints.
- Error responses do not reveal connection details or internal secrets.
- Browser registration, session, expense lifecycle and family switching flows work in an isolated test environment.

These are verification targets, not a statement that each test has passed.

## 6. Publication Checklist

- [ ] Run checks against a recorded source commit.
- [ ] Verify results and collect concise, redacted evidence.
- [ ] Remove personal data, credentials, hostnames and secret values from logs and screenshots.
- [ ] Update this matrix with real outcomes, including failures.
- [ ] Verify documentation links and source references.
- [ ] Keep the portfolio repository separate from private operational configuration.

## 7. Engineering Takeaway

The portfolio documents a testable architecture and multiple test layers, but its strongest future evidence will be reproducible, commit-specific verification results. Until those are collected, this register intentionally marks execution status as unverified.

---

*Basis: repository tree, source README and selected implementation/test files supplied by the project owner. This register is a verification plan, not an executed test report.*
