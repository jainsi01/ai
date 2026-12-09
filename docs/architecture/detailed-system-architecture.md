# MarketPulse — Detailed System Architecture

This document expands the high-level blueprint into component, request-flow, role-access, data-relationship and AI-extension views. It is a proposed design for implementation; it does not imply that the application modules already exist.

## 1. Architecture style

Use a **modular monolith** for the first release:
- One React single-page application for the internal MarketPulse workspace.
- A separate, lightweight demonstration ERP website that produces visitor activity events.
- One Node.js/Express API organized by business module.
- MongoDB accessed only through backend services and Mongoose models.
- Socket.IO for authenticated, persisted-notification delivery.
- Optional AI capabilities behind a dedicated backend AI service.

This keeps deployment and debugging manageable while preserving module boundaries. Split services only when scaling, ownership or deployment needs justify the added operational complexity.

## 2. System context and component architecture

```mermaid
flowchart TB
  subgraph CLIENTS["Client layer"]
    WEB["MarketPulse React SPA"]
    DEMO["ERP demo website"]
    subgraph UI["React application components"]
      ROUTER["Router and protected routes"]
      LAYOUT["Role-aware layouts"]
      DASH["Dashboard and analytics"]
      CRM["Companies, contacts and leads"]
      WORK["Tasks, campaigns and notifications"]
      API_CLIENT["API client and auth state"]
    end
    WEB --> ROUTER
    ROUTER --> LAYOUT
    LAYOUT --> DASH
    LAYOUT --> CRM
    LAYOUT --> WORK
    DASH --> API_CLIENT
    CRM --> API_CLIENT
    WORK --> API_CLIENT
  end
  subgraph EDGE["Application edge"]
    REST["HTTPS REST API"]
    SOCKET["Socket.IO gateway"]
    AUTH["JWT authentication"]
    RBAC["Role and record-scope authorization"]
    VALIDATE["Request validation"]
  end
  subgraph SERVER["Express modular monolith"]
    CTRL["Controllers"]
    USERS["Identity and user module"]
    COMP["Company and contact module"]
    LEADS["Lead and sales module"]
    ACT["Activity ingestion module"]
    SCORE["Intent scoring service"]
    CAMP["Campaign module"]
    TASK["Task and notification module"]
    ANALYTICS["Analytics aggregation module"]
    AI["Optional AI orchestration service"]
  end
  subgraph STORAGE["Persistence"]
    DB[("MongoDB")]
    COLLS["Users · Companies · Contacts · Leads · Activities · Campaigns · CampaignAccounts · Tasks · Notifications"]
  end
  WEB --> REST
  DEMO -->|"Validated activity events"| REST
  WEB <-->|"Authenticated events"| SOCKET
  REST --> AUTH --> RBAC --> VALIDATE --> CTRL
  CTRL --> USERS
  CTRL --> COMP
  CTRL --> LEADS
  CTRL --> ACT
  CTRL --> CAMP
  CTRL --> TASK
  CTRL --> ANALYTICS
  CTRL --> AI
  ACT --> SCORE
  SCORE --> COMP
  TASK --> DB
  TASK --> SOCKET
  USERS --> DB
  COMP --> DB
  LEADS --> DB
  ACT --> DB
  CAMP --> DB
  ANALYTICS --> DB
  AI -->|"Authorized context only"| COMP
  DB --- COLLS
```

### Component responsibilities

| Component | Responsibility |
|---|---|
| React router/layouts | Route handling, protected screens and role-aware navigation |
| API client | Attach access token, normalize API errors and call REST endpoints |
| REST API | Stable HTTP boundary for all business operations |
| JWT middleware | Verify identity and token validity |
| RBAC middleware | Enforce role permissions and record-level scope on every protected API |
| Validators | Validate body, path and query input before business logic runs |
| Controllers | Translate HTTP requests/responses; keep business rules out of controllers |
| Services | Own business workflows and coordinate models/other services |
| Intent scoring | Apply server-side event weights, deduplicate events and classify score |
| Analytics | Build role-scoped MongoDB aggregation results |
| Socket.IO gateway | Authenticate socket connections and deliver events to authorized recipients |
| AI orchestration | Build prompts from permitted CRM context and call the configured model provider |
| Mongoose models | Define schemas, indexes, validation and database access |

## 3. Request and event flows

### A. Authenticated CRM request

```mermaid
sequenceDiagram
  actor User
  participant UI as React UI
  participant API as Express API
  participant JWT as JWT/RBAC middleware
  participant C as Controller
  participant S as Business service
  participant DB as MongoDB
  User->>UI: Open companies / submit change
  UI->>API: HTTPS request + access token
  API->>JWT: Verify token and permission
  JWT-->>API: Authenticated user + allowed scope
  API->>C: Validated request
  C->>S: Execute use case
  S->>DB: Read/write via Mongoose
  DB-->>S: Persisted result
  S-->>C: Domain result
  C-->>API: Consistent HTTP response
  API-->>UI: JSON + status code
  UI-->>User: Updated screen / error state
```

### B. Website activity to intent score

```mermaid
sequenceDiagram
  participant Visitor as Demo website visitor
  participant Demo as Demo React site
  participant API as Activity API
  participant Event as Activity service
  participant DB as MongoDB
  participant Score as Intent scoring service
  participant Notify as Notification service
  participant Socket as Socket.IO
  Visitor->>Demo: Browse product / pricing / brochure
  Demo->>API: Submit event + sessionId + eventId
  API->>Event: Validate and normalize event
  Event->>DB: Insert event with unique eventId
  alt New event
    DB-->>Event: Insert acknowledged
    Event->>Score: Process event once
    Score->>DB: Update company score and band
    opt Score becomes high intent
      Score->>Notify: Create notification
      Notify->>DB: Persist notification
      Notify->>Socket: Emit to authorized recipients
    end
  else Duplicate event
    DB-->>Event: Duplicate event key
    Event-->>API: Treat as already processed
  end
  API-->>Demo: Accepted / duplicate acknowledgement
```

**Event-processing rules:** the client sends an event identifier, but the server owns the score. A unique database index on the event identifier prevents duplicate point awards. Score updates should be atomic or otherwise protected against concurrent event processing. Persist notifications before emitting them so reconnecting users can retrieve missed events.

### C. Dashboard analytics

1. The signed-in user requests a dashboard endpoint.
2. Authentication and record-scope authorization determine which records are visible.
3. The analytics service runs MongoDB aggregation pipelines using that scope.
4. The API returns summary values and chart-ready series.
5. React renders the response and handles loading, empty and error states.

Never calculate access scope only in the browser or ship hardcoded KPI values as if they were live analytics.

## 4. Role and access architecture

```mermaid
flowchart TD
  REQUEST["Protected API request"] --> TOKEN["Verify JWT"]
  TOKEN --> ROLE["Resolve user role"]
  ROLE --> ADMIN{"Admin?"}
  ADMIN -->|Yes| ALL["System-wide permitted operations"]
  ADMIN -->|No| SALES_MGR{"Sales Manager?"}
  SALES_MGR -->|Yes| TEAM["Team accounts, leads and performance"]
  SALES_MGR -->|No| SALES_REP{"Sales Representative?"}
  SALES_REP -->|Yes| ASSIGNED["Assigned accounts, leads and tasks"]
  SALES_REP -->|No| MKT{"Marketing Manager?"}
  MKT -->|Yes| CAMPAIGN["Campaigns, audiences and campaign analytics"]
  MKT -->|No| DENY["403 Forbidden"]
```

| Capability | Admin | Sales Manager | Sales Representative | Marketing Manager |
|---|---:|---:|---:|---:|
| Manage users and roles | Yes | No | No | No |
| View system-wide records | Yes | Team scope | Assigned scope | Campaign-relevant scope |
| Manage companies and contacts | Yes | Team scope | Assigned scope | Read scope as required |
| Assign leads | Yes | Yes | No | No |
| Update assigned lead workflow | Yes | Team scope | Assigned leads | No |
| Create and manage campaigns | Yes | Optional oversight | No | Yes |
| View analytics | Global | Team | Personal/assigned | Campaign scope |
| Manage own tasks and notifications | Yes | Yes | Yes | Yes |

This table is a starting permission matrix. Apply authorization in the backend, including record-level checks. A user changing a URL or request payload must not gain access to another team's or representative's records.

## 5. Data architecture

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

| Collection | Important fields / references |
|---|---|
| Users | name, email, passwordHash, role, status |
| Companies | name, industry, location, size, intentScore, intentBand |
| Contacts | companyId, name, email, designation, phone |
| Leads | companyId, contactId, ownerId, stage, value, notes |
| Activities | companyId/sessionId, eventId, eventType, page, occurredAt, metadata |
| Campaigns | createdBy, name, audienceCriteria, status, startAt, endAt |
| CampaignAccounts | campaignId, companyId, engagement/status |
| Tasks | assigneeId, createdBy, companyId/leadId, dueAt, status |
| Notifications | recipientId, type, message, relatedRecord, readAt, createdAt |

Use ObjectId references for relationships, timestamps for auditability, and indexes for common filters. Add a unique index to Activities.eventId. Choose compound indexes based on actual query patterns, such as lead owner + stage, task assignee + due date, and notification recipient + read state.

## 6. Backend module and folder structure

```text
backend/
  src/
    config/                 # env, database and socket setup
    models/                 # Mongoose schemas and indexes
    middleware/             # auth, RBAC, validation and error handling
    modules/
      auth/
        auth.routes.js
        auth.controller.js
        auth.service.js
        auth.validator.js
      users/
      companies/
      contacts/
      leads/
      activities/
      campaigns/
      tasks/
      notifications/
      analytics/
      ai/                    # optional extension
    sockets/                # socket authentication and room delivery
    utils/                  # response helpers and shared utilities
    app.js
    server.js
  tests/
    unit/
    integration/

frontend/
  src/
    app/                    # router, providers and configuration
    components/             # reusable components
    layouts/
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
    services/               # API client and endpoint wrappers
    hooks/
    utils/
```

Keep each backend module's routes, controller, service and validator together. Controllers should be thin; services should contain testable business logic. Models are shared through explicit imports rather than controllers directly reaching into unrelated modules.

## 7. API boundary

| Domain | Example routes |
|---|---|
| Authentication | POST /api/auth/register, POST /api/auth/login, GET /api/auth/me |
| Users | GET /api/users, admin-only create/update/deactivate |
| Companies | GET/POST /api/companies, GET/PUT/DELETE /api/companies/:id |
| Contacts | GET/POST /api/contacts, GET/PUT/DELETE /api/contacts/:id |
| Leads | GET/POST /api/leads, GET/PUT /api/leads/:id |
| Activities | POST /api/activities/events, GET /api/companies/:id/activities |
| Campaigns | GET/POST /api/campaigns, GET/PUT /api/campaigns/:id |
| Tasks | GET/POST /api/tasks, PUT /api/tasks/:id |
| Notifications | GET /api/notifications, PATCH /api/notifications/:id/read |
| Analytics | GET /api/analytics/dashboard, GET /api/analytics/campaigns |
| AI (optional) | POST /api/ai/account-summary, POST /api/ai/assistant |

Use pagination, sorting and filtering on collection endpoints. Validate all inputs and return consistent error payloads. The demo website should have a narrow event-ingestion contract; it must not receive internal CRM credentials or unrestricted read access.

## 8. Optional AI extension

AI is an extension behind the backend, not a direct browser-to-model integration.

```mermaid
flowchart LR
  USER["Authorized user"] --> UI["React AI assistant"]
  UI --> API["POST /api/ai/assistant"]
  API --> AUTH["JWT + role + record scope"]
  AUTH --> SERVICE["AI orchestration service"]
  SERVICE --> CONTEXT["Fetch permitted CRM context"]
  CONTEXT --> PROMPT["Prompt builder and data minimization"]
  PROMPT --> MODEL["Configured LLM provider"]
  MODEL --> FILTER["Validate / format response"]
  FILTER --> API
  API --> UI
```

The AI service should:
- Receive a defined task and authorized record identifiers.
- Fetch only data the current user is allowed to access.
- Avoid exposing secrets, password hashes or unrelated personal data to the model.
- Keep provider keys on the server in environment variables.
- Validate and bound model output; treat it as assistance, not as an authorization or scoring authority.
- Log request metadata safely without storing sensitive prompts unnecessarily.

## 9. Quality, security and deployment boundaries

- **Authentication:** bcrypt password hashing, JWT verification, sensible expiry and a documented refresh/token-storage strategy.
- **Authorization:** role checks plus record ownership/team scope on every protected route and socket room.
- **Input safety:** schema validation, ObjectId validation, request size limits and safe error handling.
- **Data integrity:** unique event IDs, atomic score changes, timestamps and explicit lead-stage transitions.
- **Realtime:** authenticated sockets; persist notifications before emitting; never broadcast all records globally.
- **Operations:** environment variables, .env.example, restricted CORS, structured logs and health checks.
- **Performance:** database indexes, server-side pagination and aggregation pipelines for dashboards.
- **Testing:** unit tests for scoring and permissions; integration tests for API workflows; end-to-end test of lead-to-intent-to-notification flow.

## 10. Recommended implementation order

1. **Foundation:** repository layout, environment configuration, Express app, MongoDB connection and health endpoint.
2. **Identity:** registration/login, JWT, password hashing, protected routes and role/record-scope middleware.
3. **CRM:** companies and contacts with search, filtering, pagination and persisted CRUD.
4. **Sales:** leads, assignment, stage transitions, notes and tasks.
5. **Tracking:** demo ERP event producer, event ingestion, activity timeline, deduplication and intent scoring.
6. **Marketing:** campaign audience criteria and company associations.
7. **Notifications:** persisted notifications and authorized Socket.IO delivery.
8. **Analytics:** role-scoped MongoDB aggregation and live dashboard charts.
9. **Hardening:** test suite, API collection, responsive QA, deployment and demo walkthrough.
10. **AI extension:** account summaries and assistant only after core access controls and workflows are stable.

## 11. Architecture decisions to confirm before coding

- Exact record visibility for each role (team, assigned and campaign scopes).
- Whether registration is open or users are provisioned by an administrator.
- Token expiry, refresh and browser storage strategy.
- How a visitor/session is matched to a target company in the educational demo.
- Exact definition of a repeated visit and whether scoring decays over time.
- Deployment provider, MongoDB hosting and file-storage needs.

**Recommendation:** implement the first release as a modular monolith with clear module boundaries. It is simpler to build and demonstrate than microservices, while leaving room to extract independently scaled components later.
