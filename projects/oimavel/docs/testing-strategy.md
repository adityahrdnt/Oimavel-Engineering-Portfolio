# Oimavel: Testing Strategy & Quality Engineering

> Engineering portfolio case study | Public product: **Oimavel** | Internal solution: **SpendMate**
>
> **Evidence status:** Backend, frontend, and cross-browser
> E2E tests have been executed locally with passing results.
> Source-level reviews support the documented test design.
> Exact tested source revisions, GitHub Actions run results,
> coverage percentages, and production readiness require
> separate verification.

## 1. Quality Objectives

Oimavel manages expenses across personal and shared family workspaces. The testing strategy aims to protect financial validation rules, prevent unauthorized family access, detect integration regressions, and validate key browser workflows.

Rather than treating all tests as equivalent, the project separates fast business-logic tests from database-backed integration tests and browser-level end-to-end (E2E) scenarios.

## 2. Test Layers

| Layer                   | Technologies                            | Representative scope                                            | Evidence status                                         |
| ----------------------- | --------------------------------------- | --------------------------------------------------------------- | ------------------------------------------------------- |
| Domain unit             | xUnit                                   | Expense invariants                                              | Source reviewed; included in backend test suite         |
| Application unit        | xUnit, Moq                              | ExpenseService and membership checks                            | Source reviewed; included in backend test suite         |
| API integration         | ASP.NET Core, PostgreSQL Testcontainers | Authentication, expenses, family endpoints                      | Backend suite executed; scenario-level evidence pending |
| Frontend unit/component | Vitest                                  | Composables, API clients, views                                 | Locally verified: 161 passed                            |
| Browser E2E             | Playwright                              | Registration, sessions, expenses, invitations, family switching | Locally verified: 48 passed                             |
| CI                      | GitHub Actions                          | CI and Playwright workflows                                     | Workflow reviewed; run-specific verification pending    |

### Local Verification Summary

The following results were recorded from local
execution against the private SpendMate repository.

| Verification               | Result              |
| -------------------------- | ------------------- |
| Backend automated tests    | 395 passed          |
| Frontend automated tests   | 161 passed          |
| Frontend production build  | Passed              |
| CI change-scope classifier | 12 passed           |
| Playwright Chromium        | 16 passed           |
| Playwright Firefox         | 16 passed           |
| Playwright WebKit          | 16 passed           |
| Playwright total           | 48 passed, 0 failed |

These results were supplied by the project owner.

See the [Engineering Evidence Register](engineering-evidence.md)
for source revision references, verification provenance,
and remaining limitations.

## 3. Domain-Level Evidence

The reviewed `ExpenseTests.cs` includes scenarios for:

- Successful creation with valid values.
- Rejection of zero and negative amounts.
- Rejection of amounts with more than two decimal places.
- Blank and overlength category rejection.
- Description length boundaries and nullable descriptions.
- Empty family and creator identifiers.
- Default/invalid expense dates.
- Rejected update with an invalid date, checking that values remain unchanged.

**Coverage gap:** The supplied test file does not show equivalent negative tests for every `Expense.Update()` validation rule. It would be valuable to test invalid amounts, categories and descriptions during update and verify state remains unchanged.

## 4. Application Service Evidence

The reviewed `ExpenseServiceTests.cs` uses Moq to isolate the service from persistence and current-user implementations. Scenarios include:

- Create, update, and delete success paths.
- Nonmember denial for read, create, update and delete.
- Verification that denied operations do not access or mutate the expense repository.
- Missing expense behavior for update and delete.
- Empty family ID and unauthenticated current-user ID.
- Delete returning `false` from the repository.

These tests are evidence of intended service behavior, not proof of database query correctness.

## 5. Integration Testing

The repository structure lists suites for authentication, rate limiting, email verification, phone verification, expenses, family membership and invitations, production configuration validation, and global exception handling. The README states that integration tests use PostgreSQL Testcontainers and require Docker.

Recommended high-value integration assertions before public claims of isolation:

1. A member of Family A cannot retrieve an expense belonging to Family B.
2. Cross-family update and delete requests do not modify Family B data.
3. Missing or invalid CSRF tokens reject state-changing API requests.
4. Rate-limit policies return the expected HTTP status when attached to their intended routes.
5. Exception responses do not expose database connection details.

The precise current implementation and results of these tests remain unverified in this review.

## 6. Frontend and E2E Testing

The frontend tree includes tests for dashboard metrics, expenses, families, invitations, API client behavior and account settings. The Playwright directory lists registration, session, expense lifecycle, date-range, invitation, membership, management and switching scenarios.

### Cross-Browser E2E Verification

The Playwright suite was executed locally across
three browser engines:

- Chromium
- Firefox
- WebKit

The final run completed with 48 passing tests
and no failures.

The E2E scenarios cover registration,
authentication sessions, expense lifecycle,
date-range filtering, family invitations,
membership management, and workspace switching.

### Security Compatibility Finding

WebKit initially exposed authentication failures
related to Secure antiforgery cookies and an
HTTP-based E2E frontend.

The E2E frontend was migrated to HTTPS while
preserving existing CSRF protections.

Generated invitation links were also aligned
with the HTTPS frontend origin.

The final cross-browser verification passed.

For the investigation and implementation references,
see [Engineering Evidence](engineering-evidence.md).

### Evidence Limitations

Local test results do not establish production
readiness or independently verify GitHub Actions
execution.

Coverage percentages are not reported because
a measured coverage report has not been provided.

## 7. Reproduction Commands

The original README documents these commands from the **private SpendMate repository root**:

```powershell
dotnet restore .\SpendMate.slnx
dotnet build .\SpendMate.slnx --configuration Release --no-restore
dotnet test .\SpendMate.slnx --configuration Release --no-build
```

Frontend commands from `src/frontend/spendmate-web`:

```powershell
npm ci
npm run test
npm run build
```

Integration tests require a working Docker-compatible runtime according to the README. These commands are documentation of the development workflow, not instructions to run tests from this portfolio-only repository.

## 8. Quality Gates for a Public Engineering Portfolio

- [x] Execute backend automated tests locally.
- [x] Execute frontend automated tests locally.
- [x] Complete frontend production build.
- [x] Execute Playwright E2E across three browser engines.
- [x] Record local verification results.
- [ ] Confirm exact tested source revisions.
- [ ] Capture public-safe CI execution evidence.
- [ ] Verify individual high-risk integration scenarios.
- [ ] Generate measured coverage reports if required.
- [ ] Complete final evidence redaction and privacy review.

## 9. Trade-offs and Next Improvements

Mocks keep application tests fast but do not prove EF Core behavior. Testcontainers provide database realism but add Docker setup and runtime cost. Browser E2E tests cover user journeys but can be slower and more environment-sensitive. Each layer answers a different question; none replaces the others.

Priority follow-ups include expanded negative
validation tests for expense updates, explicit
PostgreSQL-backed cross-family isolation evidence,
commit-specific verification records, and
GitHub Actions execution evidence.

The cross-browser E2E environment now uses HTTPS
to preserve Secure cookie and CSRF behavior.

---

_Evidence basis: reviewed SpendMate source artifacts,
project documentation, and local execution summaries
supplied by the project owner. Local test results are
not presented as independent CI or production certification._
