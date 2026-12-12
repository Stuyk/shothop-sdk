# Steam Workshop

Players can browse, subscribe to and toggle mods on the [Shothop Steam Workshop](https://steamcommunity.com/app/4298650/workshop/) or right inside Shothop. Creators upload and update straight from the mod tools.

## Installing Workshop mods (players)

1. Launch Shothop through Steam.
2. Open **MODS** on the main menu.
3. Switch to **BROWSE WORKSHOP** (click the tab, or press `Q` / `E`, or `LB` / `RB` on a controller).
4. Filter by search, **SORT** or **TAG**, pick a mod to inspect it on the right, and hit **SUBSCRIBE & INSTALL**.

Steam downloads it into its own Workshop folder. Switch back to **LOADED MODS** to see it tagged `[WORKSHOP]`.

- Turning a Workshop mod off in **LOADED MODS** saves your preference locally (`user://mods_state.json`) without touching Steam's files, so mod updates won't reset your toggle.
- If a mod changes gameplay tuning (`data/`) or replaces assets (`replace/`), an orange banner appears at the top with a **RESTART** button. Hit it to relaunch Shothop with the change active.

## Publishing your mod (creators)

Make sure the Steam client is open and logged in, then run:

```
shothop --headless -- mod publish neon_pack --note "First release"
```

What happens:

1. `mod publish` runs security checks and `mod check neon_pack` first. Fix any `ERROR` lines before uploading.
2. On the first upload, Steam assigns a Workshop ID and saves it to `mods/neon_pack/workshop.json`. Keep that file: every future `mod publish neon_pack` updates the same Workshop item instead of making a duplicate.
3. Tags are set automatically from your mod's folders:

| Folder or file | Workshop tag |
|---|---|
| `maps/` | `Maps` |
| `audio/` | `Audio` |
| `music/` | `Music` |
| `textures/` | `Textures` |
| `replace/` | `Replacements` |
| `locale/` | `Translations` |
| `data/game_const.json` or `data/nodes.json` | `Gameplay Tuning` |

4. When it finishes, it prints the Steam Workshop URL.

If this is your first Workshop upload on Steam, Valve may ask you to accept the [Steam Workshop Legal Agreement](https://steamcommunity.com/sharedfiles/workshoplegalagreement) before other players can see it. The command tells you if that's needed.

## Options

```
shothop --headless -- mod publish <id> [--note "changelog"] [--visibility public|friends|private|unlisted] [--preview path.png]
```

| Flag | Default | What it does |
|---|---|---|
| `--note` / `-m` | empty | Changelog shown on the Workshop item's Change Notes tab |
| `--visibility` / `-v` | `public` | `public`, `friends`, `private` or `unlisted` |
| `--preview` / `-p` | auto | Custom thumbnail image (`.png` or `.jpg`, under 1 MB) |

### Preview image

If you don't pass `--preview`, `mod publish` looks in your mod folder in this order:

1. `preview.png`, `preview.jpg`, `preview.jpeg` or `icon.png` in the mod root.
2. The first `.png` or `.jpg` screenshot inside `maps/`.
3. A 256x256 fallback generated from Shothop's icon.

Drop a `preview.png` (16:9, under 1 MB) in your mod root so it looks good in both Steam and the in-game browser.

## Allowed files

Mods are data only. `mod check`, `mod zip` and `mod publish` all reject any file outside this list:

```
.json  .map  .ogg  .wav  .mp3  .png  .jpg  .jpeg  .webp  .bmp  .tga  .glb  .gltf  .bin  .md  .txt
```

Scripts, executables, Godot `.gd`/`.tscn`/`.tres`/`.res`/`.import`/`.pck` files, glTF files with external `..` or URL references, and `.map` files referencing script extensions or long base64 strings are blocked.
