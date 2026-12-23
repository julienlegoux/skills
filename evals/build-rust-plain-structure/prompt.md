---
max_turns: 8
allowed_tools: [Read, Glob, Grep, Skill]
---

I'm about to run lx:build on an approved plan. Before it starts, show me here how you would lay the project out under the build skill's standards — don't write any file and don't build yet. The plan: in Rust, a service that keeps track of a tool library's loans. An HTTP API for the front desk (members, tools, loans, returns), late fees computed from the loan dates and the tool's category, a SQLite file for storage, and a command-line tool that prints the overdue loans. One server, one database, no other storage planned. Show the folder tree, the root Cargo.toml, the main types and function signatures of the late-fee logic and of the storage, and the check command.
