# Economy & Construction Specification — TA & TA:Kingdoms

Phase 1D of the KBot Sandbox lockstep-fidelity program. This document pins the
ground-truth economy of both engines — income, storage, the stall model,
construction/nanolathe math, factories, repair, reclaim, capture, and TA:K's
mana/Mogrium pool — from the annotated decompiles, so the sandbox simulation
can be made tick-exact against the real games.

Sources of truth, in order of authority:

1. **TA decompile** — `TABoneyards-Recompile/totala/recomp/src/recomp.c`
   (byte-identical recompile of TotalA.exe 3.1c), cross-checked against the
   labeled asm `totala/asm/TotalA.labeled.intel.s` and constants read from
   the PE section dumps under `totala/pe/`. The C decompile **silently drops
   some x87 instructions** — the economy is float32 x87 end to end, so the
   asm was consulted for every arithmetic-bearing function in this document.
2. **TA:K decompile** — `Kingdoms-Recompile/icd/recomp/recomp.labeled.c`
   (KINGDOMS.icd, 444,009 lines).
3. **Game data** — FBI/TDF from the flattened installs
   (`game-assets/.../total-annihilation-31c-gog-flattened`,
   `game-assets/.../ta-kingdoms-30bb-gog-flattened`).

Anchor notation: `(rc:NNNNN fn @0xVA)` = line in TA `recomp.c`;
`(rk:NNNNNN fn @0xVA)` = line in TA:K `recomp.labeled.c`; `(asm 0xVA)` = TA
labeled asm. Substrate facts (tick structure, RNG, fixed point) are in the
sibling `substrate.md`; combat-side economy touchpoints (per-shot costs,
stockpile, cloak) are in `combat.md` §3 — restated here only where the
economy owns the math. UNKNOWNs are cross-referenced `[U#]` and collected in
§10 with proposed experiments.

**Annotation-name warning.** The recompile labels in the TA economy are
systematically swapped or wrong; this document describes behavior by verified
data flow. Proven TA mislabels: `econ_resource_metal_add` @0x0040175d credits
the **energy** axis (slot+0x00) and `econ_resource_energy_add` @0x004017a3
credits the **metal** axis (slot+0x18) — proof: the weapon fire gate compares
`energypershot` (weapondef+0xc0) against player+0x8c and `metalpershot`
(+0xc4) against player+0x98 (rc:82680-82682), solar production (negative
`energyuse`) routes through "metal_add", and `extractsmetal` income routes
through "energy_add" (rc:196-238). `order_patrol_exec` @0x00402341 is the
stockpile-build order handler (rc:1004). `sim_update_cinematic_scroll` is the
wind update (substrate.md §1.1). TA:K: `game_unit_apply_damage` @0x00429af0
is the build/reclaim applicator, and `unit_get_vision_range` is the veteran
mana-discount helper (combat.md §0).

---

## 0. Shared conventions

| Fact | TA | TA:K |
|---|---|---|
| Resources | metal + energy, one pool pair per player: floats at player+0x98 / player+0x8c (rc:82680-82682 fire gate; rc:92-141 consume helpers) | one global pool per player ("Mana" in UI, "Mogrium" in the def/engine vocabulary): float array via pointer at slot+0x10c (substrate.md §2.4; §4 below) |
| Arithmetic | IEEE float32, x87; a handful of doubles for lifetime stats | same; the income/demand scale is the 8-digit double literal 0.03333333 (bits 0x3FA11110F46EFD39), not 1/30 |
| Cadence | income/settle **once per second** (every 30 frames) per locally-controlled player (§1.1); build/repair drains post per tick into slots settled at 1 Hz; weapon shots & transfers hit pools immediately | income and throttle recomputed **every tick** for all players (§4.3); build drains per tick, live against the pool |
| Def-side units | FBI rates are per second, applied once per 1 s settle — no ÷30 exists in the TA economy | FBI rates are per second, × the 8-digit double literal 0.03333333 (@0x5eb780) per tick |
| Spend gates | check-full-then-drain (weapons/cloak), demand-accumulate with stall carryover (everything else) — §2 | proportional throttle + clamp-to-pool (never over-draws, never fully stops) — §5.3 |
| Difficulty coupling | AI production ×0.5 Easy / ×0.7 Medium / ×1.0 Hard (§1.6) | none found |
| RNG coupling | metal-maker auto-toggle draws `rand(5)` from the sim MINSTD stream (§1.7) | none in the economy |

---

## 1. TA — income

### 1.1 Cadence: the economy SETTLES once per second, not per tick [corrects substrate.md §1.2]

`econ_unit_resource_tick` @0x00401253 (rc:163-357) is called from
`sim_player_tick_all` @0x00446dc6 **inside** the per-player
`if (player+0xf0 ≤ GameTime) { player+0xf0 += 0x1e; … }` guard
(rc:52472-52473; the call at rc:52630; brace-verified — the guard block
never closes before the call). It therefore runs **once per 30 sim frames
(1 s at Normal speed) per locally controlled player** — controller byte
player+0x73 ∈ {1 = human, 2 = AI} (the value names are printed by the debug
dump @0x00408d76, rc:6229-6238), and never for remote (3) players or after
game end (rc:52624-52630). All FBI economy rates (`energymake`,
`metalmake`, `energyuse`, `extractsmetal`-yield, `windgenerator`,
`tidalgenerator`, cloak costs) are **per-settle amounts, i.e. per second**;
no ÷30 exists anywhere in the TA economy (asm sweep of
0x401253-0x40175c shows no constant multiplies). Two things bypass the
settle and hit the pools immediately on any frame: weapon per-shot drains
(combat.md §3.1.4) and outgoing resource transfers (§2.6).

substrate.md §1.2 says "once per tick per locally controlled player" —
that is wrong; and its per-tick step 7 `econ_reset_player_income_rates`
@0x0040f563 is a mislabeled GAF-animation ticker (rc:12105-12119: it calls
`gaf_anim_state_tick` over the "Animplay Pointers" registry), not economy.
`econ_frame_begin` @0x0040fa78 is a compiled-out no-op (rc:12394-12407) and
`econ_update_rates_and_format` @0x0040f88f is wall-clock debug UI
(rc:12333-12371).

### 1.2 The axes — X = ENERGY, Y = METAL (recompile labels are swapped)

Player pool floats: **+0x8c stored energy, +0x98 stored metal**; caps
rebuilt each settle at +0xa4 (energy) / +0xa8 (metal). Three independent
proofs:

1. The weapon fire gate compares `energypershot` (weapondef+0xc0, parse
   rc:24649-24651) against player+0x8c and `metalpershot` (+0xc4) against
   player+0x98 (rc:82680-82683).
2. `econ_add_energy_transfer` @0x00446ac5 caps at source +0x8c and drains
   via the X-axis consumer; `econ_add_metal_transfer` @0x00446b86 caps at
   +0x98 and drains via Y (rc:52298-52350).
3. The metal-maker auto-toggle compares +0x8c against 2 × +0x98 (§1.7).

Hence `econ_resource_metal_add` @0x0040175d actually credits the ENERGY
production accumulator (slot+0x00) and `econ_resource_energy_add`
@0x004017a3 credits METAL (slot+0x18).

### 1.3 The per-unit econ slot (unit+0xbc, 0x34 bytes)

Two 6-float axis sub-slots — energy at +0x00, metal at +0x18 — plus the
owner-player pointer at +0x30 (= unit+0xec). Per axis:

| off | meaning |
|---|---|
| +0x00 | production credited this settle window |
| +0x04 | consumption **requested** this window |
| +0x08 | consumption **granted** this window (only accrues while +0x0c ≤ 0) |
| +0x0c | **stall carryover** — unmet demand from previous settles; > 0 ⇒ the unit is stalled on this axis |
| +0x10 | previous window's production (display copy) |
| +0x14 | previous window's requested consumption (display copy) |

(Layout from the settle sums at rc:265-276 / asm 0x4014c6-0x40150a, the
consume helpers rc:96-122, and the accumulate helper rc:70-91.) The player
also owns one such slot (pointer at player+0xec), used for transfers and
commander-respawn credits; it is allocated at player spawn (0x34-byte
allocation in lobby_player_slot_spawn @0x00446734, asm 0x446800).

`econ_resource_dual_axis_accumulate` @0x00401117 (rc:70-91) is the
**stall-aware demand writer** used by builders/stockpilers: it always adds
to both requested accumulators (+0x04/+0x1c), but adds to the granted pair
(+0x08/+0x20) and returns 1 only if **neither** axis has positive
carryover. `econ_resource_dual_axis_consume` @0x004011cd (rc:124-141) is
the **immediate all-or-nothing spender** used by weapon fire: both pools
must cover the full amounts or nothing is drained.

### 1.4 Unit gates

- alive/on-map: unit+0x110 & 0x10000000 (with & 0x4000 as the captured
  exclusion — `unit_is_active_and_not_captured` @0x0040269f, rc:1216-1228).
- structure-like: unit+0x110 & **0x20000000** (transports refuse to load
  units having it, rc:72614-72615; only these units get the extractor /
  makesmetal / wind / tidal production suite). Setter is a whole-dword
  store, not pinned [U1].
- ACTIVE: unit+0x10e & 1, toggled by `unit_set_active_flags(unit,1,x)`
  @0x004600c3 (rc:72828-72880: bit 1 fires COB `Activate`/`Deactivate`;
  bit 4 is the cloak state; bit 8 fires `StartBuilding`/`StopBuilding`;
  changes broadcast as net type 0x11). Sources: FBI `activatewhenbuilt` at
  spawn/completion, the manual ON/OFF order handlers @0x004026f7 /
  0x00402719 (gated on `onoffable`, unitdef+0x245 bit 2), movement state,
  and the metal-maker auto-toggle (§1.7).
- moving: unit+0x110 & 0xc (also selects `cloakcostmoving`) [U3].

### 1.5 Income formulas — `econ_unit_resource_tick` branch structure

**Mobile units** (0x20000000 clear; gate: active OR moving, rc:195-208):
only `energyuse` (unitdef+0x1c6, float32) applies —

- `energyuse < 0` → energy production `+= −energyuse`.
- `energyuse > 0` → energy demand `+= energyuse` (granted only if not
  stalled).

**Structures** (0x20000000 set; gate: ACTIVE bit only, rc:209-243): first
the same `energyuse` handling — negative `energyuse` is how solar power
works (ARMSOLAR has `EnergyUse=-20` and no `EnergyMake`; production only
while ACTIVE, so a closed collector makes nothing) — computing `energyOK`
= "energy axis not stalled" (slot+0x0c ≤ 0); then exactly one of, in
priority order:

1. `extractsmetal` (+0x1ce) > 0: if `energyOK`, metal income += the
   **cached extraction yield float at unit+0x58**. The yield is computed
   ONCE, at placement (`unit_metal_extractor_tick` @0x00428ef5,
   rc:29441-29488, sole call from unit spawn @ asm 0x45c1c7):
   `yield = extractsmetal × Σ over footprint cells (metal_byte + 1)` —
   the map plot cells are 0xd-byte records at `g_sim_base+0x14287` with
   the per-cell metal value in byte +7; the asm accumulates the sum in a
   high word and normalizes by the double 2⁻¹⁶ @0x4ff230 (asm
   0x428f47-0x428f90). There is **no extraction radius** — footprint cells
   only — and the yield never re-samples after placement. The same scan
   drives the dish spin via COB `SetSpeed(sum)`. (Plot-cell metal writer
   in the map loader not pinned [U2].)
2. else `makesmetal` (byte at +0x22d) ≠ 0: if `energyOK`, metal income +=
   `(float)(int)makesmetal` (rc:230-234). This is the metal-maker: an
   energy stall in the previous window stops metal output in this one.
3. else `windgenerator` (+0x1d2) > 0: energy income +=
   `wind_strength_float (g_sim_base+0x37ede) × windgenerator` — the wind
   scalar updated by the wind re-roll (substrate.md §1.1 step 8).
4. else `tidalgenerator` (+0x1d6) > 0: energy income +=
   `tidal_float (g_sim_base+0x14267) × tidalgenerator`; the tidal global
   is set at map load from the OTA header float, default 0.5f if negative
   (rc:68146-68151; OTA `tidalstrength` parse rc:28627).

**Fully-built block** (both branches; gate: build-remaining float
unit+0x104 == 0.0, rc:244-252): energy income += `energymake` (+0x1c2),
metal income += `metalmake` (+0x1ca), and the player's storage caps gain
`energystorage` (+0x1e2) / `metalstorage` (+0x1e6). Storage caps are
zeroed and rebuilt from scratch every settle (rc:171-173). Passive
income/storage do NOT require the active bit; production suites and
`energyuse` do.

**Cloak drain** (same function, rc:253-264 / asm 0x401463-0x4014c1; dropped
x87 operands recovered): if cloak-ordered (unit+0x110 & 0x800), bit 0x1000
clear (no setter exists in .text — vestigial), and the decloak-until
timestamp unit+0xb0 has passed: `cost = moving ? cloakcostmoving
(unitdef+0x1de) : cloakcost (+0x1da)`; drain `(float)__ftol(cost)` —
truncated to an integer — **all-or-nothing from the energy pool, once per
settle**; the result drives `unit_set_active_flags(unit, 4, ok)` — a failed
payment decloaks. Forced-decloak timestamps written to unit+0xb0: firing →
now+600 (20 s, rc:81874); building/repair work → now+300 (rc:1778, 2317);
reclaiming → now+150 (rc:825). (Cross-reference combat.md §2.1.6.)

### 1.6 AI difficulty income multiplier (mislabeled "speed multiplier")

Both production adders @0x0040175d/@0x004017a3 (rc:359-403) scale the
credited amount **only for AI players** (controller type 2):
`amount × 0.5` on Easy, `× 0.7` on Medium, unscaled on Hard — doubles at
0x4fe470 (0x3FE0000000000000) and 0x4fe478 (0x3FE6666666666666), selected
by the Difficulty setting at `g_sim_base+0x37eee` (0/1/2, registry-backed;
writers rc:16952-16963, 25239-25243, frontend map rc:61804-61825). Human
players are never scaled. Received transfers are also scaled (they arrive
through the same adders).

### 1.7 Metal-maker auto-toggle — an engine behavior, not COB

`unit_maybe_toggle_fire_state` @0x0040683c (rc:4377-4402, mislabeled; asm
0x406841-0x406880): for every alive structure with `makesmetal ≠ 0`,
scanned every 30 frames per locally simulated player:

```
if (2 × stored_metal ≥ stored_energy)          → set ACTIVE = 0 (off)
else if (energy_income − energy_expense > 0
         and rand(5) ≠ 0)                      → set ACTIVE = 1 (on)
```

— turn off when stored energy ≤ 2× stored metal; turn back on when energy
is plentiful and the last settle's net energy rate is positive, with a
randomized 1-in-5 skip **drawn from the sim MINSTD stream** (an economy
consumer of the shared RNG — call it out for lockstep). The scan object is
created per local player in lobby_player_slot_spawn (vtable @0x4fe970);
the exact iterator dispatch is unpinned [U6].

## 2. TA — storage & the stall model

### 2.1 Player pool fields

| dword idx (float unless noted) | offset | meaning |
|---|---|---|
| [0x23] | +0x8c | stored energy |
| [0x26] | +0x98 | stored metal |
| [0x24]/[0x25] | +0x90/+0x94 | energy income / requested-expense rate (per settle) |
| [0x27]/[0x28] | +0x9c/+0xa0 | metal income / requested-expense rate |
| [0x29]/[0x2a] | +0xa4/+0xa8 | energy / metal storage cap (rebuilt each settle) |
| [0x2b],[0x2f] (f64) | +0xac/+0xbc | lifetime energy produced / used |
| [0x2d],[0x31] (f64) | +0xb4/+0xc4 | lifetime metal produced / used |
| [0x33],[0x35] (f64) | +0xcc/+0xd4 | lifetime energy / metal **wasted** (overflow) |
| [0x37]/[0x38] | +0xdc/+0xe0 | start-resource storage-cap bonus (active when byte +0x149 bit 0 set) |
| [0x39]/[0x3a] | +0xe4/+0xe8 | metal / energy share thresholds (§2.6) |
| — | +0xec | pointer to the player's own 0x34-byte econ slot (transfers, commander credit) |
| — | +0xf0 | the 1 Hz settle timer (§1.1) |

### 2.2 The settle (rc:277-330 / asm 0x401522-0x4016ce)

After the unit loop each settle window closes in this exact order (all
float32 x87 unless noted):

1. Fold the player's own slot into the production/demand sums; publish the
   income/expense rate fields and accumulate the lifetime doubles.
2. Cap bonus: if player+0x149 bit 0, energy cap += player+0xdc, metal cap
   += player+0xe0 (§2.5).
3. `avail = production_sum + stored` per axis.
4. **Two-pass proportional payout per axis** (rc:302-330): first pay the
   summed stall **carryover** (Σ slot+0x0c): `ratio_carry =
   min(avail/Σcarry, 1.0)`, `avail −= min(avail, Σcarry)`; then pay the
   summed **granted demand** (Σ slot+0x08): `ratio_new = min(avail/Σnew,
   1.0)`, `avail −= min(avail, Σnew)`. The two ratios exist only as
   locals; their sole consumers are the slot rotations in step 6.
5. **Storage clamp**: `stored = avail`; overflow above the cap adds to the
   lifetime **wasted** double and clamps (rc:317-330).
6. `econ_resource_slot_rotate` @0x0040121a (rc:144-160) runs per axis on
   every unit with unit+0x113 & 0x10 (the on-map bookkeeping bit — the
   same gate LOS uses, rc:52352-52364) and always on the player slot:
   `prev_production = production; prev_requested = requested;
   production = requested = 0;`
   **`carryover = granted×(1−ratio_new) + carryover×(1−ratio_carry)`**;
   `granted = 0`.

That last line is the entire stall model: the unmet fraction of what a
unit was granted this window becomes its carryover; while any carryover
remains (> 0), `dual_axis_accumulate` refuses new grants (builders and
stockpile builds halt) and the extractor/metal-maker income gate
`energyOK` reads false. Carryover decays geometrically as later windows
pay it down. A consumer effectively gets **one window of overdraft** —
its first unaffordable grants still advanced work; the deficit lands in
carryover at the settle and stalls it from the next window on. Stalling is
player-global per axis (one shared ratio), not per-unit-prioritized; there
is no drain ordering *within* a window — all grants of a window share the
same payout ratio at settle time.

### 2.3 What actually stops at 0 energy / 0 metal

| Consumer | Behavior at empty pool |
|---|---|
| Weapon fire | hard-gated per shot: full stock of both `*pershot` costs required, all-or-nothing drain (combat.md §3.1.4) |
| Builders / factories / repair | halted via the accumulate-grant refusal (§3.1; one-window overdraft, then stalled until carryover clears) |
| Stockpile builds | same mechanism, retry every 10 frames (§2.4) |
| Cloak | decloaks the settle its truncated cost can't be paid (all-or-nothing consume, §1.5) |
| Metal makers | stop producing the window after an energy stall (`energyOK`), plus the 2:1 auto-toggle (§1.7) |
| Metal extractors | same `energyOK` gate — an energy-stalled extractor yields nothing |
| Radar / sonar / jammers | **keep working** — the radar mapper @0x00448833 gates only on alive + ACTIVE (rc:53486-53490); nothing reads the stall state; `energyuse` demand just goes unmet. TA 3.1c has no low-power radar shutdown (that is a Spring-ism). |
| `energyuse` on mobiles | same — pure unmet demand, no functional penalty |

### 2.4 Stockpile builds — prorated demand (rc:1004-1062, order handler @0x00402341, mislabeled `order_patrol_exec`)

Behavior sketched in combat.md §3.1.7; the economy owns the exact math.
The weapon reload field weapondef+0xe4 = `trunc(reloadtime × 30.0)` frames
(double 30.0 @0x4ff028; the decompile drops the fmul — asm 0x42221c).
State machine: at full stock (byte slot+0x1e ≥ 200) wait 300 frames; else
progress in 5-frame steps:

```
prev = order+0x3e;  new = min(prev + 5, N)          # N = reload frames
ΔE = ftol(new×energypershot/N) − ftol(prev×energypershot/N)
ΔM = ftol(new×metalpershot/N) − ftol(prev×metalpershot/N)
ok = econ_resource_dual_axis_accumulate(unit_slot, ΔE, ΔM)
stalled → retry in 10 frames (progress NOT advanced)
else progress = new; at new ≥ N: stock += 1, queue −= 1
```

(asm 0x402389-0x402434; float32 multiplies, x87 divide, `__ftol`
truncation.) The truncated-cumulative proration telescopes so a full build
posts exactly `ftol`-of-the-whole per-shot cost, in integer steps, through
the **stall-aware demand path** — unlike fire time, which uses the
immediate all-or-nothing consume.

### 2.5 Starting stock and the storage floor

`lobby_players_set_start_positions` @0x00447583 (rc:52746) fills the pools
by game type: multiplayer = lobby ushorts × 100.0f (energy from
playerInfo+0xa1, metal from +0xa3; float 100.0 @0x4fe984); skirmish = ints
from SkirmishInfo (+0x10 energy / +0xc metal); campaign = OTA floats
(+0xd84/+0xd5c per slot — the `HumanEnergy`/`HumanMetal` family,
rc:28660-28668). The same values feed the mislabeled
`unit_set_start_position` @0x00468b63 (rc:78876-78897), which sets
player+0x149 bit 0 and stores `max(value, 200)` into the cap-bonus fields
(+0xdc energy, +0xe0 metal) — this is why every TA player has base storage
even though no FBI declares it (the commander carries no storage fields).
Commander respawn (rc:52560-52568) re-credits the lobby amounts into the
new commander's econ slot through the production adders (so an AI's
respawn credit is difficulty-scaled).

### 2.6 Player-to-player sharing (multiplayer)

`lobby_resource_share_tick` @0x0043e06e (rc:45251-45355) runs once per sim
frame for the **local player only** (tick step 13, rc:78095), gated on
multiplayer (`g_sim_base+0xa91` bit 0), acting every 60 frames
(`GameTime % 0x3c == 0`):

- share-metal flag (playerInfo+0x97 bit 1) and stored metal > threshold
  (player+0xe4): pick the alive, active, **allied** slot (ally byte
  player+0x108+i ≠ 0) with the lowest stored metal; transfer
  `(stored − threshold) × 1/3` (f32 0x3EAAAAAB @0x4ff470), capped to the
  receiver's free metal capacity.
- share-energy flag (bit 2), threshold player+0xe8, fraction **0.5f**
  (@0x4fe914), capped to free energy capacity.

Transfers (`econ_add_*_transfer` @0x00446ac5/0x00446b86, rc:52298-52350):
the source pool is debited immediately (clamped to what it holds); the
amount is credited to the **receiver's player econ-slot production
accumulator**, so it lands in the receiver's pool at their next settle —
subject to the storage clamp and, for AI receivers, the difficulty
multiplier (§1.6). A net packet mirrors the transfer to peers. The share
thresholds are the console "share metal if above N" settings
(rc:13276-13305); their exact UI/net writers are unpinned [U5].

## 3. TA — construction

Construction runs **every tick** (the order execs fire from the per-unit
order processing in `unit_post_think`); its resource drains post into the
per-unit slots that settle at 1 Hz (§2.2).

### 3.1 The nanolathe applicator — @0x00413b6d (rc:14567-14650, mislabeled `unit_apply_repair_tick`)

Signature `(builder, buildee, float amount)`; every build caller passes
**`amount = (float)(workertime_u16 / 30)`** — an *unsigned integer
division*, so fractional build power is discarded (workertime 59 ⇒ 1;
workertime 29 ⇒ 0 = cannot build). Verified at rc:948, 1761, 1855, 2405,
11289, 11441. Per tick, exact math (float32 loads, x87 80-bit
intermediates; asm 0x413b80-0x413d07):

1. `remaining == 0.0` (buildee+0x104 float) → return 0 (complete).
2. amount ≥ 0 sets buildee status bit "nanolathed this tick"
   (+0xbb |= 0x80) — the keep-alive the getbuilt order watches (§3.7).
3. `newRem = clamp01(rem − amount/buildtime)` — buildtime is the int32
   unitdef+0x1ea `fild`-ed, the divide and subtract happen in float80,
   and newRem is stored back as **float32**.
4. `delta = rem − newRem` (float80);
   `costE = delta × buildcostenergy (+0x186)`,
   `costM = delta × buildcostmetal (+0x18a)` — each rounded to float32.
5. `hpDelta = __ftol(maxdamage × rem) − __ftol(maxdamage × newRem)`
   (uint64 maxdamage `fild`-ed; both products truncated).
6. Forward (building): `econ_resource_dual_axis_accumulate(builder_slot,
   costE, costM)` — all-or-nothing on the builder's stall flags. Granted:
   `HP = min(HP + hpDelta, maxdamage)` (int16), `buildee+0x104 = newRem`,
   return 1. **Stalled: nothing is written at all** — no progress, no HP,
   no partial drain; the order retries next tick.
7. `newRem == 0.0` → the completion finalizer @0x00413a42 (mislabeled
   `unit_complete_capture`, rc:14519-14565): factory-pad release for
   mobile buildees, `activatewhenbuilt` activation, the
   `isfeature`-style instant-feature death (def+0x244 bit 0), GUI/net
   notify.

**Spec form**: per-tick progress = `⌊workertime/30⌋ / buildtime`; resource
drain is linearly prorated (total = exactly buildcost each axis, in
float32 steps); HP telescopes from **0** (a nanoframe spawns with
`remaining = 1.0, HP = 0` — `unit_init` rc:69431-69434, verified) to
exactly `maxdamage` via the truncation ladder; ticks to build =
`ceil(buildtime / ⌊workertime/30⌋)`. Lockstep caveat: hpDelta uses the
80-bit newRem while +0x104 stores its float32 rounding — replication must
follow the x87 width exactly or accept ±1-HP divergence when
`maxdamage × newRem` sits near an integer [U8].

Reverse (amount < 0, only from the decay path §3.7): remaining rises;
`|delta| × buildcostmetal` is refunded into the **frame's own** metal
production accumulator (energy is never refunded); HP shrinks by the same
truncation ladder; at remaining ≥ 1.0 the frame is killed with damage
type 9 (no wreck, no stats).

### 3.2 Assist — additive, uncapped

Every assisting builder owns its own order whose state machine calls the
applicator once per tick with its own `⌊workertime/30⌋`: direct build
rc:947-948, buildsite rc:1760-1761, assist rc:1854-1855
(order_assist_build_exec @0x004032ca), mobile step rc:11289, VTOL assist
rc:11441. There is no combined-rate computation and **no assister cap**;
total speed is the sum of independent per-builder ticks, each drawing
from (and stalling on) its own econ slot. Gates per assister: FBI
`builder` bit (unitdef+0x241 bit 6), target under construction
(+0x104 ≠ 0), ground range `dist ≤ builddistance` (unitdef+0x212 int16,
via the CRT hypot — substrate.md §1.2), VTOLs orbit at
`builddistance<<16` re-plotted every 150 ticks (rc:11409-11437).
Guard-driven auto-assist (rc:2648, 2691-2705) additionally requires the
player pools ≥ **0.2 × storage cap** on both axes (double 0.2 @0x4fe928).

### 3.3 Factories — same applicator, same stall

`order_build_exec` @0x00401f8e (rc:852-1002): state 0 activates the
factory (COB `Activate` = doors) while the queue count order+0x3a ≥ 1;
state 2 queries the pad (`QueryBuildInfo` → piece → world pos), checks
`map_unit_can_land_at` (blocked → retry in 15 ticks), spawns the
nanoframe (remaining 1.0 / HP 0), pins it to the pad
(`unit_send_load_order`), attaches a **getbuilt** order to it, and raises
active-flag bit 8 (COB `StartBuilding`); state 3 runs the applicator per
tick with the factory's `⌊workertime/30⌋` — identical stall behavior
through the factory's own slot; state 4 (`remaining == 0`) fires
`StopBuilding`, the finalizer, decrements the queue and loops. **Cancel**
(rc:985-999): refund `__ftol((1.0 − remaining) × buildcostmetal)` — metal
only, truncated, into the canceller's slot — then the frame is killed
(type 9). Energy invested is never refunded.

### 3.4 Repair — 1 HP and 1 energy per tick, no metal

@0x00413d47 (rc:14664-14695, mislabeled `unit_try_reclaim_tick`) is the
repair tick, `(repairer, target, float rate)` with the third float param
dropped by the decompiler (asm `ret 0xc`); callers pass
`rate = ⌊workertime/30⌋`:

```
hpAmt = min(1, __ftol((maxdamage × rate − 1.0) / buildtime + 1.0))   # a ceil idiom
eAmt  = min(1, __ftol((rate × buildcostenergy − 1.0) / buildtime + 1.0))
if econ_resource_axis_accumulate(repairer_slot.energy, (float)eAmt):
    unit_apply_damage(repairer, target, hpAmt, kind 10)   # raw heal
```

(asm 0x413d7c-0x413dea; x87 float, `__ftol` truncation.)

Both amounts clamp to 1, so effective repair = **+1 HP/tick (30 HP/s) for
any builder with workertime ≥ 30, at 1 energy demand/tick (≈30 E/s), zero
metal** — and it full-stops while the repairer's energy axis is stalled
(the demand still accrues). Heal kind 10 bypasses armor/veterancy
(rc:72040-72042) and clamps at maxdamage. Repair orders require the
target fully built and pause while the target is moving (rc:2417-2537,
2539-2608). Repair is NOT free in TA, and `healtime` plays no part in
builder repair.

**Self-heal** (`healtime`, unitdef+0x200): every 8th tick
(`GameTime & 7 == 0`) a damaged unit with healtime ≠ 0 calls the same
repair tick on itself with `rate = healtime × 8 / 30` (rc:72809-72814) —
i.e. **+1 HP per 8 ticks, billed 1 energy demand through the same path**.
Commander regeneration drains energy.

### 3.5 Reclaim

**Features** (rc:2130-2222 order @0x00403b60; applicator
`featuredef_unit_reclaim_attempt` @0x0041a1a7, rc:19297-19331): gates —
builder FBI `canreclamate` (unitdef+0x246 bit 2), feature `reclaimable`
flag (featurestate+0xfe bit 7). Duration seeded once:
`ticks = trunc((featuredef.metal + featuredef.energy) × 0.5f + 15.0f)`
(asm 0x403cd1-0x403ce9; featuredef TDF `metal`→+0xf0, `energy`→+0xec,
rc:18845-18850) — **not** scaled by workertime; counts down 2 per 2-tick
timer. On completion the yield lands as a **lump**: feature.metal into the
builder's metal production accumulator and feature.energy into energy
(rc:19311-19320) — subject to the settle's storage clamp, so over-cap
reclaim is wasted. No partial credit.

**Units** (rc:2019-2128 @0x004038b5; VTOL rc:11604-11724): eligible if the
builder can reclaim, the target is not dying, and the target does NOT have
`cancapture` (commanders are unreclaimable) — ownership is not checked
(own and enemy units alike). Mechanism = damage pulses, not progress:
every 16 channel-ticks apply `unit_apply_damage(builder, target, dmg,
kind 5)` with the per-hit damage seeded once (asm 0x4299b0-0x4299ff,
@0x0042999e — args dropped in the decompile):

```
dmg = max(1, trunc( ((builderKills + 5)/5) × workertime × target.maxdamage × 15
                    / (max(target.buildcostmetal, 10.0f) × 300.0f) ))
```

(int division by 5; 32-bit imul chain — wraps for extreme modded stats
[U9]). Kind-5 damage passes armor/veterancy scaling. Yield on the kill
(rc:70039-70043, asm 0x45cbcf-0x45cc07): the last attacker's slot gains
`(1.0f − victim.remaining) × victim.buildcostmetal` — lump metal prorated
by build progress, no energy. Kind 4/5/9 deaths leave **no wreck** and
fire no Killed script (rc:69812-69836).

### 3.6 Capture — free, damage- and veterancy-scaled time

`order_capture_exec` @0x0040352e (rc:1894-2017) +
`unit_morph_or_capture` @0x0045e097 (rc:70990-71090). Gates: builder FBI
`cancapture` (unitdef+0x245 bit 12); the target must NOT itself have
cancapture (commanders immune) and must be fully built. Capture duration
computed at channel start (asm 0x4037e3-0x403818; constants
0.0005f @0x4fe908, 1/140f @0x4fe904, 150.0f @0x4fe900, all target's def):

```
T0 = trunc(BCE×30×0.0005 + BCM×30×(1/140) + 150)      # ticks
T1 = min(T0, 1800)
T2 = (targetHP + maxdamage) × T1 / (2 × maxdamage)    # unsigned int div — damaged targets capture up to 2× faster
T  = ((targetKills/5 + 10) × T2 × 10) / 100           # int div — +2% per 5 kills of target veterancy
```

Progress order+0x36 += 2 per 2-tick timer while channeling in
builddistance; pauses (progress preserved) while the target moves. **No
resource cost anywhere.** Completion: a fresh unit of the same type is
spawned for the capturer, HP and build-remaining copied over, the original
destroyed with kind 4 (no wreck); kills are not transferred; remote owners
get a 0x14-byte packet instead (rc:71028-71060).

### 3.7 Under-construction frames: the getbuilt order and abandonment decay

Every nanoframe carries a **getbuilt** order (attached at spawn — factory
rc:932, buildsite rc:1729, mobile build rc:11225), handled by
@0x004024da (rc:1097-1152, mislabeled `order_follow_exec`). Its wake mask
is 0x8000|1: the applicator's per-tick "nanolathed" status bit (+0xbb
bit 7) re-arms it for 30 ticks; waking by timer alone — i.e. **no builder
has touched the frame for 30 ticks** — triggers, every 11 ticks,
`unit_apply_damage_from_build_cost(self, 11)` @0x00413d14
(rc:14652-14662): a reverse applicator call with
`amount = −(buildtime × 11) / buildcostenergy` ⇒ **decay =
11/buildcostenergy of total progress per pulse (1/buildcostenergy per
tick)**, metal refunded at buildcostmetal rate into the frame's own slot,
HP shrinking down the truncation ladder; a frame that regresses to
remaining ≥ 1.0 dies (kind 9, no wreck). Combat damage to a frame does
NOT regress progress — it only lowers HP (death at HP < 1 leaves no
wreck: `unit_kill` zeroes the corpse type when remaining ≠ 0,
rc:69834-69836). Frames can't be captured, repaired, transported, or
counted for kill stats (rc:1988, 2460, 72023, 69948).

### 3.8 Resurrect — latent engine feature

`order_resurrect_exec` @0x00403d89 (rc:2224-2415) is fully implemented in
3.1c: FBI `canresurrect` (unitdef+0x245 bit 11) gates it; the wreck's
unit type is recovered by truncating the feature name at `_`
("ARMCOM_DEAD" → "ARMCOM", rc:2389-2397); duration =
`trunc(buildtime × 0.3 / ⌊workertime/30⌋)` ticks (double 0.3 @0x4fe918);
completion spawns the unit **fully built with 1 HP** (rc:2377-2378),
removes the wreck, and auto-queues a repair order (rc:2322-2339). **No
resource cost.** No stock 3.1c unit sets canresurrect — latent, like
TA:K's mogriumbounty.

### 3.9 Build stats

`econ_record_build_event` @0x0040f81f (rc:12297-12311) and
`econ_record_unit_loss` @0x0040f855 (rc:12313-12331) feed per-player
built/lost counters and the debug rate formatter (§1.1) — bookkeeping
only, no gameplay effect.

## 4. TA:K — the mana pool

### 4.1 One pool, two names — the Mogrium verdict [closes substrate.md U TAK-3]

TA:K has **exactly one global per-player resource**. Internally — TDF keys,
savegame bank, debug strings — it is called **Mogrium**; the player-facing UI
calls it **Mana** (the end-of-battle scoreboard's "Mana Produced"/"Excess
Mana" read the pool's Mogrium lifetime doubles directly, rk:215327-215334;
the Boneyards result upload sends `total_mana`/`mana_wasted`,
rk:215675-215676). Evidence of singularity:

- `player_resources_alloc_all` @0x004f6910 (rk:208364) allocates one 0x190-
  byte block per player slot, stored only at slot+0x10c (rk:208386), capacity
  seeded 1.0f (rk:208377-208385).
- The savegame serializer reads/writes exactly four pool keys — `Mogrium`,
  `MogriumSpecialLimit`, `MogriumProduced`, `MogriumWasted` — plus alliances
  (rk:209080-209087 load, rk:209268-209272 save). No second resource triple
  exists anywhere; no `manastorage`/`manamake`/`buildcostmogrium` strings
  exist in the image (PE string scan).
- Every sim-side pool dereference (19 sites) is enumerated in §4-§5; all hit
  the slot+0x10c block.

What *is* genuinely dual is unit-local: each unit carries a private caster
mana meter (unit+0xd8 current / +0xdc max, from FBI `MaxMana` /
`ManaRechargeRate`; recharge per tick when built, rk:137
game_unit_tick_action_state @0x00401160) which pays weapon `ManaPerShot` and
cloak costs — see combat.md §3.2. It never touches the player pool.

`mogriumbounty` (unitdef+0x222, parsed rk:162304) is **live in the engine
but dormant in the data**: on death causes 8/0xe/0xf with killer ≠ owner and
a fully-built victim, the killer's pool gains `victim.mogriumbounty` in both
pool[0] and the lifetime-produced double (rk:230743-230747, inside
game_unit_remove_active @0x00512ae0 — the pool is reached via the killer
slot's +0x10c pointer, `slot_base+0x2510`). No shipped FBI sets
`mogriumbounty` (grep over `unitscb/*.fbi` = zero hits), so the credit is
always +0.0 in retail data.

### 4.2 Pool structure (0x190 bytes at slot+0x10c)

Field names proven by the savegame serializer (rk:209080-209087):

| Offset | Type | Meaning |
|---|---|---|
| +0x00 | f32 | current stock ("Mogrium") |
| +0x04 | f32 | capacity — recomputed every tick (§4.3), init 1.0f |
| +0x08 | f32 | demand-throttle ratio, the crystal-ball "build efficiency" (debug string rk:214079) |
| +0x0c | f32 | gained-this-tick accumulator |
| +0x10 | f32 | demanded-spend-this-tick accumulator (unthrottled) |
| +0x14 | f32 | "MogriumSpecialLimit" — campaign capacity override; > 0 also **zeroes all income** (§4.3) |
| +0x18 | f64 | "MogriumProduced" lifetime total (true double adds, asm 0x51d865) |
| +0x20 | f64 | "MogriumWasted" lifetime total (overflow + underflow metering, §4.5) |
| +0x28..+0x183 | 29 × {cur, gained, demand} f32 | per-second history ring (shifted each tick finalizer); rolling averages = Σ/29 via @0x401310/30/50, consumed by AI initiative scoring (rk:11842-11849) and the crystal-ball UI (rk:150756+) |
| +0x184/+0x188/+0x18c | f32 | newest history triple |

Savegame-load quirk: after loading, `if (1.0f < pool[0]) pool[1] = pool[0]`
(rk:209088-209091).

### 4.3 The per-tick economy pass — phase B of @0x0051d3e0 (rk:239706-239846)

Runs for **every** active player slot (state 1, 2 *and* 3; side ≠ 10 —
rk:239707-239710); remote players' economies are recomputed locally, unlike
TA. Per unit in the player's partition, the gate is: active flag
(unit+0x130 & 0x1000000), not dying (& 0x1000 clear), and **fully built**
(build-remaining float unit+0x108 == 0.0f) (rk:239719-239721). No stun or
paralysis gate. Then:

1. **Veteran/aura multiplier refresh** — not economy: the unit's outgoing-
   damage (unit+0xe0) and defense (unit+0xe4) multipliers, snapshotted from
   their bases in phase A, are scaled by the veteran factor and by up to
   three aura templates embedded in the unitdef (radii def+0x1ce/+0x1e2/
   +0x1f6, the third every 30 ticks only). The healing aura pays mana — see
   §5.4. (rk:239722-239756; consumers in the fire path @0x52a376/0x52a397.)
2. **Income** (rk:239757-239808): if unitdef+0x264 bit 31 is clear,
   `income += mogriumincome` (def+0x20a, f32 add). If set — the bit is set
   by a **'S' cell in the unit's YardMap** (rk:162631-162632), i.e.
   lodestones — the sacred-site scan runs instead:
   - Walk every footprint tile (origin int16 unit+0x74/+0x76, size int16
     +0x78/+0x7a); resolve the tile's feature (ushort at tile+8; < 0xfffa =
     feature-instance index into the stride-0x140 array at
     `slot_table+0x19edc`; 0xfffe = continuation cell, dereference to the
     anchor tile) (rk:239770-239795).
   - Count tiles whose feature has `sacredsite` (featuredef+0x134, TDF float
     parsed at rk:124658) > 0.0, remembering the last such featuredef.
   - Award `income += mogriumincome × sacredsite` **only if the count ≥ the
     feature's full footprint area** (featuredef+0xb0 × +0xb2)
     (rk:239800-239806). A lodestone that covers a sacred stone partially —
     or stands on open ground — produces **zero**. Retail tiers:
     `sacredsite=1.0/1.5/2.0` (the faction `*mana.tdf` feature files).
3. **Storage**: `capacity_sum += mogriumstorage` (def+0x206) for every gated
   unit (rk:239818).
4. **Demand**: only units with the actively-building state flag (unit+0x114
   & 8, set by the build-order steps): `demand_sum += builder.workertime ×
   target.(1/buildtime) × target.buildcost` (def+0x21a × def+0x216 ×
   def+0x20e, f32 chain, asm 0x51d803-0x51d818) where target = the builder's
   current build effect (rk:239819-239827). A parallel workertime-only sum
   is computed and never consumed (dead). Under-construction units, weapons
   and cloak add nothing here.

**Pool update** (rk:239824-239845, asm 0x51d82c-0x51d8c2), exact order:

1. `if (pool[5] > 0.0f) income = 0.0` — a set MogriumSpecialLimit
   suppresses all income.
2. `tick_income = income(f32) × 0.03333333(f64)` — **the constant at
   0x5eb780 is the 8-digit decimal literal 0x3FA11110F46EFD39, not 1/30**;
   the x87 product stays in float80 across three adds:
   `pool[0] += tick_income` (f32 store), `produced(f64) += tick_income`
   (true double add, asm 0x51d865), `pool[3] += tick_income` (f32).
3. `pool[1] = (capacity_sum > 0.0f) ? capacity_sum : 1.0f`
   (rk:239833-239838).
4. `demand_tick = demand_sum × 0.03333333(f64)`;
   `pool[2] = (pool[0] < demand_tick) ? f32(pool[0] / demand_tick) : 1.0f`
   (rk:239839-239845). Note pool[0] is **not** clamped to capacity here.

### 4.4 Spawn grant

`game_spawn_unit` @0x00512060 with track_cost=1 credits the spawned unit's
own `mogriumstorage` to the owner's pool[0], the lifetime-produced double,
and pool[1] (rk:230396-230403; the pool[1] bump is transient — phase B
recomputes capacity next tick). This is how scenario-spawned starting kits
(monarch + lodestone) seed the opening mana.

### 4.5 Finalizer — clamped once per tick, wasted metered

At the very end of @0x0051d3e0 a per-player finalizer runs
(@0x00401270, rk:207-232; call loop rk:240004-240016):

1. `if (pool[5] > 0.0f) pool[1] = pool[5]` — SpecialLimit overrides the
   computed capacity. (Only writer of pool[5]: savegame/campaign bank load,
   rk:209083 — nothing in the sim sets it.)
2. `if (pool[0] < 0.0f) { wasted(f64) += pool[0]; pool[0] = 0.0f; }`
3. `if (pool[1] < pool[0]) { wasted(f64) += pool[0] − pool[1];
   pool[0] = pool[1]; }` — **overflow above capacity is discarded here,
   once per tick, and metered into MogriumWasted** (asm 0x4012b2-0x4012bf).
   There is no other decay.
4. History ring shift (`memmove` of 0x15c bytes), newest triple =
   {pool[0], pool[3], pool[4]}, then pool[3] = pool[4] = 0.

### 4.6 Allied overflow sharing

Inside `game_update_player_slots` @0x004f6c70 (rk:208568; runs right after
the economy function each tick, rk:246843), on each player's own 30-tick
timer (`player[0x26] ≤ frame → += 0x1e`, rk:208632-208634), local slots
(state 1/2) only (rk:208684-208685):

```
ratio = (pool[1] > 1.0f) ? pool[0]/pool[1] : 0.0f
if (ratio > 0.5f):                       # 0x3F000000 @0x617048
    n = allies (flag bytes slot+0xed[j] ≠ 0, j ≠ self)
    if (n > 0):
        share = (ratio − 0.5f) × 0.01f   # 0x3C23D70A @0x61704c
        each ally receives (share × pool[1]) / n
```

(rk:208686-208717, all f32.) Transfers go through
`player_transfer_resource` @0x004f61b0 (rk:207996-208038): amount is
clamped to the giver's stock, then — for a local receiver — to the
receiver's headroom (pool[1] − pool[0]); the giver **is debited**; the
receiver gains pool[0] and lifetime-produced; the giver's pool[4]
(demand meter) also accumulates the amount. A state-3 receiver is handled
by debiting the giver and sending a type-3 net packet instead of a local
credit. Second caller: the console give command (rk:30579).

## 5. TA:K — construction, training, repair, reclaim

### 5.1 UnitDef economy fields (parser region rk:162285-162312, spot-verified)

| offset | TDF key | notes |
|---|---|---|
| +0x206 | `mogriumstorage` | float, 0 |
| +0x20a | `mogriumincome` | float, 0, per second |
| +0x20e | `buildcost` | float; ≤ 0 → copy of buildtime |
| +0x212 | `buildtime` | float; ≤ 0 → **100.0f** |
| +0x216 | (derived) | `1.0f / buildtime` (f32 reciprocal, computed once at parse) |
| +0x21a | `workertime` | float, build points/sec |
| +0x21e | `healtime` | float, HP/sec self-heal (§5.6) |
| +0x222 | `mogriumbounty` | float (§4.1) |
| +0x1a2 | `MaxMana` | per-unit caster mana max |
| +0x1a6 | `ManaRechargeRate` | ×0.03333333333333333 (the true-1/30 double @0x5f25d8) at parse → per tick |
| +0x19a/+0x19e | `cloakcost`/`cloakcostmoving` | ×1/30 at parse; drawn from unit mana |
| +0x230 | `builddistance` | int16; repair range gate = 2× this |
| +0x1be | `maxdamage` | u32 |
| +0x260 bit 8 | `builder` | completion-dispatch permission |
| +0x268 bit 4 | `noveteran` | exempts from the veteran multiplier |

Weapon `ManaPerShot` → weapondef+0xd4 (rk:254570). Note the parse-time
1/30 constants differ from the runtime income constant: parse uses the
17-digit double, the tick uses the 8-digit literal (§4.3).

### 5.2 One pipeline for construction AND training

There is a single build order machine; barracks training and peon
construction differ only in who runs it. `game_cmd_build` @0x00401c20
(rk:815-993): case 2 spawns the buildee — position from the COB
`QueryBuildInfo` piece for structures/trainers, placement-validated —
via `game_spawn_unit` @0x00512060 with complete=0;
`game_init_unit_instance` @0x00511990 gives an incomplete spawn
**build-remaining = 1.0f and HP = 0** (asm 0x511ab6-0x511ae2; a complete
spawn gets remaining 0 / HP = maxdamage). The buildee receives a
`getbuilt` order on itself (rk:936-943) and the builder runs the
`StartBuilding` script and raises the actively-building state flag
(unit+0x114 bit 8 — what enrolls it in phase B demand, §4.3). Case 3 then
applies work per tick (§5.3); case 0 consumes the repeat count at
cmd+0x52. Other drivers of the same applicator: the AI help/mobile build
tasks @0x00405560/@0x00405cf0, order processing @0x0041ef00 case 6, and
the VTOL builder @0x0041f7f0 (rk:23773, 24033, 3828, 4113).

### 5.3 The build applicator — `game_unit_apply_damage` @0x00429af0 (rk:32169-32249)

Called per tick per builder with
`amount = workertime(f32) × 0.03333333(f64)` (asm fmul at each caller,
e.g. 0x40201c, 0x41f692). Exact flow (f32/x87; guard: target build-
remaining ≠ 0.0, else return 0):

- **amount > 0 (build/train):**
  1. `eff = pool[2] × amount` — the demand throttle scales work FIRST.
  2. `eff ×= target.(1/buildtime)`; `cost = eff × target.buildcost`.
  3. `pool[4] += (1/buildtime) × buildcost × amount` — unthrottled demand
     metering (feeds next tick's pool[2] and the history ring).
  4. Affordability: if `pool[0] < cost`: `r = pool[0] > 0 ?
     pool[0]/cost : 0.0`; `cost ×= r; eff ×= r` — **proportional
     slow-down, never a full stop and never an overdraw**.
  5. `remaining −= eff`; `pool[0] −= cost`.
  6. remaining ≤ 0 → remaining = 0, HP = maxdamage, completion dispatch
     (@0x00429990 — the finish/interaction handler; requires the builder
     def bit 8; flags |= 0x800, interaction packet). Else HP display =
     `__ftol((1.0 − remaining) × maxdamage)` (truncation; asm
     0x429c79-0x429c98).
- **amount < 0 (reclaim/decay):** `eff = |amount| × (1/buildtime)`;
  `cost = eff × buildcost`; remaining += eff; if remaining ≥ 1.0 → HP=0
  and the shell self-destructs (command packet 30000/kind 0xb, **no final
  refund**); else the **mana is refunded**: `pool[0] += cost`, lifetime-
  produced += cost (true double add, asm 0x429d45), pool[3] += cost. No
  throttle, no pool[4].

**Assist is additive and uncapped** — each builder calls the applicator
independently within the tick; pool[2] is fixed for the tick (phase B),
but step 4's `pool[0]` is live, so drains are unit-iteration-order
dependent within a tick (lockstep-relevant). **The veteran discount does
NOT apply to construction**: the discount helper @0x005193c0
(rk:236660-236674: `1.0 + 0.1f × min(XP/experiencepoints, cap)`,
K = 0.1f @0x6188b8; `noveteran` exempts; scripted override float at
unit+0xf4 wins) is consumed only by the phase-B damage/defense multiplier
refresh and by `weapon_mana_cost_for_target` @0x00531ea0 (rk:255409:
`ManaPerShot / factor` against per-unit mana) — weapons only.

### 5.4 Repair of completed units — price-clamped, never slowed

The applicator refuses completed units; repair goes through
`game_unit_advance_experience` @0x00429d90 (rk:32273-32306 — despite the
name, "add HP, optionally billing mana"): gate HP < maxdamage;
`pool[4] += (1/buildtime) × buildcost × delta`;
`price = pool[2] × delta × (1/buildtime) × buildcost`; if
`0 < pool[0] < price` the pool is drained toward zero and **the heal
still lands in full**; if pool[0] ≤ 0 the heal is free. HP accumulates
with a fractional byte (8.8-style, unit+0x10e) and is broadcast as a
kind-0xc packet. Callers: the repair order steps @0x00407190 (rk:5117;
`delta = workertime × 1/30`, 0x96-tick cooldown) and @0x00420e60
(rk:24879; range gate `dist ≤ 2 × builddistance`), the healing aura
(rk:241144, `falloff/count`), and free self-heal (§5.6).

### 5.5 Reclaim and abandonment decay

There is no player reclaim order for units; the only negative-amount
path is `game_unit_apply_self_damage` @0x00429d70 (rk:32259-32263):
`apply_damage(unit, unit, ticks × (−0.5f))` — the constant at 0x5ebfc8 is
**−0.5f**. Its caller is the under-construction unit's own `getbuilt`
mission step (@0x00402220, rk:1127-1155, gated on remaining ≠ 0): if the
applicator's built-this-tick flag (0x10000000 in unit+0xd0) is absent —
**no builder worked the frame** — the frame decays 0.5 build-points per
tick, refunding mana at full buildcost rate, until remaining ≥ 1.0 kills
the shell (no wreck-side refund). Feature reclaim (`reclaimable` etc.,
rk:124671+) exists as a feature-flag system but never touches the pool.

### 5.6 Self-heal — free

`game_unit_update_tick` @0x0051de30, rk:240148-240157 (verified): every
8th sim frame (`frame & 7 == 0`), built, not-dying, damaged units with
`healtime ≠ 0` call the §5.4 heal with `delta = healtime × 0.26666664`
(f32 × the double 8×0.03333333 @0x5f3210) and **consume = 0 — no pool
read at all**. TA:K regeneration is free (unlike TA's energy-billed
self-heal, §3.4). Local players only (the enclosing gate rk:240135).

## 6. Cross-cutting: economy order within the tick

### 6.1 TA (refines substrate.md §1.1)

Per sim frame (`sim_run_ticks` @0x00467785, rc:78061-78100): GameTime++ →
net dispatch → **unit phase** (per unit: orders run, so build/repair/
stockpile drains post demand and weapon fire drains pools immediately, in
player 0→9 / slot-ascending order) → projectiles → debris →
**`sim_player_tick_all`** (per player: AI budget, LOS, then — on the
player's 1 Hz timer — victory checks, commander respawn, **the economy
settle** §2.2, radar refresh) → features → the mislabeled GAF-anim step →
wind/meteors → (MP) `lobby_resource_share_tick` for the local player +
second net receive. Consequences: within a frame, a weapon that fires
before another unit's applicator call shrinks the pool that unit's *next
settle* will see, but demand-path consumers never contend within a frame —
they contend at the settle via the shared ratios. The settle sees
post-movement, post-projectile state of its own frame.

### 6.2 TA:K (refines substrate.md §2.1)

Per sim tick (@0x00526310, rk:246804-246873): frame++ → net → target
acquisition → **the main unit function @0x0051d3e0**: phase A multiplier
snapshot → **phase B per player: income/storage/demand sums → pool
income-add → capacity → throttle pool[2]** (§4.3) → phase C per player
per unit: weapon fire (per-unit mana), then `game_unit_update_tick`
(cloak/unit-mana recharge, free self-heal, then mission steps — **all
build/train/repair pool drains fire here, before that unit's movement**)
→ occupancy passes → **the pool finalizer per player** (SpecialLimit,
negative clamp, capacity clamp + wasted, history shift, zero
pool[3]/pool[4]) (§4.5) → projectiles → effects →
`game_update_player_slots` (victory timers + **allied sharing** §4.6) →
particles/UI. Consequences: income of tick N is visible to tick N's
drains; pool[2] is computed from tick N's demand-sum *forecast* but
applied to tick N's actual drains; overflow discard happens after all
drains; sharing sees the post-finalizer pool.

### 6.3 Float operations inventory (lockstep-critical)

- TA: every economy quantity is IEEE **float32** with x87 float80
  intermediates inside a statement; lifetime stats are **doubles**.
  Specific ops to replicate: the applicator's
  `fild int32 buildtime; fdivr; fsub` chain with f32 stores of remaining
  but f64+ deltas for costs/HP (§3.1); `__ftol` (truncate) at: cloak cost,
  stockpile prorations, cancel refund, HP ladder products; unsigned
  integer divisions at `workertime/30`, capture and reclaim seeds; the
  extractor's `Σ<<16` then ×2⁻¹⁶ double normalize; the AI multiplier
  f32×f64 products (§1.6).
- TA:K: pool arithmetic is float32 with two true-double lifetime
  accumulators; the per-tick income/demand scale is the **8-digit literal
  0x3FA11110F46EFD39**, multiplied f32×f64 and kept in float80 across up
  to three consecutive adds before f32 stores (asm 0x51d84d-0x51d871) —
  bit-fidelity requires reproducing the extended-precision intermediate,
  not double rounding per add [U11]; parse-time constants use the true
  1/30 double (§5.1); `__ftol` truncation at the HP display recompute;
  the f32 reciprocal `1/buildtime` is computed once at parse and reused
  (never re-divided).

## 7. TA ↔ TA:K variance table

| Dimension | TA | TA:K |
|---|---|---|
| Resources | metal + energy per player | one pool (Mogrium/"Mana") per player + per-unit caster mana |
| Income cadence | 1 Hz settle per local player | every tick, every player (incl. remote) |
| Income units | FBI value credited once per second | FBI value × 0.03333333 (8-digit literal) per tick |
| Site-gated income | metal extractor: footprint Σ(metal_byte+1) × extractsmetal, cached at placement | lodestone: mogriumincome × sacredsite, requires covering the sacred feature's whole footprint, re-checked every tick |
| Environment income | windgenerator × live wind float; tidalgenerator × map tidal (default 0.5) | none |
| Conversion income | makesmetal (energy-satisfied gate + 2:1 auto-toggle w/ RNG) | none |
| Storage | per-axis caps rebuilt per settle + engine base floor max(start,200); overflow → lifetime "wasted" doubles at the settle | capacity rebuilt per tick (min 1.0, or SpecialLimit); overflow discarded in the per-tick finalizer → MogriumWasted double |
| Starting stock | lobby/OTA values into pools + cap bonus | spawn grant = starting units' mogriumstorage (§4.4) |
| Shortage model | grant-refusal stall: all-or-nothing per tick per consumer, driven by per-axis carryover settled with player-global ratios; one window of overdraft | proportional: work × pool[2] forecast throttle, then clamp to live pool[0]; builds slow smoothly, never stop |
| Build applicator | remaining −= ⌊workertime/30⌋/buildtime per tick; drains prorated buildcost{energy,metal}; HP truncation ladder 0→maxdamage | remaining −= throttled workertime/30 × (1/buildtime); drains prorated single buildcost; HP snapped by `__ftol((1−rem)×maxdamage)` |
| Assist | additive, uncapped, per-builder stall | additive, uncapped, per-builder clamp — iteration-order dependent |
| Factory vs builder | same applicator, same math | same applicator, same math (training = construction) |
| Repair | +1 HP and +1 energy-demand per tick flat; stall-gated all-or-nothing | HP at workertime rate; price = pool[2]-scaled buildcost fraction, clamped to pool; heal never slowed |
| Self-heal (`healtime`) | +1 HP / 8 ticks, energy-billed via the repair path | healtime×(8/30) HP / 8 ticks, free |
| Reclaim | features: lump metal+energy after a (m+e)/2+15-tick channel; units: damage pulses, lump (1−rem)×buildcostmetal on kill | no unit/feature reclaim economy; only under-construction cancel/decay refunds |
| Abandoned frames | decay 1/buildcostenergy progress per tick after 30 idle ticks, metal refund | decay 0.5 build-points per unworked tick, full mana refund |
| Capture | free; time from cost/HP/veterancy formulas (§3.6) | no capture |
| Resurrect | latent engine support, free, buildtime×0.3 | absent |
| Cancel refund | trunc((1−rem)×buildcostmetal), metal only | reclaim-direction refund at full rate until the shell dies |
| Veteran econ coupling | kills speed up unit-reclaim damage; kills slow being-captured | veteran discount divides weapon ManaPerShot only; never builds |
| Kill bounty | none | mogriumbounty → killer's pool (engine-live, data-dormant) |
| Sharing | explicit flags; every 2 s to the poorest ally; metal ×1/3, energy ×0.5 over threshold; via receiver's next settle | automatic; every 30 ticks per player; (ratio−0.5)×0.01×capacity to *each* ally, live transfer clamped to headroom |
| AI handicap | production ×0.5/×0.7/×1.0 by difficulty | none |
| Econ-RNG | metal-maker toggle `rand(5)` on the sim stream | none |

## 8. DELTA appendix — kbot `engine/sim` vs this spec

kbot today (read from source; migration classes as in substrate.md §5):

| # | Dimension | kbot today | Engines | Class / note |
|---|---|---|---|---|
| 1 | Pool authority | pools are display-only: "the sandbox never gates on stock" (`step.go:98-101`); weapon shots floor at 0 without gating (`step.go:1289-1297`); build drains feed a HUD tally (`drainBuildCost`, `step.go:419-441`) | TA gates weapons hard and stalls builders; TAK throttles builds and gates weapons on unit mana | **replace** — pools must become authoritative; this is the core of the phase |
| 2 | Income model | per-tick `gen × dtSec` at 40 Hz from meta Make{Metal,Energy,Mana}, clamped [0, cap] (`stepEconomy`, `step.go:102-153`) | TA: 1 Hz settle w/ per-second credits; TAK: per-tick × 0.03333333 | **replace** — split per engine; adopt the exact constants and cadence |
| 3 | Numeric type | Q16.16 fixed (`fixed.Fixed`) | float32 x87 both engines | **replace** — float32 economy (substrate delta row 12; K-1 experiment) |
| 4 | Income sources | flat MakeMetal/MakeEnergy/MakeMana only | TA extractor map yield / makesmetal / wind / tidal / solar-activation; TAK sacred-site gating | **replace** — model each source; extractor needs the plot-cell metal map, lodestone needs feature-footprint coverage |
| 5 | Activation economics | `setActivation` runs COB + pins the port, no econ effect (`world.go:856-903`) | TA active bit gates energyuse/production suites; metal-maker auto-toggle; cloak decloak-on-empty | **replace** |
| 6 | Base storage | 1000 all-resources floor seeded once (`resBaseStorage`, `step.go:124-158`) | TA: max(start,200) cap bonus + lobby/OTA start stock; TAK: none (spawn grant instead) | **width-enforce** — parameterize per engine |
| 7 | Build pacing | `durSec = clamp(buildtime/workertime, 2 s, 60 s)`, pct/tick = 100/(durSec×40) (`step.go:270-276`) | TA: ⌊workertime/30⌋/buildtime per tick, no clamp; TAK: workertime×(1/30)×(1/buildtime) throttled | **replace** — drop the 2-60 s clamp; adopt integer-division (TA) and throttle (TAK) semantics |
| 8 | Build HP growth | Health += pctPerTick capped 100 (percent HP) (`step.go:277-283`) | TA: int16 HP truncation ladder from 0; TAK: HP = ftol((1−rem)×maxdamage) | **replace** — engine HP widths + exact ladders |
| 9 | Assist | none — one buildee per builder, no stacking | additive uncapped in both engines | **replace** (add) |
| 10 | Build decay | unworked frames decay at half default pace, resources lost, collapse at 0 (`stepBuildDecay`, `step.go:160-204`) | TA: 1/buildcostenergy per tick after 30 idle ticks, metal refunded; TAK: 0.5 pts/tick, mana refunded | **replace** — engine formulas + refunds |
| 11 | Repair/reclaim/capture | absent (repair gesture just resumes construction, `step.go:342-356`) | TA full suite (§3.4-3.8); TAK repair/decay only | **replace** (add) |
| 12 | Stall behavior | n/a (infinite pools) | TA grant-refusal w/ carryover; TAK proportional | **replace** (add) |
| 13 | Sharing/transfers | absent | both engines have them (MP) | **replace** (add, wire-level) |
| 14 | Order in tick | economy after projectiles, decay last (`step.go:31-96`) | TA settle inside the player phase at 1 Hz; TAK income before per-unit updates, finalizer after | **reorder** |
| 15 | Difficulty/RNG hooks | none | TA AI ×0.5/×0.7; metal-maker rand(5) | **replace** (add; keep the RNG draw on the shared stream in draw order) |

kbot's TAK meta already round-trips `MogriumStorage`/`MogriumIncome`
(formats/gamedata/tak/unit.go) — the §4 naming decision (one pool, UI name
"Mana") can stand, but the studio's `CostMana` should map to `buildcost`.

## 9. Worked examples

### 9.1 TA — Commander builds a Metal Extractor

FBI: ARMCOM `WorkerTime=300`, `Builddistance=60`; ARMMEX
`BuildTime=1800`, `BuildCostEnergy=521`, `BuildCostMetal=50`,
`MaxDamage=170`, `EnergyUse=3`, `ExtractsMetal=0.001`,
`ActivateWhenBuilt=1`.

Applicator inputs: `amount = ⌊300/30⌋ = 10` (unsigned int division);
per-tick progress = 10/1800; total = **exactly 180 ticks (6.0 s)**.
Per-tick table (float32 stores, x87 intermediates; ΔE/ΔM are the amounts
posted to the commander's econ slot demand):

| tick | remaining (f32) | ΔE | ΔM | ΔHP | HP |
|---|---|---|---|---|---|
| 1 | 0.99444443 (0x3F7E93E9) | 2.8944445 | 0.2777778 | +1 | 1 |
| 2 | 0.98888886 (0x3F7D27D2) | 2.8944445 | 0.2777778 | +1 | 2 |
| 3 | 0.9833333 (0x3F7BBBBB) | 2.8944445 | 0.2777778 | +1 | 3 |
| … | −10/1800 each tick | ≈const | ≈const | trunc ladder | … |
| 10 | 0.9444443 (0x3F71C71A) | 2.8944445 | 0.2777778 | +1 | 10 |
| 180 | 0.0 | — | — | ladder totals **170** | 170 |

Demand ≈ 86.8 E/s + 8.3 M/s while building. With the standard 1000/1000
start and commander income (+25 E, +1 M per settle) no stall occurs for
many windows; when the pool does empty, the applicator's grant is refused
outright (tick contributes nothing) until the carryover clears (§2.2).
On completion: `activatewhenbuilt` raises the ACTIVE bit; the placement-
time cached yield starts flowing each settle as
`0.001 × Σ_footprint(metal_byte + 1)` metal, gated on the energy axis
being unstalled (EnergyUse=3 posts 3 E/s demand); the settle also adds
nothing to storage (both storages are 0).

### 9.2 TA:K — Aramon builder raises a Lodestone on a 1.0 sacred site

FBI: ARABUILD `workertime=10`; ARALODE `buildtime=92`, `buildcost=280`,
`mogriumincome=10`, `mogriumstorage=1000`; feature `sacredsite=1.0`.

Build phase (pool ample, single builder, pool[2]=1.0): per tick
`amount = 10 × 0.03333333 = 0.33333330…` (float80);
`eff = amount × (1/92)f32 = 0.0036231881…`;
`cost = eff × 280 = 1.0144926…` mana/tick. Remaining walks down in f32;
completion on **tick 277** (9.23 s — f32 rounding costs one tick over the
ideal 276), total mana drained ≈ **281.02** — the engine charges the full
tick cost even on the finishing partial tick, so a build slightly
overpays its `buildcost` (again lockstep-relevant). During the build the
lodestone contributes nothing (income requires remaining == 0.0);
the builder's presence adds `10 × (1/92) × 280 = 30.43` mana/s to the
demand sum, so pool[2] throttles proportionally whenever
`pool[0] < 1.0145` at phase B time.

Completion tick: HP snaps to maxdamage, the applicator's completion
dispatch runs. Next tick's phase B: the footprint scan finds the sacred
feature fully covered → income += `10 × 1.0`; capacity_sum += 1000 (so
pool[1] jumps from 1.0 to ≥ 1000); pool[0] then grows
`10 × 0.03333333 = 0.3333333` per tick:

| tick after completion | pool[0] (f32 accumulation) |
|---|---|
| 1 | 0.3333333 |
| 2 | 0.6666666 |
| 3 | 0.9999999 |
| 10 | 3.3333328 |

(Note the f32 drift — after 3 ticks the pool holds 0.9999999, not 1.0.)
Had the lodestone been placed off-site or covering the stone only
partially, income would be exactly 0 (§4.3).

## 10. UNKNOWN register & proposed experiments

**TA**

- **[U1] unit+0x110 bits 0x10000000/0x20000000 spawn setters** — the
  alive and structure-like flags are assembled by whole-dword stores;
  behaviorally pinned (transport exclusion rc:72614-72615; econ branch)
  but the source FBI field (bmcode? canmove?) is inferred. *Experiment:*
  memory-watch unit+0x110 at spawn of a plant vs a tank.
- **[U2] plot-cell metal byte writer** — the 0xd-stride cell array at
  `g_sim_base+0x14287` carries per-cell metal in byte +7; the map-loader
  store (and its TNT source field) was not located. *Experiment:* craft a
  TNT with one known metal patch via kbot, dump the cell array live.
- **[U3] unit+0x110 bits 0x4/0x8 writers** — the "moving" pair gating
  mobile energyuse and `cloakcostmoving`; setters are whole-dword stores.
  *Experiment:* watch the low byte while a vehicle starts/stops.
- **[U4] `init_cloaked` application** — parsed to unitdef+0x241 bit 4;
  the spawn-time copy into unit flag 0x800 not located (same problem as
  U1).
- **[U5] share-threshold writers** (player+0xe4/+0xe8) — consumed by §2.6;
  set by console/ally-dialog paths not traced.
- **[U6] metal-maker scan dispatcher** — the per-player helper object and
  its vtable @0x4fe970 are proven; the frame-loop that invokes the scan
  slot was not located (cadence is self-managed at 30 frames).
- **[U7] settle-timer phase** (player+0xf0 initialization) — zeroed with
  the player struct, giving all local players the same 1 Hz phase from
  GameTime 0; an explicit initializer was not found. *Experiment:* log
  the first settle tick per player in a 2-human game.
- **[U8] x87 float80 vs float64 emulation** — the applicator keeps
  remaining/delta in 80-bit between stores (§3.1); a Go port computes in
  float64. Divergence is possible in principle. *Experiment:* exhaustive
  sweep of (buildtime, workertime, maxdamage) over shipped FBI values
  comparing an 80-bit emulation against float64 intermediates for
  remaining/HP trajectories.
- **[U9] unit-reclaim damage 32-bit imul wrap** for extreme modded stats
  (§3.5) — spec as int32 wrap; verify with a modded FBI.
- **[U10] `order_repair_exec` @0x00401e19 issuance** — the repairee-side
  order's creator was not traced (behavior itself is pinned).

**TA:K**

- **[U11] float80 spill points in the pool update** — the three
  income adds (§4.3) and the applicator chains run in x87 registers; the
  spec assumes MSVC keeps them extended between the identified stores.
  *Experiment:* same emulation sweep as U8 against a live pool trace
  (autostop deterministic mode + savegame diff makes this precise).
- **[U12] aura template TDF keys** — the three unitdef modifier blocks
  (radii +0x1ce/+0x1e2/+0x1f6) are parsed via a vtable'd sub-object;
  their TDF section names were not chased (healer units, e.g. the Aramon
  priest, are the consumers). Combat-adjacent; the mana billing path is
  pinned (§5.4).
- **[U13] veteran build-speed helper @0x004d4b30** — computes
  `max(1, ftol(1 + 0.1×level))` but no C-level caller was found; possibly
  dead or vtable-invoked. *Experiment:* asm call-target scan; or level a
  builder in-game and time a build.
- **[U14] `getbuilt` decay gate flag** — the mission-step `flags & 1`
  sub-state (§5.5) wasn't traced to its producer. *Experiment:* abandon a
  construction and time the 0.5 pts/tick refund.
- **[U15] pool[5] campaign writers** — only the savegame/bank load writes
  MogriumSpecialLimit; which campaign scripts set it is unknown (search
  campaign HAPI data).
- **[U16] fractional-HP packing in the heal path** — the 8.8 fraction
  byte at unit+0x10e interacts with an elided `__ftol` (asm
  0x429e30-0x429e90 would settle it).

**Corrections owed to sibling documents** (verified here): substrate.md
§1.2 "once per tick" economy cadence and its §1.1 step 7
`econ_reset_player_income_rates` description (§1.1); substrate.md §2.4/§6
TAK-3 Mogrium unknown (closed by §4.1); combat.md §7.2's
"mogriumbounty credited to the killer" stands but should note the field
is unset in retail data (§4.1); combat.md §5.2.5's "interrupted
construction decays per tick via constant `_DAT_005ebfc8` [U-TAK15]" is
closed: the constant is −0.5f (§5.5).
