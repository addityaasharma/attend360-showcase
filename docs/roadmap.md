# Roadmap

## Done

- Job queue on Postgres with retry, backoff and dead-letter ([ADR 0001](adr/0001-job-queue.md)); notification pipeline with console drivers.
- Absence early warning: rule-based score, endpoint, weekly snapshots, mobile screen.
- Ask Attend assistant on a self-hosted open model ([ADR 0002](adr/0002-self-hosted-open-source-model.md)): tools, pre-check, per-school toggle and monthly cap, teacher access, mobile chat screen, Super Admin controls, live and offline evals ([results](ai-evaluation.md)).

- Timetable solver on the server: conflict-free generation with infeasibility reasons and a measured benchmark ([design](timetable-solver.md)).

## Next

1. Weekly digest: built on the server (in-app message plus push). Remaining: the mobile app registering its push token (needs `expo-notifications`, FCM credentials and a development build), Hindi and German text, and a school-wide Admin digest.
2. Timetable solver: rooms, breaks and pinned lessons; run the search off the request thread. (The Admin screen, with days and teacher unavailability, is done.)
3. Production hardening: error alerting, Maestro E2E (two login flows written, never run on a device). (Tracing, the load test and the backup runbook with a verified restore drill are done.)
4. Assistant: more tools (leave overview, teacher attendance), larger or tuned model, stronger fact checks in evals.
