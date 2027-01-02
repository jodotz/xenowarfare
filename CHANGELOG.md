# Xenowarfare changelog

[Back to the README](README.md)

## BETA 0.5.8

### Playtest changes

- Max Ammo fills reserves and grenades. Loaded rounds and reload progress carry through the pickup.
- Round-end revives bring downed troopers and bots back at 20% HP, down from 100% (−80%).
- Trooper Stats now has a class dropdown, total samples collected and a single-mission pickup record. These counters start at zero on older saves. Squadmates need matching builds for co-op.
- Map Select scrolls through destinations and shows each map’s spawn list. Fixed garbled symbols in the ammo display, camp and stats.

### Camp and squad UI

- Map Select now previews each map in 3D, with a bug roster and first appearance rounds. The host confirms the next destination. Guests can browse.
- Rank emblems frame the Stats portrait, float above players at camp and appear beside mission squad names. Each level changes the emblem. Career opens with the badge, EXP, kills, rounds survived and highest round.
- Moved Trade Samples below the rank display. Armory cards now fit all 20 upgrades on one row.

### Career

- Trooper level now runs from 1 to 999. Your badge and EXP appear at camp, in Trooper Stats and on the results screen. [Career progression](README.md#career-progression) lists the rewards and badges.
- Returning troopers automatically receive credit once for their saved kills and rounds survived. Use the same build across your squad.

### Suit perks and emotes

- **Blunderbuss** (Common) adds 20% shotgun damage and 5% fire rate per level. **Overheating** (Common) adds a 4% chance per level to ignite a target for 16 damage per second for 3 seconds on an Energy hit.
- Rock Paper Scissors shows a countdown and plays against a random hand after 10 seconds alone. Hand choices and results pop up in speech bubbles.
- Adjusted the Macarena and Air Thrust arm poses. Air Thrust uses the trooper’s “Whooo!” callout.

### Weapon balance

Weapons now reach level 20, up from 15 (+33.3%). The maximum damage bonus rises from +75% to +100% (+25 percentage points). Cinder Thrower burn scales from 4 to 8 damage per second (+100%) at level 20. See [Weapon Stats](WEAPON_STATS.md) for base values.

| Weapon | Stat | Before | After | Change |
|---|---|---:|---:|---:|
| MSG | base damage | 78 | 75 | -3.8% |
| MSG | falloff damage | 40 | 65 | +62.5% |
| MSG | reload time | 0.8 s | 0.7 s | -12.5% |
| MSG | empty reload time | 1.67 s | 2.1 s | +25.7% |
| Log&Launcher | base damage | 72 | 70 | -2.8% |
| Log&Launcher | fire rate | 2.9/s | 3.3/s | +13.8% |
| Sticky Launcher | base damage | 80 | 84 | +5.0% |
| SBS-1 | base damage | 71 | 75 | +5.6% |
| SBS-1 | falloff damage | 27 | 42 | +55.6% |
| SBS-1 | range | 6 m | 7.5 m | +25.0% |
| KKC | base damage | 16 | 18 | +12.5% |
| KKC | falloff damage | 9 | 12 | +33.3% |
| ARS - 1 | base damage | 22 | 26 | +18.2% |
| ARS - 1 | falloff damage | 16 | 20 | +25.0% |
| Slow Cooker | base damage | 82 | 80 | -2.4% |
| Slow Cooker | fire rate | 3/s | 2.95/s | -1.7% |
| Cryothrower | base damage | 7 | 8 | +14.3% |
| Cryothrower | freeze damage | 50 | 63 | +26.0% |
| Cryothrower | fire rate | 4/s | 5/s | +25.0% |
| Cryothrower | range | 5.5 m | 6 m | +9.1% |
| Cryothrower | falloff start | 5.5 m | 6 m | +9.1% |
| Cryothrower | magazine size | 40 | 35 | -12.5% |
| Cryothrower | starting reserve | 160 | 140 | -12.5% |
| X-Bow | base damage | 51 | 70 | +37.3% |
| X-Bow | explosion damage | 79 | 110 | +39.2% |
| X-Bow | blast radius | 1.6 m | 2.2 m | +37.5% |
| X-Bow | reload time | 1.1 s | 2.2 s | +100.0% |
| Zap Gun | base damage | 18 | 19 | +5.6% |
| Zap Gun | charge damage | 92 | 95 | +3.3% |
| Service Pistol | base damage | 26 | 34 | +30.8% |
| Service Pistol | falloff damage | 24 | 27 | +12.5% |
| Courier Pistol | fire rate | 4.5/s | 5.4/s | +20.0% |
| Courier Pistol | magazine size | 10 | 12 | +20.0% |
| Courier Pistol | starting reserve | 60 | 72 | +20.0% |
| LP3 | base damage | 21 | 22 | +4.8% |
| LP3 | fire rate | 4.6/s | 4.8/s | +4.3% |
| Little Beppy | base damage | 15 | 16 | +6.7% |
| Little Beppy | turret ammo | 100 | 80 | -20.0% |
| Blast Grenade | blast radius | 3.5 m | 4 m | +14.3% |
| Stick-Nade | base damage | 101 | 100 | -1.0% |
| Stick-Nade | stick damage | 8 | 10 | +25.0% |
| Stick-Nade | blast radius | 2.5 m | 3 m | +20.0% |
| PartyBomb | base damage | 114 | 105 | -7.9% |
| Splinter Bomb | base damage | 101 | 95 | -5.9% |
| Splinter Bomb | child damage | 63 | 70 | +11.1% |
| Molotov | base damage | 90 | 80 | -11.1% |
| ShockBomb | base damage | 87 | 90 | +3.4% |
| Cryo Bomb | base damage | 9 | 10 | +11.1% |

## BETA 0.5.7.6

- The host chooses difficulty at the buggy yard in place of Round Select. Easy grows ordinary bug HP by 10% through round 30, Medium by 10% through round 40 and Hard by 15% through round 50. All missions begin at round 1.
- Fixed entrance paving and co-op aim corrections at the Outpost. Moving the cursor over cliffs keeps terrain opaque.
- Added Rock Paper Scissors and Air Thrust. Match builds for co-op.
- Bugs use editable resources and fixed attack damage and speed across rounds. See [Bug Stats](BUG_STATS.md) for every breed and [Weapon Stats](WEAPON_STATS.md) for gear.
- Grophnaut gains 20% HP each boss wave, starting at 1,250 on round 10, then 1,500 and 1,800.

| Stat | Before | After | Change |
|---|---:|---:|---:|
| Grophemite round 1 HP | 80 | 32 | −60% |
| Grophemite round 20 HP (Easy) | 201 | 196 | −2.5% |
| Hatchling base HP | 12 | 11 | −8.3% |
| Kamikazimite base HP | 12 | 20 | +66.7% |
| Spitter / Weaver base HP | 14 | 24 | +71.4% |
| Shell Head base HP | 21 | 36 | +71.4% |
| LiteFly base HP | 25 | 40 | +60% |
| Tiger base HP | 24 | 40 | +66.7% |
| Grophnaut base HP | 1,150 | 1,250 | +8.7% |
| Grophnaut death radius | 4.6 m | 5 m | +8.7% |
| Weaver range | 15.5 m | 15 m | −3.2% |
| Grophnaut charge / Grophborg lightning | 46 | 54 | +17.4% |
| Grophnaut death blast | 59 | 72 | +22.0% |
| Adult bite, round 1 | 14 | 32 | +128.6% |
| Tiger pounce speed | 17 m/s | 18.7 m/s | +10% |
| Kamikazimite blast damage | 55 | 60 | +9.1% |
| Kamikazimite speed | 6.62 m/s | 6.50 m/s | −1.8% |
| Hatchling bite damage | 23 | 22 | −4.3% |
| Hatchling speed | 6.99 m/s | 7.25 m/s | +3.7% |
| Spitter / Weaver acid damage | 22 | 20 | −9.1% |
| Spitter / Weaver speed | 5.62 m/s | 5.50 m/s | −2.1% |
| Shell Head speed | 5.93 m/s | 5.85 m/s | −1.3% |
| Shell Head stuck time | 4.4 s | 3.872 s | −12% |
| Tiger pounce damage | 45 | 48 | +6.7% |
| Tiger running speed | 6.87 m/s | 6.95 m/s | +1.2% |
| PlunderBug appearance chance | 10% | 5% | −50% |
| PlunderBug speed | 2.6 m/s | 2.5 m/s | −3.8% |
| LiteFly speed | 7.18 m/s | 7.30 m/s | +1.7% |

Melee damage increased by 66.67% and throwable damage by 26%, rounded up. Tomo-Hawks range increased from 8 to 9.5 m (+18.8%).

## BETA 0.5.7.5 (December 2026)
Fixes, balance, a new bug and rebindable controls. Everyone in a squad needs the same 0.5.7.5 build to play together.

**New bug: Grophemite Weaver** (Bug Jungle only, round 5+)
- Replaces the Spitter in the Bug Jungle. Spitters now only appear on the Abandoned Outpost, like Shell Heads, and the jungle has LiteFlies and Weavers instead.
- A Spitter's health, damage and speed, but 20% bigger, with range 13 → 15.5 m (+19.2%). Darker purple, with a black hourglass on its abdomen and a crest on its head.
- It spawns with a web ready, then gets a new one every 16 seconds, and spits acid in between. A web does no damage, but for 4 seconds it slows the trooper it hits by 20% (walking and sprinting, co-op friends and bots too) and thick webbing covers the edges of your screen almost completely, leaving only the middle clear. Then it fades. A raised Aegis shield blocks it.
- Beast Tamer works on Weavers (a tamed one only spits acid). Weavers have their own line in Trooper Stats.

**Emotes**
- New emote: **Shimmy**, for 5 Super Samples in the Emotes tab of the Character Customization tent. Like the other emotes it loops until you move or take damage. It has no sound.

**Controls**
- New **Controls** tab in the main menu's Settings, listing all 26 actions in four groups: Movement, Combat, Weapons and Squad.
- Each action has a main key and a spare key. Click one and press a new key or mouse button. Picking a key that's already in use swaps the two actions, and **Reset Tab** brings back the defaults.
- Esc and F1 can't be reassigned. A short list below shows the controls that never change.
- Key hints in camp, on missions, in tents and in weapon descriptions now show your own keys, and the help line at the bottom of a mission lists every key.
- The default keys haven't changed.

**Fixes**
- Launchers no longer reach past their range when your cursor is on a bug. With a bug near the edge of range, shots could land up to 1.6 m too far. This affected the Log & Launcher, X-Bow, Sticky Launcher, Stick-Nade and the Slow Cooker's aim guide. Blasts and the aim guide now stop at the weapon's range, and a bug right at the edge still takes a full direct hit.
- Slow Cooker direct hits are consistent: its grenades now follow a moving bug like the other launchers. A grenade that lands first still rolls past bugs without the direct-hit bonus.

**Balance**

| Weapon / perk | Stat | Before | After | Change |
|---|---|---|---|---|
| Slow Cooker | Cook time | 2.6 s | 1.3 s | −50% |
| Slow Cooker | Damage | 80 | 82 | +2.5% |
| PAP-4 | Long-range damage (base) | 9x4 | 11x4 | +22.2% |
| Molotov | Slow on burning bugs | 25% | 40% | +60% |
| Grophnaut | Health at round 10 | 1,000 | 1,150 | +15% |
| Grophnaut | Health at round 20 | 1,270 | 1,420 | +11.8% |

- PAP-4: close range stays 18x4.
- Slow Cooker: at long range a grenade can blow up just before it stops rolling, because of the shorter cook time.
- Hack n Slash: works the same, it never stacked. Another melee kill only restarts its 8-second timer, and the description now says so.

## BETA 0.5.7.4 (December 2026)
Minimap and bot update. Everyone in a squad needs the same 0.5.7.4 build to play together.

**Danger markers** (solo and co-op)
- Middle click a bug to mark it as a danger, say a Grophnaut or a PlunderBug. It gets a red warning sign on every player's minimap, a "!" over its head and a ping sound.
- One mark per player. It lasts until the bug dies, you mark another, or you middle click it again.
- Players without a facility map still see the "!" and hear the ping.
- Bots check their health when a bug is marked. They go in on a Grophnaut at 60% health or more, a Tiger Grophemite at 45%, a regular bug at 25% and a PlunderBug at 15%. Below that they back away from it, but keep shooting.

**Minimap**
- Gunfire pulses out on the minimap from the shooter: yellow for you, blue for the squad, green for companions. Not for melee or grenades.
- Companions (turrets, Cyworms and tamed bugs) are green circles. Bot squadmates stay blue.

**Smarter bots**
- Bot difficulties moved up a step: the old Easy is gone, the old Normal is now **Easy**, the old Hard is now **Medium**, and there's a new, smarter **Hard**. New bots start on Medium.
- Hard bots shoot the most urgent bug first, back away from bites and blasts, and sidestep acid and charges. They switch guns instead of standing still to reload, throw grenades into crowds, and help squadmates in trouble, healing and reviving with the X-Bow.
- The development-only `/RunBotLobby` command now takes `easy`, `medium` or `hard` (`normal` still works and means Medium).

**Fixes**
- Fixed a rare turret error.

## BETA 0.5.7.3 (December 2026)
Settings update.

**Settings menu**
- **Settings** on the main menu is now a full settings menu with Display, Graphics, Audio and Game groups. The pause menu keeps its quick settings as before.
- **Display:** windowed, borderless or exclusive fullscreen, resolution, VSync, FPS limit (30 to 240, or unlimited) and an FPS counter.
- **Graphics:** a Quality preset from Very low to Ultra, plus render scale, upscaling, anti-aliasing, shadows, ground plants, map lights and glow on their own. High is the default and matches how the game looked before, so nothing changes unless you change it.
- **Audio:** new music volume next to master volume.
- Changes show right away behind the menu and are saved. In fullscreen, a lower resolution only softens the 3D world, so menus and text stay sharp.

## BETA 0.5.7.2 (December 2026)
Updater update.

**Check for updates**
- Now works in a copy cloned with git too, and leaves the git data alone. Git copies on 0.5.7 or 0.5.7.1 need one last `git pull` to get here. After updating with the button, git sees the new files as local changes and `git pull` refuses until you discard them.
- Before downloading, it shows the download size and the game's size before and after, for example: "Download: 14.7 MB (2 files). Most of that replaces files you already have. Game size: 157.9 MB now, 156.6 MB after (-1.3 MB)."

## BETA 0.5.7.1 (December 2026)
A small update, and the first one to try out **Check for updates** in the main menu. Everyone in a squad needs the same 0.5.7.1 build to play together.

**Trooper Stats**
- Two new stats, per class and for all classes: **Highest round** (the highest round you've reached) and **Rounds survived** (every round you've finished). Both show up in **Compare Squad** charts too.
- They start at 0, because 0.5.7 didn't record them. Everything else you've already earned stays.

**Emotes**
- **Butt Shake** is rebuilt: the trooper bends right over, face down, and keeps the butt jiggling with a new cheek-clap sound.

## BETA 0.5.7 (December 2026)
Everyone in a squad needs the same 0.5.7 build to play together.

**Check for updates**
- New **Check for updates** button on the main menu, below Credits. It finds the newest build for your system (Windows or Linux), downloads only the files that changed, installs them and restarts the game.

**Trooper Stats**
- New **Trooper Stats** menu: click your class's face above the loadout pictures in camp.
- It keeps a lifetime record per class, counted from 0.5.7: bugs killed, assists, downs, games played, time played, most fired weapon (most shots), most used weapon (longest held), kills of every bug type, and kills, shots and time held for each weapon. Kills by tamed bugs, perks and power-ups have their own row.
- Tabs switch between **All classes** and each class.
- **Co-op:** right-click a squadmate at camp to open their stats, switch between everyone in the lobby, and press **Compare Squad** for a chart of each stat side by side.
- Stats are saved on your own PC as you play (every 30 seconds, at the end of a run and when you leave). `/ResetSave` clears them too.

**Bugs**
- Health numbers no longer float above bugs, Grophnauts included.
- **Wounded bugs:** you can see how hurt a bug is instead.
  - At 70% health one leg breaks (a green stump) and the bug limps.
  - At 50% a second leg breaks, green blood sprays out, and it keeps oozing, more as the bug weakens.
  - At 20% the third leg breaks and the bug leaves a trail of green splats.
  - The leg that breaks is on the side the hit came from. Walking speed drops with each broken leg; lunges, pounces and knockback aren't slowed. Tamed bugs limp too.
  - Not on Grophnauts or hatchlings. PlunderBugs and LiteFlies only look hurt (LiteFlies get torn wings).

**Weapon balance**

| Weapon | Stat | Before | After | Change |
|---|---|---|---|---|
| CP-4a | Damage | 15 | 17 | +13.3% |
| LP3 | Fire rate | 4.8 shots/s | 4.6 shots/s | −4.2% |
| Tomo-Hawks | Damage | 88 | 100 | +13.6% |
| Tomo-Hawks | Carried | 8 | 6 | −25% |

These are base (level 0) numbers. With one upgrade level the CP-4a shows 16 → 18 in the Armory.

**Camp**
- The loadout pictures on the right of the camp screen moved down a little to make room for the Trooper Stats button.

## BETA 0.5.6 (December 2026)
Everyone in a squad needs the same 0.5.6 build to play together. (This update was planned as 0.5.5.1.)

**Performance**
- Bug Jungle draws about a tenth of the plant detail each frame, because plants off screen are skipped. The big hitches in Bug Jungle are gone.
- Bugs and troopers take about half the work to draw, with the same look.
- Stab plants rest when nobody is near them.
- The minimap and HUD only redraw the parts that changed.

**Samples**
- Samples nobody picks up now disappear after 3 rounds (one dropped in round 5 is gone when round 8 starts). Super Samples never disappear.

**Fixes**
- Fixed a crash that sometimes happened while closing the game.

**Suit colors**
- New **Colors** tab in the Character Customization tent, in the style of Warframe's color picker. Paint five parts of your suit: **primary**, **secondary**, **tertiary**, **accent** and **visor**.
- Colors come from **palettes**. You start with none and wear your class colors; a palette costs **10 Super Samples** and unlocks its colors for every class. The first one is **Default** (90 colors), with more to come.
- Locked colors can be tried on before you buy. Friends see your colors in co-op. Guerilla Warrior camouflage is drawn from your primary and secondary colors.
- Fixed: shoulder pads were blue on every class the first time a trooper appeared.

**Emotes**
- 3 new emotes for **5 Super Samples** each: **Slow Clap**, **Hip Dance** and **Macarena**. Buy them in the Emotes tab; one purchase covers every class.
- Emotes now loop until you **move** or **take damage**. Shooting and throwing are ignored while you emote, instead of ending it.
- Friends who join while you're emoting see the emote too.

**Bot test command** (development builds only)
- `/RunBotLobby` no longer deploys straight away. The bot takes over your trooper at camp, walks to the buggy and drives out to start the run. It only brings the bots you've added, never extra ones.

## BETA 0.5.5 (December 2026)
Everyone in a squad needs the same 0.5.5 build to play together.

**Camp**
- You walk 2.5x faster in camp (the buggy keeps its speed).
- The tent yard is 7.2 m wider. **Class Select** is now a computer on its right side, and you arrive in front of it.
- The old Class Select tent is now the **Character Customization** tent. It always edits the class you're playing, with four tabs: **Loadout**, **Skin**, **Emotes** and **Phrases**, and a turning 3D trooper that shows your changes.
- The loadout builder moved there from the Weapons tent. The Weapons tent no longer has a Loadout tab or an Equip button: it's for browsing, comparing, upgrading and buying.
- Each class can have a **Default** loadout. The built-in loadout is now called **Stock gear**.

**Bots**
- AI bots now carry the default loadout you set for their class (weapons, throwable and perks), or stock gear if there isn't one.
- For testing, development builds have a new console command, `/RunBotLobby <easy|normal|hard|off>`, that lets a bot play your trooper with your own loadout and perks in a solo game. It isn't in normal release builds.

**Emotes and phrases**
- Hold **I** for an 8-slot emote wheel and let go over an emote: **Dab**, **Thumbs Up** and **Butt Shake** (with claps).
- Keys **5 to 9** say a phrase in a speech bubble: **Lets Go**, **Thanks**, **Whooo!**, **No** and **Yes**.
- Pick your emotes and phrases per class at Character Customization. Friends see them in camp and on missions.

**End of a run**
- The "start again" prompt is gone. When the squad falls, a **Squad Down** screen plays its own music and shows everyone's Tab scoreboard stats and what you earned. Press **Enter** to fade back to camp. In co-op the host confirming takes everyone back; once all friends confirm, a 10 second countdown starts.
- The game no longer pauses when the squad falls: the bugs keep attacking the bodies behind the stats screen.
- Fixed: names on the Tab scoreboard were invisible.

**Bug Jungle**
- Rebuilt and bigger: 220 m → 292 m across (+33%). Temple Ruins in the middle, 4 clearings around it and 10 on an outer loop, with 3 new ones: **Ranger Camp**, **Firefly Meadow** and **Boneyard**.
- No more dead ends: every clearing has at least 3 exits. Wide lantern-lit main trails run around the loop and from south to north; side trails are narrower (and that's where the stab plants are).
- Smooth walls instead of stepped ones, so you no longer get stuck on edges or in gaps.
- Signposts at each trail name the next clearing, and trails and rivers show on the minimap.

**Weapon balance**

| Weapon | Stat | Before | After | Change |
|---|---|---|---|---|
| Little Beppy | Damage | 14 | 15 | +7.1% |
| Little Beppy | Long-range damage | 11 | 12 | +9.1% |
| Little Beppy | Turret health | 75 | 80 | +6.7% |
| Little Beppy | Reserve ammo | 115 | 100 | −13.0% |
| Sticky Launcher | Damage | 84 | 80 | −4.8% |
| Sticky Launcher | Range | 12 m | 10 m | −16.7% |
| Log&Launcher | Damage | 80 | 72 | −10% |
| Log&Launcher | Reload | 1.29 s | 1.34 s | +3.9% (slower) |
| Log&Launcher | Reserve ammo | 36 | 45 | +25% |
| Slow Cooker | Damage | 85 | 80 | −5.9% |
| Cryothrower | Damage | 5 | 7 | +40% |
| Cryothrower | Reload | 1.6 s | 1.45 s | −9.4% (faster) |
| Cinder Thrower | Damage | 20 | 16 | −20% |
| Cinder Thrower | Long-range damage | 11 | 14 | +27.3% |
| Cinder Thrower | Magazine | 50 | 45 | −10% |
| Cinder Thrower | Reserve ammo | 200 | 180 | −10% |
| PartyBomb | Lure time | 8 s | 6.5 s | −18.8% |
| KKC | Damage | 13 | 16 | +23.1% |
| KKC | Magazine | 30 | 33 | +10% |
| KKC | Reserve ammo | 120 | 132 | +10% |
| MSG | Damage | 69 | 78 | +13.0% |
| SBS-1 | Damage | 67 | 71 | +6.0% |
| ARS-1 | Damage | 20 | 22 | +10% |
| ARS-1 | Fire rate | 8 shots/s | 7.6 shots/s | −5% |

Slow Cooker and Cryothrower long-range damage moved with their base damage (both were the same as base before).

- **Molotov:** bugs in the fire are slowed by 25%, so they stay in the flames longer and burn more. Two fires don't stack, but it does stack with Cryo slows. Works on bosses too.
- **Da Bunka:** you can't be hurt while you're in the air during the ground slam. Before takeoff and the short landing recovery are still open.

**Perks**
- **Vampirism:** heal from damage dealt 10% → 7% (−30%).
- 7 new perks:
  - **Bigger Boom** (Common): +5% blast radius per level for everything you own that has one (grenades, launchers, X-Bow, Zap Gun charged blast).
  - **Hack n Slash** (Common): each melee kill gives +20% move and melee swing speed per level for 8 seconds.
  - **Reuse Reduce & Recycle** (Common): every secondary shot has a 5% chance to give back 3% of your primary's ammo per level.
  - **Hyper Friends** (Common): companions move and fire 5% faster per level.
  - **Explosion Resistance** (Rare): 15% less explosion damage per level.
  - **Element Up** (Rare): +20% elemental damage per level, burning and freezing included.
  - **Explosive Round** (Epic): Standard weapons have a 10% chance per hit to set off a 100 damage explosion with a 2.2 m radius. Stacks with explosive weapons.
- New **Legendary** rarity. Legendary perks show as a **?** in the Suit Perks tent until they're unlocked, then cost 20 Super Samples. There's one so far.

## BETA 0.5.4.1 (December 2026)
Bug fix and co-op update. Everyone in a squad needs the same 0.5.4.1 build to play together.

**Multiplayer**
- Less lag for friends: your own trooper now moves the moment you press a key instead of waiting for the host to answer.
- The game sends about 80% less network data during a match.
- Bugs that died on the host's screen no longer stay standing on friends' screens.
- Friends could stop being able to pick up samples (and other pickups) for the rest of a run after a power-up ran out. Fixed.

**Minimap**
- The resupply crate now shows as a **green square** for everyone with a map (Scouts, or anyone who picked up the facility map). Before, only Scouts saw it, as an orange square.

**Fixes**
- The trade buttons were missing from the Trade Samples menu in exported builds. They're back.
- Fixed a secret that didn't show up properly in exported builds.

## BETA 0.5.4 (December 2026)
Everyone in a squad needs the same 0.5.4 build to play together.

**Aiming**
- New round crosshair that follows the mouse in combat. It turns red over a bug and fades out past your weapon's range.
- Grenade launchers (Sticky Launcher, Log&Launcher, Slow Cooker), the X-Bow and the Zap Gun's charged blast show their flight path and landing spot before you fire.
- New **Show blast radius** setting (main menu settings and pause menu, off by default) adds a circle showing how big the blast will be.
- Launcher shots and X-Bow bolts now land where you aim, in co-op too. X-Bow bolts explode at the crosshair instead of always flying their full 16 m.

**Zap Gun rework**
- Everything is on left click now. A quick click fires a normal shot when you let go, and holding for 1 second fires the charged blast by itself. You can no longer hold the trigger for automatic fire, and right click does nothing on the Zap Gun.

| Weapon | Stat | Before | After | Change |
|---|---|---:|---:|---:|
| Zap Gun | Damage | 17 | 18 | +5.9% |
| Zap Gun | Charge shot damage | 80 | 92 | +15% |
| Zap Gun | Charge radius | 2.6 m | 3.0 m | +15.4% |
| PartyBomb | Carried | 3 | 2 | −33.3% |
| PartyBomb | Carried (Demolitionist) | 4 | 3 | −25% |

**Grophnaut**
- Round 10 health 720 → 1,000 (+38.9%), 1,270 at round 20. Armour still soaks 20% of every hit.

**Suit Perks**
- New Rare perk **Stamin Up**: +20% sprint stamina per level, 3 levels for 9, 14 and 18 samples (up to +60%).
- **Toughness:** 4% → 5% less incoming damage per level (+25%), so 25% at level 5.
- The Suit Perks screen is sorted into collapsible categories: Damage, Durability, Ammo, Companions and Utility. Perks stay in rarity order inside each category.

**Trade menu**
- Redesigned around the currency icons: each trade shows what you give and what you get, so it's clear what you're trading for what. Rates are unchanged.

**Secrets**
- The Abandoned Outpost now holds a secret for squads that bring every class. We won't spoil it here.

**Fixes**
- Tamed bugs no longer stop moving after a DNA Bomb.
- The trade menu no longer changes shape the first time you make a trade.

## BETA 0.5.3.1

- **PlunderBug appearance.** A pale grey, segmented body wriggles along the ground. Four feelers sweep back from a dark grey head, with a cluster of three blue eyes on each side.
- **PlunderBug health.** 2.5× → approximately 5× an adult Grophemite’s HP for the same round (**+100%**). The game doubles the previous rounded HP total.
- **PlunderBug escape time.** 25 seconds → 20 seconds (**−20%**). The timer starts when the bug can take damage.
- **PlunderBug size.** 1.00× → 1.12× (**+12%**). The hit area grows with the model.
- **Interface.** Blue panels, gold selection markers and clearer prompts help you choose a class, set up gear and find your way from camp to your first mission.

## BETA 0.5.3

**Camp and equipment**

- Class Select shows each class’s loadout name and skin. Switch saved loadouts on the class card. Use the Armory to edit individual weapons.
- Each class now has four custom loadouts, down from ten, plus **Default** for stock weapons and no perks. The list grows as you save. Older saves keep their extra entries on disk.
- Use the **Character Customizations** computer in the tent yard to change skins. Each saved loadout remembers its own skin.
- Four icons on the right show your equipped gear in camp. During combat, weapon descriptions are available in the Armory and the HUD shows charge progress while charging.
- A new skippable intro plays at launch.

**Weapon balance**

Percentages show the change relative to the previous value, rounded to one decimal place. Damage uses level 0 values.

| Weapon | Stat | Before | After | Change |
|---|---|---:|---:|---:|
| **Cinder Thrower** | Magazine | 30 | 50 | **+66.7%** |
| **Cinder Thrower** | Reserve ammo | 120 | 200 | **+66.7%** |
| Courier Pistol | Base damage | 26.6667 | 27 | +1.2% |
| Courier Pistol | Long-range damage | 23.3333 | 23 | −1.4% |
| Cryothrower | Base and long-range damage | 4.6667 | 5 | +7.1% |
| Ion Blade | Base and long-range damage | 51.4286 | 51 | −0.8% |
| LP3 | Base damage | 21.3333 | 21 | −1.6% |
| KKC | Long-range damage | 9.3333 | 9 | −3.6% |
| SBS-1 | Long-range damage | 26.6667 | 27 | +1.2% |
| Zap Gun | Base and long-range damage | 16.6667 | 17 | +2% |

**Combat fixes**

- Integrity and damage now use whole numbers. Weapon timing, range and multipliers retain fractional values.
- Fixed a zero-scale transform that could cause a matrix inversion error during enemy death animations.

## BETA 0.5.2 (December 2026)
Everyone in a squad needs 0.5.2 to play together. Damage numbers here are base (level 0) values.

**New weapons** (Weapon Shop)
- **PAP-4** (Exterminator primary, Standard, Shotgun, Pump Action, 150 credits): 4 pellets of 18 damage per shot, dropping to 9 each at long range (drop-off starts at 3 m), 6.5 m range, 8° spread, 0.7 s pump. 24-round magazine that uses 4 rounds per shot (6 shots), 192 reserve, 1.33 s reload. With fewer than 4 rounds left it fires one pellet per round. Each pellet has a 10% chance to infect the bug it hits, shown by a green marker.
- **Cyworm:** when an infected bug dies, a Cyworm crawls out for the trooper who infected it. It's a little worm turret with 60 health, 30 damage lasers, 8 m range and 3.5 shots/s, and it never runs out of ammo. It follows you around (and resurfaces beside you if you get more than 20 m away), bugs can bite it, and it melts away after 25 seconds. Up to 6 per player.
- **Splinter Bomb** (Demolitionist throwable, Explosive, 120 credits): bounces twice, then explodes where you aimed for 80 damage in a 3 m radius and scatters 4 child bombs about 2.6 m out, each bursting for 50 damage in a 2 m radius.
- **Da Bunka** (Exterminator melee, Standard, Special, 130 credits): a giant hammer. 56 damage per swing, 2.1 swings/s, 2.8 m reach. Right click leaps up to 2.72 m toward your cursor and flips the hammer down into the ground for 84 damage to every bug within 1.8 m (0.85 slams/s). You can't steer once you've jumped.
- **Slow Cooker** (Demolitionist primary, Grenade Launcher, Explosive, 110 credits): 85 damage in a 3.6 m radius, 5.5 m range, 3 shots/s, 7-round magazine, 35 reserve, 1.39 s reload. Its grenades land and roll on (bouncing off walls), then explode 2.6 s after firing. A grenade that hits a bug before it lands explodes at once with a +30% direct-hit bonus (Demolitionist primaries usually get +50%, but this one fires faster).
- **PartyBomb** (Scout and Demolitionist throwable, 100 credits): a disco ball with six flashing holes that blasts music. For 8 seconds every bug on the map except Grophnauts (and tamed bugs) is drawn to it and dances instead of attacking, then it explodes for 90 damage in a 2.6 m radius. Carry 3, Demolitionist 4.
- **Tomo-Hawks** (every class, throwable, 70 credits): throwing axes that fly the full 8 m and hit the first bug in their path for 88 damage. Everyone carries 8 (the Demolitionist's extra throwable doesn't count for axes), and you get 2 back every round.
- The Armory shows pellet damage as "18x4" (and "9x4" at long range), coloured green or red against the weapon you compare with, and has a new "Ammo per shot" row. The Pellets row is gone.

**New suit perks**
- Common (5 levels, paid in samples): **Fast Hands** (reload 15% faster per level), **Reach** (+5% melee range per level), **Sharing Arms** (+10% companion ammo per level, for Little Beppy and The Calvary's turret).
- Rare (3 levels, paid in samples): **Camaraderie** (+30% companion health per level: turrets, tamed bugs and Cyworms), **Fast Lazers** (+10% fire rate for weapons tagged Energy per level), **Scavenger** (each kill has a 10% chance to drop an ammo satchel only you can see; it lasts 20 s and gives 4% max ammo and 4% health per level), **Slicer** (+50% melee damage per level).
- Epic (unlock with 2 Super Samples, then buy for 12 samples): **Stealth Pheromone** (each kill has a 5% chance to leave a pheromone cloud only you can see; it lasts 15 s, and stepping in hides you from bugs for 6 s), **Vampirism** (10% of the damage you deal with your own weapons heals you), **The Calvary** (your resupply crate lands with an auto turret: 150 health, 150 ammo, 20 damage dropping to 18 past 5 m, 9 m range, 4.8 shots/s; it stays until it's out of ammo or destroyed).
- Every Epic perk, Beast Tamer included, now costs **12 samples** after its 2 Super Sample unlock (was 150 credits).
- **Explosive** perk: +20% → +15% damage per level with Explosive weapons (−25%).
- The perk table here and the Suit Perks screen now list perks by rarity: Common, then Rare, then Epic.

**Class perks**
- **Scout:** now the only class that starts with the minimap, and its map marks points of interest: facility maps, the resupply crate, closed gates, nests, samples, power-ups and Super Samples. The bug radar moved to the Exterminator.
- **Exterminator:** after picking up a facility map, sees every bug on the minimap: red for regular bugs, purple for special breeds, big dark red for a boss and green for tamed bugs.
- **Soldier:** takes 20% less damage at 50% health or lower (Soldier bots too).
- **Demolitionist:** carries 1 extra of any throwable instead of a bigger grenade belt, so 6 → 5 Blast Grenades (−16.7%) and 3 Cryo Bombs. Missions start with up to 4; the 5th comes from the round refill or a resupply.
- Each class's perk is shown on its Class Select card. The class art is smaller so the loadout pickers fit on a 1280x720 screen.

**Weapon balance**
- **ShockBomb:** carry 4 → 3 (−25%). The lightning now jumps from bug to bug every 0.4 s, so bugs that walk into range before the next jump get caught.
- **X-Bow:** 11 → 9 spare bolts (−18.2%). Healing bolts now use normal bolts instead of having their own 5 per run.
- **Zap Gun:** the charge blast hits every bug within 2.6 m of where it lands, measured to the bug's body, and a ring on the floor shows the area.
- **Cryothrower:** from the 4th hit in a row, every hit has a 50% chance to freeze (100% → 50% on hit five, −50%). Hits still fade after 1.25 s.
- **Log&Launcher:** a log that hits a bug directly now does +50% damage, like the other Demolitionist primaries.
- **Cryo Bomb:** base damage 10 → 7 (−30%).
- **Freeze** now lasts 2.5 → 3 seconds (+20%) for every freezing weapon. The Grophnaut is frozen for 1.2 seconds.
- **Katana:** damage 44 → 48 (+9.1%), heavy swing 62 → 68 (+9.7%), reach 2.8 → 3.0 m (+7.1%). The heavy swing now cuts straight down.

**Grophnaut**
- Round 10 health 650 → 720 (+10.8%), 990 at round 20, and its armour now soaks 15% → 20% of every hit (+33.3%). It always drops 1 Super Sample.

**Armory**
- Right below the weapon's 3D model there are now two tabs: **Description** (open by default), which explains what the weapon does in a few lines, and **Stats**. Every weapon has its own description. Comparing two weapons switches to Stats.
- The Sticky Launcher's stats now show its stick bonus (+50% on a charge stuck to a live bug) and its range.

**Choosing a class**
- The class picker on the main menu is gone. Solo, hosting and joining all start you in front of the Class Select tent with the Class Select screen open. Friends arrive side by side. Class Select has a button that confirms your class and takes you into camp, instead of only a back-to-camp button.

**Quick weapon swap**
- Press **Q** to switch back to the last weapon you had out, and press it again to swap back. If you haven't switched yet in a run, the first Q goes to your secondary.

**Fixes**
- The Suit Perks screen no longer breaks with all the new perks.
- Beast Tamer now works for friends who joined your game.
- A melee swing cut short (for example by switching weapons) no longer leaves the weapon stuck halfway down.

**Debug console (debug builds only)**
- New command: `/PerkDrop satchel|cloud` drops a Scavenger satchel or a Stealth Pheromone cloud next to you.

## BETA 0.5.1 (December 2026)
Everyone in a squad needs 0.5.1 to play together.

**New bugs**
- **PlunderBug:** a legless, pale grey caterpillar with a charcoal head and blue eyes on both sides. Any round on either map has a 10% chance of one. It never attacks and crawls around near the squad with roughly five times an adult Grophemite’s health for that round. Every hit knocks a sample loose. Kill it for 1 to 4 Super Samples; after 20 seconds it digs away, with a 50% chance of leaving 1 Super Sample. The round waits for it.
- **Tiger Grophemite** (round 12+, both maps): striped, with a mane. Outpost Tigers have cobalt blue fur with black stripes; Bug Jungle Tigers are orange. 30% more health and a pounce from 3 to 8.5 m that hits 40% harder than a bite. If it arrives off every player's screen it stays almost invisible until it attacks. Gunfire breaks its crouch but not a leap already in the air. 6% of spawns, rising to 10%.
- **Grophemite Shell Head** (round 7+, Abandoned Outpost only; it doesn't appear in Bug Jungle for balance): armoured only from the front. Its shell blocks 25% of damage with its head up and 80% while its head is stuck in the ground (4.4 s, after taking about 30% of its health in a short burst). Hits from the sides and behind, burning and freezing do full damage. 5% more health, 5% slower. 6% of spawns, rising to 10%.
- Beast Tamer can tame Tigers and Shell Heads too (not PlunderBugs).
- **Grophnaut:** round 10 health 500 → 650 (+30%), 920 at round 20, and a new armour that soaks 15% of every hit.

**Super Samples and skins**
- New currency: **Super Samples**, purple pickups that only PlunderBugs drop. When anyone in the squad picks one up (bots too), every player gets it, and it's saved straight away.
- Epic perks now unlock with **2 Super Samples** instead of 100 kills. Beast Tamer still costs 150 credits after unlocking. Saves with 100 or more kills from before 0.5.1 keep Beast Tamer unlocked.
- New **Guerilla Warrior** skin for each class, 4 Super Samples each. Click it in Class Select to preview, then press UNLOCK. Scout: ghillie and boonie hat. Soldier: headband and crossed ammo belts. Demolitionist: dynamite vest and rockets. Exterminator: hood, skull mask and salvaged fuel. Bots and Round Select previews wear standard armour.

**Samples are now a currency**
- Samples no longer turn into credits at the end of a run. They're saved as their own balance.
- Common and Rare Suit Perks now cost samples: 6, 11, 15, 20 and 24 per level (Explosive 9, 14 and 18). Weapons and weapon upgrades still cost credits.
- New **TRADE SAMPLES** button under the camp card. Sell samples for 10 credits each and Super Samples for 250 each, or buy either with credits at a 15% loss (10 samples for 118 credits, 1 Super Sample for 295).
- New icons: credits are now cyan, and samples and Super Samples have their own icons. A currency bar with all three shows on the camp card and in the Perks, Armory and Class Select screens.
- Existing saves keep their credits and start with 0 samples.

**Camp: three areas**
- The camp is now three fenced yards, each as big as the old camp, joined by wide paths with signposts: the buggy yard (where you start), the tent yard (Armory, Class Select and Suit Perks) and the helipad.
- Round Select is now a computer in the buggy yard, and the map is picked at a computer on the helipad (press **E** to switch, host only in co-op). The helicopter no longer does anything when you press E.
- The Deployment Buggy can drive into every yard, and the jungle camp covers all three yards.

**Debug console (debug builds only)**
- New commands: `/SpawnBug plunder|tiger|shellhead`, `/GiveSamples [amount]` (100 by default) and `/GiveSuperSamples [amount]` (10 by default).

## BETA 0.5 (December 2026)
Everything planned for 0.4.2 ships as part of 0.5. Everyone in a squad needs 0.5 to play together.

**Multiplayer: lobby browser**
- New lobby list on the Multiplayer page: see hosted squads with their map and player count, and join with one click. Needs Steam running.
- Hosts choose "Anyone can join" or "Passcode needed" and set their own passcode. Upper and lower case don't matter.
- Join by Code, Steam invites and Join Game still work. Friends you invite from inside the game skip the passcode.
- Squads that are full, in a match, or on a different version are listed but can't be joined.

**Abandoned Outpost rework**
- The yard outside is now a finished canyon with eight areas joined by roads: Landing Pad, Checkpoint, Container Yard, Fuel Depot, Motor Pool, Crew Camp, Relay Station and Solar Field.
- All 12 facility rooms are rebuilt with corridors, side rooms and a landmark in the middle, instead of one big open floor. Some corridors are blocked off, so the way round matters.
- Removed the text painted on the floors. Each room's corridor lines and door lights use its own colour instead.
- Bug spawn points and facility maps moved to suit the new layout, and most rooms' egg sacs now grow in side rooms. The minimap and Round Select previews show the new map.

**Bug Jungle rebuild**
- Bug Jungle is about twice as big. It now has 12 named clearings joined by trails: Landing Zone, Fern Gully, Riverbank, Temple Ruins, Mangrove Pools, Orchid Terrace, Hive Mound, Crashed Lander, Canopy Falls, Sunken Shrine, Spore Hollow and Root Cathedral.
- Two rivers wind through the jungle: the Bluewater runs from the Canopy Falls waterfall past the Crashed Lander and through Riverbank, and the Mirelight runs through Mangrove Pools into Fern Gully. Trails cross them on log bridges. There are ponds in several clearings.
- Nobody can walk through water, but bullets, grenades, spit and plasma fly right over it. Spitters across a river can still hit you.
- Two trails are blocked part way, by a fallen tree and a rockslide. They're dead ends, so don't flee down them.
- Stab plants are no longer only in two corners. There are 22 of them, on the inside of trail bends, beside bridge ends and in the dead ends, where a trooper running from bugs tends to cut a corner.
- Round Select previews cover all 12 clearings, and the round 4 briefing warns about the new plant spots.

**New weapons**
- **CP-4a** (every class, Pistol, Standard, Full Auto, 150 credits in the Weapon Shop): 15 damage up close, 12 at long range (drop-off starts at 7 m), 11 m range, 7.9 shots/s, 15-round magazine, 90 reserve, 0.71 s reload. It has a finished 3D model: slide with compensator, sights and rail, tan grip panels, an orange fire selector and an extended magazine.
- **Stick-Nade** (every class, throwable, Explosive, 150 credits in the Weapon Shop): a stick grenade that sticks to the bug it hits (or the ground) for 6 damage on contact, then explodes 2.5 s after the throw for 80 damage in a 2.5 m radius. The bug it's stuck to takes +50% (120). The Armory shows its stick damage, stuck-target bonus and fuse.
- New **Full Auto** tag (KKC, ARS - 1, CP-4a) and **Sticky** tag (Stick-Nade) in the Armory.
- **ShockBomb** (Scout throwable, Elemental, 100 credits): 69 damage. It has no blast and no explosion effect, so the chain is the focus: it hits the bug nearest where it lands, then a visible lightning arc hops from bug to bug in order, with its own zap sound, reaching every bug within 2.5 m of one it already hit. Every bug it hits or chains to is shocked for 1.5 seconds.
- **X-Bow** (Scout primary, Standard, 120 credits): 51 damage on a direct hit, then the bolt explodes for 79 damage in a 1.6 m radius. 1-bolt magazine, 11 spare bolts. Right click fires one of 5 healing bolts at the ally nearest your cursor (up to 16 m): it fully heals them, or revives them on the spot if they're down. Only the explosion gets the Explosive perk bonus.
- **Aegis & Shield** (Soldier and Demolitionist melee, 150 credits): an upgraded Ion Blade, longer than before, with a digital shield. 60 base damage, 3.6 m reach, 1.85 swings/s. Hold right click to raise the shield, which blocks 75% of ranged attacks (Spitter acid and LiteFly plasma).

**Weapon balance**
- Shock stun time raised from 1 s to 1.5 s for all shock weapons: the Zap Gun, its charge shot and the ShockBomb chain (the Grophnaut still takes half). The Armory now shows a "Shock stun" row.
- Little Beppy (rework): fire rate 6.2/s → 6/s (-3.2%), damage 13 → 14 (+7.7%), range 10.5 m → 10 m (-4.8%), turret health 80 → 75 (-6.3%). Bugs now actually target Little Beppy the same way they target players: they chase it, bite it, spit at it and blow up next to it.
- Cryothrower (buff): damage 3 → 7 (+133.3%), reserve 120 → 160 (+33.3%). Holding fire is now one continuous stream. Each hit slows a bug down before it freezes (up to about half speed), and keeping the stream on a frozen bug holds it frozen.
- Service Pistol (rework): damage 25 → 26 (+4%), long-range damage 25 → 24 (-4%) (past 7 m), reserve 48 → 72 (+50%).
- Log&Launcher (buff): fire rate 2.7/s → 2.9/s (+7.4%), reload 1.31 s → 1.29 s (-1.5%), reserve 27 → 36 (+33.3%).
- KKC (buff): reserve 96 → 120 (+25%).
- Cinder Thrower (buff): reserve 100 → 120 (+20%).
- SBS-1 (buff): reserve 40 → 48 (+20%).
- Molotov (buff): damage 65 → 71 (+9.2%), fire spread 4 m → 5 m (+25%).
- Zap Gun (buff): damage 18 → 20 (+11.1%).
- New **Special** tag for every weapon with a right-click action: Sticky Launcher, Zap Gun, X-Bow and Aegis & Shield.

**Squad and scoreboard**
- Fix: Scouts no longer see the minimap from the start. Like every class, they need to pick up a facility map first. Once they have it, the Scout still sees every bug on it as a red dot.
- Tab scoreboard: new Accuracy, Downs and Revives columns for each trooper, plus squad totals. Accuracy is the share of gun shots that hit a bug (melee, grenades, turrets and sticky charges don't count). Downs is how many times you went down. Revives counts downed squadmates you brought back with the X-Bow's healing bolt.

**Credits**
- New Credits button on the main menu. It credits Jodotz (idea, design, direction and prompts) and Claude, Anthropic's AI (code, art, music and sound), and says openly that the game was made by prompting an AI.
- Credits also lists what the game is built with (Redot Engine, .NET, Steamworks.NET, Steamworks) and has a Licenses button with the full license notices.

**Perk balance**
- Secondary Extended Mag (buff): now also gives +15% ammo to each Little Beppy turret you deploy.

**New perks and rarities**
- Perk rarities are now Common, Rare and Epic (Uncommon and Legendary are gone). Only Epic perks have unlock conditions.
- Your total Grophemite kills are now saved, banked at the end of each run. The Suit Perks tent shows your progress on locked perks.
- New perk: **Explosive** (Rare). Explosive weapons of any kind do 20% more damage per level. 3 levels, starting at 90 credits.
- New perk: **Beast Tamer** (Epic). Press E next to a Grophemite or Grophemite Spitter and it instantly turns on its own kind for you, with 20% more health and 20% more damage. It stays hidden from its kind until it attacks, then the bug it hit fights back, one at a time. Your weapons can't hurt it, its kills count as yours, and it stays with you between rounds, following you until it's killed. Recharges in 1 minute: the recharge shows as an icon next to your name in the squad panel (dim with a countdown while recharging, lit when ready), and a green ring shows when a bug you can tame is close enough to press E. One level, 150 credits. Unlocks after 100 Grophemite kills.
- Fixed tamed bugs sometimes standing still: they now hunt the closest bug they can actually walk to (around walls and gates), switch targets if they get stuck, and follow the nearest trooper if their tamer leaves.
- Perks can now have different numbers of levels and starting prices.

**Animations**
- Every primary and secondary now has a reload animation, except Little Beppy. Empty magazines, drums, tanks and cells come off the gun, drop to the floor and get replaced. The MSG is loaded shell by shell, then pumped. Each animation lasts exactly as long as that weapon's reload.
- Going down now knocks your trooper onto their back, weapon beside them. They stay on the floor until they are revived, then get back up.
- Getting up takes 0.75 seconds. You can't move or shoot during it, and bugs can't hurt you.
- Downed bots now lie where they fell instead of vanishing, and get up from that spot.
- Co-op players see all of these on each other and on bots.

## BETA 0.4.1.1 (December 2026)
**Weapon Changes**
- Decided to rename a bunch of weapons and make the buy price for the new weapons 75-95% cheaper.

## BETA 0.4.1 (December 2026)

**Fresh start**
- Everyone begins from scratch in 0.4.1. Credits, weapon levels, bought weapons, perks, armour colour and saved loadouts are reset. Settings (volume, fullscreen, field of view) are kept.
- Progress now saves to `xeno_profile_2.cfg` and `xeno_loadouts_2.cfg`. The old save files are left on disk but are no longer read.

**New weapon: Zap Gun** (Soldier and Exterminator secondary, Elemental, 700 credits in the Weapon Shop, with its own sounds)
- 15 damage up close and at range, 4.4 shots/s, 8-round magazine, 48 spare, 1.2 s reload, 10 m range.
- Each hit has a 15% chance to shock the bug and stun it for 1 second (half as long on the Grophnaut).
- Charge shot: hold right click to fill the charge meter (shown on the ammo line). When it's full, it fires a giant zap blast that uses 4 rounds: 80 base damage (140 at level 15) to every bug within 2 m of where it lands, up to 9 m away. Every bug it hits is shocked.

**Weaponry UI**
- Weapons now show tags (PRIMARY, STANDARD, RIFLE, ELEMENTAL, FREEZE...) instead of one line split by slashes.
- Weapon sections (Primaries, Secondaries, Melee, Throwables) can be collapsed by clicking their header.
- New tag search bar in the Weapon Shop.

**Debug console (for testing)**
- Only in the editor and in exports made with "Export With Debug". Normal player builds don't have it.
- Press **F1** to open or close it (**Esc** also closes it). It pauses solo games but not online ones.
- Commands: `/Help`, `/GiveCredits [amount]` (1,000 by default), `/GodMode` (solo or host only), `/ResetSave` (type it twice; returns to the main menu).

## BETA 0.4 (December 2026)
Jungle update.

**New map: Bug Jungle**
- Thick jungle with six clearings joined by trails, ruins, a crashed lander, a hive mound and a waterfall. The canopy fades around your trooper.
- Its own music theme.
- Stab plants: thorny hazards in two opposite corners of the map (Hive Mound and Riverbank). They wind up with a red warning ring, then stab everyone within reach for 18 damage.

**Camp helicopter and map choice**
- New helicopter on the camp pad. Press **E** next to it to switch between Abandoned Outpost and Bug Jungle.
- Picking Bug Jungle turns the base camp into a jungle clearing.
- Co-op: the host picks the map and guests follow automatically. Everyone needs to be on 0.4 to play together.

**Enemies**
- New bug: **LiteFly** (Bug Jungle only, round 8+). A flying bug that shoots plasma from its stinger, with its own sounds. Faster and tougher than a Spitter, but does a little less damage. It takes 50% more damage from elemental weapons.
- Spitters are 20% rarer in Bug Jungle.
- Egg sacs (nests) now start at round 4 on every map (was round 6).
- Grophemites have 3% more health, to balance the new weapon damage scaling.
- Grophemites in Bug Jungle come in shades from green to brown to blend in with the forest.
- Grophnaut: its death blast now goes off **1.5 seconds after it dies**, with a pulsing red warning ring, so you have time to get clear. It's now immune to the DNA Bomb and Instant Kill.

**Squad**
- Scout is now faster by **19% → 25%** (+31.6% to the speed bonus).
- New Scout bug radar: every bug shows as a red dot on the Scout's minimap, even without a facility map. The Grophnaut shows as a bigger dot.
- New regroup arrow for every class: when you're 9 m or more from your squad, a small arrow circles your trooper pointing to the nearest squadmate, with their name and distance. It prefers human players over bots.
- New Tab scoreboard: round, map and wave at the top with the squad's samples, then a card per trooper with class colour, health (or DOWN), kills, assists, samples held, collected and spent, a YOU tag and a TOP KILLS tag, plus squad totals.

**Weapon Shop and upgrades**
- New **Weapon Shop** tab in the Weapons tent. You start with the stock weapons; the new weapons are bought with credits: Assault Rifle 900, Scatter Blaster 900, Log&Launch 900, Cryothrower 900, LP3 700, Katana 600, Molotov 600, Cryo Bomb 600, Little Beppy 1,000.
- New **Class only** button in the Armory tab shows just the weapons your current class can use.
- Hold **Ctrl** in the Armory or Shop to see a weapon's base (level 0) stats, handy for comparing.
- Upgrades now add about +3.3% → +5% of base damage per level (about +51.5%), so the level 15 bonus rose from +50% → +75% (+50%). Base damage is unchanged, so every weapon hits harder at high levels.

**New weapons** (damage at max level 15, each with its own sounds)
- **Assault Rifle** (Soldier primary, Standard ammo): 35 damage (28 past 9 m), 8 shots/s, 35-round magazine, 150 reserve, 1.5 s reload, 14 m range.
- **Scatter Blaster** (Scout primary, Standard ammo): 117 damage up close (47 past 3 m) to every bug in the spray, 8 shells, 40 reserve, 1.67 shots/s, 1.6 s reload, 6 m range.
- **LP3** (Scout secondary, Energy): crimson laser pistol. 37 damage with no long-range drop-off, 4.77 shots/s, 13.5 m range, 8 shots, then a 1.16 s recharge. Never runs out, like the Magnetic Shotgun.
- **Log&Launch** (Demolitionist primary): launches explosive logs that blow up on impact for 140 damage (70 at the edge of the 3.0 m blast), 9 per magazine, 27 spare, 2.7 shots/s, 1.31 s reload, 14 m range.
- **Cryothrower** (Exterminator primary, elemental): short-range frost spray, 28 damage per second out to 5.5 m, 40-round tank plus 120 reserve, 1.6 s reload. Every 5th hit freezes the bug solid for 2.5 s and deals 88 freeze damage.
- **Katana** (Soldier-only melee): 77 damage (Ion Blade: 90) at 2.6 swings/s. Every 3rd swing is an overhead cut for 108 damage (+40%).
- **Molotov** (Exterminator-only throwable): 114 damage on impact (Blast Grenade: 166) in a 1.5 m splash. The fire then spreads to 4.0 m over 1.5 s and burns for 7 s. Any bug in it keeps burning (6 per second while inside and for 2 s after). It's elemental, so it hits LiteFlies 50% harder: a point-blank Molotov does 171 to a LiteFly.
- **Cryo Bomb** (Demolitionist and Exterminator throwable, elemental): freezes every bug in a 2.5 m radius for 2.5 s, dealing 88 freeze damage (18 on impact). The Demolitionist carries 3, everyone else 2.
- **Little Beppy** (Demolitionist secondary, Standard ammo): throw it up to 9 m and it unfolds into a turret. 2 in hand plus 4 spare. Up to 2 turrets out at once (a 3rd folds up the oldest). Each turret has 115 ammo and fires 6.2 shots/s for 23 damage (19 past 7 m) out to 10.5 m. An empty turret stays put, but it has 80 HP and bugs that crowd it will break it.
- Freezing: frozen bugs can't move or attack. A frozen Grophnaut shakes it off after 1 s. A frozen LiteFly crashes to the ground and shatters.
- Elemental weapons (Cinder Thrower, Molotov, Cryothrower, Cryo Bomb and their burning or freezing) deal 50% more damage to LiteFlies.
- Loadouts now have melee and throwable slots too. The Ion Blade and Blast Grenade work for every class, the Katana is Soldier-only, the Molotov is Exterminator-only and the Cryo Bomb is for the Demolitionist and Exterminator.

**Weapon balance** (damage at level 15)
- Magnetic Shotgun (buff): base damage 60 → 69 (+15%), now 121 at max (70 at long range).
- Blast Grenade (buff): 163 → 166 at max (+1.8%).

**Fixes and interface**
- Round Select: picking a round is now a separate step. Clicking or using the arrow keys only previews a round; press **START ON ROUND**, **Enter** or double-click to lock it in, and the locked round is tagged **START**. No more starting on the round you were just looking at.
- Round Select shows Bug Jungle previews and intel (jungle clearings, camo bugs, LiteFlies) when the jungle is picked.
- Round Select no longer clips the intel panel or shifts the layout sideways when you change rounds.
- Class Select, Suit Perks and the Armory no longer overflow, clip or resize when you change selections.
- Ion Blade now does the right damage (90 at level 15).

## BETA 0.3 (December 2026)
Boss and bug-fix update.

**Grophnaut**
- Much tougher: 500 health at round 10, 770 at round 20 and 1,040 from round 30.
- New charge attack: a roar wind-up, then a rush in a locked direction that tramples troopers in its path. Sidestep to dodge. Hitting a wall stuns it.
- Now explodes on death like a Kamikazimite (4.6 m blast). Grophnauts wiped out by a DNA Bomb don't explode.
- New boss music plays when a Grophnaut is nearby.
- All of the above works in co-op.

**Resupply**
- Pressing **4** now takes the 50 samples from the player who called the drop, not just from the squad display. The squad total stays the same, and your own sample count shows what you're still carrying.

**Weapon levels**
- Max weapon level lowered from 20 to **15**. Level 15 still gives +50% damage (about +3.3% per level).
- Weapons above level 15 drop to 15, and the credits for the extra levels are refunded.

**Co-op fixes**
- A friend no longer loses their soldier (and their HUD) after dying and respawning a few times if the host's updates briefly drop out. They can pick up samples again after respawning.
- Keys pressed while down no longer fire as soon as you're revived.
- Your weapon comes back properly when you're revived.

**Interface fixes**
- Fixed the Suit Perks tent showing the camp, tent signs and Steam lobby text through it. Tent signs, lobby info and the Invite button now hide while any tent is open. Same fix for Round Select.

## BETA 0.2 (December 2026)
Balance and interface update.

**Perks**
- Perks now have rarities: Common, Uncommon, Rare, Epic and Legendary. All current perks are Common.
- Toughness (nerf): 5% → **4%** (-20%) less incoming damage per level.
- Regen (nerf): 2% → **0.5%** (-75%) integrity per second per level, after 2 s without firing.
- Pistol Mastery (buff): +20% → **+25%** (+25%) damage with pistols per level (still stacks with Gunslinger).

**Weapon levels**
- Max weapon level raised from 10 → **20** (+100%). Damage per level changed from +5% → +2.5% (−50%), so a level 20 weapon matches the old level 10 at +50%.
- Existing upgrades carry over at their current level, so a level 10 weapon now has +25% and room to grow.

**Weapon balance** (damage at level 20)
- Service Pistol (buff): damage, short and long range, 33 → 37 (+12.1%). Reload 0.85 s → 0.69 s (-18.8%). Range 11 m → 12 m (+9.1%).
- Courier Pistol (rework): damage 39 → 40 (+2.6%). Long-range damage 39 → 35 (-10.3%). Range 11.5 m → 11 m (-4.3%). Fire rate 4.2/s → 4.5/s (+7.1%). Magazine 12 → 10 (-16.7%). Reload 0.83 s → 0.86 s (+3.6%).
- Cinder Thrower (rework): damage 26 → 30 (+15.4%). Magazine 25 → 30 (+20%). Reload 1.45 s → 1.61 s (+11%).
- Sticky Launcher (buff): reserve ammo 24 → 30 (+25%). Blast radius 3.8 m → 4.0 m (+5.3%).
- Kestrel SMG (rework): long-range damage 15 → 14 (-6.7%). Range 11 m → 10 m (-9.1%). Fire rate 8.7/s → 9.1/s (+4.6%). Magazine 24 → 30 (+25%). Reload 1.14 s → 1.00 s (-12.3%).
- Magnetic Shotgun (rework): damage 84 → 90 (+7.1%). Long-range damage 52 → 60 (+15.4%). Range 7.2 m → 6.5 m (-9.7%). Fire rate 1.9/s → 1.8/s (-5.3%). Magazine 5 → 6 (+20%). Reload 0.72 s → 0.8 s (+11.1%). New empty-magazine reload: 1.67 s.
- Ion Blade (rework): damage 69 → 75 (+8.7%). Swing rate 2.3/s → 2.1/s (-8.7%).
- Blast Grenade (rework): damage 132 → 140 (+6.1%). Blast radius 3.7 m → 3.5 m (-5.4%).

**Visuals**
- Each class now has its own armour design (Scout, Soldier, Demolitionist and Exterminator all look different).

**Interface**
- Suit Perks tent is now full screen, with a perk grid, rarity borders, a details panel and your 4 equipped perk icons along the bottom.
- Class Select is now full screen, with a big picture of each class in its armour.
- Round Select is now full screen and interactive: click snapshots of each round to see it in a live 3D preview, with what bugs to expect.
- Armory shows the shotgun's empty-magazine reload time and 20 upgrade pips.

## BETA 0.1 (December 2026)
First public beta.

**Multiplayer**
- Online co-op for up to 4 players, with AI bots filling empty seats.
- Steam lobbies and Steam friend invites (in-camp invite list and in-game Join prompt).
- Direct IP and relay-code join as a fallback.
- Riding together in the Deployment Buggy, shared samples, spectating and end-of-round revives.

**Gameplay**
- Four classes: Scout, Soldier, Demolitionist and Exterminator.
- Sticky Launcher charges now land where you aim and stick to bugs, with bonus damage.
- Resupply drop (key 4) with landing damage.
- New bugs: Spitter and Kamikazimite. Egg sacs and Hatchlings.
- New power-up: Full Heal.

**Progression**
- Weapon upgrades paid with credits: +5% damage per level, up to level 10.
- New Armory tab: every weapon with a 3D preview, stats, class dots, Upgrade, Equip and Compare weapon.
- New Loadout tab: up to 10 named saved loadouts per class.
- Suit Perks with up to 4 equipped, each class saving its own perks and weapons.
- New perks: Gunslinger and Pistol Mastery, with perk icons.

**Audio and visuals**
- Original music for camp, missions and each camp tent.
- Bug sound effects.
- Class armour colours fixed (troopers no longer show up black).
- New Grophemite game icon.

**Interface**
- Escape pause menu.
- Field of view setting.
- Minimap with facility map pickup.
