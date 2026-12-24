# Oimavel

**Family Expense Management Platform**  
**Status:** MVP  
**Internal engineering project:** SpendMate

## Overview

Oimavel is a web application for tracking household expenses across personal and shared family workspaces. The project uses a Vue 3 and TypeScript frontend, ASP.NET Core Minimal APIs on .NET 10, and PostgreSQL with Entity Framework Core.

The goal of this portfolio entry is to explain **how the system was designed**, the rules and boundaries behind its expense module, and what has and has not been verified.

## Product Capabilities

- Registration and login with cookie-based authentication.
- Personal and shared family workspaces, membership management and workspace switching.
- Family-scoped expense creation, retrieval, editing and deletion.
- Date-range filters and dashboard spending summaries in IDR.
- A simulated chat-like expense entry UI (**not** a live AI or messaging integration).

These features are described in the original project README. The reviewed source excerpts particularly support the expense domain and family-membership access logic.

## Technology and Architecture

| Area | Implementation |
| --- | --- |
| Frontend | Vue 3, TypeScript, Vite |
| Backend | .NET 10, ASP.NET Core Minimal APIs |
| Data | PostgreSQL 17, EF Core 10 |
| Structure | Modular monolith with API, Application, Domain and Infrastructure projects |
| Testing | xUnit, Moq, Testcontainers, Vitest and Playwright (as documented in the original project) |

The backend's project references keep Application independent of Infrastructure. Expense operations check family membership before repository access; the EF Core repository additionally scopes lookups by family ID.

## Engineering Documentation

1. [System Architecture](docs/system-architecture.md)
2. [Expense Management Case Study](docs/expense-management.md)
3. [Authentication & Security](docs/authentication-security.md)
4. [Testing Strategy](docs/testing-strategy.md)
5. [Engineering Decisions & Trade-offs](docs/engineering-decisions.md)
6. [Visual Showcase](docs/visual-showcase.md)
7. [Selected Public Code Examples](docs/public-code-examples.md)

## Known Limits

- The application remains an MVP; production readiness is not independently verified.
- The phone OTP production provider was not observed as operational in the reviewed startup configuration.
- The chat demo is simulated.
- Tests and CI were identified and partly reviewed, but no test run or coverage result was independently verified for this portfolio.
- Screenshots must be redacted and added before visual gallery image links will render.
- Code excerpts are not a standalone compilable project; full source publication awaits security and licensing review.

## Publication Model

**Oimavel** is the public product identity. **SpendMate** remains the technical name of the internal codebase. This repository is a curated engineering showcase, not a mirror of the private source repository.

[Back to portfolio](../../README.md)
