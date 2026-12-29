# diagram

English | [简体中文](README.zh-CN.md)

Pure-Lin L2 diagram and DAG auto-layout engine for flowcharts, state machines, and architecture topologies. 100% pure safe Lin (zero `unsafe`, zero FFI, strictly L2 with zero L3 dependencies).

## Installation

```toml
[dependencies]
"lin-community/diagram" = "0.1.0"
```

Requires Lin `>=0.22.0`. Depends only on L1/L2 packages: `lin-community/svg`, `lin-community/draw2d`, `lin-community/icons`, and `lin-community/bytes`.

## Features

- **Rich Diagram Graph Model (`src/model.lin`)**:
  - Nodes with shapes (`Rectangle`, `RoundedRect`, `Diamond`, `Circle`, `Cylinder`, `Stadium`), named connection ports (`North`/`South`/`East`/`West`), vector icons (`icons`), styling, and swimlane/group membership.
  - Directed edges with port binding, labels, dashed strokes, and arrowheads (`None`/`Normal`/`Open`/`Diamond`).
- **Layered Sugiyama DAG Auto-Layout (`src/layout.lin`)**:
  - Iterative 3-color DFS feedback-arc cycle breaking.
  - Kahn topological longest-path layer assignment.
  - Multi-pass downward/upward barycenter crossing reduction.
  - Centered `TopToBottom` / `LeftToRight` coordinate placement and automatic swimlane/group container bounding boxes.
- **Orthogonal Edge Routing & Interactive Hit-Testing (`src/routing.lin`)**:
  - Manhattan orthogonal edge polylines with bounding-box obstacle avoidance and self-loop/back-edge channels.
  - Interactive editor hit-testing (`HitTestNode`, `HitTestEdge`, `HitTestGroup`).
- **Domain Builders (`src/builders.lin`)**:
  - `FlowchartBuilder`, `StateMachineBuilder`, and `ArchitectureBuilder` (with zones and `icons` glyphs).
- **Pluggable `DiagramExporter` DIP (`src/export.lin`)**:
  - `pub trait DiagramExporter` lets L3/L4 packages plug in PDF, DOCX, or PPTX exporters without coupling `diagram` to L3.
  - `SvgDiagramExporter`: emits XSS-safe SVG embedding `icons` vector paths, verified via `svg.ParseSvg(..., true)`.
  - `CanvasDiagramExporter`: renders crisp anti-aliased RGBA8888 bitmaps via `draw2d` and `icons`.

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

Verified on Apple Silicon (`aarch64-macos`, `Lin 0.22.0-rc.1`, `lin bench . --opt speed --samples 5 --time 200ms`, `0 unsafe`, `pure: true`):

| Benchmark | `v0.1.1` | `v0.1.2` | Speedup | Throughput | Memory / Allocs |
| --- | --- | --- | --- | --- | --- |
| `BenchDiagramLayout200Nodes` | `1.9 ms` (`746.8 KB`, `6,222 allocs`) | **`431.5 us`** | **4.40×** | — | **`194.7 KB`, `699 allocs`** (`8.90×` fewer allocs) |
| `BenchDiagramExportSvg` | `9.9 ms` (`3.0 MB`, `51,384 allocs`) | **`3.8 ms`** | **2.61×** | **`26.5 MB/s`** | **`1.7 MB`, `8,900 allocs`** (`5.77×` fewer allocs) |

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
