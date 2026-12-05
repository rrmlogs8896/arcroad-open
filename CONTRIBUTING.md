# Contributing to arcroad

arcroad measures how far people must drive to reach a place just across a
divided road. It started in Hyderabad. With your help it can cover your city.

Everything here is open: code under MIT, data under ODbL 1.0. Please read
CODE_OF_CONDUCT.md first. Short version: report the road, never the person.

## Ways to help (easiest first)

1. Report a change on the ground. A median opening that was opened, closed
   or moved. Open an issue with the "Road change" template.
2. Check a candidate. Every high detour in the data is a candidate until
   someone confirms it. Pick one near you, look at it in person or on open
   street imagery, and report what you found with the "Candidate check" template.
3. Add your city. Run the pipeline for a city that is not covered yet and
   send the results as a pull request. Steps below.
4. Fix or improve code. Look for issues labelled "good first issue".

## Add your city

You need Python 3.11 and osmium-tool. Set up:

    git clone https://github.com/rrmlogs8896/arcroad-open
    cd arcroad-open
    pip install -r requirements.txt rasterio shapely pytest
    pytest -q

1. Open an issue with the "Add a city" template first, so two people do not
   work on the same city.
2. Add your city to the city list in tools/multicity_collect.py, following
   the way existing cities are defined (name, bounding box, Geofabrik region).
   Check the box against the city's official boundary.
3. Run it:

       python tools/multicity_collect.py <your_city> --out out --cache cache --detour

4. Read the MANIFEST it writes. Everything it produces is a CANDIDATE.
5. Open a pull request with the city entry and a short note: what you ran,
   the extract date, and anything that looked wrong.

The maintainer reviews every pull request before it is merged. Large data
files are not committed: the pipeline rebuilds them from OpenStreetMap.

## Rules that keep this project safe and honest

- No personal data. Never add anyone's home, start point, daily route,
  travel times, face, vehicle number or phone number, including your own.
  tests/test_privacy.py must pass.
- Candidates are not findings. Never describe a modelled detour as
  confirmed. The evidence grades are in docs/METHOD-evidence.md.
- Open data only. OpenStreetMap and other openly licensed sources. Do not
  add data from Google Maps or any source whose terms forbid reuse.
- Write the test first. Method changes are written down before the run
  (docs/PREREG-*.md). A fixed bug gets a test named after the failure.
- Licences. By contributing you agree your code is released under MIT and
  your data under ODbL 1.0, with credit to OpenStreetMap contributors.

## Credit

Every merged contributor is thanked by name (or handle) in the release notes
and on the project's credits page, unless you ask not to be named.

Questions: open an issue, or email hello@arcroad.org.
