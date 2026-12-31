---
paths:
  - "sdl-*.yaml"
  - "tools/snapshot.py"
  - "tools/preview.py"
  - "tools/previews/**"
---

# Testing in SDL

`sdl-home.yaml` opts into the same features as home35. To run the idle ladder in seconds, publish
fractional minutes straight to the numbers — `id(idle_sleep_minutes).publish_state(15.0f / 60)` —
since the HA controls take whole minutes. `tools/snapshot.py <sdl config>` writes a PNG of every page
(it wraps the config with `-DLV_USE_SNAPSHOT=1` and an `on_boot` that shows each page, hides the boot
screen and snapshots the screen plus `lv_layer_top()`); a raw `lv_snapshot_take()` misses the header and
footer, which live on the top layer, and shows only the boot screen until something hides it. Name any
helper namespace other than `snapshot` -- ESPHome has an `esphome::snapshot` that makes it ambiguous. To
see the clock itself, snapshot while it shows. The host build ignores `set_epoch_time()`, because `settimeofday` fails there and the host clock
wins, so to catch a flip call `flip::set()` on a card directly. A second LVGL pointer created in an
`on_boot` lambda (`lv_indev_create()` + a scripted `read_cb`) drives touches deterministically; its
first gesture after boot is dropped, so lead with a throwaway tap.
