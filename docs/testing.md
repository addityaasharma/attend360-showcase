# Testing strategy

Three layers, each catching a different kind of failure.

| Layer | What it checks | Runs |
| --- | --- | --- |
| Unit | Business rules in services and pure functions (scoring, solver, guards) with in-memory fakes | Every change, about 2 s |
| Integration | The real app and Prisma against a real PostgreSQL | Every change in CI, about 15 s |
| Live evals | The assistant against a real model | On demand, before changing a model or prompt |

## Integration tests

21 tests run the production wiring (`createContainer`) against a throwaway PostgreSQL started from an npm package, with every migration applied. No Docker is needed, so the same command works on a laptop and in CI.

- **Auth:** login does not reveal whether the school or the password was wrong; refresh tokens rotate; reusing a rotated token revokes the whole session; of two simultaneous refreshes with one token exactly one wins; a logged-out token stops working.
- **Attendance:** a session saves for a full roster and shows in the daily summary; editing updates in place instead of duplicating; the two daily slots are independent; a roster missing a student saves nothing; future dates are rejected; every submit writes an audit entry.
- **Absence risk:** scores computed from real rows, the weekly snapshot job writes one row per student and updates rather than duplicates on a re-run, and the next read compares against last week's snapshot.
- **Tenant isolation:** two schools share the database. School B cannot list, read, summarise, audit or export school A's data even when it knows A's ids, and cannot pass A's class or teacher into timetable generation.

Each test file seeds its own school code, so files never share data.

## A race the unit tests could not see

One test submits the same attendance session three times at once, which is what two devices do when the offline queue syncs together. It failed.

The repository looked up the session and created it if missing. Two requests could both find nothing, both try to create it, and one hit the unique key on class, date and slot and returned a 500. A concurrent edit of an existing session had a similar window: both requests delete the old records, then both insert, and the second insert collides.

**Fix:** a Postgres advisory lock keyed by school, class, date and slot, taken at the start of the transaction. Writes to the same session take turns and the last write wins, while different sessions still run in parallel. The test now passes.

Unit tests with a fake repository cannot show this. The interleaving only exists in a real database with real transactions, which is the case for having this layer.

## Why the tests use the production wiring

`createContainer` builds every repository, service and the Express app from a database, logger and job queue. The server passes a Postgres-backed queue; the tests pass an in-memory one. Because both use the same function, a wiring mistake (a service built with the wrong dependency) fails a test instead of production.

## Observations kept honest

The integration tests also surfaced a modelling oddity: the absence scorer ranks a student whose absences just began above one who has been absent every day, because once rate and streak reach their caps only the trend term differs. Both land in the high band, so the test asserts that. The scorer weights are untuned and this is recorded as a known limitation.
