# iATFM-data

This repository publishes the reference data used by iATFM for IVAO traffic forecasts, regulation calculations and map coverage. The server follows the `main` branch. [Application and deployment guide](https://github.com/Athos4/iATFM#run)

## Where to make a change

| To change | Edit |
| --- | --- |
| Which online controller owns an elementary sector (ES) | The family's `<family>_es.json` under [families](data/eurocontrol-iatfm/families). |
| Handoff flight level (XFL) at a route fix | The family's `<family>_xfl.json`. See [XFL file format](#xfl-file-format). |
| ES geometry or vertical limits | The unit's `sectors/data.json`. Each block supplies a polygon and altitude limits in feet. |
| Traffic volume (TV), capacity or flow filters | The unit's `volumes/data.json`, or `level-restrictions/data.json` for level-restriction TVs. |
| Airport group membership | The catalogue's `airport-groups/data.json` partitions and the supplemental [airport groups](data/airport_group). |
| An airport's responsible FMP | [Airport ownership corrections](data/fmp-airport-owners.json). Include the source and reason for each correction. |
| Navigation fixes, airports or procedures | The split X-Plane files under [navdata](data/navdata). |

The [runtime manifest](data/eurocontrol-iatfm/manifest.json) lists the partitions the server reads. Unit exports can share geometry or TV definitions. When editing a shared definition, check its other copies for consistency. For TV counting, IN selects traffic, EX excludes matching traffic, and EM keeps matching traffic in the count while exempting it from a CTOT imposed by that TV.

## Edit sector ownership

Open the owning family's file, for example [LSAZ_es.json](data/eurocontrol-iatfm/families/LSAZ/LSAZ_es.json). Find the ES by its exact `id` and edit `positionPriority`. Put the most specific callsign first. The first connected position in that order owns the sector. An empty priority list keeps the ES registered.

Keep each ES identifier in one family file. To transfer an ES, move the whole entry with its ordered callsigns. When adding the first ES for a family, create `families/<family>/<family>_es.json` and add its path to `datasets.sector-position-priority` in the manifest. When removing the last ES, remove both the empty file and its manifest entry.

## XFL file format

Place the file directly in the owning family directory, using the family code in both names: `data/eurocontrol-iatfm/families/<family>/<family>_xfl.json`. For LFFF, the filename is `LFFF_xfl.json`. The loader discovers these files by name. No manifest entry is required.

The file is a JSON array with one object per rule. Only `xfl` is required. For every filter, omitting the field or using `null` or `""` accepts all values.

The identifier filters `fix`, `adep`, `ades`, `givingSector` and `receivingSector` accept either a string or an array of strings. For example, `"ades": ["LFRI", "LFRZ"]` matches either destination. Each populated filter must match. An empty array accepts any identifier.

| Field | Accepted values and meaning |
| --- | --- |
| `xfl` | An integer flight level from 0 to 999, or an object with both inclusive bounds, such as `{"minFL": 180, "maxFL": 220}`. Both bounds are integer flight levels and the minimum must be at or below the maximum. |
| `fix` | Route fix identifier. An empty filter matches any resolved handoff fix. |
| `adep`, `ades` | Departure and destination airport identifiers, respectively. |
| `type` | `"jet"` or `"prop"`. Propeller aircraft include piston aircraft and turboprops. A specified type requires a known engine category. |
| `givingSector`, `receivingSector` | Sector IDs immediately before and after the fix in the direction of flight. Use the sector IDs from the catalogue. |
| `timeOfDay` | UTC interval in `"HH:MM-HH:MM"` format, evaluated at the estimated fix crossing. The start is inclusive and the end exclusive. An interval such as `"22:00-06:00"` crosses midnight. |
| `isWeekend` | JSON boolean. `true` selects Saturday and Sunday at the crossing in UTC. `false` selects Monday through Friday. |
| `season` | `"summer"` runs from 01:00 UTC on the last Sunday in March up to 01:00 UTC on the last Sunday in October. `"winter"` covers the rest of the year. |

The giving sector must have an assigned online controller. If the same controller owns both sectors, the rule is skipped. An identified receiving sector may be unstaffed. These checks also apply when the sector filters are empty.

When several rules match, the first compatible with the existing altitude constraints takes precedence, in filename order and then array order. The vertical profile shows the XFL bounds with blue arrows. For an exact level, both arrows appear at the same altitude.

## Check and publish

From the repository root, validate an edited JSON file before committing. For example, on Linux or macOS run:

```sh
python3 -m json.tool data/eurocontrol-iatfm/families/LSAZ/LSAZ_es.json > /dev/null
```

With reference-data sync enabled, iATFM checks GitHub at startup and every 24 hours. It stages the catalogue, navdata, airport groups and airport ownership corrections together, validates them, then loads the revision into memory. Look for the commit SHA and `loaded in memory` in the server logs. Local regulations, TOBT, permissions, CASA settings and weather caches are managed by the running instance. [Server synchronisation instructions](https://github.com/Athos4/iATFM#daily-reference-data-synchronisation)
