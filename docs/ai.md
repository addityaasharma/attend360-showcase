# AI features

AI is optional per school (Super Admin toggle, default off), metered in `MessageUsage`-style counters, and every call is audited. All AI code sits behind one `ai` service module with a provider interface. Services never call a provider SDK directly.

Rules that apply to both features:

- The model never computes figures or writes to the database. The server computes numbers; the model only selects tools or words text.
- Tenant scope and role come from the JWT `Actor`, never from model output.
- Student personal data is minimised before leaving the server (no phone numbers, no admission numbers where a name or alias is enough).

## 1. Absence early warning

Not an LLM. A transparent score so teachers can see why a student was flagged.

Inputs per student (last 30 school days, from `AttendanceRecord`): absence rate, consecutive-absence streak, trend (last 10 days vs previous 20), weekday concentration (for example Mondays), and half-day rate.

Score: weighted sum of normalised features, 0 to 100, with the top contributing reasons stored alongside. Bands: Low, Watch, High. Weights live in config and are validated against a labelled sample before release.

Delivery: a weekly job (see ADR 0001) writes `AbsenceRiskSnapshot(schoolId, studentId, week, score, band, reasons)`. Class teachers see their class; Admin and Management see the school. An optional LLM step may phrase the reasons in the user's language; the score and reasons stay rule-based.

Endpoints: `GET /insights/absence-risk?classId=` (teacher scope enforced as in `attendance`).

Evaluation: precision of High band against the next 14 days' actual absence, measured on seed and anonymised data.

## 2. Ask Attend assistant

Admin and Management ask questions in plain language. The model picks from a fixed set of read-only tools; it never sees SQL or Prisma.

Tools (each Zod-validated, scoped by `Actor`): `attendance_summary(range, classId?)`, `student_history(studentId, range)`, `absence_ranking(range, classId?)`, `teacher_attendance(range)`, `leave_overview(range)`, `absence_risk(classId?)`.

Flow: question, model proposes tool calls, server validates and executes, results returned, model writes the answer. The response includes the tool calls made so the user can verify the source.

Limits: max 5 tool calls per question, per-school monthly cap, 10 s timeout, role-gated tools (teachers get only their own classes).

Evaluation: about 30 questions with expected tool calls and answer facts, run in CI against seeded data with a recorded-response mode for offline runs. A failing eval blocks merge.
