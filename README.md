# Oimavel Engineering Portfolio

**Engineering case studies behind Oimavel, a family expense management MVP.**

Oimavel is the public product identity. The underlying engineering solution retains the internal name **SpendMate**. This repository is a curated technical portfolio, not a mirror of the application source.

## Featured Project: Oimavel

**Family Expense Management Platform**
`.NET 10` · `ASP.NET Core Minimal APIs` · `Vue 3` · `TypeScript` · `EF Core 10` · `PostgreSQL 17`

Oimavel supports personal and shared family workspaces, expense recording and review, date-range filters, and spending summaries. The chat-like expense entry interface is a **simulation**, not a production AI or messaging integration.

### Product Preview

![Oimavel dashboard on desktop](projects/oimavel/assets/screenshots/dashboard-desktop.jpg)

_Desktop dashboard: spending overview and family activity._

| Expense management                                                          | Mobile dashboard                                                              |
| --------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| ![Expense history](projects/oimavel/assets/screenshots/expense-desktop.jpg) | ![Mobile dashboard](projects/oimavel/assets/screenshots/dashboard-mobile.jpg) |

[Explore the Oimavel project](projects/oimavel/README.md) · [View the visual showcase](projects/oimavel/docs/visual-showcase.md)

## Verified Engineering Results

Oimavel is supported by automated verification across
backend, frontend, and browser-based workflows.

| Engineering Area          | Local Verification Result |
| ------------------------- | ------------------------- |
| Backend                   | 395 tests passed          |
| Frontend                  | 161 tests passed          |
| Browser E2E               | 48 tests passed           |
| Chromium                  | 16 tests passed           |
| Firefox                   | 16 tests passed           |
| WebKit                    | 16 tests passed           |
| CI Scope Classifier       | 12 tests passed           |
| Frontend Production Build | Passed                    |

### Security Verification

The latest local dependency security review reported:

- **0 Critical vulnerabilities**
- **0 High vulnerabilities**
- **0 production dependency vulnerabilities**
- **5 remaining Moderate development dependency findings**

The remaining findings are documented rather than
presented as fully remediated.

These results represent local verification.
Production deployment and operational readiness
require separate validation.

[Explore Engineering Evidence](projects/oimavel/docs/engineering-evidence.md)

## Engineering Highlights

- **Modular monolith:** Separate API, Application, Domain, and Infrastructure projects.
- **Domain modeling:** Validation of expense amounts, categories, descriptions, and dates.
- **Family-scoped access:** Membership checks before expense operations and family-filtered repository queries.
- **Request protection:** Cookie authentication, antiforgery validation, and configured authentication rate-limit policies.
- **Quality engineering:** Executed backend, frontend, and cross-browser E2E test suites, with local verification results documented in the Engineering Evidence register.

## Engineering Case Studies

| Focus                               | Documentation                                                                 |
| ----------------------------------- | ----------------------------------------------------------------------------- |
| System design and dependencies      | [System Architecture](projects/oimavel/docs/system-architecture.md)           |
| Business rules and family isolation | [Expense Management](projects/oimavel/docs/expense-management.md)             |
| Sessions and request security       | [Authentication & Security](projects/oimavel/docs/authentication-security.md) |
| Test layers and quality gates       | [Testing Strategy](projects/oimavel/docs/testing-strategy.md)                 |
| Design rationale and limitations    | [Engineering Decisions](projects/oimavel/docs/engineering-decisions.md)       |
| Desktop and mobile workflows        | [Visual Showcase](projects/oimavel/docs/visual-showcase.md)                   |
| Annotated implementation excerpts   | [Public Code Examples](projects/oimavel/docs/public-code-examples.md)         |

## Project Status and Evidence

**MVP.** Local verification results are documented in the
[Engineering Evidence](projects/oimavel/docs/engineering-evidence.md)
register.

Production deployment, operational readiness,
coverage percentages, and GitHub Actions execution
are not independently verified in this portfolio.

The images are product demonstrations supplied for the portfolio. Source-code examples are excerpts, not a standalone runnable application; licensing of any additional public source remains subject to review.

## Author

**Aditya Herdianto**
