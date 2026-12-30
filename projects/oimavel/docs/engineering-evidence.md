# Oimavel: Engineering Evidence & Verification

> **Portfolio evidence register** | Public product: **Oimavel** | Internal solution: **SpendMate**
>
> **Status:** Local backend, frontend, and cross-browser
> E2E verification completed. CI execution, coverage
> percentages, and production deployment remain
> independently unverified.

## 1. Purpose

This register links engineering claims to reviewable artifacts and distinguishes source-level observations from executed verification. It complements the [Testing Strategy](testing-strategy.md) and [System Architecture](system-architecture.md).

## 2. Source Revision References

The secure cross-browser E2E and frontend dependency
remediation work was integrated through SpendMate PR #55.

| Reference                        | Revision  | Description                        |
| -------------------------------- | --------- | ---------------------------------- |
| Main integration                 | `4ad905e` | Squash-merged implementation       |
| Frontend dependency update       | `3d7b968` | Development dependency remediation |
| Cross-browser E2E implementation | `f15b9f9` | HTTPS E2E and browser coverage     |

### Verification Provenance

The verification results in this portfolio were
executed locally and supplied by the project owner.

The relevant implementation changes were integrated
through SpendMate PR #55.

Exact tested source revisions and GitHub Actions
run-specific evidence are tracked separately.

## 3. Local Verification Results

The following checks were executed against the
private SpendMate source repository.

| Verification                | Result              | Status             |
| --------------------------- | ------------------- | ------------------ |
| Backend automated tests     | 395 passed          | Passed             |
| Frontend automated tests    | 161 passed          | Passed             |
| Frontend production build   | Successful          | Passed             |
| CI change-scope classifier  | 12 passed           | Passed             |
| Playwright Chromium         | 16 passed           | Passed             |
| Playwright Firefox          | 16 passed           | Passed             |
| Playwright WebKit           | 16 passed           | Passed             |
| Playwright total            | 48 passed, 0 failed | Passed             |
| Production dependency audit | 0 vulnerabilities   | Passed             |
| Full dependency audit       | 5 Moderate findings | Follow-up required |

These results reflect local verification.

GitHub Actions execution, coverage percentages,
and production deployment require separate evidence.

## 4. Cross-Browser Security Compatibility

### Initial Finding

Playwright testing identified WebKit-specific
authentication failures.

The backend returned HTTP 400 responses indicating
that a valid CSRF token was required.

### Investigation

The E2E frontend was running over HTTP while
the backend issued Secure antiforgery cookies.

### Engineering Decision

The E2E frontend was moved to HTTPS rather than
disabling antiforgery validation or weakening
cookie security settings.

Generated invitation links were also updated
to use the HTTPS frontend origin.

### Verification

The final local cross-browser execution completed
successfully with 48 passing tests across Chromium,
Firefox, and WebKit.

See #3-local-verification-results
for the complete browser breakdown.

### Engineering Takeaway

Cross-browser testing exposed an environment-level
security compatibility issue that was not detected
by Chromium and Firefox testing alone.

The resolution preserved the application's
existing CSRF and Secure cookie protections.

## 5. Evidence Matrix

| Area                          | Evidence available from review                                 | Verification still required                                | Status                                                  |
| ----------------------------- | -------------------------------------------------------------- | ---------------------------------------------------------- | ------------------------------------------------------- |
| Layered backend               | `.csproj` references and dependency injection excerpts         | Build and architectural boundary checks                    | Source reviewed                                         |
| Expense domain rules          | `Expense.cs`, `ExpenseTests.cs`                                | Run domain unit tests                                      | Source reviewed                                         |
| Family-scoped expense service | `ExpenseService.cs`, `ExpenseServiceTests.cs`                  | Run service tests and inspect endpoints                    | Source reviewed                                         |
| EF Core family scoping        | `ExpenseRepository.cs`                                         | PostgreSQL-backed cross-family integration tests           | Source reviewed                                         |
| API security configuration    | `Program.cs`                                                   | Endpoint-level authentication, CSRF and rate-limit tests   | Configuration reviewed                                  |
| Frontend tests                | Vitest execution summary                                       | Preserve commit-specific evidence                          | Locally verified: 161 passed                            |
| Browser E2E                   | Playwright execution summary                                   | Verify GitHub Actions run                                  | Locally verified: 48 passed                             |
| CI/CD                         | `.github/workflows/ci.yml` and `playwright-e2e.yml` identified | Inspect workflow definitions and capture actual run status | Workflow reviewed; execution not independently verified |
| Production operations         | Production config checks and deployment docs identified        | Review deployment, migration and recovery evidence         | Not independently verified                              |

## 6. Local Verification Procedure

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

## 7. Verification Evidence Register

| Check                       | Source revision                               | Environment          | Result                         | Evidence                         |
| --------------------------- | --------------------------------------------- | -------------------- | ------------------------------ | -------------------------------- |
| Backend tests               | Exact tested SHA pending                      | Local .NET 10        | 395 passed                     | Execution summary                |
| Frontend tests              | Exact tested SHA pending                      | Local Node.js 24     | 161 passed                     | Execution summary                |
| Frontend build              | SHA pending                                   | Local Node.js 24     | Passed                         | Build output                     |
| CI classifier               | Exact tested SHA pending                      | Local Python         | 12 passed                      | Execution summary                |
| Playwright E2E              | PR #55 / `4ad905e` (implementation reference) | Local Windows        | 48 passed, 0 failed            | Owner-supplied execution summary |
| Production dependency audit | SHA pending                                   | Local npm            | 0 vulnerabilities              | Audit output                     |
| Full dependency audit       | PR #55 / `4ad905e` (implementation reference) | Local npm            | 0 Critical, 0 High, 5 Moderate | Owner-supplied audit output      |
| GitHub Actions              | Run-specific evidence pending                 | GitHub-hosted runner | Not independently verified     | Run evidence required            |

## 8. High-Value Verification Scenarios

- A nonmember cannot list, create, update or delete a family's expenses.
- An expense from Family B cannot be accessed through Family A's expense routes.
- Invalid expense amounts and dates are rejected without unintended state changes.
- Missing or invalid antiforgery tokens reject state-changing API requests.
- Rate-limiting policies are attached to the intended authentication endpoints.
- Error responses do not reveal connection details or internal secrets.
- Browser registration, session, expense lifecycle and family switching flows work in an isolated test environment.

These are verification targets, not a statement that each test has passed.

## 9. Publication Checklist

- [x] Record local backend verification results.
- [x] Record local frontend verification results.
- [x] Record cross-browser E2E verification results.
- [x] Document remaining dependency security findings.
- [x] Identify relevant implementation revisions.
- [ ] Confirm exact tested source revisions.
- [ ] Attach public-safe verification evidence.
- [ ] Verify GitHub Actions execution results.
- [ ] Review all documentation links.
- [ ] Complete final security and privacy review.

## 10. Engineering Takeaway

The project demonstrates automated verification across
backend, frontend, and browser-based workflows.

Cross-browser testing exposed a security compatibility
issue involving Secure antiforgery cookies and the
HTTP-based E2E frontend.

The E2E environment was migrated to HTTPS while
preserving existing CSRF protections.

The final local Playwright run completed with
48 passing tests across Chromium, Firefox, and WebKit.

Production readiness, operational reliability,
and deployment verification remain outside the
scope of these local test results.

---

_Basis: reviewed source artifacts, project documentation,
and local verification outputs supplied by the project owner.
Results are reported as local execution evidence, not
independent production certification._
