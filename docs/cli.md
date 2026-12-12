# Mod tools

Shothop has mod tools built into the game. You run the game from a terminal with `-- mod` and a command. It does the thing, prints the result, and closes. No window, no menu.

```
shothop --headless -- mod help
```

- `--headless` keeps the game window from opening.
- `--` separates the game's own options from yours. **Don't skip it.**
- `mod <command>` is the tool you want.

## Find the game

In Steam, right-click **Shothop**, then **Manage** → **Browse local files**. That folder has the game file you run.

| OS | Run this file | Example |
|---|---|---|
| Windows | `shothop.console.exe` | `.\shothop.console.exe --headless -- mod help` |
| Linux | `shothop.x86_64` | `./shothop.x86_64 --headless -- mod help` |

**On Windows use `shothop.console.exe`, not `shothop.exe`.** The normal exe can't print to a terminal, so you'd see nothing.

Open a terminal in that folder:

- **Windows:** in the folder, click the address bar, type `powershell`, hit Enter.
- **Linux:** right-click the folder and pick **Open in Terminal**.

The examples below write `shothop` for short. Use the file from the table.

Each command takes a few seconds, since it's the whole game starting up.

## Commands

| Command | What it does |
|---|---|
| `mod help` | Lists every command |
| `mod path` | Prints where your mods, maps, replace folder and logs live |
| `mod new <id> [name]` | Makes a mod with a starter map you can play right away |
| `mod list` | Lists installed mods and whether they loaded |
| `mod check [id\|maps\|replace]` | Checks a mod, your maps folder, your replace folder, or everything |
| `mod enable <id>` | Turns a mod on |
| `mod disable <id>` | Turns a mod off without deleting it |
| `mod zip <id> [out.zip]` | Packs a mod into one zip to share |
| `mod publish <id> [options]` | Uploads or updates a mod on Steam Workshop (`--note`, `--visibility`, `--preview`) |
| `mod keys [filter]` | Lists every tuning key and its default |
| `mod classes [filter]` | Lists class names for `data/nodes.json` |
| `mod props <Class>` | Lists one class's properties and defaults |
| `mod textures [filter]` | Lists built-in textures with their folder, marks ones being replaced |
| `mod export-texture <name> [out.png]` | Saves a built-in texture as a `.png` so you can repaint it |
| `mod sounds [filter]` | Lists built-in sounds with their folder, marks ones a mod replaced |
| `mod models [filter]` | Lists built-in 3D models and their short names, marks ones being replaced |
| `mod export-model <name> [out.glb]` | Saves a built-in model as a `.glb` (skeleton and animations included) to start from in Blender |
| `mod export-locale [out.json]` | Exports every translatable UI string and email into a JSON template for translation mods |
| `mod weapons [filter]` | Lists loaded custom weapons, their slot numbers, fire modes, and map scope |
| `mod entities [filter]` | Lists entity names your maps can use |

`[filter]` is optional. It keeps lines containing that text, upper or lower case.

## mod new

```
shothop --headless -- mod new neon_pack "Neon Pack"
```

The id is lowercase letters, digits and underscores. It's the folder name, so pick something that won't clash with someone else's mod. The name is what players see. Leave it out and you get the id in title case.

You get:

```
mods/neon_pack/
  mod.json             a sector called "Neon Pack" with one level
  README.md            short notes for you
  maps/neon_pack_01.map    a floor, a light and a spawn point
  maps/neon_pack_01.json   title and description for the map list
  audio/  music/  textures/  replace/  data/
```

**It's playable right now.** Start Shothop, open **CUSTOM MAPS** and pick **Neon Pack 01**.

## mod check

```
shothop --headless -- mod check neon_pack
```

Run this before you share anything. It reads every map and data file and tells you exactly what's wrong:

```
== neon_pack (C:/Users/you/AppData/Roaming/Godot/app_userdata/Shothop/mods/neon_pack)
  ERROR neon_01.map: unknown entity 'pickup_ammo_shotgun_permanent_shotgun' (see: mod entities)
  ERROR neon_01.map: texture 'NEON_WALL' not found (built-in or in textures/)
  ok    neon_02.map: entities and textures ok
  ok    sector 'neon': 2 level(s)
  ERROR game_const: CONTROLLED_SHOOTER_HEALTH expects float like 10.0
  warn  tuning is on: leaderboards, ghosts and achievements are off while this mod is enabled

3 error(s), 1 warning(s)
```

What it checks:

1. `mod.json` reads and has a valid id.
2. Every entity in your maps exists in this version of the game.
3. Every brush texture is built in or in your `textures/`.
4. Every sound your entities name (`audio_name`, `audio_path`, `sound_name`, `file_path`) exists.
5. Portals point at maps that are installed.
6. Each map has an `info_player_spawn`.
7. Every level listed in a sector has a map.
8. Music files can be read.
9. Every file in `replace/` matches a built-in sound, texture or model, the replacement took, and texture sizes match.
10. Every `.glb`/`.gltf` in `replace/` loads, its sidecar `.json` (if any) is valid, and `.gltf` files don't use unsafe external paths.
11. Tuning keys and values are real and the right type, and `data/nodes.json` doesn't target protected engine classes or path/script properties.
12. Every file in the mod has an allowed data-only extension, and `.map` files pass the `HTTP 418` safety scan.
13. Every `locale/*.json` file is valid JSON with a valid `locale` code, `name`, `font` hint, and `strings` object.
14. Every `weapons/*.json` file is valid JSON with valid `id`, `.glb`/`.gltf` model, audio, crosshair, effects, VFX, `procedural_animations`, `camera_effects`, and action pipeline ops.

Leave out the id to check every mod at once. It exits with code 1 when it finds errors, so you can use it in scripts.

## mod zip

```
shothop --headless -- mod zip neon_pack
```

Makes `mods/neon_pack.zip` with your mod folder inside. Runs the security check first and blocks packing if disallowed files are present. Give it a second argument to save it somewhere else:

```
shothop --headless -- mod zip neon_pack C:/Users/you/Desktop/neon_pack.zip
```

Players unzip it into their mods folder. Done.

## mod publish

```
shothop --headless -- mod publish neon_pack --note "First release"
```

Uploads a local mod to Steam Workshop (requires the Steam client to be open and logged in). Runs security checks and `mod check` first, auto-tags your mod from its folders, and saves the Workshop item ID to `workshop.json` so future runs update the same item.

Optional flags:

- `--note "..."` / `-m "..."`: changelog text for the Workshop page.
- `--visibility public|friends|private|unlisted` (default: `public`).
- `--preview path.png`: custom thumbnail image under 1 MB (otherwise uses `preview.png`, first map screenshot, or a fallback icon).

Full walkthrough in [Steam Workshop](workshop.md).

## Looking stuff up

You don't have the game's source, so these tell you the real names:

```
shothop --headless -- mod textures metal
shothop --headless -- mod sounds door
shothop --headless -- mod models robot
shothop --headless -- mod entities enemy
shothop --headless -- mod keys SHIELD
shothop --headless -- mod classes Pad
shothop --headless -- mod props JumpPad
```

`mod keys` also shows when an installed mod has changed a value:

```
CONTROLLED_SHOOTER_HEALTH                     10.0   (mods set 20.0)
```

## Exporting textures and models

Want to repaint or remodel something? Export the original and start from that:

```
shothop --headless -- mod export-texture robot_BaseColor
shothop --headless -- mod export-model robot_melee
```

| Command | Saves to (next to `mods/`) |
|---|---|
| `mod export-texture <name>` | `exported_textures/<name>.png` |
| `mod export-model <name>` | `exported_models/<name>.glb` |

Add a path as the second argument to save it somewhere else. If a name matches more than one file, the command lists them: pass the folder path instead, like `mod export-texture assets/models/pickups/revolver_ammo/base_brass`.

Paint or edit it, then drop it in `replace/` with the same name. The whole walkthrough is in [Models and skins](models.md).

## Other things you can do

- `mod disable neon_pack` before you test something without it. `mod enable neon_pack` brings it back.
- `mod list` after installing someone's mod, to make sure it loaded. The bottom lines count replaced sounds, textures and models, and say if any tuning is turning leaderboards off.
- `mod path` when you can't find your mods folder.
