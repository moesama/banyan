# Banyan

Banyan is a spec-first, cross-language Agent Flow project for defining, editing, validating, planning, and executing FlowDsl across client and server boundaries.

The core idea is that a single flow can be split across frontend and backend execution ranges while preserving deterministic state handoff, runtime events, and traceability.

## Current Scope

Banyan is currently in repository foundation stage.

First-stage work focuses on:

- FlowDsl specification and JSON Schema.
- Runtime, bridge, trace, and adapter contracts.
- TypeScript reference implementation for JS/TS client runtime and Node.js server runtime.
- Studio MVP using Hono, Drizzle, React, shadcn/ui, XYFlow, and Docker.
- Conformance fixtures for future language runtimes.

First-stage work does not include full Dart, JVM, Swift, .NET, Python, or Go runtime implementations.

## Architecture Boundary

`spec/` is the source of truth.

`reference/ts/` is a reference implementation, not the protocol boundary.

`apps/studio/` is a DSL editing and debugging tool, not the runtime core.

`runtimes/*` contains future runtime entry points and compatibility notes. These directories remain `contract-only` until a runtime has a concrete implementation owner and fixture target.

## Repository Map

```text
docs/          Product, architecture, technology, structure, and project plans.
spec/          Cross-language FlowDsl, runtime, bridge, trace, adapter specs and fixtures.
reference/     Reference implementations.
apps/          Studio and examples.
runtimes/      Future language runtime entry points.
tooling/       Conformance and project tooling.
docker/        Local development and demo container assets.
```

## Documents

- [Requirements](docs/requirements.md)
- [High-Level Design](docs/high-level-design.md)
- [Technology Selection](docs/technology-selection.md)
- [Project Structure](docs/project-structure.md)
- [Project Plan](docs/project-plan.md)

