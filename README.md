# MarketPulse

**AI-powered B2B Sales & Marketing Intelligence Platform** — a MERN-stack educational project for managing target accounts, contacts, leads, visitor engagement, buying intent, campaigns and sales performance.

MarketPulse helps sales and marketing teams identify promising business accounts, understand engagement signals and prioritize follow-up.

## Core modules

- Authentication and role-based access (Admin, Sales Manager, Sales Representative, Marketing Manager)
- Company and account management
- Contact and lead management
- Demonstration-site activity tracking
- Backend buying-intent scoring
- Marketing campaign management
- Analytics dashboards
- Tasks and realtime/persisted notifications

AI account summaries, an AI sales assistant, natural-language search and AI campaign generation are planned as optional extensions after the core workflows.

## Technology

- **Frontend:** React, JavaScript, React Router, Tailwind CSS or Bootstrap
- **Backend:** Node.js, Express.js, REST APIs, JWT, bcrypt, Mongoose
- **Database:** MongoDB
- **Realtime:** Socket.IO

## Architecture and implementation

See **[MarketPulse Architecture & Implementation Plan](docs/architecture/marketpulse-architecture.md)** for the high-level architecture diagram, data model, API boundaries, security considerations, business rules, implementation phases and testing strategy. See **[Detailed System Architecture](docs/architecture/detailed-system-architecture.md)** for component-level diagrams, request and event sequences, role access, data relationships, backend/frontend structure and the optional AI integration design. See **[Architecture Overview Diagram](docs/architecture/architecture-overview.md)** for the layered React, Node.js/Express, business services, intelligence services and MongoDB diagram.

## Project status

This repository currently contains project planning documentation. The architecture document is a proposed implementation blueprint; it does not imply that the application modules have already been implemented.

## Getting started

Setup and run instructions will be added with the application source code. Do not commit real credentials or API keys; use environment variables and a safe `.env.example`.

## License

No license has been specified yet. Please contact the repository owner before reusing or distributing this project's contents.
