---
name: janus-add-ship
description: "Register a new ship in data/ships/ with a location.yaml that self-injects onto an orbit map via body_slug/system_slug. Use when adding a ship to the campaign."
argument-hint: "<ship-name> [parent-system] [parent-body]"
allowed-tools:
  - mcp__JanusGM__list_files
  - mcp__JanusGM__read_file
  - mcp__JanusGM__write_file
  - mcp__JanusGM__edit_map_element
  - mcp__JanusGM__find_map_element
---

@$HOME/.claude/janus-skills/resources/schema-ships.md

# /janus-add-ship

<objective>
Create a ship entry at `data/ships/<slug>/location.yaml` using the JANUS MCP server. Ships live
under `data/ships/` — they are NOT nested under a galaxy body directory. Instead, the `body_slug`
and `system_slug` pointer fields in the location.yaml tell the data loader where to inject the
ship on the orbit map at runtime. An optional deckplan stub may also be created at
`ships/<slug>/deckplan.yaml` using the canonical `decks:` list format defined in `schema-encounters.md`
(the legacy `map/` directory format is NOT supported by EncounterMapDisplay). All write operations
go through the MCP server which triggers a live SSE broadcast to connected terminals.
</objective>

<process>
1. Parse `$ARGUMENTS` for: ship name (required), optional system slug (parent system), optional
   body slug (parent planet). If any are missing, prompt the user before continuing.

2. Determine ship kind. Ask if this ship will be:
   - **orbit** (default): ship orbits a planet and self-injects onto the orbit map
   - **surface**: ship is landed on a planet surface; `parent_type: surface`, no `orbital` block
   - **static**: ship is a permanent installation and does not need orbit injection

3. Derive the ship slug: `name.lower().replace(" ", "_")`. Underscores only — this matches the
   existing `patrol_gunboat` convention. Examples: "USCSS Iron Meridian" → `iron_meridian`,
   "Tug Delta-7" → `tug_delta-7`.

4. Enforce Pitfall P1: verify the slug matches `^[a-z0-9_-]+$`. If the user's input contains
   uppercase letters or special characters, normalize to lowercase and warn the user that the
   input was normalized. Both `system_slug` and `body_slug` must also match this pattern.

5. Call `list_files("ships")` to enumerate existing ship slugs. If a collision is detected,
   stop and ask the user to supply an alternate name or confirm they want to overwrite. Do NOT
   silently overwrite an existing ship.

6. **Orbit branch only**: Validate that the target system exists by calling
   `read_file("galaxy/<system_slug>/system_map.yaml")`. If the read fails (file not found),
   abort with: "System '<system_slug>' not found. Check slug against data/galaxy/ directories."

7. **Orbit branch — Pitfall P5 enforcement (CRITICAL)**: The `body_slug` must resolve to a
   direct child of the system directory (a planet), NOT a moon. Moons are nested one level
   deeper (e.g., `tau-ceti/tau-ceti-f/verdant/`) and will SILENTLY FAIL to inject the ship.
   - Call `list_files("galaxy/<system_slug>")` to get direct children of the system.
   - If `<body_slug>` does NOT appear in that listing, refuse with:
     "PITFALL P5: '<body_slug>' is not a direct child of system '<system_slug>'. It may be a
     moon. Ships can only orbit planets (direct system children). Use a planet slug such as
     'tau-ceti-f', not a moon slug such as 'verdant'."
   - If `<body_slug>` IS in the listing, proceed.

8. **Orbit branch**: Prompt for `orbital` sub-fields. Suggest these defaults:
   - `radius`: 32 (distance from planet centre)
   - `period`: 90 (higher = slower orbit animation)
   - `angle`: 135 (starting angle in degrees)
   - `inclination`: 0 (orbital plane tilt in degrees)
   - `size`: 1.5 (icon size)
   - `icon_type`: `ship` (allowed values: `ship`, `station`, `shipyard`)

9. **Surface branch**: Set `parent_type: surface` and omit the `orbital` block entirely. Still
   require `body_slug` and `system_slug` for location tracking.

10. **Static branch**: Omit both `parent_type` orbit injection fields and the `orbital` block.
    Record the ship name, type, description, and status only.

11. Build the YAML content for `location.yaml`. Use double-quoted strings for free-text fields.
    Place fields in this order: `name`, `type`, `description`, `status`, then `parent_type`,
    `body_slug`, `system_slug`, then the `orbital` block if applicable.

12. Call `write_file("ships/<ship-slug>/location.yaml", content)` to register the ship.

13. Ask the user if they want an empty deckplan stub. If yes, also ask two OPTIONAL follow-ups
    (accept "no" or a blank answer; each has a default):
    - **Starting view**: `projection` `top-down` or `iso`, and `rotation_offset` `0`, `90`, `180`
      or `270` degrees (clockwise). Default top-down with offset 0.
    - **Deck rotation**: only if the future SVG will be drawn sideways. An absolute clockwise angle
      in degrees: `90`, `180` or `270`. Default none.

    Build a minimal `data/ships/<ship-slug>/deckplan.yaml` containing a single deck with no rooms:

    ```yaml
        decks:
          - id: main_deck
            name: Main Deck
            level: 1
            default: true
            unit_size: 30
            rooms: []
    ```

    The stub keeps its `id`, `name`, `level: 1`, `default: true`, `unit_size: 30` and `rooms: []`
    lines exactly; `unit_size: 30` is always written explicitly. Add a `default_view` mapping at the
    location root, next to `decks:`, ONLY when the starting-view answer differs from the default
    (top-down, 0):

    ```yaml
        default_view: {projection: iso, rotation_offset: 90}
        decks:
          - id: main_deck
            ...
    ```

    Add `rotation: <degrees>` to the single deck ONLY when the user gave one. Pitfall P3: deck
    `rotation` is the absolute authored orientation of that deck, while
    `default_view.rotation_offset` is the relative turn of the initial GM view (both clockwise
    degrees); to re-orient a deck later, edit its `rotation`, not the offset.

    Call `write_file("ships/<ship-slug>/deckplan.yaml", stub_content)`. Do NOT write into
    any `map/` subdirectory — that is the legacy format and will not load in EncounterMapDisplay
    (see schema-encounters.md → "Skills should write new format only").

13b. **Shafts: link ladders and elevators between decks (optional, needs two or more decks).**
    The stub written in step 13 has one deck and no rooms, so no shaft can exist in it: skip this
    step for the stub and tell the user why. Run it when the ship's deckplan has, or later gets,
    two or more decks (for example after `/janus-import-deckplan` appends decks) and the user wants
    ladders or elevators linked.

    A **shaft** is an optional `shaft: <id>` on a ladder or elevator POI; the stacked isometric
    view draws the stops that share an id as one column:
    - Use a snake_case id such as `main_ladder`. POIs on different decks with the same id form one
      shaft.
    - Only the six icons `ladder`, `ladder top`, `ladder bottom`, `elevator`, `elevator to top`
      and `elevator to bottom` count. One id must be one kind (no mixing ladders and elevators).
    - Put the stops of one id at the same grid position on every deck the shaft serves, never more
      than 1 cell apart, or the shaft is not drawn.
    - A deck with no stop for the id is passed through: skip decks the column runs past.
    - One stop alone draws nothing, so add at least two.

    **Bigger shafts (optional).** A shaft is 1 by 1 grid cell by default. For a bigger one, for
    example a vehicle elevator, add a root `shafts:` mapping next to `decks:` with one entry per
    shaft id, `size: {w, h}`:
    - `w` runs along the deck's grid x and `h` along grid y, each above 0 and up to 20.
    - Every stop of the id shares that size, and each stop's `position` is the centre of the
      footprint.
    - The stops must still be within 1 cell of each other, and the id must match the stops'
      `shaft` id exactly (case-sensitive).
    - An unusable size is drawn 1 by 1 and an entry with no matching stop is ignored; both are
      reported in the server log and the deckplan editor warning strip.
    - `edit_map_element` edits one room only, so the root block is added or changed by reading the
      whole `deckplan.yaml` with `read_file` and writing the whole content back with `write_file`,
      copying every other line verbatim.
    - Any whole-file rewrite of an existing `deckplan.yaml` by this skill copies every existing
      line, the root `shafts:` block and `default_view` included; the stub written in step 13 never carries a `shafts:` block.
    - Doors are fixed position only: every door keeps its explicit `id` and its `position` verbatim in a
      whole-file rewrite, and no door is ever written with relational placement.

    Worked example (a 4 by 3 vehicle lift, the same id and the same centre position on both decks):

    ```yaml
    shafts:
      vehicle_lift:
        size: { w: 4, h: 3 }
    decks:
      - id: vehicle_deck
        name: "Vehicle Deck"
        level: 1
        default: true
        unit_size: 30
        rooms:
          - id: vehicle_bay
            name: "VEHICLE BAY"
            rects:
              - { x: 0, y: 0, w: 20, h: 16 }
            poi:
              - icon: elevator
                label: "Vehicle Lift"
                shaft: vehicle_lift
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
                label: "Vehicle Lift"
                shaft: vehicle_lift
                position: { x: 15, y: 8 }
    ```

    To add a stop, locate the room with `find_map_element` and add the POI with
    `edit_map_element("ships/<ship-slug>/deckplan.yaml", <room id or name>, add_poi={icon, label, shaft, position})`
    once per deck the shaft serves (a single-room server-side edit, no whole-file rewrite).
    Worked example (two decks, one ladder, same id and same position on both):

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

    A mistaken shaft is reported in the server log and the deckplan editor warning strip, and is
    simply not drawn.

14. Confirm to the user:
    - Written paths: `ships/<ship-slug>/location.yaml` and (if the deckplan stub was created) `ships/<ship-slug>/deckplan.yaml`
    - Any `default_view` or deck `rotation` written into the stub (or that the defaults were kept)
    - Reminder: ladders and elevators need two or more decks (step 13b); bigger shafts use the root `shafts:` block
    - Pitfall P1 reminder: slug must match directory name exactly — lowercase, hyphens/underscores
    - Pitfall P5 reminder: `body_slug` must be a planet (direct system child), not a moon
    - SSE broadcast will trigger automatically; orbit map refreshes within seconds
</process>
