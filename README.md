# Xenowarfare BETA version 0.3

A top-down co-op shooter about a squad of armoured troopers holding the line against waves of Grophemites, an alien bug swarm that has overrun the Annex 06 research facility. Play solo with AI squadmates or team up online with up to 3 friends.

Made with Redot 26.1 (C# / .NET 8). Runs on Windows and Linux.

> This is a **beta**. Expect bugs, placeholder models and balance changes. Saves may be reset between versions.

---

## What you can do

### Base Camp
Camp is your hub between missions. Walk up to a tent and press **E** to open it.

- **Weapons tent (Armory):** two tabs.
  - **Armory tab:** browse every weapon (primaries, secondaries, melee and throwables) with a 3D preview, full stats and coloured dots showing which classes can use it. Upgrade weapons with credits (each level adds about +3.3% damage, up to level 15 for +50%), equip them, and use **Compare weapon** to see two weapons' stats side by side.
  - **Loadout tab:** see your current class's primary, secondary, melee, grenade and equipped perks. Save up to **10 named loadouts per class**, then equip, rename or clear them any time.
- **Barracks (Class Select):** full screen, with a big picture card for each class showing its armour, role, stats and weapons. Pick your class and its primary and secondary here.
- **Lab (Suit Perks):** a full-screen perk grid. Click a perk to see its details, buy levels and equip it. Your 4 equipped perks show as icons along the bottom of the screen; click a slot to select it and click again to unequip.
- **Briefing tent (Round Select):** a full-screen grid of snapshots showing what each round looks like in game. Click a round to see it in the big 3D preview (drag to orbit, mouse wheel to zoom, double-click to reset) along with which bugs to expect. Arrow keys step through rounds; double-click a round to pick it as the starting round (1 to 20). The host also sets up AI squadmates and their difficulty.
- **Deployment Buggy:** board the buggy to head out. In co-op the host drives and everyone else rides along.
- Each tent has its own music.

### Classes
| Class | Integrity | Speed | Grenades | Starting weapons |
|---|---|---|---|---|
| **Scout** | 100 | Fast (+19%) | 4 | Kestrel SMG, Courier Pistol, Ion Blade |
| **Soldier** | 150 | Normal | 4 | Magnetic Shotgun, Courier Pistol, Ion Blade |
| **Demolitionist** | 120 | Normal | 6 | Sticky Launcher, Service Pistol, Ion Blade |
| **Exterminator** | 120 | Normal | 4 | Cinder Thrower, Service Pistol, Ion Blade |

Each class has its own armour design: the Scout runs light with slim shoulders and a scarf, the Soldier wears heavy layered plating, the Demolitionist has a blast collar, face shield and grenade bandolier, and the Exterminator carries twin fuel tanks and a respirator. Each class remembers its own perks and weapon picks. Every class carries Blast Grenades.

### Weapons
- **Kestrel SMG:** very fast-firing (9.1 shots/s), 30-round magazine, quick 1.0 s reload.
- **Magnetic Shotgun:** huge close-range damage and knockback, 6 shells. Running it dry forces a slower 1.67 s reload.
- **Sticky Launcher:** charges land where you aim and stick to bugs. Detonate them with right-click. A charge stuck to a live bug hits 50% harder. 4.0 m blast radius, 30 reserve charges.
- **Cinder Thrower:** short-range flamethrower that sets bugs on fire. 30-round tank.
- **Service Pistol:** dependable sidearm with the same damage at any range and a fast reload.
- **Courier Pistol:** faster-firing sidearm that hits harder up close but loses damage at long range.
- **Ion Blade:** melee sword, no ammo needed.
- **Blast Grenade:** thrown explosive.

Weapons level up to **15**. Only damage grows with level (about +3.3% per level, +50% at level 15); range, fire rate, magazine and reload stay the same at every level. Damage numbers in the changelog are at max level.

### Suit Perks
Equip up to **4** perks at a time. Each perk has 5 levels bought with credits.

Perks come in five rarities: **Common, Uncommon, Rare, Epic and Legendary**, shown by the colour of the perk's border. Every perk in BETA 0.2 is Common; rarer perks are coming in future updates.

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

### The Mission
- Survive endless rounds of Grophemites at the Annex 06 facility. Each round brings more bugs, with a short break between rounds.
- **Bug samples** drop from kills. Pool them as a squad to open **security gates** and push deeper into the facility, or spend your own to call in resupply.
- Pick up a **facility map** to fill in your minimap.
- When the squad goes down, your carried samples cash in as **credits** (10 credits per sample) for upgrades and perks back at camp.
- Downed teammates spectate and are revived at the end of the round if anyone is still standing.

### Enemies
- **Grophemite:** the standard blue bug.
- **Hatchlings:** small and fast, they burst out of egg sacs that start growing in empty rooms from round 6.
- **Kamikazimite** (round 3+): glowing gas sac, rushes you and explodes. Kill it from range.
- **Spitter** (round 5+): purple and hornless, keeps its distance and spits acid.
- **Grophnaut** (every 10th round): an armoured boss with 500 health at round 10, 770 at round 20 and 1,040 from round 30. It roars, locks onto your direction and charges, trampling any trooper in its path. Sidestep to dodge; if it slams into a wall it's stunned for a moment. It explodes like a Kamikazimite when it dies, so back off before the killing blow. It has its own boss music that kicks in when one is close, and it always drops a power-up.

### Power-ups
Rare drops from bugs (and every Grophnaut):
- **Double Samples:** twice the samples for 30 seconds.
- **Instant Kill:** every hit kills for 30 seconds.
- **DNA Bomb:** wipes out every bug on the field.
- **Max Ammo:** refills ammo and grenades for the squad.
- **Full Heal:** restores the whole squad's integrity.

### Resupply
Press **4** to spend 50 of **your own** samples on a supply drop (you need to be carrying at least 50). It lands at your cursor after 8 seconds (stand clear, the landing hurts!). Walk up and press **E** for full ammo, grenades and health, once per player.

### Multiplayer (co-op, up to 4 players)
- **Steam (recommended):** with Steam running, host from the main menu. Use **Invite Steam friends** in camp to send invites, or share the lobby code. Friends accept the in-game invite or paste the code into Join. Your friend needs Xenowarfare open to accept an invite.
- **Direct / relay:** without Steam you can join by IP address or a 5-letter relay code.
- AI bots fill any empty seats. Everyone must run the same version of the game.
- Friends can join while you're in camp, not mid-mission.

### Settings
Volume, fullscreen and field of view (70 to 150%) from the main menu or the pause menu.

---

## Controls / How to Play

| Action | Key |
|---|---|
| Move | **W A S D** or **Arrow keys** |
| Aim | **Mouse** |
| Fire / attack | **Left mouse button** |
| Detonate sticky charges | **Right mouse button** |
| Sprint | **Shift** (uses stamina) |
| Reload | **R** |
| Throw grenade | **G** |
| Switch weapon | **1 / 2 / 3** or **Mouse wheel** |
| Call resupply drop | **4** |
| Interact (tents, buggy, gates, crates) | **E** |
| Squad scoreboard / stats | **Tab** (hold) |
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
- Egg sacs grow in rooms nobody is in. Clear them before they hatch.

---

## Changelog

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
