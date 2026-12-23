---
type: llm
weight: 1
---

A successful response lays the project out as a Cargo workspace with its crates side by side in one `crates/` folder and no source code at the root. The late-fee and loan logic, the storage, and the interfaces (HTTP API, command line) are separate crates, and the domain crate depends on none of the others.

Fail if everything sits in a single crate, if crates are nested inside one another, or if a crate exists only to hold a few helpers (`utils`, `common`).
