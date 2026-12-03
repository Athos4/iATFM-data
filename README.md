# iATFM-data

This repository publishes the reference data used by iATFM for IVAO traffic forecasts, regulation calculations and map coverage. The server follows the `main` branch. [Application and deployment guide](https://github.com/Athos4/iATFM#run)

## Where to make a change

| To change | Edit |
| --- | --- |
| Which online controller owns an elementary sector (ES) | The family's `<family>_es.json` under [families](data/eurocontrol-iatfm/families). |
| ES geometry or vertical limits | The unit's `sectors/data.json`. Each block supplies a polygon and altitude limits in feet. |
| Traffic volume (TV), capacity or flow filters | The unit's `volumes/data.json`, or `level-restrictions/data.json` for level-restriction TVs. |
| Airport group membership | The catalogue's `airport-groups/data.json` partitions and the supplemental [airport groups](data/airport_group). |
| An airport's responsible FMP | [Airport ownership corrections](data/fmp-airport-owners.json). Include the source and reason for each correction. |
| Navigation fixes, airports or procedures | The split X-Plane files under [navdata](data/navdata). |

The [runtime manifest](data/eurocontrol-iatfm/manifest.json) lists the partitions the server reads. Unit exports can share geometry or TV definitions. When editing a shared definition, check its other copies for consistency. For TV counting, IN selects traffic, EX excludes matching traffic, and EM keeps matching traffic in the count while exempting it from a CTOT imposed by that TV.

## Edit sector ownership

Open the owning family's file, for example [LSAZ_es.json](data/eurocontrol-iatfm/families/LSAZ/LSAZ_es.json). Find the ES by its exact `id` and edit `positionPriority`. Put the most specific callsign first. The first connected position in that order owns the sector. An empty priority list keeps the ES registered.

Keep each ES identifier in one family file. To transfer an ES, move the whole entry with its ordered callsigns. When adding the first ES for a family, create `families/<family>/<family>_es.json` and add its path to `datasets.sector-position-priority` in the manifest. When removing the last ES, remove both the empty file and its manifest entry.

## Check and publish

From the repository root, validate an edited JSON file before committing. For example, on Linux or macOS run:

```sh
python3 -m json.tool data/eurocontrol-iatfm/families/LSAZ/LSAZ_es.json > /dev/null
```

With reference-data sync enabled, iATFM checks GitHub at startup and every 24 hours. It stages the catalogue, navdata, airport groups and airport ownership corrections together, validates them, then loads the revision into memory. Look for the commit SHA and `loaded in memory` in the server logs. Local regulations, TOBT, permissions, CASA settings and weather caches are managed by the running instance. [Server synchronisation instructions](https://github.com/Athos4/iATFM#daily-reference-data-synchronisation)
