# Bright Nights changelog: 2026-11-28 ~ 2026-12-05

## Nov 29

### [Restored the up ramp on the first underground level of the anthill](https://github.com/cataclysmbn/Cataclysm-BN/pull/11067)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/3f393b3a9d714404dc6b11dc736bea5e03b3b1a33b3d2b91f1fb3b67f9a9ae68.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/7a9d4c2b55934697bb065a7fc6639670c7bf9bada332b3be8caecd4ab5f7be15.webp)

Fixed a bug where no up ramp spawned on the first underground level below the anthill entrance, so you got trapped

- You can now use the ramp on the first underground level to go back up to the surface
- Anthills in existing saves also get the ramp

### [Fixed a crash when you use Craft as last time after you load a save](https://github.com/cataclysmbn/Cataclysm-BN/pull/11077)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/9f6a7a9f1dd01e578782820bedc6f3708ad2097605f3ad09769596ad6246744b.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/41e41c2a198c07ebaa3abfa286d19d81babe311d1a477a2a4d3f05c1750acc3f.webp)

Fixed a crash when you used Craft as last time after you loaded a save without a game restart, or after you died and started a new character

The game does not crash now. It only shows the message "Craft something first"

- It also works correctly after you control an NPC

### [You can now see past broken vehicle panels](https://github.com/cataclysmbn/Cataclysm-BN/pull/11072)

![After a sledge hammer breaks the panel: before (left) stays dark, after (right) shows the box behind it](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/a5fe5c499847f98d3a61283f69b6a4f4788dd52c8a9dfee1a9d655bc3cfc7cd5.webp)

Fixed a bug where you could not see past a tile after the opaque vehicle panel on it broke

- You can see past it immediately, if you break it or a monster pushes or breaks it

### [Added mycus juice](https://github.com/cataclysmbn/Cataclysm-BN/pull/11019)

Added mycus juice, a drink made from mycus fruit, and its recipe

It quenches more thirst than mycus fruit but gives fewer calories and vitamins. It is a non-alcoholic drink to use instead of marloss wine

### [On Windows, the game launches directly with a Korean world name](https://github.com/cataclysmbn/Cataclysm-BN/pull/11076)

The Windows executable now uses UTF-8, so the game launches correctly when you give a non-English world name, such as Korean, to the --world option. It also supports long file paths and high-DPI screens

## Nov 30

### [You can lure animals with food](https://github.com/cataclysmbn/Cataclysm-BN/pull/10859)

You can use food on the ground to lure animals that are hard to catch, such as ducks and deer

If an animal is not scared or hostile, it goes to a tile with food it likes and eats for 1 minute. Flying animals land to eat

- Each animal eats different food (vegetables, meat, nuts, etc.)
- While it eats, it gets Dodge -3. When it finishes, it becomes Well Fed and stops looking for food
- Animals that you tame with feed come to eat feed
- Pets that you already tamed do not pick up food from the ground
- Animals cannot find food on furniture they cannot stand on, inside sealed furniture such as farm crops, or inside storage furniture that is not adjacent

### [Added Collective Center, a Marloss Evangelists base](https://github.com/cataclysmbn/Cataclysm-BN/pull/11011)

Added Collective Center, a special location where 5 Marloss Evangelists NPCs live

- It has a library, fridges, a fungal spire room, and other rooms
- Marloss bushes grow in the fungal spire room, and their fruit grows back
- The library has fewer books than the original DDA version, and the fridges have a lower chance to hold normal food
- It does not spawn when the No Fungal Monsters mod is on

### [Time skip continues when NPCs help with activities (up to 34x faster)](https://github.com/cataclysmbn/Cataclysm-BN/pull/11087)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/1689d46ccb4cf864cb16d53d201851e8655440a2cdd33f7459717b92dea6bf1b.webp)

Activities that NPCs help with, such as mining with a companion, now also skip time

Processing time per turn for 60 minutes of mining with an NPC (7.26ms -> 0.21ms)

- Fixed a bug where you waited much longer than your pet played when you played with it (8100 turns of waiting for 162 turns of play)
- In the performance options, the default time-skip monster LOD level is now 1 instead of 0, as the description says. The maximum is 2

### [Fixed Skill training speed resetting each time you load a world](https://github.com/cataclysmbn/Cataclysm-BN/pull/11078)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/8ab8bdebec022c13c9bc4f41e216a2c168b200840e5b380ffe4df1ad49de6783.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/d8209c360dd55560b11769851d99bb8c1626258145c6f26840b2ffc0c0ff299b.webp)

Fixed a bug where Skill training speed went back to 1.00 when you loaded a world, even if you set it to 100

- The value you set now stays when you load a world
- In worlds with the Skills Through Kills mod, the value from the mod (0.00) shows in gray. If you try to change it, a popup appears and blocks the change
- Before, it showed 1.00 and you could change it, but the change did not apply

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/8b99e8cb59064f3c5697e599e7aa516583b676598d3d297e5a5603ce11e91b75.webp)

![Options menu: before, 1.00 can be changed; after, 0.00 shows in gray](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/7d79cfe481292626bfad4d7c6350bedeb91a19eb3ddcfd61ca67583ea19abab1.webp)

### [Long activities now use dusk and dawn light levels](https://github.com/cataclysmbn/Cataclysm-BN/pull/11093)

Fixed a bug where long activities that skip time kept the light level from when they started

Progress at 10:25 PM when you mine from 9:00 PM (70.1% -> 54.4%). Mining gets slower as it gets darker

- Fixed mining that started at dusk going at full speed in the dark
- Fixed mining speed staying the same after your torch went out
- Fixed sleep continuing at dawn without "It's too bright to sleep."

### [Added a recipe to make tallow from bones](https://github.com/cataclysmbn/Cataclysm-BN/pull/11096)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/698747eddf9bed1f9c756975e17d30d668779a35c8cf4ea13f114852b969c31e.webp)

Added a recipe to boil bone to get tallow

Tallow made from bone with 0 calories still has its usual calories. Tallow calories in existing saves do not change

### [Added overmap tiles for solar farm, oil rig, and lumbermill](https://github.com/cataclysmbn/Cataclysm-BN/pull/11091)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/13de2b974926d2da8bb96e6cb36f664ce5517f13e2cdc5b8ea1d3fd68fa12f9c.webp)

Added sprites for solar farm, oil rig, and lumbermill, which showed as ASCII characters on the tileset overmap

### [Less lag while you move items, craft, and read](https://github.com/cataclysmbn/Cataclysm-BN/pull/11085)

Fixed sounds from past turns not clearing during time skip, so monsters heard the same sound again each turn. The player can still hear sounds such as crashes behind walls

### [Fixed extra time passing in newly loaded areas during time skip](https://github.com/cataclysmbn/Cataclysm-BN/pull/11084)

Fixed a bug where, if a rift teleported you while you waited and the map changed, fields such as smoke, lit torches, grenade fuses, and rotting food in the newly loaded area got extra time for the period before they loaded

- Before, up to 5 extra minutes passed for each teleport. Now time counts only from when the area loads

## Dec 1

### [Fixed autodrive stopping or slowing down for no reason](https://github.com/cataclysmbn/Cataclysm-BN/pull/11099)

Fixed a bug where autodrive in large vehicles, such as RVs and buses, kept stopping because it said something was in front or it could not see the road

- Fixed tiles that the vehicle just left being treated as obstacles
- Autodrive does not slow down for tiles that opaque panels hide if your own vehicle is on those tiles

### [Added a Map extras spawn frequency option](https://github.com/cataclysmbn/Cataclysm-BN/pull/11092)

Added a Map extras spawn frequency multiplier to the world options

- Decrease it if Map extras seem too good. Increase it if you want to see more
- Map extras that always spawn, such as subways, are not affected

### [Fixed UPS power not draining when you craft with a UPS-modded forge on the ground](https://github.com/cataclysmbn/Cataclysm-BN/pull/11029)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/b988361d86843e569ba3c834a3fdbec3308fe8083ccc54ae673f551dc73c7fd1.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/89d19a8c767c2822dcbb733d9464df79c352beabd74ce005b98ad18e74b32c0f.webp)

Fixed a bug where the UPS stayed at 1000 when you put a UPS-modded forge on the ground and crafted while you carried a UPS

Now when you craft a STANAG 20-round magazine, the UPS correctly drains from 1000 to 800

- Power is used in this order: inventory, nearby, UPS (on the ground, in containers, in vehicle cargo)

### [Fixed character templates taking quest progress from another world](https://github.com/cataclysmbn/Cataclysm-BN/pull/11094)

Fixed a bug where, if you started a new world with a template saved after you completed 2 Hub 01 quests, the intercom gave no jobs because it said you refused before. Only dialogue and quest progress are cleared. Everything else stays

### [Long pointy stick can attack through chain link fences](https://github.com/cataclysmbn/Cataclysm-BN/pull/11100)

Like other spears, the long pointy stick can now stab enemies through chain link fences

## Dec 2

### [Safe cracking, pit filling, and item sorting up to 10x faster](https://github.com/cataclysmbn/Cataclysm-BN/pull/11086)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/2ac6b1da6e864061360748808bc8a851df27bff6699203b37c2c7191e568c760.webp)

Time skip now also applies to safe cracking, pit filling, and zone item sorting

Processing time per turn: safe cracking (0.44ms -> 0.043ms), item sorting (0.69ms -> 0.063ms)

- Fixed 1 minute of safe cracking taking several seconds of real time
- Zone activities such as tree chopping also skip time immediately after the work is passed on
- Stamina recovers each turn during time skip too

### [Auto-travel route shows on the Location panel map and Pixel minimap](https://github.com/cataclysmbn/Cataclysm-BN/pull/11102)

![Tiles version: the route shows as a blue line on the Pixel minimap and disappears when you arrive](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/58acce723589582ca842830a8eb497694d01140ee094952c19ee635eb669dcdf.webp)

The auto-travel route, which showed only on the overmap before, now also shows on the sidebar map

- On the Location panel map, it shows as a blue ! like on the overmap
- Routes on the level above show as ^, and routes on the level below show as v
- On the Pixel minimap in the tiles version, it shows as a blue line

![Curses version: blue ! route on the Location panel map](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/5dcb57a3d7ee2f454dfc571f2064fdcf6e8a68cda8a59338b20550941eae0096.webp)

### [Added more small room types to the central lab](https://github.com/cataclysmbn/Cataclysm-BN/pull/11111)

![4x4 examination room](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/59eca6fd34841bb50018e0ca4cc7b25c9e430afa76c749384040ed2e84a9f994.webp)

More types of small rooms now appear in the central lab

- 7x7 rooms: a generator room that can have electrical anomalies, a containment room with a random dimensional monster, and a broken room with dimensional fatigue in the center
- 14x14 rooms: a factory room with conveyor belts, an area that combines barracks and an armory, and small cells that hold mutants, cyborgs, and zombies weaker than bosses
- Dissection rooms can have remains left from dissection. Added a corpse disposal room
- Suicide corpses in bunker basements hold more types of pistols, and the corpses wear clothes
- Fixed locker placement errors in small barracks

### [Aftershock: you can disassemble broken robots](https://github.com/cataclysmbn/Cataclysm-BN/pull/11103)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/32061bd0c02dd3a786912cf6124cec8ce3c885da6e66fdb1f5a7157042a10bcd.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/915c81fe9057c20eec7f0b7a801f09d381bbdf5325a6a962a7f60d8436af6d4f.webp)

Fixed broken robots that you dragged home in the Aftershock mod not showing in the Disassemble item menu

You can disassemble 26 types of robots, such as the utility robot, military robot, and skitterbot, to get parts

### [Fixed "invalid vector subscript" showing instead of the enchantment description](https://github.com/cataclysmbn/Cataclysm-BN/pull/11110)

Fixed a bug where an error message showed instead of the electric protection enchantment description when you examined Dragon Slayer, a C.R.I.T mod weapon. The effect on electric damage you take now shows correctly

### [macOS downloads merged into 1 file per version](https://github.com/cataclysmbn/Cataclysm-BN/pull/11122)

For macOS, you do not need to select from 4 combinations of curses/tiles and Intel/Apple Silicon. Download 1 DMG for curses or tiles that supports both. The files also upload with the old names, so launchers continue to work

## Dec 3

### [Wind turbine power output changes with wind speed](https://github.com/cataclysmbn/Cataclysm-BN/pull/11106)

![Power output in a Gale](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/10cf07838028c2dec073faa108eced3e559bfcb4bc2e5a7b7cddd85f91668c4c.webp)

Wind turbines and wind farm rotors built as furniture now make more power in stronger wind, like vehicle parts

Wind farm rotors cannot be moved, but their power output is very large

- Fixed sidebar wind speed doubling or halving every 5 minutes, even when you stood still
- Wind speed comes from the world seed and the time period, so it does not change within the same time period

![Power output in a Strong Gale](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/a6a838e06a272de52ee1f0dd4e31853634867e00bde035243d0076e6363cf6db.webp)

![Power output in a Hurricane](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/e5fb0022afdb8ab0429f40b7611f1e84e3ac93092196de1d7a01aa33707801af.webp)

### [Fixed 10 bugs with items, missions, and monsters](https://github.com/cataclysmbn/Cataclysm-BN/pull/11137)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/32341289e50a24c646f5277233bae07044a49333a01988cfc3e0912ac01db926.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/f9833191193f69c49b32ce2aba00b2dd4935b377f294bfc680e26afc1d8e5b57.webp)

Fixed many small old bugs at the same time

- A worn scuba tank turns off when it is empty and does not disappear
- Fixed deployable items such as the folding chair staying as items after you deployed them. You cannot deploy a kiln that has contents
- The Jittery description now shows the Strength penalty
- Thompson submachine gun weight is 4.9kg. Added a description of its use by the WWII Allies
- You can use C.R.I.T CQB with all Knives
- The nanofabricator template can make magazines for the RM11B scout rifle, 8x40mm ammo, and hydrogen canisters
- Lab mission computers spawn inside the lab, not on the surface
- Basement gym benches have a 30% chance to spawn a martial arts book
- Guns that do not need lubrication do not become Unlubricated after cleaning
- 22 final-evolution monsters do not evolve anymore

### [Warning before skill checks with a 0% chance of success](https://github.com/cataclysmbn/Cataclysm-BN/pull/11009)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/6125685a1b65dda1c838592de11798f6e09ae2b832984162b99b27b13023accc.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/6013d0686e64fc8c55777dd47ae117acb5089f20bc90a3ab758e7b82361e0e38.webp)

Fixed Hotwire with Mechanics 0 always failing with no notice

On vehicles where the security system or alarm does not work, the attempt is now blocked and a message shows

- Hacking, taking control of robots, decrypting memory cards, and fish traps also warn you first if you cannot succeed
- You can ignore the warning and try anyway to get a small amount of experience
- For vehicle hacking, the warning replaces the old confirmation window. If you decline, it still uses 1 second and 1 charge

### [Fixed charging battery tools with chargers, hand-crank chargers, and artifacts](https://github.com/cataclysmbn/Cataclysm-BN/pull/11058)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/615605eab07155aeaef2d55c9eb7b05f75f310b924ee4c2429d50d55bca1bb0a.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/69676bef68445f084b890e2b3312dfee7356320d77ce994f9897bc60ee6df659.webp)

Recharging stations, vehicle chargers, hand-crank chargers, and ARTIFACTS now charge the battery in the tool, not the tool itself

- Battery tools from mods also charge correctly
- Charge that low vehicle battery power could not supply is subtracted from the charged amount

### [Fixed smoke and electric discharges not disappearing in Pocket Dimensions](https://github.com/cataclysmbn/Cataclysm-BN/pull/11045)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/4debaaf220dd02b48f47f875023d59f3f62be565f8de5e57a31cd944b3ef5d74.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/1ea62c458b5aef41ac8ac4048d9273b58d88c000846b155e9c0b89bf4aa05dd7.webp)

Fixed electric zombie discharges and smoke staying for hours in a Pocket Dimension until you loaded it again

- The Pocket Dimension that the player is in is always simulated
- If you set Pocket Dimension Simulation to Off, only the Pocket Dimensions that you left stop

### [Walking with the sidebar on is 1.21x faster](https://github.com/cataclysmbn/Cataclysm-BN/pull/11074)

![150 steps of walking, left is before, right is after](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/3811f8efe85aebdd5ff4431d604a44d2c5406ae4a95cada0f478196cd0525536.webp)

The SDL GPU renderer does not redraw the full sidebar each time. It draws only the cells that changed. 150 steps of walking (1.636s -> 1.353s)

### [Sound plays in curses downloads](https://github.com/cataclysmbn/Cataclysm-BN/pull/11133)

Linux and macOS curses downloads now include SDL3_mixer, so sound plays. Soundpacks are not included

## Dec 4

### [Added buoys above underwater lake locations, and a freshwater research station with an underwater lab](https://github.com/cataclysmbn/Cataclysm-BN/pull/11150)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/8b2f2d93aedd7d5d26df61f9b7814a08f55b5a0b286f3987a16db0a97341f2a4.webp)

You can now find signs on the water surface of locations hidden under lakes

- Added navigation buoy, a small buoy vehicle with lights, batteries, and foldable solar panels
- Buoys appear above sunken cargo ships with a 50% chance per tile and above underwater labs with a 100% chance. Trash islands can also appear above cargo ships
- Sometimes a buoy appears on a lake with nothing below it
- Added a freshwater research station variant with an attached underwater lab (25% chance, 1 per region)
- Added a lower gun deck to wooden shipwrecks
- Fixed boats spawning overlapped in incorrect positions at small docks, and lake shore docks not spawning

### [Buffed the incandescent husk](https://github.com/cataclysmbn/Cataclysm-BN/pull/11142)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/a7b3d732f4cf8f909bfdc6509e308ef536558aba79580c6dbf781fab06961451.webp)

The incandescent husk was easy to kill if you had electric immunity. It is now stronger

- Base bash damage (1d2 -> 4d3), Dodge 4
- Chance to shock attackers back with electricity (75% -> 100%)
- Added bite, grab, and scratch special attacks
- It opens doors, breaks walls in groups, pushes other monsters, and selects targets to attack

### [Wind speed unit changed to km/h](https://github.com/cataclysmbn/Cataclysm-BN/pull/11119)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/59a20f64b2b76acfff82b753a4e4e4640fb6e934648e587dd92db46c94cba1a3.webp)

Wind speed is now calculated and shown in km/h, not mph

- A 20km/h wind now shows as Moderate Breeze, not Gentle Breeze
- Other values change by less than 1%

### [Fixed dark skylight rooms with CPU lighting, and sight through vehicle wall gaps](https://github.com/cataclysmbn/Cataclysm-BN/pull/11147)

![Inside a van: before, the grass outside shows through gaps at the wall corners; after, only the van shows](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/36db4c5fccdaf36e8461b549f7ec0b464dea719c0b5e44fa007ef621a87f6d82.webp)

Fixed the rest of a room staying dark at midday, even when you stood under a skylight, if lighting was set to CPU compute or there was no GPU

- Light from a lamp behind a wall does not leak past the end of the wall
- Fixed GPU lighting in a van turned 45 degrees: you could see outside through wall gaps from inside, and see the van floor from outside

![Next to a van: before, the cargo floor shows through gaps at the corners](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/88bfa0f6b82d6ddb0b95c0fbf1f4cdbe9a22722bdbbf9f87691ff2e5c247c0b8.webp)

### [You can turn UPS charging on and off on an electrohack with a UPS battery conversion mod](https://github.com/cataclysmbn/Cataclysm-BN/pull/10214)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/57baa7678ceb2ee499573013de2c821de5b5ff07c84f6da657eea1d3d4c77e2d.webp)

Fixed a bug where you could not turn UPS charging on or off after you installed a UPS battery conversion mod on a tool with no use menu, such as the electrohack

### [Fixed fields disappearing 2x faster on tiles where 2 field types overlapped](https://github.com/cataclysmbn/Cataclysm-BN/pull/11149)

Fixed blood on an outdoor tile washing away 2x faster in rain or during long crafts after smoke moved over the tile

## Dec 5

### [Monsters follow distant sounds all the way](https://github.com/cataclysmbn/Cataclysm-BN/pull/11164)

Fixed zombies stopping after about 12 steps when you used a car horn 40 tiles away

- The farther the sound, the longer they follow it, so they get to where the sound came from
- They change direction only when a sound is louder than the sound they follow now

---

This changelog was generated automatically by AI (claude-opus-5-5).
