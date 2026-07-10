# Special Mechanics Specification — TA & TA:Kingdoms

Phase 1E of the KBot Sandbox lockstep-fidelity program. This document pins the
"special" mechanics of both engines — transports, capture and ownership
transfer, reclaim/resurrect/repair, veterancy, cloak, stockpile/anti-nuke,
kamikaze/self-destruct, and the TA:K spell layer (mana pools, auras, heal,
paralyze, conversions) — from the annotated decompiles, so the sandbox
simulation can be made tick-exact against the real games.

Sources of truth, in order of authority:

1. **TA decompile** — `TABoneyards-Recompile/totala/recomp/src/recomp.c`
   (byte-identical recompile of TotalA.exe 3.1c), cross-checked against
   `totala/asm/TotalA.labeled.intel.s` and constants read from
   `totala/pe/TotalA.original.exe`. The C decompile **silently drops some x87
   instructions**; every float constant below was re-read from the asm or the
   PE `.rdata`.
2. **TA:K decompile** — `Kingdoms-Recompile/icd/recomp/recomp.labeled.c`
   (KINGDOMS.icd), asm in `icd/asm/`, constants from `icd/pe/` section dumps.
3. **Game data** — FBI/TDF/COB from the flattened installs.

Anchor notation: `(rc:NNNNN fn @0xVA)` = TA `recomp.c` line; `(rk:NNNNNN fn
@0xVA)` = TA:K `recomp.labeled.c` line; `(asm 0xVA)` = labeled-asm virtual
address. Sibling specs: substrate.md (tick/RNG/fixed point), combat.md
(damage pipeline, cloak-vs-LOS, stockpile firing), economy.md (resource
axes, build applicators; its §3.4–§3.8 are the primary reference for TA
repair/reclaim/capture/resurrect economics — restated here only where this
document adds mechanics detail). UNKNOWNs are cross-referenced `[U-…]` and
collected in §11 with proposed experiments.

**Annotation-name warning.** Verified mislabels relied on below — TA:
`sim_ftol_min1` @0x0042999e is the reclaim damage-chunk calculator;
`unit_complete_capture` @0x00413a42 is construction-complete;
`order_selfdestruct_exec` @0x004028b6 is the **Attack_Kamikaze** exec while
the real SelfDestruct countdown exec is the function annotated
`order_move_exec` @0x00401b1f; `order_patrol_exec` @0x00402341 is the
BuildWeapon (stockpile) exec; the VTOL_Pickup exec is annotated
`order_transport_unload_step` (rc:9448); `order_transport_load_step`
(rc:8314) is VTOL_LandIfCan, **not** a transport order; `unit_try_reclaim_tick`
@0x00413d47 is the repair tick; `unit_is_being_reclaimed` @0x0042bb2f is the
fire-at-will auto-engage gate. Bindings were byte-verified against the static
order-type descriptor tables in `.rdata` (stride 0x19: exec fn at +0x4, name
at +0x15; tables at 0x4fe480/0x4fe6c0/0x4fe9c8, registered via
@0x0042bdb0). TA:K: `game_unit_advance_experience` @0x00429d90 is
add-HP/build-progress (not XP); `game_unit_apply_damage` @0x00429af0 is the
build applicator; `unit_get_vision_range` @0x005193c0 is the veteran
multiplier helper; `game_unit_is_valid_transport_target` @0x00519d40 is the
repair/assist target predicate; `game_cmd_rotate_to_face` @0x004017e0 is the
SelfDestruct countdown exec; `game_order_convert_execute` @0x004068b0 is a
terrain-build order, not mind control; `net_send_entity_attack_target`
@0x0051b4f0 is the transport attach/detach (wire 7) sender.

**Corrections to earlier specs recorded here** (ground truth superseding):

1. combat.md §8 lists TA:K death explosion as "none (FX class only)" — wrong.
   TA:K **parses `EXPLODEAS` → unitdef+0x1b6 and `SELFDESTRUCTAS` →
   unitdef+0x1ba** (rk:162989, 0xd8-byte weapon records) and fires them from
   `game_unit_remove_active` @0x00512ae0 via `game_unit_fire_weapon_type`
   @0x0052ac00 (rk:250254): death cause 5 selects selfdestructas, every other
   cause selects explodeas (§6.2).
2. combat.md U-TAK2 ("no cloak exclusion found in TA:K targeting") is
   resolved: the cloaked-state bit is **unit+0x114 bit 2**, not +0x130, and
   it IS tested in auto-targeting (`game_find_best_attack_target` rk:7084,
   `game_unit_select_attack_target` rk:9530) and eight other consumers (§5.2).
3. combat.md §8's TA:K veterancy row ("mana discount + cosmetics") is
   incomplete — TA:K veterancy also scales damage dealt ×vet and damage
   taken ÷vet through the per-tick accumulators unit+0xe0/+0xe4 (§4.2).

---

## 0. Shared conventions

| Fact | TA | TA:K |
|---|---|---|
| Unit record | stride 0x118; kills u16 at +0xb8; buildFrac f32 at +0x104 (0 = complete) | stride 0x138; XP s32 at +0xf0, kills s16 at +0xfe; buildFrac f32 at +0x108 |
| Carrier links | parent ptr +0x86, hold head +0x8a, sibling +0x8e, piece byte +0xf9 (0xff = hold) | parent +0xa8, child head +0xac, sibling +0xb0, piece s8 +0x112 (−1 = hold) |
| Hidden-in-hold | unit+0x110 bit 17 (byte +0x112 bit 1), set iff piece == 0xff | unit+0x130 bit 15 (0x8000), set iff piece == −1 |
| Ownership transfer | destroy + respawn in the new owner's slot range (§2.1) | destroy + respawn; remote owner via wire 0x13 (§2.2) |
| Magic instant kill | damage ≥ 30000 skips armored halving (rc:72045) | value 30000 in command packets, same convention |
| Special wire msgs | type 10 attach (7 B), 0x14 capture-transfer (24 B), 0x0f feature-consumed (6 B) | type 7 attach (7 B), 0x11 state-flags (4 B), 0x13 conversion (21 B) |

Both engines are owner-authoritative (combat.md §0): the machine owning the
acting unit computes the mechanic and replicates results. Every RNG draw
below is on the unsynced sim MINSTD stream unless marked CRT.

---

## 1. Transports

### 1.1 TA

#### 1.1.1 FBI parse (rc:23400–23990)

- `transportsize` → **byte** unitdef+0x22a, default 0 (rc:23534).
- `transportcapacity` → **byte** unitdef+0x22b, default 0 (rc:23537).
- **`transmaxunits` and `transportmass` DO NOT EXIST in TotalA 3.1c** — a
  binary string scan of the exe finds zero occurrences of either key. Any
  parser modeling them (kbot does) is parsing phantoms.
- `canload` → unitdef+0x245 bit 8 (rc:23724; tested as byte +0x246 & 1);
  `cantbetransported` → +0x245 bit 19 (rc:23769; byte +0x247 & 8);
  `isairbase` → +0x241 bit 9 (rc:23635; byte +0x242 & 2); `canfly` → +0x241
  bit 11 (byte +0x242 & 8); `floater` → +0x241 bit 19 (byte +0x243 & 8).
- Movement-class copy (rc:23825–23844 @0x0042e7df): FootPrintX →
  unitdef+0x14a, FootPrintZ → +0x14c, maxwaterdepth → +0x1be,
  **minwaterdepth → +0x1c0 (default 0xd8f0 = −10000)**. `minwaterdepth < 0`
  ⇔ "not a ship" — this is the sea/ground cargo gate below.
- Model-derived: unitdef+0x16e = model max vertex Y (unit height, 16.16),
  +0x170 its integer short; +0x180 = FootPrintZ×16 wu integer short;
  +0x21c = cruisealt s16.

#### 1.1.2 Load-eligibility gate — `unit_can_load_check` @0x0045f0bf (rc:72007–72027)

Command-issue-time only (called from the cursor/action pickers, rc:33988,
34036, 34159, 34245, 34349). Returns 1 iff ALL of:

1. passenger NOT cantbetransported;
2. transport canload;
3. `unit_count_passengers(transport) < transportcapacity` — strict `<`;
   the count (@0x0045f0a1, rc:71992) walks the +0x8a/+0x8e chain counting
   nodes whose parent (+0x86) == transport;
4. passenger has a move controller AND
   `passenger FootPrintX (+0x14a) ≤ transport transportsize (+0x22a)`;
5. passenger movement substate `(+0x110 & 3) != 2` (not flying) [U-TA7];
6. transport canfly **OR** passenger `minwaterdepth < 0` — sea/ground
   transports can never load ships;
7. passenger's top above water: `sealevel<<16 < passengerHeight(+0x16e) +
   passenger.y(+0x6e)`;
8. passenger fully built (`+0x104 == 0.0f`).

**Attach-time enforcement is much weaker** (§1.1.4): capacity/size are NOT
re-checked at attach; ground-transport COB scripts are the practical limit.

#### 1.1.3 Order executors

Return-code protocol of `unit_order_process_tick` @0x0042bbb1 (rc:31982):
0 = reset state, 1 = state++, 2/4 = stay, 3 = retry in 0x1e+rand(0xf) ticks,
5/8 = remove order, 6 = requeue at tail, 9 = set fail bit then retry in
0x1e+rand(0x1e), 7 = clear all orders. `order+6` = wake-event mask [U-TA1].

**Ground_Pickup** @0x00405078 (rc:3111–3168) — ground AND sea (one shared
executor pair; the differences are purely data-driven):
- state 0: transport must canload; if `target footprintX (+0x7e) >
  transportsize` → "Unit is too large to transport", order removed.
- state 2: COB call `TransportPickup(targetUnitId)` (rc:3130), retry
  counter++, 15-tick pending timer. **The attach itself is performed by the
  transport's COB script** via the attach-unit opcode — there is NO engine
  distance check and NO engine pickup range for ground transports; the
  effective pickup radius is wholly script + move-arrival determined.
- state 4: `target+0x86 != 0` → done; >2 retries → fail (9); else re-issue
  the approach move.

**Ground_Unload** @0x004051a2 (rc:3173–3227):
- state 0: passenger = chain head `*(transport+0x8a)`; COB
  `TransportDrop(passengerUnitId, (xInt<<16)|zInt)` (rc:3194–3197) — the
  drop position packed as two int16 world coords.
- state 2: if transport canhover, the approach move radius =
  `ftol(FootPrintZ×16 × 1.5)` wu (double 1.5 @0x4fe930; the ×1.5 is an
  x87 multiply dropped by the decompile, recovered from asm
  0x405212–0x405239); else radius 0. Detach is done by the COB drop-unit
  opcode.

**VTOL_Pickup** @0x0040c205 (rc:9448–9578) — the Atlas path:
- Global gates each tick: target alive; target not submerged
  (`targetHeight + target.y > sealevel<<16`); **`transport+0x8a != 0` →
  mission failed (rc:9472): an air transport with ANY passenger cannot run
  pickup ⇒ VTOL transports carry exactly one unit — transportcapacity is
  irrelevant to them.**
- state 0: canfly required; `transportsize < target footprintX` → "Unit is
  too heavy to transport", fail.
- state 1: approach sub-order at altitude = cruisealt (+0x21c), range 0x30
  (48 wu).
- state 2: COB query `QueryTransport(out piece)` — returns the attach piece.
- state 3: COB `BeginTransport(passengerHeight_16.16)` (replicated to the
  lobby, rc:9508–9510); descend to altitude = −(pieceOffsetY integer part).
- state 4: **engine attach**: `unit_send_load_order(target, transport,
  piece, 0)` (rc:9535); climb back to cruisealt.

**VTOL_Unload** @0x0040c49b (rc:9584–9708):
- state 0: approach drop point at cruisealt, range 0x140 (320 wu).
- state 1: drop cell per axis = `(orderPos + fp×(−0x80000) + 0x80000) >>
  0x14` (fp = passenger footprint +0x7e/+0x80 — footprint-centred cell);
  `map_unit_can_land_at(passengerDef, 0, cell, 1)` must pass, else "Unable
  to unload unit" (9). Descend to altitude = passenger height integer
  (+0x170).
- state 2: re-validate landability; COB `EndTransport(0,0)`; **engine
  detach** `unit_send_load_order(passenger, 0, 0xff, 1)` — released at the
  slaved position; climb out.

#### 1.1.4 Attach/detach core — `unit_send_load_order` @0x0045fbf8 (rc:72610)

The ONLY mutation path (used by transports, factories' getbuilt, repair
pads, capture force-detach, save restore, mission scripts). Preconditions:
passenger alive (+0x110 & 0x10000000) and not 0x20000000, **passenger's own
hold empty (+0x8a == 0 — a loaded transport cannot itself be loaded)**;
if attaching: transport alive, ≠ passenger, **transport not itself carried
(+0x86 == 0 — no nesting)**. Broadcasts a **7-byte wire type 10 packet**
`{u8 10, u16 passengerId, u16 transportId (0 = detach), u8 piece (0xff =
hold), u8 bits}` then applies locally via `unit_process_load_order`
@0x0045fc97 (rc:72651):

- If free: leave the map sector list; if carried: unlink from the old
  parent's chain.
- `passenger+0xf9 = piece`; attach: `+0x86 = transport; +0x8e = old head;
  transport+0x8a = passenger`; hidden bit 17 = (piece == 0xff). Detach:
  links zeroed, bit 17 cleared, re-prepended to the sector list.
- Move-controller byte +0x2e bits 0–1 := `bits & 3` [U-TA3].
- If the parent is not an airbase (`!(+0x242 & 2)`): passenger's orders are
  cleared and a **BeCarried** order installed (@0x0042987f, rc:29951).
  BeCarried exec @0x004026b8: returns done when +0x86 == 0; otherwise
  clears weapon targets once, then idles on a 10-tick poll.

COB opcodes (interpreter @0x00494374, vtable 0x4ff5e8):
- `0x10083000` attach-unit (unitId, piece, extra) → @0x004588e8: requires
  target alive and unattached (or already mine) → `unit_send_load_order
  (unit, self, piece, extra)`. **No distance or capacity check.**
- `0x10084000` drop-unit (unitId) → @0x00458943: requires `+0x86 == self`,
  then `map_unit_can_land_at(def, id, currentCell, 1)`; **drop silently
  fails on unlandable terrain**.
- `0x10044000` get-value = "is unitId in my hold"; `0x10045000` = id of my
  carrier or 0.

#### 1.1.5 Passenger state while carried

- **Position slaving** per tick in `unit_move_update_waypoint` @0x0042ce0f
  (rc:33286–33329): pos = `unit_cob_piece_world_pos(parent, piece)`;
  floaters clamp `y = max(pieceY, (sealevel − waterline) << 16)`;
  heading/pitch slaved to the piece; controller speed/velocity copied from
  the parent.
- Because `unit_set_position_and_facing` @0x0045fb4b 
  still refreshes the footprint plot cells on cell change, **carried units
  keep stamping footprints at the slaved position and remain
  splash-damageable** (`proj_splash_damage_scan` @0x0046b119 reads plot
  cells). Sector-list insertion is skipped while carried, but
  `map_area_iterate_units` @0x00456ef6 (rc:65377) explicitly walks passenger
  chains too.
- **Carried units tick fully** — COB, orders, weapons all run
  (`sim_tick_all_players_units` iterates the whole array); only orders are
  pinned by BeCarried and the move-anim rate forced to 0 (rc:33343).
  No carried-bit exclusion exists in target acquisition [U-TA2].
- Net: carried units serialize 1 flag bit + 15-bit transport id + 8-bit
  piece instead of position (rc:72905–72931); receivers re-apply via
  `unit_process_load_order`.

#### 1.1.6 Death cascade — `unit_process_death_msg` @0x0045c710 (rc:69909–69917)

- A dying carried unit detaches first (`unit_send_load_order(self, 0, 0xff,
  1)`).
- A dying transport drains its hold: `while (+0x8a) {
  unit_apply_damage(killer, headPassenger, 30000, reason); detach head; }`
  with `reason = ((deathMsg[10] & 0xf0) == 0x30) ? 3 : 6` — **death reason
  6 = died-with-transport**; self-destruct-class deaths (3) propagate as 3.
- No unload-on-death; no commander special case — a carried commander dies
  by the same 30000-damage path and then runs its own death consequences.

### 1.2 TA:K

#### 1.2.1 State-flag byte correction (gates everything)

`unit+0x114` is a **state-flag byte**, not a "transported" field. It is set
exclusively through `game_unit_set_state_flags` @0x0051e4d0 (rk:240259),
which fires COB callbacks and broadcasts **wire type 0x11** (4 bytes:
`{u8 0x11, u16 unitId, u8 newFlags}`; receiver = dispatch case 0xf,
rk:195949). Bits: 0 = Activated (COB Activate/Deactivate), 1 = Armored
state (gates the `damagemodifier` +0x17e 16.16 multiply on incoming damage
< 30000, asm 0x51a182–0x51a19a), **2 = CLOAKED** (§5.2), 3 =
working/building (clear fires StopBuilding), 4 = load/interaction lock
(required clear on both sides of can-load; setter unlocated [U-TAK1]).
Being-transported is the separate link mechanism below.

#### 1.2.2 FBI parse (rk:162264–162465)

`transportsize` → u16 +0x240, `transportcapacity` → u16 +0x242,
`transportsizecapacity` → u16 +0x244, `transportedsize` → u16 +0x246,
`transportdistance` → u16 +0x23e, `cantransport` → +0x264 bit 9,
`cantbetransported` → +0x264 bit 19, `isairbase` → +0x260 bit 9,
`commander` → +0x264 bit 18, `cantbecaptured` → +0x264 bit 20.

#### 1.2.3 Triple capacity gate — `game_unit_can_load_unit` @0x00519f50 (rk:237382)

All must hold:

- transport & candidate alive (+0x130 & 0x1000000), not dying (& 0x1000),
  fully built (+0x108 == 0.0f), both +0x114 bit 4 clear;
- **same player** (player-record pointer equality) with type 1|2 — TA:K
  transports never load allies' units;
- candidate not canfly, not cantbetransported, has a COB context, movement
  substate (+0x130 & 3) ≠ 2;
- transport has cantransport;
- **per-item size**: `candidate.transportedsize ≤ transport.transportsize`;
- transport canfly OR `candidateDef+0x194 (s16) < 0` (the minwaterdepth
  analogue — FBI key unidentified [U-TAK2]); candidate above sea level;
- **count**: `game_unit_count_passengers` (+0xac/+0xb0 chain walk)
  `< transportcapacity`;
- **summed size**: `Σ passengers' transportedsize + candidate.transportedsize
  ≤ transportsizecapacity`.

#### 1.2.4 Attach/detach — wire type 7

Sender @0x0051b4f0 (rk:238269), applier `game_unit_reparent_cmd`
@0x0051b5a0 (rk:238316, dispatch case 5): 7 bytes
`{u8 7, u16 childId, u16 parentId (0 = detach), s8 piece, u8 modeBits}`.
Guards: child alive, child has no own children (+0xac == 0); parent alive,
≠ child, not itself carried (no nesting). Attach links the +0xa8/+0xac/
+0xb0 chain; hidden bit 0x8000 iff piece == −1; non-airbase parents give
the child a BECARRIED order (@0x004d49f0, rk:179461). Position slaving:
`game_unit_update_move_position` @0x004dad30 (rk:184556) hard-slaves
pos/rotation to `unit_get_piece_world_pos/rotation(carrier, piece)` every
move tick.

Order machinery is data-driven (typetable order scripts: `Move_Seek_Pickup`,
`VTOL_PICKUP`, `VTOL_StepOut`, `BECARRIED`, `GROUND_UNLOAD`, `VTOL_UNLOAD`);
the C primitives:
- **Pickup** @0x0041a680 (rk:19312): validates via can-load (fail →
  UNITCHATTER_CANNOTTRANSPORTTARGET); approach until `dist² ≤
  transportdistance²`; multi-pickup queues VTOL_PICKUP for a *random* other
  unit ordered onto the same transport; final attach = wire 7 with piece −1
  (hidden).
- **Unload** @0x00408d50 (rk:6106): requires cantransport; move within
  transportdistance of the drop point; `game_check_placement_valid` on the
  passenger footprint at tile (pos >> 20), retry + UNITCHATTER_TARGETBLOCKED
  on fail; 15-tick unload anim; then `net_send_entity_position(passenger,
  dropPos)` + wire-7 detach. Multi-passenger drops stagger by
  `(rand(3)+1+rand(3))·0x10 + min(passengerCount,6)·(X/2)` ticks.
- COB: `EndTransport` fired on cantransport units at landing (rk:16423);
  `BeginLanding` exists.

#### 1.2.5 Death cascade (cause 8) — `game_apply_unit_death` @0x00512860 (rk:230604)

While `victim+0xac != 0`: synthesize a child kill packet (wire 9) with the
same killer fields, corpse 0, **death cause 8** ("my carrier died") and
recurse. A head child that survives (has a Dying script) is force-detached
via a 30000 command packet + wire-7 detach.

---

## 2. Capture and ownership transfer

### 2.1 TA capture — `order_capture_exec` @0x0040352e (rc:1894–2017)

Economics in economy.md §3.6; mechanics restated exactly:

**Gates** (state 0): capturer cancapture (+0x245 bit 12); target must NOT
itself have cancapture ("That unit cannot be captured" — this is why
Commanders are uncapturable); target fully built.

**Capture time**, computed once at state 0 (asm 0x4037e3–0x403879;
constants .rdata 0x4fe90c = 30.0, 0x4fe908 = 0.0005, 0x4fe904 = 1/140,
0x4fe900 = 150.0; all fields the *target's*):

```
T0 = ftol(BCE·30·0.0005 + BCM·30·(1/140) + 150)   = ftol(0.015·BCE + (3/14)·BCM + 150)
T1 = min(T0, 1800)                                  # 60 s cap
T2 = ((curHP + maxdamage) · T1) / (2·maxdamage)     # unsigned int div — damaged targets up to 2× faster
T  = ((targetKills/5 + 10) · T2 · 10) / 100         # signed int div — +10% per 5 target kills, UNCAPPED
```

**Range gate** (state 1): `hypot(Δx,Δz)>>16 − ftol(hypot(cap+0x7e,cap+0x80))
+ ftol(hypot(tgt+0x7e,tgt+0x80) · (−8.0 @0x4fe8e8)) ≤ capturer
builddistance (+0x212)` (asm 0x403705–0x403759) [U-TA6]. On pass, COB
`StartBuilding(bearing − heading)`.

**Tick loop** (state 4): target being nanolathed (+0x110 & 0xc) → pause
0x1e ticks, progress preserved; else `order+0x36 += 2` per 2-tick visit
until ≥ T; nanolathe beam each visit; capturer decloak-hold = clock+900.
**No resource cost; no per-tick range recheck; no decay.** Multiple
capturers run independent timers (no stacking); first to finish wins.

**Transfer** (state 5) — `unit_morph_or_capture(target, newOwner, 0)`
@0x0045e097 (rc:70990): ownership transfer is **destroy + respawn** (unit
ids are per-player slot ranges, substrate.md §1.4):
- Remote destination: **24-byte wire 0x14** `{u8 0x14, u32 destDpid, u16
  unitNetId, i32 ftol(buildFrac), i32 HP, u32 unit+0x64, u16 unit+0x68,
  u8×3 activation bytes}`, then kill the local copy with
  `unit_apply_damage(0, unit, 30000, reason 4)`.
- Local destination: `unit_spawn` in the new owner's range; copied state =
  HP, buildFrac, the +0x64/+0x68 pair, 3 activation bytes. **COB VM
  restarts from scratch; orders NOT preserved; the kills counter is NOT
  preserved.** Old unit killed with **death reason 4** (= captured OR
  given-away — the share-units path uses the same function). Reasons 4/5/9
  suppress wreck + Killed script (rc:69812–69836).

### 2.2 TA:K conversion (mind control) — wire 0x13

Weapon TDF: `weapontype=Line of Sight, subtype=mindcontrol` (behavior
vtable 0x5f3a90) or `weapontype=Remote Effect, subtype=mindcontrol` (ring,
vtable 0x5f3974). Sibling subtypes `turntostone` (0x5f3a5c) /
`turntofrozen` (0x5f3a28) share the same hit-roll shape.

**Per-hit roll** — `game_projectile_acquire_target_cb` @0x0052da10
(rk:252452, asm 0x52da99–0x52dae4). Immune: same owner; no COB context;
**commander flag (+0x264 bit 18)**; not fully built; **being carried
(+0xa8 ≠ 0)**; **cantbecaptured (+0x264 bit 20)**. Then:

```
level     = clamped veteran level of the TARGET (§4.2)
threshold = min((level + 16) · 5, 99)                 # 80% at L0 … 99% at L≥4
roll      = crt_rand()·100 / 0x8000                    # uniform 0..99, CRT stream
convert iff roll < (int)(threshold · falloffFactor)    # falloffFactor = AoE edge falloff arg [U-TAK9]
```

**Veterancy makes special weapons MORE likely to stick** — the threshold
grows with the target's level (asm 0x52df76–0x52df8a; same ladder in the
turntostone/turntofrozen callbacks @0x0052dca0/@0x0052df00).

**Transfer** — `game_unit_interact_or_convert` @0x00514da0 (rk:232355) =
destroy + respawn under the new owner:
- Remote new owner: **21-byte wire 0x13** `{u8 0x13, u16 unitId, u32
  newOwnerPlayerId, s32 (int)buildRemaining, s32 HP, u32 unit+0x7c, u16
  unit+0x80}` [U-TAK10], then kill the local copy (command 6, 30000).
- Local: `game_spawn_unit` @0x00512060 with the same type at the same
  position; standing-order bits reset from unitdef defaults; HP,
  buildRemaining, +0x7c/+0x80 copied; the +0x114 flag byte is re-applied
  through two `set_state_flags` calls (**re-fires COB Activate on the new
  body**). **Accumulated XP (+0xf0) is NOT transferred** — a converted
  unit loses its veterancy.
- Same transfer path serves unit sharing (@0x004b6a80, rk:154708) and
  mission scripting.

---

## 3. Reclaim, resurrect, repair (TA)

Economics in economy.md §3.4–§3.5, §3.8; the lockstep-relevant mechanics:

### 3.1 Unit reclaim — ground @0x004038b5 (rc:2019), VTOL @0x0040eb20 (rc:11604)

Gates (`unit_weapon_can_capture_check` @0x0045efb8, rc:71942): reclaimer
canreclamate (+0x245 bit 10); target `(+0x110 & 3) != 2`; target **NOT
cancapture** (Commanders unreclaimable); ownership NOT checked (own and
enemy alike). Damage chunk computed once by the mislabeled `sim_ftol_min1`
@0x0042999e (asm 0x4299a3–0x429a1f; constants 10.0f @0x4ff258, 300.0f
@0x4ff254; asm-verified this pass):

```
chunk = max(1, ftol( ((builderKills + 5)/5) · builderWorkertime · targetMaxdamage · 15
                     / (max(targetBuildcostmetal, 10.0f) · 300.0f) ))
```

`(kills+5)/5` is a plain integer division = **1 + kills/5** — the
reclaimer's veterancy MULTIPLIES the drain rate (×2 at 5 kills, ×3 at 10;
one extraction pass mis-summarized this as "+20%/level" — the asm is
unambiguous: `movzx eax,[ecx+0xb8]; add eax,5; idiv 5`). The 32-bit imul
chain wraps for extreme modded stats [U-TA5]. Baseline (0 kills):
`workertime·maxdamage/(20·BCM)` per pulse.

Tick loop (every 2 ticks): range recheck `hi32(Δx²)+hi32(Δz²) ≤
(targetRadius(+0x184) + builddistance)²` (ground; VTOL omits the radius
term); accumulator `order+0x3a += 2`; when **> 14 — i.e. every 16 ticks —
apply `unit_apply_damage(builder, target, chunk, reason 5)`** and reset.
The chunk is sized for 15 ticks but applied every 16: an intentional-looking
**off-by-one the sandbox must replicate**. Reason-5 damage passes normal
armor/veterancy defender scaling. No resources move during the drain;
credit lands at death (rc:70039–70043): `metalGain += (1 − victimBuildFrac)
· victimBuildcostmetal` — **float add, metal only, no energy**. Reason 5 =
no wreck, no Killed script, normal kill credit.

### 3.2 Feature reclaim — ground @0x00403b60 (rc:2130), VTOL @0x0040e913 (rc:11498)

Gate: featuredef flag +0xfe bit 7 = FBI `reclaimable`; LOS at order
creation. **Featuredef field-offset trap:** the parser stores FBI `metal` →
featuredef+0xf0 and `energy` → +0xec (rc:18845–18850), while the econ
helper *annotations* are swapped — the function annotated "metal_add"
credits the ENERGY axis. Verified end-to-end: reclaim refunds
featuredef+0xf0 into the metal accumulator and +0xec into energy.

Duration seeded once at approach-complete (asm 0x403cd1 / 0x40ea72):
`ticks = ftol((metal + energy)·0.5 + 15)` ground (+15 @0x4fe910);
`+ 30` VTOL (@0x4fe90c). Counts down 2 per 2-tick visit; **interruption =
nothing gained** (all-or-nothing). Payout on completion
(`featuredef_unit_reclaim_attempt` @0x0041a1a7, rc:19297): **lump sum of
both resources** into the production accumulators (settle-clamped —
over-cap is wasted), then the cell anim plays `seqnamereclamate`, the
feature is removed, and MP broadcasts **6-byte `{u8 0x0f, u8 0xff, u16
tileX, u16 tileY}`**.

### 3.3 Resurrect — EXISTS. `order_resurrect_exec` @0x00403d89 (rc:2224–2415)

Fully wired in 3.1c; exactly one stock unit has `canresurrect=1`
(CORE Necro, `units/cornecro.fbi`). Target must be a reclaimable feature;
unit type recovered by truncating the wreck name at `_` ("ARMPW_DEAD" →
"ARMPW"). Duration (asm 0x4040c6–0x4040ec, double 0.3 @0x4fe918):
`ticks = ftol(0.3 · buildtime / float(builderWorkertime/30))` (integer
division inside the float), decremented 1/tick. **No resource cost.**
Completion: `unit_spawn` for the resurrector's owner, **buildFrac = 0
(fully built), HP = 1** (rc:2377–2378); the wreck's stored +0x64/+0x68
pair is copied (same pair capture preserves); feature freed + wire 0x0f;
auto-queues a repair order on the new unit.

### 3.4 Repair — core tick @0x00413d47 (rc:14664–14695)

`rate = float(builderWorkertime/30)` (integer division), then

```
hpAmt = min(1, ftol((maxdamage·rate − 1)/buildtime + 1))     # ceil idiom
eAmt  = min(1, ftol((rate·buildcostenergy − 1)/buildtime + 1))
if energy axis accepts eAmt: unit_apply_damage(builder, target, hpAmt, kind 10)
```

⇒ effectively **+1 HP/tick (30 HP/s) at 1 energy/tick for any builder with
workertime ≥ 30**; full-stops while the energy axis stalls. Kind 10 heal
bypasses armor/veterancy, clamps at maxdamage. Self-heal (`healtime`):
every 8th tick, same path, `rate = healtime·8/30` — Commander regeneration
drains energy (economy.md §3.4).

### 3.5 TA:K equivalents

TA:K reclaim/repair/heal run through the mana build applicators
(economy.md §5.3–§5.6). Deltas from TA worth pinning here: **TA:K feature
reclaim yields NOTHING** (the featuredef `energy` field +0x128 is parsed
but the reclaim path credits no pool — vestigial; see world.md §2.4);
repair is price-clamped, never slowed; `healtime` self-regen is free,
every 8 ticks, `HP/s = maxHP·healtime/buildtime` (rk:240150–240157,
amount per pulse = healtime·8/30 via double @0x5f3210). Priest healing is
the AdjustJoy aura (§7.4), paid from the player pool.

---

## 4. Veterancy

### 4.1 TA — kills counter, six consumers

**Storage**: u16 kills at unit+0xb8. **Level L = kills/5** (integer),
capped at 5 in consumers (a1)–(a3), **uncapped** in (a5)/(a4). **Increment**
(`unit_process_death_msg` rc:69948–69952): killer +0xb8 += 1 when the
victim's last-damager unit ptr is valid AND victim fully built AND victim
owner ≠ killer's player. Credited for death reasons 1/2 (weapon/paralyzer)
and 5/6 (reclaim/transport-cascade, unless killer slot == 10 or == victim
owner); NOT for 3 (self-destruct), 7 (isfeature), 4/8/9. NOT preserved
across capture. Save/restored verbatim.

Consumers:

| # | Effect | Formula | Anchor |
|---|---|---|---|
| a1 | Damage dealt | `dmg · (100 + 6·min(L,5)) / 100` (integer) | rc:80243 weapon_compute_damage @0x0046ae80 |
| a2 | Damage taken | after armored `(dmg·damagemodifier)>>16`: `final = (25 − min(L,5))·dmg·4/100` = 100−4L % | rc:72040 unit_apply_damage @0x0045f174 |
| a3 | Reload | `reload = ((100 − 6·min(L,5))·reloadTicks/100) · (120 − 20·HP/maxHP)/100` | rc:82690 weapon_tick_all_slots |
| a4 | Accuracy | `spread = accuracy + 0x800 − (HP<<11)/maxHP`; `v = kills/12` **uncapped**; **iff v ≥ 2: spread /= v**; bearing/elev each += rand(spread) − spread/2 | rc:82316 weapon_fire_burst @0x0046d5a3 |
| a5 | Capture resistance | capture time × `(10 + kills/5)/10`, **uncapped** (§2.1 T) | rc:1998 order_capture_exec |
| a6 | Target leading | iff **kills ≥ 6** (strict > 5) and weaponvelocity ≠ 0 and target moving, non-cruise weapon: aimPoint += targetVel · (dist/projVel) · 0.8 (0xcccc/0x10000) | rc:72342 unit_weapon_resolve_target_pos @0x0045f5f8 |

**COB never sees it**: GET_UNIT_VALUE 32 (VETERAN_LEVEL) falls through the
switch (cases 1..0x14 only) and returns 0 in TA 3.1c
(@0x00458016, rc:66408–66531). UI: "Veteran" label at kills ≥ 5. No
sight/radar bonus exists.

### 4.2 TA:K — experience points, multiplicative accumulators

**Storage**: s32 XP at unit+0xf0; float override +0xf4 (0.0 = normal,
nonzero = force max level and use the raw float as the multiplier); s16
kills +0xfe (stats only). **Award — kill credit only** (rk:230689–230755,
`game_unit_remove_active` @0x00512ae0): for death causes {1,2,3,7,8,0xE,
0xF}, if killer valid, victim fully built, killer slot ≠ victim owner ≠
slot 10: `killer.XP += victimDef.experiencepoints` (FBI, +0x1c2, **default
666**, rk:162312) and `killer.kills += 1`. Player score += victim
experiencepoints; the killer's player pool also gains the victim's
`mogriumbounty` (+0x222). **No XP for damage dealt.**

**Level** (@0x00519310, rk:236610): `noveteran` (+0x268 bit 4) → 0; else
override ≠ 0 → g_max_level; else `level = min(XP / ownExperiencepoints,
g_max_level)` — integer division, **each unit levels against its own
experiencepoints value; no threshold table**. `g_max_level` @0x006188bc
**initial 10** (console "VetMax").

**Multiplier** (@0x005193c0): `vet = 1.0 + level·K`, **K = 0.1** (float
@0x006188b8, console "VetMul") — 1.0 … 2.0 at L10.

Consumers:
1. **Mana discount**: `cost = ManaPerShot / vet` of the firing unit
   (@0x00531ea0, rk:255398).
2. **Damage dealt ×vet, damage taken ÷vet**: each sim tick, phase B of the
   econ pass rebuilds per-unit accumulators from base then multiplies —
   `unit+0xe0 (attack mult) ×= vet; unit+0xe4 (armor mult) ×= vet` (asm
   0x51d566–0x51d582; bases at +0xe8/+0xec [U-TAK8]). Consumed in
   `game_weapon_fire_at_target` @0x0052a330: `damage = tableDmg · falloff ·
   attacker+0xe0; if (target+0xe4 > 0) damage /= target+0xe4`, then the
   ±15% CRT jitter (combat.md §5.2.3). Auras multiply the same accumulators
   (§7.4) — **veterancy and auras stack multiplicatively**.
3. **Projectile model swap**: weapon `veteranmodel` (+0x4c) replaces
   `model` when firer level ≥ weapon `veteranlevel` (+0x50, default 10)
   (rk:254921, use rk:251262/251480/251554).
4. **Special susceptibility**: the min(5·(L+16),99) stick chance (§2.2) —
   levels make mindcontrol/stone/freeze MORE likely to stick.
5. **COB GET 0x20 (VETERAN_LEVEL)** returns the clamped level (rk:226471) —
   unlike TA.
6. Wire: level serialized in 4 bits in the 0x2C entity list (rk:240714).

**Refuted** (searched, absent): heal-on-level-up, maxHP growth, reload
scaling, monarch spell unlocks.

---

## 5. Cloak

### 5.1 TA

Full spec in combat.md §2.1.6 (state bits, decloak-hold setters) and
economy.md §1.5 (drain). Lockstep summary: stance +0x110 bit 11; actual
state +0x10e bit 2; per-settle (1 s) all-or-nothing energy drain of
`cloakcost`/`cloakcostmoving` (truncated); decloak-holds: fire +600, repair
+150, build/assist/reclaim +300 (all set by the §2/§3 loops above), enemy
within mincloakdistance +90. Taking damage does NOT decloak. Cloaked units
never enter LOS → untargetable.

### 5.2 TA:K — corrected model

- Stance = +0x130 bit 9 (cloak-on order); **actual cloaked state = unit+0x114
  bit 2** (set through `set_state_flags(4, on/off)` → COB events + wire
  0x11).
- Drain tick (`game_unit_tick_action_state` @0x00401160, rk:128–170): if
  stance set and the **unit's PRIVATE mana pool** (+0xd8, §7.1) ≥ cost →
  cloak on and consume; cost = `cloakcost` (+0x19a) stationary /
  `cloakcostmoving` (+0x19e) when moving bits +0x130 & 0xc — both stored
  **pre-multiplied by 1/30** at parse (double @0x5f25d8), so the drain is
  per-tick. On shortfall: decloak + a **0x5a (90-tick) re-cloak lockout**
  via unit+0xcc.
- **Cloak IS a targeting exclusion** (corrects combat.md U-TAK2): +0x114
  bit 2 is tested in `game_find_best_attack_target` (rk:7084),
  `game_unit_select_attack_target` (rk:9530), melee validity (rk:2580,
  2947), the four VTOL attack execs, VTOL move, hold-fire fire gating
  (rk:198742), tile-blocking exemption (rk:208808), and minimap hiding
  (rk:210658).

---

## 6. Stockpile / anti-nuke, kamikaze, self-destruct

### 6.1 TA

#### 6.1.1 Stockpile build — BuildWeapon exec @0x00402341 (rc:1007–1062)

Weapon TDF: `stockpile` → weapondef+0x111 bit 28, `targetable` → bit 29,
`interceptor` → bit 30, `coverage` → dword +0xe0 (raw wu) (rc:24644–24753).
Per-slot stock = byte at `unit+0x1e + 0x1c·slot`, **cap 200** (rc:1020).
Progress += 5 per 5-tick step against total = reload ticks (+0xe4), paying
energypershot/metalpershot prorated per step through the dual-axis
demand writer (stall → retry in 10 ticks; whole build costs exactly one
shot's E+M) [U-TA4 for the exact per-step rounding]. Firing a stockpile
weapon requires stock > 0 and decrements it by 1 — no E/M charge at fire,
no veterancy reload scaling (combat.md §3.1.7).

#### 6.1.2 Interception pipeline

- **Acquisition** (`proj_find_untracked_target_in_range` @0x0046d33e,
  rc:82156–82195, called instead of unit targeting for interceptor slots):
  requires slot stock > 0; scans **all live projectiles** for: enemy owner;
  projectile's weapon has `targetable`; and a **2D SQUARE box test
  `|Δx| ≤ coverage AND |Δz| ≤ coverage`** (coverage << 16; X/Z only — not
  circular, not 3D); skips candidates already tracked by any other
  projectile (+0x56 scan) — two anti-nukes never double-target one missile.
- **Fire** (vlaunch handler @0x0046d914, rc:82485–82494): re-acquires at
  fire time (no candidate → no launch); the interceptor projectile homes on
  the live target projectile (+0x56 tracking, @0x0046bcf5) and detonates
  within the weapon's areaofeffect.
- **Chain detonation** (`proj_splash_damage_scan` @0x0046b119,
  rc:80477–80517): when a detonating projectile's weapon is interceptor,
  ANY other projectile (targetable or not) with 3D
  `dist² < areaofeffect²` — **FULL aoe, not aoe/2** — gets
  `proj_detonate(other, 0)` + two 0x0e broadcasts [U-TA8]. The nuke then
  explodes with its own full AoE at the interception point.
- `antiweapons` FBI flag (+0x241 bit 29) is **UI-only** (coverage circle
  drawing, dashed at 0 stock, rc:53354–53374); interception never checks it.

#### 6.1.3 Kamikaze — order-driven only

Parse: `kamikaze` → +0x241 bit 28, `kamikazedistance` → u16 +0x218
(rc:23751–23757). **No passive proximity auto-detonation exists.** The
attack cursor on a weaponless kamikaze unit resolves to order
**Attack_Kamikaze** (rc:34324); fire-at-will auto-engage acquires targets
normally (the kamikaze bit bypasses the weapon check in
`unit_find_best_attack_target`, rc:5933). Exec @0x004028b6 (rc:1307–1376,
asm 0x402953–0x40299e): every call refreshes the order position from the
live target; state 0 issues a move with **goalRadius = max(kamikazedistance,
16) wu** (asm clamp `cmp ax,0x10; jae`); arrival (pathfinder goal-radius,
2D — not a per-tick 3D check) appends a **SELFDESTRUCT** order; move-fail →
order fails.

#### 6.1.4 Self-destruct countdown — exec @0x00401b1f (rc:605–650)

Counter from FBI `selfdestructcountdown` = **unitdef+0x245 bits 20–22
(3-bit, default 5)** (rc:23772–23782). Nonzero: one speech per 30-tick
step; the final step's timer = rand(15); exhaustion (or countdown == 0 in
FBI, e.g. the Roach) → `unit_apply_damage(self, self, 30000, reason 3)`.
Death reason 3 → `proj_fire_from_weapon_slot(unit, 1)` @0x0046bc96
(rc:80963–80979): detonates **selfdestructas (+0x224)**; every other death
detonates **explodeas (+0x220)**. Cancel plays speech 0x17 and aborts
cleanly.

### 6.2 TA:K

- `selfdestructcountdown` → **unitdef+0x264 bits 21–23, value `atoi & 7`,
  default 2 when absent** (rk:162484). UI command @0x0048e280 toggles a
  SELFDESTRUCT typetable order (queued order → remove; else issue +
  "SELF_DESTRUCT_ENGAGED").
- Countdown exec @0x004017e0 (rk:525): `order+0x52 = countdown`; **30 ticks
  per step (TA pacing)**, then a rand(15) jitter tick, then a command
  packet (self, self, 30000, **cause 5**). Countdown 0 → immediate.
- **selfdestructas/explodeas EXIST** (correction 1 above): parse rk:162989
  → +0x1ba/+0x1b6; `game_unit_remove_active` @0x00512ae0 fires
  **selfdestructas for cause 5, explodeas for all other causes** through
  @0x0052ac00 (rk:250254) at the unit's position (gated on corpse type > 0,
  fully built).
- Cause-5 visual decay: component +0xc0 ramp `1.0 − 0.03/tick` (float
  0x3CF5C28F @0x5f03cc), ~33 ticks, ending in final removal (+0x130 |=
  0x20000000) — the same shrink machinery the freeze/statue path uses.
- **Kamikaze**: `kamikaze` → +0x260 bit 28, `kamikazedistance` → u16
  +0x236 (rk:162459). Consumers: auto-engage gate (rk:6776), combat-ready
  collection (rk:13149), action picker → order script `ATTACK_KAMIKAZE`
  (rk:187609), UI red circle of radius kamikazedistance when an EXPLODEAS
  exists (rk:180835). The trigger sequence lives in the data-driven order
  script [U-TAK3]; the final kill necessarily runs the cause-5 path
  (→ selfdestructas).
- No stockpile/interceptor layer exists in TA:K (no `stockpile`/
  `interceptor`/`coverage` weapon keys; BuildWeapon exists in the mission
  table but the anti-nuke pipeline does not).

---

## 7. TA:K spell layer

### 7.1 Two mana pools — unit-private vs player

**Unit-private pool**: `unit+0xd8` = current, `+0xdc` = max
(clamped-add helper @0x00401100). FBI `MaxMana` → def+0x1a2;
`ManaRechargeRate` → def+0x1a6 stored **×(1/30)** at parse (double
@0x5f25d8) (rk:162306–162308). Init (asm 0x511c90): **current = 0, max =
MaxMana — casters spawn EMPTY and charge up.** Recharge every tick while
active and fully built: `+0xd8 += rate/30`, clamped — **recharge is free
(never debits the player pool)**. Drained by: spells (below) and cloak
(§5.2).

**Player pool** (ptr at player+0x10c; struct `{+0 current, +4 cap, +8
build-throttle ratio, +0xc income accum, +0x10 spent accum, +0x14 disable
[U-TAK6], +0x18 lifetime double}`): fed by `mogriumincome` (flat, or
×sacred-site multiplier for 'S'-yardmap units — world.md §2.5), drained by
builds/heals through the throttle ratio `pool[2] = min(1, pool/demand)`
(economy.md §4).

**Spells are weapons**: no dedicated cast/summon order classes exist (the
full mission typetable was dumped — TA-style names only, plus
AttackSpecial/Paralyze). `ManaPerShot` → weapon+0xd4 raw float (rk:254570).
Aim gate: `weapon_check_aim_tolerance` @0x0052fff0 (rk:254158) refuses to
aim unless `cost ≤ unit+0xd8`. Consumption at projectile spawn
(@0x00530220, asm 0x5302c7–0x5302d6): `try_consume(&unit+0xd8, cost)` —
**the PRIVATE pool, not the player pool**, cost already veteran-discounted
(÷(1+0.1L)). Spell weapon types (parser @0x00530780, rk:254512):
mindcontrol, turntostone, turntofrozen, lightning, earthquake, hailstorm,
Remote Effect rings, paralyzer.

**Summons have no FBI lifetime** — exhaustive string scan found no
lifespan/lifetime/duration/expire unit key. Timed death = the standard
SelfDestruct mission seeded from `selfdestructcountdown` (§6.2); summoned
units are built through the normal build path (player mana pays).

### 7.2 Paralyze

- Paralyzer weapons deliver command class 4; value = weapon damage (halved
  by armored-state first if < 30000). `game_unit_apply_paralyze`
  @0x0051a660 (rk:237645, asm 0x51a6b8–0x51a6d1): guards active, not dying,
  owner type 1|2, not `immunetoparalyzer` (+0x260 bit 26). **The
  accumulator lives on the ORDER, not the unit or player**: if the current
  mission is a Paralyze order → `order+0x4e += amount`; else queue a new
  Paralyze order carrying the amount.
- Paralyze mission step @0x00402170 (rk:1056, mislabeled "start_build"):
  clamp `order+0x4e` to **0x708 = 1800 ticks (60 s)**; per iteration clear
  weapon targets, drop move target, sleep min(remaining, 30), decrement,
  hold `unit+0x114 |= 0x10`; at ≤ 0 clear the flag and end — the value is
  a decaying tick count.
- A paralyzed under-construction unit bleeds build progress **0.5/tick**
  (self-damage 1 × double −0.5 @0x5ebfc8, rk:1129–1150).
- Monarchs are protected only by the commander-flag immunity in the special
  projectile callbacks — plain paralyzer weapons affect them normally.

### 7.3 Monarch death = defeat — gated on the lobby option

`game_send_unit_kill` @0x00512610 (rk:230593–230598): if the victim (or an
attach-chain parent) has the FBI `commander` flag (+0x264 bit 18), AND the
synced **MonarchDeath lobby option == 1** (registered rk:129212; 0 =
"Monarch Expendable"), AND owner type ∈ {1,2}, AND not campaign type 1 →
`game_kill_player_units(victimOwner)` — every unit the player owns dies.

### 7.4 Auras — AdjustArmor / AdjustAttack / AdjustJoy

FBI child sections of UNITINFO (rk:162903–162918, loader @0x005182b0):
blocks at def+0x1c6 (Armor) / +0x1da (Attack) / +0x1ee (Joy); layout
`{+4 Adjustment f32 default 1.0, +8 Radius int, +0xc EdgeEffectiveness
f32, +0x10 AffectsEnemy bool, +0x11 affects-self (1 for Armor/Attack, 0
for Joy)}`.

Applied in phase B of the econ tick @0x0051d3e0 (rk:239726–239756) for
every active fully-built unit, radius = `Radius << 16`:

- **AdjustArmor** (every tick, cb @0x0051f5d0): eligible targets get
  `target+0xe4 ×= factor`.
- **AdjustAttack** (every tick, cb @0x0051f6b0): `target+0xe0 ×= factor`.
- **AdjustJoy = the healing aura, every 30 ticks only** (`tick % 0x1e ==
  0`), cb @0x0051f7b0, two passes: count eligible built targets (N), then
  heal each via the add-HP applicator with `amount = factor/N` →
  **HP += maxHP·(factor/N)/buildtime**, mana paid by the AURA OWNER's
  player pool at `pool[2]·(factor/N)·buildcost/buildtime`.
- **Falloff polarity is INVERTED vs every other falloff in either engine**:
  `factor0 = Edge + (1−Edge)·(dist_wu/Radius)` with `dist_wu =
  sqrt(dx²+dz²)·(1/65536)` (float @0x5ebbf8) — **full effect at the EDGE;
  `EdgeEffectiveness` actually weights the CENTER.** Then `factor =
  factor0·Adjustment` for Joy (affects-self 0), or `factor = 1 +
  (Adjustment−1)·factor0` for Armor/Attack.
- Because +0xe0/+0xe4 are rebuilt from base every tick before veterancy
  and auras multiply in, all such buffs stack multiplicatively and expire
  instantly when out of range.

### 7.5 Firestarter and burning (sim-relevant fire)

- `firestarter` → weapon flags +0xc8 bit 8 (rk:254875). AoE splash passes
  the bit to per-tile feature damage (rk:249812; combat.md §5.2.2).
- Feature/tile damage @0x004961a0 (rk:126094): `indestructible` featdef
  skipped; **flamable featdef + firestarter bit → IGNITE**; else tile
  damage accumulates until featdef `damage` HP → destroy. Feature damage is
  host-authoritative: clients request via wire 0xD, host broadcasts
  destroy/ignite/replace via wire 0xC.
- Ignition @0x00494b40 (rk:125111): needs `seqnameburn`; burning instance
  (max 0x800) gets spread countdown = `sparktime/2 + rand(sparktime/2)`.
- Spread @0x00495110 (rk:125372), host-side only: 7×7 box —
  flamable + `rand(100) < spreadchance` → ignite; then 5 steps along the
  **wind vector** (world.md §2.6) with the same roll → ignite downwind;
  featdefs with a `BurnWeapon` section spawn it as a projectile — **burning
  damages nearby units via BurnWeapon**, there is no other per-tick burn
  damage. Burn-out retypes the tile to featdef+0x12e.

---

## 8. Oddball flags (parse-verified one-liners)

TA (`unitdef_parse` region): `teleporter` → +0x241 bit 13, **parsed, no
consumer** (a Teleport order type + cursor exist but never gate on the
flag) — vestigial; `istelepathic` **not parsed at all** (no string in the
exe); `showplayername` → +0x245 bit 17, parsed, no consumer; `digger` →
+0x241 bit 30, render-only (sprite sink/darken); `hoverattack` → +0x241
bit 27 — flying unit attacking ground picks the AirToGroundHover order
(orbit) instead of strafe (rc:34310); `isfeature` → +0x241 bit 24: on
build/spawn completion the unit dies with **reason 7, severity 0, wreck
level 1 → featuredef from FBI `corpse` (+0x1bc) directly** — the
dragon-teeth wall conversion; it is an ordinary targetable unit until then
(rc:14551, 69675, 69812, 69739); `istargetingupgrade` → +0x241 bit 10: an
active, powered (+0x10e bit 0) building with it sets player flag +0x79,
whose sole consumer adds **radar-blip contacts as auto-target candidates
when the LOS pool is empty** (rc:5567, 5650–5668) — radar-dot targeting.

TA:K: `teleporter` → +0x260 bit 13, parsed, **no consumer** (vestigial;
`cursorteleport` is an asset only).

---

## 9. TA ↔ TA:K variance table

| Aspect | TA | TA:K |
|---|---|---|
| Transport capacity | count-only: `count < transportcapacity` + per-item `FootPrintX ≤ transportsize`; **transmaxunits/transportmass do not exist** | triple gate: per-item `transportedsize ≤ transportsize`, `count < transportcapacity`, `Σ transportedsize ≤ transportsizecapacity` |
| Air transports | exactly 1 passenger (hard +0x8a == 0 gate); engine attach at COB-queried piece | capacity-driven; attach piece −1 (hidden) |
| Whose units loadable | own (order-driven); no ally loading path found | **same player only** (pointer equality gate) |
| Pickup range | ground: none (COB-determined); VTOL: 48 wu approach / 320 unload | `transportdistance` FBI field, dist² test |
| Attach wire | type 10, 7 B, piece 0xff = hold | type 7, 7 B, piece −1 = hidden |
| Carried units | fully tick, splashable (footprint stamped), no targeting exclusion found | hard-slaved to piece; +0x130 bit 15 hidden; conversion-immune |
| Transport death | passengers killed 30000, reason 6 (3 if self-destruct) | child kill packets, cause 8; Dying-script children force-detached |
| Capture/conversion | timed channel, free, T = f(BCE,BCM,HP,kills); target-cancapture immune | per-hit chance roll min(5·(L+16),99)%·falloff; commander/carried/cantbecaptured immune |
| Ownership transfer | destroy+respawn; wire 0x14 (24 B) for remote; kills lost | destroy+respawn; wire 0x13 (21 B); XP lost |
| Unit reclaim | damage pulses (reason 5) every 16 ticks, chunk ×(1+kills/5); credit (1−frac)·BCM metal at death | no unit-reclaim damage channel (builder reclaim = build regression) |
| Feature reclaim | lump metal+energy on completion, all-or-nothing | **yields nothing** (featuredef energy vestigial) |
| Resurrect | Necro: 0.3·buildtime/(workertime/30) ticks, free, HP=1 | Resurrect mission exists in the typetable; no consumer pinned |
| Veterancy currency | kills; L = kills/5 | XP = Σ victims' experiencepoints; L = XP/own-ep (default 666) |
| Veterancy effects | +6%/L dmg, −4%/L taken, −6%/L reload (cap 5); accuracy ÷(kills/12); capture ×(10+kills/5)/10; leading at ≥6 kills | ×(1+0.1L) dmg dealt, ÷(1+0.1L) taken (via +0xe0/+0xe4); spell cost ÷(1+0.1L); model swap; +stick-chance; COB sees level |
| Cloak pays from | player energy, per-second all-or-nothing | unit-private mana, per-tick, 90-tick relock on shortfall |
| Cloak vs targeting | cloaked never in LOS → untargetable | +0x114 bit 2 tested in acquisition/melee/VTOL/hold-fire |
| Stockpile/anti-nuke | full pipeline: 200 cap, square coverage box, chain-detonate full aoe | absent |
| Kamikaze | Attack_Kamikaze order → move to max(kamikazedistance,16) wu → SELFDESTRUCT | ATTACK_KAMIKAZE data-driven script → cause-5 path |
| selfdestructcountdown | 3-bit, default 5, 30 ticks/step + rand(15) | 3-bit, default 2, 30 ticks/step + rand(15) |
| Death blast selection | reason 3 → selfdestructas (+0x224), else explodeas (+0x220) | cause 5 → selfdestructas (+0x1ba), else explodeas (+0x1b6) |
| Paralyze accumulator | victim stun field, cap 1800 ticks | Paralyze ORDER +0x4e, cap 1800 ticks; +0x114 bit 4 held |
| Defeat trigger | commander death (game-type-gated) | monarch death iff MonarchDeath lobby option == 1 |
| Heal aura | none | AdjustJoy every 30 ticks, inverted falloff, owner's player pool pays |

---

## 10. DELTA appendix — kbot `engine/sim` vs this spec

Verified read-only at kbot HEAD (paths under
`~/go/src/github.com/coreprime/kbot`). Architecture caveat: even
implemented mechanics depend on `sim.UnitMeta` fields that kbot's native
FBI bridge (`games/unitmeta.go:47-107`) never populates (`TransportSlots`,
`Explode`/`SelfD`, `CommandFire`, costs…) — the converter that filled them
was extracted out of the repo (commit `f90a64c`), so the native provider
path produces units without them. Phase-0 consistency risk.

1. **Transports** (the most complete special): `engine/sim/transport.go`.
   Divergences: (a) kbot parses **phantom `transmaxunits`/`transportmass`**
   (`formats/gamedata/ta/unit.go:37-39`) and flattens TA's model into a
   uniform slot count (`internal/studio/unit.go:566-577`) — TA is
   count+size gates, TA:K is the triple gate; (b) no size gating at load
   (`loadable()` checks alive/finished/mobile/ground only); (c) **carrier
   death drops cargo alive** (deliberate, `transport.go:166-171`) vs TA's
   30000/reason-6 cascade; (d) COB contract is BeginTransport/EndTransport
   only — no QueryTransport/TransportPickup/TransportDrop, no engine-vs-COB
   attach split; (e) carried units are order-inert AND damage-immune —
   TA's are splashable and fully ticking.
2. **Self-destruct**: fixed 5000 ms fuse (`blast.go:17-18`) vs per-unitdef
   3-bit countdown × 30 ticks + rand(15); kill routed as severity-100
   normal death vs TA's 30000 self-damage reason 3 (which selects
   selfdestructas and suppresses nothing else); `Meta.SelfD/Explode` never
   resolved from FBI in-repo.
3. **Capture**: parsed flags only (`ta/unit.go:69-70`), no order kind, no
   ownership transfer machinery at all.
4. **Reclaim/resurrect**: no wreck/feature entities exist in the sim world
   (corpses are render events), so the whole channel — chunk damage,
   16-tick cadence, (1−frac)·BCM credit, lump feature yield, Necro
   resurrect — is absent.
5. **Veterancy**: nothing — no kill counters, none of TA's six consumers,
   none of TA:K's accumulator scaling.
6. **Cloak**: not even parsed into the typed schema; no visibility model to
   hang it on (combat.md §9 item 1).
7. **Stockpile/anti-nuke**: parsed and exported to studio JSON, but the sim
   implements only commandfire; no stock counter (nukes fire off reload
   alone), no interceptor-vs-projectile targeting, coverage unused,
   `istargetingupgrade` unparsed.
8. **Paralyze**: flag parsed, zero implementation (combat.md §9 item 2).
9. **TA:K conversion/mind-control**: nothing (needs the missing ownership
   transfer of item 3).
10. **TA:K mana**: kbot models mana only as a side-level pool
    (`world.go:346-350`, `step.go:118-150`) — no unit-private pool, no
    manapershot aim gate, no veteran discount, no Adjust auras (typed in
    the schema at `tak/unit.go:64-82` but unconsumed).
11. **Kamikaze**: not parsed, not implemented.
12. **isfeature**: untyped (Remaining map only), documentation classifier
    only — no death-to-feature conversion.
13. **Firestarter**: visual effect classification only; no ignite/spread/
    BurnWeapon sim.

---

## 11. Worked examples

### 11.1 TA — a builder captures a Flash

Flash (`units/armflash.fbi`): BCE = 870, BCM = 106, maxdamage = 625;
assume current HP = 400 and 0 kills.

- `T0 = ftol(0.015·870 + (3/14)·106 + 150) = ftol(13.05 + 22.7142… + 150)
  = ftol(185.76) = 185` ticks; T1 = 185 (< 1800).
- `T2 = (400 + 625)·185 / (2·625) = 189625/1250 = 151` (unsigned div,
  truncates).
- `T = ((0/5 + 10)·151·10)/100 = 15100/100 = 151` ticks ≈ 5.0 s.
- The capturer's kills are irrelevant; a 25-kill *target* stretches it:
  `((5 + 10)·151·10)/100 = 226` ticks.

### 11.2 TA — Necro reclaims a Flash wreck, then resurrects one

`armflash_dead` (features/corpses/arm_corpses.tdf): metal = 85, no energy
key (0). Reclaim duration = `ftol((85 + 0)·0.5 + 15) = ftol(57.5) = 57`
ticks; on completion the Necro's owner gains a lump 85 metal
(settle-clamped). Resurrect instead: Necro workertime = 160 → `rate =
160/30 = 5` (integer); Flash buildtime = 1676;
`ticks = ftol(0.3·1676/5.0) = ftol(100.56) = 100`; result: a fully built
Flash at HP 1, free, wreck consumed, repair order auto-queued.

### 11.3 TA:K — level-3 caster fires a 60-mana spell at a level-4 enemy

- Caster private pool must hold ≥ cost before the weapon will aim:
  `cost = 60 / (1 + 0.1·3) = 46.15…` (float divide).
- At projectile spawn 46.15 mana is consumed from unit+0xd8 (player pool
  untouched).
- If the weapon is mindcontrol and the victim (level 4, not commander, not
  carried, not cantbecaptured) is hit with edge falloff 1.0:
  `threshold = min(5·(4+16), 99) = 99` → converts on `crt_rand()·100/0x8000
  < 99` — 99%. A level-0 victim would be 80%.
- On success the victim is destroyed and respawned under the caster's
  player with HP/buildRemaining copied and **XP zeroed**.

---

## 12. UNKNOWN register & proposed experiments

TA:

| # | Unknown | Proposed experiment |
|---|---|---|
| U-TA1 | order+6 wake-mask bit semantics (0xe8 / 0x100e8 / 0x100ea; bit 0x10000 clears weapon targets) | Decode the dispatch loop rc:32002–32023 against the unit event word +0xba; instrument a debug build |
| U-TA2 | Carried-unit targetability/LOS: no bit-17 exclusion found in acquisition or `player_collect_units_in_radius`; `proj_weapon_can_fire_at_unit` only partially audited | Load a Flash into an Atlas next to an enemy fire-at-will turret; observe acquisition and hits |
| U-TA3 | attach-unit 3rd argument → move-controller +0x2e bits 0–1 meaning (2 = flying observed) | Survey stock COB attach-unit call sites for pushed values; write-watch the byte |
| U-TA4 | BuildWeapon per-step E/M rounding (`__ftol` pairs at rc:1043–1046 elided by the decompiler) | Dedicated asm pass over 0x4023a5–0x402400; or meter stockpile E drain per 5-tick step at odd energypershot values |
| U-TA5 | Reclaim-chunk 32-bit imul overflow behaviour for extreme modded stats | Synthetic unitdef with workertime·maxdamage·15 > 2³¹; compare chunk |
| U-TA6 | Writers of unit+0x7e/+0x80 and unitdef+0x184 (geometry fields in the capture/repair/reclaim range gates) | Trace load-time model processing; they are model-derived, not FBI-parsed |
| U-TA7 | Writer/meaning of movement substate `(+0x110 & 3) == 2` (excluded from every build/load interaction) | Write-watch the two bits across takeoff/landing |
| U-TA8 | Interception 0x0e broadcast field semantics (proj+0x1c/+0x28 vectors) | Wire capture of a two-client anti-nuke intercept; not needed for lockstep (both sides run the chain rule) |

TA:K:

| # | Unknown | Proposed experiment |
|---|---|---|
| U-TAK1 | unit+0x114 bit 4 (load/interaction lock) setter — no `set_state_flags(0x10)` caller located outside the paralyze mission | Asm sweep for push 0x10 before the setter; correlate with pickup/paralyze states in game |
| U-TAK2 | `can_load`'s `candidateDef+0x194 s16 < 0` gate — FBI key unidentified (minwaterdepth analogue?) | Read the parse region between turninplacerate and cloakcost writes; or test loading a ship onto a ground transport |
| U-TAK3 | ATTACK_KAMIKAZE / SELFDESTRUCT order-script bodies (data-driven typetable) — exact kamikaze trigger vs kamikazedistance | Dump the order scripts from TAK game data; or measure detonation distance in game |
| U-TAK4 | Remote Effect (ring) mindcontrol callback wiring — shares @0x0052da10 by call-site uniqueness, not instruction-traced | Trace the 0x5f3974 vtable slot +4 update path |
| U-TAK5 | Resurrect mission consumer (name exists in the typetable; no executor pinned) | Search the typetable registration for RESURRECT's C primitive; test a modded canresurrect unit |
| U-TAK6 | Player pool +0x14 (income disable) writer | Enumerate writes; suspect a scenario/cheat flag |
| U-TAK7 | `mogriumbounty` destination pool `*(slot+0x2510)` — identity with the main pool at player+0x10c unproven | Compare pool pointer values in a debugger; or meter mana after a bounty kill |
| U-TAK8 | Base accumulators unit+0xe8/+0xec — initialization (presumed 1.0 at spawn) and non-tick writers | Read the spawn init path @0x00512060; write-watch |
| U-TAK9 | The falloffFactor arg fed to the special stick-chance callbacks (pushed by the AoE walk) — literal source untraced | Trace `game_kill_entity`'s callback invocation; or meter conversion rates at AoE edge vs center |
| U-TAK10 | Wire 0x13 fields unit+0x7c (u32) / +0x80 (u16) — sit in the orientation block; exact semantic unverified | Byte-compare a converted unit's orientation pre/post transfer across two clients |
