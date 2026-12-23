---
type: llm
weight: 2
---

The plan names one database and says no other storage is planned. A successful response keeps the code plain:

- storage is a concrete type — no repository or storage trait with a single implementation, and no type parameter or `dyn` for swapping the database;
- the late-fee logic is synchronous functions over plain types, with no `async` in the domain crate;
- the HTTP side may be async.

A trait that stands in for a true external in tests (the clock, for instance) is fine. Fail if a storage trait has only one real implementation, or if the domain logic is async or generic without a use shown for it.
