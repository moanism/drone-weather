# Airspace card

The airspace card checks the chosen spot against `airspace-il.geojson`, a copy of the
Civil Aviation Authority of Israel zone list (AIP domestic section A-17: prohibited,
restricted and danger areas, small-drone areas, and the national parks appendix).
It also asks aviationweather.gov for airports within about 12 km and flags anything
closer than 2 km to a runway. A 50 m height-limit card is shown for spots in Israel.

The file covers fixed zones only. Temporary closures (NOTAMs) and emergency flight bans
are not in it, so DronesIL stays the final check before each flight.

## Zone file format

GeoJSON FeatureCollection. Top level: `source`, `edition` (e.g. "2/26"),
`effective` (date), `coverage` ([[south, west], [north, east]]), `features`.

Each feature's `properties`:

| field | meaning |
|---|---|
| `id` | designator, e.g. `02LLP` |
| `name` | area name |
| `kind` | `prohibited`, `drone`, `park` (no-fly) or `restricted`, `danger` (caution) |
| `lower`, `upper` | `{ "m": metres, "ref": "GND" or "AMSL" }` (convert feet × 0.3048) |
| `radiusM` | circle radius in metres, when the geometry is a `Point` |
| `hours` | active hours as written, optional |

Geometry is a `Polygon`/`MultiPolygon` ([lon, lat] in WGS-84, ring closed) or a
`Point` centre with `radiusM`. A zone whose lower limit is more than 50 m above the
ground (using Open-Meteo's ground elevation for AMSL limits) is ignored.

Update the file and `edition`/`effective` each time the authority publishes a new A-17.
