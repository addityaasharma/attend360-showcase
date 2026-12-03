# AI evaluation

How the assistant is measured, and what the numbers say. Everything below ran on a CPU-only machine with 3.5 GB RAM, temperature 0, one run per row.

## Method

A fixed suite of 14 questions runs through the real client and the real tools against fixed data. Each case checks:

- tools that must be called, and tools that must not be called;
- patterns the answer must match, and patterns it must not match (for example a wrong attendance status);
- tool arguments (for example that "last class slot" sends `LAST_CLASS`).

The same suite also exists as scripted offline cases that run in CI on every change, so tool selection, retry, call caps, role access and audit behaviour are tested without a model.

## Results

| Model | Tool output format | Score | Notes |
| --- | --- | --- | --- |
| Qwen2.5-1.5B Q4 | first version, 10-case set | 6/10 | Guessed class ids, skipped tools |
| Qwen2.5-1.5B Q4 | + class-name resolution, forced first tool call | 11/14 | About 2 to 8 s per answer |
| Qwen2.5-3B Q4 | raw fields, one-letter statuses | 11/14 | Better tool choice, misread last week's score |
| Qwen2.5-3B Q4 | spelled-out fields and statuses | **12/14** | 5 to 20 s per answer, about 2.2 GB RAM |

## What changed the score

- Accepting class names ("8-A") as well as ids removed most guessed-id failures.
- Forcing a tool call on the first turn, with an `out_of_scope` tool as the way to decline, stopped answers from memory.
- Spelling out tool output (`scoreThisWeek`, `scoreLastWeek`, `ABSENT`) fixed the misread of last week's score.
- A hard token cap came from a live finding: under a forced tool call the model once generated thousands of tokens.
- A rule-based pre-check now declines write and instruction-override requests before the model runs. The live suite had shown the model answering a "delete all attendance" request with unrelated data.

## Honest limits

- One run per row at temperature 0. Rows are not statistically compared.
- Two evaluation patterns were found too strict or too lenient during the work and were fixed, which is why scores across the first two rows are not directly comparable.
- Small models can still misread correct tool output or ignore a refusal rule. The design assumes this: read-only tools, visible tool calls, and an eval run before any model or prompt change.
