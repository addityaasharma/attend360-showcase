# Architecture

## Context

```mermaid
flowchart LR
  M[Mobile app] -->|HTTPS, JWT| API
  W[Web console] -->|HTTPS, JWT| API
  API[Express API] --> DB[(PostgreSQL)]
  API --> Q[Job queue]
  Q --> N[Push and WhatsApp]
  API --> S[(Object storage)]
```

## Request flow

```mermaid
flowchart LR
  R[route] --> A[authenticate] --> G[requireRole] --> V[Zod validate] --> H[handler] --> S[service] --> P[repository] --> DB[(Prisma)]
```

Routes stay thin and never touch Prisma. Services never see `req` or `res`. Tenant scope comes from the JWT `schoolId`, carried as an `Actor` into every service and repository call.

## Multi-tenancy

Shared schema, `schoolId` on every table, enforced in repositories so scoping cannot be omitted by a caller. Tradeoffs considered:

| Model | For | Against |
| --- | --- | --- |
| Shared schema (chosen) | One migration path, cheap per tenant, simple reporting for the platform owner | Isolation depends on code discipline |
| Schema per tenant | Stronger isolation | Migration fan-out, connection overhead |
| Database per tenant | Strongest isolation | Cost and operations for many small schools |

Planned hardening: Postgres row-level security as a second barrier.

## Attendance write path

Peak load is the First and Last slot submits across all schools within a short window. A session is unique per `(classId, date, slot)`, so retries are idempotent. Records are unique per `(sessionId, studentId)`. Reports read from indexed `(schoolId, date)`. Scale path: partition by month, then a read replica for reports.

## Offline sync

Drafts are stored per `(user, class, date, slot)`. A failed submit (network or 5xx) is queued; a newer submit for the same session replaces the older one; 4xx rejections are dropped. The server-side unique key makes replays safe.

## Authorization

Role (Admin, Management, Teacher, Student) plus teacher permission scope by class, slot, weekday and subject, enforced on the server. The app only hides UI.

## Auth

Short-lived access token, rotating refresh token with reuse detection, password re-verification for sensitive actions such as messaging, OTP with a monthly quota.

## Billing and metering

`MessageUsage` events aggregate per school and period into invoices using per-school or default rates. Generation is idempotent per school and period; amounts are integer minor units.

## Deployment

Docker Compose on a single VPS: reverse proxy with TLS, API container, PostgreSQL with a persistent volume, static web builds. Daily off-box backups, firewall limited to 80, 443 and SSH, non-root deploy user. Mobile ships through EAS to the stores.
