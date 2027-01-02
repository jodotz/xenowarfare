<p align="center">
  <img src="XenoWarfare.ico" width="128" alt="Xenowarfare icon">
</p>

# Xenowarfare BETA version 0.5.8

[Suit Perks](SUIT_PERKS.md) · [Enemies](ENEMIES.md) · [Bug Stats](BUG_STATS.md) · [Weapon Stats](WEAPON_STATS.md) · [Changelog](CHANGELOG.md)

A top-down co-op shooter about a squad of armoured troopers holding the line against waves of Grophemites, an alien bug swarm that has overrun the Annex 06 research facility. Play solo with AI squadmates or team up online with up to 3 friends.

Made with Redot 26.1 (C# / .NET 8). Runs on Windows and Linux.

> This is a **beta**. Expect bugs, placeholder models and balance changes. Saves may be reset between versions.

## Screenshots

| | |
|---|---|
| ![The tent yard at camp](screenshots/screenshot-camp.jpg) | ![The helipad and Map Select computer](screenshots/screenshot-helipad.jpg) |
| The wider **tent yard**, with the Class Select computer on the right | The **helipad**, where the Map Select computer is |
| ![The Character Customization screen](screenshots/screenshot-customizations.jpg) | ![The emote wheel](screenshots/screenshot-emotes.jpg) |
| **Character Customization**: loadout, skin, emotes and phrases for your class | Hold **I** for the **emote wheel**, shown with three emotes |
| ![Class Select](screenshots/screenshot-class-select.jpg) | ![Suit Perks](screenshots/screenshot-suit-perks.jpg) |
| **Class Select** in the tent yard | **Suit Perks** with Element Up selected |
| ![Weapon Armory](screenshots/screenshot-armory.jpg) | ![Trade Samples](screenshots/screenshot-trade-samples.jpg) |
| **Weapon Armory** comparing the PAP-4 (18x4 damage) with the SBS-1 | **Trade Samples**: swap samples and Super Samples for credits |
| ![Torching bugs in the bigger Bug Jungle](screenshots/screenshot-bug-jungle.jpg) | ![A Soldier inside the Xenobiology lab at Annex 06](screenshots/screenshot-facility.jpg) |
| **Bug Jungle** on the forest trail | **Abandoned Outpost** inside the Xenobiology lab |

---

## What you can do

### Base Camp
Camp is your hub between missions. It's three fenced yards joined by wide paths with signposts: the **buggy yard**, the **tent yard** with the Weapons, Character Customization and Suit Perks tents and the Class Select computer, and the **helipad** to the south. You arrive in front of the Class Select computer, and on a new solo, hosted or joined game the Class Select screen opens by itself so you can pick your class. Walk up to a tent or computer and press **E** to open it. You walk 2.5x faster in camp than on a mission.

The camp card shows your three currencies: **credits** (cyan), **samples** and **Super Samples** (purple).

- **Trooper Stats:** click your class's face above the loadout pictures on the right of the camp screen. It shows your lifetime record across missions: bugs killed, assists, downs, games played, highest round, rounds survived and time played, your most fired and most used weapon, kills of every bug type, and kills, shots and time held for every weapon. Choose **All Classes** for combined totals or use **Individual Class** to filter the record. **Samples collected** counts every regular sample you picked up, including samples you spent. **Best in one game** is your highest pickup count in a single mission. These counters start with your first run on this build. In co-op you can right-click a squadmate at camp to see their stats, switch between players, and use **Compare Squad** for a bar chart of every stat side by side.

- **Weapons tent (Armory):** two tabs.
  - **Armory tab:** browse the weapons you own (primaries, secondaries, melee and throwables) with a 3D preview, a **Description** tab (shown first) that explains what the weapon does, a **Stats** tab with full stats, and coloured dots showing which classes can use it. **Class only** hides weapons your current class can't carry. Upgrade weapons with credits (each level adds +5% of the base damage, up to level 20 for +100%) and use **Compare weapon** to see two weapons' stats side by side. Hold **Ctrl** to see base (level 0) stats.
  - **Weapon Shop tab:** you start with the stock weapons. Everything else is bought here with credits, then shows up in the Armory and the loadout pickers. Use the search bar to filter by tag (for example "elemental", "rifle" or "scout").
  - Each weapon shows tags such as PRIMARY, STANDARD or RIFLE. Click a section header (Primaries, Secondaries...) to fold it away.

- **Class Select computer** (right side of the tent yard): choose a class and one of its saved loadouts. Each card shows the class's look and loadout name. In camp, the four weapon icons appear on the right.
- **Character Customization tent:** always edits the class you're playing (switch class at the Class Select computer). A turning 3D trooper shows your changes. Five tabs:
  - **Loadout:** pick your primary, secondary, melee weapon, throwable and up to 4 owned perks, then **Save as new loadout**. Saved loadouts keep gear, perks and skin. Mark one as the class's **Default**: AI bots playing that class carry it too. **Stock gear** is the class's starting weapons with no perks.
  - **Skin:** preview, unlock and wear skins.
  - **Colors:** every class wears its own class colors until you change them. Pick five parts (**primary**, **secondary**, **tertiary**, **accent** and **visor**), then click a color from a **palette** to paint that part. You start with no palettes; each one costs 10 Super Samples and works for every class (colors are set per class). The first palette is **Default**, with 90 colors. You can try locked colors on before you buy. **Use class color** puts one part back, and **Reset all parts** puts back the whole suit.
  - **Emotes:** choose what goes in each of the 8 slots of your emote wheel, and buy new emotes for 5 Super Samples each.
  - **Phrases:** choose which phrase each of the keys 5 to 9 says.
- **[Lab (Suit Perks)](SUIT_PERKS.md)** — a full-screen perk grid, split into collapsible categories (Damage, Durability, Ammo, Companions and Utility) with perks in rarity order inside each. Click a perk to see its details, buy levels and equip it. Your 4 equipped perks show as icons along the bottom of the screen; click a slot to select it and click again to unequip.
- **Difficulty computer** (buggy yard) — The host chooses Easy, Medium or Hard for the squad. The host also sets up AI squadmates and their difficulty (Easy, Medium or Hard; new bots start on Medium). Bots carry the default loadout you set for their class at Character Customization (gear and perks), or stock gear if you haven't set one.
- **Map Select computer** (helipad): press **E** to browse maps. Click a destination to see its terrain and bugs. Drag to orbit, scroll to zoom and double-click to reset. The roster shows the first round each bug can appear. Cyan names vary by map. Scroll through the destinations or use the arrow keys to browse. Press **Set as next map** to confirm. The camp changes to match: picking Bug Jungle turns all three yards into jungle clearings. In co-op the host picks and everyone follows.
- **TRADE SAMPLES:** the button under the camp card opens the exchange, which shows each trade with currency icons: what you give, an arrow, and what you get. Sell samples (10 credits each) or Super Samples (250 credits each), or buy either with credits at a 15% loss (10 samples cost 118 credits, 1 Super Sample costs 295).
- **Deployment Buggy:** board the buggy to head out. In co-op the host drives and everyone else rides along.
- Each tent has its own music.

### Career progression

Your badge floats above your trooper in camp and appears beside your squad name during missions. The number is your level. The metal changes every 100 levels, the top marks track tens and the rim lights up with each level. Click your framed portrait to open **Career** in Trooper Stats and see your EXP, total kills, rounds survived and highest round. Use **All Classes** or a class tab for detailed records.

You start at level 1. Each promotion costs **500 + 10 × your current level** EXP. The first costs 510 EXP. Surplus carries over until level 999.

At mission end you earn 1 EXP per 50 kills, 1 per 200 assists, 5 per round survived and 1 per 50 samples you picked up, including those you spent. Each category counts full groups within that mission. Your first Easter egg victory earns 2,000 extra EXP once per career.

On first load, older saves receive 1 EXP per 50 lifetime kills and 5 per round survived across all classes. Open Trooper Stats to see your starting level.

| Levels | Badge | Levels | Badge |
|---|---|---|---|
| 1–100 | Copper | 501–600 | Platinum |
| 101–200 | Bronze | 601–700 | Emerald |
| 201–300 | Silver | 701–800 | Ruby |
| 301–400 | Gold | 801–900 | Diamond |
| 401–500 | Crystal | 901–999 | Obsidian |

### Classes
| Class | Integrity | Speed | Grenades | Starting weapons |
|---|---|---|---|---|
| **Scout** | 100 | Fast (+25%) | 4 | KKC, Courier Pistol, Ion Blade |
| **Soldier** | 150 | Normal | 4 | MSG, Courier Pistol, Ion Blade |
| **Demolitionist** | 120 | Normal | 5 | Sticky Launcher, Service Pistol, Ion Blade |
| **Exterminator** | 120 | Normal | 4 | Cinder Thrower, Service Pistol, Ion Blade |

Every class has a **class perk**, shown on its Class Select card:
- **Scout:** the only class that starts with the minimap. It also marks points of interest: facility maps (white squares), closed gates (tan squares), egg sac nests (rings), and diamonds for samples (teal), power-ups (yellow) and Super Samples (purple).
- **Soldier:** at 50% health or lower, takes 20% less damage. Soldier bots get it too.
- **Demolitionist:** carries 1 extra of any throwable except Tomo-Hawks (5 Blast Grenades, 3 Cryo Bombs, 3 PartyBombs). Missions still start with at most 4 grenades; the 5th comes from the round refill or a resupply.
- **Exterminator:** a bug radar. Once it picks up a facility map, every bug shows on its minimap: red for regular bugs, purple for special breeds, a big dark red mark for a boss and green for tamed bugs.

Each class has its own armour design: the Scout runs light with slim shoulders and a scarf, the Soldier wears heavy layered plating, the Demolitionist has a blast collar, face shield and grenade bandolier, and the Exterminator carries twin fuel tanks and a respirator. Each class can also unlock a **Guerilla Warrior** skin for 4 Super Samples: camouflage over the plates and home-made jungle gear (Scout: ghillie and boonie hat; Soldier: headband and crossed ammo belts; Demolitionist: dynamite vest and rockets; Exterminator: hood, skull mask and salvaged fuel). Each keeps a cloth in the class colour so you can still tell the classes apart. Each class remembers its own perks and weapon picks. Every class starts with the Ion Blade and Blast Grenades. Each loadout has four slots (primary, secondary, melee and throwable), and you can swap any of them in the Character Customization tent. Saved loadouts remember all four.

### Weapons

See the current [Weapon Stats](WEAPON_STATS.md) page for the complete weapon list, base numbers, and special effects.

### The Mission

See [Enemies](ENEMIES.md) for attack patterns and tips on fighting each breed.
- Two maps, picked at the helipad computer:
  - **Abandoned Outpost:** the overrun Annex 06 research facility, set in a desert canyon. The yard outside has eight areas joined by roads (Landing Pad, Checkpoint, Container Yard, Fuel Depot, Motor Pool, Crew Camp, Relay Station and Solar Field), and the 12 facility rooms each have corridors, side rooms and a landmark in the middle.
  - **Bug Jungle:** 292 m across. The Temple Ruins sit in the middle, ringed by 4 clearings, with 10 more on a big outer loop, among them the new Ranger Camp, Firefly Meadow and Boneyard. Every clearing has at least 3 ways out, so there are no dead ends, and the walls are smooth so you don't get stuck on them. Wide lantern-lit main trails run around the loop and from south to north; narrower side trails are shortcuts. Signposts at each trail name the clearing it leads to, and the minimap shows the trails and rivers. There are two rivers with log bridges, ponds, temple ruins, a crashed lander, a hive mound, a waterfall and a colossal root cathedral. Nobody can wade through water, but shots and spit fly right over it. The canopy fades out around your trooper so you never lose sight of the squad. Watch out for **stab plants** on trail bends, by bridges and in dead ends: thorny plants that rear back and stab anyone who gets too close. A red ring warns you just before they strike. The map has its own music.
- Survive endless rounds of Grophemites. Each round brings more bugs, with a short break between rounds.
- **Bug samples** drop from kills, and disappear if nobody picks them up within 3 rounds. Pool them as a squad to open **security gates** and push deeper into the facility, or spend your own to call in resupply.
- Pick up a **facility map** to fill in your minimap (Scouts start with it). An Exterminator with the map also sees every bug on it. Anyone with a map sees a called-in resupply crate as a green square.
- In combat the mouse pointer is a round **crosshair**. It turns red over a bug and fades past your weapon's range. Launchers, the X-Bow and the Zap Gun's charged blast show their flight path and landing spot before you fire. Turn on **Show blast radius** in Settings to also see how big the blast will be.
- **Danger markers:** middle click a bug to warn the squad. It gets a red warning sign on every player's minimap, a "!" over its head and a ping sound. Each player has one mark at a time; it lasts until the bug dies, you mark another, or you middle click it again. Squadmates without a facility map still see the "!" and hear the ping. Bots react to marks too, solo and in co-op.
- **Gunfire pulses** ripple out on the minimap from whoever is shooting: yellow for you, blue for the squad and green for companions. Melee and grenades don't make them.
- Companions (turrets, Cyworms and tamed bugs) are **green circles** on the minimap. Bot squadmates stay blue.
- A small **regroup arrow** around your trooper points to the nearest squadmate, with their name and distance, whenever you're split up (every class gets it).
- When the squad goes down, the samples you're carrying are saved to your **sample balance**. Spend them on Suit Perks, or trade them for credits at camp.
- **Super Samples** are rare purple pickups that come from PlunderBugs and Grophnauts. When anyone in the squad picks one up (bots too), every player gets it, and it's saved straight away.
- Downed teammates lie on the floor and spectate. If a squadmate is still standing when the round ends, downed players and bots get up with **20% of their maximum health**.
- When the last player falls, the game doesn't pause: the bugs keep chewing on the bodies while a **Squad Down** screen plays its own music and shows everyone's stats from the Tab scoreboard, plus what you earned. Press **Enter** to head back to camp. In co-op the host confirming takes everyone back; when all friends have confirmed, a 10 second countdown starts.
- **Emotes and phrases:** hold **I** to open an 8-slot emote wheel and let go over the one you want. **Dab**, **Thumbs Up** and **Butt Shake** (bent right over, with cheek claps) are free; **Slow Clap**, **Hip Dance**, **Macarena** and **Shimmy** cost 5 Super Samples each. Solo emotes keep looping until you move or take damage. Shooting and throwing do nothing while you emote. Keys **5 to 9** say a phrase in a speech bubble: **Lets Go**, **Thanks**, **Whooo!**, **No** and **Yes**. Friends see both in camp and on missions.
  - **Rock Paper Scissors (RPS)** and **Air Thrust** are free. Equip them in Character Customization. Hold the emote wheel key (default **I**) and release over a slot.
  - **RPS:** hold your hand out while you wait. After 10 seconds without a partner you play against a random hand. Move to cancel. When a second player uses RPS within 3 m, the host randomly picks a hand for each player. Speech bubbles show the hands and results. The winner gets confetti and a victory tune. The loser gets a rain cloud, drizzle and a defeat tune. Results last 5 seconds. After a draw, play again to break the tie.
  - **Air Thrust:** a looping victory dance with the “Whooo!” callout when it starts.

### Power-ups
Rare drops from bugs (and every Grophnaut):
- **Double Samples:** twice the samples for 30 seconds (Super Samples aren't doubled).
- **Instant Kill:** every hit kills for 30 seconds (except the Grophnaut).
- **DNA Bomb:** wipes out every bug on the field (except the Grophnaut).
- **Max Ammo:** fills reserve ammo and grenades for the squad. Reload before collecting it to start with a full magazine and full reserves. A reload already in progress continues.
- **Full Heal:** restores the whole squad's integrity.

### Resupply
Press **4** to spend 50 of **your own** samples on a supply drop (you need to be carrying at least 50). It lands at your cursor after 8 seconds (stand clear, the landing hurts!). Walk up and press **E** for full ammo, grenades and health, once per player. With **The Calvary** perk, the crate brings an auto turret too. Anyone with a minimap (Scouts, or anyone who found the facility map) sees the crate as a green square.

### Multiplayer (co-op, up to 4 players)
- **Steam (recommended):** with Steam running, press **Host Camp** on the Multiplayer page. Choose **Anyone can join** or **Passcode needed** and set your own passcode (upper and lower case don't matter).
- **Lobbies:** the Multiplayer page lists hosted squads with their map and player count. Click one to join (you'll be asked for the passcode if it has one). Full squads, squads already in a match and squads on a different version are shown but can't be joined.
- **Join by Code** and Steam invites still work. Use **Invite Steam friends** in camp; friends you invite skip the passcode. Your friend needs Xenowarfare open to accept an invite.
- **Direct / relay:** without Steam you can join by IP address or a 5-letter relay code.
- AI bots fill any empty seats. Everyone must run the same version of the game.
- Friends can join while you're in camp, not mid-mission.
- The host picks the map at the helipad computer, and guests' camps and missions follow.

### Credits
The main menu (Play, Settings, Credits, Check for updates, Quit) has a **Credits** screen. Xenowarfare is made by Jodotz (idea, design, direction and prompts) with Claude, Anthropic's AI (code, art, music and sound): the game is built by prompting an AI, and the credits say so openly. It also lists the tools the game is built with and their licenses.

### Updates
Choose **Check for updates** on the main menu, below Credits. The game compares your copy with the newest build in this repository, picks the Windows or Linux files to match your computer, and shows the download size along with the game's size now and after the update, so you can see that most of the download replaces files you already have. Only files that changed are downloaded. When you confirm, the game closes, installs the update and opens again. If something goes wrong, your old version is put back. Your saves aren't touched.

### Settings
**Settings** on the main menu has everything, in five groups. Changes show right away behind the menu and are saved.

- **Display:** windowed, borderless or exclusive fullscreen, resolution, VSync, an FPS limit from 30 to 240 or unlimited, and an FPS counter. In fullscreen a lower resolution only softens the 3D world; menus and text stay sharp.
- **Graphics:** a **Quality** preset from Very low to Ultra, or set render scale, upscaling, anti-aliasing, shadows, ground plants, map lights and glow one by one. High is the default and is how the game has always looked. Lower settings can help on slower computers.
- **Audio:** master volume and music volume.
- **Game:** field of view (70 to 150%) and **Show blast radius** (off by default; draws the blast size on the aim preview).
- **Controls:** change the keys for all 26 actions, grouped as Movement, Combat, Weapons and Squad. Each action has a main key and a spare key: click one, then press a new key or mouse button. Picking a key that's already in use swaps the two actions, and **Reset Tab** brings back the defaults. Esc and F1 can't be changed. Key hints in camp, on missions, in tents and in weapon descriptions show your own keys.

The pause menu (Esc) keeps the quick settings: volume, fullscreen, field of view and Show blast radius.

---

## Controls / How to Play

These are the default keys. You can change them in **Settings > Controls** on the main menu.

| Action | Key |
|---|---|
| Move | **W A S D** or **Arrow keys** |
| Aim | **Mouse** |
| Fire / attack (hold to charge the Zap Gun) | **Left mouse button** |
| Special: detonate sticky charges, X-Bow healing bolt, raise the Aegis shield (hold), Da Bunka ground slam | **Right mouse button** |
| Mark a bug as a danger (click it again to clear) | **Middle mouse button** |
| Sprint | **Shift** (uses stamina) |
| Reload | **R** |
| Throw grenade | **G** |
| Switch weapon | **1 / 2 / 3** or **Mouse wheel** |
| Previous weapon (press again to swap back) | **Q** |
| Call resupply drop | **4** |
| Interact (tents, computers, buggy, gates, crates) | **E** |
| Squad scoreboard (round, samples, each trooper's kills, assists, accuracy, downs, revives and health) | **Tab** (hold) |
| Pause menu | **Esc** |
| Confirm on the Squad Down screen and return to camp | **Enter** |
| Cycle spectated teammate (while down) | **Left mouse button** |
| Emote wheel (hold, let go over an emote; it loops until you move or get hurt) | **I** |
| Phrases (Lets Go, Thanks, Whooo!, No, Yes) | **5 6 7 8 9** |

### Quick start
1. From the main menu choose **Play**, then **Solo** or **Multiplayer**.
2. You arrive at camp with the Class Select screen open: pick a class and confirm it, then visit the Character Customization tent to set up your gear.
3. Choose difficulty at the buggy yard and optionally add bots, and pick a map at the helipad.
4. Walk to the Deployment Buggy and press **E**.
5. Kill bugs, grab samples, open gates, and survive as long as you can.
6. When it's over, check the squad's stats and press **Enter** to bank your samples and spend them back at camp.

### Tips
- Keep moving. Bugs swarm from every side, and Spitters and Weavers punish standing still.
- Shoot Kamikazimites before they get close. Blowing up on their own gives you nothing.
- Samples you carry when the squad falls are banked, so spending them on gates and resupply is a trade-off against perks.
- A PlunderBug never fights back. Drop everything and shoot it before it digs away.
- Shell Heads are soft from the side and from behind, and helpless while their head is stuck.
- Egg sacs grow in rooms nobody is in, from round 4. Clear them before they hatch.
- In Bug Jungle, follow the lanterns: the wide main trails loop around the whole map. Stab plants hide on side-trail bends and by bridges, so don't cut corners when you run. Stay out of their red rings and shoot LiteFlies while their stinger is glowing. A frozen LiteFly drops out of the air and shatters.
- Lost your squad? Follow the regroup arrow.
- Your crosshair turns red over a bug and fades out past your weapon's range. With launchers and the X-Bow, the aim preview shows exactly where the shot will land.
- Rumour has it the Abandoned Outpost hides more than bugs. Bring every class along and keep your eyes open.
- Bring a Scout to find samples and power-ups, and an Exterminator to see where the bugs are coming from.
- The PAP-4 hits hardest within 3 m. Infect a few bugs early and the Cyworms will carry the fight for you.

---

## Reference pages

- [Suit Perks](SUIT_PERKS.md) lists perk effects, costs and upgrades.
- [Enemies](ENEMIES.md) explains how to spot and fight each bug.
- [Bug Stats](BUG_STATS.md): base stats for all 11 bug types.
- [Weapon Stats](WEAPON_STATS.md): current weapon stats and abilities.
- [Changelog](CHANGELOG.md): every update and balance change.
