# Oimavel: Testing Strategy & Quality Engineering

> Engineering portfolio case study | Public product: **Oimavel** | Internal solution: **SpendMate**
>
> **Evidence status:** Test files and configurations were identified from the supplied repository tree and README. `ExpenseTests.cs` and `ExpenseServiceTests.cs` were reviewed directly. Test execution, coverage, and CI results have not been independently verified.

## 1. Quality Objectives

Oimavel manages expenses across personal and shared family workspaces. The testing strategy aims to protect financial validation rules, prevent unauthorized family access, detect integration regressions, and validate key browser workflows.

Rather than treating all tests as equivalent, the project separates fast business-logic tests from database-backed integration tests and browser-level end-to-end (E2E) scenarios.

## 2. Test Layers

| Layer | Technologies identified | Representative scope | Evidence status |
| --- | --- | --- | --- |
| Domain unit | xUnit | `Expense` invariants | Test code reviewed |
| Application unit | xUnit, Moq | `ExpenseService` and membership checks | Test code reviewed |
| API integration | ASP.NET Core integration testing, Testcontainers for PostgreSQL | Authentication, expense and family endpoints | README and filenames only |
| Frontend unit/component | Vitest | Composables, API clients, views | README and filenames only |
| Browser E2E | Playwright | Registration, sessions, expenses, invitations, family switching | Filenames and workflow config only |
| CI | GitHub Actions | `ci.yml`, `playwright-e2e.yml` | Workflow presence confirmed, execution not reviewed |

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

The existence of these files is useful portfolio evidence of test organization. Screenshots of successful test reports or CI runs should only be included after verifying the actual run and removing private data.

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

Before presenting testing as verified evidence:

- [ ] Record the exact commit and environment used for a test run.
- [ ] Run backend unit and integration tests and retain results.
- [ ] Run frontend tests and build.
- [ ] Run Playwright E2E against an isolated test database.
- [ ] Verify CI workflow outcomes and link only public-safe evidence.
- [ ] Report measured coverage only if a coverage report was actually generated.
- [ ] Redact tokens, email addresses and test account details from screenshots and logs.

## 9. Trade-offs and Next Improvements

Mocks keep application tests fast but do not prove EF Core behavior. Testcontainers provide database realism but add Docker setup and runtime cost. Browser E2E tests cover user journeys but can be slower and more environment-sensitive. Each layer answers a different question; none replaces the others.

Priority follow-ups are expanded update validation tests, PostgreSQL-backed family isolation tests, and a verified CI evidence trail.

---

*Source basis: supplied SpendMate README, repository tree, `ExpenseTests.cs`, and `ExpenseServiceTests.cs`. No tests were executed as part of this documentation review.*
