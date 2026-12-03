# Observability

Distributed tracing with OpenTelemetry, sent to a collector you host yourself. No data goes to a third-party service, which matters for a product that holds student records.

## What is traced

Spans are created automatically for:

- every HTTP request (health probes excluded), named by method and route, for example `POST /api/v1/auth/login`;
- Express middleware and handlers, so a slow step shows up inside the request;
- every PostgreSQL query and connection checkout (`pg.query:SELECT`, `pg-pool.connect`), which includes the queries Prisma issues.

Query text is recorded without parameter values, so student data and credentials are not written to traces.

Not traced yet: custom spans for the assistant's tool calls and the background jobs. Request logs already carry a request id.

## Turning it on

Tracing starts only when `OTEL_EXPORTER_OTLP_ENDPOINT` is set; otherwise the hook does nothing. The API loads a `telemetry.ts` hook before the app (`--import`), which is required so HTTP, Express and pg are patched before they are imported.

```
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
OTEL_SERVICE_NAME=api   # optional, this is the default
```

## Running the collector

```
docker compose --profile observability up -d otel-collector jaeger
```

The API sends to the collector on port 4318. The collector (the collector config (`ops/otel-collector.yaml` in the source repository)) batches the spans, limits its own memory, and forwards them to Jaeger, whose UI is at http://localhost:16686. To use another backend, change only the `exporters` block in the collector config.

## What was verified

The API was started with the hook against a local OTLP receiver and a real PostgreSQL, and the receiver saw the HTTP, Express and pg spans listed above. The collector and Jaeger compose services were not run here (no Docker in the development environment), so their configuration is untested.

## Not done

- Sampling: every request is traced. Under load, set a ratio (`OTEL_TRACES_SAMPLER=parentbased_traceidratio`, `OTEL_TRACES_SAMPLER_ARG=0.1`).
- Metrics and log export; only traces are wired.
- Error reporting with grouping and alerts. Traces show failing requests, but nothing pages anyone. A self-hosted option such as GlitchTip is the next step if you want it.
- Overhead has not been measured; compare the [load test](performance.md) with and without the endpoint set before enabling in production.
