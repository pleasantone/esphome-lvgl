---
paths:
  - "features/**"
---

# Features

A feature is an opt-in package: behaviour a panel may or may not want, kept out of `devices/` (hardware
only) and `layouts/` (pages only). Each one lists what it needs from the other two in its header — stable
ids like `backlight`, `main_touchscreen`, `main_lvgl`, `go_home`, `home_btn` — and **must be listed after
`layout:`**, so any page it brings appends after `splash`. The generic examples carry the opt-in lines
commented out; `home35.yaml` and `sdl-home.yaml` use them.

**Settings are Home Assistant controls with YAML defaults** (upstream #53: Ryan wants HA control *and* the
YAML way kept). Every tunable is a template `number` / `switch` / `select` with `restore_value`, whose
`initial_value` is a substitution the feature defaults and a top-level config can override. So a config
sets a panel's starting point, and HA changes a running one without a reflash.

## `features/idle/`: dim, go home, sleep, wake

`idle.yaml` is the base. After **Dim after** minutes it dims to **Dim level** % of the ceiling, after **Go
home after** it runs the layout's `go_home`, after **Sleep after** it sleeps; `0` means never
(`idle_ms()` in `idle.h` maps it to a threshold the inactivity time cannot pass — `on_idle` timeouts are
templatable). A touch wakes the backlight to the ceiling via `!extend main_touchscreen` → `on_touch`.

What is load-bearing:

- The dim leaves the screen **fully touch-live**. That is why the layout still dismisses `confirm_box` at a
  fixed 5 minutes: a forgotten dialog would otherwise leave a live Turn Off under the next finger.
- The sleep is safe to wake, because `resume_on_input` defaults true (`lvgl/__init__.py`), so the tap that
  wakes a dark screen is swallowed and never actuates what it landed on.
- **`display_sleep` waits for the finger to lift before `lvgl.pause`.** `resume_on_input` wakes on a
  *release* (`LVTouchListener::release()` → `maybe_wakeup()`), so a pause under a held finger — the Home
  hold, below — would undo itself on lift, and the next tap would land on a live screen.
- **Go home is skipped while paused**, so it can share a timeout with the sleep without a page change
  racing `lvgl.pause` — the old "go home at 20, sleep at 30" spacing was that race's only guard, and the
  timeouts are now user-set. It is also skipped while `idle_hold_page` is set.
- **The dim only ever lowers the backlight.** A sleep clock put up by hand sits below the dim level; the
  timers keep counting from the hold, and without this the clock would be dimmed *up*.

**Sleeping** — the timer, holding the footer's Home button for 1.5s, and the **Sleep now** HA button — all
run `sleep_now`. It offers the sleep to `sleep_handler` first, a `std::function` global another feature
may register; if none does, or it declines, the panel goes dark. That is how the sleep clock takes over
without `idle` knowing it exists. Home's own `on_press` still goes home at touch-down, so a hold means go
home, then sleep. The hold is attached in C++ from `on_boot`, not in `footer/widget.yaml`, because the
footer is shared by every layout whether or not it idles. **Sleep last event** records each sleep and
touch-wake with its time ("clock (idle) 02:13", "dark (HA) 23:40"); it reads `unknown` after a reboot,
which is itself the tell.

## The ceiling: `sun.yaml` and `ambient_light.yaml`

Both set `active_brightness` (the ceiling everything dims relative to) and `ambient_night` in three bands,
day 100 / dusk 60 / night 35 %, re-applying only on a change of band. `sun.yaml` bands `sun.sun`'s
elevation at ±6° and needs HA's sun integration; its `isnan` guard matters, because an unavailable sensor
publishes NAN, and NAN compared lands you in the night band at noon. `ambient_light.yaml` is for a board
with a light sensor: it `!extend`s a sensor the device file must name `ambient_light`, in lux. The Guition
has none, so home35 uses `sun.yaml`; the CYD has an LDR on GPIO34 but its device file does not expose it
yet, so **`ambient_light.yaml` has only ever been validated, never run.** Without either, the ceiling
stays 100% and nothing is ever night.

## `features/sleep_clock/`

With the **Sleep clock** switch on, `sleep_handler` puts a dim clock up instead of going dark — from the
timer, the Home hold or Sleep now alike. It brings its own `skip: true` page, sets `idle_hold_page` while
showing so go-home leaves it alone, and hides the header and footer (`titlebar` / `navbar` on
`top_layer`). A touch returns to the page it replaced, calling `lv_indev_wait_release()` so the release
lands on nothing. **Sleep clock brightness** (1–100 % of the ceiling) applies live while showing. Card and
digit sizes are substitutions defaulting to a 320px canvas.

`flip_clock.h` animates the cards and **finds a card's parts by child index**, so `card.yaml`'s child order
is a contract. The cards carry a 1px white `outline`, not a `border`: a border insets the content box,
moving the halves relative to the full-height face inside them and splitting the digit a pixel off the
hinge; an outline draws outside and changes nothing, but needs a pixel of room, since a parent clips its
children's outlines — hence `pad_all: 1` on the pair objs.

**Night colours** (At night / Always / Never) turns the whole face red — digits, card tint, outline, date
and AM/PM — or the outline and date would be the bluest, brightest things left. "At night" reads
`ambient_night`, so it follows whichever ceiling feature is in use, and never fires without one. The
palette is restyled only on a change (`sleep_clock_red`), because restyling invalidates the whole face.
Night ink is 4.1:1 on its card; outline 4.5:1 and date 3.4:1 on black. Brightness matters more than
colour: IPS black leaks backlight, so the 10% slider does most of the work.

**24-hour time** is a separate switch in `layouts/widgets/header/sensors.yaml`, so every layout exposes it;
it drives the header clock, the sleep clock and the printer end times (the tiles on their next
remaining-time update).

**Never render a transformed object at scale 0.** In LVGL 9.5, `lv_obj_refr()` creates a layer for any
object with a transform, and `lv_draw_layer()` returns early for `scale <= 0` *without* queueing the
blend task that frees it. So every frame drawing a visible obj at scale 0 leaks one layer (~24KB).
`flip::scale_cb` now hides a flap at 0.
LVGL fixed it in 9.6.0 (commit `3fff79153`, "skip obj refr for zero scaled") and did not backport it
to 9.5; reported to ESPHome as esphome/esphome#19439. Once ESPHome pins LVGL 9.6 or later, the hiding is
no longer needed, though it does no harm.

## `features/diagnostics/` and what stays in `common.yaml`

**Uptime** and **Reset Reason** are always on, in `common.yaml`: the evidence for an unexplained restart
can only be caught at the boot that follows it, which is exactly when an opt-in would not have been on —
the panel rebooted twice before these existed, and why was lost. The memory sensors are opt-in:
`memory.yaml` (Heap Free / Min Free / Largest Block, Loop Time) and `psram.yaml` (PSRAM Free, only for a
board whose device file configures `psram:`). They report every minute, which is a recorder row a minute
each — turn them on for the panel you are chasing a problem on. A leak shows as Free or Min Free trending
down over hours; Largest Block falling while Free holds is fragmentation.

## `features/ble_proxy/`

home35 runs it with
`scan_parameters: active: false`: every proxy in the house scans passively, since nothing here needs
scan responses (Bermuda, Private BLE Device, Govee H5127). Measured on home35
(2026-09-21): ~95KB internal RAM while running (the S3 controller cannot use PSRAM; `use_psram` saved
11KB), ~400KB flash, ~2% of a core. Interleaved on/off pings: no extra loss, p99 1.0s -> 2.5s with a
30ms/320ms scan window, worse with ESPHome's default continuous scan. Doesn't fit the CYD (app
partition overflows by 69KB). Its HA switch must be re-applied from `on_boot` at priority 300: the
template switch restores at setup 798, before esp32_ble (350), and an early `ble.enable` is dropped.
Enabling/disabling blocks the loop ~210ms; the heap stays fragmented after disable until reboot.

## `features/panel_control/` (fork-only)

Home Assistant controls for the screen: Wake screen, Keep awake, Brightness and Page. Its header lists what
it needs and the order to include it in.
