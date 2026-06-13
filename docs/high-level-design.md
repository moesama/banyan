# Banyan 概要设计

## 1. 设计目标

Banyan 第一阶段只解决一个核心问题：**把硬编码在前端和后端里的 Agent 流程，抽象成可校验、可规划、可跨端执行的 FlowDsl。**

概要设计采用“内核闭环优先”路线。第一版不追求完整平台能力，也不追求通用自治 Agent，而是先跑通以下闭环：

```text
FlowDsl -> validate -> build execution plan -> execute on client/server -> bridge handoff -> trace
```

只要这个闭环成立，后续可视化编排、AI 辅助编辑、领域模板和更多运行时都可以在稳定内核上扩展。

## 2. 第一性原则

### 2.1 FlowDsl 是事实源

FlowDsl 是系统唯一事实源。可视化编辑器、AI 辅助编辑器、运行时和调试工具都围绕 FlowDsl 工作。

这意味着：

- Studio 不能维护一套独立于 DSL 的隐藏流程模型。
- AI 不能直接修改运行时状态，只能产生 DSL patch 或完整 DSL 草案。
- Runtime 不能依赖 UI 私有结构执行流程。
- Trace 必须能映射回 DSL 中的 flow、node、edge 和 partition。

### 2.2 运行时执行确定语义

第一版运行时只执行 FlowDsl 中已经确定的流程语义，不承担自由规划和复杂自治决策。

运行时可以做：

- 按 execution plan 执行节点。
- 处理条件分支、等待、恢复、错误和重试。
- 在 client 和 server 之间交接执行权。
- 输出标准事件和 trace。

运行时不做：

- 自动重写 FlowDsl。
- 自动决定业务流程。
- 在没有 DSL 声明的情况下调用任意工具。
- 把模型输出当成新的流程结构直接执行。

### 2.3 跨端执行是核心模型

前后端分段执行不是插件能力，而是 Banyan 的核心设计约束。

协议层必须表达：

- 节点级执行位置。
- 区间级执行分区。
- 状态可见性。
- 敏感数据边界。
- 跨端 handoff 点。

运行时必须保证：

- 同一个 flow 可以在 client 和 server 间连续执行。
- handoff 前后的执行状态可恢复。
- client 不能接收后端私有状态。
- server 可以验证来自 client 的恢复请求。

### 2.4 Studio 是外壳

第一版 Studio 只服务 DSL 生产和调试，不承担运行时核心逻辑。

Studio 的职责是：

- 编辑 DSL。
- 可视化 DSL。
- 调用 Validator。
- 调用 AI 辅助能力生成 DSL patch。
- 展示 execution plan 和 trace。

Studio 不负责：

- 直接执行生产 flow。
- 保存与 DSL 不一致的流程结构。
- 内置重型低代码平台能力。
- 管理企业级租户、权限、审批和计费。

### 2.5 Adapter 隔离外部复杂度

模型、工具、状态存储、传输协议和 trace 后端都通过 adapter 接入。

核心规范只定义接口；参考实现只提供最小内置 adapter，避免第一版被供应商生态拖大。

## 3. 总体架构

Banyan 的架构边界不能等同于某一种语言的包边界。项目需要先定义跨语言、跨平台的协议和运行时契约，再提供一个或多个具体语言实现。

系统分为四组逻辑层：

```text
Protocol Layer
  - FlowDsl Specification
  - FlowDsl JSON Schema
  - Parser
  - Validator
  - Planner

Runtime Layer
  - Runtime Contract
  - Client Runtime Contract
  - Server Runtime Contract
  - Runtime Bridge Contract
  - Language-specific Runtime Implementations

Orchestration Layer
  - Orchestrator Core
  - Studio
  - AI Edit Adapter

Adapter Layer
  - Model Adapter
  - Tool Adapter
  - State Adapter
  - Transport Adapter
  - Trace Adapter
```

依赖方向必须保持单向。这里的依赖指逻辑依赖，不等同于某个 monorepo 中的 import 关系：

```text
Studio -> Orchestrator Core -> Protocol
Client Runtime Implementation -> Runtime Contract -> Protocol
Server Runtime Implementation -> Runtime Contract -> Protocol
Runtime Bridge Implementation -> Bridge Contract -> Protocol
Adapters -> Protocol-defined interfaces
```

Protocol 不依赖 Studio、Runtime 或具体 adapter。Runtime contract 不依赖具体语言、UI 框架或服务端框架。Studio 可以调用某个 runtime 实现做本地模拟，但模拟能力不能成为 Studio 私有实现。

## 4. 模块边界

### 4.1 Protocol Specification

协议规范定义所有核心类型和 DSL 规则，是跨语言实现的共同依据。

职责：

- 定义 FlowDsl 类型。
- 定义规范 JSON 表达。
- 定义语义规则。
- 定义标准节点类型。
- 定义 execution placement。
- 定义 partition。
- 定义事件和 trace 基础类型。
- 定义 parse、normalize、validate 的行为。
- 定义从 DSL 到 execution plan 的 planner 行为。

不负责：

- 执行节点。
- 调用模型。
- 调用工具。
- 管理 UI 状态。
- 做网络通信。

### 4.2 Runtime Contract

运行时契约定义所有 runtime 实现必须遵守的行为。它不是某一种语言的基类，而是可由 TypeScript、Python、Go、Swift、Kotlin、Rust 等实现的规范。

职责：

- 定义 Flow 加载流程。
- 定义 execution plan 消费方式。
- 定义节点执行生命周期。
- 定义 run context 结构。
- 定义 runtime event 语义。
- 定义暂停、恢复、取消、重试和错误语义。
- 定义 Model、Tool、State、Trace adapter 接口。

不负责：

- 规定具体编程语言。
- 规定具体线程、协程或事件循环模型。
- 绑定浏览器 API。
- 绑定 Node.js、Python、JVM 或其他服务框架。
- 实现具体模型供应商或数据库。

### 4.3 Client Runtime Implementation

前端运行时实现适配浏览器、WebView、小程序、移动端原生 UI 或其他客户端环境。

职责：

- 执行 `client` 节点。
- 执行被分配到 client 的 partition。
- 处理 UI 节点和 human 节点。
- 接收 server runtime 事件。
- 向 server runtime 发起 handoff。
- 过滤只允许前端可见的状态。

不负责：

- 执行 server-only 节点。
- 持有后端私有状态。
- 直接调用敏感工具。
- 绕过 server 验证恢复执行。

### 4.4 Server Runtime Implementation

后端运行时实现适配 Node.js、Python、Go、JVM、Rust 或其他服务端环境。

职责：

- 执行 `server` 节点。
- 执行被分配到 server 的 partition。
- 执行模型和工具调用。
- 管理持久化 run state。
- 校验 client handoff 请求。
- 输出完整 trace。

不负责：

- 绑定某一种语言或 HTTP 框架。
- 强制使用某一种数据库。
- 承担 Studio 后台的全部平台能力。

### 4.5 Runtime Bridge Contract

跨端交接契约定义 client/server 运行时之间的接续协议。它必须能通过 HTTP、WebSocket、SSE、RPC、原生桥接或其他传输实现承载。

职责：

- 定义 handoff request。
- 定义 handoff response。
- 定义 resume token。
- 定义状态过滤规则。
- 定义跨端事件转发格式。
- 提供默认序列化和校验逻辑。

不负责：

- 选择具体网络传输。
- 实现认证系统。
- 存储长期运行状态。

### 4.6 Orchestrator Core

编排核心给 Studio 和 AI 编辑能力使用。它可以有多种语言实现，但第一版可以优先提供 TypeScript 实现以服务 Web Studio。

职责：

- 管理画布模型和 DSL 之间的映射。
- 生成 DSL patch。
- 调用 Validator 获取诊断结果。
- 调用 Planner 生成 execution plan 预览。
- 提供节点模板和字段元数据。

不负责：

- 执行 flow。
- 维护私有 DSL 方言。
- 直接调用生产模型或工具。

### 4.7 Studio

Studio 是开发和调试工具，不是第一版平台主体。

职责：

- 提供 DSL 源码编辑。
- 提供基础画布视图。
- 展示 Validator 诊断。
- 展示 execution plan。
- 展示 trace。
- 调用 AI Edit Adapter 生成 patch。

MVP Studio 可以非常薄：先保证 DSL 编辑、校验、预览和示例运行闭环，不做复杂权限、多人协作和工作区管理。

## 5. FlowDsl 概念模型

FlowDsl v0.1 只保留执行闭环所需的最小概念：

```text
Flow
  - metadata
  - inputs
  - outputs
  - nodes
  - edges
  - state schema
  - runtime policy
  - partitions
```

### 5.1 Node

Node 是最小执行单元。

节点必须声明：

- `id`
- `type`
- `inputs`
- `outputs`
- `placement`
- `reads`
- `writes`
- `config`
- `onError`

MVP 标准节点控制在 8 类：

- `start`
- `end`
- `llm`
- `tool`
- `condition`
- `human`
- `ui`
- `transform`

并行、循环、子流程先不进入 v0.1 的必须实现范围，可以在 DSL 中预留扩展类型。

### 5.2 Edge

Edge 表示控制流和必要的数据映射。

MVP Edge 支持：

- 默认顺序边。
- 条件边。
- 错误边。

不在 MVP 中实现复杂事件图、动态边生成和运行时结构改写。

### 5.3 State

State 是 flow 执行上下文的受控集合。

每个 state field 需要声明：

- `type`
- `visibility`: `client | server | shared`
- `persistence`: `memory | durable`
- `sensitivity`: `public | internal | sensitive`

节点只能读写自己声明过的 state field。Validator 必须检查节点读写范围。

### 5.4 Placement

Placement 描述节点可执行位置。

MVP 支持：

- `client`
- `server`
- `either`

`partition` 不作为节点 placement 的直接枚举值，而是由 partitions 覆盖节点集合。这样可以避免节点语义和分区语义混在一起。

### 5.5 Partition

Partition 描述一段连续子图的执行位置。

字段包括：

- `id`
- `placement`
- `entryNodeId`
- `exitNodeId`
- `nodeIds`
- `inputs`
- `outputs`
- `statePolicy`
- `handoffPolicy`

Validator 必须检查 partition 是否形成可执行连续区间，不能跨越未声明的 server-only 或 client-only 约束。

## 6. Execution Plan

运行时不直接按原始 DSL 盲目执行，而是先由 Planner 生成 execution plan。

Execution plan 是 FlowDsl 的执行视图，主要解决：

- 从哪个节点开始。
- 每个节点在哪一端执行。
- 哪些节点组成 partition。
- 何时需要 handoff。
- 每个 handoff 需要传递哪些 state。
- 错误路径如何走。

Planner 输入：

- 已 normalize 的 FlowDsl。
- 当前 runtime target: `client | server | hybrid`。
- 可用 adapter 能力。

Planner 输出：

- `planId`
- `steps`
- `handoffs`
- `stateAccess`
- `diagnostics`

Planner 只做静态规划，不调用模型，不执行工具，不访问业务数据。

## 7. 执行流程

### 7.1 启动执行

1. 宿主应用加载 FlowDsl。
2. Protocol Validator 校验 DSL。
3. Planner 生成 execution plan。
4. Runtime 创建 run context。
5. Runtime 从 start 节点开始执行。
6. 每个节点执行后发出 event。
7. 到达跨端边界时触发 Runtime Bridge。
8. 另一端 runtime 校验 resume token 并继续执行。
9. Flow 到达 end 节点后完成。

### 7.2 Client 到 Server Handoff

Client runtime 在遇到 server 节点或 server partition 时发起 handoff。

请求包含：

- `flowId`
- `runId`
- `currentNodeId`
- `targetNodeId`
- `visibleStateSnapshot`
- `completedStepIds`
- `resumeToken`

Server runtime 需要验证：

- flow 版本一致。
- runId 合法。
- resumeToken 有效。
- targetNodeId 是合法下一步。
- client 传来的 state 没有越权字段。

### 7.3 Server 到 Client Handoff

Server runtime 在遇到 UI 节点、human 节点或 client partition 时返回 handoff。

响应包含：

- `nextNodeId`
- `clientStateSnapshot`
- `eventCursor`
- `resumeToken`
- `uiPayload`

Client runtime 接收后恢复执行，只能访问 `client` 和 `shared` 可见状态。

## 8. 错误处理

错误处理分三层：

### 8.1 DSL 结构错误

由 Validator 处理。

示例：

- 节点 ID 重复。
- 边指向不存在节点。
- state 读写未声明。
- partition 不连续。
- client partition 包含 server-only 节点。

这类错误阻止执行。

### 8.2 Plan 生成错误

由 Planner 处理。

示例：

- adapter 能力不足。
- placement 无法满足。
- handoff 边界缺少可传递 state。
- 错误路径不可达。

这类错误阻止执行，但可以给 Studio 提供修复建议。

### 8.3 Runtime 执行错误

由 Runtime 处理。

示例：

- 模型调用失败。
- 工具调用超时。
- 用户取消。
- 网络中断。
- resume token 失效。

Runtime 根据节点 `onError` 策略决定重试、跳转错误边、暂停或终止。

## 9. 可观测性

Trace 是第一版必须能力，不是后续附加能力。没有 trace，跨端执行无法调试。

每次执行产生：

- `run.started`
- `node.started`
- `node.completed`
- `node.failed`
- `handoff.requested`
- `handoff.completed`
- `flow.completed`
- `flow.failed`

Trace 事件必须包含：

- `flowId`
- `runId`
- `nodeId`
- `placement`
- `timestamp`
- `duration`
- `inputSummary`
- `outputSummary`
- `error`

敏感 state 不能进入默认 trace，只能记录摘要或脱敏信息。

## 10. AI 辅助编辑边界

AI 辅助编辑第一版只做 DSL 编辑助手，不进入运行时决策链路。

AI 输入：

- 用户自然语言意图。
- 当前 FlowDsl。
- Validator diagnostics。
- 可用节点模板。

AI 输出：

- DSL patch。
- 解释文本。
- 风险提示。

AI 输出必须经过：

1. Patch apply。
2. DSL normalize。
3. DSL validate。
4. 用户确认。

AI 不允许：

- 直接执行 flow。
- 直接调用生产工具。
- 直接修改运行中 run context。
- 绕过 Validator 保存结果。

## 11. Studio MVP

Studio MVP 只做四件事：

1. 编辑 DSL。
2. 可视化展示节点和边。
3. 展示校验错误和 execution plan。
4. 运行示例 flow 并查看 trace。

第一版不做：

- 多人协作。
- 账号系统。
- 权限中心。
- 审批流。
- 版本发布平台。
- 插件市场。
- 复杂画布交互。

这保证 Studio 不会吞掉协议层和运行时的设计资源。

## 12. MVP 技术形态

MVP 需要同时满足两个目标：

1. 协议和运行时契约必须跨语言、跨平台。
2. 第一阶段需要一个足够快的参考实现跑通端到端闭环。

因此，MVP 采用“规范优先 + TypeScript 参考实现”的技术形态。

### 12.1 规范产物

规范产物不绑定 TypeScript。

必须包含：

- FlowDsl v0.1 specification。
- FlowDsl JSON Schema。
- Runtime Contract。
- Runtime Bridge Contract。
- Trace Event Contract。
- Adapter Contract。
- Conformance fixtures。

Conformance fixtures 用来保证不同语言实现对同一份 DSL、plan、handoff 和 trace 的理解一致。

### 12.2 TypeScript 参考实现

第一版建议先提供 TypeScript reference implementation。

原因：

- FlowDsl 类型可以直接服务前端和 Node.js 后端。
- Client runtime 和 Node.js server runtime 可以共享实现代码。
- Studio 可以复用 protocol 类型和 validator。
- 早期更容易跑通跨端 example。

但 TypeScript reference implementation 不是协议边界，也不是未来 runtime 的唯一实现。

### 12.3 多语言实现路径

后续语言实现应通过 conformance tests 接入，而不是复制 TypeScript 内部结构。

候选 runtime：

- Browser/WebView runtime。
- Node.js runtime。
- Python server runtime。
- Go server runtime。
- JVM server runtime。
- Swift/Kotlin client runtime。

不同语言实现必须遵守同一套 FlowDsl、execution plan、handoff 和 trace contract。

### 12.4 参考仓库结构

参考实现可以采用以下仓库结构：

```text
spec/
  flowdsl/
  runtime/
  bridge/
  trace/
  fixtures/
packages/
  protocol/
  runtime-core/
  runtime-client/
  runtime-server/
  runtime-bridge/
  orchestrator-core/
apps/
  studio/
  examples/
docs/
  requirements.md
  high-level-design.md
```

其中 `packages/*` 只是 TypeScript reference implementation 的组织方式，不代表 Banyan 的长期架构边界。

第一版可以先不引入复杂构建系统。只要能保证规范文档、schema 校验、类型检查、单元测试和示例运行即可。

## 13. MVP 验证场景

第一版只需要一个端到端示例：

```text
用户输入问题
  -> client: ui.collectInput
  -> client: transform.normalizeInput
  -> server: llm.classifyIntent
  -> server: tool.lookupKnowledge
  -> server: llm.composeAnswer
  -> client: ui.confirmAnswer
  -> server: tool.createRecord
  -> end
```

这个示例必须证明：

- FlowDsl 可以描述完整流程。
- Validator 能发现结构错误。
- Planner 能生成跨端 execution plan。
- Client runtime 能执行前端节点。
- Server runtime 能执行后端节点。
- Runtime Bridge 能完成双向 handoff。
- Trace 能还原执行过程。

如果这个示例跑不通，增加更多节点类型、Studio 功能或 AI 能力都没有意义。

## 14. 后续扩展方向

以下能力可以扩展，但不能阻塞 TypeScript reference implementation 的 MVP：

- 并行节点。
- 循环节点。
- 子流程。
- 多模型供应商内置适配。
- 多语言后端运行时的完整实现。
- 自动策略调度。
- 复杂可视化编排器。
- 模板市场。
- 企业权限和审计。
- 云端托管平台。

这些能力需要建立在协议、planner、runtime 和 trace 闭环稳定之后。

## 15. 关键设计决策

### 15.1 FlowDsl 主格式

MVP 建议以 JSON 作为规范格式，YAML 作为可选编辑格式。

原因：

- JSON 适合作为协议和测试快照。
- Schema 校验更直接。
- 前后端传输简单。
- YAML 可以提升人工编辑体验，但不作为唯一事实格式。

### 15.2 Runtime 策略

MVP 采用解释执行，而不是编译成独立代码。

原因：

- 更容易调试。
- 更适合 trace。
- 更容易支持暂停、恢复和跨端 handoff。
- 更容易快速迭代 DSL。

后续可以增加 compiler，把稳定 FlowDsl 编译成更高性能的目标执行计划。

### 15.3 Partition 表达

Partition 作为 Flow 级结构存在，不作为节点类型存在。

原因：

- 避免把执行部署信息混入业务节点。
- 便于同一组节点在不同环境下采用不同分区。
- 便于 Planner 检查 placement 冲突。

### 15.4 AI 编辑方式

AI 输出 patch，不直接输出最终覆盖文件。

原因：

- 方便审计变更。
- 方便用户确认。
- 方便 Validator 定位问题。
- 避免 AI 覆盖用户手写 DSL。

## 16. 风险与约束

### 16.1 DSL 过度设计

风险：一开始支持太多节点和控制结构，导致协议复杂但运行时跑不通。

约束：v0.1 只实现 8 类节点和 3 类边。

### 16.2 Studio 抢占内核复杂度

风险：过早做复杂画布、多用户和平台能力，导致核心运行时不稳定。

约束：Studio MVP 只做编辑、校验、预览、trace。

### 16.3 跨端状态不安全

风险：server 私有状态泄露到 client。

约束：state visibility 是协议级字段，Bridge 必须按 visibility 过滤。

### 16.4 AI 编辑不可控

风险：AI 生成的 DSL 难以审查或破坏流程。

约束：AI 只能输出 patch，且必须通过 Validator 和用户确认。

### 16.5 Adapter 生态膨胀

风险：第一版内置太多模型、工具和存储适配。

约束：核心只定义接口和最小 mock adapter，真实供应商适配后置。

## 17. 第一阶段完成定义

第一阶段完成时，项目应满足：

- 有 FlowDsl v0.1 specification 和 JSON Schema。
- 有 Runtime Contract、Bridge Contract、Trace Contract。
- 有 conformance fixtures，覆盖 validate、plan、handoff 和 trace。
- 有 Validator，能检查结构、placement、state visibility 和 partition。
- 有 Planner，能生成 hybrid execution plan。
- 有 TypeScript runtime reference implementation，能解释执行基础节点。
- 有 TypeScript client runtime，能执行 UI、human、transform 节点。
- 有 TypeScript Node.js server runtime，能执行 llm、tool、transform 节点。
- 有 TypeScript runtime bridge，能完成 client/server 双向 handoff。
- 有 trace，能展示完整执行路径。
- 有一个端到端 example。
- 有一个薄 Studio，可以编辑 DSL、查看 plan、运行 example、查看 trace。

不满足这些条件前，不进入平台化、模板市场或企业能力建设。
