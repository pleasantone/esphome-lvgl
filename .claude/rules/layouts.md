---
paths:
  - "layouts/**"
---

# Layouts, pages and packages

Each layout file is the single place where resolution-dependent numbers live, and follows a fixed shape:

1. `font: !include fonts/fonts.yaml` with `vars:` giving the pixel sizes for the `roboto_*` and `mdi_*`
   font ladders (sm/md/lg/xl/xxl). The MDI font is downloaded from Pictogrammers and subset by
   `layouts/fonts/glyphs.yaml` — **any new icon must be added to `glyphs.yaml` or it renders blank.** An icon
   only the personal pages use goes in `glyphs-home.yaml` instead (see the audit under "Checks").
2. A `.sizing:` block of YAML anchors (`*page_styles`, `*container_styles`, `*button_layout`,
   `*button_widget_vars`, `*printer_widget_vars`, …). Top-level keys starting with `.` are ignored by
   ESPHome, which is what makes this legal. Anchors merge a shared style file from `layouts/styles/` and
   then override the resolution-specific fields.
3. The `script: go_home` definition.
4. `lvgl:` — theme, a `top_layer` of header/footer/boot-screen widgets, and the `pages:` list.
5. A trailing `packages:` block that includes one `sensors.yaml` per stateful widget on the pages above.

Anchors are used instead of LVGL `style_definitions`/`styles` because anchors work on any node and, unlike
`styles`, actually override `theme` values. Files under `layouts/styles/` keep the resolution-independent
half of each style, with the resolution-specific keys left as `# RESOLUTION-SPECIFIC` comments documenting
what the layout must supply.

## Pairing a widget with its sensors

A widget is a fragment included with `vars:`, merged in with `<<:`. Its first lines are a `# required vars:`
comment block listing every `${var}` it needs, and the ESPHome key it plugs into (`# button:`, `# obj:`) is
left commented out at the top. Follow both conventions when adding widgets.

Stateful widgets come in pairs that must be included together with the **same `uid` and `entity_id`**:

- `widget.yaml` / `stateful.yaml` — the LVGL tree, included inside a page under `lvgl.pages`.
- `sensors.yaml` / `stateful_sensors.yaml` — the `binary_sensor`/`sensor`/`text_sensor` platform
  `homeassistant` entries that drive it, included in the layout's bottom `packages:` block.

All widget child IDs are derived from `uid` (`${uid}_widget`, `${uid}_widget_on`, `${uid}_widget_off`,
`${uid}_widget_unknown`, …); the sensor file shows/hides those IDs by name. A mismatched `uid` produces a
missing-ID error at validation time, not a silent failure.

That check only ran in one direction — the sensors file naming a widget that does not exist. The reverse,
**a widget whose sensors package was never included**, used to render fine and sit on the unknown glyph
forever with nothing said at build time. Every stateful widget therefore names its own sensor once:

```yaml
- lambda: (void) id(${uid}_widget_sensor);
```

placed first in a handler the widget already has, or in an `on_click` on the status tiles, which are `obj:`
and never fire one. ESPHome resolves that id at config time, so the pair is now enforced both ways, and
pairing the wrong sensors file with a family fails too (plain light sensors under a `dimmable` tile trips
on the missing `${uid}_brightness`). It costs 736 bytes of RAM for the trigger objects.

A widget that already names its own sensor elsewhere needs no such line. `toggle_buttons/confirm_off.yaml`
gates on `binary_sensor.is_on: ${uid}_widget_sensor`, and that takes a `cv.use_id`, so a forgotten package
already fails there — verified by deleting the `x1c_plug` sensors package and watching the config be
rejected with `Couldn't find ID 'x1c_plug_widget_sensor'`. Check for an existing reference before adding
the lambda.

The pair exists because the two halves live in different top-level sections: a fragment merged into
`lvgl:` cannot also contribute `binary_sensor:` entries — only a **package** can contribute both. That is
what makes the duplication structural rather than lazy, and it is worth knowing before anyone tries to
remove it again. One package per tile was tried and reverted: `!extend` appends, so tile order
becomes package order.

**Package-per-page is how pages ship now** (upstream #59): `layouts/<WxH>/pages/<page>.yaml` holds a page
*and* the sensor packages its tiles need, `layouts/<WxH>/vars/` holds what the `.sizing` anchors were (anchors
don't cross files), `all.yaml` lists them all, and the top-level config's list *is* the navigation order.
`tools/split_layout.py` does the conversion from an unsplit layout (usage in its docstring). Re-split from a merge with upstream, never from a PR's own old layouts.

The ordering rules that shape all of this: **a package's pages merge in package order, and a package
included inside a file is processed before that file's own content**, so a page a layout includes lands
ahead of the layout's own pages. A feature listed after `layout:` therefore appends its page at the end,
which is how `features/sleep_clock/` brings one. There is no escape hatch for ordering: `- !include
pages/printers.yaml` under `pages:` returns only a page mapping, and a mapping merged into `lvgl:` cannot
contribute `binary_sensor:` entries. Boot no longer depends on any of it (see "Boot-time page selection").

The check for any such conversion: each config's resolved output against the old one -- identical as a
multiset and the same page ids in the same order. `tools/compare_configs.py --base <ref>` does it.

The five ways a pair breaks, and what catches each:

| failure | caught by |
|---|---|
| sensors package forgotten | the guard, since 2026-09-19 |
| wrong sensors file for the family | the guard, via the id it fails to find |
| `uid` typo in the sensors file | always has been — the sensors name widget ids |
| `entity_id` var omitted | **nothing.** An undefined `${var}` is only a warning, so the tile subscribes to the literal string |
| `entity_id` typo'd to an absent entity | **nothing.** Home Assistant sends nothing for an entity that does not exist, and says nothing about it |

The last two share one symptom — a tile stuck on the unknown glyph — so treat that glyph as "check the
entity_id", not "check the wiring".

## Boot-time page selection

Every layout goes home from `esphome: on_boot` at priority −100, not from a page. **Do not move it back
into `splash`'s `on_load`.** `lvgl.page.show` called synchronously from inside the initial page's own load
event is dropped, leaving the empty first page active — which renders white, with the header and footer
still drawn because they live on `top_layer`. The symptom looks like a rendering or data problem, but
pressing the home button (the same action, later) fixes it, which is the tell. `splash` used to dodge
this with a 250ms `delay:`, but it only worked while `splash` was the first page, which a package listed
before `layout:` can change. `on_boot` at −100 runs after LVGL has shown whatever page is first, so it
does not care which that is — verified in SDL with a package page deliberately placed first. `splash`
stays as a blank `skip: true` page 0, covered by `top_layer`'s boot screen for the instant before.

**Write every `on_boot` as a list** (`on_boot:` → `- priority: … then: …`), in every file. Packages merge
two dict-form `on_boot`s into *one* automation, keeping the last file's priority for all of them, so a
feature at priority 0 lands after the layout's −100 `go_home` instead of before it. And a list-form
`on_boot` merged after a dict-form one *replaces* it, silently dropping the layout's `go_home`. Lists
concatenate and each keeps its own priority.

## Icon subset

**The MDI subset is split so merges never touch it:** `glyphs.yaml` stays byte-identical to upstream's, and
the personal icons live in `glyphs-home.yaml`, which `fonts/glyphs-home.package.yaml` appends to all five
MDI sizes with `!extend` (ESPHome appends to a font's `glyphs:` list rather than replacing it: 35 + 34 = 69
per size on home35, 35 on the examples). Before the split, the fork's additions to the shared file
conflicted on every merge, and one resolution left five duplicates that failed every config.
