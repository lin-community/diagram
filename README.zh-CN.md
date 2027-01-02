# diagram

[English](README.md) | 简体中文

纯 Lin L2 图表与 DAG 自动布局引擎，面向流程图、状态机与系统架构拓扑图。100% 纯安全 Lin（零 `unsafe`、零 FFI，严格遵守 L2 分层且零 L3 依赖）。

## 安装

```toml
[dependencies]
"lin-community/diagram" = "0.1.4"
```

需要 Lin `>=0.22.0`，仅依赖 L1/L2 包：`lin-community/svg`、`lin-community/draw2d`、`lin-community/icons` 与 `lin-community/bytes`。

## 核心特性

- **完整图表数据模型（`src/model.lin`）**：
  - 节点支持多种几何形状（`Rectangle`、`RoundedRect`、`Diamond`、`Circle`、`Cylinder`、`Stadium`）、命名端口（`North`/`South`/`East`/`West`）、`icons` 矢量图标、样式与泳道/分组归属。
  - 有向边支持端口绑定、标签、虚线样式与箭头样式（`None`/`Normal`/`Open`/`Diamond`）。
- **Sugiyama 分层 DAG 自动布局（`src/layout.lin`、`src/layout_index.lin`、`src/layout_dag.lin`、`src/layout_crossing.lin`）**：
  - 迭代三色 DFS 反馈弧反转破环，无环 DAG 复用 CSR 缓冲区零多余拷贝。
  - Kahn 拓扑排序最长路径分层与扁平 CSR 分层存储。
  - 多轮自上而下/自下而上重心法（Barycenter）交叉减少与不动点早停。
  - 居中坐标排布（支持 `TopToBottom` 与 `LeftToRight`）及泳道/分组包围盒自动计算。
- **正交避障路由与交互拾取（`src/routing.lin`、`src/routing_geom.lin`、`src/hittest.lin`）**：
  - 曼哈顿正交折线路由，支持单调层区间剪枝、节点包围盒避障与自环/回边通道。
  - 交互式编辑器拾取检测（`HitTestNode`、`HitTestEdge`、`HitTestGroup`）。
- **领域构建器（`src/builders.lin`）**：
  - 内置 `FlowchartBuilder`（流程图）、`StateMachineBuilder`（状态机）、`ArchitectureBuilder`（架构拓扑与泳道）与 `SequenceBuilder`（时序图）。
- **可扩展 `DiagramExporter` 依赖倒置接口（`src/export.lin`、`src/export_svg.lin`、`src/export_canvas.lin`）**：
  - `pub trait DiagramExporter` 允许上层 L3/L4 包无侵入接入 PDF/DOCX/PPTX 导出，保持 `diagram` 严格 L2。
  - `SvgDiagramExporter`：结合 `icons` 矢量路径生成 XSS 安全 SVG，并通过 `svg.SanitizeSvg` / `svg.SanitizeSvgInto` 流式校验与清洗。
  - `CanvasDiagramExporter`：基于 `draw2d` 与 `icons` 渲染抗锯齿 RGBA8888 位图。
- **Mermaid 与 Graphviz DOT 互通（`src/text_formats.lin`、`src/parse_mermaid.lin`、`src/parse_dot.lin`）**：
  - 支持 `ExportMermaid` / `ExportDot`、`MermaidDiagramExporter` / `DotDiagramExporter` 与 `ParseMermaid` / `ParseDot`。

## 快速示例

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

## 基准测试

在 Apple Silicon（`aarch64-macos`，`Lin 0.22.0`，`lin bench --opt speed --time 100ms --samples 3 .`，`0 unsafe`，`pure: true`）上实测：

| 基准项 | `v0.1.3` | `v0.1.4` | 变化 | 吞吐量 | 内存 / 分配次数 |
| --- | --- | --- | --- | --- | --- |
| `BenchDiagramLayout200Nodes` | `564.8 us`（`194.7 KB`，`699 allocs`） | **`259.8 us`** | **`-54.0%`**（`2.17×`） | — | **`148.4 KB`，`604 allocs`** |
| `BenchDiagramExportSvg` | `3.7 ms`（`1.7 MB`，`8,900 allocs`） | **`2.2 ms`** | **`-41.3%`**（`1.70×`） | **`34.0 MB/s`** | **`231.5 KB`，`11 allocs`**（分配减少 `809×`） |

## 许可证

采用 Apache-2.0 许可证，详见 [LICENSE](LICENSE)。
