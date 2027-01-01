# Bug Stats â€” Xenowarfare 0.5.7.6

[Back to README](README.md) Â· [Weapon Stats](WEAPON_STATS.md) Â· [Changelog](CHANGELOG.md)

These values come from the current Redot bug resources in `Game/Data/Bugs`. HP is calculated from the resource values before perks, tames, armor and status effects. Attack damage and base movement remain fixed across rounds.

## HP by round

Easy grows ordinary bug HP by 10% through round 30, Medium by 10% through round 40 and Hard by 15% through round 50. All missions begin at round 1. The first table uses Easy. The projections include rounds before a breed can normally appear. Introductory HP uses its first normal round. Grophborg-1000 is quest summoned and has no fixed introductory round.

| Bug | Intro round | HP at intro | Round 1 | Round 10 | Round 20 | Round 30 |
|---|---:|---:|---:|---:|---:|---:|
| Grophemite | 1 | 32 | 32 | 75 | 196 | 508 |
| Hatchling | 4 | 15 | 11 | 26 | 67 | 174 |
| Kamikazimite | 3 | 24 | 20 | 47 | 122 | 317 |
| Spitter | 5 | 35 | 24 | 57 | 147 | 381 |
| Grophemite Weaver | 5 | 35 | 24 | 57 | 147 | 381 |
| Grophemite Shell Head | 7 | 64 | 36 | 85 | 220 | 571 |
| LiteFly | 8 | 78 | 40 | 94 | 245 | 635 |
| Tiger Grophemite | 12 | 114 | 40 | 94 | 245 | 635 |
| PlunderBug | 1 | 106 | 106 | 550 | 1016 | 1480 |
| Grophnaut | 10 | 1250 | 1250 | 1250 | 1500 | 1800 |
| Grophborg-1000 | Quest | Varies | 384 | 3840 | 7680 | 11520 |

Grophborg-1000 HP is tied to the round when the quest fight begins. Its listed values are projections, including rounds when the fight cannot occur.

## Medium and Hard HP

| Bug | Medium intro | Medium R10 | Medium R20 | Medium R30 | Medium R40+ | Hard intro | Hard R10 | Hard R20 | Hard R30 | Hard R40 | Hard R50+ |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Grophemite | 32 | 75 | 196 | 508 | 1317 | 32 | 113 | 455 | 1842 | 7454 | 30154 |
| Hatchling | 15 | 26 | 67 | 174 | 453 | 17 | 39 | 157 | 633 | 2562 | 10365 |
| Kamikazimite | 24 | 47 | 122 | 317 | 823 | 26 | 70 | 285 | 1152 | 4658 | 18846 |
| Spitter | 35 | 57 | 147 | 381 | 987 | 42 | 84 | 342 | 1382 | 5590 | 22615 |
| Grophemite Weaver | 35 | 57 | 147 | 381 | 987 | 42 | 84 | 342 | 1382 | 5590 | 22615 |
| Grophemite Shell Head | 64 | 85 | 220 | 571 | 1481 | 83 | 127 | 512 | 2073 | 8385 | 33923 |
| LiteFly | 78 | 94 | 245 | 635 | 1646 | 106 | 141 | 569 | 2303 | 9317 | 37692 |
| Tiger Grophemite | 114 | 94 | 245 | 635 | 1646 | 186 | 141 | 569 | 2303 | 9317 | 37692 |

Grophnaut gains 20% each boss wave across all modes. Rounds 40 and 50 give 2,160 and 2,592 HP per boss.

## Combat and movement

| Bug | Map | Attack damage | Base speed (m/s) | Other base stats |
|---|---|---|---:|---|
| Grophemite | Both | 32 bite | 6.25 | 1.6 m bite; jungle camo changes appearance only |
| Hatchling | Both | 22 bite | 7.25 | 1.05 m bite; egg sacs from round 4 |
| Kamikazimite | Both | 60 blast | 6.50 | 3.74 m explosion; detonates near a trooper or on death |
| Spitter | Outpost | 20 acid | 5.50 | 13 m acid spit; stays at range |
| Grophemite Weaver | Jungle | 20 acid; web 0 | 5.50 | 15 m spit/web; web slows 20% for 4 s, 16 s cooldown |
| Grophemite Shell Head | Outpost | 32 bite | 5.85 | 25% front armor; 80% while stuck for 3.872 s |
| LiteFly | Jungle | 17 plasma | 7.30 | 14 m plasma; takes 50% extra elemental damage |
| Tiger Grophemite | Both | 32 bite; 48 pounce | 6.95 | 18.7 m/s pounce; 3â€“8.5 m launch distance |
| PlunderBug | Both | None | 2.50 | 5% appearance chance; escapes after 20 s; drops samples when hit |
| Grophnaut | Both | 36 bite; 54 charge; 72 death blast | 3.95 | 20% armor; 15 m/s charge; 5 m death blast |
| Grophborg-1000 | Outpost quest | 36 bite; 54 lightning | 3.95 | 20% armor; 9 m/s liquid mode; HP depends on quest round |

Movement numbers use a non-Scout host at the default 5.3 m/s trooper speed. Host class pace can increase the movement of ordinary bugs and Hatchlings. Values shown are full-health pace before pounces, charges and status effects.

## HP formulas

Let `r` be the round. `round` means whole HP points. For ordinary bugs use c = min(r, difficulty cap) and g = 1.10 or 1.15. PlunderBug uses c = min(r, 30) and `B = 5(râˆ’1)` for rounds 1â€“4 and `B = 42 + 9(câˆ’5)` afterward. Grophborg uses its actual encounter round.

| Bug | HP at round r |
|---|---|
| Grophemite | `round(32 Ã— g^(câˆ’1))` |
| Hatchling | `round(11 Ã— g^(câˆ’1))` |
| Kamikazimite | `round(20 Ã— g^(câˆ’1))` |
| Spitter | `round(24 Ã— g^(câˆ’1))` |
| Grophemite Weaver | `round(24 Ã— g^(câˆ’1))` |
| Grophemite Shell Head | `round(36 Ã— g^(câˆ’1))` |
| LiteFly | `round(40 Ã— g^(câˆ’1))` |
| Tiger Grophemite | `round(40 Ã— g^(câˆ’1))` |
| PlunderBug | `2 Ã— ceil(2.5 Ã— round(1.03 Ã— (20+B)))` |
| Grophnaut | `round(1250 Ã— 1.2^max(0, floor(r/10)âˆ’1))` |
| Grophborg-1000 | `floor(4800 Ã— 0.08 Ã— r)` |

The game rounds ordinary bug HP once after applying compound growth. The PlunderBug, Grophnaut and Grophborg formulas follow their separate progression rules.

## Where to tune bugs

Edit an individual `.tres` file in `Game/Data/Bugs` for a breedâ€™s base stats. Edit `BugCatalog.tres` for the shared growth rate and cap. Medium uses the catalog growth rate. Hard uses 15%.
