# Production Agentic RAG Course Project

A production-style Retrieval-Augmented Generation (RAG) system built with FastAPI, OpenSearch, PostgreSQL, Ollama, Airflow, and Gradio.

This repository now supports website-content ingestion and querying (in addition to legacy arXiv-oriented modules), with a full pipeline from data ingestion to grounded answer generation.

## What This Project Covers

- API-first RAG backend with FastAPI
- Hybrid retrieval (lexical + vector) with OpenSearch
- Structured metadata storage with PostgreSQL
- Local LLM answer generation via Ollama
- Batch/ETL orchestration with Airflow
- Observability integrations (Langfuse stack)
- Interactive query UI with Gradio
- Agentic RAG components (planning, state, tools, prompts)

## Core Concepts Used

- Retrieval-Augmented Generation (RAG)
- Hybrid Search (BM25 + vector retrieval)
- Chunking and embedding pipelines
- Source-grounded answering and citation flow
- Idempotent ingestion and upsert semantics
- Graceful degradation and fallback behavior
- Compatibility-preserving schema evolution

## High-Level Architecture Flow

1. Data is ingested from website JSON (or other pipeline sources).
2. Documents are normalized and stored in PostgreSQL.
3. Content is chunked and indexed in OpenSearch for hybrid retrieval.
4. User query enters through API or Gradio.
5. Retriever fetches the most relevant chunks.
6. LLM generates an answer using retrieved context.
7. Response returns answer + source URLs.

## Project Structure

```text
production-agentic-rag-course-main/
  compose.yml
  Dockerfile
  Makefile
  pyproject.toml
  README.md
  gradio_launcher.py
  datakulture_full_website.json

  airflow/
    Dockerfile
    entrypoint.sh
    requirements-airflow.txt
    dags/
      arxiv_paper_ingestion.py
      hello_world_dag.py
      arxiv_ingestion/

  notebooks/
    week1/
    week2/
    week3/
    week4/
    week5/
    week6/
    week7/

  src/
    main.py
    gradio_app.py
    config.py
    database.py
    dependencies.py
    middlewares.py
    exceptions.py

    db/
      factory.py
      interfaces/

    models/
      paper.py

    repositories/
      paper.py

    routers/
      ping.py
      hybrid_search.py
      ask.py
      agentic_ask.py

    schemas/
      api/
      arxiv/
      website/
      indexing/
      embeddings/
      
    services/
      metadata_fetcher.py

      agents/
        agentic_rag.py
        prompts.py
        tools.py
        state.py
        nodes/

      arxiv/
      cache/
      embeddings/
      indexing/
      langfuse/
      ollama/
      opensearch/
      pdf_parser/
      website/
        ingest_json.py

  static/
  tests/
    api/
    integration/
    unit/
```

## Key Application Modules

- API layer: request/response contracts and endpoint orchestration
- Service layer: ingestion, indexing, retrieval, answer generation
- Storage layer: PostgreSQL for records, OpenSearch for searchable chunks
- Model access layer: Ollama for local inference
- Agentic layer: structured prompts, state, and tool-enabled workflows

## Prerequisites

- Docker Desktop with Compose
- Python 3.12+
- uv package manager
- Recommended: 8GB+ RAM and 20GB+ free disk

## Quick Start

```bash
# 1) Clone and enter project
git clone <your-repo-url>
cd production-agentic-rag-course-main

# 2) Configure environment
cp .env.example .env

# 3) Install dependencies
uv sync

# 4) Start infrastructure
make start

# 5) Verify API health
curl http://localhost:8000/api/v1/health
```

## Website Data Ingestion

If you have scraped website JSON (example file: datakulture_full_website.json), ingest it with:

```bash
# Default input file from project root
make ingest-website-data

# Or custom file
uv run python -m src.services.website.ingest_json --input /absolute/path/to/scraped.json
```

## Running the Query Interfaces

### API docs

- http://localhost:8000/docs

### Gradio UI

```bash
uv run python gradio_launcher.py
```

Default URL:

- http://localhost:7861

If port 7861 is busy, run on a different port:

```bash
GRADIO_SERVER_PORT=7862 uv run python gradio_launcher.py
```

## Main Service URLs

- API: http://localhost:8000
- API docs: http://localhost:8000/docs
- OpenSearch: http://localhost:9200
- OpenSearch Dashboards: http://localhost:5601
- Airflow: http://localhost:8080
- Ollama: http://localhost:11434
- Langfuse web: http://localhost:3000

## Useful Make Commands

```bash
make help                 # list commands
make start                # start services
make stop                 # stop services
make restart              # restart services
make status               # service status
make logs                 # stream logs
make health               # run health checks
make test                 # run tests
make test-cov             # run tests with coverage
make ingest-website-data  # ingest website JSON
make clean                # stop and clean docker state
```

## Testing

```bash
uv run pytest
```

## Troubleshooting

- API not healthy:
  - Check container status: make status
  - Check logs: make logs
- OpenSearch issues:
  - Verify cluster health at http://localhost:9200/_cluster/health
- Ollama model unavailable:
  - Ensure ollama service is up and model is pulled
- Gradio port conflicts:
  - Use GRADIO_SERVER_PORT to launch on another port

## Documentation Writing Guidance (for your detailed report)

Use this order to write your full implementation document:

1. Problem and scope
2. Architecture and module boundaries
3. Data contracts and ingestion design
4. Indexing, embeddings, and retrieval logic
5. Ask pipeline and prompt strategy
6. Agentic workflow design
7. Reliability/fallback mechanisms
8. Observability and operations
9. Testing and validation evidence
10. Challenges, fixes, and trade-offs
11. Limitations and next steps

For each section, include:

- intent
- design decision
- implementation detail
- trade-off
- failure mode
- validation evidence

## License

This project is licensed under the terms in the LICENSE file.
