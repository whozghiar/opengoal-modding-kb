# Lisp wiki — common to all games

GOAL patterns, the engine model and the pitfalls shared by Jak 1, Jak 2 and Jak 3. Index: [index.md](index.md).

## 1.1 Vocabulary

| Term | Meaning |
|---|---|
| **GOAL** | Naughty Dog's Lisp dialect, compiled to native x86-64 by OpenGOAL. All game logic (`goal_src/**/*.gc`). |
| **`goalc`** | The OpenGOAL compiler. REPL (`task repl`) or batch (`-c "(...)"`). |
| **`gk`** | The C++ runtime ("game kernel") that runs the compiled code. |
| **`(mi)`** | REPL command: incremental compile + hot-reload the running game. |
| **process** | Lightweight cooperative task with its own stack/heap. |
| **`process-drawable`** | A process that also has a 3D model + transform. Jak 1's `target` (the player) derives directly from it; Jak 2/3/Jak X derive `target` from `process-focusable` instead (see [2.1](jak1.md#21-vocabulary-delta)). |
| **`process-focusable`** | Common base for actors the camera/AI can target — the default actor base in Jak 2 and Jak 3. |
| **`*target*`** | The global symbol pointing at the player process (Jak). |
| **`self` / `pp`** | Inside a `behavior`: `self` = the process; `(with-pp ...)` binds `pp` = the process pointer. |
| **state** | A named node of a process's state machine: `:event`, `:code`, `:post`. |
| **`ja`** | Family of macros that drive skeletal animation ("joint animation"). |
| **art-group** | A named bundle of a model's skeleton + geometry + animations. |
| **DGO** | On-disk package of compiled objects loaded as one unit. |

## 1.2 Core Lisp patterns

### 1.2.1 Define a custom actor type

`deftype` declares a new type. For something that moves and is drawn,
derive from `process-drawable` (Jak 1) or `process-focusable` (Jak 2/3 —
also valid on Jak 1, just not what `target` itself uses there). Extra
fields go in the first list; `:state-methods` pre-declares the states this
type can be in.

```lisp
;; a minimal custom actor with two fields and two states
(deftype my-actor (process-drawable)
  ((hp        int32)
   (wake-time time-frame))
  (:state-methods
    idle
    active))
```

Trap: the parent type must already be known — its file must be earlier in
the `.gp` include list. See [1.4.1](#141-symbol-and-load-order).

### 1.2.2 Define a state

`defstate` fills one state of a type. `:event` handles messages sent to
the process; `:code` is the behavior loop; `:post` runs every frame after
`:code` (usually `ja-post` to flush animation). Add `:virtual #t` when the
state overrides a parent's state and must dispatch through the vtable.

```lisp
(defstate idle (my-actor)
  :virtual #t
  :event (behavior ((proc process) (argc int) (message symbol) (block event-message-block))
    (case message
      (('touch 'attack)
       (go-virtual active))))
  :code (behavior ()
    (loop
      ;; my-actor-idle-ja = the animation symbol from this actor's art-group
      (ja-no-eval :group! my-actor-idle-ja :num! (seek!) :frame-num 0.0)
      (until (ja-done? 0)
        (suspend)
        (ja :num! (seek!)))))
  :post ja-post)
```

`(go active)` vs `(go-virtual active)`: `go` jumps to the state named in
*this* type; `go-virtual` dispatches through the vtable so a subclass's
override wins. Use `go-virtual` for states declared in `:state-methods`.

Residency trap: if this actor is spawned by an always-resident system,
every `:virtual #t` state must live in a resident file — see
[1.4.7](#147-virtual-methodstate-residency-the-vtable-trap).

### 1.2.3 Drive animation: the `ja` macros

A skeleton is a tree of joints; an animation is a stream of joint poses
per frame. You do not move joints by hand — you tell a **channel**
(usually channel 0) which animation to play and how fast to advance it,
once per frame, then let `ja-post` push the result to the renderer.

| Macro | What it does |
|---|---|
| `(ja-no-eval :group! G :num! (seek! MAX) :frame-num F)` | Start channel 0 on animation `G` at frame `F`; set its target advance. |
| `(ja :num! (seek!))` | Advance the current animation one frame toward the target. |
| `(ja-done? 0)` | `#t` when channel 0 reached its `seek!` target (`frame-num` = `param 0`); with any other `num-func` (a plain `:frame-num` set, a `loop!`), `#t` at once (Jak 2 and 3 also test `interp-play!`'s last frame). |
| `(ja-aframe N 0)` | The frame index of artist frame N of channel 0's clip: `(N - artist-base) / artist-step`. Below the clip's `artist-base` it is 0 or less: a `seek!` there ends at once. |
| `(suspend)` | Yield to the engine for this frame (like `yield`). |
| `ja-post` | State `:post` helper: flush the pose + collision. |

```lisp
;; play an animation once, from start to end, then continue
(ja-no-eval :group! my-anim-ja :num! (seek!) :frame-num 0.0)
(until (ja-done? 0)
  (suspend)                ;; give the frame back to the engine
  (ja :num! (seek!)))      ;; step the animation forward
```

Trap: forgetting `(suspend)` inside an animation loop freezes the game —
the process never yields.

Trap: the artist frames a clip's stock code names are counted from the clip's `artist-base`. A
range read from another clip, or below that base, gives `ja-aframe` 0 or less, and a `seek!` to it
is done at once: the battlefront mod's rifle shot, seeking the "artist frames 12 to 22" of the
guards' `gun-attack`, lasted one frame; the stock rifle guard plays that clip whole
(`guard-rifle.gc`: `:num! (seek! max)` from frame 0).

Verified: jak1, jak2, jak3 `process-drawable.gc` (`ja-done?`, `ja-aframe`); jak3
`levels/city/common/guard-rifle.gc`; the battlefront mod's frame trace, 2026-11-13.

### 1.2.4 Skeletons & joints

The joint subsystem is `cspace` / `joint-control`
(`goal_src/<game>/engine/anim/joint.gc`). A process's live joint
transforms are reachable through its `node-list`. You rarely need direct
joint access — prefer animations ([1.2.3](#123-drive-animation-the-ja-macros))
and `joint-mod` helpers — but it exists.

```lisp
;; number of joints on a live process (useful to compare two skeletons)
(-> self node-list length)

;; a joint's world transform matrix, by index
(-> self node-list data 5 bone transform)
```

Trap: joint **indices** are skeleton-specific. Code that pokes joint `5`
of `skel-jchar` will poke a *different* body part on another skeleton. See
[3.4](jak2.md#34-live-re-skinning-a-process).

### 1.2.5 Bind a model to a process: `initialize-skeleton`

`initialize-skeleton` is what a `process-drawable` calls once at init to
bind its mesh + skeleton + animation set. It takes a resolved
`skeleton-group`. `initialize-skeleton-by-name` takes a plain string and
does the lookup for you. It is not restricted to first-time init: calling
it again on a live process rebinds its look in place (a "live re-skin") —
the process keeps its identity, position and handlers.

```lisp
;; standard init — resolve the art-group from the current level, then bind
(initialize-skeleton
  this
  (the-as skeleton-group (art-group-get-by-name *level* "skel-my-actor" (the-as (pointer uint32) #f)))
  (the-as pair 0))

;; shorthand when you only have the name
(initialize-skeleton-by-name this "skel-my-actor")
```

Multi-DGO trap: the lookup uses `(-> this level)`. If a parent in level A
spawns a child whose art lives in level B, set `(-> this level)` **and**
`(-> pp level)` to level B *before* calling `initialize-skeleton`, or the
child crashes into `:state process-drawable-art-error "art-group"`. The same
holds for a process that GAME code spawns into `*entity-pool*` with no entity:
its `level` is not the one holding its art, and the art-group lookup by name
finding the skeleton group is no proof (Jak 3: a stock art group put into a
custom level's DGO, its process idle in `process-drawable-art-error` until
its `level` was set to that level, the battlefront mod's round 54,
2026-11-21).

```lisp
;; fix for a child whose art-group is in another level DGO
(when (= (level-status *level* 'lwidea) 'active)
  (set! (-> this level) (level-get *level* 'lwidea))
  (set! (-> pp   level) (level-get *level* 'lwidea)))
(initialize-skeleton this <skeleton-group> (the-as pair 0))
```

### 1.2.6 Play a sound

`sound-play` is the simple form. `sound-play-by-name` gives control over
volume, pitch, position and group.

```lisp
;; fire-and-forget SFX by name
(sound-play "menu-select")

;; full control (volume 1024 = nominal, group sfx, positional flag #t)
(sound-play-by-name
  (static-sound-name "my-sound")
  (new-sound-id)
  1024 0 0
  (sound-group sfx)
  #t)
```

Trap: the sound name must exist in a loaded sound bank. For looped or
frame-updated sounds, pre-allocate the sound ID once in the actor's
`-init` state via `(new-sound-id)`, never inside the frame loop.

### 1.2.7 Collision basics

A `process-drawable`'s collision lives in its `root` field (a
`collide-shape` or `trsqv`). Surface behavior (slippery, deadly, etc.)
comes from `pat-surface` data (`engine/collide/pat-h.gc`). To make a
corpse stop blocking movement, clear its collide specs.

```lisp
;; disable an actor's collision (e.g. on death)
(let ((prim (-> self root root-prim)))
  (set! (-> prim prim-core collide-as)   (collide-spec))
  (set! (-> prim prim-core collide-with) (collide-spec)))
```

### 1.2.8 Custom art-groups & dynamic animation linking (`link-art!`)

Available in **Jak 1 and Jak 2 only** — confirmed absent from Jak 3's
engine code (no `register-custom-art-group` / `link-art!` / `needs-link?`
anywhere in `goal_src/jak3/`; see [4.5](jak3.md#45-custom-art-groups-no-dynamic-linking-hook)
for the Jak 3 alternative).

To add animations imported from a `.glb` into a resident character
art-group (`jakb-ag`, `daxter-ag`) *without* recompiling the hundreds of
native animations: `build-actor` (in `game.gp`) bakes target slot indices
with `:master-art-group` / `:master-ag-map`; `link-art!` (`loader.gc`)
attaches the custom group's entries into those slots.

```lisp
;; hook link-art! in art-group::relocate (engine/anim/joint.gc) — NOT in gameplay
(when (or (not s5-1) (= (-> s5-1 name) 'default))
  (login this)
  (if (or (needs-link? this)
          (string= (-> this name) "jakb-my-import"))
      (link-art! this)))
```

Registering the art-group name at file load makes the check above see it:

```lisp
;; register your art-group name (without "-ag") into *custom-art-groups-to-link*
(register-custom-art-group "jakb-my-import")
```

Trap: never call `link-art!` during gameplay (e.g. from a state `init`):
the level art-group arrays are not in a stable state and you risk a
memory crash. The safe hook is `art-group::relocate`.

### 1.2.9 Send an event

`send-event` delivers a message to another process's current `:event`
handler. It uses a stack message block — no heap allocation — so it is
safe to call at any time, including while the player crosses a
level/district boundary.

```lisp
;; ask a manager process to do something; guard it, it may not exist yet
(when *some-manager*
  (send-event *some-manager* 'some-message some-argument))
```

Trap: guard managers that may not exist. A global manager symbol can be
`#f` outside the context where it's relevant — always check before
sending.

### 1.2.10 Generic enemy death effect (`do-effect`)

Many enemies across the trilogy dissolve into particles tracing the mesh,
with a "fizz" sound. This is a reusable engine system
(`goal_src/<game>/engine/gfx/merc/merc-death.gc` and friends), not a
per-bone emitter. Trigger it from any skeleton-having `process-drawable`'s
death code with one call. The `effect-control` at `(-> self skel effect)`
is created for you inside `initialize-skeleton`.

```lisp
;; canonical death code (pattern from wasp.gc die-now state)
:code (behavior ()
  (dying self)                                            ;; plays enemy sound-die + drops gems
  (let ((prim (-> self root root-prim)))                  ;; stop the corpse blocking things
    (set! (-> prim prim-core collide-as)   (collide-spec))
    (set! (-> prim prim-core collide-with) (collide-spec)))
  (set! (-> self hit-points) 0)
  (do-effect (-> self skel effect) 'death-default 0.0 -1) ;; spawn the purple dissolve + "enemy-fizz"
  (suspend-for (seconds 1))                               ;; MUST wait — particles spawn while alive
  (send-event self 'death-end)
  (cleanup-for-death self))
```

Trap: do **not** call `cleanup-for-death` right after `do-effect` — the
particle spawn is driven per-frame while the process is still drawing;
killing it immediately makes the entity vanish silently. Also: needs a
skeleton. Presets: `death-default` (purple, generic kill), `death-seed`
(orange, life-seed scene), `death-warp-in`/`out` (blue-purple, warp gate —
not a kill).

### 1.2.11 Register an in-game Mods toggle

Available in the three games (Jak 1's smaller popup: see
[2.4](jak1.md#24-in-game-mods-toggle-the-same-registry-a-smaller-popup)). Every mod
must expose an on/off switch in the in-game **Mods** menu, opened with
**L3 + SELECT**. That menu is not the debug menu: it works in a retail
boot, which is how the launcher starts the game. This is a project rule,
not an optional nicety — it is what lets a player enable or disable a
mod's changes without anyone touching vanilla files, while the mod itself
touches the minimum possible amount of shared code. You never edit
`default-menu*.gc`, and your menu file must never carry
`(declare-file (debug))` — a DEBUG segment is not linked in a retail boot,
so the registration would silently never run. You call
`mods-menu-register` from one of your mod's own compiled `.gc` files.

```lisp
;; NO (declare-file (debug)) here -- it would strip the file in a retail boot

;; one prefixed symbol per option
(define *mod-my-slug-enable* #f)

;; the menu, fully static. Nested :entries and the lambdas MUST be inline.
(define *mod-my-slug-menu*
  (new 'static 'popup-menu-submenu :label "my-slug"
    :entries (new 'static 'boxed-array :type popup-menu-entry
      (new 'static 'popup-menu-flag :label "Enable"
           :is-toggled? (lambda () *mod-my-slug-enable*)
           :on-confirm (lambda ()
                         (set! *mod-my-slug-enable* (not *mod-my-slug-enable*))
                         (none))))))

;; builder — pure, no argument, returns this mod's entry
(defun mod-my-slug-build-menu ()
  (the-as popup-menu-entry *mod-my-slug-menu*))

;; register at file load (top-level)
(mods-menu-register "my-slug" mod-my-slug-build-menu)
```

Prefix every symbol with your mod slug (`*mod-<slug>-*`, `mod-<slug>-*`)
to avoid collisions between mods.

The menu lists the entries sorted by slug, with `string<=?` (`mods-menu-rebuild`). That function
compares the two strings over the shorter one's length and then returns `#t`, so a slug that
starts another is "<=" it both ways: `"haven-city-new-dawn"` and
`"haven-city-new-dawn-2-breath-of-peace"` came out in no set order (New Dawn last, after its two
other entries). A mod with several entries in a set order gives each a slug no other one starts
with: `"<slug>-1"`, `"<slug>-2-<name>"`, `"<slug>-3-<name>"`. Verified: the three games'
`kernel/gstring.gc` and `pc/features/mods-menu.gc`; Jak 3, Haven City: New Dawn's three entries,
smoke runs `nd-menu3` (wrong order) and `nd-menu4` (in order), 2026-12-11. Add `"my-slug-menu.o"` to your
`.gd` **after** `"mods-menu.o"`. Full architecture (controls, entry types,
pitfalls, the one real Jak 2/Jak 3 difference) is in
[`guides/mods_menu.md`](../../../../docs/modding/guides/mods_menu.md); copy-paste starting point:
[`templates/mod_menu.template.gc`](../../../../docs/modding/templates/mod_menu.template.gc).

### 1.2.12 Static props, custom levels, and audio banks

Three more building blocks, confirmed present in all three games
(`goal_src/jak[x]/engine/data/art-h.gc` for `def-actor`; the custom-level
macros are referenced from each game's own debug menu warp command).

**A lightweight static prop** (a pickup, a marker, anything with no
skeleton) skips the full character pipeline entirely. `build-actor`'s
tooling auto-synthesizes a trivial `align`/`prejoint`/`main` joint chain
and a single-pose idle animation for any `.glb` with no skin at all — the
same fallback vanilla's own simple static props use. Registering the
resulting art-group by hand needs three `def-art-elt` lines plus a
`defskelgroup` block; `def-actor` is a one-call shortcut that expands to
exactly that boilerplate:

```lisp
;; goal_src/jak2/levels/test-zone/test-zone-obs.gc
(def-actor test-actor
  :bounds (0 0 0 5))    ;; sphere: x y z radius (metres)
```

Defaults to `:art (idle-ja)` and a single LOD; pass `:idle`, `:art`,
`:lods`, `:texture-level` etc. to override. Reach for the manual
`def-art-elt` x 3 + `defskelgroup` recipe only when you need multiple
LODs, several named animations, or non-default naming.

**A custom level** is declared in `game.gp` and warped to from the REPL:

```lisp
;; goal_src/jak[x]/game.gp
(build-custom-level "my-level")
(custom-level-cgo "MYLEVEL.DGO" "my-level/mylevel.gd")
```

```lisp
;; from the REPL, after (mi) and with the game connected via (lt)
(bg-custom 'my-level-vis)
```

See [assets.md, section 9](assets.md#9-custom-level-creation) for the full directory layout
(`custom_assets/jak[x]/levels/<name>/`) and `level-info.gc` registration
steps this depends on. Working example to copy from:
`custom_assets/jak1/levels/test-zone/`.

**Audio banks** — extending or adding a sound bank is two GOAL calls, both
declared in `game.gp`:

```lisp
;; Route A — append into a resident bank (recommended for global SFX; play
;; immediately anywhere with (sound-play "my-sound"))
(append-sbk "COMMON" "custom_assets/jak2/sounds/sfx/MY_SFX" :force-run #t)

;; Route B — a standalone bank, loaded on demand into the 3-slot rotating pool
(build-sbk "MYBANK" "custom_assets/jak2/sounds/sfx/MYBANK" :force-run #t :bank-id #x6d79736e)
;; then, before use:
(sound-bank-load (static-sound-name "MYBANK"))
```

Route A needs `"COMMON"` removed from `copy-sbk-files` in `game.gp` first
(avoids a duplicate-output build error). Route B's rotating pool can
conflict with level sound banks if too many are loaded at once — prefer
Route A unless the bank is genuinely level-scoped. Source audio (16-bit
PCM WAV + a `metadata.txt` manifest) and the full extraction pipeline —
including the standalone `extract_sbk` tool for pulling a handful of
sounds out of another game without a full decompiler pass — are
documented in [assets.md, section 8](assets.md#8-custom-sound-banks-sbk-audio-pipeline).

## 1.3 Engine model

The plain-language model of how the engine works below the Lisp syntax:
memory, heaps, level streaming, process life cycle, boot diagnostics. Read
it once before your first mod; come back to it whenever a crash mentions
memory or an object "not found".

### The simulated PS2 memory block

The original games ran on the PS2's "Emotion Engine" (EE) CPU with a
fixed block of RAM. The PC port keeps that model: at start-up the C++
runtime (`gk`) reserves one big contiguous virtual memory block with
`mmap` and lets the GOAL code allocate inside it at fixed offsets, exactly
as the PS2 kernel did. Nothing in GOAL uses the operating system's
`malloc` directly — everything lives inside this one block. A mod that
allocates too much, or writes past a heap, does not corrupt your PC — it
corrupts this block and the game crashes with a memory error.

### The three heaps

A "heap" is a labelled region inside the big block where GOAL allocates
objects:

| Heap | Holds | Lifetime |
|---|---|---|
| **global heap** | types, the symbol table, kernel code, always-resident processes, `*target*` | whole session |
| **level heap** | everything a level needs: its geometry, textures, actors, art | freed when the level unloads |
| **debug heap** | debug menu, REPL helpers, profiling tools | whole session, but only in `-debug` builds |

The heap an allocation lands on is chosen by the first argument to `new`
(`'global`, `'process`, `'debug`, and so on — see
[1.4.8](#148-memory-heap-selection) for the exact call shape and the
traps). Never allocate gameplay objects on `'global` "to be safe" — it is
small and never frees. Debug-only code must allocate on `'debug` so it
disappears cleanly from release builds.

### Memory constants: where they live

Some memory limits are set in shared C++ (one value for all four games —
Jak 1, 2, 3 and Jak X); changing one silently changes it for every game.
Others are set per game in GOAL, in each game's own section of this
document.

| Constant | File | Scope |
|---|---|---|
| `EE_MAIN_MEM_SIZE` | `common/goal_constants.h` | shared (all games) |
| `GLOBAL_HEAP_END` | `game/kernel/common/memory_layout.h` | shared |
| `DEBUG_HEAP_START` | `game/kernel/common/memory_layout.h` | shared |
| `END_OF_MEMORY` (used by `valid?`) | `goal_src/<game>/kernel/gcommon.gc` | per game |
| `DEBUG_LEVEL_HEAP_MULT` (level-heap size multiplier) | `goal_src/<game>/engine/level/level.gc` | per game |

The level heap must end below 256 MB (`#x10000000`), whatever the memory
size: the texture page dir links the adgif shaders of each texture through
`shader-ptr`, which keeps an address divided by 16 in 24 bits
(`engine/gfx/texture/texture-h.gc`). A level loaded above 256 MB has its
shader links cut to the low bits, the lists walk into unrelated memory, and
the next level unload crashes or hangs in `unlink-shaders-in-heap`.

`valid?` (in `gcommon.gc`) is the engine's pointer sanity check: it
rejects any address `>= END_OF_MEMORY`. The PS2 limit was 128 MB
(`#x8000000`). The PC port can reserve much more, but if `END_OF_MEMORY`
is left at the PS2 value while the block is bigger, every object
allocated above 128 MB fails with `bad address` / `not a valid object`.
Always validate a memory change at runtime — it can compile clean and
still panic at boot.

Where each game stands on `master-dev`:

| Metric | Jak 1 | Jak 2 | Jak 3 |
|---|---|---|---|
| `EE_MAIN_MEM_SIZE` (shared) | 512 MB | 512 MB | 512 MB |
| `GLOBAL_HEAP_END` (shared) | `0x12D00000` (~300 MB) | same | same |
| `END_OF_MEMORY` | `#x20000000` | `#x20000000` | `#x20000000` |
| level-heap tuning | `LEVEL_HEAP_SIZE_DEBUG`, no multiplier scheme | `DEBUG_LEVEL_HEAP_MULT 12.0` | `DEBUG_LEVEL_HEAP_MULT 15.0` |

Jak 3's 15.0 is past the ceiling: its level heap runs from about
`#x1c60000` to `#x129da0f0`, so the top banks (Spargus `wasstadb` at
`#x109a00f0`) break the shader lists (44 broken links counted in Spargus,
then a crash at the next level unload). 12.0 ends it near `#xf400000`, with
no broken link; `master-dev` has 12.0 since commit 3e47edcc6, like the multiplayer mod. Jak 1 has a different level-heap architecture entirely: no
page/multiplier scheme, just `LEVEL_HEAP_SIZE_DEBUG` allocated from the
global heap. The exact `defconstant` snippets live in each game's
"Memory" section ([2.2](jak1.md#22-memory), [3.8](jak2.md#38-memory),
[4.6](jak3.md#46-memory)). Raising the *shared* `DEBUG_HEAP_START` once broke
Jak 1 outright, because its `InitMachine` computed the debug heap end from
a 128 MB address mask — always boot all three games with `-debug` when
touching shared C++ memory constants.

### DGOs and level streaming

Compiled GOAL code and data are packed into DGO files ("Data Group
Object"). A DGO is loaded as one unit:

- **Resident DGOs** (`KERNEL`, `GAME`, `ENGINE`, city hub DGOs) — loaded
  once at boot and never freed. Code here is always available.
- **Level DGOs** — streamed in when entering a level/area and freed when
  leaving. Code and assets here exist only while that level is loaded.

Which `.o` files go into which DGO is declared in the game's `.gd` files
(`goal_src/<game>/dgos/*.gd`); how they are compiled is declared in the
project file `goal_src/<game>/game.gp`. If your code is spawned by an
always-running system (traffic, a global manager) but *defined* in a level
DGO, it will be missing or dangling the moment that level is not loaded.

#### Registering a new source file

A brand-new `.gc` file (one the decompiler never produced) needs its `.o` in
a `.gd` list. Whether `game.gp` needs a line too depends on the game:

- **Jak 1:** `game.gp` lists every source explicitly with `goal-src` and
  `goal-src-sequence`. Add the file there, after the files it depends on.
- **Jak 2 and Jak 3:** nothing to add. `game.gp` compiles most code through
  `cgo-file`, which walks a `.gd` list and resolves each `.o` by base name
  with `get-gsrc-path`. `set-gsrc-folder!` indexes every `.gc` under
  `goal_src/<game>/`, so a new file anywhere in that tree is found and
  compiled in `.gd` order, as long as its base name is unique. An explicit
  step remains possible when you want to pin dependencies yourself: pre-mark
  the `.o` in `*file-entry-map*` **before** the `cgo-file` line that reads its
  `.gd` (then `cgo-file` skips it), and compile it with `goal-src`:

```lisp
;; optional, goal_src/jak2/game.gp, before (cgo-file "game.gd" ...)
(hash-table-set! *file-entry-map* "my-mod-h.o" #f)
(hash-table-set! *file-entry-map* "my-mod-menu.o" #f)

;; further down, with the other build steps: path relative to goal_src/jak2/,
;; then the objects (no extension) to compile first
(goal-src "pc/mods/my-mod-h.gc" "settings")
(goal-src "pc/features/my-mod-menu.gc" "my-mod-h" "mods-menu")
```

In the `.gd` list itself, a Mods-menu file goes after `"mods-menu.o"`.

**GAME code generated on the player's machine, optional.** A `.gd` list can't name an object that
may not exist (a file `scripts/level_port` writes only when the player has another game). List a
committed file instead, whose macro takes the generated file's forms at compile time when it exists.
`read-data-file` returns a file's top-level forms (`cgo-file` reads `.gd` files with it), and the GOOS
`file-exists?` (a path from the project root) exists in the repositories that copied the level port's
tooling from Haven City: New Dawn (Battlefront, Haven City: New Dawn), not on master-dev:

```lisp
;; goal_src/jak3/pc/features/my-mod-info.gc, listed in game.gd
(defmacro my-include-generated (file)
  (if (file-exists? file)
      `(begin ,@(cdr (read-data-file file)) (define *my-built* #t)) ;; cdr: its (in-package goal)
      `(define *my-built* #f)
      )
  )
(my-include-generated "goal_src/jak3/levels/my-level/my-level-levels.gc")
```

The build doesn't see the generated file as an input: after it first appears, compile the
committed file again. A GOOS `if` in `game.gp` needs its else (`(if (file-exists? ...) (load-file
...) #f)`). Verified: jak3, the battlefront mod's Jak 2 war zone compiling with and without its
generated level-load-info (1179 and 1175 targets), 2026-11-15.

**A `build-actor` art group in a vanilla level `.gd` must be pre-marked.**
`cgo-file` gives every `.go` of a `.gd` that is not in `*file-entry-map*` a
copy step from the decompiler output (`$DECOMP/raw_obj/<name>.go`); with the
`build-actor` step for the same output the build stops on `There are
multiple ways to make output out/<game>/obj/<name>-ag.go`. Mark it before the
first `cgo-file` line, next to the stock `dir-tpages.go` mark:

```lisp
;; goal_src/jak3/game.gp, before (cgo-file "game.gd" ...)
(hash-table-set! *file-entry-map* "my-model-ag.go" #f)
;; further down, with the other build steps
(build-actor "my-model" :framerate 15.0)
```

Verified: jak3, `goal_src/jak3/lib/project-lib.gp` (`cgo-file`), the
battlefront mod's build (three art groups in `ctypesa.gd`/`ctypesc.gd`),
2026-10-31.

Verified: `get-gsrc-path` and `set-gsrc-folder!` in `goalc/make/MakeSystem.cpp`,
used by `cgo-file` in `goal_src/jak2/lib/project-lib.gp` and
`goal_src/jak3/lib/project-lib.gp`; jak3, two new files built with `.gd` lines
only (haven-city-breath-of-peace mod, `(make-group "iso" :force #t)`, 2026-10-04);
jak2 explicit steps, haven-city-chaos mod (built and played); jak1 `goal-src`
lists in `goal_src/jak1/game.gp`, 2026-10-02.

### Virtual method / state residency, conceptually

`defmethod` and a state declared `:virtual #t` fill a slot in the type's
virtual table (vtable) when the object file is **linked into memory** —
i.e. when its DGO loads — not at compile time. If a type is instantiated
by an always-resident system, every `:virtual #t` state and method must
live in an always-resident file, or the vtable slot is empty (silent
no-op) or dangling (crash), depending on whether the defining level was
ever loaded. The worked example and code fix pattern are in
[1.4.7](#147-virtual-methodstate-residency-the-vtable-trap); Jak 2's most
common real-world trigger for this is documented in
[3.3](jak2.md#33-virtual-method--state-residency-in-practice).

### Process life cycle

Almost every live thing in the game is a process (a lightweight
cooperative "thread" with its own small stack and heap). A
`process-drawable` is a process that also has a 3D model:

1. **Spawn** — allocates the process on a pool's heap and runs its `init`
   code.
2. **Run** — each frame the engine resumes the process's current state;
   `:code` runs until it yields. `:post` runs every frame after `:code`.
3. **Transition** — switching to a static or virtual state changes what
   the process does next.
4. **Death** — the process is deactivated; its heap is reclaimed.
   Children die with their parent.

A freshly spawned process has no active state until the kernel dispatches
it on the frame *after* the spawn — see
[1.4.14](#1414-process-spawn-does-not-install-state-until-the-next-frame).

### Boot diagnostics & the compile/validate loop

A GOAL-only change needs no C++ build:

1. Pick the game once: `task set-game-jak2` (or `jak1`/`jak3`).
2. Open the compiler REPL: `task repl`, then inside it, incrementally
   compile and hot-reload.
3. Boot and check the log: `task boot-game`, then scan the newest
   `log/<game>.<timestamp>.log` for memory or "not a valid object"
   errors.

### Sound bank architecture

`.SBK` banks are loaded into simulated PS2 SPU RAM by Overlord, the audio
engine. Jak 2 and 3 provide fixed dedicated slots for resident banks
(`common`, `gun`, `board`) plus a 3-slot rotating pool shared dynamically
by active level banks. The exact Lisp calls are in
[1.2.12](#1212-static-props-custom-levels-and-audio-banks); the full
audio pipeline (source WAV placement, `metadata.txt` format, extraction
tooling) is documented in [assets.md, section 8](assets.md#8-custom-sound-banks-sbk-audio-pipeline).

## 1.4 Known pitfalls

### 1.4.1 Symbol and load order

Parent types must be declared before child types — order files correctly
in the `.gp` include list. A forward reference to an undeclared type is a
compile error; a forward reference to an unloaded *virtual* slot is a
silent runtime no-op (see [1.2.2](#122-define-a-state)).

A `define-extern` lets an earlier file call a function defined later in the link order, but a
type, a `defconstant` or a macro of a later file stays unknown there: `(type? obj later-type)` and
the constant are compile errors. Compare `(-> obj type symbol)` with the type's quoted name, or put
the code that needs the type in the later file and call it through a `define-extern`. Verified:
jak3, the battlefront mod's round 78 (a grenade type from a file linked after the caller),
2026-12-07.

### 1.4.2 REPL ghost memory

After large changes, do a cold restart of the REPL and a fresh boot. Hot
reload (`(mi)`) keeps stale state; a change can appear to work only
because the old code is still resident.

### 1.4.3 A clean compile is not a validation

Always `(mi)` -> `task boot-game` -> check `log/<game>.*.log` for
`bad address` / `not a valid object` / `unable to malloc` before
declaring done.

### 1.4.4 Native non-regression

A mod must not change default game behavior unless its spec explicitly
requires it. Ship changes off by default, gated behind the mod's in-game
Mods toggle ([1.2.11](#1211-register-an-in-game-mods-toggle)).

### 1.4.5 Floating point equality

Never compare floats with `(= f1 f2)`; small precision differences fail
the comparison and lock up a state waiting for an exact match that never
happens. Use an epsilon or a unit-scaled bound instead:

```lisp
(< (abs (- (-> self speed) target-speed)) (meters 0.01))
```

### 1.4.6 `basic` vs `structure` allocation

A `basic` always has a runtime type tag at its base and can be passed and
checked generically (`type-type?`). A `structure` has no runtime type
tag — the compiler must know its exact type at compile time. Passing a
bare `structure` somewhere expecting a `basic`, or vice versa, is a type
error the compiler catches, but the distinction also explains why some
helpers only accept one or the other.

### 1.4.7 Virtual method/state residency (the vtable trap)

`defmethod` and `(defstate ... :virtual #t)` fill a slot in the type's
virtual table (vtable). That slot is filled when the object file is
linked into memory — i.e. when its DGO loads — not at compile time.

- Override compiled in a resident DGO -> slot always filled -> works.
- Override compiled in a level DGO that is not loaded -> slot empty -> the
  call silently falls back or does nothing.
- Override in a level DGO that was loaded then unloaded -> slot dangling
  -> crash or undefined behavior.

Rule: if a type is instantiated by an always-resident system, define
**all** its `:virtual #t` states and virtual methods in an
always-resident file.

```lisp
;; BAD — custom traffic actor's active state defined in a mission-only file.
;; GOOD — define it in the resident vehicle/enemy file (e.g. vehicle.gc, car.gc).
(defstate active (my-traffic-actor)
  :virtual #t
  :code (behavior () (loop (ja :num! (seek!)) (suspend))))
```

### 1.4.8 Memory heap selection

Allocating transient actor data on `'global` leaks memory permanently
across level loads — the global heap never frees. Use the process heap
(`'process`) or level heap (`'level`) for gameplay instances; debug-only
allocations must use `'debug` so they disappear cleanly from release
builds.

```lisp
;; allocate a short-lived actor on the process/level heap (normal case)
(process-spawn my-actor :to *entity-pool*)

;; allocate menu/diagnostic data on the debug heap so release builds drop it
(new 'debug 'debug-menu *debug-menu-context* "My menu")
```

`kmalloc` on a NULL heap (a `'debug` allocation reached from a retail
boot, where the debug heap is NULL) does not fail — it silently falls
back to the global heap. A per-frame `(new 'debug ...)` in a path retail
can reach is therefore a permanent leak, not a crash. Use `'stack` for
scratch data inside a function body instead of `'debug` unless the code
is truly debug-only.

### 1.4.9 Untyped stack arrays

`(new 'stack-no-clear 'array 'sometype N)` produces an **untyped** stack
blob with no `data`/`length` field. Passing it somewhere expecting a real
array type-errors or reads garbage. Use a boxed array instead:

```lisp
(the-as (array sometype) (new 'stack 'boxed-array sometype N))
```

### 1.4.10 `matrix` row access is not guaranteed

Do not assume a `matrix` type exposes named `rvec`/`uvec`/`fvec` row
overlays — some code only exposes `(-> mat vector 0..2)`. Check the
actual type definition before writing code that assumes named row fields
exist.

### 1.4.11 Bit-flags: position, not name, is the stable contract

Bitfield enums (`sp-group-item-flag`, vehicle `:flags`,
`traffic-alert-flag`, etc.) keep stable bit **positions** across engine
revisions and across games, but the decompiler can assign different
*names* to the same bit in different games (generic `sp0..sp15` in one
file, semantic names like `is-3d`/`launch-asap` in another). When moving
code that touches a bitfield between files or between games, verify the
bit position matches — never assume the name carries over unchanged, and
watch for a naive text search that only matches alphanumeric flag names
and silently skips ones containing a hyphen.

### 1.4.12 Symbols and functions linger in a hot REPL session

Renaming or deleting a function or symbol does not remove it from an
active REPL session's memory. Code that still references the old name
keeps "working" in that session, masking a broken reference that a clean
boot would catch immediately — another reason
[1.4.2](#142-repl-ghost-memory) and [1.4.3](#143-a-clean-compile-is-not-a-validation)
both end in a cold boot.

### 1.4.13 `(new 'static ...)` fields must be written inline

Inside a `(new 'static ...)` form (a static menu, a static array of
entries), both array fields and function fields must be written inline.
Referencing a `define`d array or a named `defun` fails to compile with
*"could not be evaluated at compile time"*. Wrap a named helper in a
one-line `lambda`:

```lisp
:on-confirm (lambda () (my-helper) (none))   ;; not :on-confirm my-helper
```

The same holds for the elements of a static array: a page built by a static
macro (Jak 3's `progress-new-generic-scrolling-page` expands its options into
`(new 'static 'boxed-array :type menu-option ...)`) cannot list a `define`d
option. To share one option between two static pages, write it as a macro
that expands to the inline form, and call it in each page:

```lisp
(defmacro my-act-carousel ()
  `(new 'static 'menu-generic-carousel-option :name (text-id my-act) ...))

(define *my-page-a* (progress-new-generic-scrolling-page (text-id my-page-a) (my-act-carousel) ...))
(define *my-page-b* (progress-new-generic-scrolling-page (text-id my-page-b) (my-act-carousel) ...))
```

Verified: jak3, `goal_src/jak3/pc/progress/progress-generic-h-pc.gc` and the
multiplayer mod's `multiplayer-menu.gc` (compile error with a variable, compiles
with the macro), 2026-10-20.

### 1.4.14 `process-spawn` does not install state until the next frame

A newly spawned process has no active state until the kernel dispatches
it on the frame *after* the spawn. `send-event` to a just-spawned process
hits a stateless process and the event is silently dropped — no error.
Spawn on one frame, send on a later one.

### 1.4.16 A static object's unset fields are 0, not `#f`

`(new 'static ...)` zero-fills every field the form does not set (`goalc/compiler/compilation/Static.cpp`).
A `symbol` field left out is therefore `0`, and `(not 0)` is `#f`: a test like
`(when (not (-> this mounted?)) ...)` never fires on a fresh static object, and a `string` or
other pointer field left out stays `0`. Test both, as the stock PC menu code does:

```lisp
(when (or (zero? (-> this mounted?)) (not (-> this mounted?)))
  (on-mount! this))
```

Writing through a field that is still `0` targets the protected low memory and crashes the game.

Verified: jak3, `pc/progress/progress-generic-draw-pc.gc` (stock test),
`goalc/compiler/compilation/Static.cpp`; the multiplayer mod's text field crashed this way (found
in review, fixed, compiled), 2026-10-14.

The reverse bites too: `0` tests true, so a flag read with `(if (-> this flag?) ...)` is on until
something writes `#f`. Set every symbol field of a static object to `#f` at load. The battlefront
mod's shield flag (`(new 'static 'bf-state ...)`, never set before a robotguard raised its shield)
kept Jak's shield level up in every battle: Jak 3's `target-attacked` refused every attack on the
player, and with the flag set to `#f` at load a foe's blow took its points.

Verified: jak3, `engine/target/target-handler.gc` (`target-attacked`, shield-level); the
battlefront mod's runs, the attack refused, then accepted, 2026-11-06.

### 1.4.17 A global symbol holds 32 bits: never keep a handle in one

goalc writes a symbol's value with a 32-bit store (`IR_SetSymbolValue`,
`goalc/compiler/IR.cpp`) and reads it back with a 32-bit load, sign-extended only for signed
types. A `handle` is 64 bits, its pid in the upper half: kept in a `define`d global it loses the
pid, and `handle->process` never matches again. Small signed values (`int` -1, a `time-frame`
counter) survive. Keep handles in a structure or a process field:

```lisp
(deftype my-globals (structure)
  ((manager handle)))
(define *my-globals* (new 'global 'my-globals))
(set! (-> *my-globals* manager) (the-as handle #f))
;; (handle->process (-> *my-globals* manager)) then works
```

A handle field never set holds `0`, not `#f`, and `0` is true in GOAL (only `#f` is false):
`handle->process` (`kernel/gkernel-h.gc`) tests `(-> the-handle process)`, finds it true and reads
the process at address 0, which crashes. Test `(nonzero? h)` first. A cutscene's actors are such
handles (`scene-actor` `process`, 0 until the actor spawns):

```lisp
(let ((proc (if (and a (-> a name) (nonzero? (-> a process))) (handle->process (-> a process)))))
  ...)
```

Verified: jak3, `goalc/compiler/IR.cpp`; the multiplayer mod kept its manager's handle in a global
and spawned a new manager every frame until `*nk-dead-pool*` was empty (seen in game: the start
menu could no longer open), 2026-10-14; `kernel/gkernel-h.gc`, `engine/scene/scene-h.gc`; reading
a cutscene's actors crashed at `handle->process` of a 0 handle (scenarios `scene-skins`,
`beam-real`), fixed by the test above, 2026-10-19.

### 1.4.18 `format` takes at most 8 arguments, and `state` is a process field

A function call takes at most 8 arguments: `format` counts its destination and its format string,
so 6 values at most per call (*"Function call cannot use more than 8 parameters"*). Split a long
log line. A function takes at most 8 parameters too (*"Cannot generate a real function for a lambda
with 10 parameters"*): a `defmacro` that binds its arguments in a `let` and calls smaller
functions takes more.

A process type already has a `state` field (its current state). A field of that name in your own
`deftype` of a process fails with *"Type ... already has a field named state"*.

`~A` prints a string with its quotes, `~S` without (`kprint.cpp`: "like A, but strings are
printed without quotes"). A key built with `(format (clear buf) "~A" str)` carries the quotes:
use `~S`, or `copy-string<-string` to copy a string.

*"[RegAlloc Error] <function> Cannot satisfy constraints at instruction N due to constraints on A
and B, both are assigned to register rax"*: the register allocator gave up on an integer `/` (a
sum over a count, `(/ sum (max 1 n))`) in a behavior with a `while` and `suspend` loop. The same
code had compiled the day before; moving it into a function of its own did not help; writing the
test without the division (`(< sum (* 2 (max 1 n)))`) did.

Verified: jak3, compile errors in the multiplayer mod, 2026-10-14; `game/kernel/jak3/kprint.cpp`,
the multiplayer mod's shop key came out quoted with `~A`, 2026-10-19; the RegAlloc error in the
battlefront mod's smoke scenarios, 2026-11-13.

### 1.4.20 `=` compares strings by address: use `string=`

`=` on two strings compares the objects, not their text: a class name `"racer"` from the engine and
a `"racer"` literal in another file are two static strings, never `=`. Compare text with
`(string= a b)`. A copy of a structure (`mem-copy!`) keeps the same string object, so it stays `=`
to the original's.

Verified: jak3, the multiplayer mod's minimap probe: `(= (-> conn class name) "racer")` matched no
connection while their class name printed `racer`, 2026-10-28.

### 1.4.21 `time-elapsed?` reads the running process's game clock

`(time-elapsed? t d)` expands to `(>= (- (current-time) t) d)`, and `current-time` is the clock
of the process running the code (`(-> pp clock frame-counter)`): a game clock, which stops in the
pause menu and slows down with the world. A time taken from another clock, such as the real clock
`(-> *display* real-clock frame-counter)` that menus and network waits use, compared through
`time-elapsed?` gives nonsense. Compare on the clock the time came from:
`(>= (- (-> *display* real-clock frame-counter) t) d)`.

The same holds for code that one process runs on another's behalf: a camera hook, a `post`
callback or a `defun` called from another process reads the caller's clock through
`current-time` and `time-elapsed?`. A time stored by the object itself then compares against
another clock, and the test fails or passes at once. Read the object's own clock there,
`(-> obj clock frame-counter)` (the battlefront mod's round 64: a lean timed on the player's
avatar but run from the camera hook was cleared on its first frame, 2026-12-02).

Verified: jak3, goal_src/jak3/kernel/gkernel-h.gc (the macro, line 690), 2026-10-28.

### 1.4.22 A null pointer is 0, not `#f`: test it with `nonzero?`

Only `#f` is false: a pointer field holding 0 passes `and`, `when` and `if`. A process's
`parent` (a `(pointer process-tree)`) can be 0, for example a pickup taken whose `give` runs as it
leaves its tree, and `(ppointer->process (-> proc parent))` then reads address 0, the start of
the game's memory, and the game stops (access violation). Test such fields with
`(nonzero? (-> proc parent))`, and only when the code needs them.

Verified: jak3, the multiplayer mod's `mp-challenge-take`, called by `game-info` `give` for every
precursor orb taken: `(and (-> proc parent) ...)` crashed the `economy` scenario's host on an orb,
`nonzero?` fixed it, 2026-10-29.

### 1.4.23 A `lambda` is not a closure: it cannot read the caller's locals

A `lambda` is compiled as a separate function. When its body names a variable of the enclosing
`let` or function, for example a counter or a "best so far" handed to `iterate-process-tree`, goalc
stops on an assertion inside its x86 emitter (`goalc/emitter/IGenX86.cpp`,
`load32u_gpr64_gpr64_plus_gpr64_plus_s8`) and names no form. Keep such state in a global
structure (1.4.17) and read it back after the walk. `(let () ...)`, with no binding, does not
compile either ("Expected 18446744073709551615 arguments for an inlined lambda with type function
but got 0"): use `begin`.

Verified: jak3, goalc on a temporary test file of the Haven City: New Dawn mod (two
`iterate-process-tree` lambdas updating a local count and a nearest process), 2026-11-03.

### 1.4.24 A hook in shared level code must not call another DGO's function

Many level files are linked in several DGOs (`;; dgos:` at the top of each file): Jak 3's
`traffic-engine.gc` runs in Haven City (CWI) and in Spargus (WWD). A `define-extern` in such a file
only promises the function; its symbol is set when the file that defines it links. If that file is
in one DGO only (a mod's `levels/city/...` file in CWI), the hook calls an unset symbol in the other
city: the game jumps to garbage and stops with a native access violation (`0xC0000005`), with no
GOAL error and nothing in the log. Define what such a hook calls in GAME, or guard the call with a
test defined in GAME (a mode flag) that is false wherever the defining level isn't loaded. A symbol
set by a level that has since unloaded points into freed memory just the same.

Verified: jak3, Battlefront mod: `traffic-engine.gc` called `bf-keep-unit?` (defined in
`battlefront-city.gc`, CWI) for a unit outside the loaded city cells; a boot whose save starts in
Spargus crashed in 2 of 4 runs right after `wasstadb` loaded, none once the call was guarded by
`bf-fighting?` (GAME), 2026-11-05.

### 1.4.25 `+!` evaluates its place twice

`+!` expands to `(set! place (+ place value))` (`goal_src/goal-lib.gc`), so an index or a field
path with a call in it runs twice: once for the read, once for the write.

```lisp
;; wrong: two rolls, the sum read from one slot and written to another
(+! (-> counts (roll)) 1)
;; right
(let ((k (roll)))
  (+! (-> counts k) 1))
```

Verified: jak3, the Battlefront mod's smoke test: 1000 calls of the wrong form left 888 counted,
spread evenly over the 5 slots whatever the roll's shares; the right form counted the roll exactly,
2026-11-11.

### 1.4.26 A menu's confirm press can still make Jak jump

Menus read the virtual `confirm` button; `(cpad-clear! 0 confirm)` clears it, not the `x` behind
it. Jak's jump does not need X pressed this frame either: `recently-pressed?` (`engine/ps2/pad.gc`)
looks at the presses of the last 15 frames. A menu that hands control back to Jak right after its
X (a respawn page that drops him in the air) sees him jump. Clear `x` too, or cancel his upward
velocity for the first frames.

Verified: jak3, `engine/ps2/pad.gc` (`cpad-clear!`, `recently-pressed?`), `engine/target/target.gc`
(the jump test); the Battlefront mod's respawn from the sky: Jak rose after the page's X in 6 runs
of 6 (0.93 m on the ground, 3.5 m/s in the air), seen in `target-jump` at the 4th frame of his
fall; never in the next 9 runs, his upward velocity zeroed, 2026-11-12.

### 1.4.27 Integer `/` and `mod` are 32-bit

goalc compiles an integer `mod` to `IMOD_32` (`UMOD_32` unsigned) and `/` to `IDIV_32`
(`goalc/compiler/compilation/Math.cpp` `compile_mod`, `goalc/compiler/IR.cpp`): only the low 32 bits
of the dividend count, so an `int` past 2^31 (a key built two bits a point, a hash, a large
counter) gives a wrong remainder, negative for a signed one, and a loop counted from it runs no
time. Keep such values under 2^31, for example by taking the `mod` at each step:

```lisp
;; wrong: past 16 digits the key passes 2^32 and (mod key n) goes wrong
(set! key (+ (* key 4) digit))
;; right
(set! key (mod (+ (* key 4) digit) 65521))
```

Verified: jak3, `goalc/compiler/compilation/Math.cpp`; the Battlefront mod's goal draw over Jak 2's
17 points (a key two bits a point): each side's units on one or two points, then on 12 or 13
once the key was kept under 65521, 2026-11-15.

### 1.4.28 A process's new `symbol` field starts true, not `#f`

`activate` zeroes a process's own fields when it starts (`kernel/gkernel.gc`, `mem-set32!` over
`heap-base` bytes from `stack`, the same in the three games). Zero is a number, and `#f` is a
symbol: a `symbol` field left to that zero reads as true in `if`, `and` and `when`. An `int32`
field left at 0 can also name something that is not what the code expects, for example art group
entry 0, a skeleton and not a clip. Set every new field in the process's init, flags to `#f`
included:

```lisp
(defbehavior my-actor-init-by-other my-actor ()
  (set! (-> self aloft?) #f)          ;; 0 would read as true
  (set! (-> self land-clip) MY_CLIP_LAND) ;; 0 would be the skeleton, not a clip
  ...
  )
```

Verified: jak1, jak2, jak3, `kernel/gkernel.gc` (`activate`); the Battlefront mod's round 58: a
landing flag added to its avatar without an init read true on its first frame, the landing
played art group entry 0, and the game crashed (access violation) at a deployment, in 1 of 2
runs; none in 2 runs after the init, 2026-11-25.

### 1.4.19 A state keeps the event handler it was defined with

`defstate` evaluates `:event`, `:enter`, `:trans`... once, when the state is defined: a state holds
the function, not the symbol. Redefining the handler's symbol later (a wrapper in a mod file)
changes the code that calls it by name, not the states built with it. To change what a stock
state answers, set the field of the state object itself, after its file loaded:

```lisp
;; target-indax-handler is the :event of target-indax-stance (engine/target/indax/target-indax.gc)
(defbehavior my-indax-handler target ((proc process) (argc int) (msg symbol) (block event-message-block))
  (if (and (= msg 'change-mode) (= (-> block param 0) 'flut))
      (go target-flut-start (process->handle (the-as process (-> block param 1))) 'normal -1)
      (target-indax-handler proc argc msg block) ;; the stock, by name
      )
  )

(set! (-> target-indax-stance event)
      (the-as (function process int symbol event-message-block object) my-indax-handler))
```

A process's `major-mode-event-hook` and the code that calls the handler by name
(`target-indax-jump-event-handler` calls `target-indax-handler`) do follow a redefined symbol.

`let` binds in parallel: an init form cannot read a variable the same `let` binds (*"... could
not find symbol r"* on `(-> r field)`): use `let*`.

Verified: jak3, `engine/target/indax/target-indax.gc`; the multiplayer mod's Daxter getting on a
lizard (`daxter-flut` scenario), a compile error on `let`, 2026-10-20.

### 1.4.15 Porting code between games in the trilogy

When hand-porting `defstate`/`defpart`/`defpartgroup` GOAL code from one
game's decompiled source into another:

- Particle group/launcher IDs are index slots into a table sized by an
  explicit constant. Compute the next free block from the destination
  table's current length instead of reusing the source game's raw numeric
  IDs.
- `(new 'stack-no-clear 'array 'sometype N)` is untyped — see
  [1.4.9](#149-untyped-stack-arrays) — a common trap when porting into an
  older/simpler engine revision.
- A field present on the source game's vanilla type (a cached timestamp,
  an accuracy stat) may not exist on the destination's version of that
  same type. Add it to the mod's own subtype, never widen a shared
  vanilla type's layout.
- A referenced particle launcher/group ID from the source may simply not
  exist in the destination's decompiled tables — drop that reference
  rather than guessing a substitute.
- API gaps are common, not exceptional. A newer game frequently has
  helpers an older one lacks entirely (a generic light-trail renderer, a
  2D zoom-blur setup call, `defstate :parent`). Check for a same-purpose
  primitive already in the destination engine before concluding a
  feature can't be ported.
- Texture substitution is expected, not a bug. A shared texture page
  (e.g. `effects`) rarely has pixel-identical content across games; keep
  an explicit name-to-name substitution table next to the port script
  rather than silently reusing whatever name happens to compile.

