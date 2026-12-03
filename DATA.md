# Open data: what is here and how to get it

All data in `data/` is licensed **ODbL 1.0** (see `DATA-LICENSE.md`).
Every file is plain JSON. No account, key or proprietary software is needed.

## How to download

- Clone: `git clone https://github.com/rrmlogs8896/arcroad-open`
- Single file: use the "Raw" button on any file in GitHub, or
  `https://raw.githubusercontent.com/rrmlogs8896/arcroad-open/main/data/<path>`
- Rebuild from source: run the pipeline in `pipeline/` against an OpenStreetMap
  extract (Geofabrik) with the tests in `tests/`.

## Files

| Path | What it is | Key fields |
|---|---|---|
| `data/field/YYYY-MM-DD-results.json` | Results of each checking day: candidate places and what the check found | place id, direction, evidence grade (see `docs/METHOD-evidence.md`), distances in metres |
| `data/field/field_day_1_stops.json` | The seeded random sample of model points checked on field day 1, with controls | `id`, `a` and `b` as [lat, lon] model points on each carriageway, `map_gap_m` |
| `data/field/effort.json` | Effort and cost behind the results | km by day, how each distance was measured, cost lines and their basis |
| `data/field/hotspots.json` | Pre-registered hotspot candidates | see `docs/PREREG-hotspots.md` |
| `data/loop/gates.json` | Pass and fail gates written before a run | gate name, threshold, date written |
| `data/officials/` | Which public body owns each road, for the letter kit | road, owner body, public contact page |
| `data/verify/` | Remote cross-checks of candidates | check, source, result |
| `data/world/sample_cities.json` | Desk research for other cities; nothing collected yet | city, bbox, problem, metric, sources |

Coordinates are points on the public road model. They are never anyone's
home, start point or route.

## How to read it

- Every high detour number is a **candidate** until a drive or an independent
  source confirms it. The evidence grade says which.
- Distances are driving distances on the map, not travel times.
- OpenStreetMap coverage in Hyderabad is incomplete, so a missing road on the
  map can look like a detour that does not exist.

## Not included, on purpose

- Raw photos and GPS recordings, which could reveal people or routes.
- Any output derived from Google Earth Engine. That work is done under
  Earth Engine's noncommercial terms and is not openly licensable, so it stays
  out of this repository.
