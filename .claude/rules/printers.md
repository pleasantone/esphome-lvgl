---
paths:
  - "layouts/widgets/printers/**"
  - "layouts/**/printers*.yaml"
  - "layouts/*/widgets/printers/**"
---

# Printer tiles

**Which page uses what.** `home35` and the bedside panels draw printers from Home Assistant's feed
(see `feeds.md`), not from these tiles. `home28` and the generic layouts use the tiles, and list only
the units they need. No page currently uses the twelve-slot `tile.yaml`; the README documents it as an
option.

These tiles do not follow the simple widget/sensors pairing in `layouts.md`; they are split three ways so that the number
of AMS units is a composition choice rather than a fork of the whole tile:

- `sensors_core.yaml` — status / remaining time / end time / progress. One per printer.
- `ams_row.sensors.yaml` (4 trays) and `ams_row_single.sensors.yaml` (1 tray) — one per **AMS unit**,
  selected by `ams_id`, which is the unit number as it appears in the entity_id (`1`, `2`, and `128` for an
  AMS HT). Include one package per unit.
- `ams_row_humidity.sensors.yaml` — every AMS reports humidity, so pair it with every unit.
- `ams_row_drying.sensors.yaml` — **only** for units that have drying hardware. It has no widget of its own;
  it recolours that unit's humidity value amber while drying. Capability belongs to the AMS, not the
  printer, so if a unit is moved to another machine this package moves with it under the new
  `entity_id_prefix`. A unit that cannot dry omits the package and subscribes to nothing that does not
  exist — the H2C's three units all dry, the X1C's AMS has no `_drying` entity at all.
- `ams_row.yaml` (4 pills) / `ams_row_single.yaml` (1 pill) — the **full-width row** for one unit, plus
  `tile_status.yaml` (status / remaining / end) and `tile_progress.yaml` (the bar).

**The tile body is a per-printer choice.** `tile.yaml` is the stacked format: the name
label, all twelve AMS rows, status and progress, paired with `printer.sensors.yaml` (`sensors_core.yaml` plus
twelve `ams_unit.sensors.yaml`).
`tile_combined.yaml` is upstream's original shape — the printer name and one unit's four pills share a
single line — and costs one line less. It is paired with `printer_combined.sensors.yaml`, which subscribes
to the core sensors and AMS 1's trays only.

Two things follow from sharing the line, and both are why this is a choice rather than a default:

- **It cannot reveal itself.** The stacked rows are shown by their humidity sensor; hiding a combined line
  would take the printer name with it, so the line is statically visible. That suits a machine whose one
  AMS is always there and nothing else.
- **It is single-AMS, permanently.** A unit added to a combined printer will not appear — the adaptive
  slots are exactly what was traded for the line. Move that printer back to `tile.yaml` +
  `printer.sensors.yaml` if it grows a second unit.

The two halves are enforced against each other the usual way: `tile_combined.yaml` has no
`${uid}_ams_1_humidity_lbl` or `${uid}_ams_1_heater_icon`, so pairing it with the stacked
`printer.sensors.yaml` fails at config time on the ids it cannot find.

The four tray pills live in `ams_tray_strip.yaml`, shared by `ams_row.yaml` and `tile_combined.yaml`, so
pill geometry is written once.

Two ESPHome mechanics make that nesting work, both verified on the pinned 2026.9.0:

- **An include inherits the vars of the file that included it.** A nested `!include` needs no
  `vars: { uid: "${uid}" }` pass-through — `uid`, `entity_id_prefix` and the `ams_*` sizing numbers reach
  the leaf files on their own. Anchors still do not cross a file boundary, which is why the layout passes
  `*ams_row_vars` and `*printer_bar_vars` as vars once per tile with `<<: [*a, *b]`.
- **The include filename is substituted too**, so `!include ams_row${variant}.sensors.yaml` picks the
  4-tray or 1-tray file from a var instead of forking the call site.

`tile.yaml` does not enumerate the units a printer actually has. **It carries all
twelve slots** — AMS `1`–`4` and AMS HT `128`/`129` — and every row is included (in `printers/tile.yaml`)
with `hidden: true` as a sibling key of the merge. `ams_row_humidity.sensors.yaml` calls `lvgl.widget.show` on
`${uid}_ams_${ams_id}_row` when a reading arrives, so **a unit reveals its own row**: every AMS reports
humidity, a slot whose entities do not exist never sends anything and stays hidden, and an AMS moved
between printers appears on the new one without a reflash. Rows never hide again — a unit that goes away
leaves its row until the panel restarts. This costs about 9.6KB of RAM and 45KB of flash over
enumerating only the real units, which a board without PSRAM cannot afford.

Hiding a *row* is fine; the alignment caveat below is about hiding a column *within* a row.

Drying is subscribed for every slot for the same reason: a unit with no heater has no `_drying` entity, so
its heater icon stays blank on its own rather than because a package was left out. The capability is
discovered, not declared.

`layouts/800x480.yaml` is upstream's six demo printers, recomposed onto the current widgets. It enumerates
rather than using the self-revealing slots, which is the right call on a 480x800 canvas showing two printers
side by side. Upstream branches
keep the enumerated form too: the row `id` and the `lvgl.widget.show` are harmless where rows are always
visible, and only the layout's `hidden: true` opts into the adaptive behaviour.

Every tray id is `${uid}_ams_${ams_id}_tray_N_*`, so a unit is identified purely by `uid` + `ams_id`.

Nothing in an AMS row is ever hidden and every column has a fixed width: hiding a child removes it from
the flex row and shifts the pill columns out of alignment.

Right-justification is done by giving each column its own container with `flex_align_main: END`.
**Do not use `text_align` for this** — it is a valid property but was observed not to take effect here,
which is what left a wide gap between the humidity value and its glyph. The unit title is the exception:
its column uses `flex_align_main: START` so the titles line up on the left.

The humidity column holds three labels — heater icon, value, `water-percent` glyph — packed right. The
heater label starts empty and is written **only** by `ams_row_drying.sensors.yaml`, which is what gives it
three states without a "has a heater" var: blank when that package is absent, grey `0x9AA0AE` when the unit
has drying hardware but is idle, amber `0xFFAF00` while it dries. An empty label is zero-width, so a row
with no heater still lines its value up with the rows that have one.

Unit titles are the bare `1` / `2` / `HT`, not `AMS 1`. Spelling them out costs 38px on `480x320` — enough
to force `ams_tray_padding` down to 3 and the pill strip to 169 to buy it back, leaving 2px of slack in the
row. It is not worth it: the titles sit beside pills that already read as one unit's row. `ams_tray_padding`
is doing double duty as the gap between pills *and* between the three column groups, so trading it away
costs four times over. The pills cannot fund anything either — `100%` is 39px inside a 40px pill.

Row alignment across AMS units relies on `ams_strip_width` — a fixed-width pill strip (`4 * ams_tray_width
+ 3 * ams_tray_padding`) with its pills left-aligned inside. That is what makes a 1-pill AMS HT row sit
under pill 1 of the rows above rather than drifting to the right edge.

Humidity is clamped to 99 so its column only ever has to fit two digits.

`ams_label_width` / `ams_hum_width` must fit the rendered text or LVGL wraps it to two lines and doubles
the row height. Measure rather than guess, e.g. with PIL against the cached font in `.esphome/font/` —
`"HT"` is 21px and `"100%"` 39px at `roboto_sm` 16px.

The MDI font is **subset to exactly the characters in `layouts/fonts/glyphs.yaml`**, which does not include
a space. Blanking an `mdi_*` label with `text: " "` therefore renders a missing-glyph box, not blank space;
use `text: ""`. Look codepoints up rather than recalling them — the `post` table of the cached MDI TTF maps
glyph names to codepoints (`water-percent` is `U+F058E`; `U+F058C` is plain `water`).

## Bambu entity naming

The integration namespaces trays by unit: `sensor.<prefix>_ams_<n>_tray_<m>`, **not** `_ams_tray_<m>`.
`remaining_time` is a float in **hours** (`"1.5"`), and `end_time` is an ISO timestamp in **UTC** — so the
tile derives the displayed end time from `ha_time.now() + remaining_time` instead of reading `end_time`'s
hour field, which would be wrong by the local UTC offset. A tray with no RFID reports `remain: -1`.

## Spool weights from Bambuddy (fork-only)

On `home28` a tray pill shows **grams left**, not `NN%`: Bambuddy's weight when Bambuddy
has a spool assigned to the slot, else the RFID `remain` as grams of a 1 kg spool (`74` → `740`), else
`--`. Bare numbers, so a row never mixes units; `1000` is 36px in the 40px pill (28 of 31 on home28).

The data comes from Home Assistant's `/config/packages/bambuddy.yaml`, not from the panel: one `rest:`
poll of `/api/v1/inventory/assignments` every 180s gives `sensor.bambuddy_{x1c,h2c}_ams_N_tray_M`,
`unavailable` for an unassigned slot (NaN on the panel). The API key is in HA's secrets, never on a
panel. Bambuddy numbers units and trays from 0; the HT is 128 in both.

The panel half is `layouts/480x320-home/widgets/printers/` (`tray_weight.h`, `tray_weight.sensors.yaml`
and wrappers named after the shared files they pair with). It does not touch the shared tray sensors:
it `!extend`s each `${uid}_ams_N_tray_M_remain` text_sensor, and ESPHome merges the extension's
`on_value` into the same `then:` list *after* the shared `NN%` update, so its text is the one left on
the label. Both the weight sensor and the extended RFID sensor call the same `tray_weight::text()`, so
the order the two arrive in does not matter. Checked in SDL by publishing both sources at boot.
