# KolayRandevu — Appointment Management Platform

A full-stack web application for coordinating appointment requests between customers and service providers, with a dedicated administration workflow. Built with React, TypeScript, Express and SQLite.

**Project status:** Functional MVP for local demonstration and further development.

## What the platform does

| Role | Capabilities |
| --- | --- |
| Customer | Register, sign in, browse services, request an appointment, track request status and manage account details. |
| Service provider | Review requests for owned services and approve or reject pending appointments. |
| Administrator | Review safe account information and create, edit or remove catalog services. |

Appointments are persisted with an initial pending status, with subsequent decisions reflected in the customer's history. The application demonstrates a complete request-and-approval workflow rather than a simple booking form.

## System architecture

```mermaid
flowchart TD
    C[Customer] --> UI[React application]
    P[Service provider] --> UI
    AD[Administrator] --> UI
    UI --> API[Express REST API]
    API --> M[Authentication and role middleware]
    M --> S[Controllers and services]
    S --> DB[(SQLite)]
```

- Layered backend with routes, middleware, controllers, validation and service modules.
- JWT-based authentication, bcrypt password hashing and Zod request validation.
- Backend-enforced role and resource ownership checks, independent of UI navigation.
- SQLite foreign keys, ordered migrations and isolated demo seeding.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | React, TypeScript, Vite, React Router, CSS |
| Backend | Node.js, Express, TypeScript, REST |
| Persistence | SQLite, SQL migrations, better-sqlite3 |
| Identity and validation | JWT, bcryptjs, Zod |

## Repository structure

```text
frontend/src/
  auth/          Authentication context
  api/           Shared API client
  components/    Navigation and protected routes
  pages/         Customer, provider and admin views
backend/
  src/routes/      API routes
  src/controllers/ HTTP handlers
  src/services/    Domain operations and database queries
  src/middleware/  Authorization, validation and errors
  src/validation/  Zod schemas
  src/scripts/     Demo seed command
  migrations/     SQLite schema migrations
```

## Getting started

Prerequisites: Node.js 20+ and npm. Run using an isolated local database and your own development credentials; never reuse credentials from a committed configuration.

**Backend** — from the repository root:

```bash
cd backend
npm ci
npm run dev
```

Before starting, configure a local backend environment using the variables below. If you choose to seed fictional catalog data and a demo administrator, configure a new strong demo password and run `npm run seed:demo`.

| Variable | Purpose |
| --- | --- |
| NODE_ENV | Runtime environment |
| PORT | API port (default 3000) |
| DATABASE_PATH | Local SQLite file path |
| FRONTEND_ORIGIN | Allowed frontend origin (default http://localhost:5173) |
| JWT_SECRET | Unique private random signing key, at least 32 characters |
| JWT_EXPIRES_IN_SECONDS | JWT lifetime |
| DEMO_ADMIN_PASSWORD | Private password used only for local demo seeding |

**Frontend** — in a separate terminal:

```bash
cd frontend
npm ci
# Create a local .env using .env.example as a template
npm run dev
```

Set `VITE_API_URL` to the backend API base URL, including /api. Open http://localhost:5173. For production builds, run `npm run build` in both directories; the backend also provides `npm start` and the frontend provides `npm run preview`.

## API overview

| Domain | Representative endpoints |
| --- | --- |
| Identity | POST /api/auth/register, POST /api/auth/login, GET/PATCH /api/auth/me |
| Services | GET /api/services, GET /api/services/:id, POST /api/services |
| Appointments | POST /api/appointments, GET /api/appointments/me |
| Provider | GET /api/provider/appointments, PATCH /api/provider/appointments/:id/status |
| Administration | GET /api/admin/users, GET/POST /api/admin/services, PATCH/DELETE /api/admin/services/:id |

Protected endpoints require a bearer token. Public registration cannot assign privileged roles. Provider access is scoped to owned services, and account changes are scoped to the authenticated identity.

## Verification and limitations

The previous implementation pass reported successful frontend/backend builds and isolated API checks for authentication, role boundaries, persistence, appointment transitions and demo seeding. See [AI_LOG.md](AI_LOG.md) for scope. Browser/viewport behavior and production deployment were not verified in that pass.

No payment, notifications, calendar synchronization, or password-reset workflow is currently included. Before public deployment, review and remove tracked environment configuration, rotate any exposed credentials, and provide private secrets and persistent database storage. No live production deployment is claimed.

## Author and attribution

Bashar Alkhawlani. AI-assisted development was used; see [AI_LOG.md](AI_LOG.md). The project documentation records no external application template or copied source project.
