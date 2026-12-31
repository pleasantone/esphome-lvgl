---
paths:
  - "common.yaml"
  - "layouts/*-home/**"
  - "layouts/*-bedside/**"
---

# Home Assistant coupling

Buttons call HA via `homeassistant.action:` (the modern name for services), which requires "Allow the device
to perform Home Assistant actions" to be enabled for the ESPHome device in HA. State flows the other way
through `platform: homeassistant` sensors in the `*sensors.yaml` files.
The API is encryption-only (`api: encryption:` in `common.yaml`, key from `secrets.yaml`), and `ota:`
carries a bare `encryption:` block that inherits that same key, so plaintext OTA is refused. The clock comes from
`time: platform: homeassistant`, and `common.yaml` captures the HA IP into the `homeassistant_ip` global on
API connect. The `entity_id`s throughout `layouts/` are the author's own (lights, TVs, Bambu printers)
and are meant to be edited.

The four lighting pages (`lighting_main`, `lighting_second`, `lighting_ground`, `lighting_outside`,
in that order) lean on helpers that live only in Home Assistant, not in this repo — the `light` group
helpers `main_floor_lights` / `second_floor_lights` / `outside_lights`, and a `switch_as_x` turning
`switch.porch_light` into `light.back_yard_light`. The group buttons are stateful, so they need a real
entity to read; targeting `floor_id:` in the action would toggle but never light up. Front Porch sits in
Home Assistant's Main Floor area and is shown on the Outside page anyway — a display choice, not an area
change.

The Living Room page's Movie Time button fires `scene.movie_time`, which lives only in Home Assistant.
Deleting or renaming that scene there silently breaks the button — `homeassistant.action` has nothing to
validate against at build time.

The Second Floor page's Good Night button (home35's home page) runs `script.good_night`, also HA-only.
It works out its targets at run time from **areas assigned to a floor**, so floorless areas (printers,
SpoolBuddy, the car) are never touched: it pauses any media player there that is playing, powers off
those labelled `good_night_power_off` (LG TV, Apple TV, Denon receiver), and turns off every light not
labelled `not_room_lighting` (panel backlights). home35 sits in the Bedroom area, which is why its
backlight carries that label. Change what it does with labels and areas in HA, not by editing the script.

Brightness crosses this boundary in two units. **Author in percent everywhere; raw 0-255 only where
Home Assistant forces it**, which is scene storage — a scene holds attributes, and there is no
`brightness_pct` attribute for it to hold, so `scene.movie_time` keeps `brightness: 38`. Automations
gate on `sensor.living_room_chandelier_brightness`, a template sensor exposing percent, rather than on
the raw `brightness` attribute, so a threshold and an action can no longer disagree about the unit.
The panel's own raw-to-percent conversion lives only in `light_buttons/dimmable.yaml` and its sensors.

Upstream's `bedroom` page is dropped from the personal layouts — its lights are already on the Second Floor
page and none of its media entities exist in this house. The personal `living_room` is rebuilt around the
real lights, the Movie Time button and a temperature tile. `widgets/bedroom_tv.sensor.yaml` and
`widgets/living_room_tv.sensor.yaml` stay for the generic pages that include them.

`light.living_room_chandelier` appears on both the Main Floor and Living Room pages, with its own `uid`
on each. That is deliberate, and it is why widget ids derive from `uid` rather than from `entity_id`.
