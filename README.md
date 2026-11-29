# PPT Design Engine

<p align="center">
  <strong>A local-first design intelligence engine for editable, information-rich presentations.</strong>
  <br />
  From business logic to visual structure — with native PPTX as the delivery format.
</p>

<p align="center">
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white" alt="Python 3.11+" /></a>
  <a href="https://pypi.org/project/pydantic/"><img src="https://img.shields.io/badge/Pydantic-v2-E92063" alt="Pydantic v2" /></a>
  <a href="https://typer.tiangolo.com/"><img src="https://img.shields.io/badge/CLI-Typer-009688" alt="Typer CLI" /></a>
  <a href="https://github.com/guoweiwang0305-svg/ppt-design-engine/actions/workflows/ci.yml"><img src="https://github.com/guoweiwang0305-svg/ppt-design-engine/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
</p>

<p align="center">
  <a href="#what-it-is">Overview</a> ·
  <a href="#capabilities">Capabilities</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#design-pipeline">Architecture</a> ·
  <a href="docs/INDEX.md">Documentation</a> ·
  <a href="docs/ROADMAP.md">Roadmap</a>
</p>

---

## What it is

**PPT Design Engine** is an engineering foundation for building high-quality business presentation systems. It treats a slide as a structured information-and-design artifact — not a collection of loosely positioned text boxes.

The engine separates semantic decisions from deterministic production:

- AI or upstream agents reason about the story, information relationships, visual grammar and design intent.
- A canonical **Design IR** carries that intent independently of any rendering backend.
- Deterministic code validates structure, data references, geometry and output integrity.
- Native PowerPoint is the formal delivery target; external editors can be integrated as optional adapters.

The project is local-first and designed to evolve from reliable single-page production toward complete presentation workflows.

## Capabilities

| Area | What is available | Important boundary |
|---|---|---|
| Design contract | Pydantic Design IR models and JSON Schema contracts | The IR is the canonical intermediate representation, not an AI model |
| Project workflow | Persisted page lifecycle and project state | Robust concurrent locking and migration tooling remain future work |
| Data integrity | DataLedger registration, reference checks and cross-slide consistency helpers | Source quality still depends on the supplied evidence |
| Native output | Editable PPTX rendering for supported elements | Full chart, image and advanced theme coverage is not complete |
| Export | LibreOffice PDF and Poppler PNG adapters | Requires the corresponding local executables |
| Reference analysis | PPTX parsing, visual feature extraction and pattern mining | Automated extraction is not a substitute for expert review |
| Layout intelligence | Information Graph, visual grammar, pattern ranking and geometry compilation | Ranking and geometry are explainable baselines, not human-level design judgment |
| Quality checks | Geometry, density, rendered-pixel and optional OCR-oriented critique | Human visual acceptance remains mandatory |

### Design intelligence modules

The repository contains a growing set of documented implementation stages:

- **P0.5 — Information-to-Visual Intelligence:** typed Information Graphs, Visual Grammar contracts, semantic pattern retrieval and candidate ranking.
- **P0.6–P0.8 — Reference Reverse Engineering:** structured reference intake, PPTX parsing and design-pattern mining with an expert review ledger.
- **P0.9 — Visual Pattern Intelligence:** interpretable visual features and transparent similarity scoring.
- **P0.9B — Insurance Design Rules:** insurance layout families, chart grammar, icon provenance and page-quality scoring.
- **P0.10A–P0.10B — Reference Assetization & Layout Compilation:** reference-page candidate sets and a first-pass 16:9 geometry compiler.
- **P0.11–P0.12 — Layout & Visual Critic:** bounded text-fit optimization, explainable diagnostics and rendered-image preflight.

Each module documents its scope and limitations. Experimental or heuristic outputs must not be presented as validated aesthetic intelligence.

## Design pipeline

```mermaid
flowchart TD
    A[Content & evidence] --> B[Semantic Design IR]
    B --> C[Design Director]
    C --> D[Layout candidates]
    D --> E[Validation & bounded optimization]
    E --> F[Native PPTX renderer]
    F --> G[PDF / PNG render]
    G --> H[Visual QA]
    H -->|Pass| I[Editable delivery]
    H -->|Rework| C
    J[DataLedger] --> B
    J --> H
    K[Reference patterns & style profiles] --> C
```

**Core principle:** AI proposes meaning and design; deterministic code enforces contracts and checks; a human remains responsible for final visual acceptance.

## Quick start

### Requirements

- Python **3.11+**
- [uv](https://docs.astral.sh/uv/) for environment and dependency management
- LibreOffice and Poppler for PDF/PNG export (optional for core validation and PPTX rendering)

### Install

```bash
git clone https://github.com/guoweiwang0305-svg/ppt-design-engine.git
cd ppt-design-engine

uv sync --extra dev
uv run ppt-engine --help
```

### Validate and render an example

```bash
# Validate the sample Design IR
uv run ppt-engine validate examples/minimal-slide.json

# Render an editable PowerPoint file
uv run ppt-engine render examples/minimal-slide.json --output build/demo.pptx

# Export PDF and page PNGs (requires LibreOffice + Poppler)
uv run ppt-engine export build/demo.pptx --output-dir build/export

# Run the test suite
uv run pytest
```

### Explore design intelligence

```bash
# Rank visual patterns against an information graph
uv run ppt-engine rank-patterns examples/five-channel-information-graph.json

# Compile an information graph into a layout plan
uv run ppt-engine compile-layout graph.json gen.kpi.executive_dashboard

# Run the explainable quality loop
uv run ppt-engine quality-loop build/design_ir/compiled-slide.json \
  --output-dir build/quality \
  --max-rounds 4
```

For all available commands and exact input contracts, use `uv run ppt-engine --help` and the linked implementation notes.

## Architecture

The engine is organized around a renderer-independent representation:

| Layer | Responsibility |
|---|---|
| Content & evidence | Claims, narrative, source material and data |
| Semantic Design IR | Typed nodes, relationships, geometry intent and references |
| Design Director | Design strategy, visual grammar and candidate selection |
| Layout engine | Slot assignment, geometry and constrained optimization |
| Renderer hub | Editable PPTX output and optional external adapters |
| Visual QA | Structural checks, rendered diagnostics and acceptance evidence |

See [Architecture 1.0](docs/ARCHITECTURE.md) for the system boundary and responsibility split.

## Repository map

```text
.
├── src/ppt_engine/       # Python package and CLI
├── schemas/              # Machine-readable contracts
├── docs/                 # Architecture, specifications and roadmap
├── design_profiles/      # Reusable style profiles
├── visual_grammars/      # Information-to-visual rules
├── visual_patterns/      # Layout and pattern catalogs
├── visual_rules/         # Chart, icon and quality rules
├── examples/             # Minimal and domain-oriented examples
├── reference_data/       # Review metadata and reference annotations
├── tests/                # Automated tests
└── tools/                # Expert review utilities
```

Start at the [documentation index](docs/INDEX.md) for a guided reading path.

## Design principles

1. **Logic before decoration.** Understand the claim and information relationship before choosing a layout.
2. **Information relationship before template.** Comparison, hierarchy, process and causality need different visual grammars.
3. **One canonical IR.** Reasoning, validation and renderers share stable node identities and contracts.
4. **AI decides; code constrains and verifies.** Do not delegate deterministic integrity checks to prompts.
5. **Rendered output is the visual source of truth.** Source geometry alone cannot establish visual quality.
6. **Quality gates can reject a page.** A successful export is not proof of a successful slide.
7. **Do not solve density by shrinking type first.** Reconsider hierarchy, grouping or page scope.
8. **Human review stays in the loop.** Heuristics and pixel metrics are evidence, not aesthetic authority.

## Current limitations

This repository is an actively evolving engineering foundation, not a claim of a finished autonomous PPT agent.

- Full-deck narrative composition and sequencing are not yet complete.
- Agent/provider orchestration and a production Pitch adapter are not yet integrated.
- Native chart and image rendering coverage is incomplete.
- Visual critics are explainable heuristics; they do not fully understand chart meaning, image semantics or aesthetic quality.
- Existing-deck beautification is a planned workflow, not a completed end-to-end feature.

See the [roadmap](docs/ROADMAP.md) for status and next milestones.

## Documentation

- [Documentation index](docs/INDEX.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Engineering decisions](docs/DECISIONS.md)
- [Design Director](docs/DESIGN_DIRECTOR.md)
- [Layout engine](docs/LAYOUT_ENGINE.md)
- [Implementation specifications](docs/INDEX.md#implementation-specifications)
- [Roadmap](docs/ROADMAP.md)

## Development

```bash
uv sync --extra dev
uv run pytest
uv run ruff check src tests
```

Please keep new modules typed, deterministic where possible, covered by tests and explicit about their limitations. See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution conventions.

## Project status

The project is under active development. Interfaces and schemas may evolve before a stable release. Version **0.1.0** describes the current package baseline, not feature completeness.

## License

No license has been declared yet. Until a license is added, all rights remain with the copyright holder; do not assume the code is available for unrestricted reuse.
