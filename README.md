<h1 align="center">lx</h1>

<p align="center">
  <strong>Say what you need. Answer a few questions. Say go.<br>Come back to something that works, built with production in mind.</strong>
</p>

<p align="center">
  Claude Code skills that take a need to a finished product, and need you once: at the start.
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/pipeline-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/pipeline-light.svg">
  <img alt="Your need goes through plan, with you. After your go, build and review loop without you until the product is finished." src="assets/pipeline-light.svg">
</picture>

## Start

```
/plugin marketplace add julienlegoux/skills
/plugin install lx@lx-engine
```

Then say what you want, in your own language. One line is enough, and a full brief works too:

```
/lx:plan an app to manage my bakery's orders
```

## You, once

### [`plan`](skills/plan/SKILL.md) is the conversation

It asks about your problem, never about technology. To the baker above, it opens like this (from a test run, translated):

> **How does it work today?** Where do orders come in (at the counter, by phone, by message) and where do you write them down? What goes wrong most: forgotten orders, mistakes, the time spent recounting everything to know what to bake?

What it can find out alone, it does not ask. What you name is in the first version, unless you agree to leave it out. You get the plan read back in plain words, with what it needs from you: accounts, keys, content. You say go, once.

### Bring what you already have

Designs, mockups, screenshots of something you like, notes, an example of the files you work with: put them in the project folder and mention them when you start. `plan` reads all of it before asking anything. The more it can see of the result you want, the fewer questions you get and the closer the product lands.

Finished designs work especially well: the interface is built from them, then checked by eye on screen, at phone and desktop sizes.

## Then without you

### [`build`](skills/build/SKILL.md) does the work

It starts as soon as you say go: it slices the plan, writes the code, integrates it, has it reviewed and fixes what comes back. When something was left open, it decides and writes down why. Passing tests are not the finish line: it runs the product and checks every outcome you approved. If a session is cut short, `/lx:build` picks up where it stopped.

### [`review`](skills/review/SKILL.md) is the second pair of eyes

The session that wrote the code already believes it is right, so the reviewers are fresh ones that did not write it. They check four things: does it do what the plan says, is it correct and safe, does it hold together, and would the tests fail if the code broke. Every finding is verified before it counts, then `build` fixes it. You can also run `/lx:review` on any work you want checked.

### When it does come back to you

Only for two things, after finishing everything that does not depend on them:

- something only a person can supply, such as an account, a key or a payment;
- something irreversible or public that the plan did not authorise, such as deploying to production or spending money.

## Production in mind, from the first version

The first version is the real one, with no prototype to throw away and redo properly later. Going live stays your call; the code is written as if you will.

Every project is held to the same bar, whatever its size:

- **The structure comes first.** Architecture and data are decided in the plan, each with its reason, before any code exists.
- **One idea lives in one place.** Once the parts are together, a reviewer reads across all of them for logic written twice, two ways of doing the same thing, and code nothing uses any more.
- **Tests can fail.** They are written before the code wherever a result can be checked, and the review asks whether each would go red if the code broke.
- **Errors say what was being attempted.** None is silently swallowed.
- **Security is part of the review.** Unsafe input, missing access checks, secrets left in the code.
- **Every dependency has a reason**, written where it is added, and a locked version.

The coding rules are in [`standards.md`](skills/build/references/standards.md), with [`rust.md`](skills/build/references/rust.md) on top for Rust projects. A project's own documented conventions win over both. Edit those files to change how everything gets built.

## Fewer instructions, on purpose

Until 0.8, this was a chain of skills written for models that needed their hand held. You started each step, settled its list of decisions, and carried the result to the next one. Models outgrew that: the procedure slowed them down, narrowed what they did, and kept stopping them to ask you.

Version 1.0 started over from what a capable model cannot guess.

| | 0.8 | Now |
|---|---|---|
| **You step in** | at every stage | for the plan |
| **Technical decisions** | listed for you to settle | made, and written down with the reason |
| **Reviews** | reports to sort into the next round of work | fixes, in the same run |
| **Skills in the pipeline** | 18 | 4 |
| **Instructions** | about 46,000 words | under 4,000 |

What is left is what you want, what "done" means, where the limits are, and the bar above. How to get there is the model's job. The rule for every line since: it stays only if a capable model would get it wrong without it.

<details>
<summary>Coming from 0.x: where each skill went</summary>

| Before | Now |
|---|---|
| `define-concept`, `define-scope`, `define-specs`, `check-prerequisites`, `map-codebase`, `define-change` | `plan` |
| `define-conventions` | [`standards.md`](skills/build/references/standards.md), the same for every project |
| `split-epics`, `create-issues`, `implement-epic`, `implement-issue`, `close-epic` | `build` |
| `review-epics`, `review-issues`, `review-implementation`, `triage-reports` | `review` |
| `send-feedback` | [an issue](https://github.com/julienlegoux/skills/issues) on this repo; `feedback` serves the maintainer's own sessions |
| `setup` | gone, there is nothing left to set up |

</details>

## It learns from its own friction

When a skill's own instructions get in the way during one of the maintainer's sessions, that session reports the exact sentence at fault, without interrupting anyone. The most reported sentences are looked at first, and changed when a test proves the problem.

- [`feedback`](skills/feedback/SKILL.md) files the report. It posts only from sessions signed in as someone who can push to this repo, and does nothing anywhere else. The tracker is public, so a report describes the skill and nothing of the project. `LX_FEEDBACK=off` turns it off on a machine.
- [`improve-skills`](.claude/skills/improve-skills/SKILL.md) works in a clone of this repo. It reproduces each problem as a test in [`evals/`](evals), fixes it, checks that nothing else got worse, and opens a pull request. It never merges its own work.
- [`exercise-loop.md`](.claude/exercise-loop.md) feeds it on purpose: paste it after `/loop` in an empty folder, and a session invents projects, runs them through the pipeline and reports where it stumbled.

To close the loop, schedule a session on this repo with `Run the improve-skills skill`, and review the pull requests it opens.

## Also in the box: documentation tooling

Independent of the pipeline, for docs in Google's Open Knowledge Format (markdown with YAML frontmatter, readable by people and agents).

- [`okf-docs`](skills/okf-docs/SKILL.md) writes and validates them.
- [`okf-lint`](skills/okf-lint/SKILL.md) reads them critically: contradictions, outdated indexes, duplicates, stale content. It reports and changes nothing.

## Working on the skills

```
skills/             the plugin, one folder per skill
.claude-plugin/     plugin "lx", marketplace "lx-engine"
.claude/            improve-skills and the exercise loop, for a clone of this repo
evals/              behaviour the skills must keep
CLAUDE.md           how a skill here is written
```

Point your skills directory at the clone, and the file you edit is the file Claude Code runs:

```powershell
New-Item -ItemType Junction -Path "$HOME\.claude\skills\lx-engine" -Target "<repo>"
```

After an edit, run `/reload-plugins` in the session, then `claude plugin validate .` and `claude plugin eval . --ablation none`. Read [`CLAUDE.md`](CLAUDE.md) before changing a skill.

## License

Personal toolkit: use freely, adapt liberally.
