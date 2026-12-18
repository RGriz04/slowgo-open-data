# Places (OpenStreetMap + Overture Maps)

`places.jsonl.gz`: 402,355 places, one JSON object per line, sorted by `pid`. Built 2026-10-15 from OpenStreetMap
(Geofabrik extracts for Florida, Georgia, New York and Arizona) and Overture Maps places release 2026-09-23.1
(places with Overture confidence 0.6 or higher, clipped to those states). Where an OpenStreetMap place and an
Overture place are the same place, they were merged into one record.

Revisions since that build (the database our places server uses since 2026-11-04): 2026-10-30, 329 places removed that
sit on or beside freeways (named plazas, rest areas, motorway-only lots); 2026-11-04, 75 golf courses and country clubs
(44 records in The Villages® community, 31 elsewhere in Florida and Georgia) moved from the middle of the course to the place a
cart arrives: the course's published address at its OpenStreetMap address point, its clubhouse or parking lot in
OpenStreetMap, or the course edge where a street or cart path meets it. Only `lat` and `lng` changed on those 75.
2026-11-12 and 2026-11-25: 2 places moved to where a cart arrives (an OpenStreetMap address point or parking-lot
drive), a misplaced duplicate and a closed place removed; 2026-11-27, after riders' reports and our check of our own
ride stops: 23 closed or wrong places removed, 3 renamed to the name on the business today, and 7 places neither
source had added, all in The Villages® community (ids `sg:…`, `sources` = `slowgo:rider-report-2026-11-27`): Lucky Goat Coffee,
Tacos & Tequila Cantina, LUXE Steakhouse & Cellar, Port Side Coffee, CFS Coffee and Oak & Stone, each pinned at its
OpenStreetMap address point (CFS Coffee's is approximate: which storefront in its building isn't published), and Smalls
Sliders, pinned at the location the business publishes on its own store page. Where a place is also known by another
name, `alt_names` lists it. 2026-11-28, after our check of our own ride stops: 11 records removed (7 closed places and
4 delivery-only brand listings that are not places to visit), 2 street numbers corrected, 1 place moved to its own address
point, and 8 places at Middleton neither source had added (`sources` = `slowgo:place-check-2026-11-28`), each pinned at
its OpenStreetMap address point. 2026-12-03: 2 more records removed (a closed place and a likely
closed one). 2026-12-12 to 2026-12-16: 11 records added (5 recreation centers in Sun City, Arizona; a library, an
amphitheater, a ball field, City Hall and a hospital in Peachtree City, Georgia; a hospital in Sun City), 8 removed
(duplicate copies of places already listed: 2 recreation centers, 2 fuel stations, a country club, a golf course listed
twice, a misplaced coffee shop copy), and 7 corrected (search names, one pin moved to its clubhouse, one to its store
front, two fuel stations named for their store). 2026-12-17 to 2026-12-18: 12 records added (8 dog parks and 2 golf
courses in The Villages® community, Florida; 2 libraries in Sun City, Arizona), 8 removed (duplicate or misplaced copies: 3 of one
restaurant in The Villages® community; 2 tennis center buildings, a fieldhouse, a community center and a pharmacy in Peachtree City,
Georgia), and 45 corrected (41 golf course pins moved to the starter shack or clubhouse at the course's published street
address, search names, a street name, a spelling and a house number). Seasonal holiday-lights search entries are not
included.

Fields: `pid` (our id: `osm:<n|w|r><id>` or `ov:<Overture id>`), `name`, `cat` / `cats` (our categories), `class`,
`subclass`, `lat`, `lng`, `address` (`street`, `city`, `state`, `postcode`), `phone`, `website`, `menu`, `hours`,
`cuisine`, `wheelchair`, `outdoor_seating`, `brand`, `chain`, `sources`, `updated`.

`sources` says where a record came from: `osm`, and `overture:<source>` for each Overture source (meta, microsoft,
foursquare, brightquery, alltheplaces, dac, renderseo, pinmeto). Counts by source and the file's SHA-256 are in
`manifest.json`. The `address.state` is the place's own address, so a handful of records name a neighbouring state.

Fixes: SlowGo keeps a small file of hand corrections to the places (a place both sources miss, a wrong field, a
closed shop both still list), checked by us before they apply. When a release includes any, `fixes.json` sits
beside `places.jsonl.gz`: every active and retired fix with what it changes, why, and where it came from (who, when,
the source, a reference and its licence), and a place a fix changed lists `fix:<id>` in its `sources`. Fixes taken
from OpenStreetMap stay share-alike under the ODbL; our own observations are licensed under the ODbL as part of
this database. Fixes waiting for our check are not applied and not published. None are submitted to
OpenStreetMap. This release (2026-09-23.1, build of 2026-10-15 with the revisions above) has no `fixes.json`: its hand changes
are the revisions above, applied to the build, and the 7 added places carry their source in `sources`.

Google links: a `website`, `menu` or `address` value that was a Google Maps or Google Search link (maps.app.goo.gl,
goo.gl, g.page, g.co, share.google, google.<tld>/maps|search|url, maps.google, local.google, business.google,
googlemaps.com, Google's cached copies, Google's food-ordering and Google+ pages, or anything else on google.<tld> or
www.google.<tld>, and gmail.com given as a website, which can carry a mailbox name) is set to null; the place
itself stays. In this release that is 315 websites and 6 street addresses (counted in
`manifest.json`, `google_links_dropped`). They came to us from Overture's sources, not from Google. A business's own
page hosted by Google (sites.google.com, a Google Drive or Docs menu, a Play Store page, business.site) is kept.
E-mail addresses: a name, website, menu or address value that held an e-mail address (8 in this release) is set to
null, because a mailbox can be a person's; the place stays.

Licence: Open Database License 1.0 (`../LICENSE`), © OpenStreetMap contributors and Overture Maps Foundation; the
Overture source licences and Foursquare's NOTICE are in `../licences/`. Made with `../tools/export_places.py`.
Published by BackRoad Apps LLC (SlowGo); a fix's `by` fields name BackRoad Apps LLC, never a person.

THE VILLAGES® is a registered trademark of Holding Company of The Villages, Inc. BackRoad Apps LLC is not affiliated with, or sponsored by, Holding Company of The Villages, Inc. or its affiliated entities.
