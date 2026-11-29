# Documentation

Use this page as the entry point to the PPT Design Engine documentation.

## Start here

| If you want to… | Read |
|---|---|
| Understand the system boundary and AI/code responsibilities | [Architecture](ARCHITECTURE.md) |
| Understand design decisions and trade-offs | [Decisions](DECISIONS.md) |
| Understand how page-level design decisions are made | [Design Director](DESIGN_DIRECTOR.md) |
| Understand layout generation and geometry | [Layout Engine](LAYOUT_ENGINE.md) |
| See what is implemented and what comes next | [Engineering Roadmap](ROADMAP.md) |
| Review the optional Pitch integration direction | [Pitch Adapter](PITCH_ADAPTER.md) |

## Implementation specifications

### Information and visual intelligence

- [P0.5 — Information-to-Visual Intelligence](P0_5_INFORMATION_TO_VISUAL_INTELLIGENCE.md)
- [P0.6 — Reference Reverse Engineering](P0_6_REFERENCE_REVERSE_ENGINEERING.md)
- [P0.7 — PPTX Reference Parser](P0_7_PPTX_REFERENCE_PARSER.md)
- [P0.8 — Design Pattern Mining](P0_8_DESIGN_PATTERN_MINING.md)
- [P0.9 — Visual Pattern Intelligence](P0_9_VISUAL_PATTERN_INTELLIGENCE.md)
- [P0.9B — Insurance Layout, Chart and Icon Rules](P0_9B_GENERALI_LAYOUT_CHART_ICON_RULES.md)

### Reference-to-production workflow

- [P0.10 — Reference to Production](P0_10_REFERENCE_TO_PRODUCTION.md)
- [P0.10A — Reference Assetization](P0_10A_REFERENCE_ASSETIZATION.md)
- [P0.10B — Geometric Layout Compiler](P0_10B_GEOMETRY_LAYOUT_COMPILER.md)
- [GCL × AIA — Provisional 35-page Review Report](GCL_AIA_35_PAGE_PROVISIONAL_REVIEW_REPORT.md)

### Optimization and quality assurance

- [P0.11 — Layout Optimization and Visual Critic](P0_11_LAYOUT_OPTIMIZATION_VISUAL_CRITIC.md)
- [P0.12 — Rendered Visual Critic](P0_12_RENDERED_VISUAL_CRITIC.md)
- [P0.12.1 — Expert Review and Model Benchmark](P0_12_EXPERT_REVIEW_AND_MODEL_BENCHMARK.md)

## Repository resources

- [Design profiles](../design_profiles/)
- [Visual grammars](../visual_grammars/)
- [Visual patterns](../visual_patterns/)
- [Visual rules](../visual_rules/)
- [JSON schemas](../schemas/)
- [Runnable examples](../examples/)
- [Expert review desk](../tools/expert_review_desk/)

## Reading convention

Implementation notes distinguish between shipped code, first-pass scaffolding, heuristic diagnostics, candidate specifications and planned work. A documented capability should not be interpreted as production validation unless its tests and human-review evidence are also available.
