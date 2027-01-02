# diagram

English | [简体中文](README.zh-CN.md)

Pure-Lin L2 diagram and DAG auto-layout engine for flowcharts, state machines, and architecture topologies. 100% pure safe Lin (zero `unsafe`, zero FFI, strictly L2 with zero L3 dependencies).

## Installation

```toml
[dependencies]
"lin-community/diagram" = "0.1.4"
```

Requires Lin `>=0.22.0`. Depends only on L1/L2 packages: `lin-community/svg`, `lin-community/draw2d`, `lin-community/icons`, and `lin-community/bytes`.

## Features

- **Rich Diagram Graph Model (`src/model.lin`)**:
  - Nodes with shapes (`Rectangle`, `RoundedRect`, `Diamond`, `Circle`, `Cylinder`, `Stadium`), named connection ports (`North`/`South`/`East`/`West`), vector icons (`icons`), styling, and swimlane/group membership.
  - Directed edges with port binding, labels, dashed strokes, and arrowheads (`None`/`Normal`/`Open`/`Diamond`).
- **Layered Sugiyama DAG Auto-Layout (`src/layout.lin`, `src/layout_index.lin`, `src/layout_dag.lin`, `src/layout_crossing.lin`)**:
  - Iterative 3-color DFS feedback-arc cycle breaking with acyclic CSR fast path.
  - Kahn topological longest-path layer assignment and flat CSR layer grouping.
  - Multi-pass downward/upward barycenter crossing reduction with fixed-point early exit.
  - Centered `TopToBottom` / `LeftToRight` coordinate placement and automatic swimlane/group container bounding boxes.
- **Orthogonal Edge Routing & Interactive Hit-Testing (`src/routing.lin`, `src/routing_geom.lin`, `src/hittest.lin`)**:
  - Manhattan orthogonal edge polylines with bounding-box obstacle avoidance, monotonic layer-range pruning, and self-loop/back-edge channels.
  - Interactive editor hit-testing (`HitTestNode`, `HitTestEdge`, `HitTestGroup`).
- **Domain Builders (`src/builders.lin`)**:
  - `FlowchartBuilder`, `StateMachineBuilder`, `ArchitectureBuilder` (with zones and `icons` glyphs), and `SequenceBuilder`.
- **Pluggable `DiagramExporter` DIP (`src/export.lin`, `src/export_svg.lin`, `src/export_canvas.lin`)**:
  - `pub trait DiagramExporter` lets L3/L4 packages plug in PDF, DOCX, or PPTX exporters without coupling `diagram` to L3.
  - `SvgDiagramExporter`: emits XSS-safe SVG embedding `icons` vector paths, verified via `svg.SanitizeSvg` / `svg.SanitizeSvgInto`.
  - `CanvasDiagramExporter`: renders crisp anti-aliased RGBA8888 bitmaps via `draw2d` and `icons`.
- **Mermaid & Graphviz DOT Interop (`src/text_formats.lin`, `src/parse_mermaid.lin`, `src/parse_dot.lin`)**:
  - Deterministic `ExportMermaid` / `ExportDot`, `MermaidDiagramExporter` / `DotDiagramExporter`, and `ParseMermaid` / `ParseDot`.

## Quick Example

```lin
import diagram

var arch = diagram.ArchitectureBuilder.New("Service Map")
arch.Zone("prod", "Production")
arch.Gateway("gw", "Edge Gateway", .Some("prod"))
arch.Service("api", "Orders API", "server", .Some("prod"))
arch.Database("db", "Orders DB", .Some("prod"))
arch.Link("gw", "api", "HTTPS", false)
arch.Link("api", "db", "SQL", true)

let graph = try arch.Build()
let layout = try diagram.LayoutGraph(graph, diagram.LayoutConfig.Default())
let svgXml = try diagram.SvgDiagramExporter.New().ExportSvgString(layout)
```

## Benchmarks

Verified on Apple Silicon (`aarch64-macos`, `Lin 0.22.0`, `lin bench --opt speed --time 100ms --samples 3 .`, `0 unsafe`, `pure: true`):

| Benchmark | `v0.1.3` | `v0.1.4` | Delta | Throughput | Memory / Allocs |
| --- | --- | --- | --- | --- | --- |
| `BenchDiagramLayout200Nodes` | `564.8 us` (`194.7 KB`, `699 allocs`) | **`259.8 us`** | **`-54.0%`** (`2.17×`) | — | **`148.4 KB`, `604 allocs`** |
| `BenchDiagramExportSvg` | `3.7 ms` (`1.7 MB`, `8,900 allocs`) | **`2.2 ms`** | **`-41.3%`** (`1.70×`) | **`34.0 MB/s`** | **`231.5 KB`, `11 allocs`** (`809×` fewer allocs) |

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
