# Banyan Apps

`apps/` contains runnable applications built on top of Banyan.

First-stage app scope:

- `studio/`: DSL editing, validation, execution plan preview, example execution, and trace viewing.
- `examples/`: End-to-end examples used to prove the spec and reference runtime.

Apps may use `reference/ts`, but they must not define a private DSL format.

