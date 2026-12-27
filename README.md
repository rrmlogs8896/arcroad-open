# arcroad

> Independent citizen project, not official and not advice. Read the [disclaimer](DISCLAIMER.md) before using the figures.

*Working title in earlier documents: Hyderabad Mobility Atlas (HMA).*

Measuring what road geometry costs the people who live beside it, from open data,
with the method published so any claim can be checked.

## The question

A destination 400 m away across a divided highway can cost 4 km of driving, because the
nearest legal median opening is far off. Highway engineering optimises for movement
along a corridor. Nobody measures what that costs the people trying to cross it — so
nobody is accountable for it.

**Detour Index** = shortest legal driving distance ÷ straight-line distance, measured
from a point on a divided arterial to the far kerb.

## What this measures, and what it does not

- **Distance and geometry only. Never travel time.** Congestion and construction are
  deliberately absent. A median will still be there after the roadworks finish; that is
  what makes the claim survive "wait for 2028".
- **What OpenStreetMap records, not what exists on the ground.** Hyderabad's OSM
  coverage is thin (see the Phase 1 coverage audit). A missing service-road link looks
  exactly like a severed neighbourhood. Every high-DI point is a **candidate to verify**,
  not a finding.
- **Nothing about walking.** OpenStreetMap does not hold usable pedestrian data for
  Hyderabad — 407 recorded crossings and 212 footbridges across a metro area of
  roughly ten million, with zero within 400 m of Abids or Secunderabad station.
  Absence in the map is not absence on the ground. Every claim here is about driving.
- **No personal data.** Phases 1–4 hold none at all: no accounts, no location
  permission, no identifying analytics. Enforced by `tests/test_privacy.py`.

## Layout

```
pipeline/     importable code — the source of truth
  geometry.py   haversine, bearing, antiparallel test, zones
  filters.py    defence-attribute stripper, grade levels, oneway, divided proxy
  metrics.py    detour index, headline statistics, worst-N
  diagnostics.py  rings, sectors, gap export, clustering, stratified comparison
  directory.py  road ownership and the officials directory
  access.py     M2 access to essentials: grid, hospital layers, excess metres
tests/        unit tests, including regressions for every shipped bug
tools/        build and check scripts for the site and the data
functions/    the small server functions behind the site
web/          front end
data/         provenance records and small fixtures only, never large extracts
```

The working copy also has notebooks that display results. They are not published here
yet, and they are not the source of truth: code that lives only in a notebook cannot be
versioned, diffed, tested on push, or tied to a published number.

## Running the tests

```
pip install -r requirements.txt pytest
pytest -q
```

These tests exist because the code got it wrong in production:

| Test | The bug it locks out |
|---|---|
| `test_filters.test_flyover_overhead_is_not_across_the_road` | v0.4 paired a road with the flyover 15 m above it |
| `test_geometry.test_antiparallel_rejects_the_v04_failures` | v0.4 paired perpendicular and same-direction roads as carriageways |
| `test_metrics.test_headline_is_computed_on_the_uncensored_set` | v0.5 let a review flag censor 34% of points out of the published median |
| `test_diagnostics.test_gap_export_is_not_empty_when_the_set_contains_gaps` | v1.0 wrote a header and zero rows while 60 unreachable points sat in the set |
| `test_diagnostics.test_severity_threshold_discriminates_between_core_and_periphery` | a threshold of 5.0 labelled 77% of the core city severe |
| `test_diagnostics.test_small_groups_are_marked_inadequate_not_silently_ranked` | v0.9 topped a sector ranking with a median computed over twenty points |
| `test_diagnostics.test_edge_distance_and_centre_distance_are_nearly_collinear` | v1.0 built an edge test that could not answer its own question |

## Reporting rules

1. Every number traceable to a named dataset, a dated extract and a commit hash.
2. Gate thresholds written **before** the run, never after seeing results.
3. Known limitations published alongside results, not buried.
4. A dramatic number that supports the project's thesis gets **more** scrutiny, not
   less. v0.4 produced exactly such a number and it was wrong.
5. Before a test runs, state the hypothesis, the most likely competing explanation,
   and what result would distinguish them. A test that cannot separate the two is
   not run until it can. Added 25 Oct 2026 after this was broken three times in one
   day.

## Road Safety Hackathon 2027 (IIT Madras CoERS), Theme 02

This section maps the repository to the eight README parts the hackathon asks for.

**Live site:** https://arcroad.org

### 1. Theme and problem
Theme 02, protecting two-wheeler riders and pedestrians (safe crossings). On many Hyderabad corridors the median is closed for long stretches, so a rider who needs the other side of the road, sometimes only 13 m away, has to ride to the next U-turn and back: about 1.58 km in one place we measured. Long forced detours push riders into wrong-side riding and risky U-turns.

### 2. Solution overview
arcroad measures, for each place, the straight-across distance and the real distance a rider has to travel because of the closed median, checks the model against real drives under rules written down beforehand, and shows the result on a public, phone-friendly site with a cost calculator and a ranked list of where one opening, crossing or signal would save the most.

### 3. How it works
1. Find long closed stretches of median on divided roads from OpenStreetMap (`pipeline/`).
2. Measure the legal detour against the straight line (`pipeline/metrics.py`).
3. Cross-check with two open routing engines and with driven tracks, scored under pre-registered rules (`docs/PREREG-*.md`).
4. Publish with an evidence label on every figure: driven, modelled, or not comparable (`docs/METHOD-evidence.md`).

### 4. Setup and run
```
pip install -r requirements.txt pytest
pytest -q
```
The site is static HTML in `web/`. Serve it locally with `python -m http.server -d web 8000` and open http://localhost:8000.

### 5. Data and components, with costs
| Item | Source | Licence | Cost |
|---|---|---|---|
| Road network | OpenStreetMap (Geofabrik extract) | ODbL | Free |
| Buildings near gaps | Open Buildings v3 (direct download) | CC BY 4.0 | Free |
| Routing cross-checks | OSRM and Valhalla (open source) | BSD / MIT | Free |
| Hosting and night jobs | Static hosting plus a small container | n/a | Under Rs 500 a month |

No hardware is needed.

### 6. Results
- 12 directions driven. All 10 that could be scored matched the model: 7 under rules written down before driving, 3 under a rule added later.
- 2 driven directions had no model route to compare; they are reported as such, not counted as matches.
- Across Hyderabad, a night run found 2,310 median gaps, 157 longer than 1 km.

**Where it fails:**
- The model is only as good as OpenStreetMap; a missing link looks like a long detour. Every undriven figure is labelled modelled.
- It measures distance, not time, and says nothing about walking.
- Building counts are grid estimates, not counts of homes.
- 3 of the 10 matches rely on a rule added after the drives.

### 7. Demo and pitch
- Pitch deck and written idea: submitted with the entry on Unstop.
- Demo: the live site at https://arcroad.org, starting with the field results at https://arcroad.org/field/

### 8. Team
Rohit Rao Madasu (solo): research, data, build and field drives.

## Licence and attribution

Two licences, because two different things live here. **Code is MIT** (`LICENSE`).
**Data is ODbL 1.0** (`DATA-LICENSE.md`), inherited from OpenStreetMap.

> Map data © OpenStreetMap contributors (ODbL). Measurements by arcroad (ODbL).

arcroad is an independent citizen project. It is not affiliated with GHMC, HMDA, NHAI, the
Government of Telangana, or any political party.

## Digital public good

arcroad is built to meet the Digital Public Goods Standard.

| What a reviewer needs | Where it is |
|---|---|
| Purpose and the SDGs it serves | This README; SDG 11.2, 3.6, 9.1 and 11.3 |
| Open licences | `LICENSE` (MIT) and `DATA-LICENSE.md` (ODbL 1.0) |
| Ownership | `GOVERNANCE.md` |
| Platform independence | `PLATFORM.md` |
| Documentation and data | `docs/`, `DATA.md` |
| Privacy and law | `PRIVACY.md`, https://arcroad.org/privacy/ |
| Content and conduct | `CONTENT-POLICY.md`, `CODE_OF_CONDUCT.md` |
| Security | `SECURITY.md` |
