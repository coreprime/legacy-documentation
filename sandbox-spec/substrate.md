# Sim Substrate Specification — TA (TotalA.exe 3.1c) and TA:K (KINGDOMS.icd)

Phase 1A of the KBot Sandbox lockstep-fidelity program. This document pins the
simulation *substrate* of both engines — frame structure, numeric
representation, random number generation, and object iteration/identity — from
the annotated recompiles. Every other system specification (locomotion, combat,
economy) expresses its formulas against the foundation defined here.

Status: reverse-engineered from decompiled ground truth; every claim carries an
anchor. Items that could not be pinned are declared in the UNKNOWN register
(§6) with a proposed Phase-2 experiment.

## Ground truth and anchor notation

| Engine | Binary | Source of truth | Anchor form |
|---|---|---|---|
| TA | TotalA.exe 3.1c | `TABoneyards-Recompile/totala/recomp/src/recomp.c`, labeled asm `totala/asm/TotalA.labeled.intel.s`, PE section dumps `totala/pe/` | `name @ 0xVA (recomp.c:LINE)` |
| TA:K | KINGDOMS.icd | `Kingdoms-Recompile/icd/recomp/recomp.labeled.c`, labeled asm `icd/asm/icd.labeled.intel.s`, PE dumps `icd/pe/` | `name @ 0xVA (line LINE)` |
| kbot | sandbox sim | `kbot/engine/{sim,fixed,rng,session}` (read-only reference for §5) | `file.go:LINE` |

Both binaries are MSVC builds (TA:K's PDB path is visible in `icd/pe/headers.txt`).
Recompile caveat that recurs below: **the C decompiles silently drop some x87
`fmul` instructions (constant scale factors); wherever that happened the
labeled asm is cited as the authority.**

Notation: "16.16" = signed 32-bit fixed point with 16 fraction bits unless a
different width is stated. "TA-angle" = 65536 units per full circle. "Tick" =
one simulation frame (both engines); see §1.1/§2.1 for how ticks relate to
render frames and the wire.

Headline architectural finding: **TA:K is an evolved build of the TA engine.**
The two share, byte-for-byte or constant-for-constant: the 30 Hz nominal tick
with `speed × 0.1` scaling and a 1–20/0–20 speed range; a 5-tick-per-render
catch-up clamp with the same 10-frame-down/100-frame-up auto-speed hysteresis;
the Park–Miller MINSTD sim RNG with the identical `seed ^ 0x66E29572 | 1`
seeding transform; a 512-entry, amplitude-8192 int16 sine table with the same
`(+0x20 >> 6) & 0x3fe` index rounding and `(product + 0x1000) >> 13` output
rounding; the 11-entry slope-speed percent table `{25,55,70,85,100,100,75,50,
25,20,15}`; 16.16 positions with int16 TA-angles; the 0x2C per-tick owned-unit
snapshot message with a rotating full-state resync; a 300-slot compacting
projectile pool; and a per-player-partitioned flat unit array with
lowest-free-slot id reuse. Neither engine is deterministic lockstep on the
wire — both replicate *owned* state (§1.6, §2.6) — so lockstep fidelity for
the sandbox means reproducing each engine's *arithmetic* exactly, not matching
any existing cross-machine sync discipline.

---

# 1. Total Annihilation (TotalA.exe 3.1c)

## 1.1 Frame structure

### Clock and scheduling

- The outer loop is a classic Win32 message pump in `win_wwinmain_impl`
  @ 0x0046e0b2 (recomp.c:82865): when no message is pending it runs
  `sim_main_loop_iteration` @ 0x0046a93b (recomp.c:79959) once. The loop
  free-runs — there is no sleep/timer-based frame scheduler.
- Engine time is a 30 Hz tick unit derived from `GetTickCount`:
  `time_set_tick_rate(0x1e)` at startup (recomp.c:82917) stores 30 into
  `g_engine_state+0xe8`; `time_get_tick` @ 0x004a0430 (recomp.c:127457)
  returns `GetTickCount() * 30 / 1000`. `timeGetTime` is not used;
  `QueryPerformanceCounter` is used exactly once, to seed the RNG (§1.3).
- In-game, the per-flow-state update pointer at `g_sim_base+0x391f5`
  (installed by `sim_set_game_state` @ 0x00463be8, recomp.c:75871; state 6 =
  in-game) leads to `sim_frame_update` @ 0x0046866c (recomp.c:78714). Per
  outer iteration it runs `sim_tick_rate_update` then `sim_run_ticks(N)` —
  **0 to 5 whole sim ticks — then exactly one render**
  (`render_draw_game_hud(1,1)`). The sim advances in whole ticks with a
  fractional accumulator; rendering is fully decoupled.

### Tick-rate math — `sim_tick_rate_update` @ 0x00467560 (recomp.c:77977)

- `elapsed` = 30 Hz ticks since the previous frame (`time_get_tick() − last`,
  last at `g_sim_base+0x38a37`).
- `ticksToRun = round(elapsed × gamespeed × 0.1 + frac)` — the 0.1 is a double
  at 0x004ff8d8 (verified in `.rdata`); `gamespeed` is a ushort at
  `g_sim_base+0x38a4d`; `frac` (float at +0x38a43) carries the rounding
  remainder forward (round via `crt_nearbyint` + `__ftol`).
- **Game speed**: registry `gamespeed`, default 10; `sim_set_game_speed`
  @ 0x00463e77 (recomp.c:75982) clamps to [1, 20] and in multiplayer
  broadcasts a 3-byte opcode-0x119 packet so all peers change together.
  Effective sim rate = **30 × speed/10 Hz: default exactly 30 Hz, range
  3–60 Hz**.
- **Auto-throttle**: `ticksToRun ≥ 6` clamps to 5 and bumps a saturation
  counter (+0x38a4f); 10 consecutive saturated frames step the current speed
  down (min 1); 100 consecutive unsaturated frames step it back up toward the
  target (+0x38a4b) (recomp.c:78030-78053).
- **Remote-lag throttle**: scans the 10 player slots (base
  `g_sim_base+0x1b63`, stride 0x14b) for remote players (controller byte
  +0x73 == 3) and takes the minimum acknowledged tick (player+0x18). If local
  GameTime leads by > 900 ticks (30 s), the tick rate is multiplied by
  `(3600 − lag) × (1/2700)` floored at 0.01 (doubles at 0x004ff8d0 /
  0x004ff8c8, verified). Pacing aid only — not lockstep (§1.6).

### GameTime

Single **uint32 at `g_sim_base+0x38a47`**, +1 at the top of each sim tick in
`sim_run_ticks` (recomp.c:78071), zeroed in `sim_start_game_session`
@ 0x00468cde (recomp.c:78953). All periodic sim behaviour keys off it
(`% 30`, `& 7`, `% 3`). No wrap guard (irrelevant at ~4.5 years of runtime).

### Per-tick subsystem order — `sim_run_ticks` @ 0x00467785 (recomp.c:78061)

For each pending tick, in this exact order:

1. `lobby_net_dispatch` — multiplayer only: drain incoming packets, so this
   tick sees remote state as of packet arrival.
2. `sim_tick_all_players_units` @ 0x0045fe12 (recomp.c:72709) — units
   (per-unit phase order below).
3. `proj_tick_all` @ 0x0046c116 (recomp.c:81220) — projectiles move **after**
   units within the tick; a projectile spawned by a weapon in step 2 gets its
   first move in step 3 of the same tick, and impact damage lands after this
   tick's unit movement.
4. `render3d_debris_update` — explosion debris fragments.
5. `sim_player_tick_all` @ 0x00446dc6 (recomp.c:52421) — per player: AI
   resource budgeting, transport/hover special ticks, AI state, LOS update,
   and radar draw for the display player every tick; then a per-player
   30-tick timer (uint32 at player+0xf0, fires when ≤ GameTime and advances
   by 0x1e, recomp.c:52472) gates victory/defeat checks, the **economy
   tick** `econ_unit_resource_tick` for locally controlled players
   (recomp.c:52630), and the display player's radar-visibility refresh.
   Economy therefore runs once per 30 ticks (1 s at Normal speed) per
   locally controlled player, phased by that per-player timer — **not**
   once per tick. Full derivation in economy.md §1.1.
6. `featuredef_anim_update_all` @ 0x0041a7d7 (recomp.c:19612) — feature
   animation, burning/smoke, fire spread, plus a one-map-cell-per-tick
   seeding scan (rotating cell index at +0x14257).
7. `econ_reset_player_income_rates` @ 0x0040f563 (recomp.c:12105) —
   mislabeled: not economy. Walks the array at +0x148e7 (count) / +0x148eb
   (pointers) calling `gaf_anim_state_tick` on each entry — cosmetic GAF
   sprite-animation state updates.
8. `sim_update_cinematic_scroll` @ 0x00463cff (recomp.c:75920) — mislabeled:
   this is the **wind update**. At a random 5–10 s interval (interval drawn
   from CRT `_rand`), speed = `minwind + math_rand_bounded(maxwind−minwind)`,
   heading = `math_rand_bounded(0x10000)`; components −2·sin/−2·cos stored at
   +0x37ecc/+0x37ed4, read by projectile drift and fire spread; normalized
   strength float at +0x37ede feeds windgenerator output.
9. `meteor_update` @ 0x0042933c — meteor weather (CRT `_rand`).
10. `camera_update_scroll_interpolation` (cosmetic).
11. `anim_channel_list_global_tick` @ 0x0044f096 — sprite/particle channels
    (cosmetic).
12. `radar_blink_tick` @ 0x00447ca5.
13. Multiplayer only: `lobby_resource_share_tick` + a second net receive.

After the tick loop, once per *render* frame: chat-ring expiry and
`los_eyeball_update` (recomp.c:78110-78112).

### Per-unit phase order — `sim_tick_all_players_units` + `unit_post_think` @ 0x0045ff29 (recomp.c:72709-72825)

Iteration: player slots 0→9 ascending; within a player, unit slots ascending
through the player's contiguous range (§1.4). Per live unit (live ⇔ unitdef-id
ushort at unit+0xa6 ≠ 0):

1. `unit_cob_apply_movement_script` @ 0x00428fba (recomp.c:29482) —
   mislabeled: pushes wind into windmill COB scripts (`SetDirection`,
   `SetSpeed(windSpeed<<4)`) when unitdef `windgenerator` > 0.
2. `weapon_tick_all_slots` @ 0x0046dbc5 (recomp.c:82637) — **only if the
   owner is locally controlled** (player+0x73 ∈ {1,2}); remote units' weapons
   are driven by their owner's fire packets. Slots 0→2: int16 reload
   countdown, aiming, fire handler. Reload set on fire =
   `reloadTicks × (100 − 6·min(stun/5,5))/100 × (120 − 20·HP/maxHP)/100`
   (recomp.c:82694) — damaged units reload up to 20% slower.
3. `unit_post_think` @ 0x0045ff29: run all **8 COB thread slots** in order
   (`cob_vm_tick_all_threads` @ 0x00494344, recomp.c:116891), apply piece
   motion; decrement stun; every `GameTime % 30 == 0` refresh cached HP% and
   apply map attrition damage; every `GameTime & 7 == 0` self-heal if
   `healtime` set and HP < max; `unit_order_process_tick` @ 0x0042bbb1 and
   `unit_build_order_process_tick` @ 0x0042bd06; movement
   `unit_move_controller_tick` @ 0x0042d3c4 → ground
   (`unit_move_ground_update` @ 0x0042c6c4) or air (`unit_move_air_update`
   @ 0x0042cb20) selected by unitdef flag +0x242 bit 8, then
   `unit_move_update_waypoint` (position integration) and terrain snap;
   finally deferred `unit_kill` if the dead flag (unit+0x111 bit 0x40) is set.

After each local player's units: one 0x2C snapshot send (§1.6).

State visibility: units later in iteration order see earlier units'
already-updated state within the same tick; projectiles see all units
post-update; the economy (step 5) sees post-movement, post-projectile state.

### Multiplayer model — ownership replication, NOT deterministic lockstep

- Per tick, per local player, `net_send_player_unit_snapshot` @ 0x00460526
  (recomp.c:73058) emits message type **0x2C**: byte 0x2c, 16-bit length,
  **32-bit GameTime**, then for each unit flagged moving (unit+0x113 bit
  0x10): 16-bit slot index relative to the owner's range, unit-type id, then
  the movement controller's vtable-serialized state (the 0x23-byte block of
  `unit_move_state_serialize` @ 0x0042d40e: velocity x/y/z, speed scalar,
  turn rate, timestamps, mode bits), capped at 0x1ff bytes, 0xFFFF
  terminator, plus **one rotating full unit state for slot
  `GameTime % perPlayerLimit`** so idle units eventually re-sync.
- Receiver (`net_recv_player_unit_snapshot` @ 0x00460703, recomp.c:73118)
  writes the states in and then **runs `unit_move_controller_tick` itself on
  all of that remote player's units** — remote units are dead-reckoned
  locally between snapshots.
- Everything else is event messages: weapon fire (type 0x0d, 0x24 bytes,
  `net_send_weapon_fire_packet` @ 0x0046ad1f, recomp.c:80035); damage (cmd
  0x0b, 9 bytes, sent from `unit_apply_damage` @ 0x0045f174 when the victim
  is remote-owned); spawn/position; game speed 0x119; keepalive every 0x3c
  ticks (recomp.c:44331).
- The 32-bit GameTime in 0x2C headers is the only sync axis (receivers stamp
  it into player+0x18 for the lag throttle). There is no input-turn/serial
  mechanism, and RNG seeds are never exchanged (§1.3) — consistency comes
  from unit ownership, not determinism.

## 1.2 Numeric representation

### Positions

- World position = **signed int32, 16.16, 1.0 = 1 elmo (screen pixel)**. Unit
  fields x/y/z at +0x6a/+0x6e/+0x72 (`unit_cob_piece_world_pos` @ 0x0042d633,
  recomp.c:33299). Integration is component-wise `pos += vel`
  (`unit_move_update_waypoint` @ 0x0042d40e→0x0042ce0f, recomp.c:33201).
- Map cell = 16 elmos: world→cell is `>> 0x14` (16 fraction bits + 4 pixel
  bits) with half-footprint centring `± 0x80000` (8 elmos in 16.16) —
  `unit_set_position_and_facing` @ 0x0045fb4b (recomp.c:72577).
- Projectile position at +0x04/+0x08/+0x0c (int32 16.16), velocity at
  +0x1c/+0x20/+0x24.

### Velocities and FBI/TDF scaling

The load-time converters are where FBI/TDF decimals become tick-domain fixed
point. The C recompile lost the `fmul`s; asm is authoritative:

- `tdf_node_get_int_value_out` @ 0x004a7a61: value × **65536.0** (double at
  0x4fe960; asm TotalA.labeled.intel.s:279512-279516) then `__ftol`
  (truncate toward zero). Applies to unitdef `maxvelocity`(+0x192),
  `brakerate`(+0x19a), `acceleration`(+0x19e), `bankscale`(+0x1a2),
  `pitchscale`(+0x1a6), `damagemodifier`(+0x1aa) (recomp.c:23499-23520). FBI
  `1.7` → 0x1B333. Units: **16.16 elmos/tick** (velocity), /tick² (accel).
- Weapons (`weapondef_parse_single` @ 0x0042211a; constants verified in
  `.rdata`):
  - `weaponvelocity`, `startvelocity` × **2184.5333… = 65536/30** (double
    @ 0x4ff228) → 16.16 elmos/tick (TDF value is elmos/sec).
  - `weaponacceleration` × **72.8177… = 65536/30²** (@ 0x4ff220).
  - `reloadtime`, `weapontimer`, `burstrate`, `duration`, `randomdecay`,
    `smokedelay`, `flighttime`, `holdtime` × **30.0** (@ 0x4ff028) → ticks.
  - weapon `turnrate` × **1/30** (@ 0x4ff218) → TA-angle units/tick.
  - `minbarrelangle` × 0.0174533 rad/deg (@ 0x4ff208), default −11.25°
    (@ 0x4ff210), stored **as float**.
- Unit `turnrate`: plain `atoi` into **int16** at unitdef+0x1ba — already
  TA-angle units per tick (recomp.c:23528-23530).
- Ground speed per tick (`unit_move_update_velocity` @ 0x0042c5e3,
  recomp.c:32804): slope index = pitch (int16 @ unit+0x68) `>> 11`
  (arithmetic — sign survives), clamped [−5, +5], indexing the 11-entry
  signed-byte percent table at **0x512961** = {25, 55, 70, 85, 100, **100**,
  75, 50, 25, 20, 15} (dumped from `.data`; centre = flat = 100%);
  `cap = maxvel × pct / 100`; halved (×0x8000 >> 16) when submerged. Speed
  scalar (ctrl+0x20) += accel or −= brake each tick, clamped [0, cap].
  Velocity decomposition: `velX = −isin_scaled(heading, speed)`, `velY = 0`,
  `velZ = −icos_scaled(heading, speed)`.
- Air movement (`unit_move_air_update` @ 0x0042cb20): per-tick damping factor
  `0x10000 − (accel<<16)/maxvel` applied via `vec3_scale_fixed16`
  @ 0x00406ea0 (64-bit product `>> 16`); speed comparisons via float32
  × 1/65536 (float @ 0x4fe990) — **x87 float in the air path**.
- `unit_move_apply_velocity_delta` @ 0x0042c9db (recomp.c:32832): velocity X
  damped × 0xF333/0x10000 (= 0.949997…) per call; pitch/bank recomputed with
  `render3d_fixed_atan2`.
- Projectiles (`proj_tick_all`): `pos += vel`; ballistic shots then add wind
  (+0x37ecc/d0/d4) and subtract map gravity (int32 16.16 at
  `g_sim_base+0x14263`) from `vel.y` — **after** the position add, so gravity
  takes effect the next tick (recomp.c:81306-81316).
  `proj_accelerate_toward_max_speed` @ 0x0046c5d6: `speed +=
  weaponacceleration`, clamped to weapon max.

### Angles and trig

- **65536 TA-angle units per circle**; angle fields are **int16** with
  natural two's-complement wraparound (no masking anywhere in heading
  arithmetic). Unit orientation: bank int16 @ +0x64, **heading int16 @
  +0x66**, pitch int16 @ +0x68 (`unit_cob_piece_aim_angles` @ 0x0042d734).
- Turning (`unit_move_set_turn_rate` @ 0x0042c58b, recomp.c:32778):
  `turn = clamp(bearingError, ±unitdef.turnrate)`; `heading += turn` (int16
  add, wraps).
- Bearing: `unit_calc_xz_bearing` @ 0x0045fb2d → `render3d_fixed_atan2`
  @ 0x004a0caa — **x87 `fpatan`** × `g_fixed_angle_scale` (double @
  0x0051b3d0 = **10430.37835047 = 65536/2π**, verified), rounded to nearest
  (`fistp`).
- Sine table: `g_sine_table` @ **0x0051b3e0**, int16 entries, amplitude
  **8192 (2¹³ = 1.0)**, **512 entries per circle**; the table physically
  extends past 512 entries so the cosine overlay at 0x0051b4e0
  (= sine + 128 entries = +90°) works. Verified by dump: entry 0 = 0, entry
  1 = 101, entry 128 = 8192, entry 256 = 0, entry 384 = −8192.
  - `math_isin` @ 0x004a0bf0: truncating index `table[(angle>>6) & ~1]`
    (byte offset).
  - `math_isin_scaled_mul` @ 0x004a0c3f / `math_icos_scaled_mul` @ 0x004a0c73
    (recomp.c:128063-128089):
    `result = (int64(table[((angle + 0x20) >> 6) & 0x3fe]) × scale + 0x1000) >> 13`
    — index rounding via +0x20, product rounding half-up via +0x1000; cosine
    adds 0x4020 (quarter circle + index rounding) to the angle.

### Health and damage

- HP = **int16** at unit+0x108; max HP (`maxdamage`) = uint32 at
  unitdef+0x1fa (recomp.c:23574).
- `unit_apply_damage` @ 0x0045f174 (recomp.c:72029): damage travels as
  **uint16**. Armored victims (unit+0x10e bit 1) with damage < 30000:
  `dmg = (dmg × damagemodifier) >> 16` (truncating). Stun scaling:
  `dmg = ((25 − min(stun/5,5)) × dmg × 4) / 100` (integer division — 100%
  unstunned to 80% fully stunned).
- `unit_process_damage_packet` @ 0x0045f268 (recomp.c:72091): straight int16
  subtract; result < 1 sets the deferred dead flag (0x111 |= 0x40) for
  active-team units, else clamps HP to 0. Heal (cmd 0x0a) adds and clamps at
  max. COB notifications: `HitByWeapon(±sin/cos of hit angle × 400 >> 13)`
  then `TakeDamage(hp·100/maxHP clamped 0..100)`.

### Resources (metal/energy) — float32 throughout

**IEEE float32 with x87 arithmetic end to end.** Unitdef economy fields
(`energymake`, `metalmake`, `extractsmetal`, `windgenerator`,
`tidalgenerator`, `energystorage`, `metalstorage`, …) parsed with `strtod`
and stored as float32 (unitdef +0x1c2…+0x1e6, recomp.c:23540-23560);
`econ_resource_axis_accumulate` @ 0x004010e7 is pure x87 add;
`econ_unit_resource_tick` @ 0x00401253 (recomp.c:163) accumulates
production/consumption in float locals once per 30 ticks (1 s at Normal
speed) per locally controlled player, phased by the per-player timer at
player+0xf0 in `sim_player_tick_all` (recomp.c:52472-52630; economy.md
§1.1); weapon energy/metal-per-shot are floats compared
against float pools (recomp.c:82683-82684). Remote players' resource displays
come from periodic packets, not local recomputation.

### x87 float usage inside the sim — complete inventory

1. Economy — float32 everywhere (above).
2. Heading/aim — `fpatan` in `render3d_fixed_atan2`, used by movement and
   weapon aiming every tick.
3. Ground-move distance — `unit_move_ground_update` calls the CRT helper at
   0x004f854f (annotated `pow`, actually MSVC `_hypot`: its core at
   0x004f856c computes `sqrt((x/m)² + (y/m)²)·m` with overflow scaling) on
   `fild`-ed deltas; result `__ftol`-truncated and compared against 0x500000
   (80 elmos). Many order executors call it too.
4. Air movement — float speed conversions.
5. Tick pacing — doubles (affects only how many ticks run; real-time
   dependent by nature).
6. FBI/TDF parse-time scaling — `strtod` + double multiply + `__ftol`.
7. Wind-strength ratio / windgenerator output — float (+0x37ede).

Everything else in the per-tick unit/projectile core (position, velocity,
angles, damage, COB) is integer/fixed-point.

### Deliberate wrap/truncation behaviours

- int16 heading arithmetic wraps mod 65536 by construction.
- All FBI→fixed conversions truncate toward zero (`__ftol` chop mode).
- Damage modifier `>> 16` truncates; trig product `+0x1000 >> 13` rounds
  half-up; atan2 rounds to nearest.
- `vec3_scale_fixed16` and fixed multiplies use 64-bit intermediates then an
  arithmetic `>> 16` (floor — truncation toward −∞ for negatives).
- Projectile pool compaction (§1.4) reorders in-flight projectiles when
  earlier ones die — projectile iteration order is not stable.

## 1.3 RNG

### Sim RNG — Park–Miller MINSTD

`math_rand_bounded` @ 0x004a09ed (recomp.c:127919). Semantics:

```
state = state·16807 + (state / 127773)·(−0x7FFFFFFF)     (32-bit wrap)
if ((int32)state < 1) state += 0x7FFFFFFF
return state % bound        // bound < 2 returns 0 WITHOUT advancing state
```

This is exactly Schrage's method for `state = 16807·state mod (2³¹−1)`
(16807·127773 = 2³¹−1 − 2836) — the MINSTD generator, period 2³¹−2. Single
global state at **0x00534488**. Output reduction is plain modulo (biased for
non-power-of-two bounds; the bias is part of the spec).

Seeding: `math_rand_seed` @ 0x004a0a34: `state = (seed ^ 0x66E29572) | 1`.
Called **once per game session** from `sim_start_game_session` @ 0x00468cde
(recomp.c:78950) with `QueryPerformanceCounter` HighPart + LowPart —
per-machine, never transmitted. Multiplayer is definitively not
seed-synchronized.

### Second stream — MSVC CRT `rand()`

`_rand` @ 0x004df4e8 (recomp.c:186132): `seed = seed·0x343FD + 0x269EC3;
return (seed >> 16) & 0x7FFF` (per-thread state). Seeded from wall-clock time
in WinMain (recomp.c:82891) and re-seeded in `sim_start_game_session`
(recomp.c:78953).

### Call-site inventory

**Sim stream (`math_rand_bounded`), in per-tick consumption order:**

- Unit phase (players 0→9, slots ascending): COB opcode 0x10041000
  `RAND(min,max)` → `rand(max−min+1)+min` (`cob_vm_execute_thread`
  @ 0x00494374, recomp.c:117315); order executors (`order_*_exec` family,
  0x004018a6…0x0040f085 — move scatter, landing spots, VTOL strafe/orbit,
  attack jitter); AI formation (0x00405e76 / 0x00406196 / 0x004063f1);
  target picking (`unit_find_best_attack_target` @ 0x00408684); weapon fire
  spread — `weapon_fire_burst` @ 0x0046d5a3 (recomp.c:82290): two draws,
  bearing then elevation, each `angle += rand(spread) − spread/2`, spread
  derived from weapon accuracy + 0x800 base, reduced with HP and divided by
  the stun factor.
- Projectile phase: burst-child spawn — `randomdecay` expiry jitter (± half
  range) and `sprayangle` (recomp.c:81436-81452).
- Player phase: commander-death relocation search (2 draws/attempt,
  recomp.c:52717-52722).
- Feature phase: the one scanned map cell — `rand(100)` vs seed probability
  + 2 offset draws (recomp.c:19648-19656); fire spread
  (`featuredef_fire_spread` @ 0x0041a2e9, `featuredef_cell_fire_start`
  @ 0x00419e79).
- Wind phase: speed and heading draws (§1.1 step 8).
- Not per-tick: `unit_init` @ 0x0045bd31 (random initial facing, 2 draws),
  `sim_start_game_session` (2), `render3d_unit_explode` @ 0x004187d5 (8
  draws) and `unit_draw_explosion_debris` @ 0x0045872a (6 draws) — **two
  purely visual functions consume the sim stream**;
  `map_find_nearby_resource_features` @ 0x004571b3.

**CRT stream (`_rand`) — frame-rate-coupled, mostly cosmetic:** minimap
sparkle, camera jitter, explosion frames, smoke, `anim_*` particle ticks,
`proj_render_all` (render only), sound picks, frontends. **Sim-relevant
exceptions on this stream:** `meteor_update`/`meteor_strike_begin`
(damage-dealing weather), the wind re-roll *interval* (recomp.c:75931),
`ota_defeat_conditions_check`, and host-side `lobby_compute_play_order`.
These are tolerable in the original only because their consequences are
ownership-replicated.

**Spec consequence:** TA's RNG discipline is not clean — the sim stream is
consumed by visuals and the cosmetic stream feeds sim-affecting weather. A
lockstep re-implementation must model both streams and cannot treat "visual"
draws as skippable.

## 1.4 Unit iteration order and object ids

### Units

- Storage: one flat allocation ("UNIT_MEMORY"), pointer at
  `g_sim_base+0x14357`, **record stride 0x118**, total =
  `perPlayerLimit × 10 + 1` (slot 0 reserved sentinel). `perPlayerLimit` =
  ushort at `g_sim_base+0x37ee6` (`sim_unit_table_init` @ 0x0045ba7d,
  recomp.c:69314; net copy at recomp.c:78968).
- **Unit id = global slot index** (ushort at unit+0xa8), assigned once at
  init; id→pointer is `base + id·0x118` (recomp.c:72101). Id 0 = null. Live
  test = unitdef-id (unit+0xa6) ≠ 0.
- Per-player contiguous ranges: player *i* (after sorting) owns slots
  `[1 + i·limit, (i+1)·limit]`; first/last cached at player+0x67/+0x6b
  (pointers) and +0x6f/+0x71 (ids). Wire unit indices are relative to the
  owner's first id (recomp.c:73079).
- Range assignment order: the 10 player-struct pointers are sorted
  (`buf_introsort`, comparator @ 0x0045bc95): **in multiplayer (game type 3)
  by the network session/player id at player+0x4 ascending; otherwise by
  slot address** — this is what makes slot ranges agree across machines.
- Allocation/reuse: `unit_spawn` @ 0x0045c1e2 (recomp.c:69626) takes the
  **first slot in the owner's range with unitdef-id == 0** —
  lowest-index immediate reuse after death, no generation counter.
- Tick iteration: players 0→9 by slot number, units ascending within range
  (recomp.c:72729-72744); kills are deferred to a flag and executed inside
  `unit_post_think`.

### Projectiles

Pool "WEAPON_ARRAY": **300 records × 0x6b (107) bytes** (0x7d64 total),
pointer at `g_sim_base+0x141f7`, live count at +0x141f3
(`weapon_array_alloc` @ 0x0046acc0; `proj_alloc_slot` @ 0x0046c0db caps at
300). Allocation appends at index = count; after each tick
`proj_compact_active_list` @ 0x0046bafa compacts out dead entries —
**projectiles have no stable ids**; iteration is 0→count−1 (stride 0x6b).

### Other tables

- Weapon defs: fixed 256 × 0x115 bytes at `g_sim_base+0x2cf3`, indexed by
  TDF `ID` (recomp.c:24566-24571).
- Unit defs: stride 0x249, pointer at `g_sim_base+0x1439b` (recomp.c:69430).
- Features: featuredef records 0x100 bytes (+0x1426f); active feature-anim
  records 0x30 bytes (+0x1420b) on intrusive free lists (+0x14213/+0x14217).
- Players: 10 fixed slots, stride 0x14b, base `g_sim_base+0x1b63`;
  controller byte +0x73 (1/2 = locally simulated, 3 = remote).

## 1.5 Worked examples (exact code arithmetic)

### One ground-movement tick

Setup: FBI `maxvelocity = 1.7` → unitdef+0x192 = trunc(1.7 × 65536) =
**0x1B333**. Heading (int16 @ +0x66) = 0x2000 (45°), pitch = 0, speed scalar
(ctrl+0x20) = 0x18000 (1.5 elmos/tick), surfaced, x = 0x00010000,
z = 0x00020000.

1. `unit_move_update_velocity`: slope index = 0 >> 11 = 0 → table[+0] = 100
   → cap = 0x1B333 × 100/100 = 0x1B333. 0x18000 < cap → speed unchanged.
2. Sine: byte offset ((0x2000 + 0x20) >> 6) & 0x3fe = 0x100 → entry 64 =
   **5793** (= round(8192·sin 45°), dumped). Cosine: (0x2000 + 0x4020) >> 6
   & 0x3fe → entry 192 = 5793.
3. `velX = −((5793 × 0x18000 + 0x1000) >> 13)`
   = −((569,475,072 + 4,096) >> 13) = **−69,516** (= −1.06073 elmos/tick).
   `velZ` identical; `velY = 0`.
4. `unit_move_update_waypoint`: `x = 0x00010000 − 69,516 = 0xFFFFF074`
   (−0.06073 elmos); `z = 0x00020000 − 69,516 = 0x0001F074` (1.93927 elmos).

### One turn step

`unit_move_set_turn_rate`: bearing error +0x1500, FBI `turnrate = 384`
(int16, per tick). Clamp → turn = +0x180. `heading = 0x2000 + 0x180 =
0x2180`. Wrap case: 0x7F00 + 0x180 overflows int16 → 0x8080 = −0x7F80 —
intentional modular angle arithmetic.

### One ballistic projectile tick

`proj_tick_all`, flags bit 1 (ballistic), in flight: `pos += vel` component-
wise; `pos += wind`; then `vel.y −= gravity` (16.16 at `g_sim_base+0x14263`)
— gravity affects the *next* tick's move. TDF `weaponvelocity = 250` →
trunc(250 × 65536/30) = 546,133 = 8.333 elmos/tick.

---

# 2. Total Annihilation: Kingdoms (KINGDOMS.icd)

## 2.1 Frame structure

### The clock: a 30-units-per-second scaled time

- `sys_get_time_seconds` @ 0x005ba760 (line 389632): QPC/QPF → seconds in
  x87 float80 (fallback: GetSystemTime→FILETIME scaled by 2³² and 1e−7).
- `game_get_scaled_time_ms` @ 0x0053ff20 (line 269747): the decompile hides
  an `fmul`; asm (0x53ff25) shows seconds × 1000.0 → `__ftol` → integer ms,
  then `ms × timescale / 1000`. The label "_ms" is wrong — it returns time in
  **timescale units per second**.
- Timescale = `g_engine_state+0x48`, set exactly once:
  `game_set_time_scale(0x1e)` in WinMain (line 256645; setter @ 0x0053fef0,
  line 269723). **Timescale = 30 → the scaled clock ticks 30/s** (1 unit ≈
  33.33 ms). Corroboration: the sim frame counter is formatted as a game
  clock via `% 0x1a5e0` (108000 = 30·3600) (lines 13511-13512).

### Per-render-frame driver

- `game_tick_ingame` @ 0x00528680 (line 248467): mouse events →
  `game_frame_update()` → increments the render-frame counter
  `DAT_006411ac` → benchmark reporting (`c:\TAKTimings.txt`).
- `game_frame_update` @ 0x00526dd0 (line 247343): (autostop mode reseeds both
  RNGs with 0x4d2 each frame, lines 247352-247356); calls
  `game_update_frame_timing()`, then `game_run_simulation_ticks(enable_net)`
  if the tick budget ≠ 0 and not paused. `enable_net` = bit0 of
  `g_slot_table_base+0x3070`. When paused/no-budget in multiplayer it still
  pumps `net_process_incoming_messages()` and every 0x3c scaled units (2 s)
  the heartbeat + lobby stats (lines 247390-247397). After sim ticks: input,
  camera, `game_update_and_render(1,1)`.

### Tick budget — `game_update_frame_timing` @ 0x00526090 (line 246704)

Frame-timing state block (relative to `g_slot_table_base`): +0x19f34 last
clock reading; +0x19f3c elapsed; +0x19f38 int tick budget; +0x19f40 float
fractional remainder; **+0x19f44 the uint32 sim frame counter** (+1 per sim
tick, reset to 0 at map load, line 247490); +0x19f48 auto-speed hysteresis;
+0x19f4a flags (bit0 paused, bit1 net-slowdown, bit2 severe lag, bit3
current < target); +0x19f4c laggiest remote slot; +0x19f50 lead in ticks.

Math, exactly:

1. `elapsed = scaled_now − last`. Console "fixed tick" debug override forces
   elapsed (clamped 1..5; lines 29453-29463).
2. Game speed = int at `speed_obj+0x18` (`speed_obj = *(g_player_list+0xc)`),
   range **0..20, default 10** (`game_set_speed` @ 0x004999b0, lines
   129310-129317; multiplayer forces min 1, `game_speed_init` @ 0x00499970,
   line 129279).
3. `rate = speed × 0.1` (double @ 0x5ebb80) — ticks per scaled-clock unit.
4. Net governor (multiplayer): scan the 10 player slots (0x2404..0x2ea4,
   stride 0x110) for remote players (state byte +0xea == 3, alive word +0xe8
   ≠ 0); `lead = local_frame − min(slot+0x18)`. If lead ≥ 0x78 (120 ticks =
   4 s): `rate ×= max(1.0 − min(lead, 0xe10)·(1/3480), 0.01)` (doubles @
   0x5ebfc0, 0x5f3618, 0x5eb790); lead > 449 additionally sets flag bit2.
5. `ticks_f = elapsed × rate + remainder`; `budget = rint(ticks_f)`
   (`crt_rint` + `__ftol`); `remainder = ticks_f − budget` (float at
   +0x19f40); negative → 0.
6. Paused → 0. Auto-speed governor identical in shape to TA's: budget ≥ 6 →
   clamp to **5**, 10 consecutive over-budget frames step effective speed
   down (`game_speed_step_down` @ 0x00499b30, floor 0); < 6 for 100
   consecutive frames steps back up toward the target
   (`game_speed_step_up` @ 0x00499b20) (lines 246779-246798).

**Sim rate: exactly 3 × speed ticks per second** — speed 10 (Normal) =
30 ticks/s; speed 20 = 60/s; speed 1 = 3/s; speed 0 = paused. Max catch-up
5 ticks per render frame.

### Per-tick subsystem order — `game_run_simulation_ticks` @ 0x00526310 (line 246804)

Per tick, in exact order (lines 246816-246873):

1. Autostop/benchmark mode: reseed both RNGs with 0x4d2 — every tick.
2. **Sim frame counter +0x19f44 += 1.**
3. (MP only) `net_process_incoming_messages` @ 0x004e91d0 — remote packets
   apply **before** local unit updates this tick.
4. `game_update_unit_targets_all_players` @ 0x0051b890 (line 238436) —
   target-acquisition scan.
5. `game_unit_weapon_fire_tick_0051d3e0` @ 0x0051d3e0 (line 239624) — the
   main unit update (phases below).
6. `game_projectile_pool_tick` @ 0x0052afd0 (line 250499) — projectiles /
   burst fire.
7. Wrapper @ 0x00492ca0 → `game_effect_list_update()` (line 123544).
8. `game_update_player_slots` @ 0x004f6c70 (line 208568) — per-player
   AI/victory/economy sharing (below).
9. `game_update_particles` @ 0x004959c0; `game_effects_array_tick`
   @ 0x00421ea0 (reverse-order walk, line 25460); `ai_update_wander_timer`
   @ 0x00525170; `camera_scroll_update` @ 0x0048c1b0.
10. `event_queue_tick` @ 0x00502930; `fx_damage_flames_update` @ 0x004f3170;
    effect-list expiry; `game_tick_blink_timer` @ 0x004f8030; active-screen
    vtable call; (MP) connectivity check.

After the tick loop: projectile idle cleanup, fog reveal expiry, chat expiry,
minimap redraw (lines 246874-246893).

**Main unit update phases** (`game_unit_weapon_fire_tick_0051d3e0`):

- **Phase A — previous-state snapshot** (lines 239679-239703): for all
  players and active units, copy unit+0xe8→+0xe0 and +0xec→+0xe4 — a
  double-buffer taken before any unit updates, so phase-B AoE/aura queries
  see a consistent previous frame for those fields.
- **Phase B — economy/auras** (lines 239706-239849): per player, sum over
  fully built active units (build fraction at unit+0x108 == 0.0f): mana
  production `unitdef+0x20a` (sacred-site producers scale by tile-feature
  value), storage `unitdef+0x206`, building drains; healing/damage auras via
  `game_for_each_entity_in_radius` (radius = def value `<< 16`); the third
  aura class runs only every 30 ticks (`frame % 0x1e == 0`, line 239678).
  Pool update: `income_this_tick = income_per_sec × (1/30)` (double
  0.0333333 @ 0x5eb780, line 239828) — **the economy is hard-coded to
  30 Hz**; at higher speeds real-time income scales up.
- **Phase C — per-unit update** (lines 239850-239896): per player 0..9, per
  unit ascending: dissolve/remove dead; `game_unit_check_wind_change`
  @ 0x004d4520; **`game_unit_weapon_tick` only for local players (state
  1/2)**; `game_unit_update_tick` @ 0x0051de30 for all. After each local
  player's units: **`net_encode_entity_list(slot)` — one 0x2C message per
  local player per sim tick** (line 239895).
- **Phase D** (lines 239900-239944): two all-player passes — tile occupancy
  (`game_map_update_entity_occupancy`) and shared-cell recompute.

**Per-unit update** (`game_unit_update_tick` @ 0x0051de30, line 240031):
script VM step (`script_context_step_all(1)`, line 240057) → anim components
→ every 30 ticks HP% cache to unit+0x110 → **local players only** (line
240139): water/lava damage every 30 ticks; regeneration every 8 ticks
(`frame & 7 == 0`, line 240155); order/mission processing
(`game_unit_tick_action_state`, `game_unit_process_mission_step`,
`game_unit_process_sub_mission_list`); **movement** (`game_unit_state_update`
@ 0x004dc800 + `game_entity_update_elevation` @ 0x0051b2a0, lines
240167-240173). Remote units' movement runs in the network receive path
instead (§2.6).

**Player-slot update** (`game_update_player_slots` @ 0x004f6c70):
`ai_update_player_targets`, then players 0..9 ascending: AI brain tick;
per-slot 30-tick timer (line 208631): victory checks (local slot), minimap
(viewing slot), MP position packet every 4th window, and **allied mana
overflow sharing**: if stored/capacity > 0.5, give
`(ratio − 0.5) × 0.01 × capacity / n_allies` to each ally
(`player_transfer_resource`, line 208709).

### Reconciling the tick-rate observations (30/s wire vs 55.6/s recording)

Definitions the code establishes:

- **Sim tick** = one `game_run_simulation_ticks` iteration; counter
  +0x19f44; 3 × speed per second (30/s at Normal).
- **Net tick** = one 0x2C entity-list message per local player, sent once per
  sim tick (line 239895) → 30 msg/s per client at Normal — matching the
  ~30/s wire observation.
- **Render frame** = one `game_tick_ingame` pass (counter `DAT_006411ac`) —
  uncapped.

There is **no 55.6 Hz timer anywhere in the binary**. The 55.6 ticks/s
measured over a recording's index axis is therefore not a sim rate. Most
consistent explanations: (a) the index counts message events in *both
directions* of a 2-player game (30 out + 30 in = 60/s nominal, minus
pause/governor time ≈ 55.6), or (b) the index axis is render frames (~55.6
fps average on the capture machine). It cannot be a constant game-speed
artifact (55.6/3 is not an integer). Declared UNKNOWN with a decisive
experiment (§6, TAK-2) — the 32-bit tick field embedded in every 0x2C message
makes the capture experiment conclusive.

### Multiplayer model — distributed authority, NOT lockstep

- Sender: `net_encode_entity_list` @ 0x0051eac0 (line 240548), once per
  local player per sim tick. Bitstream message: 8-bit type **0x2C**, 16-bit
  length (patched after encoding), **32-bit local sim frame counter** (also
  mirrored into own slot+0x18), then up to `ceil(unit_count/6)` units in
  round-robin (per-player cursor `DAT_00641148[player]`): each = 16-bit unit
  index relative to the player's first id (slot+0x7c), unit-type id in N
  bits (N = bit-length of the unit-type count, +0x175bc/+0x175b8, lines
  163201-163204), then the unit's current order serialized by vtable (e.g.
  `zone_serialize_fields_by_flags` @ 0x004e3af0, line 190870). Terminator
  0xFFFF. Then **one rotating full unit state** (`net_write_entity_state`
  @ 0x0051ed60, line 240615) for unit index `frame % max_units_per_player`:
  16-bit type id, three 16-bit positions = **the high words of the 32-bit
  16.16 coordinates**, heading/pitch/roll top bytes, tile coord, flags,
  target info (lines 240650-240662).
- Receiver: `net_process_incoming_messages` @ 0x004e91d0 (line 195635),
  case 0x2a (type−2 switch, line 195866) →
  `game_dispatch_queued_entity_actions` @ 0x0051f150 (line 240773): stores
  the 32-bit tick into the sender's slot+0x18 (the exact field the throttle
  scans); applies orders per unit (type-id validated, line 240811); then
  runs `game_unit_state_update` + `game_entity_update_elevation` over all
  that remote player's units (lines 240826-240838) — **remote units advance
  on message arrival, not in the local tick loop**; then
  `net_decode_entity_delta` @ 0x0051e5d0 (line 240305) snaps the rotating
  unit to authoritative state (including a build-progress float and motion
  flags).
- Damage: 9-byte hit packet (type, target u16, source u16, amount u16, kind)
  applied by `game_unit_process_weapon_hit` @ 0x0051a240 (line 237486);
  broadcast when the target's owner is remote (lines 237469-237478).
  Feature damage is host-authoritative: non-hosts request via 0x0d, host
  broadcasts destruction 0x0c (`game_apply_unit_damage` lines 126131-126192).
- Session-layer batching (lobby/relay path): `net_flush_frame_packets`
  @ 0x004efec0 (line 201713) coalesces by frame number;
  `net_set_send_interval_ticks` @ 0x004f01e0 (line 201893) converts ms →
  scaled units as `(ms·30 + 999)/1000`; defaults 200 ms send interval,
  4000 ms latency window (lines 201173-201174). Heartbeat every 2 s
  (`net_tick_player_heartbeat` @ 0x004ea6c0, line 196476).

## 2.2 Numeric representation

### Positions/velocities — 16.16 integer core

- Unit positions: int32 x/y/z at unit+0x68/+0x6c/+0x70, **16 fraction
  bits** — proven two independent ways: the wire takes the high 16 bits as
  the integer position (line 240650-240652 reads byte offsets
  0x6a/0x6e/0x72), and def radii convert with `value << 16` (lines 239730,
  239737, 239746).
- Tile conversion: `tile = (pos − footprint·0x80000 + 0x80000) >> 20`
  (`game_unit_update_move_position` @ 0x004dad30, lines 184616-184617) —
  with 16 fraction bits that is 16-world-unit tiles with half-tile
  centring (0x80000 = half a tile). **1 map tile = 16 world units.** Tile
  coords cached int16 at +0x74/+0x76; footprint int16 at +0x78/+0x7a.
  (Note: a "20.12 fixed point" reading of the >>20 is wrong — the wire
  high-word format settles it.)
- Position integration is pure int32 addition per tick: `pos += vel`
  (lines 184601-184603; free-motion class `unit_motion_update_tick`
  @ 0x004e48d0, lines 191707-191713 — pos at self+0xa/+0xe/+0x12, vel at
  self+0x16/+0x1a/+0x1e). Projectiles: pos int32 at +4..+0xc, vel at
  +0x1c.., integer adds (`proj_update_flight` @ 0x0052bf90, lines
  251296-251299, 251635-251637).

### Where floats enter the TA:K sim — lockstep-critical inventory

1. **Build progress**: float in [0..1] at unit+0x108 (§2.3).
2. **Mana pools and all economy rates**: float32/double (§2.4).
3. Tick-budget remainder: float (+0x19f40) — local-only pacing.
4. **`math_vec2i_rotate_inplace`** (lines 259901-259921): the velocity-
   vector rotation used by `unit_motion_update_tick` (line 191786) computes
   x87 `fsin`/`fcos` of `angle × (float @ 0x61a588)` and rounds back to
   int — **an x87 transcendental inside a movement path**.
5. Flying/naval max speeds and turn rates read float def fields via `__ftol`
   (`game_unit_update_velocity` flag 0x800/0x1000 branches, lines
   183635-183662; flyer turn rates lines 191729-191783).
6. Weapon-hit build-fraction recompute: `1.0f − hp/maxhp` (lines
   237582-237586).
7. Aura/heal amounts and range falloff (`game_weapon_apply_range_health_modifier`
   @ 0x0051f5d0, line 241016).

Everything else in movement/angles/projectiles is integer.

### Angles and trig

- **65536 units per circle**, int16 storage: heading @ +0x7e, pitch @ +0x80,
  roll @ +0x7c; wrap is implicit 16-bit truncation (heading accumulation at
  lines 183795-183798; no masking).
- Sine table at VA **0x61a590** (baked into `.data`): **512 × int16,
  amplitude 8192**. Verified byte-exact against `round(8192·sin(2πi/512))`
  for all 512 entries (max error 0) — the same table as TA's.
- `math_fixedpt_sin_mul` @ 0x005360bf (line 259863):
  `entry = table[((angle + 0x20) >> 6) & 0x3fe]` (byte offset), result =
  `(entry × scale + 0x1000) >> 13` via 64-bit product — identical rounding
  to TA. `math_fixedpt_cos_mul` @ 0x005360f3 (line 259878): bias +0x4020.
  A raw table-read variant exists (line 259828).
- Turn math: per-tick max turn = `turn_rate >> 3`, turn_rate = uint16 at
  unitdef+0x18e (ground) or float via `__ftol` (flying/naval); desired
  heading from `math_angle_between_points` (atan2→fixed, line 238169);
  delta clamped to ±(turn_rate >> 3); the velocity vector is then rotated by
  the clamped delta — via the x87 rotation of inventory item 4.

### Slope-speed scaling — `game_unit_update_velocity` @ 0x004d95f0 (line 183606), full math

(asm 0x4d9a2d-0x4d9abc)

1. `speed += accel; if (speed < 0) speed = 0` (motion+0x20).
2. Max-speed source: ground = int32 at unit+0x12b (unaligned, current max);
   flying = `(def+0x172 × def+0x162) >> 16`; flag-0x1000 units =
   `(def+0x16e × def+0x162) >> 16`. def+0x162 = base max speed, 16.16
   world-units/tick.
3. Gait scale by motion flags & 0x700: 0x100 → × 0xaac0 >> 16 (≈ 2/3);
   0x200 → × 0x553f >> 16 (≈ 1/3) (lines 183663-183678).
4. Formation-leader speed matching (lines 183679-183778).
5. **Slope**: `idx = ((int16)unit[0x80]) >> 11` (arithmetic shift of pitch),
   clamp [−5, +5]; `factor = int32 table @ 0x615bcc[idx]` — decoded from
   `data.bin`, idx −5..+5: **{25, 55, 70, 85, 100, 100, 75, 50, 25, 20,
   15}** percent (same values as TA; asymmetric — downhill ≥ uphill).
6. `cap = ((int)((factor << 16) × 0.01) × maxspeed) >> 16` — one float
   multiply by 0.01 (double @ 0x5eb790) with `__ftol` truncation
   (asm 0x4d9a4d-0x4d9a70). `speed = min(speed, cap)`.
7. `vel = (−sin_mul(heading, speed), 0, −cos_mul(heading, speed))` into
   motion+0x8/+0xc/+0x10 (lines 183795-183800). Same sign convention as TA:
   heading 0 faces −z, x negated.

### Health / damage / build progress

- **HP = signed int16 at unit+0x10c; max HP = 16-bit at unitdef+0x1be.**
  Combat damage is pure 16-bit integer: `hp −= amount(u16)`
  (`game_unit_process_weapon_hit` @ 0x0051a240, line 237581); heal kind
  0x0c clamps at max; kinds 0x0e/0x0f instant kill; kind 0x04 paralyze;
  death when `hp < 1` (line 237588). No rounding anywhere.
- **Build progress = float at unit+0x108, semantics "fraction REMAINING"**:
  0.0 = complete (gates production/auras, line 239721), 1.0 = nothing
  built. `game_unit_apply_damage` @ 0x00429af0 (line 32169) is the
  **build/reclaim applicator** (not combat): positive work × the player's
  mana-availability ratio `pool[2]` (line 32193), × def+0x216 (progress per
  work) and def+0x20e (mana per work) (lines 32200-32201); mana-short work
  scales both by `pool[0]/cost` (lines 32209-32216); progress-remaining
  decreases, mana deducts (32218-32220); at ≤ 0: remaining = 0, hp set to
  def+0x1be (32227-32228). Negative work = reclaim: remaining rises toward
  1.0 with mana refunded (32232-32247); at ≥ 1.0 the unit is removed.
  Display HP during build refreshes via `__ftol` truncation. Real damage to
  an under-construction unit recomputes the fraction in float:
  `unit+0x108 = 1.0f − hp/maxHP` (lines 237582-237586).
- HP% cache every 30 ticks: `unit+0x110 = clamp(hp·100/maxHP, 0, 100)`
  (64-bit divide, lines 240125-240137).

### Resources — Mana

- Per-player pool = float array (pointer at slot+0x10c): `pool[0]` current
  mana; `pool[1]` capacity (recomputed each tick from unit sums, min 1.0f,
  lines 239833-239838); `pool[2]` demand-throttle ratio =
  `min(pool[0] / (demand × (1/30)), 1.0)` (lines 239839-239845); `pool[3]`
  accumulator; `pool+0x18` **double** lifetime-produced accumulator (line
  239830); `pool[4]` planned-spend accumulator (line 32204); `pool[5]`
  overflow gate.
- Tick math: `pool[0] += income_per_sec × 0.0333333` per sim tick (double @
  0x5eb780) — float accumulation, hard-coded 30 Hz.
- Spend helpers: `math_float_try_consume` @ 0x004010d0 (line 62) — float
  compare/subtract; `math_float_add_clamped` @ 0x00401100 (line 83).
- Allied overflow sharing every 30 ticks (§2.1).
- Mogrium (the vestigial second resource known from prior work): its
  accumulators were **not** re-located in this pass — the tick-path pool
  walked above is single-resource. Declared UNKNOWN (§6, TAK-3).

### Deliberate wrap/truncation inventory

- Headings: implicit int16 wrap (lines 183795, 191722).
- Trig index: `& 0x3fe` byte-offset mask wraps the table.
- `__ftol` truncation-toward-zero at: slope factor × 0.01 (asm 0x4d9a63),
  HP display during build (line 32222), flyer turn-rate floats (191729),
  spread trajectory (249853). MSVC `__ftol` sets the FPU to truncation —
  deterministic.
- Wire positions quantize to whole world units (high 16 bits only,
  lines 240650-240652) — remote snap positions lose the fraction.
- Sim frame counter: uint32, no wrap guard.
- Projectile lifetime: `expiry = now + (range + 0x100000)/speed` integer
  division (line 250556), or fixed ttl (line 250560).

## 2.3 RNG

### Generators

1. **Sim RNG — `math_rand_range(range)` @ 0x00535cc0 (lines 259599-259613)**,
   global state `g_rand_seed`:
   - `range < 2` returns 0 **without advancing state**.
   - `state = state·0x41A7 + (state/0x1F31D)·(−0x7FFFFFFF)`; if
     `(int32)state < 1` add 0x7FFFFFFF; `return state % range`.
   - 0x41A7 = 16807, 0x1F31D = 127773 — textbook Schrage for
     `state = 16807·state mod (2³¹−1)`: **Park–Miller MINSTD, identical to
     TA's generator** including the bound<2 no-advance quirk.
   - Seeding: `math_rand_seed` @ 0x00535d30 (line 259620):
     `g_rand_seed = (seed ^ 0x66E29572) | 1` — the same transform as TA.
2. **CRT `_rand` @ 0x005d4444 (lines 417295-417305)**: MSVC classic
   `state = state·0x343FD + 0x269EC3; return (state >> 16) & 0x7FFF`
   (per-thread state; `crt_srand` @ 0x005d4437).
3. **Pointer-state LCG — `math_lcg_rand(uint*)` @ 0x00446430 (line 59106)**:
   the same 16807 multiplier with caller-owned state; used for terrain-mesh
   subdivision noise (`render_terrain_subdivide` @ 0x004464b0) —
   render-side. A float-scaling variant `math_lcg_rand_scale` @ 0x0052f780
   (line 253773) multiplies by 1/2³¹.

### Seeding — complete call-site list for `math_rand_seed` (grep-verified)

- Map load (`game_load_worker` @ 0x00527060, lines 247481-247482):
  `seed = QPC.High + QPC.Low`; CRT seeded from local time (247483-247484).
  **Local, per-machine — no seed ever crosses the network** (all seed sites
  are enumerated here; nothing reads a seed from a packet).
- Autostop/benchmark mode: both RNGs forced to **0x4D2 (1234)** at WinMain,
  at map load, per render frame, and per sim tick (lines 246820, 247354,
  247487, 256650) — a fully deterministic benchmark mode exists in the
  shipping binary.
- Lobby/metagame UI stream: 0xD431 (line 89949).

### Call-site inventory

Sim-affecting **MINSTD** callers (order within a tick follows §2.1):

- Unit stat variance at creation: `game_unit_randomize_attack_stat`
  @ 0x0040c240 (line 8516), `..._defence_stat` @ 0x0040c3c0,
  `..._move_stat` @ 0x0040c490.
- AI target choice: `game_ai_select_and_order_attack` @ 0x0040bc20 (lines
  8246, 8344).
- Spawn cell selection: `game_find_random_spawn_cell` @ 0x00411200
  (line 12263).
- Projectile burst ttl jitter (weapon+0xaa) and **aim spread** (weapon+0xa8;
  spread added to proj bearing +0x36, velocity rebuilt via table sin/cos):
  `game_projectile_pool_tick` lines 250563-250576.

Sim-affecting **CRT `_rand`** callers (CRT rand is inside TA:K sim logic):

- Weapon trajectory scatter: `game_weapon_fire_at_target` @ 0x0052a330
  (lines 249854-249855): `jitter = rand() × (2·range) / 0x8000`.
- Homing/hit-probability rolls: `game_projectile_check_hit_chance`
  @ 0x0052df00 (line 252699), `game_projectile_acquire_target_cb`
  @ 0x0052da10 (line 252485).
- AI wander: `game_ai_wander_idle_tick` @ 0x0052f360 (lines 253630-253648).
- Wind scheduling: `cmd_set_wind` @ 0x00428b10 (lines 31453-31463): next
  change at `frame + (rand·6/0x8000 + 3)·30` or `(rand·10/0x8000 + 5)·30`
  ticks; wind globals at slot_table +0x19f6c (speed) / +0x19f70 (16-bit
  angle); the change flag +0x19f72 triggers the unit script `WindChange` on
  def-flag-0x80000000 units (`game_unit_check_wind_change` @ 0x004d4520,
  lines 179081-179085).

Cosmetic-only: particle emitters (`particle_emitter_spawn_random`
@ 0x004f1430), effect variants (`game_effect_spawn_random` @ 0x005039c0),
sound picks, terrain mesh noise.

**Spec consequence:** the fire path interleaves the two generators (MINSTD
for spread, CRT for hit rolls) — a faithful re-implementation must model
both streams and their interleaving. As with TA, safety in the original
comes from distributed authority, not determinism.

## 2.4 Unit iteration order and object ids

### Units — one pool, per-player contiguous partitions

`game_init_unit_pool` @ 0x00511570 (lines 229809-229897):

- `max_per_player` (int16 at slot_table+0x14e7c) from config
  (`*(g_player_list+8)+0xc`); **pool total = max_per_player × 10 + 1**
  (slot 0 reserved as id 0 = "none", owner byte 0xff, line 229874).
- Single allocation ("UNIT_MEMORY"), **stride 0x138 (312) bytes**; base
  pointer +0x14e84, last-unit pointer +0x14e88.
- **Unit id = uint16 at unit+2 = absolute pool index, assigned once at init,
  never reassigned** (line 229856). Id→pointer is O(1):
  `pool_base + id × 0x138` with bounds/active checks (lines 237513-237516).
  No generation/salt bits — a died-and-respawned slot reuses the same id;
  the wire's stale-id protection is the unit-type-id check (line 240811).
- Partitions: the 10 slots are sorted by `game_unit_slot_compare` (insertion
  sort, line 229871; comparator key not read — §6 TAK-4), then slot *i*
  gets units `[max·i + 1, max·(i+1)]`, begin/end pointers at slot+0x74/+0x78,
  first/last ids at slot+0x7c/+0x7e (lines 229876-229884).
- **Iteration order everywhere: player slots 0..9 ascending (0x2404..0x2ea4,
  stride 0x110), then ascending address (= ascending id) within the
  partition** (e.g. lines 239852-239896, 238516-238569, 240826-240838).
  Index-ordered arrays, not insertion-ordered lists.
- Spawn takes the first inactive slot (flag 0x1000000 at unit+0x130) in the
  owner's partition — lowest-id-first, so early slots get precedence in
  target scans.

### Projectiles

`game_init_weapon_array` @ 0x0052b350 (line 250141): one "WEAPON_ARRAY"
allocation of 66000 bytes, **stride 0xdc (220) → 300 slots**; live count in
`g_entity_pool_count`; allocation appends at index = count
(`game_alloc_entity_slot` @ 0x00529a90, line 249376). Tick order: ascending
0..count−1 (lines 250518-250585); **the loop bound re-reads the live count,
so projectiles spawned during the tick are processed the same tick**.
`game_compact_weapon_array` after the loop (line 250587) — projectile indices
are not stable ids.

### Features / effects / target scan

- Map features live in tile cells: cell+8 = feature type index (sentinels
  0xfffa..0xffff; 0xfffe = extension cell pointing at the anchor, lines
  126124-126127); type records stride 0x140 at +0x19edc; per-feature damage
  accumulates in cell+10 vs max at type+0x126 (lines 126154-126162).
- Effects: pointer array at +0x175a4, ticked in **reverse index order**
  (line 25460); a second list via `game_effect_list_update` each tick.
- Target acquisition (`game_update_unit_targets_all_players` @ 0x0051b890,
  line 238436): players 0..9, units ascending, candidates bucketed into 30
  per-squad-type buckets — **spawn order (pool position) is sim-visible**
  through target-selection precedence.

## 2.5 Worked example (one tick, actual code math)

Setup: ground unit, Normal speed (10). heading +0x7e = 0x2000 (45°), pitch
+0x80 = 0x0800, current max speed +0x12b = 0x28000 (2.5 wu/tick), motion
speed accumulator = 0x1E000 after accel, x (+0x68) = 0x00A00000 (160.0),
footprint w (+0x78) = 2, gait flags & 0x700 = 0.

Tick budget: elapsed = 2 scaled units (2/30 s); rate = 10 × 0.1 = 1.0;
ticks_f = 2·1.0 + 0.0 → rint = **2 sim ticks**, remainder 0.0.

`game_unit_update_velocity` for one tick:

1. Slope index: 0x0800 >> 11 = 1. Table @ 0x615bcc[+1] = **75**.
2. Factor fixed: `(75 << 16) × 0.01 = 49152.0` → `__ftol` → 49152 (= 0.75
   in 16.16, exact here).
3. Cap: `(49152 × 0x28000) >> 16 = 0x1E000` (= 2.5 × 0.75 = 1.875 exactly).
4. Speed: min(speed, cap) → 0x1E000.
5. Sine: byte offset ((0x2000 + 0x20) >> 6) & 0x3fe = 128 → entry 64 = 5793.
   Cosine: ((0x2000 + 0x4020) >> 6) & 0x3fe = 384 → entry 192 = 5793.
6. `vel_x = −((5793 × 0x1E000 + 0x1000) >> 13)`
   = −((711,843,840 + 4,096) >> 13) = **−86,895** (= −1.3259124… wu/tick);
   `vel_y = 0`; `vel_z = −86,895`.

`game_unit_update_move_position`: `x' = 0x00A00000 − 86,895 = 0x009EAC91` =
**158.6740875…** wu. Tile: `(0x009EAC91 − 2·0x80000 + 0x80000) >> 20 =
0x009E2C91 >> 20 = 9`.

Turn step (`unit_motion_update_tick`): def turn rate +0x18e = 384 → per-tick
clamp 384 >> 3 = **48** angle units (0.2637°/tick; 7.91°/s at 30 Hz); a
desired delta of +300 clamps to +48, and the velocity vector rotates by the
clamped delta via x87 sin/cos rounded back to int32.

Economy the same tick: a producer with def+0x20a = 24 mana/s adds
`24 × 0.0333333 = 0.79999992` (float) to `pool[0]`.

---

# 3. Cross-engine substrate summary

| Property | TA (TotalA.exe 3.1c) | TA:K (KINGDOMS.icd) |
|---|---|---|
| Nominal sim rate | 30 Hz (`time_set_tick_rate(0x1e)`; GetTickCount-derived) | 30 Hz (`game_set_time_scale(0x1e)`; QPC-derived scaled clock) |
| Speed setting | ×speed/10, clamp [1,20] → 3–60 Hz; MP-broadcast (0x119) | ×speed/10, range [0,20] (0 = pause) → 0–60 Hz; local |
| Catch-up clamp | 5 ticks/render; 10-down/100-up auto-speed hysteresis | identical |
| Frame counter | uint32 GameTime @ g_sim_base+0x38a47 | uint32 @ slot_table+0x19f44 |
| Positions | int32 16.16, 1.0 = 1 elmo; cell = 16 elmos (>>0x14, ±0x80000) | int32 16.16, 1.0 = 1 wu; tile = 16 wu (>>20, ±0x80000) |
| Angles | int16, 65536/circle, natural wrap | identical |
| Sine table | 512 × int16, amp 8192, @ 0x0051b3e0 | same values @ 0x61a590 (byte-exact vs round(8192·sin)) |
| Trig multiply | ((angle+0x20)>>6)&0x3fe index; (e·s+0x1000)>>13 | identical formulas |
| atan2 | x87 fpatan × 10430.37835047, round-to-nearest | `math_angle_between_points` (atan2→fixed; internals not fully pinned) |
| Slope table | {25,55,70,85,100,100,75,50,25,20,15} @ 0x512961 (int8) | same values @ 0x615bcc (int32); pitch>>11, clamp ±5 |
| HP | int16 (unit+0x108); u16 damage; armor (dmg×mod)>>16 | int16 (unit+0x10c); u16 damage; no armor multiply in hit path |
| Build progress | (not part of this spec's TA pass) | float "fraction remaining" @ unit+0x108 |
| Economy | float32 x87 (metal+energy) | float32 x87 (mana), income × 1/30 per tick hard-coded |
| Sim RNG | MINSTD (16807/Schrage), seed = (QPC ^ 0x66E29572) \| 1 | identical algorithm and seed transform |
| 2nd RNG | MSVC CRT LCG (0x343FD/0x269EC3), sim-relevant leaks | identical, deeper sim use (hit rolls, scatter, wind) |
| Unit pool | limit×10+1 slots, stride 0x118, id = index, lowest-free reuse | limit×10+1 slots, stride 0x138, id = index @ unit+2, same reuse |
| Iteration | players 0→9, unit ids ascending per partition | identical |
| Projectiles | 300 × 0x6b pool, append + compact, unstable order | 300 × 0xdc pool, same discipline; same-tick processing of spawns |
| Net model | ownership replication; 0x2C per tick + rotating resync; dead reckoning of remote units | same 0x2C scheme (bitstream); remote units advanced on packet arrival |
| Deterministic benchmark mode | none found | autostop mode: both RNGs reseeded 0x4D2 per tick |

---

# 4. kbot sandbox sim — current substrate (for the delta)

Pinned from source (read-only):

- **Tick**: 40 Hz, 25 ms (`sim/step.go:9-14`); `dtSec = 0.025` in Q16.16
  (truncates to 1638/65536 = 0.024993896…, `step.go:17`) — per-tick formulas
  multiply rates by dtSec rather than using per-tick units.
- **Step order** (`World.Step`, `step.go:31-96`): tick++/simMs; reset drain
  rates; A* budget = 8/tick; COB runtime `Tick(simMs)`; pass 1 over units in
  `w.order` (drain script effects, corpse decisions, publish HEALTH port);
  pass 2 per unit: `stepSelfDestruct → stepTransport → stepBuilder →
  stepStance → stepAttack → stepMovement → stepWeapons`; then `pinCargo →
  stepYards → stepCollisions → stepProjectiles → stepEconomy →
  stepBuildDecay`.
- **Numbers**: Q16.16 stored in **int64** (`fixed/fixed.go:14-18`);
  `Mul = (a×b)>>16` (arithmetic shift), `Div = (a<<16)/b` (truncate toward
  zero); Newton integer sqrt. No width-16/32 wrap anywhere; positions,
  velocities, health, resources all share the one Fixed type.
- **Angles**: int32 TA-angle, 65536/circle (`fixed/trig.go:6-10`); sin/cos
  via **16-iteration CORDIC** in Q16.16 (`trig.go:49-92`), atan2 via CORDIC
  (`trig.go:99-130`) — not table-based.
- **RNG**: **Mulberry32** (uint32 state, increment 0x6D2B79F5; zero seed →
  0x9E3779B9) with modulo `Range` and `Fork` for stream splitting
  (`rng/rng.go`).
- **Iteration/ids**: units iterated in an insertion-order slice `w.order`
  (`sim/world.go:294`); ids from a monotonically increasing uint32 starting
  at 1, **never reused** (`world.go:817-847`); removal splices the order
  slice.
- **Session**: orders applied at tick start in submission order, then one
  `World.Step` (`session/session.go:74-92`).
- **Determinism model**: full deterministic lockstep (identical seed +
  order stream ⇒ bit-identical worlds on native and wasm), which neither
  original engine has.

# 5. DELTA appendix — kbot today vs the real engines

Migration classes: **compatible** (no change), **width-enforce** (same
formula, must clamp/wrap to engine widths), **reorder** (same pieces, engine
order differs), **replace** (different algorithm/representation).

| # | Dimension | kbot today | TA | TA:K | Class / migration note |
|---|---|---|---|---|---|
| 1 | Tick rate | 40 Hz fixed (25 ms); replay wire truth arrives on a ~30 Hz axis (hybrid) | 30 Hz nominal × speed/10 (3–60 Hz), ≤5/render | identical (0 pauses) | **replace**: TickHz 40 → 30. Model game speed as tick *cadence* only — per-tick math is speed-invariant in both engines. Kill the 40×30 hybrid: one 30 Hz axis. |
| 2 | dt semantics | rates in units/sec, × dtSec (0.025 Q16.16, itself truncated) each tick | all sim rates pre-scaled to per-tick units at FBI/TDF load (×65536, ×65536/30, ×30…) | same (def fields are per-tick 16.16; economy × 1/30 double) | **replace**: move the ÷30 into asset-load conversion with the engines' exact constants and `__ftol` truncation; drop dtSec from the tick loop. |
| 3 | Fixed width | Q16.16 in int64, never wraps | positions/velocities int32 16.16; products via int64 then >>16 | identical | **width-enforce**: after every add/mul, truncate storage to int32. Intermediates in int64 match the engines' 64-bit multiply (`vec3_scale_fixed16` / `imul+shrd`). |
| 4 | Angle storage | int32 TA-angle, explicit Normalize/ShortestArc | int16, natural overflow wrap | int16 | **width-enforce**: store headings/pitch/roll as int16 and let two's-complement wrap replace NormalizeAngle. |
| 5 | sin/cos | CORDIC 16-iter, Q16.16 output | 512-entry int16 table (amp 8192), index ((a+0x20)>>6)&0x3fe, output (e·s+0x1000)>>13 | identical table + formulas | **replace**: adopt the table + exact index/product rounding. The table is generatable (round(8192·sin(2πi/512)) verified byte-exact in TA:K, matches TA's dump) — no need to embed binary blobs. CORDIC results differ in low bits; unusable for fidelity. |
| 6 | atan2 | CORDIC integer atan2 | x87 fpatan × 10430.37835047, fistp round-to-nearest | atan2→fixed helper (internals unpinned, likely same) | **replace + Phase-2 verify**: bearing quantization must match the engines'. Requires either a software fpatan replica validated exhaustively over the int-delta input domain, or an empirically harvested table. UNKNOWN-linked (§6 TA-6/TAK-7). |
| 7 | RNG | Mulberry32, Fork() streams, modulo range | MINSTD (16807 Schrage) single global + CRT LCG stream; bound<2 no-advance; modulo reduction | identical MINSTD + CRT (deeper sim use) + pointer-state LCG (render) | **replace**: implement MINSTD with the no-advance quirk and seed transform `(seed ^ 0x66E29572) \| 1`, plus the CRT stream (0x343FD/0x269EC3, >>16 & 0x7FFF). Fork() has no engine equivalent — remove from sim paths; call-site *order* becomes part of every downstream spec. |
| 8 | Step order | scripts → per-unit (selfd/transport/build/stance/attack/move/weapons) → yards → collisions → projectiles → economy → decay | net → units (wind-script, weapons, COB×8, orders, movement) → projectiles → debris → players (AI/LOS/econ) → features → wind → meteors | net → target-acq → unit block (snapshot, economy, per-unit script/orders/movement) → projectiles → effects → players | **reorder**: per-engine step tables above are normative. Biggest inversions vs kbot: engines run weapons *before* movement within a unit, economy *inside/after* the unit pass (TA:K: before per-unit movement in the same function), and target acquisition as a distinct pre-pass (TA:K). |
| 9 | Unit iteration | insertion-order slice | player 0→9, slot-index ascending in per-player contiguous partitions | identical | **replace**: partitioned pool iteration. Ordering is sim-visible via target scans and pushbacks in both engines. |
| 10 | Unit ids | monotonic uint32, never reused | id = pool slot index, lowest-free-slot immediate reuse, no generation bits | identical (uint16 @ unit+2) | **replace**: fixed pool of limit×10+1, id = index, first-free allocation. Affects wire formats and target references downstream. |
| 11 | Health | Q16.16 Fixed | int16 HP, u16 damage, (dmg×mod)>>16 armor, integer stun math | int16 HP, u16 damage, float build fraction | **width-enforce**: int16 HP with the engines' exact integer damage pipelines. TA:K build fraction must be float32 (see 12). |
| 12 | Resources | Q16.16, clamp [0,cap], infinite-pool drains | float32 x87, per-tick accumulation | float32 x87, income × (1/30) double, demand-throttle ratio | **replace**: bit-fidelity requires float32 accumulation in the economy (IEEE single ops are deterministic across Go targets if kept scalar and unfused; validate wasm/native equality in Phase 2). Alternative — fixed-point emulation — cannot reproduce float rounding drift over thousands of ticks. |
| 13 | Floats in sim core | none (float only at asset boundary) | fpatan (bearings), _hypot (move distances), air-unit speed floats, econ | fsin/fcos velocity rotation, flyer speeds/turn rates, ×0.01 slope factor, build fraction, econ | **replace**: the engines' float islands must be replicated as deterministic soft-float or exhaustively-validated integer equivalents; these are the highest-risk fidelity items. |
| 14 | Projectiles | slice, stable until removal, detonate in walk order | 300-slot pool, append + post-tick compaction, unstable order; first move same tick as spawn, gravity applied post-move | same + live-count loop bound (same-tick processing of mid-tick spawns) | **replace**: adopt pool + compaction semantics; ordering after deaths is sim-visible (AoE application order). |
| 15 | Determinism model | deterministic lockstep, world hash | ownership replication + dead reckoning; per-machine RNG | distributed authority; remote units advanced on packet arrival | **compatible as a goal, not a port**: neither engine is lockstep. The sandbox keeps its lockstep architecture; fidelity = reproducing one machine's arithmetic exactly, and the wire specs (0x2C et al.) define the authority boundaries to emulate. |
| 16 | Script cadence | COB runtime ticked once per 25 ms with ms clock | 8 COB thread slots run inside each unit's post-think, per tick | script VM stepped per unit per tick (`script_context_step_all(1)`) | **reorder**: script execution is per-unit inside the unit phase, not a global pre-pass; thread-slot order (TA: 8 slots in order) is normative. |

# 6. UNKNOWN register

Each entry: what blocked it + the Phase-2 experiment that settles it.

**TA**

- **TA-1 — player+0x73 values 1 vs 2**: usage proves {1,2} = locally
  simulated, 3 = remote; which of 1/2 is human vs AI is unpinned.
  *Experiment*: instrument a 1-human + 1-AI skirmish; dump both bytes.
- **TA-2 — full field-by-field 0x2C movement record layout**: written via a
  per-class vtable serialize (recomp.c:73084); base block is the 0x23-byte
  layout of `unit_move_state_serialize` @ 0x0042d40e. *Experiment*: diff
  captured 0x2C payloads against that layout per unit class.
- **TA-3 — `_hypot` identification**: CRT helper @ 0x004f854f is annotated
  `pow`; its core computes an overflow-scaled Euclidean norm. Residual risk
  low. *Experiment*: harness-call with (3.0, 4.0), expect 5.0.
- **TA-4 — perPlayerLimit ceiling** (+0x37ee6; 250 vs 500): setting source
  not traced. *Experiment*: read the global live at several lobby unit-limit
  settings.
- **TA-5 — order-executor internals**: `unit_order_process_tick`
  @ 0x0042bbb1 dispatches ~40 `order_*_exec` functions
  (0x00401000-0x0040f000); inventoried for RNG only. Follow-up pass —
  belongs to the locomotion/orders spec.
- **TA-6 — exact fpatan bit behaviour**: bearings depend on x87 fpatan
  rounding; the recompile can't prove bit-exactness of a reimplementation.
  *Experiment*: exhaustive (or dense-grid) capture of
  `render3d_fixed_atan2(dz, dx)` outputs over int16-relevant deltas on real
  hardware; validate any replica against the capture.

**TA:K**

- **TAK-1 — dispatch above `game_tick_ingame`**: reached through an
  active-screen vtable; not traced. *Experiment*: breakpoint 0x00528680,
  walk the return stack once.
- **TAK-2 — the 55.6/s recording index axis** (§2.1): no 55.6 Hz timer
  exists; candidates are both-direction message counting (≈60/s nominal) or
  render frames. *Experiment*: fresh 1v1 capture; count 0x2C messages per
  direction per second (expect 3×speed each way) and diff the embedded
  32-bit tick fields (expect +1 per message at steady state); compare with
  the recording index.
- **TAK-3 — Mogrium accumulators**: the tick-path pool is single-resource;
  the known vestigial second-resource metering was not re-located.
  *Experiment*: grep for a second produced/wasted/stored triple bound to a
  slot offset ≠ 0x10c, or diff the savegame serializer for two resource
  records.
- **TAK-4 — `game_unit_slot_compare` sort key** (line 229871): affects which
  physical partition each player receives (cross-machine agreement), not
  within-player order. *Close by reading the comparator.*
- **TAK-5 — `event_queue_tick` @ 0x00502930 internals**: characterized only
  by tick-order position.
- **TAK-6 — "severe lag" flag bit2 consumers**: setter pinned
  (line 246764); reader not located.
- **TAK-7 — `math_angle_between_points` internals** (line 238169): the
  atan2→TA-angle conversion used for desired headings was anchored but not
  decomposed to instruction level; float involvement suspected (as in TA).
  *Experiment*: same capture/validation approach as TA-6.

**kbot-side open question**

- **K-1 — float32 determinism across Go native/wasm for the economy port
  (delta row 12)**: Go scalar float32 ops are IEEE-defined and unfused, but
  this must be proven on both targets before the economy migration.
  *Experiment*: property test streaming identical op sequences on amd64,
  arm64 and wasm; compare bit patterns.
