# Post-narration writes happen every turn

**Tags:** turn-loop, state, journal, post-narration
**Mode:** same-thread

## Genre
fantasy

## Play to
1. Take three normal actions after the opening: movement, observation, a simple interaction.

## Verify
- After each turn, `state.md` has a later modification time than before the turn (it was rewritten, not appended).
- After each turn, `journal.md` Recent has exactly one new entry.
- No turn ends without a state.md update AND a journal.md append.
