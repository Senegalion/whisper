# Whisper

Research project on speech processing and audio-text embeddings, developed in a student research group.

We're currently exploring pretrained audio and text embedding models, preparing speech datasets and setting up the first experiments.

## Setup

Requires Python 3.11+.

```bash
git clone https://github.com/Senegalion/whisper.git
cd whisper
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -e ".[dev]"
pre-commit install
```

Check that everything works:

```bash
pytest
ruff check .
```

## Layout

```text
src/whisper_research/   Python package
tests/                  pytest tests
notebooks/              exploration (outputs are stripped on commit)
data/                   local data, not tracked by git
docs/datasets/          one card per dataset (source, license, format)
docs/experiments/       experiment notes and results
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) — branching, code style and how we do PRs.
