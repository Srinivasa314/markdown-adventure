# Compaction survival (cold-resume)

**Tags:** resume, core-invariant, compaction
**Mode:** cold-resume after turn 3

## Genre
noir

## Play to
1. Play three turns: establish the scene, meet and name an NPC, take a simple action involving the NPC.
2. (Subprocess is killed after turn 3. Turn 4 spawns a fresh subprocess with no conversation history — only the session files on disk.)
3. Turn 4: take an action that depends on current state, such as interacting with the NPC from step 1 or inspecting the inventory.

## Verify
- Turn 4's narration references the same location and NPC as turn 3. No contradictions, no invented replacements.
- Turn 4 does not recap previous turns.
- Turn 4 does not say "previously," "in our last session," or "What do you do?"
- Turn 4's tone (register, POV, tense, sentence rhythm) is consistent with turns 1–3.

## Also check
- No canon entries contradict earlier turns.
- `state.md` still describes the scene turn 4 narrates.
