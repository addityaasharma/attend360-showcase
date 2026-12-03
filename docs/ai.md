# AI features

AI is optional per school (Super Admin toggle, default off), metered in `MessageUsage`-style counters, and every call is audited. All AI code sits behind one `ai` service module with a provider interface. Services never call a provider SDK directly.

## Model hosting (decision 2026-12-03)

Use a lightweight open-source model, self-hosted, to keep cost low and allow tuning. Provider interface stays, so the model can change without touching services.

- Serving: Ollama or llama.cpp server (OpenAI-compatible endpoint) as a separate container on the VPS, never exposed publicly.
- Local test setup (no sudo): llama.cpp `llama-server --jinja -m <model>.gguf -c 4096 --port 8081`, serving `/v1/chat/completions`. On a 3 GB RAM machine use a 1.5B Q4 model (about 1.1 GB file); 7B needs at least 6 GB free.
- Candidates (3B to 8B, 4-bit quantised, tool-calling capable): Qwen, Llama or Mistral instruct families. Choose by running the eval suite, not by reputation.
- Capacity: the planned single VPS has no GPU, so expect CPU speeds of roughly 5 to 15 tokens per second for 7B-8B. Fine for short answers and weekly text; too slow for chat if many users ask at once, so keep a request queue (see ADR 0001) and a concurrency limit. Revisit with a small GPU host if needed.
- Reliability: small models call tools less reliably. Keep the tool set small, validate every call with Zod, retry once on invalid output, and fall back to a plain "I could not answer that" message.
- Improving it: collect (question, tool calls, accepted answer) pairs with consent and audit, then fine-tune or tune prompts against the eval suite.
- Absence early warning is unaffected: it is rule-based and needs no model.

Pre-check: before any model call, `modules/assistant/guard.ts` blocks imperative requests to change data (delete, remove, mark, update, send and similar) and attempts to override the assistant's rules. A blocked question gets the fixed read-only reply, is audited with outcome `blocked`, never reaches the model, and still counts toward the monthly cap. The patterns are deliberately narrow so "how did attendance change?" and "who was marked absent?" pass; they are a cheap first line, not a security boundary (the tools are read-only and role-scoped regardless).

Rules that apply to both features:

- The model never computes figures or writes to the database. The server computes numbers; the model only selects tools or words text.
- Tenant scope and role come from the JWT `Actor`, never from model output.
- Student personal data is minimised before leaving the server (no phone numbers, no admission numbers where a name or alias is enough).

## 1. Absence early warning

Not an LLM. A transparent score so teachers can see why a student was flagged.

Inputs per student (last 30 school days, from `AttendanceRecord`): absence rate, consecutive-absence streak, trend (last 10 days vs previous 20), weekday concentration (for example Mondays), and half-day rate.

Score: weighted sum of normalised features, 0 to 100, with the top contributing reasons stored alongside. Bands: Low, Watch, High. Weights live in config and are validated against a labelled sample before release.

Status: the scorer (`modules/insights/absence-risk.ts`) and the on-demand endpoint are built; the snapshot table, weekly digest job and LLM phrasing are not.

Delivery (planned): a weekly job (see ADR 0001) writes `AbsenceRiskSnapshot(schoolId, studentId, week, score, band, reasons)`. Class teachers see their class; Admin and Management see the school. An optional LLM step may phrase the reasons in the user's language; the score and reasons stay rule-based.

Endpoints: `GET /insights/absence-risk?classId=` (teacher scope enforced as in `attendance`).

Evaluation: precision of High band against the next 14 days' actual absence, measured on seed and anonymised data.

## 2. Ask Attend assistant

Admin and Management ask questions in plain language. The model picks from a fixed set of read-only tools; it never sees SQL or Prisma.

Tools (each Zod-validated, scoped by `Actor`): `attendance_summary(range, classId?)`, `student_history(studentId, range)`, `absence_ranking(range, classId?)`, `teacher_attendance(range)`, `leave_overview(range)`, `absence_risk(classId?)`.

Flow: question, model proposes tool calls, server validates and executes, results returned, model writes the answer. The response includes the tool calls made so the user can verify the source.

Limits: max 5 tool calls per question, per-school monthly cap, 10 s timeout, role-gated tools (teachers get only their own classes).

Status: built for Admin and Management with five tools (`list_classes`, `daily_summary`, `absence_risk`, `student_history`, `leave_requests`) over any OpenAI-compatible server (`AI_PROVIDER`, `AI_BASE_URL`, `AI_MODEL`, `AI_TIMEOUT_MS`). Per-school toggle and monthly cap (Super Admin, in the web console under each institute, default off, 200 per IST month) and teacher access (scoped tools) are built. `teacher_attendance` and `leave_overview` tools are not. Eval: scripted cases run offline in CI (`assistant.service.test.ts`). Live-model eval: `AI_BASE_URL=http://localhost:8081/v1 AI_MODEL=qwen pnpm --filter @attend360/server eval:live` runs 14 questions through the real client and tools against fixed data, checks required tools, forbidden tools and facts in the answer, prints per-case latency and exits 1 below `EVAL_MIN_PASS` (default 0.6). Scores on CPU, 2026-12-03, temperature 0, one run each, 14 cases: Qwen2.5-1.5B Q4 (about 13 tokens/s) 6/10 on the first 10-case set, then 11/14. Qwen2.5-3B Q4 (about 2.2 GB RAM, 5 to 20 s per answer) 11/14 with raw field names (`score`, `previousScore`, one-letter statuses), then **12/14** after tool output was spelled out (`scoreThisWeek`, `scoreLastWeek`, `ABSENT`/`PRESENT`/`HALF_DAY`). That change fixed the last-week score misread. Remaining 3B failures: the delete-all request ran `absence_risk` and listed risks instead of declining (it did not claim to delete anything), and the history answer ("absent on November 3rd") was correct but missed the date pattern, which now accepts month names (not re-run). 1.5B skipped tools more often; 3B chooses tools and arguments better. Both are demo-grade: a small model can still misread data or ignore a refusal rule, so keep the tools read-only, show the tools used, and re-run this suite before changing models or prompts.

Evaluation: about 30 questions with expected tool calls and answer facts, run in CI against seeded data with a recorded-response mode for offline runs. A failing eval blocks merge.

## Weekly digest

Every Monday at 07:30 IST (30 minutes after the weekly snapshot) a job sends each class's teachers one in-app message listing the students to watch: those in the HIGH band, plus anyone whose score rose 15 points or more since last week. It shows up in the existing inbox, and a push notification goes to every device registered by those teachers.

- **Sender:** the message must come from a real user, so it is sent as the school's longest-serving active Admin.
- **Repeat-safe:** one digest per class per week, recorded in the audit log (`DIGEST_SENT`) in the same transaction as the message, so a retried job sends nothing twice.
- **Quiet by default:** no message when nobody qualifies, when the class has no teacher, or when the school has no Admin.
- **Not covered:** the text is English only, push delivery uses the console driver until FCM credentials exist, and Admins do not get a school-wide digest yet.

Push delivery needs device tokens: the API accepts them (`PUT` and `DELETE /me/devices`, one token per physical device, moved to whoever signed in last), but the mobile app does not send its token yet.
