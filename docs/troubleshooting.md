# Troubleshooting

**Start with `mod check`.** Most problems show up there with the exact file and line.

```
shothop --headless -- mod check
```

Still stuck? The game writes everything to a log. `mod path` prints where it is. Search it for `Mods:`.

## My mod doesn't show up

1. Run `mod list`. If it says `ERROR`, the reason is right there.
2. Check the folder depth. You need `mods/neon_pack/mod.json`. Unzipping often makes `mods/neon_pack/neon_pack/mod.json`.
3. `"enabled": false` in `mod.json`? Run `mod enable neon_pack`.
4. Added it while the game was open? Hit **REFRESH** in CUSTOM MAPS.

| `mod list` says | Fix |
|---|---|
| `no mod.json` | Add one. `mod new` makes a correct one you can copy |
| `mod.json is empty or not a JSON object` | Broken JSON. A missing comma or quote. Paste it into any JSON validator |
| `id '...' must be letters, digits and underscores` | No spaces, dashes or capitals in `id` |
| `duplicate id` | Two mods share an `id`. Rename one |

## My map isn't in CUSTOM MAPS

- It has to end in `.map` and sit in your mod's `maps/` folder (or the plain `maps/` folder).
- Folders and files with `autosave` in the name, and anything in a `z_archived` folder, are skipped on purpose. TrenchBroom's autosaves go there.

## My map loads but something's missing

| Symptom | Likely cause |
|---|---|
| You fall forever | No `info_player_spawn`, or `kill_depth` above your floor |
| A wall shows the placeholder texture | Texture not found. `mod check` lists which |
| An entity is just gone | Its class name changed between game versions. `mod check` flags it, `mod entities` lists real names |
| No sound from an entity | Sound name typo, or the file isn't `.ogg`/`.wav`/`.mp3`. `mod check` flags it |
| Finishing the level does nothing | Your portal needs `use_round_complete_screen` set to `1` |

## My sector isn't in the lounge terminal

- It's under **SECTOR DATA**, below the campaign sectors.
- The button stays locked until at least one of its levels has a map installed. `mod check` reports levels with no map.
- Sector ids `alpha`, `bravo`, `charlie` and `delta` belong to the campaign and are ignored.

## My replacement doesn't show up

1. Restart the game. `replace/` only loads at startup.
2. The file name has to match exactly. `mod sounds <part of the name>` shows the real names, and `mod check` flags files that match nothing.
3. Sounds: use `.ogg`. `.wav` and `.mp3` miss sounds the game loads early.
4. Textures look stretched or blurry? Match the original's size. `mod check` tells you the size it expects.
5. Hearing the original some of the time? There are more variations (`_b`, `_c` ...). Replace them all.
6. Changed the wrong copy, or too many? A plain name hits every file with that name. Mirror the game's folder path to hit just one ([how](assets.md#one-file-or-every-file-with-that-name)).

## My replacement model doesn't show up

1. Restart the game. `replace/` only loads at startup.
2. Run `mod check replace` (or `mod check <your mod>`). It says if the name matches nothing or the file won't load.
3. `.glb` or `.gltf` only. Export from Blender as **glTF 2.0**.
4. Not sure of the name? `mod models <part of the name>`. Some models have short names, like `robot_melee` ([list](models.md#model-names)).
5. Way too big, too small, sunk into the floor or facing backwards? Fix it with `scale`, `offset` or `rotation_deg` in a sidecar `.json` ([how](models.md#the-sidecar-file)).
6. Model stands still or T-poses? Your bone names don't match the original's. Rename them, or map them with `bone_map`.
7. Wrong animation playing? Name your clips like the game's, or map them with `animation_map`.
8. Custom enemy skin only shows in some campaign zones? Replace the base texture (`robot_BaseColor.png`), not a zone one (`robot_BaseColor_bravo.png`).

## My tuning does nothing

1. Restart the game. Tuning only loads at startup.
2. Run `mod check`. Unknown keys and wrong types are skipped.
3. `nodes.json` value valid but no effect? The object sets that property itself on spawn. See [Tuning](tuning.md#when-nodesjson-does-nothing).

## No leaderboard scores or achievements

That's tuning. Any `data/game_const.json` or `data/nodes.json` in an enabled mod turns off leaderboards, ghosts and achievements. The main menu names the mod at the top, and so does `mod list`. Run `mod disable <id>` for clean runs.

Sound, texture and model replacements never do this.

Custom levels never post Steam leaderboard scores. Only the campaign does.

## The mod tools print nothing (Windows)

Use `shothop.console.exe`, not `shothop.exe`. See [Mod tools](cli.md#find-the-game).

## My Workshop upload failed

- **Steam is not running:** start the Steam client, log in, and re-run `mod publish`.
- **Disallowed file error:** remove any script, executable or Godot resource file (`.gd`, `.tscn`, `.tres`, `.res`, `.import`, `.pck`). Only data files are allowed ([list](workshop.md#allowed-files)).
- **Other players can't see it:** accept the [Steam Workshop Legal Agreement](https://steamcommunity.com/sharedfiles/workshoplegalagreement) or check `--visibility` (`public` vs `friends`/`private`).
- **Preview image rejected:** keep `preview.png` / `--preview` under 1 MB.

## HTTP 418 when loading a custom map

Shothop scans custom `.map` files before loading and stops with **HTTP 418** if the raw `.map` text references a script extension (`.bat`, `.ps1`, `.sh`, `.py`, `.js`, etc.) or a base64-encoded string longer than 25 characters. Run `mod check <id>` to see the exact file and reason.
