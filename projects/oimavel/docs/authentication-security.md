# Oimavel: Authentication & Security Engineering

> **Engineering case study** | Public product: **Oimavel** | Internal codebase: **SpendMate**
> **Scope:** Source-level security review and local
> cross-browser E2E verification.
>
> The review covers authentication configuration,
> CSRF protection, family-scoped authorization,
> and selected security engineering decisions.
>
> Local test results are documented separately
> from production security and deployment verification.
>
> This is not a penetration test or production
> security certification.

## 1. Security Context

Oimavel is an MVP for personal and shared family expense workspaces. The API uses ASP.NET Core cookie authentication and family-scoped application services. Because expense records belong to family workspaces, access control must consider both the authenticated user and membership of the requested family.

The reviewed code establishes several defensive controls at API startup. Their presence in configuration is distinguishable from proof that every endpoint enforces them correctly.

## 2. Authentication and Session Handling

`SpendMate.Api/Program.cs` configures ASP.NET Core cookie authentication with:

| Setting                        | Reviewed configuration                    |
| ------------------------------ | ----------------------------------------- |
| Cookie name                    | `.SpendMate.Auth`                         |
| `HttpOnly`                     | `true`                                    |
| `SameSite`                     | `Lax`                                     |
| `SecurePolicy`                 | `None` in Development; `Always` otherwise |
| Cookie path                    | `/`                                       |
| Authentication ticket lifetime | 8 hours                                   |
| Sliding expiration             | Enabled                                   |
| Unauthenticated API response   | HTTP 401 instead of login redirect        |
| Access-denied API response     | HTTP 403 instead of redirect              |

The reviewed startup code registers `AddAuthorization()`, `UseAuthentication()`, and `UseAuthorization()`. Actual login, logout, session invalidation, and endpoint authorization requirements require inspection of `AuthEndpoints.cs` and related services.

## 3. CSRF Protection

The API registers ASP.NET Core antiforgery with a request header named `X-CSRF-TOKEN` and a cookie named `.SpendMate.Csrf`. The antiforgery cookie is `HttpOnly`, uses `SameSite=Strict`, and is secure outside Development.

Custom middleware invokes `IAntiforgery.ValidateRequestAsync()` for `POST`, `PUT`, `PATCH`, and `DELETE` requests whose path begins with `/api`. On `AntiforgeryValidationException`, it returns HTTP 400 with a generic error message.

### Cross-Browser CSRF Verification

During local Playwright E2E testing, WebKit exposed
authentication failures that were not observed
in Chromium or Firefox.

The backend returned HTTP 400 responses with
the following message:

"A valid CSRF token is required."

Investigation identified an environment-level
compatibility issue involving Secure antiforgery
cookies and an HTTP-based frontend E2E server.

The frontend E2E environment was migrated to HTTPS
rather than disabling antiforgery validation or
weakening cookie security settings.

The existing security controls were preserved:

- HttpOnly antiforgery cookies
- SameSite Strict
- Secure cookies outside Development
- Server-side antiforgery validation

Generated invitation links were also updated
to use the HTTPS frontend origin.

### Verification Outcome

The final local Playwright E2E execution passed
across all three browser engines:

- Chromium: 16 passed
- Firefox: 16 passed
- WebKit: 16 passed

**Total: 48 passed, 0 failed.**

See the [Engineering Evidence Register](engineering-evidence.md)
for implementation references and verification provenance.

### Remaining Verification

The successful E2E execution does not establish
complete CSRF coverage for every current or future
API endpoint.

Antiforgery token issuance, refresh behavior,
and endpoint-level enforcement should continue
to be reviewed separately.

## 4. Rate Limiting

The API registers fixed-window policies for authentication-related actions. Defaults outside the `Testing` environment are:

| Policy                   | Default permits | Window     | Partition key        |
| ------------------------ | --------------: | ---------- | -------------------- |
| `AuthLogin`              |               5 | 1 minute   | Client IP            |
| `AuthRegister`           |               5 | 1 hour     | Client IP            |
| `AuthVerifyEmail`        |              10 | 1 minute   | Client IP            |
| `AuthResendVerification` |               3 | 15 minutes | User ID, fallback IP |
| `AuthRequestPhoneOtp`    |               3 | 15 minutes | User ID, fallback IP |
| `AuthVerifyPhoneOtp`     |               5 | 5 minutes  | User ID, fallback IP |

All policies have queue limit zero and return HTTP 429 when rejected. The permit limits can be overridden through configuration; the `Testing` environment uses higher defaults. The policy declarations were reviewed, but **their attachment to individual endpoints was not**. Reverse-proxy configuration also affects the accuracy of client-IP partitioning.

## 5. Family-Scoped Authorization

In the reviewed `ExpenseService`, each list, create, update, or delete operation calls `EnsureMembershipAsync()` before querying or modifying expense data. It rejects an empty family ID, an unauthenticated current user ID, or a user without membership in the requested family.

The EF Core repository reinforces scoping by filtering list queries by `FamilyId` and single-item lookups by both `FamilyId` and expense ID.

**Design boundary:** Membership, rather than a family role, is the criterion visible in this service. The intended owner/member permissions should be confirmed before describing the module as role-based authorization. Integration tests against PostgreSQL should verify cross-family isolation.

## 6. Production Configuration and Data Protection

In Production, startup validates allowed hosts and configured frontend URLs. It requires a Data Protection key directory and a certificate with a private key, persists Data Protection keys to the filesystem, and protects them with the certificate.

Production database configuration is read from a designated secret file and validated before EF Core is configured with Npgsql. The production email integration uses Resend with a key loaded from a secret file after option validation.

The application also requires a configured known reverse-proxy IP, limits forwarded headers to one hop, and accepts forwarded-for/proto headers only from the configured proxy.

These are **startup configuration safeguards**. Deployment correctness, file permissions, certificate rotation, and operational resilience remain outside the evidence reviewed here.

## 7. Phone Verification: Explicit Limitation

Infrastructure registers `UnavailablePhoneOtpProvider` by default. The reviewed startup replaces it with a development provider in Development and a fake message store in E2E. No Production replacement was visible in the supplied `Program.cs`.

Therefore, the public portfolio should **not claim production phone-OTP delivery is available** until a real provider and end-to-end delivery tests are verified. The code also validates phone-OTP key formats and configuration values on startup; that is not evidence of a working production SMS integration.

## 8. Environment Separation and Diagnostics

- **Development:** development email and phone-OTP providers, development data seeding, and OpenAPI mapping.
- **Testing / E2E:** database migrations on startup; E2E-specific fake messaging and guarded support endpoints.
- **Production:** fail-fast configuration checks, certificate-protected Data Protection keys, secret-file database/email configuration, and trusted proxy settings.
- **Health checks:** `/health` for liveness and `/health/ready` for database readiness.
- **Errors:** `AddProblemDetails()` and a custom global exception handler are registered; response sanitization requires inspection of the handler implementation and tests.

The supplied README identifies production deployment and operational hardening as ongoing work. Do not describe the application as production-ready based solely on these registrations.

## 9. Frontend Dependency Security Remediation

The frontend dependency tree was reviewed as part
of the SpendMate security remediation work.

The investigation identified vulnerable
development dependencies in the dependency chain
associated with Vue Test Utils.

Dependency updates were applied without forcing
potentially incompatible package changes.

### Local Audit Results

| Severity | Remaining Findings |
| -------- | -----------------: |
| Critical |                  0 |
| High     |                  0 |
| Moderate |                  5 |

The production dependency audit reported
zero vulnerabilities.

### Residual Risk

Five Moderate findings remain associated with
development dependencies, including glob and minimatch.

These findings are documented as unresolved
dependency risks rather than being presented
as fully remediated.

The security review does not constitute
a penetration test or production certification.

### Implementation Reference

The relevant changes were integrated through
SpendMate PR #55.

Main integration reference: `4ad905e`.

See the [Engineering Evidence Register](engineering-evidence.md)
for the distinction between implementation
references and local execution evidence.

## 10. Security Review Checklist Before Publication

- [x] Execute cross-browser authentication E2E tests.
- [x] Verify HTTPS-based frontend E2E compatibility.
- [x] Document remaining dependency vulnerability findings.
- [ ] Review authentication endpoint implementation
      and session invalidation behavior.
- [ ] Verify antiforgery enforcement across all
      state-changing API endpoints.
- [ ] Verify rate-limit policy attachment.
- [ ] Verify PostgreSQL-backed cross-family isolation.
- [ ] Review global exception handling for data exposure.
- [ ] Verify production reverse-proxy configuration.
- [ ] Confirm production phone-OTP integration.
- [ ] Complete public documentation privacy review.
- [ ] Complete source excerpt licensing review.

## 11. Engineering Takeaways

Oimavel demonstrates a layered approach to
application security through authenticated sessions,
antiforgery validation, family-scoped authorization,
rate limiting, and production configuration safeguards.

Cross-browser testing exposed an environment-level
compatibility issue involving Secure antiforgery
cookies and an HTTP-based E2E frontend.

Rather than weakening security controls, the
engineering solution migrated the E2E frontend
to HTTPS and aligned generated invitation links
with the secure frontend origin.

The final local Playwright execution completed
with 48 passing tests across Chromium, Firefox,
and WebKit.

This case demonstrates the value of combining
security-aware configuration, browser testing,
and evidence-driven debugging.

However, successful local verification does not
establish production security certification,
complete endpoint coverage, or operational readiness.

---

---

\*Evidence basis: reviewed SpendMate source artifacts,
project documentation, and local verification results
supplied by the project owner.

Implementation references are documented in the
Engineering Evidence Register.

No penetration test or independent production
security certification is claimed.\*
