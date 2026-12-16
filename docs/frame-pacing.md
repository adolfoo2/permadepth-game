[Permadepth](../README.md) / Client performance

# A hitch on every step

A player holds a direction. Each step looks fine on its own, but the walk has a regular hitch. Was enemy AI taking too long, or was the client doing too much work at the same point in each step?

I ran the route with 100 enemies and then repeated it in an empty corridor. **Even with no enemies, there were 60 long intervals in 60 steps.** Reducing the number of enemies would have missed part of the problem.

![Draw intervals over a 60-step walk before and after changing the movement scheduler](../media/engineering/frame-pacing.png)

## What I changed

When a step animation finished, another held input could already be waiting. The client could start processing the next turn before it had drawn the end of the previous one. I let that final frame draw first and prevented two batches of simulation work from piling up before the same draw.

I kept the animation lengths and turn order intact. The route with enemies still ran 1,583 AI updates in each version.

## Same route, three controls

| Scenario | Draw interval p95, before | After | Intervals over 20 ms, before / after |
| :--- | ---: | ---: | ---: |
| Held D-pad, 100 enemies | 26.05 ms | **17.48 ms** | 60 / 0 |
| Held D-pad, empty corridor | 22.32 ms | **17.12 ms** | 60 / 0 |
| Autowalk, 100 enemies | 31.38 ms | **22.50 ms** | 60 / 60 |

**The cost:** the p95 wait from animation end to the next held step rose from 2.77 to 3.70 ms. I accepted that extra fraction of a millisecond because it gave the renderer a chance to show the previous step. Total walking time changed from 13.03 to 13.07 seconds.

**The remaining problem:** automatic walking starts its next step during physics processing. The spikes got shorter, but all 60 still exceeded 20 ms. A single average across both input paths would have hidden that distinction.

## Measurement notes

- Godot 4.5.2 on Windows, GeForce RTX 3060, 60 FPS cap, VSync off.
- Fixed map seed, one warm-up pass, then one measured 60-step run per scenario and version. The graph shows all 782 before and 784 after samples for the held D-pad with enemies.
- Each sample measures the interval between consecutive Godot post-draw signals. The p95 is the interval at or below which 95% of samples fall. At 60 FPS the target is 16.67 ms; 20 ms is a separate threshold for counting spikes.
- These measurements describe the engine's draw cadence on that machine. They don't measure physical display presentation, touch-to-photon latency or performance on a phone.

[Next: testing the duel AI](duel-ai.md) · [Back to the project](../README.md)
