---
name: janus-player-ship
description: "Set up or reconfigure the player's ship at data/campaign/ship/. Covers identity (ship.yaml), systems, resources, cargo, and location.yaml. Use when starting a new campaign ship or updating ship systems mid-campaign."
argument-hint: "[ship-name]"
allowed-tools:
  - mcp__JanusGM__list_files
  - mcp__JanusGM__read_file
  - mcp__JanusGM__write_file
  - mcp__JanusGM__patch_yaml
  - mcp__JanusGM__read_field
  - mcp__JanusGM__edit_map_element
  - mcp__JanusGM__find_map_element
---

@$HOME/.claude/janus-skills/resources/schema-ships.md

# /janus-player-ship

<objective>
Create or update the player's ship data at `data/campaign/ship/`. This is the GM's ship — the
vessel the players crew — which lives in `campaign/ship/` rather than `data/ships/` because it
carries mutable campaign state (system conditions, faults, resources). The skill covers three
files: `ship.yaml` (identity + systems), `location.yaml` (display name/status), and optionally
`deckplan.yaml` (encounter map stub). All writes go through the MCP server which triggers a live
SSE broadcast.
</objective>

<process>
1. Parse `$ARGUMENTS` for a ship name. If not provided, call
   `read_file("campaign/ship/ship.yaml")` to check if a ship already exists. If it does, ask the
   user whether they want to **reconfigure** the existing ship or **replace** it entirely. If no
   file exists yet, ask for the ship name before continuing.

2. Collect the following identity fields. Ask for all of them up front if creating fresh, or show
   current values and ask which to change if reconfiguring:
   - **name**: full display name (e.g. "USCSS Morrigan")
   - **slug**: lowercase, underscores only (derived from name if not supplied; e.g. `uscss_morrigan`)
   - **class**: ship class description (e.g. "Hargrave-Class Light Freighter")
   - **location_slug**: current location slug (e.g. `phoebe`, `tau-ceti-f`) — where the ship is docked/parked in the galaxy
   - **crew_capacity** / **crew_count**: integers

3. Collect ship **stats** (all integers, 0–20 scale typical):
   - `battle` — combat effectiveness
   - `systems` — electronics/computer
   - `thrusters` — speed/maneuverability

4. Collect **systems**. For each system, ask the user to describe it or accept a suggested default
   set. The systems dict key is a lowercase slug (e.g. `engines`, `comms`). Each system has:

   | Field | Type | Notes |
   |---|---|---|
   | `display_name` | string | Label shown in the UI |
   | `icon` | string | Lowercase icon name — see valid icons below |
   | `status` | enum | `ONLINE \| OFFLINE \| DAMAGED` |
   | `condition` | int 0–5 | Current health (0 = destroyed) |
   | `power.max` | int | Max power units this system can draw |
   | `power.allocated` | int | Currently allocated (default 0) |
   | `subsystems` | list[str] | Capability tiers shown in UI (e.g. `SHORT RANGE`, `THRUSTERS`) |
   | `warnings` | list[str] | Optional status warnings shown in UI |
   | `faults` | list[{label, active}] | Active mechanical faults; `active: true/false` |

   **Reactor** is special — it uses `power_capacity` (total power budget) instead of a `power` block:

   | Field | Notes |
   |---|---|
   | `power_capacity` | int — total power available to distribute across all other systems |
   | `condition` | int 0–5 |
   | `status` | `ONLINE \| OFFLINE \| DAMAGED` |
   | `warnings` | optional list |

   **Valid icon names** (use exactly as shown, lowercase):
   `intercom`, `jumpdrive`, `ventillation`, `medbay`, `reactor core`, `weapon system`,
   `sensors`, `cargo`, `armory`, `lab`, `factory`, `refinery`, `fuel`, `automed`,
   `cryo`, `docking bay`, `command`, `ai`, `workshop`

   Suggested default system set (adjust to fit the ship's class):
   - `reactor` — power plant
   - `engines` — thrusters + jump drive
   - `comms` — short/in-system/long range
   - `life_support` — minimal/nominal/medical/cryo
   - `weapons` — point defense through combat ready
   - `medbay` — diagnostics, tools, surgical bed

5. Collect **resources**. Each entry is a named dict under `resources:`:

   | Field | Notes |
   |---|---|
   | `display_name` | string — label shown in UI |
   | `current` | int |
   | `max` | int |
   | `info` | string — short descriptor (e.g. "Reactor feed", "Galley stock") |

   Common resources: `fuel`, `o2`, `food`, `cryopods`, `escape_pods`.

6. Collect **cargo** items. This is a simple list of strings under `cargo.items`. Ask the user to
   list items, or accept an empty list to fill in later.

7. Build the complete YAML and call `write_file("campaign/ship/ship.yaml", content)`.
   Field order: `slug`, `class`, `name`, `location_slug`, `crew_capacity`, `crew_count`, `stats`,
   `systems`, `resources`, `cargo`.

8. If `campaign/ship/location.yaml` does not exist or the user wants to update it, write a
   minimal entry:
   ```yaml
   name: "<ship name>"
   type: "ship"
   slug: "<ship slug>"
   status: "OPERATIONAL"
   ```
   Call `write_file("campaign/ship/location.yaml", content)`.

9. Ask the user if they want an empty **deckplan stub** at `campaign/ship/deckplan.yaml`. If yes,
   also ask two OPTIONAL follow-ups (accept "no" or a blank answer; each has a default):
   - **Starting view**: `projection` `top-down` or `iso`, and `rotation_offset` `0`, `90`, `180` or
     `270` degrees (clockwise). Default top-down with offset 0.
   - **Deck rotation**: only if the future SVG will be drawn sideways. An absolute clockwise angle
     in degrees: `90`, `180` or `270`. Default none.

   Then write:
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
   (top-down, 0), for example `default_view: {projection: iso, rotation_offset: 90}`. Add
   `rotation: <degrees>` to the single deck ONLY when the user gave one. Pitfall P3: deck `rotation`
   is the absolute authored orientation of that deck, while `default_view.rotation_offset` is the
   relative turn of the initial GM view (both clockwise degrees); to re-orient a deck later, edit
   its `rotation`, not the offset.

   The deckplan uses the same grid format as encounter maps (see `schema-encounters.md`). A real
   deckplan can be added later via the SVG conversion tool or manually.

9b. **Shafts: link ladders and elevators between decks (optional, needs two or more decks).**
   The stub written in step 9 has one deck and no rooms, so no shaft can exist in it: skip this
   step for the stub and tell the user why. Run it when the ship's deckplan has, or later gets,
   two or more decks (for example after `/janus-import-deckplan` appends decks) and the user wants
   ladders or elevators linked.

   A **shaft** is an optional `shaft: <id>` on a ladder or elevator POI; the stacked isometric view
   draws the stops that share an id as one column:
   - Use a snake_case id such as `main_elevator`. POIs on different decks with the same id form
     one shaft.
   - Only the six icons `ladder`, `ladder top`, `ladder bottom`, `elevator`, `elevator to top`
     and `elevator to bottom` count, and one id must be one kind (no mixing ladders and
     elevators). The top and bottom variants do not restrict direction.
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
     line, the root `shafts:` block and `default_view` included; the stub of step 9 never carries a `shafts:` block.
   - Doors are fixed position only: every door keeps its explicit `id` and its `position` verbatim in a
     whole-file rewrite, and no door is ever written with relational placement.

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
             - icon: elevator to top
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
             - icon: elevator to bottom
               label: "Cargo Lift"
               shaft: cargo_lift
               position: { x: 15, y: 8 }
   ```

   To add a stop, locate the room with `find_map_element` and add the POI with
   `edit_map_element("campaign/ship/deckplan.yaml", <room id or name>, add_poi={icon, label, shaft, position})`
   once per deck the shaft serves (a single-room server-side edit, no whole-file rewrite).
   Worked example (two decks, one elevator, same id and same position on both):

   ```yaml
   decks:
     - id: engineering_deck
       name: "Engineering Deck"
       level: 1
       default: true
       unit_size: 30
       rooms:
         - id: engineering
           name: "ENGINEERING"
           rects:
             - { x: 0, y: 0, w: 10, h: 8 }
           poi:
             - icon: elevator to top
               label: "Main Elevator"
               shaft: main_elevator
               position: { x: 5, y: 4 }
     - id: main_deck
       name: "Main Deck"
       level: 2
       unit_size: 30
       rooms:
         - id: crew_hall
           name: "CREW HALL"
           rects:
             - { x: 0, y: 0, w: 10, h: 8 }
           poi:
             - icon: elevator to bottom
               label: "Main Elevator"
               shaft: main_elevator
               position: { x: 5, y: 4 }
   ```

   A mistaken shaft is reported in the server log and the deckplan editor warning strip, and is
   simply not drawn.

10. Confirm to the user:
    - Files written: `campaign/ship/ship.yaml`, `campaign/ship/location.yaml`, and (if created) `campaign/ship/deckplan.yaml`
    - Any `default_view` or deck `rotation` written into the stub (or that the defaults were kept)
    - Reminder: ladders and elevators need two or more decks (step 9b); bigger shafts use the root `shafts:` block
    - Ship slug must match across all three files
    - SSE broadcast fires automatically on each write; the terminal will reflect changes within seconds
    - To update a single system later, use `patch_yaml("campaign/ship/ship.yaml", {"systems": {"<key>": {"status": "OFFLINE"}}})` directly — no need to rerun this skill for minor edits
</process>
