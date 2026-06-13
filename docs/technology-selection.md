# Banyan 技术选型

## 1. 选型目标

Banyan 的技术选型服务于一个核心目标：**用最小工程复杂度跑通跨端 Agent Flow 闭环，同时保证运行时契约不被单一技术栈锁死。**

第一阶段需要完成：

- Studio 可以编辑、校验、预览和调试 FlowDsl。
- JS/TS 客户端运行时和 Node.js 服务端运行时可以作为参考实现跑通端到端示例。
- 协议、handoff、trace 和 adapter contract 可以被其他语言实现复用。
- 后续 runtime 可以通过一致性测试接入，而不是复制 TypeScript 内部实现。

## 2. 选型原则

### 2.1 Contract-first

协议和运行时契约优先于具体实现。

必须先定义：

- FlowDsl JSON Schema。
- Runtime Contract。
- Runtime Bridge Contract。
- Trace Event Contract。
- Adapter Contract。
- Conformance fixtures。

任何语言 runtime 都应以这些规范为依据，而不是以 TypeScript 参考实现的内部代码结构为依据。

### 2.2 Studio 与 Runtime 解耦

Studio 是 DSL 生产、调试和管理工具，不是 runtime 内核。

Studio 可以使用 TypeScript 技术栈快速建设，但这不意味着 Banyan runtime 只能运行在 TypeScript 或 Node.js 中。

### 2.3 参考实现先行

第一阶段只实现 JS/TS client runtime 和 Node.js server runtime。

原因：

- Studio 本身使用 Web 技术栈。
- JS/TS 可以同时覆盖浏览器和 Node.js。
- 最短路径验证 FlowDsl、Planner、Bridge 和 Trace 是否成立。

其他语言 runtime 进入兼容设计，但不进入第一阶段实现范围。

### 2.4 Conformance 而非代码复用

跨语言一致性依赖测试夹具和规范，不依赖共享 TypeScript 代码。

每个 runtime 实现必须通过：

- DSL parse fixtures。
- validation fixtures。
- execution plan fixtures。
- handoff fixtures。
- trace fixtures。
- error behavior fixtures。

## 3. Studio 技术栈

Studio 固定采用：

```text
Hono + Drizzle + React + shadcn/ui + XYFlow + Docker
```

### 3.1 Hono

Hono 用于 Studio 后端和本地开发 API。

选择理由：

- TypeScript 原生体验好。
- 轻量，适合第一阶段控制复杂度。
- 可运行在 Node.js、Bun、Deno、边缘运行时等环境。
- 路由和中间件模型简单，适合承载 Studio API、示例运行 API、AI edit API。

Studio 中 Hono 负责：

- FlowDsl 文件或数据库 CRUD API。
- Validator 和 Planner API。
- 示例运行 API。
- Trace 查询 API。
- AI edit API 的服务端代理。

Hono 不负责：

- 成为通用 Banyan server runtime 的唯一框架。
- 承担企业级网关、权限中心或多租户平台。

### 3.2 Drizzle

Drizzle 用于 Studio 的结构化数据访问。

选择理由：

- TypeScript 类型体验好。
- 比重型 ORM 更轻。
- 迁移和 SQL 表达清晰。
- 适合第一阶段存储 Flow 元数据、运行记录、trace 摘要和用户配置。

Studio MVP 数据模型控制在：

- flow definitions。
- flow versions。
- example runs。
- trace events。
- settings。

第一阶段不做复杂企业数据模型，例如组织、租户、角色、审批、计费。

### 3.3 React

React 用于 Studio 前端。

选择理由：

- 生态成熟。
- 与 shadcn/ui、XYFlow 集成自然。
- 适合构建 DSL 编辑器、画布、配置面板和 trace 面板。

React 只用于 Studio，不是客户端 runtime 的强制宿主。JS/TS client runtime 应能被 React、Vue、Svelte、原生 Web 或其他 JS 宿主接入。

### 3.4 shadcn/ui

shadcn/ui 用于 Studio UI 组件体系。

选择理由：

- 组件以源码形式进入项目，便于长期维护。
- 基于 Radix 和 Tailwind，适合构建工具型界面。
- 与 React 技术栈匹配。

Studio UI 设计约束：

- 使用 shadcn 组件组合，不自造基础控件。
- 工具栏、表单、对话框、面板、表格、空状态、提示信息优先使用组件库。
- 颜色和样式使用语义 token，避免硬编码视觉风格。
- 第一阶段 UI 以工程效率和信息密度为主，不做营销化页面。

### 3.5 XYFlow

XYFlow 用于 Studio 流程画布。

选择理由：

- 面向节点图编辑场景成熟。
- 支持自定义节点、边、连接、布局和交互。
- 与 React 集成成熟。
- 能满足 FlowDsl 节点和边的可视化表达。

XYFlow 在 Studio 中只负责画布交互和视图状态。FlowDsl 仍然是事实源，画布模型必须能和 DSL 双向同步。

### 3.6 Docker

Docker 用于本地开发、示例运行和后续部署封装。

选择理由：

- 降低本地启动复杂度。
- 便于提供数据库、Studio、示例服务的一键环境。
- 便于后续运行 conformance tests。

第一阶段 Docker 只服务开发和 demo，不设计复杂生产编排。

## 4. 协议与规范技术选型

### 4.1 主协议格式

FlowDsl 规范格式采用 JSON。

原因：

- 跨语言支持最好。
- 适合 JSON Schema 校验。
- 适合网络传输。
- 适合作为 conformance fixture。

YAML 可作为 Studio 编辑体验增强，但必须 normalize 成规范 JSON 后再校验和执行。

### 4.2 Schema

FlowDsl 使用 JSON Schema 描述结构。

JSON Schema 负责：

- 字段类型。
- 必填字段。
- 枚举值。
- 基础结构约束。

JSON Schema 不负责全部语义校验。复杂规则由 Validator 实现，例如：

- 节点引用是否存在。
- partition 是否连续。
- state visibility 是否越权。
- placement 是否冲突。
- edge 是否可达。

### 4.3 Contract 文档

Runtime、Bridge、Trace、Adapter 需要有独立规范文档。

这些文档应描述：

- 输入输出结构。
- 生命周期。
- 错误语义。
- 安全边界。
- 必须通过的一致性测试。

## 5. Runtime 技术选型

### 5.1 Runtime 分层

Runtime 分为三类产物：

```text
Runtime Contract
  - 语言无关规范

Reference Runtime
  - JS/TS client runtime
  - Node.js server runtime

Language Runtime
  - Dart/Flutter
  - Java/Kotlin
  - Swift
  - C#
  - Python
  - Go
```

Runtime Contract 是稳定边界。Reference Runtime 用来验证设计。Language Runtime 后续按实际需求逐步实现。

### 5.2 客户端 Runtime 兼容目标

客户端 runtime 目标兼容：

- JavaScript / TypeScript。
- Dart / Flutter。
- Java / Kotlin。
- Swift。
- C#。

不同客户端平台的侧重点不同：

- JS/TS：Web、WebView、Electron、桌面 Web 应用。
- Dart/Flutter：跨平台移动端和桌面端。
- Java/Kotlin：Android、JVM 客户端。
- Swift：iOS、macOS。
- C#：Unity、.NET MAUI、Windows 客户端。

第一阶段只实现 JS/TS client runtime。其他客户端 runtime 先通过 contract 和 fixtures 保持可实现性。

### 5.3 服务端 Runtime 兼容目标

服务端 runtime 目标兼容：

- Python。
- Node.js。
- Go。
- Java / Kotlin。
- C#。

不同服务端平台的侧重点不同：

- Python：AI 工程、数据处理、模型和工具生态。
- Node.js：Web 应用集成、Studio reference runtime。
- Go：高并发服务、轻量部署。
- Java/Kotlin：企业服务和 JVM 生态。
- C#：.NET 企业应用和 Windows/.NET 生态。

第一阶段只实现 Node.js server runtime。Python server runtime 可以作为第二优先级，因为垂直领域 AI 应用常见 Python 工具链。

### 5.4 不采用统一 WASM Runtime 作为 MVP 核心

WASM 可以作为未来优化方向，但不作为第一阶段 runtime 统一方案。

原因：

- 各平台需要接入不同 UI、网络、存储、权限和工具能力。
- Banyan 的复杂点在宿主集成和 handoff 语义，不只是计算逻辑复用。
- 强行用 WASM 统一 runtime 会增加调试、adapter 和宿主桥接复杂度。

MVP 以 contract 和 conformance tests 保证一致性，而不是以 WASM 强制共享执行内核。

## 6. Adapter 技术选型

Adapter 是跨语言 runtime 的扩展点。

第一阶段定义接口，不内置完整生态。

### 6.1 Model Adapter

职责：

- LLM 调用。
- Structured output。
- Streaming。
- Tool calling。

第一阶段提供 mock model adapter 和一个最小真实 adapter 示例即可。

### 6.2 Tool Adapter

职责：

- 执行工具调用。
- 声明输入输出 Schema。
- 声明 placement 和权限要求。
- 返回同步、异步或流式结果。

第一阶段提供 mock tool adapter 和示例 knowledge lookup / create record 工具。

### 6.3 State Adapter

职责：

- 内存状态。
- 持久化状态。
- snapshot。
- resume。
- state visibility filtering。

第一阶段：

- Client runtime 使用内存状态。
- Node server runtime 使用内存状态和可选 SQLite/Drizzle 持久化。

### 6.4 Transport Adapter

职责：

- 承载 Runtime Bridge。
- 支持 handoff request / response。
- 支持事件流。

第一阶段：

- Studio example 使用 HTTP + SSE。
- WebSocket 可后置。

### 6.5 Trace Adapter

职责：

- 接收 trace events。
- 存储 trace。
- 查询 trace。
- 导出 trace fixtures。

第一阶段：

- 内存 trace adapter。
- Studio 使用 Drizzle 存储示例 run trace。

## 7. Conformance 策略

跨语言 runtime 必须通过一致性测试。

### 7.1 Fixtures 类型

需要维护以下 fixture：

- `flow.valid.json`：合法 FlowDsl。
- `flow.invalid.json`：非法 FlowDsl。
- `plan.expected.json`：期望 execution plan。
- `handoff.client-to-server.json`：客户端到服务端 handoff。
- `handoff.server-to-client.json`：服务端到客户端 handoff。
- `trace.expected.jsonl`：期望 trace 事件序列。
- `error.expected.json`：错误行为。

### 7.2 测试要求

每个语言 runtime 至少需要验证：

- 能解析规范 FlowDsl。
- 能拒绝非法 FlowDsl。
- 能生成一致 execution plan，或消费规范 execution plan。
- 能执行基础节点生命周期。
- 能按 contract 处理 handoff。
- 能输出一致 trace 事件。
- 能正确过滤 client 不可见 state。

### 7.3 兼容等级

Runtime 兼容等级分为：

- `contract-only`：只声明计划支持，还没有实现。
- `experimental`：能跑部分 fixtures。
- `compatible`：通过核心 fixtures。
- `certified`：通过完整 fixtures 和端到端示例。

第一阶段 JS/TS client runtime 和 Node.js server runtime 目标达到 `compatible`。

## 8. 第一阶段实现范围

第一阶段实现：

- FlowDsl JSON Schema。
- Validator。
- Planner。
- Runtime Contract 文档。
- Bridge Contract 文档。
- Trace Contract 文档。
- Adapter Contract 文档。
- Conformance fixtures。
- JS/TS client runtime。
- Node.js server runtime。
- Hono Studio API。
- React Studio。
- shadcn/ui 基础界面。
- XYFlow 画布。
- Drizzle 本地数据存储。
- Docker 本地开发环境。
- 一个端到端 example。

第一阶段不实现：

- Dart/Flutter runtime。
- Java/Kotlin runtime。
- Swift runtime。
- C# runtime。
- Python runtime。
- Go runtime。
- WASM 统一 runtime。
- 多租户平台。
- 插件市场。
- 生产级权限中心。

## 9. 后续语言优先级

### 9.1 客户端 Runtime 优先级

建议顺序：

1. JS/TS。
2. Dart/Flutter。
3. Swift。
4. Java/Kotlin。
5. C#。

理由：

- JS/TS 是 Studio 和 Web reference 的自然起点。
- Flutter 可以覆盖多端应用，适合垂直业务快速交付。
- Swift 和 Java/Kotlin 覆盖原生移动端。
- C# 覆盖 .NET MAUI、Unity 和 Windows 场景。

### 9.2 服务端 Runtime 优先级

建议顺序：

1. Node.js。
2. Python。
3. Go。
4. Java/Kotlin。
5. C#。

理由：

- Node.js 与第一阶段 Studio 和 reference runtime 共享生态。
- Python 对 AI、数据和工具生态最关键。
- Go 适合轻量高并发服务。
- Java/Kotlin 和 C# 面向企业系统集成。

## 10. 仓库组织建议

仓库应区分 spec、reference implementation 和 future runtimes。

建议结构：

```text
spec/
  flowdsl/
  runtime/
  bridge/
  trace/
  adapters/
  fixtures/

reference/
  ts/
    protocol/
    runtime-core/
    runtime-client/
    runtime-server-node/
    runtime-bridge/
    orchestrator-core/

apps/
  studio/
  examples/

runtimes/
  dart/
  jvm/
  swift/
  dotnet/
  python/
  go/

docs/
  requirements.md
  high-level-design.md
  technology-selection.md
```

`runtimes/*` 可以先只放 README 和兼容目标，不需要第一阶段全部实现。

## 11. 风险与约束

### 11.1 Studio 技术栈误导 runtime 边界

风险：外部贡献者误以为 Banyan 是 TypeScript-only 项目。

约束：文档、目录和 README 必须明确 `spec/` 是核心，`reference/ts` 是参考实现。

### 11.2 多语言目标导致范围扩张

风险：第一阶段试图同时实现多语言 runtime，导致核心闭环延期。

约束：第一阶段只实现 JS/TS client 和 Node.js server。其他语言只定义 contract 和 fixtures。

### 11.3 Studio 复杂度膨胀

风险：Studio 演变为重型低代码平台，拖慢协议和 runtime。

约束：Studio MVP 只做 DSL 编辑、画布展示、校验、plan 预览、example 执行和 trace。

### 11.4 Adapter 生态过早铺开

风险：过早支持大量模型、工具、数据库和传输协议。

约束：第一阶段只提供 mock adapter 和少量示例 adapter。

### 11.5 Conformance 不足

风险：不同语言 runtime 行为逐渐分裂。

约束：任何 runtime 达到 `compatible` 前必须通过核心 fixtures。

## 12. 技术选型结论

Banyan 技术路线确定为：

- Studio 使用 `Hono + Drizzle + React + shadcn/ui + XYFlow + Docker`。
- 协议层使用 JSON + JSON Schema + 语义 Validator。
- Runtime 采用 contract-first，不绑定语言。
- 第一阶段实现 JS/TS client runtime 和 Node.js server runtime。
- 多语言 runtime 通过 conformance fixtures 逐步接入。
- 不使用单一 TypeScript core 或 WASM 统一 runtime 作为跨语言兼容的前提。

这个选型能在第一阶段保持工程可落地，同时为后续跨平台 runtime 留出清晰边界。

