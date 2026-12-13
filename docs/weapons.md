# Custom weapons

Add new guns and melee weapons to Shothop with a `.glb` viewmodel, audio files, and one JSON file. No scripts, no `.pck`, no build step.

Custom weapons are **additive** (Quake style):

- Built-in **Shotgun** (slot `1`) and **Revolver** (slot `2`) stay untouched.
- Enabled custom weapons append to slots `3`–`9` (and `0` for slot 10), selectable by number keys, scroll wheel, or controller bumpers.
- **Custom maps only.** Custom weapons never load or unlock on official campaign maps or in the lounge.
- Any enabled mod with `weapons/*.json` flags the session as modded (Steam leaderboards, ghost saving, and achievements are turned off while it is enabled) and requires a restart after toggling.

## Layout

Put one `.json` per weapon inside your mod's `weapons/` folder:

```
mods/
  my_weapon_mod/
    mod.json
    weapons/
      rocket_launcher.json
    models/
      rocket_launcher.glb
    audio/
      rocket_fire.ogg
      rocket_draw.ogg
    crosshairs/            optional custom .png crosshair
```

## Minimal example

```json
{
  "id": "rocket_launcher",
  "name": "ROCKET LAUNCHER",
  "short_name": "ROCKET",
  "grant": "always",
  "model": "models/rocket_launcher.glb",
  "model_offset": [0.24, -0.22, -0.44],
  "model_rotation_deg": [0.0, 0.0, 0.0],
  "model_scale": [1.0, 1.0, 1.0],
  "muzzle_node": "Muzzle",
  "barrel_mesh": "Barrel",
  "audio": {
    "fire": "rocket_fire",
    "draw": "rocket_draw"
  },
  "hud": {
    "style": "heavy",
    "accent_color": "#e85d22",
    "ammo_suffix": "ROCKETS",
    "crosshair_style": "brackets",
    "gauge_mode": "cooldown",
    "gauge_label": "TUBE"
  },
  "ammo": {
    "clip_size": 4,
    "start_ammo": 4,
    "auto_reload": false,
    "pickup_gain": 1
  },
  "effects": ["shared_ammo_pickups"],
  "fire": {
    "mode": "semi",
    "projectile_type": "rocket",
    "fire_rate_ms": 850,
    "damage": 42.0,
    "speed": 42.0,
    "explosion_radius": 4.5,
    "explosion_damage": 35.0,
    "rocket_jump_impulse": 14.5
  }
}
```

## Top-level fields

| Field | Default | What it does |
|---|---|---|
| `id` | file name | Unique lowercase weapon ID (`shotgun` and `revolver` are reserved) |
| `name` | `id` | Display name shown on the HUD and weapon pickup prompts |
| `short_name` | `name` | Compact label for the HUD slot strip when 3+ weapons are equipped |
| `grant` | `"always"` | `"always"` grants on custom map load; `"pickup"` requires a `pickup_custom_weapon` entity in the map |
| `allowed_maps` | `[]` | Optional list of custom map file stems (without `.map`) this weapon is allowed on. Empty = all custom maps (official maps are always blocked) |
| `model` | `""` | Mod-relative `.glb` or `.gltf` viewmodel path. Viewmodels face `-Z` forward |
| `model_offset` | `[0, 0, 0]` | Viewmodel `[x, y, z]` offset in meters from the camera pivot |
| `model_rotation_deg` | `[0, 0, 0]` | Base viewmodel rotation in degrees `[pitch, yaw, roll]` |
| `model_scale` | `[1, 1, 1]` | Viewmodel scale `[x, y, z]` |
| `muzzle_node` | `"Muzzle"` | Name of a `Node3D` / empty inside the `.glb` where tracers, muzzle flash, light, and casings spawn |
| `barrel_mesh` | `""` | Optional `MeshInstance3D` name inside the `.glb` that glows red-hot as you fire |
| `barrel_spin_mesh` | `""` | Optional `Node3D` name inside the `.glb` that spins around local Z while firing or using `spin_barrel` alt-fire |
| `emissive_mesh` | `""` | Optional `MeshInstance3D` name inside the `.glb` whose emission brightness reacts dynamically |
| `emissive_color` | `hud.accent_color` | Hex emission tint for `emissive_mesh` |
| `emissive_mode` | `"fire_pulse"` | `"fire_pulse"` (flash on shot), `"ammo"` (scales with clip %), `"heat"` (scales with barrel heat), or `"charge"` (scales with charge/spin) |
| `emissive_max_energy` | `3.5` | Peak emission energy (`0.0`–`12.0`) for `emissive_mesh` |
| `overheat` | `{}` | Optional true overheat & venting block: `{ "lock_ms": 1400, "cool_rate": 1.0, "smoke": true }` (when `barrel_heat` hits `1.0`, locks firing, vents smoke, plays `"overheat"` audio/anim/camera effects, and shows `OVERHEAT` on the HUD gauge) |

## 3D viewmodel & Blender setup

Export your viewmodel as **glTF Binary (`.glb`)** (Blender default **+Y Up** enabled). Shothop automatically applies viewmodel Z-clip depth at runtime so your gun never clips into walls.

### Orientation & scale
- **Forward direction:** point the barrel down **`-Z`** in Godot (which is **`+Y`** in Blender with default glTF export).
- **Origin `(0, 0, 0)`:** place the root origin at the weapon's grip/pivot so recoil, sway, and melee swings rotate naturally from the hand.
- **Scale:** author in real-world meters — roughly `0.45m`–`0.75m` long for rifles/launchers and `0.55m`–`0.85m` tall for melee weapons — then fine-tune screen placement with `model_offset` (e.g. `[0.22, -0.22, -0.44]`).
- **Materials:** Shothop uses clean flat scalar materials (base color + metallic/roughness values, no heavy PBR texture maps required). Keep materials simple and readable.

### Exact node names inside your `.glb`

Shothop searches your `.glb` scene tree by **exact, case-sensitive node name** (matching what you put in your JSON). Using these standard names gives you every built-in visual effect automatically:

| Recommended node name | Blender object type | JSON field | What it unlocks |
|---|---|---|---|
| `Muzzle` | Empty (`Plain Axes`) placed right at the barrel tip | `"muzzle_node": "Muzzle"` (default) | Exact spawn point for bullets/beams/rockets, 3D muzzle flash, muzzle light flash, and shell casing ejection |
| `Barrel` | Separate `Mesh` object (becomes `MeshInstance3D`) | `"barrel_mesh": "Barrel"` | Automatic red-hot **barrel heat glow** shader as you fire (`barrel_heat_per_shot`). Must be an actual Mesh object, not an Empty |
| `BarrelSpin` | `Mesh` or Empty parent centered on the barrel's Z axis | `"barrel_spin_mesh": "BarrelSpin"` | Spins smoothly around its local **Z axis** while firing or holding `spin_barrel` alt-fire (e.g. minigun rotary barrels) |
| `Core` / `Coils` | Separate `Mesh` object (becomes `MeshInstance3D`) | `"emissive_mesh": "Core"` | Dynamic emission glow driven by `emissive_mode` (`fire_pulse`, `ammo`, `heat`, or `charge`) |
| Any named part (`Bolt`, `Slide`, `Mag`, `Barrel`, etc.) | Any `Mesh` or Empty | `"node": "Bolt"` inside `procedural_animations` | Can be moved, rotated, or scaled in JSON relative to its rest pose in the `.glb` (`[0, 0, 0]` always returns it cleanly to its mounted rest position) |

**Tip:** Keep `Barrel` (or `Slide` / `Bolt`) as its **own separate object** in Blender rather than joining everything into one mesh — that way it can both glow hot via `barrel_mesh` and kick back via `procedural_animations` (`"node": "Barrel"`, `"parallel": true`).

### Exact animation clip names (baked Blender animations)

If your `.glb` contains baked animations (exported via Blender's NLA tracks so they become clips on Godot's `AnimationPlayer`), map them in the `"animations"` block of your JSON:

```json
"animations": {
  "draw": "draw",
  "fire": ["fire_1", "fire_2", "fire_3"],
  "alt_fire": "alt_fire",
  "reload": "reload",
  "overheat": "vent"
}
```

The engine looks up these slots on the `.glb`'s `AnimationPlayer`. Each slot accepts either a **single clip name string** or an **array of clip names** (cycles through them in order on every shot/swing):

| JSON slot | Recommended Blender Action / NLA name | When it plays |
|---|---|---|
| `"draw"` | `draw` | Equipping / swapping to the weapon |
| `"fire"` | `fire` (or `["fire_1", "fire_2"]`) | Primary fire / melee swing |
| `"alt_fire"` | `alt_fire` | Secondary fire (falls back to `"fire"` if omitted) |
| `"reload"` | `reload` | Reloading (when `auto_reload: true`) |
| `"overheat"` | `overheat` | Venting when `overheat.lock_ms > 0` triggers |

**Playback priority:**
1. Baked `.glb` `AnimationPlayer` clip (if `"animations.<slot>"` is set and the clip exists in the `.glb`)
2. JSON keyframe animation (`"procedural_animations.<slot>"` — supports `"draw"`, `"fire"`, `"fire_combo_2"`, `"alt_fire"`, `"reload"`)
3. Built-in procedural recoil / swing fallback

If you want alternating melee combos (`fire` + `fire_combo_2`), distinct `alt_fire` animations, or impact-synced melee hit frames (`"impact": true`), leave `"animations"` empty and author them in `"procedural_animations"` instead.

## Audio (`audio`)

Each slot accepts either a **single sound name** or an **array of sound names** (picks randomly without repeating the same variant twice in a row) from your mod's `audio/` folder or any built-in sound (`mod sounds`):

```json
"audio": {
  "fire": ["shot_a", "shot_b", "shot_c"],
  "alt_fire": "alt_shot",
  "draw": "equip",
  "overheat": "steam_vent"
}
```

- `fire` — primary fire / melee swing
- `alt_fire` — secondary fire
- `reload` — reload start
- `draw` — weapon equip
- `empty` — dry-fire click
- `overheat` — overheat vent hiss (when `overheat.lock_ms > 0`)

## HUD & Crosshairs (`hud`)

| Field | Values / Default | What it does |
|---|---|---|
| `style` | `"tactical"`, `"heavy"`, `"rail"` | HUD card visual frame style |
| `accent_color` | hex (e.g. `"#ff6a22"`) | Accent tint for HUD card, slot pill, and gauge |
| `ammo_suffix` | string (e.g. `"ROCKETS"`) | Label shown next to the ammo counter |
| `crosshair_style` | `"shotgun"`, `"revolver"`, `"cross"`, `"brackets"`, `"dot"`, `"chevron"`, `"heavy_bar"`, `"circle"` | Built-in or procedural crosshair shape |
| `crosshair_color` | hex (optional) | Tints the crosshair for this weapon |
| `crosshair_texture` | mod-relative `.png` (optional) | Custom crosshair image (overrides `crosshair_style`) |
| `gauge_mode` | `"none"`, `"spin"`, `"heat"`, `"charge"`, `"cooldown"` | Optional live bar on the weapon HUD card |
| `gauge_label` | string | Label for the gauge bar (e.g. `"HEAT"`, `"CAPACITOR"`) |

## Ammo (`ammo`)

Shothop runs on single ammo pickups and skill refunds by default (`auto_reload` is `false` unless you opt in):

| Field | Default | What it does |
|---|---|---|
| `infinite` | `false` | Unlimited ammo (shows `∞` on HUD; also enabled when `clip_size: 0`, ideal for melee) |
| `clip_size` | `10` | Max ammo held in the weapon |
| `start_ammo` | `clip_size` | Starting ammo when granted |
| `auto_reload` | `false` | If `true`, reloads automatically when empty (or on reload key) |
| `reload_ms` | `900` | Reload duration in milliseconds (when `auto_reload` is enabled) |
| `pickup_gain` | `1` | Rounds gained from shared shotgun/revolver pickups (with `"shared_ammo_pickups"`) |
| `recharge_interval_ms` | `0` | Milliseconds between passive +1 ammo ticks (with `"auto_recharge"`) |

## Composable Effects (`effects`)

Drop any combination of strings into `"effects": [...]`:

| Effect | What it does |
|---|---|
| `"shared_ammo_pickups"` | Refills `pickup_gain` rounds whenever you pick up standard shotgun or revolver ammo |
| `"auto_recharge"` | Passively regenerates +1 round every `recharge_interval_ms` |
| `"auto_reload"` | Enables automatic clip reloading |
| `"refund_on_headshot"` | Refunds 1 round on headshot hits |
| `"refund_on_kill"` | Refunds 1 round on enemy kills |
| `"vampire_heal"` | Heals player on enemy hits |
| `"head_burst"` | Explosive headshot burst on lethal headshots |
| `"dragonfire"` | Ignites oil puddles and spawns flame impacts |
| `"chain_lightning"` | Arcs electric damage to nearby enemies on hit |
| `"speed_boost_on_kill"` | Brief movement speed burst on kill |
| `"air_crit"` | 1.5x damage + air-shot particles while airborne |
| `"overcharge_last_round"` | 2x damage + golden tracer + camera punch on the final round in the clip |
| `"ricochet_seek"` | Bouncing shots (`bounces > 0`) snap toward the nearest enemy within 22m after a wall bounce |
| `"oil_slick"` | Impacts coat the surface in ignitable oil puddles (combos with `"dragonfire"` or barrels) |
| `"ramp_fire_rate"` | Holding the trigger accelerates fire rate up to 2.2x faster (classic chaingun ramp-up) |
| `"shock_stun"` | Hits shock-flash and briefly slow/stagger enemies with electric sparks (and deal bonus damage in water) |

### Weak spots (`traits`)

Hitting an enemy's lethal point multiplies damage by `headshot_multiplier`. To turn that bonus off for a weapon, add:

```json
"traits": { "lethal_point_eligible": false }
```

## VFX (`vfx`)

| Field | Values |
|---|---|
| `muzzle_flash` | `"none"`, `"default"`, `"big"`, `"short"`, `"wide"`, or any `MuzzleFlashManager.FLASH_TYPE` name |
| `muzzle_light_color` | Hex color for the muzzle point light |
| `muzzle_light_energy` | `0.0`–`8.0` (`0.0` disables the light) |
| `impact_effect` | `"default"`, `"none"`, `"sparks"`, `"laser"`, `"electric"`, `"flame"`, `"oil"`, `"smoke"`, `"small_explosion"` |
| `explosion_type` | `"explosion_01"`–`"explosion_07"` or `"random"` |
| `explosion_profile` | `"robot"`, `"barrel"`, `"rocket"`, `"small"` |
| `trail_effect` | `"none"`, `"smoke"`, `"sparks"`, `"flame"`, `"storm"`, `"electric"`, `"oil"` |
| `casing` | `"none"`, `"revolver"`, `"shotgun"` |

## Primary Fire (`fire`) & Alt-Fire (`alt_fire`)

### Primary fire (`fire`)
- `mode`: `"semi"`, `"auto"`, or `"burst"` (`burst_count`, `burst_interval_ms`)
- `projectile_type`: `"bullet"`, `"rocket"`, `"beam"`, or `"melee"`
- Common stats: `fire_rate_ms`, `damage`, `headshot_multiplier`, `knockback_force`, `tracer_color`, `camera_shake` (`[intensity, duration]`), `recoil_kick` (`[z, pitch_deg, speed]`), `hitstop_ms`, `barrel_heat_per_shot`, `recoil_impulse`, `air_hop_impulse`
- Spin-up stats: `spin_up_ms` (`0`–`2500`, default `0`; hold fire this long before the gun starts shooting, like a minigun), `barrel_spin_speed` (`0`–`40`, default `18`; how fast `barrel_spin_mesh` turns)
- Ballistic & rocket stats: `pellets`, `spread`, `speed`, `max_distance`, `bounces`, `pierce_count`, `gravity`, `homing_strength` (`0`–`12`), `tracer_length`, `tracer_width`, `explosion_radius`, `explosion_damage`, `rocket_jump_impulse`, `self_damage_scale`
- Beam stats: `beam_width`, `beam_duration`, `beam_electric_arcs` (`true`/`false`), `pierce_count`
- Melee stats: `melee_range`, `melee_arc_deg`, `melee_cleave` (`true`/`false`), `melee_lunge` (`0.0`–`8.0`, horizontal only), `melee_knockback`, `melee_deflect` (`true` parries nearby enemy projectiles back!), `melee_swing_style` (`"slash"`, `"overhead"`, `"thrust"`, `"uppercut"`)

### Alt-fire (`alt_fire`)
- `type`:
  - `"none"` — disabled
  - `"alt_shot"` — fires an alternate projectile/melee profile (accepts any `fire` stat overrides + `ammo_cost`, `cooldown_ms`)
  - `"burst_dump"` — fires a multi-pellet burst using `ammo_cost` rounds
  - `"charge_shot"` — hold RMB to charge up to `charge_ms` for `charge_max_multiplier` damage
  - `"spin_barrel"` — pre-spins `barrel_spin_mesh` while held
  - `"zoom"` — smooth ADS/sniper scope zoom (`zoom_fov`, `zoom_spread_mult`)

## JSON Keyframe Animations (`procedural_animations`)

If your `.glb` has baked Blender animations, map clip names in `"animations": { "fire": "...", "reload": "...", "draw": "..." }`.

If your `.glb` has **no animations** (or you want to choreograph them directly in JSON), add `"procedural_animations"` with arrays of keyframes for any of `"fire"`, `"fire_combo_2"` (alternating melee combo), `"alt_fire"`, `"draw"`, and `"reload"`:

```json
"procedural_animations": {
  "draw": [
    { "pos": [0.06, -0.24, 0.08], "rot_deg": [-35, -15, -20], "duration": 0.01, "trans": "linear" },
    { "pos": [0.0, 0.0, 0.0], "rot_deg": [0, 0, 0], "duration": 0.18, "trans": "back", "ease": "out" }
  ],
  "fire": [
    { "pos": [0.14, 0.10, 0.08], "rot_deg": [22, -28, -36], "duration": 0.055, "trans": "cubic", "ease": "out" },
    { "pos": [-0.34, -0.10, -0.18], "rot_deg": [-22, 62, 58], "duration": 0.06, "trans": "expo", "ease": "in", "impact": true },
    { "wait": 0.045 },
    { "pos": [0.0, 0.0, 0.0], "rot_deg": [0, 0, 0], "duration": 0.18, "trans": "sine", "ease": "in_out" }
  ]
}
```

Keyframe fields:

- `pos: [x, y, z]`, `rot_deg: [x, y, z]`, `scale: [x, y, z]` — always **relative to each node's rest pose**, so `[0, 0, 0]` / `[1, 1, 1]` returns cleanly to rest.
- `duration` (seconds) or `wait` (pause/hold in seconds).
- `trans`: `"linear"`, `"sine"`, `"quad"`, `"cubic"`, `"quart"`, `"quint"`, `"expo"`, `"back"`, `"elastic"`, `"spring"`.
- `ease`: `"in"`, `"out"`, `"in_out"`, `"out_in"`.
- `node: "<NodeName>"`: animate a child node inside your `.glb` (for example `"Barrel"` sliding back on recoil).
- `parallel: true`: run this keyframe simultaneously with the previous keyframe (great for animating the weapon pivot and `"Barrel"` at the same time).
- `impact: true`: on melee weapons, syncs hit detection to the apex of this keyframe.

### Animating multiple parts & alternating combos

- **Multiple parts at once:** stack keyframes with `"node": "<PartName>"` and `"parallel": true` inside the same slot to move the whole gun, slide `"Barrel"` back, and kick `"Bolt"` simultaneously:

```json
"fire": [
  { "pos": [0.0, 0.02, 0.12], "rot_deg": [8.5, 0, 0], "duration": 0.055, "trans": "expo", "ease": "out" },
  { "node": "Barrel", "pos": [0.0, 0.0, 0.06], "duration": 0.055, "trans": "expo", "ease": "out", "parallel": true },
  { "node": "Bolt", "pos": [0.0, 0.0, 0.09], "duration": 0.045, "trans": "expo", "ease": "out", "parallel": true },
  { "pos": [0.0, 0.0, 0.0], "rot_deg": [0, 0, 0], "duration": 0.22, "trans": "quad", "ease": "out" },
  { "node": "Barrel", "pos": [0.0, 0.0, 0.0], "duration": 0.20, "trans": "back", "ease": "out", "parallel": true },
  { "node": "Bolt", "pos": [0.0, 0.0, 0.0], "duration": 0.16, "trans": "quad", "ease": "out", "parallel": true }
]
```

- **Multiple variants for one slot:** wrap multiple keyframe sequences inside an outer array `[ [ ... ], [ ... ] ]` to cycle through as many variants as you want (e.g. a 3-hit melee combo or varied recoil kicks), or define `"fire"` + `"fire_combo_2"` for a quick 2-hit melee toggle. `"overheat"` is also supported when `overheat.lock_ms > 0`.

## Camera Movement Effects (`camera_effects`)

Stack as many camera movement effects as you want per trigger slot (`"fire"`, `"alt_fire"`, `"melee_hit"`, `"draw"`, `"reload"`). All effects aggregate safely across position, rotation, FOV, offset rumble, and trauma shake, and respect the player's **Disable Camera Effects** setting.

```json
"camera_effects": {
  "fire": [
    { "type": "recoil_kick", "z": 0.22, "pitch_deg": 2.8, "roll_rand_deg": 1.4, "in_time": 0.045, "out_time": 0.28 },
    { "type": "fov_punch", "delta": 4.0, "in_time": 0.04, "out_time": 0.24 },
    { "type": "rumble", "intensity": 0.06, "pulses": 4, "step_time": 0.03 }
  ],
  "melee_hit": [
    { "type": "impact_jolt", "strength": 1.25, "alternate": true }
  ]
}
```

Available effect `type` values:

| Type | Key parameters | What it does |
|---|---|---|
| `recoil_kick` | `z`, `x` / `x_rand`, `y`, `pitch_deg`, `roll_deg` / `roll_rand_deg` | Punches camera back and kicks pitch/roll, then springs back |
| `fov_punch` | `delta` (`-14` to `+16`) | Quick FOV snap (negative zooms in, positive widens; skipped while ADS-zoomed) |
| `roll_tilt` | `deg` (`-12` to `+12`) | Dutch-angle roll lean |
| `pitch_nod` | `deg` (`-12` to `+12`) | Vertical head dip or upward lift |
| `yaw_whip` | `deg` (`-10` to `+10`) | Quick horizontal snap follow-through that recovers to center |
| `dip` | `y` (`-0.35` to `+0.35`) | Vertical camera drop or lift |
| `push` | `x`, `y`, `z` | Directional local camera shove |
| `shake` | `intensity`, `duration` | High-frequency trauma shake |
| `rumble` | `intensity`, `pulses`, `step_time` | Decaying multi-pulse horizontal + vertical screen jitter |
| `impact_jolt` | `strength` (`0.2`–`2.5`) | Combo dip + roll snap + FOV pop + tight shake for meaty hits |
| `sway_burst` | `deg`, `cycles`, `duration` | Damped side-to-side roll oscillation |

Every effect also supports optional `delay`, `in_time`, `hold_time`, `out_time`, `trans`, plus `alternate: true` (flips left/right each trigger) and `random_sign: true`.

## Declarative Action Pipelines (`on_fire`, `on_alt_fire`, `on_impact`)

For advanced custom behaviors (airstrikes, cluster splits, vortex pulls, delayed blasts, teleports), add arrays of `{ "op": "..." }` steps to `on_fire`, `on_alt_fire`, or `on_impact`:

- `wait` (`ms`)
- `laser_beacon` (`color`, `duration`, `height`)
- `airstrike` (`count`, `radius`, `interval_ms`, `damage`, `explosion_radius`, `color`)
- `orbital_beam` (`radius`, `damage`, `duration`, `color`)
- `cluster_split` (`count`, `speed`, `damage`, `gravity`, `explosion_radius`, `color`)
- `vortex_pull` (`radius`, `force`, `duration`, `damage`)
- `explode` (`radius`, `damage`, `explosion_type`, `explosion_profile`)
- `chain_lightning` (`radius`, `jumps`, `damage`, `color`)
- `play_sound` (`sound`)
- `camera_shake` (`intensity`, `duration`)
- `camera_effect` (any `camera_effects` object)
- `spawn_particles` (`effect`)
- `launch_player` (`up`, `forward`)
- `teleport_player` (`max_distance`, `color`) — raycast + capsule-checked so it never clips into walls

## Placing weapons and ammo in TrenchBroom

With `"grant": "pickup"`, place custom weapons directly in your maps using the two FGD entities included in `Shothop/Shothop.fgd`:

- `pickup_custom_weapon` — properties: `weapon_id`, `ammo_amount` (`-1` = full clip), `save_flag`.
- `pickup_custom_ammo` — properties: `weapon_id` (empty = currently equipped custom weapon), `ammo_amount`, `save_flag`.

## Testing and checking

```
shothop --headless -- mod check my_weapon_mod
shothop --headless -- mod weapons
```

`mod check` validates every `weapons/*.json`, model/audio/crosshair paths, effects, VFX names, `procedural_animations`, `camera_effects`, and action pipeline ops. `mod weapons` prints the loaded custom weapon slots.

---

## Starter templates

Copy any of these into `weapons/<id>.json`, point `model` at your `.glb` and `audio` at your sounds (or built-in sounds from `mod sounds`), and run `mod check`.

### SMG (full-auto)

```json
{
  "id": "smg",
  "name": "SUBMACHINE GUN",
  "short_name": "SMG",
  "grant": "always",
  "model": "models/smg.glb",
  "model_offset": [0.22, -0.22, -0.44],
  "model_rotation_deg": [0.0, 0.0, 0.0],
  "model_scale": [1.0, 1.0, 1.0],
  "muzzle_node": "Muzzle",
  "barrel_mesh": "Barrel",
  "audio": {
    "fire": "smg_fire",
    "draw": "smg_draw"
  },
  "hud": {
    "style": "tactical",
    "accent_color": "#f0a020",
    "ammo_suffix": "9MM",
    "crosshair_style": "cross",
    "gauge_mode": "heat",
    "gauge_label": "BARREL"
  },
  "ammo": {
    "clip_size": 36,
    "start_ammo": 36,
    "auto_reload": false,
    "pickup_gain": 8
  },
  "vfx": {
    "muzzle_flash": "short",
    "muzzle_light_color": "#ffaa33",
    "muzzle_light_energy": 1.6,
    "impact_effect": "sparks",
    "trail_effect": "none",
    "casing": "revolver"
  },
  "effects": ["shared_ammo_pickups"],
  "fire": {
    "mode": "auto",
    "projectile_type": "bullet",
    "fire_rate_ms": 95,
    "pellets": 1,
    "spread": 0.016,
    "damage": 5.5,
    "headshot_multiplier": 1.5,
    "speed": 140.0,
    "max_distance": 150.0,
    "tracer_length": 1.6,
    "tracer_width": 0.7,
    "knockback_force": 10.0,
    "tracer_color": "#ffbb44",
    "camera_shake": [0.03, 0.04],
    "recoil_kick": [0.15, 2.0, 0.5],
    "barrel_heat_per_shot": 0.05
  },
  "alt_fire": {
    "type": "burst_dump",
    "ammo_cost": 4,
    "cooldown_ms": 600,
    "pellets": 4,
    "spread": 0.025,
    "damage": 6.5,
    "speed": 150.0
  },
  "camera_effects": {
    "fire": [
      { "type": "recoil_kick", "z": 0.04, "pitch_deg": 0.5, "in_time": 0.025, "out_time": 0.09 },
      { "type": "roll_tilt", "deg": 0.6, "alternate": true, "in_time": 0.025, "out_time": 0.09 }
    ],
    "alt_fire": [
      { "type": "recoil_kick", "z": 0.14, "pitch_deg": 2.0, "roll_rand_deg": 1.2, "in_time": 0.04, "out_time": 0.22 },
      { "type": "fov_punch", "delta": 2.5, "in_time": 0.04, "out_time": 0.18 }
    ]
  }
}
```

### Burst Rifle (3-round burst + ADS zoom)

```json
{
  "id": "burst_rifle",
  "name": "PULSE CARBINE",
  "short_name": "PULSE",
  "grant": "always",
  "model": "models/burst_rifle.glb",
  "model_offset": [0.22, -0.21, -0.44],
  "model_rotation_deg": [0.0, 0.0, 0.0],
  "model_scale": [1.0, 1.0, 1.0],
  "muzzle_node": "Muzzle",
  "barrel_mesh": "Barrel",
  "audio": {
    "fire": "rifle_fire",
    "draw": "rifle_draw"
  },
  "hud": {
    "style": "tactical",
    "accent_color": "#44e0a0",
    "ammo_suffix": "ROUNDS",
    "crosshair_style": "brackets",
    "gauge_mode": "cooldown",
    "gauge_label": "BURST"
  },
  "ammo": {
    "clip_size": 24,
    "start_ammo": 24,
    "auto_reload": false,
    "pickup_gain": 6
  },
  "vfx": {
    "muzzle_flash": "default",
    "muzzle_light_color": "#66ffcc",
    "muzzle_light_energy": 2.0,
    "impact_effect": "sparks",
    "trail_effect": "none",
    "casing": "revolver"
  },
  "effects": ["shared_ammo_pickups", "refund_on_headshot"],
  "fire": {
    "mode": "burst",
    "burst_count": 3,
    "burst_interval_ms": 65,
    "projectile_type": "bullet",
    "fire_rate_ms": 480,
    "pellets": 1,
    "spread": 0.006,
    "damage": 11.0,
    "headshot_multiplier": 1.75,
    "speed": 175.0,
    "max_distance": 200.0,
    "tracer_length": 2.0,
    "tracer_width": 0.85,
    "knockback_force": 14.0,
    "tracer_color": "#66ffcc",
    "camera_shake": [0.05, 0.06],
    "recoil_kick": [0.28, 3.2, 0.9],
    "barrel_heat_per_shot": 0.08
  },
  "alt_fire": {
    "type": "zoom",
    "zoom_fov": 52.0,
    "zoom_spread_mult": 0.25
  },
  "camera_effects": {
    "fire": [
      { "type": "recoil_kick", "z": 0.07, "pitch_deg": 0.9, "in_time": 0.03, "out_time": 0.14 }
    ]
  }
}
```

### Rocket Launcher (rockets + bouncing grenade alt-fire + parallel barrel recoil)

```json
{
  "id": "rocket_launcher",
  "name": "ROCKET LAUNCHER",
  "short_name": "ROCKET",
  "grant": "always",
  "model": "models/rocket_launcher.glb",
  "model_offset": [0.24, -0.22, -0.44],
  "model_rotation_deg": [0.0, 0.0, 0.0],
  "model_scale": [1.0, 1.0, 1.0],
  "muzzle_node": "Muzzle",
  "barrel_mesh": "Barrel",
  "audio": {
    "fire": "rocket_fire",
    "alt_fire": "grenade_fire",
    "draw": "rocket_draw"
  },
  "hud": {
    "style": "heavy",
    "accent_color": "#e85d22",
    "ammo_suffix": "ROCKETS",
    "crosshair_style": "brackets",
    "gauge_mode": "cooldown",
    "gauge_label": "TUBE"
  },
  "ammo": {
    "clip_size": 4,
    "start_ammo": 4,
    "auto_reload": false,
    "pickup_gain": 1
  },
  "vfx": {
    "muzzle_flash": "big",
    "muzzle_light_color": "#ff6a22",
    "muzzle_light_energy": 2.8,
    "impact_effect": "small_explosion",
    "explosion_type": "explosion_02",
    "explosion_profile": "rocket",
    "trail_effect": "smoke",
    "casing": "none"
  },
  "effects": ["shared_ammo_pickups"],
  "fire": {
    "mode": "semi",
    "projectile_type": "rocket",
    "fire_rate_ms": 850,
    "damage": 42.0,
    "speed": 42.0,
    "explosion_radius": 4.5,
    "explosion_damage": 35.0,
    "rocket_jump_impulse": 14.5,
    "self_damage_scale": 0.0,
    "knockback_force": 30.0,
    "tracer_color": "#ff5a1f",
    "camera_shake": [0.14, 0.12],
    "recoil_kick": [0.95, 7.5, 1.8],
    "barrel_heat_per_shot": 0.3
  },
  "alt_fire": {
    "type": "alt_shot",
    "projectile_type": "rocket",
    "ammo_cost": 1,
    "cooldown_ms": 900,
    "damage": 32.0,
    "speed": 30.0,
    "bounces": 1,
    "gravity": 16.0,
    "explosion_radius": 4.0,
    "explosion_damage": 28.0,
    "rocket_jump_impulse": 12.0,
    "tracer_color": "#ffaa22"
  },
  "procedural_animations": {
    "draw": [
      { "pos": [0.02, -0.26, 0.08], "rot_deg": [-24, 0, -6], "duration": 0.01, "trans": "linear" },
      { "pos": [0.0, 0.0, 0.0], "rot_deg": [0, 0, 0], "duration": 0.22, "trans": "back", "ease": "out" }
    ],
    "fire": [
      { "pos": [0.0, 0.02, 0.12], "rot_deg": [8.5, 0, 0], "duration": 0.055, "trans": "expo", "ease": "out" },
      { "node": "Barrel", "pos": [0.0, 0.0, 0.06], "duration": 0.055, "trans": "expo", "ease": "out", "parallel": true },
      { "pos": [0.0, 0.0, 0.0], "rot_deg": [0, 0, 0], "duration": 0.22, "trans": "quad", "ease": "out" },
      { "node": "Barrel", "pos": [0.0, 0.0, 0.0], "duration": 0.20, "trans": "back", "ease": "out", "parallel": true }
    ]
  },
  "camera_effects": {
    "fire": [
      { "type": "recoil_kick", "z": 0.22, "pitch_deg": 2.8, "roll_rand_deg": 1.4, "in_time": 0.045, "out_time": 0.28 },
      { "type": "fov_punch", "delta": 4.0, "in_time": 0.04, "out_time": 0.24 },
      { "type": "rumble", "intensity": 0.06, "pulses": 4, "step_time": 0.03 }
    ]
  }
}
```

### Rail Sniper (piercing electric beam + sniper zoom + auto-recharge)

```json
{
  "id": "railgun",
  "name": "COIL RAILGUN",
  "short_name": "RAIL",
  "grant": "always",
  "model": "models/railgun.glb",
  "model_offset": [0.22, -0.21, -0.44],
  "model_rotation_deg": [0.0, 0.0, 0.0],
  "model_scale": [1.0, 1.0, 1.0],
  "muzzle_node": "Muzzle",
  "barrel_mesh": "Barrel",
  "audio": {
    "fire": "railgun_fire",
    "draw": "railgun_draw"
  },
  "hud": {
    "style": "rail",
    "accent_color": "#38dcff",
    "ammo_suffix": "SLUGS",
    "crosshair_style": "dot",
    "gauge_mode": "cooldown",
    "gauge_label": "CAPACITOR"
  },
  "ammo": {
    "clip_size": 5,
    "start_ammo": 5,
    "auto_reload": false,
    "recharge_interval_ms": 2600
  },
  "vfx": {
    "muzzle_flash": "wide",
    "muzzle_light_color": "#38dcff",
    "muzzle_light_energy": 2.4,
    "impact_effect": "electric",
    "trail_effect": "none",
    "casing": "none"
  },
  "effects": ["auto_recharge", "refund_on_headshot"],
  "fire": {
    "mode": "semi",
    "projectile_type": "beam",
    "fire_rate_ms": 1050,
    "spread": 0.001,
    "damage": 38.0,
    "headshot_multiplier": 2.0,
    "max_distance": 240.0,
    "pierce_count": 3,
    "beam_width": 0.085,
    "beam_duration": 0.28,
    "beam_electric_arcs": true,
    "hitstop_ms": 18,
    "knockback_force": 24.0,
    "tracer_color": "#38dcff",
    "camera_shake": [0.12, 0.1],
    "recoil_kick": [0.9, 8.0, 1.4],
    "barrel_heat_per_shot": 0.35
  },
  "alt_fire": {
    "type": "zoom",
    "zoom_fov": 35.0,
    "zoom_spread_mult": 0.0
  },
  "camera_effects": {
    "fire": [
      { "type": "fov_punch", "delta": -4.5, "in_time": 0.03, "out_time": 0.24 },
      { "type": "recoil_kick", "z": 0.16, "pitch_deg": 2.2, "roll_rand_deg": 1.2, "in_time": 0.035, "out_time": 0.24 }
    ]
  }
}
```

### Melee Weapon (alternating combo slashes + projectile-parrying jab + JSON keyframes)

```json
{
  "id": "crowbar",
  "name": "BREACHING CROWBAR",
  "short_name": "BAR",
  "grant": "always",
  "model": "models/crowbar.glb",
  "model_offset": [0.24, -0.28, -0.44],
  "model_rotation_deg": [12.0, -8.0, 10.0],
  "model_scale": [1.0, 1.0, 1.0],
  "muzzle_node": "Muzzle",
  "audio": {
    "fire": "crowbar_swing",
    "alt_fire": "crowbar_jab"
  },
  "hud": {
    "style": "tactical",
    "accent_color": "#d93b2e",
    "ammo_suffix": "MELEE",
    "crosshair_style": "chevron",
    "gauge_mode": "cooldown",
    "gauge_label": "SWING"
  },
  "ammo": {
    "infinite": true,
    "clip_size": 0
  },
  "vfx": {
    "muzzle_flash": "none",
    "muzzle_light_energy": 0.0,
    "impact_effect": "sparks",
    "trail_effect": "none",
    "casing": "none"
  },
  "fire": {
    "mode": "semi",
    "projectile_type": "melee",
    "fire_rate_ms": 280,
    "damage": 24.0,
    "melee_range": 3.2,
    "melee_arc_deg": 85.0,
    "melee_cleave": true,
    "melee_lunge": 0.0,
    "melee_knockback": 18.0,
    "melee_deflect": false,
    "melee_swing_style": "slash",
    "hitstop_ms": 14,
    "camera_shake": [0.04, 0.05],
    "recoil_kick": [0.12, 1.2, 0.8]
  },
  "alt_fire": {
    "type": "alt_shot",
    "projectile_type": "melee",
    "ammo_cost": 0,
    "cooldown_ms": 620,
    "damage": 38.0,
    "melee_range": 3.8,
    "melee_arc_deg": 65.0,
    "melee_cleave": false,
    "melee_lunge": 0.0,
    "melee_knockback": 24.0,
    "melee_deflect": true,
    "melee_swing_style": "thrust"
  },
  "procedural_animations": {
    "draw": [
      { "pos": [0.06, -0.24, 0.08], "rot_deg": [-35, -15, -20], "duration": 0.01, "trans": "linear" },
      { "pos": [0.0, 0.0, 0.0], "rot_deg": [0, 0, 0], "duration": 0.18, "trans": "back", "ease": "out" }
    ],
    "fire": [
      { "pos": [0.14, 0.10, 0.08], "rot_deg": [22, -28, -36], "duration": 0.055, "trans": "cubic", "ease": "out" },
      { "pos": [-0.34, -0.10, -0.18], "rot_deg": [-22, 62, 58], "duration": 0.06, "trans": "expo", "ease": "in", "impact": true },
      { "wait": 0.045 },
      { "pos": [0.0, 0.0, 0.0], "rot_deg": [0, 0, 0], "duration": 0.18, "trans": "sine", "ease": "in_out" }
    ],
    "fire_combo_2": [
      { "pos": [-0.16, 0.06, 0.08], "rot_deg": [16, 30, 40], "duration": 0.055, "trans": "cubic", "ease": "out" },
      { "pos": [0.28, -0.06, -0.16], "rot_deg": [-16, -54, -52], "duration": 0.06, "trans": "expo", "ease": "in", "impact": true },
      { "wait": 0.045 },
      { "pos": [0.0, 0.0, 0.0], "rot_deg": [0, 0, 0], "duration": 0.18, "trans": "sine", "ease": "in_out" }
    ],
    "alt_fire": [
      { "pos": [0.06, -0.06, 0.16], "rot_deg": [-6, -10, -14], "duration": 0.055, "trans": "cubic", "ease": "out" },
      { "pos": [-0.06, 0.02, -0.34], "rot_deg": [-14, 12, 10], "duration": 0.055, "trans": "expo", "ease": "in", "impact": true },
      { "wait": 0.065 },
      { "pos": [0.0, 0.0, 0.0], "rot_deg": [0, 0, 0], "duration": 0.20, "trans": "sine", "ease": "in_out" }
    ]
  },
  "camera_effects": {
    "fire": [
      { "type": "roll_tilt", "deg": 2.4, "alternate": true, "delay": 0.05, "in_time": 0.055, "out_time": 0.18 },
      { "type": "yaw_whip", "deg": 1.6, "alternate": true, "delay": 0.05, "in_time": 0.055, "out_time": 0.18 }
    ],
    "alt_fire": [
      { "type": "push", "z": -0.09, "delay": 0.05, "in_time": 0.05, "out_time": 0.18 },
      { "type": "fov_punch", "delta": -2.0, "delay": 0.05, "in_time": 0.05, "out_time": 0.18 }
    ],
    "melee_hit": [
      { "type": "impact_jolt", "strength": 0.85, "alternate": true }
    ]
  }
}
```
