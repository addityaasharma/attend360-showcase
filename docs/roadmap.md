# Roadmap

Order of work after the Phase 6 mobile screens. Each item is one PR.

1. **Job queue and notifications.** `JobQueue` interface, outbox table, retry with backoff, dead-letter state. Console drivers for push and WhatsApp until credentials arrive. See `docs/adr/0001-job-queue.md`.
2. **Absence early warning.** Rule-based risk score per student, weekly digest for class teacher and Admin. See `docs/ai.md`.
3. **Ask Attend assistant.** Tool-calling LLM over tenant-scoped read tools, with an eval suite in CI. See `docs/ai.md`.
4. **Timetable solver.** Constraint solver builds conflict-free timetables from teacher availability and class load.
5. **Production hardening.** OpenTelemetry traces, Sentry, Testcontainers integration tests, k6 load test of attendance submit, Maestro E2E, backups runbook.

## Decisions needed before starting

- Queue backend (pg-boss vs BullMQ + Redis): see the ADR.
- LLM provider SDK and per-school monthly AI cap.
- Whether AI is on by default per school (proposed: off, Super Admin toggle, same as WhatsApp).
