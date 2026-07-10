# Locomotion Specification — TA & TA:Kingdoms

Phase 1B of the KBot Sandbox lockstep-fidelity program. This document pins the
ground-truth movement model of both engines from the annotated decompiles, so
the sandbox simulation can be made tick-exact against the real games.

Sources of truth, in order of authority:

1. **TA decompile** — `TABoneyards-Recompile/totala/recomp/src/recomp.c`
   (byte-identical recompile of TotalA.exe 3.1c; image base 0x400000).
2. **TA:K decompile** — `Kingdoms-Recompile/icd/recomp/recomp.labeled.c`
   (KINGDOMS.icd; image base 0x400000).
3. **Game data** — TDF/FBI files from the flattened installs; COB scripts
   disassembled with kbot.
4. Community format docs (TADesign, TAUtil) only where the decompile is
   silent, and marked as such.

Every claim carries an anchor: `[TA 0xVA @Lnnnn]` = function VA and line in
recomp.c; `[TAK 0xVA @Lnnnn]` = recomp.labeled.c. UNKNOWNs are explicit and
collected in §12 with proposed experiments.

Frame cadence, RNG and fixed-point substrate are specified in the sibling
`substrate.md`; this document states widths and units inline so it stands
alone. Shared facts confirmed by the substrate pass and cited rather than
re-derived here: 30 Hz sim cadence with GameTime at `g_sim_base+0x38a47`
(TA); positions int32 16.16 elmos and angles int16 (65536/circle) in both
engines, driven by a 512-entry ±8192 sine table (TA VA 0x51b3e0); FBI
maxvelocity/acceleration/brakerate parse ×65536 via an fmul the decompiler
hides (the asm is authoritative for the rounding); TAK unit stride 0x138.
The substrate pass independently extracted the identical slope percent
table {25,55,70,85,100,100,75,50,25,20,15} at both 0x512961 (TA) and
0x615bcc (TAK) — two-way confirmation of §3.2.

---

## 0. Conventions and units

- **World unit (wu)**: 1 heightmap pixel. Positions are 32-bit signed
  **16.16 fixed point** (`pos >> 16` = wu). Both engines.
- **Sim footprint cell**: **16 wu**. Position → cell is
  `(pos + 0x80000 - originCell*0x80000) >> 20` — i.e. `>>20` on the 16.16
  value with half-cell (`0x80000` = 8 wu) rounding and a per-map origin
  offset. [TA 0x0042ce0f @L33212, 0x0045fb4b @L72583] [TAK 0x004db640
  @L184940]. (TAK's renderer tile is 32 wu; the sim grid stays 16 wu.)
- **Heading**: unsigned 16-bit binary angle, 65536 = full circle
  (1° ≈ 182.04 units). Unit heading at TA `unit+0x66` / TAK `unit+0x7e`.
  Arithmetic wraps naturally in 16 bits.
- **Speed**: 32-bit 16.16, **wu per sim frame**. FBI `maxvelocity=2` ⇒
  0x20000 internally.
- **Velocity vector**: `vx = -isin(heading)·speed`, `vy = 0`,
  `vz = -icos(heading)·speed` — identical formula and signs in both engines.
  [TA 0x0042c5e3 @L32843-32847] [TAK 0x004d95f0 @L183794-183800]
- **Integration order per unit per sim frame** (TA `unit_post_think`
  0x0045ff29 @L72818): order/AI tick → `unit_move_controller_tick`
  (0x0042d3c4 @L33507: steer+velocity update, then position integration,
  then anim-rate tier, then water SFX) → terrain snap (Y + pitch/bank).
  Movement runs only for units in the active team's sim slice.
- FBI/TDF numeric fields parse straight into 16.16 fixed point (decimal
  fractions supported, e.g. `Acceleration=0.017` → ≈0x45A). Exact rounding
  of the parser: see substrate.md (UNKNOWN-2 here).

### FBI field → unitdef offset map

TA loader 0x00420ac6 (@L23454-23906), TAK loader ~0x004bfa00 (@L162223-162400):

| Field | TA offset | TAK offset | Width | Notes |
|---|---|---|---|---|
| maxvelocity | +0x192 | +0x162 | i32 16.16 | wu/frame; default 0 |
| brakerate | +0x19a | +0x166 | i32 16.16 | wu/frame² |
| acceleration | +0x19e | +0x16a | i32 16.16 | wu/frame² |
| bankscale | +0x1a2 (def 0x10000) | — | i32 16.16 | visual bank |
| pitchscale | +0x1a6 (def 0) | — | i32 16.16 | visual pitch |
| moverate1 | +0x1ae | +0x182 | i32 16.16 | default `maxvelocity<<1` |
| moverate2 | +0x1b2 | +0x186 | i32 16.16 | default `maxvelocity<<1` |
| turnrate | +0x1ba | +0x18e | u16 | angle-units/frame |
| turninplacerate | — | +0x190 | u16 | TAK only (pitch/2nd axis + stat queries) |
| watermultiplier | — | +0x16e | i32 16.16 | TAK only, default 0x10000 (1.0) |
| roadmultiplier | — | +0x172 | i32 16.16 | TAK only, default 0x13333 (1.2) |
| waterline | +0x22c | +0x248 | u8 | height units above seabed the hull rides |
| cruisealt | +0x21c | +0x23a | s16 | aircraft cruise height (wu) |
| movementclass | +0x1b6 (ptr) | class ptr | ptr | resolved by name into MOVEINFO table |
| footprintx / z | +0x14a / +0x14c | +0x126 / +0x128 | u16 | copied from class if class present |
| maxwaterdepth / minwaterdepth | +0x1be / +0x1c0 | via class | u16 | copied from class if present |
| maxslope / maxwaterslope | +0x228 / +0x229 | via class | u8 | copied from class if present |
| attackrunlength | +0x216 | — | s16 | air attack pass |
| maneuverleashlength | +0x214 | — | s16 | |
| (derived) maxvel/(maxslope+1) | +0x196 | — | i32 16.16 | computed at load [TA @L23845-23849]; consumer not located (UNKNOWN-11) |
| (derived) frames-per-tile byte | — | +0x249 | u8 | see §9; 0xff when `maxvelocity ≤ 0` or `canfly` [TAK @L162230-162246, @L162383] |

Capability flag bits — same bit positions in both engines (TA dword at
+0x241 [@L23657-23753]; TAK dword at +0x260 [@L162381-162399]):

| Bit | Flag |
|---|---|
| 11 (0x800) | canfly |
| 12 (0x1000) | canhover |
| 19 (0x80000) | floater |
| 20 (0x100000) | upright |
| 21 (0x200000) | amphibious |
| 27 (0x8000000) | hoverattack (TA) |

### Movement-controller struct (the "mobility" object)

Created per mobile unit [TA 0x0042d297 @L33419]; serialized as tag
`u_04xmob`, 0x23 bytes from +0x8 [TA 0x0042d40e @L33526]:

| Offset | Meaning |
|---|---|
| +0x8/+0xc/+0x10 | velocity x/y/z, 16.16 wu/frame (the sim velocity) |
| +0x14/+0x18/+0x1c | smoothed velocity (drives visual pitch/bank; air) |
| +0x20 | speed scalar, 16.16 wu/frame |
| +0x24 | current turn rate this frame, s16 angle-units |
| +0x26 | last-moved tick (TA) / last TurnDirection value (TAK, s16) |
| +0x2e (TA) / +0x36 (TAK) | status byte: bits 0-1 = move state (1 = parked, 2 = airborne/moving), bit 2 = blocked-this-frame |

Controller variants [TA 0x0042d297 @L33449-33487]: ground waypoint-follower
(0x65 bytes) for non-flyers, air controller (0x28) for `canfly`, plus two
lighter variants gated on a secondary type byte (annotated "walker",
`+0x73 == 3` of a referenced struct). The ground 0x65 controller carries the
state machine below; the variant semantics beyond canfly are UNKNOWN-10.

---

## 1. Ground movement integration

### 1.1 TA — the per-frame law

Two functions form a bang-bang integrator: the steer/decide step
`unit_move_ground_update` [TA 0x0042c6c4 @L32851] chooses a signed
acceleration delta, and `unit_move_update_velocity` [TA 0x0042c5e3 @L32804]
applies it. Faithful pseudocode (all math 32-bit 16.16 with 64-bit
intermediates unless noted):

```
unit_move_update_velocity(ctl, unit, delta):
    ctl.speed += delta                      # i32 + i32
    if ctl.speed < 0: ctl.speed = 0

    band  = clamp( (s16)unit.pitch >> 11, -5, +5 )      # unit+0x68
    pct   = slopeTable[band]                             # s8 table at 0x512961
    cap   = ((unitdef.maxvelocity * (pct << 16)) >> 16) / 0x640000-scaled
          = unitdef.maxvelocity * pct / 100               # 16.16 result

    if (s16)(unit.posY >> 16) < seaLevelByte              # unit+0x70 vs g_sim+0x1427f
       and not (unitdef.flags & 0x81000):                 # canhover|floater exempt
        cap = (cap * 0x8000) >> 16                        # × 0.5 underwater

    if cap < ctl.speed: ctl.speed = cap                   # cap only clamps DOWN

    h = (u16)unit.heading                                 # unit+0x66
    ctl.vel = ( -isin(h)*ctl.speed, 0, -icos(h)*ctl.speed )
```

`isin/icos` are the engine's 16.16 table sin/cos
(`math_isin_scaled_mul`/`math_icos_scaled_mul`).

Key properties:

- **No coast state.** Every frame delta is either `+acceleration` or
  `-brakerate` (below). At top speed the +accel is applied and immediately
  clamped back to `cap`, so speed sits exactly at `cap`.
- The **cap only clamps down** — cresting a hill does not add speed; the
  unit must re-accelerate at `acceleration` after any cap dip.
- Underwater = integer-wu Y below the map sea-level byte
  (`g_sim_base+0x1427f`); **amphibious does NOT exempt** the ×0.5 — only
  canhover/floater do (mask 0x81000).

### 1.2 TA — accelerate vs brake decision

`unit_move_ground_update` [TA 0x0042c6c4 @L32851-32959], per frame:

```
if not controller.hasTarget():                 # vtable+0x14
    set_turn_rate(0)
    delta = -unitdef.brakerate                 # brake to a stop
else:
    (tgt, next) = controller.currentAndNextWaypoint()    # vtable+0xc

    d    = hypot(tgt.x - pos.x, tgt.z - pos.z)           # via FPU, → 16.16
    # waypoint corner-cutting: aim short of a far waypoint, toward the next
    if d > 0x500000:                                     # 80 wu
        toNext = hypot(tgt - next)                        # 16.16
        if toNext > 0xffff:                               # > ~1 wu
            dir    = (tgt - next) / toNext                # 16.16 unit vector
            pull   = min(d - 0x500000, toNext)
            aim    = tgt - dir * pull                     # slides aim toward `next`
        else: aim = tgt
    else: aim = tgt

    bearing = fixed_atan2(aim - pos)                      # u16 angle
    err     = (s16)(bearing - heading)                    # wrapping 16-bit diff
    set_turn_rate(err)                                    # §2 — also steps heading

    turnQty   = (speed * |err|) / unitdef.turnrate        # 64-bit mul, i32 result
    brakeDist = (speed² >> 16) / (2*unitdef.brakerate)    # 0x0042c99e @L32962

    # both tests compare only the HIGH dwords of 64-bit squares —
    # i.e. (v >> 16)² in wu²:
    if 4·turnQty² < dist²(aim)                # not turning too hard for distance
       and brakeDist² < dist²(tgt):           # can still stop in time (vs TRUE target)
        delta = +unitdef.acceleration
    else:
        delta = -unitdef.brakerate

unit_move_update_velocity(ctl, unit, delta)
```

- `brakeDist = v²/(2b)` is the exact kinematic stopping distance.
- The turn condition brakes whenever `dist < 2·speed·|err|/turnrate`: a
  unit that must turn hard sheds speed instead of orbiting the target.
- **Arrival**: there is no arrival radius in the integrator. Intermediate
  waypoints are consumed by the waypoint list when the unit is within
  `dist² < 0x1a` in footprint-cell coordinates (≈ 5.1 cells ≈ 82 wu)
  [TA path_waypoints_tick 0x00439369 @L41288]; the final point is
  approached under the brake law and the unit stops when the controller
  reports no target and `-brakerate` drives speed to the 0 clamp. The
  exact completion radius of the final waypoint is UNKNOWN-1.
- **Overshoot**: position integration is `pos += vel` with no
  target-crossing test; overshoot is prevented only by the brake law
  (`brakeDist² < dist²` fails one frame early, since it uses < on wu²).

### 1.3 Position integration and the blocked-step slide

`unit_move_update_waypoint` [TA 0x0042ce0f @L33166-33282], per frame after
velocity update:

```
newPos = pos + vel                              # 16.16 adds, all three axes
if footprint cell unchanged and move-state unchanged:
    pos = newPos                                # cheap path
else:
    blocked = not map_unit_can_land_at(unitdef, cellOf(newPos))   # occupancy+legality
    ctl.status.bit2 = blocked
    if not blocked:
        clear old footprint cells; pos = newPos; claim new cells
        mark movement-dirty
    else:
        # slide: clamp to within half a cell (0x7ffff ≈ 8 wu) of the
        # CURRENT footprint-cell centre on each axis
        pos.x = clamp(newPos.x, cellCentre.x ± 0x7ffff)
        pos.z = clamp(newPos.z, cellCentre.z ± 0x7ffff)
        # and cap speed to half max:
        if ctl.speed > unitdef.maxvelocity / 2:
            ctl.speed = maxvelocity / 2
            recompute vel from heading at the capped speed
```

So a unit meeting an occupied/illegal cell does not stop or repath in the
mover: it presses against the cell boundary at ≤ maxvelocity/2 while
steering (and the order layer) resolves the situation. The blocked bit
forces the walk-anim tier to 0 (§7).

### 1.4 TAK — same skeleton, four elaborations

`game_unit_update_velocity` [TAK 0x004d95f0 @L183609-183801] and
`game_unit_steering_update` [TAK 0x004da9d0/0x004d9ad0 @L183809-184231]
preserve the TA structure exactly: `speed += delta` clamp ≥0; slope band
`pitch>>11` clamp ±5 (pitch at `unit+0x80`); table cap; velocity =
`(-isin·v, 0, -icos·v)`; brake test comparing high dwords of 64-bit
squares; the 0x500000 (80 wu) aim-pull toward the next waypoint
[@L183918-183942]. Differences:

1. **Terrain-type multipliers** (the substrate pass's "gait scales"):
   motion-status bits 8-10 (`flags & 0x700`) scale both candidate speed
   and cap: `== 0x100` → ×0xaac0/0x10000 (= 2/3), `== 0x200` →
   ×0x553f/0x10000 (= 1/3) [@L183663-183678], confirmed independently by
   the substrate report. Additionally every read of
   maxvelocity/brakerate/acceleration/turnrate is filtered through entity
   flags 0x800/0x1000 (`*(entityMapObj+0x36)`) with a lost 64-bit
   multiply — believed to be the per-unit FBI `watermultiplier` (and road
   speed via `roadmultiplier`); the COB script side confirms `IN_WATER`
   and `ON_ROAD` states exist (§7.2). Exact operand pairing is UNKNOWN-6.
2. **Formation speed matching**: when the unit belongs to a squad, the
   target speed is taken from the squad slot
   (`squad_get_formation`/`light_get_field58`/`player_slot_get_field84`)
   and clamped against own limits [@L183679-183778, @L184035-184193] —
   groups genuinely move at a commanded common speed. Field-level layout
   is UNKNOWN-12.
3. **Waypoint slack** is 5 cells normally, 1 cell in formation mode:
   `speed_limit = max_speed_scale * 0x100000` with `max_speed_scale`
   5 or 1 [@L183873-183884].
4. **Turn-in-place to a final facing**: with no target, after braking, if
   the controller carries a desired facing (status bit 0x10) and speed is
   0, the unit keeps turning toward `ctl+0x34` facing using the second
   turn axis [@L183867-183870].

TAK position integration [`game_unit_update_move_position` 0x004dad30
@L184523+]: `pos += vel` at `unit+0x68/0x6c/0x70`, identical `>>20`
half-cell rounding, identical half-cell (±0x7ffff) blocked clamp, footprint
re-stamp per move [@L184601-184684]. Floater Y clamp:
`Y ≥ (waterline·0xffff + tide)·0x10000` for flag-0x80000 units
[@L184561-184572].

---

## 2. Turning

`unit_move_set_turn_rate` [TA 0x0042c58b @L32778-32801] — TAK
`game_unit_set_turn_rate` [TAK 0x004d91b0 @L183477-183604] is identical in
the clamp, then adds two features.

```
set_turn_rate(ctl, unit, err):        # err = s16 wrapped bearing error
    if err == 0: ctl.turn = 0; return
    tr = (u16)unitdef.turnrate
    ctl.turn = clamp(err, -tr, +tr)   # s16
    unit.heading += ctl.turn          # u16 wrap
    mark movement-dirty
```

- **Units**: turnrate is angle-units/frame. `TurnRate=475` ⇒ 475/65536 of a
  circle per frame ≈ 2.61°/frame.
- Heading snaps to the target bearing once |err| ≤ turnrate (the clamp
  passes `err` through unchanged).
- **Turn-in-place**: turning is unconditional — a unit with a target
  behind it turns at full rate while the §1.2 turn condition holds its
  speed down (brakes whenever `dist < 2·v·|err|/turnrate`); TA has no
  separate pivot state. Turning alone (speed 0, turn ≠ 0) still counts as
  "moving" for the walk animation (§7).
- **TA speed penalty while turning**: only via the brake condition — there
  is no direct multiplicative penalty.
- **TAK additions**: a second axis (`axis=1`) clamped by
  `turninplacerate` (+0x190) [@L183544+]; the applied turn value is
  water-flag-scaled like other stats; and the engine notifies the script:
  `TurnDirection(turn/0xb6)` (i.e. degrees/frame, 0xb6=182) is called
  whenever the turn direction starts, stops, or flips sign
  [@L183593-183601] — the walk-watcher contract depends on this (§7.2).
- **TAK turn-rate scale — UNRESOLVED (UNKNOWN-14)**: the decompiled C of
  `game_unit_set_turn_rate` [TAK 0x004d91b0 @L183496-183542] clamps to the
  **raw** `turnrate` (+0x18e) on the dry-ground path (flags 0x800/0x1000
  clear — no scaling visible), but the substrate pass, reading the
  authoritative asm, reports an effective **`turnrate >> 3` per tick with
  x87 vector rotation**. TAK FBI turn rates are ~5× TA's for comparable
  units (swordsman 2500 vs Flash 475), which circumstantially supports a
  `>>3` somewhere in the applied path (2500>>3 = 312 ≈ 1.7°/frame, TA-like
  handling; raw 2500 = 13.7°/frame, a 0.5 s about-face). The shift may
  live in a downstream consumer (heading integration / the x87 rotation)
  rather than the clamp. Do not implement either until reconciled — see
  §12.

---

## 3. Slopes & terrain

### 3.1 Pitch — the slope measurement

The slope input to the speed law is the unit's **pitch angle**, not a
heightmap query at move time.

TA ground units get pitch/bank from `unit_calc_terrain_footprint_height`
[TA 0x0045f759 @L72380-72504], run in terrain-snap after each move:

- The four footprint-corner model points are rotated by heading and each
  sampled against the heightmap with **bilinear interpolation** on the
  16-wu attribute grid (cell record stride 0xd, height byte at +4)
  [@L72443-72451].
- `pitch = fixed_atan2(ΔheightFrontBack, footprintLengthWU)` → s16 at
  `unit+0x68`; `bank` similarly → `unit+0x64`; median height → Y
  [@L72493-72503].
- **Hovercraft special case** (canhover, and unit active): each corner
  sample is floored at sea level, and a time-based cosine **bob** is added
  whose amplitude shrinks linearly with speed —
  `amp = 2 − 2·min(speed, maxvel/2)/(maxvel/2)` height units, phase
  `((tick & 0x1f) + corner*8) * 0x800` — so hovercraft sit flat at speed
  and bob when idle [@L72449-72485].
- Terrain snap dispatch [TA 0x0045fa9e @L72533-72557]: upright units
  (bit 20) snap Y only (no tilt — kbots stand vertical, so **their pitch
  stays 0 and they never slope-slow**... unless pitch is set elsewhere;
  flagged UNKNOWN-7b); floaters (bit 19) set
  `Y = (waterline·0xffff + seaLevel)·0x10000` (ride the surface); all
  others take the footprint interpolation above.

TAK reads pitch at `unit+0x80` the same way (`>>11`, clamp ±5)
[TAK @L183781-183787]. Its terrain-snap equivalent was not located
(UNKNOWN-7c) but the identical table and band math imply the same
convention.

### 3.2 The slope-speed table — identical in both engines

- One pitch band = `>>11` = 2048 angle units = **11.25°**.
- TA: 11 signed **bytes** centred at VA **0x512961** (span
  0x51295c-0x512966), extracted from TotalA.original.exe
  [TA 0x0042c5e3 @L32827].
- TAK: 11 signed **dwords** centred at VA **0x615bcc**
  (`g_speed_scale_table`), extracted from KINGDOMS.icd
  [TAK @L183788].

Both contain exactly:

| band | −5 | −4 | −3 | −2 | −1 | 0 | +1 | +2 | +3 | +4 | +5 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| % of maxvelocity | 25 | 55 | 70 | 85 | 100 | 100 | 75 | 50 | 25 | 20 | 15 |

`cap = maxvelocity · table[band] / 100` (TA divides by 0x640000 in 16.16
[@L32825-32829]; TAK shifts the dword `<<16` then applies a
decompiler-obscured multiply/divide with the same observable result —
UNKNOWN-5b covers confirming the /100 in TAK).

Asymmetry: one side of the pitch axis is barely penalised until steep
(downhill: 100/100/85/70/55/25) and the other collapses fast (uphill:
75/50/25/20/15). Sign convention (positive band = climbing) is inferred
from the asymmetry; pin empirically (UNKNOWN-7a).

### 3.3 Legality — maxslope / waterdepth (pathing side)

Movement legality lives in the per-movement-class blocker map (§5), fed by
`map_cell_passable_for_unit` [TA 0x00456a52-area @L65132-65152]:

```
depth legality:  minwaterdepth ≤ (seaLevel − cellHeight) ≤ maxwaterdepth
slope tiers (cell-pair height delta d, unsigned bytes):
    above water:  d ≤ badslope        → free
                  badslope < d ≤ maxslope → penalty tier
                  d > maxslope        → illegal
    below water:  same with badwaterslope / maxwaterslope
```

Comparisons are ≤ (a delta exactly at maxslope is legal). The
free/penalty/illegal tier feeds the 2-bit blocker cell (§5.2). Amphibious/
floater/hover interaction with the depth window is not visible at this
site (UNKNOWN-9b); their FBI water fields make the window permissive.

### 3.4 Water speed effects at move time

- **TA**: underwater (integer Y < sea-level byte) ⇒ speed cap ×0.5 unless
  canhover|floater (§1.1). This is the only move-time water effect.
- **TAK**: no fixed ×0.5 found; instead per-unit `watermultiplier`
  (default 1.0) / `roadmultiplier` (default 1.2) FBI fields plus the
  0.667/0.333 terrain-state multipliers in the velocity law (§1.4-1).

---

## 4. Movement classes (MOVEINFO.TDF)

### 4.1 TA

- Classes load at startup into a global blocker table; a unit's FBI
  `MovementClass=NAME` resolves by case-insensitive name to a class entry
  pointer stored at unitdef+0x1b6 [TA 0x00420ac6 @L23823-23830,
  find: 0x0042e8b1 @L34543].
- Class TDF fields [TA path_blocker_load_movetype_params 0x0042e7df
  @L34501-34540] — offsets within the class record:

| off | field | default |
|---|---|---|
| +4 | FootPrintX | 0 |
| +6 | FootPrintZ | 0 |
| +8 | maxwaterdepth | existing value |
| +0xa | minwaterdepth | existing value |
| +0xc | maxslope (u8) | existing value |
| +0xd | badslope (u8) | `maxslope >> 1` |
| +0xe | maxwaterslope (u8) | existing value |
| +0xf | badwaterslope (u8) | `maxwaterslope >> 1` |

  Post-load clamps [@L34531-34539]: `maxslope = min(maxslope,
  maxwaterslope)`; `badslope = min(badslope, maxslope)`;
  `badwaterslope = min(badwaterslope, maxwaterslope)`. (The first clamp is
  only meaningful if the initialized default of maxwaterslope is high;
  init value UNKNOWN-8.)

- **Override rule**: if a class resolved, the unitdef's footprintx/z,
  maxwaterdepth, minwaterdepth, maxslope, maxwaterslope are copied FROM
  the class, replacing the FBI's own values entirely. If no class, the
  same 8 fields are read from the FBI's `[UNITINFO]` section itself
  through the identical loader [TA @L23831-23844]. So **moveinfo wins
  over FBI for everything it carries; badslope/badwaterslope exist only
  on the class/pathing side** (they never land in the unitdef).
- Only mobile ground/sea units carry classes; the class also selects the
  shared blocker map (§5), which is why classes exist — one
  passability raster per class, not per unit type.

### 4.2 TAK

Same design [TAK game_load_unit_movement_params 0x004dfc40
@L188031-188073]: class record carries FootPrintX/Z, maxwaterdepth,
minwaterdepth (16-bit), bad-water-depth pair, maxslope/badslope (bytes,
badslope default `maxslope>>1`), maxwaterslope/badwaterslope; classes are
found from the FBI `movementclass` string with FBI-local fallback
[@L162577-162598]. TAK adds a bad water-depth *pair*
(badmaxwaterdepth/badminwaterdepth) — a penalty depth band analogous to
badslope.

### 4.3 Footprint & yardmap semantics

- Footprint claims `FootPrintX × FootPrintZ` cells of 16 wu, centred by the
  half-cell-rounded position (§0). Claim/release on every cell change
  [TA map_unit_update_sector_and_footprint 0x004560ad @L64449+;
  TAK game_entity_stamp_footprint 0x00506aa0 @L220859+].
- Buildings with a YardMap claim only the cells whose yardmap byte allows
  it; parsing maps FBI characters to per-cell codes (`.` → 0, `c` → 0x2d,
  others per table) [TA @L23901-23930]; open/closed yard state selects
  which codes block (`unit+0x10f bit 2` selects the mask)
  [TA @L64521-64544].
- **Crush**: no crush-damage logic exists in either engine's movement
  layer. TA: features either block (feature-def bit 6) or don't
  [TA @L64823-64863]. TAK: footprint stamping carries crushable-flag bit
  masks (entity flag 0x400000 / footprint byte bit 6) that gate whether a
  mover may claim an occupied cell [TAK @L220908-220976], but no
  destruction happens in the mover. (Units crushing trees in-game is a
  feature-removal side effect elsewhere; UNKNOWN-13.)

---

## 5. Pathing & collision

### 5.1 TA pathfinder

A budgeted A* over per-class passability, run by the order layer (not the
mover), producing up to 64 waypoints consumed by the ground controller.

- **Grid**: pathfinder cells on the same 16-wu footprint grid.
- **Search**: open-list A*, 8-way expansion (direction tables at
  0x4ff5d0/0x4ff5d8) [TA path_astar_dequeue_and_expand 0x0040a000-area
  @L7364-7395; path_astar_expand_cell 0x00409dd8 @L7273+].
- **Step costs**: orthogonal 0x10, diagonal 0x16 (1.375×)
  [TA path_state_init_move_costs @L7151-7166].
- **Cell cost**: `cost = (moveWeight(cell) · costScale) >> 16` where
  moveWeight comes through the path-state vtable (+0x1c) from the
  per-class blocker tier — the badslope penalty band costs more than free
  cells [TA path_cell_move_cost 0x00409db6 @L7258-7267]. Exact penalty
  multiplier and the heuristic term are UNKNOWN-3.
- **Budget**: a cost threshold at pathstate+0x40 marks too-expensive nodes
  [@L7306-7308]; per-tick pathfinding is budgeted across units by the
  order layer [@L7712-7753]. When the start is blocked a boundary-trace
  (wall-following) fallback runs instead [TA path_trace_boundary
  0x0040a107 @L7458+].
- **Waypoints**: reconstruction walks the came-from chain into a
  **64-entry ring buffer**; cell → world is
  `((cellIdx·2) + originCell) · 8` wu-ish packing [@L7396-7451]. No
  smoothing pass exists — smoothing is emergent from the 80-wu
  aim-pull (§1.2) and the ~5-cell waypoint consume radius (§1.2).
- **Re-path**: the pathfinder itself never re-runs on block; the mover
  slides (§1.3) and the order layer re-issues pathfinding on its own
  cadence (details in the order-layer spec, not here).

### 5.2 TA blocker map (per movement class)

[TA path_blocker_entry_resize 0x0042e8f0 @L34566-34599;
path_blocker_entry_build @L34602-34730]

- **2 bits per cell**, packed 16 rows per dword column:
  `dword = buf[(row>>4)·width + col]`, `bits = (row & 0xf) << 1`.
- Values: 3 = free, 1 = penalty (bad-slope band), 0 = impassable (exact
  numeric coding of the middle tiers is MEDIUM-confidence; the ordering
  free > penalty > illegal is certain).
- Built from `map_cell_passable_for_unit` (§3.3) then **min-filtered with
  a 3×3 two-pass kernel**: a free cell adjacent to a worse cell is demoted
  to the penalty tier — this fattens obstacles by one cell so footprints
  don't clip corners [@L34644-34727].

### 5.3 TA unit-vs-unit

- Occupancy is the only collision: one u16 unit id per cell; a mover whose
  next cell is claimed (or illegal) takes the blocked-slide of §1.3
  (half-cell clamp + speed ≤ maxvelocity/2). There is **no push-apart, no
  tangent steering, no body circles** in the engine.
- No same-team pass-through exists at the cell level; avoidance emerges
  from the slide + order-layer repath.
- Group moves: the formation AI (ai_formation_* [TA @L3592-4030]) computes
  a group centroid and issues per-unit destinations; no engine-level
  slowest-member speed matching exists in TA (TAK adds it, §1.4-2).
  Spacing/distribution specifics are order-layer scope.

### 5.4 TAK pathfinder & collision deltas

[TAK ai_search_state_init 0x00415f80 @L15576+; path_relax_neighbor
0x00413e70 @L14239+; game_check_tile_placement 0x004139d0 @L14005+;
game_path_build_waypoints 0x00414450 @L14531+]

- Same A* skeleton; **diagonal cost 0x17** (1.4375×) vs TA's 0x16; plus
  per-terrain-type additive costs from four tunables (pathstate+0x2f..0x32)
  keyed by the cell's 3-bit terrain code, and an extra diagonal penalty
  below a depth threshold (+0x2d/+0x2e).
- Cost ceiling 0x320000 with a 100-step minimum before clamping
  [@L14463-14467]. 64-waypoint output ring, waypoints emitted on
  terrain-type change [@L14602-14606].
- Blocker/terrain raster: **4-bit slots holding 3-bit codes**
  (`shift = (z & 7) << 2`, value `& 7`, buffer
  `((h+7)>>3)·w` dwords) [TAK game_set_move_grid_cell @L188134].
- Blocked-cell lookahead uses the §0-table `+0x249` frames-per-tile byte:
  when a route cell ahead is blocked, if it lies within `0x32 / bVar2`
  tiles (≈ tiles coverable in 50 frames at this unit's speed) set re-path
  flag 1 (near) else flag 2 (far) on `unit+0x134` [TAK @L14570-14598].
- Dynamic blockers: a list of active units checked with altitude
  (> 0x4000 apart = pass) and heading tests [TAK
  game_unit_check_move_blocked 0x004db640 @L184911-185013].

---

## 6. Air / hover / naval

### 6.1 TA aircraft

Air units (`canfly`) swap the ground update for `unit_move_air_update`
[TA 0x0042cb20 @L33042-33163]; it runs only in move-state 2 (airborne),
otherwise all velocity fields are zeroed (landed).

Per frame, in order:

1. **Drag**: `vel *= (0x10000 − (acceleration<<16)/maxvelocity)` — drag
   proportional to accel/maxvel gives an asymptotic top speed of exactly
   `maxvelocity` under constant thrust [@L33069-33074].
2. **Overspeed trim**: horizontal speed |v_xz| is computed in floats
   (hypot ×`_DAT_004fe990` = 1/65536); when it exceeds a
   brakerate-derived floor the velocity is rescaled and a heading-aligned
   component subtracted [@L33076-33100]. The decompiler lost the FPU
   expressions; exact trim law is UNKNOWN-5a.
3. **Vertical slew**: unless sitting on its home pad
   (`unit+0x82 == g_sim+0x142b7`),
   `vy = clamp(targetY − posY, ±max(speed>>2, 0x10000))` — at least
   1 wu/frame of climb authority, more at speed [@L33106-33124].
4. **Heading**: `set_turn_rate(targetBearing − heading)` — same §2 clamp
   [@L33127].
5. **Steering acceleration**: `a = 2·accel / max(distXZ, floor)` (floats;
   floor `_DAT_004ff280`), desired accel vector =
   `(target−pos)·(−a) − v`, clamped to |accel|; added to v; new |v|
   cached at ctl+0x20 [@L33125-33147].
6. The frame's velocity delta feeds `unit_move_apply_velocity_delta`
   [TA 0x0042c9db @L32976-33007]: the smoothed-velocity triple is damped
   `×0xf333/0x10000` (0.95) then accumulated, rotated into body frame,
   and **pitch/bank visuals** set:
   `pitch = atan2(pitchscale·(−v_body_z) >> 16, g)` and
   `bank = atan2(bankscale·(−v_body_x) >> 16, g)` with
   `g = (gravity << 16)/0xccd` (gravity global `g_sim+0x14263`).

Altitude target: `order_set_altitude` [TA @L40881-40899] sets
`targetY = groundHeight(x,z) + cruisealt`, clamped ≤ 0x1ff0000 (511 wu).
Landing legality via `map_unit_can_land_at` (footprint clear + terrain
legal). `attackrunlength` extends the attack pass distance
(`range + 1 + attackrunlength`; egress offset `(attackrunlength + 0x3c0)`
wu) [TA @L10160, @L10219].

### 6.2 TA hovercraft

- canhover units keep the **ground controller** — no flight model. Their
  distinguishing effects: (a) underwater half-speed exemption (§1.1);
  (b) terrain-snap corner samples floored at sea level so they ride the
  surface, plus the speed-damped idle bob (§3.1); (c) `hoverattack`
  changes combat approach only.

### 6.3 TA ships & subs

- Floaters (bit 19): terrain snap pins
  `Y = (waterline·0xffff + seaLevel)·0x10000` — note the 0xffff (not
  0x10000) multiplier quirk [TA 0x0045fa9e @L72549-72551, also
  @L33292-33304 for scripted moves]. Movement is the standard ground
  law; turn circles come purely from turnrate + the §1.2 turn-brake rule.
  Legality: `minwaterdepth ≤ depth` cells only (class BOATx).
- Subs: not floaters; they take the terrain-snap upright path where Y is
  clamped to a minimum depth from the unitdef depth field and water level
  [TA unit_snap_y_to_terrain 0x0045fa36 @L72508]; there is no dynamic
  depth-holding — depth is a static function of seabed and waterline.

### 6.4 TAK air/naval

`game_unit_flight_physics_tick` [TAK 0x004da7d0 @L184308-184514] mirrors
the TA structure: 0xf333 damping in `game_unit_integrate_velocity`
[@L184247-184269], vertical slew `±max(speed>>2, 0x10000)`, steering
accel `−2·maxspeed/dist` shape, pitch/bank from atan2 of the integrated
velocity. cruisealt at +0x23a; target altitude from the order or
interpolated map height [TAK game_target_get_altitude @L191341-191435].
Floater Y clamp as §1.4. TAK flyers additionally set `+0x249 = 0xff`
(excluded from the frames-per-tile pathing heuristics).

---

## 7. Walk-animation contract (script interface)

### 7.1 TA — StartMoving / StopMoving / MoveRate1-3

`unit_move_update_anim_rate` [TA 0x0042d12c @L33333-33377], every frame
after integration:

```
if blocked-bit or scripted-move or (speed == 0 and turnRate == 0):
    tier = 0
else:
    tier = 1
    if speed > unitdef.moverate1: tier = 2
    if speed > unitdef.moverate2: tier = 3     # exactly (moverate2 < speed) + 2
if tier == storedTier (unit+0x110 bits 2-3): return
if tier == 0:                 call COB "StopMoving"
elif storedTier was 0:        call COB "StartMoving"
if tier in {1,2,3}:           call COB "MoveRate1|2|3"
store tier
```

- Thresholds are raw 16.16 wu/frame comparisons, strict `>`.
- moverate1/2 default to `2·maxvelocity`, so **stock units never leave
  tier 1** — MoveRate2/3 only fire for units whose FBI sets the fields.
- **Turning in place counts as moving** (`turnRate ≠ 0` keeps tier ≥ 1);
  the blocked slide (§1.3) forces tier 0 even though speed > 0.
- Emission is strictly transition-edged: one StartMoving per rest→move,
  one StopMoving per move→rest.

### 7.2 TAK — MoveRate(n), TurnDirection(d), MoveWatcher

TAK **has no StartMoving/StopMoving**. The engine emits:

- `MoveRate(tier)` — single parameterised script call with the same
  tier rule as TA (thresholds moverate1/2 at +0x182/+0x186, defaults
  `2·maxvelocity`; blocked-bit / scripted-move / speed&turn zero → 0; for
  flyers the speed is the velocity magnitude) [TAK
  game_unit_update_move_rate 0x004db350 @L184795-184903]. Tier cached in
  `unit+0x130` bits 2-3, call on change only.
- `TurnDirection(degPerFrame)` — on any start/stop/sign-flip of turning;
  argument is `turnDelta / 0xb6` ≈ degrees/frame [TAK @L183593-183601].
- `setSFXoccupy(state)` — terrain occupation state (also in TA
  [TA 0x0042d1fa @L33380-33415]: 0 idle, 1 shallow, 2 at waterline,
  3 submerged past waterline, 4 above water; only evaluated in move
  states 1/2).

The unit scripts then derive "am I walking" themselves. Verified from the
shipped Aramon swordsman (`arasword.cob`, kbot cob decompile):

```
MoveWatcher() {
    set-signal-mask 4;
    while (1) {
        isMoving = ((get CURRENT_SPEED > 5) || turnDirFlag);   # strict >
        sleep 100;                                             # poll ~100 ms
    }
}
TurnDirection(d) { turnDirFlag = d; }
```

with the gait loop selecting `walk_water()` when `get IN_WATER`,
`walk_road()` when `get ON_ROAD`, else `walk()` — direct script-side
confirmation of the road/water terrain states of §1.4.

- The **`> 5` gate** is confirmed as the script-side contract. The engine
  scaling of the `CURRENT_SPEED` unit-value read was not located in the
  decompile (UNKNOWN-4); for the gate to function with e.g. swordsman
  `maxvelocity=1.1` wu/frame, CURRENT_SPEED must report a scaled value
  (wu/second — ×30 ≈ 33 — fits; raw wu/frame — ≈1 — cannot exceed 5).
  kbot publishes wu/second, which satisfies the observed contract.
- TurnDirection ORed into the gate means TAK walkers animate while
  pivoting in place, matching TA's `turnRate ≠ 0` rule.

### 7.3 Wire speed byte (context only)

TAK derives at load a per-type byte `+0x249` from maxvelocity
(`maxvelocity ≤ 0` or `canfly` ⇒ 0xff sentinel; else a 1..255
frames-per-16wu-tile figure) used in path re-check heuristics (§5.4) and
formation delays. The known anchor "maxvelocity>0 gates the wire speed
byte" belongs to the network unit-state encoding (bycomms/gamecomms
scope); the +0x249 sentinel is the loader-side mechanism consistent with
it. Full wire format: substrate/netcode docs.

---

## 8. TA ↔ TAK variance table

| Aspect | TA | TAK |
|---|---|---|
| Speed integration | `speed += ±(accel\|brake)`, clamp ≥0, cap-down | identical |
| Slope input | pitch (footprint-corner atan2), `>>11`, clamp ±5 | identical (`unit+0x80`) |
| Slope table | bytes @0x512961: 25,55,70,85,100,100,75,50,25,20,15 (%) | dwords @0x615bcc: same values |
| Cap formula | `maxvel · pct / 100` | same values; ×terrain multipliers first |
| Underwater speed | ×0.5 unless canhover/floater | no fixed ×0.5; `watermultiplier` FBI field + 0.667/0.333 terrain-state factors |
| Road bonus | none | `roadmultiplier` (default 1.2) + ON_ROAD script state |
| Turn law | `heading += clamp(err, ±turnrate)` | same clamp shape + `turninplacerate` 2nd axis + TurnDirection script event; effective per-tick scale possibly `turnrate>>3` (UNKNOWN-14) |
| Brake decision | `4·(v·err/turnrate)² < d²` AND `(v²/2b)² < d²` else brake | identical skeleton |
| Waypoint aim-pull | fixed 0x500000 (80 wu) | 5 cells normal, 1 cell in formation |
| Group speed match | none in engine (order AI only) | squad-slot commanded speed clamps unit speed |
| Blocked step | clamp ±0x7ffff to cell centre, speed ≤ maxvel/2 | identical, + re-path flags via frames-per-tile byte |
| Blocker raster | 2-bit cells, 3×3 min-filter | 3-bit terrain codes in 4-bit slots |
| A* costs | orth 0x10 / diag 0x16 | orth 0x10 / diag 0x17 + terrain-code adders |
| Walk contract | StartMoving/StopMoving + MoveRate1/2/3 | MoveRate(n) + TurnDirection + CURRENT_SPEED>5 MoveWatcher poll |
| Sim tile | 16 wu (`>>20` on 16.16, +0x80000 rounding) | identical |
| Flyer marker | canfly bit 11 (+0x241) | canfly bit 11 (+0x260), also +0x249=0xff |
| Air damping | 0xf333 (0.95) smoothed vel; drag 1−accel/maxvel | 0xf333 identical; same structure |
| FBI accel scale | small (Flash 0.017 wu/f²) | huge (swordsman 10 wu/f² — effectively instant) |

---

## 9. Worked examples (tick-exact)

### 9.1 TA Flash (ARMFLASH) — rest to speed, flat ground

FBI: `MaxVelocity=2` (0x20000), `Acceleration=0.017` (0.017 × 65536 =
1114.112 → **1114 = 0x45A** under the ×65536 fmul parse pinned by
substrate.md, assuming truncation of the product — substrate owns the
final rounding call), `BrakeRate=0.02` (0.02 × 65536 = 1310.72 → 1310 =
0x51E), `TurnRate=475`, `MovementClass=TANKSH2` (FootPrint 2×2,
MaxWaterDepth 12, MaxSlope 15 → badslope 7).

Assume accel = 1114/65536 wu/f², flat ground (band 0 ⇒ cap = 0x20000),
far target, heading already aligned (err = 0). Then each frame:
`speed += 1114`, then `pos += speed` (update_waypoint runs after
update_velocity in the same tick):

| frame n | speed (raw) | speed (wu/f) | Δpos this frame (wu) | cum. pos (wu) |
|---|---|---|---|---|
| 1 | 1114 | 0.0170 | 0.0170 | 0.017 |
| 2 | 2228 | 0.0340 | 0.0340 | 0.051 |
| 3 | 3342 | 0.0510 | 0.0510 | 0.102 |
| 4 | 4456 | 0.0680 | 0.0680 | 0.170 |
| 5 | 5570 | 0.0850 | 0.0850 | 0.255 |
| 6 | 6684 | 0.1020 | 0.1020 | 0.357 |
| 7 | 7798 | 0.1190 | 0.1190 | 0.476 |
| 8 | 8912 | 0.1360 | 0.1360 | 0.612 |
| 9 | 10026 | 0.1530 | 0.1530 | 0.765 |
| 10 | 11140 | 0.1700 | 0.1700 | 0.935 |

- Speed reaches maxvelocity on frame ⌈131072/1114⌉ = **118**.
- Braking to the final target begins when
  `dist ≤ v²/(2b)`: at top speed `2²/(2·0.02)` = **100 wu** out.
- The turn-brake: at top speed with a 90° error (err = 16384),
  `turnQty = 2·16384/475 ≈ 69 wu` ⇒ the tank brakes whenever the target
  is closer than ≈ 138 wu while at that error.
- On a +1 pitch band (11.25°–22.5° climb): cap = 2·75/100 = 1.5 wu/f;
  on a +2 band: 1.0 wu/f.
- If it noses underwater (amphibious tanks like the Triton would, Flash
  drowns first at MaxWaterDepth 12): cap halves.

### 9.2 TAK swordsman (ARASWORD)

FBI: `maxvelocity=1.1`, `acceleration=10`, `brakerate=10`,
`turnrate=2500`, class GROUND2. With accel raw 0xA0000 per frame the very
first `speed += delta` overshoots the cap and clamps: **frame 1 speed =
1.1 wu/f** (instant start), and any brake frame zeroes it (instant stop) —
TAK infantry are effectively bang-bang between 0 and cap, modulated only
by the slope table and terrain multipliers. Turnrate 2500 ⇒ full 180° in
⌈32768/2500⌉ = 14 frames if the raw clamp applies, or ⌈32768/312⌉ = 106
frames (≈3.5 s) under the substrate pass's `>>3` reading — resolve
UNKNOWN-14 before treating either as tick-exact. MoveWatcher sees
CURRENT_SPEED jump 0→33 (wu/sec scale) within one poll and starts the
walk gait ≤ 100 ms later.

---

## 10. DELTA appendix — kbot `engine/sim` vs this spec

kbot files audited: `locomotion.go`, `step.go` (movement sections),
`terrain.go`, `pathfind.go`, `collision.go`, `meta.go` (read-only).

### 10.1 Substrate mismatches (must replace)

| # | kbot today | Engine truth | Impact |
|---|---|---|---|
| D1 | 40 Hz tick (`TickHz=40`), rates converted to wu/sec via `taMoveHz=30` then multiplied by `dtSec=0.025` (meta.go, step.go) | one integration per sim frame in wu/frame | every per-frame quantity is off by the 40-vs-30 mismatch; replace with per-frame integration at the substrate cadence |
| D2 | `accel()`/`brake()`/`maxSpeed()`/`turnRatePerSec()` invent defaults and clamps (accel clamp [8,240] wu/s², brake [12,400], default turnrate 600, default maxvel 1) (meta.go L175-208) | raw FBI values, default 0, no clamps | changes every unit's kinematics; delete clamps/defaults |
| D3 | float-seeded `fixed.FromFloat` constants throughout | pure integer 16.16 with the exact shifts of §1 | determinism across builds |

### 10.2 Ground integrator (locomotion.go — replace core, keep shape)

| # | kbot today | Engine truth |
|---|---|---|
| D4 | desired-speed model: ramp toward `min(maxSpeed·face, brakeCap)` where `brakeCap = sqrt(2·b·(d−r))` | bang-bang `±(accel|brake)` with the two squared-distance tests of §1.2 (no sqrt, compares (v>>16)² wu² high dwords) |
| D5 | thrust fade by heading error (full ≤90°, zero ≥~150°, `fxPivot`) | no thrust fade; turning sheds speed only via `d < 2·v·err/turnrate` brake test |
| D6 | turn-radius reachability slowdown (radians conversion, ×0.9) | does not exist; remove |
| D7 | arrival radius 0.5 wu with glide + 0.05 stop threshold | no arrival radius in the mover: intermediate waypoints consumed at `d² < 0x1a` cell², final stop = brake to the 0-clamp (final completion radius UNKNOWN-1) |
| D8 | heading turn clamp (`shortestArcFx` + rate-limit) | ✓ compatible — same law; convert to u16 wrap + per-frame turnrate |
| D9 | velocity from `(sin, cos)` of heading, +X/+Z positive | engine uses `(-isin, -icos)`; kbot's convention is self-consistent — keep, but document the sign flip at any wire/replay boundary |
| D10 | no slope speed effect in locomotion (a separate 0.55 climb-slowdown lives in step.go L965-982) | replace both with the pitch-band table cap of §3.2 (needs unit pitch: footprint-corner sampling of §3.1) |
| D11 | no underwater ×0.5 (TA) / water-road multipliers (TAK) | add per §1.1 / §1.4 |
| D12 | no blocked-slide; step refusal reverts position and zeroes speed (step.go L989-1002) | engine clamps to ±8 wu of cell centre and caps speed at maxvel/2 (§1.3) |

### 10.3 Terrain & legality (terrain.go)

| # | kbot today | Engine truth |
|---|---|---|
| D13 | slope legality = per-cell height delta ≤ `MaxSlope·SlopeScalePct/100` (default 40% calibration hack, +4 margin in canStepLoco) | legality lives in the per-class blocker raster: pairwise deltas vs badslope/maxslope tiers, ≤ comparisons, 3×3 min-filter inflation (§3.3, §5.2). The 40% hack should die once the real raster exists |
| D14 | hover: `maxDepth = 1<<16` hack; ship Y = sea level; sub Y = seabed | hover = ground mover + surface-floored corner samples + idle bob; ship Y = `(waterline·0xffff + seaLevel)·0x10000`; sub Y clamped by depth field (§3.1, §6.3) |
| D15 | water depth from single cell height vs SeaLevel | ✓ compatible (engine uses the same byte grid); keep |

### 10.4 Pathing (pathfind.go)

| # | kbot today | Engine truth |
|---|---|---|
| D16 | A* orth 10 / diag 14, octile heuristic | orth 0x10 / diag 0x16 (TA) 0x17 (TAK); heuristic UNKNOWN-3 — keep octile until pinned, but adopt the engine step costs |
| D17 | binary blocked/free cells (building footprints inflated by radius) | tri-state free/penalty/illegal with badslope cost band and min-filter inflation |
| D18 | string-pulling smoother + quarter-cell line checks | engine has no smoother; behaviour comes from 64-waypoint chains + 80 wu aim-pull + ~5-cell consume radius. Replacing the smoother with those three rules is the faithful contract |
| D19 | per-tick path budget, stall detector (50 ticks) + 3 retries then abandon | order-layer scope; engine mover never repaths — acceptable sandbox layer, but thresholds should move to the order-layer spec |
| D20 | goal snapping (nearestOpenCell ring search ≤ r10) | engine boundary-trace fallback differs; keep as approximation, mark divergent |

### 10.5 Collision (collision.go)

| # | kbot today | Engine truth |
|---|---|---|
| D21 | body circles from footprint, pairwise push-apart, tangent avoidance steering, yard corner detours, crowded-arrival relax | none of this exists in either engine: occupancy cells + blocked-slide only. For lockstep fidelity the circle/steering layer must be replaced by cell claims; the avoidance behaviours re-emerge from the slide + order layer |

### 10.6 Script contract (step.go announceMotion)

| # | kbot today | Engine truth |
|---|---|---|
| D22 | `IsMoving` edge → StartMoving/StopMoving; TAK fliers get BeginFlight/BeginLanding + setSFXoccupy | TA rule is tier-based (§7.1): tier 0 ⇔ blocked ∨ scripted ∨ (speed=0 ∧ turn=0); kbot's "moving" flag approximates it but misses: MoveRate1/2/3 events, blocked→tier0, turning-in-place ⇒ moving. TAK must emit `MoveRate(n)` + `TurnDirection(d)` instead of Start/StopMoving |
| D23 | CURRENT_SPEED published as wu/sec int each tick | satisfies the verified `>5` gate; exact TAK engine scale UNKNOWN-4 — keep wu/sec until pinned |
| D24 | no setSFXoccupy for ground/naval water states | TA emits 0-4 per §7.2/33380; add when water is modelled |

### 10.7 Air (aircraft.go — noted, not audited in depth)

kbot's maneuver state machine (approach/strafe/egress) is a behavioural
stand-in; the engine's flight law is the drag/slew/accel-vector model of
§6.1. Compatible outputs for broad motion, but not tick-exact; flagged for
Phase 2 (air is not in the ground-fidelity critical path).

---

## 11. Sandbox implementation order (suggested)

1. D1-D3 substrate (with substrate.md).
2. D4-D12 ground integrator — this alone makes §9.1 reproducible.
3. §3 slope pitch + table (needs footprint-corner sampling).
4. §5 occupancy + blocked-slide (D12, D21).
5. §7 script contract tiers (D22-D23).
6. Blocker raster + path costs (D13, D16-D18).

---

## 12. UNKNOWNs and proposed experiments

| # | Unknown | Proposed experiment |
|---|---|---|
| 1 | TA final-waypoint completion radius / how the ground controller decides `hasTarget()=false` | Recorder harness: order a Flash to a fixed point on flat ground, log per-tick position via the replay pipeline; measure stop offset and the tick the order completes. Also decompile the 0x65 controller's vtable+0x14. |
| 2 | (moved to substrate.md) FBI decimal → 16.16 parser rounding | Feed `Acceleration=0.017` vs `0.01699` type pairs to a patched TotalA logging the parsed unitdef dword; or finish annotating the TDF atoi at the loader call sites. |
| 3 | TA A* heuristic term and open-list tie-break; penalty-tier cost multiplier | Deep-annotate path_astar_expand_cell 0x00409dd8 and the vtable+0x1c weight fn; verify with a map where octile vs Manhattan produce different routes and compare to the real game's path (observable via unit motion). |
| 4 | TAK CURRENT_SPEED engine-side scaling | Locate the COB get-unit-value dispatcher in KINGDOMS.icd (search callers of the script VM around 0x0056c8b0); empirical: mission script writes `get CURRENT_SPEED` to a trigger value while a swordsman walks. |
| 5a | TA air overspeed/brake float expressions (@L33076-33100) | Re-decompile 0x0042cb20 with FPU stack tracking (Ghidra decompiler param); or instrument a hex-patched TotalA logging v before/after. |
| 5b | TAK slope-cap /100 confirmation (hidden 64-bit ops @L183788-183791) | Measure a TAK unit's speed on a known 15° ramp: 75%-of-max confirms the /100 percent semantics. |
| 6 | TAK entity flags 0x800/0x1000 exact meaning and the watermultiplier operand pairing | Walk a swordsman (watermultiplier absent → 1.0) and a unit with watermultiplier set through shallow/deep water; measure speed ratios. |
| 7a | Slope table sign convention (positive band = uphill) | Drive a Flash up and down a uniform ramp; uphill should read 75% band-1 speed, downhill 100%. |
| 7b | TA upright (kbot) units: does pitch stay 0 (no slope slowdown) or is it set elsewhere? | Compare a Peewee (upright kbot) vs Flash (tank) on the same ramp; identical %-loss ⇒ pitch set elsewhere; no loss for the Peewee ⇒ upright exempts. |
| 7c | TAK terrain-snap / pitch-setting function | Locate writes to `unit+0x80` in recomp.labeled.c. |
| 8 | moveinfo descriptor init defaults (maxwaterslope pre-clamp value) | Read path_blocker_entry_init (0x0042e7xx area); confirms whether `maxslope=min(maxslope,maxwaterslope)` ever bites for stock classes. |
| 9a/9b | Exact 2-bit blocker encodings (TA) / 3-bit terrain codes (TAK); amphib/floater depth-window handling in map_cell_passable_for_unit | Dump a class's built raster from a hex-patched client on a known map; diff against a reimplementation. |
| 10 | TA controller variants 0x1c/0x27 ("walker" byte +0x73==3) semantics | Annotate the two ctors at 0x0042d297's branches; identify which stock units take them. |
| 11 | Consumer of TA unitdef+0x196 (= maxvel/(maxslope+1)) | Grep recomp.c for `+ 0x196` reads; suspected pathfinder weight scale. |
| 12 | TAK formation slot speed field layout (squad_get_formation etc.) | Annotate squad_get_formation 0x0050b800 and the two getters @L183694-183698. |
| 13 | Tree/feature crushing pathway (both games) | Drive a Goliath over trees while logging feature-removal calls in a patched client. |
| 14 | TAK effective per-tick turn scale: raw `turnrate` clamp (decompiled C, 0x004d91b0 @L183496-183542) vs `turnrate>>3` + x87 rotation (substrate report, from asm) | Read the asm of 0x004d91b0 and its heading-integration consumers for a `sar 3`/`shr 3` or ×0.125 fmul; empirical: time a swordsman's 180° about-face on flat ground (14 frames ⇒ raw, ~106 ⇒ >>3). |

---

*Compiled 2026-07-10 from TABoneyards-Recompile (TotalA 3.1c),
Kingdoms-Recompile (KINGDOMS.icd), TA 3.1c GOG game data, and TAK 3.0bb
GOG game data. No code or comments were copied from source materials.*
