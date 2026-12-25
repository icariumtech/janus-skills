# Ship Schema Reference

All MCP paths are relative to `data/`. Slash convention: forward-slash only, no leading slash.

---

## MCP Path Conventions

| File | MCP Path |
|---|---|
| Mobile ship location | `ships/<ship-slug>/location.yaml` |
| Ship deckplan | `ships/<ship-slug>/deckplan.yaml` |
| 3D model build settings | `ships/<ship-slug>/model.yaml` (optional, see below) |
| Deck within ship | `ships/<ship-slug>/<deck-name>/location.yaml` (optional) |
| Ship map directory | `ships/<ship-slug>/map/` |
| Player ship location | `campaign/ship/location.yaml` |
| Player ship identity | `campaign/ship/ship.yaml` |
| Player ship deckplan | `campaign/ship/deckplan.yaml` |

MCP read:  `read_file("ships/patrol_gunboat/location.yaml")`
MCP list:  `list_files("ships")`

---

## Slug-Pointer Model

Ships live under `data/ships/` — they are NOT nested under a galaxy body.
Instead, each ship's `location.yaml` contains `system_slug` and `body_slug` pointer fields
that tell the data loader where to inject the ship in the galaxy tree.

The data loader:
1. Loads `orbit_map.yaml` (moons only) for the target planet.
2. Scans the planet's direct children (permanent installations).
3. Scans `data/ships/` for ships whose `body_slug` matches this planet.
4. Merges all three into the final orbit map response.

**To move a ship:** Edit only its `location.yaml` pointer fields — no directory move required.

---

## location.yaml (mobile ship — orbit-injected)

Located at `data/ships/<ship-slug>/location.yaml`.

| Field | Type | Required | Note |
|---|---|---|---|
| `name` | string | yes | Display name |
| `type` | string | yes | Must be `"ship"` |
| `description` | string | no | Narrative description |
| `status` | enum | no | `OPERATIONAL \| ACTIVE \| INACTIVE \| UNKNOWN` |
| `parent_type` | enum | yes (orbit) | `orbit \| surface` — determines injection category |
| `body_slug` | string | yes (orbit) | Lowercase-hyphenated, exact match to planet directory |
| `system_slug` | string | yes (orbit) | Exact match to system directory name |
| `orbital` | mapping | no | Orbit map visualization block (see below) |
| `model` | string | no | 3D ship model, path relative to this directory (normally `model.glb`). A map with a `model.glb` shows the Blender model in 3D; a map without one gets the browser-built ship. 3D is behind the server environment setting `JANUS_DEV_3D` (exactly `True`, default off, `.glb` maps included, so with it off every map is 2D); there is no GM button. Must be an existing `.glb` inside `data/` - see P6 |

Without an `orbital:` block the ship is loaded into the tree but does NOT appear as an
orbiting object on the orbit map.

### `orbital` block

| Field | Type | Note |
|---|---|---|
| `radius` | float | Distance from planet centre (arbitrary units) |
| `period` | float | Animation period (higher = slower) |
| `angle` | float | Starting angle in degrees |
| `inclination` | float | Orbital plane tilt in degrees |
| `size` | float | Icon size |
| `icon_type` | enum | `ship \| station \| shipyard` |

---

## location.yaml (player ship — `campaign/ship/`)

Minimal required fields for the campaign player ship:

| Field | Type | Note |
|---|---|---|
| `name` | string | Ship display name |
| `type` | string | `"ship"` |
| `slug` | string | Unique identifier slug |
| `status` | string | Operational status |
| `model` | string | Optional 3D ship model, same as the mobile-ship field |

The player ship identity and systems live in `campaign/ship/ship.yaml` (not documented here —
see `get_data_schema()` for the full `ship.yaml` field set).

---

## Common Pitfalls

- **P1 — Slug case:** `body_slug` and `system_slug` are free-text strings. A case mismatch
  or spelling error silently prevents the ship from appearing on the orbit map.
  `body_slug: tau-ceti-F` will NOT match directory `tau-ceti-f`. Always lowercase with hyphens.
- **P5 — body_slug planet only:** `body_slug` resolves against direct children of system nodes
  (planets only — NOT moons). If the user provides a moon slug, warn them: the injection will
  silently fail. Only top-level bodies (planets, direct system children) are valid `body_slug`
  targets. Example: use `tau-ceti-f` (planet), not `verdant` (moon orbiting tau-ceti-f).
- **P6 - model is exported from the Blender master, not authored:** `model.glb` is exported from the
  Blender master `data/ships/<slug>/ship.blend` (git-ignored, an authoring file) by
  `tools/blender/ship.sh export <slug>`, after `ship.sh import <slug>` seeds or refreshes it from
  `deckplan.yaml` (janus-console repo, needs Blender). Skills must not write or invent `.glb` or `.blend`
  files; only set `model: model.glb` when the file already exists. A missing or non-`.glb` path is ignored
  with a server warning (the map then gets the browser-built ship instead). A stale model is detected by the
  geometry fingerprint stamped into the glb (Phase 44).

---

## model.yaml (optional 3D build settings)

Located at `data/ships/<ship-slug>/model.yaml`. Read by `ship.sh import` (everything below) and by the
app (only `deck_spacing` and `accents`, see the `model_settings` payload). The app reads it with
`yaml.safe_load`, only from a regular file inside the data directory, at most 256 KB; a missing,
unreadable or invalid file gives defaults with one server warning and never blocks the location.
Everything the deckplan can't express about the 3D model. Grid units (1 cell = 1 m); `y` runs
bow -> stern in deckplan grid coordinates; `z` is metres above the lowest deck's floor.

| Field | Type | Read by | Note |
|---|---|---|---|
| `deck_spacing` | number | Read by the app and Blender | Floor-to-floor height (default 3.2) |
| `room_height` | number | Blender only | Interior height the default hull wraps (default 2.4) |
| `accents` | map room_id -> `room \| corridor \| amber \| hazard` | Read by the app and Blender | Colour override per room. Players receive the accents of rooms they can see only |
| `hull_profile` | mapping | Blender only | Hard-surface hull from a side profile (replaces the default lofted hull and the deck-only hull modules): `stations` `[[y, z_bottom, z_top(, half_width)], ...]`, `chamfer` (0.3), `margin` (1.0), `ignore_rooms` (glob list). The browser builds no profile hulls. First-import starter hull: used only when `ship.blend` is first created; a profile too small for the room floors is refused (the message names deck, room and amount), it is never grown silently |
| `engines` | list | Blender only | Every engine, one list: `{name, kind: cylinder, x, y, z, radius, length, nozzle_y?}` (default hull) or `{name, kind: pod, x, y0, y1, z, r, ring?: {y, r, tube}}` (a tapered chamfered loft with an outline and an optional upright ring; with or without a `hull_profile`). `kind` is required; a legacy `nacelles` key is refused |
| `hull_rings` | list | Blender only | Default-hull cross-section override (rarely needed) |

`hull_profile`, `engines`, `hull_rings` and `room_height` are Blender only: the app never
forwards them to the browser, which builds only a default stacked-shell hull.

### `model_settings` payload

The encounter payload carries `location_data.model_settings` (the GM all-decks listing carries the same
block with every accent, plus `doors` per deck):

| Key | Note |
|---|---|
| `deck_spacing` | From `model.yaml`; absent when unset or unusable (NaN, infinity, list, mapping, over 64 characters of text) |
| `grid_center` | `[x, y]`, computed by the server over every room outline and hull vertex of the whole location, so every viewer centres the ship on the same point |
| `accents` | `room_id -> room \| corridor \| amber \| hazard`; `{}` when there is no `model.yaml` |

The campaign ship carries the same block on every player and GM payload (BRIDGE, STATUS and the rest) as
`ship_deck_data.model_settings` (keys `grid_center`, `accents`, and `deck_spacing` when set), read from
`data/campaign/ship/model.yaml`. It is built per request: `accents` are filtered with the same owner-ruled fog
map as the ship-deck POIs, so a room the fog hides never has its accent sent. No room is filtered out, so
players see every ship room on the 3D maps. A missing or unreadable `model.yaml` gives `grid_center` plus
`accents: {}`. The block is never part of `ship_deck_all_decks`.

| Payload key | Note |
|---|---|
| `ship_deck_data.model_settings` | Campaign ship only: `{grid_center, accents, deck_spacing?}`, per request, fog-filtered accents |

- **P7 - hull_profile must already contain the floors:** `hull_profile` stations must already contain the
  room floors plus `margin`; a station that is too small is refused with the deck, room, side and deficit,
  because derived widths are the only thing the tool fills in. Rooms matching `ignore_rooms` (e.g. pods
  reached by a corridor) are not checked.

- **P8 - invalid deck_spacing:** the browser validates `deck_spacing` itself; a missing, non-numeric or
  non-positive value falls back to 3.2.

- **P9 - ship_deck_data.model_settings is not in the cached ship deck:** the 30 second ship-deck cache holds
  exactly `ship_deck_data`, `ship_deck_total_decks` and `ship_deck_all_decks`; `model_settings` is added to
  `ship_deck_data` per request. A client reads it from `ship_deck_data.model_settings`, never from a deck entry
  of `ship_deck_all_decks` or `current_deck`.

---

## Example

Based on `data/ships/patrol_gunboat/location.yaml`:

```yaml
name: "USCSS Patrol Gunboat"
type: "ship"
description: "Colonial patrol vessel on standby"
status: "OPERATIONAL"
model: model.glb

parent_type: orbit
body_slug: tau-ceti-f
system_slug: tau-ceti

orbital:
  radius: 32
  period: 90
  angle: 135
  inclination: 0
  size: 1.5
  icon_type: ship
```
