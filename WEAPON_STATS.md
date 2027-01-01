# Weapon Stats — Xenowarfare 0.5.7.6

[Back to README](README.md) · [Bug Stats](BUG_STATS.md) · [Changelog](CHANGELOG.md)

The current **level 0** weapon numbers come from the weapon resources in `Game/Data/Weapons`. They are shown without perks, class bonuses, upgrades, or buffs. Damage after the slash is damage beyond the falloff start. For pellet weapons, damage is **per pellet**. The range is in metres. Magazine / reserve and reload do not apply to melee weapons and throwables; Energy weapons have infinite reserve.

## Primary weapons

| Weapon | Classes | Type | Damage near / far | Range | Fire rate | Magazine / reserve | Reload | Credits |
|---|---|---|---:|---:|---:|---:|---:|---:|
| MSG | Soldier | Shotgun | 78 / 40 | 6.5 m | 1.8/s | 6 / ∞ | 0.8 s (1.67 s empty) | Stock |
| KKC | Scout | SMG | 16 / 9 | 10 m | 9.1/s | 33 / 132 | 1 s | Stock |
| Sticky Launcher | Demolitionist | Sticky bomb | 80 | 10 m | 2.5/s | 6 / 30 | 1.2 s | Stock |
| Cinder Thrower | Exterminator | Thrower | 16 / 14 | 5.5 m | 6.7/s | 45 / 180 | 1.61 s | Stock |
| ARS - 1 | Soldier | Rifle | 22 / 16 | 14 m | 7.6/s | 35 / 150 | 1.5 s | 95 |
| SBS-1 | Scout | Shotgun | 71 / 27 | 6 m | 1.7/s | 8 / 48 | 1.6 s | 95 |
| Log&Launcher | Demolitionist | Launcher | 72 | 14 m | 2.9/s | 9 / 45 | 1.34 s | 95 |
| Cryothrower | Exterminator | Thrower | 7 | 5.5 m | 4.0/s | 40 / 160 | 1.45 s | 95 |
| X-Bow | Scout | Crossbow | 51 | 16 m | 2.0/s | 1 / 9 | 1.1 s | 120 |
| PAP-4 | Exterminator | Shotgun | 18×4 / 11×4 | 6.5 m | 1.4/s | 24 / 192 | 1.33 s | 150 |
| Slow Cooker | Demolitionist | Launcher | 82 | 5.5 m | 3.0/s | 7 / 35 | 1.39 s | 110 |

## Sidearms and deployables

| Weapon | Classes | Type | Damage near / far | Range | Fire rate | Magazine / reserve | Reload | Credits |
|---|---|---|---:|---:|---:|---:|---:|---:|
| Courier Pistol | Scout, Soldier | Pistol | 27 / 23 | 11 m | 4.5/s | 10 / 60 | 0.86 s | Stock |
| Service Pistol | Demolitionist, Exterminator | Pistol | 26 / 24 | 12 m | 3.8/s | 12 / 72 | 0.69 s | Stock |
| LP3 | Scout | Pistol | 21 | 13.5 m | 4.6/s | 8 / ∞ | 1.16 s | 90 |
| Little Beppy | Demolitionist | Turret | 15 / 12 | 9 m | 6.0/s | 2 / 4 | 1.4 s | 100 |
| Zap Gun | Soldier, Exterminator | Pistol | 18 | 10 m | 4.4/s | 8 / 48 | 1.2 s | 130 |
| CP-4a | Scout, Soldier, Demolitionist, Exterminator | Pistol | 17 / 12 | 11.0 m | 7.9/s | 15 / 90 | 0.71 s | 150 |

## Melee weapons

| Weapon | Classes | Type | Damage near / far | Range | Fire rate | Magazine / reserve | Reload | Credits |
|---|---|---|---:|---:|---:|---:|---:|---:|
| Ion Blade | Scout, Soldier, Demolitionist, Exterminator | Melee | 85 | 2.65 m | 2.1/s | — | — | Stock |
| Katana | Soldier | Melee | 80 | 3.0 m | 2.6/s | — | — | 95 |
| Aegis & Shield | Soldier, Demolitionist | Melee | 100 | 3.6 m | 1.9/s | — | — | 150 |
| Da Bunka | Exterminator | Melee | 94 | 2.8 m | 2.1/s | — | — | 130 |

## Throwables

| Weapon | Classes | Type | Damage near / far | Range | Fire rate | Magazine / reserve | Reload | Credits |
|---|---|---|---:|---:|---:|---:|---:|---:|
| Blast Grenade | Scout, Soldier, Demolitionist, Exterminator | Grenade | 120 / 56 | 8.6 m | — | — | — | Stock |
| Molotov | Exterminator | Grenade | 90 | 8.6 m | — | — | — | 100 |
| Cryo Bomb | Demolitionist, Exterminator | Grenade | 9 | 8.6 m | — | — | — | 120 |
| ShockBomb | Scout | Grenade | 87 | 8.6 m | — | — | — | 100 |
| Stick-Nade | Scout, Soldier, Demolitionist, Exterminator | Grenade | 101 | 8.6 m | — | — | — | 150 |
| Splinter Bomb | Demolitionist | Grenade | 101 | 8.6 m | — | — | — | 120 |
| PartyBomb | Scout, Demolitionist | Grenade | 114 | 8.6 m | — | — | — | 100 |
| Tomo-Hawks | Scout, Soldier, Demolitionist, Exterminator | Grenade | 126 | 9.5 m | — | — | — | 70 |

## How the weapons work

- **KKC, ARS-1 and CP-4a:** full-auto fire. The KKC is a fast, short-to-mid-range SMG; the ARS-1 reaches farther. The CP-4a has 15 shots in a fast-emptying magazine.
- **MSG and SBS-1:** both hit every bug in a cone and knock them back. MSG has infinite reserve and a slower empty reload. SBS-1 is the Scout shotgun.
- **Sticky Launcher:** the shots stick to bugs or the floor. Right-click detonates them; a live-bug stick gets +50% blast damage. The blast radius is 4 m.
- **Cinder Thrower:** short-range fire stream. Its base tank is 45 with 180 reserve, and each hit also burns for 4 damage per second for 3 seconds.
- **Cryothrower:** short-range frost stream. From the fourth hit in a streak, each hit has a 50% freeze chance. The freeze lasts 3 seconds; Grophnauts thaw sooner.
- **PAP-4:** one pump fires four 18-damage pellets at close range, using four rounds. Each pellet has a 10% infection chance. An infected bug hatches a Cyworm on death: 60 HP, 30-damage laser at 3.5 shots/s, 8 m range, 25 s life, up to 6 per player.
- **X-Bow:** 51 direct damage plus 79 explosion damage within 1.6 m. Right-click uses one bolt to fully heal or revive an ally.
- **Log&Launcher and Slow Cooker:** Log&Launcher deals +50% blast damage on a direct bug hit. Slow Cooker rolls a grenade for 1.3 s before its 3.6 m blast; a pre-landing direct hit gives +30%.
- **Little Beppy:** deploy up to two auto-turrets. Each has 80 HP and 100 ammo; its shots use the listed 15 / 12 damage at 6 shots/s and 10 m turret range. A magazine of 2 represents deployables in hand.
- **Zap Gun:** a normal hit has a 15% chance to shock for 1.5 s. Hold fire for 1 s to spend 4 rounds on a 92-damage, 3 m-radius blast that always shocks.
- **Katana:** every third swing is a heavy strike; see the weapon resource for its multiplier. **Da Bunka** has a 140-damage ground slam in a 1.8 m radius on right-click. **Aegis & Shield** blocks 75% of incoming ranged damage while raised.
- **Blast Grenade, Stick-Nade, Splinter Bomb and PartyBomb:** Blast Grenade explodes after a 0.95 s fuse. Stick-Nade sticks, deals its separate 8 stick damage, then blows after 2.5 s with +50% damage to the stuck bug. Splinter Bomb bursts into four 63-damage child bombs with 2 m radii. PartyBomb lures ordinary bugs for 6.5 s, then explodes.
- **Molotov, Cryo Bomb, ShockBomb and Tomo-Hawks:** Molotov leaves expanding fire that slows bugs 40% and burns for 8 damage per second. Cryo Bomb freezes within 2.5 m and deals 63 freeze damage. ShockBomb chains between nearby bugs every 0.4 s and stuns them. Tomo-Hawks deal 126 direct damage at up to 9.5 m with no explosion.

## Damage and upgrades

Weapons can reach level **15**. Base damage, explosions, specials and other level-scaled damage gain **5% of their level 0 value per level**, rounded to a whole damage point (+75% at level 15). Range, fire rate, magazines and reload time stay fixed unless a perk or other run modifier changes them. The Armory shows your current level; hold **Ctrl** there to compare level 0 stats.

Throwables have no magazine or reserve stat: their carried count comes from class capacity and throwable-specific modifiers. The Calvary turret is a **Calvary perk companion**, not a shop weapon: 150 HP, 150 ammo, 20 damage up to 5 m and 18 afterward, 9 m range, 4.8 shots/s.
