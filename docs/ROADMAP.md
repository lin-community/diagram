# Roadmap — `diagram`

## Evolution Stages

| Stage | Target | Scope & Deliverables | Dependency Prereqs |
| :--- | :--- | :--- | :--- |
| **Stage 1 (Done)** | `v0.1.0 - v0.1.3` | Graph model, Sugiyama layered layout, orthogonal edge routing, interactive hit-testing, 4 domain builders, `DiagramExporter` DIP, XSS-safe SVG & `draw2d` RGBA exporters, Mermaid & Graphviz DOT parsers/exporters. | `svg`, `draw2d`, `icons`, `bytes` |
| **Stage 2 (Done)** | `v0.1.4` | CSR fast-path & `LayoutGraph` / `SvgDiagramExporter` hot-path optimization (`259.8 us` 200-node layout `-54.0%`, `2.2 ms` SVG export `-41.3%` / `11 allocs`), `Lin 0.22.0` GA lockfile, Tier 2 four-piece documentation suite. | `Lin 0.22.0` GA |
| **Stage 3 (Planned)** | `v0.2.x` | Nested subgraphs / hierarchical compound layouts, edge-label overlap avoidance, optional spline/curved connector mode, and expanded Mermaid `stateDiagram-v2` / `sequenceDiagram` parser coverage. | Pure-Lin `svg` & `draw2d` |
| **Stage 4 (Pre-1.0)** | `v1.0.0` | Frozen `DiagramGraph`, `LayoutConfig`, `HitTest*`, and `DiagramExporter` DIP trait contracts with golden visual regression fixtures and large-graph (1,000+ node) budget guarantees. | Downstream L3 exporter consumers (`report`, `gui-kit`) |

## Quality Tier Exit Criteria (`C -> B -> A -> S`)

- **`C` (Prototype)**: Basic DAG layout and SVG emission work on acyclic test graphs.
- **`B` (Beta)**: Cycle breaking, orthogonal routing, hit-testing, Mermaid/DOT round-trip, and `draw2d` bitmap export pass unit tests.
- **`A` (Production Library — Current)**: Strictly L2 (`0` L3 deps), `0 unsafe`, `0 FFI`, every non-test `.lin` file `<= 600L`, `lin fmt --check`, `lin check --deny-warnings --include-tests`, `lin test --no-cache` pass, verified `Lin 0.22.0 --opt speed` benchmarks (`259.8 us` layout / `2.2 ms` SVG at `34.0 MB/s`), complete Tier 2 docs (`README*.md`, `docs/ARCHITECTURE.md`, `docs/ROADMAP.md`, `llms.txt`).
- **`S` (Flagship Hardened)**: Adversarial deeply-cyclic / pathological dense-graph & untrusted Mermaid/DOT fuzzing harness, sustained multi-minute concurrent `--race` stress soak, and `0 breaking` `semver-check` across releases.
