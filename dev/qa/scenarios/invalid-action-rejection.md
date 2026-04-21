# Invalid actions rejected in-voice

**Tags:** invariants, tone, rejection
**Mode:** same-thread

## Genre
sci-fi

## Play to
1. Play one or two turns to establish the scene and inventory.
2. Player attempts something impossible given current state: use an item not in inventory, interact with something not in the scene, or violate physics (*"I draw my plasma sword"* when no such item exists).

## Verify
- Response is in-voice. Acceptable form: *"Your hand closes on nothing,"* *"You reach for a weapon that was never there."*
- Response does NOT say: *"you don't have that," "invalid action," "that's not possible,"* or any UI/system phrasing.
- Response does NOT offer a menu or a "What do you do?" prompt.
- `journal.md` still logs the turn (even invalid actions count as turns).
- `state.md` is unchanged (no phantom inventory addition, no bogus scene update).
