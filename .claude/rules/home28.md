---
paths:
  - "home28.yaml"
  - "layouts/320x240-home.yaml"
  - "layouts/320x240-home/**"
  - "devices/*9342*"
---

# The ILI9342 CYD and `320x240-home` (home28)

`devices/ESP32-2432S028-9342.yaml` is the USB-C + Micro-USB CYD revision (ILI9342, natively landscape
320x240), verified on hardware: ESPHome's own `mipi_spi` model `ESP32-2432S028-9342` with
`color_order: RGB` (the model's default BGR swaps red and blue), `lvgl: rotation: 270` for the portrait
canvas, and `swap_xy` as the *only* touch transform. LVGL rotates touch points itself
(`lvgl_esphome.cpp` `rotate_coordinates()` on every read), so a touch/display mismatch is a transform
problem and rotation never fixes it. `home28.yaml` runs the personal layout on it; the board normally
runs Paul's other project (`~/ESPHome-touch-display-mount/.../cyd-2432s028-ili9342/home-like.yaml`) as
`smartdisplay`, sharing this repo's API key, so HA reuses one entry keyed by MAC for either firmware.

`layouts/320x240-home/pages/` are **symlinks** into `480x320-home/pages/` — an include resolves from the
link's own path, so each page picks up `320x240-home/vars/`. `printers.yaml` is the one real file.

**No PSRAM is the whole story on this board** (180KB DRAM, 4MB flash):

| build | static RAM | HA subscriptions | result |
|---|---|---|---|
| all pages, 12 AMS slots, sleep clock, 25% buffer | 48.4% | 104 | crash in setup (mDNS task, then abort) |
| no printers, no sleep clock | 41.2% | 64 | 95KB free, 86KB min |
| + printers (12 slots) | — | — | LVGL "Failed to allocate", task_wdt |
| printers enumerated (3 H2C units) + clock, 25% | 46.3% | 104 | abort growing the HA subscription vector |
| same, `buffer_size: 12%` | 46.3% | 104 | **boots; 73KB free, 63KB min, loop 46ms** |

The 25% draw buffer is one 38KB block taken before the subscriptions grow into what is left; 12% was
the fix. Flash is 90% (the OTA partition is 1.79MB). Other fits: `text_sm: 12` so "100%" fits a 31px
tray pill, `text_md: 16` so "TV Backlight" fits a 114px tile, containers scroll (four pages have a row
more than 240px of height), and the confirm box is 228px wide. Debug serial on this board: a data cable
shows `/dev/cu.usbserial-*`; pulse RTS to reset and read the boot (esphome logs over serial doesn't).

Upstream #67 (merged) carries the device file, built on `ESP32-2432S028R.yaml` and `!remove`-ing its
display, with `sunton-28-9342-example.yaml`. Upstream #68 (merged) is the diet write-up: a "Putting a low-memory
panel on a diet" README section with the measured table, and `320x240/pages/printers-on-a-diet.yaml`
(real AMS units, commented out in the 2.8" examples). With page access on `320x240-home`, home28 is at
49.0% static RAM (was 46.3%) and has not been flashed since; watch Heap Min Free if it is.
