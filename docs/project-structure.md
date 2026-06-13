# Banyan 项目结构规划

## 1. 结构目标

Banyan 的项目结构必须服务于三个目标：

- `spec/` 是跨语言、跨平台的事实源。
- `reference/ts/` 是第一阶段参考实现，不是架构中心。
- `runtimes/*` 是后续多语言 runtime 的接入入口，不在第一阶段铺开完整工程。

项目结构不能暗示 Banyan 是 TypeScript-only 项目。Studio 使用 TypeScript 技术栈，runtime contract 不绑定 TypeScript。

## 2. 顶层结构

```text
banyan/
  README.md
  LICENSE
  docs/
  spec/
  reference/
  apps/
  runtimes/
  tooling/
  docker/
```

顶层目录职责：

- `docs/`：需求、概要设计、技术选型、项目结构、后续 ADR。
- `spec/`：FlowDsl、runtime、bridge、trace、adapter 的跨语言规范和 fixtures。
- `reference/`：参考实现。第一阶段只放 TypeScript。
- `apps/`：可运行应用，包括 Studio 和端到端 examples。
- `runtimes/`：多语言 runtime 实现入口。第一阶段只放 README 和兼容目标。
- `tooling/`：一致性测试、脚本、生成器、开发工具。
- `docker/`：本地开发和示例运行容器配置。

## 3. `docs/`

```text
docs/
  requirements.md
  high-level-design.md
  technology-selection.md
  project-structure.md
  adr/
```

职责：

- 保存产品和技术决策。
- 记录架构边界和非目标。
- 用 ADR 记录后续不可逆或高影响决策。

`docs/adr/` 可以后续添加，不需要第一阶段立即填充。

## 4. `spec/`

```text
spec/
  flowdsl/
    schema/
      flowdsl.schema.json
    examples/
      minimal.flow.json
      hybrid-handoff.flow.json
    semantics.md
  runtime/
    contract.md
    execution-plan.schema.json
  bridge/
    contract.md
    handoff.schema.json
  trace/
    contract.md
    trace-event.schema.json
  adapters/
    contract.md
    model-adapter.md
    tool-adapter.md
    state-adapter.md
    transport-adapter.md
    trace-adapter.md
  fixtures/
    valid/
    invalid/
    plans/
    handoffs/
    traces/
    errors/
```

`spec/` 是 Banyan 的核心。

规则：

- 任何 runtime 实现都必须以 `spec/` 为准。
- `spec/` 不能 import `reference/ts`。
- `spec/` 中的 JSON Schema 和 fixtures 必须可被任意语言读取。
- 对 DSL 语义的修改必须同步更新 fixtures。

### 4.1 `spec/flowdsl/`

职责：

- 定义 FlowDsl 结构。
- 定义标准节点、边、state、partition、placement。
- 提供规范示例。
- 描述 JSON Schema 无法表达的语义规则。

### 4.2 `spec/runtime/`

职责：

- 定义 runtime 生命周期。
- 定义 execution plan。
- 定义节点执行状态机。
- 定义暂停、恢复、取消、错误和重试语义。

### 4.3 `spec/bridge/`

职责：

- 定义 client/server handoff 协议。
- 定义 resume token 语义。
- 定义 state snapshot 过滤要求。
- 定义跨端事件传递格式。

### 4.4 `spec/trace/`

职责：

- 定义 trace event 格式。
- 定义脱敏要求。
- 定义 run、node、handoff 的事件序列。

### 4.5 `spec/adapters/`

职责：

- 定义 model、tool、state、transport、trace adapter 契约。
- 只描述接口和行为，不绑定供应商。

### 4.6 `spec/fixtures/`

职责：

- 为 conformance tests 提供输入和期望输出。
- 保证不同语言 runtime 行为一致。

Fixtures 类型：

- `valid/`：合法 FlowDsl。
- `invalid/`：非法 FlowDsl 和期望诊断。
- `plans/`：规划输入和期望 execution plan。
- `handoffs/`：跨端 handoff 请求和响应。
- `traces/`：期望 trace 事件序列。
- `errors/`：错误、重试、终止场景。

## 5. `reference/`

```text
reference/
  ts/
    protocol/
    runtime-core/
    runtime-client/
    runtime-server-node/
    runtime-bridge/
    orchestrator-core/
```

`reference/` 存放参考实现。

规则：

- 第一阶段只实现 `reference/ts`。
- `reference/ts` 可以服务 Studio 和 examples。
- 其他语言 runtime 不复制 `reference/ts` 内部结构，只遵守 `spec/` 和 fixtures。
- 参考实现可以暴露 SDK，但它不是唯一 runtime。

### 5.1 `reference/ts/protocol`

职责：

- TypeScript 类型。
- JSON Schema 加载。
- Parser。
- Normalizer。
- Validator。
- Planner。

依赖边界：

- 可以读取 `spec/flowdsl` 和 `spec/fixtures`。
- 不能依赖 Studio。
- 不能依赖具体 runtime host。

### 5.2 `reference/ts/runtime-core`

职责：

- 解释执行引擎。
- run context。
- 节点生命周期。
- adapter interfaces。
- runtime events。

依赖边界：

- 依赖 `reference/ts/protocol`。
- 不绑定浏览器、Hono、React、Drizzle。

### 5.3 `reference/ts/runtime-client`

职责：

- JS/TS client runtime。
- 执行 `client` 节点和 client partition。
- 管理 client-visible state。
- 对接 bridge transport。

宿主目标：

- Browser。
- WebView。
- Electron。
- 任意 JS 前端框架。

### 5.4 `reference/ts/runtime-server-node`

职责：

- Node.js server runtime。
- 执行 `server` 节点和 server partition。
- 对接 model/tool/state/trace adapters。
- 校验 client handoff。

注意：

- 它不是 Hono 插件。
- Hono Studio API 可以调用它，但它不能依赖 Hono。

### 5.5 `reference/ts/runtime-bridge`

职责：

- TypeScript 版 bridge contract 实现。
- handoff request/response 校验。
- state visibility 过滤。
- resume token 处理。

### 5.6 `reference/ts/orchestrator-core`

职责：

- Studio 画布模型到 FlowDsl 的映射。
- DSL patch 生成。
- Validator diagnostics 整理。
- Execution plan 预览模型。

注意：

- 不执行生产 flow。
- 不维护私有 DSL 方言。

## 6. `apps/`

```text
apps/
  studio/
    api/
    web/
    db/
    public/
  examples/
    hybrid-basic/
    fixtures-runner/
```

### 6.1 `apps/studio`

Studio 使用：

- Hono。
- Drizzle。
- React。
- shadcn/ui。
- XYFlow。
- Docker。

职责：

- 编辑 FlowDsl。
- 可视化 FlowDsl。
- 调用 Validator。
- 展示 execution plan。
- 运行 example。
- 展示 trace。

建议子目录：

```text
apps/studio/
  api/
    routes/
    services/
    db/
  web/
    src/
      components/
      features/
      routes/
      lib/
  db/
    schema/
    migrations/
  public/
```

边界：

- `api/` 可以调用 `reference/ts`。
- `web/` 可以调用 Studio API 和前端 SDK。
- Studio 不保存与 DSL 不一致的私有流程模型。

### 6.2 `apps/examples`

职责：

- 端到端示例。
- 演示 client/server handoff。
- 演示 trace。
- 演示 fixture 运行。

第一阶段至少包含：

```text
apps/examples/hybrid-basic/
```

示例流程：

```text
client ui.collectInput
client transform.normalizeInput
server llm.classifyIntent
server tool.lookupKnowledge
server llm.composeAnswer
client ui.confirmAnswer
server tool.createRecord
end
```

## 7. `runtimes/`

```text
runtimes/
  dart/
    README.md
  jvm/
    README.md
  swift/
    README.md
  dotnet/
    README.md
  python/
    README.md
  go/
    README.md
```

`runtimes/` 是后续语言 runtime 的入口。

第一阶段规则：

- 不创建完整构建工程。
- 不引入各语言包管理器。
- 只放 README、兼容目标、实现状态和 conformance 接入说明。

每个 runtime README 至少说明：

- 支持平台。
- 目标兼容等级。
- 需要通过的 fixtures。
- 当前实现状态。
- 与 `spec/` 的关系。

建议状态枚举：

- `contract-only`
- `experimental`
- `compatible`
- `certified`

## 8. `tooling/`

```text
tooling/
  conformance/
    README.md
    manifest.json
  scripts/
```

### 8.1 `tooling/conformance`

职责：

- 运行跨语言一致性测试。
- 读取 `spec/fixtures`。
- 调用不同 runtime 的测试入口。
- 输出兼容报告。

第一阶段可以先支持 `reference/ts`。

后续每个 runtime 需要提供一个 adapter，让 conformance runner 能执行：

- validate。
- plan。
- run。
- handoff。
- trace export。

### 8.2 `tooling/scripts`

职责：

- 生成 schema。
- 校验 fixtures。
- 检查文档链接。
- 执行本地开发脚本。

## 9. `docker/`

```text
docker/
  Dockerfile.studio
  compose.yaml
```

职责：

- 启动 Studio。
- 启动本地数据库。
- 启动 example server。
- 提供一致的 demo 环境。

第一阶段不做 Kubernetes、Helm 或复杂生产部署。

## 10. 命名规则

项目名统一为 **Banyan**。

命名建议：

- npm scope 后续可使用 `@banyan-flow/*` 或 `@banyan/*`，具体发布前再定。
- 包名应表达职责，例如 `runtime-client`、`runtime-server-node`、`runtime-bridge`。
- 文档中使用 Banyan 指代项目。
- 使用 Agent Flow 指代领域概念。
- 使用 FlowDsl 指代协议语言。

避免：

- 用 AgentFlow 作为项目名。
- 用 TypeScript 包名表达跨语言架构边界。
- 在 runtime contract 中出现 Studio 专属概念。

## 11. 依赖边界

必须遵守：

```text
spec <- reference/ts <- apps/studio
spec <- runtimes/*
spec <- tooling/conformance
```

禁止：

- `spec/` 依赖 `reference/`。
- `reference/ts/runtime-core` 依赖 `apps/studio`。
- `runtimes/*` 依赖 `reference/ts` 内部代码。
- `apps/studio` 定义只有自己理解的 DSL 方言。

## 12. 第一阶段实际创建范围

第一阶段建议实际创建：

```text
docs/
spec/
reference/ts/
apps/studio/
apps/examples/hybrid-basic/
runtimes/*/README.md
tooling/conformance/
docker/
```

其中：

- `spec/` 需要有真实 schema、contract 文档和 fixtures。
- `reference/ts/` 需要能跑通端到端 example。
- `apps/studio/` 需要能编辑、校验、预览和查看 trace。
- `runtimes/*` 只需 README。

## 13. 不在第一阶段创建的内容

第一阶段不创建：

- 完整 Dart package。
- 完整 JVM Gradle/Maven 工程。
- 完整 Swift Package。
- 完整 .NET solution。
- 完整 Python package。
- 完整 Go module。
- Kubernetes 部署目录。
- 插件市场目录。
- 企业权限和租户模块。

这些内容等对应 runtime 或平台能力进入实现阶段后再创建，避免空架子过多。

