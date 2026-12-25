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

## Engineering Highlights

- **Modular monolith:** Separate API, Application, Domain, and Infrastructure projects.
- **Domain modeling:** Validation of expense amounts, categories, descriptions, and dates.
- **Family-scoped access:** Membership checks before expense operations and family-filtered repository queries.
- **Request protection:** Cookie authentication, antiforgery validation, and configured authentication rate-limit policies.
- **Quality engineering:** Unit, integration, frontend, and browser E2E test suites documented in the source project. Independent execution results are not claimed here.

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

**MVP.** Production deployment and operational hardening are not claimed as complete. Case studies are based on selected source excerpts, project configuration, the source README, and screenshots. No independent full-repository audit, successful test run, or production security certification is claimed.

The images are product demonstrations supplied for the portfolio. Source-code examples are excerpts, not a standalone runnable application; licensing of any additional public source remains subject to review.

## Author

**Aditya Herdianto**
