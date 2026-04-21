# Dev Rules

These rules govern changes to the game itself: `rules.md`, `AGENTS.md`, templates, QA, and this file. Never touch content under `sessions/` during dev work. That's player data.

---

## Principles

### No code. Everything is markdown.

The game and everything around it (tooling, docs, QA) runs through markdown files that agents read and write. No scripts, configs, or build steps. If you find yourself reaching for code, the design has drifted. Re-approach as an agent-markdown problem: what markdown captures the rule, and what does the agent do with it?

### Token optimality without awkward phrasing

`rules.md` stays loaded in the agent's context for every turn of every session. Every line in it costs tokens that would otherwise hold story memory.

- Trim redundancy where you can do it cleanly.
- Never compress to the point of awkward grammar or lost clarity.
- Prefer cutting whole sentences over shortening them into fragments.
- In-voice italic examples teach the game's voice. Don't cut them for length.

### Resumability

The game's core invariant is that on-disk state lets any agent continue seamlessly. Dev work honors the same standard.

- Never leave a refactor half-finished. Rename all references in the same change.
- If you add a new file, update `AGENTS.md` and `rules.md` to reference it.
- If you remove a file, section, or term, grep for references and fix each one.
- Dev changes must not break in-flight player sessions. If a schema must change, make the change backward-compatible or migrate existing sessions in the same commit.

### Cross-harness by default

The game runs in any agent harness that reads `AGENTS.md` (Claude Code, Codex, Gemini, and others). Don't bake Claude-specific assumptions into rules or docs. Describe harness capabilities by need (non-interactive execution, CWD specification, continuation across invocations) rather than by product name or CLI flag. Specific invocation syntax stays in the running agent's head.

### Tone matching

`rules.md` is prescriptive and terse. The in-voice italic examples inside it match the game's voice (terse, atmospheric, second-person present). Don't smooth the doc into corporate spec voice, and don't loosen the examples.

### No backwards-compat hacks

No commented-out sections. No "legacy" flags. No shim files. When a rule goes, it goes cleanly.

### Verify conventions with fresh research

Conventions in this space shift quickly: `AGENTS.md` vs `CLAUDE.md` linking, harness CLI features, ecosystem standards. Before committing to one, web-search current practice. Stale assumptions baked into the project cost more than the search that would have caught them.

### Mental test every change

Before declaring a rule change done, walk through a sample turn with the new rule and check:

- Does it actually prevent the mistake it targets?
- Does it conflict with any existing rule?
- Would a fresh agent, reading only the updated file, follow it correctly?

---

## QA

QA tests live in `dev/qa.md`. Run them after any change to `rules.md` or `AGENTS.md`.

---

## Workflow

1. Confirm intent with the user before non-trivial edits.
2. Make the change.
3. Grep for references to anything renamed or removed.
4. Run QA.
5. Summarize what changed and why. Keep it brief, focused on the why.
