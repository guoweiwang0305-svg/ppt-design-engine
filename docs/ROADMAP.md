# Engineering Roadmap

This roadmap reflects the repository's current implementation notes and documented boundaries. A checked item means that a usable implementation or specification exists; it does **not** imply production-grade completeness.

## Status at a glance

| Workstream | Status | Notes |
|---|---|---|
| Core contracts and CLI foundation | Implemented baseline | Pydantic models, schemas, CLI and project lifecycle |
| Information-to-visual intelligence | Implemented baseline | Typed graph, visual grammar and explainable pattern ranking |
| Reference reverse engineering | Implemented baseline | Structured intake, PPTX parser and pattern mining |
| Visual pattern intelligence | Implemented baseline | Interpretable features and deterministic similarity |
| Insurance design rules | Specification available | Catalogs and quality schema; expert approval still required |
| Layout compilation | First-pass implementation | Geometry and connector routing need visual tuning |
| Layout and visual critics | Implemented heuristic baseline | Human review remains mandatory |
| Agent orchestration | Planned | Provider integration and multi-agent coordination |
| Complete deck production | Planned / partial foundation | Narrative sequencing and multi-page composition |
| Existing-deck beautification | Planned | Normalize and improve existing PPTX files end to end |

## P0 — Engineering foundation

- [x] Python package, `uv` dependency management and Typer CLI
- [x] Pydantic Design IR models and JSON Schema contracts
- [x] Persisted page lifecycle and project state
- [x] DataLedger registration, reference validation and cross-slide consistency helpers
- [x] Editable native PPTX rendering for the currently supported element set
- [x] PDF and per-page PNG export adapters
- [x] Pytest suite and GitHub Actions CI

## P0.5–P0.9 — Design intelligence and reference learning

- [x] Typed Information Graph and Visual Grammar contracts
- [x] Semantic visual-pattern catalog and transparent candidate ranking
- [x] Structured reference-slide annotation intake
- [x] PPTX reference parser for editable slide structures
- [x] Design-pattern mining with an expert review ledger
- [x] Interpretable visual feature extraction and deterministic similarity scoring
- [x] Insurance layout catalog, chart grammar, icon registry and page-quality schema

**Boundary:** pattern scores and mined candidates are screening aids. Production retrieval requires explicit expert approval and semantic mapping.

## P0.10 — Reference-to-production layout

- [x] Reference-page assetization workflow and review candidate package
- [x] First-pass 16:9 geometry catalog for the insurance layout families
- [x] Information Graph → slot plan → Design IR compilation path
- [x] DataLedger references required for metric nodes
- [ ] Calibrate slot geometry and connector routing against accepted visual benchmarks
- [ ] Expand layout coverage beyond the initial insurance-oriented catalog

## P0.11–P0.12 — Optimization and visual QA

- [x] Bounded, explainable text-fit optimization
- [x] Geometry, hierarchy, density and relation-routing diagnostics
- [x] Rendered PNG preflight and region-level raster diagnostics
- [x] Optional OCR-assisted text-region checks when Tesseract is installed
- [x] Human benchmark template and review protocol
- [ ] Populate benchmark labels and report measured precision / recall
- [ ] Add robust visual regression across representative slide families
- [ ] Improve chart-semantic and image-semantic review through dedicated evaluators

## P1 — Agent and project orchestration

- [ ] Content research, evidence collection and claim verification agent
- [ ] Narrative and page-level content architect
- [ ] Design and layout production agent
- [ ] Project director coordinating page states, dependencies and rework
- [ ] Human approval gates and auditable decision records
- [ ] Provider abstraction for model APIs

## P2 — Complete presentation production

- [ ] Multi-page narrative planning and story arc validation
- [ ] Cross-page consistency for titles, terminology, style and data
- [ ] Native chart rendering and semantic chart validation
- [ ] Image placement, crop selection and provenance tracking
- [ ] Theme, typography, grouping and advanced PowerPoint element support
- [ ] Full-deck PPTX / PDF / PNG delivery with a visual QA report

## P3 — Existing-deck beautification

- [ ] Parse an existing PPTX and preserve editable content
- [ ] Detect inconsistent titles, typography, alignment, spacing and page structure
- [ ] Recommend and apply controlled style normalization
- [ ] Improve chart readability and image placement / cropping
- [ ] Compare before-and-after renders and retain a change log
- [ ] Require review for semantic or high-impact layout changes

## P4 — External production adapters

- [ ] Publish a capability matrix for native PPTX and Pitch
- [ ] Map Design IR to supported external-editor structures
- [ ] Re-read exported files and verify content / layout integrity
- [ ] Report unsupported features rather than silently dropping them

## P5 — Reference and preference learning

- [ ] Curate approved / rejected reference pages with provenance
- [ ] Add A/B review and expert scoring workflows
- [ ] Calibrate pattern-ranking weights against human judgments
- [ ] Version named Style DNA profiles, including GCL
- [ ] Track quality changes across benchmark revisions

## Release discipline

Before calling a milestone complete:

1. Document the scope and known limitations.
2. Add or update schema and CLI examples.
3. Add automated tests for deterministic behavior.
4. Run the test suite and static checks.
5. Render representative slides and inspect the actual output.
6. Record human-review results separately from heuristic scores.
