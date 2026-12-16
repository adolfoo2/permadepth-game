[Permadepth](../README.md) / Development

# From a local prototype to mobile testing

I started programming Permadepth in 2025. Maiikol and I share design and direction. My work spans the client, game simulation, online services, QA tools and release process.

| Stage | Engineering work |
| :--- | :--- |
| First playable prototype | Built the tile-based movement, turn order, combat, inventory and exploration loop in Godot. |
| Online co-op | Added session discovery, player-hosted connections, state synchronization and recovery after interruptions. |
| Dedicated simulation | Integrated Rust combat simulation with a Node.js service and built isolated PvP arenas, spectator views and replayable bot comparisons. |
| Mobile alpha | Prepared Android builds for Google Play testing and iOS builds for TestFlight. Added touch interactions, localization and checks for purchases and restoration. |

## One continuous touch

A tester could hold a direction to walk, slide their thumb to turn, then hit a wall and lose control until they lifted their finger. The wall had correctly stopped the character, but it had also ended the gesture.

I separated the two decisions. A blocked tile stops repeated steps in that direction. The same touch can still slide onto another direction and resume movement. Moving back to the center stops the walk. In combat, a single tap still means one step.

[![The mobile control layout at camp, with a directional pad and action buttons on opposite sides](../media/screenshots/camp.png)](../media/screenshots/camp.png)

## Making intent visible

A potion can be dropped, thrown or drunk. I made the character inside the backpack a drop target: drag a potion onto the character to drink it, food to eat it, or equipment to wear it. Dropping an item on the ground has its own separate target.

[![Backpack showing the character, equipped items, food actions and a separate drop area](../media/screenshots/backpack.png)](../media/screenshots/backpack.png)

## Testing across platforms

I use GdUnit4 to check gameplay and UI behavior, service tests to exercise persistence and receipt handling, and repeatable scenarios to measure frame pacing and bot decisions. I also maintain a Windows QA workflow that pairs the client and server from the same revision.

Permadepth is in private testing. The public materials show the work in progress, not a store release.

[Performance measurements](frame-pacing.md) · [Current priorities](roadmap.md) · [Back to the project](../README.md)
