# Combat Specification — TA & TA:Kingdoms

Phase 1C of the KBot Sandbox lockstep-fidelity program. This document pins the
ground-truth combat model of both engines — target acquisition, vision/LOS,
the aiming/firing cycle, projectile flight, impact/damage, melee, and death —
from the annotated decompiles, so the sandbox simulation can be made tick-exact
against the real games.

Sources of truth, in order of authority:

1. **TA decompile** — `TABoneyards-Recompile/totala/recomp/src/recomp.c`
   (byte-identical recompile of TotalA.exe 3.1c), cross-checked against the
   labeled asm `totala/asm/TotalA.labeled.intel.s` and constants read from
   `totala/pe/TotalA.original.exe`. The C decompile **silently drops some x87
   instructions**; where that happened (notably `weapon_compute_damage`'s third
   float parameter, §5.1) the asm is authoritative.
2. **TA:K decompile** — `Kingdoms-Recompile/icd/recomp/recomp.labeled.c`
   (KINGDOMS.icd, 444,009 lines).
3. **Game data** — TDF/FBI/COB from the flattened installs
   (`game-assets/.../total-annihilation-31c-gog-flattened`,
   `game-assets/.../ta-kingdoms-30bb-gog-flattened`), COB decompiled with kbot.
4. Community docs (TADesign et al.) only where the decompile is silent, and
   marked as such.

Anchor notation: `(rc:NNNNN fn)` = line in TA `recomp.c` with function name;
`(rk:NNNNNN fn @0xVA)` = line in TA:K `recomp.labeled.c`; `(asm 0xVA)` = TA
labeled asm virtual address. Substrate facts (tick structure, RNG, fixed
point) are specified in the sibling `substrate.md`; the essentials are restated
inline so this document stands alone. UNKNOWNs are explicit, cross-referenced
`[U#]`, and collected in §12 with proposed experiments.

**Annotation-name warning.** Several function names in both recompiles are
semantically wrong or swapped. This document describes behavior by *flag bit
and verified semantics*, not by annotation name. Verified TA mislabels:
`proj_launch_ballistic` launches lineofsight/selfprop weapons,
`proj_launch_laser_beam` launches ballistic (gravity-arc) weapons,
`proj_launch_drop_bomb` is the vlaunch launcher, `proj_launch_emp_pulse` is
the dropped-bomb launcher (rc:81926/82032/81996/82107); `weapon_fire_burst`
is the turret fire handler (rc:82293); `proj_apply_explosion_impulse` is
firing recoil, not impact impulse (rc:80192); `order_guard_init_exec` at
rc:1064 is the paralyze order exec; `unit_set_construction_progress_flag`
(rc:3397) is splash-outcome feedback. TA:K: `weapon_pos_in_max_range` tests
*minrange*, `weapon_pos_in_min_range` tests *range* (rk:254385);
`weapon_trajectory_lookup` is the [DAMAGE] table lookup (rk:255336);
`game_trigger_unit_death_weapon` is the ProjectileSpawn 0x0B receiver
(rk:250110); `unit_get_vision_range` is the veteran mana-discount helper
(rk:236660).

---

## 0. Shared conventions and determinism model

| Fact | TA | TA:K |
|---|---|---|
| Sim tick | 30 Hz. Reload→COB ms conversion ×1000/30 (rc:82632 weapon_init_slots) | 30 Hz. Same ×1000/30 conversion (rk:250226 game_unit_set_max_reload_time @0x0052aae0); water damage on `tick % 30 == 0` (rk:240147) |
| Positions | int32 16.16 fixed, 65536 per world unit (wu); 16 wu per heightmap cell | same; 1 map tile = 16 wu (`>>4`), fog cell = 32 wu (`>>5`) (rk:249603, 251365) |
| Angles | int16 binary angle, 65536 = full circle; sin/cos via 512-entry ±8192 table, product `>>13` (rc:128066) | same convention; net messages carry only the **high byte** of aim angles, reconstructed `byte<<8` (rk:196446, 254362) |
| Unit record | stride 0x118 at `g_sim_base+0x14357`; HP = s16 at +0x108; maxdamage = u32 unitdef+0x1fa | stride 0x138; HP = s16 at +0x10c; maxdamage → unitdef+0x1be (rk:162310) |
| Weapon slots | 3 per unit, stride 0x1c at unit+0x04 | 3 per unit, stride 0x1c at unit+0x0c (rk:237673) |
| Weapon defs | stride 0x115, 256 entries at `g_sim_base+0x2cf3` (rc:82775) | variable records; behavior object ptr at weapondef+0x40 |
| Sim RNG | Park–Miller MINSTD LCG: `s = 0x41A7·s − (s/0x1F31D)·0x7FFFFFFF; if (int)s < 1 → s += 0x7FFFFFFF; return s % bound` (bound<2 → 0) (rc:127922 math_rand_bounded). Seeded once from QPC: `(hi + lo) ^ 0x66E29572 \| 1` (rc:127946, 78949) — **not synchronized across peers** | Identical MINSTD (`16807`, `127773`, same Schrage form, same `^0x66E29572 \| 1` seed transform) at rk:259599 math_rand_range @0x00535cc0 — plus MSVC CRT `_rand @0x005d4444` used for reload jitter, damage jitter, and instakill rolls |

**Determinism model — critical for the sandbox.** Neither engine resolves
combat by parallel deterministic simulation. Both are **owner-authoritative
with result replication**: the machine that owns the firing unit computes the
shot, the hit, and the damage, and broadcasts results; remote peers apply
packets and render cosmetic projectiles.

- TA: `proj_detonate` skips all damage application when the projectile owner's
  player record is remote type 3 (rc:80318); damage packets are re-broadcast
  only for remote-owned victims (asm 0x0045f22b); fire itself is replicated by
  a 36-byte type-0xd packet carrying muzzle pos, target pos, weapon id, slot,
  unit ids, bearing, pitch (rc:80154 net_send_weapon_fire_packet).
- TA:K: `game_kill_entity` applies damage only when the projectile owner slot
  is local (rk:249534); ProjectileSpawn 0x0B / WeaponHit 0x08 / UnitDeath 0x09
  replicate the results (§4.2.9, §5.2.4, §7.2).

Consequence: the engines' RNG use in combat (spray, accuracy, reload jitter)
does not need to be reproducible across machines, and it is not. A lockstep
sandbox must instead draw every combat random from the **shared deterministic
sim RNG** and define a canonical evaluation order. The formulas below are the
per-machine math to reproduce; the RNG *source* is a sandbox design decision,
flagged wherever randomness enters.

---

## 1. Target acquisition

### 1.1 TA

**Cadence.** Auto-acquisition is a per-player round-robin, not per-unit
timers. Each sim tick, per player, `unit_tick_weapon_autofire` (rc:4507
@0x00406a4a) advances a cursor over the player's unit-array segment and
processes `(U / 30) + 1` slots, where `U` = the per-player unit limit (u16 at
`g_sim_base+0x37ee6`). Net effect: every unit is considered for auto-targeting
**once per ~30 ticks (~1 s)**, staggered by array position. The candidate
pool itself is refreshed at most once per 30 ticks per player
(`player_refresh_scouting_state`, gate at rc:5602 player_state_tick), so
visibility data can be up to ~1 s stale.

**Unit gates** to search at all (rc:4484-4539 unit_try_issue_weapon_order and
caller): fire stance == fire-at-will (`(flags+0x110 & 0x300000) == 0x200000`),
type nonzero, fully built (build-fraction float unit+0x104 == 0.0), and
has-weapons flag (bit 31, mirrors unitdef+0x241 bit 16 = any of weapon1/2/3
resolved). Per-slot gates: slot flags bit1 (armed) + bit4 (enabled); weapons
flagged `dropped` (bombs) are never auto-targeted; `commandfire` (D-gun) only
for AI owners (rc:4536-4539).

**Search radius.** `unit_find_best_attack_target` (rc:5877 @0x00408684) takes
a flag: flag==0 → radius = FBI `sightdistance` (s16 unitdef+0x202); flag≠0 →
radius = weapon TDF `range` (weapondef+0xdc, default 0x7fff). Which flag value
routine auto-fire passes is not recoverable from the decompiled call frame
[U-TA1]. Distance tests are XZ-plane only, 64-bit squares of 16.16 deltas
shifted `>>32` (= squared whole-wu distance) (rc:5637).

**Candidate pool** (rebuilt ≤1/s per player, rc:5516
player_refresh_scouting_state):
- Primary list: enemy units passing `unit_is_in_los` (§2.1.5) and not carrying
  unit flag +0x111 bit 7 (writer untraced [U-TA2]).
- Secondary list: enemy units with the **radar-contact bit** (unit+0x111 bit 0;
  sonar = bit 1). This list is consulted **only if** the primary scan found
  nothing **and** the player owns an activated building with FBI
  `istargetingupgrade` (unitdef+0x241 bit 10) — the Targeting Facility
  shoot-radar-dots mechanic (rc:5650-5654, 5567).

**Selection rule** (rc:5913-5972). Loop caps at **50 candidates**; each
iteration removes a **uniformly random** element (`rand(count)`) from the
remaining pool and scores it `score = rand(d²)` where d² = XZ squared distance
— minimum score wins. Selection is therefore *stochastically nearest*
(expected score d²/2), not strictly nearest. Two buckets are tracked: targets
whose type index is set in the per-slot FBI
`wpri_/wsec_/wspe_badTargetCategory` bitmask (unitdef+0x231 + slot·4; bit test
`mask[type>>5] & 1<<(type&31)`) go to the "bad" bucket; the best good target
wins, best bad target only if no good one exists — **deprioritized, not
excluded**.

**Per-candidate validity** (rc:5929-5942): alive (+0x110 bit 28) and not
being captured (bit 14 clear); FBI `shootme` on the target type (unitdef+0x241
bit 15) unless the searcher is AI-controlled or a global mode flag
(`g_sim_base+0x37f30 & 4`, untraced [U-TA3]) is set; `kamikaze` searchers skip
the can-fire test, others must pass `proj_weapon_can_fire_at_unit` (below);
sight-radius searches (flag==0) also reject types in the searcher's
`noChaseCategory` mask (unitdef+0x23d); a paralyzer slot rejects targets that
are already paralyzed (target unit+0x10e bit 4).

**`proj_weapon_can_fire_at_unit`** (rc:80786 @0x0046b945), the medium/LOS/range
test: non-`waterweapon` requires both shooter and target above water
(`unitdef+0x170 height + posY_int > sealevel`); `toairweapon` requires the
target's medium field (unit+0x110 bits 0-1) == 2 (airborne); `ballistic`
weapons must pass the trajectory-clearance test `proj_weapon_los_check`
(internals untraced [U-TA4]). `waterweapon`: target must be a floater
(unitdef+0x241 bit 19) or submerged. Both paths end with the planar
`dx²+dz² ≤ range²` test — **range ignores altitude**.

**Stickiness** (rc:4540-4552). On each ~30-tick visit a slot holding a live
unit target *keeps it* unless the target became allied, is in that slot's
badTargetCategory, or (paralyzer) is now paralyzed. It never switches merely
because something closer appeared, and going out of range does not clear the
slot — the fire path simply produces no shot. If a re-search finds nothing,
the slot is cleared and COB `TargetCleared` fires (rc:72268).

**Retaliation is event-driven, not polled.** Every non-heal, non-drowning
damage packet calls `unit_update_auto_fire(attacker, victim)` (rc:72140 →
rc:3416 @0x0040568c). Victim gates: active team, has-weapon-or-kamikaze,
fully built, attacker is enemy. Two tiers:
1. **Auto attack order (chase)** — only if the victim is idle or its current
   order is interruptible; attacker not in noChaseCategory nor slot-0
   badTargetCategory; can-fire passes. The order factory (rc:31711) requires
   both standing orders nonzero: **maneuver** queues the attack *plus a move
   back to the pre-engagement position* (leash anchor stamped into the second
   order); **roam** queues an unbounded chase; **hold position** blocks tier 1
   entirely (rc:31719-31791).
2. **Turret-only return fire** — if fire stance ≠ hold-fire, each armed +
   enabled + non-commandfire slot that can fire at the attacker gets it as
   target, unless its current target is still valid (rc:3461-3486).

**Standing orders.** unit+0x110 bits 18-19 = move stance (0 hold position,
1 maneuver, 2 roam), bits 20-21 = fire stance (0 hold fire, 1 return fire,
2 fire at will). Seeded at spawn from FBI `standingmoveorder` /
`standingfireorder`, **both defaulting to 2** when absent (rc:23591, 69478).
Setting fire stance to 0 or 1 clears all armed slot targets (rc:1232-1252).
Guard/follow copies both stances from the guarded unit (rc:1194); new units
inherit both from their builder (rc:926).

**Attack-order leash.** The attack order aborts when 2-D distance from its
anchored position to the unit reaches the order's leash field (order+0x3e,
checked only if nonzero; source of the value untraced — FBI
`maneuverleashlength` (unitdef+0x214) was only observed feeding the UI ring)
[U-TA5]. While pursuing, it re-validates can-fire every 30 ticks
(rc:1492-1508).

**Interceptors** target projectiles instead of units: a slot with weapon flag
`interceptor` searches the live projectile array for an enemy projectile
flagged `targetable` whose *stored destination* lies within a ±`coverage`
(weapondef+0xe0) **square** of the unit and which no other projectile already
tracks (rc:82156 proj_find_untracked_target_in_range, 4479-4501).

**Front-arc check** (bombers/strafe runs only): target bearing vs unit heading
dot-product > 0, i.e. anywhere within ±0x4000 (±90°) of facing (rc:10737
weapon_target_in_front_arc); repeated failures (counter +0x2d past 0x59) break
the run into evade (rc:10554-10633).

### 1.2 TA:K

**Cadence is randomly paced, not fixed-period.** The idle/cease-fire re-scan
runs with probability 1/3 per evaluation (`math_rand_range(3)==0`, rk:654);
the per-player combat-AI pass re-evaluates candidates every
`3 + math_rand_range(7)` ticks (rk:~10798 game_unit_update_combat_ai
@0x0040f330), collecting candidates per slot via
`game_collect_nearby_entities_for_slot` (rk:~12611 @0x00411ae0) with the cheap
distance metric `math_approx_distance` (rk:~259716: ~`larger + smaller/4`).
The AI prefers anti-air-capable slots when air targets outnumber ground 3-5×
(sub-agent-sourced detail; directional, not byte-verified) [U-TAK1].

**Slot layout** (rk:237673-237880, 250441, 254145): +0 weapondef ptr; +4/+6
target unit id (with 0x8000 sentinel) or ground-target x/z s16; +8..+0x10
muzzle snapshot; +0x14 s16 reload countdown (ticks); +0x16/+0x18 desired
yaw/pitch (binary angle); +0x1a u16 flags: bits 0-1 slot index, bit 2
weapon-enabled, bit 3 aim-script-complete, bit 4 fire-ready, bits 5-7
aim-request countdown.

**Validation every use.** `game_weapon_slot_resolve_target` (rk:237790
@0x0051a9a0): the stored id must resolve to an active, non-dead entry or the
slot is cleared and COB `TargetCleared(slot)` fires. No distance re-check
here; range is re-tested in the fire path every tick (§3.2).

**Stances.** unit+0x130 bits 16-17 move stance, bits 18-19 fire stance
(rk:1308/1324 @0x00402600/@0x00402630); setting fire stance to 0 or 1
force-clears all slot targets (rk:1326-1339). TDF `standingunitorder` /
`standingmoveorder` / `standingfireorder` → unitdef+0x260 bits 4-5 / 0-1 /
2-3 (rk:162321-162330).

**Weapon switching** (multi-weapon units, unitdef+0x260 & 0x10000): active
slot = unit+0x130 >> 30; switching clears the old slot's target, loads
`switchreloadtime` (weapondef+0x9e) into the new slot's reload counter, and
fires COB `SwitchWeapon(slot)` (rk:237763 @0x0051a8b0). After each shot, if
mana can't cover the current slot's next shot, the engine steps down to a
cheaper slot (rk:250479-250484).

**Retaliation**: `game_unit_try_attack_target @0x00409a50` is invoked from
every damage application except environmental class 13 (rk:237548) —
unconditional return-fire plumbing.

---

## 2. Vision / LOS / radar

### 2.1 TA — full system (this is an entire missing sandbox subsystem)

#### 2.1.1 Grids

- LOS cell = **32 wu** (1 map tile), half the 16-wu plot-cell resolution
  (rc:67779 map_los_grid_init).
- World→cell mapping has an **isometric Z skew**: `col = x_wu >> 5`,
  `row = (z_wu − y_wu/2) >> 5` (rc:67502 los_unit_compute_grid_pos, 4156).
- Three parallel structures:
  1. **Explored bitmask** (`g_sim_base+0x14273`): u16 per cell, one bit per
     player slot; set-once, never cleared during play (rc:66956) — the
     permanent "mapped" layer.
  2. **Per-player live-LOS counter grid**: one byte per cell per player =
     reference count of sight sources covering the cell (add increments,
     remove decrements; rc:67331, 67131). With true-LOS off the grid is
     memset to 1 = everything visible (rc:66878).
  3. **Per-cell elevation pair** (max/min projected terrain height, 2 bytes,
     `g_sim_base+0x1428f`) used only by the elevation-LOS variant (rc:67779).
- Lobby option bits (`g_sim_base+0x14281`, from session byte +0x9c;
  rc:78995-79059): bit0 permanent mapping, bit1 true LOS, bit2 elevation
  ("ring") LOS, bit3 fog-render cache flag.

#### 2.1.2 Sight stamping

Per-unit stamp parameters: player, unit grid pos, **sightdistance**
(unitdef+0x202), eye height byte (unitdef+0x170), position with
`y = max(y, (waterlevel+1)<<16)` (rc:67593 wrapper). Eye height =
`clamp(unit_y_wu + unitdef+0x170, 0, 255)` (rc:67433).

- **Flat mode** (bit2 clear): a precomputed filled-circle sprite bank is
  indexed by `sightdistance/32 − 5` (clamped); every non-transparent pixel
  increments (add) / decrements (remove) the counter byte and sets the
  explored bit (rc:67494, 67376, 67021). Sight is a true rasterised circle,
  radius quantised to 32-wu steps.
- **Elevation mode** (bit2 set): a ring/ray table indexed by
  `sightdistance/32`; each ray is walked outward keeping a running
  maximum-slope pair; a cell is stamped only while
  `(cellMaxHeight − eye)·prevDist > prevHeightDiff·curDist` (integer
  cross-multiplied slope test, no division) (rc:66939-67008, 67335).
- **Re-stamp thresholds**, evaluated per unit per tick (rc:52353):
  elevation mode → cell changed or |Δeye| ≥ 6; flat mode → cell or frame
  index changed (rc:67443-67467).

#### 2.1.3 Death ghosts ("eyeballs")

When a locally-owned unit dies, a ghost sight source (max 20 records) is
dropped at its position with the unit's sightdistance/eye height and a
lifetime of **60 ticks (2 s)** (rc:69888 unit_process_death_msg, 67565
los_eyeball_add); expired records are unstamped each frame pass (rc:67247).

#### 2.1.4 Radar / sonar / jamming

Computed **only for the local player**, once per **30 ticks**
(rc:53431 sim_update_unit_radar_visibility @0x00448833; gate rc:52472).
Contact state lives in unit flags +0x110: bit8 radar/visual contact, bit9
sonar contact, bit10 "jammed" marker (consumer untraced [U-TA6]), bit11
cloak stance, bit12 proximity-decloak. Five passes in order:

1. **Baseline**: own + allied units (owner ally-table marks local slot AND
   owner session flag +0x97 & 0x40) get bits 8+9; enemies get 8/9/10 cleared
   (rc:53463).
2. **Mark**: each local, active, **activated** (unit+0x10e bit0 — radar must
   be on) unit with `radardistance` (unitdef+0x204) or `sonardistance`
   (+0x206) probes units within `max(radar, sonar)` wu. Threshold:
   radar² = `(radardistance + 2·y_wu)²` — **altitude bonus on the threshold
   only**, so effective radar range is capped by the iteration radius.
   Callback (rc:53584 unit_test_range_to_target): skips own units and any
   unitdef with `stealth` (unitdef+0x241 bit 8). Submerged target
   (`y ≤ waterlevel`) + dist² < sonar² → sonar bit; surface target
   (`modelMidHeight + y ≥ waterlevel`) + dist² < radar² → radar bit.
   **Cloaked-but-not-stealth units still get radar blips** — only the static
   unitdef stealth flag is tested, never the runtime cloak bit.
3. **Jamming**: every activated **non-local-player** unit (enemies *and*
   allies) with `radardistancejam` (unitdef+0x20a) clears bit8 / sets bit10
   on **everything** within its jam radius; `sonardistancejam` (+0x20c) does
   the same for bit9 (asm 0x448bf7/0x448c0d). No stealth/owner filter inside
   the circle — that is what hides a jammer's own army.
4. **Proximity decloak**: every cloak-capable unit (parse-derived flag
   `cloakcost > 0`, unitdef+0x245 bit 13) with an enemy inside
   `mincloakdistance` (unitdef+0x208) gets a **90-tick (3 s)** decloak hold
   (`unit+0xb0 = now + 0x5A`) and bit12 (rc:53525).
5. **Spotted-by-sight**: any alive, not-yet-flagged, **not-cloaked** unit
   whose bbox origin is in the local player's LOS grid gets the radar bit —
   running after jamming, so **direct vision defeats jamming** (rc:53542).

Fidelity landmine: the radar contact bits exist only for the *local* player's
view, yet the per-player radar-target list (§1.1) reads them. Combined with
owner-authoritative damage this works in the real game; a symmetric lockstep
sandbox must instead compute radar contact **per player**.

#### 2.1.5 Visibility for targeting — `unit_is_in_los` (rc:52698)

1. Own units: always visible.
2. **Cloaked units (unit+0x10e bit 2) are never in LOS for anyone.**
3. Submerged units (bbox-adjusted y < waterlevel) are visible only with the
   sonar-contact bit — a local-view bit leaking into a per-player query
   (engine quirk).
4. Otherwise up to 4 footprint corners are tested against the player's LOS
   counter grid (`byte != 0` at `(x>>5, (z−y/2)>>5)`); any hit → visible.
   With true LOS off, falls back to the explored bitmask.

Auto-targetability summary: fully visible → targetable; radar dot →
targetable only with an active Targeting Facility; cloaked or undetected →
not targetable.

#### 2.1.6 Cloak

TDF: `init_cloaked` → unitdef+0x241 bit 4 (stance pre-set at spawn);
`stealth` → bit 8; `cloakcost` float +0x1da; `cloakcostmoving` float +0x1de
(defaults to cloakcost); `mincloakdistance` s16 +0x208 (rc:23597-23620).
Stance flag = unit+0x110 bit 11 (CLOAK_ON/OFF orders); actual cloaked state =
unit+0x10e bit 2, toggled only via `unit_set_active_flags(unit, 4, on)`
(rc:72831).

Per 1-second economy cycle (rc:253-264, asm 0x40146e): the unit stays cloaked
iff stance set AND proximity bit clear AND `now ≥ unit+0xb0` (decloak-hold
timestamp) AND the energy drain succeeds, where cost = `cloakcostmoving` if
the unit's moving bits (+0x110 & 0xC) are set else `cloakcost`. Any failure
decloaks. Decloak-hold setters: firing a weapon → `now+600` (20 s, rc:81874);
repairing → `now+150` (5 s); building/assisting/reclaiming → `now+300`
(10 s); enemy within mincloakdistance → `now+90` (3 s). **Taking damage does
not decloak** (rc:72091-72170 has no cloak interaction).

#### 2.1.7 Allied vision

Live shared sight = the per-cycle contact-bit grant of §2.1.4 pass 1, not a
grid merge. The diplomacy "share map" checkbox OR-copies the **explored**
bitmask src→dst once, locally and via net message 0x16/3 on every machine
(rc:69187, 77066, 44017) — exploration history only. Defeated players in
watch mode get everything (rc:52586).

### 2.2 TA:K

- **"Line of Sight" lobby option** (checkbox rk:137126, stored per player at
  player+0x15): with the option **off**, sprite visibility tests the
  **explored fog bitmask** (u16 per 32-wu cell, one bit per player slot,
  `g_slot_table_base+0x19ef4`); with it **on**, a stricter per-cell live-LOS
  byte map (`map_data+0x88`, row stride +0x8c) is used (rk:251364-251379
  proj_draw; same dual test in the effects renderer rk:25372).
- `sightdistance` → unitdef+0x226; **`radardistance` is still parsed**
  (→ +0x228, rk:162316) and a radar UI image exists, but no radar detection
  layer feeds targeting — treat radar as **vestigial** in TA:K.
- Sight circles are stamped into the fog grid by the fog rebuild pass
  (rk:~166738 fog_rebuild_visibility_map @0x004c6540); on death a reveal
  entry persists **60 ticks** (rk:230708), mirroring TA's eyeballs.
- **Cloak**: runtime flag unit+0x130 & 0x200; StartCloaking/StopCloaking COB
  events from the cloak missions (rk:1292); cloak mana cost float at
  unitdef+0x19a drains per tick; `init_cloaked` spawns pre-cloaked. **No
  cloak test was found in target collection or
  `game_unit_can_attack_target`** — cloak may be renderer/fog-only for
  targeting purposes [U-TAK2].
- `truelos/circlos/permlos` tokens exist only in command-line/scenario token
  parsing; consumers not located — likely vestigial (rk:257133, 257494).

---

## 3. Aiming & firing cycle

### 3.1 TA

#### 3.1.1 Slot state machine

Slot layout (base unit+0x04, stride 0x1c; rc:82640, 82730, 82599): +0/+2
target (unit id + 0x8000 sentinel, or map X/Z cells); +0x04 embedded
COB-completion callback object; +0x08 **aim-returned-true latch**; +0x0c
weapondef ptr; +0x10 launch droop distance term (provenance unresolved
[U-TA7]); +0x14 u16 reload countdown (ticks); +0x16/+0x18 commanded
bearing/pitch; +0x1a stockpile count; +0x1b flags (bit0 aim issued, bit1
targeted/active, bits2-3 slot index, bit4 auto-target enabled).

Driver: `weapon_tick_all_slots` runs for every live unit **every tick**, all
3 slots, no stagger (rc:72739). States are flag bits + scalars:

| State | Encoding |
|---|---|
| Idle | bit1 = 0 (slot skipped entirely) |
| Targeted, not aimed | bit1=1, bit0=0 |
| Aim script running | bit0=1, latch=0 |
| Aimed, may fire | bit0=1, latch=1 |
| Reloading | reload counter > 0 (decremented once per tick **only while bit1 set**) |

Per-slot tick order (rc:82649-82724): (1) skip unless bit1; (2) decrement
reload; (3) resolve target position, failure → clear bit1; (4) aim step —
`turret` weapons compute angles and call the aim script, `vlaunch` issues a
zero-angle aim (only if non-stockpile or stock>0), all other classes issue
**no aim call**; (5) if reload == 0, run the fire gate chain (§3.1.4).

#### 3.1.2 COB interface

- Aim: `AimPrimary/Secondary/Tertiary(heading, pitch)` — heading =
  `atan2(dx, dz) − unit_heading` (body-relative), pitch = absolute elevation,
  both int16 binary angles pushed raw onto the COB thread stack (rc:82730,
  116779). atan2 scale constant = 65536/2π = 10430.378 (asm 0x4a0cb5).
- **Completion latch**: the COB RETURN opcode invokes the slot's registered
  callback with the script's return value; the callback stores 1 into the
  latch **iff the script returned TRUE** (rc:117504; callback body asm
  0x004589fa). Returning FALSE (or no free COB thread slot) leaves the latch
  0 — the weapon never fires. This proves the long-standing modder lore.
- Fire point: `QueryPrimary/…` returns the emit piece; `AimFromPrimary/…`
  the aim-origin piece (falls back to Query on −1) (rc:33728, 33765).
  `FirePrimary/…` runs on every successful launch (rc:81980, 82029, 82091);
  `RockUnit(−cos·800>>13, −sin·800>>13)` recoil fires at launch on the
  shooter (rc:80200) — animation only.
- `SetMaxReloadTime(max_reload_ticks·1000/30)` (milliseconds) once at spawn
  (rc:82599).

#### 3.1.3 Aim tolerance (rc:82347 weapon_check_aim_tolerance)

`tol = tolerance` (u16 +0x106); if 0 → default **150** binary-angle units
(≈0.82°), or **2000** (≈11°) when unit byte +0x110 has bits 2-3 set
(unit-class dependent, untraced [U-TA8]). `pitchTol = pitchtolerance`
(+0x108); if tolerance ≠ 0 and pitchtolerance == 0 → pitchTol = tol. Pass iff
`|int16(bearing − want)| ≤ tol` AND `|int16(pitch − wantPitch)| ≤ pitchTol`
(16-bit wraparound subtraction, sign-extended before abs). Turret weapons
compare *fresh* desired angles against the angles commanded at aim time
(tolerance bounds target drift since the last Aim call); lineofsight/selfprop
weapons compare desired angles against the **unit body** heading/pitch
(rc:82304, 82464).

#### 3.1.4 Fire gates, exact order (rc:82674-82711)

1. **Reload** counter == 0.
2. **Range/LOS**: planar `dx²+dz² ≤ range²` (`proj_weapon_in_range`,
   rc:80738); non-waterweapon fails if the muzzle is submerged
   (`unitdef+0x170 + y_wu ≤ sealevel`); `ballistic` weapons additionally
   require the trajectory-clearance test. Failure sets unit status
   "can't engage" bit (+0xbb |= 0x10).
3. **Resource / stockpile**: non-stockpile weapons require stored energy ≥
   `energypershot` AND stored metal ≥ `metalpershot` (float stock check —
   full per-shot cost, no partial firing, nothing drained yet). Stockpile
   weapons require stock byte > 0.
4. **Fire handler** (assigned at parse, priority: turret → vlaunch →
   lineofsight|selfprop → dropped → none = can never fire; rc:82570):
   - Turret: requires bit0 + latch, recompute aim, tolerance check, fire.
   - Vlaunch: requires latch; `interceptor` additionally needs an untracked
     targetable enemy projectile within the coverage box (§1.1).
   - Direct-shot: tolerance vs body orientation.
5. **On success**: reload counter =
   `⌊ ⌊(100 − 6·min(kills/5,5)) · reload_ticks / 100⌋ · (120 − 20·hp/maxhp) / 100 ⌋`
   — up to −30 % at ≥25 kills, up to +20 % when damaged (rc:82690-82698).
   Stockpile weapons instead decrement stock (no reload counter). Then the
   all-or-nothing econ drain re-verifies both pools and subtracts
   (rc:82708 → rc:127-141): the gate is check-before-fire, drain-after-launch,
   never partial. Unit status word +0xba |= 0x400 (plus 0x800 if
   `commandfire`).

#### 3.1.5 Where randomness enters (all via the unsynced MINSTD LCG)

- **accuracy** (turret weapons only, applied after tolerance passes,
  rc:82316-82329): `spread = accuracy − (hp<<11)/maxhp + 0x800`
  (= accuracy + 2048·(1 − hp/maxhp)); if `kills/12 ≥ 2` then
  `spread /= (kills/12)`. Then bearing += `rand(spread) − spread/2` and
  pitch += independent same draw, applied to the world bearing just before
  launch.
- **sprayangle**: burst continuation shots only — each burst emission
  re-randomizes bearing = original ± `rand(sprayangle) − sprayangle/2` at
  current pitch (rc:81441).
- **randomdecay**: burst-child lifetime ± `rand(randomdecay) − randomdecay/2`
  ticks (rc:81435).
- Self-destruct final countdown step `rand(15)` ticks (§7.1).

#### 3.1.6 TDF parse conversions (weapondef_parse_single rc:24619 @0x0042211a; scale factors from asm 0x422183-0x4223fd)

| TDF field | Offset | Conversion to sim units |
|---|---|---|
| weaponvelocity / startvelocity | +0x68 / +0x6c | ×65536/30 = 2184.5333 → 16.16 wu/tick |
| weaponacceleration | +0x70 | ×65536/900 = 72.8178 → 16.16 wu/tick² |
| range | +0xdc | raw wu (default 0x7fff) |
| reloadtime / weapontimer / burstrate / duration / randomdecay / smokedelay / flighttime / holdtime / shakeduration | +0xe4 / +0xe6 / +0xec / +0xf0 / +0xf2 / +0xfa / +0xfc / +0xfe / +0xd0 | ×30 → ticks |
| turnrate | +0xe8 | ×1/30 → binary-angle/tick |
| burst | +0xea | raw count |
| sprayangle / accuracy / tolerance / pitchtolerance | +0xee / +0x104 / +0x106 / +0x108 | raw binary angle |
| areaofeffect | +0xd6 | raw wu (diameter; damage radius = /2) |
| edgeeffectiveness | +0xd8 | raw float |
| energypershot / metalpershot | +0xc0 / +0xc4 | raw float |
| minbarrelangle | +0xc8 | ×π/180 → radians (default −11.25°) |
| damage `default` | +0xd4 u16 | per-name overrides in string map at +0x64 |
| coverage | +0xe0 | raw wu |

Boolean flags pack into the dword at +0x111 (rc:24660-24773): bit0
lineofsight, 1 ballistic, 2 shellweapon, 3 beamweapon, 4 vlaunch, 5 meteor,
6 noradar, 7 paralyzer, 8 dropped, 9 startsmoke, 10 endsmoke, 11
soundtrigger, 12 guidance, 13 tracks, 14 unitsonly, 15 groundbounce, 16
waterweapon, 17 toairweapon, 18 smoketrail, 19 turret, 20 selfprop, 21
propeller, 22 noexplode, 23 burnblow, 24 twophase, 25 cruise, 26 commandfire,
27 noautorange, 28 stockpile, 29 targetable, 30 interceptor.

#### 3.1.7 Stockpile & commandfire

Stockpile build is a three-state order (rc:1007-1062): cap **200** per slot;
build progress advances in 5-tick steps up to `reloadtime` ticks total,
paying prorated energy/metal per step (whole build costs exactly
energypershot + metalpershot); insufficient resources stall and retry in 10
ticks; full stock retries in 300 ticks. Firing decrements stock; vlaunch aim
is suppressed at 0 stock. `commandfire` weapons never join auto-targeting
(non-AI) and set status 0xC00 instead of 0x400 on fire — no other sim effect.

### 3.2 TA:K

Per-tick driver `game_unit_weapon_tick` (rk:250441 @0x0052ae90): for each of
3 slots (skipping inactive slots on switchable-weapon units), decrement
reload, then:

1. **`weapon_try_aim_or_fire`** (rk:254066 @0x0052fe30):
   - Resolve target or ground-aim position; failure → clear heading intent.
   - **minrange gate**: squared 2-D distance must exceed `minrange`²
     (weapondef+0x94); then the behavior's try-fire check must pass — for
     Ballistic that is *arc solvable AND within `range`* (weapondef+0x90,
     default 0x7fff, floor 2; rk:251106, 254385). Failure sets unit status
     bit 0x100000.
   - Mobile units rotate the chassis toward the aim point.
   - **Aim request**: if the 3-bit aim counter (slot flags & 0xe0) is clear,
     compute the lead-corrected aim, set the counter to 7, call COB
     `AimWeapon(yaw16, pitch16, slot)` and broadcast net 0x0F with the yaw
     and pitch **high bytes** (rk:254126-254131); the remote receiver
     re-calls the script with `byte<<8` (rk:196446).
   - **Target leading** (rk:237854 game_weapon_slot_get_aim_position): unless
     weapon flag `dontleadtargets` (weapondef+0xc8 bit 19), aim point +=
     target_velocity × (distance / muzzle_speed), 64-bit fixed multiplies
     with a 0xcccc scale constant. Ground aims clamp height to
     max(terrain, water level).
2. **`weapon_check_aim_tolerance`** (rk:254142 @0x0052fff0), gates in order:
   - **Mana**: `ManaPerShot / discount ≤ unit mana float (+0xd8)`, where
     discount = 1.0, or unit float +0xf4 if set, else
     `1.0 + veteran_level·K` (K = `_DAT_006188b8`, value unread [U-TAK3]) —
     veterans pay less.
   - **Reload** counter == 0.
   - **Aim tolerance**: `|Δyaw| ≤ AimTolerance` (weapondef+0xc0) and
     `|Δpitch| ≤ AimTolerance>>1`; violation decrements the aim counter and
     re-requests AimWeapon.
   - **Aim-script-complete** (slot bit 3).
   - **Chassis alignment** (mobile): `|unit_heading − platform_heading| ≤
     max(AimTolerance, 0x200)`.
3. **`weapon_fire`** (rk:254205 @0x00530140): reload restart **with jitter**
   — `reload = reload_ticks(weapondef+0x9c) + uniform(−J, +J)` where the
   uniform comes from CRT `_rand()` shaped `(rand·2J)/0x8000 − J`; J's float
   magnitude is FPU-elided [U-TAK4]. Sets unit status bit 0x10000/0x20000
   (0x40000 for `commandfire`), calls COB `FireWeapon(slot)`, broadcasts net
   0x10.
4. **Projectile spawn** when the slot fire-ready bit 0x10 is set. The setter
   is the COB script writing the **`WEAPON_LAUNCH_NOW`** unit port at the
   contact/launch frame of its fire animation (confirmed in game data: every
   TAK attack script sets `WEAPON_LAUNCH_NOW` mid-animation, e.g.
   `scripts/arasword.cob` attack1; the engine-side port-write→bit-0x10
   plumbing was not line-anchored [U-TAK5]). `weapon_spawn_projectile`
   (rk:254243 @0x00530220) then runs, the unit's busy-until time extends
   `now+600`, and **mana is charged at spawn** (`math_float_try_consume`,
   rk:254283), followed by the cheaper-slot downgrade check.

**Burst / spray / decay** are projectile-side, as in TA: proj+0x8e inherits
`burst` (weapondef+0xa4); `game_projectile_pool_tick` (rk:250499) clones every
`burstrate` (+0xa6) ticks, re-sampling the muzzle when burstrate>4 or on odd
counts; spray per clone: `yaw' = yaw + math_rand_range(spray) − spray/2`
(synced MINSTD), velocity re-derived `vel_x = −sin(yaw')·s`,
`vel_z = −cos(yaw')·s` with `s = cos(pitch)·(substeps·stepvel)`; clone expiry
= now + `weapontimer` (+0xa0) ticks (if 0: `(range + 16 wu)/velocity`), ±
`math_rand_range(randomdecay) − randomdecay/2` (rk:250529-250576).

**Velocity sub-stepping** (rk:255272): at load, if weaponvelocity == 0 → both
fields 1; else substep count `weapondef+0xd0 = ceil(velocity / 16 wu)` and
per-substep velocity `+0xcc = velocity/substeps`. Muzzle speed everywhere =
`(+0xd0)·(+0xcc)`. This bounds travel to ≤16 wu per collision step.

**Ballistic elevation solver** (rk:251159 math_ballistic_elevation_angle
@0x0052bd10): with d = horizontal distance, y = height delta, v = muzzle
speed, g = gravity global (`g_slot_table_base+0x19ecc`, numeric value unread
[U-TAK6]), e = per-weapon `gravityadjustment` (default 1.0):
`r = v² / (g·C·e·d)` (C = `_DAT_005eba78`, unread); `disc = r² − 2yr/d − 1`;
disc<0 or d==0 → 0x8000 unreachable sentinel; else both arcs
`atan(r ± √disc)`, **low arc returned**. TDF `lobpreferred` is stored at
behavior+4 but its arc-selection effect is untraced [U-TAK7].

---

## 4. Projectile flight

### 4.1 TA

Projectile pool: 300 slots × 0x6b bytes (`g_sim_base+0x141f7`, count
+0x141f3; rc:81205). Positions/velocities 16.16; +Y up; slot fields per
rc:81826/81223/81181 (bearing u16 +0x36, pitch +0x38, speed +0x3a, expiry
+0x46, target unit +0x4e, owner +0x52, target projectile +0x56, burst counter
+0x60, owner team +0x66, status +0x69). Velocity from angles:
`vy = sin(pitch)·speed; h = cos(pitch)·speed; vx = −sin(bearing)·h;
vz = −cos(bearing)·h` (rc:81181).

**Behaviour is selected by the flag dword, never by `rendertype`** — within
the projectile system rendertype (+0x10c) is read only by the renderer
(rc:81557). The rendertype dispatch at rc:81499 (proj_render_all) is
cosmetic: 0 line-segment laser bolt (color/color2), 1 oriented 3DO model,
2 lens-flare GAF frame, 3 unrotated 3DO, 4 looping GAF sprite bank by color,
5 one-shot GAF over weapontimer, 6 3DO spun by the meteor tick's spin words,
7 jagged lightning polylines. The meteor spin is driven by flag bit5 and
propeller spin by bit21; rendertype only chooses their display.

**Per-tick integration** (rc:81223 proj_tick_all, once per sim tick over all
slots; burst parents do not move):

- **lineofsight (bit0)**: `pos += vel`; no gravity, no wind. At expiry →
  impact callback (shot lands/vanishes at max range). `beamweapon` (bit3):
  after `duration` ticks the tail point also advances → visible beam of
  length speed×duration. **Beams are real moving projectiles, not hitscan**
  — an intervening enemy unit, terrain, or feature stops them mid-flight.
- **ballistic (bit1)** and **dropped (bit8)**: while weapontimer==0 or
  now < expiry: `pos += vel; pos += wind; vy −= gravity` (rc:81302, 81290).
- **meteor (bit5)**: `pos += vel` only, plus model spin.
- **selfprop (bit20)** (guided class): see below.

**Gravity**: global int at `g_sim_base+0x14263`, subtracted from vy once per
tick. Default **0x1FDB = 8155** ≈ 0.12444 wu/tick² when the map OTA `gravity`
is absent/negative; 8155 = trunc(112·65536/900), matching the OTA default of
112 wu/s² — the general conversion `OTA·65536/900` is inferred, the float
code being elided [U-TA9] (rc:68138 map_load, 81313).

**Wind**: global vector added to ballistic/dropped positions each tick;
re-rolled every 5–10 s: speed = minwind + rand(max−min), direction
rand(65536), `wind_x = −2·sin(dir)·speed`, `wind_z = −2·cos(dir)·speed`, no y
(rc:75925, 81310).

**Ballistic aiming** (rc:80671 proj_ballistic_elevation_angle), closed form in
doubles with h = horizontal distance, dy = shooter − target height, v =
weaponvelocity, g = gravity:
`D = h⁴·(v⁴ + 2·g·dy·v² − g²·h²)`; D<0 → 0x8000 no-solution (this doubles as
the ballistic LOS test); else roots `r± = ((g·dy + v²)·h² ± √D)/(2·(dy²+h²))`,
each valid root giving elevation `θ = acos(√r / v)` — the +√D root is the low
arc. Acceptance: `minbarrelangle < θ < MAX` (MAX constant unrecoverable,
≈π/2; root preference when both arcs valid is unprovable from the lost FPU
stack [U-TA10]) (rc:80684-80729). Launch pre-compensates integration droop:
`vy = sin(pitch)·v − floor(K/v)·g` with K = slot+0x10 [U-TA7] (rc:82065).
Ballistic expiry: `burnblow` → exact tick of arrival over the target
(`hypot/(cos(pitch)·v)`); else `weapontimer` (0 = never) (rc:82079).

**Guided / selfprop** (rc:81323-81375), every tick while now < expiry
(expiry = `range·65536/weaponvelocity` ticks, or weapontimer if velocity==0
or `noautorange`; rc:81907):
1. `speed = min(speed + weaponacceleration, weaponvelocity)`; launch speed =
   startvelocity if nonzero, else 0 if acceleration nonzero, else
   weaponvelocity (rc:81956).
2. Steering every tick — plain `guidance` always; `twophase` only after
   phase-2 bits set. Bearing/pitch each move toward the goal by at most
   `turnrate` binary-angle units/tick (snap inside turnrate). If
   |angle error| ≥ 0x6979 (≈148.3°) **and** `burnblow` → overshoot
   detonation. Velocity fully rebuilt from (bearing, pitch, speed) — guided
   missiles ignore gravity while powered (rc:81115, 81339).
3. Target priority: target projectile (interceptors) → live target unit →
   stored destination. `cruise` (bit25): while >1024 wu from destination, aim
   at (dest_x, **700 wu hardcoded altitude**, dest_z); inside 1024 wu, dive
   at terrain height (rc:81089).
4. `waterweapon`: powered only while y < sea level; a breached torpedo gets
   `vy −= gravity` with pitch forced 0 (falls back) (rc:81347).
5. Burnout (now ≥ expiry): `burnblow` → detonate; else unpowered gravity
   fall. `twophase`: first burnout sets phase-2, re-arms expiry = now +
   `flighttime`, and (unless `tracks`) drops unit/projectile targets so
   stage 2 flies at the stored ground destination (rc:81352).
6. `vlaunch`: pitch 0x4000 (straight up), bearing 0, velocity zeroed then
   rebuilt — then normal accelerate + steer (rc:81996).
7. Proximity fuse vs a target projectile: detonate when squared distance <
   areaofeffect² (rc:80997).

**Dropped bombs**: speed scalar 0, bearing = carrier heading, horizontal
velocity inherited from the carrier's current speed field [U-TA11]; then the
gravity+wind path. No flight-time expiry — bombs fall until collision. The
release gate is the ordinary cycle (reload 0 + horizontal-only range test)
(rc:82107, 80738).

**Burst** (projectile-side, rc:81394-81456): a projectile with burst counter
> 0 is a static invisible parent; every `burstrate` ticks it clones itself
(0x68-byte copy, clone counter 0, clone flies), re-querying the COB muzzle
each emission if burstrate > 4 or the counter is odd, applying sprayangle
(§3.1.5) and lifetime = weapontimer (or `(launch_dist + 16 wu)/speed`) ±
randomdecay jitter. Counter exhausted → parent removed.

**In-flight collision** (rc:80987 proj_update_target_tracking, every tick,
every moving type): only the single 16-wu plot cell containing the projectile
is tested (two occupant unit slots per cell). Hit tests: occupant #1 hits if
`proj_y < unit_y + bbox_maxY`; occupant #2 (airborne slot) if
`bbox_minY ≤ proj_y − unit_y ≤ bbox_maxY`. **Friendly units are transparent
in flight** — candidates require occupant team ≠ projectile owner team
(rc:81013-81023). Feature hit: `proj_y < cell_ground + featuredef height`.
Terrain: below ground → detonate, unless `groundbounce`: `vy = −(vy >> 2)`
(reflect at ¼ magnitude) and continue. Water surface: non-waterweapon
projectiles detonate at sea level unless the map sets `nosealeveltrigger`
(then: vanish with **no explosion and no damage** if the cell is underwater
with no direct-hit unit; rc:81040, 80298). `unitsonly` skips all
feature/ground/water checks. `noexplode` weapons apply their detonation but
**keep flying** (rc:80295). Off-map → removed.

### 4.2 TA:K

**Type dispatch** in the weapon loader (rk:254512 weapon_init_from_tdf
@0x00530780), on TDF `type=` strings: `Melee` (254573), `Ballistic` (254583;
subtype `Dropped` 254586), `Line of Sight` (254605; subtypes lightning /
fire / bluefire / dieselflame / mindcontrol / turntostone / turntofrozen /
default), `Remote Effect` (254693; earthquake / hailstorm / mindcontrol /
turntofrozen / default), `Guided` (254805), `Wandering` (254815). Any other
string is a **fatal "Unknown weapon type" error** — there is no Dragon type.
Each branch allocates a behavior object at weapondef+0x40; impact/damage
plumbing is shared.

1. **Ballistic** (rk:251225 proj_init_ballistic @0x0052be80, 251279
   proj_update_flight @0x0052bf90): launch velocity from the solver's
   elevation (`vel_y = sin(elev)·v`, horizontal = cos(elev)·v split by yaw =
   unit heading + slot yaw). Per tick, loop `substeps` times:
   `vel_y −= gravity_step; pos += vel`; orientation follows velocity unless
   `spinpitch/spinheading/spinroll` (weapondef+0xbc/0xba/0xb8) are set (then
   added per substep); collision test each substep — result 1 = fizzle,
   2 = detonate.
2. **Ballistic/Dropped**: same core, separate vtable; bomb specifics beyond
   the `dropped` flag untraced [U-TAK8].
3. **Guided** (rk:252718, 252731): TDF `TurnRate` scaled into the behavior;
   each tick re-acquires the target sweet-spot, computes the angle between
   velocity and the to-target vector; if angle > turnrate, rotates velocity
   by exactly turnrate about the cross-product axis (quaternion→matrix),
   else snaps; yaw/pitch re-derived from velocity.
4. **Line of Sight**: no flight — behavior objects are effect emitters
   (lightning, flame styles, mindcontrol/turntostone/turntofrozen). Damage
   flows through the same spawn→instant-contact path; `holdtime`
   (weapondef+0xb6) and `nimbustime` (+0x7c) control effect duration.
   Per-tick vs one-shot beam damage cadence untraced [U-TAK9].
5. **Remote Effect**: an expanding ring at the target with no travel
   (rk: game_ring_weapon_ctor @0x0052e780, ring tick @0x0052dda0); the
   mindcontrol/frozen variants roll per-victim effects (§5.2.5 classes
   14/15) with `jagginess` (default 11), `boltcount` (default 2), colors,
   `showeffect`.
6. **Wandering** (rk:253796, 253901): linear integration, but every
   `VariationTime` ticks vel_x/vel_z are perturbed by ±`MaxVariation` scaled
   by a **projectile-local LCG** at proj+0x2e (seed origin untraced
   [U-TAK10]).
7. **Melee**: 4-byte behavior whose `is_instant` vtable slot returns true →
   aim uses the raw target position and **no ProjectileSpawn broadcast**;
   contact damage flows through the shared detonation path (§6).
8. **Flags** (weapondef+0xc8): bits 0-3 = **damage class** (§5.2.3); bit 4
   noradar, 5 dropped, 6/7 start/endsmoke, 8 firestarter, 9 soundtrigger,
   10 tracks, 11 unitsonly, 12 groundbounce, 13 waterweapon, 14 toairweapon,
   15 noairweapon, 16 smoketrail, 17 commandfire, 18 nimbus, 19
   dontleadtargets (rk:254875-254908). Non-water projectiles die at the
   water surface; detonation selects `waterexplosionclass` /
   `lavaexplosionclass` when the impact tile is below the water byte
   (rk:254987, 249509).
9. **ProjectileSpawn 0x0B** — 14 bytes, verified both directions (sender
   rk:254285, receiver rk:250110→254330):

   | off | width | field |
   |---|---|---|
   | 0 | u8 | 0x0B |
   | 1/3/5 | s16 ×3 | spawn x/y/z = integer wu (`<<16` on receive) |
   | 7 | u8 | yaw high byte (`<<8` on receive) |
   | 8 | u8 | pitch high byte (`<<8`) |
   | 9 | u16 | firing unit id |
   | 0xb | u16 | target unit id (0 = none) |
   | 0xd | u8 | weapon slot (<3) |

   The receiver rebuilds the projectile from shared TDF data via the
   behavior init vtable — remote projectiles are cosmetic; damage authority
   stays with the owner. Broadcast only in multiplayer and only for
   non-instant behaviors.

---

## 5. Impact & damage

### 5.1 TA

#### 5.1.1 Splash falloff is QUADRATIC (disassembly-verified)

The C decompile of `weapon_compute_damage` (rc:80228) silently drops a third
float parameter and its FPU multiply; the asm (@0x0046ae80, and the splash
site @0x0046b23a-0x0046b266) is authoritative:

- `weapon_compute_damage(proj, target, float multiplier)`; damage =
  `ftol(table_damage × multiplier)` (MSVC `__ftol` truncates toward zero).
- **Direct hits pass multiplier = 1.0** (fld1 at @0x0046ae33).
- **Splash** computes, with `d` = integer wu distance from the blast point to
  the target's 3-D AABB (rc:80594 proj_dist_to_unit_bbox: per-axis clamp then
  Euclidean length, `>>16`), `r = areaofeffect/2`, `e = edgeeffectiveness`
  (float, default 0.0):
  - `d == 0` (blast touches/inside the box) → multiplier = **1.0** exactly;
  - else `t = d/r` (float divide of ints) and
    **`multiplier = e + (1 − e)·(t − 1)² = e + (1−e)(1 − d/r)²`**.
  - 1.0 at center, `e` at the rim, quadratic between; with the default e=0,
    `(1 − d/r)²`.

An earlier flight-side extraction claimed flat full damage inside the radius;
that reading came from the decompile's dropped parameter and is **wrong** —
the quadratic form above is proven from the original disassembly and .rdata
constants.

#### 5.1.2 [DAMAGE] table resolution (rc:80228, asm @0x0046ae80)

1. `base = [DAMAGE] default` (u16 weapondef+0xd4; 0 if no section).
2. If the weapon has a per-name map (weapondef+0x64): case-insensitive binary
   search keyed on the **target unitdef `objectname`** (unitdef+0x20;
   `objectname` falls back to a copy of `unitname` at FBI parse, rc:23486) —
   NOT an armor-class category. A hit **replaces** default with the full
   per-name integer. Only non-default keys populate the map (rc:24872).
3. `damage = ftol(base × multiplier)` (multiplier from §5.1.1).
4. **Attacker veterancy**: `level = min(kills/5, 5)`;
   `damage = damage·(100 + 6·level)/100` (rc:80243). Skipped when there is no
   owner unit (e.g. feature-fire detonations).
5. Global cheat bits (`g_sim_base+0x37f2f`): bit 0x80 → ×2, bit 0x100 → ÷2
   (round toward zero). Trigger names unresolved [U-TA12].
6. Dispatch `unit_apply_damage(owner, target, damage, kind, direction16)`
   with kind = 2 if `paralyzer` else 1, and direction16 =
   `atan2(proj−target) − target_heading` (asm @0x0046aec7; the decompile
   discards it).

#### 5.1.3 Defender-side scaling (rc:72029 unit_apply_damage @0x0045f174)

For every kind except 10 (raw HP adjustment used by repair/reclaim):
1. **damagemodifier** (unitdef+0x1aa, 16.16 fixed, default 1.0) applies
   **only while the target's COB script holds unit-value 20 (ARMORED)**
   (unit+0x10e bit 1, set solely via SetUnitValue ARMORED) **and**
   damage < 30000: `damage = (damagemodifier × damage) >> 16` (rc:72033,
   66564). 30000 is the lethal sentinel that bypasses armor.
2. **Defender veterancy**: `level = min(kills/5, 5)`;
   `damage = damage·(25 − level)·4/100` — −4 %/level, max −20 %
   (asm @0x0045f1b1).

The 9-byte damage packet is `[0]=0x0b, [1:2] target netid, [3:4] attacker
netid, [5:6] damage u16, [7] direction16>>8, [8] kind`; re-broadcast only for
remote-owned victims (owner-authoritative, §0).

#### 5.1.4 HP application (rc:72088 unit_process_damage_packet)

- HP is s16; kind 0x0a heals (clamped to maxdamage).
- Non-heal, non-drowning kinds first run the **retaliation hook**
  `unit_update_auto_fire(attacker, victim)` (§1.1) and store attacker
  credit on the victim (+0xf0 ptr, +0xf4 side, +0xf5 kind). At death, the
  credited attacker's kill counter (u16 +0xb8) increments — that counter
  drives both veterancy scalings and the reload bonus.
- Kind 2 → paralyze (§5.1.5), **HP untouched**.
- Else `hp −= damage`; if hp < 1 on a locally-simulated unit → set the
  kill-pending flag and return (the killing blow fires **no**
  HitByWeapon/TakeDamage); the actual `unit_kill` runs in the victim's own
  post-think — chains are deferred, never re-entrant (§7.1). Remote victims
  floor at 0 and await the owner's death broadcast.
- Kind 1 on **surviving** units only: COB
  `HitByWeapon(icos(dir<<8)·400, isin(dir<<8)·400)` (dir = packet byte 7,
  blast bearing in the victim's frame; axis naming unverified [U-TA13]),
  then `TakeDamage(clamp(hp·100/maxdamage, 0, 100))`. This is the only
  victim "knockback" — **animation-only**. There is no physics impulse
  anywhere; `RockUnit` at rc:80192 is firing recoil on the shooter.

#### 5.1.5 Paralyzer (rc:72194 unit_apply_paralyze; exec rc:1064 @0x00402466)

Preconditions: unit alive-ish flags, owner type ∈ {1,2}, not
`immunetoparalyzer` (unitdef+0x241 bit 26). The fully-scaled damage value
(falloff × attacker vet × armored modifier × defender vet × cheats) converts
**1 damage = 1 sim tick of stun**, pushed as a "Paralyze" pseudo-order. If a
paralyze order is already head-of-queue, the new amount **adds** to its
accumulator. The exec clamps the accumulator to **1800 ticks (60 s)**, clears
all 3 slot targets, sleeps the order for that many ticks, and sets the
paralyzed flag (unit+0x10e bit 4). On expiry it re-sleeps if more stun
accumulated meanwhile (re-clamped to 1800), else clears the flag. Decay is a
one-shot sleep equal to accumulated damage — not per-tick decrement.
Paralyzer hits produce neither HitByWeapon nor TakeDamage.

#### 5.1.6 Friendly fire, self-damage, features

- **The shooter is fully excluded from its own splash** (owner-ptr compare in
  the scan loop, rc:80420) — total exclusion, not scaling.
- **Allies and own other units take full normal splash**; the friendly/enemy
  split is only accumulated for a per-shot "good shot" verdict
  (`2·friendlyTotal < enemyTotal`, rc:3397 — mislabeled as construction
  progress).
- In-flight direct collision is enemy-only (§4.1); synthetic explosions
  (owner 0, side 10 — feature-fire `burnweapon` detonations) exclude nobody.
- Splash scan mechanics (rc:80353): radius = areaofeffect/2; plot cells
  within radius/16+1; both occupants per cell; dedup via a 20-unit / 64-
  feature seen-set (overflow can double-hit multi-cell units [U-TA14]);
  **direct hits with areaofeffect < 17 take the single-target path instead**
  (rc:80321). `interceptor` weapons chain-detonate any other live projectile
  within **full areaofeffect** (undivided — center-distance² < aoe²,
  rc:80477).
- Feature damage (rc:19796): gated on the "features damageable" option and
  not-`indestructible`; adds the weapon's raw `default` damage (no per-name,
  no falloff, no vet) to the cell accumulator; ≥ featuredef `damage` → die
  animation → `featuredead` transform (wreck erosion chains, §7.1). If the
  feature is `flamable` and the weapon has `firestarter` ≠ 0, the hit ignites
  instead; burning features spread (±3 cells at `spreadchance` % + wind
  steps) and periodically detonate their `burnweapon` at their position —
  real splash damage (rc:19142, 19357, 19420). `unitsonly` skips the whole
  feature half.
- Water: the splash scan has **no per-target water filter** — submerged units
  take normal splash from any in-radius explosion.

### 5.2 TA:K

#### 5.2.1 Detonation (rk:249468 game_kill_entity @0x00529c10)

Camera shake (`shakemagnitude/shakeduration`, halved off-screen), sounds,
explosion FX class (water/lava variants below the water byte). Damage only if
the projectile owner is local. **areaofeffect < 17 with a direct-hit victim →
single-target** (weight fixed 1.0); else area damage.

#### 5.2.2 AoE (rk:249548 game_find_nearby_enemy_units @0x00529dc0)

Splash radius = **areaofeffect/2** wu. Tile scan over the bounding square
(radius>>4 + 1 tiles), collecting ≤ **20 unique units** and ≤ **64 unique
tiles**. Per-unit distance = Euclidean per-axis gap to the model bounding box
(unitdef+0x13a..0x14e). Falloff — **identical form to TA** (rk:249724):
`d == 0 → w = 1.0`; else `t = d/radius − 1` and
`w = (1 − edgeeffectiveness)·t² + edgeeffectiveness`.
**Friendly and self splash are applied** — TA:K does *not* exclude the
shooter; teams are distinguished only for the attribution split
(rk:249740, 249829). Tiles/features take flat default damage with the
firestarter bit.

#### 5.2.3 Per-target damage (rk:249837 game_weapon_fire_at_target @0x0052a330)

Base damage from the **[DAMAGE] table**: an rbtree at weapondef+0x44 keyed by
a hash of a lowercased string cached per unit type (unitdef+0x9e), fallback
`default` (weapondef+0x88) (rk:255336, 255037-255228). Game data proves the
keys are **`damagecategory`** values, not unit names: e.g. the Aramon
Swordsman's sword carries `default=360; fort=0.5; factory=0.5; stalwart=0.5;
mechanical=0.75` (`unitscb/arasword.fbi`), and `fort/factory/stalwart/
mechanical/Tier1/…` are exactly the `damagecategory` strings units declare.
The fractional values strongly imply the table entry is a **multiplier of
default** rather than an absolute replacement (TA semantics); the multiply
lives in the FPU-elided chain [U-TAK11]. Damage is then scaled by the falloff
weight and a CRT-`_rand` jitter `uniform(−J, +J)` of unknown magnitude
[U-TAK4]. Unit TDF `damagemodifier` (16.16, default 1.0 → unitdef+0x17e) is
parsed but its consumer was not located [U-TAK12]. Direction byte =
`atan2(attacker − target) − target_heading`.

**Damage class** = weapondef+0xc8 & 0xf, from TDF `damagetype`: default
**1**; `fire` → **2**; `explosion` → **3**; `paralyzer` → **4**
(rk:255232-255250).

#### 5.2.4 WeaponHit packet & application

Raw 0x08, 9 bytes: `[1]u16 target, [3]u16 source, [5]u16 amount,
[7]u8 direction, [8]u8 class` (rk:237430 @0x0051a140); applied locally then
broadcast (skipped for class 13). A target with the shield flag
(+0x114 & 2) has the amount right-shifted (`__allshr`; shift amount elided
[U-TAK13]) unless class 12.

`game_unit_process_weapon_hit` (rk:237486 @0x0051a240) per class:

| class | effect |
|---|---|
| 12 heal | `HP = min(HP + amount, maxhp)`, early return — no retaliation, no attacker update. Sources: repair/experience path, and passive `healtime` self-heal every 8 ticks (`tick & 7 == 0`) (rk:32306, 240150) |
| common (all below) | hit-flash timer; retaliation `game_unit_try_attack_target` unless class 13; last class → unit+0x10f, last attacker → +0xf8/+0xfc |
| 4 paralyze | `game_unit_apply_paralyze` (rk:237645): player/AI-owned, not dead, not paralyze-immune (unitdef+0x260 & 0x4000000). Monarch victims accumulate into player+0x4e; others queue a paralyze order: **amount = ticks, clamped to 1800 (60 s)**, clears all weapon targets, holds state flag 0x10 while active (rk:1059-1094) |
| 5 freeze | sets frozen flags on the render object (`+0x11/12/13 = 1`, float +0x18 = 1.0) **then still applies full HP damage**. Class-5 self-kills (amount 30000) are generated by the statue-decay countdown on units flagged 0xe00000 (rk:237574, ~540). No thaw path found — frozen is terminal [U-TAK14]. `cantbefrozen` → unitdef+0x268 bit 2 |
| 1/2/3 normal | `HP −= amount` (s16); HP<1 → clamp 0, dead flag 0x1000 (player/AI-owned); COB `HitByWeapon(class, cos(dir<<8)·400, sin(dir<<8)·400, amount)`; class 1 adds blood particles scaled `25·(100−hp%)/100` when the blood option is on |
| 14 instakill (turntostone) | `HP=0`, dead flag; sent per-victim by the Remote Effect callback: excludes buildings/immobile, stone-immune (unitdef+0x268 bit 1), under-construction; hit chance = CRT `rand·100/0x8000 < level-based threshold` (rk:252560) |
| 15 instakill (turntofrozen) | same roll shape; immunity = cantbefrozen; buildings allowed (rk:~252690). Both flow into death with their cause code, kill_pct 0, no wreck |
| 13 environmental | water/lava tick damage (every 30 ticks below water level, amount from map settings); processed as normal damage but skips retaliation and rebroadcast |

Other cause codes seen in packets: 9 reclaimed, 5 self-destruct/freeze-decay,
8 carrier-parent chain death, 0xb build cancelled.

**Impulse: none physical.** TDF `RockUnit` (weapondef+0xbe) drives COB
`RockUnit(−sin, −cos)` recoil on the **shooter at fire time** (rk:254317);
the victim's knock is COB-only via HitByWeapon. There are no TA-style armor
classes — per-target tuning is the damagecategory table plus the unresolved
`damagemodifier`.

#### 5.2.5 The build applicator — `game_unit_apply_damage` @0x00429af0 (rk:32169)

Despite the name this is **construction/repair-build math**, active only
while build-remaining (`unit+0x108` float) ≠ 0:
- amount > 0: `effective = builder_rate × amount × (1/buildtime)` (a build
  *fraction*); `mana_cost = effective × buildcost`; if the player pool can't
  cover it, both scale by `pool/cost` (proportional slow-down). Then
  remaining −= effective, pool −= cost; completion (remaining ≤ 0) snaps
  HP = maxhp. Unit-def economics: `buildtime` → +0x212 (default 100.0),
  `buildcost` → +0x20e (default = buildtime), reciprocal at +0x216,
  `workertime` → +0x21a (rk:162289-162299).
- amount < 0 (cancel/reclaim-progress): remaining += |scaled|; ≥ 1.0 → HP=0
  + class-0xb broadcast (amount 30000); else mana refunded.
- An interrupted under-construction unit decays per tick via
  `game_unit_apply_self_damage` (constant `_DAT_005ebfc8` unread [U-TAK15]).

---

## 6. Melee (TA:K)

**Engine side.** Melee is (a) a weapon `type=Melee` whose behavior is
"instant" (no projectile, no 0x0B broadcast — §4.2.7), and (b) a dedicated
order, typetable **"Attack Melee"** (rk:2567; update rk:2521
game_order_attack_melee_update @0x00403bb0):

- **Validity gauntlet**: target alive, not dead, not being transported
  (+0x114 & 4); behavior can-engage vtable checks vs the target's
  air/ground immunity bits; `unitsonly`/ally flags.
- **Chase**: `game_unit_is_target_in_range(unit, 1, 5)` (rk:239535
  @0x0051d1e0) — approximate distance of s16 coords, `>>4` to tiles,
  squared, vs attack range ×4 (tier 5), min 2, doubled for buildings; out of
  range queues a "Move Ground Formation" pursuit node.
- **Swing pacing is RNG-paced**: while the engaged flag (order+0x5a bit
  0x8000000) is set, `math_rand_range(3)==0` re-runs the swing step; leaving
  range clears engagement with probability 1/15 per tick (rk:2599, 2644).
  A combo/score counter (order+0x52) accumulates +1 per gated swing and
  +1000 per completed round (rk:2671-2700).
- Damage flows through the ordinary slot machinery:
  `game_weapon_slot_vtable_attack` (rk:250357 @0x0052ad60) → melee behavior
  contact → detonation path (§5.2.1) with the melee weapon's [DAMAGE] table
  and `damagetype` class (default 1 → blood FX). The swordsman's sword has
  `areaofeffect=24` — melee *swings splash* (radius 12 wu, quadratic falloff,
  friendly fire applies).

**COB side / animation interlock.** **`MeleeControl` is not an engine
symbol** — the string does not exist in the binary; it is a script-side
convention. Verified against `scripts/arasword.cob` (kbot-decompiled):
`Create()` starts a `MeleeControl()` thread that only manages walk/restore
animation state. The combat interlock is the shared weapon protocol:
`AimWeapon()` sets `WEAPON_READY`; `FireWeapon(slot)` picks a random attack
animation (`rand(1,3)`) and plays it; **the attack subroutine sets
`WEAPON_LAUNCH_NOW` at the blade-contact frame** (in `attack1`, after
586 ms ≈ 17-18 ticks of swing animation), which is what releases the
engine's fire-ready bit and applies contact damage. `TargetCleared` aborts
via `WEAPON_AIM_ABORTED`. There is no parry/blocking mechanic anywhere in
the engine order update.

---

## 7. Death

### 7.1 TA

**Two-phase**: `unit_kill` (rc:69795 @0x0045c589) runs the Killed script and
builds an 11-byte death message; `unit_process_death_msg` (rc:69865) applies
it identically on every machine.

**Reason codes** (= damage-kind byte): 1 weapon, 2 paralyzer (never kills),
3 self-destruct, 4 given away, 5 reclaimed, 6 died with transport,
7 isfeature conversion, 8 end-of-game destroy-all, 9 captured, 0xb
water/lava drowning.

**Severity** (rc:69812-69833): reason 7 → severity 0 / wreckLevel 1, no
script; reasons 4/5/9 or HP>0 → 0/0, no script; otherwise
`severity = clamp( (⌊(−hp)·100 / maxdamage⌋ + prevHealthPct) / 2, 1, 100 )`
where hp ≤ 0 is the post-blow (overkill) HP, division unsigned, and
prevHealthPct is the health % sampled 30-60 ticks earlier (unit_post_think
samples every 30 ticks, shifting current→previous). I.e. **severity =
average of overkill % and the ~1-second-old health %**.

**Killed** is a *synchronous query*: `Killed(severity, &wreckLevel)` gets
exactly one execution before the outputs are read; the script VM is
destroyed later in the same death pass, so a `sleep` in Killed truncates the
animation [U-TA15]. wreckLevel (corpse type) is the second (out) parameter.
Unfinished units force wreckLevel 0 — never a corpse.

**Death message** (11 bytes): `[0]=0xc, [1:2] victim id, [3:6] attacker
DPID, [7:8] killer unit id, [9] severity, [10] = reason<<4 | wreckLevel&0xf`.

**Processing order** (rc:69865-70081): 60-tick LOS eyeball → killer credit →
mission-condition notify → clear orders/speech/squad/homing projectiles →
passengers die (`unit_apply_damage(killer, passenger, 30000, reason==3?3:6)`)
→ remote peers re-run Killed fire-and-forget with severity only → statistics
(kill counters, commander counters, kill-leader chat) →
**explodeas/selfdestructas detonation** → **corpse spawn** → VM/3DO freed,
alive flag cleared, unit-count decrement (0 → defeat).

**Explosion selection**: fires only if severity > 0 and the unit was fully
built. Slot 0 = `explodeas` (unitdef+0x220), slot 1 = `selfdestructas`
(+0x224); slot 1 is used iff reason == 3. A temporary projectile record is
detonated in place at the unit's position, owner = the dying unit's player
(rc:70044, 80958). Because lethal damage only sets the kill-pending flag
(§5.1.4), **explosion chains propagate one post-think step at a time — never
re-entrantly** (rc:72822).

**Corpse spawn** (rc:69735): start index = unitdef `corpse` feature;
wreckLevel N ≥ 2 walks the `featuredead` chain N−1 times (1 → corpse, 2 →
its heap, …); invalid index → none. The wreck keeps the unit's exact
position and 6-byte orientation; every footprint cell is cleared first —
**placement aborts (no corpse) if any cell can't be cleared** or the
2048-entry anim table is full. Underwater non-isfeature corpses get a sink
effect and no death flash. Corpse HP = featuredef `damage`; reclaim yields =
featuredef `metal`/`energy`. There is **no severity threshold** — corpse
presence comes solely from the Killed return (plus the reason-7 forced 1).

**Wreck degradation**: §5.1.6 — accumulated weapon `default` damage vs
featuredef `damage`, then die-anim → `featuredead` successor, repeating
until a def with no successor removes the wreck. Reclaim-in-progress
transforms use `featurereclamate`; burn completion uses `featureburnt`.

**Self-destruct**: Ctrl+D toggles the order (issue/cancel). Countdown =
unitdef `selfdestructcountdown` (3-bit field, default **5**); each step
plays the countdown speech and re-arms a **30-tick (1 s)** timer — the final
step uses `rand(15)` ticks — then `unit_apply_damage(self, self, 30000, 3)`
(rc:1307, 605, 647). Reason 3 → selfdestructas fires, normal severity and
corpse rules. Commander-dies game option: all remaining units of the owner
are wreck-converted or dealt 30000/reason-3 (rc:69853, 70108).

**Kill credit**: full stats for reasons 1 and 6; reclaim (5) only when the
killer differs; killer unit's own u16 kill counter (+0xb8) increments only
if the victim was fully built and not own — that counter drives both
veterancy damage/reload scalings.

### 7.2 TA:K

**Kill origination** (rk:230502 game_send_unit_kill @0x00512610):
`kill_pct = clamp(1, 100, (⌊(−HP)·100/maxhp⌋ + unit+0x111) / 2)` — same
shape as TA, with the byte at unit+0x111 acting as the recent-damage memory
term (exact maintenance untraced [U-TAK16]). Special causes: 9 (reclaim) →
pct 0 / wreck 1; 5 (self-destruct/freeze decay) → pct 1 / wreck 0; 14/15 →
pct 0 / wreck 0. The engine calls **`Killed(&kill_pct, &has_wreck, &cause)`
with all three in-out** — the script may override any of them. Unfinished
units never leave wrecks. UnitDeath packet (raw 0x09, 11 bytes):
`[1]u16 unit, [3]u32 killer player, [7]u16 killer unit, [9]u8 kill_pct,
[10]u8 = cause<<4 | wreck&0xf`.

**Dying sequence** (rk:230604 game_apply_unit_death @0x00512860): store
killer refs, cascade to carried children (cause 8), remove the unit's
projectiles, replay Killed one-way on remotes. Then: if kill_pct ≥ 1 AND a
COB **`Dying`** script exists AND the frozen-statue flag is clear AND cause
≠ 0xA: flags → dying state (`(flags & ~0x20000000) | 0x10001000`) and
`Dying(cause)` starts. If that call returns 0 (script absent/instantly
done) the unit is removed immediately; otherwise removal happens when the
dying state unwinds — the signal is the script thread completing after
setting **`FINISHED_DYING`** (data-side convention, confirmed in
`arasword.cob` Dying(); no dedicated engine opcode) [U-TAK17]. **Frozen
victims are never removed — they persist as statues.**

**Removal** (rk:230689 game_unit_remove_active @0x00512ae0): 60-tick fog
reveal, kill stats, and a mana bounty — TDF `mogriumbounty`
(unitdef+0x222) credited to the killer's pool; experience value at
unitdef+0x1c2.

**Corpse**: TDF `corpse` feature (unitdef+0x250) gated by the
script-overridable wreck nibble; a second feature slot at +0x252 holds the
petrified variant (TDF `stone=` in game data, e.g.
`stone=arasword_stone`). **`explodeas`/`selfdestructas` do not exist in
TA:K** — no such strings in the binary; death FX is the weapon
`explosionclass` only. `selfdestructcountdown` exists; self-destruct kills
with cause 5.

---

## 8. TA ↔ TA:K variance table

| Aspect | TA | TA:K |
|---|---|---|
| Acquisition cadence | deterministic round-robin, each unit ~1/30 ticks | RNG-paced (1/3 idle gate; combat AI every 3+rand(7) ticks) |
| Selection rule | rand(d²) min over ≤50 random-order candidates; good/bad buckets by badTargetCategory | combat-AI candidate ladder, approx-distance metric; per-slot AA preference |
| Radar | full radar/sonar/jammer/targeting-facility pipeline | parsed but vestigial — no detection layer feeds targeting |
| Vision | 32-wu skewed grids: explored bitmask + per-player counters + elevation mode | 32-wu fog bitmask vs live byte map, toggled by lobby "Line of Sight" |
| Cloak targeting | cloaked never in LOS → untargetable | no cloak exclusion found in targeting (fog-only?) [U-TAK2] |
| Aim scripts | per-slot `AimPrimary/…(heading, pitch)`, latch on return TRUE | shared `AimWeapon(yaw, pitch, slot)`; `WEAPON_READY` port; fire release via `WEAPON_LAUNCH_NOW` |
| Aim tolerance | `tolerance`/`pitchtolerance`, defaults 150/2000 | `AimTolerance`, pitch = tol/2, chassis gate max(tol, 0x200) |
| Resource gate | energy+metal full-cost stock check before fire, all-or-nothing drain after launch | mana check in the gate chain, charged at projectile spawn; veteran discount; auto slot-downgrade |
| Reload | exact ticks, ± veterancy (−30 %) and damage (+20 %) scaling | ticks + CRT-rand jitter ±J; `switchreloadtime` on weapon switch |
| Shot randomness | accuracy (turret, health/kills-scaled) + sprayangle (burst) via sim LCG | sprayangle via sim LCG; damage jitter + reload jitter + instakill rolls via CRT rand |
| Ballistic solver | closed-form quadratic in v², explicit two-root discriminant | `r = v²/(gCed)` form, low arc, `gravityadjustment` per weapon, substepped integration |
| Gravity | global 16.16/tick², default 8155 (=112 wu/s²), map OTA override; wind on ballistic/dropped | global at +0x19ecc (value unread), per-weapon gravityadjustment; no wind found |
| Guided | per-tick clamp toward target on bearing/pitch (turnrate/tick), burnblow overshoot detonation, cruise 700 wu | quaternion rotation of velocity by turnrate about cross axis |
| Beams | real flying projectiles (speed×duration tail), blockable in flight | instant effect emitters, no flight |
| Extra types | meteor, twophase, vlaunch, interceptor, stockpile | Remote Effect rings, Wandering, Melee; fatal error on unknown type |
| Splash falloff | **e + (1−e)(1 − d/r)², quadratic** (asm-proven) | **identical formula** (rk:249724) |
| Splash friendly fire | allies full damage, **shooter excluded** | allies full damage, **shooter included** |
| In-flight collision | enemy-only, per 16-wu cell, 2 occupants | per-substep behavior collision check (≤16 wu steps) |
| Damage table | [DAMAGE] keyed by target `objectname` (absolute replacement) | [DAMAGE] keyed by target `damagecategory` (fractional multiplier of default, inferred) |
| Armor | `damagemodifier` only while COB ARMORED and dmg<30000 | shield flag halving (shift elided); `damagemodifier` parsed, consumer unfound |
| Damage classes | kind 1 normal / 2 paralyze / 0xa heal / 0xb drown | class nibble: 1-3 normal(+FX), 4 paralyze, 5 freeze(+full dmg, terminal), 12 heal, 13 environmental, 14/15 chance-rolled instakill |
| Paralyze | damage = stun ticks, cap 1800, extendable sleep | same numbers (1800 cap), monarch accumulator special case |
| Veterancy | kills/5 → damage +6 %/lvl, defense −4 %/lvl, reload −6 %/lvl, accuracy divisor | veteran level → mana discount; COB VETERAN_LEVEL cosmetics |
| Death scripts | `Killed(severity, &wreck)` sync query, one execution | `Killed(&pct, &wreck, &cause)` all in-out, then `Dying(cause)` + FINISHED_DYING |
| Death explosion | explodeas / selfdestructas weapon detonation | none (FX class only); mogriumbounty to killer |
| Corpses | featuredead chain by wreckLevel; wreck erosion chain | corpse + stone (petrified) features; frozen statues persist forever |
| Impulse | none (COB HitByWeapon/RockUnit animation only) | same |
| Net authority | owner-authoritative; fire packet 0xd, damage 0x0b, death 0xc | owner-authoritative; 0x0B spawn (aim-angle high bytes), 0x08 hit, 0x09 death |

---

## 9. DELTA appendix — kbot `engine/sim` vs this spec

kbot facts verified read-only at HEAD (paths under
`~/go/src/github.com/coreprime/kbot`). kbot runs 40 Hz (`TickHz=40`,
`step.go:9-14`) and interprets FBI per-frame rates at ×30 (`meta.go:173`);
combat below is per the current code.

**Missing subsystems (whole features)**
1. **Vision/LOS/radar: absent.** `sightdistance`/`radardistance` are parsed
   into format structs but never reach `sim.UnitMeta`; acquisition is
   omniscient (`stance.go:189-211`). No cloak, jam, fog. (§2 is a new
   subsystem to build.)
2. **Paralyzer**: parsed, zero implementation.
3. **TA armor**: only [DAMAGE] `default` reaches the engine
   (`games/unitmeta.go:169` TA, `:132` TA:K) — no objectname table (TA), no
   damagecategory table (TA:K), no `damagemodifier`/ARMORED, no shield.
4. **Burst/sprayangle/accuracy**: `Burst` parsed but only gates manual-shot
   clearing (`step.go:1397`); no clones, no scatter — firing is fully
   deterministic (no combat RNG at all).
5. **Veterancy**: kill counters and every derived scaling absent.
6. **TA:K melee, damage classes, mana costs**: absent (grep-confirmed).
7. **explodeas/selfdestructas never populated** by the asset bridge —
   `Meta.Explode/SelfD` are only set in tests, so death blasts are
   zero-damage visual events in the live pipeline (`games/unitmeta.go`; the
   studio resolves explodeas separately for rendering only).
8. **Stances not seeded from FBI**: `standingmoveorder/standingfireorder`
   parsed (`formats/gamedata/ta/unit.go:73-74`) but dropped; every unit
   defaults Maneuver/FireAtWill (`world.go:829-842`).

**Behavioral divergences (same feature, different math)**
9. Acquisition: strictly-nearest deterministic scan every tick vs TA's
   staggered ~1 Hz stochastic `rand(d²)` with good/bad buckets, shootme,
   noChase, paralyzed-target exclusion; kbot Return Fire is an 8 s window
   after damage (`stance.go:27-40`) vs TA's event-driven two-tier
   retaliation with stance gating.
10. Splash: `detonate` applies **flat full damage** inside aoe/2 with **no
    falloff and no shooter exclusion** (`step.go:620-642`); death blasts use
    a **linear** falloff `1 − (1−e)·d/r` (`blast.go:32-55`). Ground truth is
    quadratic `e + (1−e)(1−d/r)²` in both engines, with TA excluding the
    shooter and using 3-D bbox distance.
11. Direct-vs-splash threshold: kbot switches on "has AoE" rather than the
    engines' `areaofeffect < 17` single-target rule.
12. Beams: kbot beams are instant single-target hits (`step.go:1336-1343`);
    TA beams are real projectiles with flight time, blockable, with beam
    length = speed×duration. (TA:K beams *are* instant — kbot's model matches
    TA:K better than TA.)
13. No mid-flight unit collision at all (`projectile.go`), vs TA per-cell
    enemy-only collision and TA:K per-substep checks.
14. Gravity: fixed 80 wu/s² default (`world.go:366-369`, never configured by
    the server) vs TA's 112 wu/s² map-overridable and TA:K's global ×
    per-weapon `gravityadjustment`; no wind.
15. Resource gate: kbot drains energy/metal stocks but **never blocks** the
    shot (`step.go:1288-1297`); TA blocks on either pool short (full-cost
    check), TA:K blocks on mana.
16. Reload: ms-domain timer (`lastFireMs + reload`), default 750 ms; no
    veterancy/damage scaling (TA), no jitter (TA:K), no
    reload-only-while-targeted rule (TA decrements only while the slot has a
    target).
17. Damage bookkeeping: kbot health is a 0-100 float bar scaled
    `dmg·100/MaxHealth` min 0.05 (`world.go:1757-1796`); the engines use raw
    s16 HP with integer truncation at every step — percent-bar rounding will
    diverge from tick-exact kill thresholds.
18. Aim: kbot re-aims on 512-unit drift or 1 s cadence and **fires anyway
    after 2× reload if the aim thread wedges** (`step.go:1544-1548`); TA
    never fires without the latch (return TRUE), and tolerance defaults
    150/2000 apply to turrets vs body — kbot applies `tolerance` only to
    aircraft yaw (`step.go:889-896`).
19. Ballistic lead: kbot solves nothing — `ballistic` shots get a fixed-slack
    lifetime and aim directly; TA solves the two-root arc with
    minbarrelangle acceptance and droop pre-compensation; TA:K solves
    `atan(r ± √disc)` low-arc.
20. Self-destruct: fixed 5000 ms fuse (`blast.go:17-27`) vs per-unitdef
    countdown × 1 s steps (+ rand(15) final tick in TA), and severity 100
    forced vs TA's overkill formula.
21. Killed severity: kbot passes killing blow as % of the bar
    (`world.go:1780-1792`); TA averages overkill % with the ~1 s-old health
    %; TA:K adds the +0x111 memory byte and passes cause; kbot's TA:K
    `Dying`/`FINISHED_DYING` wait (10 s timeout) matches ground truth in
    shape.
22. Corpses are render events only — no feature entity, no footprint
    blocking, no wreck HP/erosion chain, no reclaim yield.
23. RNG architecture: the engines' combat randomness is unsynced and
    owner-authoritative; kbot is lockstep-deterministic. Porting the formulas
    requires routing every random through kbot's world RNG in a canonical
    order (TA's LCG constants are already implementable; TA:K's CRT-rand
    call sites must be mapped to the shared stream).

---

## 10. Worked examples

### 10.1 TA — Peewee (ARMPW) firing on a Flash (ARMFLASH)

Data (`units/armpw.fbi`, `units/armflash.fbi`, `weapons/weapons.tdf [EMG]`):
Peewee weapon1 = EMG: `lineofsight=1, turret=1, range=180, reloadtime=0.4,
weaponvelocity=300, burst=3, burstrate=0.1, sprayangle=1024, areaofeffect=8,
weapontimer=1, tolerance=6000, [DAMAGE] default=8`. Flash: `MaxDamage=625`,
`Objectname=ARMFLASH`, no `damagemodifier`, script never sets ARMORED.
Assume both units 0 kills, Peewee full HP, cheats off, target in range.

Parse-time conversions: reload = 0.4×30 = **12 ticks**; burstrate = 0.1×30 =
**3 ticks**; weapontimer = **30 ticks**; velocity = 300×65536/30 = 655360 =
**10 wu/tick**; spray = ±512 (≈±2.8°).

Per-pellet damage pipeline (§5.1):
1. [DAMAGE] lookup key "ARMFLASH" → not present → base = default = **8**.
2. areaofeffect 8 < 17 → single-target path, multiplier = 1.0 → 8.
3. Attacker veterancy ×(100+6·0)/100 → 8.
4. Defender: not ARMORED → damagemodifier skipped; defender veterancy
   ×(25−0)·4/100 = ×1.0 → **8 HP per pellet**.

Volley timeline (turret handler, §3.1.4/§4.1): at tick T₀ the gates pass
(reload 0, range, energy/metal 0 cost, aim latch set, tolerance
|Δ| ≤ 6000). Launch spawns a static burst parent (counter 3); reload counter
← ⌊⌊100·12/100⌋·(120−20·1)/100⌋ = ⌊12·100/100⌋ = **12**. The parent emits
one flying pellet every 3 ticks — pellets at T₀+3, T₀+6, T₀+9, each with
bearing jittered ±512 and speed 10 wu/tick (at 100 wu range, ~10 ticks of
flight; enemy-only cell collision applies §4.1). Next volley fires at
T₀+12.

Kill arithmetic: 625 HP / 8 = 78.125 → **79 pellets**. 26 full volleys =
78 pellets = 624 damage → Flash at 1 HP; each surviving hit fires COB
`HitByWeapon` then `TakeDamage(hp·100/625)`. Volley 27 fires at tick
T₀+312; its first pellet (spawned T₀+315) kills. Ignoring flight time,
time-to-kill ≈ **315 ticks = 10.5 s** (add ~d/10 ticks of flight per
pellet; misses from spray lengthen this — spray makes the EMG's real DPS
stochastic).

Death (§7.1): killing pellet drives HP to 1−8 = −7. Overkill term =
⌊7·100/625⌋ = 1. prevHealthPct = the health % sampled ≤1 s before death —
if the last post-think sample caught the Flash at 49 HP, prev = ⌊49·100/625⌋
= 7, so `severity = clamp((1+7)/2, 1, 100) = 4` → `Killed(4, &wreck)`. A
standard corpse script returns wreck = 1 → feature `armflash_dead` spawns at
the exact position/orientation; severity > 0 → the Flash's `explodeas`
weapon detonates in place (splash per §5.1, shooter = the dead Flash's
player, excluded from its own blast). Peewee's kill counter +0xb8 → 1
(5 kills = veterancy level 1: +6 % damage, −4 % incoming, −6 % reload).

### 10.2 TA:K — two Aramon Swordsmen (ARASWORD) duel

Data (`unitscb/arasword.fbi`): `maxdamage=3000`, `damagecategory=Tier1`,
WEAPON1 Sword: `type=Melee, range=30, reloadtime=1.7, areaofeffect=24,
edgeeffectiveness=0.7, [DAMAGE] default=360, fort=0.5, factory=0.5,
stalwart=0.5, mechanical=0.75`. Reload = 1.7 s ≈ **51 ticks** (+ CRT-rand
jitter ±J [U-TAK4]). COB (`scripts/arasword.cob`): AimWeapon → WEAPON_READY
immediately; FireWeapon plays attack1/2/3 (`rand(1,3)`); attack1 sets
`WEAPON_LAUNCH_NOW` after ~586 ms ≈ **18 ticks** of swing.

Exchange timeline for swordsman A striking B (both fully built, 0 vet):
1. "Attack Melee" order: in-range check passes at ~30 wu
   (tile-approximate, §6); engaged flag set; swing gate `rand(3)==0`.
2. Slot tick (§3.2): minrange n/a, behavior instant → aim uses raw target
   position; aim counter set, COB `AimWeapon(yaw, pitch, 0)` → script sets
   WEAPON_READY; tolerance/chassis gates pass at contact range.
3. `weapon_fire`: reload ← 51 ± J; COB `FireWeapon(0)` starts the swing.
4. **T+~18 ticks**: script hits the contact frame, sets WEAPON_LAUNCH_NOW →
   fire-ready bit → melee contact via the shared detonation path.
5. Damage: aoe 24 ≥ 17 → **area path**, radius 12 wu. B's bbox gap d = 0 →
   w = 1.0. Table lookup: B's damagecategory "tier1" is not a key in the
   sword's table → default **360** (had B been a `mechanical` unit the 0.75
   multiplier row applies — inferred multiplier semantics [U-TAK11]); ±
   damage jitter; class = damagetype default = **1**. Any *other* unit
   (friend or foe, including A's allies — TA:K has no shooter exclusion,
   but note A itself is the attacker; whether A can splash itself inside
   12 wu follows TA:K's no-exclusion rule) within 12 wu of B takes
   `360·(0.3·(1−d/12)² + 0.7)` — e.g. at d = 6 wu: 360·(0.3·0.25+0.7) =
   **279**.
6. WeaponHit 0x08 applies: B.HP 3000 → 2640; COB
   `HitByWeapon(1, cos·400, sin·400, 360)`; blood FX scaled by damage;
   retaliation makes B target A (already fighting).
7. Repeat every ~51 ± J ticks (plus the rand(3) swing gate when the order
   loop re-arms). Swings to kill: ⌈3000/360⌉ = **9**. Nominal time ≈ 8
   reload cycles + windup ≈ 8·51 + 18 = **426 ticks ≈ 14.2 s**, spread by
   reload jitter and swing-gate stalls — a mirror-matched pair kills each
   other within a jitter window of swing 9.
8. Death: killing blow leaves HP = 2880 − 3240 → −240; overkill =
   ⌊240·100/3000⌋ = 8; `kill_pct = clamp(1,100,(8 + mem)/2)` with mem = the
   +0x111 accumulator [U-TAK16]. `Killed(&pct, &wreck, 1)` (script may
   override) → `Dying(1)` plays the death animation and sets
   FINISHED_DYING → removal → corpse feature `arasword_dead` (had the loser
   been petrified first: `arasword_stone`, and `cantbefrozen=1` makes class
   15 rolls skip it). No explodeas — TA:K has none.

---

## 11. Sandbox implementation notes

1. **Order of evaluation must be pinned** wherever the engines used unsynced
   RNG: recommend drawing TA spray/accuracy/randomdecay and TA:K
   reload/damage jitters from the shared world RNG in (unit id, slot,
   projectile id) order, and documenting the substitution as a deliberate
   fidelity deviation (bit-exactness vs the real engines is impossible
   anyway — they never were deterministic across machines).
2. TA's radar pipeline must be generalized from "local player" to per-player
   state (§2.1.4 landmine).
3. The `areaofeffect < 17 → single-target` rule and the quadratic falloff
   are shared by both engines and cheap to implement — highest-value fixes
   to kbot's damage model, along with TA's shooter-exclusion and the [DAMAGE]
   objectname table.
4. TA beams need the projectile treatment (speed, duration tail, in-flight
   blocking) — kbot's instant beam matches only TA:K.

## 12. UNKNOWN register & proposed experiments

TA:

| # | Unknown | Proposed experiment |
|---|---|---|
| U-TA1 | Radius flag routine auto-fire passes to `unit_find_best_attack_target` (sightdistance vs weapon range) | Craft a unit with sightdistance ≪ weapon range; place a target between the two radii with fire-at-will and no damage events; observe whether it auto-acquires (asm read of the caller frame at rc:4487 would also settle it) |
| U-TA2 | Writer/meaning of unit+0x111 bit 7 (excluded from LOS auto-target list) | Breakpoint write-watch on the byte in a debugger session; correlate with cloak/gadget states |
| U-TA3 | Global mode flag `0x37f30 & 4` bypassing shootme | Enumerate writes in asm; likely a scenario/cheat toggle |
| U-TA4 | `proj_weapon_los_check` internals (terrain-arc vs friendly blocking) | Read @0x0046b907 asm; or in-game: ballistic unit behind a ridge vs behind a friendly — which blocks acquisition? |
| U-TA5 | Source of the attack-order leash value (order+0x3e); role of FBI maneuverleashlength beyond the UI ring | Set maneuverleashlength extreme values; measure chase break-off distance |
| U-TA6 | Consumer of the "jammed" bit 10 | Trace radar blink rendering |
| U-TA7 | Weapon-slot +0x10 droop term provenance (muzzle/aim-from FPU calc) | Read the asm at weapon_init_slots @rc:82620; compare long-range artillery first-shot drop with/without tall muzzles |
| U-TA8 | Unit byte +0x110 bits 2-3 driving the 2000 default tolerance | Correlate with movement-class parse writes |
| U-TA9 | Exact OTA gravity → 16.16/tick² float conversion | Set map gravity to odd values; measure projectile drop per tick from a replay capture |
| U-TA10 | Ballistic root preference when both arcs valid; MAX elevation constant | Mortar-style weapon with minbarrelangle 0 and huge velocity at short range; observe arc chosen |
| U-TA11 | Bomb speed source field `*(unit->field_0+0x20)` | Compare bomb forward travel vs carrier speed at release across airspeeds |
| U-TA12 | Cheat names toggling ×2/÷2 damage bits | String-less; enumerate script word-writes |
| U-TA13 | HitByWeapon arg axis order (x vs z) | COB test script printing both args for a hit from due north |
| U-TA14 | Seen-set overflow double-damage (>20 units per blast) | Synthetic 25-unit cluster nuke test; count per-unit damage events |
| U-TA15 | Killed-with-sleep semantics for the wreckLevel out-param | Test COB that sleeps before returning; observe corpse type |

TA:K:

| # | Unknown | Proposed experiment |
|---|---|---|
| U-TAK1 | Combat-AI priority ladder details (0x33/200 thresholds, 3-5× air ratios) — sub-agent-sourced | Re-read rk:~10798 region directly |
| U-TAK2 | Cloak exclusion from targeting (none found) | Cloak a unit next to an enemy with fire-at-will; see if it is attacked |
| U-TAK3 | Veteran mana-discount constant `_DAT_006188b8` | Read .data at the VA in the PE; or meter mana drain per shot across veteran levels |
| U-TAK4 | Reload-jitter and damage-jitter half-ranges J (FPU-elided) | Record 100 inter-shot intervals / damage values for one weapon; fit the uniform width |
| U-TAK5 | Engine plumbing WEAPON_LAUNCH_NOW port → slot fire-ready bit 0x10 | Trace the COB port-write handler for the port index |
| U-TAK6 | Gravity global numeric value; ballistic scale C = `_DAT_005eba78`; radian→binary conversion | Read .data; or drop test: measure projectile Δvy per tick |
| U-TAK7 | `lobpreferred` arc-selection effect | Weapon with lobpreferred toggled at mid range; observe arc |
| U-TAK8 | Ballistic/Dropped bomb specifics | Read the 0x005f3ac4 vtable members |
| U-TAK9 | LOS-beam damage cadence (per-tick vs one-shot over holdtime) | Meter HP loss per tick under a flame weapon |
| U-TAK10 | Wandering projectile per-projectile LCG seed origin | Read proj+0x2e init in the spawn path |
| U-TAK11 | [DAMAGE] value semantics (multiplier of default vs absolute) and the hashed key being damagecategory | Test weapon with `mechanical=2` (or =720) vs default=360 against a mechanical unit; the observed damage disambiguates both questions at once |
| U-TAK12 | Consumer of unit `damagemodifier` (+0x17e); shield `__allshr` shift amount | Damage a unit with damagemodifier 0.5 / shield flag set; compare |
| U-TAK13 | (folded into U-TAK12) | — |
| U-TAK14 | Freeze thaw (none found — terminal?) | Freeze a unit and wait; also check class-5 flag decay in long games |
| U-TAK15 | Construction-decay constant `_DAT_005ebfc8` | Interrupt a build; time HP/progress decay |
| U-TAK16 | The +0x111 recent-damage byte in kill_pct | Kill identical units with slow chip vs one-shot overkill; compare Killed pct |
| U-TAK17 | Dying/FINISHED_DYING engine signal (thread completion vs port) | Test COB Dying that never sets FINISHED_DYING; does the corpse hang? |

Shared: exact conversion constants asserted from asm (65536/30, 65536/900,
π/180, 10430.378) were byte-verified in TA only; TA:K's equivalents are
inferred from the identical ÷30 in SetMaxReloadTime and should be spot-checked
against the icd asm when its parse-time asm is annotated.
