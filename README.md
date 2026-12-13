# aefyles

A file browser, in [Aether UI](https://github.com/aether-lang-org/aether-ui).

A from-scratch port of [FyshOS/fyles](https://github.com/FyshOS/fyles) — a
Fyne file browser written in Go — to Aether and its declarative widget DSL.
One readable script *is* the application: a sidebar (navigation + favourites)
and a grid of the current directory. Click a folder to descend, a file to open
it with the OS default app.

![aefyles](img/screenshot.png)

```aether
aether_ui.window("aefyles", 980, 640) {
    root_v = aether_ui.hstack(0) {
        sidebar = aether_ui.vstack(8) {
            home_btn = aether_ui.btn("⌂   Home") callback { activate(grid_cell, label_cell, cwd_cell, home_p, 1) }
            up_btn   = aether_ui.btn("⬆   Up")   callback { go_up(grid_cell, label_cell, cwd_cell) }
            path_label = aether_ui.text(start)
            aether_ui.divider()
            // FAVOURITES + Home / Documents / Downloads / Music / Pictures / Videos
            ...
        }
        file_grid = aether_ui.grid(COLS, 16, 16) { }   // repainted on every navigation
    }
    repaint(grid_cell, label_cell, cwd_cell)           // paint the starting directory
}
```

## The port: imperative → declarative

Fyne is **imperative** — fyles' panel mutates widgets in place on every
directory change (`Panel.SetDir` rewrites the icon grid). Aether UI is
**declarative** (a "DSL with Scope": nested builder blocks with an implicit
`_ctx` receiver). So the port splits cleanly in two, and that split is the
whole point:

| File | What it is | Lines |
|------|-----------|------:|
| [`model.ae`](model.ae) | **Pure, headless, fully tested.** A directory becomes a sorted, filtered list of `(kind, name)` entries (stable O(n log n) merge sort; symlinks-to-dirs resolved); plus path arithmetic for navigating (parent, display name, favourites, truncation). No UI. | ~300 |
| [`fyles.ae`](fyles.ae) | **The single declarative script.** The whole window described in the DSL. A directory change is just "ask the model again and repaint the grid". | ~330 |
| [`glue.ae`](glue.ae) | Thin non-UI glue: shared mutable cells, launching a file with the OS, picking the start directory. | ~100 |

fyles' imperative heart — `SetDir`, which mutates the panel — becomes a pure
function `model.read_entries(dir, show_hidden)` that is *provably correct on
its own*, plus a `repaint()` that clears the grid and rebuilds it from the
model. The model never imports the UI, so it is tested with no display at all.

## Quick start

Install the released toolchain with the shared, version-pinned installer
(the same bootstrap used by selaenium):

```sh
curl -fsSL https://raw.githubusercontent.com/aether-lang-dev/aeb/main/get.sh \
  | AE_PIN=0.985.0 AEB_REF=v0.353 sh
export PATH="$HOME/.local/bin:$PATH"
```

This ensures `ae` 0.985.0 or newer and installs `aeb` v0.353 under
`~/.local` (`PREFIX` overrides it), using release binaries where available.
These bootstrap versions are separate from the project's minimum API floor.
Verified with 0.985.0 (2026-12-13, aeb v0.353; tracking-only, no source change; model checks and `./test_app.sh` 'ALL APP TESTS PASSED', GTK4 under xvfb on ae-x64 with aether-ui 3aa8ff60), 0.984.0 (2026-12-12, aeb v0.353; source change: aether-ui's `width` and `height` are `style_width` and `style_height` by handle since aether-ui c6ab771f, so `fyles.ae` calls those; model checks and `./test_app.sh` 'ALL APP TESTS PASSED', GTK4 under xvfb on ae-x64 with aether-ui 3aa8ff60), 0.958.0 (2026-12-01, tracking-only, no source change; the model checks pass on ghostbsd and the `./test_app.sh` checks pass, GTK4 under xvfb on ae-x64, Linux x86_64), 0.951.0 (2026-11-28, tracking-only, no source change; the model checks pass on ghostbsd and the 14 `./test_app.sh` checks pass, GTK4 under xvfb on ae-x64, Linux x86_64), 0.949.0 (2026-11-28, tracking-only, no source change; the 38 model checks pass on ghostbsd and the 14 `./test_app.sh` checks pass, GTK4 under xvfb on ae-x64, Linux x86_64), 0.945.0 (2026-11-25, tracking-only, no source change; the 38 model checks pass on ghostbsd and the 14 `./test_app.sh` checks pass, GTK4 under xvfb on cachyos), 0.944.0 (2026-11-25, tracking-only, no source change; the 38 model checks pass on ghostbsd (FreeBSD 15.1) and the 14 `./test_app.sh` checks pass, GTK4 under xvfb on cachyos, Linux x86_64), 0.941.0 (2026-11-24; the 38 model checks and the 14 `./test_app.sh` checks pass, GTK4 under xvfb on cachyos, Linux x86_64), 0.939.0 (2026-11-23), 0.936.0 and 0.935.0 (2026-11-22), no source change: the model tests and ./test_app.sh (GTK4 under xvfb) pass on Ubuntu 22.04 x86_64. Verified with 0.931.0 (2026-11-20): the model tests pass on macOS arm64 and
Ubuntu 22.04 x86_64, the app builds on macOS (AppKit; not run there), and
`./test_app.sh` passes on Ubuntu 22.04 x86_64 (GTK4 under xvfb). The floor
moved to 0.931.0 with this bump: `std.path` is imported whole and `std.os`'s
`args_count`/`args_get` replace the `aether_`-prefixed names, which later
releases no longer export; nothing was tried on an older release.

Requires the [Aether toolchain](https://github.com/aether-lang-org/aether)
(`ae` / `aetherc`) and a checkout of
[aether-ui](https://github.com/aether-lang-org/aether-ui) as a sibling
directory (`../aether-ui`), which supplies the platform backend.

```bash
./build.sh fyles.ae          # → build/fyles   (macOS AppKit, or Linux GTK4)
./build/fyles                # browse $HOME
./build/fyles /some/dir      # browse a directory (fyles takes a path arg too)
```

Point `build.sh` at a different aether-ui checkout with `AETHER_UI_DIR=...`.

## Tests

Two layers, both runnable from a clean checkout:

```bash
./test.sh        # headless model tests — no display. Encoding, hidden filter,
                 # dir-first ordering across merge-sort passes, navigation,
                 # path truncation, symlink-to-dir resolution, and reading real
                 # fixture directories back.

./test_app.sh    # end-to-end, driven entirely through the AetherUIDriver.
```

**`test_app.sh` uses the AetherUIDriver** — the HTTP automation server aether_ui
ships — to drive the *real* window with no special test hooks in the app. It
launches fyles against a fixture and, over HTTP only:

- `GET /widgets` — enumerates the live tree (sidebar + grid);
- `POST /widget/<id>/click` — clicks folder cells, the `⬆ ..` cell, and the
  sidebar **Up** / **Home** buttons;
- re-reads `/widgets` to assert the path label moved and the grid repainted
  (folders-first, hidden excluded, parent cell on top; descend → climb back);
- `POST /widget/<id>/toggle` — flips the **Show hidden** checkbox and asserts
  the dotfile appears, then hides again;
- `GET /screenshot` — confirms the window renders to a real PNG.

`test.sh`'s `main()` returns the failure count as its exit code; `test_app.sh`
exits non-zero on any failed check. Both are green on macOS (14 driver checks).

Set `AEFYLES_DRIVER_PORT` to arm the built-in AetherUIDriver HTTP server (and
its "Under Remote Control" banner) — off by default, so a normal run is clean.
`test_app.sh` sets it automatically.

## What it does

- **Sidebar** — Home and Up (parent) navigation, the current path, and a
  Favourites list (Home + the user directories: Documents, Downloads, Music,
  Pictures, Videos).
- **File grid** — the current directory: folders first (blue cards), then
  files, sorted case-insensitively, dotfiles hidden, with a `⬆  ..` cell to go
  up. Symlinks to directories browse as directories. Cards brighten on hover;
  an empty directory shows an "empty" message. Click a folder to descend; click
  a file to open it with the OS default app (`open` on macOS, `xdg-open` on
  Linux).
- **Show-hidden toggle** at the foot of the sidebar reveals/hides dotfiles
  (live, no reload). Long paths are truncated with a leading `…`.

**Performance.** The listing sort is a stable O(n log n) bottom-up merge sort
(`model.ae`), so a directory with tens of thousands of entries sorts in
milliseconds. The one cost left is a `stat(2)` per entry to tell a directory
from a file — `std.fs.list_dir` returns only names, dropping the `d_type`
`readdir(2)` already provides ([filed upstream](https://github.com/aether-lang-org/aether/issues)).

### Notes & limitations

The layout is shaped by what the aether-ui AppKit backend supports today
(several gaps filed upstream as
[aether-ui issues](https://github.com/aether-lang-org/aether-ui/issues)):

- **Fixed window size.** The macOS surface sizes the window to its content's
  fitting size rather than pinning the root to fill, and NSStackView drops
  height constraints on stacked children — so the window opens at a set size
  rather than reflowing on resize.
- **Dark theme.** The build renders under the system (dark) appearance; aefyles
  leans into it rather than fighting the default control colours.
- **No right-click menus / file-type icons / reflowing grid** — aether-ui has
  no secondary-click event, file-icon API, or wrapping grid yet (so cells use
  emoji glyphs and a fixed column count). fyles' filesystem **tree**, **"Open
  With…"** menus, folder background art (`fancyfs`), and multi-panel windows are
  likewise not ported. The architecture leaves room for all of them: they're
  more model + more DSL, not a redesign.

## Credits

An independent, from-scratch reimplementation in Aether — no source is copied
from the works it references:

- **[FyshOS/fyles](https://github.com/FyshOS/fyles)** by Andy Williams and the
  Fyne.io developers — the file browser this app ports (BSD 3-Clause).
- **[Aether UI](https://github.com/aether-lang-org/aether-ui)** /
  **[Perry](https://github.com/PerryTS/perry)** — the declarative widget DSL
  this app is built on (MIT).
- **[Aether](https://github.com/aether-lang-org/aether)** — the language and
  toolchain.

Licensed [MIT](LICENSE).
