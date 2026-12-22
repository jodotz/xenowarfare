<p align="center">
  <img src="XenoWarfare.ico" width="128" alt="Xenowarfare icon">
</p># Xenowarfare BETA version 0.4.1.1

A top-down co-op shooter about a squad of armoured troopers holding the line against waves of Grophemites, an alien bug swarm that has overrun the Annex 06 research facility. Play solo with AI squadmates or team up online with up to 3 friends.

Made with Redot 26.1 (C# / .NET 8). Runs on Windows and Linux.

> This is a **beta**. Expect bugs, placeholder models and balance changes. Saves may be reset between versions.

---

## What you can do

### Base Camp
Camp is your hub between missions. Walk up to a tent and press **E** to open it.

- **Weapons tent (Armory):** three tabs.
  - **Armory tab:** browse the weapons you own (primaries, secondaries, melee and throwables) with a 3D preview, full stats and coloured dots showing which classes can use it. **Class only** hides weapons your current class can't carry. Upgrade weapons with credits (each level adds +5% of the base damage, up to level 15 for +75%), equip them, and use **Compare weapon** to see two weapons' stats side by side. Hold **Ctrl** to see base (level 0) stats.
  - **Weapon Shop tab:** you start with the stock weapons. Everything else is bought here with credits, then shows up in the Armory and the loadout pickers. Use the search bar to filter by tag (for example "elemental", "rifle" or "scout").
  - Each weapon shows tags such as PRIMARY, STANDARD or RIFLE. Click a section header (Primaries, Secondaries...) to fold it away.
  - **Loadout tab:** see your current class's primary, secondary, melee, grenade and equipped perks. Save up to **10 named loadouts per class**, then equip, rename or clear them any time.
- **Barracks (Class Select):** full screen, with a big picture card for each class showing its armour, role, stats and weapons. Pick your class and its primary and secondary here.
- **Lab (Suit Perks):** a full-screen perk grid. Click a perk to see its details, buy levels and equip it. Your 4 equipped perks show as icons along the bottom of the screen; click a slot to select it and click again to unequip.
- **Briefing tent (Round Select):** a full-screen grid of snapshots showing what each round looks like in game. Click a round (or use the arrow keys) to preview it in the big 3D view (drag to orbit, mouse wheel to zoom, double-click to reset) along with which bugs to expect. Previewing doesn't change anything: press **START ON ROUND**, hit **Enter** or double-click a round to lock it in as your starting round (1 to 20). The locked round is tagged **START** in the grid. The previews and intel match the map picked at the helicopter. The host also sets up AI squadmates and their difficulty.
- **Helicopter:** walk up to the helicopter on the pad and press **E** to switch the next mission between **Abandoned Outpost** and **Bug Jungle**. The camp changes to match: picking Bug Jungle turns the base into a jungle clearing. In co-op the host picks and everyone follows.
- **Deployment Buggy:** board the buggy to head out. In co-op the host drives and everyone else rides along.
- Each tent has its own music.

### Classes
| Class | Integrity | Speed | Grenades | Starting weapons |
|---|---|---|---|---|
| **Scout** | 100 | Fast (+25%) | 4 | KKC, Courier Pistol, Ion Blade |
| **Soldier** | 150 | Normal | 4 | MSG, Courier Pistol, Ion Blade |
| **Demolitionist** | 120 | Normal | 6 | Sticky Launcher, Service Pistol, Ion Blade |
| **Exterminator** | 120 | Normal | 4 | Cinder Thrower, Service Pistol, Ion Blade |

The **Scout** has a bug radar: every bug shows up as a red dot on its minimap, even without a facility map.

Each class has its own armour design: the Scout runs light with slim shoulders and a scarf, the Soldier wears heavy layered plating, the Demolitionist has a blast collar, face shield and grenade bandolier, and the Exterminator carries twin fuel tanks and a respirator. Each class remembers its own perks and weapon picks. Every class starts with the Ion Blade and Blast Grenades. Each loadout has four slots (primary, secondary, melee and throwable), and you can swap any of them in the Class tent or the Armory's Loadout tab. Saved loadouts remember all four.

### Weapons
- **KKC:** very fast-firing (9.1 shots/s), 30-round magazine, quick 1.0 s reload.
- **MSG:** huge close-range damage and knockback, 6 shells. Running it dry forces a slower 1.67 s reload.
- **Sticky Launcher:** charges land where you aim and stick to bugs. Detonate them with right-click. A charge stuck to a live bug hits 50% harder. 4.0 m blast radius, 30 reserve charges.
- **Cinder Thrower:** short-range flamethrower that sets bugs on fire. 30-round tank.
- **Service Pistol:** dependable sidearm with the same damage at any range and a fast reload.
- **Courier Pistol:** faster-firing sidearm that hits harder up close but loses damage at long range.
- **Ion Blade:** melee sword, no ammo needed.
- **Blast Grenade:** thrown explosive.
- **ARS-1 (Soldier):** steady full-auto rifle, 30-round magazine, long reach.
- **SBS-2 (Scout):** close-range shotgun that sprays a wide fan of pellets, 8 shells.
- **LP3 (Scout sidearm):** energy pistol that fires crimson lasers. 8 shots, then it recharges, so it never runs out.
- **Katana (Soldier melee):** fast blade. Every 3rd swing is a heavy overhead cut that hits 40% harder.
- **Molotov (Exterminator throwable):** bursts into flame where it lands, and the fire spreads outward. Bugs that walk through it catch fire.
- **Little Beppy (Demolitionist sidearm):** throw it down and it becomes a small auto-turret that shoots the nearest bug. Up to 2 out at once. While it's in your hands, the ammo counter shows each turret's own ammo.
- **Log&Launcher (Demolitionist primary):** fires explosive logs that blow up on impact, 9 per magazine.
- **Cryothrower (Exterminator primary):** short-range frost stream. Each hit slows a bug down, every 5th hit freezes it solid, and keeping the stream on a frozen bug keeps it frozen (not the Grophnaut).
- **Cryo Bomb (Demolitionist and Exterminator throwable):** freezes every bug in a 2.5 m radius. The Demolitionist carries 3, everyone else 2.
- **Zap Gun (Soldier and Exterminator sidearm):** elemental pistol whose shots can shock a bug and stun it. Hold right click to charge a big zap blast.
- **X-Bow (Scout primary):** one explosive bolt at a time. Right click fires a healing bolt at the ally nearest your cursor: it fully heals them, or revives them if they're down. 5 healing bolts per run.
- **ShockBomb (Scout throwable):** no blast. It shocks the bug nearest where it lands, then the shock chains to every bug within 2 m of a bug it already hit.
- **Aegis & Shield (Soldier and Demolitionist melee):** a longer Ion Blade. Hold right click to raise a digital shield that blocks 75% of ranged damage (acid and plasma). You can't swing while it's up.

Weapons with a right-click action carry the **Special** tag in the Armory and Weapon Shop.

Weapons level up to **15**. Only damage grows with level (+5% of base damage per level, +75% at level 15); range, fire rate, magazine and reload stay the same at every level. Damage numbers in the changelog are at max level.

### Suit Perks
Equip up to **4** perks at a time. Perks are bought and upgraded with credits; most have 5 levels.

Perks come in three rarities: **Common, Rare and Epic**, shown by the colour of the perk's border. Only Epic perks have an unlock condition. Your lifetime Grophemite kills are banked at the end of every run.

| Perk | Rarity | Per level |
|---|---|---|
| Toughness | Common | 4% less incoming damage |
| Regen | Common | Restore 0.5% integrity per second after 2 s without firing |
| Primary Ammo Pack | Common | +20% primary reserve ammo |
| Secondary Ammo Pack | Common | +20% secondary reserve ammo |
| Primary Extended Mag | Common | +15% primary magazine size |
| Secondary Extended Mag | Common | +15% secondary magazine size |
| Last Stand | Common | At 25% integrity or lower: +10% damage and move speed |
| Gunslinger | Common | +20% damage with Standard primaries and secondaries |
| Pistol Mastery | Common | +25% damage with pistols (stacks with Gunslinger) |
| Explosive | Rare | +20% damage with every weapon tagged Explosive (3 levels, 90 credits to start) |
| Beast Tamer | Epic | Hold **E** next to a Grophemite or Grophemite Spitter to turn it against its own kind. Its kind ignores it until it attacks, then one bug at a time fights back. 1 minute recharge. One level, 150 credits. **Unlock:** kill 100 Grophemites |

### The Mission
- Two maps, picked with the camp helicopter:
  - **Abandoned Outpost:** the overrun Annex 06 research facility.
  - **Bug Jungle:** six clearings linked by muddy trails through thick jungle, with ruins, a crashed lander and a hive mound. The canopy fades out around your trooper so you never lose sight of the squad. Watch out for **stab plants**, thorny plants that rear back and stab anyone who gets too close. A red ring warns you just before they strike. The map has its own music.
- Survive endless rounds of Grophemites. Each round brings more bugs, with a short break between rounds.
- **Bug samples** drop from kills. Pool them as a squad to open **security gates** and push deeper into the facility, or spend your own to call in resupply.
- Pick up a **facility map** to fill in your minimap. Scouts always see bugs on theirs as red dots.
- A small **regroup arrow** around your trooper points to the nearest squadmate, with their name and distance, whenever you're split up (every class gets it).
- When the squad goes down, your carried samples cash in as **credits** (10 credits per sample) for upgrades and perks back at camp.
- Downed teammates lie on the floor and spectate. They get back up at the end of the round if anyone is still standing.

### Enemies
- **Grophemite:** the standard bug. Blue at the outpost; in Bug Jungle it wears forest camo in shades from leaf green to bark brown.
- **Hatchlings:** small and fast, they burst out of egg sacs that start growing in empty rooms from round 4.
- **Kamikazimite** (round 3+): glowing gas sac, rushes you and explodes. Kill it from range.
- **Spitter** (round 5+): purple and hornless, keeps its distance and spits acid. About 20% rarer in Bug Jungle.
- **LiteFly** (Bug Jungle only, round 8+): a green flying bug with a curled tail that fires plasma bolts from its glowing stinger. Faster and tougher than a Spitter but hits a little softer. Elemental weapons do 50% more damage to it.
- **Grophnaut** (every 10th round): an armoured boss with 500 health at round 10, 770 at round 20 and 1,040 from round 30. It roars, locks onto your direction and charges, trampling any trooper in its path. Sidestep to dodge; if it slams into a wall it's stunned for a moment. It explodes 1.5 seconds after it dies (watch for the pulsing red ring), so back off after the killing blow. DNA Bombs and Instant Kill don't work on it, and Cryo weapons only freeze it for 1 second. It has its own boss music that kicks in when one is close, and it always drops a power-up.

### Power-ups
Rare drops from bugs (and every Grophnaut):
- **Double Samples:** twice the samples for 30 seconds.
- **Instant Kill:** every hit kills for 30 seconds (except the Grophnaut).
- **DNA Bomb:** wipes out every bug on the field (except the Grophnaut).
- **Max Ammo:** refills ammo and grenades for the squad.
- **Full Heal:** restores the whole squad's integrity.

### Resupply
Press **4** to spend 50 of **your own** samples on a supply drop (you need to be carrying at least 50). It lands at your cursor after 8 seconds (stand clear, the landing hurts!). Walk up and press **E** for full ammo, grenades and health, once per player.

### Multiplayer (co-op, up to 4 players)
- **Steam (recommended):** with Steam running, host from the main menu. Use **Invite Steam friends** in camp to send invites, or share the lobby code. Friends accept the in-game invite or paste the code into Join. Your friend needs Xenowarfare open to accept an invite.
- **Direct / relay:** without Steam you can join by IP address or a 5-letter relay code.
- AI bots fill any empty seats. Everyone must run the same version of the game.
- Friends can join while you're in camp, not mid-mission.
- The host picks the map at the camp helicopter, and guests' camps and missions follow.

### Settings
Volume, fullscreen and field of view (70 to 150%) from the main menu or the pause menu.

---

## Controls / How to Play

| Action | Key |
|---|---|
| Move | **W A S D** or **Arrow keys** |
| Aim | **Mouse** |
| Fire / attack | **Left mouse button** |
| Special: detonate sticky charges, charge the Zap Gun (hold), X-Bow healing bolt, raise the Aegis shield (hold) | **Right mouse button** |
| Sprint | **Shift** (uses stamina) |
| Reload | **R** |
| Throw grenade | **G** |
| Switch weapon | **1 / 2 / 3** or **Mouse wheel** |
| Call resupply drop | **4** |
| Interact (tents, buggy, gates, crates) | **E** |
| Squad scoreboard (round, samples, each trooper's kills, assists and health) | **Tab** (hold) |
| Pause menu | **Esc** |
| Return to camp after the mission ends | **Enter** |
| Cycle spectated teammate (while down) | **Left mouse button** |

### Quick start
1. From the main menu choose **Play**, then **Solo** or **Multiplayer**.
2. In camp, visit the Barracks to pick a class and the Armory to check your weapons.
3. Optionally set a starting round and add bots at the Briefing tent.
4. Walk to the Deployment Buggy and press **E**.
5. Kill bugs, grab samples, open gates, and survive as long as you can.
6. When it's over, press **Enter** to cash in your samples and upgrade back at camp.

### Tips
- Keep moving. Bugs swarm from every side, and Spitters punish standing still.
- Shoot Kamikazimites before they get close. Blowing up on their own gives you nothing.
- Save samples for gates and resupply, but remember that anything you carry when the squad falls becomes credits.
- Egg sacs grow in rooms nobody is in, from round 4. Clear them before they hatch.
- In Bug Jungle, stay out of the stab plants' red rings and shoot LiteFlies while their stinger is glowing. A frozen LiteFly drops out of the air and shatters.
- Lost your squad? Follow the regroup arrow.

---

## Changelog

### BETA 0.4.2 (December 2026)

**Weapon balance**
- Little Beppy (rework): fire rate 6.2/s -> 6/s, damage 13 -> 14, range 10.5 m -> 10 m. Bugs now actually target Little Beppy the same way they target players: they chase it, bite it, spit at it and blow up next to it.
- Cryothrower (buff): damage 3 -> 7, reserve 120 -> 160. Holding fire is now one continuous stream. Each hit slows a bug down before it freezes (up to about half speed), and keeping the stream on a frozen bug holds it frozen.
- Service Pistol (rework): damage 25 -> 26, long-range damage 25 -> 24 (past 7 m), reserve 48 -> 72.
- Log&Launcher (buff): fire rate 2.7/s -> 2.9/s, reload 1.31 s -> 1.29 s, reserve 27 -> 36.
- KKC (buff): reserve 96 -> 120.
- Cinder Thrower (buff): reserve 100 -> 120.
- SBS-1 (buff): reserve 40 -> 48.
- Molotov (buff): damage 65 -> 71, fire spread 4 m -> 5 m.
- Zap Gun (buff): damage 18 -> 20.
- New **Special** tag for every weapon with a right-click action: Sticky Launcher, Zap Gun, X-Bow and Aegis & Shield.

**New weapons**
- **ShockBomb** (Scout throwable, Elemental, 100 credits): 69 damage. It has no blast radius. Instead it hits the bug nearest where it lands, then chains to every bug within 2.0 m of a bug it already hit. Every bug it hits or chains to is shocked for 1 second.
- **X-Bow** (Scout primary, Standard, 120 credits): 51 damage on a direct hit, then the bolt explodes for 79 damage in a 1.6 m radius. 1-bolt magazine, 11 spare bolts. Right click fires one of 5 healing bolts at the ally nearest your cursor (up to 16 m): it fully heals them, or revives them on the spot if they're down. Only the explosion gets the Explosive perk bonus.
- **Aegis & Shield** (Soldier and Demolitionist melee, 150 credits): an upgraded Ion Blade, longer than before, with a digital shield. 60 base damage, 3.6 m reach, 1.85 swings/s. Hold right click to raise the shield, which blocks 75% of ranged attacks (Spitter acid and LiteFly plasma).

**Perks**
- Perk rarities are now Common, Rare and Epic (Uncommon and Legendary are gone). Only Epic perks have unlock conditions.
- Your total Grophemite kills are now saved, banked at the end of each run. The Suit Perks tent shows your progress on locked perks.
- New perk: **Explosive** (Rare). Explosive weapons of any kind do 20% more damage per level. 3 levels, starting at 90 credits.
- New perk: **Beast Tamer** (Epic). Hold E for a second next to a Grophemite or Grophemite Spitter and it fights its own kind for you. It stays hidden from its kind until it attacks, then the bug it hit fights back, one at a time. Your weapons can't hurt it, its kills count as yours, and it digs back into the ground when the round is cleared. Recharges in 1 minute. One level, 150 credits. Unlocks after 100 Grophemite kills.
- Perks can now have different numbers of levels and starting prices.

**Animations**
- Every primary and secondary now has a reload animation, except Little Beppy. Empty magazines, drums, tanks and cells come off the gun, drop to the floor and get replaced. The MSG is loaded shell by shell, then pumped. Each animation lasts exactly as long as that weapon's reload.
- Going down now knocks your trooper onto their back, weapon beside them. They stay on the floor until they are revived, then get back up.
- Getting up takes 0.75 seconds. You can't move or shoot during it, and bugs can't hurt you.
- Downed bots now lie where they fell instead of vanishing, and get up from that spot.
- Co-op players see all of these on each other and on bots. Everyone in the squad needs 0.4.2.

### BETA 0.4.1.1 (December 2026)
**Weapon Changes**
- Decided to rename a bunch of weapons and make the buy price for the new weapons 75-95% cheaper.

### BETA 0.4.1 (December 2026)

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

### BETA 0.4 (December 2026)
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
- Scout is now **25% faster** (was 19%).
- New Scout bug radar: every bug shows as a red dot on the Scout's minimap, even without a facility map. The Grophnaut shows as a bigger dot.
- New regroup arrow for every class: when you're 9 m or more from your squad, a small arrow circles your trooper pointing to the nearest squadmate, with their name and distance. It prefers human players over bots.
- New Tab scoreboard: round, map and wave at the top with the squad's samples, then a card per trooper with class colour, health (or DOWN), kills, assists, samples held, collected and spent, a YOU tag and a TOP KILLS tag, plus squad totals.

**Weapon Shop and upgrades**
- New **Weapon Shop** tab in the Weapons tent. You start with the stock weapons; the new weapons are bought with credits: Assault Rifle 900, Scatter Blaster 900, Log&Launch 900, Cryothrower 900, LP3 700, Katana 600, Molotov 600, Cryo Bomb 600, Little Beppy 1,000.
- New **Class only** button in the Armory tab shows just the weapons your current class can use.
- Hold **Ctrl** in the Armory or Shop to see a weapon's base (level 0) stats, handy for comparing.
- Upgrades now add **+5%** of base damage per level (was about +3.3%), so level 15 is +75% (was +50%). Base damage is unchanged, so every weapon hits harder at high levels.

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
- Magnetic Shotgun (buff): base damage 60 → 69, now 121 at max (70 at long range).
- Blast Grenade (buff): 166 at max (was 163).

**Fixes and interface**
- Round Select: picking a round is now a separate step. Clicking or using the arrow keys only previews a round; press **START ON ROUND**, **Enter** or double-click to lock it in, and the locked round is tagged **START**. No more starting on the round you were just looking at.
- Round Select shows Bug Jungle previews and intel (jungle clearings, camo bugs, LiteFlies) when the jungle is picked.
- Round Select no longer clips the intel panel or shifts the layout sideways when you change rounds.
- Class Select, Suit Perks and the Armory no longer overflow, clip or resize when you change selections.
- Ion Blade now does the right damage (90 at level 15).

### BETA 0.3 (December 2026)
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

### BETA 0.2 (December 2026)
Balance and interface update.

**Perks**
- Perks now have rarities: Common, Uncommon, Rare, Epic and Legendary. All current perks are Common.
- Toughness (nerf): 5% → **4%** less incoming damage per level.
- Regen (nerf): 2% → **0.5%** integrity per second per level, after 2 s without firing.
- Pistol Mastery (buff): +20% → **+25%** damage with pistols per level (still stacks with Gunslinger).

**Weapon levels**
- Max weapon level raised from 10 to **20**. Each level now adds +2.5% damage (was +5%), so a level 20 weapon matches the old level 10 at +50%.
- Existing upgrades carry over at their current level, so a level 10 weapon now has +25% and room to grow.

**Weapon balance** (damage at level 20)
- Service Pistol (buff): damage, short and long range, 33 → 37. Reload 0.85 s → 0.69 s. Range 11 m → 12 m.
- Courier Pistol (rework): damage 39 → 40. Long-range damage 39 → 35. Range 11.5 m → 11 m. Fire rate 4.2/s → 4.5/s. Magazine 12 → 10. Reload 0.83 s → 0.86 s.
- Cinder Thrower (rework): damage 26 → 30. Magazine 25 → 30. Reload 1.45 s → 1.61 s.
- Sticky Launcher (buff): reserve ammo 24 → 30. Blast radius 3.8 m → 4.0 m.
- Kestrel SMG (rework): long-range damage 15 → 14. Range 11 m → 10 m. Fire rate 8.7/s → 9.1/s. Magazine 24 → 30. Reload 1.14 s → 1.00 s.
- Magnetic Shotgun (rework): damage 84 → 90. Long-range damage 52 → 60. Range 7.2 m → 6.5 m. Fire rate 1.9/s → 1.8/s. Magazine 5 → 6. Reload 0.72 s → 0.8 s. New empty-magazine reload: 1.67 s.
- Ion Blade (rework): damage 69 → 75. Swing rate 2.3/s → 2.1/s.
- Blast Grenade (rework): damage 132 → 140. Blast radius 3.7 m → 3.5 m.

**Visuals**
- Each class now has its own armour design (Scout, Soldier, Demolitionist and Exterminator all look different).

**Interface**
- Suit Perks tent is now full screen, with a perk grid, rarity borders, a details panel and your 4 equipped perk icons along the bottom.
- Class Select is now full screen, with a big picture of each class in its armour.
- Round Select is now full screen and interactive: click snapshots of each round to see it in a live 3D preview, with what bugs to expect.
- Armory shows the shotgun's empty-magazine reload time and 20 upgrade pips.

### BETA 0.1 (December 2026)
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
