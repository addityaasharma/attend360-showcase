# ADR 0001: Job queue

Status: accepted (2026-12-03). Enqueue is currently after commit; transactional enqueue with the business write is a follow-up.

## Context

Notifications, CSV exports, invoice PDFs and digests must not run inside request handlers. Architecture already says: in-process queue behind an interface, swap if volume needs it. The host is a single VPS with Postgres.

## Options

| Option             | For                                                                                            | Against                                                                         |
| ------------------ | ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| In-process queue   | No new infrastructure                                                                          | Jobs lost on restart, no retry history                                          |
| pg-boss (Postgres) | No new service, transactional enqueue with the business write, retries and scheduling built in | Lower throughput ceiling than Redis                                             |
| BullMQ + Redis     | High throughput, rich tooling                                                                  | Extra service to run, back up and monitor; enqueue not atomic with the DB write |

## Decision (proposed)

Define `JobQueue` (`enqueue`, `schedule`, `register`) and implement it with **pg-boss**. Transactional enqueue lets a mutation, its audit entry and its notification job commit together, which matches the existing audit rule. Peak load (first and last slot submits across schools) is hundreds of jobs per minute, well inside Postgres capacity.

Revisit if sustained volume exceeds a few thousand jobs per minute; the interface keeps the swap local.

## Consequences

- New dependency `pg-boss` (needs approval).
- Job handlers are idempotent; each carries an idempotency key.
- Failed jobs land in a dead-letter state visible to Super Admin.
