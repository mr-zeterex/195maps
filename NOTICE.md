# NOTICE - attribution and license

## Map data

Map data in this repository is derived from:

- **OpenStreetMap** - © OpenStreetMap contributors, https://www.openstreetmap.org/copyright
- **Protomaps Basemap** (daily builds of OpenStreetMap data) - https://protomaps.com

The databases and derivative databases are made available under the
**Open Data Commons Open Database License (ODbL) 1.0**:
https://opendatacommons.org/licenses/odbl/1-0/

The full license text is in [`LICENSE`](LICENSE).

## Files covered by ODbL 1.0

- `catalog.json` and other catalog or index files in this repository;
- every release asset `*.zip`, including `map.pmtiles`, `search.db` and any other
  extracted, converted or indexed map data inside the archives.

## Modifications

The map data was extracted from Protomaps Basemap by the 195Maps publisher: one pack
per first-level administrative region of a country (oblast, state, province, region,
department, etc.), clipped to the region polygon with `pmtiles extract --region`. The
search index (`search.db`) was generated from the resulting vector tiles. These are
derivative databases of the OpenStreetMap/Protomaps database and are offered under
ODbL 1.0.

No technical measures restrict the rights granted by ODbL 1.0 to recipients of
these files.

## Other data

- Administrative region boundaries, bboxes and names (plus the simplified
  `outlines.json`): **Natural Earth** 10m admin-1 states/provinces and admin-0
  countries (public domain), https://www.naturalearthdata.com/about/terms-of-use/

## Software

The 195Maps application and publisher source code are not part of this
repository and are not licensed under ODbL. The ODbL applies to the map data
and databases listed above, not to the application code.
