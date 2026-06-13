# Banyan 项目计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement task-level plans derived from this document. This file is the project-level plan; each milestone should be broken into a focused implementation plan before code changes.

**Goal:** Build Banyan as a spec-first, cross-language Agent Flow project with a working TypeScript reference runtime, Studio, bridge, trace, and conformance foundation.

**Architecture:** Banyan is organized around `spec/` as the stable cross-language source of truth. `reference/ts/` proves the runtime model, `apps/studio/` provides DSL editing and debugging, and `runtimes/*` remains contract-only until the core fixtures and reference implementation are stable.

**Tech Stack:** FlowDsl JSON Schema, Runtime/Bridge/Trace/Adapter contracts, TypeScript reference implementation, Hono, Drizzle, React, shadcn/ui, XYFlow, Docker, conformance fixtures.

---

## 1. Planning Principles

### 1.1 First principles

Banyan should only expand when the core loop is proven:

```text
FlowDsl -> validate -> plan -> execute client/server -> bridge handoff -> trace -> conformance
```

Any work that does not strengthen this loop is deferred.

### 1.2 Scope control

First-stage work must not include:

- Full Dart/Flutter runtime.
- Full JVM runtime.
- Full Swift runtime.
- Full .NET runtime.
- Full Python runtime.
- Full Go runtime.
- Plugin marketplace.
- Enterprise tenant, permission, billing, or approval system.
- Cloud hosting platform.
- Kubernetes or Helm deployment.

### 1.3 Definition of progress

Progress is measured by executable compatibility, not document volume:

- Can a valid FlowDsl be parsed and validated?
- Can an invalid FlowDsl produce deterministic diagnostics?
- Can a hybrid execution plan be generated?
- Can the reference runtime execute a client/server flow?
- Can bridge handoff resume correctly?
- Can trace reconstruct execution?
- Can conformance fixtures prove behavior?

## 2. Project Stages

### Stage 0: Repository Foundation

**Purpose:** Create the repository skeleton and make Banyan's boundaries visible.

**Primary output:**

- Top-level directories from `docs/project-structure.md`.
- Basic README explaining Banyan, spec-first architecture, and first-stage scope.
- Minimal development conventions.

**Exit criteria:**

- Repository structure exists.
- `spec/` is visibly the core.
- `reference/ts/` is clearly labeled as a reference implementation.
- `runtimes/*` only contains README placeholders and compatibility status.

### Stage 1: Specification Foundation

**Purpose:** Define FlowDsl v0.1 and the contract documents needed by all runtimes.

**Primary output:**

- FlowDsl JSON Schema.
- FlowDsl semantics document.
- Runtime Contract.
- Bridge Contract.
- Trace Contract.
- Adapter Contract.
- Initial valid and invalid fixtures.

**Exit criteria:**

- A minimal hybrid FlowDsl example exists.
- Schema validation can distinguish basic valid/invalid documents.
- Semantic rules are written for placement, partitions, state visibility, edges, and diagnostics.
- Contract documents define the minimum behavior needed by the TypeScript reference runtime.

### Stage 2: TypeScript Protocol Reference

**Purpose:** Implement the first protocol reference layer against `spec/`.

**Primary output:**

- TypeScript FlowDsl types.
- Schema loading.
- Parser.
- Normalizer.
- Validator.
- Planner.
- Protocol tests using fixtures.

**Exit criteria:**

- Valid fixtures pass.
- Invalid fixtures fail with deterministic diagnostics.
- Hybrid example produces an execution plan with client/server steps and handoff points.
- Protocol implementation does not depend on Studio or runtime host APIs.

### Stage 3: TypeScript Runtime Reference

**Purpose:** Prove the runtime model with JS/TS client runtime and Node.js server runtime.

**Primary output:**

- Runtime core.
- JS/TS client runtime.
- Node.js server runtime.
- Runtime bridge implementation.
- Mock model, tool, state, transport, and trace adapters.
- End-to-end hybrid execution test.

**Exit criteria:**

- Client runtime can execute `ui`, `human`, and `transform` nodes.
- Server runtime can execute `llm`, `tool`, and `transform` nodes through adapters.
- Client-to-server handoff is validated.
- Server-to-client handoff is validated.
- State visibility prevents server-only state from reaching client.
- Trace shows run, node, handoff, completion, and failure events.

### Stage 4: Conformance Foundation

**Purpose:** Make cross-language compatibility testable before adding more languages.

**Primary output:**

- Conformance fixture manifest.
- Conformance runner for `reference/ts`.
- Fixture categories for validate, plan, handoff, trace, and error behavior.
- Runtime compatibility status model.

**Exit criteria:**

- TypeScript reference runtime reaches `compatible` for core fixtures.
- `runtimes/*/README.md` documents how future runtimes will connect to the fixtures.
- A runtime cannot be called compatible without passing the required fixture groups.

### Stage 5: Studio MVP

**Purpose:** Build the first usable DSL editing and debugging experience without turning Studio into a platform.

**Primary output:**

- Hono Studio API.
- Drizzle schema and local persistence for flows, versions, runs, traces, settings.
- React Studio shell.
- shadcn/ui component foundation.
- XYFlow canvas view.
- DSL source editor.
- Validator diagnostics panel.
- Execution plan panel.
- Trace panel.
- Example run integration.

**Exit criteria:**

- A user can open a sample FlowDsl.
- A user can edit DSL source.
- Studio shows validation errors.
- Studio shows the generated execution plan.
- Studio can run the hybrid example against the TypeScript reference runtime.
- Studio can show trace events for that run.
- Studio does not maintain a private flow format that diverges from FlowDsl.

### Stage 6: First Public Developer Preview

**Purpose:** Package the first coherent release for early contributors.

**Primary output:**

- README.
- Quickstart.
- Architecture guide.
- Spec guide.
- Studio local development guide.
- Runtime reference guide.
- Conformance guide.
- Docker demo.

**Exit criteria:**

- A new contributor can run the hybrid example locally.
- A new contributor can inspect the DSL, plan, handoff, and trace.
- Project scope and non-goals are clear.
- Future runtime authors know where to start.

## 3. Stage 0 Work Plan: Repository Foundation

**Files and directories:**

- Create: `README.md`
- Create: `LICENSE`
- Create: `spec/README.md`
- Create: `reference/README.md`
- Create: `reference/ts/README.md`
- Create: `apps/README.md`
- Create: `apps/studio/README.md`
- Create: `apps/examples/README.md`
- Create: `runtimes/dart/README.md`
- Create: `runtimes/jvm/README.md`
- Create: `runtimes/swift/README.md`
- Create: `runtimes/dotnet/README.md`
- Create: `runtimes/python/README.md`
- Create: `runtimes/go/README.md`
- Create: `tooling/conformance/README.md`
- Create: `docker/README.md`
- Modify: `docs/project-structure.md` only if the implemented structure differs from the plan.

**Tasks:**

- [ ] Create top-level directories.
- [ ] Add root README explaining Banyan's purpose and boundaries.
- [ ] Add `spec/README.md` declaring `spec/` as the source of truth.
- [ ] Add `reference/README.md` explaining reference implementations.
- [ ] Add `reference/ts/README.md` explaining first-stage TS scope.
- [ ] Add app README files for Studio and examples.
- [ ] Add runtime placeholder README files with `contract-only` status.
- [ ] Add conformance README explaining future fixture runner responsibilities.
- [ ] Add docker README explaining local/demo-only scope.
- [ ] Run a structure check with `find . -maxdepth 3 -type f`.
- [ ] Commit as `chore: establish banyan repository structure`.

**Acceptance gate:**

- No generated language project exists under `runtimes/*`.
- README files consistently say Banyan is spec-first.
- No directory implies TypeScript is the only runtime path.

## 4. Stage 1 Work Plan: Specification Foundation

**Files and directories:**

- Create: `spec/flowdsl/schema/flowdsl.schema.json`
- Create: `spec/flowdsl/examples/minimal.flow.json`
- Create: `spec/flowdsl/examples/hybrid-handoff.flow.json`
- Create: `spec/flowdsl/semantics.md`
- Create: `spec/runtime/contract.md`
- Create: `spec/runtime/execution-plan.schema.json`
- Create: `spec/bridge/contract.md`
- Create: `spec/bridge/handoff.schema.json`
- Create: `spec/trace/contract.md`
- Create: `spec/trace/trace-event.schema.json`
- Create: `spec/adapters/contract.md`
- Create: `spec/fixtures/valid/hybrid-basic.flow.json`
- Create: `spec/fixtures/invalid/missing-node.flow.json`
- Create: `spec/fixtures/invalid/server-state-leak.flow.json`
- Create: `spec/fixtures/plans/hybrid-basic.plan.json`
- Create: `spec/fixtures/handoffs/client-to-server.json`
- Create: `spec/fixtures/handoffs/server-to-client.json`
- Create: `spec/fixtures/traces/hybrid-basic.trace.jsonl`
- Create: `spec/fixtures/errors/tool-timeout.json`

**Tasks:**

- [ ] Define FlowDsl v0.1 JSON Schema with `flow`, `nodes`, `edges`, `state`, `partitions`, and `runtime`.
- [ ] Add minimal valid flow fixture.
- [ ] Add hybrid handoff flow fixture matching the MVP example.
- [ ] Write semantic rules for node placement.
- [ ] Write semantic rules for partition continuity.
- [ ] Write semantic rules for state visibility.
- [ ] Write runtime contract lifecycle.
- [ ] Write execution plan schema.
- [ ] Write bridge handoff contract.
- [ ] Write handoff schema.
- [ ] Write trace event contract.
- [ ] Write trace event schema.
- [ ] Write adapter contract.
- [ ] Add invalid fixtures for missing node reference and server state leak.
- [ ] Add expected plan, handoff, trace, and error fixtures.
- [ ] Validate JSON files with a JSON parser.
- [ ] Commit as `docs: define banyan specification foundation`.

**Acceptance gate:**

- All fixture JSON and JSONL files parse.
- The spec describes what JSON Schema cannot enforce.
- FlowDsl placement, partition, state visibility, handoff, trace, and adapter boundaries are all covered.

## 5. Stage 2 Work Plan: TypeScript Protocol Reference

**Files and directories:**

- Create: `reference/ts/protocol/src/types.ts`
- Create: `reference/ts/protocol/src/schema.ts`
- Create: `reference/ts/protocol/src/parse.ts`
- Create: `reference/ts/protocol/src/normalize.ts`
- Create: `reference/ts/protocol/src/validate.ts`
- Create: `reference/ts/protocol/src/plan.ts`
- Create: `reference/ts/protocol/src/diagnostics.ts`
- Create: `reference/ts/protocol/src/index.ts`
- Create: `reference/ts/protocol/test/validate.test.ts`
- Create: `reference/ts/protocol/test/plan.test.ts`

**Tasks:**

- [ ] Set up the TypeScript package for `reference/ts/protocol`.
- [ ] Write tests that load valid fixtures.
- [ ] Write tests that reject invalid fixtures with stable diagnostic codes.
- [ ] Write tests for hybrid execution plan generation.
- [ ] Implement FlowDsl TypeScript types.
- [ ] Implement schema loading.
- [ ] Implement parser.
- [ ] Implement normalizer.
- [ ] Implement validator.
- [ ] Implement planner.
- [ ] Export protocol API from `index.ts`.
- [ ] Run protocol tests.
- [ ] Commit as `feat: add typescript protocol reference`.

**Acceptance gate:**

- Valid fixtures pass.
- Invalid fixtures fail deterministically.
- The hybrid flow produces a plan fixture-equivalent output.
- Protocol code does not import Studio or runtime host code.

## 6. Stage 3 Work Plan: TypeScript Runtime Reference

**Files and directories:**

- Create: `reference/ts/runtime-core/src/runtime.ts`
- Create: `reference/ts/runtime-core/src/context.ts`
- Create: `reference/ts/runtime-core/src/events.ts`
- Create: `reference/ts/runtime-core/src/adapters.ts`
- Create: `reference/ts/runtime-core/src/nodes.ts`
- Create: `reference/ts/runtime-client/src/client-runtime.ts`
- Create: `reference/ts/runtime-server-node/src/server-runtime.ts`
- Create: `reference/ts/runtime-bridge/src/handoff.ts`
- Create: `reference/ts/runtime-bridge/src/state-filter.ts`
- Create: `reference/ts/runtime-bridge/src/resume-token.ts`
- Create: `reference/ts/runtime-core/test/runtime.test.ts`
- Create: `reference/ts/runtime-bridge/test/handoff.test.ts`
- Create: `apps/examples/hybrid-basic/`

**Tasks:**

- [ ] Write runtime-core tests for node lifecycle.
- [ ] Write bridge tests for client-to-server handoff.
- [ ] Write bridge tests for server-to-client handoff.
- [ ] Write state filtering tests for server-only state.
- [ ] Implement runtime context.
- [ ] Implement runtime event emitter.
- [ ] Implement adapter interfaces.
- [ ] Implement transform node executor.
- [ ] Implement mock UI, human, LLM, and tool executors.
- [ ] Implement client runtime.
- [ ] Implement server runtime.
- [ ] Implement handoff validation.
- [ ] Implement state visibility filtering.
- [ ] Implement resume token contract for local examples.
- [ ] Add hybrid-basic example.
- [ ] Run runtime and bridge tests.
- [ ] Commit as `feat: add typescript runtime reference`.

**Acceptance gate:**

- Hybrid example executes across client and server.
- Handoff cannot expose server-only state to client.
- Runtime produces trace events for run, node, handoff, completion, and failure.
- Runtime still depends on protocol, not Studio.

## 7. Stage 4 Work Plan: Conformance Foundation

**Files and directories:**

- Create: `tooling/conformance/manifest.json`
- Create: `tooling/conformance/README.md`
- Create: `tooling/conformance/src/runner.ts`
- Create: `tooling/conformance/src/fixtures.ts`
- Create: `tooling/conformance/src/report.ts`
- Create: `tooling/conformance/test/runner.test.ts`
- Modify: `runtimes/*/README.md`

**Tasks:**

- [ ] Define conformance manifest format.
- [ ] Write tests for fixture discovery.
- [ ] Write tests for reporting compatible and failing runtimes.
- [ ] Implement fixture loader.
- [ ] Implement TypeScript runtime adapter for conformance runner.
- [ ] Implement report output.
- [ ] Update each `runtimes/*/README.md` with fixture groups required for compatibility.
- [ ] Run conformance tests against `reference/ts`.
- [ ] Commit as `test: add conformance foundation`.

**Acceptance gate:**

- `reference/ts` can be evaluated through conformance tooling.
- Runtime status terms are documented.
- Future language runtimes have a clear compatibility path.

## 8. Stage 5 Work Plan: Studio MVP

**Files and directories:**

- Create: `apps/studio/api/`
- Create: `apps/studio/web/`
- Create: `apps/studio/db/`
- Create: `apps/studio/public/`
- Create: `apps/studio/README.md`
- Create: `docker/Dockerfile.studio`
- Create: `docker/compose.yaml`

**Tasks:**

- [ ] Set up Hono API project.
- [ ] Set up Drizzle schema for flows, versions, runs, traces, settings.
- [ ] Add API routes for flow load/save.
- [ ] Add API route for validation.
- [ ] Add API route for execution plan preview.
- [ ] Add API route for running hybrid example.
- [ ] Add API route for trace query.
- [ ] Set up React Studio project.
- [ ] Add shadcn/ui baseline components.
- [ ] Add XYFlow canvas view.
- [ ] Add DSL source editor.
- [ ] Add validation diagnostics panel.
- [ ] Add execution plan panel.
- [ ] Add trace panel.
- [ ] Wire Studio to Hono API.
- [ ] Add Docker local development setup.
- [ ] Run Studio locally and verify hybrid example.
- [ ] Commit as `feat: add studio mvp`.

**Acceptance gate:**

- Studio can load and edit a FlowDsl file.
- Studio can show validation diagnostics.
- Studio can show execution plan.
- Studio can run the hybrid example.
- Studio can display trace events.
- Studio does not define a private DSL format.

## 9. Stage 6 Work Plan: Developer Preview

**Files and directories:**

- Modify: `README.md`
- Create: `docs/quickstart.md`
- Create: `docs/spec-guide.md`
- Create: `docs/runtime-reference.md`
- Create: `docs/studio-guide.md`
- Create: `docs/conformance-guide.md`
- Create: `docs/developer-preview-checklist.md`

**Tasks:**

- [ ] Write quickstart.
- [ ] Write spec guide.
- [ ] Write runtime reference guide.
- [ ] Write Studio guide.
- [ ] Write conformance guide.
- [ ] Write developer preview checklist.
- [ ] Verify docs mention Banyan consistently.
- [ ] Verify setup commands from a clean checkout.
- [ ] Verify Docker demo.
- [ ] Tag the first developer preview only after the hybrid example and conformance pass.
- [ ] Commit as `docs: prepare developer preview`.

**Acceptance gate:**

- A new contributor can run the example.
- A new contributor can understand spec-first architecture.
- A runtime author can understand how to reach `compatible`.
- Scope and non-goals are explicit.

## 10. Suggested Milestone Order

```text
M0 Repository Foundation
  -> M1 Specification Foundation
  -> M2 TypeScript Protocol Reference
  -> M3 TypeScript Runtime Reference
  -> M4 Conformance Foundation
  -> M5 Studio MVP
  -> M6 Developer Preview
```

Studio starts after protocol and runtime contracts exist. This prevents UI structure from defining the protocol by accident.

## 11. Release Gates

### Developer Preview Gate

Required:

- Hybrid fixture exists.
- FlowDsl schema exists.
- Validator passes valid fixtures and rejects invalid fixtures.
- Planner produces expected hybrid plan.
- JS/TS client runtime and Node.js server runtime run the hybrid example.
- Bridge validates handoff and filters state.
- Trace output matches fixture shape.
- Studio can run and inspect the example.
- README and quickstart are current.

### Runtime Expansion Gate

Before adding any full non-TypeScript runtime:

- `spec/fixtures` are stable enough for that runtime target.
- Conformance runner supports external runtime adapters.
- The language runtime owner can run fixture groups locally.
- The runtime target has a concrete user need.

### Platform Expansion Gate

Before adding platform features such as tenants, permissions, plugin marketplace, or hosted deployment:

- Developer preview is usable.
- Runtime contract is stable.
- At least one real external use case needs the platform feature.
- The feature does not require changing FlowDsl semantics in an unvalidated way.

## 12. Risk Plan

### Risk: Spec grows faster than runtime

Control:

- A DSL feature cannot graduate unless the reference runtime can execute or reject it deterministically.

### Risk: Studio becomes the product center too early

Control:

- Studio MVP only edits, validates, previews, runs examples, and displays trace.

### Risk: Multi-language promise creates empty projects

Control:

- `runtimes/*` stays README-only until the runtime has a concrete implementation owner and fixture target.

### Risk: TypeScript reference becomes de facto spec

Control:

- Any behavior not documented in `spec/` and fixtures is not part of Banyan compatibility.

### Risk: Adapter ecosystem expands too early

Control:

- Stage 3 only includes mock adapters and minimal example adapters.

## 13. Current Next Step

The immediate next implementation plan should target **Stage 0: Repository Foundation**.

It is small, creates the visible project boundary, and makes later work safer by preventing accidental TypeScript-only structure.

