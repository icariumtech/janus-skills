# Encounter / Deckplan Schema Reference

All MCP paths are relative to `data/`. Slash convention: forward-slash only, no leading slash.

---

## Purpose

Deckplan YAML describes grid-based interior maps used by `EncounterMapDisplay`. Optional for
any location. When present, the GM Console renders a tactical encounter map with rooms, doors,
and POIs. A single `deckplan.yaml` holds all decks for a location.

---

## MCP Path Conventions

Deckplans live under the location they describe:

| Location type | MCP path |
|---|---|
| Mobile ship | `ships/<ship-slug>/deckplan.yaml` |
| Galaxy location | `galaxy/<system>/<body>/<slug>/deckplan.yaml` |
| Player ship | `campaign/ship/deckplan.yaml` |

The legacy `map/manifest.yaml` + per-deck `map/*.yaml` format was removed in Phase 29. All
locations must use `deckplan.yaml`. Skills should write `deckplan.yaml` only.

MCP write: `write_file("ships/patrol_gunboat/deckplan.yaml", content)`

### Editing a single element (preferred for small changes)

To change one room, corridor, or door — or to add/remove a POI — use the targeted tools instead
of rewriting the whole file. They edit server-side, so you never load the entire deckplan.

- `find_map_element(deckplan, query)` → candidate elements `[{id, kind, label, deck}]`. Use to
  disambiguate. `query` may be an id, a room/corridor name, or a glob (`coolant_tanks*`).
- `edit_map_element(deckplan, target, set | add_poi | remove_poi)` → edits the one element that
  `target` resolves to. Provide exactly one operation per call.

```text
edit_map_element(dp, "mess_hall", add_poi={icon: airlock, label: Airlock, position: {x: 1, y: 1}})
edit_map_element(dp, "coolant_tanks", set={label_offset: [0, 2]})   # 409 w/ candidates if >1 -> ask the GM
edit_map_element(dp, "mess_hall_door_0", set={status: LOCKED})   # a door, by its explicit id
```

Element ids: rooms/corridors use their slug id (`mess_hall`, `main_corridor`); colliding names get
a numeric suffix (`coolant_tanks`, `coolant_tanks_2`). Doors are addressed by their explicit `id`
(unique across the deckplan, for example `mess_hall_door_0`). A door without an `id` cannot be
addressed, and the `id` is the same key used for door status. POIs are reached through their room
(`add_poi`/`remove_poi`), never targeted directly.

**P-edit — Do NOT `read_file` + `write_file` to change one element.** That reloads the whole
deckplan for a one-field edit. Use `edit_map_element`; if the reference is ambiguous it returns the
candidates so you can ask the GM which one.

---

## Top-level Fields

| Field | Type | Required | Note |
|---|---|---|---|
| `hull` | mapping | no | Shared/manifest hull outline — see **Hull fields** below |
| `shafts` | mapping | no | Sizes of shafts larger than 1 by 1, shaft id to `{size: {w, h}}` - see **Shaft sizes** under Shafts |
| `decks` | list | yes | List of deck entries |
| `default_view` | mapping | no | Location-level initial map view applied when the GM loads this location - see the `default_view` table below |

### Hull fields

A hull mapping (top-level or per-deck, see below) accepts:

| Field | Type | Required | Note |
|---|---|---|---|
| `polygon` | list | no | Single outer polygon: `[[x,y],...]` in grid cells |
| `polygons` | list | no | Multiple disjoint outer polygons: `[[[x,y],...],...]` — pods, nacelles, detached modules |
| `holes` | list | no | Polygons subtracted from the hull fill via SVG fill-rule evenodd; not paired to any specific outer polygon |

`polygon` and `polygons` may both appear on the same hull — they combine into one polygon list
(shared silhouette + disjoint modules). At least one of `polygon`/`polygons` must be present for
the hull to render.

### Default view fields

Optional `default_view` mapping at the location root (next to `decks:`) sets the initial map view:

| Field | Type | Required | Note |
|---|---|---|---|
| `projection` | enum | no | `top-down` or `iso`. Default `top-down` |
| `rotation_offset` | integer | no | `0`, `90`, `180` or `270` degrees. Default `0`. A relative turn added on top of every deck's `rotation`; positive turns the ship clockwise on screen |

Applied once when the GM loads a different location; NOT re-applied on deck switches or when the GM
leaves and re-enters the same location. After that the GM controls the view live and every player
follows. An invalid value falls back to its default for that field only and is logged - it never
blocks the location from loading.

```yaml
default_view: {projection: iso, rotation_offset: 90}
decks:
  - id: main_deck
    ...
```

### Deck entry fields

| Field | Type | Required | Note |
|---|---|---|---|
| `id` | string | yes | Unique deck identifier |
| `name` | string | yes | Display name |
| `level` | integer | yes | Sort key — 1 = lowest deck. Must be unique within the location. In the stacked isometric view a higher level is drawn higher on screen, so the deck above has the larger number |
| `default` | boolean | no | First deck shown on load |
| `rotation` | integer | no | Absolute authored orientation of the ship in degrees: 0 (default), 90, 180 or 270. Every deck of a location must carry the same value (an omitted rotation reads 0), and any other value or a mix is refused - see Deck rotation rule. Top-down: the drawing is rotated on screen. Isometric: folded into the grid angle so floors keep true 30-degree axes. Different from `default_view.rotation_offset` - see P3 |
| `unit_size` | integer | no | Pixels per grid cell. Renderer falls back to 40 when omitted; tools (svg_to_map.py, upload_svg_map, janus-skills) write 30 explicitly - keep writing it explicitly |
| `hull` | mapping | no | Deck-level hull (same shape as top-level, see **Hull fields**) — renders **in addition to** the top-level hull. The top-level hull is the shared silhouette drawn on every deck; a deck hull only adds geometry (pods, nacelles), it never replaces or shrinks the shared outline. |
| `rooms` | list | yes | List of room entries (see GridRoom fields) |
| `doors` | list | no | Top-level door definitions (see Door fields) |
| `vents` | list | no | Ventilation path definitions (see Vent fields) |
| `details` | list | no | Decorative detail linework (see Detail Fields) |

### Deck rotation rule

The ship rotates as one, so all decks share one `rotation`. `core/deck_rotation.py` is the one Python
definition of the rule. An omitted (or null) `rotation` reads 0 and takes part in the comparison, so a
deck with `rotation: 0` and a deck with none agree. A value of 90.0 equals 90; anything that is not
exactly 0, 90, 180 or 270 (45, -90, 360, 90.5, a string, a list, true) is invalid.

- A deckplan whose decks do not all have the same rotation is a structural error (mixed).
- A deck whose rotation is not exactly 0, 90, 180 or 270 is a structural error (invalid), even on a
  single-deck location. Invalid wins when both apply.

On load the fault is logged once per file version as a WARNING that names the deck ids and their
rotations. The file still loads and the authored rotation is never repaired. The loader also sets
`rotation_structure_fault: true` on every deck of a faulty deckplan, so a client can refuse to draw the
map whichever deck it holds, even when the payload carries one deck and no `deck_hulls`. The flag is its
own field, separate from `door_structure_fault`, and it names nothing: no deck id, no value, no room.

**Render refusal.** The 2D live map, the 3D map and glb-backed maps do not draw a deckplan that carries
`rotation_structure_fault`: they show the fault screen instead (`DECKPLAN DATA CORRUPT`,
`SCHEMATIC UNAVAILABLE`). Players see only that fixed text. The GM sees the deck ids and their rotations,
and the deckplan editor preview shows one warning row. Other deckplans and locations are unaffected.

**Wire form.** YAML can author `.nan`, `.inf` and `-.inf`, which JSON cannot carry (a bare token makes the
browser's `JSON.parse` throw and the whole active-view event is dropped). The server sends them as the
strings `"NaN"`, `"Infinity"` and `"-Infinity"` for EVERY non-finite number in a deck payload or GM deck
listing (`unit_size`, `level`, room rect coordinates, polygon points and holes, circle values, hull points,
manifest levels) on `current_deck`, `adjacent_decks`, the ship deck fields, the all-decks listing and the
map-data endpoint (`wire_non_finite` in `core/wire_json.py`; `wire_rotation` and `with_wire_rotation` in
`core/deck_rotation.py` are the rotation-facing entry points). The SSE broadcaster (`dumps_wire`) and the GM
JSON responses (`WireJsonResponse`, including the generic `?field=` read of `/api/gm/data/`) sanitise as a
backstop, so a field no call site knows about cannot drop an event. The helper has no depth cap, survives a
self-referencing structure and never mutates the loader's value, which the loader never repairs. A string is
never a valid rotation, so every client refuses the deckplan, and the GM line reads
`<deck id>: rotation NaN`. `deck_hulls[].rotation` stays a finite number and `rotation_structure_fault`
carries the fault there.
The 2D live map refuses a deckplan whose held deck (the displayed deck or a neighbour ghost) carries one of
the three strings in `unit_size`, `level` or room geometry, with the same fault screen (players the fixed
text, the GM the exact lines).

No save is refused because of rotation: re-orienting a ship takes several writes and every step in between is mixed.

The 3D ship rotates about the centre of the whole location's bounds (`model_settings.grid_center`), so
every deck and the hull turn together. The 3D encounter view follows `encounter_projection` and `encounter_rotation_offset` from the wire exactly as the 2D map does, so an authored `default_view` applies in 3D on location change: the authored deck `rotation` is applied at the ship root and the wire offset is added to it. The glb hologram path keeps ignoring the wire view until Phase 44 retires it. `default_view.rotation_offset` and deck `rotation` stay different things (P3).

**Player camera pose (`encounter_player_pose`).** A player's look-around (orbit, zoom, pan) is local to the terminal, so the terminal reports it: `POST /api/encounter/player-pose/` (public, csrf-exempt, like the player token move) with `{pose: null}` to clear or `{pose: {slug, deck_id, projection, rotation_offset, position[3], target[3], zoom, view_height}}`. The server validates it (finite numbers, |n| ≤ 1e6, `zoom` and `view_height` > 0, `projection` and `rotation_offset` in their enums) and drops it (`applied: false`) when it was made against a view that is not live. The payload carries `encounter_player_pose: {position, target, zoom, view_height} | null`, and `null` whenever the stored pose's location, projection or rotation no longer match the live view (a stale pose never shows). A deck switch keeps the pose: the player camera survives it. A pose that changes nothing (stale, already stored, clearing an empty pose) neither writes the state file nor broadcasts. `view_height` is the terminal canvas height in CSS px: an orthographic `zoom` is px per grid cell, so the GM Player View card scales it by its own height to frame the same area.

The Blender scripts (`tools/blender/`) ignore `rotation` today and adopt this rule in Phase 43.

---

## GridRoom Fields

Each room entry in the `rooms:` list.

| Field | Type | Required | Note |
|---|---|---|---|
| `id` | string | yes | Unique across every deck of the location (room reveal state is one flat room-id map shared by all decks, and stacked ghost decks read it) - see P4 |
| `name` | string | no | Display label — empty string suppresses label; `\n` (in a double-quoted YAML string, e.g. `"CAPTAIN'S\nQUARTERS"`) renders as a line break on the map |
| `type` | string | no | `"corridor"` skips label rendering |
| `rects` | list | shape | Rectangle(s) — see rect fields |
| `polygon` | list | shape | Freeform vertices: `[[x,y], ...]` in grid cells |
| `circle` | mapping | shape | Circular room: `{cx, cy, r}` in grid cells |
| `poi` | list | no | Points of interest (see POI fields) |

Exactly one of `rects`, `polygon`, or `circle` must be present (shape field).

### Rect entry fields

| Field | Type | Note |
|---|---|---|
| `x` | float | Top-left cell, 0-based |
| `y` | float | Top-left cell, 0-based |
| `w` | float | Width in grid cells |
| `h` | float | Height in grid cells |
| `chamfer` | float | Optional — diagonal corner cut in grid-cell units |

### Circle entry fields

| Field | Type | Note |
|---|---|---|
| `cx` | float | Center X in grid cells |
| `cy` | float | Center Y in grid cells |
| `r` | float | Radius in grid cells |

---

## Door Fields

Doors are a **top-level `doors:` array on the deck** (same indent level as `rooms:`).
Each door names the two rooms it connects.

Every door has a fixed position (no relational placement).

| Field | Type | Required | Note |
|---|---|---|---|
| `rooms` | list | yes | Two room ids, or one for an exterior door |
| `id` | string | yes | Unique across all decks of the deckplan; follows the first-room convention below; the key for live door status |
| `position` | mapping | yes | `{x, y, angle}`: door center in grid coords |
| `width` | float | no | Door width in grid cells (default 1) |
| `type` | enum | no | `standard \| blast_door \| airlock \| emergency \| open` |
| `status` | enum | no | `OPEN \| CLOSED \| LOCKED \| SEALED \| DAMAGED` |

**Position fields:**

| Field | Note |
|---|---|
| `x` | Door center X in grid cells |
| `y` | Door center Y in grid cells |
| `angle` | `0` = horizontal slot (N/S wall), `90` = vertical slot (E/W wall); any other value is allowed for a diagonal wall |

**Door id format:** every door carries an explicit `id`: the first-listed room id, then `_door_`, then a number
that counts up from the highest number already used for that room and is never reused (example
`engineering_door_0`). An exterior door uses its single room. An id never changes once written, because
live door status is keyed by it.

**Door status enum:** `OPEN | CLOSED | LOCKED | SEALED | DAMAGED`

### Structural rules

`core/door_contract.py` is the one Python definition of these rules. The loader (`load_deckplan`)
reports five structural faults per door:

1. relational placement: the door carries an `along` key
2. missing position: no `along`, and no `position` mapping with numeric (non-boolean) `x`, `y` and `angle`
3. missing id: `id` absent, null, blank, or not a string
4. duplicate id: an `id` already used by an earlier door on **any** deck of the same deckplan
5. a `status` key whose value is not in the status list above (absent `status` is fine; null is not)

Ids compare exactly and case-sensitively, by code point: two ids that differ only in case are
distinct and no Unicode normalisation is applied. Status matching is exact and case-sensitive too.

On load each fault is logged once per file version as a WARNING that names the door: its `id`, else
its `rooms` in brackets, else its deck and list position. The file still loads. The loader also sets
`door_structure_fault: true` on every deck of a deckplan that has any such fault, so a client can
refuse to draw the map whichever deck it shows. The marker is a flag only and names no door.
The server never repairs a faulty door on its own (no converting `along` to a position).

A save of a `deckplan.yaml` with any of these faults is refused and writes nothing: the data PUT,
PATCH, list-append and map-edit all answer HTTP 400 with an `error` text that names each faulty
door (its `id`, else its rooms in brackets) and a `door_errors` list with one message per fault.
The check is structural only. The server does not check door geometry (a door off its wall, doors
that overlap).
The MCP write tools (`write_file`, `patch_yaml`, `append_list_item`, `edit_map_element`) return the
refusal body that names the door, so a refused save is readable instead of a bare status error.

**Render refusal.** The map renderer does not draw a deckplan that has a structural fault on any of
its decks, on any deck: it shows a fault screen instead (`DECKPLAN DATA CORRUPT`, `SCHEMATIC UNAVAILABLE`).
It refuses when the displayed deck's own doors fail the rules above, or when the map carries
`door_structure_fault: true` (a fault on another deck). Players see only that fixed text: no door id,
room id, deck name or error message. The GM sees the exact errors of the displayed deck on the console
map (a fixed line pointing to the deckplan editor when the fault is on another deck), and the deckplan
editor preview lists every deck's errors as warnings and refuses the whole deckplan the same way.
Other deckplans and locations are unaffected.

**Lenient geometry.** A door that is off its wall or cannot be placed (unknown room, width that does
not fit) is dropped from the drawing, and of two overlapping doors the later one in list order is
dropped. Each dropped door gives the GM a warning: a GM-only line on the live GM encounter map and a
row in the editor preview, never shown on a player display. The rest of the map renders.

**P11 - a hidden ship room's POIs vanish from the ship map.** While the visibility map keeps a ship room hidden, that room's POIs are absent from the BRIDGE STATUS ship map and from the GM console BRIDGE tab ship map. Every room starts hidden when an encounter at the campaign ship begins, and the map survives the switch to BRIDGE. Reveal the rooms, or switch to another location with a deckplan, to see them again. The GM tactical map on the ENCOUNTER tab is not affected: it reads `GET /api/encounter-map/<location_slug>/`. Two consequences are user-approved accepted risks (2026-12-07), both extending AR-36-03 from shaft stops to every ship POI: the owner rule applies to every ship POI (T-39-38), and the GM console BRIDGE tab mirrors the player view because it draws the ship map with `isGM` false, a GM-only ship-deck read being a later change (T-39-39). Ship vents in the ship-deck fields follow `encounter_vents_visible` alone, like the active deck, so both agree whether or not a room-visibility POST ran.

**P10 - an exterior door lists one room.** A door to open space has a one-item `rooms:` list. Do not
invent a second room id for the outside: an unknown room id drops the door from the drawing with a GM warning.

**P9 - the door `id` is the key of live door status, so renaming a door loses its state.** Door status
set during play is stored under the `id`. Change the `id` and the door falls back to its authored `status`.
Never rename or reuse an id; to retire a door, delete it and give any new door the next free number.

**P8 - door ids are unique across ALL decks of the deckplan, not per deck.** Two decks that each write
`engineering_door_0` collide: the second is a duplicate-id fault and the whole deckplan is refused on save and
on render. Counting starts from the highest number already used for that room on any deck.

---

## POI Fields

POIs are entries in a room's `poi:` list. The backend auto-generates `id`, `room`, and
`position` fields from the parent room, so only `icon` is required.

| Field | Type | Required | Note |
|---|---|---|---|
| `icon` | string | yes | Lowercase name matching SVG filename prefix (see icons below) |
| `label` | string | no | Display name — shown in hover popover |
| `type` | enum | no | Controls icon color; default `item` (see types below) |
| `position` | mapping | no | `{x, y}` grid coords; omit to center on room |
| `description` | string | no | Extra detail shown in hover popover |
| `shaft` | string | no | Id linking ladder and elevator POIs on different decks of one location into one shaft column in the iso stacked view; counted only on the six ladder and elevator icons (rules in the Shafts section) |

The player encounter payload leaves out every POI of a hidden room: the flat `current_deck.poi` entry and the
room-level `poi` list, name, status and description included. Revealing the room restores them (Phase 39, D-R4;
extends the shaft-only withholding described under Shafts). The same removal applies to `ship_deck_data.current_deck`
and every `ship_deck_all_decks` deck, which ride in every player payload whatever the view type: every POI of a hidden
ship room, not only shaft stops, is withheld under the owner rule (applied while the room visibility map belongs to
the campaign ship or its owner is unknown, not while it provably belongs to another location; Phase 39, D-R4, G-1;
see P11). The GM sees every POI.

**POI type values and colors:**

| Type | Color | Use for |
|---|---|---|
| `item` | teal | Equipment, fixtures, objects (default) |
| `objective` | amber | Mission targets, key locations |
| `hazard` | red | Dangers, environmental threats |
| `npc` | teal | NPC markers |
| `player` | teal | Player markers |

**Server-built stacked-view fields (read-only, never authored)**

| Field | Where | Shape |
|---|---|---|
| `adjacent_decks[].poi` | player encounter payload, under `location_data.map` | list of `{shaft, icon, position: {x, y}}`, one entry per ladder or elevator POI that carries `shaft`; never label, description, status or room. A stop in a hidden room is sent only when its shaft has at least one stop in a revealed room (then the whole shaft is sent, validity judged over all its stops), and then carries only the same three keys (`shaft`, `icon`, `position`); a shaft with no revealed stop sends nothing; stops in colliding room ids are dropped |
| `shaft_continuations` | player encounter payload, under `location_data.map` next to `adjacent_decks` | list of `{shaft, direction}` with direction `up` or `down`, sorted by shaft then direction, present only when non-empty: the shaft has a stop beyond the plus or minus 2 deck window and two inside it. Computed over the same player view as `adjacent_decks[].poi`: a shaft with at least one revealed stop counts with all its stops (hidden ones included), a shaft with none never appears. It never says where or on which deck |
| `hidden_shaft_stops` | player encounter payload, under `location_data.map` next to `adjacent_decks` | list of `{shaft, icon, position: {x, y}}`, sorted by shaft id, present only when non-empty: the active deck's stops that sit in hidden rooms, of shafts that are drawn for players (so each has a revealed stop elsewhere). Geometry only, never a POI icon or popup, and never inside `current_deck.poi` or a room-level `poi` list; hidden stops in colliding room ids are not sent |
| `shaft_sizes` | player encounter payload, under `location_data.map` next to `adjacent_decks` | `{shaft id: {w, h}}` in grid cells, present only when non-empty: the shafts shown to the player (drawable in the player view) that have a stop on the active deck or a sent neighbour deck and an authored usable size other than 1 by 1. Exactly the keys `w` and `h`; never in `ship_deck_*` |
| `shaft_sizes` | GM listing `GET /api/encounter-map/<location_slug>/all-decks/`, top level | `{shaft id: {w, h}}` in grid cells for every drawable shaft with an authored usable size other than 1 by 1; always present, `{}` when none. Fog-free like the rest of the listing; invalid shafts, entries with no stops and unusable sizes are left out |
| `ship_deck_data.current_deck`, `ship_deck_all_decks[deck]` | every player payload, whatever the view type | POIs of hidden ship rooms withheld (flat `poi` and room-level `poi` alike, every POI and not only shaft stops) under the owner rule: the room visibility map applies while it belongs to the campaign ship or its owner is unknown. `vents` is present only while the live state `encounter_vents_visible` is true, otherwise omitted: the same flag and the same rule as `current_deck.vents`, with no dependency on the owner, so a room-visibility POST that clears the owner does not change vents. No new wire field (Phase 39, D-R1, D-R4, G-1) |
| `current_deck.vents`, hidden-room POIs | player encounter payload, under `location_data.map.current_deck` | withheld, not added: `vents` is omitted unless the live state `encounter_vents_visible` is true, and no POI of a hidden room is sent (flat `poi` and room-level `poi` alike). No new wire field exists; the GM VENTS button reuses `encounter_vents_visible` (Phase 39, D-R1, D-R4) |
| `decks[].poi` | GM listing `GET /api/encounter-map/<location_slug>/all-decks/`, one list per deck | list of `{shaft, icon, position: {x, y}, room?}` holding every drawable stop, including stops in hidden rooms; stops in room ids shared across decks and stops of invalid shafts are left out. `room` is present only on this listing and never on the player payload |

**Access.** `GET /api/encounter-map/<location_slug>/all-decks/` requires a GM login (Django session): an anonymous request gets a 302 to `/accounts/login/` and no deck data. `GET /api/encounter-map/<location_slug>/` (the displayed deck) stays readable without a login (risk AR-35-01).

**P7 - a size is read only when it is usable.** An unusable size (missing `w` or `h`, zero, negative, not a finite number, a boolean, a string, over 20) draws the shaft 1 by 1 and is reported. A `shafts:` entry whose id matches no ladder or elevator stop is ignored and reported (check the case and spelling of the id). The cap is 20 cells per side. The size belongs to the shaft, not to a stop, so give it once under `shafts:`, never on a POI.

**P6 - a shaft is drawn only when it is valid, so check the ids and positions.** Usual causes of a
missing column: an id typo or a case difference between decks; a stop more than 1 cell away from
the others; a ladder icon on one deck and an elevator icon on the other; a `shaft` on a non-ladder
and non-elevator icon; two stops of one id on the same deck; a top-level POI with no `position`
(a room-level POI with no `position` is not an error, it takes the room centre). The loader logs
each problem once per file version and the repo test fails on it. A hidden stop of a shaft that is visible elsewhere is part of that shaft, so a mistake there stops the shaft drawing for players too.

**P4 - room ids must be unique across ALL decks of a location.** Reveal state is one flat map of
room id to visible, shared by every deck and by the stacked ghost decks. If two decks both define
`reactor`, revealing or hiding one shows or hides the other, including on ghosts. Fix: rename with a
deck suffix (for example `reactor_b`) and update every door, POI and detail reference on that deck.

**P5 - decks stack on the shared grid as drawn.** There is no per-deck offset or elevation field.
Ghost decks use the same grid coordinates and their own `rotation` and `unit_size`, so keep the decks
of one location aligned in the drawing and keep `rotation` and `unit_size` consistent between them.

**P3 - deck rotation and default_view.rotation_offset are different things.** A deck's `rotation`
is the absolute authored orientation of that deck (for example 90 for a ship drawn sideways).
`default_view.rotation_offset` is a relative turn for the initial GM view. To re-orient a deck, edit
its `rotation`, not the offset. Both are clockwise-positive degrees. The ship rotates as one: to
re-orient a ship, set the same `rotation` on every deck (see Deck rotation rule).

**P2 — Do not create `map/manifest.yaml` or per-deck `map/*.yaml` files.** The legacy
`map/` directory format was removed in Phase 29. The loaders `load_map`,
`load_encounter_manifest`, and `load_deck_map` no longer exist. Write `deckplan.yaml`
only — all decks inline in a single file.

**P1 — Use plain ASCII in YAML string values.** Em-dashes (`—`), curly quotes (`""`), and
backslash-escaped quotes (`\"`) inside YAML double-quoted strings cause MCP `write_file`
to fail with `-32602`. Use hyphens (`-`) and straight quotes instead. Markdown bodies
(`.md` files) tolerate Unicode fine; this restriction applies to `.yaml` files only.

### Available POI icon names

`ai`, `airlock`, `armory`, `automed`, `cabin`, `cargo`, `command`, `cryo`, `docking bay`,
`door`, `door security level 1`, `door security level 2`, `door security level 3`,
`duct access`, `elevator`, `elevator to bottom`, `elevator to top`, `emergency capsule`,
`exit`, `factory`, `fuel`, `full`, `galley`, `intercom`, `jumpdrive`, `lab`, `ladder`,
`ladder bottom`, `ladder top`, `laser`, `medbay`, `ramp`, `reactor core`, `refinery`,
`sensors`, `shower`, `space colony`, `space ship`, `space station`, `supplies`, `terminal`,
`toilet`, `toilets 2`, `vac suit`, `vault`, `ventillation`, `weapon system`, `workshop`, `empty`, `0`

> Note: `ventillation` has double-L — matches the source SVG filename exactly.

---

## Shafts

A ladder or elevator POI may carry `shaft: <id>`. POIs on different decks of one location that
share the id form one shaft, drawn as a column through the iso stacked deck view (D-01).

| Icon | Kind |
|---|---|
| `ladder`, `ladder top`, `ladder bottom` | ladder |
| `elevator`, `elevator to top`, `elevator to bottom` | elevator |

The icon alone sets the kind (D-02); `top` and `bottom` variants do not restrict direction. A
`shaft` on any other icon is ignored and flagged; a shaft mixing a ladder and an elevator icon is
flagged and not drawn.

- **Alignment (D-03):** all stops must lie within 1 grid cell of each other, otherwise the shaft is not drawn.
- **Pass-through (D-04):** stops are ordered by deck `level`; a deck with no stop is skipped by an unbroken column. A single stop draws nothing and is flagged.
- **Reporting:** the Django log (once per file version), the deckplan editor warning strip and the repo test share one rule set. Issue codes: `misaligned`, `icon-not-ladder-or-elevator`, `mixed-kinds`, `single-stop`, `duplicate-stop-on-deck`, `invalid-shaft-id`, `unresolved-position`, `invalid-shaft-size` (a `shafts:` entry with an unusable size, or an unusable block, key or entry) and `shaft-entry-without-stops` (a `shafts:` entry whose id has no ladder or elevator stop). Nine codes in this order; the two size codes carry no deck list.
- **Players (D-13):** the player view matches the GM view (user-approved 2026-11-24): when at least one stop of a shaft is in a revealed room, the whole shaft is sent, every stop included, and the hidden-room ends travel as geometry only, `{shaft, icon, position}`; whether the shaft draws is judged over all its stops, so a bad hidden stop stops it drawing for players too. A shaft with no revealed stop sends nothing and its hidden stops change no byte. Stops in colliding room ids are dropped (on a ghost deck always, on the active deck when hidden). `adjacent_decks[].poi` carries the hidden ends of neighbouring decks, `shaft_continuations` is computed over the same view, and the active deck's hidden ends travel only in `hidden_shaft_stops` (wire for the active deck, 2026-11-28). `current_deck` and the `ship_deck_*` fields never carry a shaft POI of a hidden room (the `current_deck` withholding is not relaxed). The `ship_deck_*` fields are filtered with the room visibility map only while that map belongs to the campaign ship or its owner is unknown; during an encounter at another location they are not filtered. The owner is the location whose deckplan last replaced the map (a location with no deckplan changes neither the map nor the owner); a room-visibility POST replaces the map without naming a location, so it clears the owner, which is then unknown (fail closed) and the ship-deck fields follow the posted map until the next location switch names an owner. Every POI of a hidden ship room is absent from the `ship_deck_*` fields (every POI since Phase 39; shaft stops since the 2026-11-22 amendment) while the map holds the room hidden, during and after an encounter on the ship, until the room is revealed or a location switch replaces the map. The GM sees every stop. Server-built keys: see the read-only stacked-view table above.
- **Where drawn:** iso stacked view only, on the GM tactical map and the player encounter terminal; never in top-down and never on the `ship_deck` bridge maps.

### Shaft sizes (the shafts: block)

A shaft is 1 by 1 grid cell unless the optional top-level `shafts:` block gives it a size (D-23), for example a vehicle elevator. The size is authored once per shaft, so every stop of the id shares it.

| Field | Type | Note |
|---|---|---|
| `shafts.<id>.size.w` | number | Cells along grid x of each deck's own grid, so deck rotation applies as it does to rooms. Greater than 0, at most 20 |
| `shafts.<id>.size.h` | number | Cells along grid y, same rules. Rectangles are allowed |

- The block is optional. No entry, or an unusable size (missing `w` or `h`, zero, negative, not a finite number, a boolean, a string, over 20), draws the shaft 1 by 1; it never stops the shaft or the deckplan loading.
- The id must equal the stops' `shaft` id exactly (case-sensitive). Extra keys in an entry or its `size` are ignored.
- An unusable size or an entry whose id has no ladder or elevator stop is reported in the Django log (once per file version), the deckplan editor warning strip and the repo test; the entry is ignored and the shaft draws 1 by 1.
- Each stop's `position` is the centre of the footprint. Stops, reach, pass-through and the 1-cell alignment of centres (D-03) are unchanged.

```yaml
shafts:
  cargo_lift:
    size: {w: 3, h: 2}
decks:
  - id: lower_deck
    level: 1
    unit_size: 30
    rooms:
      - id: lower_hall
        polygon: [[0, 0], [30, 0], [30, 20], [0, 20]]
        poi:
          - {icon: elevator, label: "Cargo lift", shaft: cargo_lift, position: {x: 15, y: 8}}
  - id: main_deck
    level: 2
    unit_size: 30
    rooms:
      - id: upper_hall
        polygon: [[0, 0], [30, 0], [30, 20], [0, 20]]
        poi:
          - {icon: elevator, label: "Cargo lift", shaft: cargo_lift, position: {x: 15, y: 8}}
```

```yaml
decks:
  - id: lower_deck
    level: 1
    rooms:
      - id: lower_hall
        polygon: [[0, 0], [10, 0], [10, 10], [0, 10]]
        poi:
          - {icon: ladder, label: "Ladder", shaft: main_ladder, position: {x: 5, y: 5}}
  - id: main_deck
    level: 2
    rooms:
      - id: upper_hall
        polygon: [[0, 0], [10, 0], [10, 10], [0, 10]]
        poi:
          - {icon: ladder, label: "Ladder", shaft: main_ladder, position: {x: 5, y: 5}}
```

---

## Vent Fields

Vents are entries in the deck-level `vents:` list. Each vent is a multi-segment
polyline (ventilation shaft route). Vents are one GM-toggled layer for the whole deck,
not revealed vent by vent: the live state field `encounter_vents_visible` (bool, default
false) is set with `POST /api/gm/encounter/set-vents-visible/` (2D: right-click a vent;
3D: the GM VENTS button) and rides the existing SSE broadcast, so no new wire field exists.
While it is false the player encounter payload omits `current_deck.vents` entirely
(Phase 39, D-R1), and so does every `vents` key of `ship_deck_data.current_deck` and each `ship_deck_all_decks` deck
(same flag, no owner dependency); while it is true the authored list is sent unchanged.

| Field | Type | Required | Note |
|---|---|---|---|
| `id` | string | yes | Unique within this deck |
| `points` | list | yes | `[[x,y], ...]` polyline vertices in grid cell coords |
| `label` | string | no | Display name shown in the GM right-click menu |

**Pitfall:** the GM listing and the public `GET /api/encounter-map/<location_slug>/` endpoint still return `vents`
regardless of `encounter_vents_visible` (accepted risk AR-35-01, extended as AR-39-01, user-approved 2026-12-07): the GM
console reads that endpoint for its dim vent ghosts, so gating it needs login gating or a viewer-aware variant. Only the
player SSE payload withholds vents, on the active deck and on the `ship_deck_*` fields alike.

**SVG layer:** `Vents` sublayer within each deck layer (multi-deck) or top-level
`Vents` layer (single-deck). Each path = one vent; `inkscape:label` → label + id.
Generated by `svg_to_map.py` automatically when the layer is present.

---

## Detail Fields

Details are entries in the deck-level `details:` list — decorative linework
(consoles, beds, furniture, machinery blocks, hull greebles) drawn in one fixed
blueprint-grade renderer style. Each entry is a polyline or a circle in grid-cell
units.

| Field | Type | Required | Note |
|---|---|---|---|
| `id` | string | no | Optional — only needed for future editor/AI targeting |
| `room` | string | no | When present the entry is INTERIOR: players see it only once that room is revealed by the GM. When absent the entry is EXTERIOR: always visible regardless of any room's reveal state |
| `points` | list | one of | `[[x,y], ...]` polyline vertices in grid cells |
| `closed` | boolean | no | Closes the polyline into a shape |
| `circle` | mapping | one of | `{cx, cy, r}` in grid cells |
| `filled` | boolean | no | Faint fill for closed shapes only (a `closed` polyline or a circle) |

Exactly one of `points` or `circle` must be present. There are no styling fields —
stroke color and width are fixed in the renderer for a consistent blueprint look;
`filled` is the only appearance flag the format accepts.

A `room:` value matching no room on the deck renders nothing for players (fail-safe)
and is shown only to the GM, with a console warning naming the unknown room id.

**SVG layer:** `Details` sublayer within each deck layer. Phase 32's `svg_to_map.py`
emits these entries from an Inkscape "Details" sublayer, flattening curves into
polyline segments.

A detail's room association uses its first vertex (or, for a circle detail, its
center) as the authored probe position, tested with the same smallest-containing-room
tie-break rule used for door-to-room adjacency. Details without an `inkscape:label`
get an auto-generated id (`detail_1`, `detail_2`, ...), matching the Vents convention.

---

## Corridor Fields

Corridors are rooms with `type: corridor`. Define them in the `rooms:` array:

| Field | Type | Note |
|---|---|---|
| `id` | string | Auto-generated `corridor_N` allowed (from svg_to_map.py output) |
| `rects` | list | Same rect format as GridRoom |
| `type` | string | Set to `"corridor"` to suppress label |

Doors connecting corridors to other rooms are defined in the top-level `doors:` array.

---

## Token Write Endpoints

All under `/api/gm/encounter/`, POST JSON, acting on the active location and deck. The caller role is the Django session plus the staff flag: the **GM is a logged-in user with `is_staff`** (every `createsuperuser` account has it); anything else (anonymous, or logged in without the staff flag) is a player display.

| Endpoint | GM | Player display |
|---|---|---|
| `place-token`, `remove-token`, `update-token-status`, `clear-tokens` | allowed | 403 `{error}` before the body is read |
| `move-token` | any token, any room (hidden rooms included, so monsters can be pre-placed) | only a `player` token into a named room the visibility map does not mark hidden; else 403 `{error}` |

Answers: 200 `{success, token_id?, tokens}`; 403 `{error}` (role or room refusal); 404 (unknown or non-string `token_id`); 409 `{error}` (cell occupied). Occupancy is by exact integer `x` and `y` on the same location and deck, for every caller; moving a token onto its own cell is accepted. The server loads no deck geometry: the room id is judged against the visibility map only.

**P12 - a refused move is the client's snap-back signal.** A 403 or 409 means the token did not move, so a client that moved it optimistically must revert.

**P13 - a GM account without the staff flag is a player to the token endpoints.** The console looks normal, but non-player moves, place, remove, status and clear answer 403. Tick Staff status for that user in `/admin/`.

---

## Tooling Note

`tools/svg_to_map.py` (in the janus-console repo) generates deckplan YAML files from Inkscape SVGs.
Key flags: `--detect-doors` (outputs fixed-position door entries with explicit ids of the form `room_door_N`, one per shared SVG edge),
`--grid-scale N` (groups N Inkscape grid cells into 1 output cell),
`--unit-size N` (pixels per output cell, default 30).

**SVG layer conventions:**

Single-deck (flat layers — backwards compatible):
- `Hull` — optional hull outline path
- `Rooms` — one `<path>` per room; `inkscape:label` = room name. A `<circle>`, a true
  `<ellipse>` (rx == ry), or an Inkscape-native `sodipodi:type="arc"` path inside
  Rooms/Corridors becomes a `circle` room/corridor. An ellipse that is not circular
  (rx != ry) is rejected with a stderr warning — never approximated; fix the shape in
  Inkscape. Circle rooms/corridors do not currently participate in polygon-based
  door-to-room adjacency (auto door-detection and doors-layer room association can only
  edge-test/contain-test polygons) — author doors touching a circle room manually via the
  Doors layer.
- `Corridors` — one `<path>` per corridor. A `<circle>`, a true `<ellipse>` (rx == ry), or an
  Inkscape-native `sodipodi:type="arc"` path inside Rooms/Corridors becomes a `circle`
  room/corridor. An ellipse that is not circular (rx != ry) is rejected with a stderr
  warning — never approximated; fix the shape in Inkscape. Circle rooms/corridors do not
  currently participate in polygon-based door-to-room adjacency (auto door-detection and
  doors-layer room association can only edge-test/contain-test polygons) — author doors
  touching a circle room manually via the Doors layer.
- `Vents` — optional; one `<path>` per vent route; `inkscape:label` = vent name

Multi-deck (nested layers — auto-detected):

Per-deck `Hull` and `Details` sublayers only apply in multi-deck mode — single-deck SVGs use
only the existing top-level Hull layer; there is no per-deck equivalent when there is only one
deck.

- `Hull` — optional hull outline path (top-level)
- `<Deck Label>` — one layer per deck (e.g. `"Main Deck"`, `"Engineering Deck"`)
  - `Rooms` — room paths within this deck. A `<circle>`, a true `<ellipse>` (rx == ry), or an
    Inkscape-native `sodipodi:type="arc"` path inside Rooms/Corridors becomes a `circle`
    room/corridor. An ellipse that is not circular (rx != ry) is rejected with a stderr
    warning — never approximated; fix the shape in Inkscape. Circle rooms/corridors do not
    currently participate in polygon-based door-to-room adjacency (auto door-detection and
    doors-layer room association can only edge-test/contain-test polygons) — author doors
    touching a circle room manually via the Doors layer.
  - `Corridors` — corridor paths within this deck. A `<circle>`, a true `<ellipse>` (rx ==
    ry), or an Inkscape-native `sodipodi:type="arc"` path inside Rooms/Corridors becomes a
    `circle` room/corridor. An ellipse that is not circular (rx != ry) is rejected with a
    stderr warning — never approximated; fix the shape in Inkscape. Circle rooms/corridors
    do not currently participate in polygon-based door-to-room adjacency (auto
    door-detection and doors-layer room association can only edge-test/contain-test
    polygons) — author doors
    touching a circle room manually via the Doors layer.
  - `Hull` — optional per-deck hull sublayer (pods, nacelles, detached modules); adds to,
    never replaces, the top-level hull
  - `Vents` — optional vent routes within this deck
  - Details — optional per-deck sublayer for decorative linework (consoles, beds, hull
    greebles); each item becomes interior (room-gated reveal) or exterior (always visible)
    based on geometric containment against the deck's rooms

Multi-deck is triggered automatically when any top-level layer contains `Rooms` or `Corridors`
sublayers. The deck layer label becomes the deck `id` (snake-cased) and `name`. All decks are
written to a single `deckplan.yaml` at the location root. The first deck gets `default: true`.
The `--deck` flag is only used in single-deck mode.

The MCP `upload_svg_map` tool and `/janus-import-deckplan` skill both support multi-deck SVGs —
a single upload/import can populate all decks at once. On upload, the original SVG is stored in
`campaign/images/sources/<filename>` (alongside portrait sources) for future re-conversion, while
the generated `deckplan.yaml` is written to the target location root.

Skills do NOT run this tool — it is a manual GM workflow for converting hand-drawn maps.

---

## Example

Two-room deckplan with one connecting door:

```yaml
decks:
  - id: main_deck
    name: Main Deck
    level: 1
    default: true
    unit_size: 30
    rooms:
      - id: bridge
        name: "BRIDGE"
        rects:
          - { x: 1, y: 0, w: 5, h: 3 }

      - id: airlock
        name: "AIRLOCK"
        rects:
          - { x: 6, y: 0, w: 2, h: 3 }
        poi:
          - icon: airlock
            label: "Tender Dock - Shepherd-7"
            type: objective
            description: "Docking clamp, currently sealed"

    doors:
      - id: bridge_door_0
        rooms: [bridge, airlock]
        position: { x: 6, y: 1.5, angle: 90 }
        type: standard
        status: CLOSED
```
