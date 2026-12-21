# Build & Test Pipeline Simulator

[![CI](https://github.com/jdawood1/build-test-pipeline-sim/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/jdawood1/build-test-pipeline-sim/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Config-driven build & test pipeline simulator.
Takes a YAML config of modules + tests, simulates builds and test runs with structured telemetry, and writes artifacts + reports.
Useful as a lightweight demonstration of CI/CD orchestration, repeatable command-line workflows, and build observability. It simulates builds and tests rather than compiling or deploying real applications.

## Example report

![Sample HTML report showing build and test results](docs/sample-report.png)

## Pipeline architecture

```mermaid
flowchart LR
    Y[YAML pipeline config] --> V[Validate and plan]
    V --> R[Simulated build and test runner]
    R --> P[Package / artifacts]
    R --> T[Structured telemetry]
    P --> O[JSON results and HTML report]
    T --> O
    T --> C[CSV / NDJSON / optional Parquet]
```

- `sim/cli.py` exposes the Click commands for running, validating, and explaining a pipeline.
- `sim/runner.py` handles simulation, artifacts, and reporting.
- `sample/pipeline.yml` provides an example pipeline configuration.
- `tests/` contains the automated pytest suite.

---

## Quick start

```bash
git clone https://github.com/jdawood1/build-test-pipeline-sim.git
cd build-test-pipeline-sim
python -m venv .venv
source .venv/bin/activate  # Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -U pip

# Install the package and its sim CLI entry point
python -m pip install -e .

# run pipeline
sim run --config sample/pipeline.yml --out build/

# validate config / print plan with digests
sim validate --config sample/pipeline.yml
sim explain --config sample/pipeline.yml --digests
```

**Outputs:**
- `build/telemetry.csv` — CSV log of build/test stages
- `build/events.ndjson` — one JSON object per line (telemetry)
- `build/results.json` — artifacts + test results summary
- `build/telemetry.parquet` — Parquet (if `pandas` + `pyarrow` installed)
- `build/results.parquet` — Parquet (if `pandas` + `pyarrow` installed)
- `build/report.html` — static HTML report with test results + telemetry

Open `build/report.html` in a browser to inspect the generated report. For optional Parquet exports, install `python -m pip install -e ".[parquet]"`.

---

## Requirements
- Python 3.11+
- See `requirements.txt` for runtime deps:
  - click, pyyaml
- For Parquet exports + dev tooling:
  - `requirements-dev.txt` adds pytest, ruff, black, mypy, pandas, pyarrow

---

## CLI

```bash
# run (with optional --dry, which only writes empty outputs + OK status)
sim run --config sample/pipeline.yml --out build/
sim run --config sample/pipeline.yml --out build/ --dry

# validate / explain
sim validate --config sample/pipeline.yml
sim explain --config sample/pipeline.yml --digests
```

---

## Testing and continuous integration

```bash
python -m pip install -e ".[dev]"
python -m pytest -q
python -m black --check .
python -m mypy sim
python -m ruff check .
```

[GitHub Actions](.github/workflows/ci.yml) runs on pushes and pull requests using Python 3.11 and 3.12. It installs the package and development extras, runs Ruff (currently non-blocking in CI), checks Black formatting and mypy types, and executes pytest.

## Pre-commit Hooks

The repository includes `.pre-commit-config.yaml` to keep formatting and linting consistent:

```yaml
repos:
  - repo: https://github.com/psf/black
    rev: 24.8.0
    hooks:
      - id: black
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.5.7
    hooks:
      - id: ruff
        args: [--fix]
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.6.0
    hooks:
      - id: end-of-file-fixer
      - id: trailing-whitespace
      - id: check-yaml
      - id: check-toml
```

Install once:
```bash
pip install pre-commit
pre-commit install
pre-commit run --all-files
```

---

## Roadmap
- [x] Export additional formats (NDJSON, Parquet)
- [ ] Richer validation errors (duplicate modules, bad digests)
- [ ] Multiple pipelines per config
- [ ] Latency simulation toggle
- [ ] Small JS sorting for HTML tables

---

## License
MIT © 2025 John Dawood
