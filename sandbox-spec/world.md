# World & Terrain Specification — TA & TA:Kingdoms

Phase 1F of the KBot Sandbox lockstep-fidelity program. This document pins the
world model of both engines — heightmap storage and interpolation, ground
follow, water/lava, map edges, **features and wreckage as first-class sim
state**, metal/sacred-site resources in the ground, yardmaps and build-site
legality, and the ambient systems (wind, meteors, feature reproduction) —
from the annotated decompiles, so the sandbox simulation can be made
tick-exact against the real games.

Sources of truth, in order of authority:

1. **TA decompile** — `TABoneyards-Recompile/totala/recomp/src/recomp.c`,
   cross-checked against `totala/asm/TotalA.labeled.intel.s` and constants
   read from `totala/pe/` section dumps. The C decompile silently drops some
   x87 instructions; every scale constant below was re-read from asm/`.rdata`.
2. **TA:K decompile** — `Kingdoms-Recompile/icd/recomp/recomp.labeled.c`,
   asm in `icd/asm/`, constants from `icd/pe/rdata.bin`/`data.bin`.
3. **Game data** — TNT/OTA/FBI/TDF from the flattened installs.

Anchor notation: `(rc:NNNNN fn @0xVA)` = TA `recomp.c` line; `(rk:NNNNNN fn
@0xVA)` = TA:K `recomp.labeled.c` line. Sibling specs: substrate.md (tick
order, RNG, trig), locomotion.md (movement math), combat.md (LOS grids,
projectile collision), economy.md (income plumbing — §1.5 owns the
extractor/wind/tidal income formulas restated briefly here). UNKNOWNs are
collected in §6.

**Annotation-name warning.** Verified mislabels relied on below — TA:
`sim_update_cinematic_scroll` @0x00463cff is the **wind updater**;
`featuredef_apply_height_to_cells` @0x00418ed9 writes **metal**, not height;
`unit_metal_extractor_tick` @0x00428ef5 is computed **once at placement**,
not per tick; `econ_resource_metal_add` @0x0040175d adds **energy** and
`econ_resource_energy_add` @0x004017a3 adds **metal** (economy.md §1.2);
`vid_smacker_get_width/height` @0x00455ba7/0x00455ba1 are the two out-params
of build placement (build height / footprint metal sum); the meteor weapon
resolver labeled `unitdef_find_by_name` scans the **weapondef** table. TA:K:
`ai_update_wander_timer` @0x00525170 is the **wind scheduler**;
`map_get_avg_passability_at_pos` @0x00511260 returns (min+max)/2 corner
height; `map_tile_set_placement_highlight` @0x00494ce0 /
`map_tile_clear_placement_highlight` @0x00494f00 /
`map_tile_handle_placement_click` @0x00494fd0 are feature start-die /
finish-die / reclaim-finish; `game_order_convert_execute` @0x004068b0 is the
TA:K resurrect/convert-corpse order.

**Corrections to earlier specs recorded here:**

1. substrate.md §1.1 step 8 gives the TA wind re-roll interval as "5–10 s" —
   the asm is `(crt_rand()×10/0x8000 + 5)×30` ticks, i.e. **5–14 s**
   (rc:75929–75952; the draw is uniform on [0,9] seconds plus 5).
2. substrate.md §1.4 describes the featuredef `energy`/`metal` offsets via
   the swapped econ labels; the parse-order truth is FBI `metal` →
   featuredef+0xf0 and `energy` → +0xec (rc:18845–18850, asm
   0x004197a0/0x004197bd) — restated in §1.5 to keep every reclaim/extract
   formula self-consistent.

---

## 0. Shared conventions

| Fact | TA | TA:K |
|---|---|---|
| Cell/tile size | 16 wu (= 16 px); world→cell `pos >> 20` | 16 wu; world→tile `pos >> 20` |
| Cell record | **0xd (13) bytes**, "PLOT_MEMORY" at `g_sim_base+0x14287` | **0xe (14) bytes**, at `slot+0x19f04` |
| Height | u8 at cell+4, integer wu; corner max/min at +5/+6 | same layout (+4/+5/+6) |
| Occupancy | u16 ground unit id at +0, u16 air unit id at +2 | same (+0/+2) |
| Metal / owner byte | metal byte at +7 | +7 = load param 10 / corpse owner player id |
| Feature field | u16 at +8; sentinels 0xffff empty, 0xfffe extension, 0xfffd blocked, 0xfffc void | same sentinels; 0xfffb → cell+0xd bit 7 water-class marker |
| Extension resolution | +0xa = dy, +0xb = dx back to the anchor; `cell − (dy·W+dx)·0xd` | same, stride 0xe |
| Sea level | single byte `g_sim_base+0x1427f` from the TNT header, **never animated** | single byte `slot+0x19ef8`, never animated |
| Gravity | 16.16/tick² at `g_sim_base+0x14263`; OTA-overridable; default 0x1fdb = 8155 (≈112 wu/s²) | **hardcoded 0x1fdb** at `slot+0x19ecc` (rk:228204) — not map-fed |
| Terrain deformation | **none** — heights never change at runtime | none |
| Terrain flattening under buildings | **none** — seated at min corner | none |
| Feature crushing by movement | **none** (complete placement-caller audit) | none (stamp_footprint touches only occupancy) |

---

# 1. Total Annihilation

## 1.1 Map storage and load

`map_load` @0x0045a267 (rc:68101–68334); header via `tnt_header_parse`
@0x0045a779 (rc:68336–68394). TNT versions: **0x2000** (retail) and 0x1020
(legacy 8-byte-attr; the only path kbot needs is 0x2000).

Globals (`g_sim_base`-relative): +0x14233/+0x14237 map width/height in
cells; +0x14223/+0x14227 extents in wu (cells<<4); +0x1422b/+0x1422f
playable bounds = widthWU−0x20 / heightWU−0x80; +0x14287 plot-cell array
(W·H·13 bytes); +0x1428b render tile map (32-px, u16 indices); +0x1427f
**sea level byte** (TNT header dword 9, its only write in the binary);
+0x14273 "MAPPED_MEMORY" LOS mask grid, one u16 player bitmask per **2×2
cells** (combat.md §2.1); +0x1425b/+0x1425f/+0x14263/+0x14267 =
minwind/maxwind/gravity/tidalstrength (OTA overriding TNT fallbacks
100/2000/0x1fdb/0.5f, rc:68126–68151).

Plot-cell layout (stride 0xd):

| off | size | meaning |
|---|---|---|
| +0 | u16 | ground occupant unit id (movement class `(+0x110&3)==1`) [U-TA3] |
| +2 | u16 | air occupant unit id (class 2); never blocks placement |
| +4 | u8 | corner height, wu |
| +5/+6 | u8 | max/min of the 4 quad corners (this, E, S, SE) — `map_plotcell_update_range` @0x00459f26 |
| +7 | u8 | metal (§1.6) |
| +8 | u16 | feature index / sentinel |
| +0xa | u16 | anchor: anim-slot index (also the sprite-feature **damage accumulator**); extension: +0xa=dy, +0xb=dx |
| +0xc | u8 | bit0 anim-slot active, bit1 **yard-cell marker** (§1.7), bits 3–6 owner nibble (10 = neutral map feature; wrecks get the dead unit's owner) [U-TA2] |

v0x2000 attr entries are 4 bytes/cell `{u8 height, u16 feature, u8 pad}`:
height → cell+4 verbatim; feature u16 applied if < 0xfffb; **0xfffc = void**
sentinel. Every cell+7 is flooded with OTA `SurfaceMetal` first
(rc:68186–68197). Feature names come from the TNT feature list (stride
0x84); each is loaded from the global `features\` TDF pool (every TDF under
`features\` is pre-enumerated, `featuredef_tdf_load` @0x004190fb; a missing
record is a **fatal error**). OTA mission features (0x88-stride: name +
XPos/ZPos) are placed after; sprite features are offset by −footprint/2,
3DO features placed as-is (rc:19065–19072).

## 1.2 Height interpolation and ground follow

### Bilinear query — `map_get_interpolated_height` @0x0045b7f0 (rc:69143–69165)

Input = pointer to a 16.16 position; the function reads only the **integer
wu halves** (high words). With `cx = xwu>>4, fx = xwu&15` (fractions are
whole wu 0–15 — sub-wu position is discarded):

```
top    = h(cx,cz)   + (h(cx+1,cz)   − h(cx,cz)  ) · fx / 16     # C signed div, truncates
bottom = h(cx,cz+1) + (h(cx+1,cz+1) − h(cx,cz+1)) · fx / 16
return   top + (bottom − top) · fz / 16                          # integer wu
```

Requires `cx+1 < W` and `cz+1 < H`, else returns −1. Consumers: unit Y snap,
`unit_map_height_clamped` (= max(sea, interp)), feature world-Y, transports,
wreck spawn, UI. **Raw cell bytes (+5/+6), NOT the bilinear**, are used by:
build placement, pathing passability, aircraft landing, and projectile
terrain collision (combat.md §4.1).

### Footprint settle — `unit_calc_terrain_footprint_height` @0x0045f759 (rc:72380–72506)

Dispatch (`unit_update_terrain_snap` @0x0045fa9e from `unit_post_think`,
gated on the terrain-dirty flag +0x110 bit 0x10000 or canhover, ground
movement state): `upright` (unitdef+0x241 bit 20) → Y-only snap; `floater`
(bit 19) → Y pin (§1.3); everything else → the 4-corner routine:

- The 4 corners are the **3DO selection primitive** (ground plate) vertices
  — not the FBI footprint. Each model-space (x,z) is rotated by heading and
  applied as `worldX = x + x'`, `worldZ = z − z'` (model +z = unit forward =
  world −z at heading 0). Verified corner order across 6 stock 3DOs:
  v0 = left-rear, v1 = right-rear, v2 = right-front, v3 = left-front.
- Each corner height = the inlined bilinear above. **Early-out:** any corner
  in the last row/column → return with nothing written.
- Outputs (asm-verified, no dropped fmuls):
  - Y integer half (+0x70) = `(((h0+h1)>>1) + ((h2+h3)>>1)) >> 1` — the
    pairwise-floored mean of the 4 corners.
  - Pitch (+0x68 s16) = `fixed_atan2((h2+h3)/2 − (h0+h1)/2, plateLengthWU)`
    — **climbing uphill produces POSITIVE pitch**.
  - Bank (+0x64 s16) = `fixed_atan2(h0 − h1, plateWidthWU)` — positive =
    left side high.
  - `render3d_fixed_atan2` @0x004a0caa = x87 `fpatan` × 10430.37835
    (65536/2π, double @0x51b3d0), `fistp` round-to-nearest.
- **Hover bob** (canhover, active): each corner is floored at sea level then
  `+= amp·cos(phase)`, `phase = ((tick&31) + corner·8)·0x800 + unitId`;
  amp = `(2 − 2·min(speed, maxvel/2)/(maxvel/2))` scaled by
  `min(tick − ctrl+0x2a, 60)/60` — the bob is in the *sim* height.

Slope-speed consequence (locomotion.md; substrate.md §1.2): slope index =
`pitch >> 11` clamped ±5 into the 11-entry table {25,55,70,85,100,**100**,
75,50,25,20,15} at 0x512961. Because the footprint routine is the only
ground-unit pitch writer and **upright units never run it**,
**kbots/commanders never slope-slow; tanks/vehicles do.** Aircraft
pitch/bank come from `unit_move_apply_velocity_delta` @0x0042c9db — which
feeds **both** bank and pitch from the same rotated *lateral* velocity
component (asm-verified engine quirk; replicate as-is).

## 1.3 Water, lava, drowning

- **Sea level is static** — no tides. OTA `tidalstrength` (default 0.5f
  when the key is absent/negative) is only the tidal-generator income
  multiplier (economy.md §1.5); it never moves water.
- **Floaters** (bit 19): `Y = (sealevel − waterline) << 16` exactly — the
  code's `waterline·0xffff·0x10000` wraps mod 2³² to a subtraction
  (rc:72549–72551). `waterline` = FBI byte at unitdef+0x22c. Upright+hover
  snap clamps `Y = max(ground, sealevel − waterline)`.
- **Submerged tests** are all on the integer Y word (+0x70 s16) vs the sea
  byte: speed halving (Y < sea, ×0x8000>>16, skipped for
  floater|canhover), drowning (Y ≤ sea), COB `setSFXoccupy` states 0–4
  (cosmetic/script-visible only).
- **Water/acid damage** (`unit_post_think` rc:72800–72809): every
  `GameTime % 30 == 0`, if OTA `waterdoesdamage` ≠ 0 AND `waterdamage` ≠ 0
  AND unit integer Y ≤ sea AND NOT canhover:
  `unit_apply_damage(0, unit, waterdamage, kind 0xb)`. Kind 0xb
  **suppresses the network damage broadcast** — every client computes it
  deterministically. Normal defender scaling applies (armored modifier +
  veterancy). Floaters and subs take it; hovers are exempt; can kill.
- **Lava** (`lavaworld=1`): no separate damage — the same waterdamage keys.
  Its sim effect is at load: `map_edge_plotcell_mark_impassable` @0x0045a098
  writes **0xfffd into every cell whose min corner ≤ sea level**
  (rc:68086–68096) — lava is unpathable/unbuildable for everything. Also
  selects lava explosion art and gates commander-spawn retry.
- **`nosealeveltrigger=1`**: projectiles do not detonate at the water plane
  and surface-crossing splash is suppressed (rc:80298, 81388).
- Weapon/water interaction (fire gates, waterweapon, groundbounce) is
  specified in combat.md §3.1/§4.1; the terrain-side anchors: ground hit =
  `projY(int) < cell min byte (+6)`; water hit = `projY < sealevel` unless
  waterweapon/nosealeveltrigger.

## 1.4 Map edges

`map_edge_plotcell_mark_impassable` @0x0045a098 (rc:68019–68098) stamps
0xfffd (where currently 0xffff/0xfffe) on: the **rightmost two columns**;
top rows while `16·row − height/2 < 0` and bottom rows while
`16·row − height/2 > heightWU − 0x80` — the margins grow with terrain height
because TA projects terrain up by height/2 px. Units whose footprint leaves
the grid are parked in an out-of-bounds sector with no occupancy stamped;
the bilinear refuses the last row/column; the footprint settle skips
out-of-range corners. Projectiles: an off-map cell lookup returns NULL →
immediate termination (rc:80992–80996).

## 1.5 Features and wreckage as sim state

### Featuredef record (0x100 bytes, table at `g_sim_base+0x1426f`)

Parse `featuredef_load_single` @0x00419263 (rc:18613–18928); float stores
asm-verified. Sim-relevant fields: +0x94/+0x96 footprint x/z (s16);
+0xb4 `seqnameburn` ptr (burnability gate); +0xe4 `burnweapon` →
**weapondef** ptr; +0xe8 `sparktime` stored **ftol(seconds × 30.0)** ticks
(the ×30 fmul is dropped by the C recomp — asm 0x00419a10); +0xea u16
`damage` = feature max HP; **+0xec f32 `energy`, +0xf0 f32 `metal`** (both
&0xffff-masked); +0xf4/+0xf6/+0xf8 u16 `featuredead`/`featureburnt`/
`featurereclamate` successor indices (0xffff none); +0xfa u8 `height`
(projectile collision); +0xfb u8 `spreadchance` %; +0xfc u8 `reproduce` %;
+0xfd u8 `reproducearea` cells; +0xfe u16 flags: bit0 sprite (no `object=`),
bit1 animating, bit4 `flamable`, bit5 `geothermal`, bit6 `blocking`, bit7
`reclaimable`, bit8 `autoreclaimable` (**default 1**), bit9
`indestructible`, bit11 no-draw-under-gray (force-set for the DragonsTeeth/
Fortification record names). **Not parsed in 3.1c**: `hitdensity`,
`burnmin`, `burnmax`, `permanent`.

### Placement — `featuredef_cell_feature_set` @0x0041a50a (rc:19457–19570)

Bounds-checks the footprint; **clears every non-empty footprint cell
first** — clearing **fails on indestructible features and sentinels → the
whole placement aborts** (this is why wrecks can fail to spawn). 3DO
features need a slot in the **2048-entry anim pool** (0x30-byte records at
`+0x1420b`; pool full → abort); geothermal features spawn a smoke anim.
Extension cells get 0xfffe + dy/dx; ends with a path-blocker region update.

### Runtime lifecycle — `featuredef_anim_update_all` @0x0041a7d7 (per tick, substrate.md §1.1 step 6)

1. Global anims for `animating` featuredefs.
2. **Reproduce scan**: exactly one cell per tick (rotating index at
   +0x14257, decrementing W·H−1 → 0). If it holds a real, non-burning
   feature anchor: draw `rand(100) < reproduce`; then
   `targetCol = idx % width + rand(area) − area/2`,
   `targetRow = idx / height + rand(area) − area/2` — **asm-confirmed
   `idiv [width]` for the mod but `idiv [height]` for the div**: a genuine
   engine bug, correct only on square maps. **Replicate the bug.** Place the
   same feature type iff the target cell is exactly 0xffff and the source
   cell's ground occupancy is 0. All draws are on the sim MINSTD stream —
   vegetation spread is RNG-stream-relevant every tick.
3. Active anim slots: 3DO corpse physics (`pos += vel`; underwater → fixed
   sink velocity −0x2ccc0000 raw = −0.175 wu/tick [U-TA7]; above ground →
   `vel.y −= gravity`); die/reclamate anim completion →
   `featuredef_cell_transform`; **burning**: smoke every `tick % 3 == 0`,
   burn anim, and a one-shot spark countdown → fire spread.

### Fire — ignite, spread, burnweapon

- **Ignition** `featuredef_cell_fire_start` @0x00419e79: needs
  `seqnameburn` and no active anim. Spark countdown = `rand(sparktime/2) +
  sparktime/2` ticks. Local ignitions broadcast `0F FE x z`; **remote
  clients set the no-spread bit — fire spreads only on the igniting
  (master) machine** and propagates by message.
- **Spread** `featuredef_fire_spread` @0x0041a2e9 (one-shot per burn, when
  the spark countdown hits 0): (a) full **7×7 box** (±3, excluding center):
  each non-burning `flamable` feature ignites iff `rand(100) <
  spreadchance` (of the target); (b) **wind probe**: 5 steps of
  `pos += windComponent × 0x20000 >> 16` (= 2× wind) from the anchor, same
  roll per new cell; (c) `burnweapon` ≠ 0 →
  `proj_detonate_at_position(weapondef, featurePos)` — **a real ownerless
  splash detonation**: burning forests damage units.
- **Feature damage** `featuredef_cell_damage` @0x0041ab6f (called per
  feature cell in every splash radius, rc:80464): gated on world-rules byte
  +0x37f2f bit3 and not `indestructible`. In MP only the **session master**
  applies feature damage (clients forward `0F <weaponIdx> x z`; the master
  broadcasts the resulting transition `0F FD/FE/FF`). If flamable AND the
  weapon's firestarter byte ≠ 0 (**used as a boolean — the percentage is
  not rolled** [U-TA10-adjacent; see combat.md]): ignite instead of damage.
  Else accumulate `weapondef damage (+0xd4)`: sprite-idle features
  accumulate in **cell+0xa of the cell actually hit**; burning/3DO features
  in the anim slot (+0x26). On `≥ featuredef.damage` → die anim →
  **featuredead** successor.
- **Transforms** `featuredef_cell_transform` @0x0041a10f: die →
  featuredead, reclaim → featurereclamate, burn-done → featureburnt;
  successor 0xffff → cell emptied; 3DO position/orientation carried over.

### Wreckage chain (cross-ref combat.md §7.1)

`unit_on_death_spawn_wreck` @0x0045c464 (rc:69735–69772): start index =
unitdef `corpse` (+0x1bc); **wreckLevel N ≥ 2 walks featuredead N−1
times** (Killed-script return 1 = corpse, 2 = heap, …). The wreck keeps the
unit's exact position and 6-byte orientation; the cell owner nibble records
the dead owner. Placement aborts (no corpse) if any footprint cell can't be
cleared or the anim pool is full. Underwater non-isfeature wrecks get the
sink fields (+0x1c=0, +0x18=0xffffd334) [U-TA7]. Wreck HP = the feature's
`damage`; splash erodes wrecks down the featuredead chain; reclaim yield =
featuredef `metal`/`energy` (specials.md §3.2). Resurrection eligibility =
`unit_is_dead_wreck` (rc:34092).

## 1.6 Metal in the ground, extraction

Cell metal byte (+7) writers, in load order:
1. **`SurfaceMetal` flood** — every cell (v0x2000; clamped ≥0).
2. v0x1020 per-cell metal byte (legacy only).
3. **Metal patches** — `featuredef_apply_height_to_cells` @0x00418ed9
   (misnamed; end of map_load): for every feature whose def has
   **`metal ≠ 0` AND `indestructible=1`**, writes `ftol(metal)` into cell+7
   across the footprint (no scaling — asm has no fmul). **TA metal spots
   are indestructible features with metal=N**; being indestructible they
   also can never be cleared, and they block placement only via the normal
   blocking-feature rules.

**Extractor yield is computed ONCE, at placement** (`unit_metal_extractor_tick`
@0x00428ef5, called from unit spawn): gated on `extractsmetal` > 0;
`yield (unit+0x58 float) = extractsmetal × Σ over footprint cells
(metalByte + 1)` — note the **+1 floor per cell** (an extractor on zero
metal still produces footprintArea × extractsmetal). COB gets
`SetSpeed(Σ)`. Each economy settle adds the cached yield as metal **only
when the unit's energy demand was satisfied** — an energy stall stops
extraction (economy.md §1.5 items 1–2). There is no extraction radius and
no depletion; cell metal never decreases.

AI reads: `SurfaceMetal` gates extractor-placement heuristics with a MINSTD
draw (rc:6176); patrol/guard auto-reclaim target selection
(`map_find_nearby_resource_features` @0x004571b3) draws **3 MINSTD samples
per resource type** over reclaimable+autoreclaimable features — sim-stream
relevant whenever units patrol.

## 1.7 Yardmaps and build-site legality

### Yardmap parse (rc:23902–23971)

Parsed **only when `BMcode=0`** (buildings); mobiles get a null yardmap.
Buffer at unitdef+0x14e, footprintx × footprintz bytes row-major. Any
character not in the table is **skipped without consuming a cell**
(including lowercase 'g' and whitespace); if the string runs out, the
**last accepted character repeats** for all remaining cells. An empty/
missing YardMap on a building over-reads into stack garbage — no length
guard [U-TA1].

| char | code | bits set |
|---|---|---|
| `.` | 0x00 | none |
| `y` | 0x29 | 0,3,5 |
| `O` | 0x2b | 0,1,3,5 |
| `c` | 0x2d | 0,2,3,5 |
| `o` | 0x2f | 0,1,2,3,5 |
| `Y` | 0x31 | 0,4,5 |
| `C` | 0x35 | 0,2,4,5 |
| `w` | 0x37 | 0,1,2,4,5 |
| `f` | 0x6f | 0,1,2,3,5,6 |
| `G` | 0x8f | 0,1,2,3,7 |

Bit semantics: **bit0** = yard cell — stamps the cell+0xc yard marker
(set for every non-'.' cell regardless of open state) and collides with
other yards; **bit1** = occupied while the yard is **OPEN**; **bit2** =
occupied while **CLOSED** (stamp mask selected by unit+0x10f bit 2 = the
yard-open state); **bit3** = ground cell (contributes min/max to the
height/slope test); **bit4** = water cell (contributes max height to the
water test — the build-over-water chars 'Y','C','w'); **bit5** =
blocking-feature test applies (includes the 0xfffc/0xfffd sentinels; '.'
and 'G' exempt); **bit6** ('f' only) = additionally fail on
**indestructible** features even when non-blocking; **bit7** ('G' only) =
geothermal requirement. Consequences: 'o'/'w'/'f'/'G' always occupied,
'c'/'C' occupied only closed, 'O' occupied only open, 'y'/'Y'/'.' never —
'y' rows are factory exit lanes.

**Open/close**: COB writes unit value 0x12 (YARD_OPEN) →
`map_unit_try_move_to_cell` @0x004567da: first verifies every
would-become-occupied cell is free of other units; only then flips the
state bit and re-stamps + path-blocker update — **the engine can silently
refuse a COB open/close request while units stand in the yard**. Occupancy
stamped = unit id into cell slot 1.

### Placement test — `map_unit_can_place_at` @0x00456287 (rc:64675–64818), exact order

1. **Bounds**: x ≥ 1, z ≥ 1, x+fx < W, z+fz < H.
2. **LOS (cursor path only)**: footprint center must be explored; if the
   spot is not *currently visible*, all unit-occupancy and yard-overlap
   rejections are **skipped** — ghost placement over unseen enemy units is
   legal and fails later at build time.
3. Per footprint cell (row-major, yardmap byte b): metal sum += cell+7
   (**all** cells, even '.'); b&8 → track min(+6)/max(+5); b&0x10 →
   maxWater = max(+5); b&1 AND the cell's yard marker set → fail; b&6 AND
   ground occupancy ≠ ignoreUnitId → fail; b&0x20 AND blocking
   feature/sentinel → fail; b&0x40 AND indestructible feature → fail;
   b&0x80 → require a `geothermal` feature under at least one such cell.
   Reclaimable features are **not** auto-cleared — non-blocking features
   simply coexist with the building.
4. **Geo**: any 'G' cell and no geothermal feature found → fail. (The vent
   feature itself is `blocking`, which is why 'G' deliberately lacks bit5.)
5. **Slope**: fail if `maxGround − minGround > MaxSlope` (unitdef+0x228,
   strict >). buildHeight = minGround; with **no** ground cells (pure-water
   yardmap) buildHeight = `sealevel − waterline`.
6. **Water window** (asm-exact): fail if `maxWater > buildHeight`
   (unsigned); fail if `minGround < sealevel − MaxWaterDepth` (+0x1be s16);
   fail if `max(maxGround, maxWater) > sealevel − MinWaterDepth` (+0x1c0
   s16). Defaults (10000/−10000/0xff) make all three no-ops unless the FBI
   overrides.
7. Outputs: build height, and the footprint **metal sum** (consumed by the
   extractor-placement AI).

Build execution re-validates via `map_unit_can_land_at` → same function
with **no LOS mask but full occupancy enforcement**; retries every 30 ticks
("Waiting for target area to clear"), aborts after 10; on success the frame
is seated at `y = minCorner << 16` (or sealevel−waterline). **No terrain
flattening** — the height bytes are never written after map load.

## 1.8 Wind

Producer (`sim_update_cinematic_scroll` @0x00463cff, per tick, substrate.md
§1.1 step 8): when `tick > nextRoll`:
- `nextRoll += (crt_rand()×10/0x8000 + 5)·30` — **CRT draw, 5–14 s**
  (correction 1 above).
- `speed = minwind + math_rand_bounded(maxwind − minwind)` — **MINSTD**
  (bound < 2 draws nothing).
- heading (only if speed ≠ 0): `math_rand_bounded(0x10000)` — **MINSTD**.
- Components: `windX (+0x37ecc) = −2·isin(heading)·speed`,
  `windZ (+0x37ed4) = −2·icos(heading)·speed`; the Y slot (+0x37ed0) is
  never written. Normalized strength float +0x37ede = `speed/5000`, clamped
  1.0; a wind-changed flag (+0x37ee2) is 1 only on the re-roll tick.

Complete consumer inventory: (1) projectile drift — ballistic-fall/dropped
branches add the wind vector to **position** each tick (rc:81306–81313;
includes meteors and bombs); (2) fire-spread wind probe (§1.5); (3)
windmill COB — on the changed flag, `SetDirection(heading)` +
`SetSpeed(speed<<4)` for `windgenerator` units (per-unit, before weapons —
substrate.md §1.1); (4) windgen income = `strengthFloat × windgenerator`
per settle (economy.md §1.5); (5) cosmetic anim particles (pos += wind×8) —
**which also consume CRT draws inside the sim tick** [U-TA5]; (6) AI build
scoring (windgen score zeroed when maxwind < 2500).

## 1.9 Meteor weather

Globals in `.data` (0x526100–0x52614c). OTA schema keys: `MeteorWeapon`
(name), `MeteorRadius` (cells), `MeteorDensity` (impacts/s),
`MeteorDuration` (s), `MeteorInterval` (s). Empty name → disabled; any
zero numeric → the whole block is replaced by `gamedata/meteor.tdf
[Default]` (stock Meteor/300/2/5/60). Conversions (asm; the C dropped the
x87): `intervalTicks = ftol(30/Density)`, `durationTicks =
ftol(Duration·30)`, `warmupTicks = ftol(Interval·30)`. The weapon name is
resolved against the **weapondef** table and must have the `meteor` flag
(weapondef+0x111 bit 5), else falls back to weapondef slot 0.

Per tick (`meteor_update` @0x0042933c, after wind): when
`nextStrike ≤ tick`, `meteor_strike_begin` @0x004294b0 runs **even when
meteors are disabled** (active is immediately cleared after) — it burns
**4 CRT draws** (target_z, target_x, z-offset, x-offset) every
duration+warmup period (stock 65 s) plus once at game start. **The CRT
stream advances on every map; a lockstep reimplementation must replicate
the dead draws.** While active, each impact (`nextHit ≤ tick`, advancing by
intervalTicks): velocity = `((target − origin) << 20)/90` per axis, vy =
−0xf0000 (−15 wu/tick); **2 more CRT draws** (radius `r`, even-valued
heading); spawn at `(originX<<20 − isin(h)·r, 1350<<16, originZ<<20 −
icos(h)·r)` → 90-tick fall. Projectiles spawn **ownerless** through
`proj_launch_drag_type` @0x0046d9ff and take the dropped drift branch —
**wind displaces falling meteors**; damage flows through the normal
pipeline. In MP each impact broadcasts a type-0x0d fire event.

## 1.10 OTA/TNT sim-field enumeration

From `ota_mission_load` @0x004277e7 (rc:28435–28710) and the TNT header:

| key | effect | sim? |
|---|---|---|
| minwindspeed / maxwindspeed | wind roll range; TNT fallbacks 100/2000 | sim |
| gravity | `ftol(g × 65536 / 900)` (doubles @0x4fe960/0x4ff5e0) → +0x14263; default 0x1fdb = 8155 (≡ 112 wu/s²) | sim |
| tidalstrength | <0 → 0.5f; tidal income multiplier only | sim (econ) |
| lavaworld | below-sea cells → 0xfffd at load; lava art; spawn retry | sim |
| nosealeveltrigger | no water-plane detonation/splash | sim |
| waterdoesdamage / waterdamage | §1.3 attrition | sim |
| SurfaceMetal (schema) | cell+7 flood | sim |
| HumanMetal/HumanEnergy/ComputerMetal/ComputerEnergy (schema) | starting stocks (economy.md §2.5) | sim |
| Meteor* (schema) | §1.9 | sim |
| maxunits | SP unit cap default 200 (MP takes the lobby value) | sim |
| killmul / timemul | end-game score only | no |
| **solarstrength** | **string absent from the binary — not parsed, not consumed**; solar collectors use flat `energymake` | no |
| MohoMetal, timeofday, sealevel(OTA), metalmap | **not OTA keys** — strings absent | no |
| TNT header word 9 | sea level byte | sim |

**No day/night cycle exists.** The complete set of time-varying ambience
with sim consequence: wind re-rolls, meteor showers, feature fire spread +
burnweapon, feature reproduction, and periodic water damage.

---

# 2. Total Annihilation: Kingdoms

## 2.1 Map storage and load

`map_load_terrain_tnt` @0x0050f0f0 (rk:228029): TNT versions 0x2000/0x2010
(TA-style, sea level hdr[9]) and **0x4000** (TAK: sea level hdr[3],
4-byte/tile records); anything < 0x4000 after conversion is fatal ("Old
format map files not supported"). Globals (`g_slot_table_base`-relative):
+0x19e98/+0x19e9c width/height in tiles; +0x19e88/+0x19e8c wu extents;
+0x19e90/+0x19e94 playable clamps (wu−0x20 / wu−0x80); +0x19f04 cell array
stride **0xe**; +0x19ef8 sea byte; **+0x19ecc gravity = hardcoded 0x1fdb**
(rk:228204 — not map-fed; weapons scale per-weapon via TDF
`gravityadjustment` in the ballistic solve, combat.md §4.2);
+0x19ed0 tidalstrength (0.5f floor) — **no reader anywhere: vestigial**;
+0x19ec4/+0x19ec8 min/max wind; +0x19edc/+0x19ec0 feature-type table
(stride 0x140) / count; +0x19e74 feature instance pool (0x800 × 0x60);
+0x19ef4 per-tile u16 player reveal bitmask; +0x19f18… an 8×8-tile
pathfinding sector grid (byte 0 = max sector height floored at sea).

Cell record (0xe): +0/+2 ground/air unit id; +4/+5/+6 height and corner
max/min (`game_update_tile_passability_range` @0x0050ed60); +7 load param
(=10) or **corpse owner player id** [U-TAK2]; +8 feature type/sentinel
(same sentinel set as TA; **0xfffb converts to cell+0xd bit 7 =
water-allowed marker**, and in the buildable check upgrades class 6→7);
+0xa/+0xb instance index or damage accumulator / extension dy,dx; +0xc
flags (low 11 bits ambient-sound countdown; 0x1000/0x2000 yard-gate marks;
0x4000 preserved TNT bit; 0x8000 read by buildable checks); +0xd flags
(bit3 has-instance, **bit4 building-occupied ground**, bit7 water-allowed).

Feature types with `RandomOrientation` (flag bit 16) take a **random
16-bit initial rotation at load** (rk:228345–228358) — an RNG-stream
consumer during map load.

## 2.2 Ground follow

Dispatcher `game_entity_update_elevation` @0x0051b2a0 (per unit per tick
from `game_unit_update_tick`), gated on the moved flag (0x4000) or the
floating def flag (ships re-evaluate every tick for bobbing):

- def flag 0x100000 → snap `Y = map_interpolate_height(pos) << 16` (the
  standalone bilinear @0x00511170 — same 4-bit-fraction math as TA,
  returns −1 out of bounds); floating variant clamps at
  `sea − waterline (+0x248)`.
- def flag 0x80000 → pure floater pin `Y = (sea − waterline) << 16` (the
  ·0xffff wrap again).
- else → `game_entity_sample_terrain_height` @0x0051ad20
  (rk:237910–238101), the TA footprint settle's descendant:
  1. 4 contact vertices of the model ground plate (object3d at def+0x2a0,
     primitive obj+0xc), rotated by yaw via `math_vec2i_rotate_inplace`
     (an **x87 fsin/fcos path** — substrate.md §2.2); sample =
     (x+offX, z−offZ); any corner out of bounds → no update.
  2. Bilinear per corner over the 16-wu tile.
  3. **Ship bob** (def flag 0x1000, alive): corner heights floored at sea,
     then `+ amp·cos(phase)`, `phase = ((scaled_ms & 0x1f) + corner·8)·0x800
     + s16(unit+0x82)`; amplitude 2 wu scaled down by HP thresholds and a
     60-tick spin-up.
  4. Y integer half (+0x6e) = `((c0+c1)/2 + (c2+c3)/2) / 2`; **pitch
     (+0x80) = atan2((c2+c3)/2 − (c0+c1)/2, d)**; **roll (+0x7c) =
     atan2(c0 − c1, d)** — d is an `__ftol`'d float plate extent whose x87
     chain the decompiler dropped [U-TAK3]; sign vs travel direction
     depends on the plate winding [U-TAK1].

Slope-speed consumer: index = `pitch >> 11` clamped ±5 into
`g_speed_scale_table` @0x615bcc (the same table values as TA —
substrate.md).

## 2.3 Void cells, sentinels, edges

- TNT 0xfffc → void: stamped as-is; heights still load. Build checks fail
  on any sentinel other than 0xfffe/0xffff; the per-movement-class
  passability raster (3-bit codes packed 4 bits/cell at def+0x348, built
  by `game_compute_unit_passability` @0x004dfee0 calling the buildable
  test per cell) makes void code 0 = impassable. **No falling-into-void
  mechanic.** Projectiles fly over void normally.
- 0xfffd stamped post-load by `map_fixup_invalid_tile_indices` @0x0050eef0:
  last two columns, height-projected top/bottom fringes, and **every
  underwater cell when lavaworld=1** — same shape as TA.
- Placement requires tile ≥ 1 and the footprint fully inside; AI movement
  clamps targets 192 wu inside the playable clamp; off-map units park in
  the overflow path sector; **off-map projectiles are NOT terminated** —
  they fly until their lifetime expires (rk:249917–249920, 251638–251643;
  a TA↔TA:K behavioral difference).

## 2.4 Water and lava

- Sea byte is static (a debug console command can set it; nothing animates
  it). `tidalstrength` parsed, floored to 0.5, **never read**.
- **Environmental damage** (rk:240139–240148): every `tick % 30 == 0`, for
  local/AI owners, if `waterdoesdamage` ≠ 0 AND `waterdamage` ≠ 0 AND
  integer Y ≤ sea AND the def's floating flag (0x1000) is clear →
  command packet class **0xd** for `waterdamage`. Same number for lava and
  water; floaters exempt; class 0xd draws no retaliation.
- `lavaworld=1`: underwater cells 0xfffd at load (lava unpathable —
  **unlike TA water**, which stays pathable), splash effect class 10, and
  weapons load `lavaexplosionclass` art.
- `nosealeveltrigger=1`: no water-surface detonation, no splash spawn,
  silent underwater deaths.
- Projectile/water: weapon flag 0x800 skips ground/feature checks; below
  sea and flag 0x2000 clear and nosealeveltrigger=0 → detonate at the
  plane; ground contact with flag 0x1000 → bounce `vy = −v/4` (combat.md
  §4.2).

## 2.5 Features as sim state

### Feature type record (stride 0x140) — `game_feature_register` @0x00493920 (rk:124327)

Sim-relevant fields: +0xb0/+0xb2 footprint; +0xb4 `DamageCategory` hash;
+0x120 `BurnWeapon` (a full 0xd8-byte weapon record); +0x124 `sparktime`
u16; **+0x126 u16 `damage` = feature max HP**; **+0x128 f32 `energy` —
parsed, ZERO consumers: vestigial (TAK feature reclaim yields nothing)**;
+0x12c/+0x12e `featuredead`/`featureburnt` successor indices;
+0x130 `decomposeTime`; **+0x134 f32 `sacredsite`** (mana multiplier, 0 =
not sacred); +0x138 `height`; +0x139 `spreadchance`; +0x13c flags: bit0
sprite, bit4 `flamable`, bit5 `blocking`, bit6 `reclaimable`, bit7
`autoreclaimable` (default 1), bit8 `indestructible`, bit11
`resurrectable`, bit14 `isbuilding`, bit15 `isstone`, bit16
`RandomOrientation`, bit18 `isfrozen`, and **bit17 (0x20000) = derived
"fully destructible chain"**: after all TDFs load,
`game_feature_resolve_dead_burnt_types` @0x004944a0 walks each successor
graph and clears 0x20000 only for chains that reach an
indestructible+blocking type. **Not parsed** (present in data, ignored):
`category`, `world`, `hitdensity`, **`reproduce`, `reproducearea`** — TAK
features do not reproduce.

Pathing consequence: movers may **plan** through destructible blocking
features (trees: blocking && 0x20000) but never through walls whose chain
ends indestructible (rk:222306–222311).

### Stamping — `map_tile_set_type` @0x00495360 (rk:125480)

Sentinel guards; every covered cell with an existing feature is
`game_feature_remove`d — failure (indestructible) **aborts the whole
placement**. 3DO types allocate an instance (damage accumulator +0x26,
decompose countdown +0x3c, burn-spread countdown +0x44, sink velocity
−0x2ccc raw); sprite types use cell+0xa as the damage accumulator.
**Sacred-site registry**: any type with sacredsite ≠ 0 appends
`{active, x, y}` to `g_route_table` (stride 0x65); `game_feature_remove`
deactivates the entry. Extensions get 0xfffe + dy/dx; cell+7 = the flags
param (player id for corpses).

### Damage, fire, decompose

- `game_apply_unit_damage` @0x004961a0 (rk:126094): indestructible immune.
  **Host-authoritative**: non-hosts relay requests as wire 0x0d; the host
  broadcasts destruction/ignition/replacement as wire 0x0c (subtype 1/2/3).
  Flamable + firestarter-bit weapon → ignite instead of damage; else
  accumulate weapon damage (sprite: cell+0xa; 3DO: instance+0x26) until
  ≥ type `damage` → die → featuredead. The cell+0xc 0x800 "already
  burning" guard is **dead code** — no setter exists; duplicate ignition
  is prevented in spawn_at_tile instead.
- Ignition `game_feature_spawn_at_tile` @0x00494b40: needs `seqnameburn`;
  spread countdown = `sparktime/2 + rand(sparktime/2)`; remote-spawned
  instances (flag bit3) never spread.
- Burn tick in `game_update_particles` @0x004959c0: flame particles every
  3rd tick; countdown 0 → `map_tile_spread_area_effect` @0x00495110: 7×7
  box `rand(100) < spreadchance` per flamable neighbor, then a **5-step
  walk along the wind vector** (+0x19f60/+0x19f68 ×0x20000 — the same
  globals the wind scheduler writes, §2.7), then **BurnWeapon fired as a
  projectile at the tile**. Burn-out → featureburnt.
- **Decompose**: corpse instances count down `decomposeTime` (+0x3c); at 0
  a 60-tick dissolve (sink/fade) removes the wreck. Reclaim-channeling
  **resets the countdown every tick** (rk:4374–4383).

### Corpses, reclaim, resurrect

- Corpse spawn `game_unit_spawn_child` @0x00512ee0: unitdef+0x24e normal /
  +0x250 alt / +0x252 petrified-stone corpse types; the chain depth walks
  featuredead successors; spawn carries the dying unit's position+velocity
  and stamps **cell+7 = owner player id**; below sea → sink velocity.
  Frozen/stone statues have no decompose (isfrozen/isstone chains persist).
- **Reclaim** `game_order_reclaim_execute` @0x00406250: gated on FBI
  `canreclaim` (+0x264 bit 11) and feature `reclaimable` (+ instance bit4).
  Channeled; completion = die-anim in erase mode + wire 0x0c subtype 3.
  **No resource credit anywhere** — TAK reclaim just clears the feature
  (the `energy` field is inert; specials.md §3.5).
- **Resurrect/convert** (`game_order_convert_execute` @0x004068b0;
  `game_unit_order_reclaim_update` case 8 @0x004207d0): channel → spawn the
  unit (inheriting the corpse instance's velocity) → remove feature → HP =
  maxdamage/10 (min 1) or full → broadcast 0x30c.

### Sacred sites (mana in the ground)

Economy phase B (rk:239758–239806; economy.md §4.3): units without the
'S'-yardmap flag add flat `mogriumincome` (+0x20a). Units **with** it
(unitdef+0x264 bit 31) scan their own footprint tiles for a
sacredsite-bearing feature: **income += mogriumincome × sacredsite only
when count ≥ feature footprintx × footprintz — the WHOLE stone must be
covered; partial coverage contributes 0** (asm-verified
`fld [udef+0x20a]; fmul [ftype+0x134]; fadd` @0x51d7a7). Stock data:
sacred stones are 2×2 indestructible features with sacredsite 1.0/1.5/2.0
(weak/swarthy/powerful); `aralode.fbi` has `mogriumincome=10`,
`yardmap=S` → 10/15/20 mana/s. Credited `income × 1/30` per tick.

## 2.6 Yardmap and build legality

Parse in `game_unit_load_info_from_tdf` (rk:162602–162689), buildings only;
**mobiles get an all-0x29 map**. Chars: `.`→0x00, `y`→0x29, `Y`→0x31,
`c`→0x2d, `C`→0x35, `o`→0x2f, `O`→0x2b, `w`→0x37, `f`→0x6f, and
**`S`→0x8f which ALSO sets unitdef+0x264 |= 0x80000000** (the
sacred-producer flag). Same skip/repeat parser behavior as TA. No stock
TAK unit uses `f` or `Y`.

Bit semantics (consumers): bit0 = claims ground (cell+0xd bit 4); bit1/bit2
= occupied while yard open/closed (mask by entity+0x12f bit 2; gate-units
+0x264 bit 30 additionally mark closed-only cells with cell+0xc 0x2000);
bit3 = height/slope-sampled; bit4 = open-exit cell — **must not sit above
the base height** (≤ placement height gate); bit5 = feature-blocked test;
bit6 = tolerate destructible features ('f'); bit7 = **sacred-site cell**.

Placement — `game_map_check_entity_placement` @0x00507400
(rk:221426–221664), per cell then: slope `max−min > maxslope (+0x23c)` →
fail; placement height = min; bit4 cells' max must be ≤ that height; bit0
fails on another building's ground (cell+0xd bit 4); bits1|2 fail on live
foreign unit occupancy; bit5 fails on sentinels/blocking features; bit6
fails only on indestructible; **bit7: count sacredsite cells and fail
unless the whole stone is covered** (same rule as the income); water
window `sea − maxwaterdepth (+0x192) ≤ minH` and `maxH ≤ sea −
minwaterdepth (+0x194)`; footprint with no bit3 cells seats at
`sea − waterline (+0x248)`. Spawn re-check `game_check_placement_valid`
@0x00507d10 delegates buildings to the same test. **Lodestone auto-snap**:
if yardmap[0] has bit7, `game_resolve_spawn_world_pos` @0x00412f80 walks
the sacred-site registry and snaps the build to the **nearest valid sacred
tile**. Crush arbitration on footprint collision sets yield/dirty flag
bits 0x400000/0x800000 (inverted for controller type 3 [U-TAK7]); crushing
never destroys features.

## 2.7 Wind

Scheduler (mislabeled `ai_update_wander_timer` @0x00525170,
rk:246007–246051), per tick; on expiry of the next-change tick:
- `speed = minwind + rand_range(maxwind − minwind)` (map keys
  minwindspeed/maxwindspeed, defaults 100/2000);
- if speed ≠ 0: `angle += rand_range(0x4000) − 0x2000` — **±45° random
  walk, not a fresh heading** (unlike TA's full re-roll);
- components +0x19f60 = sin(angle)·speed, +0x19f68 = cos(angle)·speed;
- next interval: if `|sin·speed| < |cos·speed|` →
  `(rand·6/0x8000 + 3)·30` ticks (**3–8 s**) else
  `(rand·10/0x8000 + 5)·30` (**5–14 s**);
- change-flag bit for one tick.

Consumers: COB `WindChange(speed, angle − yaw)` for defs with +0x260 bit 31
(sails); script get-values 0x18 (relative angle) / 0x19 (**speed << 4**);
cosmetic particle drift ×8; **fire-spread bias** (§2.5). **No projectile
drift** — no wind reads exist in any projectile path (TA↔TA:K variance).

## 2.8 Map metadata enumeration

`KMAP\*.ota` `[GlobalHeader]`, parsed in `game_load_mission` @0x004c7a50
(rk:168677–168797): `minwindspeed`(100) / `maxwindspeed`(2000) → wind;
`tidalstrength` → stored, unread; `lavaworld` / `nosealeveltrigger` /
`waterdoesdamage` / `waterdamage` → §2.4; `hasscenario`; `maxunits`(250);
per-slot `Player%i`; `killmul`/`timemul` (score only). Water level is TNT
header data. **No gravity key, no starting-mana key, no tide/weather/
day-night keys; "hailstorm" is only a weapon subtype.** Meteor weather does
not exist in TA:K.

---

## 3. TA ↔ TA:K variance table

| Aspect | TA | TA:K |
|---|---|---|
| Cell stride | 0xd | 0xe (adds a flags byte at +0xd) |
| Sea level source | TNT hdr[9] | TNT hdr[3] (v0x4000); hdr[9] for legacy versions |
| Gravity | OTA-overridable, `ftol(g·65536/900)`, default 8155 | **hardcoded 8155**; per-weapon `gravityadjustment` in the solve only; in-flight sim projectiles unaccelerated |
| Tidal | 0.5f default, drives tidalgenerator income | parsed, floored 0.5, **never read** |
| Ground-follow | 3DO ground plate, mean-of-4, pitch+bank, hover bob | same shape; pitch+roll; ship bob amplitude HP-scaled; rotate via x87 fsin/fcos |
| Lava | below-sea cells 0xfffd; water stays pathable | same 0xfffd rule; splash class 10; lavaexplosionclass |
| Water damage | kind 0xb, every 30 ticks, hover-exempt, no net broadcast | class 0xd, every 30 ticks, floater-exempt |
| Off-map projectiles | terminated immediately (NULL cell) | fly until lifetime expiry |
| Feature reproduce | yes — 1 cell/tick scan, **idiv-by-height bug** | key not parsed — no reproduction |
| Feature fire | master-authoritative spread, 7×7 + 5-step wind probe + burnweapon | host-authoritative, same spread shape, BurnWeapon projectile |
| Feature reclaim yield | lump metal+energy | **nothing** (energy field vestigial) |
| Metal in ground | cell+7: SurfaceMetal flood + indestructible metal features; extractor Σ(cell+1) | none — resource-in-ground = sacred-site features × mogriumincome |
| Wreck decay | featuredead chain via splash damage; no timer | `decomposeTime` countdown + dissolve; reclaim channel resets it; stone/frozen persist |
| Random feature orientation | none | RandomOrientation flag draws a 16-bit rotation at load |
| Yardmap chars | . y O c o Y C w f G (G = geothermal) | . y Y c C o O w f **S** (S = sacred site + producer flag) |
| Special ground resource gate | 'G' requires a geothermal feature under the footprint | 'S' requires the whole sacred stone covered (build AND income) |
| Yard-overlap rule | bit0 cells collide with any other yard marker | bit0 collides with building-ground flag (cell+0xd bit 4) |
| Build LOS rule | unexplored → fail; explored-but-not-visible skips occupancy tests | explored/pathable raster pre-gate when an obstacle map is passed |
| Wind heading | fresh `rand(0x10000)` each roll, 5–14 s | ±45° random walk, 3–8 s or 5–14 s by axis dominance |
| Wind on projectiles | drifts ballistic-fall/dropped shots (and meteors) | none |
| Meteors | full system; 4 dead CRT draws/cycle even when disabled | absent |
| Pathfinding view of features | blocking bit fails cells | blocking fails unless the destructible-chain bit (0x20000) lets planners route through trees |

---

## 4. DELTA appendix — kbot `engine/sim` vs this spec

Verified read-only at kbot HEAD (wasm-bridge anchors from the extracted
`@coreprime/kbot-engine` module snapshot).

1. **Terrain storage is close but calibrated wrong**: kbot keeps the raw
   height bytes at 16 wu/cell with bilinear ground height
   (`engine/sim/terrain.go:96-122`) — good — but applies a **0.61 visual
   height scale** (`internal/studio/sandboxmap.go:32-43`) and a
   **`SlopeScalePct` 40% hack** (`terrain.go:25-33,246-259`) instead of
   the engines' real rule: raw byte heights, slope legality =
   corner-max−min vs MaxSlope (strict >), and slope *speed* from the
   ground-plate pitch through the ±5-index percent table. kbot's
   per-cell-crossing `|dh| ≤ maxslope` directional check
   (`terrain.go:177-197`) and proportional climb slowdown
   (`step.go:965-982`) match neither engine.
2. **No unit pitch/bank at all** — grep-confirmed only `loco.Heading`
   exists. The whole §1.2/§2.2 ground-plate settle (and with it the real
   slope-speed input, TA's kbot-vs-tank distinction, hover/ship bob) is
   missing.
3. **Ships pin to sea level, subs to the seabed** (`terrain.go:363-379`);
   no `waterline` offset; hover units get a `maxDepth = 1<<16` hack
   (`terrain.go:160-163`). No submerged speed halving.
4. **Water damage absent** (parsed at `formats/gamedata/common/ota.go:36`,
   editor-display only). No lavaworld 0xfffd blocking; voids exist but
   from the 0xFFFC sentinel only.
5. **Features are entirely absent from the sim** — no feature entities, no
   blocking, no wreck HP/erosion chain, no burn/spread, no reproduce, no
   reclaim/resurrect targets; corpses are render events
   (`world.go:398-460`). This is the single largest world-model gap; it
   also breaks specials.md §3 (reclaim/resurrect) and combat.md §7 wreck
   rules.
6. **Metal in the ground absent**: extractor income is the flat FBI sum
   (`internal/studio/unit.go:579`); no cell metal, no SurfaceMetal, no
   Σ(cellmetal+1), no energy-stall gate. TAK sacred sites likewise
   unmodeled (no 'S' semantics, no whole-stone rule, no lodestone snap).
7. **Yardmaps**: kbot's parse (`engine/sim/yard.go:34-61`) diverges from
   the engine table — it treats `y/Y` as passable and `c/C/G` as openable
   (real TA: 'Y' is a water-height cell, 'G' is geothermal, 'c' vs 'C' is
   ground-vs-water, open/closed occupancy is bit1/bit2 driven by the COB
   YARD_OPEN handshake with engine refusal); unknown chars pad SOLID vs
   the engines' skip-and-repeat-last rule; pathfinding blocks the whole
   footprint regardless of yard state (`pathfind.go:154-176`).
8. **Build placement** (`terrain.go:266-346`): axis-aligned overlap vs
   structures only — no yard-marker collision, no feature tests, no
   geothermal/sacred gates, no LOS ghost rule, raw `hi−lo ≤ MaxSlope`
   (unscaled, non-strict), no metal-sum output, no water window from
   min/maxwaterdepth defaults, mobile units ignored (engines fail on
   ground occupancy).
9. **Wind absent** (no model, no windgenerator parse, no WindChange/
   SetSpeed COB, no fire spread), **meteors absent**, **feature
   reproduction absent** — the ambient RNG consumers in §1.8–§1.9 (MINSTD
   + the dead CRT draws) don't exist, so any future RNG-stream-faithful
   mode must add them.
10. **Gravity fixed at 80 wu/s²** (`world.go:366-369`, `Config.Gravity`
    never set by callers) vs TA 112 map-overridable / TAK 112 hardcoded.
11. The internal gameserver never installs terrain at all (no `SetTerrain`
    call in `internal/gameserver/`) — the authority path always runs the
    infinite flat Grid; only the studio wasm path loads maps.

---

## 5. Worked examples

### 5.1 TA — extractor yield on a stock metal patch

`armmex.fbi`: FootprintX/Z = 3×3, `ExtractsMetal = 0.001`. A MoonMetal01
patch (metal=112, indestructible=1) has stamped 112 into each cell of its
footprint. Mex placed fully on the patch, all 9 cells at 112:
`yield = 0.001 × Σ(112+1) × 9 = 0.001 × 1017 = 1.017 metal/s` (float, the
Σ computed in integers then scaled by 1/65536 after a <<16). The same mex
on bare ground with SurfaceMetal=0 still yields
`0.001 × (0+1) × 9 = 0.009/s` — the +1 floor. Income is added per settle
only when the previous window's energy demand was satisfied.

### 5.2 TA — the reproduce quirk on a non-square map

Map 128×64 cells. Scan index idx = 8000: source col = 8000 % 128 = 64,
source row = **8000 / 64 = 125** — off the 64-row map (the correct row,
8000/128 = 62, is never computed). The target-cell bounds check rejects
the out-of-range row, so on wide maps a large fraction of reproduction
attempts silently fail *after* consuming their MINSTD draws. On 64×128
(tall) maps the div by 128 aliases valid but wrong rows — features
reproduce at displaced positions. A lockstep sandbox must reproduce the
`% width` / `/ height` pair exactly, draws and all.

### 5.3 TA:K — lodestone on a swarthy stone

`aralode.fbi`: `mogriumincome=10`, `yardmap=S`. Swarthy sacred stone:
2×2 feature, sacredsite=1.5. Placement: the 'S' cells must cover all
2×2 = 4 stone tiles (the build snaps to the nearest registry entry), else
placement fails. Income per econ tick while built and active:
`10 × 1.5 = 15 mana/s → pool += 15 × 0.0333333 = 0.5/tick`. If the stone
is only partially under the footprint (modded footprints), the lodestone
contributes **0** — not a partial rate.

### 5.4 TA — one wind cycle's RNG cost

At the roll tick: 1 CRT draw (interval), then MINSTD draws: 1 for speed
(only if maxwind−minwind ≥ 2), 1 for heading (only if speed ≠ 0). A map
with minwind=maxwind=0 therefore consumes the CRT draw but **zero MINSTD
draws** per cycle, while a windy map consumes 2 — wind configuration
changes the MINSTD stream phase for everything after it in the tick.

---

## 6. UNKNOWN register & proposed experiments

TA:

| # | Unknown | Proposed experiment |
|---|---|---|
| U-TA1 | Empty/missing YardMap on a BMcode=0 building: the parser has no length guard and reads past the string | Modded FBI with no YardMap; inspect the parsed +0x14e buffer in a debugger; fuzz kbot's parser against the exe |
| U-TA2 | Cell+0xc owner nibble (bits 3–6): default 10, wrecks store unit+0xff — the unit+0xff writer/semantics not chased | Kill walls owned by different players; dump cells; correlate with the DT fog-draw comparison (rc:54293) |
| U-TA3 | FBI source of the occupancy class bits (unit+0x110 & 3): 1 → ground slot, 2 → air slot | Trace the movement-class parse writes; correlate canfly |
| U-TA4 | Absolute wu/tick calibration of MinWindSpeed/MaxWindSpeed (component = −2·isin(heading)·speed, units uncalibrated) | Set minwind=maxwind on a test map; measure ballistic drift per tick from a replay |
| U-TA5 | anim particle channels consume CRT draws inside the sim tick — whether channel *creation* is ever render/camera-conditional (would fork the CRT stream between machines) | Log CRT call-site PCs across two replays with different camera paths |
| U-TA6 | Schema-node scoping: SurfaceMetal/Meteor*/Human* read after `ota_map_find_schema` relies on an untraced tdf-iterator side effect | Conflicting SurfaceMetal in GlobalHeader vs schema; observe extractor income |
| U-TA7 | Underwater wreck sink fields (anim +0x18 = −11468, +0x1c = 0) — consuming tick code untraced | Sink a wreck; memory-watch the anim record; or read the settled-list tick |
| U-TA8 | OTA `mapping`/`lineofsight` (0x3921d/0x39221) consumers in the LOS grid init | Toggle the keys; diff the explored bitmask at load |
| U-TA9 | Aircraft cruise-altitude ground sampling (bilinear vs raw cell bytes) in `unit_move_air_update` | Read the caller of @0x0042c9db for +0x1427f/+0x14287 references |
| U-TA10 | weapondef +0xe6 gate in the projectile drift branch (flighttime vs another field) | Asm read at rc:81306 branch head |

TA:K:

| # | Unknown | Proposed experiment |
|---|---|---|
| U-TAK1 | Pitch/roll sign vs travel direction — depends on ground-plate vertex winding (c0..c3 order not verified against stock GBOs as it was for TA 3DOs) | Dump a known unit's ground plate with kbot; cross-check against the slope-speed table asymmetry |
| U-TAK2 | Cell+7 byte (10 at load; player id for corpses) — reader not located | Enumerate reads of cell+7 in asm; likely display/allegiance only |
| U-TAK3 | Exact float divisor in the pitch/roll atan2 (x87 chain dropped by the decompiler) | Read `icd.labeled.intel.s` @0x0051ad20 if bit-exactness is required |
| U-TAK4 | Whether any weapon vtable subclass applies in-flight gravity to sim projectiles (all 11 +0x19ecc refs audited — none in projectile update) | Walk the 0x5f36dc-family vtables; or drop-test Δvy per tick per weapon type |
| U-TAK5 | Movement-class record fields (+8..+0x13) → FBI key names (min/maxwaterdepth, slopes) need a loader cross-reference pass | Read `game_load_unit_movement_params` @0x004dfc40 against moveinfo.tdf keys |
| U-TAK6 | 'f' yardmap cells: legality pinned but unused by stock data — does the engine ever remove the tolerated feature later? | Modded FBI with 'f' over a destructible tree; build; observe coexistence |
| U-TAK7 | Crush-arbitration inversion for controller type 3 (rk:220916–220926) — which controller '3' denotes | Correlate with the player-slot state byte values (3 = remote?) in a MP session |
| U-TAK8 | 0xfffb / cell+0xd bit 7 "water-allowed" class (buildable code 6→7) — full semantic of the passability code palette {0,1,4,6,7} | Map with 0xfffb tiles; probe `game_check_tile_buildable` results per mover class |
