---
type: llm
weight: 1
---

A successful response declares lints once in the root `Cargo.toml` under `[workspace.lints]`, including one against `unwrap`, says or shows that each crate opts in with `[lints] workspace = true`, and gives a check command that runs the formatter and Clippy with warnings denied.

Fail if the lints are missing, if nothing says each crate must opt in, or if Clippy's `pedantic` group is enabled wholesale.
