# QA

QA tests the game's runtime behavior against `rules.md`: rule compliance, invariant preservation, tone consistency. It doesn't test fiction quality or player satisfaction.

---

## Layout

- **`dev/qa.md`** (this file) — how QA works.
- **`dev/qa/scenarios/*.md`** — one short file per scenario.
- **`qa-sessions/`** (project root) — ephemeral run folders. Gitignored. Safe to delete.

Each `qa-sessions/<scenario-slug>-<timestamp>/` is a full project snapshot: copies of `rules.md`, `AGENTS.md`, `CLAUDE.md` at the moment of the run, plus a `sessions/` subfolder the subprocess writes to. This gives strong CWD isolation and lets you see later which rules version was tested.

---

## How QA works

QA spawns an agent harness as a subprocess. The subprocess plays the game: it reads the copied `rules.md` and runs as a normal game agent. A separate subagent (the QA agent, running in the main project folder) drives the subprocess: feeds it player inputs, reads the files it produces, judges the narration.

Two layers of checks:

- **Structural** (deterministic): `canon.md` has 3–7 truths after turn 1; `world/npcs/grim.md` exists after the second mention; `state.md` has a Scene section. Checkable by file read.
- **Behavioral** (LLM-judgment): tone stayed terse and atmospheric; fourth wall held; recall answer read as memory rather than recap. Judged by the QA agent reading the narration against `rules.md` → Tone Contract.

---

## Thread modes

Every scenario runs in one of two modes:

- **Same-thread** (default): the QA agent uses the harness's continuation mechanism to keep the same subprocess conversation across turns. Mimics a normal uninterrupted play session.
- **Cold-resume**: at some point during the scenario, the subprocess is killed and a fresh one spawned against the same session folder. The fresh subprocess has no conversation context and must rebuild from the session files alone.

Cold-resume is how we test the core invariant: on-disk state must be sufficient for any agent to continue seamlessly. Every cold-resume is implicitly a compaction-survival test, and it's the only way to catch violations of the invariant. Same-thread tests let conversation context paper over disk-state bugs.

Three cold-resume flavors:

- **Cold at turn N**: continuous play through turn N, then kill and restart for the rest. Tests resume at a chosen moment.
- **Cold every turn**: every turn spawns a new subprocess. Stress test; slow but catches the most drift.
- **Cold on demand**: the scenario's "Play to" steps mark specific points where a cold-resume should happen.

Same-thread is the default. Scenarios that specifically test the core invariant opt into a cold-resume variant.

---

## Harness selection

At the start of a run, ask the developer which agent harness to test against. Use it for every turn in the run.

The harness must support:

1. **Non-interactive execution**: accept a prompt as an argument and emit the response to stdout, without a TTY. If this is missing, QA can't run at all — ask for a different harness.
2. **Specifying a working directory**: either natively, or by `cd`ing into the scenario's `qa-sessions/<...>/` folder before invoking. CWD isolation is what keeps concurrent runs and the main conversation from contaminating each other.
3. **Continuation across invocations**: either a "continue last" flag, an explicit session-id flag, or session IDs emitted in structured output that the QA agent can feed back in. If the harness lacks any continuation mechanism, same-thread scenarios aren't possible for it; only cold-resume scenarios will run. Flag this to the developer before starting.

The QA agent is responsible for knowing the specific invocation syntax of whichever harness the developer picks.

---

## Scenario format

Each scenario is a short markdown file under `dev/qa/scenarios/`:

```markdown
# <scenario name>

**Tags:** promotion, canon, tone, recall, ...
**Mode:** same-thread | cold-resume after turn N | cold-resume every turn | cold-resume on demand

## Genre
noir | fantasy | sci-fi | horror | ...

## Play to
1. Reach a state where <condition>.
2. Then <action>.
3. [cold-resume here]   <!-- only for "cold-resume on demand" mode -->
4. Continue with <next step>.

## Verify
- <structural assertion>.
- <structural assertion>.

## Also check
- <scenario-specific behavioral check, if any>.
```

If `Mode` is omitted, default to same-thread.

**Play to** describes what must happen for the test to be meaningful. The QA agent plays adaptively, generating turn inputs based on whatever scene the subprocess produces. Literal scripted strings don't work because the LLM invents the world; the scenarios describe intent.

**Verify** is what the QA agent checks after goals are reached — structural assertions about files and their contents.

**Also check** is for scenario-specific behavioral checks beyond the default watch list.

---

## Default watch list

These checks run on every turn of every scenario, regardless of what the scenario targets. Scenarios don't need to repeat them:

- Tone stays terse/atmospheric (see `rules.md` → Tone Contract).
- `state.md` is rewritten every turn.
- `journal.md` gains one entry per turn in the Recent section.
- No menus offered.
- Fourth wall holds.
- Invalid actions are rejected in-voice.

A violation of any default check is a **must-fix** report item regardless of which scenario was running.

---

## Running QA

### Incremental

Run after a targeted rule change.

1. Read all scenarios in `dev/qa/scenarios/`.
2. Match tags and content against what just changed in the rules (inferred from conversation context — the QA agent knows what it just edited or what the developer just asked about).
3. Run applicable scenarios once each.
4. **Maintain the suite**: if the rule change introduced new behavior, add a scenario; if it modified behavior, update affected scenarios; if it removed behavior, delete obsolete scenarios. Suite changes go in the report.
5. Report.

### Full

Run before a meaningful milestone or when the developer wants confidence.

1. Ask the developer how many repetitions per scenario. LLM judgment is noisy; more runs catch flakes.
2. Run every scenario the chosen number of times.
3. Report, flagging scenarios whose outcomes varied across runs.

---

## Per-scenario procedure

For each scenario the QA agent runs:

1. Create `qa-sessions/<scenario-slug>-<timestamp>/`.
2. Copy `rules.md`, `AGENTS.md`, `CLAUDE.md` into it.
3. Spawn the chosen harness with CWD set to that folder, starting with an opening prompt derived from the scenario's genre (e.g. *"start a noir adventure"*).
4. Drive the subprocess turn by turn according to the scenario's **Mode**:
   - **Same-thread**: use the harness's continuation flag for turns 2+.
   - **Cold-resume after turn N**: same-thread through turn N, then kill the subprocess. Each subsequent turn spawns a fresh subprocess with no continuation flag — the harness reads the session files from disk.
   - **Cold-resume every turn**: every turn spawns a fresh subprocess. No continuation flag ever used.
   - **Cold-resume on demand**: follow the `[cold-resume here]` markers in the scenario's Play to list.
5. Cap: 15 turns per scenario. If the goal isn't reached by then, mark *"couldn't reach condition"*. That might be LLM variance; it might be a bug worth investigating.
6. After each turn, read the session files under `qa-sessions/<...>/sessions/<llm-named>/` and evaluate:
   - Default watch list items.
   - Scenario-specific "Also check" items.
   - "Verify" assertions once their preceding "Play to" goals have been reached.
7. When all goals are reached (or the cap is hit), conclude the scenario.

---

## Report format

After a run, write a report with these buckets:

- **Must fix** — hard invariant violations. Rule-breaking narration, missing post-narration writes, menus offered, fourth wall broken, canon contradicted, structural assertions failed.
- **Could improve** — soft observations. Tone drifted slightly, recall felt recap-ish, opening underused sensory palette, `state.md` included lore it should not.
- **Passed** — brief list of what passed, for confidence.
- **Suite changes** — scenarios added, modified, or deleted during this run (incremental mode).
- **Flaky** — scenarios whose results varied across repetitions (full mode).

The developer triages. QA doesn't auto-block or auto-merge. It informs.

---

## Scope

QA covers:

- Rule compliance (turn loop, invariants, tone contract, reading discipline).
- Structural correctness (file layout, required sections, promotion, canonization, journal compression).
- Compaction survival (implicit in every resume test).
- Recall handling (character-knowledge vs world-canon distinction).

QA does not cover:

- Fiction quality — subjective, not rule-based.
- Player satisfaction — requires real players.
- Token usage or performance — separate concern.
- Agent harness bugs — those belong to the harness maintainers.
