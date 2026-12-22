# Making .map maps for Standard Procedures

This kit lets you build maps in **TrenchBroom** the same way the game's developers build theirs, and play
them with the **Custom Map Loader** mod. The loader builds your `.map` file into a level when it loads,
using the game's own builder settings, textures and props.

The kit contains **no game assets**. It's a starting point that points TrenchBroom at your own
decompiled copy of the game, which is where the textures and prop models come from (section 2).

---

## 1. What's in the kit

```
CustomMapLoader_TrenchBroomKit\
└── TrenchBroom\games\Standard Procedures\ the TrenchBroom game profile
    ├── GameConfig.cfg                     the developers' own profile (+ CustomMapLoader.fgd)
    ├── StandardProcedures.fgd             the game's entity list: 448 props + brush entities 
    ├── CustomMapLoader.fgd                spawnpoints, objectives, cameras, lights...
    └── initial_valve.map                  a template used when a new map is made
```

The `.fgd` files are text only: entity names, descriptions and the paths of the models inside your
decompiled project. The textures and models themselves come from the project.

The setup matches the developers' own: TrenchBroom's game path is the Godot project folder, and
`map_prod` is used as a TrenchBroom "mod" folder (`"_tb_mod" "map_prod"` in worldspawn).

## 2. Setting up

### 2a. Decompile the game into a Godot project

You need your own copy of the game's project for the textures and prop models.

1. Download **GDRE Tools** (Godot RE Tools, github.com/GDRETools/gdsdecomp). This kit was made with
   v2.7.4.
2. In GDRE Tools: **RE Tools > Recover project...**, pick
   `...\steamapps\common\Standard Procedures\Standard_Procedures.pck`, choose **Full Recovery** and an
   empty output folder, e.g. `C:\SPProject\`.
3. Check the output folder has `project.godot` and these folders:
   - `map_prod\textures\` (brush textures, e.g. `dev\dev_tex1.png`)
   - `map_prod\entities\props\` (prop models, e.g. `car_vaz2106.glb`)

You don't need to open the project in Godot for `.map` maps. Re-do this after big game updates, so your
textures and props match the game.

### 2b. Set up TrenchBroom

1. Install TrenchBroom (2025.x or newer).
2. Copy the `Standard Procedures` folder from `TrenchBroom\games\` into TrenchBroom's games folder:
   `%APPDATA%\TrenchBroom\games\` (create `games` if it doesn't exist).
3. Optional, for the game's icon in TrenchBroom: copy `icon4.png` from your decompiled project into that
   `Standard Procedures` folder and rename it `icon.png`.
4. Start TrenchBroom, open **Preferences > Games**, pick **Standard Procedures** and set
   **Game Path** to your decompiled project folder (the one with `project.godot`, e.g. `C:\SPProject\`).
5. **New map** > Standard Procedures > format **Valve**.

New maps start with `"_tb_mod" "map_prod"` already set. If textures or prop models don't show up in an
older map, open the **Map Inspector > Mods** and enable `map_prod`.

If you've set it up correctly your initial map should look something like this and in the entity list you should see the spawning options

<img width="800" height="400" alt="Screenshot 2026-12-20 230144" src="https://github.com/user-attachments/assets/f1b3d898-20f2-4067-87d4-d5bea3ef52c1" />

### Regenerating the profile yourself (optional)

`GameConfig.cfg` and `StandardProcedures.fgd` are exported straight from the game's own func_godot
resources. To make them yourself (for example after a game update adds props): open your decompiled
project in Godot, set the TrenchBroom game config folder in func_godot's local config, then select
`map_prod/trenchbroom_config.tres` and press **Export GameConfig**. Afterwards add
`"CustomMapLoader.fgd"` to the `"definitions"` list in the exported `GameConfig.cfg`, and copy
`CustomMapLoader.fgd` and `initial_valve.map` from this kit next to it.

## 3. Units and basics

| | |
|---|---|
| Scale | **64 units = 1 metre** (the game's `inverse_scale_factor`) |
| Player height | about **115 units** (1.8 m); the spawnpoint models show the size |
| Format | **Valve 220** |
| Textures | `group/name`, e.g. `dev/dev_tex1`, `street/...`, `firm/...` |
| Faces nobody sees | `special/nodraw` (not rendered) |

Special textures (in `special/`):

| Texture | Use |
|---|---|
| `special/nodraw` | Faces that are never seen. Not rendered. |
| `special/clip` | Invisible collision. |
| `special/invis` | Invisible. |
| `special/glass`, `special/glass_dark` | Glass. Use with `func_glass` for breakable windows. |
| `special/window_glow` | Lit window. |
| `special/setup_barrier`, `special/level_barrier` | For the barrier brush entities below. |

## 4. Naming your map (like the game's own levels)

The game keeps each level in its own folder, named the same as the level:
`levels/maps/street/street.tscn`, `street.png`, `street_REF.tres`. Do the same:

```
<game folder>\CustomMaps\
└── my_map\
    ├── my_map.map       your TrenchBroom map (required)
    ├── my_map.png       thumbnail (optional; any .png/.jpg/.webp, cropped square)
    └── map.json         name, description, lighting... (optional, see section 7)
```

Use lower case with underscores for folder and file names. The name shown in the map list comes from
`map.json` (`"name"`), or from the folder name if there's no `map.json`.

## 5. Entities

### The game's own entities (`StandardProcedures.fgd`)

These are exactly what the developers use, and they behave the same as in the built-in maps.

**Props:** 448 point entities (cars, furniture, lamps, trees, signs...), shown with their real models.
Browse them in TrenchBroom's entity browser. Set `angle` to turn them.

**Brush entities:**

| Entity | What it does |
|---|---|
| `worldspawn` | Normal level geometry. |
| `func_geo` | Static collidable geometry that also hides what's behind it (occlusion). |
| `func_detail` | Static collidable geometry, no occlusion. Use for small or detailed parts. |
| `func_detail_illusionary` | Geometry with no collision and no occlusion. |
| `func_illusionary` | Geometry with no collision, with occlusion. |
| `func_glass` | Breakable glass. `base_health` (default 4). |
| `func_setup_barrier` | Wall that drops when the round starts (setup phase). |
| `func_level_barrier` | Invisible wall at the edge of the level. |
| `func_human_barrier` | Blocks players but not thrown items (judging by its collision settings). |
| `func_human_item_barrier` | Blocks players and items (judging by its collision settings). |
| `func_grass_spawner` | Fills the brush's top with grass. `color`, `instance_count` (128), `minimum_size`, `maximum_size`, `vertical_offset`. |

### Custom Map Loader entities (`CustomMapLoader.fgd`)

Named after the game's own nodes, so they turn into the same things the developers place by hand.

**Spawnpoints and objectives** (each becomes the game's own scene from `levels/mechanics/`):

| Entity | Becomes | Notes |
|---|---|---|
| `bandit_spawnpoint` | `bandit_spawnpoints/spawnpoint_N` | Place 4–8. Face them with `angle`. |
| `police_spawnpoint` | `police_spawnpoints/spawnpoint_N` | Place 4–8. If one team has none, the other team's are used for both. |
| `random_spawnpoint` | `random_spawnpoints/...` | For modes without teams. If there are none, all team spawnpoints are used. |
| `hostage_spawnpoint` | `Level.hostage_spawnpoint` | Place on the floor; raised 0.25 m like the built-in levels. Several = a random one every round. |
| `duffel_spawnpoint` | `Level.duffel_spawnpoint` | Place on the floor; raised 0.25 m. Several = a random one every round. |
| `wallet_spawnpoint` | `Level.wallet_spawnpoint` | Place on the floor; raised 0.25 m. First one used. |
| `hostage_depot` | `hostage_depot.tscn` | First one used. |
| `duffel_depot` | `duffel_depot.tscn` | First one used. |
| `capture_point` | `capture_point.tscn` (VIP phones) | `use_as_spawn` 1/0. VIP is offered only with **6+ phones, 2+ usable as spawns**. |

**Cameras:**

| Entity | Becomes | Keys |
|---|---|---|
| `level_camera` | `level_camera_base` (overview while waiting / spectating) | `angles` = "pitch yaw roll" (positive pitch looks down). First one used. |
| `security_camera` | `security_cameras/<name>` | `camera_name` (like the game's `office_1`, `street_2`...), `angles`. |

**Lights and sound:**

| Entity | Keys (defaults) |
|---|---|
| `light` | `color` ("255 242 208"), `energy` (1.5), `distance` in metres (6), `shadows` 0/1 (0; shadows cost performance). The same OmniLight3D lamps the built-in maps use. |
| `ambient_sound` | `sound` = one of the game's sounds, e.g. `res://assets/audio/ambience/ambient_night_city.ogg`; `volume` in dB (-12); `distance` in metres (30) |


**Weapons, items and movable props** (`object_spawn`):

These become the game's own `object_respawner` (`levels/mechanics/object_respawner.tscn`), the same
thing Street and Sprawl use for their propane tanks, cabinets and revolver. At the start of **every
round**, in every game mode, the host spawns the objects again and every player sees them.

| Key | Meaning |
|---|---|
| `object_id` | What to spawn: a dropdown of 118 of the game's objects (28 weapons, 25 magazines, 5 melee, 4 medical, 22 utility items incl. grenades and the propane tank, the box, 33 movable props). |
| `respawner` | A group name. Spawns with the same name share one respawner. Leave empty for a spawn of its own. |
| `respawn_all` | For the group: **All of them** (1, default) spawn each round, or **One random one** (0) each round. "One random" on any spawn in the group applies to the whole group. |
| `angle` / `angles` | Rotation. |

Examples:

- A pistol on a table: one `object_spawn`, `object_id` `pm`, no group.
- A random weapon rack: four `object_spawn`s with `respawner` `rack_1`, different weapons, and
  `respawn_all` 0 on one of them. One of the four appears each round.
- Ammo next to it: `object_spawn`s with `respawner` `rack_1_ammo` and the matching magazines.

Place them slightly above the surface (the box is 16 units tall, so its centre sits 8 units up). They're
physics objects, so they drop onto the surface when spawned. Mission items (wallet, duffel bag, VIP
phone...) aren't in the list, because the game modes spawn those themselves.

**Doors** (`door`):

The game's own physics doors, the same ones Firm, Sprawl and Street use. Players push or pull them
open, they swing both ways, they can be shot apart, and they reset every round.

| Key | Meaning |
|---|---|
| `door_type` | Which door: `firm_door_1` (default), `street_door_1`, `street_apartment_door_1` or `sprawl_door_1`. |
| `angle` | Rotation. Turn it 180° to put the hinge on the other side. |

In TrenchBroom it shows as its frame (`firm_doorframe_1`), which the door comes with. Cut a doorway
**64 units wide and 140 tall** and place the entity on the floor in the middle of it. Leave about
54 units clear on each side so it can swing. The fake door props in the game's own list can't be opened.

**Brush entities:**

| Entity | What it does |
|---|---|
| `func_tdm_barrier` | The game's `func_setup_barrier`, but only in Team Deathmatch. |

That's the whole list: `.map` maps only use the game's own resources. Use the game's textures and props, or make a `.pck` map for custom content.

Maps made with **SP Map Loader 1.0.0** (`sp_bandit_spawn`, `sp_light`...) and **SP Editor** are converted
automatically when the game starts, but use the names above for new maps. SP Map Loader's effect entities
(`sp_water`, `sp_waterfall`, `sp_paint`, `sp_text`, `sp_mist`, `sp_rain`) are **not** supported.

### Facing

- Spawnpoints and objectives: set `angle`. Players face the way the arrow points in TrenchBroom.
- Cameras: set `angles` to "pitch yaw roll".
- `object_spawn`: either `angle`, or `angles` for a tilted object (`angles` wins if both are set).
- `door`: set `angle` so the frame lines up with the wall.


## 6. Game modes

| Mode | What the map needs |
|---|---|
| Team Deathmatch, Arena, Freeplay, Undercover | Team spawnpoints (and ideally `random_spawnpoint`s). |
| Hostage | `hostage_spawnpoint`, `hostage_depot`, `duffel_spawnpoint` and `duffel_depot`. |
| VIP | 6+ `capture_point`s, 2+ of them with `use_as_spawn` 1. |

The game's log lists anything missing when the map loads (see section 9). You can also turn modes off
in `map.json` with the game's own flags (`is_vip`, `is_atkdef`, `is_arena`).

## 7. map.json

Every key is optional. Keys with the same name as the game's own level settings mean the same thing.

```json
{
	"name": "My Map",
	"description": "Shown in the lobby.",
	"thumbnail": "my_map.png",

	"date": "12/08/1996",
	"date_verbose": "August 12th, 1996",
	"starting_time": 51790,

	"is_vip": true,
	"is_atkdef": true,
	"is_arena": true,

	"lighting": {
		"environment": "street",
		"sun_color": "#fff4e0",
		"sun_energy": 1.2,
		"sun_height": 40,
		"sun_direction": 0,
		"shadow_distance": 40,
		"ambient_color": "#b6b2a8",
		"ambient_energy": 1.0,
		"fog": true,
		"fog_color": "#8f8a7e",
		"fog_density": 0.5,
		"fog_end": 110,
		"fog_sky": 0.6
	}
}
```

| Key | Meaning |
|---|---|
| `name` | Name in the map list (max 48 characters). Default: the folder name. |
| `description` | Lobby description (max 512 characters). The lobby shows up to five lines of it. |
| `private` | `true` stops the loader sending this map to other players in a lobby. Default: `false`. |
| `thumbnail` | Picture file in the map's folder. Default: `thumbnail.png`, else the first picture in the folder. |
| `date`, `date_verbose` | The in-game date (the game's `Level.date` / `Level.date_verbose`). |
| `starting_time` | In-game clock at the start, in seconds (the game's `Level.starting_time`). 51790 ≈ 14:23. |
| `is_vip`, `is_atkdef`, `is_arena` | The game's own map-list flags (`LevelReference`): `is_atkdef` enables Hostage, TDM, Arena, Undercover and Freeplay; `is_arena` enables TDM, Arena, Undercover and Freeplay; `is_vip` enables VIP. By default `is_atkdef` and `is_arena` are on, and `is_vip` depends on the phones. |
| `lighting.environment` | Sky and post-processing to start from, taken from a built-in map: `street` (default), `district`, `firm`, `firm_day`, `firm_night`, `showers`, `sprawl`. |
| `lighting.sun_*` | Sun colour, brightness, height above the horizon (degrees), compass direction (degrees). |
| `lighting.shadow_distance` | How far sun shadows reach, in metres. |
| `lighting.ambient_*`, `lighting.fog*` | Override the chosen environment's ambient light and fog. Left out = the environment's own value. |

Colours can be `"#rrggbb"` or `"r g b"` (0–255).

## 8. Testing

1. Install the Custom Map Loader mod (see its README).
2. Save your map as `<game folder>\CustomMaps\my_map\my_map.map`.
3. Start the game (maps are read at startup, so restart after big changes), host a lobby and pick the map.

Building happens every time the level loads, so very large maps take longer to load than built-in ones.

To play with friends, host a lobby and select the map. Anyone with the loader who doesn't have it is
asked whether to download it from you. While a map is unfinished, you can add `"private": true` to its
`map.json` so it's never sent. After editing a map, restart the game before hosting: guests get the
version your game loaded at startup.

Friends can only download the map in the main lobby, not between rounds, so wait until everyone has it
before starting. The chat tells you who is still downloading.

## 9. Troubleshooting

Check the game log: `%APPDATA%\Godot\app_userdata\Standard Procedures\logs\godot.log`.
Lines starting with `[CustomMapLoader]` say what was found, what each mode is missing, and how long the
map took to build.

| Problem | Fix |
|---|---|
| Map not in the list | It must be `CustomMaps\<folder>\<file>.map`, not nested deeper. |
| Pink / missing textures in TrenchBroom | Game Path must be your decompiled project folder (with `project.godot` and `map_prod\textures`), and `map_prod` enabled under Map Inspector > Mods. |
| Props show as boxes in TrenchBroom | The project is missing `map_prod\entities\props\*.glb`; re-run GDRE Tools with Full Recovery. |
| Players spawn in the middle of the map | No team spawnpoints were found. |
| Hostage or VIP missing from the mode list | See section 6; the log lists what's missing. |
| Log says `Skipped <map>: too many ...` or `larger than 64 MB` | The map is over a limit; see section 11. |
| Log says `made safe (... dropped)` | Some brushes or entities were invalid and were left out, or an unsafe texture name was replaced. Check for broken brushes in TrenchBroom. |
| Friends aren't offered the map | They need loader 2.2.0 or newer with downloads turned on, and the map can't be `private` or larger than 32 MB (the default limit). |

## 10. What .map maps can't do

`.map` maps only use the game's own resources (textures, props, scenes, sounds and environments), so
they look and play like the built-in maps. That also means:

- No baked occlusion culling (the built-in maps each have a baked `.occ` file), so big maps can run
  slower than built-in ones.
- No hand-tuned lighting: the sun, fog and `light` entities only. (The built-in maps also use real-time
  lights, but placed and tuned by hand in the editor.)
- No custom textures, models, sounds, shaders or effects.

For any of those, build the map in TrenchBroom as usual, then finish it in Godot (in your decompiled
project) with your own content, and export it as a `.pck` map; see the
[.pck guide](https://github.com/Biddera-Dev/Standard-Procedures-TrenchBoom-Kit/wiki/Custom-maps-as-.pck).

## 11. Limits

The loader checks every `.map` before listing it, because maps can come from strangers. Normal maps are
nowhere near these limits.

| What | Limit |
|---|---|
| File size | 64 MB (32 MB to be downloadable in a lobby, by default) |
| Entities / brushes | 20,000 each |
| Faces per brush | 128 (a brush with more is left out) |
| `light`, `object_spawn`, `door` | 256 each |
| `bandit_spawnpoint`, `police_spawnpoint`, `random_spawnpoint`, `capture_point` | 256 each |
| `security_camera`, `ambient_sound` | 64 each |
| `hostage_spawnpoint`, `duffel_spawnpoint`, `wallet_spawnpoint` | 64 each |
| `level_camera`, `hostage_depot`, `duffel_depot` | 16 each |
| `map.json` | 64 KB |

A map over any of these limits isn't listed, and the log says why. There are two exceptions: a brush with
too many faces is just left out, and a `map.json` that's too big is ignored.
