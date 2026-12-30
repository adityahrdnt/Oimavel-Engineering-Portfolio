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

| Area      | Implementation                                                                            |
| --------- | ----------------------------------------------------------------------------------------- |
| Frontend  | Vue 3, TypeScript, Vite                                                                   |
| Backend   | .NET 10, ASP.NET Core Minimal APIs                                                        |
| Data      | PostgreSQL 17, EF Core 10                                                                 |
| Structure | Modular monolith with API, Application, Domain and Infrastructure projects                |
| Testing   | xUnit, Moq, Testcontainers, Vitest and Playwright (as documented in the original project) |

The backend's project references keep Application independent of Infrastructure. Expense operations check family membership before repository access; the EF Core repository additionally scopes lookups by family ID.

## Engineering Challenges & Solutions

### Secure Cross-Browser Authentication

During Playwright testing, WebKit exposed a
compatibility issue involving secure CSRF cookies
and an HTTP-based E2E frontend.

The E2E environment was updated to HTTPS while
preserving antiforgery validation and secure cookie
protections.

Generated invitation links were also aligned
with the HTTPS frontend origin.

**Result:** 48 Playwright E2E tests passed across
Chromium, Firefox, and WebKit.

### Family-Scoped Data Isolation

Expense operations enforce family membership checks
before accessing family-specific records.

Repository queries additionally scope relevant
expense lookups by family identifier.

This design helps prevent accidental access to
financial records belonging to another family.

### Dependency Security Remediation

Frontend dependencies were reviewed and updated
to address higher-severity vulnerability findings.

The resulting local audit reported no Critical
or High findings and no production dependency
vulnerabilities.

Five Moderate development dependency findings
remain documented for follow-up.

### Automated Quality Verification

The project was validated using:

- Backend automated tests
- Frontend Vitest tests
- Playwright cross-browser E2E tests
- Frontend production build
- CI change-scope classifier tests

[Review Engineering Evidence](docs/engineering-evidence.md)

## Engineering Documentation

1. [System Architecture](docs/system-architecture.md)
2. [Expense Management Case Study](docs/expense-management.md)
3. [Authentication & Security](docs/authentication-security.md)
4. [Testing Strategy](docs/testing-strategy.md)
5. [Engineering Decisions & Trade-offs](docs/engineering-decisions.md)
6. [Visual Showcase](docs/visual-showcase.md)
7. [Selected Public Code Examples](docs/public-code-examples.md)
8. [Engineering Evidence & Verification](docs/engineering-evidence.md)

## Known Limits

- The application remains an MVP; production readiness is not independently verified.
- The phone OTP production provider was not observed as operational in the reviewed startup configuration.
- The chat demo is simulated.
- Backend, frontend, and cross-browser E2E tests
  have been executed locally with passing results.
- Coverage percentages and production deployment
  have not been independently verified.
- GitHub Actions execution requires separate
  run-specific evidence.
- Code excerpts are not a standalone compilable project; full source publication awaits security and licensing review.

## Publication Model

**Oimavel** is the public product identity. **SpendMate** remains the technical name of the internal codebase. This repository is a curated engineering showcase, not a mirror of the private source repository.

[Back to portfolio](../../README.md)
