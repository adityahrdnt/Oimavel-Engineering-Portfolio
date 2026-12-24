# Oimavel Engineering Portfolio

**Software engineering case studies from the development of Oimavel**, a family-oriented expense management MVP.

This portfolio focuses on architecture, domain modeling, family-scoped access, testing, and technical trade-offs. The public product is called **Oimavel**; the original internal solution and C# namespaces retain the name **SpendMate**.

## Featured Project

### [Oimavel: Family Expense Management Platform](projects/oimavel/README.md)

**Stack:** .NET 10, ASP.NET Core Minimal APIs, Vue 3, TypeScript, Vite, EF Core, PostgreSQL 17.

Oimavel supports personal and shared family workspaces, expense CRUD, date filters, and spending summaries. Its chat-like expense entry screen is a **simulation**, not a production AI or messaging integration.

**Project status:** MVP. Production rollout and operational hardening are not claimed as complete.

## Engineering Case Studies

| Topic                                           | Documentation                                                                 |
| ----------------------------------------------- | ----------------------------------------------------------------------------- |
| Architecture and dependency boundaries          | [System Architecture](projects/oimavel/docs/system-architecture.md)           |
| Domain rules and family-scoped expense access   | [Expense Management](projects/oimavel/docs/expense-management.md)             |
| Cookie authentication and request protections   | [Authentication & Security](projects/oimavel/docs/authentication-security.md) |
| Unit, integration and E2E testing approach      | [Testing Strategy](projects/oimavel/docs/testing-strategy.md)                 |
| Decisions, constraints and trade-offs           | [Engineering Decisions](projects/oimavel/docs/engineering-decisions.md)       |
| Product screens and asset publication checklist | [Visual Showcase](projects/oimavel/docs/visual-showcase.md)                   |
| Selected, annotated source excerpts             | [Public Code Examples](projects/oimavel/docs/public-code-examples.md)         |

## Evidence and Scope

These case studies are based on selected source files, project configuration, repository structure, README and screenshots reviewed during preparation. **A complete repository audit, independent test execution, production verification and security assessment have not been performed.** Source excerpts are illustrative and are not presented as a runnable open-source distribution.

Product screenshots are included in the visual showcase. All screenshots should be reviewed for personal information before publication. Please do not treat this repository as the full Oimavel application source.

## Author

**Aditya Herdianto**

---

_Engineering documentation for portfolio purposes. Public licensing of selected code samples is pending review._
