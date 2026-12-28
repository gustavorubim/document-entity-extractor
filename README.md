# Intelligent Document Processing

A FastAPI application for extracting structured entities and terms from PDF and DOCX documents using Gemini, LangGraph and SQLite. It includes document management, configurable extraction schemas, a SQL explorer, and a natural-language database chat.

## Workflow

```mermaid
flowchart LR
    A[PDF / DOCX] --> B[Parse and chunk]
    B --> C[Gemini extraction]
    C --> D[Merge and store]
    D --> E[Web UI and queries]
```

## Try with synthetic documents

Requires Python 3.11+ and [uv](https://docs.astral.sh/uv/).

```bash
uv sync
uv run python -m eedf.generate_test_docs
```

The generator creates six fictional PDF/DOCX contracts in `test_documents/`. This step does not call Gemini.

To run the local web app, provide your own Gemini API key through the environment or an ignored local `.env`. Do not commit it.

```bash
uv run uvicorn eedf.main:app --host 127.0.0.1 --port 8000
```

Open [localhost:8000](http://localhost:8000) and upload only a synthetic test file. Model-driven extraction and chat require working credentials and can incur charges.

## Limitations and privacy

This is a document extraction application, not legal advice or a guarantee of extraction accuracy. Verify extracted terms against source documents. Live model processing sends content to a third-party provider; do not upload actual contracts or other sensitive documents unless authorized. Keep the local development server on loopback and never expose it as a production service without an appropriate security review.

## Documentation

- [Full guide](docs/user-and-developer-guide.md): installation, configuration, API, schema design, database, architecture, troubleshooting.
- [Extraction schema](config/extraction_schema.yaml).
- [Contributing](CONTRIBUTING.md) and [security](SECURITY.md).

The previous README explicitly declared MIT; see [LICENSE](LICENSE).
