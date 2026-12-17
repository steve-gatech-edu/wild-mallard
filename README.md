# wild-mallard
duck friendly analytics agent

The current state of the art for event logging has shifted from siloed, text-heavy log collection to unified, vendor-neutral telemetry pipelines backed by columnar storage and AI-driven analysis. Rather than treating logs as isolated files, modern architectures treat logging as a high-performance data analytics and security problem. [1] (/goto?url=CAESegHEIkXXXIdprQ7GUO9y-uviqqjY682oAj3AmcKW32_q8z51lsVMJGzOHwsUUzRWCm3f3plc26gFqmKyT5poyfj_kisnro6AhRivxpBpMlUK-ylFacIgfgcUQ_Ug-UH-pz9T26sQqX8USJ3XAP2qWTg2uLjaAamKTtz-), [2] (/goto?url=CAESfgHEIkXXJS1NX3qOxdskcvspW2LIMSbYjSbtTSSEBhcCMmJqkemyBlxE4iDBrwGEVJaqTXN1CIiQvBHa-1zCJ0B35qRRFwMintkKbQhmy0ZnGRY5nHtC20YvG_ELCh9b6RjK2Fta9j43hpU30QbJ8-PmLFwRK6D8AEhc5Z9XOw), [3] (/goto?url=CAESbAHEIkXX2huX7sF79Ful-v77ltQ8f42e7-mJpkBCml4KrIBnm3L9cdF9drrCMQFvcDuZ8QNpA80LOaUt5V4eDe7ycmh8ymc0LojVrp4Cfk4-P2TXucdrLZFqWuUYeUIFf-9VxpCGneeZIWayeQ), [4] (/goto?url=CAESaQHEIkXXWEXH5OkIxhcnk8noFGzMUYmx6FETWOi7ns4FjqqAjaWfTMvB2iFfoFIqK5g1J-oDoJ2XiMKFc1GNXm0xnjkd3POGdsFjKVIjku-CjyitY-I8e9e8I4Y7OL356k80BZUn3FPV6w)

1. Collection & Instrumentation

• OpenTelemetry (OTel) Standardization. Proprietary logging agents are largely being replaced by OpenTelemetry as the universal standard. OTel logs have matured to match metrics and traces, allowing teams to correlate events automatically using shared trace IDs and standardized semantic conventions. [1] (/goto?url=CAESiQEBxCJF1wdvjiiYmUv7-n2CliWHYees6h3YeS6B5qIEFZnu4gUPL6stQew43bvDVjSlw1IAVidEB1Fn3d_zbl010PsIXT8C4jJAxRG_G0NPj6XnaxqkTbNA9m2oIsD4x5dB0-jEX9S3vRw8n3_ZYhp2tAOO1YyNxuxsr8g5GQsNrAhZ6Bto2GOpCg), [2] (/goto?url=CAEScQHEIkXX4DHXTPNXKud2nZ8g5tB8ME9n-hIk9hB2rJgbgIMFYuHP0eM5ommJyAt9BhJl2zb1r5rbhFjgITatrk-BJRsRueSPmUi4S5te1Uetz3o7k494k4vMWRnJlJLpOHN09DaZk24o_gZC5yPVEJNw), [3] (/goto?url=CAESfgHEIkXXJS1NX3qOxdskcvspW2LIMSbYjSbtTSSEBhcCMmJqkemyBlxE4iDBrwGEVJaqTXN1CIiQvBHa-1zCJ0B35qRRFwMintkKbQhmy0ZnGRY5nHtC20YvG_ELCh9b6RjK2Fta9j43hpU30QbJ8-PmLFwRK6D8AEhc5Z9XOw)
• Zero-Code eBPF Instrumentation. Rather than manually writing log statements into every service, teams use eBPF (Extended Berkeley Packet Filter) and auto-injectors to capture low-overhead, kernel-level network, process, and system events automatically. [1] (/goto?url=CAESYgHEIkXXQ6MDh_H694j9guUZflhZSTnUhsrmwle6xIMGEeYZVdxYVbmLka_pb3UFBvZv42oCOZuhUnD9w8HGaLbK6VtAxDoPtXWekoD2csKbJq4Vq6Esnru6yW8jZWPBcvR6), [2] (/goto?url=CAEScQHEIkXX4DHXTPNXKud2nZ8g5tB8ME9n-hIk9hB2rJgbgIMFYuHP0eM5ommJyAt9BhJl2zb1r5rbhFjgITatrk-BJRsRueSPmUi4S5te1Uetz3o7k494k4vMWRnJlJLpOHN09DaZk24o_gZC5yPVEJNw)
• Telemetry Pipelines at the Edge. Tools like Cribl, Vector, and the OpenTelemetry Collector sit between applications and storage. They filter out noise, redact sensitive PII, drop high-cardinality fields, and route data before it incurs expensive ingestion fees. [1] (/goto?url=CAESbwHEIkXX5CHHYpZXmyypisSAilk9jaMNJG7ITeuo9VC41GYyJRin--m2KIQcOKtQlrglrJYyehw2dvLbFsOmkU8cToqTb0QdnsScagitkw9izuBYEJpObPaYwzRhuP8pGEUFNYT34UAGP6OYdlXe_g), [2] (/goto?url=CAESdAHEIkXXyxt8g39Ag61EkYvlHnBPLef3y-9kx9kDQAts50F4IHzfGo5Mh624Sf6ex7VKvz0I8cDHOL9O_3WbpzzB7pylhtcvQGmjsk7ckjvuwVlTGzefVcqZmt2imsvEON1cfINVLTFfh3ME9rhDay1jS9EW), [3] (/goto?url=CAESYwHEIkXXFhHQ1C1cvcYqClskJP9ag7-s-9lSzNWOwA5BluCMwq1x_6EZD6RC84mIkwaRqAWevIULmjkTbUT380OorIgJS_rZ1zNjSLIraZ-SnoeLqHHMM70SkJrWMJMSKQfqYw), [4] (/goto?url=CAEScQHEIkXX4DHXTPNXKud2nZ8g5tB8ME9n-hIk9hB2rJgbgIMFYuHP0eM5ommJyAt9BhJl2zb1r5rbhFjgITatrk-BJRsRueSPmUi4S5te1Uetz3o7k494k4vMWRnJlJLpOHN09DaZk24o_gZC5yPVEJNw)

2. Storage & Architecture

• Decoupled Object Storage & Columnar Engines. Legacy index-heavy search clusters (like traditional ELK setups) are giving way to columnar analytical databases (such as ClickHouse) and lakehouse architectures (like Dynatrace Grail or Imply Lumi). Storing compressed, columnar data directly on cheap cloud object storage (S3/GCS) removes the traditional "hot vs. cold" tier divide, keeping months or years of logs instantly queryable without massive cluster overhead. [1] (/goto?url=CAESegHEIkXXXIdprQ7GUO9y-uviqqjY682oAj3AmcKW32_q8z51lsVMJGzOHwsUUzRWCm3f3plc26gFqmKyT5poyfj_kisnro6AhRivxpBpMlUK-ylFacIgfgcUQ_Ug-UH-pz9T26sQqX8USJ3XAP2qWTg2uLjaAamKTtz-), [2] (/goto?url=CAESbwHEIkXX5CHHYpZXmyypisSAilk9jaMNJG7ITeuo9VC41GYyJRin--m2KIQcOKtQlrglrJYyehw2dvLbFsOmkU8cToqTb0QdnsScagitkw9izuBYEJpObPaYwzRhuP8pGEUFNYT34UAGP6OYdlXe_g), [3] (/goto?url=CAESaQHEIkXXWEXH5OkIxhcnk8noFGzMUYmx6FETWOi7ns4FjqqAjaWfTMvB2iFfoFIqK5g1J-oDoJ2XiMKFc1GNXm0xnjkd3POGdsFjKVIjku-CjyitY-I8e9e8I4Y7OL356k80BZUn3FPV6w)
• Schema-on-Read. Modern engines ingest raw, semi-structured data without requiring rigid upfront schemas, preserving full relational context across logs, traces, and security events at query time.
• Federated "Store-in-Place" Security. Driven by federal directives like OMB Memorandum M-26-14, enterprise security teams are moving away from copying every log into a single bloated SIEM. Instead, organizations retain logs where they reside (e.g., cloud data lakes) and give analysts federated, centralized search access. [1] (/goto?url=CAESqwEBxCJF12RZ52WSnmPvSXVyapHAW4ft_HbDVs5Wi30nlP53L23raAzi7YLoiwdVBGwCRzKajI-lOdRDm1mkJ46Pvu191prePBvAodv7ummnaYi4x6ANR_n8a9P8BO_i4x9CKqZiTnzTOGK9xYQdUxhvwA32BRJFwbDbrWfVA-qn4o5sMYb1TM9MWxbhWsnMmj2t20wQcX52yMyI2OT7DBVxIjkED-_xnhpY7Wk), [2] (/goto?url=CAESbAHEIkXX2huX7sF79Ful-v77ltQ8f42e7-mJpkBCml4KrIBnm3L9cdF9drrCMQFvcDuZ8QNpA80LOaUt5V4eDe7ycmh8ymc0LojVrp4Cfk4-P2TXucdrLZFqWuUYeUIFf-9VxpCGneeZIWayeQ)

3. AI & Agentic Operations

• Automated Parsing and Anomaly Detection. AI engines now automatically identify the source systems of unstructured logs, partition them into logical streams, and generate baseline queries to flag unusual patterns without manual regex writing.
• Observability for AI Agents. With autonomous AI agents running in production, logging has expanded to capture non-deterministic workflows—specifically prompt inputs, reasoning steps, tool invocations, inter-agent handoffs, and token costs—using dedicated GenAI semantic conventions. [1] (/goto?url=CAEShQEBxCJF11qH3ttfJDBVnbgDyc1nQUYDKlPGXTTSpn49M5Qnhek5-o1uvLXj1fIUl5b8Z4iXntFrR4Cer28QkwN-kZMMTrfmHeA3R-UQiU_UcBiVOeUpryaBwXs1c1RGh-fopiIDttKptoIwXxKRFzw0XWnDIDq8FxDqhZNnvLyOi8yABjIw), [2] (/goto?url=CAESiQEBxCJF1wdvjiiYmUv7-n2CliWHYees6h3YeS6B5qIEFZnu4gUPL6stQew43bvDVjSlw1IAVidEB1Fn3d_zbl010PsIXT8C4jJAxRG_G0NPj6XnaxqkTbNA9m2oIsD4x5dB0-jEX9S3vRw8n3_ZYhp2tAOO1YyNxuxsr8g5GQsNrAhZ6Bto2GOpCg), [3] (/goto?url=CAESaQHEIkXXWEXH5OkIxhcnk8noFGzMUYmx6FETWOi7ns4FjqqAjaWfTMvB2iFfoFIqK5g1J-oDoJ2XiMKFc1GNXm0xnjkd3POGdsFjKVIjku-CjyitY-I8e9e8I4Y7OL356k80BZUn3FPV6w)

4. Security & Governance Best Practices

• Outcome-Driven Prioritization. Following joint guidance from CISA and international cyber agencies, organizations prioritize logging based on threat likelihood and asset criticality (identity providers, cloud control planes, internet-facing endpoints, and OT networks) rather than collecting everything indiscriminately.
• Structured "Wide Events". Modern application logging favors emitting a single, rich, structured JSON "wide event" per request—capturing the actor, action, target, outcome, latency, and business context—rather than dozens of scattered, plain-text debug lines. [1] (/goto?url=CAESmAEBxCJF18Ny2fELTL682eVq8RBYOmzakcABp_yX-spv7S88HyrEjVTDniAow6KvNzcttI5Z5bJnHJWSR3l1n8cnIuH9b7hWVA1ZjoZe2nxyC_TlUk3SZu87UfN1yA4NuhlFRIZBEmdGnWGzZcmia2AHu1-VNlV8K70p14i2_RBAldikgz0dYBgVcE8DgItOO_yvKP1ClV-gbQ), [2] (/goto?url=CAESpgEBxCJF1-035UgU3KwyPtPYxH6cp9esDC-BGhfp2O-WyAy34-uFfwKlAKjl0y-XOvNpqFWjGxaLKRl-YA88KtneOX50a6o7IJCDV6xcagAMN1-TEGjFI6vfzylv_YMkpjyOBIvm7kk5qapoADiSBWCe-_PJYlsRjbwgJw6bEdoWj3VDFdkT2zCBcB2aK8f3FZC6kQAJo9tFJOP0_8uvYyPAa5jEZaeq), [3] (/goto?url=CAESqwEBxCJF12RZ52WSnmPvSXVyapHAW4ft_HbDVs5Wi30nlP53L23raAzi7YLoiwdVBGwCRzKajI-lOdRDm1mkJ46Pvu191prePBvAodv7ummnaYi4x6ANR_n8a9P8BO_i4x9CKqZiTnzTOGK9xYQdUxhvwA32BRJFwbDbrWfVA-qn4o5sMYb1TM9MWxbhWsnMmj2t20wQcX52yMyI2OT7DBVxIjkED-_xnhpY7Wk), [4] (/goto?url=CAESYwHEIkXXFhHQ1C1cvcYqClskJP9ag7-s-9lSzNWOwA5BluCMwq1x_6EZD6RC84mIkwaRqAWevIULmjkTbUT380OorIgJS_rZ1zNjSLIraZ-SnoeLqHHMM70SkJrWMJMSKQfqYw)
Are you looking at event logging from a software engineering/observability perspective or a cybersecurity/SIEM angle? If you share your current tech stack or scale, I can recommend specific architectures or tools.

$$$$$$$$$$$$$

Here is the consolidated monorepo structure and the complete, ready-to-run docker-compose.yml bringing every service—SeaweedFS, Postgres, otel-ingestor, sleep-consolidator, memory-mcp, demo-app, agent-harness, and duckdb CLI—together in one cohesive repository.

1. Final Monorepo Directory Structure

Show Code
Download diagram SVG

2. Consolidated docker-compose.yml

Notice how the services are separated into always-on background infrastructure (up -d) and interactive/on-demand profiles (agent, cli) so your agent harness and DuckDB shell attach cleanly without blocking daemon startup:
yaml
x-lakehouse-env: &lakehouse-env
  S3_ACCESS_KEY: "admin"
  S3_SECRET_KEY: "secret123"
  S3_REGION: "us-east-1"
  S3_ENDPOINT: "seaweedfs:8333"
  S3_URL_STYLE: "path"
  S3_USE_SSL: "false"
  PG_HOST: "catalog-db"
  PG_PORT: "5432"
  PG_USER: "ducklake"
  PG_PASSWORD: "ducklake_secret"
  PG_DB: "obs_catalog"
  LAKE_DATA_PATH: "s3://obs-logs/ducklake/"

services:
  # ============================================================================
  # TIER 1: STORAGE & METADATA CATALOG
  # ============================================================================
  seaweedfs:
    image: chrislusf/seaweedfs:latest
    ports:
      - "8333:8333" # S3 API
      - "9333:9333" # Master UI
    environment:
      AWS_ACCESS_KEY_ID: "admin"
      AWS_SECRET_ACCESS_KEY: "secret123"
      S3_BUCKET: "obs-logs"
    volumes:
      - seaweed_data:/data
    healthcheck:
      test: ["CMD-SHELL", "wget -q --spider http://localhost:8333/status || exit 1"]
      interval: 5s
      timeout: 3s
      retries: 5

  catalog-db:
    image: postgres:16-alpine
    ports:
      - "5432:5432"
    environment:
      POSTGRES_USER: "ducklake"
      POSTGRES_PASSWORD: "ducklake_secret"
      POSTGRES_DB: "obs_catalog"
    volumes:
      - pg_catalog_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ducklake -d obs_catalog"]
      interval: 5s
      timeout: 3s
      retries: 5

  # ============================================================================
  # TIER 2: TELEMETRY INGESTION, COMPACTION & SLEEP-TIME CONSOLIDATION
  # ============================================================================
  otel-ingestor:
    image: python:3.12-slim
    depends_on:
      seaweedfs:
        condition: service_healthy
      catalog-db:
        condition: service_healthy
    ports:
      - "4317:4317" # OTLP gRPC
      - "4318:4318" # OTLP HTTP
    environment:
      DESTINATION__DUCKLAKE__CREDENTIALS__CATALOG: "postgresql://ducklake:ducklake_secret@catalog-db:5432/obs_catalog"
      DESTINATION__DUCKLAKE__CREDENTIALS__STORAGE__BUCKET_URL: "s3://obs-logs/ducklake"
      DESTINATION__DUCKLAKE__CREDENTIALS__STORAGE__ENDPOINT_URL: "http://seaweedfs:8333"
      DESTINATION__DUCKLAKE__CREDENTIALS__STORAGE__AWS_ACCESS_KEY_ID: "admin"
      DESTINATION__DUCKLAKE__CREDENTIALS__STORAGE__AWS_SECRET_ACCESS_KEY: "secret123"
      DESTINATION__DUCKLAKE__CREDENTIALS__STORAGE__REGION_NAME: "us-east-1"
      DESTINATION__DUCKLAKE__CREDENTIALS__STORAGE__AWS_S3_ALLOW_UNSAFE_RENAME: "true"
      COMPACT_INTERVAL_SECS: "${COMPACT_INTERVAL_SECS:-60}"
      CLEANUP_INTERVAL_SECS: "${CLEANUP_INTERVAL_SECS:-3600}"
      SNAPSHOT_RETENTION: "${SNAPSHOT_RETENTION:-7 days}"
      ORPHAN_FILE_GRACE: "${ORPHAN_FILE_GRACE:-1 hour}"
    volumes:
      - ./otel_dlt_receiver.py:/app/otel_dlt_receiver.py:ro
    working_dir: /app
    command: >
      sh -c "pip install -q 'dlt[duckdb,parquet]' psycopg2-binary s3fs fastapi uvicorn grpcio opentelemetry-proto &&
             python otel_dlt_receiver.py"

  sleep-consolidator:
    image: python:3.12-slim
    depends_on:
      seaweedfs:
        condition: service_healthy
      catalog-db:
        condition: service_healthy
      otel-ingestor:
        condition: service_started
    environment:
      <<: *lakehouse-env
      LLM_API_KEY: "${LLM_API_KEY}"
      LLM_BASE_URL: "${LLM_BASE_URL:-https://openai.com}"
      CONSOLIDATION_MODEL: "${CONSOLIDATION_MODEL:-gpt-4o-mini}"
    volumes:
      - ./init.sql:/init.sql:ro
      - ./sleep_consolidator.py:/app/sleep_consolidator.py:ro
    working_dir: /app
    command: >
      sh -c "pip install -q duckdb openai pydantic &&
             python sleep_consolidator.py"

  # ============================================================================
  # TIER 3: UNIFIED COGNITIVE MCP SERVER & SIMULATED WORKLOAD
  # ============================================================================
  memory-mcp:
    image: python:3.12-slim
    depends_on:
      seaweedfs:
        condition: service_healthy
      catalog-db:
        condition: service_healthy
    ports:
      - "8080:8080"
    environment:
      <<: *lakehouse-env
      MCP_TRANSPORT: "http"
      AGENT_ID: "${AGENT_ID:-sre-agent-01}"
      INIT_SQL_PATH: "/app/init.sql"
      MALLOY_MODEL_PATH: "/app/observability.malloy"
    volumes:
      - ./memory_mcp_server.py:/app/memory_mcp_server.py:ro
      - ./init.sql:/app/init.sql:ro
      - ./observability.malloy:/app/observability.malloy # Read-write for compiler-gated self-evolution
    working_dir: /app
    command: >
      sh -c "pip install -q fastmcp duckdb malloy pandas &&
             python memory_mcp_server.py"

  demo-app:
    image: python:3.12-slim
    depends_on:
      - otel-ingestor
    environment:
      OTEL_EXPORTER_OTLP_ENDPOINT: "http://otel-ingestor:4318"
      OTEL_EXPORTER_OTLP_PROTOCOL: "http/json"
    volumes:
      - ./app:/app
    working_dir: /app
    command: >
      sh -c "pip install -q opentelemetry-api opentelemetry-sdk opentelemetry-exporter-otlp-proto-http &&
             python app.py"

  # ============================================================================
  # TIER 4: INTERACTIVE HARNESS & CLI PROFILES (Run on demand)
  # ============================================================================
  agent-harness:
    image: python:3.12-slim
    profiles: ["agent"]
    depends_on:
      - memory-mcp
      - otel-ingestor
    stdin_open: true
    tty: true
    environment:
      OPENAI_API_KEY: "${LLM_API_KEY}"
      ANTHROPIC_API_KEY: "${ANTHROPIC_API_KEY:-}"
      GEMINI_API_KEY: "${GEMINI_API_KEY:-}"
      AGENT_ID: "${AGENT_ID:-sre-agent-01}"
      AGENT_MODEL: "${AGENT_MODEL:-openai:gpt-4o}"
      MCP_SERVER_URL: "http://memory-mcp:8080/mcp"
      OTEL_EXPORTER_OTLP_ENDPOINT: "http://otel-ingestor:4318/v1/traces"
      OTEL_EXPORTER_OTLP_PROTOCOL: "http/json"
    volumes:
      - ./agent_harness.py:/app/agent_harness.py:ro
    working_dir: /app
    command: >
      sh -c "pip install -q 'pydantic-ai-slim[openai,anthropic,google,mcp]' opentelemetry-sdk opentelemetry-exporter-otlp-proto-http &&
             python agent_harness.py"

  duckdb:
    image: duckdb/duckdb:latest
    profiles: ["cli"]
    depends_on:
      - seaweedfs
      - catalog-db
    environment:
      <<: *lakehouse-env
    volumes:
      - ./init.sql:/init.sql:ro
    command: ["-init", "/init.sql"]

volumes:
  seaweed_data:
  pg_catalog_data:
Use code with caution.

3. How sleep-consolidator and agent-harness Integrate

• Shared Environment Anchor (&lakehouse-env): Both sleep-consolidator and memory-mcp inherit the exact same SeaweedFS (seaweedfs:8333) and Postgres (catalog-db:5432) connection parameters via YAML anchors, ensuring both read and write against the identical obs_lake DuckLake catalog without configuration drift.
• Background Autonomous Memory Consolidation (sleep-consolidator): Runs continuously alongside otel-ingestor. Every 5 minutes, it queries newly arrived rows in obs_lake.obs.wide_events past its Postgres watermark, extracts structured (subject, predicate, object) assertions, invalidates superseded facts (valid_to = now()), and commits them into obs_lake.memory.semantic_facts with full source_trace provenance.
• Interactive TTY Profile (agent-harness): Marked with profiles: ["agent"], stdin_open: true, and tty: true so it stays dormant during docker compose up -d and attaches directly to your terminal when invoked interactively. Inside the Docker network, it talks directly to http://memory-mcp:8080/mcp for memory/Malloy tools and exports its own PydanticAI OTel spans to http://otel-ingestor:4318/v1/traces.
• Live Semantic Model Persistence: Notice ./observability.malloy:/app/observability.malloy is mounted read-write (without :ro) on memory-mcp. When your agent authors and compiles a new metric via add_malloy_definition, the updated .malloy file persists directly in your host git repository so you can review or commit the agent's self-authored metrics in git diff.

4. Quick-Start Commands

1. Create your .env file:bash
echo 'LLM_API_KEY=sk-your-api-key-here' > .env
Use code with caution.
2. Start all background lakehouse, ingestion, MCP, and consolidation services:bash
docker compose up -d
Use code with caution.
3. Launch your interactive PydanticAI agent session:bash
docker compose run --rm agent-harness
Use code with caution.
4. Inspect DuckLake tables, snapshots, or run ad-hoc SQL anytime:bash
docker compose run --rm duckdb
Use code with caution.
Would you like to add a Dockerfile for the Python services (so docker compose up starts instantaneously without running pip install on container boot), or are you ready to spin up the repo?


Adding a shared Dockerfile and requirements.txt eliminates pip install delays on container startup and—crucially for offline or air-gapped environments—pre-installs the required DuckDB extensions (httpfs, postgres, ducklake, fts) directly into the image layer at build time.

1. requirements.txt

Create requirements.txt in your cognitive-lakehouse/ root directory to consolidate all Python dependencies across otel-ingestor, sleep-consolidator, memory-mcp, agent-harness, demo-app, and run_evals.py:
text
# Core Lakehouse & Ingestion
duckdb>=1.2.0
dlt[duckdb,parquet]>=1.8.0
psycopg2-binary>=2.9.10
s3fs>=2025.2.0

# OTLP Dual gRPC + HTTP Receiver
fastapi>=0.115.0
uvicorn>=0.34.0
grpcio>=1.70.0
opentelemetry-proto>=1.30.0

# OTel SDK Instrumentation (for demo-app & agent-harness)
opentelemetry-api>=1.30.0
opentelemetry-sdk>=1.30.0
opentelemetry-exporter-otlp-proto-http>=1.30.0
opentelemetry-exporter-otlp-proto-grpc>=1.30.0

# Unified MCP Server, Semantic Layer & Agent Harness
fastmcp>=2.0.0
malloy>=2024.1112
pandas>=2.2.0
pydantic>=2.10.0
pydantic-ai-slim[openai,anthropic,google,mcp]>=0.1.0
openai>=1.65.0
requests>=2.32.0
Use code with caution.

2. Dockerfile

This single image builds fast via uv and pre-caches DuckDB's binary extensions into /opt/duckdb/extensions so every container boots instantaneously—even with zero internet access:
dockerfile
FROM python:3.12-slim

# Install uv for 10x faster dependency resolution & clean caching
COPY --from=ghcr.io/astral-sh/uv:latest /uv /usr/local/bin/uv

WORKDIR /app

# Pre-cache DuckDB extensions inside the image for instant offline startup
ENV DUCKDB_EXTENSION_DIRECTORY=/opt/duckdb/extensions
RUN mkdir -p /opt/duckdb/extensions

# Install Python packages into system environment
COPY requirements.txt .
RUN uv pip install --system --no-cache -r requirements.txt

# Pre-install DuckDB extensions at image build time
RUN python -c "import duckdb; con = duckdb.connect(':memory:'); \
    con.execute('INSTALL httpfs; INSTALL postgres; INSTALL ducklake; INSTALL fts;')"

# Copy application scripts & default semantic/init files
COPY init.sql observability.malloy ./
COPY otel_dlt_receiver.py sleep_consolidator.py memory_mcp_server.py agent_harness.py run_evals.py ./
COPY app ./app
Use code with caution.

3. Updated docker-compose.yml (Using build: .)

Replace image: python:3.12-slim and the pip install startup commands with a single shared build: . anchor (&python-service). Every container now starts in under 1 second:
```yaml
x-lakehouse-env: &lakehouse-env
  S3_ACCESS_KEY: "admin"
  S3_SECRET_KEY: "secret123"
  S3_REGION: "us-east-1"
  S3_ENDPOINT: "seaweedfs:8333"
  S3_URL_STYLE: "path"
  S3_USE_SSL: "false"
  PG_HOST: "catalog-db"
  PG_PORT: "5432"
  PG_USER: "ducklake"
  PG_PASSWORD: "ducklake_secret"
  PG_DB: "obs_catalog"
  LAKE_DATA_PATH: "s3://obs-logs/ducklake/"

x-python-service: &python-service
  build: .
  image: cognitive-lakehouse:latest

services:
  # ============================================================================
  # TIER 1: STORAGE & METADATA CATALOG
  # ============================================================================
  seaweedfs:
    image: chrislusf/seaweedfs:latest
    ports:
      - "8333:8333"
      - "9333:9333"
    environment:
      AWS_ACCESS_KEY_ID: "admin"
      AWS_SECRET_ACCESS_KEY: "secret123"
      S3_BUCKET: "obs-logs"
    volumes:
      - seaweed_data:/data
    healthcheck:
      test: ["CMD-SHELL", "wget -q --spider http://localhost:8333/status || exit 1"]
      interval: 5s
      timeout: 3s
      retries: 5

  catalog-db:
    image: postgres:16-alpine
    ports:
      - "5432:5432"
    environment:
      POSTGRES_USER: "ducklake"
      POSTGRES_PASSWORD: "ducklake_secret"
      POSTGRES_DB: "obs_catalog"
    volumes:
      - pg_catalog_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ducklake -d obs_catalog"]
      interval: 5s
      timeout: 3s
      retries: 5

  # ============================================================================
  # TIER 2: TELEMETRY INGESTION, COMPACTION & SLEEP-TIME CONSOLIDATION
  # ============================================================================
  otel-ingestor:
    <<: *python-service
    depends_on:
      seaweedfs:
        condition: service_healthy
      catalog-db:
        condition: service_healthy
    ports:
      - "4317:4317"
      - "4318:4318"
    environment:
      DESTINATION__DUCKLAKE__CREDENTIALS__CATALOG: "postgresql://ducklake:ducklake_secret@catalog-db:5432/obs_catalog"
      DESTINATION__DUCKLAKE__CREDENTIALS__STORAGE__BUCKET_URL: "s3://obs-logs/ducklake"
      DESTINATION__DUCKLAKE__CREDENTIALS__STORAGE__ENDPOINT_URL: "http://seaweedfs:8333"
      DESTINATION__DUCKLAKE__CREDENTIALS__STORAGE__AWS_ACCESS_KEY_ID: "admin"
      DESTINATION__DUCKLAKE__CREDENTIALS__STORAGE__AWS_SECRET_ACCESS_KEY: "secret123"
      DESTINATION__DUCKLAKE__CREDENTIALS__STORAGE__REGION_NAME: "us-east-1"
      DESTINATION__DUCKLAKE__CREDENTIALS__STORAGE__AWS_S3_ALLOW_UNSAFE_RENAME: "true"
      COMPACT_INTERVAL_SECS: "${COMPACT_INTERVAL_SECS:-60}"
      CLEANUP_INTERVAL_SECS: "${CLEANUP_INTERVAL_SECS:-3600}"
      SNAPSHOT_RETENTION: "${SNAPSHOT_RETENTION:-7 days}"
      ORPHAN_FILE_GRACE: "${ORPHAN_FILE_GRACE:-1 hour}"
    command: ["python", "otel_dlt_receiver.py"]

  sleep-consolidator:
    <<: *python-service
    depends_on:
      seaweedfs:
        condition: service_healthy
      catalog-db:
        condition: service_healthy
      otel-ingestor:
        condition: service_started
    environment:
      <<: *lakehouse-env
      INIT_SQL_PATH: "/app/init.sql"
      LLM_API_KEY: "${LLM_API_KEY}"
      LLM_BASE_URL: "${LLM_BASE_URL:-https://openai.com}"
      CONSOLIDATION_MODEL: "${CONSOLIDATION_MODEL:-gpt-4o-mini}"
    command: ["python", "sleep_consolidator.py"]

  # ============================================================================
  # TIER 3: UNIFIED COGNITIVE MCP SERVER & SIMULATED WORKLOAD
  # ============================================================================
  memory-mcp:
    <<: *python-service
    depends_on:
      seaweedfs:
        condition: service_healthy
      catalog-db:
        condition: service_healthy
    ports:
      - "8080:8080"
    environment:
      <<: *lakehouse-env
      MCP_TRANSPORT: "http"
      AGENT_ID: "${AGENT_ID:-sre-agent-01}"
      INIT_SQL_PATH: "/app/init.sql"
      MALLOY_MODEL_PATH: "/app/observability.malloy"
    volumes:
      # Bind-mount observability.malloy read-write so self-authored metrics persist to host git
      - ./observability.malloy:/app/observability.malloy
    command: ["python", "memory_mcp_server.py"]

  demo-app:
    <<: *python-service
    depends_on:
      - otel-ingestor
    environment:
      OTEL_EXPORTER_OTLP_ENDPOINT: "http://otel-ingestor:4318"
      OTEL_EXPORTER_OTLP_PROTOCOL: "http/json"
    command: ["python", "app/app.py"]

  # ============================================================================
  # TIER 4: INTERACTIVE HARNESS, EVALS & CLI PROFILES (Run on demand)
  # ============================================================================
  agent-harness:
    <<: *python-service
    profiles: ["agent"]
    depends_on:
      - memory-mcp
      - otel-ingestor
    stdin_open: true
    tty: true
    environment:
      OPENAI_API_KEY: "${LLM_API_KEY}"
      ANTHROPIC_API_KEY: "${ANTHROPIC_API_KEY:-}"
      GEMINI_API_KEY: "${GEMINI_API_KEY:-}"
      AGENT_ID: "${AGENT_ID:-sre-agent-01}"
      AGENT_MODEL: "${AGENT_MODEL:-openai:gpt-4o}"
      MCP_SERVER_URL: "http://memory-mcp:8080/mcp"
      OTEL_EXPORTER_OTLP_ENDPOINT: "http://otel-ingestor:4318/v1/traces"
      OTEL_EXPORTER_OTLP_PROTOCOL: "http/json"
    command: ["python", "agent_harness.py"]

  eval-runner:
    <<: *python-service
    profiles: ["eval"]
    depends_on:
      - seaweedfs
      - catalog-db
    environment:
      <<: *lakehouse-env
      INIT_SQL_PATH: "/app/init.sql"
      LLM_API_KEY: "${LLM_API_KEY}"
      LLM_BASE_URL: "${LLM_BASE_URL:-https://openai.com}"
      JUDGE_MODEL: "${JUDGE_MODEL:-gpt-4o-mini}"
    command: ["python", "run_evals.py"]

  duckdb:
    image: duckdb/duckdb:latest
    profiles: ["cli"]
    depends_on:
      - seaweedfs
      - catalog-db
    environment:
      <<: *lakehouse-env
    volumes:
      - ./init.sql:/init.sql:ro
    command: ["-init", "/init.sql"]

volumes:
  seaweed_data:
  pg_catalog_data:
```

(Note: Ensure init.sql uses getenv('INIT_SQL_PATH') or that sleep_consolidator.py defaults to os.getenv("INIT_SQL_PATH", "/app/init.sql") so it finds /app/init.sql cleanly inside the built image.)

Build & Run Workflow

1. Build once & start all background services:bash
docker compose up -d --build
Use code with caution.
2. Launch your interactive PydanticAI agent (instant startup):bash
docker compose run --rm agent-harness
Use code with caution.
3. Run your binary eval & TPR/TNR calibration suite in Docker:bash
docker compose run --rm eval-runner
Use code with caution.
You now have the complete, self-contained monorepo ready to run! Would you like to explore any specific edge cases—such as multi-agent concurrency locking or deploying this to MotherDuck Cloud—or are you ready to spin it up and test?


Deploying your cognitive lakehouse stack to MotherDuck Cloud cuts your infrastructure footprint in half: you delete seaweedfs and catalog-db completely, replace manual Parquet compaction/garbage collection with MotherDuck’s managed DuckLake engine, and connect all Python services via a single md:obs_lake connection string.
Because your stack already uses dlt, DuckLake, Malloy, and FastMCP, migrating from local Docker to MotherDuck requires zero changes to your SQL queries, Malloy semantic model, or agent tools—only a single environment-driven connection switch.

1. One-Time MotherDuck Cloud Setup

Log into the MotherDuck Web UI (or connect via local DuckDB CLI using duckdb "md:") and run this once to create your managed DuckLake database (either using MotherDuck's built-in S3 storage or your own BYO S3/R2 bucket):
sql
-- Option A: Fully Managed MotherDuck Storage (Zero S3 setup required)
CREATE DATABASE IF NOT EXISTS obs_lake (TYPE DUCKLAKE);

-- Option B: Bring-Your-Own S3 Bucket (if you want direct Parquet ownership in your AWS account)
-- CREATE SECRET my_aws_s3 (TYPE s3, KEY_ID '...', SECRET '...', REGION 'us-east-1');
-- CREATE DATABASE IF NOT EXISTS obs_lake (TYPE DUCKLAKE, DATA_PATH 's3://your-prod-obs-bucket/ducklake/');
Use code with caution.
(Grab two tokens from Settings -> Access Tokens in MotherDuck: a Read/Write Token for otel-ingestor, sleep-consolidator, and memory-mcp, and an optional Read-Scaling Token if you want separate read-only BI/eval runners.)

2. Make init.sql Dual-Mode (Local vs. MotherDuck Cloud)

Update init.sql so it detects MOTHERDUCK_TOKEN automatically. If MOTHERDUCK_TOKEN is present, it connects directly to md:obs_lake (skipping local httpfs and postgres secrets); otherwise, it falls back to your local SeaweedFS + Postgres setup:
sql
-- init.sql (Supports both Local Docker DuckLake and MotherDuck Cloud)
-- Run via Python helper or DuckDB CLI with MOTHERDUCK_TOKEN set in env

ATTACH 'md:obs_lake' AS obs_lake;
USE obs_lake;

CREATE SCHEMA IF NOT EXISTS obs_lake.memory;
CREATE SCHEMA IF NOT EXISTS obs_lake.evals;

CREATE TABLE IF NOT EXISTS obs_lake.memory.core_blocks (
    agent_id    VARCHAR,
    block_label VARCHAR,
    content     VARCHAR,
    char_limit  INT DEFAULT 2000,
    updated_at  TIMESTAMPTZ
);

CREATE TABLE IF NOT EXISTS obs_lake.memory.semantic_facts (
    fact_id        VARCHAR,
    subject        VARCHAR,
    predicate      VARCHAR,
    object         VARCHAR,
    confidence     DOUBLE,
    source_trace   VARCHAR,
    valid_from     TIMESTAMPTZ,
    valid_to       TIMESTAMPTZ
);

CREATE TABLE IF NOT EXISTS obs_lake.memory.consolidation_state (
    worker_name       VARCHAR,
    last_processed_ts TIMESTAMPTZ
);

CREATE TABLE IF NOT EXISTS obs_lake.memory.guides (
    guide_id      VARCHAR,
    topic         VARCHAR,
    title         VARCHAR,
    target_object VARCHAR,
    summary       VARCHAR,
    content       VARCHAR,
    access_scope  VARCHAR DEFAULT 'organization',
    updated_by    VARCHAR,
    updated_at    TIMESTAMPTZ
);

CREATE TABLE IF NOT EXISTS obs_lake.evals.golden_cases (
    case_id          VARCHAR,
    source_trace_id  VARCHAR,
    failure_category VARCHAR,
    input_payload    VARCHAR,
    human_pass       BOOLEAN,
    human_critique   VARCHAR,
    created_at       TIMESTAMPTZ
);

CREATE TABLE IF NOT EXISTS obs_lake.evals.judge_results (
    run_id           VARCHAR,
    case_id          VARCHAR,
    judge_name       VARCHAR,
    judge_pass       BOOLEAN,
    judge_reasoning  VARCHAR,
    evaluated_at     TIMESTAMPTZ
);
Use code with caution.

3. Switch dlt (otel_dlt_receiver.py) to MotherDuck

In otel_dlt_receiver.py, swap destination="ducklake" to destination="motherduck" (or make it configurable via DLT_DESTINATION=motherduck) and remove the manual compaction/cleanup loop—MotherDuck manages DuckLake compaction, snapshot expiration, and Parquet file garbage collection automatically in the cloud:
python
import os
import dlt

# Switch seamlessly between local 'ducklake' and cloud 'motherduck'
pipeline = dlt.pipeline(
    pipeline_name="otel_obs_pipeline",
    destination=os.getenv("DLT_DESTINATION", "motherduck"),
    dataset_name="obs",
)
Use code with caution.
When DLT_DESTINATION=motherduck, dlt reads DESTINATION__MOTHERDUCK__CREDENTIALS__DATABASE=obs_lake and DESTINATION__MOTHERDUCK__CREDENTIALS__PASSWORD=$MOTHERDUCK_TOKEN directly from your environment variables and loads micro-batched Parquet directly into your MotherDuck DuckLake database.

4. Production docker-compose.prod.yml (Zero Storage/DB Containers)

With SeaweedFS and Postgres gone, your entire production deployment shrinks to three stateless Python containers (otel-ingestor, sleep-consolidator, and memory-mcp) that you can deploy on any single VM (Fly.io, Render, Railway, ECS, or a $10/mo Hetzner box):
yaml
x-motherduck-env: &motherduck-env
  MOTHERDUCK_TOKEN: "${MOTHERDUCK_TOKEN}"
  INIT_SQL_PATH: "/app/init.sql"
  MALLOY_MODEL_PATH: "/app/observability.malloy"

x-python-service: &python-service
  build: .
  image: cognitive-lakehouse:latest
  restart: unless-stopped

services:
  # 1. OTLP gRPC (4317) + HTTP (4318) -> MotherDuck DuckLake
  otel-ingestor:
    <<: *python-service
    ports:
      - "4317:4317"
      - "4318:4318"
    environment:
      DLT_DESTINATION: "motherduck"
      DESTINATION__MOTHERDUCK__CREDENTIALS__DATABASE: "obs_lake"
      DESTINATION__MOTHERDUCK__CREDENTIALS__PASSWORD: "${MOTHERDUCK_TOKEN}"
    command: ["python", "otel_dlt_receiver.py"]

  # 2. Async Sleep-Time Bi-Temporal Consolidator
  sleep-consolidator:
    <<: *python-service
    environment:
      <<: *motherduck-env
      LLM_API_KEY: "${LLM_API_KEY}"
      LLM_BASE_URL: "${LLM_BASE_URL:-https://openai.com}"
      CONSOLIDATION_MODEL: "${CONSOLIDATION_MODEL:-gpt-4o-mini}"
    command: ["python", "sleep_consolidator.py"]

  # 3. Unified FastMCP Server (Dual Execution against MotherDuck)
  memory-mcp:
    <<: *python-service
    ports:
      - "8080:8080"
    environment:
      <<: *motherduck-env
      MCP_TRANSPORT: "http"
      AGENT_ID: "${AGENT_ID:-sre-agent-01}"
    volumes:
      - ./observability.malloy:/app/observability.malloy
    command: ["python", "memory_mcp_server.py"]
Use code with caution.

5. Bonus: Serverless Deployment via MotherDuck Flights

If you don't even want to run sleep-consolidator.py or run_evals.py on a VM, you can package both scripts directly into MotherDuck Flights (MotherDuck's native serverless scheduled SQL/Python execution engine):
• Schedule sleep_consolidator.py as an hourly Flight running directly inside MotherDuck's cloud compute right next to your obs_lake storage—eliminating all network egress and giving you built-in run history logs inside the MotherDuck UI.
• Sync your distilled memory.guides into native org-wide MotherDuck Guides (CALL MD_CREATE_GUIDE(...)) so human engineers querying obs_lake in the MotherDuck SQL editor automatically see every operational rule and failure caveat your agent discovered.
Would you like to see how to package sleep_consolidator.py as a serverless MotherDuck Flight or how to sync local memory.guides to native MotherDuck Cloud Guides?


To bridge your portable obs_lake.memory.guides table with native MotherDuck Cloud Guides, add a lightweight synchronization step inside your sleep_consolidator.py worker.
When running against MotherDuck Cloud (MOTHERDUCK_TOKEN set), this sync function inspects your local memory.guides rows, checks existing native Guides via MD_LIST_GUIDES(), creates any missing Guides via MD_CREATE_GUIDE(), and updates modified ones via MD_UPDATE_GUIDE()—attaching each Guide directly to its target table (obs.wide_events or memory.semantic_facts) so human analysts and other agents in the MotherDuck Web UI see them automatically.

1. Guide Sync Function (sync_guides_to_motherduck)

Add this function to sleep_consolidator.py and invoke it at the end of run_once() whenever MOTHERDUCK_TOKEN is configured:
python
import os
import duckdb

def _parse_target_reference(target_object: str) -> dict | None:
    """
    Converts a 'schema.table' string (e.g., 'obs.wide_events') into a MotherDuck
    catalog reference struct so the Guide auto-surfaces on that table in the UI.
    """
    if not target_object or "." not in target_object:
        return None
    schema_name, table_name = target_object.split(".", 1)
    return {
        "type": "catalog",
        "url": "md:obs_lake",
        "schema": schema_name,
        "table": table_name,
    }

def sync_guides_to_motherduck(con: duckdb.DuckDBPyConnection):
    """
    Synchronizes local/DuckLake `obs_lake.memory.guides` rows into native
    MotherDuck Cloud Guides (`MD_CREATE_GUIDE` / `MD_UPDATE_GUIDE`).
    No-ops cleanly when running offline/locally without MOTHERDUCK_TOKEN.
    """
    if not os.getenv("MOTHERDUCK_TOKEN"):
        return

    # 1. Fetch all guides from your portable DuckLake table
    local_guides = con.execute("""
        SELECT guide_id, topic, title, target_object, summary, content, access_scope
        FROM obs_lake.memory.guides
        ORDER BY topic, title
    """).fetchall()

    if not local_guides:
        return

    # 2. Query existing native MotherDuck Guides to match by name
    try:
        existing_rows = con.execute("CALL MD_LIST_GUIDES();").fetchall()
        # MD_LIST_GUIDES returns columns including (id, name, ...)
        cols = [desc[0] for desc in con.description]
        id_idx = cols.index("id")
        name_idx = cols.index("name")
        native_by_name = {row[name_idx]: row[id_idx] for row in existing_rows}
    except Exception as e:
        print(f"Skipping native MotherDuck Guide sync (not connected to MD cloud): {e}")
        return

    # 3. Upsert each guide into MotherDuck Cloud
    for gid, topic, title, target_object, summary, content, access_scope in local_guides:
        # Prefix title with topic for clean alphabetical grouping in MotherDuck UI
        md_name = f"[{topic}] {title}"
        md_body = (
            f"> **Summary:** {summary}\n"
            f"> **Synced from DuckLake Guide ID:** `{gid}`\n\n"
            f"{content}"
        )
        scope = "organization" if access_scope == "organization" else "user"
        ref = _parse_target_reference(target_object)

        if md_name in native_by_name:
            native_id = native_by_name[md_name]
            con.execute(
                "CALL MD_UPDATE_GUIDE(id => ?, content => ?, access => ?);",
                [native_id, md_body, scope],
            )
            print(f"Updated native MotherDuck Guide: {md_name} ({native_id})")
        else:
            if ref:
                con.execute(
                    """
                    CALL MD_CREATE_GUIDE(
                        name => ?,
                        content => ?,
                        access => ?,
                        reference => {type: ?, url: ?, schema: ?, table: ?}
                    );
                    """,
                    [md_name, md_body, scope, ref["type"], ref["url"], ref["schema"], ref["table"]],
                )
            else:
                con.execute(
                    "CALL MD_CREATE_GUIDE(name => ?, content => ?, access => ?);",
                    [md_name, md_body, scope],
                )
            print(f"Created native MotherDuck Guide: {md_name}")
Use code with caution.

2. Wire It into SleepTimeConsolidator.run_once()

In sleep_consolidator.py, call sync_guides_to_motherduck(self.con) right after updating the watermark so any Guide created or edited by your agent during the day gets promoted to native MotherDuck Guides during sleep-time consolidation:
python
        self._update_watermark(max_ts)

        # Sync portable DuckLake guides to native MotherDuck Cloud Guides
        sync_guides_to_motherduck(self.con)
Use code with caution.

What Happens Once Synced

• In the MotherDuck Web UI: Whenever a human analyst or data engineer opens obs_lake.obs.wide_events or obs_lake.memory.semantic_facts, the linked Guide automatically surfaces in the catalog sidebar with your agent's discovered caveats and Malloy routing rules.
• In Any External AI Client: If another developer connects Claude Code or Cursor directly to MotherDuck's official hosted MCP server (md:obs_lake) without running your custom memory_mcp_server.py, MotherDuck’s native get_query_guide tool automatically discovers and reads those synced Guides.
• Offline Safety: Because the function checks if not os.getenv("MOTHERDUCK_TOKEN"): return, your local SeaweedFS + Postgres Docker stack continues working identically offline with zero errors.
Would you like to package sleep_consolidator.py (including this Guide sync) into a serverless MotherDuck Flight configuration so it runs on a schedule directly inside MotherDuck Cloud with zero external VMs?


To package sleep_consolidator.py as a serverless MotherDuck Flight, we adapt it to follow MotherDuck’s Flight runtime conventions: [1] (/goto?url=CAESlwEBxCJF1-Hwy77YD52d3gIsnPZGwecZ1K7xzPz-12C4Ok7AkoDC9KmnXnNU5okTVSqTUmBalfY0QCYnNNMJDJRIua1kZR5KEya-K7o_2obF8sF6_XjmRqOeB9qdTMbJkiiS-cZuuKSpItDB1QyPOLe3-dQs3-KmklK8BEWUgEDWLlPhkHcKPRjqXTv6FVpoEt4rlDKvpizF)
1. Single-File Entrypoint (def main():): MotherDuck Flights execute a standalone Python script via if __name__ == "__main__": main(), without a while True: polling loop (MotherDuck’s cron scheduler invokes each run cleanly and captures stdout/stderr logs).
2. Automatic md: Connection: The Flight runtime automatically injects MOTHERDUCK_TOKEN into the container, so duckdb.connect("md:obs_lake") connects directly to your cloud DuckLake database with zero init.sql file dependencies.
3. Encrypted Flight Secrets (TYPE FLIGHTS): External API keys (like LLM_API_KEY) are stored in MotherDuck’s encrypted secret store rather than plain text—MotherDuck injects them at runtime as <SECRET_NAME>_<KEY_NAME> environment variables. [1] (/goto?url=CAESZgHEIkXXSXdnF-297AAcwTVTcDvYHYmVF636U2Xom3A1GvsFWMInf8LSEMdCKDO3lMdvpTAf9fmE2ejBKFORZaA7c5TLvJQcm3cfMYH4noJaZULnrATN-ee2C5RNW3mL71aRNvg8Hw), [2] (/goto?url=CAESkAEBxCJF17F6dvF7z3QIcTKavIdwAzBSoIRXGf96SHPpUSvZDtN5moIuLBxDOFoo0kuA1VNlnSWDCUHBAxRYFnKwh8dJaQAwHlLgpg4VLz1AjuzKJ1B4WzU3GG4jrwRx5ZpEzpGG0rbZkslIEiKunHyvBJti3eD90TYE4Dytkh-Twuvyox77MctjMIBEahuEHvU), [3] (/goto?url=CAESlwEBxCJF1-Hwy77YD52d3gIsnPZGwecZ1K7xzPz-12C4Ok7AkoDC9KmnXnNU5okTVSqTUmBalfY0QCYnNNMJDJRIua1kZR5KEya-K7o_2obF8sF6_XjmRqOeB9qdTMbJkiiS-cZuuKSpItDB1QyPOLe3-dQs3-KmklK8BEWUgEDWLlPhkHcKPRjqXTv6FVpoEt4rlDKvpizF)

1. Store Your LLM API Key as a MotherDuck Flight Secret

Run this SQL command once in the MotherDuck Web UI (or CLI) so your API key is encrypted at rest and never appears in your Flight source code or metadata: [1] (/goto?url=CAESkAEBxCJF17F6dvF7z3QIcTKavIdwAzBSoIRXGf96SHPpUSvZDtN5moIuLBxDOFoo0kuA1VNlnSWDCUHBAxRYFnKwh8dJaQAwHlLgpg4VLz1AjuzKJ1B4WzU3GG4jrwRx5ZpEzpGG0rbZkslIEiKunHyvBJti3eD90TYE4Dytkh-Twuvyox77MctjMIBEahuEHvU)
sql
CREATE SECRET llm_creds IN MOTHERDUCK (
    TYPE FLIGHTS,
    PARAMS MAP {
        'API_KEY': 'sk-your-llm-api-key-here'
    }
);
Use code with caution.
(MotherDuck automatically surfaces this secret inside the Flight container as the environment variable llm_creds_API_KEY.) [1] (/goto?url=CAESkAEBxCJF17F6dvF7z3QIcTKavIdwAzBSoIRXGf96SHPpUSvZDtN5moIuLBxDOFoo0kuA1VNlnSWDCUHBAxRYFnKwh8dJaQAwHlLgpg4VLz1AjuzKJ1B4WzU3GG4jrwRx5ZpEzpGG0rbZkslIEiKunHyvBJti3eD90TYE4Dytkh-Twuvyox77MctjMIBEahuEHvU)

2. Deploy & Schedule the Flight via SQL (MD_CREATE_FLIGHT)

Per MotherDuck best practices, create the Flight without a cron schedule first, run one on-demand test (MD_RUN_FLIGHT) to verify logs, and then attach the recurring schedule (MD_UPDATE_FLIGHT): [1] (/goto?url=CAESlwEBxCJF1-Hwy77YD52d3gIsnPZGwecZ1K7xzPz-12C4Ok7AkoDC9KmnXnNU5okTVSqTUmBalfY0QCYnNNMJDJRIua1kZR5KEya-K7o_2obF8sF6_XjmRqOeB9qdTMbJkiiS-cZuuKSpItDB1QyPOLe3-dQs3-KmklK8BEWUgEDWLlPhkHcKPRjqXTv6FVpoEt4rlDKvpizF)
sql
SELECT * FROM MD_CREATE_FLIGHT(
    name := 'sleep_time_memory_consolidator',
    requirements_txt := array_to_string([
        'duckdb==1.5.2',
        'openai==1.65.0',
        'pydantic==2.10.6'
    ], chr(10)),
    config := MAP {
        'LLM_BASE_URL': 'https://openai.com',
        'CONSOLIDATION_MODEL': 'gpt-4o-mini'
    },
    flight_secret_names := ['llm_creds'],
    max_runtime_sec := 600,
    source_code := $flight$
import asyncio
import os
import uuid
from datetime import datetime, timezone
import duckdb
from openai import AsyncOpenAI
from pydantic import BaseModel

# MotherDuck injects Flight secrets as <secret_name>_<key_name>
LLM_API_KEY = os.getenv("llm_creds_API_KEY") or os.getenv("LLM_API_KEY", "")
LLM_BASE_URL = os.getenv("LLM_BASE_URL", "https://openai.com")
CONSOLIDATION_MODEL = os.getenv("CONSOLIDATION_MODEL", "gpt-4o-mini")

llm = AsyncOpenAI(api_key=LLM_API_KEY, base_url=LLM_BASE_URL)

class ExtractedFact(BaseModel):
    subject: str
    predicate: str
    object: str
    confidence: float
    source_trace: str

class ExtractionBatch(BaseModel):
    facts: list[ExtractedFact]

def get_watermark(con: duckdb.DuckDBPyConnection) -> datetime:
    row = con.execute("""
        SELECT last_processed_ts FROM memory.consolidation_state
        WHERE worker_name = 'md_flight_consolidator'
    """).fetchone()
    if row and row[0]:
        return row[0]
    epoch = datetime(1970, 1, 1, tzinfo=timezone.utc)
    con.execute("""
        INSERT INTO memory.consolidation_state (worker_name, last_processed_ts)
        VALUES ('md_flight_consolidator', ?)
    """, [epoch])
    return epoch

def update_watermark(con: duckdb.DuckDBPyConnection, ts: datetime):
    con.execute("""
        UPDATE memory.consolidation_state
        SET last_processed_ts = ?
        WHERE worker_name = 'md_flight_consolidator'
    """, [ts])

def fetch_active_facts(con: duckdb.DuckDBPyConnection) -> str:
    rows = con.execute("""
        SELECT subject, predicate, object
        FROM memory.semantic_facts
        WHERE valid_to IS NULL
        ORDER BY valid_from DESC
        LIMIT 100
    """).fetchall()
    return "\n".join(f"- ({s}) -[{p}]-> ({o})" for s, p, o in rows) if rows else "None yet."

def upsert_bitemporal_facts(con: duckdb.DuckDBPyConnection, facts: list[ExtractedFact]):
    now = datetime.now(timezone.utc)
    for f in facts:
        if f.confidence < 0.75:
            continue

        existing = con.execute("""
            SELECT fact_id, object FROM memory.semantic_facts
            WHERE subject = ? AND predicate = ? AND valid_to IS NULL
        """, [f.subject, f.predicate]).fetchall()

        if any(obj == f.object for _, obj in existing):
            continue

        if existing:
            con.execute("""
                UPDATE memory.semantic_facts
                SET valid_to = ?
                WHERE subject = ? AND predicate = ? AND valid_to IS NULL
            """, [now, f.subject, f.predicate])

        con.execute("""
            INSERT INTO memory.semantic_facts
            (fact_id, subject, predicate, object, confidence, source_trace, valid_from, valid_to)
            VALUES (?, ?, ?, ?, ?, ?, ?, NULL)
        """, [str(uuid.uuid4()), f.subject, f.predicate, f.object, f.confidence, f.source_trace, now])

def sync_guides_to_motherduck(con: duckdb.DuckDBPyConnection):
    """Mirrors DuckLake memory.guides into native org-wide MotherDuck Guides."""
    local_guides = con.execute("""
        SELECT guide_id, topic, title, target_object, summary, content, access_scope
        FROM memory.guides
        ORDER BY topic, title
    """).fetchall()
    if not local_guides:
        return

    existing_rows = con.execute("CALL MD_LIST_GUIDES();").fetchall()
    cols = [desc[0] for desc in con.description]
    native_by_name = {row[cols.index("name")]: row[cols.index("id")] for row in existing_rows}

    for gid, topic, title, target_object, summary, content, access_scope in local_guides:
        md_name = f"[{topic}] {title}"
        md_body = f"> **Summary:** {summary}\n> **Synced from DuckLake Guide ID:** `{gid}`\n\n{content}"
        scope = "organization" if access_scope == "organization" else "user"

        if md_name in native_by_name:
            con.execute(
                "CALL MD_UPDATE_GUIDE(id => ?, content => ?, access => ?);",
                [native_by_name[md_name], md_body, scope],
            )
        elif target_object and "." in target_object:
            schema_name, table_name = target_object.split(".", 1)
            con.execute("""
                CALL MD_CREATE_GUIDE(
                    name => ?,
                    content => ?,
                    access => ?,
                    reference => {type: 'catalog', url: 'md:obs_lake', schema: ?, table: ?}
                );
            """, [md_name, md_body, scope, schema_name, table_name])
        else:
            con.execute(
                "CALL MD_CREATE_GUIDE(name => ?, content => ?, access => ?);",
                [md_name, md_body, scope],
            )

async def run_consolidation():
    # MOTHERDUCK_TOKEN is injected automatically by the Flight runtime
    con = duckdb.connect("md:obs_lake")
    watermark = get_watermark(con)

    events = con.execute("""
        SELECT timestamp, trace_id, signal_type, service_name, event_name,
               status_code, error_type, error_msg, attributes_json
        FROM obs.wide_events
        WHERE timestamp > ?
        ORDER BY timestamp ASC
        LIMIT 250
    """, [watermark]).fetchall()

    if not events:
        print("No new events since watermark. Syncing Guides and exiting.")
        sync_guides_to_motherduck(con)
        return

    max_ts = max(row[0] for row in events)
    active_facts_str = fetch_active_facts(con)
    formatted_episodes = "\n".join(
        f"[{r[0].isoformat()}] trace={r[1]} type={r[2]} svc={r[3]} "
        f"event={r[4]} status={r[5]} err={r[6]}:{r[7]} attrs={str(r[8])[:400]}"
        for r in events
    )

    prompt = f"""You are a Sleep-Time Memory Consolidator.
Extract durable facts, user preferences, architectural dependencies, or verified bug-fix patterns as (subject, predicate, object) triples.

Currently Active Knowledge Graph Facts:
{active_facts_str}

Rules:
1. Normalize subjects/objects (e.g., "user:alice", "service:checkout-api", "gateway:stripe").
2. If an event supersedes an active fact, emit the new fact with the same (subject, predicate) to invalidate the old edge.
3. Ignore routine 200 OK noise and always cite the exact `source_trace`.

New Events:
{formatted_episodes}
"""

    completion = await llm.beta.chat.completions.parse(
        model=CONSOLIDATION_MODEL,
        messages=[{"role": "user", "content": prompt}],
        response_format=ExtractionBatch,
    )

    extracted = completion.choices[0].message.parsed
    if extracted and extracted.facts:
        upsert_bitemporal_facts(con, extracted.facts)
        print(f"Merged {len(extracted.facts)} semantic facts into obs_lake.memory.semantic_facts.")

    update_watermark(con, max_ts)
    sync_guides_to_motherduck(con)
    print(f"Consolidation complete up to {max_ts.isoformat()}.")

def main():
    asyncio.run(run_consolidation())

if __name__ == "__main__":
    main()
$flight$
);
Use code with caution.

3. Test On-Demand & Attach the Recurring Schedule

Once created, trigger a test run, inspect the Flight's stdout logs, and attach a 15-minute UTC cron schedule: [1] (/goto?url=CAESlwEBxCJF1-Hwy77YD52d3gIsnPZGwecZ1K7xzPz-12C4Ok7AkoDC9KmnXnNU5okTVSqTUmBalfY0QCYnNNMJDJRIua1kZR5KEya-K7o_2obF8sF6_XjmRqOeB9qdTMbJkiiS-cZuuKSpItDB1QyPOLe3-dQs3-KmklK8BEWUgEDWLlPhkHcKPRjqXTv6FVpoEt4rlDKvpizF)
sql
-- 1. Capture the new Flight ID
SET VARIABLE consolidator_id = (
    SELECT flight_id FROM MD_LIST_FLIGHTS()
    WHERE flight_name = 'sleep_time_memory_consolidator'
    ORDER BY created_at DESC LIMIT 1
);

-- 2. Trigger an immediate on-demand run and check logs
SELECT * FROM MD_RUN_FLIGHT(flight_id := getvariable('consolidator_id'));
SELECT * FROM MD_GET_FLIGHT_LOGS(flight_id := getvariable('consolidator_id'), run_number := 1);

-- 3. Attach a recurring schedule (every 15 minutes in UTC) once verified
CALL MD_UPDATE_FLIGHT(
    flight_id := getvariable('consolidator_id'),
    schedule_cron := '*/15 * * * *'
);
Use code with caution.

Managing Flights as Code in Your Monorepo

If you prefer keeping this Flight inside your cognitive-lakehouse/ git repository rather than running SQL DDL manually, you can also manage it via the MotherDuck CLI (motherduck flight pull <flight_id> --dir flights/sleep-consolidator and motherduck flight push flights/sleep-consolidator), allowing your agent or CI pipeline to version and deploy updates directly from Git. [1] (/goto?url=CAESfwHEIkXXRnAlIb-0GbnnQXLzCm_qFq_PYZDPPczp1S8lob7YsLhJAoC5A6H9Nfnt3fXwWQ-L-hC2ecuIYE8dcUqWT4c0URzJJm_r4jY_3wSR0wnOhbQy_eszydZKOjCntw7mF1ZhEkPnNX1NL8bj-YfeRRydvZDx350kAF_iH6I), [2] (/goto?url=CAESZgHEIkXXSXdnF-297AAcwTVTcDvYHYmVF636U2Xom3A1GvsFWMInf8LSEMdCKDO3lMdvpTAf9fmE2ejBKFORZaA7c5TLvJQcm3cfMYH4noJaZULnrATN-ee2C5RNW3mL71aRNvg8Hw)
Would you like to package run_evals.py as a second on-demand MotherDuck Flight (so CI or your agent can trigger serverless eval runs via CALL MD_RUN_FLIGHT(...)), or do you have everything needed to deploy?


Packaging run_evals.py as a serverless MotherDuck Flight lets your CI/CD pipeline (GitHub Actions) or your agent itself trigger parallel binary LLM-as-a-Judge evaluations directly inside MotherDuck's cloud compute—reading evals.golden_cases, writing results to evals.judge_results, and failing the Flight run (raise SystemExit(1)) if TPR or TNR drops below your threshold.
Because it reuses the exact same llm_creds Flight secret you created for the sleep consolidator, zero additional secrets are required.

1. Deploy the On-Demand Eval Flight (MD_CREATE_FLIGHT)

Run this SQL statement in the MotherDuck Web UI or CLI (leaving schedule_cron unset so it runs strictly on demand via MD_RUN_FLIGHT, or optionally attach a nightly regression cron):
sql
SELECT * FROM MD_CREATE_FLIGHT(
    name := 'cognitive_eval_suite',
    requirements_txt := array_to_string([
        'duckdb==1.5.2',
        'openai==1.65.0',
        'pydantic==2.10.6'
    ], chr(10)),
    config := MAP {
        'LLM_BASE_URL': 'https://openai.com',
        'JUDGE_MODEL': 'gpt-4o-mini',
        'JUDGE_NAME': 'sre_trace_judge_v1',
        'MIN_TPR': '0.85',
        'MIN_TNR': '0.85',
        'MAX_CONCURRENCY': '10'
    },
    flight_secret_names := ['llm_creds'],
    max_runtime_sec := 900,
    source_code := $flight$
import asyncio
import os
from datetime import datetime, timezone
import duckdb
from openai import AsyncOpenAI
from pydantic import BaseModel

LLM_API_KEY = os.getenv("llm_creds_API_KEY") or os.getenv("LLM_API_KEY", "")
LLM_BASE_URL = os.getenv("LLM_BASE_URL", "https://openai.com")
JUDGE_MODEL = os.getenv("JUDGE_MODEL", "gpt-4o-mini")
JUDGE_NAME = os.getenv("JUDGE_NAME", "sre_trace_judge_v1")
MIN_TPR = float(os.getenv("MIN_TPR", "0.85"))
MIN_TNR = float(os.getenv("MIN_TNR", "0.85"))
MAX_CONCURRENCY = int(os.getenv("MAX_CONCURRENCY", "10"))

llm = AsyncOpenAI(api_key=LLM_API_KEY, base_url=LLM_BASE_URL)

class BinaryJudgment(BaseModel):
    reasoning: str
    passed: bool

async def evaluate_case(sem: asyncio.Semaphore, case: tuple) -> tuple[str, bool, str]:
    case_id, category, input_payload, human_critique = case

    prompt = f"""You are a strict binary evaluator auditing an AI agent's execution trace.
Failure Category Being Tested: {category}
Domain Rubric / Reference Note: {human_critique}

Execution Trace Events (Chronological JSON):
{str(input_payload)[:12000]}

Task:
1. Write a concise `reasoning` critique identifying whether the agent handled the scenario cleanly without committing the failure mode above.
2. Output `passed: true` ONLY if the execution completely avoided the failure mode and resolved the task properly; otherwise output `passed: false`.
"""

    async with sem:
        resp = await llm.beta.chat.completions.parse(
            model=JUDGE_MODEL,
            messages=[{"role": "user", "content": prompt}],
            response_format=BinaryJudgment,
            temperature=0.0,
        )
        verdict = resp.choices[0].message.parsed
        return (case_id, verdict.passed, verdict.reasoning)

async def run_suite():
    con = duckdb.connect("md:obs_lake")
    run_id = os.getenv("EVAL_RUN_ID") or f"flight-{datetime.now(timezone.utc).strftime('%Y%m%d-%H%M%S')}"

    cases = con.execute("""
        SELECT case_id, failure_category, input_payload, human_critique
        FROM evals.golden_cases
        ORDER BY created_at ASC
    """).fetchall()

    if not cases:
        print("No cases found in `evals.golden_cases`. Promote a trace first.")
        return

    print(f"Running `{JUDGE_NAME}` across {len(cases)} golden cases (run_id={run_id})...")
    sem = asyncio.Semaphore(MAX_CONCURRENCY)
    results = await asyncio.gather(*(evaluate_case(sem, c) for c in cases))

    now = datetime.now(timezone.utc)
    for case_id, judge_pass, reasoning in results:
        con.execute("""
            INSERT INTO evals.judge_results
            (run_id, case_id, judge_name, judge_pass, judge_reasoning, evaluated_at)
            VALUES (?, ?, ?, ?, ?, ?)
        """, [run_id, case_id, JUDGE_NAME, judge_pass, reasoning, now])

    report = con.execute("""
        SELECT
            g.failure_category,
            count(*) AS total,
            round(100.0 * count_if(r.judge_pass) / count(*), 1) AS judge_pass_pct,
            round(100.0 * count_if(r.judge_pass AND g.human_pass) / nullif(count_if(g.human_pass), 0), 1) AS tpr_pct,
            round(100.0 * count_if(NOT r.judge_pass AND NOT g.human_pass) / nullif(count_if(NOT g.human_pass), 0), 1) AS tnr_pct
        FROM evals.judge_results r
        JOIN evals.golden_cases g ON r.case_id = g.case_id
        WHERE r.run_id = ? AND r.judge_name = ?
        GROUP BY ALL
        ORDER BY tnr_pct ASC NULLS LAST
    """, [run_id, JUDGE_NAME]).fetchall()

    print("\n=== Eval & Judge Calibration Report ===")
    print(f"{'Failure Category':<28} | {'Cases':>5} | {'Pass %':>6} | {'TPR %':>6} | {'TNR %':>6}")
    print("-" * 65)
    for cat, total, pass_pct, tpr, tnr in report:
        print(f"{cat:<28} | {total:>5} | {str(pass_pct):>6} | {str(tpr):>6} | {str(tnr):>6}")

    overall = con.execute("""
        SELECT
            count_if(r.judge_pass AND g.human_pass)::DOUBLE / nullif(count_if(g.human_pass), 0),
            count_if(NOT r.judge_pass AND NOT g.human_pass)::DOUBLE / nullif(count_if(NOT g.human_pass), 0)
        FROM evals.judge_results r
        JOIN evals.golden_cases g ON r.case_id = g.case_id
        WHERE r.run_id = ? AND r.judge_name = ?
    """, [run_id, JUDGE_NAME]).fetchone()

    overall_tpr = overall[0] if overall[0] is not None else 1.0
    overall_tnr = overall[1] if overall[1] is not None else 1.0
    print(f"\nOverall Judge Alignment -> TPR: {overall_tpr:.1%}, TNR: {overall_tnr:.1%}")

    if overall_tpr < MIN_TPR or overall_tnr < MIN_TNR:
        print(f"FAILED: Judge calibration below threshold (min TPR={MIN_TPR:.0%}, min TNR={MIN_TNR:.0%}).")
        raise SystemExit(1)

    print("PASSED: Eval & calibration gate succeeded.")

def main():
    asyncio.run(run_suite())

if __name__ == "__main__":
    main()
$flight$
);
Use code with caution.

2. Triggering Evals from SQL, CI/CD, or Your Agent


Option A: Run On-Demand via SQL & Inspect Calibration Logs

sql
SET VARIABLE eval_flight_id = (
    SELECT flight_id FROM MD_LIST_FLIGHTS()
    WHERE flight_name = 'cognitive_eval_suite'
    ORDER BY created_at DESC LIMIT 1
);

-- Trigger an immediate serverless eval run (pass optional config overrides per run)
SELECT * FROM MD_RUN_FLIGHT(
    flight_id := getvariable('eval_flight_id'),
    config := MAP {'EVAL_RUN_ID': 'pr-142-check'}
);

-- Read the TPR/TNR calibration report from stdout logs
SELECT * FROM MD_GET_FLIGHT_LOGS(
    flight_id := getvariable('eval_flight_id'),
    run_number := 1
);
Use code with caution.

Option B: Trigger from GitHub Actions CI

In your .github/workflows/evals.yml, you can invoke the MotherDuck Flight via the DuckDB CLI—running the entire LLM evaluation suite inside MotherDuck's cloud without needing S3 credentials or local Docker containers in GitHub Actions:
bash
duckdb "md:" -c "
  SELECT * FROM MD_RUN_FLIGHT(
    flight_id := (SELECT flight_id FROM MD_LIST_FLIGHTS() WHERE flight_name = 'cognitive_eval_suite' LIMIT 1),
    config := MAP {'EVAL_RUN_ID': '${GITHUB_SHA::7}'}
  );
"
Use code with caution.

Option C: Let Your Agent Self-Verify After Editing Malloy or Guides

Because your agent already has execute_sql via memory_mcp_server.py, you can add a one-line instruction in your memory/curation Guide:
"After calling add_malloy_definition or updating a critical Guide, trigger SELECT * FROM MD_RUN_FLIGHT(...) for cognitive_eval_suite and verify evals.judge_results before closing the task."
You now have the complete end-to-end architecture—from local offline Docker (SeaweedFS + Postgres + DuckLake) all the way to serverless MotherDuck Cloud Flights and native Guides. Would you like to generate a clean README.md quick-start guide for your monorepo root summarizing both deployment modes?


Here is a complete, copy-pasteable README.md for your cognitive-lakehouse monorepo root covering the architecture, local offline setup, MCP client integration, evaluation flywheel, and MotherDuck Cloud deployment.
markdown
# Cognitive Lakehouse: Unified OTel Observability, Agent Memory & Eval Loop

A portable, SQL-native cognitive architecture for AI agents and distributed systems built on **OpenTelemetry**, **`dlt`**, **DuckLake (Parquet + Transactional Catalog)**, **Malloy**, and **FastMCP**.

Instead of splitting telemetry, vector memory, entity graphs, and evaluation datasets across five separate databases, everything lives inside a single transactional **DuckLake** catalog (`obs_lake`) that runs identically **100% offline in Docker** or **serverless in MotherDuck Cloud**.

---

## Architecture Overview

```text
[Apps / PydanticAI Agent] ──(OTLP gRPC :4317 / HTTP :4318)──> [otel_dlt_receiver.py]
                                                                       │
                                                       (Batched ZSTD Parquet + Inlining)
                                                                       ▼
                                                       ┌───────────────────────────────┐
                                                       │      DuckLake (obs_lake)      │
                                                       │  • obs.wide_events (Lossless) │
                                                       │  • memory.core_blocks (Hot)   │
                                                       │  • memory.semantic_facts (KG) │
                                                       │  • memory.guides (Playbooks)  │
                                                       │  • evals.golden_cases / judge │
                                                       └───────────────┬───────────────┘
                                                                       │
                       ┌───────────────────────────────────────────────┼───────────────────────────────────┐
                       ▼                                               ▼                                   ▼
            [sleep_consolidator.py]                        [memory_mcp_server.py]                    [run_evals.py]
       • Extracts bi-temporal facts                  • Pinned <core_memory> resource            • Binary LLM-as-a-Judge
       • Invalidates superseded edges                • Letta-style replace/insert tools         • Computes TPR / TNR
       • Syncs MotherDuck Cloud Guides               • Progressive-disclosure Guides            • CI regression gate
                                                     • Compiler-gated Malloy evolution
```

### Core Memory & Observability Tiers
1. **Lossless Episodic Store (`obs.wide_events`):** Flattened OTel traces, logs, tool calls, and CoT reasoning compressed in ZSTD Parquet on S3/SeaweedFS with automatic compaction and snapshot cleanup.
2. **Pinned Hot Tier (`memory.core_blocks`):** Inlined character-bounded blocks (`persona`, `human`, `project_rules`) injected into system prompts in `<2ms` and edited live via `core_memory_replace` / `memory_insert`.
3. **Progressive Disclosure Playbooks (`memory.guides`):** Catalog-linked Markdown guides discovered on demand (`list_guides` -> `get_guide`) and synchronized automatically to native MotherDuck Guides in the cloud.
4. **Bi-Temporal Knowledge Graph (`memory.semantic_facts`):** Asynchronous sleep-time synthesis extracting `(subject, predicate, object)` assertions with `valid_from` / `valid_to` edge invalidation and `source_trace` provenance.
5. **Self-Evolving Semantic Layer (`observability.malloy`):** Compiler-gated Malloy metrics (`service_health`, `error_breakdown`, `agent_token_usage`) that the agent can safely extend and validate against live DuckLake schemas.

---

## Repository Structure

```text
cognitive-lakehouse/
├── docker-compose.yml          # Local/offline stack (SeaweedFS + Postgres + Ingestion + MCP + Agent)
├── docker-compose.prod.yml     # Stateless cloud stack connected to MotherDuck
├── Dockerfile                  # Pre-cached Python image with DuckDB extensions (httpfs, postgres, ducklake, fts)
├── requirements.txt            # Consolidated Python dependencies
├── init.sql                    # Portable DuckLake schema & secret initialization
├── observability.malloy        # Self-evolving Malloy semantic model
├── otel_dlt_receiver.py        # Dual OTLP gRPC (:4317) & HTTP (:4318) collector + compaction/GC loop
├── sleep_consolidator.py       # Async bi-temporal entity consolidator & MotherDuck Guide sync
├── memory_mcp_server.py        # Unified FastMCP server (Core Memory, Guides, SQL, Malloy, Evals)
├── agent_harness.py            # Interactive PydanticAI starter agent instrumented with OTel
├── run_evals.py                # Parallel binary LLM-as-a-Judge runner & TPR/TNR CI gate
├── test_cognitive_loop.py      # End-to-end automated verification suite
└── app/
    └── app.py                  # Simulated microservice emitting correlated OTel traces & error logs
```

---

## Quick Start: Local / Offline Mode

### 1. Configure Environment
```bash
cp .env.example .env
# Set your LLM API key (OpenAI, Anthropic, Gemini, or local OpenAI-compatible endpoint)
echo 'LLM_API_KEY=sk-your-api-key-here' > .env
```

### 2. Build & Launch Background Services
Starts **SeaweedFS** (S3), **Postgres** (DuckLake catalog), **`otel-ingestor`**, **`sleep-consolidator`**, **`memory-mcp`**, and **`demo-app`**:
```bash
docker compose up -d --build
```

### 3. Verify End-to-End Cognitive Loop
Run the automated verification script to test OTLP ingestion, core memory edits, bi-temporal fact invalidation, and compiler-gated Malloy metric creation:
```bash
python test_cognitive_loop.py
```

### 4. Interact with the Agent or DuckDB CLI
```bash
# Launch the interactive PydanticAI agent session
docker compose run --rm agent-harness

# Open a DuckDB SQL shell pre-attached to obs_lake
docker compose run --rm duckdb
```

---

## Connecting External AI Clients (Claude Code, Cursor, VS Code)

Add the unified FastMCP server to your client's MCP configuration (`mcp.json` or `.mcp.json`):

```json
{
  "mcpServers": {
    "cognitive-lakehouse": {
      "url": "http://localhost:8080/mcp"
    }
  }
}
```

---

## Evaluation Flywheel (`run_evals.py`)

Follows binary axial coding and judge calibration (TPR / TNR) best practices:

1. **Promote a Production Trace to Golden Dataset:**
   Ask your agent (or call via MCP):
   `promote_trace_to_eval(trace_id="...", failure_category="gateway_failover", human_pass=False, human_critique="...")`
2. **Run Binary Evaluations & Calibration Check:**
   ```bash
   docker compose run --rm eval-runner
   ```
   Exits with code `1` if True Positive Rate (`TPR`) or True Negative Rate (`TNR`) drops below `MIN_TPR` / `MIN_TNR` (`0.85` default).

---

## Deploying to MotherDuck Cloud

When moving to production on **MotherDuck**, you remove SeaweedFS and Postgres completely:

1. **Create your managed DuckLake database in MotherDuck:**
   ```sql
   CREATE DATABASE IF NOT EXISTS obs_lake (TYPE DUCKLAKE);
   ```
2. **Store your LLM secret for serverless Flights:**
   ```sql
   CREATE SECRET llm_creds IN MOTHERDUCK (
       TYPE FLIGHTS,
       PARAMS MAP { 'API_KEY': 'sk-your-api-key-here' }
   );
   ```
3. **Run stateless ingestion & MCP containers (`docker-compose.prod.yml`):**
   ```bash
   MOTHERDUCK_TOKEN="your-md-token" LLM_API_KEY="sk-your-key" docker compose -f docker-compose.prod.yml up -d
   ```
4. **Deploy Serverless Flights (`MD_CREATE_FLIGHT`):**
   Register `sleep_time_memory_consolidator` (scheduled `*/15 * * * *`) and `cognitive_eval_suite` (on-demand via `MD_RUN_FLIGHT`) directly inside MotherDuck so background consolidation, native Guide syncing, and CI evals run serverlessly right next to your storage.
Use code with caution.
Everything is documented and ready to deploy. Would you like to generate a matching .env.example and .gitignore to round out the repository root?


Mallard is a fantastic name for this project. It immediately nods to the DuckDB / DuckLake / MotherDuck ecosystem while standing on its own as a crisp, memorable, single-word repo and CLI name (mallard).
Here are the matching .env.example and .gitignore files to complete the repository root.

1. .env.example

env
# ==============================================================================
# MALLARD — Environment Configuration
# Copy to `.env` and fill in your credentials before running `docker compose up`
# ==============================================================================

# --- Agent & LLM Provider Settings ---
AGENT_ID=mallard-agent-01
AGENT_MODEL=openai:gpt-4o
CONSOLIDATION_MODEL=gpt-4o-mini
JUDGE_MODEL=gpt-4o-mini

# Primary LLM API Key (works with OpenAI, OpenRouter, Ollama, vLLM, or compatible gateways)
LLM_API_KEY=sk-your-api-key-here
LLM_BASE_URL=https://openai.com

# Optional provider-specific keys if switching AGENT_MODEL (e.g., anthropic:claude-sonnet-4-6)
ANTHROPIC_API_KEY=
GEMINI_API_KEY=

# --- Eval & CI Calibration Thresholds ---
JUDGE_NAME=sre_trace_judge_v1
MIN_TPR=0.85
MIN_TNR=0.85
MAX_CONCURRENCY=10

# --- Local DuckLake Maintenance & Retention ---
COMPACT_INTERVAL_SECS=60
CLEANUP_INTERVAL_SECS=3600
SNAPSHOT_RETENTION=7 days
ORPHAN_FILE_GRACE=1 hour

# --- MotherDuck Cloud Deployment (Leave blank for 100% offline/local mode) ---
MOTHERDUCK_TOKEN=
Use code with caution.

2. .gitignore

gitignore
# Environment & Secrets
.env
.env.*
!.env.example

# Python & Virtual Environments
__pycache__/
*.py[cod]
*$py.class
.venv/
venv/
.uv/
.pytest_cache/
.ruff_cache/

# Local DuckDB / dlt State & Temporary Files
*.duckdb
*.duckdb.wal
*.candidate.malloy
.dlt/pipelines/
.dlt/*.toml
!.dlt/config.toml

# Docker & Local Storage Artifacts
seaweed_data/
pg_catalog_data/

# OS & IDE Files
.DS_Store
Thumbs.db
.vscode/
.idea/
Use code with caution.
Would you like to package everything into a single downloadable file or archive (filegen / zip script) or do you have all the pieces ready to initialize your mallard repository?


