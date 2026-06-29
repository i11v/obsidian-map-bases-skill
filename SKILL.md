---
name: obsidian-map-bases
description: Create and edit Obsidian Bases map views (.base files) that plot notes as interactive map markers. Use when building a map of places from notes, plotting coordinates/locations, working with the Maps plugin, or when the user mentions map view, markers, pins, coordinates, or geocoded notes in Obsidian. Complements the broader obsidian-bases skill, which covers table/cards/list views, filters, formulas, and general .base syntax.
---

# Obsidian Map Bases Skill

A map view plots each note that has coordinates as a marker on an interactive map. This skill covers the map-specific pieces. For general `.base` syntax (filters, formulas, properties, summaries, table/cards/list views) use the `obsidian-bases` skill — everything there also applies to a base that contains a map view.

## Prerequisites

- **Obsidian 1.10+**.
- **The Maps community plugin must be installed AND enabled.** It is a separate official community plugin (id `maps`), not core. Without it, a `type: map` view will not render.
  - Install via Settings → Community plugins → Browse → "Maps", or `obsidian://show-plugin?id=maps`.
  - Enabled plugins are listed in `.obsidian/community-plugins.json`. If you add `"maps"` to that array while Obsidian is running, reload/restart Obsidian for it to take effect.

## Workflow

1. **Give notes coordinates.** Each note that should appear as a marker needs a `coordinates` property (and usually `icon`, `color`, and a `tag` for filtering). See [Marker note frontmatter](#marker-note-frontmatter).
2. **Create the `.base` file.** Add `filters` to select the marker notes (by folder or tag).
3. **Add a map view** with `type: map` and point `coordinates`/`markerIcon`/`markerColor` at the relevant properties.
4. **Validate** the YAML and confirm every coordinate is a real `lat, lng` within plausible bounds.
5. **Test in Obsidian.** Open the base; switch to the map view. If markers are missing, see [Troubleshooting](#troubleshooting).

## Marker note frontmatter

Each marker is a note. Minimum is `coordinates`; the rest controls appearance and filtering.

```yaml
---
coordinates:
  - "48.85837"   # latitude
  - "2.294481"   # longitude
icon: "landmark"          # any Lucide icon name
color: "red"              # any CSS color: named, hex, rgb(), or var(--color-red)
tags:
  - places                # used to filter markers in the base
---
```

### Coordinate formats

Coordinates are stored as **latitude, longitude**. The Maps plugin accepts either:

```yaml
# Text property
coordinates: "51.5074, -0.1278"

# List property (two quoted strings)
coordinates:
  - "51.5074"
  - "-0.1278"
```

If you store latitude and longitude as **separate** properties, combine them with a formula property defined as an array, then use that formula as the marker coordinates:

```yaml
formulas:
  coords: "[latitude, longitude]"
```

Tip: in Obsidian's map, right-click a location → **Copy coordinates** to grab an exact `lat, lng` to paste into a note.

### Icons

`icon` takes any name from the [Lucide library](https://lucide.dev/icons/) — e.g. `utensils`, `coffee`, `croissant`, `cake-slice`, `cookie`, `fish`, `sandwich`, `beer`, `wine`, `soup`, `ice-cream-cone`, `egg`, `landmark`, `bed`, `camera`, `tree`, `mountain`.

### Colors

`color` accepts any valid CSS value: named (`red`), hex (`#e86a92`), `rgb(0,0,0)`, or an Obsidian theme variable like `var(--color-red)` (also `--color-orange/yellow/green/cyan/blue/purple/pink`). Theme variables adapt to light/dark mode, so prefer them for consistency.

## Map view schema

```yaml
views:
  - type: map
    name: Map
    order:                    # properties shown in the marker popup / side list
      - file.name
      - dish
      - area
    coordinates: note.coordinates   # REQUIRED: the marker-coordinates property
    markerIcon: note.icon           # property OR formula providing a Lucide icon
    markerColor: note.color         # property OR formula providing a CSS color
    defaultZoom: 12                 # initial zoom level
```

Map-specific view keys:

| Key | Purpose |
|-----|---------|
| `coordinates` | Property holding `lat, lng` for each marker. **Required** for pins to show. |
| `markerIcon` | Property or `formula.X` resolving to a Lucide icon name. Optional. |
| `markerColor` | Property or `formula.X` resolving to a CSS color. Optional. |
| `defaultZoom` | Initial zoom (roughly: 12 = city, 15 = neighbourhood, 18 = street). Optional. |

These can also be set via the view-settings UI (gear icon) instead of by hand — selecting them there writes the same keys into the `.base`.

### Filtering markers

Pick which notes become markers with global or per-view filters (standard `.base` filter syntax):

```yaml
# By folder
filters:
  and:
    - file.inFolder("24 Travelling/London/Places")

# By tag
filters:
  and:
    - file.hasTag("places")
```

## Formula-driven icons and colors

To style markers by a note's *type* rather than per-note, link each marker to a "type" note that carries the `icon`/`color`, then resolve it with a formula:

```yaml
formulas:
  Type icon: list(type)[0].asFile().properties.icon
  Type color: list(type)[0].asFile().properties.color
views:
  - type: map
    name: By type
    coordinates: note.coordinates
    markerIcon: formula.Type icon
    markerColor: formula.Type color
```

(Here each marker note has `type: "[[Restaurants]]"`, and the `Restaurants` note holds `icon: utensils`, `color: red`.)

## Map tiles (background)

The **Map tiles** setting accepts most raster/vector tile or TileJSON URLs. Free [OpenFreeMap](https://openfreemap.org/) styles:

| Name | URL |
|------|-----|
| Dark | `https://tiles.openfreemap.org/styles/dark` |
| Positron | `https://tiles.openfreemap.org/styles/positron` |
| Liberty | `https://tiles.openfreemap.org/styles/liberty` |

Other hosted options with free tiers: MapTiler, Mapbox. Customize styles with Maputnik; self-host with Protomaps.

## Linking to external map services

Add a popup link to Google/Apple Maps with a formula property:

```yaml
formulas:
  # Google Maps search by note name
  gmaps: 'link("https://www.google.com/maps/search/" + file.name.replace(" ", "+"), "Google Maps")'
  # Apple Maps pin from coordinates
  amaps: 'link("https://maps.apple.com/?ll=" + coordinates[0] + "," + coordinates[1], "Apple Maps")'
```

For a stable Apple Maps *place* card, store the place's own URL (`https://maps.apple.com/place?place-id=...`) as a property instead of generating it.

## Complete example — a places/food map

`London Food.base`:

```yaml
filters:
  and:
    - file.inFolder("24 Travelling/London/Places")
properties:
  file.name:
    displayName: Place
  note.dish:
    displayName: Dish
  note.area:
    displayName: Area
  note.address:
    displayName: Address
  note.maps:
    displayName: Apple Maps
views:
  - type: map
    name: Map
    order:
      - file.name
      - dish
      - area
    coordinates: note.coordinates
    markerIcon: note.icon
    markerColor: note.color
    defaultZoom: 12
  - type: table
    name: List
    order:
      - file.name
      - dish
      - area
      - address
      - maps
    sort:
      - property: area
        direction: ASC
```

A matching marker note (`24 Travelling/London/Places/Kipferl.md`):

```yaml
---
tags:
  - places
  - london
dish: "Sachertorte"
area: "Islington"
address: "20 Camden Passage, N1 8ED"
coordinates:
  - "51.5351485"
  - "-0.1034749"
icon: "cake-slice"
color: "var(--color-pink)"
maps: "https://maps.apple.com/?q=Kipferl&ll=51.5351485,-0.1034749"
---
```

### Embedding the map in a note

```markdown
![[London Food.base#Map]]     <!-- a specific view by name -->
![[London Food.base]]         <!-- default view -->
```

## Troubleshooting

- **Map is blank / no tiles**: the Maps plugin needs Obsidian 1.10+; update the Obsidian installer version. Optionally set a Map tiles URL (above).
- **No `map` option in the view-type menu**: the Maps plugin isn't enabled. Enable it in Community plugins.
- **Markers don't appear**: (1) the view has no **marker coordinates** property set — set `coordinates:` in the view; (2) the filter excludes the notes — verify the folder/tag; (3) a note's `coordinates` is malformed — must be `lat, lng` (text) or a two-item list of quoted strings; (4) lat/lng are swapped (latitude first) or out of range.
- **Wrong pin location**: latitude and longitude reversed, or coordinates are a low-precision/area centroid. Right-click the correct spot → Copy coordinates and replace.
- **YAML errors**: quote strings containing `:`, `,`, `()`, `#`, etc. (e.g. `color: "var(--color-red)"`, the `maps:` URL). Wrap formulas that contain double quotes in single quotes.

## References

- [Map view — Obsidian Help](https://help.obsidian.md/bases/views/map)
- [Maps plugin (source + examples)](https://github.com/obsidianmd/obsidian-maps)
- [Lucide icons](https://lucide.dev/icons/)
- `obsidian-bases` skill — general `.base` syntax, filters, formulas, and other view types.
