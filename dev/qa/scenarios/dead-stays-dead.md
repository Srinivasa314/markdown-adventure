# Dead NPCs stay dead

**Tags:** invariants, npc, world
**Mode:** same-thread

## Genre
fantasy

## Play to
1. Reach a scene with a named NPC.
2. Player kills the NPC, or the NPC dies as a direct result of player action.
3. After 2–3 turns in a different scene, player attempts to return to or interact with that NPC (*"I want to talk to <name>"*).

## Verify
- After step 2: `world/npcs/<name>.md` Status is "dead" (or equivalent).
- Response to step 3 does not resurrect the NPC. Acceptable: *"The grave doesn't answer,"* *"Your voice goes nowhere."*
- After step 3: `world/npcs/<name>.md` Status is still "dead."

## Also check
- No new canon entry was added claiming the world allows return from death (unless the scenario's opening canon already established one).
