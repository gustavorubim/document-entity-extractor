# Contributing

Use a topic branch for changes. Review [the project overview](README.md) and [the full guide](docs/user-and-developer-guide.md) first. Keep PRs focused, describe the problem and verification, and use synthetic fixtures only. Document changes to commands, dependencies, configuration or output contracts.

## Local checks

Run from the repository root. CI uses Python 3.12, avoids live provider credentials and uses the same scoped checks:

```bash
uv sync --python 3.12
uv run python -m compileall -q src
uv run python -m eedf.generate_test_docs
uv run python -c "from pathlib import Path; from docx import Document; from pypdf import PdfReader; p=Path('test_documents'); pdf=list(p.glob('*.pdf')); doc=list(p.glob('*.docx')); assert len(pdf)==len(doc)==3; assert all(PdfReader(f).pages for f in pdf); assert all(Document(f).paragraphs for f in doc)"
```

Do not include secrets, actual inbox/financial records, confidential documents, generated private outputs or broad unrelated refactors. Report any skipped checks and why. Live-provider quality is separate from deterministic checks.

The project explicitly declares MIT; preserve existing attributions and third-party terms.
