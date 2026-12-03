# Getting an effect to play on a weapon

How a recipe from the Effects Studio ends up on a weapon in a mission: what has to be installed, the three ways to
connect a recipe to a weapon, which parts of a recipe the CombatVFX mod plays and which need CustomAmmoCategories,
how to test, how to ship recipes with your own mod, and what to check when nothing shows.

## 1. What has to be installed

| Piece | Where | Needed for |
|---|---|---|
| ModTek | the game | loading CombatVFX |
| CombatVFX | `Mods\CombatVFX` (the folder from the release zip) | everything on this page |
| The recipe file | `Mods\CombatVFX\effects\<name>.json` | the effect itself |
| CustomAmmoCategories (CAC) | `Mods\CustomAmmoCategories` | only the colour table, colour rule, projectile scale, projectile speed and swapping the base effect (see section 6) |

CombatVFX reads recipes from `Mods\CombatVFX\effects` only. Files in sub-folders, or in other mods' folders, are not
read.

## 2. How the mod picks a recipe for a shot

When a weapon fires, CombatVFX looks for a recipe in this order and uses the first match:

1. A recipe whose `weapons` list names this weapon's id **and** whose `chassis` list names the chassis of the 'Mech
   carrying it.
2. A recipe whose `weapons` list names this weapon's id and has an empty `chassis` list.
3. A `vfx_<name>` tag in the weapon's `ComponentTags`, where `<name>.json` is a file in the effects folder. For
   example, this weapon file plays `Mods\CombatVFX\effects\arc_rifle_mk_2.json`:

   ```json
   {
       "Description": {
           "Id": "Weapon_Laser_MediumLaser_0-STOCK",
           "UIName": "Medium Laser"
       },
       "ComponentTags": {
           "items": [ "component_type_stock", "range_standard", "vfx_arc_rifle_mk_2" ],
           "tagSetSourceFile": ""
       }
   }
   ```

   The tag is the prefix `vfx_` plus the file name without `.json`. Section 4 has the details.

For the same pick in one place: a Medium Laser on a MAD-3R, with these files in the effects folder

| File | `weapons` | `chassis` |
|---|---|---|
| `marauder_laser.json` | `Weapon_Laser_MediumLaser_0-STOCK` | `chassisdef_marauder_MAD-3R` |
| `green_laser.json` | `Weapon_Laser_MediumLaser_0-STOCK` | (empty) |
| `arc_rifle_mk_2.json` | (empty) | (empty) |

plays `marauder_laser` (rule 1). The same laser on any other 'Mech plays `green_laser` (rule 2). If
`green_laser.json` were removed, it would play `arc_rifle_mk_2` through its tag (rule 3); with no tag either, it fires
as stock.

Nothing matched: the weapon fires as stock. Ids, chassis ids, tags and file names are all compared without regard to
case.

Every unit with a matching weapon plays the recipe, enemies and allies included. Effects are drawn on each player's own
machine only; they never change damage, hit chance or anything else the game simulates.

## 3. Way 1: assign by weapon id in the studio (recommended)

Nothing in the game's or any mod's files is edited; the recipe carries the assignment.

1. Open the recipe and go to the **Game** tab on the right.
2. Under **ASSIGN TO WEAPONS**, press "Find the game's weapons (vanilla and mods)", type part of the weapon's name or
   id, and press `+` on each weapon the recipe is for.
3. Optional: under **ONLY ON THESE 'MECHS**, add chassis (section 5).
4. Press **Install recipe into Mods\CombatVFX\effects**. This saves the recipe and writes
   `Mods\CombatVFX\effects\<name>.json`, where `<name>` is the recipe name in lower case with every run of characters
   other than a–z and 0–9 turned into `_` ("Arc Rifle Mk 2" becomes `arc_rifle_mk_2`).

**Weapon ids are per variant.** The game has one id for every manufacturer variant of a weapon:
`Weapon_Laser_MediumLaser_0-STOCK`, `Weapon_Laser_MediumLaser_1-Magna`, `Weapon_Laser_MediumLaser_2-Magna` and so on.
A recipe assigned to the `0-STOCK` id does nothing for the `2-Magna` one. Add every variant you want covered. The id is
the `Description.Id` field of the weapon's JSON file:

```json
"Description": {
    "Id": "Weapon_Laser_MediumLaser_0-STOCK",
    "UIName": "Medium Laser",
```

## 4. Way 2: tag the weapon

Useful when you are writing your own weapon files anyway, or want one tag to cover several weapons without listing
them in the recipe.

1. Install the recipe (Game tab, **Install recipe…**) so `Mods\CombatVFX\effects\<name>.json` exists.
2. Add `vfx_<name>` to the weapon's `ComponentTags`:

```json
"ComponentTags": {
    "items": [ "component_type_stock", "vfx_arc_rifle_mk_2" ],
    "tagSetSourceFile": ""
},
```

The tag must match the file name exactly (without `.json`). Rename the recipe and the file name changes, so the tag
must change with it. The studio's **Write the recipe into this weapon** (section 6) adds the tag for you when the recipe
has layers, and removes any other `vfx_` tag on that weapon first.

The prefix is the `FxTagPrefix` setting in `Mods\CombatVFX\mod.json` (`vfx_` by default). Change it only if another
mod already uses `vfx_` tags for something else.

A vanilla weapon's file lives in the game's data folder; to tag one, ship an edited copy of its JSON in a mod (ModTek
replaces the file by id) or use Way 1 instead.

## 5. Only on certain 'Mechs

A recipe with chassis listed plays only when the weapon is mounted on one of those 'Mechs; the same weapon anywhere else
stays stock (or plays an open recipe for it, if there is one). Use this whenever the weapon is a shared one such as a
stock Large Laser: an effect meant for one 'Mech should not appear on every 'Mech in the game.

In the studio: Game tab, **ONLY ON THESE 'MECHS**. The stage's shooter is offered first; type to find any other chassis.
The id is the chassis file's `Description.Id`, for example `chassisdef_marauder_MAD-3R`. Each variant has its own
chassis id (the MAD-3R and the MAD-3D are separate files); add every variant you want covered.

The chassis list applies to Way 1 only. A weapon matched by its tag (Way 2) plays the recipe on every 'Mech.

Two recipes for the same weapon id: a chassis-limited one wins on its chassis. Do not give one weapon id two recipes
without chassis; which of them plays is not defined.

## 6. What CombatVFX plays and what needs CAC

A recipe has several parts. CombatVFX plays some of them; the rest are fields CAC reads from the weapon's own JSON
file, and a recipe file cannot set those.

| Recipe part (studio panel) | Played by | What you do |
|---|---|---|
| Layers (4 · layers), pre-fire phase, game parts, whole-effect layers | CombatVFX | assign (Way 1 or 2) |
| Hide the stock projectile (Game tab) | CombatVFX | assign |
| Base settings (1b): timings, speeds, light, swapped pre-fire / flash / impact pieces, beam taper | CombatVFX | assign |
| Match flash and impact to the colour table (1b) | CombatVFX | assign |
| Component tweaks (inside the stock pieces) | CombatVFX | assign |
| Base effect (1) | CAC, as `WeaponEffectID` | write it into the weapon file |
| Colour table and colour rule (2) | CAC, as `ColorsTable`, `ColorChangeRule`, `ColorSpeedChange` | write it into the weapon file |
| Projectile scale and speed (3) | CAC, as `ProjectileScale`, `ProjectileSpeedMultiplier` | write it into the weapon file |
| Sounds | studio only | the game's sounds are Wwise events; recipe sounds never play in the game |

So a recipe built on a different base effect, or with a new colour, looks right in the studio but plays in the game on
top of the weapon's own effect and colour until the weapon file carries the CAC fields. Two ways to put them there:

- **In the studio**: Game tab, **WRITE THE CAC FIELDS INTO A WEAPON FILE**. Find the weapon, select it, press **Write
  the recipe into this weapon**. The fields are written at the top level of the JSON, the file's own formatting is
  kept, a `.bak` copy is left beside it, and the `vfx_` tag is added when the recipe has layers.
- **By hand**: the Game tab prints the exact lines under "CustomAmmoCategories fields for the weapon JSON". Paste them
  at the top level of the weapon's JSON:

```json
{
    "WeaponEffectID": "WeaponEffect-Weapon_LaserPulse_Medium",
    "ColorsTable": [ { "C": "#f00e93", "I": 5 } ],
    "ColorChangeRule": "t0",
    "ProjectileScale": { "x": 40, "y": 40, "z": 20 },
    "ProjectileSpeedMultiplier": 0.75,
    "Description": { ... }
}
```

Vanilla weapon files are in the game's data folder, and the studio does not write there: an edit to one would reach
every career, and Steam's file check or a game update would put the original back. The write list shows only weapon
files under `Mods`. To give a vanilla weapon the CAC fields, copy its JSON into a mod first and write into the copy (it
shows under the mod's name).

Without CAC installed these fields are ignored and everything CombatVFX plays still works.

## 7. Writing the assignment by hand

The assignment is two lists in the recipe file. Any text editor will do; keep the file valid JSON.

```json
{
    "name": "Arc Rifle Mk 2",
    "version": 2,
    "weapons": [ "Weapon_Laser_LargeLaserER_0-STOCK", "Weapon_Laser_LargeLaserER_1-Blankenburg25" ],
    "chassis": [ "chassisdef_marauder_MAD-3R" ],
    "hideStock": true,
    "layers": [ ... ]
}
```

`weapons`: weapon ids this recipe plays on. `chassis`: when not empty, only on these chassis. Both may be left out.

## 8. Testing in a mission

1. Start a mission with a 'Mech carrying the weapon and fire it.
2. Read `Mods\CombatVFX\CombatVFX_log.txt` (written fresh at every game start):
   - `[Fx] 3 recipes loaded from …: arc_rifle_mk_2 [Weapon_Laser_LargeLaserER_0-STOCK on chassisdef_marauder_MAD-3R], …`
     appears at combat start. `[tag only]` after a name means the recipe has no `weapons` list and plays only through
     tags.
   - `[Fx] playing recipe 'Arc Rifle Mk 2' for Weapon_Laser_LargeLaserER_0-STOCK` appears the first time each recipe plays.
   - `[Fx] bad recipe <file>: <error>` means the file is not valid JSON or not a recipe.

**The test hotkey.** Set `"FxTestHotkey": true` in the `Settings` block of `Mods\CombatVFX\mod.json` and restart the
game (or turn on the game's own test tools). In combat, select a 'Mech and target something: **Ctrl+Shift+E** plays the
most recently written recipe from the selected 'Mech to the target (or 200 m ahead with no target), and **Ctrl+Shift+R**
cycles which recipe the key plays. This plays the recipe's layers only, with no weapon involved, so it shows the look,
not whether the assignment works.

**Changing recipes while the game runs.** The mod watches the effects folder and reloads it when a file is added,
changed or removed, so you can install from the studio with a mission open. Every weapon then asks again on its next
shot: a new recipe reaches weapons that already fired as stock, and every part of a changed recipe (layers, base
settings, colour matching, component tweaks, assignment) applies from the next shot. A shot already in the air finishes
as it started.

Two exceptions:

- A game VFX or game-part layer naming an effect that no recipe used before is loaded by the game after the reload, so
  it can be missing from the first shot and shows from the next one.
- Base settings are written onto the weapon's effect when it fires and are not undone during a mission. A changed
  value applies from the next shot, but setting a value back to stock, or removing a recipe that had base settings,
  leaves the last value on that weapon until the next mission.

## 9. Shipping recipes with your own mod

Recipes are plain JSON files. To give players your effects:

1. Add `CombatVFX` to `DependsOn` in your mod's `mod.json`.
2. Put the recipe files in `Mods\CombatVFX\effects`, either in your install instructions or by shipping that folder in
   your download. CombatVFX does not read recipes from your own mod's folder.
3. Start each file name with your mod's name (`mymod_rifle.json`, tag `vfx_mymod_rifle`). The effects folder is shared
   by every mod, and two files with the same name overwrite each other.
4. Prefer Way 1 with chassis listed for effects on stock weapons, so your effect does not appear on every 'Mech in a
   player's game.
5. If your effect needs the CAC fields, ship the edited weapon files in your mod and list `CustomAmmoCategories` in
   `DependsOn` too.

## 10. Jump-jet effects (Jets recipes)

Jets recipes from the studio's **Jets** tab work the same way with their own folder and tag:

- File: `Mods\CombatVFX\jets\<name>.json` (the Jets tab's **Install into Mods\CombatVFX\jets** writes it).
- Assignment: the recipe's `chassis` list (chassis ids, added in the Jets tab), or the tag `vfx_jets_<name>` in the
  chassis file's `ChassisTags`.
- The emitter is attached when the 'Mech's model is built, so a change shows on 'Mechs loaded after it: the next
  mission.
- Log lines: `[Jets] N jets recipes in …` at combat start, `[Jets] '<name>' on <'Mech> at <bone>` per 'Mech, and
  `[Jets] no jets recipe for chassis <id>` once per chassis without one.

## 11. When nothing shows

| What you see | Likely cause | Fix |
|---|---|---|
| No `CombatVFX_log.txt`, or no `[Fx] … recipes loaded` line after a mission starts | CombatVFX not loaded | check `Mods\CombatVFX\mod.json` is there and ModTek's log for CombatVFX errors |
| `0 recipes loaded` | the file is not in `Mods\CombatVFX\effects`, or is in a sub-folder | press Install in the studio, or move the file |
| `bad recipe` | broken JSON | re-install from the studio, or fix the file by hand |
| The recipe is listed but never plays | the weapon id is a different variant, the chassis list excludes this 'Mech, or the tag does not match the file name | compare the weapon's `Description.Id` with the recipe's `weapons` list; check `chassis`; check the tag against the file name |
| Installed during a mission, weapon still stock | the file did not land in the effects folder, or the shot was already in the air | check for `[Fx] … recipes loaded` after the install, then fire again |
| Layers play, but the colour, size or base effect is stock | those parts are CAC fields in the weapon file | section 6 |
| Layers play on top of the stock shot | `hideStock` is off | Game tab, "Hide the stock projectile", then Install again |
| A game-VFX layer is missing in the game but shows in the studio | the game was still loading that effect (section 8) | fire again |
| The effect is on 'Mechs it should not be on | the recipe has no chassis list, or the weapon is matched by tag | add the chassis (section 5) |
| A sound from the studio does not play | recipe sounds are studio only | no fix; the game's sounds are Wwise events |
