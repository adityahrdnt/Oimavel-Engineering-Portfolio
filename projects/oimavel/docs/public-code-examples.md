# Oimavel: Selected Public Code Examples

> **Hybrid portfolio publication plan**  
> Public product: **Oimavel** | Original internal codebase: **SpendMate**  
> Status: **Candidate excerpts only.** The original source repository and its history have not undergone a full secret, licensing, or privacy audit.

## 1. Purpose and Publication Boundary

This document identifies a narrow, explainable slice of the Expense Management module that demonstrates domain validation, application authorization, persistence scoping, and automated tests. It does **not** recommend copying the complete private SpendMate repository or its Git history into the public portfolio.

The excerpts below are adapted from code supplied by the project owner in the conversation. They are illustrative and **not a standalone compilable project**. Keep original class and interface names where needed to preserve technical accuracy.

## 2. Recommended Public Selection

| Candidate | Why it matters | Publication decision |
| --- | --- | --- |
| `Expense.cs` | Shows domain factory/update validation | Candidate after review; note public setters |
| `ExpenseService.cs` | Shows family-membership authorization before data access | Candidate after review |
| `IExpenseRepository.cs` | Documents the application persistence contract | Request and review original before publishing |
| `ExpenseRepository.cs` | Shows EF Core family predicates and read optimization | Candidate after review |
| `ExpenseTests.cs` | Demonstrates domain boundary testing | Candidate after review |
| `ExpenseServiceTests.cs` | Demonstrates denial paths with Moq | Candidate after review |

Do not publish unrelated production configuration, secret files, private infrastructure manifests, test accounts, or user records as part of this example.

## 3. Domain Validation Excerpt

The original `Expense.Create()` rejects nonpositive amounts and values with more than two decimal places:

```csharp
if (amount <= 0)
{
    throw new ArgumentOutOfRangeException(
        nameof(amount),
        "Expense amount must be greater than zero.");
}

if (decimal.Round(amount, 2) != amount)
{
    throw new ArgumentOutOfRangeException(
        nameof(amount),
        "Expense amount must have at most two decimal places.");
}
```

**Engineering rationale:** Monetary constraints are validated in the domain method rather than relying solely on the browser form. **Trade-off:** The reviewed entity still has public property setters, which can bypass the validated methods.

## 4. Authorization Excerpt

The reviewed `ExpenseService` checks family membership before proceeding with expense operations:

```csharp
var isMember = await membershipRepository.IsMemberAsync(
    familyId,
    currentUser.UserId,
    cancellationToken);

if (!isMember)
{
    throw new UnauthorizedAccessException(
        "The current user is not a member of this family.");
}
```

**Engineering rationale:** The application service rejects nonmembers before repository access. **Trade-off:** The reviewed service checks membership, not role-specific permissions.

## 5. Persistence Scoping Excerpt

The reviewed EF Core repository includes the requested family in a single-expense lookup:

```csharp
return await dbContext.Expenses
    .FirstOrDefaultAsync(
        x => x.FamilyId == familyId && x.Id == expenseId,
        cancellationToken);
```

The list query also filters by `FamilyId` and uses `AsNoTracking()` for read-only retrieval. These predicates reinforce application-level checks, but database-backed cross-family tests are still needed to establish end-to-end behavior.

## 6. Negative Test Excerpt

The supplied Moq tests verify that a denied member does not cause an expense to be saved:

```csharp
_membershipRepository
    .Setup(x => x.IsMemberAsync(
        _familyId,
        _userId,
        It.IsAny<CancellationToken>()))
    .ReturnsAsync(false);

var service = CreateService();

await Assert.ThrowsAsync<UnauthorizedAccessException>(() =>
    service.CreateAsync(
        _familyId,
        new CreateExpenseRequest(
            35_000m,
            "Food",
            null,
            new DateOnly(2026, 10, 28))));

_expenseRepository.Verify(
    x => x.AddAsync(
        It.IsAny<Expense>(),
        It.IsAny<CancellationToken>()),
    Times.Never);
```

**Engineering rationale:** Tests assert both the exception and the absence of a persistence side effect. No actual test run was performed as part of this portfolio review.

## 7. Proposed Repository Placement

After a source-level review, approved standalone files or a minimal compilable sample can be placed under:

```text
projects/oimavel/
  docs/
    public-code-examples.md
  code-examples/
    expense-management/
      README.md
      ...approved source files...
```

Avoid publishing a misleading partial `.csproj` or suggesting excerpts are runnable. If a compilable sample is desired, include all necessary interfaces, DTOs, entities, project references, and tests, and verify `dotnet test` on the extracted sample before claiming it works.

## 8. Release Gate Before Copying Source Files

- [ ] Confirm ownership and choose an explicit license for public source examples.
- [ ] Review every proposed file for secrets, tokens, private endpoints, and personal data.
- [ ] Check the source repository's Git history separately; do not transplant its history into the public repository.
- [ ] Inspect transitive dependencies and any configuration included in a runnable example.
- [ ] Run the extracted sample's build and tests if advertised as executable.
- [ ] Label adaptations, omissions, and limitations honestly.
- [ ] Review staged changes with `git diff --cached` before commit.

## 9. What Can Be Published Now?

**This explanatory Markdown document** is suitable as a draft public case-study companion, subject to your normal final review. The complete source files listed in Section 2 are **not yet approved for public release**. This distinction preserves the Hybrid Portfolio strategy: credible technical evidence without accidentally exposing the private project.

---

*Evidence: owner-supplied `Expense.cs`, `ExpenseService.cs`, `ExpenseRepository.cs`, `ExpenseTests.cs`, and `ExpenseServiceTests.cs`. `IExpenseRepository.cs` was identified by name in the repository tree but its content was not supplied.*
