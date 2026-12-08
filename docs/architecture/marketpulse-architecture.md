# MarketPulse — Architecture & Implementation Plan

> **Purpose:** Technical blueprint for the educational MarketPulse B2B sales and marketing intelligence platform described in the project requirements. The repository currently contains only a generic AI-demo README; this document defines the proposed application architecture and delivery sequence. It is a plan, not a claim that these modules are already implemented.

## 1. Product scope

MarketPulse helps a B2B team manage target companies, contacts and leads; collect activity from a demonstration ERP website; calculate buying intent; coordinate campaigns and follow-ups; and review performance through dashboards.

### Core user roles

| Role | Main permissions |
|---|---|
| Admin | Manage users and roles; access system-wide records, settings and analytics |
| Sales Manager | View team accounts and leads, assign work, monitor sales performance |
| Sales Representative | Work assigned accounts/leads, record interactions, manage follow-ups |
| Marketing Manager | Build target audiences and campaigns; review campaign analytics |

Enforce authorization in the API on every protected operation. Hiding a frontend menu is not an authorization boundary.

### In scope for the core release

1. Authentication, user profiles and role-based access
2. Company/account directory
3. Contacts and sales leads
4. Demonstration-site visitor activity tracking
5. Backend buying-intent scoring
6. Campaign and target-account management
7. Database-backed analytics dashboards
8. Tasks, persisted notifications and real-time delivery

AI account summaries, an AI sales assistant, natural-language search, advanced scoring and AI campaign generation are optional extensions and should follow a reliable core release.

## 2. Proposed technology architecture

The required application architecture is **MERN**:

- **Frontend:** React, JavaScript, React Router, Tailwind CSS or Bootstrap, Axios/Fetch, Recharts or Chart.js
- **Backend:** Node.js, Express.js, REST APIs, JWT authentication, bcrypt password hashing, Mongoose
- **Database:** MongoDB (Atlas or local)
- **Realtime:** Socket.IO for notifications
- **Supporting tools:** Git/GitHub and Postman; Multer only where file uploads are needed

Keep the frontend, API and database as separate logical layers. The demonstration ERP website can be a small separate React surface (or a clearly isolated app entry) that sends tracked events to the same API.

## 3. High-level architecture diagram

```mermaid
flowchart TB
    subgraph Clients["Client applications"]
      MP["MarketPulse React SPA\nRole-aware dashboards and modules"]
      DEMO["ERP demonstration website\nTracked page views, brochure, enquiry"]
    end

    subgraph API["Node.js + Express API"]
      ROUTES["REST API routes"]
      AUTH["JWT authentication + RBAC middleware"]
      CTRL["Controllers\nHTTP validation and responses"]
      SERVICES["Business services"]
      INTENT["Intent scoring service\nIdempotent event processing"]
      ANALYTICS["Analytics aggregation service"]
      SOCKET["Socket.IO gateway"]
    end

    subgraph DATA["MongoDB + Mongoose"]
      USERS[("Users")]
      COMPANIES[("Companies")]
      CONTACTS[("Contacts")]
      LEADS[("Leads")]
      ACTIVITIES[("Activities")]
      CAMPAIGNS[("Campaigns + CampaignAccounts")]
      TASKS[("Tasks")]
      NOTIFICATIONS[("Notifications")]
    end

    MP -->|"HTTPS / REST"| ROUTES
    DEMO -->|"Activity events / enquiries"| ROUTES
    MP <-->|"Authenticated socket connection"| SOCKET
    ROUTES --> AUTH --> CTRL --> SERVICES
    SERVICES --> INTENT
    SERVICES --> ANALYTICS
    SERVICES <--> USERS
    SERVICES <--> COMPANIES
    SERVICES <--> CONTACTS
    SERVICES <--> LEADS
    SERVICES <--> ACTIVITIES
    SERVICES <--> CAMPAIGNS
    SERVICES <--> TASKS
    SERVICES <--> NOTIFICATIONS
    INTENT -->|"Update score and classification"| COMPANIES
    INTENT -->|"High-intent event"| SERVICES
    SERVICES -->|"Persist then emit"| NOTIFICATIONS
    SERVICES --> SOCKET
    ANALYTICS -->|"Read / aggregate"| DATA
```

### Main request and event flows

**Authenticated business request**
1. React calls an API endpoint with the user's access token.
2. Authentication middleware verifies the token; RBAC middleware checks the user's role and resource scope.
3. The controller validates input and calls a service.
4. The service reads/writes MongoDB through Mongoose models.
5. The controller returns a consistent HTTP response; the UI handles loading, empty, success and error states.

**Visitor activity and intent**
1. The demo site creates a visitor/session identifier and submits a supported event.
2. The API validates the event and persists it with a unique event identifier.
3. The intent service processes the event once, applies the configured points, caps the score at 100 and updates the associated company.
4. The company is classified as Low (0–39), Medium (40–69) or High (70–100).
5. A high-intent notification is persisted and then emitted to authorized connected users.

**Analytics**
1. The dashboard requests role-scoped metrics from analytics endpoints.
2. The backend uses MongoDB aggregation pipelines over current records.
3. React renders returned values and chart series; it must not substitute hardcoded sample metrics for live data.

## 4. Backend logical design

Use a layered structure so routes remain thin and business rules are testable:

```text
backend/
  src/
    config/          # database, environment and socket configuration
    models/          # Mongoose schemas and indexes
    routes/          # endpoint-to-controller mapping
    controllers/     # HTTP request/response handling
    middleware/      # authentication, RBAC, validation, error handling
    services/        # business rules and orchestration
    validators/      # request schemas
    sockets/         # Socket.IO connection and room authorization
    utils/           # shared helpers and API response utilities
    app.js           # Express app and middleware registration
    server.js        # database startup and HTTP/socket server
  tests/
```

Suggested frontend organization:

```text
frontend/
  src/
    app/              # router, providers and app configuration
    components/       # reusable UI components
    layouts/          # authenticated and role-aware layouts
    features/
      auth/
      dashboard/
      companies/
      contacts/
      leads/
      activities/
      campaigns/
      tasks/
      notifications/
      users/
    services/         # API client and endpoint functions
    hooks/
    utils/
```

### API boundaries

Use the documented `/api` namespace and keep resource boundaries explicit:

| Area | Representative endpoints |
|---|---|
| Auth | `POST /api/auth/register`, `POST /api/auth/login`, logout/profile/password endpoints |
| Users | `GET /api/users` and admin-only user create/update/delete operations |
| Companies | `GET/POST /api/companies`, `GET/PUT/DELETE /api/companies/:id` |
| Contacts | `GET/POST /api/contacts`, update/delete by ID |
| Leads | `GET/POST /api/leads`, `PUT /api/leads/:id` |
| Activities | `GET/POST /api/activities` |
| Campaigns | `GET/POST /api/campaigns`, update/archive and campaign detail routes |
| Tasks | `GET/POST /api/tasks`, update status and assignment |
| Notifications | `GET /api/notifications`, mark-read endpoint |
| Analytics | `GET /api/analytics/dashboard` plus chart-specific endpoints as needed |

Use server-side filtering, sorting and pagination for list endpoints. Validate IDs, query parameters and request bodies. Return suitable HTTP status codes and use centralized error handling.

## 5. Data model outline

Create Mongoose schemas before feature implementation. The required collections and their principal relationships are:

| Collection | Key relationships / contents |
|---|---|
| Users | Role, name, email, password hash, profile; assigned leads/tasks |
| Companies | Account profile, industry, size, status, revenue estimate, intent score |
| Contacts | Reference to one Company; contact and designation details |
| Leads | References to Company and Contact; owner/assignee, stage, notes and opportunity value |
| Activities | Company or visitor/session reference, event type, page, timestamp, metadata, unique event ID |
| Campaigns | Creator, audience criteria, dates, status and campaign details |
| CampaignAccounts | References Campaign and Company; campaign-account association and engagement data |
| Tasks | Assignee, creator, optional Company/Lead references, due date and status |
| Notifications | Recipient, event type, message, related record, read state and timestamp |

**Relationship sketch**

```mermaid
erDiagram
    USERS ||--o{ LEADS : owns
    USERS ||--o{ TASKS : assigned_to
    USERS ||--o{ CAMPAIGNS : creates
    USERS ||--o{ NOTIFICATIONS : receives
    COMPANIES ||--o{ CONTACTS : has
    COMPANIES ||--o{ LEADS : generates
    CONTACTS ||--o{ LEADS : associated_with
    COMPANIES ||--o{ ACTIVITIES : records
    CAMPAIGNS ||--o{ CAMPAIGN_ACCOUNTS : targets
    COMPANIES ||--o{ CAMPAIGN_ACCOUNTS : included_in
    COMPANIES ||--o{ TASKS : relates_to
    LEADS ||--o{ TASKS : follow_up
```

Add required-field validation, timestamps, references and indexes for common filters (for example company name, industry, location, status and intent score; lead status/assignee; activity company/session/time; task assignee/due date; notification recipient/read state). Avoid duplicating company/contact data in dependent documents unless a deliberate snapshot is needed.

## 6. Core business rules

### Buying intent

Initial event weights from the requirements:

| Activity | Points |
|---|---:|
| Homepage visit | +5 |
| Product page visit | +10 |
| Pricing page visit | +20 |
| Brochure download | +15 |
| Contact form submission | +30 |
| Repeated website visit | +10 |

- Compute scores on the backend, never trust a client-supplied score.
- Make event ingestion idempotent using a unique event ID and a database uniqueness constraint.
- Normalize/cap the stored score at 100.
- Store or derive the score breakdown so the company detail view can explain the score.
- Apply the defined Low/Medium/High bands consistently.
- Define and test what qualifies as a repeated visit before enabling that rule.

### Lead lifecycle

Use the required stages: New → Contacted → Qualified → Proposal → Negotiation → Converted or Lost. Validate allowed status values and record meaningful status changes.

### Campaign audience and analytics

Store target criteria (industry, location, minimum intent, company size) and the resulting company associations. Calculate campaign counts and conversion metrics from persisted records. Email delivery and advertising integrations are not required for the educational implementation; engagement can be recorded through the demo website.

### Notifications

Persist notification records before emitting Socket.IO events. Authorize socket connections and room membership using the authenticated user identity; do not broadcast private account or lead data to every connected client.

## 7. Security, reliability and quality attributes

- Hash passwords with bcrypt; never store or return plaintext passwords.
- Verify JWTs on the backend and enforce role plus record-level access.
- Keep secrets and connection strings in environment variables; commit only a safe `.env.example`.
- Validate and sanitize input, validate MongoDB ObjectIds, and handle missing records.
- Use server-side pagination and indexes; avoid fetching entire collections for dashboards.
- Use consistent API error responses and meaningful frontend loading/empty/error states.
- Restrict CORS to expected application origins in deployed environments.
- Add tests for authentication, role boundaries, scoring idempotency, CRUD workflows and aggregation results.
- Log operational errors without logging passwords, tokens or other secrets.

## 8. Implementation plan and delivery gates

Build in dependency order. Each phase should be merged only after its acceptance checks pass.

| Phase | Deliverables | Exit / acceptance checks |
|---|---|---|
| 0. Foundation & design | Confirm requirements, repo layout, environment config, data model, ER diagram, API conventions | Schemas and role matrix reviewed; no secrets committed |
| 1. App foundation | React app shell, Express app, Mongo connection, health endpoint, shared API client | Frontend reaches API; database connection failures are handled |
| 2. Identity & access | Register/login/logout, bcrypt, JWT, profile/password, protected routes, RBAC | Invalid credentials rejected; each role is denied forbidden API actions |
| 3. Company & contact CRM | Company CRUD/search/filter/sort/pagination; contact CRUD and company detail | Data persists; filters and pagination are backend-driven |
| 4. Leads & sales workflow | Lead CRUD, assignment, status transitions, notes and follow-ups | Representatives see assigned work; managers see team scope |
| 5. Activity tracking & intent | Demo ERP pages, event ingestion, activity timeline, scoring and deduplication | Each event is processed once; score caps at 100 and classifications match rules |
| 6. Campaigns | Audience criteria, campaign-account associations, lifecycle and performance metrics | Target accounts match filters; campaign metrics derive from stored records |
| 7. Tasks & notifications | Task CRUD/status/due dates, notification persistence, Socket.IO | Authorized users receive relevant live events and can retrieve history |
| 8. Analytics | Role-scoped dashboard metrics and required chart aggregations | Charts and KPIs reflect database changes, not hardcoded values |
| 9. Hardening & release | Postman collection, automated tests, responsive QA, deployment and demo documentation | Required test matrix passes; deployment configuration and walkthrough are documented |
| 10. Optional AI extensions | Account summaries, sales assistant, natural-language search, AI campaign generator | Added only after core workflows and data access controls are stable |

### Suggested first sprint

1. Confirm the repository's intended project identity as MarketPulse.
2. Add the frontend/backend skeleton and `.env.example`.
3. Finalize Mongoose schemas, relationship diagram and role-permission matrix.
4. Implement database connection, health endpoint and authentication.
5. Add company CRUD before building dependent contacts, leads and scoring.

## 9. Testing strategy

| Layer | What to verify |
|---|---|
| Unit | Intent point calculation, score cap/bands, validators, permission helpers |
| API integration | Auth, unauthorized requests, company/contact/lead CRUD, filters and pagination |
| Event integration | Activity persistence, duplicate event rejection, score update and high-intent notification |
| Analytics | Aggregation totals and conversion calculations against known fixtures |
| Realtime | Authenticated socket connection, authorized recipient delivery and persisted history |
| UI | Protected routes, role-aware navigation, forms, loading/error/empty states and responsive layouts |
| End-to-end | Admin setup → company/contact → lead → tracked activity → intent prioritization → campaign/task → dashboard |

Use Postman for API verification and automate repeatable tests where practical.

## 10. Key architectural decisions and open items

- **MERN remains the primary architecture**, as required. Socket.IO is an addition for realtime notifications, not a replacement for REST.
- **The demo website is an event producer**, not a privileged client. Its events still require server validation and deduplication.
- **Company identity matching is simulated** for this educational scope; commercial-grade IP-based identification/enrichment is explicitly out of scope.
- **AI features are optional** and should consume authorized application data through services, not query the database directly from the browser.
- Before implementation, decide token storage/refresh strategy, exact record-visibility rules per role, event definition for “repeated visit”, lead opportunity value semantics, and deployment target. These details are not fully prescribed by the project brief.

## 11. Definition of done

The core project is ready for demonstration when all eight core modules work end-to-end with persisted MongoDB data, backend-enforced access control, correct intent scoring, role-scoped analytics, reliable notifications, documented APIs, a Postman collection, a safe environment template and a deployed walkthrough.
