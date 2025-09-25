# LLM Telemetry Pipeline

LLM Telemetry Pipeline is an open source project for ingesting and standardizing observability data from LLM monitoring tools (e.g. LangSmith, Braintrust, LangFuse, Arize Phoenix) into a consistent data model using [OpenTelemetry](https://opentelemetry.io/docs/specs/semconv/gen-ai/).

```mermaid
flowchart LR
  %% Phase 1 with OpenTelemetry GenAI semantic conventions

  subgraph S[Data Source]
    LS[(LangSmith API)]
  end

  subgraph I[Ingestion / Normalization]
    GO[Go Adapter]
    OTEL[Map to OpenTelemetry GenAI semantic conventions: gen_ai.*]
  end

  subgraph DB[Storage - Analytics]
    PG[(Postgres)]
    SPANS[[spans]]
    MSGS[[messages]]
    TOOLS[[tool_calls]]
    COSTS[[costs]]
    EVENTS[[events]]
  end


  subgraph OTL[Optional: Tracing Export]
    COL[OTel Collector]
    TB[(Jaeger / Tempo / Honeycomb)]
  end

  %% Data flow
  LS -->|pull runs/traces| GO
  GO --> OTEL
  OTEL -->|insert rows: model / tokens / cost / finish_reason| PG

  %% Tables inside Postgres
  PG --> SPANS
  PG --> MSGS
  PG --> TOOLS
  PG --> COSTS
  PG --> EVENTS


  %% Optional OTLP export
  GO -. OTLP optional .-> COL --> TB
```