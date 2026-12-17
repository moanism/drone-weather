# Airspace card

The airspace card checks the chosen spot against `airspace-il.geojson`, a copy of the
Civil Aviation Authority of Israel zone list (AIP domestic section A-17, edition 2/26,
26 Nov 2026): appendix B (prohibited, restricted and danger areas), appendix C (drone
no-fly areas LLU01 to LLU73) and appendix D (tethered balloons), 143 zones. Added from
OpenAIP's Israel airspace file (openaip.net, CC BY-NC 4.0, `source: "OpenAIP"`): control
zones (Ben Gurion, Haifa, Herzliya, Ramat David, Rosh Pina, Eilat), aerodrome traffic zones,
gliding sectors and the firing areas A-17 lists only in ENR 5.1. 172 zones in all.
It also asks aviationweather.gov for airports within about 12 km and flags anything
closer than 2 km to a runway. A 50 m height-limit card is shown for spots in Israel.

Not in the file, so DronesIL stays the final check before each flight:

- National parks, nature reserves and nesting sites (appendix E). The PDF lists them
  without coordinates; their outlines are only in the authority's map layers.
- Firing area LLR309 (not in OpenAIP either), and control zones of air bases that
  OpenAIP doesn't list.
- Temporary closures (NOTAMs) and emergency flight bans.

Shapes drawn approximately (see each zone's `note`): LLD28 is drawn as the full north
half circle (the cut along road 4 is left out, so it is a little larger); LLR27 follows
the Egypt border as a straight line; LLD29's centre came from a garbled line; LLP16 has
one row moved and LLP12 reordered into a plain outline; LLU22's second area is closed back
to the first. Where OpenAIP and A-17 disagree (LLR30, LLR801, LLP21, LLP173), A-17 edition
2/26 is used, since OpenAIP's copies look older.

## Zone file format

GeoJSON FeatureCollection. Top level: `source`, `edition` (e.g. "2/26"),
`effective` (date), `missing` (what the file leaves out), `coverage` ([[south, west], [north, east]]), `features`.

Each feature's `properties`:

| field | meaning |
|---|---|
| `id` | designator, e.g. `LLP02` |
| `name` | area name |
| `kind` | `prohibited`, `drone`, `park`, `ctr`, `atz` (no-fly) or `restricted`, `danger` (caution) |
| `lower`, `upper` | `{ "m": metres, "ref": "GND" or "AMSL" }` (feet × 0.3048); `upper` null means unlimited |
| `radiusM` | circle radius in metres, when the geometry is a `Point` |
| `hours` | active hours as written, optional |
| `note` | how the shape was drawn, when it is approximate |

Geometry is a `Polygon`/`MultiPolygon` ([lon, lat] in WGS-84, ring closed) or a
`Point` centre with `radiusM`. A zone whose lower limit is more than 50 m above the
ground (using Open-Meteo's ground elevation for AMSL limits) is ignored.

Update the file and `edition`/`effective` each time the authority publishes a new A-17.
