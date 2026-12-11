# Bright Nights changelog: 2026-12-05 ~ 2026-12-12

## Dec 5

### [Fix crash when you use a lockpick on a tile that cannot be lockpicked](https://github.com/cataclysmbn/Cataclysm-BN/pull/11169)

The game crashed when you selected a tile with no lock as the lockpick target. This is fixed. The bionic lockpick and lockpicks used from the inventory menu both work correctly now.

## Dec 6

### [Fix more than 100 stomachs from one human corpse](https://github.com/cataclysmbn/Cataclysm-BN/pull/11172)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/0e2a4358c5ca34a14cb8a849c0d0f8d19dda7119755300e9fb25f0f76de91907.webp)

Butchering a human corpse gave tens to hundreds of human stomachs. This is fixed.

The stomach ratio to corpse weight is now at a real adult level (0.1 -> 0.002). With Survival 10, Dexterity 20, and a hunting knife, the yield goes from 106/156 to 3/4.

- Applies to all 12 human butchery results
- Full butchery of a feral human corpse gives 1-3 human stomachs

### [Add houseboats and a Bandit island to lakes](https://github.com/cataclysmbn/Cataclysm-BN/pull/11178)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/5506baa3d3ee70d49591fb34c2e23dc6f7a85c950cb48b548d99493d5317b2bf.webp)

New locations: houseboats attached to lakeside docks, and an island that Bandits made into a fortress.

Houseboats come in 2 types: a converted barge and a moored boat. On the Bandit island, you will get shot.

- Island layout: dock with boat spawns, boathouse, cabin used for cannibalism, makeshift airstrip, small smokehouse, Bandit fortress
- Police boats often spawn at the island dock. Civilian helicopters spawn on the airstrip, and 2 types of small military helicopters spawn at a low chance
- Pond Scum scenario gets dock and houseboat start locations

| Island view 1 | Island view 2 |
| --- | --- |
| ![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/2041edf2782d243fa5a8c7d1abdba727929719d66b9f138ffcec00c52e3d587c.webp) | ![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/cfef57a76241825f693e09ab0034afe7b453ace5c4a6cb0186a11b40c3f6f6e9.webp) |

### [Fix 9 small bugs with pets, mechs, and more](https://github.com/cataclysmbn/Cataclysm-BN/pull/11179)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/14d1aa5c3eea2337edea4ab7c98bc0643cfc7aed237256fdb3bd27dcb22857ac.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/6181da5d6ca74841a920116d80cf2024a118bd035f2f94ba58986340db4a7c20.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/29365c633eb7000b576090975b97aec03763d82e9d7184443798171936c437ee.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/d370edf7a96abfcec30518353daaff2b12b012e695524ddb795a8975c21eac06.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/a7fe903432b49de8be3b7067080cfe84dc00ac5c44119bff13210a59eb8e78d2.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/c1d00cf0c2cc937ed6b35c35c9d0fccfb760fa00726986575f4938c2631c32fb.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/a6c93f4f9dad1f3d6ad09a17f50b30b53cde90571a0d90c991bc8a9ba6b968cd.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/8dcac5dd46e61d3312be39846d5e41af78a1202858797038dc7ba0724793dcb0.webp)

9 old bugs are fixed at once.

- No error window when autosave occurs during lockpicking
- Healing from negative damage effects does not go above max HP
- The relentless hulk sees the player at the edge of the Reality Bubble
- When a pet breaks its leash and gets free, the leash is also removed
- Random NPCs do not spawn on lakes or rivers
- After you complete a find-the-dog mission, the mission does not change to failed if that dog dies
- No error when a mech in a pit ejects its pilot
- When the pilot teleports away, the mech drops its weapon
- Moving into a friendly sewer gator swaps places with it instead of attacking it

### [Fix roof layouts of many buildings](https://github.com/cataclysmbn/Cataclysm-BN/pull/11175)

Roof layouts of dozens of buildings are corrected, including the bus station, evac shelter, church, bookstore, restaurant, police station, and abandoned warehouse.

Buildings are now split into those that must use the default rooftop structure list and those that must not, so wrong objects do not appear on roofs.

- Fix missing or misplaced restaurant rain gutters
- Remove unnecessary roof tiles left on the roadside foodcart roof
- Fix misplaced roof structures on 2 abandoned warehouse roof types
- Solar equipment that was added to all roofs is removed again, and is only on evac shelter and irradiation plant roofs

### [Remove Rabbit Fur and Rabbit Tail mutations from the Beast category](https://github.com/cataclysmbn/Cataclysm-BN/pull/11177)

Rabbit Fur and Rabbit Tail are removed from the Beast mutation list. They conflicted with Fluffy Tail and Furry, which are already in the Beast category, and only overlapped with them.

### [Fix number 3 at the end of enchantment effect descriptions](https://github.com/cataclysmbn/Cataclysm-BN/pull/11181)

Enchantment descriptions that scale with a stat had an extra 3 at the end, for example "Affected by current strength level3". This is fixed.

## Dec 7

### [Ally NPCs climb airship rope ladders](https://github.com/cataclysmbn/Cataclysm-BN/pull/11185)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/c27f3e4d8366094fd393e6d8fa864a245c9e088f757293998d653cb8a50f7e90.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/1b751b59a31dbeae9473323f3d90c3eebf1d22fb0c912d3d0cc2ed733db88017.webp)

Allies could not climb airship rope ladders and only boarded through the door after landing. This is fixed.

When the airship floats 2 floors high, allies on the ground climb the rope ladder to the deck. They also use the rope ladder to go down.

### [Filthy Clothing mod is included by default in experimental](https://github.com/cataclysmbn/Cataclysm-BN/pull/11204)

The filthy clothing option, which was removed from the base game, comes back as the Filthy Clothing mod and is included by default in experimental.

New features for the mod are also added. Item properties can carry over to disassembly results, and items can be blocked from use as crafting components.

### [Fix error window when you drink from a Shopping Cart](https://github.com/cataclysmbn/Cataclysm-BN/pull/11196)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/3f49c805207753b07f83c2550d4b724e246db4080c7a15445fc8625ab18f367e.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/2011542b3033578340d2a37a90b9df8e1d604a508eb6489eb31142b565f5f19e.webp)

Drinking a soda can in place from vehicle cargo, such as a Shopping Cart, showed an error window. This is fixed. Food from a vehicle fridge also reads the fridge temperature correctly.

### [Buoys spawn with their lights on](https://github.com/cataclysmbn/Cataclysm-BN/pull/11199)

A new setting keeps vehicle lights always on, and buoys on water now spawn with their lights on.

## Dec 8

### [Tab targets enemies 2 or more floors higher](https://github.com/cataclysmbn/Cataclysm-BN/pull/11209)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/c1379ff20e5060abe95937462438bf9a128bc0ff8ac1d4ffd36a3d8985b8f868.webp)

A feral human on a high roof could be hit with manual aim but did not appear in the Tab target list. This is fixed.

Targets 2 or more floors away are now in the Tab list if no floor blocks the path. Example: when you shoot from the road next to a 2-story building, the target count goes from 1 to 2.

- Reach weapon attacks and monster pulls also check for a floor between in the same way

### [Fix one salvage result dropping damaged](https://github.com/cataclysmbn/Cataclysm-BN/pull/11207)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/57e369e70da27e69b23be4c39b2ba355a5b0e2509a09e598fd6dea317ab9e7e9.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/5f23e6e0bae4845e2bf88cb7369a46e8b4917dd4e47cca9ceca57a769801f4ab.webp)

When you salvaged an undamaged item, one result dropped on the ground damaged. This is fixed.

Example: salvaging a longsword fake said only 3 were salvaged, and 1 damaged ingot dropped on the ground. Now you get all ingots undamaged.

- Items blocked from use as crafting components are not used in crafting, even if they are stackable items, guns, or batteries

### [Read menu sorts books of the same skill by level](https://github.com/cataclysmbn/Cataclysm-BN/pull/10436)

In the read menu (R), books of the same skill were mixed by chapter time. They are now sorted from lowest book level.

Example: for First Aid, the order is First Aid Kit Instruction Booklet (1) -> Pocket Guide to First Aid (2) -> The Big Book of First Aid (3).

### [Fix hundreds of arrows in survivor camps and near-empty chemical gas tanks](https://github.com/cataclysmbn/Cataclysm-BN/pull/11215)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/b358257606f80d6260124a53088cc716d64a1ba655869f2682e5884fc31f2c77.webp)

Makeshift arrows in survivor camps spawned in 10-30 bundles, for hundreds of arrows. They now spawn as 10-30 arrows. Pressurized chemical gas tanks in the science item group always spawned at 1/800. This is also fixed.

### [Fix road connection direction of the survivor scrap yard](https://github.com/cataclysmbn/Cataclysm-BN/pull/11216)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/8dfaee2bfe854ae5ada3474118d270df6c57aff2d40ff32f7b9fa18de01f7880.webp)

The road connected to the west wall. It now connects to the north, where the real entrance is.

## Dec 9

### [New Zone manager lets you select many categories at once](https://github.com/cataclysmbn/Cataclysm-BN/pull/10798)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/f34eeebd3bdf465fda20cfb078916d964cc9fee902f55ad0293e56bf2dd2d060.webp)

You can assign many item categories to one loot zone with a checklist.

Before, you had to make 6 separate tool zones in each new game. Now you can turn on a full group or select items one by one in one zone.

- The categories, filters, and rules of the selected zone show below the list, so long names do not break across lines
- Typed text filters and old special zones still work
- The new Zone manager is on by default in Interface settings. If you turn it off, you go back to the old zone selection window, and your saved zones and sorting stay the same

![Setting to turn the new Zone manager on/off](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/b51074d7eca45932b9f002bc3ee037389f1d6f7d2cb6cda6b94a2c5088bce800.webp)

### [Felt patch crafting accepts detergent and more, with fewer components and less time](https://github.com/cataclysmbn/Cataclysm-BN/pull/11239)

The recipe for one felt patch from wool staple used 5 soap. This is fixed.

Instead of 5 soap, you use 1 charge of soap, soap flakes, detergent, or similar. Water (3 -> 1), craft time (15 min -> 5 min)

- The soapy water recipe uses the same soap substitute list

### [Fix No Feral Humans and No Wasps mods not blocking new monsters](https://github.com/cataclysmbn/Cataclysm-BN/pull/11241)

With the two mods on, new feral human variants, the giant acidic wasp queen, and others still spawned. This is fixed.

The mods now block monsters by category, not by individual monster ID. Of 60 feral human, wasp, and dermatik types, 26 got through before; now 0 get through.

- No Feral Humans also blocks the mad humans from the Arcana_BN mod

### [Automatic change to CPU compute when the GPU cannot use shaders](https://github.com/cataclysmbn/Cataclysm-BN/pull/11240)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/f403ab6aac69ac9e69e55e45956cb770f6f0b15e9c08e966f0de8c777bb00fe8.webp)

With Compute Acceleration set to auto, loading a save on a GPU that cannot use shaders showed an error screen. This is fixed. Now auto changes to CPU compute, and the gpu setting uses the GPU as before.

### [Paintable walls accept retractable doors](https://github.com/cataclysmbn/Cataclysm-BN/pull/11229)

Paintable walls are now valid walls for retractable doors, such as gates and garage doors.

## Dec 10

### [Sort out my loot moves items to zones on other floors](https://github.com/cataclysmbn/Cataclysm-BN/pull/11186)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/061ba57943faacbdf0b05c246eaece283d26b0f35262f88eab3887495e785e2b.webp)

Zone activities > Sort out my loot now carries items to zones on floors above and below.

Example: items in an unsorted zone on floor 6 are moved to category zones on floors 0, 1, and 2.

### [Flying vehicle autodrive works over open air again](https://github.com/cataclysmbn/Cataclysm-BN/pull/11257)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/240f9156d40abe6c2278bfd0c6150ec6c4ac4a147d23ccea8f11c48dfd150217.webp)

Autodrive on flying vehicles, such as helicopters, stopped at speed 0. This is fixed.

The last patch made all open air tiles count as visible traps, so autodrive saw open air as a blocked path. Now flying vehicles fly over open air and only stop in front of walls at the same height.

- Normal vehicles still stop in front of known bear traps, pits, open air, walls, deep water, and tables

### [Fix Precise Shot not firing at empty ground, heat signatures, or dead targets](https://github.com/cataclysmbn/Cataclysm-BN/pull/11255)

3 cases where Precise Shot did not fire are fixed.

Pressing p twice at empty ground or at a heat signature seen at night did not fire; now it fires. If the target dies or goes out of sight during aim, you do not fire, and the cursor moves to the nearest enemy.

| Target | Before | After |
| --- | --- | --- |
| Empty ground | ![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/ef0eff24e9889634f73c685d28115107eed1e0a314738a1e7c704817fb2604a8.webp) | ![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/f3e1938718bfaca40f7388f8aa7b7fbdfdac13443bfa4be258194aac7439a142.webp) |
| Heat signature 8 tiles away at midnight | ![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/4b0b9dbcb4318e595938605ef856198e66ff8cc59e4a7a953488e15115049ec9.webp) | ![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/94ff49b86e22e7806b7cdecadc81ac7e670250c04ae2889c25094970c138f62d.webp) |
| Target dies during aim | ![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/5641a3b0a66a8b21a20a0784ac9474351661bfeb551c783382c0295de38f4a98.webp) | ![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/4dbeb89547de2eca49aad58ebb5afc12990b120dbca49aa984abc6d538ebe472.webp) |

### [Dynamic Characters mod shows prone sprite](https://github.com/cataclysmbn/Cataclysm-BN/pull/11256)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/207af497d280a8b7952291ab401c0f49366f952e7c84f28a89243b86da16d37e.webp)

In the Dynamic Characters mod, a prone character showed as standing. Now it shows lying down, the same as when knocked down.

### [Vehicle drop parts can drop monsters such as manhacks](https://github.com/cataclysmbn/Cataclysm-BN/pull/7829)

Items that deploy as monsters when used, such as manhacks, now appear as monsters on the ground when dropped from a vehicle drop part.

## Dec 11

### [Deleting a dimension reduces save size](https://github.com/cataclysmbn/Cataclysm-BN/pull/11261)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/a9cd00105ac760c03d2b0280ee3773ec361e8f93cd820a5daf489c151b3ae5c5.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/60907dd67eee4c59a98b53b919dd3a40450e38a6a1a01b35fd0f74a2d179556b.webp)

When you made and deleted dimensions many times, as with Sky Island, the space of deleted dimensions stayed and the save kept growing. This is fixed.

Deleting a dimension now frees the space at once, and old saves are compacted one time when the world loads. After 4 trips, map files go from about 6.5MB -> 0.68MB (-90%).

### [Fix glowsticks not using charge while you wait or sleep](https://github.com/cataclysmbn/Cataclysm-BN/pull/11273)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/9a79f301a0baf5badb7fcf7a9890fcec0278aeed4ee080818f17cdc6f85d3095.webp)

After you turned on a glowstick and waited 12 hours, it stayed as active glowstick (1257/1400). This is fixed.

Now it loses 1 charge every 30 turns while you wait or sleep, and becomes a dead glowstick after 12 hours.

- Turning off one tool also reset the remaining time of other tools of the same type. This is also fixed

### [Add Lupine mutations Man's Best Friend and Pack Hunter](https://github.com/cataclysmbn/Cataclysm-BN/pull/11246)

2 Lupine mutations are ported from DDA to make Lupine different from other combat mammal categories.

- Man's Best Friend: people think of a loyal dog, so it cancels part of the appearance penalty
- Pack Hunter: same combat skill bonus as Predator. It gives up part of the Apex Predator bonus, but has no social or intelligence penalty

### [Quarterstaff uses different attacks by distance](https://github.com/cataclysmbn/Cataclysm-BN/pull/11263)

Each weapon attack can now have a minimum and maximum range, and the quarterstaff gets separate bash attacks for close and far range.

Attack selection uses the latest damage and hit formulas. A crash when all attacks had 0 max damage is also fixed.

### [Fix crows eating their own eggs](https://github.com/cataclysmbn/Cataclysm-BN/pull/11267)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/2796eede3207e868657d064a689ab6dae10823c03530a546dfe50d6a4d9708df.webp)

Eggs are removed from the crow diet, so crows do not eat their own eggs.

---

This changelog was generated automatically by AI (claude-opus-5-5).
