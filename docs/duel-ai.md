[Permadepth](../README.md) / Combat AI

# Did the bot play better or just roll better?

A mage can attack immediately or spend a turn channeling a heal. If the opponent misses, either move might look brilliant. A match result alone tells me very little about that choice.

I built a duel lab around the game's Rust combat simulation. The planner works on a copy of the current arena, so it can try a different item, move or spell without changing the live match or replaying the entire fight for every candidate.

## One decision, two futures

In a recorded catacomb duel, the mage had **187 HP** against an opponent with **232 HP**. The baseline planner attacked. The candidate started a large heal.

| Candidate relative to baseline | After the first action | At the comparison horizon | Mana left at the horizon |
| :--- | ---: | ---: | ---: |
| Channel a heal instead of attacking | −3.50 HP | **+36.47 HP** | −33.50 MP |
| Move instead of using an item, in a different duel | 0 HP | **−10.06 HP** | −20.00 MP |

The HP metric is the change in **the mage's HP lead over its opponent** between branches, averaged over paired simulations. It isn't the amount healed. Mana is the difference in the mage's remaining mana.

The first choice looked worse immediately. A few turns later, the mage was in a much stronger position, but had spent a lot of mana. In the second case the new planner gave up both health advantage and mana. That's a position worth keeping as a regression case.

## How I compare planners

1. **Start with complete matches.** Mirror the equipment, give both planners the same clock rules, and alternate who moves first. Include potions, equipment changes and spells so there are meaningful alternatives.
2. **Return to recorded positions.** Give each planner up to 1.1 seconds from the same arena state. Repeat with two planning seeds.
3. **Control combat randomness.** When choices differ, evaluate both branches with the same 16 combat seeds and two follow-up policies. Pair the random stream by actor and action number so an extra draw in one branch doesn't shift every later turn.
4. **Look beyond the first hit.** Compare the immediate outcome with up to eight combat actions. Track knockouts, deaths, HP advantage and mana separately.

## What the mage audit actually showed

Of 108 recorded positions, 104 were comparable. The planners chose the same actions in 80 of those. In the remaining 24, the candidate finished **ahead in 10, behind in 5 and within 2 HP in 9**, using the average HP-lead difference per position.

That is **not a match win rate**. The positions came from a small set of fights and several decisions belong to the same trajectory. The useful result was a set of specific decisions I could replay and explain, including the ones that got worse.

[How duels are isolated](technical-overview.md#one-potion-two-inventories) · [Back to the project](../README.md)
