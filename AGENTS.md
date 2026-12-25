# AGENTS.md

Guidance for every coding agent working in this repository (Claude Code reads it through `CLAUDE.md`, which only imports this file).

This repository holds the shared agent skills of amigo-labs and the tooling that copies them into other repositories. Everything here is **vendored**: a change reaches a project only when someone runs the sync there. `README.md` explains the concept and lists the consumers.

## Layout

| Path | What |
| ---- | ---- |
| `skills/<name>/SKILL.md` | One skill per folder, scripts next to it in `scripts/` |
| `skills/_shared/` | Files several skills use; a `_` folder is not a skill |
| `skills/qa/scripts/` | The gate runner: `lib.mjs`, `gates.mjs`, `commit-mode.mjs`, `open-specs.mjs` |
| `agents-md/spec-workflow.md` | Text inserted into each consumer's `AGENTS.md` as a managed block |
| `adapters/claude/hooks/` | Claude Code hooks (session start, guard, stop gate, commit gate) around the gate runner |
| `sync.mjs` | Installer, updater and drift check; it vendors itself as `.agents/sync.mjs` |
| `templates/` | Starting files for a new consumer |
| `test/` | Node tests |

This repository does not consume its own skills: there is no `.agents/` or `.claude/` here.

## Commands

No `package.json`, no dependencies, nothing to install.

```bash
node --test test/*.test.mjs        # all tests
node --check <file>.mjs            # syntax; CI runs it over every script and hook
```

CI (`.github/workflows/ci.yml`) runs exactly these two on Node 22.

## How a change reaches a project

1. Edit it here and run the tests. To try it in a real project first, run `node .agents/sync.mjs --from ../skills` in that project.
2. Merge to `main`.
3. In each consuming repository run `node .agents/sync.mjs` and commit the result. It replaces the vendored folders, the hooks, the managed block and `.agents/skills.lock.json`.

Consumers follow `main` (`ref` in their `.agents/skills.json`), so everything merged is what the next sync installs. They run `node .agents/sync.mjs --check` in their gates, which fails on a locally edited copy.

## Conventions

- **Project-neutral.** No paths, crate names or commands of one project in a skill. Such facts belong in the consumer's `## Spec workflow profile`; a new kind of fact also needs a key in `templates/profile.md`.
- **Agent-neutral.** Name a tool by what it does with the Claude Code name in brackets, and give a fallback for agents without it (README, "Writing skills for every agent"). Only `adapters/claude/` may depend on Claude Code.
- Front matter: `name` equals the folder name, `description` says what the skill does and when to use it. A skill that needs another one lists it under `metadata: requires:`; sync refuses a configuration that misses one.
- Scripts are plain Node `.mjs` without dependencies and run on Node 18 and on Windows (paths, line endings, process handling).
- Text files are LF. Sync normalizes CRLF before it writes or hashes.
- The skills adapted from crumora keep their `LICENSE.txt` and the source commit in the front matter.
- Everything is in English. Commits follow Conventional Commits, scope = the skill or `sync`.

## Gotchas

- **Hooks fail open.** Every hook swallows its own errors, so a broken hook looks like a passing one. The same goes for a `gates.json` that is not valid JSON. Prove a hook change with a test, not by watching it stay quiet.
- **`mirror()` makes `.claude/skills` an exact copy of `.agents/skills`.** A skill that exists only in the mirror is deleted; move it to `.agents/skills` before the first sync.
- **`update()` changes files before all checks are done.** A missing `_shared` folder or `agents-md` block stops it half-way with the old lock file in place. Run the sync on a clean tree and rerun it after fixing the cause.
- **Renaming a skill** means changing `skills` in every consumer's `.agents/skills.json`; until then their sync fails.
- The hooks have their own time budget (`COMMIT_GATE_TIMEOUT_MS`) and ignore a gate's `timeoutMinutes`, which only `gates.mjs` honours.
- `STOP_GATE=off` and `COMMIT_GATE=off` switch the two gate hooks off; both are for the user, not for an agent that is blocked.
