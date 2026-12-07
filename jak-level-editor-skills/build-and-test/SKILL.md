---
name: build-and-test
description: Build Jak Level Editor (Rust + Tauri + Svelte), run its tests and its lint, standalone and as the OpenGOAL Launcher starts it. Use after any change to crates/, ui/, src/, src-tauri/, lang/ or data/, before saying a change works, before every push, and when the link fails because the editor is running.
---

# Build and test the editor

## Build

From the repository root (Rust stable, Node 22; `npx yarn install` once, and again only when
`package.json` changes):

```bash
npx vite build                       # the interface, into dist/: the program embeds it
cargo build -p jak-level-editor      # the program: target/debug/jak-level-editor(.exe)
cargo build -p jak-level-editor-mcp  # the MCP server, next to it
npx yarn tauri dev                   # or: build it and start it, the interface reloading as it changes
npx yarn tauri build                 # the release program and its installers (target/release/bundle/)
```

- A build copies `lang/` and `data/` next to the program (`target/<profile>/`), which reads the
  copies, and the interface embeds the texts of `lang/`: build both again after editing them.
- Several agents at once: each its own target dir (`CARGO_TARGET_DIR=target/<name> cargo ...`), and
  each running editor its own WebView2 data folder (`WEBVIEW2_USER_DATA_FOLDER=<folder>`), else a
  second instance shows no window.

**The link fails with "Access is denied" / "failed to remove file"** when an editor is running
(the user's, or one an MCP server started). Never kill it (it may hold unsaved work): rename the
running file, Windows allows it, and build again:

```bash
mv target/debug/jak-level-editor.exe target/debug/jak-level-editor.inuse-1.exe
```

The same for `jak-level-editor-mcp.exe` (Claude Code keeps it running).

## Tests

```bash
cargo test -p jak-level-editor-core           # the engine
cargo test -p jak-level-editor-mcp            # the MCP server's protocol
npx svelte-check --tsconfig ./tsconfig.json   # the interface's types
npx vite build                                # the interface builds
```

They need no game data: the tests that read the extracted game find it in the editor's library
(its preferences' `library_root`, only read; `library/` of the repository otherwise) and skip
themselves when it holds no `jak3/library.json`. They check, among others: the scene, glTF round trips,
prefabs and groups, the export for the game, the translations (every key of `lang/en.json` in every
language, with the same `%` arguments), the game view, the weathers, the terrain brush, the nav
meshes.

Every new piece of logic leaves one check: a `#[test]` in the `#[cfg(test)] mod tests` of its file
(or `crates/core/tests/*.rs` for the whole engine).

## Green before every push

GitHub's workflows (`.github/workflows/`) fail a push whose code is not formatted, whose interface
does not type-check, or whose tests fail. Run their checks locally before every `git push`, and
push only once all pass:

```bash
npx yarn ci        # npx yarn lint (cargo fmt --check, Prettier --check, svelte-check), the engine's
                   # and the MCP server's tests, the interface's build: what Lint and Build run
cargo fmt --all    # fixes the Rust formatting
npx yarn format    # fixes the interface's formatting (Svelte, TypeScript, YAML, JSON)
```

Formatting is part of the change: commit the formatted files with it.

## Standalone and in the OpenGOAL Launcher

The editor runs two ways, and both must keep working:

| Way | How it starts | What differs |
|---|---|---|
| Standalone | the program alone | with the Launcher installed, its `<launcher folder>/jak-level-editor` is the library, taken without asking (`library_given`), else the first-run assistant asks; the games the Launcher installed are found in its `settings.json` (`from_launcher`), the others chosen in File > Settings |
| In the Launcher | the Launcher runs the portable editor with `--default-library=<launcher folder>/jak-level-editor --game-install=<game>=<launcher folder>` | that library taken without asking; the host's games come first (`from_host`) and cannot be changed |

A change to the games installed, the preferences, the library, the command line or the window is
checked both ways:

1. the unit tests that hold both (`cargo test -p jak-level-editor-core game_test`,
   `cargo test -p tauri-plugin-jak-level-editor`); a new case gets its own assert there;
2. `python tools/smoke_hosts.py --editor <exe>`: starts the built editor standalone, then as the
   Launcher starts it, each with fresh preferences, and checks that its interface comes up and
   where it finds the games. Every check prints `ok`; it exits 1 on a failure.

## Check in the running editor

Run the program on real levels (Jak 3 extracted in the library its preferences give; the tools'
default too, `tools/editor_library.py`): `target/debug/jak-level-editor.exe --open-level ctyinda`. Drive it through its
remote control (`tools/capture_docs.py`'s `Editor` class: one JSON line per request, `{"id", "tool",
"args", "token"}` with the token of `<prefs>/remote.json`; `capture_view` gives a picture of the 3D view) and through its web view's DevTools
(`WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS=--remote-debugging-port=9222` set before starting it:
pictures of the whole window, mouse and keys; see the doc-captures skill). Look at the pictures
before saying it works.
