---
name: janus-import-deckplan
description: "Import an SVG deckplan for a ship or location. Converts the SVG via svg_to_map.py, then writes or appends deck entries to deckplan.yaml. A single multi-deck SVG can populate all decks at once."
argument-hint: "<location-path> [grid-scale]"
allowed-tools:
  - mcp__JanusGM__upload_svg_map
  - mcp__JanusGM__read_file
  - mcp__JanusGM__write_file
  - mcp__JanusGM__list_files
  - mcp__JanusGM__edit_map_element
  - mcp__JanusGM__find_map_element
---

@$HOME/.claude/janus-skills/resources/schema-encounters.md

# /janus-import-deckplan

<objective>
Convert an Inkscape SVG deckplan file into JANUS deckplan entries and write them to the correct
`deckplan.yaml` under the target ship or location. Supports both creating a fresh `deckplan.yaml`
and appending new decks to an existing one. The SVG is uploaded via the JANUS MCP server
(which runs `svg_to_map.py`), the generated deck YAML(s) are read back, and the result is
folded into the canonical `deckplan.yaml` format (a single file with a `decks:` list).

A single SVG may produce one deck (single-deck mode) or multiple decks (multi-deck mode) —
the mode is auto-detected from the SVG layer structure. Always write the new `deckplan.yaml`
format. Never write the legacy `map/manifest.yaml` format.
</objective>

<svg-requirements>
The SVG must be an Inkscape file. Layers are identified by `inkscape:label` (set via
**Object Properties → Label** in Inkscape — NOT the XML `id` field).

The SVG must have a rectangular grid configured (File → Document Properties → Grids).

**Single-deck SVG** (flat layers):
- **Rooms** layer — one `<path>` per room; `inkscape:label` = room name (e.g. `"Engine Room"`)
- **Corridors** layer — one `<path>` per corridor; label optional (auto-named `corridor_1`, …)
- **Hull** layer — optional single path for the hull outline

**Multi-deck SVG** (nested layers — auto-detected):
- **Hull** layer — optional top-level hull outline
- **`<Deck Label>`** layer — one per deck (e.g. `"Main Deck"`, `"Engineering Deck"`, `"Bridge"`)
  - **Rooms** sublayer — room paths within this deck
  - **Corridors** sublayer — corridor paths within this deck
- Additional deck layers follow the same pattern

Multi-deck mode is triggered automatically when any top-level layer contains `Rooms` or
`Corridors` sublayers. Deck IDs and names are derived from the layer labels (snake-cased).
The first deck layer in document order becomes the default deck.

Warn the user if any room path lacks a label — it will get a generic id/name in the output.
</svg-requirements>

<process>
## Step 1 — Gather inputs

Parse `$ARGUMENTS` for location path (first token) and optional `grid_scale` (a number).

Ask for anything not supplied:

1. **Location path** (relative to `data/`) — the directory of the ship or location:
   - Ship: `ships/<ship-slug>` (e.g. `ships/patrol_gunboat`)
   - Galaxy location: `galaxy/<system>/<body>/<slug>` (e.g. `galaxy/tau-ceti/tau-ceti-f/somnus`)
   - Player ship: `campaign/ship`

2. **SVG file path** — absolute or `~/`-prefixed path on the local machine.

3. **grid_scale** (default 1) — number of Inkscape grid cells to group into one output cell.
   Explain: start with 1; after seeing the conversion log, adjust if rooms are too large or small.
   Target: largest room should be roughly 8–12 cells wide.

4. **detect_doors** (default false) — whether to auto-detect doors from shared SVG edges.
   Mention: works best for clean polygon rooms with no overlapping geometry.

For **single-deck SVGs only**, also ask:
5. **Deck name** — human-readable display name (e.g. `"Main Deck"`, `"Lower Deck"`).
   Derive `deck_id` as snake_case. If the user doesn't know their SVG type yet, skip this
   for now — you can determine the deck name from the manifest after conversion.

6. **Deck level** — integer sort key; 1 = lowest deck. If appending to an existing deckplan,
   suggest the next unused level (existing max + 1). Skip for multi-deck SVGs (levels are
   assigned automatically by document order, starting after any existing decks).

Then ask two OPTIONAL questions. Each has a default, so accept "no" or a blank answer and move on:

7. **Starting view** (optional, default top-down with rotation offset 0) — how the GM view first
   opens: `projection` is `top-down` or `iso`, and `rotation_offset` is `0`, `90`, `180` or `270`
   degrees (clockwise). Only a non-default answer is written (Step 8).

8. **Deck rotation** (optional, default none) — ask only if the SVG is drawn sideways. A deck
   `rotation` is an absolute clockwise angle in degrees: `90`, `180` or `270` (`0` means none).

Pitfall P3: deck `rotation` is the absolute authored orientation of that deck, while
`default_view.rotation_offset` is the relative turn of the initial GM view. Both are clockwise
degrees. To re-orient a deck later, edit its `rotation`, not the offset.

## Step 2 — Validate the location

Call `list_files("<parent-of-location-path>")` to verify the location directory exists.
For example, for `ships/patrol_gunboat` call `list_files("ships")` and confirm
`patrol_gunboat` is present.

If the location doesn't exist, stop and tell the user:
> "Location '<path>' not found. Run `/janus-add-ship` or `/janus-add-location` first,
> or check that the path is correct."

## Step 3 — Check for existing deckplan

Call `read_file("<location-path>/deckplan.yaml")`.

- **File not found → create mode**: a fresh `deckplan.yaml` will be written.
  The first deck (or the only deck) will be marked `default: true` and assigned `level: 1`.
- **File found → append mode**: new decks will be added to the existing `decks:` list.
  Read the current decks to find the next available level. Confirm no `id` collisions —
  if any incoming deck id already exists, stop and ask the user to resolve it (rename the
  SVG layer or choose a different location path).

## Step 4 — Read and base64-encode the SVG

Read the SVG file from the local path the user provided. Base64-encode its contents.
For files larger than ~500 KB, warn the user that the MCP upload may be slow and suggest
using curl directly:
```
curl -X POST http://<server>/api/gm/upload-svg-map/ \
  -F file=@<path-to-svg> \
  -F out_dir=<location-path> \
  -F grid_scale=<N>
```

## Step 5 — Upload and convert

Call `upload_svg_map` with:
- `filename`: the SVG filename (basename only, e.g. `patrol_gunboat.svg`)
- `content_base64`: the base64-encoded SVG bytes
- `out_dir`: the location path (e.g. `ships/patrol_gunboat`)
- `deck`: the `deck_id` (used only in single-deck mode; ignored for multi-deck SVGs)
- `unit_size`: 30 (default — controls rendered pixel size, not cell counts)
- `grid_scale`: as specified
- `detect_doors`: as specified

Print the `log` field from the response so the user can see room dimensions.

## Step 6 — Evaluate the conversion log

Read the log output for lines like:
```
  Room 'engine room': 6 vertices  (8.0×5.5 cells)
```

Evaluate: find the widest room in the log.
- **Widest room > 20 cells**: grid_scale is too low. Suggest `grid_scale = ceil(widest / 10)`.
- **Widest room < 4 cells**: grid_scale may be too high, or the SVG grid is fine-grained.
- **Widest room 6–14 cells**: good range — proceed.

If adjustment is recommended, ask the user to confirm the new grid_scale, then re-run
`upload_svg_map` with the updated value before continuing. The re-upload overwrites the
previous intermediate files.

## Step 7 — Read the generated deckplan

Call `read_file("<location-path>/deckplan.yaml")`.

The conversion always writes a complete `deckplan.yaml` in canonical format — one file
containing all decks regardless of single- or multi-deck mode. Extract the full `decks:`
list from it. Deck ids and names for multi-deck SVGs come from the SVG layer labels and
are already in the file; no additional input is needed from the user.

Doors, both detected and from the Doors layer, are written by the converter as fixed position
doors: each has an explicit `id` of the form `room_door_N` and a `position` of `{x, y, angle}`.
Copy them verbatim. Never write relational placement. Never drop, rename or duplicate a door id:
ids are unique across all decks of the deckplan, and door status in the live encounter is keyed
by id. A door added by hand needs a unique id and a fixed position.

## Step 8 — Build the deckplan.yaml

For each deck (in manifest order for multi-deck; the single deck otherwise), construct an entry:

```yaml
- id: <deck_id>
  name: "<Deck Name>"
  level: <level>
  default: <true for first/only deck, false otherwise>
  unit_size: <unit_size>
  rotation: <degrees>        # optional: write ONLY when the user gave a deck rotation
  rooms:
    <rooms from step 7>
  doors:
    <doors from step 7, omit key if empty>
```

**Level assignment:**
- Create mode: start at 1 and increment per deck (in manifest order).
- Append mode: start at (existing max level + 1) and increment.

**Create mode**: build a full `deckplan.yaml`:
```yaml
decks:
  - id: <deck_id>
    name: "<Deck Name>"
    level: 1
    default: true
    unit_size: <unit_size>
    rooms:
      ...
```

Keep writing `unit_size` explicitly (30 by default); never omit it.

If the user asked for a starting view that differs from the default (top-down, offset 0), add a
`default_view` mapping at the location root, next to `decks:`:
```yaml
default_view: {projection: iso, rotation_offset: 90}
decks:
  ...
```
Write `default_view` ONLY when the answer differs from the default. If the user kept the default,
write nothing. A single key may be omitted when only the other differs.

In create mode a root `shafts:` block is written only when the user asks for a bigger shaft
(Step 9b); otherwise write none.

**Append mode**: parse the existing `deckplan.yaml`, add the new deck entry (or entries)
to the `decks:` list in ascending `level` order, and reconstruct the full file.
Existing decks are preserved exactly. Copy every existing deck verbatim into the rebuilt file,
including each room-level `poi:` list, each deck-level `poi:` list (and any `shaft:` ids inside
them), `rotation`, `hull`, `details`, doors (each door's `id` and fixed position verbatim) and every other field, and copy any existing root
`default_view` unchanged, and copy any existing root `shafts:` block unchanged too (never modify,
reorder or drop an entry; a rebuild that loses it shrinks every sized shaft back to 1 by 1). Never
modify, reorder the contents of, or drop anything from an existing deck; only add the new deck
entries. Do not add `default_view` over an existing one unless the user explicitly asks to change it.

## Step 9 — Write deckplan.yaml

Call `write_file("<location-path>/deckplan.yaml", <full yaml content>)`.

Use the canonical format from schema-encounters.md. Do not write to `map/` — that is the
legacy format and is never written by skills.

## Step 9b — Link ladders and elevators between decks (optional)

Run this step only when the written location now has two or more decks and the user wants
ladders or elevators linked. Otherwise skip it.

A **shaft** links a ladder or elevator across decks so the stacked isometric view draws it as one
column. The field is an optional `shaft: <id>` on a ladder or elevator POI:

- POIs on different decks with the same `shaft` id form one shaft. Use a snake_case id such as
  `main_ladder`.
- Only the six icons `ladder`, `ladder top`, `ladder bottom`, `elevator`, `elevator to top` and
  `elevator to bottom` count. One id must be one kind: do not mix ladders and elevators.
- Put the stops of one id at the same grid position on every deck the shaft stops at, never more
  than 1 cell apart, or the shaft is not drawn.
- A deck with no stop for the id is simply passed through: skip it when the column runs past it.
- One stop alone draws nothing, so add at least two.

**Bigger shafts (optional).** A shaft is 1 by 1 grid cell by default. For a bigger one, for example
a vehicle elevator, add a root `shafts:` mapping next to `decks:` with one entry per shaft id,
`size: {w, h}`:

- `w` runs along the deck's grid x and `h` along grid y, each above 0 and up to 20.
- Every stop of the id shares that size, and each stop's `position` is the centre of the footprint.
- The stops must still be within 1 cell of each other, and the id must match the stops' `shaft` id
  exactly (case-sensitive).
- An unusable size is drawn 1 by 1 and an entry with no matching stop is ignored; both are reported
  in the server log and the deckplan editor warning strip.
- `edit_map_element` edits one room only, so the root block is added or changed by reading the whole
  `deckplan.yaml` with `read_file` and writing the whole content back with `write_file`, copying
  every other line verbatim (the root `shafts:` block and `default_view` included).

Worked example (a 3 by 2 cargo lift, the same id and the same centre position on both decks):

```yaml
shafts:
  cargo_lift:
    size: { w: 3, h: 2 }
decks:
  - id: cargo_deck
    name: "Cargo Deck"
    level: 1
    default: true
    unit_size: 30
    rooms:
      - id: cargo_bay
        name: "CARGO BAY"
        rects:
          - { x: 0, y: 0, w: 20, h: 16 }
        poi:
          - icon: elevator
            label: "Cargo Lift"
            shaft: cargo_lift
            position: { x: 15, y: 8 }
  - id: main_deck
    name: "Main Deck"
    level: 2
    unit_size: 30
    rooms:
      - id: hangar
        name: "HANGAR"
        rects:
          - { x: 0, y: 0, w: 20, h: 16 }
        poi:
          - icon: elevator
            label: "Cargo Lift"
            shaft: cargo_lift
            position: { x: 15, y: 8 }
```

For each shaft, ask the user for its kind (ladder or elevator), its id, the room that holds it on
each deck it serves, and the grid position. Then add the stop to each deck with a single-room,
server-side edit (no whole-file rewrite):

`edit_map_element("<location-path>/deckplan.yaml", <room id or name>, add_poi={icon, label, shaft, position})`

Use `find_map_element` first when the room name may be ambiguous. Worked example (two decks, one
ladder, the same id and the same position on both):

```yaml
decks:
  - id: lower_deck
    name: "Lower Deck"
    level: 1
    default: true
    unit_size: 30
    rooms:
      - id: lower_hall
        name: "LOWER HALL"
        rects:
          - { x: 0, y: 0, w: 10, h: 8 }
        poi:
          - icon: ladder
            label: "Main Ladder"
            shaft: main_ladder
            position: { x: 5, y: 4 }
  - id: main_deck
    name: "Main Deck"
    level: 2
    unit_size: 30
    rooms:
      - id: upper_hall
        name: "UPPER HALL"
        rects:
          - { x: 0, y: 0, w: 10, h: 8 }
        poi:
          - icon: ladder
            label: "Main Ladder"
            shaft: main_ladder
            position: { x: 5, y: 4 }
```

A mistaken shaft is reported in the server log and in the deckplan editor warning strip, and is
simply not drawn.

## Step 10 — Confirm

Report to the user:
- Written path: `<location-path>/deckplan.yaml`
- For each deck added: `<deck_id>` — `<Deck Name>` (level <N>), room count, corridor count
- Whether doors were auto-detected
- Any `default_view` or deck `rotation` written (or that the defaults were kept)
- The number of shafts linked in Step 9b, if any
- The number of shafts given a bigger size in Step 9b, if any
- The original SVG, saved at `campaign/images/sources/<filename>` (alongside portrait sources), is kept for future re-conversion
</process>
