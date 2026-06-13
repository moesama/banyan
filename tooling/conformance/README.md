# Banyan Conformance Tooling

`tooling/conformance/` will contain tools that verify runtime implementations against Banyan fixtures.

Planned responsibilities:

- Discover fixture groups from `spec/fixtures`.
- Run validation, planning, handoff, execution, and trace checks.
- Report runtime compatibility status.
- Provide a path for future non-TypeScript runtimes to reach `compatible` or `certified`.

First-stage support starts with `reference/ts`.

