# Palau — OpenStreetMap places and cities

The named places and the cities of **Palau** (PW), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 1,127 places in 1 part(s) of this repository
- 58 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **0 cities**, **3 towns** and 55 smaller settlements, 58 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Koror | town | 7.3433 | 134.4767 |
| Melekeok | town | 7.4954 | 134.6368 |
| Ngereklmadel | town | 7.4882 | 134.4846 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
