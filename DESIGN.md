---
name: LaunchApp
platform: macos
appearance: light+dark      # Settings follows the system; the launcher surface is wallpaper-based and always uses light ink
tokens: Sources/LaunchApp/Launcher/GridMetrics.swift; Vendor/app-shell/Sources/AppShellCore/ShellTokens.swift
dials:
  variance: 3              # a familiar Launchpad grid; the expression is in glass and transitions
  motion: 6                # springy open/close, wiggle edit mode, seven page transitions
  density: 5               # 7 × 5 by default; presets from 5 × 3 to 10 × 6
fonts: system
accent: "system"           # follows the user's macOS accent colour; no app accent of its own
---

# LaunchApp design

## 1. The look

A full-screen (or windowed, 72 % scale) launcher over the user's **blurred, dimmed wallpaper**: a
centred glass search capsule at the top, a calm grid of large app icons with white medium-weight labels
under soft shadows, folders as frosted rounded tiles showing a 3 × 3 preview, and page dots at the
bottom. Opening a folder dims the grid and floats a wide **Liquid Glass panel** with the folder's apps
and an editable title. Everything on the launcher surface is white ink over a dark, wallpaper-tinted
ground in either appearance, like Launchpad. Settings is the stock app-shell window.

Load-bearing ideas:

1. **Geometry lives in one place.** `GridMetrics` computes every rect for drawing *and* hit-testing,
   so they can't disagree. No layout literal belongs in a view.
2. **The wallpaper is the surface.** Blurred wallpaper + dim (default 25 %), or glass, or plain dark —
   the user's choice (`BackgroundStyle`).
3. **Glass for floating things**: search capsule, folder panel, dialogs, folder tiles. Lit from a
   known `screenFrame`, never a live `GeometryReader`.
4. **Performance is part of the look.** Tiles don't observe the model (`TileLook` + `.equatable()`);
   text fields stay out of scale animations.

## 2. Identity and references

- **Launchpad** (the classic macOS one): the grid, folders, wiggle-to-edit, page dots, ⌥ to edit.
- **LaunchOS**: settings breadth (grid presets, transitions, hidden/renamed apps, MCP control).
- LaunchApp keeps its own name, icon (`scripts/make-icon.swift`) and settings; it does not copy
  either app's assets or copy text. Family surfaces (About, Updates, What's New, Settings shell) come
  from app-shell.

## 3. Tokens

| Role | Value | Where |
|---|---|---|
| Grid geometry | search field 260 × 32 pt (top 34 pt or 4.5 % of height); grid side margin max(60, 10.5 % width), bottom max(70, 8.5 % height); compact (window) mode 22/18/28/46 pt | `GridMetrics` |
| Icon size | ~42 % of cell width, clamped 20–200 pt, × `iconScale` | `GridMetrics.iconSize` |
| Label | 13 pt default (`labelSize` setting), height = size × 1.35 | `GridMetrics`, `Settings.labelSize` |
| Grid presets | Classic 7 × 5, Compact 8 × 6, Dense 10 × 6, Spacious 6 × 4, Big Icons 5 × 3; folders 6 × 3 | `Preferences.swift` |
| Tile radius | icon side × 0.235 (glass tile × 0.86); folder panel 36; dialogs 26; window mode 28 | `LauncherView` |
| Ink | white at 0.55–0.85 alpha on the launcher surface; label shadow black 0.45 | `LauncherView` (literals) |
| Background dim | 0.25 default (`backgroundDim`) | `Preferences.swift` |
| Motion | `model.anim(d)` = spring(duration d ÷ `animationSpeed`, bounce 0.12) | `LauncherModel.anim` |
| Glass tint | follows System Settings → Liquid Glass (`glassFollowsSystem`) or the user's 0–1 value | `LauncherModel.glassTint` |
| Accent | system accent (`Color.accentColor`), e.g. the edit badge | — |

## 4. Typography

System font. Icon labels 13 pt medium (user-adjustable) with a small shadow for legibility on any
wallpaper; search 14 pt; folder title 30 pt semibold; dialogs `.callout`. Settings uses form text
styles.

## 5. Components

In `Sources/LaunchApp/Launcher/LauncherView.swift`:

- `IconTile` (+ `TileLook`) — icon, label, running dot, delete badge in edit mode (`DeleteBadge`,
  `Wiggle`); equatable for performance.
- `FolderIcon` — frosted rounded tile with a 3 × 3 preview of its apps.
- `FolderOverlay` + `FolderTitleField` — the open folder: dimmed grid behind, `LiquidGlassTile` panel.
- `SearchField` — glass capsule, magnifier, "Search" prompt, clear button.
- `PageDots`, `PageTransitionEffect` (slide, parallax, fade, zoom, cube, cards, none).
- `DialogView` — glass card for uninstall/confirm, destructive button role.
- `LiquidGlassTile`, `GlassLens`, `GlassGlint`, `GlassLight` — the glass implementation and its
  fallbacks (Reduce Transparency, "Liquid Glass" off).
- `BackgroundView` / `VisualEffectBackground` — wallpaper blur, glass or dark.
- Settings: `Sources/LaunchApp/Settings/SettingsView.swift` pages (General, Appearance, Activation,
  Apps & Layout) inside app-shell's `SettingsShell`, then Updates and About.

## 6. Layout and density

Centred grid filling `GridMetrics.gridRect`; icons centred in cells; labels one line. Density comes
from the grid preset and icon scale, not from spacing tweaks. Window mode (`displayMode = .window`) is
a 72 % rounded panel with tighter margins. Paged (default) or vertical scrolling.

## 7. Depth, materials, glass

Glass (`.glassEffect`) on the search capsule, folder panel, dialogs and folder tiles; system glass when
"follow system" is on, a custom gradient/rim fallback otherwise and with Reduce Transparency. Window
mode has a hairline white rim (0.18). Icons and dragged icons carry soft shadows (dragged: radius 10).

## 8. Motion

Springs through `model.anim(_:)`, scaled by the **Animation speed** setting (the app's one switch;
min factor 0.25). Open/close zoom, folder open/close, wiggle in edit mode, page transitions chosen by
the user (`pageTransition`, `none` available). Dock drag-out is a real drag session.

## 9. States

- Edit mode: icons wiggle and show delete badges (⌥ or long press).
- Search: grid filters live; ↵ opens the highlighted app, arrows move.
- Empty page / empty folder: n/a in this pass (not rendered).
- Uninstall: glass dialog with trash icon, explanation, destructive button.
- Long names: one-line labels truncate within the cell.

## 10. Do's and don'ts

- Do put every new rect in `GridMetrics` (drawing and hit-testing share it).
- Do keep tiles non-observing and equatable; measure with the bench (`LAUNCHAPP_BENCH`) when touching
  hot views.
- Do keep text fields out of scale animations; don't re-add live `GeometryReader` lighting.
- Don't let a debug run touch the real layout file except read-only snapshots; tests use
  `persists: false`.

**Allowed exceptions** (hub banned tells used on purpose):

- *`Color.white.opacity(…)` / black shadows in launcher views*: the launcher surface is always a dark,
  wallpaper-tinted ground in both appearances (as Launchpad), so white ink at fixed alphas is the
  design, not a light-mode bug. Settings uses semantic styles.
- *Fixed point sizes on the launcher* (labels, search, folder title): sized with the grid and the
  user's `labelSize`, not Dynamic Type.
- *Spring with a small bounce (0.12)* for open/close/folder motion: the Launchpad feel, scaled by the
  user's animation speed.

## 11. Render recipe

From `projects/launch-app` (debug runs read the **real** layout file; snapshots don't write it):

```bash
swift build
LAUNCHAPP_SNAPSHOT=<dir>/main.png .build/debug/LaunchApp                  # main grid
LAUNCHAPP_SNAPSHOT=<dir>/folder.png LAUNCHAPP_DEBUG=folder .build/debug/LaunchApp   # also: edit, search:<q>, page:<n>, settings:apps
LAUNCHAPP_SNAPSHOT=<dir> LAUNCHAPP_SNAPSHOT_SETTINGS=general .build/debug/LaunchApp --background
#   → settings-<pane>-{light,dark}.png; panes: general | updates | about
```

Glass and text fields render as **yellow boxes** offscreen; check those on a live debug build. The
grid snapshot shows the owner's real apps: don't commit or publish it.

## 12. Known gaps

- Settings snapshot shows the selected sidebar row as a solid black bar covering "General"; looks like
  an offscreen render artifact — verify on a live build.
- Launcher ink alphas (0.55/0.6/0.7/0.75/0.85) and radii (26/28/36) are literals; promote to named
  values next to `GridMetrics` when touching those views.
- Reduce Motion isn't checked directly; it relies on the user lowering Animation speed or picking the
  `none` transition.
- Empty page and empty folder states not reviewed in this pass.
