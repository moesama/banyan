# Banyan Spec

`spec/` is Banyan's cross-language source of truth.

This directory will contain:

- FlowDsl specification.
- FlowDsl JSON Schema.
- Runtime contract.
- Runtime bridge contract.
- Trace event contract.
- Adapter contracts.
- Conformance fixtures.

Any runtime implementation must follow the specifications and fixtures in this directory. Implementations must not rely on TypeScript reference implementation internals as compatibility rules.

## Planned Layout

```text
flowdsl/
runtime/
bridge/
trace/
adapters/
fixtures/
```

