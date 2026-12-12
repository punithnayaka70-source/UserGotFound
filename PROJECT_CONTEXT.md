# Urban Fitness Gym Management System

## Current project status

- **Phase 1:** Completed and verified. Java 21 backend tests, frontend tests/build, live MariaDB schema validation, and read-only API checks passed as recorded below.
- **Phase 2:** Stages 2.1 through 2.6 are implemented and verified.
- **Phase 3:** Not started; wait for explicit user approval before planning or implementation.
- **Live MariaDB:** Flyway V3 was successfully applied to `gym_db` only after explicit user approval and backup verification.
- **V3 rollout review:** The phpMyAdmin export was restored into `gym_db_backup_test` and verified against `gym_db` before approval. The live migration and post-migration checks passed; no previous application rows changed.
- **Stage 2.2:** Membership purchase and simulated payment activation are implemented and tested; no additional migration or live database writes were made for this stage.
- **Stage 2.3:** Member dashboard and membership history are implemented and tested. No database migration or live database write was made.
- **Stage 2.4:** Membership renewal and expiry behavior is implemented and tested. No database migration or live database write was made.
- **Stage 2.5:** Member payment history and payment result details are implemented and tested. No database migration or live database write was made.
- **Stage 2.6:** Admin dashboard, member search/details, membership filtering, and payment management are implemented and tested. Admin APIs are read-only and restricted to ADMIN. No database migration or live database write was made.
- **Admin bootstrap verification (2026-11-10):** The configured Windows User variables were loaded into the backend process without printing their values. Startup completed and a credential-safe login check returned role `ADMIN`. See the Phase 2, Stage 2.6 verification notes for database and member-record safeguards.
- **Exact next task:** Wait for approval before starting Phase 3 planning.

## Phase 1 status: member authentication and data safety

Phase 1 adds member/admin accounts, BCrypt password hashes, JWT login, a private member profile endpoint, and unique member IDs. Member and administrator access is separated by role. AI workout plans created after sign-in are linked to their member, and history only returns that member's plans. Membership plans remain publicly readable; creating a plan requires an administrator.

The existing React membership-plan display and AI generation/Markdown workflow remain in place. React keeps the short-lived JWT in `sessionStorage` and clears it on logout. Because authentication is stateless, browser logout clears the local token but cannot revoke a copied token; it expires after the configured lifetime.

## Project layout

- `gym/` — Spring Boot 3.3.4, Java 21, Spring Data JPA, Spring Security, Flyway, Spring AI/Groq.
- `gym-frontend/` — React application, Axios API client, membership plan display, member sign-in/registration, and AI workout history.
- `gym/gym/src/main/resources/db/migration/` — versioned database migrations.

The repository root is this directory, containing only the backend and frontend projects. A local exclusion prevents the backend ZIP archive from being added.

## Phase 1 API

| Method | Endpoint | Access |
|---|---|---|
| `POST` | `/api/auth/register` | Public; creates a validated member account |
| `POST` | `/api/auth/login` | Public |
| `POST` | `/api/members` | Public registration alias; uses the same validation and service |
| `GET` | `/api/members/me` | Authenticated member's own profile |
| `GET` | `/api/members` | ADMIN |
| `GET` | `/api/membership-plans` | Public |
| `POST` | `/api/membership-plans` | ADMIN |
| `POST` | `/api/ai/generate-plan` | MEMBER |
| `GET` | `/api/ai/plans` | MEMBER; returns only that member's plans |

Send the JWT in the `Authorization: Bearer <token>` header for protected API requests. There is no admin self-registration endpoint.

Admin users authenticate through `/api/auth/login` after environment-based bootstrap.

## Phase 1 implementation report

### Behavior delivered

- Registration validates input, rejects duplicate emails, creates a MEMBER account, hashes the password with BCrypt, assigns a unique `UF-########` member code, and returns a JWT.
- Login checks the submitted password against the stored BCrypt hash and returns a JWT and account/member details.
- `GET /api/members/me` returns the authenticated member's profile. Member listing and membership-plan creation require ADMIN; membership-plan listing remains public.
- AI workout generation and history require MEMBER. New plans are saved against the signed-in member, and history is queried by that member's ID.
- The frontend supports registration, sign-in, profile/dashboard display, and sign-out. It stores the JWT in `sessionStorage` and attaches it to API requests. Sign-out clears the browser token; it is not server-side JWT revocation.

### Phase 1 files added or updated

The project was initialized as a new, isolated Git repository and has no baseline commit yet. Therefore, its files appear as untracked in Git and Git alone cannot distinguish newly created files from edited starter files. The following is the complete Phase 1 implementation/documentation/test file inventory:

- Repository/docs: `.gitignore`, `PROJECT_CONTEXT.md`, `gym/gym/HELP.md`, `gym-frontend/README.md`.
- Backend configuration/schema: `gym/gym/pom.xml`, `gym/gym/src/main/resources/application.properties`, `gym/gym/src/main/resources/db/migration/V1__baseline_existing_schema.sql`, `gym/gym/src/main/resources/db/migration/V2__member_accounts_and_workout_ownership.sql`.
- Backend controllers: `gym/gym/src/main/java/com/portfolio/gym/controller/AuthController.java`, `AiCoachController.java`, `MemberController.java`, `MembershipPlanController.java`.
- Backend DTOs: `gym/gym/src/main/java/com/portfolio/gym/dto/ApiErrorResponse.java`, `AuthResponse.java`, `LoginRequest.java`, `MemberRegistrationRequest.java`, `MemberResponse.java`, `MembershipPlanRequest.java`, `MembershipPlanResponse.java`, `WorkoutPlanRequest.java`, `WorkoutPlanResponse.java`.
- Backend entities: `gym/gym/src/main/java/com/portfolio/gym/entity/AccountRole.java`, `AiWorkoutPlan.java`, `Member.java`, `MembershipPlan.java`, `UserAccount.java`.
- Backend exceptions: `gym/gym/src/main/java/com/portfolio/gym/exception/ApiExceptionHandler.java`, `EmailAlreadyRegisteredException.java`, `InvalidRequestException.java`.
- Backend repositories: `gym/gym/src/main/java/com/portfolio/gym/repository/AiWorkoutPlanRepository.java`, `MemberRepository.java`, `MembershipPlanRepository.java`, `UserAccountRepository.java`.
- Backend security: `gym/gym/src/main/java/com/portfolio/gym/security/GymUserDetailsService.java`, `GymUserPrincipal.java`, `JwtAuthenticationFilter.java`, `JwtService.java`, `SecurityConfig.java`.
- Backend services: `gym/gym/src/main/java/com/portfolio/gym/service/AdminAccountBootstrap.java`, `AiCoachService.java`, `AuthenticationService.java`, `MembershipPlanService.java`.
- Backend tests: `gym/gym/src/test/java/com/portfolio/gym/AdminAccountBootstrapTests.java`, `FlywayMigrationTests.java`, `GymApplicationTests.java`.
- Frontend: `gym-frontend/src/api.js`, `App.js`, `App.css`, `App.test.js`, `index.css`, `styles/AICoach.css`.

### Verification performed (2026-11-09)

- From `gym/gym` on Temurin Java 21.0.13: `.\mvnw.cmd clean test` — passed; 11 backend tests: 5 admin-bootstrap tests, 5 authentication/authorization/workout-ownership tests, and 1 Flyway legacy-data migration test. Main and test sources compiled with Java 21 `--release 21`.
- From `gym-frontend`: `npm test -- --watchAll=false --runInBand` — passed; 3 frontend tests covering existing plan display, registration/session/logout, and login.
- From `gym-frontend`: `npm run build` — passed; optimized production bundle compiled.
- The Flyway integration test modeled the original database schema and confirmed baseline plus version 2 migration preserves two members, all four plans and their exact prices, and three workouts; adds unique member codes; and leaves legacy workouts unowned.
- Version 2 was also applied to the live MariaDB 10.4.32 database after a pre-migration backup. Startup schema validation and post-migration record/price checks passed. A live read-only API smoke check returned HTTP 200 for public membership plans (all four preserved plans) and HTTP 401 for the protected profile without a token; it created no test data.

Java 21.0.13 is installed. A clean compile and the complete backend test suite passed on Java 21. The live server previously emitted a Hibernate warning because MySQL Connector/J with `jdbc:mysql:` identified MariaDB through its legacy-compatible `5.5.5` server-version prefix. The datasource now uses MariaDB Connector/J and `jdbc:mariadb:`; live startup identifies MariaDB 10.4, validates Flyway version 2 as current, validates the Hibernate schema, and starts without the Hibernate dialect compatibility warning. This driver/metadata correction did not change database tables or records. Connector/J emits a separate non-fatal `Unknown system variable 'WSREP_ON'` warning because this server does not expose that optional variable; startup and read-only API requests succeed.

### Known limitations and outstanding setup

- `GYM_JWT_SECRET` is configured persistently as a Windows User environment variable. It is a Base64-encoded random secret containing at least 32 bytes; its value is not recorded here or in project files. The backend started successfully on Java 21 after loading it. Restart terminals, IntelliJ, and Spring Boot after changing environment variables so new processes inherit the current value.
- The secure admin bootstrap reads `GYM_ADMIN_EMAIL` and `GYM_ADMIN_PASSWORD` only from environment configuration. It BCrypt-hashes the password, creates an ADMIN only when that email is unused, leaves an existing ADMIN's credentials unchanged, and rejects a collision with a member or legacy member. Both variables were configured as Windows User variables and an ADMIN account was provisioned and verified on 2026-11-10. Credential values are not recorded here.
- Existing member rows have no password hashes/account records and cannot sign in until a separately designed account-claim/password-reset flow is implemented. Duplicate-email protection prevents silently linking a new account to such a row.
- Existing AI workout plans have no trustworthy owner and are preserved but excluded from member-specific history.
- Browser logout removes the local JWT but does not revoke a copied token; the token expires after one hour by default.
- CORS currently allows the local React development origin (`http://localhost:3000`); update the backend allowlist before hosting the frontend elsewhere.
- The live smoke check intentionally made no account or AI-generation requests to avoid adding test data to MariaDB. Registration/login, password hashing, role checks, and per-member workout isolation are covered by backend MockMvc tests against H2.
- Admin bootstrap tests verify BCrypt provisioning through the configured password encoder, email normalization, refusal to overwrite an existing admin, rejection of incomplete settings and legacy-member collisions, and no-op behavior when bootstrap is unset. Live admin account provisioning is recorded under Phase 2, Stage 2.6 verification below.
- Membership purchase/renewal/expiry, attendance, payment processing, trainer/tour/gallery/contact modules, FAQ/BMI, and reports are outside Phase 1.

## Database and migration behavior

Flyway version 1 describes the original JPA-created tables. When Flyway first runs against a non-empty existing database with no migration history, `baseline-on-migrate` marks version 1 as already present and applies version 2. A new empty database runs both migrations. Hibernate now validates the schema instead of changing it automatically.

The version 2 migration has been applied successfully to the existing MariaDB 10.4.32 database after the backup above was created. Flyway records versions 1 and 2 as successful, and Hibernate schema validation passed during application startup. The database still contains 2 members, 4 plans, and 3 workouts; prices remain `999.00`, `2499.00`, `4499.00`, and `7999.00`. Both existing members now have unique IDs. All 3 old workouts remain stored with no owner, and no accounts were created automatically.

Version 2 adds:

- A unique `member_code` to existing members. Existing rows get a code based on their existing numeric ID.
- A `user_accounts` table with unique email, BCrypt hash, role, and an optional unique link to a member.
- A nullable member foreign key on AI workout plans, leaving old plans intact and unassigned.
- A `DECIMAL(12,2)` membership-plan price column. The four existing whole-number prices were checked before the migration.

The backup made before any live schema migration is stored outside the repository at:

`C:\Users\sagar\.copilot\session-state\497a6341-362b-4e3f-9513-985637f416e7\files\gym_db_pre_phase1_20261109.sql`

Legacy member records are preserved but do not have login accounts because they have no passwords. The duplicate-email check prevents a new account from silently claiming an old profile. A verified account-claim/password-reset flow remains future work. Existing AI plans are also preserved but stay unassigned because the old data has no reliable member ownership information.

## Environment configuration

Keep the existing `GYM_DB_PASSWORD` and `GROQ_API_KEY` environment variables. Do not put their values in source files or the frontend.

The backend now also requires `GYM_JWT_SECRET`: a Base64-encoded random key containing at least 32 bytes. This PowerShell snippet generates and stores one in the current Windows user's environment without displaying it:

```powershell
$rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
$bytes = New-Object byte[] 32
$rng.GetBytes($bytes)
[Environment]::SetEnvironmentVariable('GYM_JWT_SECRET', [Convert]::ToBase64String($bytes), 'User')
$rng.Dispose()
Remove-Variable bytes, rng
```

`'User'` makes the setting persistent for this Windows account. Open a new PowerShell window or restart the IDE/backend after setting it; already running processes do not see changed environment values. Confirm it is present without displaying it with:

```powershell
[bool][Environment]::GetEnvironmentVariable('GYM_JWT_SECRET', 'User')
```

If the JWT key is lost or changed, existing tokens stop working and members must sign in again. Do not copy the generated value into chat, source control, or project files.

Admin bootstrap is optional. To create the first administrator, set both `GYM_ADMIN_EMAIL` and `GYM_ADMIN_PASSWORD` in your Windows user environment, then start the backend. `AdminAccountBootstrap` hashes the password with BCrypt and saves a new ADMIN account only if the email is unused. It refuses to attach an admin to a member/legacy-member email, fails if only one setting is present, and does not replace an existing admin password. Remove the bootstrap variables from the Windows environment after the account is created if you do not want them retained; the account and its password hash remain in the database. Environment-variable values are available to processes running as your Windows account, so use a secret manager for deployed systems and never place credentials in source code.

The backend is built for Java 21. Set `JAVA_HOME` to an installed JDK 21 before running Maven. The datasource uses the MariaDB JDBC URL/driver so Hibernate detects the actual MariaDB server rather than MySQL's compatibility version string.

`GYM_JWT_EXPIRATION_MS` optionally changes token lifetime; the default is one hour. The frontend API base URL can be set with `REACT_APP_API_URL`; it defaults to `http://localhost:8080`.

## Run and test

Run the backend from `gym/gym`:

```powershell
.\mvnw.cmd spring-boot:run
.\mvnw.cmd test
```

Run the frontend from `gym-frontend`:

```powershell
npm start
npm test -- --watchAll=false --runInBand
npm run build
```

## Phase 2, Stage 2.1: database foundation

Stage 2.1 adds the schema foundation for memberships and simulated payments. It does not implement purchase, payment processing, dashboard APIs, frontend pages, or admin workflows.

### Data model

- `MemberMembership` records a member's individual purchase/renewal term. Many terms may belong to one member; each term references one existing `MembershipPlan`. It stores the plan name, price (`BigDecimal`/`DECIMAL(12,2)`), and duration snapshots so later plan edits do not rewrite history. Start/expiry are nullable while pending and use `LocalDate`; expiry-date inclusion and business timezone calculations are deferred to Stage 2.2.
- `Payment` represents one payment attempt for a membership. A membership can have multiple attempts. Amount uses `BigDecimal`; status supports `PENDING`, `SUCCEEDED`, and `FAILED`; the provider is currently `SIMULATED`. Unique transaction references and idempotency keys protect attempts from duplicate recording. No card or banking details are stored.
- Foreign keys retain member, plan, renewal, and payment relationships. Renewal's composite foreign key ensures the previous term belongs to the same member. No delete cascades are configured.
- `PENDING`, `ACTIVE`, and `EXPIRED` are stored membership statuses. `Not Purchased` is a dashboard-derived state, not a row in the database.

### Flyway V3 and migration safety

`V3__membership_and_payment_records.sql` creates only two new tables, `member_memberships` and `payments`, plus their indexes, unique constraints, foreign keys, and checks for valid statuses, positive prices/durations/payment amounts, valid membership date pairs, and payment timestamps. It does not alter or delete V1/V2 tables or rows.

V3 schema inventory:

- `member_memberships`: `id BIGINT` auto-increment primary key; required `member_id BIGINT` and `membership_plan_id BIGINT`; nullable `renewed_from_membership_id BIGINT`; required `plan_name_snapshot VARCHAR(100)`, `plan_price_snapshot DECIMAL(12,2)`, `plan_duration_months_snapshot INT`, `status VARCHAR(16)`, `purchase_request_key VARCHAR(64)`, and `created_at DATETIME(6)`; nullable `start_date DATE` and `expiry_date DATE`.
- `payments`: `id BIGINT` auto-increment primary key; required `member_membership_id BIGINT`, `amount DECIMAL(12,2)`, `status VARCHAR(16)`, `transaction_reference VARCHAR(64)`, `idempotency_key VARCHAR(64)`, `provider VARCHAR(24)`, and `created_at DATETIME(6)`; nullable `paid_at DATETIME(6)`.
- Foreign keys: membership member → `member(id)`; membership plan → `membership_plans(id)`; renewal → the prior `member_memberships(id, member_id)` pair (so a renewal cannot point to another member's term); payment → `member_memberships(id)`. No delete/update cascades are declared, so database defaults restrict deletion of referenced history.
- Indexes/uniqueness: memberships have a primary key; a unique `(id, member_id)` key required as the target of the composite renewal foreign key; unique `(member_id, purchase_request_key)`; indexes `(member_id, status, start_date, expiry_date)` and `membership_plan_id`. Payments have a primary key; unique transaction reference and idempotency key; indexes `(member_membership_id, created_at)` and `(status, created_at)`.
- Checks: membership snapshot price > 0; duration 1–120 months; status is `PENDING`, `ACTIVE`, or `EXPIRED`; dates are either both null or both present with expiry ≥ start; non-pending terms have both dates. Payment amount > 0; status is `PENDING`, `SUCCEEDED`, or `FAILED`; provider is `SIMULATED`; `paid_at` is set exactly for successful payments and null for pending/failed payments.

V1 creates the existing member, plan, and AI workout tables. V2 adds member codes/accounts/workout ownership and converts plan prices to `DECIMAL(12,2)`. V3 contains only `CREATE TABLE` statements for its two new tables: there are no `DROP`, `TRUNCATE`, `DELETE`, `UPDATE`, or `ALTER` statements. Thus a successful V3 execution has no SQL operation that changes the existing V1/V2 rows. Both isolated H2 migration tests and the approved MariaDB 10.4.32 migration verified the schema transition; a pre-migration backup was separately restored and verified.

Risks reviewed: the SQL is additive and has no intentional existing-data deletion or rewrite. It can fail if a referenced existing table/column differs from V1/V2, a name already exists, or a database rejects a constraint; MariaDB DDL may commit table-by-table, so an unsuccessful multi-table migration can leave partial schema objects. V3 has now completed successfully on MariaDB 10.4.32 with all expected keys/checks verified. New foreign keys intentionally prevent deleting a member, plan, or membership while retained history refers to it. Do not manually mark Flyway V3 successful or retry after a partial failure without inspecting database state and planning a safe repair.

The H2 migration integration test upgraded a legacy database through V3 and verified that two original members, their assigned member IDs, all four active plans (names, durations, and prices), three original AI workout plans, and a Phase 1 account remained intact. The new membership/payment tables start empty. The test also verified the in-test Flyway current version is 3.

The user exported `gym_db` through phpMyAdmin to `C:\Users\sagar\OneDrive\Desktop\gym_db.sql` (22,801 bytes). The export was restored into the separate local `gym_db_backup_test` schema and verified against the original before migration approval. **On 2026-11-09, after explicit approval, V3 was applied to `gym_db` only.** It was run directly through Flyway's Java API on Java 21, using the configured JDBC URL/user and environment-sourced password, migration location `classpath:db/migration`, and target version 3. Spring Boot was not started. No other application or manually authored SQL was run; Flyway performed its normal schema/history validation and applied V3. A guard confirmed the connection catalog was `gym_db` and Flyway was successfully at V2 before migration. The `gym_db_backup_test` schema was absent during this final preflight; Flyway was not configured or invoked against it. For future XAMPP backups, either use phpMyAdmin's **Export** for the selected gym database (choose SQL and include both structure and data), or use the bundled `mysqldump.exe` from `C:\xampp\mysql\bin` (adjust if XAMPP is installed elsewhere). Example below; replace the two quoted placeholders, save outside the repository, and let the client prompt for the password rather than putting it in the command:

```powershell
& "C:\xampp\mysql\bin\mysqldump.exe" --user="YOUR_DATABASE_USER" --password --single-transaction --routines --triggers --databases "YOUR_DATABASE_NAME" --result-file="C:\Users\sagar\Documents\urban-fitness-pre-v3.sql"
```

Before migration, the restored backup had the same five tables, column layouts, row counts (3 AI workout plans, 2 Flyway history rows, 2 members, 4 membership plans, 0 user accounts), and row data as the original; all four plan names/durations/prices matched. At the final migration preflight, `gym_db_backup_test` was not present on the local server, and no operation in this migration targeted or changed it. Keep the SQL export outside the repository and do not upload or share it. `--single-transaction` gives a consistent snapshot for InnoDB tables; if any tables use a non-transactional engine, stop writes during export or use an appropriate server backup method.

Migration outcome: Flyway successfully validated the migration set and applied exactly one migration, `3 - membership and payment records`, to MariaDB 10.4.32; `flyway_schema_history` records V3 as successful and has no failed rows. Both new tables exist. Four foreign keys, nine check constraints, and four unique constraints were confirmed in MariaDB metadata. Existing table row hashes (excluding the intentionally changed Flyway history table) were identical before and after: 2 members, 4 membership plans, 0 user accounts, and 3 AI workout plans. The four plans remain Basic (1 month, 999.00), Standard (3 months, 2499.00), Premium (6 months, 4499.00), and Elite (12 months, 7999.00), all active. Both new tables are empty. No V3 migration error occurred.

The direct Flyway run emitted the known non-fatal MariaDB Connector/J warning `Unknown system variable 'WSREP_ON'`; migration completed successfully. An initial JShell runner compilation error happened before execution; the live database was rechecked as successful V2 with no V3 tables before the corrected runner was executed. Do not rerun or edit V3 after success. Future automated migration tests must continue to use isolated H2, not MariaDB.

### Stage 2.1 files

Added:

- `gym/gym/src/main/java/com/portfolio/gym/entity/MembershipStatus.java`
- `gym/gym/src/main/java/com/portfolio/gym/entity/PaymentStatus.java`
- `gym/gym/src/main/java/com/portfolio/gym/entity/PaymentProvider.java`
- `gym/gym/src/main/java/com/portfolio/gym/entity/MemberMembership.java`
- `gym/gym/src/main/java/com/portfolio/gym/entity/Payment.java`
- `gym/gym/src/main/java/com/portfolio/gym/repository/MemberMembershipRepository.java`
- `gym/gym/src/main/java/com/portfolio/gym/repository/PaymentRepository.java`
- `gym/gym/src/main/resources/db/migration/V3__membership_and_payment_records.sql`

Modified:

- `gym/gym/src/test/java/com/portfolio/gym/FlywayMigrationTests.java` — covers V1-to-V3 legacy-data preservation.
- `gym/gym/src/test/java/com/portfolio/gym/GymApplicationTests.java` — covers JPA relationships and database constraints using H2.
- `PROJECT_CONTEXT.md` — this Stage 2.1 status and handoff update.

No frontend files, application properties, or secrets were changed. V3's SQL and V1/V2 migrations were not modified. The live MariaDB change was limited to the approved Flyway V3 schema migration; the prior records were preserved. `PROJECT_CONTEXT.md` was updated. No files were staged or committed; no remote is configured.

### Stage 2.1 verification and known issues

- Ran `.\mvnw.cmd clean test` from `gym/gym` with Temurin Java 21.0.13: **13 tests passed, 0 failures, 0 errors, 0 skipped**. This includes the existing Phase 1 authentication, authorization, AI ownership, and admin-bootstrap tests.
- Flyway integration test successfully migrated an isolated H2 database through versions 1, 2, and 3 and verified prior data preservation.
- The Spring Boot/Hibernate integration tests successfully validated the complete V3 schema and exercised membership-to-member/plan and payment-to-membership persistence, duplicate purchase requests, foreign keys, cross-member renewal rejection, positive payment amount, unique transaction reference, and payment idempotency key constraints.
- No frontend test was needed because no frontend code changed.
- The test run reports an informational Flyway warning that H2 2.2.224 is newer than its tested version 2.2.220. It did not prevent successful migration/tests. Maven also logged unavailable/unauthorized repository metadata warnings; all dependencies were present and the build succeeded.
- A first test compile found test-only constructor visibility/import issues; those were corrected before the final clean Java 21 run.
- After the live migration, reran `.\mvnw.cmd clean test` from `gym/gym` with Temurin Java 21.0.13: **13 tests passed, 0 failures, 0 errors, 0 skipped**. Integration tests and migration-preservation tests used their configured isolated H2 databases; the live MariaDB was not used by Maven tests.
- MariaDB 10.4 compatibility is now verified for V3 on `gym_db`. The test run still emits the non-fatal H2 2.2.224/Flyway support warning, repository metadata warnings, and existing duplicate-JSON/Java-agent runtime warnings; none failed the build.

### Remaining work

Stage 2.1 provides the membership and payment tables. Stage 2.2 implements purchase and payment attempts, and Stage 2.3 provides the member profile/membership dashboard and membership history. Renewal/expiry management, payment history UI, admin membership/payment views, attendance, trainer profiles, gym tours, gallery management, contact enquiries, FAQs, BMI, and reporting/analytics remain for later separately tested stages.

## Phase 2, Stage 2.2: membership purchase and simulated payment

Stage 2.2 implements member-initiated membership purchase and a backend-controlled simulated payment attempt. It preserves the Stage 2.1 schema and Phase 1 authentication, membership-plan display, AI workout generation, and workout history. No Flyway migration was added or changed, and no live MariaDB operation was performed for this stage.

### Behavior and APIs

All three endpoints are under `/api/member-memberships/**` and require a valid JWT with `ROLE_MEMBER`. The authenticated principal supplies the member identity; request bodies do not accept a member ID, price, payment status, or success result.

| Method | Endpoint | Access | Behavior |
|---|---|---|---|
| `POST` | `/api/member-memberships` | MEMBER | Accepts `{ "planId": <id> }` and an `Idempotency-Key` header. The server verifies that the plan exists and is active, uses the authenticated member, snapshots plan name/price/duration, and creates a pending membership. Replaying a key for the same plan returns the existing membership; reuse for a different plan conflicts. |
| `GET` | `/api/member-memberships/{membershipId}` | MEMBER; owner only | Returns that member's membership/payment details. A different member cannot read the record and receives not found. |
| `POST` | `/api/member-memberships/{membershipId}/payments` | MEMBER; owner only | Accepts an `Idempotency-Key` header with no success/status body. The backend creates a simulated attempt and transaction reference. A successful outcome activates the membership and sets dates; a failed outcome remains pending. Replaying the same key returns the existing attempt; a new key makes a retry attempt. |

Payment outcomes are generated server-side (`SecureRandom` simulator), not accepted from the browser. Each attempt is persisted with amount, status, simulated provider, transaction reference, timestamps, and idempotency key. A database transaction and membership row lock protect payment/membership updates. Failed attempts are retained, and retry attempts have distinct keys. No card, CVV, or bank information is requested or stored. The UI explicitly labels this as a simulation.

Membership start date is taken from the configured gym business timezone (`app.gym.time-zone`, default `Asia/Kolkata`, optionally set with `GYM_BUSINESS_TIME_ZONE`). Expiry is inclusive: duration-months are added to the start date and one day is subtracted (a one-month term beginning January 1 expires January 31). Existing memberships/plans and prior payment attempts are not deleted or rewritten.

### Stage 2.2 files

Added backend files:

- `gym/gym/src/main/java/com/portfolio/gym/controller/MemberMembershipController.java`
- `gym/gym/src/main/java/com/portfolio/gym/dto/MembershipPurchaseRequest.java`
- `gym/gym/src/main/java/com/portfolio/gym/dto/MemberMembershipResponse.java`
- `gym/gym/src/main/java/com/portfolio/gym/dto/PaymentResultResponse.java`
- `gym/gym/src/main/java/com/portfolio/gym/exception/ConflictException.java`
- `gym/gym/src/main/java/com/portfolio/gym/exception/ResourceNotFoundException.java`
- `gym/gym/src/main/java/com/portfolio/gym/service/GymBusinessClock.java`
- `gym/gym/src/main/java/com/portfolio/gym/service/MembershipDateCalculator.java`
- `gym/gym/src/main/java/com/portfolio/gym/service/PaymentOutcomeSimulator.java`
- `gym/gym/src/main/java/com/portfolio/gym/service/RandomPaymentOutcomeSimulator.java`
- `gym/gym/src/main/java/com/portfolio/gym/service/MembershipPurchaseService.java`

Modified backend files:

- `gym/gym/src/main/java/com/portfolio/gym/repository/MemberMembershipRepository.java`
- `gym/gym/src/main/java/com/portfolio/gym/repository/PaymentRepository.java`
- `gym/gym/src/main/java/com/portfolio/gym/security/SecurityConfig.java` — protects the new endpoints with MEMBER role.
- `gym/gym/src/main/java/com/portfolio/gym/exception/ApiExceptionHandler.java`
- `gym/gym/src/main/resources/application.properties` — adds the non-secret gym timezone setting; existing secrets were not changed.
- `gym/gym/src/test/java/com/portfolio/gym/GymApplicationTests.java`
- `gym-frontend/src/App.js`
- `gym-frontend/src/App.css`
- `gym-frontend/src/App.test.js`
- `PROJECT_CONTEXT.md`

No files were deleted. No V1, V2, or V3 migration was changed or executed. No database record was modified for Stage 2.2.

### Frontend and verification

The existing React membership-plan cards now permit a signed-in member to choose an active plan, review a confirmation with its name, price, duration and description, and confirm the simulated purchase. The client sends only the plan ID and generated idempotency keys. It then displays the backend's success/failure response; failed attempts can be retried with a new key. Existing plan display, login/registration, member profile, and AI workout/history views remain integrated.

- From `gym/gym`, `.\mvnw.cmd clean test` on Temurin Java 21.0.13: **18 tests passed, 0 failures, 0 errors**. The Spring tests use isolated H2, not MariaDB. Coverage includes successful and failed payment, retry, purchase/payment idempotency, invalid/inactive plan, unauthenticated access, cross-member access, and inclusive date calculation, alongside Phase 1 tests.
- From `gym-frontend`, `npm test -- --watchAll=false --runInBand`: **5 tests passed, 0 failures** (existing login/registration/plan tests plus purchase success and failed-payment retry).
- From `gym-frontend`, `npm run build`: **passed**, optimized production build compiled.
- The first frontend test/build pass exposed test fixture and test query issues plus an ESLint `globalThis` warning. The fixture was corrected to mark the mocked plan active, the assertion now scopes to the confirmation region, and UUID generation uses the browser `window.crypto` API. Final frontend tests and build passed.
- Non-fatal environment/build warnings seen earlier include Maven repository metadata availability, the existing Flyway/H2 tested-version notice, duplicate `org.json.JSONObject` and ByteBuddy dynamic-agent warnings, and Node's `fs.F_OK` deprecation. These did not fail the final tests/build.

### Remaining work and handoff

At the end of Stage 2.2, renewal/expiry management, payment history UI, and admin membership/payment views were outstanding. Renewal was implemented in Stage 2.4; payment history and admin views/statistics remain later work. No admin endpoints or plan activation/deactivation features were introduced in Stage 2.2.

## Phase 2, Stage 2.3: member dashboard

Stage 2.3 adds a member-only dashboard that combines the signed-in member's profile with their memberships. It reuses the existing membership/payment data and purchase flow. The UI displays no payment history. No schema migration was needed, and no live MariaDB changes were made.

### API and behavior

| Method | Endpoint | Access | Behavior |
|---|---|---|---|
| `GET` | `/api/members/me/dashboard` | MEMBER only | Uses the authenticated JWT principal to return the member profile, current membership summary (or `null`), and that member's membership history. It accepts no member ID. A supplied `memberId` query parameter is ignored and cannot select another member. |

The backend returns membership history newest-first and derives display status using the configured gym business timezone (`app.gym.time-zone`, default `Asia/Kolkata`): pending records are `PENDING`; already expired records or records whose inclusive expiry date is before today are `EXPIRED`; records starting after today are `UPCOMING`; otherwise they are `ACTIVE`. Remaining days are returned for active records and include the expiry date (expiry today means one day remains). The current summary selects the best available status in this order: ACTIVE, UPCOMING, PENDING, then the newest EXPIRED record. If there is no history, current membership is `null` and history is an empty list.

Profile and membership queries are scoped to the member ID extracted from `GymUserPrincipal`. The member dashboard request matcher is protected by `ROLE_MEMBER`. Existing membership-detail ownership checks and the separate Phase 1 profile route remain unchanged.

### Frontend

The React member dashboard now shows profile details, current plan, status badge, start/expiry dates, active remaining days, and membership history. An empty history offers a clear no-membership message and a button to browse the existing plan selection/purchase flow. Loading, retryable error, and empty states are included. A successful or failed payment attempt refreshes dashboard data so membership information stays current. Desktop cards adapt to mobile widths. Existing login/registration, JWT handling, AI workout generation/history, membership plan display, and purchase/payment screens remain in place.

### Stage 2.3 files

Added:

- `gym/gym/src/main/java/com/portfolio/gym/dto/MemberDashboardResponse.java`
- `gym/gym/src/main/java/com/portfolio/gym/dto/MemberMembershipSummaryResponse.java`
- `gym/gym/src/main/java/com/portfolio/gym/service/MemberDashboardService.java`

Modified:

- `gym/gym/src/main/java/com/portfolio/gym/controller/MemberController.java`
- `gym/gym/src/main/java/com/portfolio/gym/security/SecurityConfig.java`
- `gym/gym/src/test/java/com/portfolio/gym/GymApplicationTests.java`
- `gym-frontend/src/App.js`
- `gym-frontend/src/App.css`
- `gym-frontend/src/App.test.js`
- `PROJECT_CONTEXT.md`

No files were deleted. No V1, V2, or V3 migration, credential, or secret configuration was changed. No live database records were read or modified for the implementation.

### Stage 2.3 verification and known issues

- From `gym/gym`, `.\mvnw.cmd clean test` using Temurin Java 21.0.13: **22 tests passed, 0 failures, 0 errors, 0 skipped**. Maven integration and migration tests remained isolated on H2. New coverage checks unauthenticated access, per-member dashboard isolation (including ignoring a supplied member ID), empty membership history, effective ACTIVE/UPCOMING/EXPIRED/PENDING statuses, and inclusive remaining-day calculation; existing purchase, payment, authentication, and AI tests also passed.
- From `gym-frontend`, `npm test -- --watchAll=false --runInBand`: **7 tests passed, 0 failures**. Tests cover dashboard loading/profile/membership history, browse-plans navigation, empty state/retry after dashboard failure, and the existing authentication and purchase/payment flows.
- From `gym-frontend`, `npm run build`: **passed**, optimized production bundle compiled.
- Existing non-fatal warnings remain: Maven repository metadata/network authorization warnings, Flyway's H2 2.2.224 support notice (latest tested 2.2.220), duplicate `org.json.JSONObject` and ByteBuddy dynamic-agent warnings, and Node's `fs.F_OK` deprecation. None prevented tests or build completion.

### Remaining work and handoff

At the end of Stage 2.3, renewal/expiry management was deferred to Stage 2.4. Payment history UI and admin membership/payment views and analytics remain later work; no payment history is displayed in the member dashboard.

Stage 2.4 completed the deferred membership renewal and expiry management; see its implementation and test report below.

## Phase 2, Stage 2.4: membership renewal and expiry

Stage 2.4 adds renewals linked to a member's prior membership. Renewals create a separate pending membership record and reuse the existing simulated payment endpoint. The original membership and all payment attempts remain unchanged. No migration was needed, no live database was used, and no secret/configuration credentials were changed.

### API and rules

| Method | Endpoint | Access | Behavior |
|---|---|---|---|
| `POST` | `/api/member-memberships/{membershipId}/renewals` | MEMBER; owner only | Requires an `Idempotency-Key` header and no body. It locks and verifies the prior membership belongs to the authenticated member, checks that it has started and its plan remains active, then creates a pending renewal using the plan's current name, price, and duration snapshots. Repeating the same key for the same source membership returns the same renewal. A different key cannot create a second renewal from that membership. |
| `POST` | `/api/member-memberships/{membershipId}/payments` | MEMBER; owner only | Existing Stage 2.2 endpoint; payment outcome remains backend-controlled. For renewals, a successful attempt chooses the start date based on the source membership; failed attempts leave the renewal pending so it can be retried with a new payment key. |
| `GET` | `/api/members/me/dashboard` | MEMBER only | Existing Stage 2.3 endpoint now includes the plan ID, source renewal ID, and whether a further renewal is available for each membership. |

If payment succeeds while the previous membership's inclusive expiry is today or later, the renewal starts the following day. If that expiry is before the successful payment date, the renewal starts on the payment date in the configured gym timezone. The standard inclusive expiry calculator is applied to the new start date. Payment retries reevaluate the source expiry on the actual successful attempt date. A renewal whose start date is in the future is returned/displayed as `UPCOMING`; the database status remains the supported `ACTIVE` value once paid. Pending/failed payments do not set membership dates. Attempt amounts come from the server-created membership's saved plan price; the browser cannot submit amount, dates, status, or success.

The endpoint extracts the member ID from the authenticated JWT principal; another member receives not found. The source membership is pessimistically locked so duplicate requests serialize. The existing per-member purchase idempotency constraint and unique request key are reused, with a check that a prior membership cannot acquire multiple child renewals. Existing and renewal payment requests continue to use separate idempotency keys and retain each simulated attempt.

### Frontend

The member history displays a **Renew this plan** action only for eligible active/expired memberships whose plan is still active and which have no renewal already. The confirmation shows the current active plan price and duration returned by the existing plans API. It then creates the renewal through the backend, submits a separate simulated payment request, and refreshes the dashboard. Successful early renewals are labeled as scheduled with their start date; expired renewals are labeled active. Upcoming memberships show a **Renewal scheduled** label. If a member returns to the dashboard with a pending membership after leaving/reloading, they can resume or retry simulated payment from its history card. Membership history still does not display payment history.

The existing CORS allowlist now includes the `Idempotency-Key` request header, which browsers need for the cross-origin frontend-to-backend request. A MockMvc preflight test covers it.

### Stage 2.4 files

Modified:

- `gym/gym/src/main/java/com/portfolio/gym/controller/MemberMembershipController.java`
- `gym/gym/src/main/java/com/portfolio/gym/dto/MemberMembershipResponse.java`
- `gym/gym/src/main/java/com/portfolio/gym/dto/MemberMembershipSummaryResponse.java`
- `gym/gym/src/main/java/com/portfolio/gym/dto/PaymentResultResponse.java`
- `gym/gym/src/main/java/com/portfolio/gym/repository/MemberMembershipRepository.java`
- `gym/gym/src/main/java/com/portfolio/gym/security/SecurityConfig.java`
- `gym/gym/src/main/java/com/portfolio/gym/service/MemberDashboardService.java`
- `gym/gym/src/main/java/com/portfolio/gym/service/MembershipDateCalculator.java`
- `gym/gym/src/main/java/com/portfolio/gym/service/MembershipPurchaseService.java`
- `gym/gym/src/test/java/com/portfolio/gym/GymApplicationTests.java`
- `gym-frontend/src/App.js`
- `gym-frontend/src/App.css`
- `gym-frontend/src/App.test.js`
- `PROJECT_CONTEXT.md`

No files were added or deleted in Stage 2.4. V1, V2, V3, and all application secrets remain unchanged. There are no Stage 2.4 database schema or data changes.

### Stage 2.4 verification and known issues

- From `gym/gym`, `.\mvnw.cmd clean test` on Temurin Java 21.0.13: **28 tests passed, 0 failures, 0 errors, 0 skipped**. Spring/Flyway integration tests used isolated H2. New tests cover early renewal and day-after-inclusive-expiry scheduling, renewal after expiration, failed payment and retry, idempotent duplicate requests, prevention of a second renewal, unauthenticated/cross-member rejection, renewal date boundaries, dashboard renewal availability/status, and CORS preflight. Existing purchase, payment, authentication, dashboard, and AI tests also pass.
- From `gym-frontend`, `npm test -- --watchAll=false --runInBand`: **9 tests passed, 0 failures**. This includes renewal confirmation/scheduled status and resuming a pending renewal payment from the dashboard, along with previous dashboard, purchase, payment retry, registration, and login coverage.
- From `gym-frontend`, `npm run build`: **passed**, optimized production bundle compiled.
- `git diff --check` passed. No files are staged, committed, or pushed; no Git remote is configured.
- Non-fatal warnings remain: Maven repository metadata/network authorization warnings, Flyway's H2 2.2.224 support notice (latest tested 2.2.220), duplicate `org.json.JSONObject` and ByteBuddy dynamic-agent warnings, and Node's `fs.F_OK` deprecation. These did not fail the final tests/build.

### Remaining work and handoff

Stage 2.4 does not provide the member payment history UI or admin membership/payment records, revenue, and statistics. These remain for their later approved stages.

**Exact next task: Stage 2.5 — Simulated Payments and Payment History.** Wait for the user's approval before starting; do not begin Stage 2.5 automatically.

## Progress tracking and agent handoff

- Keep this file as the sole permanent project progress/context document. Read it before beginning each new phase and update it after each completed implementation stage.
- Preserve prior phase notes. For each stage, record its status, decisions, entities/relationships, Flyway version, API endpoints/access, frontend completion, and backend/frontend tests with results and outstanding errors.
- List all added, modified, and deleted files for each stage. Do not record actual passwords, API keys, JWT signing keys, or other credential values.
- Before any coding, the next coding agent must read this document, inspect the actual source and current Git status, and confirm the requested scope before continuing.
- If estimated context usage reaches about 70–75%, stop starting implementation work, update this document with a complete checkpoint, and hand off the exact stopping point and next action rather than rushing.
- Do not configure a GitHub remote, commit, or push. The gym project is an independent local repository; all current project files are untracked because no initial commit exists.

## Phase 2, Stage 2.5: payment history and result UI

Stage 2.5 adds an authenticated, paginated payment-history endpoint and a responsive payment-history section in the member dashboard. It reuses the existing backend-controlled simulated payment and retry endpoints; no payment amount, success result, or transaction reference is accepted from the browser as trusted input. Every payment attempt remains stored, including successful, failed, and pending attempts. No database migration or live database operation was needed.

### API and access

| Method | Endpoint | Access | Behavior |
|---|---|---|---|
| `GET` | `/api/members/me/payments?page=0&size=10` | MEMBER only | Returns the authenticated member's own payment attempts, newest first. The member ID comes only from the JWT principal; no member ID can be supplied. Responses include payment ID, membership ID, plan-name snapshot, amount, payment status, current effective membership status, transaction reference, payment date, and whether retry is currently permitted. |
| `POST` | `/api/member-memberships/{membershipId}/payments` | MEMBER; membership owner only | Existing Stage 2.2 endpoint reused for payment processing/retry. It still accepts only an idempotency key and determines the amount, transaction reference, and simulated outcome on the backend. |

History uses Spring Data pagination with a default page size of 10 and a maximum of 50. Invalid page/size values return HTTP 400. UI requests five entries at a time and shows previous/next controls only when multiple pages exist. Failed attempts are retryable only while their associated membership remains `PENDING`; retry sends a new idempotency key to the existing payment endpoint. Admins receive HTTP 403 from the member-only `/api/members/me/**` route; admin-wide payment access is deferred to Stage 2.6.

Payment date is the successful payment timestamp when available, otherwise the attempt creation timestamp. Existing timestamps are stored as UTC `LocalDateTime`, matching the preexisting payment model. Membership status is derived using the configured gym business timezone, and the same business date is used for every row on a page. Payment results now also include payment amount and payment date for immediate display after purchase or renewal.

### Frontend

The member dashboard now shows each attempt's plan, amount, payment date, transaction reference, membership association, and clearly styled `SUCCEEDED`, `FAILED`, or `PENDING` status. It includes loading, empty, retryable-error, and pagination states. Eligible failed attempts have a **Retry simulated payment** action. Purchase/renewal result displays include the amount and payment date returned by the backend, and pending results are handled without reporting success. The page labels payments as simulated and makes clear that no card/banking information is collected.

### Stage 2.5 files

Added:

- `gym/gym/src/main/java/com/portfolio/gym/dto/PaymentHistoryItemResponse.java`
- `gym/gym/src/main/java/com/portfolio/gym/dto/PaymentHistoryPageResponse.java`
- `gym/gym/src/main/java/com/portfolio/gym/service/MemberPaymentHistoryService.java`

Modified:

- `gym/gym/src/main/java/com/portfolio/gym/controller/MemberController.java`
- `gym/gym/src/main/java/com/portfolio/gym/dto/PaymentResultResponse.java`
- `gym/gym/src/main/java/com/portfolio/gym/repository/PaymentRepository.java`
- `gym/gym/src/test/java/com/portfolio/gym/GymApplicationTests.java`
- `gym-frontend/src/App.js`
- `gym-frontend/src/App.css`
- `gym-frontend/src/App.test.js`
- `PROJECT_CONTEXT.md`

No files were deleted. No secrets, application properties, Flyway migrations, or database records were changed. V1, V2, and V3 are unchanged; the live MariaDB was not contacted.

### Stage 2.5 verification and known issues

- From `gym/gym`, `.\mvnw.cmd test` with Temurin Java 21.0.13: **29 tests passed, 0 failures, 0 errors, 0 skipped**. Integration tests and migration tests used isolated H2. New coverage checks successful/failed/pending history entries, pagination, amount/reference/date fields, retry eligibility, member data isolation, unauthenticated access, ADMIN denial, and invalid pagination. Existing purchase, renewal, authentication, dashboard, and AI tests passed.
- From `gym-frontend`, `npm test -- --watchAll=false --runInBand`: **11 tests passed, 0 failures**. New tests cover all payment statuses, pagination, failed-payment retry, empty history, and recovery after a history error; existing purchase, renewal, dashboard, registration/login, and AI tests passed.
- From `gym-frontend`, `npm run build`: **passed**, optimized production build compiled.
- An initial frontend assertion failed because transaction-reference and amount labels share a text node; the test was corrected to match the rendered content. The final test run passed.
- `git diff --check` and final Git status should be checked after this documentation update. The repository has no remote; all files remain unstaged/uncommitted, consistent with the local-only project instructions.
- Non-fatal warnings remain: Maven repository metadata/network authorization warnings, Flyway's H2 2.2.224 support notice (latest tested 2.2.220), duplicate `org.json.JSONObject` and ByteBuddy dynamic-agent warnings, and Node's `fs.F_OK` deprecation. These did not fail the final tests/build.

### Remaining work and handoff

At the end of Stage 2.5, the admin-wide payment history and membership dashboard were outstanding for Stage 2.6. Stage 2.6 is now complete and documented below.

## Phase 2, Stage 2.6: admin dashboard

Stage 2.6 completes the Phase 2 admin membership and payment dashboard. Admin APIs are read-only and return only explicit response DTOs; no account password hashes, JWT data, idempotency keys, or payment mutation endpoints are exposed. Spring Security checks `ROLE_ADMIN` on every `/api/admin/**` request. The React admin dashboard is shown only in the ADMIN view; frontend role checks are for display only, and the backend remains the authorization boundary.

### APIs and access

| Method | Endpoint | Access | Behavior |
|---|---|---|---|
| `GET` | `/api/admin/dashboard` | ADMIN | Returns registered member count, effective ACTIVE/UPCOMING/EXPIRED/PENDING membership counts, total revenue from `SUCCEEDED` payments only, and counts of SUCCEEDED/FAILED/PENDING payment attempts. Effective membership statuses use the configured gym business timezone. |
| `GET` | `/api/admin/members?search=&page=0&size=10` | ADMIN | Returns a paginated member list. Search is case-insensitive across name, email, member code, and exact numeric member database ID. |
| `GET` | `/api/admin/members/{memberId}` | ADMIN | Returns safe profile details via `MemberResponse`; does not return account or credential fields. |
| `GET` | `/api/admin/members/{memberId}/memberships?page=0&size=10&status=` | ADMIN | Returns paginated membership history for one member, optionally status-filtered. |
| `GET` | `/api/admin/memberships?page=0&size=10&status=` | ADMIN | Returns paginated membership records with member/plan snapshots and effective ACTIVE/UPCOMING/EXPIRED/PENDING status. |
| `GET` | `/api/admin/payments?page=0&size=10&status=&transactionReference=` | ADMIN | Returns paginated payment attempts filtered by payment status and/or transaction-reference substring, including amount, payment date, reference, member and membership information. |

Admin pagination is bounded to page sizes 1–50. Invalid page/size/status/reference input returns HTTP 400. Membership filters calculate inclusive expiry using the gym business date. Payment management exposes successful, failed, and pending attempts as stored; it has no operation to edit outcomes, amounts, references, or history. Successful-payment revenue is an aggregate of only `SUCCEEDED` rows; failed and pending amounts are excluded.

The existing unpaginated `GET /api/members` endpoint remains ADMIN-only for backward compatibility. The new dashboard uses only the paginated `/api/admin/**` APIs. Member-scoped Stage 2.5 payment-history and Stage 2.2–2.4 purchase/renewal/payment endpoints are unchanged.

### Frontend

`AdminDashboard` provides sidebar navigation for Overview, Members, Memberships, and Payments. Overview displays summary cards and explicitly notes the successful-only revenue calculation. Members support 350 ms debounced live search, pagination, individual profile details, and paginated membership history; changing the search clears selected details, resets pagination, and ignores stale responses. The Search button remains available for immediate submission. Memberships and payments have status filters and pagination; payment records can also be searched by transaction reference. All sections include loading, empty, and retryable error states and use horizontal table scrolling and responsive navigation for smaller screens. Member and Phase 1/2 screens remain available through their existing role-specific views.

### Stage 2.6 files

Added backend files:

- `gym/gym/src/main/java/com/portfolio/gym/controller/AdminDashboardController.java`
- `gym/gym/src/main/java/com/portfolio/gym/dto/AdminDashboardResponse.java`
- `gym/gym/src/main/java/com/portfolio/gym/dto/AdminMembershipResponse.java`
- `gym/gym/src/main/java/com/portfolio/gym/dto/AdminPageResponse.java`
- `gym/gym/src/main/java/com/portfolio/gym/dto/AdminPaymentResponse.java`
- `gym/gym/src/main/java/com/portfolio/gym/service/AdminDashboardService.java`

Added frontend file:

- `gym-frontend/src/AdminDashboard.js`

Modified:

- `gym/gym/src/main/java/com/portfolio/gym/repository/MemberRepository.java`
- `gym/gym/src/main/java/com/portfolio/gym/repository/MemberMembershipRepository.java`
- `gym/gym/src/main/java/com/portfolio/gym/repository/PaymentRepository.java`
- `gym/gym/src/main/java/com/portfolio/gym/security/SecurityConfig.java`
- `gym/gym/src/test/java/com/portfolio/gym/GymApplicationTests.java`
- `gym-frontend/src/App.js`
- `gym-frontend/src/App.css`
- `gym-frontend/src/App.test.js`
- `PROJECT_CONTEXT.md`

No files were deleted. No entity/schema changes, Flyway migrations, application properties, secrets, or live database records were changed. V1, V2, and V3 are unchanged; no live MariaDB connection was used for this stage.

### Stage 2.6 verification and known issues

- From `gym/gym`, `.\mvnw.cmd test` using Temurin Java 21.0.13: **31 tests passed, 0 failures, 0 errors, 0 skipped**. Integration tests use isolated H2. New tests verify dashboard totals and successful-only revenue; member name/email/member-code/numeric-ID search and pagination; individual profile privacy; member membership-history retrieval; effective membership status filters; transaction-reference/status payment filters; and unauthenticated/member denial for admin APIs. Existing purchase, renewal, payment, AI, authentication, and migration-preservation tests passed.
- From `gym-frontend`, `npm test -- --watchAll=false --runInBand`: **16 tests passed, 0 failures**. Tests cover summary cards, debounced live member search, loading, clear-to-all behavior, stale response protection, search error/retry, pagination, member details/history, membership/payment filters, and existing Stage 2.5 member payment-history UI.
- From `gym-frontend`, `npm run build`: **passed**, optimized production build compiled.
- On 2026-11-10, the backend was started with the two Windows User admin variables explicitly loaded into its process environment. Startup completed against MariaDB 10.4; Flyway validated four migrations and reported schema version 3 up to date with no migration necessary, and Hibernate is configured with `ddl-auto=validate`. A login request made without printing credentials or the returned token verified role `ADMIN`. The bootstrap checks member-email existence read-only and writes only a new `UserAccount`; no existing member records were changed, and the bootstrap does not modify the schema. The backend remains running on port 8080.
- Targeted `GymApplicationTests` passed (2 tests): dashboard statistics use successful payments only, while MEMBER and unauthenticated requests are denied access to admin APIs. These tests use isolated H2, not the live database.
- The React test suite now passes (16 tests), including live-search debounce, clearing, stale response protection, and retryable errors. Read-only live ADMIN API checks verified dashboard response fields, member search/details/history, membership records/status filtering, and payment records/status filtering. The live payment page currently has no payment records, so no test transaction was created. The browser walkthrough verified login, overview, and member search/details before the live-search enhancement; membership/payment visual checks and the post-change browser check remain pending.
- `git diff --check` and `git diff --cached --check` completed without whitespace errors. The worktree remains unstaged/uncommitted; because this local repository has no baseline commit, project files continue to appear untracked. No GitHub remote is configured, and no commit or push was performed.
- Non-fatal warnings remain: Maven repository metadata/network authorization warnings, Flyway's H2 2.2.224 support notice (latest tested 2.2.220), duplicate `org.json.JSONObject` and ByteBuddy dynamic-agent warnings, and Node's `fs.F_OK` deprecation. These did not fail the tests or build.

### Admin member live-search enhancement (2026-11-10)

The Members search now updates automatically after 350 ms of inactivity. Clearing the field reloads all members; a new query resets pagination, clears selected member details, and invalidates earlier requests. Loading and retryable error states are preserved. No backend API, database record, or schema changes were made. Frontend verification passed with 16 tests and an optimized production build.

### Phase 2 completion and handoff

Phase 2 Stages 2.1 through 2.6 are complete. Admin membership and payment reporting is read-only. Plan activation/deactivation and future non-Phase-2 systems remain outside this stage. No Phase 3 planning or implementation has started.

### Exact next task

Wait for the user's explicit approval before starting Phase 3 planning. Preserve all Phase 1 and Phase 2 functionality, continue using this file as the sole permanent project context, and do not stage, commit, or push.
