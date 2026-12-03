# Attend 360: multi-tenant school attendance platform

Case study of a production-style system: one React Native app (iOS and Android), a Node API and a web console, built as a TypeScript monorepo. This repository contains documentation and design only. The source is in a private repository.

## What it does

- Teachers mark attendance per class, date and slot (First and Last), including offline.
- Students see attendance, timetable and exams. Admin and Management see daily summaries, reports and CSV exports.
- Teacher leave with substitute suggestion and acceptance flow.
- Messaging with confirmation and password re-verification.
- Super Admin console: institutes, usage metering, rates and invoices.
- Planned: absence early warning and a natural-language assistant (see [AI design](docs/ai.md)).

## Stack

| Layer | Choice |
| --- | --- |
| Monorepo | pnpm workspaces, Turborepo |
| Mobile | React Native, Expo Router, NativeWind, TanStack Query |
| Web | Vite, React, Tailwind |
| Server | Node.js, Express 5, Prisma 7, PostgreSQL |
| Validation | Zod schemas shared by mobile, web and server |
| Auth | JWT access and refresh with rotation and reuse detection |
| Tests | Vitest, Jest with React Native Testing Library |
| CI | GitHub Actions: lint, typecheck, test, build |

## Highlights

- **Tenant isolation:** every table carries `schoolId`; repositories require it, services receive an `Actor` from the JWT. See [architecture](docs/architecture.md).
- **Strict layering:** routes, services, repositories. Mutations write their audit entry in the same transaction.
- **Offline-first attendance:** drafts persist locally; failed submits queue and sync on mount, every 30 s and on foreground.
- **Security by default:** server-side RBAC with teacher permission scope (class, slot, weekday), OTP quota, formula-injection-safe CSV.
- **Billing and metering:** usage events become idempotent monthly invoices in integer minor units.

## Documents

- [Architecture and system design](docs/architecture.md)
- [AI features design](docs/ai.md)
- [ADR 0001: job queue](docs/adr/0001-job-queue.md)
- [Roadmap](docs/roadmap.md)
