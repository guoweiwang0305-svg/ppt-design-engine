# Contributing

Thank you for your interest in improving PPT Design Engine.

The project is an evolving engineering foundation. Contributions should favor explicit contracts, reproducible behavior and honest capability boundaries over broad but unverified claims.

## Before you start

1. Read the [README](README.md) and [architecture](docs/ARCHITECTURE.md).
2. Check the [roadmap](docs/ROADMAP.md) and existing implementation notes.
3. For a substantial change, open an issue or discussion first to agree on scope and acceptance criteria.

## Development setup

```bash
git clone https://github.com/guoweiwang0305-svg/ppt-design-engine.git
cd ppt-design-engine
uv sync --extra dev
```

## Quality checks

Run the same core checks used by CI:

```bash
uv run pytest
uv run ruff check src tests
```

If you change JSON contracts, validate the affected schemas and update representative examples. If you change rendering or layout behavior, include a rendered PPTX/PNG review where practical; passing unit tests alone does not establish visual quality.

## Engineering expectations

- Keep Design IR and schema changes explicit and version-aware.
- Preserve stable node IDs and DataLedger references where applicable.
- Keep deterministic validation separate from AI-generated recommendations.
- Do not silently rewrite claims, metrics, source references or semantic relationships.
- Make automatic repairs bounded, explainable and testable.
- Add tests for new behavior and regression cases for fixed defects.
- Document known limitations and unsupported cases.
- Avoid committing generated build output, private source decks, confidential data, credentials or API keys.

## Pull requests

A useful pull request includes:

- The problem and intended user outcome.
- A concise summary of implementation choices.
- Tests and commands run.
- Screenshots or rendered artifacts for visual changes, when appropriate.
- Known limitations and follow-up work.

Keep pull requests focused. A small, reviewable change is easier to validate than a broad refactor.
