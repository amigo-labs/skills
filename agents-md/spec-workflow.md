## Spec-driven workflow

A feature starts as a feature spec `docs/specs/<name>.md` with testable acceptance criteria, is implemented with tests, and is then accepted independently. The skills for this read the **spec workflow profile** of this file for everything specific to this repository.

The skills are in `.agents/skills/`, mirrored to `.claude/skills/` for Claude Code. The shared ones and this section are vendored from [amigo-labs/skills](https://github.com/amigo-labs/skills): change them there and run `node .agents/sync.mjs`, not here. An agent that cannot invoke skills by name reads `.agents/skills/<name>/SKILL.md`; one without a session-start hook lists the open specs with `node .agents/skills/qa/scripts/open-specs.mjs`.

| Kind of spec | Status | Owns |
| ---- | ------ | ---- |
| Design spec (named in the profile) | `status: draft`, no acceptance criteria | Architecture, data model, the decisions |
| Feature spec `docs/specs/<name>.md` | `status: todo` / `implemented`, `## Acceptance criteria` | One feature: what it does, how we prove it |

A feature spec builds on the design spec and never contradicts it. An architectural decision it needs (crate or package boundary, file format, new dependency, public API shape) is recorded where the profile's **Decisions** says, in the same commit as the spec. The spec index (**Spec index**, default `docs/specs/README.md`) holds order, dependencies, done and the backlog.

### Triage

| Input | Approach |
| ----- | -------- |
| New feature or changed behavior | `spec` before any code. If the user says "just do it", implement directly. |
| Request touches an existing feature spec | `spec` in revision mode, never a second spec |
| Unclear whether small change or feature | One question: "Capture as spec" / "Implement directly" |
| Bug fix | `spec-fix`: regression test that is red before the fix; revise the spec if specified behavior changes |
| Refactoring, tooling, docs, questions | Directly, no spec |
| "Carry on", "build X", "implement the spec" | `spec-build <name>` |
| "Is X done?", acceptance after manual implementation | `spec-check <name>`; only it sets `status: implemented` |
| Document existing behavior | `spec-extract <area>` |

### Keeping knowledge

Project knowledge goes into the repository, not into an agent's private memory, which stays on one machine:

- **Pitfalls** that neither code nor git history shows → `## Gotchas` in this file, or in an `AGENTS.md` in the folder they are about (with a `CLAUDE.md` containing `@AGENTS.md` next to it), which agents load only when they work there.
- **Architecture decisions** → where the profile's **Decisions** says; feature-local ones with their reason → `## Decisions` of the feature spec.
- **Progress of a feature** → `## Evidence` of the feature spec; there is no separate status file.

### Quality gates

`.agents/gates.json` lists the commands: `stop` (seconds, after a turn that changed code), `fast` (before every commit) and `full` (mirrors CI). Claude Code hooks run the first two; other agents run `node .agents/skills/qa/scripts/gates.mjs fast` before committing.

- Finish a coding task with the `qa` skill (`full`) and report its result.
- Fix the cause of a red gate. No new suppressions (`suppressions` in `.agents/gates.json`) and no weakened, skipped or ignored tests, because either hides the defect from every later run; a justified suppression is added by the user.
- `.agents/gates.json`, `.agents/skills/qa/scripts/`, `.claude/settings.json` and `.claude/hooks/` change only on the user's explicit request; so do `STOP_GATE=off` and `COMMIT_GATE=off`, which switch the hooks off.
