# Oimavel: Family-Scoped Expense Management

> **Engineering case study** | .NET 10 · ASP.NET Core · EF Core · PostgreSQL  
> Public product: **Oimavel** | Internal codebase: **SpendMate**  
> Status: MVP; source-level review only. Build, test execution, and production behavior have not been independently verified.

## 1. Problem and Scope

Oimavel supports personal and shared family workspaces. Expense records must remain associated with the correct family, while authenticated members need to create, list, edit, and delete records. This case study focuses on the backend Expense module, not the entire product.

The engineering goals are to:

- Keep expense validation consistent across create and update operations.
- Check family membership before accessing expense data.
- Scope database lookups by family identifier.
- Separate business behavior from EF Core persistence.
- Test both successful and rejected operations.

## 2. Architecture

The reviewed backend separates four projects:

| Layer | Internal project | Expense responsibility |
| --- | --- | --- |
| API | `SpendMate.Api` | Maps expense HTTP endpoints (endpoint implementation not reviewed here) |
| Application | `SpendMate.Application` | `ExpenseService`, DTOs, repository and identity abstractions |
| Domain | `SpendMate.Domain` | `Expense` entity and validation rules |
| Infrastructure | `SpendMate.Infrastructure` | EF Core `ExpenseRepository` and database context |

Project references keep Application dependent on Domain rather than Infrastructure. Infrastructure implements the Application repository contract. The API composes Application and Infrastructure via dependency injection.

## 3. Domain Modeling and Invariants

The `Expense` entity contains `Id`, `FamilyId`, `CreatedByUserId`, `Amount`, `Category`, optional `Description`, `ExpenseDate`, `CreatedAtUtc`, and optional `UpdatedAtUtc`.

`Expense.Create()` validates:

- Nonempty family and creator identifiers.
- A strictly positive amount with no more than two decimal places.
- A nonblank category of at most 50 characters.
- An optional description of at most 500 characters.
- An expense date other than `DateOnly.MinValue`.

`Expense.Update()` repeats the amount, category, description, and date checks, then changes the editable fields and sets `UpdatedAtUtc`.

**Trade-off:** The entity currently exposes public setters. Other code could bypass the factory/update validation. A future refactor should evaluate controlled mutation while preserving EF Core materialization support. The two-decimal-place rule is an application constraint, not a general claim about all currencies.

## 4. Application Service and Authorization

`ExpenseService` receives `IExpenseRepository`, `IFamilyMembershipRepository`, and `ICurrentUser` through constructor injection. It offers:

- `GetByFamilyAsync`
- `CreateAsync`
- `UpdateAsync`
- `DeleteAsync`

Every operation first calls `EnsureMembershipAsync()`. That method rejects an empty family ID, an empty current-user ID, and users who are not members of the requested family. For denied membership, repository access is not reached in the reviewed control flow.

The service then delegates persistence to the repository and maps entities to `ExpenseResponse` for read/create/update results. Missing expenses produce `KeyNotFoundException` on update and delete.

**Trade-off:** Membership is the permission criterion visible in this service. Owner/member role distinctions are not enforced here. Whether that is sufficient depends on the intended product rules and should be reviewed before adding role-based claims to the portfolio.

## 5. Persistence and Family Isolation

`ExpenseRepository` implements `IExpenseRepository` using `SpendMateDbContext`:

- List queries filter by `FamilyId`, use `AsNoTracking()`, and sort by expense date then creation time, both descending.
- Single-item lookups require both `FamilyId` and expense ID.
- Creation adds the entity and calls `SaveChangesAsync()`.
- Update relies on the tracked entity returned by the repository's single-item lookup, then calls `SaveChangesAsync()`.
- Delete removes the entity and returns whether `SaveChangesAsync()` affected any rows.

The application-level membership check and repository-level family predicate complement one another. They are not a substitute for database-backed integration tests, and this review does not establish end-to-end isolation in every route or query.

## 6. Testing Evidence

### Domain unit tests (`ExpenseTests.cs`)

The supplied tests cover valid creation, zero/negative amounts, excessive decimal precision, blank or oversized categories, oversized descriptions, nullable descriptions, empty identifiers, maximum-length boundaries, invalid dates, and one rejected update that leaves the entity unchanged.

### Application unit tests (`ExpenseServiceTests.cs`)

Moq-based tests cover successful create/update/delete, denied membership for CRUD paths, missing expenses, empty family IDs, unauthenticated current users, and deletion failure outcomes. Tests verify that denied requests do not invoke the relevant expense repository operations.

### Not yet verified

- Actual test-suite pass/fail results and coverage metrics.
- PostgreSQL-backed cross-family isolation behavior.
- Update validation tests for every invalid field.
- Concurrency and conflicting updates.
- Endpoint-level authorization and exception-to-HTTP mapping.

## 7. Decisions and Trade-offs

| Decision | Engineering benefit | Qualification |
| --- | --- | --- |
| Domain factory/update methods | Centralized business validation | Public setters permit bypass |
| Application-level membership checks | Prevents service operations for nonmembers | No role-specific checks in reviewed service |
| Family-scoped repository queries | Restricts retrieved records to a family | Database-backed verification still needed |
| Repository abstraction | Enables service tests with mocks | Integration tests remain important |
| EF Core tracking on update | Avoids unnecessary explicit attach/update in reviewed flow | Assumes the entity was loaded and tracked in the same context |
| `AsNoTracking()` on lists | Avoids tracking for read-only retrieval | Not used on update lookup |

## 8. Recommended Improvements

1. Restrict direct mutation of entity properties after confirming EF Core mapping compatibility.
2. Expand `Expense.Update()` invalid-input tests, including unchanged-state assertions.
3. Add integration tests that attempt cross-family reads, updates, and deletes against PostgreSQL.
4. Confirm role requirements for expense editing and deletion.
5. Consider optimistic concurrency if simultaneous edits are a product requirement.
6. Add a unique sort tie-breaker if stable pagination is introduced.

These are proposed improvements, not completed features.

## 9. Portfolio Takeaways

This module provides concrete examples of:

- Clean Architecture-aligned dependency direction.
- Domain-level validation of financial records.
- Family-scoped access checks before data operations.
- EF Core repository implementation behind application abstractions.
- Unit tests for both positive and negative scenarios.

**Publication note:** Review any selected source snippets, screenshots, and repository history for secrets, personal data, and licensing before adding them to the public Oimavel Engineering Portfolio.

---

*Review basis: source code and README supplied by the project owner in conversation. No code execution or independent deployment validation was performed.*
