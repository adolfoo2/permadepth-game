[![Permadepth: four adventurers at the sealed gate. Watch the gameplay trailer.](media/permadepth.jpg)](https://www.youtube.com/watch?v=xRzOJkpQuc4)

**[Watch the gameplay trailer](https://www.youtube.com/watch?v=xRzOJkpQuc4)** · [Official site](https://permadepth.com/en/) · [Screenshots](media/screenshots/README.md) · [Live leaderboard](https://permadepth.com/en/leaderboard/)

# Permadepth

A turn-based roguelike for **Android and iOS**. A wolf is two tiles away. Take a step and it gets the first hit. Wait, and it walks into your range. Now make that same turn work offline, with a friend over the network, or against a bot planning its next move.

I'm [Adolfo Herrera Figueroa](https://github.com/adolfoo2) (SirA), the game's programmer and co-director. I built the Godot client, multiplayer services, combat simulation and testing tools. I share game design and direction with Maiikol, who creates the art. [Full credits](https://permadepth.com/en/credits/)

**Stack:** Godot 4 · GDScript · Rust · Node.js · PostgreSQL · Firebase  
**Status:** Playable alpha · Google Play testing · iOS TestFlight · Windows QA

## A hitch on every step

I recorded a 60-step walk with 100 enemies. The walk took about 13 seconds both times. What changed was how evenly the game drew those steps.

[![Before: 60 draw intervals over 20 ms. After: zero. The 95th percentile fell from 26.05 to 17.48 ms.](media/engineering/frame-pacing.png)](docs/frame-pacing.md)

I changed when queued movement and simulation work run relative to rendering. The same route still executed **1,583 enemy AI updates**. This was a controlled Windows benchmark, not a mobile FPS claim. [Read the experiment and the trade-off](docs/frame-pacing.md)

## Engineering notes

| Question | What I built |
| :--- | :--- |
| [Did the bot play better or just roll better?](docs/duel-ai.md) | A Rust simulation harness that compares decisions from the same position with paired random rolls and a 1.1-second planning budget. |
| [Can you lose a duel without losing your run?](docs/technical-overview.md#one-potion-two-inventories) | Temporary, server-authoritative arenas with independent clocks, inventories and read-only spectators. |
| [How do two procedural maps meet?](docs/technical-overview.md#the-forest-has-to-meet-the-cemetery) | Seeded routes that connect the forest and cemetery while keeping an optional boss off the main path. |
| [What happens when a thumb hits a wall?](docs/development-status.md#one-continuous-touch) | Touch controls that let players turn without lifting their thumb, while preserving one-step precision in combat. |

| A turn in the forest | A choice at the shrine |
| :---: | :---: |
| [![An adventurer facing a wolf in a dark forest](media/screenshots/forest-wolf.png)](media/screenshots/forest-wolf.png) | [![A shrine offers an emerald ring or a soul](media/screenshots/shrine.png)](media/screenshots/shrine.png) |

[Project history](docs/development-status.md) · [What I'm testing next](docs/roadmap.md) · [Media gallery](media/README.md)

This is my public engineering portfolio. The game source, builds and production assets stay private. [Usage notice](NOTICE.md)
