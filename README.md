# Xenowarfare BETA version 0.1

A top-down co-op shooter about a squad of armoured troopers holding the line against waves of Grophemites, an alien bug swarm that has overrun the Annex 06 research facility. Play solo with AI squadmates or team up online with up to 3 friends.

Made with Redot 26.1 (C# / .NET 8). Runs on Windows and Linux.

> This is a **beta**. Expect bugs, placeholder models and balance changes. Saves may be reset between versions.

---

## What you can do

### Base Camp
Camp is your hub between missions. Walk up to a tent and press **E** to open it.

- **Weapons tent (Armory):** two tabs.
  - **Armory tab:** browse every weapon (primaries, secondaries, melee and throwables) with a 3D preview, full stats and coloured dots showing which classes can use it. Upgrade weapons with credits (each level adds +5% damage, up to level 10 for +50%), equip them, and use **Compare weapon** to see two weapons' stats side by side.
  - **Loadout tab:** see your current class's primary, secondary, melee, grenade and equipped perks. Save up to **10 named loadouts per class**, then equip, rename or clear them any time.
- **Barracks (Class Select):** choose your class.
- **Lab (Suit Perks):** buy and equip suit perks.
- **Briefing tent (Round Select):** the host picks the starting round (1 to 20), sets up AI squadmates and their difficulty.
- **Deployment Buggy:** board the buggy to head out. In co-op the host drives and everyone else rides along.
- Each tent has its own music.

### Classes
| Class | Integrity | Speed | Grenades | Starting weapons |
|---|---|---|---|---|
| **Scout** | 100 | Fast (+19%) | 4 | Kestrel SMG, Courier Pistol, Ion Blade |
| **Soldier** | 150 | Normal | 4 | Magnetic Shotgun, Courier Pistol, Ion Blade |
| **Demolitionist** | 120 | Normal | 6 | Sticky Launcher, Service Pistol, Ion Blade |
| **Exterminator** | 120 | Normal | 4 | Cinder Thrower, Service Pistol, Ion Blade |

Each class remembers its own perks and weapon picks. Every class carries Blast Grenades.

### Weapons
- **Kestrel SMG:** fast-firing, 24-round magazine.
- **Magnetic Shotgun:** huge close-range damage and knockback.
- **Sticky Launcher:** charges land where you aim and stick to bugs. Detonate them with right-click. A charge stuck to a live bug hits 50% harder.
- **Cinder Thrower:** short-range flamethrower that sets bugs on fire.
- **Courier Pistol / Service Pistol:** reliable sidearms.
- **Ion Blade:** melee sword, no ammo needed.
- **Blast Grenade:** thrown explosive.

### Suit Perks
Equip up to **4** perks at a time. Each perk has 5 levels bought with credits.

| Perk | Per level |
|---|---|
| Toughness | 5% less incoming damage |
| Regen | Restore 2% integrity per second after 2 s without firing |
| Primary Ammo Pack | +20% primary reserve ammo |
| Secondary Ammo Pack | +20% secondary reserve ammo |
| Primary Extended Mag | +15% primary magazine size |
| Secondary Extended Mag | +15% secondary magazine size |
| Last Stand | At 25% integrity or lower: +10% damage and move speed |
| Gunslinger | +20% damage with Standard primaries and secondaries |
| Pistol Mastery | +20% damage with pistols (stacks with Gunslinger) |

### The Mission
- Survive endless rounds of Grophemites at the Annex 06 facility. Each round brings more bugs, with a short break between rounds.
- **Bug samples** drop from kills. Spend them as a squad to open **security gates** and push deeper into the facility, or call in resupply.
- Pick up a **facility map** to fill in your minimap.
- When the squad goes down, your carried samples cash in as **credits** (10 credits per sample) for upgrades and perks back at camp.
- Downed teammates spectate and are revived at the end of the round if anyone is still standing.

### Enemies
- **Grophemite:** the standard blue bug.
- **Hatchlings:** small and fast, they burst out of egg sacs that start growing in empty rooms from round 6.
- **Kamikazimite** (round 3+): glowing gas sac, rushes you and explodes. Kill it from range.
- **Spitter** (round 5+): purple and hornless, keeps its distance and spits acid.
- **Grophnaut** (every 10th round): an armoured brute. Always drops a power-up.

### Power-ups
Rare drops from bugs (and every Grophnaut):
- **Double Samples:** twice the samples for 30 seconds.
- **Instant Kill:** every hit kills for 30 seconds.
- **DNA Bomb:** wipes out every bug on the field.
- **Max Ammo:** refills ammo and grenades for the squad.
- **Full Heal:** restores the whole squad's integrity.

### Resupply
Press **4** to spend 50 squad samples on a supply drop. It lands at your cursor after 8 seconds (stand clear, the landing hurts!). Walk up and press **E** for full ammo, grenades and health, once per player.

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
