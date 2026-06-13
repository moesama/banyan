# Banyan TypeScript Reference

`reference/ts/` is the first Banyan reference implementation.

It will contain:

- `protocol`: TypeScript FlowDsl types, parser, normalizer, validator, and planner.
- `runtime-core`: Host-independent execution engine.
- `runtime-client`: JS/TS client runtime.
- `runtime-server-node`: Node.js server runtime.
- `runtime-bridge`: TypeScript bridge contract implementation.
- `orchestrator-core`: Studio-facing DSL and canvas coordination logic.

This implementation exists to prove the first-stage Banyan loop:

```text
FlowDsl -> validate -> plan -> execute client/server -> bridge handoff -> trace
```

It is not the only supported runtime path.

