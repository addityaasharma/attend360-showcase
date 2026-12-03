# Roadmap

## Done

- Job queue on Postgres with retry, backoff and dead-letter ([ADR 0001](adr/0001-job-queue.md)); notification pipeline with console drivers.
- Absence early warning: rule-based score, endpoint, weekly snapshots, mobile screen.
- Ask Attend assistant on a self-hosted open model ([ADR 0002](adr/0002-self-hosted-open-source-model.md)): tools, pre-check, per-school toggle and monthly cap, teacher access, mobile chat screen, Super Admin controls, live and offline evals ([results](ai-evaluation.md)).

- Timetable solver on the server: conflict-free generation with infeasibility reasons and a measured benchmark ([design](timetable-solver.md)).

## Next

1. Deliver the weekly digest: needs push tokens and a system sender for in-app messages.
2. Timetable solver: an Admin screen to describe the problem, review the proposal and apply it; rooms, breaks and pinned lessons; run the search off the request thread.
3. Production hardening: OpenTelemetry traces, Sentry, Testcontainers integration tests, k6 load test of attendance submit, Maestro E2E, backups runbook.
4. Assistant: more tools (leave overview, teacher attendance), larger or tuned model, stronger fact checks in evals.
