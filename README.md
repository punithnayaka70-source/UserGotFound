# Urban Fitness

Urban Fitness is a full-stack gym management system built with Spring Boot 3 and Java 21, a React web application, and a MySQL-compatible database named `gym_db`. It provides a public gym storefront, member self-service, simulated membership payments, AI-assisted workout planning, and a role-protected administration dashboard.

## Features

### Members and visitors

- Register with either an email OTP or Firebase phone verification, then sign in with email and password. Forgot-password uses an email OTP before allowing a password reset.
- Browse membership plans and select a plan or renewal. The checkout UI supports test UPI, card, and net-banking details with format validation and a processing state. Payments are simulated: payment details are not sent to or stored by the backend, and no real payment is taken.
- Review membership status and payment history, including payment outcomes, transaction references, and confirmation details.
- Generate personalized workout plans with the AI Fitness Coach and revisit saved plans in workout history.
- Submit facility tour requests through the public booking form.

### Administrators

- View membership and payment analytics, including successful-payment revenue.
- Search members and inspect member membership history.
- Record attendance check-ins and check-outs, view daily attendance and member history, and automatically close stale sessions at the end of their check-in day. Stale sessions are repaired on startup, during attendance operations and queries, and by a scheduled task.
- Create, edit, activate, deactivate, and safely delete membership plans. Deletion is blocked with a conflict response when memberships or payments reference a plan; deactivate such plans instead.
- Track facility tour requests and update their statuses.
- Review payment records and outcomes.

Administrators open on the dashboard. The navbar switches between the dashboard and the public storefront without stacking the two views. The admin tables and responsive navbar are designed for narrower screens, and displayed timestamps are formatted for readability.

## Technology

**Backend:** Java 21, Spring Boot 3.3.4, Spring MVC, Spring Data JPA/Hibernate, Spring Security, Jakarta Bean Validation, Spring Mail, Firebase Admin, JWT (JJWT), Flyway, MariaDB JDBC driver, and Spring AI's OpenAI-compatible client configured for Groq. Tests use Spring Boot Test and H2.

**Frontend:** React 19, Create React App (`react-scripts`), Firebase Authentication, Axios, `react-markdown`, and `remark-gfm`. Automated UI tests use React Testing Library, Jest, and `jest-dom`.

## Repository layout

```text
.
├── gym/
│   └── gym/                         Spring Boot backend
│       ├── pom.xml                  Maven dependencies and build
│       ├── mvnw, mvnw.cmd           Maven wrapper scripts
│       └── src/
│           ├── main/java/com/portfolio/gym/
│           │   ├── config/          Application and mail configuration
│           │   ├── controller/      REST API controllers
│           │   ├── dto/             Request and response models
│           │   ├── entity/          JPA entities
│           │   ├── exception/       API errors and exception handling
│           │   ├── repository/      Spring Data repositories
│           │   ├── security/        JWT and authorization
│           │   └── service/         Business logic and scheduled tasks
│           ├── main/resources/
│           │   ├── application.properties
│           │   └── db/migration/    Flyway SQL migrations V1–V7
│           └── test/java/           Backend unit and integration tests
├── gym-frontend/                    React application
│   ├── package.json                 Dependencies and npm scripts
│   ├── package-lock.json
│   ├── public/
│   └── src/
│       ├── App.js / App.css         Storefront, authentication, member flows
│       ├── AdminDashboard.js        Admin dashboard and management tables
│       ├── TourBooking.js           Public facility tour booking
│       ├── api.js                   Axios client and JWT handling
│       └── *.test.js                Frontend tests
└── README.md
```

Flyway applies the schema migrations automatically at backend startup:

- `V1__baseline_existing_schema.sql` — baseline existing schema
- `V2__member_accounts_and_workout_ownership.sql` — member accounts and workout ownership
- `V3__membership_and_payment_records.sql` — memberships and payment records
- `V4__attendance_records.sql` — attendance
- `V5__tour_requests.sql` — facility tour requests
- `V6__email_otp_verification.sql` — email OTP support
- `V7__member_phone_number.sql` — verified member phone number

## Local setup

### Prerequisites

- JDK 21
- MySQL (or a compatible MariaDB server) running locally
- Node.js and npm
- A Groq API key for AI workout generation
- Gmail SMTP credentials if you want to receive email OTPs
- A Firebase project with Phone sign-in enabled for phone verification

### 1. Create the database

Connect to your local MySQL server with your preferred client and create the database and application user. Replace the password placeholder locally:

```sql
CREATE DATABASE gym_db;
CREATE USER 'gym_app'@'localhost' IDENTIFIED BY '<your-db-password>';
GRANT ALL PRIVILEGES ON gym_db.* TO 'gym_app'@'localhost';
```

The backend uses Flyway to create and evolve application tables. Do not configure Hibernate to create the schema; the project uses schema validation.

### 2. Configure and run the backend

In PowerShell, open a terminal in the backend directory and set the variables for that terminal session. Keep secrets out of source control and replace each placeholder with your own local value. `GYM_JWT_SECRET` must be a Base64-encoded signing secret suitable for HMAC JWT signing.

```powershell
Set-Location .\gym\gym

$env:SPRING_DATASOURCE_URL = "jdbc:mariadb://localhost:3306/gym_db"
$env:SPRING_DATASOURCE_USERNAME = "<your-db-username>"
$env:SPRING_DATASOURCE_PASSWORD = "<your-db-password>"
$env:GYM_JWT_SECRET = "<your-base64-encoded-jwt-secret>"
$env:GROQ_API_KEY = "<your-api-key>"

# Optional: bootstrap an administrator account on startup.
$env:GYM_ADMIN_EMAIL = "<admin-email>"
$env:GYM_ADMIN_PASSWORD = "<your-admin-password>"

# Enable email OTP and configure Gmail SMTP to deliver codes.
$env:GYM_OTP_ENABLED = "true"
$env:GYM_MAIL_USERNAME = "<your-gmail-address>"
$env:GYM_MAIL_PASSWORD = "<your-gmail-app-password>"

# Configure Firebase Admin verification. Use a service-account JSON file,
# or authenticate with Google Application Default Credentials instead.
$env:FIREBASE_PROJECT_ID = "<your-firebase-project-id>"
$env:GOOGLE_APPLICATION_CREDENTIALS = "<path-to-firebase-service-account-json>"

.\mvnw.cmd spring-boot:run
```

The API listens on `http://localhost:8080`. If admin bootstrap variables are omitted, no administrator is created automatically. If OTP is enabled without SMTP credentials, the configured local no-op mail sender does not deliver email; configure both mail variables for actual OTP delivery.

Other supported settings include `GYM_MAIL_HOST` (defaults to Gmail SMTP), `GYM_MAIL_PORT` (defaults to `587`), `GYM_BUSINESS_TIME_ZONE` (defaults to `Asia/Kolkata`), `GYM_JWT_EXPIRATION_MS`, `GYM_OTP_EXPIRATION_MINUTES`, and `GYM_OTP_MAX_ATTEMPTS`. Keep the Firebase service-account file outside the repository. Explicit email verification requires `GYM_OTP_ENABLED=true` and working SMTP credentials; phone verification uses Firebase Phone Authentication and Firebase's applicable quotas and billing terms.

### 3. Configure and run the frontend

Open a second PowerShell terminal:

```powershell
Set-Location .\gym-frontend
npm install

# Copy the web app values from Firebase project settings into this terminal.
$env:REACT_APP_FIREBASE_API_KEY = "<firebase-web-api-key>"
$env:REACT_APP_FIREBASE_AUTH_DOMAIN = "<firebase-project-id>.firebaseapp.com"
$env:REACT_APP_FIREBASE_PROJECT_ID = "<your-firebase-project-id>"
$env:REACT_APP_FIREBASE_APP_ID = "<firebase-web-app-id>"

npm start
```

Enable **Phone** sign-in in Firebase Authentication and allow India (+91) in the SMS region policy. Add `localhost` under **Authentication → Settings → Authorized domains** for local development. Firebase web configuration values are public client identifiers, but never put service-account credentials in the frontend.

For local development without sending SMS or enabling billing, add a fictional number and six-digit code under **Authentication → Sign-in method → Phone numbers for testing**. Use that exact number and code in the app; Firebase will not send a text message. The app currently accepts Indian mobile numbers in either 10-digit form or `+91` format. Test numbers are only for development. Real users need SMS delivery enabled, which may require a billing account and can incur charges.

The backend must verify Firebase ID tokens. Set `FIREBASE_PROJECT_ID` and provide Google credentials using either `GOOGLE_APPLICATION_CREDENTIALS` pointing to a service-account JSON file stored outside the repository, or Google Application Default Credentials (for local development, sign in with `gcloud auth application-default login`). Never commit service-account credentials. The frontend development server opens at `http://localhost:3000`. The Axios client uses `http://localhost:8080` by default; set `REACT_APP_API_URL` before `npm start` to use a different backend URL.

## API overview

All endpoints are served from the backend origin (`http://localhost:8080`). Protected endpoints require the JWT bearer token; member and admin routes enforce their respective roles.

| Area | Routes |
|---|---|
| Authentication | `POST /api/auth/register`, `/verify-otp`, `/resend-otp`, `/forgot-password`, `/reset-password`, `/login` |
| Membership plans | `GET /api/membership-plans` (public); `POST`, `PUT /{id}`, and `PATCH /{id}/status` (admin) |
| Membership purchase | `POST /api/member-memberships`, `POST /{id}/renewals`, and `POST /{id}/payments` (member) |
| Member account | `GET /api/members/me`, `/me/dashboard`, and `/me/payments` (member) |
| Workout coach | `POST /api/ai/generate-plan` and `GET /api/ai/plans` (member) |
| Tours | `POST /api/tour-requests` (public); `GET /api/admin/tour-requests` and `PATCH /api/admin/tour-requests/{id}/status` (admin) |
| Attendance | `POST /api/attendance/check-in`, `/check-out`; `GET /api/attendance` and `/members/{memberCode}` (admin) |
| Administration | `GET /api/admin/dashboard`, `/members`, `/members/{id}`, `/memberships`, and `/payments`; `DELETE /api/admin/plans/{id}` |

Deleting a plan with membership or payment history returns `409 Conflict`; deactivation remains available for plans that must be retained for historical records.

## Tests

Run each suite from its project directory in PowerShell.

Backend:

```powershell
Set-Location .\gym\gym
.\mvnw.cmd test
```

Frontend:

```powershell
Set-Location .\gym-frontend
npm test -- --watchAll=false
```
