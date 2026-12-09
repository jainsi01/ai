# Architecture Overview

This diagram recreates the architecture in the supplied reference as Mermaid so GitHub can render it directly in the repository.

```mermaid
flowchart TB
  subgraph FRONTEND["Frontend — React"]
    UI["React UI"] --> ROUTER["React Router"]
    ROUTER --> CRM["CRM Modules"]
    ROUTER --> DASH["Role-Based Dashboards"]
    ROUTER --> AUTH["Authentication"]
    CRM --> AXIOS["Axios API Client"]
    DASH --> AXIOS
    AUTH --> AXIOS
  end

  subgraph BACKEND["Backend — Node.js + Express"]
    API["REST API"] --> JWT["JWT Middleware"]
    JWT --> RBAC["Role & Permission Middleware"]
    RBAC --> CTRL["Controllers"]
    CTRL --> SERVICES["Business Services"]
    subgraph MODULES["Business Modules"]
      CONTACT["Contact Service"]
      USER["User Service"]
      CAMPAIGN["Campaign Service"]
      TASK["Task Service"]
      COMPANY["Company Service"]
      NOTIFY["Notification Service"]
      LEAD["Lead Service"]
      ACTIVITY["Activity Service"]
    end
    SERVICES --> CONTACT
    SERVICES --> USER
    SERVICES --> CAMPAIGN
    SERVICES --> TASK
    SERVICES --> COMPANY
    SERVICES --> NOTIFY
    SERVICES --> LEAD
    SERVICES --> ACTIVITY
  end

  subgraph INTELLIGENCE["Intelligence Services"]
    SCORE["Intent Scoring Engine"]
    ANALYTICS["Analytics Engine"]
    AI["AI Integration Service"]
  end

  subgraph DATABASE["MongoDB Database"]
    ACTIVITIES[("Activities")]
    LEADS[("Leads")]
    CAMPAIGNS[("Campaigns")]
    CONTACTS[("Contacts")]
    USERS[("Users")]
    COMPANIES[("Companies")]
    TASKS[("Tasks")]
    NOTIFICATIONS[("Notifications")]
  end

  AXIOS --> API
  CONTACT --> SCORE
  TASK --> ANALYTICS
  COMPANY --> AI
  SCORE --> ACTIVITIES
  SCORE --> COMPANIES
  ANALYTICS --> LEADS
  ANALYTICS --> CAMPAIGNS
  AI --> COMPANIES
  CONTACT --> CONTACTS
  USER --> USERS
  CAMPAIGN --> CAMPAIGNS
  TASK --> TASKS
  COMPANY --> COMPANIES
  NOTIFY --> NOTIFICATIONS
  LEAD --> LEADS
  ACTIVITY --> ACTIVITIES
```

## Layer summary

| Layer | Main components |
|---|---|
| Frontend | React UI, React Router, CRM modules, role-based dashboards, authentication, Axios API client |
| Backend | Node.js, Express REST API, JWT middleware, role/permission middleware, controllers, business services |
| Business modules | Contact, user, campaign, task, company, notification, lead and activity services |
| Intelligence | Intent scoring engine, analytics engine and AI integration service |
| Database | MongoDB collections for activities, leads, campaigns, contacts, users, companies, tasks and notifications |

> The diagram is a proposed logical architecture. The arrows show intended dependencies and data flow; they do not assert that these modules are already implemented.
