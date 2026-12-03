# example_model_swap

Replaces a built-in 3D model. Copy this folder into your **mods** folder and restart the game. Every melee robot is now gold with cyan lights, in the campaign and in custom maps.

| File | What it does |
|---|---|
| `replace/robot_melee.glb` | The new model. `robot_melee` is the melee robot's short name (`mod models robot` lists it) |
| `replace/robot_melee.json` | Optional sidecar. Every value here is the default, so it changes nothing. Edit `scale`, `offset` or `rotation_deg` to see it move |

The model started as `mod export-model robot_melee`, so it has the same skeleton and the same 12 animations as the original. The game plays them as normal.

Make your own the same way:

1. `shothop --headless -- mod export-model robot_melee`
2. Open `exported_models/robot_melee.glb` in Blender, change it, export as glTF 2.0 (`.glb`).
3. Save it as `replace/robot_melee.glb` and restart.

Swap in any other model name from `mod models`. The full guide is [Models and skins](../../../docs/models.md).

Cosmetic, so leaderboards and achievements stay on. Hitboxes don't change. Run `mod disable example_model_swap` to get the original robot back.
