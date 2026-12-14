# Lisp wiki — Jak 2 specifics

What differs in Jak 2. Read [common.md](common.md) first: only real differences live here. Index: [index.md](index.md).

## 3.1 Vehicles: flags, grab rails, driver methods

All ambient and player vehicles derive from `vehicle`
(`goal_src/jak2/levels/city/traffic/vehicle/vehicle.gc`). The
`rigid-body-vehicle-constants` `:flags` bitfield configures gameplay:

| Bit | Hex | Effect |
|---|---|---|
| 2 | `#x04` | `guard-vehicle` — Crimson Guard asset (Hellcat, Guard Bike). |
| 3 | `#x08` | `vehicle` — standard vehicle physics. |
| 5 | `#x20` | `allow-gun` — Jak can draw & fire guns while driving. |
| 6 | `#x40` | `allow-flight-zones` — R2 switches low/high altitude corridors. |

`#x6c` = flight + guns on a guard vehicle.

```lisp
;; unarmed guard-derived vehicle — override method-94 or it SIGSEGVs on the
;; missing turret when the player takes control
(defmethod vehicle-method-94 ((this paddywagon))
  ((method-of-type vehicle vehicle-method-94) this)
  0
  (none))
```

Grab rails: define `:grab-rail-count` + `:grab-rail-array` for
long-range edge-grab boarding (Triangle -> hang -> Cross -> cockpit).
Small bikes use `:grab-rail-array #f` and seat Jak instantly. There is
also a flight "turtle-flip" gotcha: moving `cm-offset-joint` without moving
every flight control-point array (`*-thruster-array`, `stabilizer-array`) by
the same vector flips the vehicle upside down. Verified: jak2, the
jak2-mod-transport-ag-traffic mod repository,
`docs/modding/current_mod/transport_traffic_readme.md`.

## 3.2 Traffic manager

`*traffic-manager*` owns ambient city actors. Change large dynamic state
by event, not by hand-spawning: `(send-event *traffic-manager*
'deactivate-by-type (traffic-type ...))` recycles existing actor slots.
When spawning ejected riders, always check
`(when (-> spawn-params nav-mesh) ...)` first — a missing nav-mesh causes
an infinite spawn-retry loop and memory exhaustion.

The tracker-array naming in the decompiled source is swapped:
`citizen-tracker-array` holds vehicles, `vehicle-tracker-array` holds
pedestrians. `activate-one-vehicle` is actually the pedestrian picker —
confirmed by the `tracker-index` assignment in
`reset-and-init-from-manager` (vehicle types get `tracker-index` 1,
pedestrian types get 0).

```lisp
;; traffic-type 21 is an "invalid/none" sentinel (ctywide-obs.gc,
;; get-random-parking-spot-type), not a spawnable slot — new custom traffic
;; types must start at 22; the per-type arrays are sized 0..20
(if (!= a1-5 (traffic-type traffic-type-21)) ...)
```

Spawn ratios are governed by `want-count` (-> `target-count`, the live cap
`activate-by-type` enforces), not by the random type draw:

```lisp
(set! (-> info target-count) (max 0 (+ want -1)))
```

## 3.3 Virtual method / state residency in practice

Jak 2 hits the [general vtable trap](common.md#147-virtual-methodstate-residency-the-vtable-trap)
most with traffic/vehicle actors: define **all** their `:virtual #t`
states and methods in a resident file (`vehicle.gc`, `car.gc`), never in
a mission DGO. Symptom in the log:
`sending traffic-on to #<... :state process-drawable-art-error>` or an
actor stuck `inactive`/invisible in free-roam.

## 3.4 Live re-skinning a process

Calling `initialize-skeleton(-by-name)` again on a live process swaps its
mesh and animation set while keeping its identity. Proven safe in the
base game on reconfigurable objects (`widow-extras.gc`,
`metalkor-setup.gc`). The risk is `target` only: `target` sets up
`joint-mod`s (neck look-at, gun aim, IK) against fixed joint indices of
`skel-jchar`. Re-skinning `target` to a skeleton with a different joint
layout makes those `joint-mod`s index the wrong joint or go out of
bounds. A stub process with no `joint-mod`s has nothing to desync.

```lisp
;; from the REPL — check whether the joint count actually changed before/after
(-> *target* node-list length)
(initialize-skeleton-by-name *target* "skel-crimson-guard-level")
(-> *target* node-list length)
```

## 3.5 Merc geometry & FR3 residency

Imported models built with `build-actor` produce a merc art-group whose
geometry (`.fr3`) must be resident wherever the actor is drawn. If an
actor is spawned globally but its `.fr3` is level-scoped, it renders as
nothing or crashes on relocate. Keep custom-model geometry in a resident
art-group, or bind the process's level to the level that owns the
geometry (see [1.2.5](common.md#125-bind-a-model-to-a-process-initialize-skeleton)).

To bake a model's geometry into a level that doesn't natively own it (a
"no-borrow" injection), declare the pairing in the decompiler config:

```jsonc
// decompiler/config/jak2/jak2_config.jsonc
"extra_art_groups_by_dgo": {
  "LWIDEA.DGO": ["transport-ag:LPROTECT.DGO"]
}
```

`"<art-group-name>:<HOME.DGO>"` — the `:<HOME.DGO>` part tells the
extractor which level's texture remap table to resolve textures against;
omitting it lets the decompiler pick the first level containing the art
group, which may lack the required texture page. Rebuild and re-extract:

```bash
task build-release-decomp
task extract
```

Then add the art-group `.go` (and its `tpage-*.go`) to the target level's
`.gd`, **before** the level's own `.go` (the BSP entry must stay last):

```lisp
  "tpage-2869.go"
  "transport-ag.go"
  "lwidea.go"
 ))
```

A dynamically-spawned actor has no pre-placed BSP entity, so
`skeleton-group->draw-control` cannot resolve one on its own. Bind the
process to a resident entity before `initialize-skeleton` — in Haven
City, `(ctywide-entity-hack)` does this; elsewhere, bind explicitly:

```lisp
;; Haven City
(defbehavior custom-actor-init-by-other custom-actor ((arg0 custom-actor-params))
  (ctywide-entity-hack)
  (initialize-skeleton self <skeleton-group> (the-as pair 0)))

;; a level without ctywide (e.g. the Strip Mine)
(with-pp
  (let ((lvl (level-get *level* 'strip)))
    (when (and lvl (> (-> lvl entity length) 0))
      (process-entity-set! self (-> lvl entity data 0 entity))
      (set! (-> self level) lvl)
      (set! (-> pp level) lvl)))
  (initialize-skeleton self <skeleton-group> (the-as pair 0)))
```

Troubleshooting:

| Symptom | Cause | Fix |
|---|---|---|
| Model is invisible, but the process runs and sounds play | Geometry not in the resident `.fr3` | Add to `extra_art_groups_by_dgo`, `task extract` |
| Crash with `process-drawable-art-error` | Art-group `.go` not in the active DGO, or entity binding missing | Add to `.gd`, call `ctywide-entity-hack` / `process-entity-set!` before `initialize-skeleton` |
| Model is white/shiny (untextured) | Wrong texture remap table | Append `:<HOME.DGO>` to the `extra_art_groups_by_dgo` entry |
| Visible in one Haven City zone, not another | Only baked into one of `LWIDEA`/`LWIDEB`/`LWIDEC` | Bake into all three DGOs the actor should exist in |

Target DGO selection for Haven City specifically:

| Target DGO | `.fr3` | Residency scope | Best used for |
|---|---|---|---|
| `GAME.CGO` | `GAME.fr3` | Every level globally | Global weapons, player skins, universal UI effects |
| `CWI.DGO` | `ctywide.fr3` | Permanent anywhere in Haven City | Core city systems, global city vehicles, persistent actors |
| `LWIDEA.DGO` / `LWIDEB.DGO` / `LWIDEC.DGO` | `lwidea.fr3` / `lwideb.fr3` / `lwidec.fr3` | Zone-swapped via traffic manager (`ctywide` slot 1) | Ambient traffic vehicles, zone-specific pedestrian actors |

## 3.6 Traffic engine & Haven City population

Haven City's whole ambient population is decided by which level is
borrowed into `ctywide` slot 1: `lwidea` = peace, `lwideb` = Metal Head
invasion, `lwidec` = roboguards. `lwide-activate` reacts to the swap. For
a permanent override, write `user-default` (not `set-setting!`, which
binds the setting to the calling process — a debug-menu pick-func dies
and takes it with it):

```lisp
(set! (-> *setting-control* user-default borrow) '((ctywide 1 lwideb special)))
(apply-settings *setting-control*)
```

`ctywide` borrow slot 0 is unused for the whole game except "destroy the
blast bots" (`(ctywide 0 lbombbot display)`) — free real estate for a mod,
with a memory budget retail already proved:

```lisp
'((ctywide 0 lbombbot display) (ctywide 1 lwideb special))
```

Swapping `lwideb` in also **clears** the `target-jak` alert flag, which
drops `jak` from every guard's focus collide-spec in
`crimson-guard::citizen-init!` — "guards ignore Jak" during an invasion
is retail behavior, not something a mod has to write:

```lisp
(logclear! (-> gp-0 alert-state flags) (traffic-alert-flag target-jak))
```

`reset-actors` (death / checkpoint restart / `(mi)`) calls every active
level's `activate-func` in `*level*` slot order, and nothing orders
`ctywide` before `lwidea`. When `lwidea` gets the lower slot,
`ctywide-activate` runs *after* `lwide-activate` and wipes the population
it just installed — Haven City respawns empty and guards stop reacting.
Fix by re-running `lwide-activate` at the end of your `init-params`:

```lisp
(dotimes (i (-> *level* length))
  (let ((lev (-> *level* level i)))
    (when (and (= (-> lev status) 'active) (= (-> lev name) 'lwidea))
      (lwide-activate lev 'life))))
```

`reset-and-init-from-manager` is the single wipe point for both halves of
the city's traffic config: it clears every
`object-type-info-array[0..19].level` (slot 20 alone gets `'ctywide`
back, so `spawn-all` skips every other type) *and* resets `alert-state`
(clearing `target-jak` and any forced war-zone alert). Restoring only the
level bindings fixes the empty city and leaves the guards deaf — reset
both:

```lisp
(set! (-> a1-3 level) #f)                              ;; the wipe (native)
(set! (-> this object-type-info-array 20 level) 'ctywide)
(reset (-> this alert-state))                          ;; the wipe (native)
```

The camera, not Jak, keeps the traffic awake. `per-frame-cell-update` (`traffic-engine.gc`)
marks a city cell active when the math camera is within the cell's radius + 20 m of it, or within
radius + 200 m (vehicles) or + 120 m (pedestrians) with the cell in the view frustum, and
`update-traffic-amount` sends `'traffic-off` that same frame to every citizen and guard outside
the active cells: the process goes `inactive` and is reused for a new spawn elsewhere, under the
same handle. A guard picked before a camera move can be another guard in another street a frame
later; compare its place frame to frame, or choose units already in the camera's frame. The same
rule in Jak 3: [jak3.md 4.18](jak3.md#418-what-the-game-removes-out-of-its-players-view).
Verified: jak2, `levels/city/traffic/traffic-engine.gc`; the Rebellion mod's cover runs (a duel
pair gone, then back elsewhere, the frame after each camera move), 2026-12-10.

## 3.7 Process heap & art-group lifetime diagnostics

A process printed by the REPL as `:heap N/N` (used == total) has already
run through `dead-pool-heap::shrink-heap`, called as soon as `init` ends
on a `go`. A `process-drawable` with only ~1.3 KB of heap use never
allocated its skeleton/draw-control — it went to
`process-drawable-art-error` even though nothing was printed (that state
only draws debug text). A healthy actor is several KB.

`skeleton-group->draw-control` resolves the art-group in `(-> pp level)`,
so a runtime-spawned actor must live in the level that ships its `-ag.go`
*and* its texture page. `lwidea`/`lwideb`/`lwidec` borrow `ctywide`'s
heap, so `ctywide` always outlives them — publishing a `ctywide`
art-group into an lwide level's directory with `set-loaded-art` is
lifetime-safe; the reverse dangles:

```lisp
(set-loaded-art (-> lwide-level art-group) (art-group from ctywide))
```

The `art-group-load-check` disk-loading fallback only runs inside
`(when *debug-segment* ...)` — a runtime-spawned actor whose art-group
lives in a different level than the spawning process works in a `-debug`
boot and silently fails in retail: `initialize-skeleton` goes to
`process-drawable-art-error`, which only draws debug text, so nothing is
printed either way. Ship every runtime-spawned actor's art-group already
present in its spawn level's `.gd`; don't rely on the disk fallback.

City traffic spawns (`vehicle-spawn` / `citizen-spawn`) and a bare
`(process-spawn ...)` both draw from `*default-dead-pool*` with a
`#x4000` stack. A menu action that sends `'kill-all` then `'spawn-all` in
the same frozen (`'menu` master mode) frame churns roughly 150 of those
slots and can starve anything else trying to spawn that frame —
`process-spawn` returns `#f` silently on exhaustion. Never spawn without
checking the result:

```lisp
(get-process *default-dead-pool* arg1 #x4000)
```

## 3.8 Memory

Kernel entry: `goal_src/jak2/kernel/gcommon.gc`,
`goal_src/jak2/engine/level/level.gc`.

```lisp
;; goal_src/jak2/kernel/gcommon.gc
;; raise the ceiling used by valid? to 512 MB
(defconstant END_OF_MEMORY #x20000000)

;; goal_src/jak2/engine/level/level.gc
;; level-heap size = multiplier x base. 15.0 (Jak 3's value) over-allocates
;; on Jak 2 (it loads ~35 MB resident first) and panics at boot. 12.0 is
;; the tested safe value: ~215 MB level heap, ~60 MB spare — a 10x increase
;; over the PS2.
(defconstant DEBUG_LEVEL_HEAP_MULT 12.0)
```

## 3.9 Additional verified facts

A Jak hidden with `no-draw` while he spawns at a continue point falls through the city and dies
(`target-continue`, `target-falling`, `target-hit` from the endless fall, `target-death`), and
each continue resets every actor of the city: a smoke run that hid Jak before its warp to
`ctyinda-start` died every 3 s for 10 minutes, the screen blacking out each time. Hiding him only
while `(collide-status on-ground)` is set in his `control status`, and showing him otherwise, kept
him standing for whole runs. Refusing attacks (`state-flags disable-attacks`) does not help: the
endless fall passes that test (`target-handler.gc`). Why `no-draw` drops him: [jak3.md
4.34](jak3.md#434-the-player-hidden-his-bones-and-his-collision). Verified: jak2,
`engine/target/target-handler.gc`; the Rebellion mod's cover runs, 172 continues with Jak hidden
at spawn, none hidden on the ground only, 2026-12-10.

`enemy && !guard` on `process-mask` isolates city Metal Heads exactly:
`citizen-enemy::citizen-init!` sets `enemy`, `crimson-guard::citizen-init!`
clears it and sets `guard`, plain citizens have neither. No type check
needed:

```lisp
(and (logtest? (-> p mask) (process-mask enemy))
     (not (logtest? (-> p mask) (process-mask guard))))
```

`hover-enemy` needs a per-level `*nav-network*`, which some levels lack —
every network call in its methods sits behind the `honflags-0` bit
(retail's "following a scripted path" flag). Setting that flag
permanently gives free flight with no network, at the cost of obstacle
avoidance:

```lisp
(logior! (-> this hover flags) (hover-nav-flags honflags-0))
```

Resizing a decompiled runtime-only struct (e.g. adding a field) breaks
any sibling field declared with a hard-coded `:offset`. Re-express it as
an overlay on another field so the compiler recomputes the offset
instead:

```lisp
(vehicle-tracker-array traffic-tracker :inline :overlay-at (-> tracker-array 1))
```


**A build-actor guard plays the stock guard's clips and death.** A recolored `crimson-guard`
built by `build-actor` (same 38 joints) can look its clips up in the stock art group: right after
`initialize-skeleton`, find `"crimson-guard"` in `(-> this level art-group string-array)` and set
`(-> this draw art-group)` to the matching `art-group-array` entry (its own lods stay; never
`load-to-heap-by-name`, which loads from disk in a debug boot). It has no effect-control (no
`effect-name` lump), so allocate one on the process heap with `(effect-control-flag ecf0)`:
`do-effect` then sends the process `'effect-control` before each effect, as stock `citizen-enemy`
does. Answer `'death-default` with `#t` and make the cloud yourself: the effect's `death-timer`
sends the mesh to the generic renderer, which crashes on build-actor's dummy `merc-ctrl`. The
stock `death-default` is 75 ticks over the time factor (15 frames), mesh drawn 4 frames, part 73
through `merc-death-spawn`. Run the cloud in a child process: the die states wait for children
before `cleanup-for-death`; re-read the guard from `(-> self parent)` after each `suspend`.

**A build-actor model has no collision meshes.** `initialize-skeleton` calls
`find-collision-meshes` (`engine/collide/collide-shape.gc`), which reads the mesh prims' meshes from
the `'collide-mesh-group` lump of `(-> this draw jgeo extra)`. A build-actor joint geometry has no
such lump: every mesh prim keeps its mesh `#f` and the log prints `ERROR: Failed to find collision
meshes`. On a Hellcat (`car.gc` `allocate-and-init-cshape`) the mesh prim is the one prim that
collides with Jak and his attacks, so Jak's blows and Dark Jak's bomb go through a recolored one.
Right after `initialize-skeleton`, put the stock art group's joint geometry in `draw jgeo` (the
stock skeleton group's `jgeo` index into the stock art group), call `find-collision-meshes` on the
root, and put the build-actor one back; the first lookup's error line still prints. Jak 3 is the
same (`goal_src/jak3/engine/collide/collide-shape.gc`): a Jak 2 Hellcat rebuilt with build-actor for
Jak 3's `h-hellcat` found 1 mesh of 1 with the swap to `hellcat-ag`'s joint geometry, 0 without it.
The stock art group must be in a loaded level (`art-group-get-by-name`): where it is not, there is
nothing to swap in. Its shadow (`shadow-geo`, entry 4 of the Hellcat's art group) can be copied
to `draw shadow` the same way. Verified: jak3, the New Dawn mod's test `hellcat-look`, 2026-12-14. Where no stock art
group is loaded, let the spheres meet Jak instead: with flag 8 in the rigid-body constants (the
Hellcat's), `alloc-rbody-control!` (Jak 3 `levels/city/traffic/vehicle/vehicle.gc`) gives the sphere
prims (`prim-type` -1) `collide-as` `vehicle-sphere` alone and leaves Jak to the mesh prim; after it,
`iterate-prims` the root and add `vehicle-mesh` to each sphere's `collide-as` and `jak player-list` to
its `collide-with`, as the cars without flag 8 have. A line-sphere probe with `vehicle-mesh` and the two
list bits then hits the vehicle (t 0.29), and misses it with the bits taken off again. Verified: jak3,
the New Dawn mod's test `bop-hellcat-hit`, 2026-12-14.

**At alert 0 the city flies one guard bike and one Hellcat.** `update-alert-state`
(`traffic-engine.gc`, run by `update-traffic` every frame) copies the alert level's row of
`*alert-level-settings*` and rewrites each guard type's `target-count` from it; row 0 gives
`bike-turret` and `hellcat-turret` a `target-count` of 1, and `activate-by-type` spawns only while
`active-count` is below `target-count`. Raising `want-count` alone leaves one of each: set their
`target-count` too, each frame after `update-traffic` (in `traffic-manager`'s `update`, before
`kill-excess-once` and `spawn-all`).

**A foreground collide-cache probe needs the list bits.** A line-sphere probe through
`*collide-cache*` walks the actor lists only when its `collide-with` has `hit-by-player-list`
and `hit-by-others-list`: `(collide-spec vehicle-mesh)` alone hits no vehicle (`t` stays at
-100000000), with the two list bits it hits a Hellcat's mesh.

**The city's anti-air turrets exist only near the camera.** Each `cty-guard-turret` entity
(`levels/city/ctywide-obs.gc`; nine in the city, one in the Industrial section, `cty-guard-turret-3`
in `ctyinda`) has the `ctywide` bit in its kill-mask. An entity is born only when its kill-mask
shares no bit with its level's `task-mask`, which takes `ctywide` from the `task-mask` setting
(default `ctywide never`): `traffic-manager-init-by-other` clears it
(`(add-setting! 'task-mask 'clear 0.0 (task-mask ctywide))`), and the city's visibility from the
camera does the rest (`engine/entity/entity.gc`, the actor birth loop). A turret 134 m from
`ctyinda-start` is not born; with the camera 12 m from it, it is.

Verified: jak2, `engine/collide/collide-shape.gc`, `levels/city/traffic/traffic-engine.gc`,
`levels/city/traffic/traffic-manager.gc`, `engine/entity/entity.gc`; the Rising Resistance mod's
smoke tests H1 (`mesh prims 1 with a mesh 1`, `probe hellcat t 0.3049`) and W1 (5 blue and 5 red
guard vehicles out at alert 0; no turret from `ctyinda-start`, the turret up 12 m away),
2026-12-14.

**A guard vehicle takes Jak as its foe in two places.** A `vehicle-guard` chases and shoots its
`pursuit-target` (a handle; `vehicle-guard.gc`). Jak becomes it through `vehicle-method-134`,
called by `vehicle`'s `'attack` handler when the attack's offender is Jak (an AI-driven guard
vehicle, flag `#x04` of 3.1) and by the `'impact-impulse` case when Jak rams it hard, and through the
`'alert-begin` event, which `send-alert-events` (`traffic-engine.gc`) sends to every guard and guard
vehicle while the alert is 2 or more. A mission's ambush (spawn behavior 9) is a third way. Gating
those two keeps a vehicle off Jak in free play; a `pursuit-target` set to another process (a guard)
makes the stock pursuit chase and shoot that process. Verified: jak2,
`levels/city/traffic/vehicle/vehicle-guard.gc`, `vehicle.gc`; the Rising Resistance mod's smoke test
W2 (blue vehicles gated: 0 on Jak in 120 samples of the war zone and 30 at alert 4, while red ones
took him 86 times; Jak's hit sent the red Hellcat after him, not the blue one), 2026-12-14.

**A parked vehicle from code.** `vehicle-spawn` (`traffic-manager.gc`) with `behavior` 0 and no
spawn flags runs `vehicle-init-by-other`, then `vehicle-method-136` goes `idle`, then `waiting`: a
pilotless vehicle, drawn, holding the given position and rotation until something touches it, as
the city's parked vehicles do. `'traffic-off-force` puts it away (`inactive`, `no-draw`). Code in
a DGO loaded before the city names the type as `(the-as type (-> 'hellcat value))`. A vehicle
spawned over Jak is pushed up or down by him: keep 10 m between them when comparing heights or
looks. Verified: jak2, `levels/city/traffic/vehicle/vehicle.gc`, `vehicle-util.gc`; the Rising
Resistance mod's smoke test H2 (a stock and a recolored Hellcat parked side by side, both still
1 m up after 3 s; spawned over Jak, one rose 3.5 m and the other sank to 0.3 m), 2026-12-14.

**Traffic pools hold 20 pooled processes per type.** `add-reserved-process`
(`levels/city/traffic/traffic-engine.gc`) drops a 21st from the pool while it stays alive, and
`inactive-object-array` is 21 x 20 handles: a want-count above 20 needs both raised. The guard
tracker holds 126 active objects and counts its pooled ones in an int8. City Insurrection's war ran
4 minutes with 30 + 30 guards; 40 + 40 crashed within 40 s.

**Jak 2's VAG directory is full.** `VAGDIR.AYB` has 2728 entries, the overlord's `VAG_COUNT`: new
voice lines need a second directory and wad read by the overlord (`game/overlord/jak2/iso.cpp`,
`iso_api.cpp`). Jak 3's lines play in Jak 2 as they are (same VAG header with sample rate).

Verified: jak2, `engine/game/effect-control.gc` (`do-effect`, `ecf0`, `ecf1`),
`engine/gfx/foreground/merc/merc-death.gc`, `levels/city/traffic/citizen/citizen-enemy.gc`,
`engine/process-drawable/process-drawable.gc`, `levels/city/traffic/traffic-engine.gc`,
`game/overlord/jak2/iso.h`; the mod Haven City Rebellion's smoke tests T1 to T5 (blue guards'
clips and deaths, 60-guard war, Jak 3 lines played with no file error), 2026-12-02.

**`go` from a `trans` runs the new state's `trans` before returning: two states that send each
other back in the same frame recurse until the GOAL stack overflows.** City Insurrection's war
scan ran in the guards' `active` and `search` trans and called `go-hostile`; `hostile` sends a
guard whose foe is another guard (no Jak visibility flags) back to `search` at once, and `search`
scanned again: active/search, hostile, search, hostile... in one frame. The overflow corrupted
memory and the game died elsewhere: collide-hash reading address 0x14 under a guard's
line-of-sight probe, an illegal instruction in a later `deactivate`, mostly at a war start.
Allow one such `go` per process per frame: every state entered sets `state-time`, so skip the
call when `(= (-> this state-time) (current-time))`.

A native crash gives only an exit code (0xC0000005, 0xC000001D). A vectored exception handler in
`gk` that prints `RIP` and the stack's return addresses as offsets in GOAL memory, matched against
the log's `link finish: <object> (main @ 0x... size 0x...)` lines, names the object files of the
chain; there the stack pointer sat 28 KB below where shallow crashes had it.

Verified: jak2, `kernel/gstate.gc` (`go` from a non-code context),
`levels/city/traffic/citizen/guard.gc` (`hostile`, `search`); the mod Haven City Rebellion,
2026-12-02: the stress scenario switching the war on and off 10 times crashed at the 1st, 2nd or
7th war start in 4 runs, then passed 10 of 10 starts at 60 and at 80 guards with the guard.
