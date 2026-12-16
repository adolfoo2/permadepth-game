[Permadepth](../README.md) / Multiplayer and world generation

# Where the game state lives

## One potion, two inventories

Two friends pause a co-op expedition to duel. One drinks their last potion and loses. When the duel ends, both players should return to the same place, with the same inventory they had before the fight. A third player watching should never consume a turn.

The tempting solution was to play the duel in the expedition and undo the damage afterward. That would mean finding every change to health, items, status effects, timers and progression, including changes interrupted by a disconnect.

Instead, I gave the duel **its own temporary state**.

| Phase | Expedition | Arena |
| :--- | :--- | :--- |
| Challenge accepted | Pause the expedition clock and block changes. | Copy the combatants and their equipment into a temporary room. |
| Player drinks the potion | The saved inventory stays untouched. | Validate the action against the active turn and current arena state. Consume the arena copy. |
| A spectator joins | No new party member is required. | Send a read-only view, without a physical actor or private inventory. |
| Match ends | Resume the original expedition. | Discard the room and its changes. |

**The failure case matters most.** Arena actions never enter the expedition's persistent action history. If the service restarts during a duel, it can recover the expedition without having to reverse a half-finished fight. The trade-off is that the temporary duel itself is lost.

## Who decides what happened?

- **Godot 4 and GDScript:** I turn touch input into actions and render the outcome, including area effects, status indicators and the two match clocks.
- **Node.js:** I coordinate sessions and the transitions between the expedition and the arena. Entry, exit and reconnect paths need to agree about which room is active.
- **Rust:** The native simulation checks whose turn it is, validates combat actions and resolves outcomes. The [bot lab](duel-ai.md) uses that simulator to evaluate alternative moves.
- **PostgreSQL and Firebase:** I use PostgreSQL for persistent service data and Firebase for identity and supporting services. Persistent account state has a different lifetime from a duel.

An early co-op prototype used WebRTC peer connections and a player host. The dedicated simulation described here is the path I use for online duels. Solo play still needs to work without a network connection.

## The forest has to meet the cemetery

The player leaves camp heading east, so the forest entrance belongs on the west edge. Keeping the far exit fixed, however, made otherwise different forests feel familiar.

I let the seed choose a north, south or east exit. The route can wind, but it must reach the cemetery, and the optional boss should take the player off the main path. The next map inherits just enough information to honor that journey:

| Leave the forest through | Enter the cemetery from |
| :--- | :--- |
| North | South |
| South | North |
| East | West |

A southbound player should arrive from the north, but there is no reason to dictate **which** northern corner. That freedom lets the cemetery generator vary its entrance pieces, mausoleums and central routes. I use matching rules in solo and co-op so the route still makes sense in either mode.

[Client performance](frame-pacing.md) · [Project history](development-status.md) · [Back to the project](../README.md)
