# Making a .pck map (TrenchBroom geometry + Godot)

The second way to make a map. You draw the geometry in TrenchBroom as usual, then build and finish the
level in the Godot editor exactly like the game's developers do, and export it as a `.pck` that the
Custom Map Loader loads.

Use this when you want anything a `.map` map can't do: your own models, textures, sounds, shaders,
particles, scripts, hand-tuned lighting, baked occlusion culling.

The result mirrors a built-in level. For example, the game's Street level is:

```
res://levels/maps/street/
├── street_new.tscn        the level scene
├── street_REF.tres        its LevelReference (map list entry)
├── street.png             thumbnail, 64 × 64
├── env_street.tres        environment (sky, ambient light, fog)
└── street_new.occ         baked occlusion
```

Your map will be the same, in its own folder.

---

## 1. Before you start

- **The decompiled project** from [.map guide](https://github.com/Biddera-Dev/Standard-Procedures-TrenchBoom-Kit/wiki/Custom-maps-as-.map) section 2a (GDRE Tools, Full Recovery).
- **The Godot editor, the same version as the game.** As of game version 1.0.6 that's **Godot 4.8**
- **Export templates** for that Godot version (Editor > Manage Export Templates), needed to export.
- **The TrenchBroom kit**, set up as in [.map guide](https://github.com/Biddera-Dev/Standard-Procedures-TrenchBoom-Kit/wiki/Custom-maps-as-.map) .

Open the recovered project in Godot. The func_godot plugin is already enabled in it.

## 2. Pick a name and a folder

Pick a lower-case name with underscores that no built-in map uses (`street`, `district`, `firm`, `heap`,
`line`, `showers`, `sprawl`, `training_level`, `office`). Prefixing your name avoids clashes with other
map makers too, e.g. `bid_stalingrad`.

A pack can never replace a file the game (or another pack) already has, so a clashing path silently
uses the other file instead of yours.

Everything goes in **one folder**, laid out like the game's levels:

```
res://levels/maps/<map_name>/
├── <map_name>.map                 TrenchBroom source
├── <map_name>.tscn                the level scene
├── <map_name>_REF.tres            LevelReference
├── <map_name>.png                 thumbnail, 64 × 64
├── <map_name>_environment.tres    environment
├── <map_name>.occ                 baked occlusion
└── (your own content: models\, sounds\, materials\, scripts\ ...)
```

The developers keep their `.map` files in `res://map_prod/maps/`. Keeping yours in your map folder means
the whole map is one folder, which makes exporting simpler.

**Custom brush textures** are the one exception. func_godot looks textures up by name in
`res://map_prod/textures/`, so put your own in a group named after your map:
`res://map_prod/textures/<map_name>/<texture>.png`. In TrenchBroom they appear as `<map_name>/<texture>`.
You'll export that folder too.

## 3. Draw the geometry in TrenchBroom

Work as in [.map guide](https://github.com/Biddera-Dev/Standard-Procedures-TrenchBoom-Kit/wiki/Custom-maps-as-.map) : the game's textures, the game's props (`StandardProcedures.fgd`) and
brush entities (`func_detail`, `func_glass`, `func_setup_barrier`...). Save to
`<project>\levels\maps\<map_name>\<map_name>.map`.

**Don't use the Custom Map Loader marker entities** (`bandit_spawnpoint`, `capture_point`, `light`,
`object_spawn`...).
They're only understood by the loader's `.map` builder, which isn't involved in a `.pck` map. In Godot
they'd build as empty markers (with a "No entity definition found" error). You'll place the game's real
scenes by hand instead (step 4.4).

## 4. Build the level in Godot

### 4.1 Create the level scene

1. **Scene > New Inherited Scene...** and pick `res://levels/level.tscn`. Every built-in level inherits it.
   It already contains:
   ```
   level
   ├── bandit_spawnpoints        spawnpoint_0 ... spawnpoint_7
   ├── police_spawnpoints        spawnpoint_0 ... spawnpoint_7
   ├── random_spawnpoints        random_spawnpoint1 ... random_spawnpoint8
   ├── waiting_room_spawnpoints
   ├── security_cameras
   ├── map
   │   └── OccluderInstance3D
   ├── level_camera_base
   └── time_tick
   ```
2. Rename the root node to `<map_name>` (the built-in levels do the same, e.g. `street`).
3. Save as `res://levels/maps/<map_name>/<map_name>.tscn`.
4. On the root node, set **Date**, **Date Verbose** and **Starting Time** (seconds on the in-game clock;
   e.g. 51790 ≈ 14:23).

### 4.2 Build the geometry with FuncGodotMap

1. Select `map`, **Add Child Node > FuncGodotMap**, and name it `FuncGodotMap` (as in the built-in levels).
2. In the inspector:
   - **Local Map File**: your `<map_name>.map`
   - **Map Settings**: `res://map_prod/StandardProcedures_settings.tres` (the game's builder settings)
3. Press **Build** (func_godot's button in the 3D viewport toolbar while the node is selected).

The geometry, collision, props, glass and barriers are generated and saved into the scene. After
changing the `.map` in TrenchBroom, press Build again. Anything you add by hand should go **outside**
the `FuncGodotMap` node, because rebuilding replaces its children.

### 4.3 Organise `map` like the built-in levels

The built-in levels group their hand-placed content under `map`:

| Node under `map` | Type | Contents |
|---|---|---|
| `OccluderInstance3D` | (from level.tscn) | Baked occlusion (step 4.7) |
| `FuncGodotMap` | FuncGodotMap | The built geometry |
| `environment` | WorldEnvironment | Sky, ambient light, fog (step 4.6) |
| `lights` | Node3D | `sun` (DirectionalLight3D), lamps (OmniLight3D / SpotLight3D) |
| `particles`, `dsp`, `skybox`, `objects`, `respawners` ... | Node3D | Effects, reverb areas, background buildings, loose objects |

Your own content (models, particles, sounds, scripted objects) can go anywhere under `map`.

### 4.4 Spawnpoints, objectives and cameras

All of these are the game's own scenes from `res://levels/mechanics/`:

| What | How |
|---|---|
| Team spawns | Move the 8 `spawnpoint_N` nodes in `bandit_spawnpoints` and `police_spawnpoints`. Players face the spawnpoint's +Z (blue arrow). |
| Spawns without teams | Move the `random_spawnpointN` nodes in `random_spawnpoints`. |
| Waiting room | Move the `waiting_room_spawnpoints` to where waiting players should stand. |
| Hostage / duffel / wallet spawn | Add `Marker3D` nodes under `map` named `hostage_spawnpoint`, `duffel_spawnpoint`, `wallet_spawnpoint`, then assign them to the root's **Hostage Spawnpoint**, **Duffel Spawnpoint**, **Wallet Spawnpoint**. Put them about 0.25 m above the floor, like the built-in levels: the game spawns the duffel bag and wallet, and teleports the hostage, exactly there. |
| Drop-offs | Instance `hostage_depot.tscn` and `duffel_depot.tscn`, assign them to **Hostage Depot** / **Duffel Depot**. |
| VIP phones | Instance `capture_point.tscn` (set **Use As Spawn**) and add each to the root's **Vip Capture Points**. VIP needs 6+, 2+ usable as spawns. |
| Security cameras | Instance `security_camera.tscn` under `security_cameras`, named like the game's (`office_1`, `street_2`...). |
| Overview camera | Move `level_camera_base`. |
| Weapons, items, movable props | See below. |

Hostage mode needs the hostage spawn, duffel spawn and both depots.

**Weapons, items and movable props** that come back every round use the game's object respawner, as
in Sprawl (`map/respawners/revolver_respawner`, `respawner_propane_1`...) and Street
(`map/prop_respawner`):

1. Under `map`, add a Node3D named `respawners`.
2. Instance `res://levels/mechanics/object_respawner.tscn` under it, one per group (e.g. `weapon_rack_1`).
3. Put the objects **inside** the respawner, by instancing their scenes. Weapons are in
   `res://objects/items/weapons/` (e.g. `weapon_pm.tscn`), magazines, melee, medical and utility items in
   `res://objects/items/...`, movable props in `res://objects/props/...` (e.g.
   `street_cabinet_1_physics.tscn`). The full list of spawnable objects is `object_list` in
   `res://tools/autoload/globals.gd`.
4. On the respawner, set **Respawn All Children**: on = all of them every round, off = one random child
   every round (a random weapon spawn).

When the level loads, each respawner records its children and removes them. At the start of every round,
the host spawns them again for everyone. Only physics objects and physics props work; destructible
props (`destructable_prop.tscn`) and mission items (wallet, duffel bag, VIP phone) don't belong in a
respawner.

### 4.5 Your own content

Anything Godot can do, as long as it lives in your folder (or your `map_prod/textures/<map_name>/` group):
models (`.glb`), materials, shaders, particles, sounds, `AudioStreamPlayer3D`s, animations, scripts.

You can also use the game's resources freely: props from `res://objects/props/`, materials from
`res://map_prod/textures/`, sounds from `res://assets/audio/`. Don't copy them into your folder; refer to
them where they are. The game has them at the same paths, so the pack doesn't need to contain them.

Scripts in a pack run with full access to the player's computer, so the loader's README warns players to
only install packs from people they trust. Keep scripts to what the map needs.

### 4.6 Environment and lighting

1. Under `map`, add a **WorldEnvironment** named `environment`.
2. Start from a built-in map's environment, e.g. `res://levels/maps/street/env_street.tres` or
   `res://levels/maps/district/district_environment.tres`: assign it, then use **Make Unique** and
   **Save As** `res://levels/maps/<map_name>/<map_name>_environment.tres`. Never edit the game's own file.
3. Under `map/lights`, add a **DirectionalLight3D** named `sun` and any lamps. The built-in levels use
   real-time lights (no lightmaps), tuned by hand.

### 4.7 Bake occlusion culling

1. Select `map/OccluderInstance3D`.
2. **Bake Occluders** (toolbar) and save as `res://levels/maps/<map_name>/<map_name>.occ`.
3. Re-bake after big geometry changes.

Every built-in level has one. It's the main performance advantage over a `.map` map.

### 4.8 Thumbnail

A 64 × 64 PNG (the built-in thumbnails' size) saved as `res://levels/maps/<map_name>/<map_name>.png`.

### 4.9 The LevelReference

1. In the FileSystem dock, right-click your folder > **Create New > Resource...** > **LevelReference**.
2. Save as `<map_name>_REF.tres` and fill in:

| Field | Value |
|---|---|
| Name | The map list name |
| Description | The lobby description |
| Level Path | `res://levels/maps/<map_name>/<map_name>.tscn` |
| Thumbnail | `<map_name>.png` |
| Is Atkdef | Hostage, Team Deathmatch, Arena, Undercover, Freeplay (Hostage needs the objectives from 4.4) |
| Is Arena | Team Deathmatch, Arena, Undercover, Freeplay (on by default) |
| Is Vip | VIP (needs the phones from 4.4) |

The loader finds this file inside the pack by itself, whatever it's called.

### 4.10 Test in the editor (optional)

To try the level from the editor, temporarily add your `LevelReference` to the end of `level_references`
in `res://tools/autoload/globals.gd` and run the project.

## 5. Export the .pck

### 5.1 The export preset

1. **Project > Export... > Add... > Windows Desktop**.
2. **Resources** tab > **Export Mode: Export selected resources (and dependencies)**.
3. Tick only your map folder `res://levels/maps/<map_name>/` (and `res://map_prod/textures/<map_name>/`
   if you made custom textures).

### 5.2 Keep the game's files out

"And dependencies" means Godot also packs every game file your scene uses: `levels/level.tscn`, its
scripts, every prop scene, texture and material. The game already has all of those at the same paths,
and the loader never lets a pack replace them, so in the pack they're dead weight. A real example: a
pack containing one test level came out at 3,010 files and 29 MB, almost all of it copies of the game.

To leave them out, add the game's folders to **Filters to exclude files/folders** in the same tab
(comma-separated):

```
res://addons/*, res://assets/*, res://human/*, res://interface/*, res://main/*, res://modding/*,
res://multiplayer/*, res://objects/*, res://player/*, res://tools/*,
res://map_prod/entities/*, res://map_prod/maps/*, res://map_prod/*.tres,
res://map_prod/textures/dev/*, res://map_prod/textures/district/*, res://map_prod/textures/firm/*,
res://map_prod/textures/nature/*, res://map_prod/textures/showers/*, res://map_prod/textures/special/*,
res://map_prod/textures/sprawl/*, res://map_prod/textures/street/*,
res://levels/*.tscn, res://levels/*.gd, res://levels/*.tres, res://levels/*.gdshader,
res://levels/gamemodes/*, res://levels/mechanics/*, res://levels/office/*,
res://levels/maps/district/*, res://levels/maps/firm/*, res://levels/maps/heap/*, res://levels/maps/line/*,
res://levels/maps/showers/*, res://levels/maps/sprawl/*, res://levels/maps/street/*,
res://levels/maps/training_level/*
```

This list covers every game folder **except** your map folder and your texture group. If a game update
adds folders, add them too. Always check the result (5.4).

### 5.3 Export

Press **Export PCK/ZIP...**, name the file `<map_name>.pck`, and untick **Export With Debug**.

### 5.4 Check what's inside

Open the `.pck` in GDRE Tools (**RE Tools > Recover project...** lists the contents before extracting). It
should contain your folder, a few `.godot/` cache files and `project.binary` (Godot always adds these;
the loader ignores them). It shouldn't contain `objects/`, `map_prod/entities/`, `assets/` and so on.

The loader's log also tells you: `<map_name>.pck: N file(s) already exist in the game` should be zero or
close to it.

## 6. Install and play

1. Put `<map_name>.pck` in `<game folder>\CustomMaps\`, either on its own or in a folder
   (`CustomMaps\<map_name>\<map_name>.pck`).
2. Start the game. The log shows `Loaded pack: <map_name>.pck` and `Added '<Name>' [pck]`.
3. **Multiplayer:** every player needs the exact same `.pck`, and has to install it themselves. The loader
   never sends packs between players, because they can contain scripts; it only tells guests which one
   they're missing. The fingerprint is based on the file's contents, so a re-export counts as a new version.

## 7. Troubleshooting

| Problem | Cause / fix |
|---|---|
| `No level references found in X.pck` | The `_REF.tres` wasn't exported. Tick it, or the whole folder. |
| Map in the list but the level is empty / wrong | A path clash: a file at the same path already existed (log: "already exist in the game"), so yours was ignored. Rename your folder. |
| `Failed to load pack` | Not a Godot pack, or exported with a newer Godot version than the game uses. Packs made in 4.7 still load in 4.8. |
| Warnings like `invalid UID ... using text path instead` | Harmless. Your new files' IDs aren't in the game's ID cache, so Godot falls back to their paths. |
| Pack is huge | Game files were exported as dependencies; see 5.2. |
| Players spawn in the wrong place / face the wrong way | Spawnpoints face their +Z; check `bandit_spawnpoints` / `police_spawnpoints`. |
| Hostage or VIP missing from the mode list | Set **Is Atkdef** / **Is Vip** on the LevelReference, and place the objectives (4.4). |
