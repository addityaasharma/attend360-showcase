# Timetable solver

Generates a conflict-free weekly timetable from a description of classes, subjects, teachers and availability. It proposes a plan and saves nothing; the Admin reviews it and applies it per class with the existing `PUT /timetable/:classId`.

Code: `apps/server/src/modules/schedule/timetable-solver.ts` (pure function, no database, no dependency).

## Request

`POST /timetable/generate` (Admin only). Body, validated by `generateTimetableInput` in `packages/contracts`:

- `weekdays` (default Monday to Saturday) and `periods` (the daily grid, start and end times).
- `classes[]`, each with `subjects[]`: `{ subject, teacherId, periodsPerWeek }`.
- `unavailable[]`: a teacher blocked for a whole day or one period.
- `maxPerDay`: most periods of one subject per day in a class (default 2).

Limits: 50 classes, 20 subjects per class, 12 periods a day, 500 unavailability rules. Class ids and teacher ids are checked against the school.

## Response

`SOLVED` with `lessons[]` and a quality `cost`; `INFEASIBLE` with plain-language `reasons[]`; or `TIMEOUT`.

## Constraints

Hard (never broken, checked by an independent validator in the tests):

1. A class has at most one lesson per period.
2. A teacher teaches at most one class per period.
3. Teacher unavailability is respected.
4. Every subject gets exactly its periods per week.
5. A subject appears at most `maxPerDay` times a day in a class.

Soft (minimised): the same subject twice on one day, and empty periods before a lesson (gaps). `cost = 10 x repeats + gaps`; zero means every subject is spread out and every day is compact.

## Algorithm

1. **Diagnose.** Cheap necessary conditions run first (class needs more periods than the week has, a subject cannot fit under the per-day limit, a teacher is assigned more periods than they are free for). An impossible request fails at once with a reason instead of a long search.
2. **Construct.** Backtracking search over lessons. Most constrained lessons go first. Slots are tried cheapest-first, steered by the soft costs. Forward checking rejects a placement if a related lesson (same class or teacher) would be left with no free slot, or if a class or teacher would have fewer free slots than lessons left. Interchangeable lessons of one subject are placed in increasing slot order, which removes symmetric duplicates.
3. **Improve.** Deterministic local search over the first solution: move a lesson to a free slot, or swap two lessons of the same class, keeping a move only if it lowers cost and breaks no hard constraint. Repeats until a full pass finds nothing.

The search has a node limit and a time budget (1.5 s in the API). The result is deterministic for a given input.

## Measured

Single runs on a 3.5 GB RAM CPU machine, 6 days x 6 periods, 5 periods per subject per week. Cost is before and after the improvement phase.

| Classes x subjects | Busiest teacher load | Result  | Time        | Cost       |
| ------------------ | -------------------- | ------- | ----------- | ---------- |
| 12 x 6             | 30 of 36 slots (83%) | solved  | 72 ms       | 566 to 32  |
| 20 x 6             | 25 of 36 (69%)       | solved  | 79 ms       | 912 to 16  |
| 30 x 6             | 30 of 36 (83%)       | solved  | 128 ms      | 1415 to 80 |
| 20 x 6             | 35 of 36 (97%)       | timeout | 10 s budget | none       |

## Limits

- At very high teacher utilisation (about 95% and above) the search can time out instead of proving infeasibility. The fix for the user is to free teacher slots or split a subject between teachers; the solver does not yet suggest which.
- Soft costs are fixed. Teacher day-balance only steers the search and is not part of the reported cost.
- No rooms, double periods, lunch breaks or fixed pinned lessons yet.
- The search runs on the request thread for at most 1.5 s. For larger schools it should move to the job queue or a worker thread.

## Admin screen

The web console has a Timetable tab for Admins: periods, subjects with teacher and weekly count per class, generate, review the proposed week grid, then apply. Nothing is saved until Apply. Teacher unavailability is supported by the API but not yet in the form.
