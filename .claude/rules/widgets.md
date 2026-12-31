---
paths:
  - "layouts/widgets/buttons/**"
  - "layouts/widgets/status/**"
  - "layouts/widgets/stepper/**"
  - "layouts/widgets/detail/**"
---

# Buttons, status tiles, steppers and the light detail page

**An on tile is distinguished by its glyph, not by a colour or an edge**, because every tile passes a real
`icon_on` / `icon_off` pair. A gold left edge was tried and removed (tag `gold-edge`): it cost 4px of content
width in every state, since `lv_obj_get_style_space_left()` adds `border_width` whenever `border_side`
includes `LEFT`, painted or not -- and gold on white is 1.40:1, far under the 3:1 floor for a non-text
indicator. If a same-glyph tile ever appears, give it an `icon_off` before reaching for colour.

The button tree specializes by shape and then by function: `buttons/{icon,text,icon_text}_buttons/` provide
generic `stateless.yaml` / `stateful.yaml` bases, and subdirectories (`light_buttons/`,
`light_group_buttons/`, `volume_buttons/`, `cover_buttons/`) wrap a base via `<<: !include ../stateful.yaml`
and bind the Home Assistant action. Prefer extending this chain over writing a new standalone widget.

`light_buttons/themed.yaml` is the light button with `icon_on` / `icon_off` as vars;
`light_buttons/widget.yaml` is that same file pinned to the lightbulb pair, so the original
five-var contract still holds. Pass the icons only where a tile wants to match what Home Assistant
shows for the entity.

`cover_buttons/` is driven by a `text_sensor`, not a `binary_sensor`: ESPHome's `homeassistant`
binary_sensor maps only the literal `"on"` to true, so a cover's `open` would read as false. It
actuates on `on_long_press` alone — a stray touch on a wall panel must not move a garage door.

`toggle_buttons/` is the domain-agnostic pair: `widget.yaml` takes a `domain` var and fires
`${domain}.toggle`, which covers a `switch`, a `fan` with no speed control, and an on/off-only
`light` without a file for each. Its `sensors.yaml` is a one-line wrapper around the shared
`icon_text_buttons/stateful_sensors.yaml`, since an on/off entity needs nothing extra.

`toggle_buttons/confirm_off.yaml` is that tile with a guard: turning the entity **off** opens a
confirm dialog, turning it back on is immediate. Only the destructive direction asks, which is why
it reads the tile's own `${uid}_widget_sensor` in the click handler rather than sending a blind
`toggle`. It is what the printer plugs use — a stray touch on a wall panel must not cut power to a
running print.

The dialog lives in the layout under `lvgl: msgboxes:` rather than in a widget file, because
`msgboxes:` is a top-level LVGL key. One `confirm_box` serves every guarded tile, on the
`detail_light` pattern: the tile stashes the entity in the `confirm_entity` global and writes the
question into the `confirm_body` label, then shows the box. The OK button calls
`homeassistant.turn_off`, which is domain-agnostic, so it acts on whatever `confirm_entity` holds.
`close_button: false` makes a tap anywhere outside the box cancel, so there are two ways out and one
way through. The footer buttons carry an explicit `width: 46%` / `height: 64`: a msgbox footer button
defaults to roughly text-plus-padding, which is about half a fingertip on a 320px wall panel. They
set `radius` to their own height the way the AMS tray pills do — LVGL clamps radius to half the
shorter side, so any value at or above half gives a full pill. Cancel sets no colour or font at all
and inherits the theme (`0x5A6173`, `roboto_md`); only the destructive button is recoloured, to
`0xFF3B30`, the red `status/alarm/` already uses for a triggered alarm. Reach for a colour the
palette already has rather than introducing one. `lvgl.widget.show` / `hide` on a msgbox id resolves to its full-screen outer overlay
(`widget.outer or widget` in `lvgl/automation.py`), which is what dims the page behind it.

`widgets/status/` holds tiles that report without controlling. They plug in under `obj:` rather than
`button:`, which the theme renders darker (`0x42495A` vs `0x5A6173`) so they read as not pressable.
`status/binary/` reuses the buttons' `stateful_sensors.yaml` and takes `icon_on` / `icon_off` /
`color_on`; `status/value/` shows a rounded numeric sensor plus a `unit` suffix; `status/alarm/` maps
an `alarm_control_panel` state string to a label and recolours its shield.

`status/threshold/` is `status/binary/`'s tree driven by a numeric sensor instead of an on/off
entity: above `threshold` is on, at or below it is off, and NAN (an unavailable entity) keeps the
unknown glyph rather than reading as off. It exists because **a smart plug's `switch` state answers
the wrong question** — `switch.clothes_dryer` is on whenever the outlet is live, so the Dryer tile
was lit while the dryer sat idle drawing 1.1W. The tile now reads `sensor.clothes_dryer_power`
against 5W.

That 5W is `end_appliance_power` in the Blackshome appliance-notifications blueprint behind
`automation.clothes_dryer`, which is what fires the "finished" notification, so tile and message
agree. Both power setpoints there are blueprint **defaults** and appear nowhere in the automation's
own config — the only value it overrides is `running_dead_zone: 10`, which is ten *minutes* of
start-up grace, not a wattage. Read the blueprint's inputs, not just the automation, before matching
a threshold to it.

## Stepper tiles (`widgets/stepper/`)

`[-] value [+]` on an `obj` tile; `stepper/climate/` sets a thermostat's single target, `stepper/number/`
a `number` / `input_number`. Taps move a `${uid}_pending` global and restart a `${uid}_nudge` script that
sends one call 1s after the last tap, then takes HA's value back 3s later (in case it clamped or refused).
While the script runs, inbound HA updates are ignored so the display doesn't jump back. Range comes from
the entity's attributes; climate's `step` is a var, since thermostats rarely report one. `off` and
`heat_cool` have no single target: the tile shows `--` and the buttons do nothing.

The tile is a flex row: the name column `flex_grow`s into what the buttons leave, and the name label is
`long_mode: DOT` with `max_height: 50%` — DOT only truncates when the height is bounded; with
`SIZE_CONTENT` it wraps under the buttons instead. Sizes per canvas are in `vars/stepper.yaml` (buttons
40/52/80, value 52/60/88 for 240/320/480px), checked with SDL snapshots against "21.5°", "100%" and a
"Thermostat" name. The personal layout's Climate page drives `climate.upstairs`.

## The shared light detail page

Long-pressing a dimmable light opens `detail_light` — one `skip: true` page shared by all 13 of them,
not a page each. The long-press handler in `light_buttons/dimmable.yaml` stashes the entity, the title
and `get_current_page()` in globals, seeds the slider from that light's own `${uid}_brightness` sensor,
then shows the page. Back calls `main_lvgl->show_page(id(detail_origin), ...)`, because
`lvgl.page.show` takes a `cv.use_id` and cannot be templated.

Three things here are load-bearing and easy to get wrong:

- **`on_change` / `on_release`, never `on_value`.** `on_value` is wired to `VALUE_CHANGED` *and*
  ESPHome's private `UPDATE_EVENT`, which `lvgl.*.update` fires — so a slider on `on_value` would
  echo every state HA pushed back to it. `on_change` and `on_release` see only real user input
  (`lvgl/schemas.py`, `TRIGGER_EVENT_MAP`).
- **`attribute: brightness` publishes NAN while a light is off**, because HA sends the string
  `"None"` and the sensor logs a warning and publishes NaN. Every inbound lambda guards with
  `std::isnan(x)`; without it the NaN reaches `lv_slider_set_value(int32_t)` as undefined behaviour.
  The warnings at boot are expected and harmless.
- **`dimmable.yaml` drops `brightness_pct` from its short click.** `themed.yaml` still sends
  `'100'` on toggle, which would undo the slider on the next tap. Lights restore their own last
  brightness without it.

RGB lights get `detail_rgb` instead, via `light_buttons/rgb.yaml`: the same brightness slider plus a
hue arc, a saturation arc and a roller of curated WLED effects. **An `arc` defaults to
`adjustable: false`**, which renders it with no knob and no touch response — set it explicitly or the
page looks right and does nothing. Colour and effect are write-only here: HA reports `hs_color` as a
list and `effect` as a name, and a `homeassistant` sensor can feed back neither.

`homeassistant.action` `data:` values are templatable (`cv.templatable` in `api/__init__.py`), which
is what lets one page drive any light via `entity_id: !lambda return id(detail_entity);`. Values are
sent as strings, so scalars like `brightness_pct` work but a list-valued key such as `hs_color` does
not — that needs `data_template:` with `variables:`, which HA renders into a real list, as the hue/sat
arcs do with `hs_color: "{{ [hue | int, sat | int] }}"`.

The `roboto_*` fonts set no `glyphs:`, so they carry ESPHome's `GF_Latin_Kernel` default — `°` is in
it, unlike the MDI subset. Only `mdi_*` is restricted to `glyphs.yaml`.
