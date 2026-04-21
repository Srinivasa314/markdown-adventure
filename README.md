# adventure

A text adventure game that runs inside a coding agent. No code. The rules, saved game state, and QA setup are all markdown.

You open the folder in your agent, tell it what you want, and play. The agent invents the scene. You type what your character does. Everything goes into files, so you can stop and resume anytime. Even in a different agent.

---

## Running it

1. Open this folder in your agent of choice. Anything that reads `CLAUDE.md` or `AGENTS.md` works: Claude Code, Codex, Gemini CLI, and others.
2. Tell the agent what you want. Natural language:
   - *"start a noir adventure"* → new game.
   - *"let's play a horror one"* → new game, horror.
   - *"continue"* → resume your most recent game.
   - *"continue rust-hollow"* → resume a specific game by name.
   - *"what games do I have?"* → list your sessions.

The agent does the rest: picks a genre if you didn't specify, invents the world, tracks state, remembers what happened.

---

## Playing it

The game is terse, atmospheric, second-person present. Every turn ends on something concrete you can react to: a sound, a question, a held silence. Type what your character does. No command grammar, no menus.

Some things to know:

- **Any genre works.** Noir, fantasy, sci-fi, horror, whatever. The voice stays the same across genres; the world changes.
- **Freeform input.** *"I look around,"* *"ask the bartender about the missing heir,"* *"take the key and head for the door"* all work.
- **You can ask questions.** *"What do I have?"* *"What did Grim say earlier?"* *"Is there magic in this world?"* The game answers in-voice, as the character's memory or observation, not as a file lookup.
- **No save button.** The game saves after every turn. Close the session whenever; resume whenever.
- **Cross-harness.** Start in Claude Code, continue in Codex or Gemini. The session folder has everything needed to pick up where you left off.
- **Multiple games.** Each lives in its own `sessions/<name>/` folder. Start as many as you want; the agent helps you pick which one to continue.

---

## File layout

```
adventure/
  AGENTS.md           # agent entry point (routes play vs dev)
  CLAUDE.md           # imports AGENTS.md
  rules.md            # how the game runs
  README.md           # this file
  sessions/           # your saved games, one folder each
  dev/
    rules.md          # rules for modifying the game itself
    qa.md             # how the QA system works
    qa/scenarios/     # QA test scenarios
  qa-sessions/        # ephemeral QA run folders (gitignored)
```

---

## Developing it

The same folder supports two modes: play and dev. The agent picks up which you want from your first message. Say something about the files or rules themselves (*"edit rules.md,"* *"the tone contract should..."*) and it switches to dev mode.

- Runtime game rules: `rules.md`.
- Dev rules (token optimality, resumability, no code, cross-harness): `dev/rules.md`.
- QA system: `dev/qa.md`, with scenarios under `dev/qa/scenarios/`.

The whole thing is markdown. Hack on it the way you'd hack on a README.

---

## Testing

QA ran against Claude Code as the subprocess harness, using `claude-opus-4-6` with extended thinking disabled (`MAX_THINKING_TOKENS=0`). See `dev/qa.md` for the QA model and `dev/qa/scenarios/` for the test suite. The game itself is harness-agnostic: any agent that reads `AGENTS.md` can play. QA just happened to run in this one.
