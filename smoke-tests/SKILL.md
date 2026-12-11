---
name: smoke-tests
description: Run in-game smoke tests of a mod with a scenario that drives the game, and record them in the mod's test notebook. Use after adding a big feature to a mod (mandatory before calling it done), when the user asks to test a mod in game, or when writing a scenario, a pad hook or a screenshot for a test.
---

# In-game smoke tests

A smoke test boots the game with a scenario: GOAL code that puts the mod in a situation, checks
what the mod should do there, and prints the results. Compiling proves the code builds; a smoke
test proves it runs. Run one after every big feature of a mod: a new system, actor, level or menu,
or a hook in shared engine code.

## 1. Permission first

Agents never launch the game on their own (AGENTS.md, section 3). Ask the user once whether you
may launch it for the tests. Without a yes, write and compile the scenario, then give the user
the exact `run` command and ask what it printed. With a yes:

- launch through `scripts/modding/smoke_test.py run`, one scenario per call;
- run only the tests the user asked for, never a loop of runs;
- after a crash, stop and report it before running anything else.

## 2. The test notebook

Each mod keeps its tests in `docs/modding/current_mod/<slug>_tests.md`, started from
[`docs/modding/templates/TEST_NOTEBOOK.template.md`](../../../docs/modding/templates/TEST_NOTEBOOK.template.md),
and their scenarios in one file, `docs/modding/current_mod/<slug>_smoke.gc`, started from
[`docs/modding/templates/smoke_test.template.gc`](../../../docs/modding/templates/smoke_test.template.gc):
one numbered scenario per test.

A new feature adds its tests to both. After a run, write its result in the notebook: the date,
PASS or FAIL, and the evidence (the `SMOKE` lines, a screenshot name). A failure is recorded as it
happened, never left out.

## 3. Running one test

```bash
python scripts/modding/smoke_test.py install jak3 docs/modding/current_mod/<slug>_smoke.gc --scenario 2
task compile-check
python scripts/modding/smoke_test.py run jak3 <test-id> --timeout 300
python scripts/modding/smoke_test.py remove jak3
task compile-check
```

- In a mod worktree, the session's first compile is forced (`(make-group "iso" :force #t)`,
  AGENTS.md, section 8). Without it a DGO another mod built into the shared `out/` stays: in the
  battlefront mod, CTYPESA.DGO held another mod's art groups, so its troop transports died at birth
  (their art missing) and no unit came, without an error line. The same goes for the textures `task
  extract` bakes into `out/<game>/fr3/`: another mod's extraction leaves out this mod's models, which
  are then drawn invisible, nothing in the log (the battlefront mod's build-actor units and its
  player's class, round 66: in no picture until `task extract` ran again in its worktree, 56 s).
  Before filming a mod's models, compare those `.fr3` files' dates with the other worktrees' work.
- A worktree builds its own tools (`out/build`). After a merge of `master-dev` that changed the
  compiler or the decompiler, the old ones fail: `task extract` stops on `Invalid option in field
  specification: :handle-type` (`all-types.gc`) and so does the forced compile. Run `task
  build-release-game` then `task build-release-decomp` in the worktree first (3 minutes with
  sccache; two mod worktrees with tools of October, 2026-12-09).
- `run` boots in debug unless `--retail`, the launcher's boot: use it for what only a retail boot
  shows (the Mods menu, code that must not depend on the debug segment).
- No boot loads a save (master-dev since 2026-10-10): a debug boot starts with no story progress, a
  retail boot plays the title screen (Jak 3: then the opening scene, where Jak comes out in the
  desert). A scenario that needs the story's progress loads save slot 1 once Jak is out, with the
  call of the game's debug menu "Load Game" entry, then waits for the load's process to end and for
  Jak (Haven City: New Dawn's scenarios, Jak 3, debug and retail, 2026-12-11).
- Its exit code is 0 when the scenario printed `SMOKE DONE` and no `SMOKE FAIL` line. Everything
  else is in `out/smoke/<test-id>/`: `stdout.log`, the screenshots (open them: a PASS line can't
  see a model drawn wrong), and `log/<game>-crash.txt` after a crash.
- `git status` after `remove`: no `smoke-test` file or line may reach a commit.
- **Remove and compile again before the user plays,** at the end of every testing session, not only
  before a commit. An installed scenario starts at every boot, the user's too: its pad hook
  (`cpad-get-data`) writes pad 0's sticks every frame and presses the scenario's buttons, so the
  player cannot move nor turn the camera, while START opens and he jumps by himself. The `out/`
  game folder is shared by every worktree, so one leftover install reaches every mod of that game.
  Check the build after: no `smoke-test` string in `out/<game>/iso/GAME.CGO` (the battlefront mod's
  round 74: the author's "controls dead at spawn, START opening by itself" was scenario 200 left
  installed, 2026-12-06).

## 4. Writing a scenario

- Set the state through the mod's own functions: its switch, a warp to a continue point. Never
  save: saves and settings persist across boots (AGENTS.md, section 3).
- One fact per `smoke-check` line; a count or a position goes in the line itself.
- A screenshot for every visual claim, taken after the scene settled. The game runs in a 640 x 480
  window and the screenshots come out 1280 x 720: everything is stretched 1.33 times across, so a
  circle drawn round in the window shows as an ellipse. Judge proportions in the window, not in
  the picture (the battlefront mod's radar, 2026-11-14: `Setting window size to 640 x 480` in the
  run's log, `FBO Setup: requested 1280x720` at each shot). The size is the settings' own: give
  `pc-register-screen-shot-settings` 1920 x 1440 and the shot comes out at that size, the window's
  4:3, nothing stretched (the battlefront mod's class pictures and a letter centered to the pixel,
  round 62, 2026-12-01). Two shots asked in the same frame keep only the last: wait 1 s between.
  A recording's frames register the same settings, and the game writes the one registered last as
  the frame ends: a recording frame in the frame of a still shot took its place (four shots of the
  battlefront mod's round 73 lost). Hold the recording a few frames after a still shot (that mod's
  `*smoke-shot-hold*`, 4 frames: every shot of its round 74 recordings kept, 2026-12-06).
- Stills for a cover or a README: hide the HUD every frame (`hide-hud-quick`, `engine/ui/hud.gc`),
  set the hour (the time-of-day process's `'change 'hour` event) and, where the Mods menu has
  one, a fixed weather (`*mods-menu-weather*` 1, sunny). A plain `'teleport` to the camera keeps
  its view: Jak turned between shots gave 20 shots of one background. `'teleport-to-vector-start-string`
  with a point 8 m behind him and 2 m up puts the camera behind him (Lisp wiki jak3, 4.41), and
  `'string-min-height` and `'string-max-height` at 1.5 and 2.5 m (`'abs`) raise its look from the
  ground to the skyline. A debug boot draws its console into every shot ("outside of bsp",
  "subtitle pos", the build's hash): at 1920 x 1440, crop 116 px off the top and 64 off the bottom
  in Jak 2, 60 and 48 in Jak 3. Verified: jak2 and jak3, `engine/camera/cam-master.gc`; the covers
  of six mods, 2026-12-09.
- A motion shown as a GIF: a `pc-screen-shot` every N game frames (`pc-register-screen-shot-settings`
  at 640 x 360 keeps up), then the frames joined. GIF delays are whole hundredths of a second, so
  a frame of 4 game frames (66.7 ms) saved as 67 ms is stored as 60 ms and plays 11 % fast: give
  the frames 70, 70 and 60 ms in turn, then check the sum of the delays against the game frames
  recorded. A walk of several moves drifts the player away: put it back at the first move's place
  before each one (the battlefront mod's round 56, scenario 141: 480 frames, 32.0 s for 1 920
  game frames, 2026-11-24).
- A page of the START menu takes its keys only once the menu's ring has opened
  (`menu-transition` 0): wait for that before pressing X, or the press is lost (the battlefront
  mod's result page, scenario 51, 2026-11-14). A page opened on its own state slides in first,
  2.25 s with no key taken (Lisp wiki jak3 4.7).
- GOAL traps that bite scenarios (a lambda captures no local variable, a handle kept in a global
  symbol loses its pid): search the [Lisp wiki](../goal-lisp/wiki/index.md) first.
- Keep a unit or a class model as a handle across a wait and resolve it after each wait: a
  process pointer goes stale when the unit dies or its dead-pool heap compacts. An attack event
  sent "from" a stale pointer crashed Jak 3 (the battlefront mod's runs: the sender printed as
  `invalid type ptr`, 2026-11-06). Read without a crash, it gives wrong numbers: a watch loop
  keeping the class model's pointer across frames read her 1.1 km away, the same place in every
  run, once a compaction moved her process; the game itself was fine (the battlefront mod's round
  55, 2026-11-24).
- The save the scenario loads may have secrets on, invulnerability among them: a test of damage
  to the player lifts the secret for the measure and puts it back as it was.
- Pad input, retail-boot screenshots, several instances at once, finding the GOAL function behind
  a crash: [`game-control.md`](game-control.md).

## 5. Not the last word

A smoke test is not the user's cold boot. Before calling a gameplay change done, still ask for
`task boot-game` (or `task boot-game-retail`) and what the user sees (AGENTS.md, section 3).
