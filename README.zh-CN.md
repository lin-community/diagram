# diagram

[English](README.md) | 简体中文

纯 Lin L2 图表与 DAG 自动布局引擎，面向流程图、状态机与系统架构拓扑图。100% 纯安全 Lin（零 `unsafe`、零 FFI，严格遵守 L2 分层且零 L3 依赖）。

## 安装

```toml
[dependencies]
"lin-community/diagram" = "0.1.0"
```

需要 Lin `>=0.22.0`，仅依赖 L1/L2 包：`lin-community/svg`、`lin-community/draw2d`、`lin-community/icons` 与 `lin-community/bytes`。

## 核心特性

- **完整图表数据模型（`src/model.lin`）**：
  - 节点支持多种几何形状（`Rectangle`、`RoundedRect`、`Diamond`、`Circle`、`Cylinder`、`Stadium`）、命名端口（`North`/`South`/`East`/`West`）、`icons` 矢量图标、样式与泳道/分组归属。
  - 有向边支持端口绑定、标签、虚线样式与箭头样式（`None`/`Normal`/`Open`/`Diamond`）。
- **Sugiyama 分层 DAG 自动布局（`src/layout.lin`）**：
  - 迭代三色 DFS 反馈弧反转破环。
  - Kahn 拓扑排序最长路径分层。
  - 多轮自上而下/自下而上重心法（Barycenter）交叉减少。
  - 居中坐标排布（支持 `TopToBottom` 与 `LeftToRight`）及泳道/分组包围盒自动计算。
- **正交避障路由与交互拾取（`src/routing.lin`）**：
  - 曼哈顿正交折线路由，支持节点包围盒避障与自环/回边通道。
  - 交互式编辑器拾取检测（`HitTestNode`、`HitTestEdge`、`HitTestGroup`）。
- **领域构建器（`src/builders.lin`）**：
  - 内置 `FlowchartBuilder`（流程图）、`StateMachineBuilder`（状态机）与 `ArchitectureBuilder`（架构拓扑与泳道）。
- **可扩展 `DiagramExporter` 依赖倒置接口（`src/export.lin`）**：
  - `pub trait DiagramExporter` 允许上层 L3/L4 包无侵入接入 PDF/DOCX/PPTX 导出，保持 `diagram` 严格 L2。
  - `SvgDiagramExporter`：结合 `icons` 矢量路径生成 XSS 安全 SVG，并通过 `svg.ParseSvg(..., true)` 校验。
  - `CanvasDiagramExporter`：基于 `draw2d` 与 `icons` 渲染抗锯齿 RGBA8888 位图。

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

在 Apple Silicon（`aarch64-macos`，`Lin 0.22.0-rc.1`，`lin bench . --opt speed --samples 5 --time 200ms`，`0 unsafe`，`pure: true`）上实测：

| 基准项 | `v0.1.1` | `v0.1.2` | 加速比 | 吞吐量 | 内存 / 分配次数 |
| --- | --- | --- | --- | --- | --- |
| `BenchDiagramLayout200Nodes` | `1.9 ms`（`746.8 KB`，`6,222 allocs`） | **`431.5 us`** | **4.40×** | — | **`194.7 KB`，`699 allocs`**（分配减少 `8.90×`） |
| `BenchDiagramExportSvg` | `9.9 ms`（`3.0 MB`，`51,384 allocs`） | **`3.8 ms`** | **2.61×** | **`26.5 MB/s`** | **`1.7 MB`，`8,900 allocs`**（分配减少 `5.77×`） |

## 许可证

采用 Apache-2.0 许可证，详见 [LICENSE](LICENSE)。
