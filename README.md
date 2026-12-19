# SlowGo open data

SlowGo is an app that plans golf-cart and low-speed-vehicle routes. It is built on **OpenStreetMap** data, and our
places search also uses **Overture Maps** places. This repository publishes, free of charge, the databases we derived
from OpenStreetMap, as the **Open Database License (ODbL) 1.0** asks of anyone who uses a derivative database
publicly.

Published by BackRoad Apps LLC (SlowGo).

Planned home: https://github.com/RGriz04/slowgo-open-data

## What's here

| Folder | What it is | Size |
|---|---|---|
| `map-changes/` | Every change we made to OpenStreetMap data before building the routing map that is live today (Florida, Georgia, New York, Arizona; in use since 2026-11-17): speed limits from state transportation departments and Florida county records, path closures for our cart router, golf-cart access from city records, 8 short path connections, signal-only crossings at Sun City Center, two road stretches closed after riders' reports, a few hand-checked corrections. One row per changed tag, with the value before and after, plus the rule files behind them and the script that applies them to a stock OpenStreetMap extract. Start with `map-changes/README.md`. | about 20 MB |
| `places/` | The places database behind SlowGo's place search and place cards: OpenStreetMap places merged with Overture Maps places (402,355 places in Florida, Georgia, New York and Arizona, Overture release 2026-09-23.1, our build of 2026-10-15 with the revisions through 2026-12-18, the one our places server uses). One JSON object per line. See `places/README.md`. | about 34 MB |
| `tools/` | `export_places.py`, the script that wrote `places/` from our places build. | small |
| `licences/` | The licences of the Overture sources merged into `places/` (CDLA Permissive 2.0, Apache 2.0 and Foursquare's NOTICE, CC0 1.0) and Overture's attribution page for this release. | small |
| `LICENSE` | The Open Database License 1.0. | |

## Licence

Both databases are made available under the **Open Database License 1.0** (`LICENSE`).

- **OpenStreetMap:** © OpenStreetMap contributors, https://www.openstreetmap.org/copyright.
- **Overture Maps Foundation** places (`places/`), release 2026-09-23.1. Each place lists its sources in `sources`
  (`osm`, `overture:meta`, `overture:microsoft`, `overture:foursquare`, …). Overture publishes those sources under
  CDLA Permissive 2.0 (Meta, Microsoft, BrightQuery, DAC, PinMeTo, RenderSEO, Krick), Apache 2.0 (Foursquare;
  its NOTICE is in `licences/foursquare-NOTICE.txt`) and CC0 1.0 (AllThePlaces). Because our places database merges
  them with OpenStreetMap places, we treat the whole of it as a derivative of OpenStreetMap and publish it under the
  ODbL, keeping the source licences and notices with it (Overture's own guidance for joining its places with
  OpenStreetMap: `licences/overture-attribution-2026-09-23.1.txt` and its places guide).
- **State transportation departments** (Florida, Arizona, New York) publish the speed limits in `map-changes/`.
  We name them as a courtesy; they provide their data "as is" and don't endorse SlowGo. **Sumter County, Florida**
  and **City of Wildwood, Florida** public records are the source of some speed limits in The Villages® community area, District roads and
  golf-cart access. Details in `map-changes/NOTICE.md`.

If you use this data, credit "© OpenStreetMap contributors" and "Overture Maps Foundation", keep Foursquare's
NOTICE (`licences/foursquare-NOTICE.txt`) with any Foursquare places, and keep the notices above. Our own changes and
observations are credited to BackRoad Apps LLC (SlowGo).

## What's not here, and why

- **Nothing about riders or businesses we work with:** no trips, reports, accounts, names, keys or server details.
- **Source layers themselves.** Some speed rules and access changes come from Sumter County and City of Wildwood,
  Florida records (each row names its sources). Florida county records are public records (Florida Constitution
  art. I §24, chapter 119 Florida Statutes), so we use them with credit; the county layers themselves are not here,
  only the rule (the way and the value) that our map uses.
- **Nothing from Google, from South Carolina's state transportation department, or from a source we can't clearly republish.** Every source
  here is one whose terms let us republish it under the ODbL. The Florida speed values that rested only on Google Street View are
  gone from the live map; 8 of those roads now carry the Florida DOT's own value and are listed as FDOT rows
  (`map-changes/README.md`, "Rows left out"). In `places/`, website and address values that were Google Maps or
  Google Search links are removed (the places stay; `places/README.md`).
- **The Lazdowski Way connector** (one path connection in our live map, traced from Esri World Imagery / Bing aerial
  imagery): pending OpenStreetMap; ships in the next release (`map-changes/README.md`, `map-changes/NOTICE.md`).
- **No edits to OpenStreetMap itself.** Everything here lives only in our copy. We don't submit automated changes to
  OpenStreetMap.
- **Map tiles and the routing graph** are built from these databases and aren't included; they can be rebuilt from
  them with standard tools.

## Updates

We add a dated release here whenever we rebuild the routing map or the places database. Each `summary.json` and
`places/manifest.json` names the exact build and its SHA-256 hashes.

Release of 2026-12-19: no data file changed. Since the release of 2026-12-18, the only change to what SlowGo serves is
its seasonal holiday-lights list (two lit streets added on 2026-12-18 in the evening); lit streets and the lights list
are not part of these databases. The routing map (in use since 2026-11-17) and the places database (402,355 places) are
the ones in the release of 2026-12-18, checked again on 2026-12-19 by exporting the live places database a second time:
the same records, line for line.

## Contact

hello@slowgoapp.com

THE VILLAGES® is a registered trademark of Holding Company of The Villages, Inc. BackRoad Apps LLC is not affiliated with, or sponsored by, Holding Company of The Villages, Inc. or its affiliated entities.
