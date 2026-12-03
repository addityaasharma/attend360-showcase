# MyAttendance360

<img src="docs/brand/logo.png" alt="MyAttendance360 logo" width="120" />

A multi-tenant school attendance platform

Case study of a production-style system: one React Native app (iOS and Android), a Node API and a web console, built as a TypeScript monorepo. This repository contains documentation and design only. The source is in a private repository.

## What it does

- Teachers mark attendance per class, date and slot (First and Last), including offline.
- Students see attendance, timetable and exams. Admin and Management see daily summaries, reports and CSV exports.
- Teacher leave with substitute suggestion and acceptance flow.
- Messaging with confirmation and password re-verification.
- Super Admin console: institutes, usage metering, rates and invoices.
- Timetable generation: a dependency-free constraint solver proposes conflict-free weekly timetables with plain-language reasons when a request is impossible ([design and benchmarks](docs/timetable-solver.md)).
- Absence early warning: explainable risk score per student with weekly snapshots.
- Ask Attend: a read-only assistant on a self-hosted open-source model, with per-school controls and a measured evaluation ([design](docs/ai.md), [results](docs/ai-evaluation.md)).

## Stack

| Layer | Choice |
| --- | --- |
| Monorepo | pnpm workspaces, Turborepo |
| Mobile | React Native, Expo Router, NativeWind, TanStack Query |
| Web | Vite, React, Tailwind |
| Server | Node.js, Express 5, Prisma 7, PostgreSQL, pg-boss |
| Validation | Zod schemas shared by mobile, web and server |
| Auth | JWT access and refresh with rotation and reuse detection |
| Tests | Vitest, Jest with React Native Testing Library |
| CI | GitHub Actions: lint, typecheck, test, build |

## Highlights

- **Tenant isolation:** every table carries `schoolId`; repositories require it, services receive an `Actor` from the JWT. See [architecture](docs/architecture.md).
- **Strict layering:** routes, services, repositories. Mutations write their audit entry in the same transaction.
- **Offline-first attendance:** drafts persist locally; failed submits queue and sync on mount, every 30 s and on foreground.
- **Security by default:** server-side RBAC with teacher permission scope (class, slot, weekday), OTP quota, formula-injection-safe CSV.
- **Tests on a real database:** 21 integration tests on PostgreSQL covering auth rotation, attendance and tenant isolation, which found and fixed a concurrent-submit race ([story](docs/testing.md)).
- **Weekly digest and device tokens:** a scheduled job messages each class's teachers about students to watch, repeat-safe via the audit log ([design](docs/ai.md)).
- **Load tested:** about 80 attendance submits per second per API process with zero failures; the API process is the limit, not the database ([results](docs/performance.md)).
- **Constraint solving:** backtracking with forward checking plus local-search improvement; 30 classes solve in about 130 ms, and the known limit (about 97% teacher load) is documented.
- **Background jobs:** retrying, idempotent jobs on Postgres (pg-boss) behind an interface, with a dead-letter queue.
- **AI with guardrails:** read-only tools, role scope, pre-check, call caps, audit, a per-school toggle and monthly cap, and a live eval suite that scored 12 of 14 on a 3B model.
- **Billing and metering:** usage events become idempotent monthly invoices in integer minor units.

## Documents

- [Architecture and system design](docs/architecture.md)
- [AI features design](docs/ai.md)
- [Testing strategy](docs/testing.md)
- [Performance and load test](docs/performance.md)
- [Observability: tracing to a self-hosted collector](docs/observability.md)
- [Timetable solver](docs/timetable-solver.md)
- [AI evaluation](docs/ai-evaluation.md)
- [ADR 0001: job queue](docs/adr/0001-job-queue.md)
- [ADR 0002: self-hosted open-source model](docs/adr/0002-self-hosted-open-source-model.md)
- [Roadmap](docs/roadmap.md)
