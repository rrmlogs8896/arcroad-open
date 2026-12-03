# Platform independence

arcroad has no mandatory closed component. Every hosted service it uses today
can be replaced with an open alternative without changing the method or data.

| Part | Used today | Licence | Open alternative, with minimal change |
|---|---|---|---|
| Analysis pipeline | Python, osmium, numpy, pandas, scipy | Open source | Runs on any machine with Python 3 |
| Source map data | OpenStreetMap via Geofabrik | ODbL | Any OSM mirror or planet extract |
| Map display | MapLibre GL JS (self-hosted) | BSD-3 | Same library on any host |
| Map tiles | OpenFreeMap | Open, OSM-based | Self-hosted tiles with Planetiler or OpenMapTiles |
| Static website | Cloudflare Pages | Hosting service | Any static host (GitHub Pages, Netlify, nginx); `web/` is plain files |
| Volunteer sign-up function | Cloudflare Pages Function (`functions/api/volunteer.js`) | Hosting service | Any serverless runtime or a small Node.js server; storage can be SQLite or PostgreSQL |
| Checks | GitHub Actions (tests, CodeQL, Dependabot) | Hosting service | Same commands run locally with `pytest -q`, or in any CI |

Exported data is plain JSON (see `DATA.md`), so nothing is locked to a vendor.
