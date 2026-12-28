# 195maps

Map data repository for the **195Maps** Android app.

The catalog (`catalog.json`) is organised by country and its first-level regions
(oblasts, states, provinces, departments, …): continents → countries → regions.
Each region is published as a ZIP pack (`map.pmtiles` + `search.db`) in GitHub Releases;
the app downloads only the regions the user chooses.

Map data © OpenStreetMap contributors, licensed under ODbL 1.0. See [LICENSE](LICENSE)
and [NOTICE.md](NOTICE.md).

- `catalog.json` — folders (continents/countries) and downloadable region entries.
- `outlines.json` — simplified region outlines used by the app to detect the region
  the user is currently in (kept separate so `catalog.json` stays small).
