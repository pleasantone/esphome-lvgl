# CLAUDE.md

## What this is

A pure-YAML ESPHome configuration repo (no code, no build system of its own) that drives LVGL touchscreen
dashboards on cheap ESP32 display boards, backed by Home Assistant. Every file is ESPHome YAML consumed
through the `packages:` / `!include` mechanism.

## How main relates to upstream

main is **upstream/main plus the fork's own commits**. Sync with a plain merge of upstream/main; a rebuild
would need a force-push, which is Paul's call. After a sync, `git log main..upstream/main` is empty.

Keep files that upstream also has as close to upstream as possible, so merges stay clean: put fork-only
behaviour in separate files, and fork-only notes about a shared file here or in `.claude/rules/`. A few
shared files do carry fork changes; `git diff --stat --diff-filter=M upstream/main main` lists them.

## Commands

```bash
esphome config <top-level>.yaml     # validate + dump the fully-substituted config (fastest feedback loop)
esphome compile <top-level>.yaml    # compile firmware
esphome run <top-level>.yaml        # compile + upload (USB or OTA)
esphome run sdl-example.yaml        # run the UI on the host in an SDL window — no hardware needed
esphome logs <top-level>.yaml

tools/lint_configs.py [cfg ...]       # undefined ${var}s, missing glyphs, page_access includes (#70)
tools/compare_configs.py --base REF   # every config resolved at REF vs the tree; pages + line diff (#70)
tools/snapshot.py sdl-example.yaml    # a PNG per page, no hardware, no HA (#70)
tools/preview.py sdl-home.yaml tools/previews/outside-rain.json   # fork-only: a page with simulated values
tools/check_glyphs.py cfg ...         # MDI subset: used-but-missing (blank) and unused (#70)
tools/check_leaks.py <branch>         # fork-only: personal entities / files headed upstream
tools/check_entities.py home35.yaml   # fork-only: every subscribed entity exists in HA (via ssh)
tools/flash.sh home35.yaml --expect 'regex' ...   # fork-only: gated build + OTA + verify
```

**Flash with `tools/flash.sh`, not a hand-chained `esphome upload`.** It encodes the OTA lessons of
2026-09-21/22: every `--expect` regex must match the resolved config (the approved values), the lint must
pass, the upload log is fresh (a stale "OTA successful" was once reported as a flash), the device is found
by `.local` or by Home Assistant's ESPHome entry, and it ends by reading the device's own "compiled on"
and requiring it to equal the build's. `--dry-run` does all but the upload.

Only the top-level files in the repo root (`*-example.yaml`) are directly buildable; everything under
`devices/` and `layouts/` is a package fragment that fails on its own.

`esphome config` is the primary debugging tool here: because the layouts are built from anchors, merge keys
and parameterized includes, the resolved output is the only reliable way to see what a widget actually
becomes.

Non-SDL builds need a `secrets.yaml` next to the config with `wifi_ssid` and `wifi_password` (not in the
repo). `sdl-example.yaml` deliberately skips `common.yaml`, so it needs no secrets and no WiFi.

## Composition model

A top-level config is only a few lines — it names the device, picks a home page, merges three packages,
and opts into any features:

```yaml
esphome: { name: ..., friendly_name: ... }   # device_name/friendly_name live HERE, not in substitutions
substitutions: { home_page: lighting_1 }
packages:
  common: !include common.yaml               # WiFi, API, OTA, web_server, uptime + reset reason
  device: !include devices/<BOARD>.yaml      # pins, display, touchscreen, backlight, psram, framework
  layout: !include layouts/<WxH>.yaml        # fonts, theme, LVGL pages, and all HA sensors
                                             # (or a personal layout -- see below)
  idle: !include features/idle/idle.yaml     # optional behaviour, AFTER layout: -- see "Features"
```

**A layout's name is the canvas it was drawn for, not what every board gives it.** The Guition
`JC3248W535` is natively **320x480 portrait** (see `width=320, height=480` in ESPHome's
`mipi_spi/models/jc.py`) and this repo sets no rotation for it, so the `480x320` layouts are actually
driven at 320px wide on that board — about 298px usable inside the page and tile padding. Budget widths
against the real canvas, not the filename. Boards that need landscape set `lvgl: rotation:` in their
device file.

The axes are intentionally orthogonal: `devices/` files contain *only* hardware — pins, display,
touchscreen, backlight, and stable ids for them — and nothing UI-related or behavioural (Ryan's rule, from
upstream PR #50: device files stay project-agnostic); `layouts/` files contain nothing board-specific; and
behaviour a panel may or may not want lives in `features/`. Layouts are keyed by resolution (`320x240`, `480x320`, `800x480`), so
several boards share one layout. Adding a board means adding one file to `devices/` and nothing else.

`home_page` is a required substitution consumed by the `go_home` script in every layout; it is also what the
footer home button triggers.

### Personal vs example layouts

`layouts/<WxH>.yaml` is the **generic example**, kept close to upstream, with demo entities no real house
has. Every `*-example.yaml` builds one. **Personal entities go in a personal layout**, never there, or
anyone flashing an example gets a panel wired to entities they do not own.

| Personal layout | Built by | Notes |
|---|---|---|
| `480x320-home` | `home35.yaml`, `sdl-home.yaml`, `sdl-feed-*.yaml` | portrait, 320px wide in practice |
| `320x240-home` | `home28.yaml` | no PSRAM; most pages are symlinks into `480x320-home` |
| `480x320-bedside` | `bedside35.yaml`, `bedside48.yaml`, `sdl-bedside*.yaml`, `sdl-square*.yaml` | landscape and square, navigation rail; `panel.yaml` holds what they share, `sizes/` the canvas |

`bedside35.yaml` runs on home35's board under home35's name; `bedside48.yaml` is home48.
`bedside48-tune.yaml` and `gauge48.yaml` are temporary tuning builds for home48: flash `bedside48.yaml`
again afterwards. The generic layouts name their lighting pages `lighting_1`/`_2`/`_3`; the personal ones
use `lighting_main`, `lighting_second`, `lighting_ground` and `lighting_outside`.

**Before offering anything upstream, run `tools/check_leaks.py <branch>`** and report what it printed. It
flags personal entities and fork-only files: those matching its name patterns, and any whose first lines
say "Fork-only". Start every new fork-only file with that marker. `tools/preview.py` is generic and could be
offered; the scenarios in `tools/previews/` are personal.

## Checks

The tools in `tools/` are the checks; run them rather than re-deriving them.
A Stop hook (`.claude/settings.json`) runs `lint_configs.py` when files changed since the last pass.

- `lint_configs.py` catches what builds fine and then misbehaves: an undefined `${var}` (the tile
  subscribes to the literal string), an icon missing from the subset (it renders blank), and a page without
  its `page_access.yaml` include.
- `check_entities.py home35.yaml` catches an `entity_id` that no longer exists in Home Assistant. It
  reports absent AMS slots separately, since those are expected.
- **`esphome config` does not compile lambdas.** After changing C++, run `esphome compile` before calling it
  working.
- Resolved configs are huge: `esphome config home35.yaml > /tmp/cfg.txt`, then search the file.
- **Never `git add -A` on a branch cut from upstream.** Upstream has no `.gitignore`, so it would stage
  `.esphome/` and `secrets.yaml`, with the Wi-Fi password and API key. Add paths explicitly.

## Boot rules

- Go home from `on_boot` at priority -100, never from `splash`'s `on_load`.
- Write every `on_boot` as a list. Packages merge dict forms into one automation, which can silently drop
  the layout's `go_home`. The reasons are in `.claude/rules/layouts.md`.

## Per-device overrides from a top-level config

Because packages are merged, a top-level or device file can reach into the layout with `!extend`:

```yaml
lvgl:
  pages:
    - id: !extend bedroom
      skip: true          # hide a page on this device only
```

`display:` and `touchscreen:` in every device file carry `id: main_display` / `id: main_touchscreen` for the
same reason — so rotation or transforms can be extended from above.

## Conventions worth preserving

- `common.yaml` pins `esphome: min_version:`; bump it when a config starts depending on newer components.
- Rotation for an LVGL device goes in a device-level `lvgl: rotation:` block, never `display: rotation:` —
  ESPHome rejects the latter outright when LVGL drives the display. `devices/ESP32-2432S028R.yaml` uses the
  same device-level `lvgl:` override pattern for `buffer_size`.
- Displays use `update_interval: never` and `auto_clear_enabled: false` — LVGL drives the refresh.
- Device sections are written as lists (`display:` `- id: ...`) rather than a mix of mapping/list forms.
- Touch-calibration `on_touch:` lambdas are left commented out in each device file; uncomment to log raw
  coordinates when adding or fixing a board.
- The README carries a dated changelog; note breaking changes there when altering the package contract.
- **Measure text, do not estimate it** — PIL against the cached font in `.esphome/font/` gives the width
  and the line height. It is how the AMS columns were sized and how the Outside page's verdict strings,
  block heights and font sizes were chosen. Guessing costs a flash cycle to find out.
- **A hidden widget must not be able to mean two things.** If a block hides when a value is absent and also
  when the value is benign, the panel is lying on one of those days. Either show a statement of the benign
  case, or keep the block and say what is missing.

## Detailed notes

These load when you read a matching file with the file tools. Read the one you need directly if you are
working through the shell.

| `.claude/rules/` | Covers |
|---|---|
| `layouts.md` | layout anatomy, widget and sensor pairing, package order, boot, icon subset |
| `widgets.md` | buttons, confirm dialog, status tiles, steppers, light detail page |
| `printers.md` | AMS tiles, Bambu entity names, spool weights |
| `feeds.md` | chip strip, printer cards and alert takeover from Home Assistant's feeds |
| `outside.md` | the Outside page's layout budget and dry/wet logic |
| `features.md` | idle, ceiling, sleep clock, diagnostics, BLE proxy, panel control |
| `sdl-testing.md` | snapshots, previews and scripted touches on the host |
| `home28.md` | the ILI9342 board and its memory limits |
| `fleet.md` | one image on several panels, page visibility |
| `home-assistant.md` | helpers, scenes and scripts that live only in Home Assistant |
