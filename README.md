# obsidian-map-bases

An [Agent Skill](https://agentskills.io/specification) for creating and editing **[Obsidian Bases map views](https://obsidian.md/help/bases/views/map)** — `.base` files that plot your notes as interactive markers on a map.

Point it at a folder or tag of notes that carry `coordinates`, and it builds a map view: pins styled by Lucide `icon` and CSS `color`, popups with the fields you choose, links out to Google/Apple Maps, and your choice of map tiles.

## Requirements

- **Obsidian 1.10+**
- The **Maps** community plugin, installed *and* enabled (it's a separate official plugin, id `maps` — not core). Without it, a `type: map` view won't render.

## When it's useful

The skill activates when you're plotting places from notes — a travel/food map, geocoded locations, anything with `coordinates` — or when you mention map views, markers, pins, or the Maps plugin while working in Obsidian.

It covers the map-specific pieces: marker frontmatter, the `type: map` view schema, filtering which notes become markers, formula-driven icons/colors, map tiles, and external map links. For general `.base` syntax (filters, formulas, table/cards/list views) it complements the broader `obsidian-bases` skill — everything there applies to a base that contains a map view too.
