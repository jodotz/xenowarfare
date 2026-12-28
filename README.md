<p align="center">
  <img src="XenoWarfare.ico" width="128" alt="Xenowarfare icon">
</p>

# Xenowarfare BETA version 0.5.7.4

A top-down co-op shooter about a squad of armoured troopers holding the line against waves of Grophemites, an alien bug swarm that has overrun the Annex 06 research facility. Play solo with AI squadmates or team up online with up to 3 friends.

Made with Redot 26.1 (C# / .NET 8). Runs on Windows and Linux.

> This is a **beta**. Expect bugs, placeholder models and balance changes. Saves may be reset between versions.

## Screenshots

| | |
|---|---|
| ![The tent yard at camp](screenshots/screenshot-camp.jpg) | ![The helipad and Map Select computer](screenshots/screenshot-helipad.jpg) |
| The wider **tent yard**, with the Class Select computer on the right | The **helipad**, where the Map Select computer is |
| ![The Character Customization screen](screenshots/screenshot-customizations.jpg) | ![The emote wheel](screenshots/screenshot-emotes.jpg) |
| **Character Customization**: loadout, skin, emotes and phrases for your class | Hold **I** for the **emote wheel**, here with the three new emotes |
| ![Class Select](screenshots/screenshot-class-select.jpg) | ![Suit Perks](screenshots/screenshot-suit-perks.jpg) |
| **Class Select**, now a computer in the tent yard | **Suit Perks** with the new 0.5.5 perks (here: Element Up) |
| ![Weapon Armory](screenshots/screenshot-armory.jpg) | ![Trade Samples](screenshots/screenshot-trade-samples.jpg) |
| **Weapon Armory** comparing the PAP-4 (18x4 damage) with the SBS-1 | **Trade Samples**: swap samples and Super Samples for credits |
| ![Torching bugs in the bigger Bug Jungle](screenshots/screenshot-bug-jungle.jpg) | ![The PAP-4 shotgun in a fight](screenshots/screenshot-pap4.jpg) |
| Torching camo bugs on a trail in the rebuilt **Bug Jungle** | The **PAP-4** holding off a swarm; wounded bugs bleed green |
| ![A Da Bunka ground slam next to a Cyworm](screenshots/screenshot-da-bunka.jpg) | ![A Splinter Bomb's child bombs going off](screenshots/screenshot-splinter-bomb.jpg) |
| A **Da Bunka** ground slam, with a **Cyworm** at the trooper's side | A **Splinter Bomb** bursting into four child bombs |
| ![The Slow Cooker's aim preview](screenshots/screenshot-aiming.jpg) | ![Tiger Grophemites and Shell Heads](screenshots/screenshot-new-bugs.jpg) |
| The **aim preview**: a launcher's flight path to the crosshair | **Tiger Grophemites** and a **Shell Head** pile in on the landing pad |
| ![A PlunderBug dropping samples](screenshots/screenshot-plunderbug.jpg) | ![A Grophnaut boss slams the squad](screenshots/screenshot-grophnaut.jpg) |
| A wounded **PlunderBug** oozing green as the squad cuts it down | A **Grophnaut** boss crashes round 10 at the **Abandoned Outpost** |
| ![The end-of-run stats screen](screenshots/screenshot-end-screen.jpg) | ![Suit colors and palettes](screenshots/screenshot-colors.jpg) |
| **Squad Down**: everyone's stats when the run ends | **Colors**: five suit colors from a palette you own |
| ![Round Select](screenshots/screenshot-round-select.jpg) | ![Trooper Stats](screenshots/screenshot-trooper-stats.jpg) |
| **Round Select** with live round previews | **Trooper Stats**: lifetime kills, games and weapons per class |

---

## What you can do

### Base Camp
Camp is your hub between missions. It's three fenced yards joined by wide paths with signposts: the **buggy yard**, the **tent yard** with the Weapons, Character Customization and Suit Perks tents and the Class Select computer, and the **helipad** to the south. You arrive in front of the Class Select computer, and on a new solo, hosted or joined game the Class Select screen opens by itself so you can pick your class. Walk up to a tent or computer and press **E** to open it. You walk 2.5x faster in camp than on a mission.

The camp card shows your three currencies: **credits** (cyan), **samples** and **Super Samples** (purple).

- **Trooper Stats:** click your class's face above the loadout pictures on the right of the camp screen. It shows your lifetime record from 0.5.7 on: bugs killed, assists, downs, games played, highest round, rounds survived and time played, your most fired and most used weapon, kills of every bug type, and kills, shots and time held for every weapon. Switch between **All classes** and each class with the tabs at the top. In co-op you can right-click a squadmate at camp to see their stats, switch between players, and use **Compare Squad** for a bar chart of every stat side by side.

- **Weapons tent (Armory):** two tabs.
  - **Armory tab:** browse the weapons you own (primaries, secondaries, melee and throwables) with a 3D preview, a **Description** tab (shown first) that explains what the weapon does, a **Stats** tab with full stats, and coloured dots showing which classes can use it. **Class only** hides weapons your current class can't carry. Upgrade weapons with credits (each level adds +5% of the base damage, up to level 15 for +75%) and use **Compare weapon** to see two weapons' stats side by side. Hold **Ctrl** to see base (level 0) stats.
  - **Weapon Shop tab:** you start with the stock weapons. Everything else is bought here with credits, then shows up in the Armory and the loadout pickers. Use the search bar to filter by tag (for example "elemental", "rifle" or "scout").
  - Each weapon shows tags such as PRIMARY, STANDARD or RIFLE. Click a section header (Primaries, Secondaries...) to fold it away.
  - Picking what you carry moved to Character Customization in 0.5.5.
- **Class Select computer** (right side of the tent yard): choose a class and one of its saved loadouts. Each card shows the class's look and loadout name. In camp, the four weapon icons appear on the right.
- **Character Customization tent:** always edits the class you're playing (switch class at the Class Select computer). A turning 3D trooper shows your changes. Five tabs:
  - **Loadout:** pick your primary, secondary, melee weapon, throwable and up to 4 owned perks, then **Save as new loadout**. Saved loadouts keep gear, perks and skin. Mark one as the class's **Default**: AI bots playing that class carry it too. **Stock gear** is the class's starting weapons with no perks.
  - **Skin:** preview, unlock and wear skins.
  - **Colors:** every class wears its own class colors until you change them. Pick five parts (**primary**, **secondary**, **tertiary**, **accent** and **visor**), then click a color from a **palette** to paint that part. You start with no palettes; each one costs 10 Super Samples and works for every class (colors are set per class). The first palette is **Default**, with 90 colors. You can try locked colors on before you buy. **Use class color** puts one part back, and **Reset all parts** puts back the whole suit.
  - **Emotes:** choose what goes in each of the 8 slots of your emote wheel, and buy new emotes for 5 Super Samples each.
  - **Phrases:** choose which phrase each of the keys 5 to 9 says.
- **Lab (Suit Perks):** a full-screen perk grid, split into collapsible categories (Damage, Durability, Ammo, Companions and Utility) with perks in rarity order inside each. Click a perk to see its details, buy levels and equip it. Your 4 equipped perks show as icons along the bottom of the screen; click a slot to select it and click again to unequip.
- **Round Select computer** (buggy yard): a full-screen grid of snapshots showing what each round looks like in game. Click a round (or use the arrow keys) to preview it in the big 3D view (drag to orbit, mouse wheel to zoom, double-click to reset) along with which bugs to expect. Previewing doesn't change anything: press **START ON ROUND**, hit **Enter** or double-click a round to lock it in as your starting round (1 to 20). The locked round is tagged **START** in the grid. The previews and intel match the map picked at the helipad. The host also sets up AI squadmates and their difficulty (Easy, Medium or Hard; new bots start on Medium). Bots carry the default loadout you set for their class at Character Customization (gear and perks), or stock gear if you haven't set one.
- **Map Select computer** (helipad): press **E** to switch the next mission between **Abandoned Outpost** and **Bug Jungle**. The camp changes to match: picking Bug Jungle turns all three yards into jungle clearings. In co-op the host picks and everyone follows.
- **TRADE SAMPLES:** the button under the camp card opens the exchange, which shows each trade with currency icons: what you give, an arrow, and what you get. Sell samples (10 credits each) or Super Samples (250 credits each), or buy either with credits at a 15% loss (10 samples cost 118 credits, 1 Super Sample costs 295).
- **Deployment Buggy:** board the buggy to head out. In co-op the host drives and everyone else rides along.
- Each tent has its own music.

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
- **KKC:** very fast-firing (9.1 shots/s), 33-round magazine, quick 1.0 s reload.
- **MSG:** huge close-range damage and knockback, 6 shells. Running it dry forces a slower 1.67 s reload.
- **Sticky Launcher:** charges land where you aim and stick to bugs. Detonate them with right-click. A charge stuck to a live bug hits 50% harder. 4.0 m blast radius, 30 reserve charges.
- **Cinder Thrower:** short-range flamethrower that sets bugs on fire. 45-round tank and 180 rounds in reserve.
- **Service Pistol:** dependable sidearm with the same damage at any range and a fast reload.
- **Courier Pistol:** faster-firing sidearm that hits harder up close but loses damage at long range.
- **Ion Blade:** melee sword, no ammo needed.
- **Blast Grenade:** thrown explosive.
- **ARS-1 (Soldier):** steady full-auto rifle, 30-round magazine, long reach.
- **SBS-2 (Scout):** close-range shotgun that sprays a wide fan of pellets, 8 shells.
- **LP3 (Scout sidearm):** energy pistol that fires crimson lasers. 8 shots, then it recharges, so it never runs out.
- **Katana (Soldier melee):** fast blade with 3.0 m reach. Every 3rd swing is a heavy overhead cut straight down that hits about 40% harder.
- **Molotov (Exterminator throwable):** bursts into flame where it lands, and the fire spreads outward. Bugs that walk through it catch fire and are slowed by 25% while they're in the flames, so they burn longer.
- **Little Beppy (Demolitionist sidearm):** throw it down and it becomes a small auto-turret that shoots the nearest bug. Each turret has 80 health. Up to 2 out at once. While it's in your hands, the ammo counter shows each turret's own ammo.
- **Log&Launcher (Demolitionist primary):** fires explosive logs that blow up on impact, 9 per magazine. A log that hits a bug directly does 50% more damage.
- **Cryothrower (Exterminator primary):** short-range frost stream. Each hit slows a bug down; from the 4th hit in a row, every hit has a 50% chance to freeze it solid, and keeping the stream on a frozen bug keeps it frozen (not the Grophnaut).
- **Cryo Bomb (Demolitionist and Exterminator throwable):** freezes every bug in a 2.5 m radius for 3 seconds. The Demolitionist carries 3, everyone else 2.
- **Zap Gun (Soldier and Exterminator sidearm):** elemental pistol whose shots can shock a bug and stun it for 1.5 seconds. Everything is on left click: a quick click fires a normal shot when you let go, and holding for 1 second fires a big charged zap blast by itself that hits every bug within 3.0 m (a ring on the floor shows the area).
- **X-Bow (Scout primary):** one explosive bolt at a time. 9 spare bolts. Right click fires a healing bolt at the ally nearest your cursor: it fully heals them, or revives them if they're down. A healing bolt uses up a normal bolt.
- **ShockBomb (Scout throwable):** carry 3. No blast. It shocks the bug nearest where it lands, then a visible lightning arc jumps from bug to bug every 0.4 s, chaining to every bug within 2.5 m of one it already hit (bugs that walk into range before the next jump get caught too). Every bug it reaches is stunned for 1.5 seconds.
- **Aegis & Shield (Soldier and Demolitionist melee):** a longer Ion Blade. Hold right click to raise a digital shield that blocks 75% of ranged damage (acid and plasma). You can't swing while it's up.
- **CP-4a (every class, sidearm):** full-auto pistol, 17 damage. 15 shots that empty fast at 7.9 shots/s, with a quick 0.71 s reload.
- **Stick-Nade (every class, throwable):** a stick grenade that sticks to the bug it hits (or the ground), then blows up 2.5 seconds after the throw. The bug it's stuck to takes 50% extra damage.
- **PAP-4 (Exterminator primary):** pump-action shotgun. Each pump fires 4 pellets of 18 damage (9 at long range) and uses 4 rounds of its 24-round magazine. Every pellet has a 10% chance to **infect** a bug (a green marker floats over it). When an infected bug dies, a **Cyworm** crawls out of it: a little worm turret with 60 health that follows you and fires lasers (30 damage, 8 m range, 3.5 shots/s) for 25 seconds. Up to 6 Cyworms per player.
- **Splinter Bomb (Demolitionist throwable):** bounces twice, then explodes for 80 damage in a 3 m radius and throws out 4 child bombs that each burst for 50 damage in a 2 m radius.
- **Slow Cooker (Demolitionist primary):** grenade launcher. Its grenades land and roll on, then explode 2.6 seconds after firing (80 damage in a 3.6 m radius). One that hits a bug before it lands explodes on the spot for 30% more damage. 7 per magazine, 3 shots/s.
- **PartyBomb (Scout and Demolitionist throwable):** a flashing, noisy disco ball. For 6.5 seconds every bug on the map (except Grophnauts) comes to dance around it instead of attacking, then it explodes for 90 damage in a 2.6 m radius. Carry 2 (Demolitionist 3).
- **Tomo-Hawks (every class, throwable):** throwing axes that fly 8 m and hit the first bug in their path for 100 damage. Everyone carries 6 (the Demolitionist's extra throwable doesn't apply to them), and 2 come back every round.
- **Da Bunka (Exterminator melee):** a giant hammer with heavy swings (56 damage). Right click jumps toward your cursor (up to 2.7 m) and slams the ground for 84 damage to every bug within 1.8 m. You can't steer once you've jumped, but nothing can hurt you while you're in the air (you're open again for a moment after landing).

Weapons with a right-click action carry the **Special** tag in the Armory and Weapon Shop (Da Bunka has it too). The PAP-4 carries **Pump Action**, **Infect** and **Companion**. Fast-firing magazine guns (KKC, ARS - 1, CP-4a) carry **Full Auto**, and the Stick-Nade carries **Sticky**.

Weapons level up to **15**. Only damage grows with level (+5% of base damage per level, +75% at level 15); range, fire rate, magazine and reload stay the same at every level. Damage numbers in the changelog up to 0.5.1 are at max level; from 0.5.2 they're base (level 0) numbers, as the Armory shows them.

### Suit Perks
Equip up to **4** perks at a time. Common and Rare perks are bought and upgraded with **samples**: Commons have 5 levels costing 6, 11, 15, 20 and 24 samples, and Rares have 3 levels. Epic and Legendary perks have one level.

Perks come in four rarities: **Common, Rare, Epic and Legendary**, shown by the colour of the perk's border. Epic perks unlock with **2 Super Samples**, then cost 12 samples to buy. **Legendary** perks show as a **?** in the tent until they're unlocked, then cost 20 Super Samples.

| Perk | Rarity | Per level |
|---|---|---|
| Toughness | Common | 5% less incoming damage |
| Regen | Common | Restore 0.5% integrity per second after 2 s without firing |
| Primary Ammo Pack | Common | +20% primary reserve ammo |
| Secondary Ammo Pack | Common | +20% secondary reserve ammo |
| Primary Extended Mag | Common | +15% primary magazine size |
| Secondary Extended Mag | Common | +15% secondary magazine size, and +15% ammo for each Little Beppy turret you deploy |
| Last Stand | Common | At 25% integrity or lower: +10% damage and move speed |
| Gunslinger | Common | +20% damage with Standard primaries and secondaries |
| Pistol Mastery | Common | +25% damage with pistols (stacks with Gunslinger) |
| Fast Hands | Common | Reload 15% faster |
| Reach | Common | +5% melee range |
| Sharing Arms | Common | +10% ammo for your companions that use it (Little Beppy, The Calvary's turret) |
| Explosive | Rare | +15% damage with every weapon tagged Explosive (3 levels: 9, 14 and 18 samples) |
| Camaraderie | Rare | +30% health for your companions: turrets, tamed bugs and Cyworms (3 levels) |
| Fast Lazers | Rare | +10% fire rate with weapons tagged Energy (3 levels) |
| Scavenger | Rare | Each bug you kill has a 10% chance to drop an ammo satchel only you can see. It lasts 20 s and gives 4% of your max ammo and 4% health per level (3 levels) |
| Slicer | Rare | +50% melee damage (3 levels) |
| Stamin Up | Rare | +20% sprint stamina (3 levels: 9, 14 and 18 samples) |
| Bigger Boom | Common | +5% blast radius for everything you own that has one: grenades, launchers, the X-Bow, the Zap Gun's charged blast |
| Hack n Slash | Common | Each melee kill gives +20% move speed and melee swing speed for 8 seconds (another melee kill restarts the timer) |
| Reuse Reduce & Recycle | Common | Every shot from your secondary has a 5% chance to give back 3% of your primary's ammo per level (the chance stays 5%) |
| Hyper Friends | Common | +5% move speed and fire rate for your companions (tamed bugs attack faster; turrets don't move) |
| Explosion Resistance | Rare | 15% less damage from explosions (3 levels) |
| Element Up | Rare | +20% elemental damage, burning and freezing included (3 levels) |
| Explosive Round | Epic | Your Standard weapons have a 10% chance per shot that hits a bug to set off an explosion: 100 damage in a 2.2 m radius. One level, 12 samples. **Unlock:** 2 Super Samples |
| Beast Tamer | Epic | Press **E** next to a Grophemite, Spitter, Tiger Grophemite or Shell Head to instantly turn it against its own kind, with +20% health and damage. Its kind ignores it until it attacks, then one bug at a time fights back. Tamed bugs stay with you between rounds until they're killed. 1 minute recharge, shown as an icon next to your name. One level, 12 samples. **Unlock:** 2 Super Samples |
| Stealth Pheromone | Epic | Each bug you kill has a 5% chance to leave a pheromone cloud only you can see (it lasts 15 s). Step into it and bugs ignore you for 6 seconds. One level, 12 samples. **Unlock:** 2 Super Samples |
| Vampirism | Epic | 7% of the damage you deal with your own weapons comes back as health. One level, 12 samples. **Unlock:** 2 Super Samples |
| The Calvary | Epic | Your resupply crate lands with an auto turret on top: 150 health, 150 ammo, 20 damage (18 past 5 m), 9 m range, 4.8 shots/s. It stays until it runs out of ammo or is destroyed. One level, 12 samples. **Unlock:** 2 Super Samples |

### The Mission
- Two maps, picked at the helipad computer:
  - **Abandoned Outpost:** the overrun Annex 06 research facility, set in a desert canyon. The yard outside has eight areas joined by roads (Landing Pad, Checkpoint, Container Yard, Fuel Depot, Motor Pool, Crew Camp, Relay Station and Solar Field), and the 12 facility rooms each have corridors, side rooms and a landmark in the middle.
  - **Bug Jungle:** rebuilt and bigger in 0.5.5 (292 m across, was 220 m). The Temple Ruins sit in the middle, ringed by 4 clearings, with 10 more on a big outer loop, among them the new Ranger Camp, Firefly Meadow and Boneyard. Every clearing has at least 3 ways out, so there are no dead ends, and the walls are smooth so you don't get stuck on them. Wide lantern-lit main trails run around the loop and from south to north; narrower side trails are shortcuts. Signposts at each trail name the clearing it leads to, and the minimap shows the trails and rivers. There are two rivers with log bridges, ponds, temple ruins, a crashed lander, a hive mound, a waterfall and a colossal root cathedral. Nobody can wade through water, but shots and spit fly right over it. The canopy fades out around your trooper so you never lose sight of the squad. Watch out for **stab plants** on trail bends, by bridges and in dead ends: thorny plants that rear back and stab anyone who gets too close. A red ring warns you just before they strike. The map has its own music.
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
- Downed teammates lie on the floor and spectate. They get back up at the end of the round if anyone is still standing.
- When the last player falls, the game doesn't pause: the bugs keep chewing on the bodies while a **Squad Down** screen plays its own music and shows everyone's stats from the Tab scoreboard, plus what you earned. Press **Enter** to head back to camp. In co-op the host confirming takes everyone back; when all friends have confirmed, a 10 second countdown starts.
- **Emotes and phrases:** hold **I** to open an 8-slot emote wheel and let go over the one you want. **Dab**, **Thumbs Up** and **Butt Shake** (bent right over, with cheek claps) are free; **Slow Clap**, **Hip Dance** and **Macarena** cost 5 Super Samples each. Emotes keep looping until you move or take damage. Shooting and throwing do nothing while you emote. Keys **5 to 9** say a phrase in a speech bubble: **Lets Go**, **Thanks**, **Whooo!**, **No** and **Yes**. Friends see both in camp and on missions.

### Enemies
Bugs don't show health numbers. Instead you can see how hurt they are: at 70% health a bug breaks a leg and starts to limp, at 50% a second leg breaks and green blood sprays out and keeps oozing, and at 20% the third leg goes and it leaves a trail of green splats. Each broken leg slows its walk (lunges and pounces stay just as fast). Grophnauts and hatchlings don't get wounds; PlunderBugs and LiteFlies only look hurt (LiteFlies get torn wings).

- **Grophemite:** the standard bug. Blue at the outpost; in Bug Jungle it wears forest camo in shades from leaf green to bark brown.
- **Hatchlings:** small and fast, they burst out of egg sacs that start growing in empty rooms from round 4.
- **Kamikazimite** (round 3+): glowing gas sac, rushes you and explodes. Kill it from range.
- **Spitter** (round 5+): purple and hornless, keeps its distance and spits acid. About 20% rarer in Bug Jungle.
- **LiteFly** (Bug Jungle only, round 8+): a green flying bug with a curled tail that fires plasma bolts from its glowing stinger. Faster and tougher than a Spitter but hits a little softer. Elemental weapons do 50% more damage to it.
- **Grophemite Shell Head** (Abandoned Outpost only, round 7+): a huge armoured head with a sharp tip. Its shell blocks 25% of damage from the front, but it takes full damage from the sides and behind. Hurt it fast and it slams its head into the ground and gets stuck for 4.4 s; the head then blocks 80% from the front, so flank it.
- **Tiger Grophemite** (round 12+): striped, with a mane and 30% more health. Cobalt blue with black stripes at the outpost, orange in Bug Jungle. It crouches and pounces from 3 to 8.5 m for a big hit. One that arrives off everyone's screen is almost invisible until it attacks. Shooting it breaks the crouch, but not a leap already in the air.
- **PlunderBug** (any round, 10% chance per round, both maps): a fat, worm-like bug that never attacks. It crawls around near the squad, and every hit knocks a sample loose. Kill it for 1 to 4 Super Samples. After 25 seconds it digs away, with a 50% chance of leaving 1 Super Sample behind. The round doesn't end until it's gone.
- **Grophnaut** (every 10th round): an armoured boss with 1,000 health at round 10, 1,270 at round 20 and 1,540 at round 30, and armour that soaks 20% of every hit. It roars, locks onto your direction and charges, trampling any trooper in its path. Sidestep to dodge; if it slams into a wall it's stunned for a moment. It explodes 1.5 seconds after it dies (watch for the pulsing red ring), so back off after the killing blow. DNA Bombs and Instant Kill don't work on it, and Cryo weapons only freeze it for 1.2 seconds. It has its own boss music that kicks in when one is close, and it always drops a power-up and 1 Super Sample.

### Power-ups
Rare drops from bugs (and every Grophnaut):
- **Double Samples:** twice the samples for 30 seconds (Super Samples aren't doubled).
- **Instant Kill:** every hit kills for 30 seconds (except the Grophnaut).
- **DNA Bomb:** wipes out every bug on the field (except the Grophnaut).
- **Max Ammo:** refills ammo and grenades for the squad.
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

- The update button is new in 0.5.7, so download 0.5.7 by hand once. Later versions can be installed from the menu.
- Copies cloned from this repository with git can use the button too, from 0.5.7.2 on. It leaves the git data alone. Afterwards git sees the updated files as local changes, so discard them (for example `git checkout -- .`) before your next `git pull`.
- A git copy on 0.5.7 or 0.5.7.1 needs one more `git pull` to reach 0.5.7.2, because those versions won't update a git folder.

### Settings
**Settings** on the main menu has everything, in four groups. Changes show right away behind the menu and are saved.

- **Display:** windowed, borderless or exclusive fullscreen, resolution, VSync, an FPS limit from 30 to 240 or unlimited, and an FPS counter. In fullscreen a lower resolution only softens the 3D world; menus and text stay sharp.
- **Graphics:** a **Quality** preset from Very low to Ultra, or set render scale, upscaling, anti-aliasing, shadows, ground plants, map lights and glow one by one. High is the default and is how the game has always looked. Lower settings can help on slower computers.
- **Audio:** master volume and music volume.
- **Game:** field of view (70 to 150%) and **Show blast radius** (off by default; draws the blast size on the aim preview).

The pause menu (Esc) keeps the quick settings: volume, fullscreen, field of view and Show blast radius.

---

## Controls / How to Play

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
3. Optionally set a starting round and add bots at the Round Select computer, and pick a map at the helipad.
4. Walk to the Deployment Buggy and press **E**.
5. Kill bugs, grab samples, open gates, and survive as long as you can.
6. When it's over, check the squad's stats and press **Enter** to bank your samples and spend them back at camp.

### Tips
- Keep moving. Bugs swarm from every side, and Spitters punish standing still.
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

## Changelog

### BETA 0.5.7.4 (December 2026)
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

### BETA 0.5.7.3 (December 2026)
Settings update.

**Settings menu**
- **Settings** on the main menu is now a full settings menu with Display, Graphics, Audio and Game groups. The pause menu keeps its quick settings as before.
- **Display:** windowed, borderless or exclusive fullscreen, resolution, VSync, FPS limit (30 to 240, or unlimited) and an FPS counter.
- **Graphics:** a Quality preset from Very low to Ultra, plus render scale, upscaling, anti-aliasing, shadows, ground plants, map lights and glow on their own. High is the default and matches how the game looked before, so nothing changes unless you change it.
- **Audio:** new music volume next to master volume.
- Changes show right away behind the menu and are saved. In fullscreen, a lower resolution only softens the 3D world, so menus and text stay sharp.

### BETA 0.5.7.2 (December 2026)
Updater update.

**Check for updates**
- Now works in a copy cloned with git too, and leaves the git data alone. Git copies on 0.5.7 or 0.5.7.1 need one last `git pull` to get here. After updating with the button, git sees the new files as local changes and `git pull` refuses until you discard them.
- Before downloading, it shows the download size and the game's size before and after, for example: "Download: 14.7 MB (2 files). Most of that replaces files you already have. Game size: 157.9 MB now, 156.6 MB after (-1.3 MB)."

### BETA 0.5.7.1 (December 2026)
A small update, and the first one to try out **Check for updates** in the main menu. Everyone in a squad needs the same 0.5.7.1 build to play together.

**Trooper Stats**
- Two new stats, per class and for all classes: **Highest round** (the highest round you've reached) and **Rounds survived** (every round you've finished). Both show up in **Compare Squad** charts too.
- They start at 0, because 0.5.7 didn't record them. Everything else you've already earned stays.

**Emotes**
- **Butt Shake** is rebuilt: the trooper bends right over, face down, and keeps the butt jiggling with a new cheek-clap sound.

### BETA 0.5.7 (December 2026)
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

### BETA 0.5.6 (December 2026)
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

### BETA 0.5.5 (December 2026)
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

### BETA 0.5.4.1 (December 2026)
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

### BETA 0.5.4 (December 2026)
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

### BETA 0.5.3.1

- **PlunderBug appearance.** A pale grey, segmented body wriggles along the ground. Four feelers sweep back from a dark grey head, with a cluster of three blue eyes on each side.
- **PlunderBug health.** 2.5× → approximately 5× an adult Grophemite’s HP for the same round (**+100%**). The game doubles the previous rounded HP total.
- **PlunderBug escape time.** 25 seconds → 20 seconds (**−20%**). The timer starts when the bug can take damage.
- **PlunderBug size.** 1.00× → 1.12× (**+12%**). The hit area grows with the model.
- **Interface.** Blue panels, gold selection markers and clearer prompts help you choose a class, set up gear and find your way from camp to your first mission.

### BETA 0.5.3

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

### BETA 0.5.2 (December 2026)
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

### BETA 0.5.1 (December 2026)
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

### BETA 0.5 (December 2026)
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
