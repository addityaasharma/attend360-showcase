# Performance

Attendance submit is the write path with the sharpest peak: every teacher marks the First and Last class slot in a short window. This page records how it was measured and what the numbers mean.

## Load test

`pnpm --filter @attend360/server load:attendance` (`apps/server/scripts/load-attendance.ts`, no extra dependency). It starts a throwaway PostgreSQL, runs the real server in its own process (so the load generator does not share its event loop), seeds one school, and measures:

- **peak:** every teacher submits their class at once, three rounds (the first creates sessions, the rest edit them);
- **contention:** three devices submit the same session simultaneously;
- **sustained:** a fixed number of workers submit random sessions for a fixed time.

It checks that no request failed and that the database holds exactly one session per class and slot touched and one record per student per session. Tune with `LOAD_CLASSES`, `LOAD_STUDENTS`, `LOAD_ROUNDS`, `LOAD_CONCURRENCY`, `LOAD_SECONDS`.

## Results

40 classes of 40 students (1,600 students). One run per row on an 8-core WSL machine with 3.5 GB RAM; API server, Postgres and load generator all share that machine, so absolute numbers are a floor, not a forecast.

| Phase                               | Requests | req/s | p50    | p95    | p99    | Failed |
| ----------------------------------- | -------- | ----- | ------ | ------ | ------ | ------ |
| Peak, 40 teachers at once, create   | 40       | 41    | 800 ms | 956 ms | 964 ms | 0      |
| Peak, edit                          | 40       | 65    | 466 ms | 605 ms | 608 ms | 0      |
| Contention, 10 sessions x 3 writers | 30       | 65    | 352 ms | 450 ms | 454 ms | 0      |
| Sustained, 8 workers, 15 s          | 1,142    | 75.8  | 102 ms | 134 ms | 167 ms | 0      |
| Sustained, 16 workers, 30 s         | 2,445    | 81.2  | 193 ms | 236 ms | 272 ms | 0      |
| Sustained, 32 workers, 20 s         | 1,579    | 77.9  | 398 ms | 531 ms | 658 ms | 0      |

## What it shows

- **Throughput flattens at about 80 submits per second** whether 8, 16 or 32 workers send. Past that, extra concurrency only adds queueing: median latency is roughly workers divided by throughput (8 workers about 100 ms, 32 workers about 400 ms).
- **The API process is the limit, not the database.** Sampling CPU during the run, the API server process sat near one full core (about 109%) while each Postgres backend stayed near 14%.
- **The concurrency fix holds under load.** Three devices writing the same session produced no failures and no duplicate rows (see [testing](testing.md)).
- **Sizing:** one API process handles roughly 290,000 submits an hour of a 40-student class. A 40-class school finishes a full peak in about half a second. Scale out by running more API processes behind the proxy; Postgres has room.

## Not yet done

- Per-request time is about 12 ms of server CPU for a 40-student session. Profiling where it goes (validation, the roughly ten queries per submit, audit) could raise the ceiling without more processes.
- The database pool uses the driver default (10 connections) and is not configurable yet.
- One run per row; no repeated runs, no warm-up, and no test of reads (dashboards, reports) mixed with writes.
- The test is not part of CI because timings on shared runners are too noisy to gate on.
