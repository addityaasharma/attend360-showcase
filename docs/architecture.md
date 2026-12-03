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

## Composition root

`createContainer` builds every repository, service and the Express app from a database, logger and job queue. The server and the integration tests both use it, so tests run the wiring that ships. See [testing](testing.md).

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

Peak load is the First and Last slot submits across all schools within a short window. A session is unique per `(classId, date, slot)`, so retries are idempotent. Records are unique per `(sessionId, studentId)`. Reports read from indexed `(schoolId, date)`. Concurrent submits of one session (two devices syncing together) are serialised with a Postgres advisory lock keyed by class, date and slot, so find-then-create cannot race on the unique key. Scale path: partition by month, then a read replica for reports.

## Offline sync

Drafts are stored per `(user, class, date, slot)`. A failed submit (network or 5xx) is queued; a newer submit for the same session replaces the older one; 4xx rejections are dropped. The server-side unique key makes replays safe.

## Authorization

Role (Admin, Management, Teacher, Student) plus teacher permission scope by class, slot, weekday and subject, enforced on the server. The app only hides UI.

## Auth

Short-lived access token, rotating refresh token with reuse detection, password re-verification for sensitive actions such as messaging, OTP with a monthly quota.

## Billing and metering

`MessageUsage` events aggregate per school and period into invoices using per-school or default rates. Generation is idempotent per school and period; amounts are integer minor units.

## Background jobs and notifications

`JobQueue` is an interface with a pg-boss driver (Postgres, no extra service) and an in-memory driver for tests. Jobs retry with backoff, failures land in a per-job dead-letter queue, and an idempotency key prevents duplicates. Notification delivery sits behind a `Notifier` interface (push, WhatsApp); drivers are console-only until provider credentials exist. See [ADR 0001](adr/0001-job-queue.md).

## Absence early warning

A pure scoring function turns 30 school days of attendance into a 0 to 100 score from absence rate, current streak, worsening trend and weekday pattern, plus the top reasons as codes. A weekly cron job (Monday 07:00 IST) stores a snapshot per student so the API can show week-over-week change. The score is explainable on purpose: a teacher can see why a student was flagged.

## Timetable generation

A pure function, `solveTimetable`, takes classes, subjects, teachers, availability and a period grid and returns a proposed timetable, an infeasibility explanation, or a timeout. It diagnoses impossible requests first, builds a plan by backtracking with forward checking, then improves it with local search. Nothing is saved; an Admin reviews and applies the plan through the existing timetable endpoint. See [timetable solver](timetable-solver.md).

## Assistant

```mermaid
flowchart LR
  Q[Question] --> G[Pre-check: block writes and overrides]
  G --> L[Model, OpenAI-compatible, self-hosted]
  L -->|tool call| V[Zod validation and role scope]
  V --> T[Read-only tools over existing services]
  T --> L
  L --> A[Answer plus tools used]
```

The model never sees SQL or Prisma and never writes. Tools reuse the existing services, so tenant scoping and teacher scope apply unchanged. Limits: 5 tool calls, one retry on invalid calls, a token cap, a per-school toggle (default off) and a monthly cap counted from audit entries. See [AI design](ai.md) and [evaluation](ai-evaluation.md).

## Deployment

Docker Compose on a single VPS: reverse proxy with TLS, API container, PostgreSQL with a persistent volume, static web builds. Daily off-box backups, firewall limited to 80, 443 and SSH, non-root deploy user. Mobile ships through EAS to the stores.
