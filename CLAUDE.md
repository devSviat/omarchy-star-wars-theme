# Star Wars — notes for a new session

An Omarchy 4 theme built around the Sith lightsaber wallpaper: navy-black
smoke, a red blade and a violet one. The accent is the steel-blue smoke around
the figure, lifted, and the border runs from its light to its shadow. Its defining feature is glass — translucent windows, terminals
and shell surfaces over a Hyprland blur. Local only; no remote.

**The wallpapers are committed.** The repo is public, and the wallpapers are
third-party Star Wars art: the user first published without them (history
rewritten to purge images, a downloader script), then chose to ship them after
all. `backgrounds/`, `preview.png`,
`preview-full.png` and `preview-glass.png` are in git; README credits the authors and says the MIT
license does not cover them. Keep that credit and notice accurate when the
set of wallpapers changes.

Derived from `~/Projects/omarchy-devsviat-theme` (slug `dev-sviat`); that
repo's `docs/RESEARCH.md` is the full account of how Omarchy 4 theming works
and is not duplicated here.

`tools/` is local only and gitignored: the gallery's audit bot rejects a theme
repo that carries any script, wherever it sits. Never commit it; the
user-facing full install is the shell lines in README.md's Install, keep them
in step with the local install script.

## Two themes, maintained in parallel

This directory is **two** Omarchy themes: `star-wars` (**Star Wars**, no
hyprglass) and `star-wars-glass` (**Star Wars Glass**, with hyprglass).
`./tools/install-themes.sh` installs both, each as a real directory of
**absolute** symlinks into this repo, with `preview.png` linked to
`preview-full.png` / `preview-glass.png` so the switcher shows each one's own
thumbnail (it only reads `preview.png` at a theme's root). Absolute because
`omarchy-theme-set` stages with `cp -r`, which copies links verbatim; never
link `.git` in, or the theme is treated as repo-installed and loses its Lua.

Because the staged theme is symlinks into this repo, anything Omarchy edits
in place with `sed --follow-symlinks` lands in the repo. Today that is
`omarchy-theme-set-glass`, and only with Appearance -> Windows -> Glassy on:
it appends a block to `ghostty.conf` (the `.example` here) and, through the
machine's `~/.config/gtk-4.0/gtk.css` link, to `gtk.css`. That toggle is off
on this machine; if it is ever on, `git diff` shows the block — never commit it.

Rules for keeping them in parallel:

- **Never split the files into two copies.** Every change goes into this one
  directory and lands in both themes. After adding a top-level file, rerun
  `./tools/install-themes.sh` so Star Wars Glass links it too.
- **The only difference is hyprglass**, chosen in `hyprland.lua` (extras) by reading
  `~/.local/state/omarchy/current/theme.name`. `omarchy-theme-set` writes that
  file right after swapping the theme in and before its final `hyprctl reload`
  (`omarchy-restart-hyprctl`), so the name is always current.
- In `star-wars` a loaded hyprglass is set `enabled = false` and
  `layers.enabled = false` — the plugin stays loaded (autostart) but draws
  nothing, so the theme really is Hyprland's blur alone.
- Anything else that should differ between the two must be keyed the same way
  (on the theme name at load time), not by forking a file.
- After a change, apply and check **both**: `omarchy theme set star-wars`, then
  `omarchy theme set star-wars-glass`, `hyprctl configerrors` each time.
- Both slugs have a wallpaper pin (`~/.local/state/omarchy/pinned-background/`),
  since the shared `backgrounds/` paths would otherwise make a switch advance
  the rotation.

Thumbnails: `preview.png` (the gallery install, see below), `preview-full.png`
(Star Wars) and `preview-glass.png` (Star Wars Glass) are real screenshots
from `./tools/capture-previews.sh`: it applies each look for real and floats two windows (Files,
Omarchy's `folio`, on the wallpapers, a theme file in Neovim — its status line names the theme
directory, so a shot taken under the wrong theme is visibly wrong) so the Sith
wallpaper's blades cross their edges — where hyprglass visibly bends the
light and plain blur does not. It needs an empty visible workspace
(`PREVIEW_WORKSPACE`) with Files closed, and puts the original theme back. Commit before
shooting: Neovim's git signs mark uncommitted lines in the right-hand window.
Files' sidebar lists every folder in `$HOME`, so the script runs it in a
stand-in home with only the usual folders. Still look at the shots before
committing them: they are published.

## Two installs: the gallery clone and `tools/install-themes.sh`

The theme is listed in the Omarchy gallery (omacom/omarchy-site), which
installs with `omarchy theme install <url>`. `omarchy-theme-set` treats a
theme directory containing `.git` as untrusted and strips every `*.lua`, the
four terminal configs and `vscode.json`, then generates its own from
`colors.toml`. The gallery's audit bot rejects a repo that ships those names,
so they live here as `.example`:

- `foot.ini.example`, `ghostty.conf.example`, `alacritty.toml.example`,
  `kitty.conf.example` — the translucent terminals.
- `shell.{menu,launcher,notifications,popups}.toml.example` — the translucent
  cards. Each has a plain twin at 0.94 for the gallery install, where nothing
  blurs behind the card and the window underneath ran through the menu text.
  **The twins differ only in `background-alpha` and the header comment**;
  change a colour in one and change it in the other.

`hyprland.lua` — blur, animations, window rules, the glass switch — is not in
this repo at all. Since 2026-11-05 the bot rejects any Lua in a theme repo,
`.example` included, as code. It lives in `~/Projects/omarchy-theme-extras`
(github.com/devSviat/omarchy-theme-extras) as `star-wars/hyprland.lua`, and the
install links it into both themes. Never add Lua back here.

`./tools/install-themes.sh` links every `<name>.example` in as `<name>` (the
plain twin is then skipped) and `hyprland.lua` from omarchy-theme-extras, so this machine runs the full theme. Neither
installed directory holds `.git`, so both stage in full. A gallery user gets
palette, wallpapers, bar and near-opaque cards — no blur, no animations,
opaque terminals. The user-facing account is "Two ways to install" in
README.md; keep it in step with this script.

## Where the transparency lives

| Layer | File | Value |
|---|---|---|
| Animations (curves ignite / retract / glide / hyperspace) | `hyprland.lua` (extras) | workspaces slide + fade, 250 ms. Bar panels are NOT animated here: `omarchy-keyboard-panel` is full-screen, and Hyprland's layer `slide` always starts fully off-screen while `popin` scales about the screen centre (LayerSurfaceAnimationController.cpp), so a short drop from the bar can only live in the shell's QML |
| Blur, shadow, rounding, border | `hyprland.lua` (extras) | blur size 9 x 3 passes, brightness 0.75 |
| Window opacity (non-terminal) | `hyprland.lua` (extras) | `default-opacity` tag -> `0.9 0.82` |
| Terminal window opacity | `hyprland.lua` (extras) | `terminal` tag -> `1.0 0.94` |
| Terminal background | `foot.ini.example`, `ghostty.conf.example`, `alacritty.toml.example`, `kitty.conf.example` | alpha 0.72 |
| Shell bar / menus / notifications | `shell.*.toml`, `shell.*.toml.example` | `background-alpha` 0.55 – 0.9 in the full install |
| Blur behind shell layers | `hyprland.lua` (extras) | `hl.layer_rule`: bar `ignore_alpha 0.15`, full-screen layers `0.55` so only the card blurs, never the scrim |
| GTK / libadwaita apps | `gtk.css` | rgba surfaces |

Browsers, video players, games, PiP and screen-share targets drop the
`default-opacity` tag in Omarchy's own `default/hypr/apps/`, so they stay
opaque — deliberately untouched.

Terminals get alpha on the cell background, not whole-window opacity, so the
text stays fully opaque. foot reads `alpha` only at startup — a terminal
opened before the theme was applied stays opaque until reopened.

**Every terminal config must ask for blur** (`blur=yes` in foot, and the
matching keys in ghostty/kitty/alacritty). foot 1.28 is built `+blur` and
speaks `ext-background-effect-v1`; with its default `blur=no` it tells
Hyprland not to blur behind it, so the window is translucent but sharp and no
Hyprland setting can override that. Found by an A/B run of two foot windows.

## The bar's three backgrounds

`shell.bar.toml` sets the bar's glass tint, but since Omarchy 4.6 the bar has
three backgrounds (`bar.background` in `~/.config/omarchy/shell.json`, set
with `omarchy bar background opaque|glassy|none` or a double-click on the
bar). Only `opaque` draws the tint as the theme sets it; `glassy` caps its
alpha at 0.35, and `none` draws no background, so only the darkest strip of
the wallpaper shows.

When measuring the bar against a window, wait a few seconds after
`omarchy theme set`: the theme transition briefly paints the bar black.

## Glassy toggles and the theme's blur

`default.hypr.toggles` loads after the theme. The Glassy bar and dock toggles
call `default.hypr.glass`, which sets Omarchy's blur (4 x 2, 0.75, 0.35) over
the theme's, and the dock turns its toggle on whenever it shows a shelf (the
default). `hyprland.lua` (extras) sets `package.loaded["default.hypr.glass"]`
to a no-op; `bootstrap.lua` clears `default.hypr.*` on every reload, so another
theme gets the real one. Check after any Omarchy update that
`hyprctl getoption decoration:blur:passes` still reads 3.

## Boot splash: colours only, since Omarchy 4.6

4.6 replaced Plymouth with `omarchy-splash` and SDDM with greetd. The splash and
login screen draw Omarchy's own wordmark shaded from `accent`, over
`background`, and `omarchy theme set` writes the colours. A theme cannot ship
an image for it, so `unlock.png` and `preview-unlock.png` are gone;
`tools/generate-orrery.sh` now builds only the orrery wallpaper.

## hyprglass

`hyprland.lua` (extras) ends with an `if hl.plugin and hl.plugin.hyprglass` block — inert
unless the plugin is loaded. The prebuilt `hyprglass.so` release links
`libaquamarine.so.13`, this machine has `.so.14`, so it is built locally in
`~/.local/share/hyprglass/src` (plain `make`, no hyprpm — hyprpm needs sudo and
cmake/meson). Autoloaded from `~/.config/hypr/autostart.lua`
(machine config): `hyprctl plugin load`, then `hyprctl reload` so the block
runs; a failed load sends a notification to rebuild. The block leaves
`blur.new_optimizations` on: hyprglass's `manage_window_blur` / `layers.manage_blur`
already set noblur on glassed surfaces (Velora's advice to turn it off is outdated). Rebuild after each
Hyprland update. The theme defines its own preset, `saber` (inherits
`glass`, refraction 3.0 instead of 8.0, aberration 0.15, lens 0.12, bezel
0.035) — the stock `glass` bent the corners into a fisheye. Measured cost with
`layers.live_resample = false` (on, it re-rendered the bar glass every clock
tick): Hyprland idle CPU 1.1% without the plugin, 3.9% with it; about +0.5 to
1.5 W. When benchmarking, find the test windows by /proc cmdline — `pgrep -f`
on a pattern that appears in your own command line kills the script, and
`^foot` misses `/usr/bin/foot`.

**Omarchy 4.6 / Hyprland 0.57:** v0.8.1 no longer compiles (moved headers,
Lua-only config). The local build is v1.2.0 (`5671438`), whose Lua-native
API takes the extras block unchanged; checked with `hyprctl hyprglass status`
(`active`) and `hyprctl hyprglass stats` (layer and window draws under
`star-wars-glass`, none under `star-wars`). The cost table predates it.

Bar-panel open/close motion was tried and dropped: Hyprland can only move a
whole full-screen layer (`slide` starts fully off-screen, `popin` scales about
the screen centre), so a correct drop needs a patch to Omarchy's
`shell/Ui/KeyboardPanel.qml` — outside the theme, overwritten by every update,
and not worth an upstream PR. The panels keep Omarchy's own 140 ms fade.

## Adding a wallpaper

Copy it into `backgrounds/` as it is. Do **not** darken it on your own: the
user asked for the bar scrim only on the wallpapers they named, and had the
scrim removed from every other one.

The user cycles the bar's background (double-click the bar); with `none`
Omarchy picks one text colour from the average of the strip under
the bar, so bright spots there can swallow the icons. If the user reports that
for a wallpaper, add it to the `SCRIM` list in `tools/bar-scrim.sh` and run
the script — it darkens the top (6.6:1 or better against the bar text), marks
the file, and never touches the orrery, which must stay byte-identical to
DevSviat's.

## Things that have already broken once (inherited from dev-sviat)

1. **No inline comments in `colors.toml`** — `omacalc` swallows them into the
   value and draws a black window. Same rule kept in `shell.*.toml`.
2. **`shell.<section>.toml` replaces a section, it does not merge.** Every
   file carries the complete section.
3. **`hyprland.lua` (extras) and the terminal configs are hand-written**, so their
   colours are not generated. Keep the border values in step with
   `hyprland_active_border` / `hyprland_inactive_border`, and the terminal
   palettes with `colors.toml`.

## After changing anything

```bash
./tools/install-themes.sh              # after adding or renaming a top-level file
omarchy theme set star-wars            # stderr must be empty: nothing dropped
hyprctl configerrors                   # must be empty
grep -r '{{' ~/.local/state/omarchy/current/theme/ \
  --exclude-dir=tools --exclude=README.md --exclude=CLAUDE.md   # must find nothing
```

Re-applying advances the wallpaper rotation; this machine pins it back with
`~/.local/bin/omarchy-bg-pin` (pinned to the `00-sith-...` wallpaper).

Editing `colors.toml` makes the previews stale (`./tools/capture-previews.sh`).
The orrery wallpaper (`./tools/generate-orrery.sh
~/Wallpapers/star-wars-ahsoka-3840x2160-12833.jpg`) deliberately uses
DevSviat's ink, not this palette, so it matches that theme's file byte for
byte.
