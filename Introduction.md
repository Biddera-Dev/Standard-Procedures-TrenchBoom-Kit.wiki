# How the TrenchBroom kit works
---

## 1. The idea

All maps made with the methods described should be compatible with this [map loader mod](https://www.nexusmods.com/standardprocedures/mods/48)

[.map guide](https://github.com/Biddera-Dev/Standard-Procedures-TrenchBoom-Kit/wiki/Custom-maps-as-.map) explains how to use the kit. This document explains what each part does and how a
map gets from TrenchBroom into the game, for anyone maintaining the kit or debugging a map.

The game's developers make their levels with **TrenchBroom** and **func_godot**:

1. They draw the level in TrenchBroom, using a game profile exported from the game's own Godot resources.
2. In the Godot editor, a `FuncGodotMap` node builds the `.map` into meshes, collision and props, using
   the game's builder settings (`res://map_prod/StandardProcedures_settings.tres`).
3. They save the result into the level scene and finish it by hand: spawnpoints, objectives, cameras,
   lights, environment, baked occlusion.

The kit reproduces step 1 exactly, with the developers' own profile. For `.map` maps, the Custom Map
Loader does steps 2 and 3 automatically when the level loads: step 2 with the same func_godot code and
settings, step 3 from marker entities placed in TrenchBroom. For `.pck` maps, the map maker does steps
2 and 3 in Godot themselves [.pck guide](https://github.com/Biddera-Dev/Standard-Procedures-TrenchBoom-Kit/wiki/Custom-maps-as-.pck).

The kit ships **no game assets**. TrenchBroom reads textures and models from the map maker's own
decompiled copy of the game.

## 2. The pieces

```
TrenchBroom\games\Standard Procedures\
├── GameConfig.cfg          TrenchBroom game profile
├── StandardProcedures.fgd  the game's entity definitions
├── CustomMapLoader.fgd     the loader's marker entities
└── initial_valve.map       template for new maps
```

### GameConfig.cfg

Exported by func_godot from the game's `res://map_prod/trenchbroom_config.tres` (a
`TrenchBroomGameConfig` resource), so it's identical to the developers' profile. The only change is that
`"definitions"` also lists `CustomMapLoader.fgd`. Key settings:

| Setting | Value | Effect |
|---|---|---|
| `name` | `Standard Procedures` | The game name in TrenchBroom |
| `fileformats` | Valve (and others) | New maps use `initial_valve.map` |
| `filesystem.searchpath` | `.` | Files are looked up relative to the **Game Path** |
| `materials.root` | `textures` | Texture folder, looked up in the game path and in enabled mod folders |
| `materials.excludes` | `*_normal`, `*_roughness`, ... | Hides extra texture maps from the browser |
| `entities.definitions` | `StandardProcedures.fgd`, `CustomMapLoader.fgd` | Entity lists |
| `tags.brushface` | clip / skip / origin | Shown transparent in the editor |

### Game path and the `map_prod` mod folder

The **Game Path** is set to the root of the decompiled Godot project (the folder with `project.godot`).
TrenchBroom then needs two things from it:

| What | Where TrenchBroom finds it | How |
|---|---|---|
| Textures | `<project>\map_prod\textures\<group>\<name>.png` | `materials.root` = `textures`, inside the mod folder `map_prod` |
| Prop models | `<project>\map_prod\entities\props\<prop>.glb` | Each prop's `model` path in the FGD, relative to the game path |

The mod folder is enabled per map by the worldspawn key `"_tb_mod" "map_prod"`. The developers' own
`.map` files have it, and `initial_valve.map` sets it for every new map.

### StandardProcedures.fgd (the game's entities)

Exported by func_godot from the game's `res://map_prod/StandardProcedures_fgd.tres`, unchanged.
It's text only: entity names, the developers' descriptions, keys, and model paths. It contains:

- **func_godot's generic entities** (from the addon's own definitions, which the game includes):
  `worldspawn`, `func_geo`, `func_detail`, `func_detail_illusionary`, `func_illusionary`. Of these, the
  developers' own maps use `worldspawn` and `func_detail`.
- **The developers' brush entities**: `func_glass`, `func_setup_barrier`, `func_level_barrier`,
  `func_human_barrier`, `func_human_item_barrier`, `func_grass_spawner`.
- **448 props**: `@PointClass ... model({"path": "map_prod/entities/props/<prop>.glb", "scale": 64 })`,
  so TrenchBroom shows the real model. In the game, each prop is a func_godot "model point class" that
  spawns the game's prop scene (e.g. `res://objects/props/vehicles/car_vaz2106.tscn`).

(The developers' list defines `district_balcony_1` twice; TrenchBroom may warn about it. It's harmless.)

### CustomMapLoader.fgd (the loader's markers)

The developers place spawnpoints, objectives and cameras by hand in Godot, so the game's FGD has no
entities for them. This file adds them as **markers**, named after the game's own nodes and scenes:

| Group | Entities |
|---|---|
| Spawnpoints | `bandit_spawnpoint`, `police_spawnpoint`, `random_spawnpoint` (shown as the game's man-sized reference model, 115 units tall) |
| Objectives | `hostage_spawnpoint`, `duffel_spawnpoint`, `wallet_spawnpoint`, `hostage_depot`, `duffel_depot`, `capture_point` |
| Cameras | `level_camera`, `security_camera` |
| Lights and sound | `light`, `ambient_sound` |
| Doors| `door` |
| Brush | `func_tdm_barrier` |

Base classes: `Facing` (an `angle` key, so TrenchBroom draws a direction arrow) and `Aim` (an `angles`
"pitch yaw roll" key).

These markers only mean something to the Custom Map Loader's builder. In a `.pck` map built in Godot,
place the game's real scenes instead [.pck guide](https://github.com/Biddera-Dev/Standard-Procedures-TrenchBoom-Kit/wiki/Custom-maps-as-.pck).

### initial_valve.map

The template TrenchBroom copies for every new map: worldspawn with `"_tb_mod" "map_prod"`, a 16 × 16 m
floor (`dev/dev_tex1` on top, `special/nodraw` underneath), 8 bandit and 8 police spawnpoints in two
facing lines (like the game's `levels/level.tscn`, which has `spawnpoint_0` to `spawnpoint_7` per team),
a `level_camera` and one `light`.

## 3. From TrenchBroom to the game (`.map` maps)

### 3.1 What TrenchBroom writes

A Valve 220 `.map` file: a list of entities, each with `"key" "value"` pairs and, for brush entities,
brushes made of planes. Each face names its texture as `<group>/<name>`.

### 3.2 What func_godot does with it

When the loader builds the map (`map_level_builder.gd`, via a `FuncGodotMap` node):

1. **Checking and parsing:** at startup, the loader converts maps made with other tools to the kit's
   entity names, leaves out anything invalid, and writes a clean copy, which is what gets built. Each
   entity's `classname` is then looked up in the entity definitions: the game's (from
   `StandardProcedures_settings.tres`) plus the loader's markers.
2. **Textures:** a face's `<group>/<name>` becomes `res://map_prod/textures/<group>/<name>`. func_godot
   uses the game's material `<name>.tres` if there is one (most textures have one), otherwise it makes a
   material from `<name>.png`.
3. **Geometry:** `worldspawn` and `func_*` brushes become meshes and collision shapes, as the definition
   says (e.g. `func_detail_illusionary` has no collision).
4. **Props:** each prop entity spawns the game's prop scene.
5. **Units and axes:** positions are divided by 64 (`inverse_scale_factor`), so 64 units = 1 m.
   TrenchBroom's X/Y/Z (Z up) become Godot's Z/X/Y (Y up): origin `(x, y, z)` → `(y, z, x) / 64`.
   For example, the starter map's first bandit spawn at `(-384, -224, 0)` lands at `(-3.5, 0, -6)` m.
6. **Rotation:** `angle` (yaw) or `angles` / `mangle` (pitch yaw roll) set the node's rotation, plus
   func_godot's standard 180° yaw offset.
7. **Markers:** the loader's entities become empty `Marker3D` nodes carrying their keys. The builder
   then replaces them with the game's scenes (spawnpoints, depots, phones, cameras), lamps and sounds.
 

So the geometry and props come out exactly as if the developers had built the map in their editor.
Only step 3 of section 1 (hand finishing) is replaced by markers.

### 3.3 Why the decompiled project is needed

TrenchBroom only needs **images and models** to show the map. The game keeps them inside
`Standard_Procedures.pck` in Godot's imported formats, which TrenchBroom can't read. GDRE Tools' "Recover
project" turns them back into normal files (`.png`, `.glb`) at the same paths the developers use. That's
why the game path is the recovered project and nothing else needs configuring.

In the game itself, func_godot reads the same textures and props from the game's pack, so the map maker's
project isn't needed to play.

## 4. Keeping the kit current

When a game update adds props or textures:

1. Re-run GDRE Tools' "Recover project" into a fresh folder and point TrenchBroom's game path at it.
   New textures then show up automatically.
2. New **props** also need a new `StandardProcedures.fgd`. Open the recovered project in Godot, set
   func_godot's TrenchBroom game config folder in its local config, select
   `res://map_prod/trenchbroom_config.tres` and press **Export GameConfig**. Then add
   `"CustomMapLoader.fgd"` to the exported `GameConfig.cfg`'s `"definitions"`, and copy
   `CustomMapLoader.fgd` and `initial_valve.map` back next to it.

`CustomMapLoader.fgd` must stay in step with the loader's builder: an entity in the FGD that the builder
doesn't know does nothing in game, and vice versa.

## 5. Two ways to make a map

| | `.map` map | `.pck` map |
|---|---|---|
| Made with | TrenchBroom only | TrenchBroom + Godot editor (recovered project) |
| Finished by | The loader, at load time, from markers | The map maker, by hand, like the developers |
| Content | Game resources only | Anything: own models, textures, shaders, sounds, scripts |
| Occlusion culling | None | Baked `.occ`, like the built-in maps |
| Lighting | Sun, fog and `light` markers | Anything Godot can do |
| Size | Tiny (the `.map` text) | Larger (your own content) |
| Safety | Data only | Can contain scripts; only install from people you trust |
| Multiplayer | Guests can download it from the host in the lobby | Every player has to install it themselves |
| Guide | [.map guide](https://github.com/Biddera-Dev/Standard-Procedures-TrenchBoom-Kit/wiki/Custom-maps-as-.map) | [.pck guide](https://github.com/Biddera-Dev/Standard-Procedures-TrenchBoom-Kit/wiki/Custom-maps-as-.pck) |
