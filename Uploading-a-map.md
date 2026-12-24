# Uploading a Custom Map

This guide covers how to package a map for upload to Nexus Mods, Thunderstore (or anywhere else) so it works with the **Custom Map Loader**.

## The short version

- Upload **one folder named after your map**, containing only that map's files.
- **Don't include the Custom Map Loader** in your upload, so people always get the latest safe version of it. List it as a requirement/dependency instead:
  - Nexus Mods: https://www.nexusmods.com/standardprocedures/mods/48
  - Thunderstore: https://thunderstore.io/c/standard-procedures/p/SDMapLoader/CustomMapLoader/

## Folder structure

Your download should contain a single folder. Players drop that folder into the `CustomMaps` folder next to the game's exe.

### A `.map` map (built from TrenchBroom)

```
MyMap/
├── MyMap.map        (required) the TrenchBroom map
├── map.json         (optional) name, description, date/time, lighting, mode flags
└── thumbnail.png    (optional) picture shown in the map list
```

### A `.pck` map (exported from Godot)

```
MyMap/
├── MyMap.pck        (required) the exported pack (a .zip pack also works)
├── map.json         (optional) name, description, thumbnail, level_reference, download_url
└── thumbnail.png    (optional) overrides the thumbnail inside the pack
```

Once installed, the player's game folder looks like this:

```
Standard Procedures/
├── Standard_Procedures.exe
├── override.cfg            ← from the Custom Map Loader
├── mods/                   ← from the Custom Map Loader
└── CustomMaps/
    ├── MyMap/              ← your upload
    └── SomeoneElsesMap/
```

### Rules

- **One map per folder.** The loader uses the first `.map` or `.pck` it finds in each folder. If a folder has both, it uses the `.pck`.
- **Name the folder after your map.** It's the fallback display name when `map.json` doesn't set `"name"`, and it sets the map's position in the list, which is sorted by folder name.
- **Keep everything at the top level of your map folder.** The loader doesn't search subfolders, and it only looks one folder deep inside `CustomMaps`. That means `CustomMaps/MyMap/MyMap.map` works, but `CustomMaps/MyMap/MyMap/MyMap.map` doesn't.
- **Only include files your map needs.** Leave out TrenchBroom autosaves (`autosave/`), `.bak` files, extra pictures (the loader may pick one as the thumbnail), and source files.
- **Don't include game files.** `.map` maps already use the game's own textures and models. For `.pck` maps, check that your pack isn't bundling copies of game files (see the PCK guide's export filters).
- **Thumbnails** are picked in this order: the file named in `map.json` `"thumbnail"`, then `thumbnail.png`, then the first picture in the folder alphabetically. Name yours `thumbnail.png` to be safe. Use `.png` or `.jpg`: `.webp` works for you, but isn't sent to players who download your map in a lobby.

### Packaging the archive

Zip the map folder itself, so the archive opens straight to `MyMap/`:

```
MyMap_v1.0.zip
└── MyMap/
    ├── MyMap.map
    ├── map.json
    └── thumbnail.png
```

Don't zip a whole `CustomMaps/` folder or the game folder. Players extract into `CustomMaps`. (Thunderstore is different: its packages need a `CustomMaps/` folder. See [Setting the dependency on Thunderstore](#setting-the-dependency-on-thunderstore).)

## Don't bundle the Custom Map Loader

Your upload should **not** contain `override.cfg`, the `mods/` folder, or anything from the Custom Map Loader. Link to it as a requirement instead.

Why:

- **Bundled copies go out of date.** When the loader gets fixes or new features, every map that bundled an old copy would overwrite the player's newer version when installed.
- **Version mismatches break multiplayer.** Players in a lobby should all run the same loader. One source keeps everyone on the same version.
- **Conflicts and support headaches.** Several maps each shipping their own `mods/` folder means files overwriting each other, and bug reports that are really about an old loader copy.
- **Credit and updates stay in one place.** Players get loader updates from one page, and you only have to update your map when your map changes.

### Setting the requirement on Nexus Mods

1. When uploading or editing your mod, open the **Requirements** section of the mod page setup.
2. Under **Nexus requirements**, search for and add **Custom Map Loader**
   (https://www.nexusmods.com/standardprocedures/mods/48).
3. Optionally add a note such as "Needed to load custom maps."

Nexus then shows players the requirement and prompts them when they download your map.

It's also worth putting a line in your description:

> **Requires** [Custom Map Loader](https://www.nexusmods.com/standardprocedures/mods/48).
> Install it first, then extract this folder into `Standard Procedures/CustomMaps/`.

### Setting the dependency on Thunderstore

Thunderstore reads dependencies from the `manifest.json` in your package, so you set this in a file, not on the website.

The loader's package is https://thunderstore.io/c/standard-procedures/p/SDMapLoader/CustomMapLoader/. Its dependency string is `SDMapLoader-CustomMapLoader-<version>`, which is the team name, the package name and the version, joined by dashes. Put it in your map's `manifest.json`:

```json
{
    "name": "MyMap",
    "version_number": "1.0.0",
    "website_url": "",
    "description": "A custom map for Standard Procedures.",
    "dependencies": [
        "SDMapLoader-CustomMapLoader-2.2.2"
    ]
}
```

- Use the **current version** shown on the loader's Thunderstore page. It's the minimum version your map needs, and mod managers install that version or newer.
- `name` may only contain letters, numbers and underscores (no spaces). `version_number` must be `Major.Minor.Patch`.
- `description` is limited to 250 characters.

A Thunderstore upload is a zip that needs `manifest.json`, `README.md` and a 64x64 `icon.png` at its root, next to your map folder:

```
MyMap_1.0.0.zip
├── manifest.json
├── README.md
├── icon.png
└── CustomMaps/
    └── MyMap/
        ├── MyMap.map
        ├── map.json
        └── thumbnail.png
```

The map folder sits inside `CustomMaps/`, the same way the loader's own package ships its `CustomMaps` folder, so it lands next to the game's exe.

Thunderstore and mod managers then show the loader as a dependency and install it automatically with your map. Mention it in your `README.md` too, for people installing by hand.

### Adding a download link to a `.pck` map

`.pck` maps are never sent between players, but from loader version 2.2.2 you can show players where to get yours. Add your map's page to its `map.json`:

```json
{
    "name": "My Map",
    "download_url": "https://www.nexusmods.com/standardprocedures/mods/123"
}
```

When the host picks your map, anyone who doesn't have it gets a popup with the link. It opens in their browser if they click it. The loader never downloads anything from it.

- **Link to your mod page**, not straight to a file. The popup warns players that nobody has checked the link and shows the site's name, so a site they know helps.
- **It must be a normal `https://` link** of up to 300 characters. Links with IP addresses, logins, spaces or non-English letters are ignored, and the loader's log says so.
- **The `.pck` must be in its own folder** with the `map.json`. A `.pck` placed directly in `CustomMaps` can't have a link.
- **The host and the player both need loader 2.2.2 or newer.** Otherwise, the player is only told that they need to install the map.
- **`.map` maps don't need this**, because players can get them from the host.

**Players:** the link comes from the host's files, and anyone can edit those. Only open it if you trust the host and know the site. A `.pck` can run any code on your computer.

### What the host sees in the map list

From loader version 2.2.2, each custom map says whether other players can get it:

| Label | Meaning |
|---|---|
| `Can be sent to players` | A `.map` that players can download from the host in the lobby |
| `Players must install it` | A `.pck`, a private `.map`, or a `.map` over the host's size limit |
| `Everyone needs the same mod` (yellow) | Added by another mod instead of through `CustomMaps`, so the loader can't check who has it |

If your map shows up in yellow, put it in `CustomMaps` instead of adding it to the game's map list with your own mod. Yellow maps only work online if everyone has the same map mods, and players may otherwise load the wrong map or get stuck loading.

## Sharing in lobbies

From loader version 2.2.0, players can get a `.map` map straight from the host. When the host selects a map a guest doesn't have, the guest is asked whether to download it. The `.map`, `map.json` and thumbnail are sent.

- **Downloads only happen in the main lobby**, not during a match or between rounds. Someone who joins mid-match without the map is sent back to the menu, and can download it by rejoining once the host is back in the main lobby.
- **Only the selected map is shared.** Guests can't see or download the host's other maps.
- **`.pck` maps are never sent**, because they can contain scripts. Players have to install those themselves, but you can [show them a download link](#adding-a-download-link-to-a-pck-map).
- **Anyone hosting your `.map` can pass it on this way.** To stop the loader sending it, add this to its `map.json`:

```json
"private": true
```

This only stops the loader. It can't stop people sharing the files themselves, or removing the line.


## Install instructions to copy into your mod page

```
1. Install the Custom Map Loader:
   Nexus Mods:   https://www.nexusmods.com/standardprocedures/mods/48
   Thunderstore: https://thunderstore.io/c/standard-procedures/p/SDMapLoader/CustomMapLoader/
2. Extract this download into the CustomMaps folder next to the game's exe
   (Standard Procedures/CustomMaps/). You should end up with
   CustomMaps/MyMap/MyMap.map (or MyMap.pck).
3. Launch the game. The map appears at the end of the level list.

Multiplayer: everyone in the lobby needs the Custom Map Loader and this map.
If it's a .map map, players without it can download it from the host in the
lobby. If it's a .pck map, everyone has to install it themselves. The lobby
may show a download link for it.

```

## Updating your map

- Keep the **same folder name** between versions so players' updates replace the old folder cleanly. Tell players to delete the old folder first, so leftover files (like an old thumbnail) don't hang around.
- Any change to the `.map` or `.pck` file changes the map's fingerprint, so players need **the same version** as the host. With a `.map`, anyone on another version is offered the host's version in the lobby. With a `.pck`, they have to update it themselves.
- Players who downloaded an older version in a lobby may see both versions in their list for a while. Changing `"name"` in `map.json` (for example "My Map v2") makes them easy to tell apart.

