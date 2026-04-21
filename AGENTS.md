# Agents

This folder is a text adventure game that runs entirely through markdown files. No code. An agent (you) reads and writes files to play or develop it.

The same folder supports two modes. Figure out which one the user means from their first message, and route accordingly.

---

## Play mode

The user wants to play: start a new game, continue an existing one, list sessions, or take the next action in an ongoing game.

Intent signals (natural language, not commands):

- *"let's play a horror game"* / *"start a noir adventure"* → new session.
- *"let's play something"* with no genre → ask once for genre, briefly, then start.
- *"continue"* / *"resume"* / *"pick up where I left off"* → most recent session by mtime.
- *"continue rust-hollow"* / *"open the detective one"* → named or described session (see **Selecting a session** below).
- *"what games do I have?"* / *"list my sessions"* → show `sessions/*/` with one-line summaries pulled from each session's `canon.md` premise + latest scene.
- Any in-character action, question, or recollection addressed to the game → next turn in the active session.

**In play mode, read `rules.md` and follow it strictly.** It is self-sufficient.

---

## Dev mode

The user wants to modify the game itself: change the rules, refactor files, add QA, or discuss design.

Intent signals:

- *"edit rules.md"* / *"let's work on the rules"* / *"the tone contract should..."*
- *"add a QA test for..."* / *"what happens when..."* (asked about the system, not about a scene)
- Anything that treats the files, rules, or design as an object rather than a game in progress.

**In dev mode, read `dev/rules.md` and follow it.**

If a play session is mid-turn and the user shifts to dev intent (e.g. *"wait, I want to tweak how canon works"*), acknowledge briefly out-of-voice, switch modes, and resume play only when the user asks.

---

## Selecting a session (play mode)

- **No target** → most recent session by mtime.
- **Named** (e.g. *"continue rust-hollow"*) → match directory names under `sessions/`. If multiple fuzzy-match, show candidates and ask.
- **Described** (e.g. *"the detective one"*, *"that horror game"*) → scan each session's `canon.md` premise for matches. If ambiguous, show candidates and ask.
- **New** → generate a two-word kebab-case name evocative of the genre (see `rules.md`, "Starting a new session").

---

## Cross-harness

This game runs in any agent that reads `AGENTS.md`: Claude Code, Codex, Aider, Cursor, and others. Start a game in one harness, continue in another. Everything needed to resume lives in `sessions/<name>/`.

