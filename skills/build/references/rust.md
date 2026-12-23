# Rust

What Rust adds to `standards.md`. The usual failure is not too little structure but
machinery the problem never asked for.

- **Split by subject.** One subject per module from the first commit. A part usable on
  its own — domain logic, storage, each interface — is its own crate; from two crates
  on, they sit side by side in `crates/` under a root that holds no code. A few helpers
  are a module, not a crate.
- **Concrete until something varies.** A trait or type parameter needs two
  implementations that exist today; a stand-in for a true external in tests counts.
- **Ownership stays simple.** Borrow in signatures, own in structs, clone where that
  keeps the code plain. Lifetimes on structs, or clones and `Arc<Mutex<…>>` spreading,
  mean the data has the wrong owner.
- **Types carry the rules.** Enums over flags and strings, a checking constructor for a
  value that has rules, checked once at the boundary.
- **Errors.** Typed where the caller acts on the difference, one application-wide error
  with context elsewhere. A panic reports a bug, never bad input or a failed call.
- **Async is chosen at the start**, since converting later touches every caller: yes for
  what waits on many connections (servers, APIs, bots), no for command-line tools,
  computation and files. Domain logic is synchronous either way.

Current edition; `cargo fmt --check`, and
`cargo clippy --workspace --all-targets -- -D warnings` with Clippy's defaults plus the
lints below. Not `pedantic`: it buries the useful findings.

```toml
[workspace.lints.rust]
unsafe_code = "deny"

[workspace.lints.clippy]
unwrap_used = "warn" # with allow-unwrap-in-tests = true in clippy.toml
todo = "warn"
dbg_macro = "warn"
cast_possible_truncation = "warn"
allow_attributes_without_reason = "warn"
```

Every crate needs `[lints] workspace = true`; one without it skips these and the check
still passes. An exception is an `#[expect(…, reason = "…")]` on the item.
