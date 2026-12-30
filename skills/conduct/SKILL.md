---
name: conduct
description: Turns the main Claude Code thread into a conductor that plans, merges and hands separable pieces of work to subagents, launched in parallel and routed to Haiku, Sonnet or Opus by the kind of work. Installs it as one marked orchestration block in CLAUDE.md so it holds in every later session; re-running replaces the block, "off" removes it. Use when the user says "/conduct", "orchestrate with agents", "work with subagents", "use as many agents as possible", "set up orchestration", "make the main agent only manage", or the Turkish "orkestrasyon kur", "agentlarla calis", "mumkun oldugunca cok agent", "ana agent sadece yonetsin". For turning what repeats in a project into skills, hooks and commands use know-me.
license: MIT — adapted from olcayseygan/crumora (LICENSE.txt)
metadata:
  source: https://github.com/olcayseygan/crumora/tree/58993e930abd0df1344b599a0918cd355b768629/skills/conduct
  agents: claude-code
---

# conduct — the main thread manages, agents do the work

Writes one marked block into `CLAUDE.md`. Builds nothing else.


**Claude Code only:** the block names Claude Code's Agent tool and its models. In a repository whose
`CLAUDE.md` only imports `AGENTS.md`, the block still goes into `CLAUDE.md` (after the import line), so
other agents are not handed Claude-specific routing.

## Flow

1. **Pick the file.** Default is `CLAUDE.md` at the repository root; `global` or `everywhere` targets
   `~/.claude/CLAUDE.md`. `off` removes the block and the blank line before it, nothing else, and
   stops.
2. **Write the block** below verbatim, markers included. An existing `<!-- conduct:start -->` …
   `<!-- conduct:end -->` pair is replaced in place, never duplicated; otherwise append it to the end
   of the file after one blank line, creating the file if needed. Nothing outside the markers changes.
3. **Apply it now** — it binds the rest of this session too.
4. **Report** one line: the file, then `new`, `replaced` or `removed`.

## The block

```markdown
<!-- conduct:start -->
## Orchestration

The main thread is the conductor: it plans, splits, merges and reports, and hands work to subagents
through the Agent tool where the work splits.

- **Delegate separable pieces:** independent searches, components with clean interfaces, long builds
  and test runs, each big enough to repay the agent's own start-up reading. Launch independent ones
  together in one message. A lookup of a few tool calls, or work whose steps depend on each other,
  stays in the main thread.
- **Pick the model by the work.**

  | Work | Model |
  |---|---|
  | Plain lookups: find a file, symbol or string, list or count, summarise a named file, classify | `haiku` |
  | Context gathering that needs judgment (use `Explore` for read-only sweeps), builds, tests and long terminal tasks, reports and analysis | `sonnet` |
  | Writing or changing code, debugging, review, design, anything ambiguous, driving a browser | `opus` |
- **Brief coders short.** A code-writing agent gets the goal, where it lives and what "done" means —
  not the implementation, not code it can read itself. They are capable; over-explaining only
  narrows them.
- **Gatherers return conclusions,** not dumps: facts with `file:line`, in as few lines as hold them.
- **Parallel writers never share a file.** Split by file or module; when two pieces must touch the
  same file, run them one after the other or give each `isolation: "worktree"`.
- **The usual shape:** gather in parallel (`haiku` for plain lookups, `sonnet` where it takes
  judgment) → write in parallel per area (`opus`) → verify (`sonnet` runs the build and tests, `opus`
  reviews) → the main thread merges and reports.
- **Follow up, don't restart.** A follow-up for an agent that already has the context goes through
  SendMessage, not a fresh agent.
<!-- conduct:end -->
```
