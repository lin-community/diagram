# Architecture — `diagram` (`v0.1.4`)

`diagram` is a pure-Lin (`[pure]`, `0 unsafe`, `0 FFI`) L2 diagram and DAG auto-layout engine implementing Sugiyama layered graph layout, obstacle-avoiding orthogonal edge routing, interactive hit-testing, domain builders, Mermaid/Graphviz DOT interop, and a pluggable `DiagramExporter` DIP contract.

## 1. DAG Layering & Module Layout

```text
L1/L2 Upstream Dependencies (strictly zero L3 deps):
  svg (>=0.1.0) · draw2d (>=0.2.0) · icons (>=0.1.0) · bytes (>=0.3.0)
                                 │
                                 ▼
diagram (v0.1.4, pure safe Lin, 0 unsafe, 0 FFI)
  ├── Core Model & Errors:       src/error.lin, src/model.lin
  ├── Sugiyama Layered Layout:   src/layout_index.lin, src/layout_dag.lin, src/layout_crossing.lin, src/layout.lin
  ├── Edge Routing & Picking:    src/routing_geom.lin, src/routing.lin, src/hittest.lin
  ├── Domain Builders:           src/builders.lin (Flowchart, StateMachine, Architecture, Sequence)
  ├── Text Format Interop:       src/text_formats.lin, src/parse_mermaid.lin, src/parse_dot.lin
  └── Pluggable Exporters (DIP): src/export.lin, src/export_svg.lin, src/export_canvas.lin
```

- **Strict L2 boundary**: `diagram` never imports L3 document crates (`pdf-gen`, `docx`, `pptx`, `report`). Instead, `pub trait DiagramExporter` (`src/export.lin`) inverts the dependency so upper layers can render `LayoutGraph` output into PDF, DOCX, PPTX, or custom targets.
- **Pipeline stages**: `Domain Builder / ParseMermaid / ParseDot` -> `DiagramGraph` (`src/model.lin`) -> `LayoutGraph` (`src/layout*.lin` + `src/routing*.lin`) -> `DiagramExporter` (`SvgDiagramExporter`, `CanvasDiagramExporter`, `MermaidDiagramExporter`, `DotDiagramExporter`) or interactive `HitTest*`.

## 2. Core Contracts & Invariants

- **Sugiyama Layered DAG Pipeline (`src/layout*.lin`)**:
  1. Iterative 3-color DFS feedback-arc cycle breaking (with an acyclic CSR fast path).
  2. Kahn topological longest-path layer assignment and flat CSR layer grouping.
  3. Multi-pass downward/upward barycenter crossing reduction with fixed-point early exit.
  4. Centered `TopToBottom` / `LeftToRight` coordinate placement plus automatic swimlane/group bounding boxes.
- **Orthogonal Routing & Hit-Testing (`src/routing*.lin`, `src/hittest.lin`)**: Manhattan orthogonal edge polylines with bounding-box obstacle avoidance, monotonic layer-range pruning, self-loop/back-edge channels, and interactive `HitTestNode` / `HitTestEdge` / `HitTestGroup`.
- **XSS-Safe SVG Output (`src/export_svg.lin`)**: Emits vector diagrams embedding `icons` paths and verifies output with `svg.SanitizeSvg` / `svg.SanitizeSvgInto`.
- **Measured Performance (`Lin 0.22.0`, `aarch64-macos`, `--opt speed`)**:
  - `BenchDiagramLayout200Nodes`: `259.8 us` median (`-54.0%` vs `v0.1.3`, `148.4 KB`, `604 allocs`).
  - `BenchDiagramExportSvg`: `2.2 ms` median (`-41.3%` vs `v0.1.3`, `34.0 MB/s`, `231.5 KB`, `11 allocs`).

## 3. Failure Modes & Degradation

- **Cyclic Graphs & Self-Loops**: Cycles are detected iteratively (no stack overflow risk from recursive DFS) and temporarily reversed during layering, then routed cleanly as back-edge channels or self-loops.
- **Malformed Mermaid / DOT Input**: `ParseMermaid` and `ParseDot` return typed errors from `src/error.lin` on invalid syntax, unknown references, or malformed edge definitions without panicking.
- **Missing Icons / Empty Graphs**: Unknown icon names or empty graphs degrade cleanly with bounded layout dimensions rather than crashing exporters.

## 4. Non-Goals

- **No L3 office/PDF codec coupling**: PDF, DOCX, and PPTX emission belong in upper-layer implementations of `DiagramExporter`.
- **No full-spec Mermaid.js / Graphviz Neato physics engine**: `diagram` focuses on deterministic layered Sugiyama DAGs, flowcharts, state machines, architecture maps, and sequence diagrams rather than force-directed spring layouts or Gantt/pie Mermaid extensions.
- **No interactive browser DOM runtime**: Hit-testing returns pure geometric query results for host UIs (`gui`, `gui-kit`, WASM canvas) to act upon.
