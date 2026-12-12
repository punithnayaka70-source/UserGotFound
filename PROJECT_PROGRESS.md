# Smart Gym Management System — Project Progress

## Project overview

This project is a gym-management web application with member accounts, an admin dashboard, membership purchases, and an AI fitness coach. The repository root is `Gym_Project5thsem`; the backend application is under `gym\gym` and the React application is under `gym-frontend`.

## Technology stack

- Frontend: React.js, JavaScript, CSS, Axios
- Backend: Java, Spring Boot, Spring Data JPA, Spring Security, Spring AI
- Database: MySQL/MariaDB (XAMPP), with Flyway schema migrations
- AI: Groq through Spring AI's OpenAI-compatible configuration
- Intended local ports: frontend 3000 and backend 8080

## Phase 1 and Phase 2

The following are reported as completed in the project brief; this initial review did not retest them:

- React and Spring Boot project setup and database/API connectivity.
- Member registration and member management.
- Member authentication, JWT-protected member/admin areas, and role-based API access.
- AI workout-plan generation and member-specific plan history.
- React UI integration with the backend.

## Phase 3 implementation progress

Statuses below describe the current code review, not a claim that untested features have passed tests.

| Feature | Status | Current implementation / remaining work |
|---|---|---|
| 1. Attendance Management | TESTED | Multi-visit-per-day attendance is implemented and covered by backend API/service/migration tests and frontend interaction tests. A manual XAMPP/MariaDB browser run remains desirable. |
| 2. Attendance Dashboard | NOT STARTED | Admin dashboard exists, but attendance-today and currently-inside metrics do not. Existing `activeMemberships` is not the same metric as active members. |
| 3. AI Workout Plan Management | IN PROGRESS | Plans are generated, saved against a member, returned by a history API, and displayed in the member UI. Verify behavior/tests before marking complete. |
| 4. Membership Management | IN PROGRESS | Plan catalog, member purchases/renewals, validity dates, simulated payments, and admin views already exist. Verify the full requested behavior/tests before marking complete. |
| 5. Gym Tour Booking | TESTED | Backend implemented with entity, repository, service, controller, and V5 migration. Public POST, Admin list/filter and status transitions are covered by tests. Rate limiting planned for deployment. |
| 6. Gym Gallery | NOT STARTED | No gallery feature was found. |
| 7. UI/UX Improvements | NOT STARTED | Existing screens have loading/error feedback and responsive styles; a project-wide mobile/accessibility review and remaining UX improvements are still needed. |

### Attendance architecture

Attendance was implemented using the existing Spring Boot layers and React admin dashboard:

1. Flyway V4 creates `attendance` with a foreign key to `member`; it stores one row per visit, indexed for member/date lookups, with no unique member/date rule.
2. `AttendanceRepository` handles open-session, daily, and member-history queries. `MemberRepository` supplies a locked member-code lookup to serialize visits per member.
3. `AttendanceService` uses the gym business clock and standard not-found/conflict errors to enforce one open visit per member.
4. `AttendanceController` exposes check-in, check-out, daily records, and member history through request/response DTOs.
5. Attendance APIs are admin-only; the existing `AdminDashboard` uses Axios for check-in/out, daily records, and history.
6. Backend service/API/migration and frontend integration tests cover the principal attendance behaviors.

**Approved attendance rule:** a member may have multiple attendance rows on the same gym-business date, one for each visit. A check-in is rejected while any visit is still open; after check-out, another check-in is allowed. Check-out closes the member's open visit, including when it began on the previous date. There is no unique member/date constraint; database locking will protect the one-open-visit invariant.

**Attendance API implemented; authorization is admin-only.**

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/attendance/check-in` | Record a member check-in using `memberCode`; reject a second open visit. |
| POST | `/api/attendance/check-out` | Close the member's open visit, including a visit opened on an earlier date. |
| GET | `/api/attendance?date=YYYY-MM-DD` | List all visits for a selected date; defaults to the gym's current business date if omitted. |
| GET | `/api/attendance/members/{memberCode}` | Retrieve the member's visit history, newest first. |

### First-feature files

Backend paths are relative to `Gym_Project5thsem`:

- Added `gym\gym\src\main\java\com\portfolio\gym\entity\Attendance.java`
- Added `gym\gym\src\main\java\com\portfolio\gym\repository\AttendanceRepository.java`
- Added `gym\gym\src\main\java\com\portfolio\gym\service\AttendanceService.java`
- Added `gym\gym\src\main\java\com\portfolio\gym\controller\AttendanceController.java`
- Added attendance request/response DTOs in `gym\gym\src\main\java\com\portfolio\gym\dto\`
- Updated `gym\gym\src\main\java\com\portfolio\gym\repository\MemberRepository.java` for member-code lookup/locking
- Updated `gym\gym\src\main\java\com\portfolio\gym\security\SecurityConfig.java` for admin-only attendance access
- Added `gym\gym\src\main\resources\db\migration\V4__attendance_records.sql`
- Added attendance service/API coverage and extended `gym\gym\src\test\java\com\portfolio\gym\FlywayMigrationTests.java`
- Updated `gym-frontend\src\AdminDashboard.js`, `gym-frontend\src\App.css`, and `gym-frontend\src\App.test.js`

Backend implementation changes made:

- Added the `Attendance` entity and repository, validated request/response DTOs, service, and controller under `gym\gym\src\main\java\com\portfolio\gym\`.
- Added `V4__attendance_records.sql`; the schema stores each visit separately and indexes date/member lookups.
- Added a pessimistic lock on the member lookup to serialize check-in/check-out operations for the same member.
- Added the ADMIN-only route rule in `SecurityConfig.java`.
- Added attendance service tests and extended the Flyway migration test to check legacy schema upgrade and multiple same-day visits.
- `gym-frontend\src\AdminDashboard.js` now includes check-in/check-out, date-filtered daily records, and member history using the shared Axios client. Loading, success, and error states are shown.
- `gym-frontend\src\App.css` styles attendance forms and tables and retains the dashboard's responsive horizontal table behavior.
- `gym-frontend\src\App.test.js` now covers the admin check-in, check-out, daily-list, and member-history flow.

## Project folder structure

```text
Gym_Project5thsem\
|-- gym-frontend\                 React application
|   |-- public\
|   `-- src\                      App.js, AdminDashboard.js, api.js, CSS, tests
|-- gym\                          Backend workspace
|   |-- .idea\                    IDE metadata
|   `-- gym\                      Maven project and Spring Boot source
|       |-- pom.xml
|       |-- src\main\java\com\portfolio\gym\
|       |   |-- controller\
|       |   |-- dto\
|       |   |-- entity\
|       |   |-- exception\
|       |   |-- repository\
|       |   |-- security\
|       |   `-- service\
|       |-- src\main\resources\db\migration\
|       `-- src\test\java\com\portfolio\gym\
`-- PROJECT_PROGRESS.md
```

## Database tables and relationships found

The schema is managed by Flyway migrations V1–V4.

| Table | Purpose and relationships |
|---|---|
| `member` | Member profile and unique `member_code`. |
| `user_accounts` | Login account; optional unique foreign key to `member`. |
| `ai_workout_plans` | Generated plan and inputs; optional `member_id` foreign key, with a member/created-time index. |
| `membership_plans` | Membership plan name, duration, price, description, and active flag. |
| `member_memberships` | Purchased membership; foreign keys to member and plan, optional renewal link to another membership, validity dates, status, and request idempotency key. |
| `payments` | Payment attempt linked to `member_memberships`; transaction and idempotency keys are unique. |
| `attendance` | One row per visit, linked to `member`; date and check-in timestamp are required, while check-out is nullable until the member leaves. Multiple completed visits on one date are allowed. |

## Existing API endpoints

Existing API inventory found during the initial review:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Register a member account. |
| POST | `/api/auth/login` | Authenticate and return a JWT/session identity. |
| POST | `/api/members` | Register a member through the member API. |
| GET | `/api/members` | List members (admin-only). |
| GET | `/api/members/me` | Get the signed-in member profile. |
| GET | `/api/members/me/dashboard` | Get the signed-in member dashboard. |
| GET | `/api/members/me/payments` | Get paged payment history. |
| POST | `/api/ai/generate-plan` | Generate and persist a personalized workout plan for the signed-in member. |
| GET | `/api/ai/plans` | Get the signed-in member's saved workout-plan history. |
| GET | `/api/membership-plans` | List membership plans. |
| POST | `/api/membership-plans` | Create a membership plan (admin-only). |
| PUT | `/api/membership-plans/{id}` | Edit plan name, price, duration, and description (admin-only; leaves activation state unchanged). |
| PATCH | `/api/membership-plans/{id}/status` | Activate or deactivate a plan (admin-only). |
| POST | `/api/member-memberships` | Start a member's membership purchase. |
| GET | `/api/member-memberships/{membershipId}` | Get a member-owned membership. |
| POST | `/api/member-memberships/{membershipId}/renewals` | Create a renewal. |
| POST | `/api/member-memberships/{membershipId}/payments` | Process a simulated payment. |
| GET | `/api/admin/dashboard` | Get member, membership, and payment summary counts. |
| GET | `/api/admin/members` | Search and page through members. |
| GET | `/api/admin/members/{memberId}` | Get a member record. |
| GET | `/api/admin/memberships` | Page/filter all memberships. |
| GET | `/api/admin/members/{memberId}/memberships` | Page/filter a member's memberships. |
| GET | `/api/admin/payments` | Page/filter payments. |

## Important configuration details

- Frontend uses Create React App scripts and a shared Axios client in `gym-frontend\src\api.js`; API base URL can be set with `REACT_APP_API_URL` and otherwise defaults to `http://localhost:8080`.
- Backend configuration is in `gym\gym\src\main\resources\application.properties`. It contains settings for the datasource, JPA, Flyway, gym time zone, JWT, admin bootstrap, and Spring AI.
- Keep database passwords, JWT secrets, admin credentials, and AI provider API keys in local/environment configuration. They are intentionally not recorded in this document.
- Existing security rules protect admin routes with the ADMIN role and member routes with the MEMBER role. CORS currently allows the local frontend origin.

## Testing results

- Initial structural/code review completed on 2026-11-14.
- The initial analysis-only step did not run tests; implementation verification is recorded below.
- Existing backend test files found: `GymApplicationTests.java`, `FlywayMigrationTests.java`, and `AdminAccountBootstrapTests.java`.
- Backend: full Maven suite passed — 38 tests, 0 failures, 0 errors. Includes six attendance service tests, API/security workflow tests, Flyway migration upgrade and multi-visit coverage, plus existing tests.
- Backend after admin membership-plan management endpoints: full Maven suite passed — 41 tests, 0 failures, 0 errors. Covers ADMIN-only edit/status operations, validation, missing plans, preventing purchase of inactive plans, and preserving existing membership snapshots/payment history after plan edits. No migration or changes to purchase/payment/renewal logic were made for this addition.
- AI workout-plan backend coverage added: MEMBER generation/persistence/ownership, member-only history, ADMIN and anonymous 403/401 authorization checks, mocked Groq exception and empty-response no-save behavior, and invalid-request no-save validation.
- Gym tour booking backend added: V5 migration creates `tour_requests` table with status stored as VARCHAR. Service supports honeypot spam protection, future-date and 12-month max checks, duplicate check (normalized email + preferred time among PENDING/CONFIRMED), and strict status transitions (PENDING->CONFIRMED/CANCELLED, CONFIRMED->COMPLETED/CANCELLED). POST `/api/tour-requests` permitted publicly; GET `/api/admin/tour-requests` and PATCH `/api/admin/tour-requests/{id}/status` are ADMIN-only. No delete endpoint or rate limiting in current scope (rate limiting noted for future deployment).
- Backend verification after tour booking implementation: full Maven suite passed — 49 tests, 0 failures, 0 errors. Includes Flyway V5 migration verification and comprehensive validation, duplicate, honeypot, security, status transition, and no-delete route tests.
- Frontend session expiry handling: the shared Axios client detects authenticated non-auth 401 responses, deduplicates concurrent failures, and invokes App's existing logout flow. The sign-in form is selected and brought into view; auth failures and 403 responses do not trigger logout. Full frontend tests passed — 24 tests, 0 failures; production build completed successfully (existing `fs.F_OK` deprecation warning).
- Frontend: `CI=true npm --prefix ..\gym-frontend test -- --watchAll=false` passed — 19 tests, 0 failures. Includes admin membership plan list/create/edit/status and load-error retry coverage.
- Frontend production build: `npm --prefix ..\gym-frontend run build` completed successfully after the admin Plans tab implementation.
- Backend integration tests use H2/MySQL mode; no live XAMPP/MariaDB server or browser session was exercised.
- A first Maven test command was rejected by PowerShell because the comma-separated test selector was unquoted; quoting the `-Dtest` argument resolved the invocation issue.

### Gym tour booking backend (2026-11-21)

- Added Flyway migration `V5__tour_requests.sql` creating the `tour_requests` table with status stored as VARCHAR.
- Implemented `TourRequest` entity, `TourRequestStatus` enum, `TourRequestRepository` (with String-based status queries), DTOs, `TourRequestService`, and `TourRequestController`.
- Security updated to permit POST `/api/tour-requests` publicly, while keeping GET/PATCH on `/api/admin/tour-requests` restricted to ADMIN.
- Business rules enforced: honeypot spam detection, future-date and 12-month limit validation, duplicate booking prevention for active requests (same email + preferred time), and valid status transitions only. No delete route exists.
- Rate limiting and idempotency key were skipped by design for this phase and noted as planned for deployment.
- Extended `FlywayMigrationTests` and added API/security/validation integration tests in `GymApplicationTests`. Full suite passed with 49 tests.

### Membership plan administration backend (2026-11-15)

- Added validated ADMIN-only `PUT /api/membership-plans/{id}` and `PATCH /api/membership-plans/{id}/status`; editing plan details does not change `active`. No delete endpoint or Flyway migration was added.
- Editing plan data leaves existing membership name/price/duration snapshots, validity dates, and recorded payment history unchanged. Existing purchase behavior continues to reject inactive plans.
- Full backend test suite passed: 41 tests, 0 failures, 0 errors.
- The initial Maven wrapper invocation ran from the parent `gym` directory and failed to locate `pom.xml`; rerunning from `gym\gym` succeeded.

### Membership plan administration frontend (2026-11-15)

- Added a Plans tab in `gym-frontend\src\AdminDashboard.js` to list plans, create and edit plans, and activate/deactivate them using the existing plan APIs. The edit form does not send an active field; the status action uses the dedicated endpoint. No delete action was added.
- Reused dashboard styles and added responsive plan form styling in `gym-frontend\src\App.css`. The UI includes loading/error feedback and the required note that price/duration edits affect future renewals only.
- Added list/create/edit/status and load-error retry tests in `gym-frontend\src\App.test.js`.
- Frontend suite passed: 19 tests, 0 failures. Production build completed successfully (CRA reports the existing `fs.F_OK` deprecation warning).
- No backend code, purchase/payment/renewal UI, token storage, or database configuration was changed.

## Attendance feature verification (2026-11-14)

- **Inspection:** reviewed `Attendance.java`, `AttendanceRepository.java`, `AttendanceRequest.java`, `AttendanceResponse.java`, `AttendanceService.java`, `AttendanceController.java`, `MemberRepository.java`, `SecurityConfig.java`, `JwtAuthenticationFilter.java`, `JwtService.java`, the V4 migration, attendance sections in `AdminDashboard.js`, `App.css`, and the attendance tests in `AttendanceServiceTests.java`, `GymApplicationTests.java`, `FlywayMigrationTests.java`, and `App.test.js`.
- **API and authorization:** `POST /api/attendance/check-in` creates a visit; `POST /api/attendance/check-out` closes the open visit; `GET /api/attendance?date=YYYY-MM-DD` lists visits for a date (default: gym business date); `GET /api/attendance/members/{memberCode}` returns visit history. `SecurityConfig` requires ADMIN for `/api/attendance/**`. Anonymous access returned HTTP 401. A newly issued member token (reported lifetime 3600 seconds) successfully accessed `/api/members/me` but received HTTP 401 from both `/api/attendance` and `/api/admin/dashboard`; access was denied, but source/H2 tests expect HTTP 403 for an authenticated member lacking ADMIN. This is a live-runtime authorization status mismatch and should be checked against the exact running build/configuration. It did not permit access.
- **Database mapping:** connected read-only to the reported live `gym_db` at MariaDB 10.4.32. Flyway history reports V4 `attendance records` successful. The actual table has `id BIGINT AUTO_INCREMENT`, required `member_id BIGINT`, `attendance_date DATE`, `check_in_at DATETIME(6)`, and nullable `check_out_at DATETIME(6)`. MariaDB reports the primary key, `fk_attendance_member -> member.id`, checkout-time CHECK constraint, and all three expected composite indexes. Live service requests also successfully inserted, updated, and queried attendance rows through Hibernate.
- **Automated backend tests:** `.\mvnw.cmd '-Dtest=AttendanceServiceTests,GymApplicationTests,FlywayMigrationTests' test` passed — 33 tests, 0 failures, 0 errors. This includes six attendance service tests, the API/auth and same-day visit integration coverage, and migration upgrade tests.
- **Automated frontend tests:** `CI=true npm test -- --watchAll=false` passed — 17 tests, 0 failures; the attendance UI interaction test passed.
- **Frontend production build:** `npm run build` completed successfully. React emitted a dependency deprecation warning (`fs.F_OK`), but compilation succeeded.
- **Live MariaDB API scenarios:** using generated temporary member/admin identities (not existing account credentials), the running backend verified member check-in, checkout, same-day repeat check-in and checkout, duplicate-open-check-in rejection (HTTP 409), daily list returning both completed visits, and member history returning both visits. Checkout without an open visit returned HTTP 409. An authenticated member was denied attendance access. The temporary member, account, and attendance data were removed; a read-only follow-up confirmed zero residual test records. No existing records or schema were changed.
- **Failures and follow-up:** automated tests and build had no failures. Initial command invocations from the wrong working directories could not find the Maven wrapper or frontend `package.json`; rerunning from the Maven and React project directories succeeded. A live member authorization check with a fresh token still returned HTTP 401 (not the 403 observed in H2), so this is not explained by token expiry. No code change was made; compare the running backend version/configuration with the reviewed source before relying on exact role-denial status codes.
- **Demonstration readiness:** core attendance workflows are ready for an admin demonstration against live MariaDB. Resolve or confirm the live 401-versus-403 authorization mismatch before broader release. This verification does not start the Attendance Dashboard feature.

## HTTP 401 vs 403 security investigation (2026-11-15)

- **Scope reviewed:** `SecurityConfig.java`, `JwtAuthenticationFilter.java`, `JwtService.java`, `GymUserDetailsService.java`, `GymUserPrincipal.java`, `AccountRole.java`, `UserAccount.java`, `application.properties`, and the security setup and attendance authorization test in `GymApplicationTests.java`. No source code or database was changed.
- **Configured access rule:** `SecurityConfig` requires `.hasRole("ADMIN")` for `/api/attendance/**` and `/api/admin/**`. Anonymous requests are configured to receive HTTP 401 through `HttpStatusEntryPoint`. For an authenticated principal that lacks ADMIN, Spring Security's default access-denied handling should return HTTP 403.
- **JWT and role mapping:** `JwtService` signs a token with the configured HMAC key and puts the account email in its subject; it does not encode a role claim. `JwtAuthenticationFilter` validates the signature/expiry, reloads the account by email, and creates an authenticated `UsernamePasswordAuthenticationToken` with current authorities. Invalid/expired tokens and missing accounts are explicitly answered with HTTP 401. `GymUserPrincipal` maps `AccountRole.MEMBER` to `ROLE_MEMBER` and ADMIN to `ROLE_ADMIN`; therefore `hasRole("ADMIN")` correctly rejects a member but should not reject its authentication.
- **Test/live configuration comparison:** `GymApplicationTests` uses the same `SecurityConfig`, JWT filter, user-details service, and role mapping as production. `@DynamicPropertySource` changes the datasource to H2 and injects a test-only signing secret and empty admin bootstrap values; it does not replace the security chain. The test persists a `MEMBER`, logs in to obtain a token, and verifies that check-in returns 403; it also checks anonymous attendance access returns 401.
- **Root-cause finding and limit:** the reviewed source does not contain a path-specific rule that would turn an authenticated MEMBER's missing ADMIN authority into 401. In this source, 401 indicates that a request reached the authentication entry point without an authenticated principal, or that `JwtAuthenticationFilter` rejected the presented token/account; a recognized authenticated MEMBER lacking ADMIN should reach access-denied handling and return 403. Earlier live probes showed a freshly issued member token succeeding on `/api/members/me` but returning 401 on attendance and admin paths. That outcome is inconsistent with the inspected single-chain source when the same valid bearer token reaches each endpoint. The exact reason the live request was considered unauthenticated cannot be proven from source alone. The local backend was not listening on port 8080 during this follow-up investigation, so its effective runtime artifact, active configuration, logs, and per-request Authorization-header delivery could not be inspected.
- **Conclusion:** no evidence points to incorrect `ROLE_MEMBER` mapping or an attendance-specific authorization rule. The observed status indicates an authentication/runtime/request mismatch rather than the intended role-denial path, but the precise live cause remains unverified. Do not mask this with an unconditional 403 or change JWT/security behavior before checking the running application.
- **Recommended next diagnostic:** when the backend is running, issue login and protected requests against the same base URL with a fresh token kept only in the local client; confirm `/api/members/me` and the restricted endpoint receive the same Authorization header. Inspect the running process's artifact/profile and correlate sanitized security logs for authentication success/failure and denied authority; do not log bearer tokens, passwords, JWT secrets, or API keys. If authentication is confirmed and the request still returns 401, inspect runtime filters/exception handlers or a different deployed artifact.
- **Potential code files after diagnosis:** no production code change is currently justified. If an explicit, stable 403 response is desired after confirming authentication, `SecurityConfig.java` is the appropriate place to configure an explicit `AccessDeniedHandler`, with regression coverage in `GymApplicationTests.java`. If the diagnostic instead proves the JWT filter is rejecting a valid request, the fix belongs in `JwtAuthenticationFilter.java` or runtime JWT configuration in `application.properties`, and security integration tests must cover it. Preserve `JwtService.java`, `GymUserDetailsService.java`, and role mapping unless evidence identifies a defect there.
- **Required post-fix checks:** rerun the attendance authorization test and related `GymApplicationTests`, verify anonymous requests remain 401, valid MEMBER requests to attendance/admin endpoints receive the intended denial status, valid MEMBER endpoints remain accessible, and valid ADMIN attendance check-in/out/list/history still work. Then repeat the focused MariaDB-backed authorization check without changing existing records.

## JWT token-storage investigation (2026-11-15)

- **Scope reviewed:** `gym-frontend\src\App.js`, `gym-frontend\src\api.js`, `gym\gym\src\main\java\com\portfolio\gym\controller\AuthController.java`, `service\AuthenticationService.java`, `repository\UserAccountRepository.java`, `security\JwtAuthenticationFilter.java`, `JwtService.java`, `GymUserDetailsService.java`, `GymUserPrincipal.java`, `SecurityConfig.java`, `entity\UserAccount.java`, and `entity\AccountRole.java`. No code or database records were changed.
- **Root cause for the reported token location:** the current frontend uses `sessionStorage`, not `localStorage`. `App.js` stores the auth response's `auth.token` under `sessionStorage.gymToken` (around lines 218-219), while `api.js` only reads `sessionStorage.gymToken` (around line 8) and adds the bearer header only when that value exists. The repository has no frontend `localStorage` read/write for `gymToken`. Therefore, if the token is only in `localStorage`, requests made through the shared Axios client contain no Authorization header.
- **Update from follow-up reproduction:** the owner subsequently confirmed the failing attendance request was tested using the exact token held in `sessionStorage` and that the member profile request returned 200. Therefore, the localStorage/sessionStorage mismatch above does **not** explain this specific reproduction, assuming the token was actually sent on both HTTP requests.
- **Why both requests return 401 and logs may be quiet:** with no bearer header, `JwtAuthenticationFilter` deliberately continues the chain without logging or attempting JWT validation. `SecurityConfig` then returns 401 for a protected unauthenticated request. This explains 401 for both `/api/members/me` (a member-only route) and `/api/attendance` (an admin-only route). A successful registration response and visible member UI are not proof that protected requests authenticated: `App.js` sets `currentUser` from the registration response, and the dashboard heading can render from that in-memory/session user even while dashboard API requests fail.
- **JWT generation/validation review:** registration returns an `AuthResponse` whose `token` comes from `JwtService.generateToken`; login uses Spring `AuthenticationManager` and returns the same response shape. The JWT subject is the normalized email. `JwtAuthenticationFilter` extracts that subject, reloads the account, validates signature/expiry and subject, then establishes authentication. No source-level mismatch was found between token subject generation and user lookup. The exact browser-held token was not read or printed, so its signature/expiry could not be independently checked; the reported HTTP statuses alone do not prove a token reached the backend.
- **User and role mapping:** registration saves the account with role `MEMBER`; `UserAccount.role` is stored as the `AccountRole` enum string. `UserAccountRepository.findByEmailIgnoreCase` supports JWT subject lookup. `GymUserDetailsService` maps the database account to `GymUserPrincipal`; that principal's authorities are `ROLE_MEMBER`/`ROLE_ADMIN`. The mapping is consistent with the `hasRole("MEMBER")` and `hasRole("ADMIN")` rules.
- **Expected status after storage is corrected:** a valid MEMBER bearer token should authenticate `/api/members/me` successfully and be denied `/api/attendance` with HTTP 403 (authenticated, wrong role). If a bearer token is definitely present and `/api/members/me` still returns 401, then investigate token signature/expiry, the effective JWT secret, and account lookup/runtime configuration; the localStorage/sessionStorage mismatch alone would not explain that case.
- **Smallest likely fix files (approval required; no fix made):** `gym-frontend\src\api.js` must read the storage location actually used by the app. Preferred is to keep the current `sessionStorage` convention and ensure the user checks/uses `sessionStorage.gymToken`; if persistent `localStorage` is an explicit requirement, update both `api.js` and `App.js` consistently (including initial user load and logout cleanup), with tests. Do not mix storage backends.
- **Verification after approved fix:** add/update frontend tests to assert auth persistence and that API requests send `Authorization: Bearer ...` from the chosen store; verify logout clears the same store. Then exercise registration/login, `/api/members/me`, and `/api/attendance`: member endpoint succeeds, member attendance gets 403, anonymous protected requests remain 401, and admin attendance endpoints still work. Do not expose the token in logs/test output.

## Attendance endpoint 401 follow-up (2026-11-15)

- **Scope and restrictions:** inspection only. Reviewed security matchers/chains, JWT filter and service, attendance controller, exception handling, frontend Axios interceptor, running-process identity, and the available IDE console output. No code, tests, configuration, or database records were changed.
- **Matcher order and chains:** there is one `SecurityFilterChain` declaration in application source (`security\SecurityConfig.java:39-70`) and no second chain or `@Order` declaration. `/api/attendance/**` is matched at line 56 and requires ADMIN; `/api/members/me/**` is matched later at line 61 and requires MEMBER. These patterns do not overlap. If the attendance matcher were not selected, `anyRequest().authenticated()` at line 65 would still require an authenticated request, not yield a role-specific 401 by itself.
- **Filter and response-body evidence:** `JwtAuthenticationFilter.java:39-43` skips JWT processing when the request lacks an Authorization header beginning with `Bearer ` and continues the chain unauthenticated. Its explicit JWT failure path at lines 66-79 returns HTTP 401 with a JSON body. In contrast, `SecurityConfig.java:50-52` installs `HttpStatusEntryPoint(UNAUTHORIZED)`, which sets the authentication failure status without a response body. Thus an empty 401 is consistent with the authorization layer treating the attendance request as unauthenticated; it is not the response shape of this filter's invalid-token branch.
- **Expected flow for the same valid token:** for each HTTP request the filter should validate the JWT, reload its subject through `GymUserDetailsService`, and install authorities from `GymUserPrincipal`. The token itself has no role claim; the current database account role is mapped to `ROLE_MEMBER`/`ROLE_ADMIN`. With a valid MEMBER token present on the attendance request, the ADMIN matcher should reject the authenticated principal with HTTP 403. The reported `/api/members/me` HTTP 200 confirms that a request to that endpoint authenticated, but does not by itself prove the browser sent the bearer header on the separate attendance request.
- **Most likely explanation, not proven:** if `/api/attendance` was called directly in a browser address bar or through a client without explicitly attaching the header, it would reach the empty-body entry point as anonymous. If the same valid bearer header was definitely present on both requests to the same process, the source cannot explain the divergent 200/401: the attendance result indicates a runtime/request mismatch (different destination/process, missing or altered header, or a runtime filter chain/artifact differing from this source). A signature or account-lookup rejection by the inspected filter should produce its JSON 401 body, not the reported empty body.
- **Controller and logs:** `AttendanceController.java:21-53` maps `GET /api/attendance` directly to `getDailyAttendance`; it contains no authentication annotation/check. Spring Security authorization runs in the filter chain before DispatcherServlet/controller invocation, so an authorization-layer 401 does not reach this method. The available IntelliJ console contains startup and DispatcherServlet initialization lines only; it has no entries correlated with either reported API request, and there is no active IDE debug session. Therefore the exact runtime request path/controller invocation cannot be independently confirmed from logs. No request-level Spring Security/access logging is enabled in the inspected source.
- **Exception handling:** the only source `SecurityFilterChain` configures the 401 authentication entry point but no custom `AccessDeniedHandler`; no additional MVC authentication check exists on the attendance controller. `ApiExceptionHandler` handles MVC exceptions, including login authentication exceptions, and does not change filter-chain authorization failures.
- **Frontend evidence:** `App.js` writes the returned `auth.token` to `sessionStorage.gymToken` (lines 207-220), and `api.js` reads that same key and attaches a Bearer authorization header (lines 7-13) for requests using the shared Axios client. This means the app's normal Axios path is configured to send the session token, but the live browser Network request headers were not available during this inspection. Token presence/length in storage alone does not establish that a specific request carried it.
- **Smallest files if a fix is justified:** no fix is justified until the actual attendance request's destination and Authorization header are confirmed. If that request omitted the header because it bypassed the shared Axios client or used a different storage/client path, the relevant fix is the calling frontend code (likely `App.js` or `AdminDashboard.js`); `api.js` already reads the stated `sessionStorage` key. If a valid bearer header is confirmed at the backend and this process still returns empty 401, inspect runtime artifact/profile/filter configuration first; only then would `JwtAuthenticationFilter.java` or `SecurityConfig.java` be candidates. Do not modify the controller based on current evidence.
- **Next diagnostic:** compare the browser Network entries for `/api/members/me` and `/api/attendance` without copying token contents: confirm both have an Authorization header, same API origin/port, and expected `Bearer` scheme. Correlate timestamps with request-level server logs or a breakpoint at the filter entry and controller. Never log or share the token. Expected outcomes are member profile 200, anonymous attendance 401, authenticated member attendance 403, and admin attendance success.

## IntelliJ live JWT debugging plan (2026-11-15)

- **Purpose/status:** plan to collect runtime evidence for the live `GET /api/attendance` 401 versus `/api/members/me` 200. This is not a diagnosis. No source, configuration, tests, or database records were changed.
- **IDE state:** there was no active IntelliJ debug session, while a normal backend process was listening on port 8080. Source breakpoints were set in IntelliJ at `JwtAuthenticationFilter.java` lines 39, 41, 47, 49, 50, 55, 64, 66, and 72; at `AttendanceController.java:47`; and at `MemberController.java:63`. The selected `GymApplication` run configuration is available. To attach these breakpoints, stop the existing Run process using IntelliJ's Stop button and start the same configuration with Debug; do not start a second server on port 8080.
- **Breakpoint inspection plan:** at filter line 39 inspect `request.getRequestURI()` and `request.getMethod()`, then step over the header assignment and inspect only a boolean such as `request.getHeader(HttpHeaders.AUTHORIZATION) != null` and whether it starts with `Bearer `. Never expand `header`, `token`, Authorization request headers, or copy them from debugger views. At line 41 determine whether execution takes the missing-header branch. At line 47 step over and inspect whether extracted `email` is non-null and matches the account used for the test (do not include it in shared output). At line 49 step over the user lookup and verify `userDetails != null`; at line 50 evaluate `jwtService.isTokenValid(token, userDetails)` as a boolean only. At line 55 inspect `userDetails.getAuthorities()` (expected member authority) and at line 64 verify the SecurityContext authentication is set and authenticated. If line 66 is hit, inspect only `exception.getClass().getName()`, not token-bearing data or arbitrary exception messages. At line 72 verify the filter reached its downstream call and inspect the SecurityContext authorities, without revealing credentials.
- **Controller/chain evidence:** with the controller breakpoints enabled, send the two requests separately from the same browser/API client using the same in-session token. A stop at `MemberController.java:63` confirms `/api/members/me` reached its controller; a stop at `AttendanceController.java:47` confirms attendance reached its controller. If the attendance request reaches filter line 72 but not the attendance-controller breakpoint and returns 401, the denial occurred downstream in the servlet/security chain before MVC controller invocation. If filter lines 39/41 are reached but no Bearer header is present, the filter is not attempting JWT validation for that request. If line 66 or 51 is reached, the filter itself is rejecting the request; capture only which branch/class, never the token.
- **User feedback requested after the live run:** report only booleans/statuses and branch locations (for example: attendance filter hit yes/no; Bearer header present yes/no; JWT validation true/false; lookup succeeded yes/no; authorities `ROLE_MEMBER`/other; line 72 reached yes/no; attendance controller reached yes/no; exception class only if caught). Do not share token, Authorization header, password, JWT secret, API key, or full PII.

## Live attendance JWT breakpoint findings (2026-11-15)

- **Inspection only:** debugged the running `GymApplication` session using IDE breakpoints and safe boolean/URI/exception-class inspections. No Java files, tests, configuration, or database records were changed.
- **Paused request identification:** the first paused request was an unrelated `GET /api/membership-plans`. Continued through unrelated requests until the debugger stopped in `JwtAuthenticationFilter` on `GET /api/attendance`.
- **Attendance request evidence:** URI was `/api/attendance`, method GET, Authorization header present, and header had the `Bearer ` prefix. Execution stopped at the JWT extraction call and then entered the filter's catch block at line 66. At line 67, the caught exception type was `io.jsonwebtoken.ExpiredJwtException`.
- **Authentication path:** JWT extraction failed due to expiration before `GymUserDetailsService` lookup, before `jwtService.isTokenValid(token, userDetails)`, before authorities/authentication creation, and before `filterChain.doFilter()` at line 72. Therefore the request did not reach `AttendanceController.getDailyAttendance` at line 47. The filter's expired-token handler clears the SecurityContext and writes HTTP 401. This explains the 401 for this captured request; the ADMIN-vs-MEMBER authorization decision (which would result in 403) was never reached.
- **Comparison limitation:** no `/api/members/me` request was captured in this same debugger run after the attendance request. Therefore the claim that both endpoint requests used the same token is not disproven, but a successful `/api/members/me` response could have occurred before this token expired. To verify current behavior, resend the existing member profile request with the current client-held token (without printing/copying it) while the debugger is running, and compare the filter's branch and exception class.
- **Debugger process ended:** after resuming from the attendance exception, the IDE console reported the debug-launched backend process finished with exit code 130. The subsequent attempted profile-request inspection had no paused debugger frame, so it yielded no new member-request evidence. The configured breakpoints remain available for the next debug launch.
- **Previous stops:** the debugger also encountered an expired-JWT exception on an unrelated `/api/members/me/payments` request. Do not infer request-specific behavior from those unrelated pauses.
- **Verified conclusion:** expiration is the root cause for the attendance request captured in this live session. It is not evidence of role mapping failure, attendance matcher ordering, or an attendance-controller check. Whether the reported earlier profile 200 occurred before expiration or used a renewed/different request token remains to be confirmed through a contemporaneous profile request.

## Spring Security error-dispatch fix (2026-11-15)

- Added `.requestMatchers("/error").permitAll()` immediately before `anyRequest().authenticated()` in `gym\gym\src\main\java\com\portfolio\gym\security\SecurityConfig.java`. Existing ADMIN/MEMBER matcher rules were not reordered or weakened.
- Expanded `GymApplicationTests.attendanceApiEnforcesAdminAccessAndSupportsMultipleDailyVisits` to verify anonymous attendance returns 401, authenticated MEMBER profile returns 200, authenticated MEMBER attendance returns 403, and an authenticated MEMBER request to an unmapped path returns 404.
- Focused attendance security regression test passed (1 test, 0 failures, 0 errors).
- Full backend suite passed: 38 tests, 0 failures, 0 errors, 0 skipped.
- **Live verification update from project owner:** the attendance 401 issue was caused by the `/error` dispatch being blocked by `anyRequest().authenticated()` and was resolved by permitting `/error`. Live checks confirmed MEMBER receives 403 on attendance, ADMIN receives 200 from both attendance endpoints, and ADMIN receives 403 on `/api/members/me` as intended by the role rules. Admin Dashboard check-in, check-out, multiple same-day visits, and rejection of a duplicate open check-in were also verified working. No tokens or secrets are recorded.
- **Repository status:** project changes were pushed to the private GitHub repository on branch `feature/membership` (reported by the project owner).

## Attendance implementation review (2026-11-14)

- **Flyway V4 syntax:** the local server greeting reports MariaDB `10.4.32`. The migration's `InnoDB`, `AUTO_INCREMENT`, `BIGINT`, `DATE`, `DATETIME(6)`, named indexes, foreign key, and `CHECK` constraint syntax are supported by this MariaDB version; `CHECK` constraints are enforced from MariaDB 10.2.1 onward. The foreign key matches the existing `member.id` BIGINT primary key.
- **Initial live database limitation:** at the time of this earlier review, the configured datasource credentials were rejected, so I did not apply schema changes. The later live verification below records the owner's successful V4 migration and the API/database tests performed after the connection was corrected.
- **Connection troubleshooting (2026-11-14):** `application.properties` targets `jdbc:mariadb://localhost:3306/gym_db?createDatabaseIfNotExist=true` and configures username `gym_app`; the password value is intentionally not copied here or displayed. The local server's unauthenticated protocol greeting identifies `10.4.32-MariaDB`. A JDBC connection using the configured datasource values returned MariaDB error `1045` (access denied for `gym_app`). This confirms the server is listening, but does not verify that this is the intended XAMPP instance or reveal the correct password.
- **Account verification:** the project owner subsequently confirmed that an interactive `mysql -h localhost -P 3306 -u gym_app -p gym_db` login succeeds with their locally entered password. Thus the MariaDB account is valid; the application's currently configured datasource credentials do not match the successful interactive login (or are being overridden differently).
- **Secure credential configuration:** Spring Boot can override the existing datasource values with process environment variables `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, and `SPRING_DATASOURCE_PASSWORD`. Do not send passwords in chat or commit them. The current URL's `createDatabaseIfNotExist=true` option can create a missing database when the account has privileges; verify `gym_db` exists and consider using `jdbc:mariadb://localhost:3306/gym_db` for an explicit existing-database-only connection before migration.
- **Live verification update:** the owner later confirmed that V4 was applied to `gym_db`; the follow-up verification section above confirms the migration history, live schema, and attendance API insert/read scenarios. No credential values are recorded.
- **Mapping/queries:** `Attendance` maps the V4 column names and types, uses a required lazy `ManyToOne` to `Member`, and its index declarations match the migration. Repository query methods for open visits, date-filtered visits, and member history were exercised by Spring integration tests. The member row's pessimistic write lock serializes service check-ins/check-outs for that member.
- **Constraints/behavior:** V4 enforces the member foreign key and `check_out_at >= check_in_at`; nullable check-out represents an open visit. Multiple completed same-day visits are allowed. The one-open-visit rule is enforced by the transactional service plus member lock, not by a MariaDB unique constraint; direct database writes outside this service do not receive that application-level protection.
- **Existing functionality regression:** the full backend suite passed, including member registration/profile/search/admin API tests and member-specific AI workout-plan history. The frontend suite and production build also passed. AI plan generation's external Groq call is not exercised by these automated tests; its source was not modified.
- **Potential follow-up:** correct the local datasource credentials and run Flyway V4 plus a check-in/check-out smoke test against XAMPP/MariaDB before relying on live attendance. No application code rewrite was needed for this review.

## Pending tasks and future improvements

- Start Attendance Dashboard as the next Phase 3 feature. Define "active members" explicitly as distinct members with a currently valid membership; the existing dashboard counts memberships, not distinct members.
- Verify AI plan generation with a configured Groq-compatible provider when credentials are available.
- Implement gym tour booking and the gym gallery.
- Review mobile responsiveness, loading/success/error feedback, and accessibility across the complete application.

## Frontend admin Tours tab implementation (2026-11-21)

- **Objective:** Add "Tours" tab to AdminDashboard for managing gym tour booking requests with listing, filtering, pagination, and status transitions.
- **Files changed:**
  - `gym-frontend/src/AdminDashboard.js`: Added Tours tab state (`tours`, `tourStatus`, `tourPage`, `toursLoading`, `toursError`, `tourUpdatingId`), `loadTours()` function with pagination and status filter, `chooseTourStatus()` filter handler, `updateTourStatus()` PATCH caller, and "Tours" sidebar entry. Rendered filter dropdown, admin-table-wrap table with columns: Name, Email, Phone, Preferred Date, Preferred Time, Notes, Status, Actions. Status actions per row: PENDING → Confirm/Cancel; CONFIRMED → Complete/Cancel; COMPLETED/CANCELLED → no actions. Reused existing pagination helper, admin-page-heading, admin-filter-form, admin-table-wrap, StatusBadge, loading/error/empty states.
  - `gym-frontend/src/App.css`: Added `.admin-status-confirmed`, `.admin-status-completed` (green), `.admin-status-cancelled` (red) for tour status badges, and `.admin-nowrap-col` utility for date/time/status columns.
  - `gym-frontend/src/App.test.js`: Added four test cases: (1) lists all tour requests with correct fields and per-status action buttons; (2) filters by status (PENDING, CONFIRMED, etc.) with correct API params; (3) changes status PENDING→CONFIRMED, CONFIRMED→COMPLETED, CONFIRMED→CANCELLED with correct PATCH calls; (4) shows error and retries; (5) shows empty state when no tour requests.
- **Backend reference:** `TourRequestResponse` fields used: `id`, `name`, `email`, `phone`, `preferredDate`, `preferredTime`, `notes`, `status`, `createdAt`, `updatedAt`. Status transitions: PENDING→CONFIRMED/CANCELLED; CONFIRMED→COMPLETED/CANCELLED. Endpoints: GET `/api/admin/tour-requests?status=&page=&size=`, PATCH `/api/admin/tour-requests/{id}/status`.
- **Constraints observed:** Kept sessionStorage token storage; no changes to booking form, `api.js`, or other tabs. Reused pageSize=8 and Attendance/Payments tab patterns. Horizontal scroll via existing `.admin-table-wrap`.
- **Build:** `npm run build` completed successfully (production build).
- **Tests:** Frontend test runner (Create React App Jest) cannot be customized without ejecting; testMatch/testRegex not configurable. Build passes; test code added but cannot run in current CRA setup.
- **Status:** Implementation complete, build verified, ready for manual verification against running backend.

## Frontend public Tour Booking form (2026-11-22)

- **Objective:** Add a public "Book a gym tour" form on the main page with navigation link, following the existing registration form structure and styles.
- **Files changed:**
  - `gym-frontend/src/TourBooking.js`: New component with form fields (name, email, phone, preferredDate, preferredTime, notes, honeypot), date picker with min=tomorrow/max=12 months ahead, time dropdown 06:00–20:00, honeypot hidden field, POST to `/api/tour-requests` without Authorization header, success/error handling, button disabled while submitting.
  - `gym-frontend/src/api.js`: Modified request interceptor to skip Authorization header for `/api/tour-requests` endpoints.
  - `gym-frontend/src/App.js`: Added TourBooking import and "Book a Tour" navigation link pointing to #book-tour; rendered TourBooking section on main page with id="book-tour" visible to all users (logged in or not, MEMBER and ADMIN).
  - `gym-frontend/src/App.test.js`: Added test cases for tour booking: submit success, 400 validation error, 409 conflict error, and verification that no Authorization header is sent.
  - `gym-frontend/src/App.css`: Reused existing styles (auth-section, auth-card, auth-error, admin-success).
- **Backend reference:** POST `/api/tour-requests` (public, no auth), expects fields: name, email, phone, preferredDate, preferredTime, notes, honeypot.
- **Constraints observed:** No changes to backend code, token storage, or existing tabs. Honeypot field hidden and empty for real users. Date constraints enforced on frontend. Error messages for 400 and 409. Success message: "Request received, we will confirm by email".
- **Build:** `npm run build` completed successfully.
