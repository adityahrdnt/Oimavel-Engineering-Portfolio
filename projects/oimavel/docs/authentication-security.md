# Oimavel: Authentication & Security Engineering

> **Engineering case study** | Public product: **Oimavel** | Internal codebase: **SpendMate**  
> **Scope:** Static review of supplied `Program.cs`, dependency-injection configuration, project structure, and project README. This is not a penetration test or production security certification.

## 1. Security Context

Oimavel is an MVP for personal and shared family expense workspaces. The API uses ASP.NET Core cookie authentication and family-scoped application services. Because expense records belong to family workspaces, access control must consider both the authenticated user and membership of the requested family.

The reviewed code establishes several defensive controls at API startup. Their presence in configuration is distinguishable from proof that every endpoint enforces them correctly.

## 2. Authentication and Session Handling

`SpendMate.Api/Program.cs` configures ASP.NET Core cookie authentication with:

| Setting | Reviewed configuration |
| --- | --- |
| Cookie name | `.SpendMate.Auth` |
| `HttpOnly` | `true` |
| `SameSite` | `Lax` |
| `SecurePolicy` | `None` in Development; `Always` otherwise |
| Cookie path | `/` |
| Authentication ticket lifetime | 8 hours |
| Sliding expiration | Enabled |
| Unauthenticated API response | HTTP 401 instead of login redirect |
| Access-denied API response | HTTP 403 instead of redirect |

The reviewed startup code registers `AddAuthorization()`, `UseAuthentication()`, and `UseAuthorization()`. Actual login, logout, session invalidation, and endpoint authorization requirements require inspection of `AuthEndpoints.cs` and related services.

## 3. CSRF Protection

The API registers ASP.NET Core antiforgery with a request header named `X-CSRF-TOKEN` and a cookie named `.SpendMate.Csrf`. The antiforgery cookie is `HttpOnly`, uses `SameSite=Strict`, and is secure outside Development.

Custom middleware invokes `IAntiforgery.ValidateRequestAsync()` for `POST`, `PUT`, `PATCH`, and `DELETE` requests whose path begins with `/api`. On `AntiforgeryValidationException`, it returns HTTP 400 with a generic error message.

**Verification needed:** Review `AntiforgeryEndpoints.cs`, the Vue API client, and endpoint tests to establish how tokens are issued, attached to requests, and refreshed across authentication transitions. The middleware's presence alone does not establish complete CSRF coverage for all future routes.

## 4. Rate Limiting

The API registers fixed-window policies for authentication-related actions. Defaults outside the `Testing` environment are:

| Policy | Default permits | Window | Partition key |
| --- | ---: | --- | --- |
| `AuthLogin` | 5 | 1 minute | Client IP |
| `AuthRegister` | 5 | 1 hour | Client IP |
| `AuthVerifyEmail` | 10 | 1 minute | Client IP |
| `AuthResendVerification` | 3 | 15 minutes | User ID, fallback IP |
| `AuthRequestPhoneOtp` | 3 | 15 minutes | User ID, fallback IP |
| `AuthVerifyPhoneOtp` | 5 | 5 minutes | User ID, fallback IP |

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

## 9. Security Review Checklist Before Publication

- [ ] Review `AuthEndpoints.cs`, `AuthService.cs`, and `ClaimsCurrentUser.cs` for authentication and session behavior.
- [ ] Verify antiforgery token issuance and frontend header handling.
- [ ] Verify rate-limit policy attachment to each intended endpoint.
- [ ] Test authorization failures and cross-family access using PostgreSQL-backed integration tests.
- [ ] Confirm role requirements for expense editing and deletion.
- [ ] Review the global exception handler for sensitive-data exposure.
- [ ] Confirm reverse-proxy configuration in deployment manifests.
- [ ] Document production phone-OTP as unavailable unless implementation evidence changes.
- [ ] Scan all proposed public files and Git history for credentials, personal data, and internal infrastructure details.
- [ ] Decide licensing for selected source-code examples.

## 10. Engineering Takeaways

The reviewed code illustrates a layered approach to application security: authenticated sessions, antiforgery validation, authentication rate-limit policies, application-level family membership checks, family-scoped database queries, and fail-fast production configuration. The key trade-off is that **configuration evidence is not a substitute for endpoint-level and runtime verification**.

---

*Evidence basis: source excerpts and README supplied by the project owner in the Copilot conversation. No automated test execution, live deployment access, or penetration testing was performed for this document.*
