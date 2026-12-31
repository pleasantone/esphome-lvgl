---
paths:
  - "layouts/*/pages/outside.yaml"
---

# The Outside page (fork-only)

Written for `480x320-home`. The bedside layout has its own `outside.yaml` with sizes from
`layouts/480x320-bedside.yaml`, so the pixel budgets below do not apply there.

`layouts/480x320-home/pages/outside.yaml` is a glance page: time, the walk verdict, daylight, temperature,
the three air indexes, and a rain strip. It is on `home35` between Climate and Lighting Main. Its data
comes from two Home Assistant packages this repo does not contain — `/config/packages/panel_outside.yaml`
(rain, sun, pollen, the walk verdict, today's high/low) and `/config/packages/air_quality.yaml` (Google
Air Quality PM10, and a local dust-conditions model). Renaming a sensor there silently blanks a label
here; `tools/check_entities.py` is what catches it.

**A page file is a package, so it can carry its own `sensor:` and `text_sensor:` blocks.** The widget /
sensors pairing exists only because a fragment merged into `lvgl:` cannot contribute sensors — a page
file is not such a fragment. A bespoke page with ~20 subscriptions is clearer with its wiring inline than
split across a widget pair that nothing else will ever reuse.

What is load-bearing, and all of it was found by rendering rather than by reasoning:

- **The page hides the header** (`on_load`/`on_unload` on `titlebar`) and overrides `pad_top: 0`, since the
  shared page vars reserve 50px for a header this page does not draw. A sibling key beats a merge key.
  Safe alongside `features/sleep_clock/`, which hides the same widget: LVGL fires the outgoing screen's
  `SCREEN_UNLOAD_START` before the incoming screen's `SCREEN_LOAD_START` (`lv_display.c`), and ESPHome maps
  `on_unload`/`on_load` to exactly those, so the clock's hide always lands after this page's show.
- **The theme styles `obj:`, which does not reach a screen.** A page therefore keeps LVGL's near-white
  default. Every other page hides that behind the titlebar; this one showed it as a white band the moment
  `pad_top` was non-zero. The page sets its own `bg_color`.
- **A scrollbar means content overflows its box**, not that someone asked for scrolling. A 48px font has a
  ~56px line height, and a marker nudged 3px past the bottom edge to centre it on a bar is still 3px of
  overflow. Every block sets `scrollable: false`, but that only hides the symptom — fix the height too.
- **Exactly one of the rain strip and the dry line is visible, always.** A hidden strip must mean "dry",
  never "the forecast failed and nobody noticed". The dry line starts visible saying nothing is known, and
  the parser checks the string arrived at all before believing twelve zeroes — an unavailable entity
  publishes an empty string, which parses to a perfectly good dry forecast.
- **The walk verdict is a 300px contract.** Every branch of the verdict is measured against `roboto_lg` and
  must fit; the longest is `Rain in 115 min — go now` at 273px. Where a string might still overflow, put
  the actionable half first, because `long_mode: DOT` keeps the front. Do not reach for a scrolling label:
  moving text never settles, and this page is meant to be absorbed in a glance.
- **`long_mode: DOT` only truncates when the height is bounded.** With `SIZE_CONTENT` it wraps instead, and
  the verdict's second line lands on top of the narrative. Both labels carry an explicit `height:`.
- **Three lines beside the temperature sit in their own flex column on `SPACE_EVENLY`**, not pinned to
  TOP/MID/BOTTOM. Pinning left them touching, and their spacing then depended on the block height rather
  than on anything settable.
- `roboto_temp` (56) and `roboto_clock` (40) are declared in the page file, because the layout's ladder
  jumps 32 → 48 and `widgets/detail/light_page.yaml` also draws at `roboto_xxl` and has no reason to grow.

The block heights are a budget, not decoration: usable height is 480 − 50 for the footer = 430, and the
wet-day stack is 424 of it. Changing one height means finding the pixels somewhere else. `tools/snapshot.py`
renders what the YAML says, which for an HA-driven page is a screen full of `--`; `tools/preview.py` injects
simulated values from a scenario in `tools/previews/` and is how the wet case was checked. It edits a COPY
and restores the page in a `finally` — verify with md5 either side, because the file it edits is one that
gets flashed.
