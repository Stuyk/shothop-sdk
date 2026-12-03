# Models and skins

Change how anything in the game looks: robots, turrets, weapons, pickups, traps, props, even gibs. Two ways to do it:

| You want to | Do this | Needs Blender |
|---|---|---|
| Recolour or repaint something | Export its texture, paint it, drop the `.png` in `replace/` | No |
| Change its shape, or animate it differently | Drop a `.glb` or `.gltf` in `replace/` | Yes (or any glTF tool) |

Both are loose files in a `replace/` folder. No `.pck`, no Godot, no build step.

**Both are cosmetic, so leaderboards, ghosts and achievements stay on.** Hitboxes, timings and damage never change. A tiny robot model is still a full-size robot to your bullets.

Replacements load once at startup. **Restart the game** after adding or changing one.

## Where the files go

Same two folders as sound and texture replacements ([more](assets.md#replace-built-in-sounds-textures-and-models)):

| Folder | Use it for |
|---|---|
| `replace/` inside your mod | Replacements you share as part of a mod |
| `replace/` next to `mods/` and `maps/` | Your own tweaks for the whole game, no mod needed. **Wins over every mod** |

Two mods replacing the same model? Higher `priority` wins. Your own `replace/` folder beats them all. `mod path` prints where it is.

## Repaint a texture (no Blender)

1. Find the texture:

   ```
   shothop --headless -- mod textures robot
   ```

2. Export it as a PNG:

   ```
   shothop --headless -- mod export-texture robot_BaseColor
   ```

   It lands in `exported_textures/robot_BaseColor.png` next to your `mods` folder. Give a second argument to save it somewhere else: `mod export-texture robot_BaseColor C:/Users/you/Desktop/robot.png`.

3. Paint over it. Keep the size and the layout: the model's UVs decide which pixel lands where.
4. Save it as `replace/robot_BaseColor.png` and restart the game.

The export works on any built-in texture: model skins, brush textures, UI. Compressed textures are unpacked for you.

### Campaign zone colours

The campaign tints enemies differently in each zone (`alpha_*`, `bravo_*`, `charlie_*` maps). **Replace an enemy's base texture and your skin shows in every zone instead.** The zone tint steps aside for it.

Want to change just one zone's look? Replace that zone's texture instead, like `replace/robot_BaseColor_bravo.png`. `mod textures robot_BaseColor` lists them all.

## Replace a model

1. Find the model:

   ```
   shothop --headless -- mod models
   shothop --headless -- mod models robot
   ```

   Replaced models are marked `(replaced)`.

2. Export the original as a starting point:

   ```
   shothop --headless -- mod export-model robot_melee
   ```

   You get `exported_models/robot_melee.glb` next to your `mods` folder, with the skeleton and every animation. Import it in Blender (**File** → **Import** → **glTF 2.0**).

3. Change it. Keep the same bones if you want the game's animations to keep working.
4. Export from Blender as **glTF 2.0** (`.glb` is easiest) and save it as `replace/robot_melee.glb`.
5. Restart the game.

Every place that model shows up now uses yours.

Working example: [`example_model_swap`](../examples/mods/example_model_swap) (gold melee robots, with a sidecar file).

### Model names

Most models use their file name: `robot_shooter`, `shotgun`, `cat`, `medkit`. A few have messy file names, so they get a short name too:

| Short name | Replaces |
|---|---|
| `robot_melee` | `assets/models/robot_melee/robot` |
| `robot_flamethrower` | `assets/models/robot_flamethrower/robot_flamethrower_joined` |
| `robot_gas` | `assets/models/robot_gas/robot_gas_baked` |
| `robot_spider` | `assets/models/robot_spider/robot_spider_uv` |
| `mine_bot` | `assets/models/mine_bot/mine_bot_FULL_JOINED` |
| `enemy_flying_electric` | `assets/models/enemy_flying_electric/enemy_flying_electric_UV_PAINT` |
| `trap_landmine` | `assets/models/trap_landmine/trap_landmine_joined` |
| `computer_chip` | `assets/models/pickups/computer_chip/computer_chip_joined` |
| `kinetic_battery` | `assets/models/pickups/kinetic_battery/kinetic_battery_joined` |
| `fuse` | `assets/models/fuse/fuse_new` |

Either name works: `replace/robot_melee.glb` and `replace/robot.glb` both hit the melee robot. The short name is safer, since a plain file name hits **every** model with that name.

Want exactly one file? Copy the game's folder path, the same as for textures:

```
replace/assets/models/robot_melee/robot.glb
```

### Animations

- **An animation in your `.glb` with the same name as the game's replaces it.** `mod export-model` shows you the names (`idle-full`, `run-full`, `attack1-full` and so on).
- **Animations you leave out come from the original model**, as long as your skeleton has the same bone names. So you can re-model a robot and keep every animation without touching them, or replace just the attack.
- Blender writes `LowerArrm.L`, glTF sometimes writes `LowerArrm_L`. Both match.
- Lost a loop setting on export? Looping animations keep looping anyway.

Different skeleton, like a Mixamo rig? Map the names in a sidecar file (below).

### Models with no skeleton

A plain static mesh works too. It doesn't animate, and nothing breaks. Good for pickups, props and weapons. On an enemy it just slides around frozen, which can be funny.

## The sidecar file

Put a `.json` with the same name next to your model to adjust it: `replace/robot_melee.json` beside `replace/robot_melee.glb`. Every field is optional.

```json
{
  "scale": 1.0,
  "offset": [0, 0, 0],
  "rotation_deg": [0, 0, 0],
  "inherit_animations": true,
  "bone_map": { "Neck": "mixamorig_Head", "LowerArrm.L": "mixamorig_LeftForeArm" },
  "animation_map": { "idle-full": "Idle", "run-full": "Run", "attack1-full": "Slash" }
}
```

| Field | Default | What it does |
|---|---|---|
| `scale` | `1.0` | Multiplies the original's size. One number, or `[x, y, z]` |
| `offset` | `[0, 0, 0]` | Moves the model from where the original sat, in metres |
| `rotation_deg` | `[0, 0, 0]` | Turns the model from the original's rotation, in degrees. Facing backwards? Try `[0, 180, 0]` |
| `inherit_animations` | `true` | `false` stops the game filling in animations your model doesn't have |
| `bone_map` | none | Game bone name → your bone name. Lets the original animations drive a different skeleton |
| `animation_map` | none | Game animation name → your animation name. Lets your clips play under the game's names |

`mod check` tells you when the sidecar isn't valid JSON.

## Rules

- **Use `.glb` or `.gltf`.** Other formats (`.blend`, `.fbx`, `.obj`) are ignored.
- **Keep it about the same size as the original.** Use `scale` to fix it rather than re-exporting.
- **Textures go inside the `.glb`.** Blender embeds them when you export as `.glb`.
- Keep the poly count sensible. A model that's 50 times heavier than the original costs frames when 20 of them spawn.
- `mod check` loads every model in `replace/` and tells you if one won't load or doesn't match any built-in name.

## Check it

```
shothop --headless -- mod check replace
shothop --headless -- mod check your_mod
```

```
== your_mod (.../mods/your_mod)
  ok    replace/: 0 sound(s), 1 texture(s) and 1 model(s) replaced
```

`mod list` also counts replaced models at the bottom.

Something wrong? See [Troubleshooting](troubleshooting.md#my-replacement-model-doesnt-show-up).
