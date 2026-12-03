# ADR 0002: Self-hosted open-source model for the assistant

Status: accepted

## Context

The assistant answers staff questions about attendance. Student data is personal data about minors, volume is low, and the platform owner wants a predictable cost and the freedom to tune behaviour.

## Options

| Option | For | Against |
| --- | --- | --- |
| Hosted frontier API | Best answer quality, no hosting | Per-token cost, student data leaves the server, vendor dependency |
| Self-hosted small open model (chosen) | Fixed cost, data stays on the server, can be tuned | Weaker tool calling, needs evals and guardrails, CPU is slow |
| Self-hosted large open model | Better quality | Needs a GPU host, higher fixed cost |

## Decision

Define a provider interface speaking the OpenAI-compatible chat API, and run a 1.5B to 3B instruct model (4-bit) behind it with llama.cpp or Ollama on the existing VPS. Because the interface is the standard one, the same code works against a larger local model or a hosted API.

The model is treated as untrusted: tools are read-only, role-scoped and Zod-validated, calls are capped, a rule-based pre-check blocks write requests before the model runs, and every answer shows which tools produced it.

## Consequences

- Answer quality is demo-grade. See [AI evaluation](../ai-evaluation.md): the best small model scored 12 of 14 on a fixed suite, and still misread data or ignored a refusal rule on some runs.
- An eval suite runs offline in CI (scripted replies) and live against any model, so model or prompt changes are measured, not guessed.
- Tool output is written for small models: spelled-out statuses and unambiguous field names.
- Revisit with a GPU host or a hosted model if quality or concurrency becomes the constraint.
