<p align="center">
  <img src="XenoWarfare.ico" width="128" alt="Xenowarfare icon">
</p>

# Xenowarfare BETA version 0.5.7.5

**[Changelog](CHANGELOG.md)**: every update, newest first.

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
| ![Grophemite Weavers in the Bug Jungle](screenshots/screenshot-weaver.jpg) | ![A web covering the screen](screenshots/screenshot-web.jpg) |
| **Grophemite Weavers** stalk the **Bug Jungle** trails | Hit by a **web**: thick webbing blocks the edges of your screen and slows you for 4 seconds |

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
- **Molotov (Exterminator throwable):** bursts into flame where it lands, and the fire spreads outward. Bugs that walk through it catch fire and are slowed by 40% while they're in the flames, so they burn longer.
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
- **PAP-4 (Exterminator primary):** pump-action shotgun. Each pump fires 4 pellets of 18 damage (11 at long range) and uses 4 rounds of its 24-round magazine. Every pellet has a 10% chance to **infect** a bug (a green marker floats over it). When an infected bug dies, a **Cyworm** crawls out of it: a little worm turret with 60 health that follows you and fires lasers (30 damage, 8 m range, 3.5 shots/s) for 25 seconds. Up to 6 Cyworms per player.
- **Splinter Bomb (Demolitionist throwable):** bounces twice, then explodes for 80 damage in a 3 m radius and throws out 4 child bombs that each burst for 50 damage in a 2 m radius.
- **Slow Cooker (Demolitionist primary):** grenade launcher. Its grenades land and roll on, then explode 1.3 seconds after firing (82 damage in a 3.6 m radius). Its grenades follow a moving bug like the other launchers, and one that hits a bug before it lands explodes on the spot for 30% more damage. One that lands first rolls past bugs without the bonus. 7 per magazine, 3 shots/s.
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
| Hack n Slash | Common | Each melee kill gives +20% move speed and melee swing speed for 8 seconds (it doesn't stack: another melee kill restarts the 8 seconds) |
| Reuse Reduce & Recycle | Common | Every shot from your secondary has a 5% chance to give back 3% of your primary's ammo per level (the chance stays 5%) |
| Hyper Friends | Common | +5% move speed and fire rate for your companions (tamed bugs attack faster; turrets don't move) |
| Explosion Resistance | Rare | 15% less damage from explosions (3 levels) |
| Element Up | Rare | +20% elemental damage, burning and freezing included (3 levels) |
| Explosive Round | Epic | Your Standard weapons have a 10% chance per shot that hits a bug to set off an explosion: 100 damage in a 2.2 m radius. One level, 12 samples. **Unlock:** 2 Super Samples |
| Beast Tamer | Epic | Press **E** next to a Grophemite, Spitter, Weaver, Tiger Grophemite or Shell Head to instantly turn it against its own kind, with +20% health and damage. Its kind ignores it until it attacks, then one bug at a time fights back. Tamed bugs stay with you between rounds until they're killed. 1 minute recharge, shown as an icon next to your name. One level, 12 samples. **Unlock:** 2 Super Samples |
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
- **Emotes and phrases:** hold **I** to open an 8-slot emote wheel and let go over the one you want. **Dab**, **Thumbs Up** and **Butt Shake** (bent right over, with cheek claps) are free; **Slow Clap**, **Hip Dance**, **Macarena** and **Shimmy** cost 5 Super Samples each. Emotes keep looping until you move or take damage. Shooting and throwing do nothing while you emote. Keys **5 to 9** say a phrase in a speech bubble: **Lets Go**, **Thanks**, **Whooo!**, **No** and **Yes**. Friends see both in camp and on missions.

### Enemies
Bugs don't show health numbers. Instead you can see how hurt they are: at 70% health a bug breaks a leg and starts to limp, at 50% a second leg breaks and green blood sprays out and keeps oozing, and at 20% the third leg goes and it leaves a trail of green splats. Each broken leg slows its walk (lunges and pounces stay just as fast). Grophnauts and hatchlings don't get wounds; PlunderBugs and LiteFlies only look hurt (LiteFlies get torn wings).

- **Grophemite:** the standard bug. Blue at the outpost; in Bug Jungle it wears forest camo in shades from leaf green to bark brown.
- **Hatchlings:** small and fast, they burst out of egg sacs that start growing in empty rooms from round 4.
- **Kamikazimite** (round 3+): glowing gas sac, rushes you and explodes. Kill it from range.
- **Spitter** (Abandoned Outpost only, round 5+): purple and hornless, keeps its distance and spits acid.
- **Grophemite Weaver** (Bug Jungle only, round 5+): takes the Spitter's place in the jungle. A bit bigger and darker purple, with a black hourglass on its abdomen and a crest on its head. It has a Spitter's health, damage and speed but reaches further (15.5 m). It spawns with a **web** ready and shoots a new one every 16 seconds, spitting acid in between. A web does no damage, but for 4 seconds it slows the trooper it hits by 20% (walking and sprinting, bots too) and thick webbing covers the edges of your screen almost completely, leaving only the middle clear, before it fades. A raised Aegis shield blocks it.
- **LiteFly** (Bug Jungle only, round 8+): a green flying bug with a curled tail that fires plasma bolts from its glowing stinger. Faster and tougher than a Weaver but hits a little softer. Elemental weapons do 50% more damage to it.
- **Grophemite Shell Head** (Abandoned Outpost only, round 7+): a huge armoured head with a sharp tip. Its shell blocks 25% of damage from the front, but it takes full damage from the sides and behind. Hurt it fast and it slams its head into the ground and gets stuck for 4.4 s; the head then blocks 80% from the front, so flank it.
- **Tiger Grophemite** (round 12+): striped, with a mane and 30% more health. Cobalt blue with black stripes at the outpost, orange in Bug Jungle. It crouches and pounces from 3 to 8.5 m for a big hit. One that arrives off everyone's screen is almost invisible until it attacks. Shooting it breaks the crouch, but not a leap already in the air.
- **PlunderBug** (any round, 10% chance per round, both maps): a fat, worm-like bug that never attacks. It crawls around near the squad, and every hit knocks a sample loose. Kill it for 1 to 4 Super Samples. After 25 seconds it digs away, with a 50% chance of leaving 1 Super Sample behind. The round doesn't end until it's gone.
- **Grophnaut** (every 10th round): an armoured boss with 1,150 health at round 10, 1,420 at round 20 and 1,690 at round 30, and armour that soaks 20% of every hit. It roars, locks onto your direction and charges, trampling any trooper in its path. Sidestep to dodge; if it slams into a wall it's stunned for a moment. It explodes 1.5 seconds after it dies (watch for the pulsing red ring), so back off after the killing blow. DNA Bombs and Instant Kill don't work on it, and Cryo weapons only freeze it for 1.2 seconds. It has its own boss music that kicks in when one is close, and it always drops a power-up and 1 Super Sample.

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
3. Optionally set a starting round and add bots at the Round Select computer, and pick a map at the helipad.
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

## Changelog
Every update and balance change is on its own page: **[CHANGELOG.md](CHANGELOG.md)**.
