# Changelog: pgeo

PostgreSQL 18 / PostGIS geocoder with a Pelias-compatible API. Format:
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html). Version source:
`pgeo/pyproject.toml` (reported by both APIs as `geocoding.engine.version`). Tags:
`pgeo-vX.Y.Z`. Versions before 0.5.0 were assigned retroactively on 2026-09-18. Accuracy
figures are "correct" on the 1,560-case set (tests/accuracy); details in
docs/PGEO_TUNING.md.

## [Unreleased]

## [0.23.1] - 2026-12-30

### Changed
- Dependencies: duckdb 1.5.6, fastapi 0.165.1, uvicorn 0.55.0, pydantic 2.14.4, httpx 0.29.0; ruff
  0.17.6 for development. Images: PostGIS 18-3.7, uv 0.14.0, current python:3.13-slim-trixie.

## [0.23.0] - 2026-11-10

### Added
- **Containing state and country for reverse geocoding outside the region.** The build now holds the
  boundaries of every worldwide region and country (Overture division areas, simplified to about 1 km:
  about 4,200 shapes, 29 MB) in `pgeo.coarse_area`. A reverse lookup returns the region and the
  country that contain the point at confidence 0.7 (a boundary is simplified, so a point within a
  kilometre of a border can land on the wrong side), after any nearby towns. The towns offered are
  only those in the containing country and state, so a point on one side of a border no longer
  answers with a town on the other. The list is the nearest town, the state, the country, then the
  other towns, so the state is never cut off by the size limit. `coarse=false` leaves them out; `layers=region` or
  `layers=country` returns just that level. Fetched by `scripts/fetch_data.sh coarse` into
  `data/raw/shared/coarse/areas_<release>.parquet`; without it the lookup behaves as in 0.22.0.
- **ISO 3166-1 country codes.** `geocode.country_ref` holds alpha-2, alpha-3 and numeric codes for
  the 249 countries and Kosovo (XKX). `country_a` is now the alpha-3 code for every country, as
  Pelias returns it (it was `USA` for the United States only); `country_code` stays the alpha-2.
  `boundary.country` and a structured `country` accept alpha-3 codes. Overture codes a few disputed
  areas outside ISO 3166-1 (XA to XZ except XK, CP): they have no alpha-3, so `country_a` is omitted
  for them and their `country_code` is still present.
- **`region_a` for worldwide places** is the ISO 3166-2 code ("ON" for Ontario, "03" for Oslo). It
  travels in `hier`, because `region_a` on a feature still means a US state to the parser and the
  state filters.

### Changed
- **Reverse lookups far from any address** (central Nevada, open ocean) took 0.5 to 0.7 s: the
  nearest-address search walked the spatial index across the worldwide tier. It is now bounded to a
  box around the radius (about 50 ms there; unchanged in the region).
- **A state outside the build typed without a comma** is now recognised when the town before it is
  in that state: "Sacramento CA" and "1 Main St Sacramento California" are Sacramento, California.
  The rule is the pair, not the word: "Eric Broen Md" and "Richard Batstone Md Pa" still keep their
  words, because no town of those names is in Maryland or Pennsylvania. Both parsers (SQL and
  FastAPI) apply it.
- `geocode.feature_json` and `geocode.country_code` are now STABLE, not IMMUTABLE: they read the
  code table.

### Deploying
- The data layout changed (`stage_coarse.hier`, `pgeo.coarse_area`) and so did the function bodies:
  rebuild and swap, as for 0.22.0. Fetch the boundaries first (`scripts/fetch_data.sh coarse`).

## [0.22.0] - 2026-11-09

### Added
- **A worldwide (coarse) tier.** A build now also holds a downsampled worldwide set of places from
  Overture divisions (every country, region, county and local admin; every US locality; elsewhere
  cities, towns and places of 1,000 people or more) and every US ZIP centroid from the Census
  gazetteer, about 450,000 rows. A record outside the build's own states gets a point at the level the
  data supports (town, ZIP, state, country) and a confidence that says so: a street address answered by
  its town is 0.45. Places the build already covers in detail are not loaded again. Rows are flagged
  `coarse` and carry `country` and `country_a` (ISO alpha-2, in the output as `country_code`).
  `docs/COARSE_TIER.md` has the design, sources, licenses and limits. Fetch it with
  `scripts/fetch_data.sh coarse`; `PGEO_COARSE=0` leaves it out of a build.
- **`coarse` parameter** on search, structured search, autocomplete and reverse (both front ends),
  default true. `coarse=false` answers from the build's own data only: "Sacramento, CA" then returns
  nothing on a Maine and New Hampshire build. Not Pelias's `layers=coarse` alias, which stays.
- **`country` layer**, and `boundary.country` that works for any country (ISO alpha-2, or `USA`); a
  country at the end of a query ("Oslo, Norway") limits the search to it (`geocode.split_country`).
  A structured `country` may be a name (`geocode.country_code_of`).
- `geocode.state_ref`: every US state and territory, so a query naming any state parses and is
  answered from that state first (the build's own states stay in `region_ref`).
- Reverse geocoding outside the region returns the nearest coarse towns and counties, at the
  distance's confidence and never above 0.45.
- Tests for all of this in `tests/test_ranking_sql.py`; they skip on a build without the tier.

### Changed
- **Ranking with the tier loaded.** A local result comes first at equal confidence; a worldwide town
  of the same name is not a rival when deciding ambiguity ("Portland" stays Portland, ME at full
  confidence); a bare "California" is the state. A wrong-state result is now discounted to 60% of its
  confidence (it was 85%), so a town-level answer in the named state beats a street in a same-named
  town elsewhere ("1 Main St, Springfield, IL" is Springfield, IL, not Main Street in Springfield, ME).
- `geocode.hit` gains `coarse`, `country_a` and `country`; `feature` and `feature_ac` gain `coarse`.
  The API reports the feature's own country; before, it was the United States whenever a state was
  known. `layers=coarse` now includes `country`.
- The Overture attribution names the divisions data's sources (OpenStreetMap, ODbL 1.0; Esri Community
  Maps, CC BY 4.0).

- **The parser does not over-trust the wider list of states and towns.** `geocode.state_ref`
  (every US state) and the worldwide towns make "Eric Broen, MD" look like Maryland and "40 Bayview
  Ter Maine" like a town called Ter. A state the build does not hold is now taken only after a comma
  with a known town before it; worldwide towns count as the locality only after such a state; typos
  and "this name is also a town" tests use the build's own towns (`pgeo.town` gains `coarse`), in both
  front ends. A country is split off only as a whole trailing comma part ("Oslo, Norway", not "red
  hill, west peru").
- **A town-level answer inside the named state is returned as it is** (confidence 0.4 or more, in a
  town, county, region or ZIP layer), so "20 Davis Drive, Belmont, CA" is Belmont, CA, not a Belmont,
  NH address.
- Autocomplete ranks the build's own places first, including the short-prefix table, so "Chi" is
  Chichester before Chile; and its ties are broken by id, so the fast and slow routes agree.
- On the 1,560-case accuracy set, with the same data: 94.9% before the tier, 93.8% with it; ten of the
  19 cases that changed are queries for places outside Maine that the tier now answers correctly.

### Fixed
- Reverse geocoding outside the region took four seconds: the nearest coarse town was searched on the
  whole table. A spatial index over the coarse rows alone makes it 6 to 330 ms.
- A town-distance term underflowed (`value out of range`) once a feature could be thousands of
  kilometres from the queried town; the distance is now capped where the term is already zero.

### Deploying
This changes the data layout, so it needs a rebuild and a swap, not a function update: the tier's
rows come from the build, and `geocode.hit` changed shape. Fetch with `scripts/fetch_data.sh coarse`.

## [0.21.1] - 2026-11-09

Found by test-deploying the published 0.21.0 images on a fresh me-nh build. A database built with
`pgeo-build:0.21.0` has this bug in its SQL; 0.21.1 fixes it, and a running database takes the fix
by reloading the functions (see 0.21.0 "Deploying to a running database").

### Fixed
- **An exact address filed under a village could come back at 0.4 and lose to a street-level
  match.** "45 Squirrel Drive, Auburn, NH" returned the street fallback (0.6) over the exact
  address, because the point is filed under the village South Hooksett with Auburn as its postal
  town. `geocode.search_core` reaches an exact address by two routes, and one scored the town by the
  street/town pair's village alone (0) where the other took the better of the village and the
  postal town (1.0). Which route's copy survived the duplicate removal was left to physical row
  order, so a rebuild could flip the answer; with the old zero-padded numbers it happened to be the
  good copy. The first route now takes the better of the two as well, and among routes to the same
  row the higher town agreement wins.

### Tests
- `test_a_street_in_the_named_state_beats_a_same_numbered_street_in_the_neighbour` now also asserts
  an exact match at 0.9 or better. The SQL suite against the fresh build: 140 passed, 1 skipped.

## [0.21.0] - 2026-11-09

Same-named towns across a state line no longer outrank the state the query names, and New
Hampshire addresses stored with a leading zero now match. Applies to a running database without a
rebuild (below); the leading-zero cleanup of the stored data needs the next build.

### Fixed
- **A town name shared across a state line could outrank the state the query named.** "45 Squirrel
  Dr, Auburn, NH" returned 45 Spencer Dr, Auburn, ME (0.448) because the state was only a 0.06
  ranking bonus applied after the candidate scans had cut to 25/40/60 rows, so the other state's
  rows used up the slots. `geocode.search` now runs the search once restricted to the named state
  (`geocode.search_core`, new `p_only_state`) and returns that if its best answer is 0.6 or more.
  Anything weaker runs the search again across every state, with a result in another state scaled
  to 85% of its confidence: the state reorders and discounts, and never empties the answer ("Portland,
  NH" still finds Portland, ME, at 0.85 instead of 1.0). A query that names no state runs once,
  as before. A rival town in the other state also no longer makes a clear answer read as
  ambiguous ("Auburn, NH" 0.741 became 1.0).
- **A house number stored with a leading zero never matched.** About 8,000 New Hampshire address
  points carry numbers such as `0045`, and the exact-match join compared the text. House numbers
  are now compared by `geocode.hn_norm()` (lower case, no leading zeros), and the OpenAddresses
  loader drops the zeros from both the house number and the display name, so the next build holds
  `45 SQUIRREL DRIVE`. Autocomplete matches on the stored text and picks this up with the rebuild.

### Added
- `geocode.hn_norm(text)`, `geocode.search_core(...)` (the single-pass search, with a state
  restriction), and tests for both behaviours in `tests/test_ranking_sql.py`. The cross-state tests
  skip on a build without both Maine and New Hampshire.

### Deploying to a running database
Apply the three functions (`hn_norm` from `sql/010_base.sql`, `search_core` and `search` from
`sql/040_functions.sql`) in one transaction. Do not run `040_functions.sql` itself against a live
database: it drops and recreates every function in the schema. `geocode.engine_version()` keeps
its old value until the functions are reloaded by a build or swap.

### Not yet done
- `pgeo.street_name` has no state column, so its top-25 street list still mixes states before the
  state restriction applies. A build-time `region_a` column would close that, and matters more as
  states are added.

## [0.20.1] - 2026-11-01

### Fixed
- `pgeo-build` image: `build` re-fetches until a fetch has completed (a marker file), instead of
  only when the region's data folder is missing. The geocoder's SQL and API are unchanged from
  0.20.0; this release exists so the published image builds again (project CHANGELOG 0.23.1).

## [0.20.0] - 2026-11-01

Published as `ghcr.io/johnzastrow/pgeo-build:0.20.0`, `pgeo-api:0.20.0` and
`pgeo-db:0.20.0`. A database restored from a 0.19.x dump keeps the limits it was built with
until it is rebuilt or its functions are reloaded.

### Added
- **Configurable request limits.** The maximum text length, `size`, ids, and circle, reverse and
  address radii are custom PostgreSQL settings on the API role (`pgeo.max_text`,
  `pgeo.max_size`, `pgeo.max_circle_km`, `pgeo.max_reverse_km`, `pgeo.max_address_km`). They are
  read per request through `geocode.api_limit()`, which applies today's values as defaults and
  refuses a value outside its documented range. `geocode.api_limits()` reports the values in
  force. `geocode.check_api_role_limits()` validates what is set on the role, and
  `pgeo_swap.sh` calls it before switching. FastAPI reads the same values at startup, so both
  front ends enforce the same limits.
- The loader applies `PGEO_API_STATEMENT_TIMEOUT` and the `PGEO_MAX_*` limits from
  `pgeo/pgeo.secrets` or the environment.
- Range errors name their unit, and a rectangle error names the coordinate and both values.

- From the 2026-11-01 security review. None of these was a way into data; they are input
  validation, error hygiene and cost control for anonymous requests.
  - **Structured search bounded every field.** `v1_search_structured` length-checked only
    `address`. `neighbourhood`, `locality`, `county`, `region`, `postalcode` and `country` reached
    the trigram index or were echoed back, limited only by the URL length. All are now capped at
    200 characters (new `geocode.check_len`), and error echoes are truncated to 200.
  - **The search rectangle is validated.** `check_rect` accepted NaN, Infinity, out-of-range and
    inverted values, which went straight to `ST_MakeEnvelope`. It now range-checks each value
    (lon +-180, lat +-90) and requires min <= max. FastAPI checked latitude against +-180, and
    now matches.
  - **Search and autocomplete circles are capped at 100 km**, down from 1000; reverse stays at 50.
  - **Database internals no longer reach clients.** pgeo's validation errors carry
    `HINT = 'pgeo'`, and every endpoint's 22023 handler (and FastAPI's `/v1/address`) passes on
    only those. Any other 22023 raised inside PostgreSQL or PostGIS becomes "invalid parameter
    value".
  - **FastAPI: `?pgeo.parse=` is opt-in.** Any client could choose the costlier libpostal or
    in-database parse per request. The override now works only with
    `PGEO_ALLOW_PARSE_OVERRIDE=1`, which the local compose sets for the accuracy A/B runs.
  - **FastAPI: pool waits are bounded.** A request waits at most `PGEO_ACQUIRE_TIMEOUT` (3 s) for a
    connection and is then answered 503, rather than queueing behind slow queries indefinitely.
  - **FastAPI: `/openapi.json` is no longer served.**
  - **`pgeo-tune`: a profile cannot inject settings through its description.** `[machine]
    description` is written into postgresql.conf as a comment, and a line break in it would have
    started a new setting, bypassing the allowlist. It must now be one printable line of at most
    200 characters, and `[machine]` rejects unknown keys.
  - The SQL changes have not been run against a database here (no PostgreSQL on the machine they
    were written on). Run `scripts/pgeo_rebuild.sh` or `pgeo-load functions` and the accuracy and
    compatibility tests before deploying.
- certifi 2026.7.22 -> 2026.10.23 in `uv.lock` (GHSA-6q48-6c7w-9gw2, critical: the bundle trusted
  emSign root CAs whose intermediate keys were compromised). It comes in through httpx, so it
  ships in the FastAPI image. The only outbound HTTP at run time is the plain-HTTP call to the
  libpostal service on the compose network, so nothing was exposed, but the bundle is now clean.
- `ensure_api_role` now sets `statement_timeout = '5s'` on `pgeo_api`, so no single API query can
  hold a core for longer than that. The slowest measured query is about 0.5 s. The serving bundle,
  `pgeo_swap.sh` and the Ansible role set the same value.

## [0.19.3] - 2026-09-25

### Fixed
- A structured query carrying nothing but a `region` was answered differently by the two front
  ends, in both cases wrongly. `region` is a filter and never part of the searched text, so the
  SQL edge had no subject and returned nothing; FastAPI joins every structured field into the
  free text, so `region=ME` searched for "ME" and answered "Mrs & Me, Kittery". Both now resolve
  the region through the new `geocode.region_name()` - which accepts "ME" or "Maine" - and pin
  the answer to the region layer unless the caller asked for particular layers. A region the
  build does not cover returns nothing on both, rather than `region=Vermont` finding Vermont
  Avenue in Bangor. Found by the shape probes added in 0.19.2, on their first run.

### Added
- `geocode.region_name(text)`: the canonical name of a region named by abbreviation or in full,
  NULL for one this build does not cover. Shared by both front ends.

## [0.19.2] - 2026-09-25

### Fixed
- `v1_search_structured` raised `55000 record "a" is not assigned yet` for any structured query
  that carried no `address` - `locality=Portland&region=ME` alone, for instance. The plpgsql
  record holding the parsed address was assigned only on the address branch, but its
  `housenumber` and `street` were read unconditionally, and an unassigned record cannot be read
  even for a field that would be NULL. The two fields are now scalars. FastAPI was unaffected,
  so this was a front-end disagreement that returned HTTP 500 from the SQL edge only.

### Added
- `pgeo-tune contract` now also runs a fixed set of *shape* probes (`shape_probes`) - queries
  that leave out parts a caller may leave out - alongside the accuracy cases and parser probes.
  Both existing corpora are well-formed free-text searches, which is why neither caught the bug
  above. The new probes cover structured search in each accepted subset and filter-only queries.

## [0.19.1] - 2026-09-25

### Added
- `pgeo-tune verify` fails when a front end reports a version other than the one being tested. It
  already rejected an unstamped database; it now compares as well as validates.

  The two front ends take their version from different places - FastAPI from the package inside
  its container image, the pure-SQL edge from `geocode.engine_version()` stamped into the database
  - so either can be left behind on its own, by an image not rebuilt or by functions not
  re-applied. That happened three times during this work, each time a stack serving new behaviour
  while reporting an old version, and each time noticed by chance. The message names the remedy
  that fits the front end that failed, since the two are fixed differently.

  `--expect` overrides the version to compare against, and `--expect ''` restores the old
  behaviour of accepting any well-formed version.

## [0.19.0] - 2026-09-25

### Added
- `pgeo-tune contract` puts the same queries through both front ends and fails on any
  disagreement, and `pgeo_rebuild.sh` runs it beside the known answers. The two are separate
  implementations of one contract - FastAPI parses in Python and carries its parser in the
  container image, the pure-SQL edge parses in PL/pgSQL and carries it in the database - and they
  had drifted twice without anything reporting it. Answers are compared on the top result's gid;
  two empty answers agree, because the contract is that they behave alike, not that they always
  find something.

  The corpus is the build's accuracy cases plus queries generated from its own towns. The second
  half is not decoration: with the state-aware typo fallback removed from one front end on
  purpose, a 198-case sample of Texas plus Louisiana plus Arkansas still reported agreement,
  because only six of its cases pair a typo with a state and all six are addresses naming the
  city too. The generated probes - each ambiguous town, spelled correctly and with one
  transposition, with and without each of its states - caught the same drift in 9 queries.

### Fixed
- A unit keyword has to be a whole word. `UNIT_RE` in the Python parser had a word boundary only
  at the start, so it matched "ste" inside "Steawrt" and deleted the word - and with it Stewart,
  Sterling, Stephens, Steuben, Unity and Apthorp, any street or town beginning apt, ste or unit.
  Separately `#12` matched nothing, a word boundary before "#" never holding at the start of a
  field. `geocode.parse_rule` has always had this right, using `\m...\M`.

  Found by the contract test on its first real run, not by a case set: the two front ends
  answered `steawrt, AZ` differently, and the reason was that one of them had silently eaten the
  town name. Four of the five builds were also serving an API image older than their database,
  which the same run caught.

## [0.18.0] - 2026-09-24

**Requires a rebuild**: `pgeo.town` gains a column.

### Fixed
- The state a query names is used. It was parsed, stripped from the text so it could not pollute
  name matching, and then dropped - referenced nowhere in the query functions. With one state
  that is harmless. Texas plus Louisiana plus Arkansas is the first build holding towns of the
  same name in more than one of its states, and it answered `Texarkana, AR` and `Texarkana, TX`
  with the same row, both at confidence 0.741, and `Crowley, LA` with Crowley, Texas.

  `geocode.search` takes the state as a seventeenth parameter and adds 0.06 to the score of a
  candidate in it. That sits above the 0.05 the importance term can span, so the state the user
  named beats mere prominence, and below a real difference in match quality, so it reorders ties
  rather than overriding a better answer. It ranks, and does not filter: a wrong state should
  reorder results, not empty them. `"TX"` and `"Texas"` both resolve through `region_ref`.

- The typo fallback prefers a town in the state the query named. `Hosuton, TX` corrected to
  Hosston, a village in Webster Parish one edit away, rather than Houston, two edits away by
  transposition. `pgeo.town` now carries `region_a` and `geocode.town_fuzzy` takes the state.

- Two more hardcoded Maine facts, both in the query path and both surviving the generalisation of
  0.12.0:
  - An **interpolated** address was labelled `, ME, USA` on every build. Texas answered
    `1001 THATCHAM, NEW CANEY, ME, USA`. Interpolation is the one path the region tests never
    exercised, because an accuracy set is built from real OpenAddresses points and those match
    exactly rather than interpolate. It now uses the feature's own state.
  - The whole-string form of the query stripped a trailing state with the literals `me|maine`, so
    on any other build the state word survived and venues carrying it in their own name matched
    the full string better than the city did. `geocode.strip_trailing_state` now reads the
    build's own states.

## [0.17.0] - 2026-09-24

**Requires a rebuild** for the label half; the API half applies as soon as the functions are.

### Fixed
- The country follows the state. 0.16.0 stopped a build claiming a state for features outside it
  and left the same assumption standing one level up: the label appended `, USA` unconditionally
  and the API's `country`, `country_gid`, `country_a` and `country_code` were literals. So
  `Akwesasne Canada Post` came out with no state, correctly, and a country it is not in. The
  state is the only evidence a build has of the country - it holds states, not countries - so
  both now travel together, and 5,338 features across the four builds carry neither.

  This was recorded as a possible Pelias compatibility difference and turned out to be the
  opposite. Pelias, asked about the same places, answers:

  ```
  Charleys Point        label "Charleys Point"        country_a null  region_a null
  Saint Stephen Drive   label "Saint Stephen Drive"   country_a null  region_a null
  ```

  It omits the country and leaves it out of the label when it has no hierarchy for a document.
  Asserting `, USA` was the divergence; dropping it is the compatibility fix. Pelias also returns
  `county: "Cumberland County"` for 389 Congress Street, which is the form 0.14.0 moved to.

## [0.16.0] - 2026-09-23

**Requires a rebuild.**

### Fixed
- A single-state build no longer claims whatever falls outside the state. The rule was "a feature
  with no county falls back to the build's own state when the build has exactly one", which is
  right for a sliver between county polygons and wrong for anything past the boundary: New York
  answered `Ringwood River, NY, USA` for a river in New Jersey, and Maine's border strip along the
  Salmon Falls River came out as Maine.

  The state now comes from the county's parent as before, and failing that from whichever region
  polygon actually contains the point - the same probe answers it, so there is no extra pass. A
  feature inside no region carries no state. Nothing larger is loaded to fall back to, the build
  holding states rather than countries, so null is where it stops, which is what a multi-state
  build already did.

  On Maine 235 features lose their state, all of them on the New Hampshire line - Salmon Falls
  River, Hiltons Lane, Upton Road - and none of them Maine's. Accuracy unchanged at 96.0% with no
  case altered either way.

  Islands keep their state, which was the thing to check rather than assume: Peaks Island,
  Chebeague, Cranberry Isles, Islesboro, Vinalhaven, North Haven, Monhegan and Isle au Haut are
  100% Maine across 7,145 features. The Who's on First region polygon includes them, which is why
  it was chosen over the Census cartographic one in the first place.

## [0.15.0] - 2026-09-23

**Requires a rebuild**, and `scripts/fetch_data.sh neighbours` before it (5.6 MB).

### Fixed
- The region clip no longer reaches across an international land border. The clip buffers the
  region by about 300 m, because an unbuffered boundary generalises the coast and drops piers,
  wharves and island shoreline. Seaward that is right. Across a land border it took in a strip of
  the other country, and a single-state build then labelled what it found with its own state:
  New York held `Akwesasne Canada Post` 77 m outside the state as `, NY, USA`, on a Mohawk
  territory the border runs through, and Maine held 2,255 features in Canada.

  Canada and Mexico are now subtracted from the buffer, which leaves the seaward part untouched
  because there is nothing out there to subtract. Measured on Maine: features outside the state
  fell from 2,492 to 235, all of them within 3.4 km and almost all OpenStreetMap streets, whose
  representative point is the centroid of a way that crosses the line.

  Nothing inside the state can be lost this way, and that was checked rather than assumed: the
  Who's on First polygons for Maine and Canada meet at the border with **zero** overlapping area.
  The islands the buffer exists for - Peaks, Cliff, the Cranberry Isles, Isle au Haut, Monhegan -
  all survive, and all four builds re-measured with **no case altered in either direction**:
  Maine 96.0%, New York 95.5%, Vermont plus New Hampshire 92.4%, Arizona plus Nevada 91.9%.

| Build | Features outside the region, before | After |
|---|---|---|
| Maine | 2,492 | **235** |
| Vermont + New Hampshire | 2,365 | **1,506** |
| Arizona + Nevada | 1,214 | **772** |
| New York | 3,208 | **2,825** |

  New York is the one that does not finish the job, and the cause is in the data rather than the
  clip: Who's on First's Canada polygon has a hole over Akwesasne, so 58 features north of the
  45th parallel - among them `Akwesasne Canada Post` - sit in a strip assigned to neither New York
  nor Canada and are still labelled `, NY, USA`. The polygon is exact everywhere else it was
  checked. See `TODO.md` section 16.

### Added
- `scripts/fetch_data.sh neighbours` fetches the two country polygons as single Who's on First
  records, 5.6 MB, rather than the `admin-ca` and `admin-mx` distributions, which are 176 MB and
  230 MB compressed for two polygons. It verifies each file's `iso:country` after downloading,
  because the path is built from an id and a wrong id returns a perfectly good polygon for
  somewhere else - 85633057 looks like Mexico's id and is Chile's.

  The step is optional. With no files on disk the clip keeps its full buffer and the build says
  so, so an existing checkout still builds without fetching anything new.

## [0.14.0] - 2026-09-23

**Requires a rebuild.** `admin` gains a column, so an existing database keeps the old behaviour
until `pgeo-load build` runs again.

### Fixed
- A county carries its own name. Both front ends appended the word " County" to every county
  name, on the strength of a comment reading "Pelias (WOF) names counties 'Cumberland County'" -
  true of Maine, and of most states. Louisiana's county equivalents are parishes, Alaska's are
  boroughs, municipalities and census areas, and the District of Columbia's is itself; Who's on
  First files all of them under placetype `county` with the bare name, so Louisiana would have
  answered `Acadia County`. The suffixed form lives in the `label:eng_x_preferred_longname`
  property, which is now carried through `admin.longname` into the feature, and neither front end
  appends anything. Found by writing up the next four regions rather than by building one.

- Every point source is clipped to the region, not only OpenStreetMap. The clip of 2026-09-22
  assumed the others could not stray - "GNIS from the state's own file, Overture clipped in prep"
  - and measurement said otherwise: a box around Arizona and Nevada admitted 297 GNIS features up
  to 66 km outside them, in Utah, New Mexico and Sonora, plus 240 OpenAddresses rows. In a
  single-state build the missing-county fallback then labelled every one with the build's own
  state, so New York answered `Ringwood River, NY, USA` for a river in New Jersey and held the
  Canadian side of the Akwesasne reserve. `region_clip` moved to `022_stage.sql`, where it is
  built whether or not OpenStreetMap is loaded, and `025_osm.sql` now reuses it.

  ZCTAs are deliberately exempt: a ZCTA belongs to the state holding most of its land area, not
  the state holding its internal point - Maine owns 03579 on 846 km2 against New Hampshire's 611 -
  so clipping them by point would undo the rule that assigns them.

### Added
- A build takes a session-level advisory lock and refuses to start when one is already running
  against the same database, naming the backend that holds it. Two builds at once drop and
  recreate each other's staging schema: one started twice on 2026-09-23 finished with 193 Vermont
  streets against New Hampshire's 40,300, no Main Street in Burlington, and still printed "build
  complete", because one process died with a traceback while the other carried on. The lock is
  released by PostgreSQL when the connection goes, however the process ends.

- `ogr2ogr` errors fail the build. It can abandon a layer and still exit zero - "Terminating
  translation prematurely after failed translation of layer lines" was the line that preceded
  Vermont losing its streets - so its own error output is now treated as failure. A partly loaded
  extract is worse than none, because it looks like a build.

## [0.13.0] - 2026-09-23

### Changed
- A misspelled town now reaches the town it means. `Albny, NY` parsed to nothing but the state,
  so the whole raw string went to name matching - where venues that carry their own town in their
  name (`Albany, NY - Albany.com`) beat the town itself. The parser now falls back to a typo
  search over the build's town list when no town is spelled the way the query spells it, and
  passes on the corrected spelling, because the search matches towns by trigram and a
  transposition shares almost no trigrams with its own word.

  The rule is one edit, or two when the two strings have the same letters - that second case
  being a transposition, `Tuscon` for `Tucson`, the commonest typo of all. It applies only to the
  whole remaining text, only at five characters or more, and only after an exact match has
  failed. Those limits are what stop it inventing towns: `walmart` is two edits from Balmat, New
  York, and `central park` ends in a word one edit from Parks. Written twice, in
  `geocode.town_fuzzy` and `pgeo.api.parse`, with a test that pins the two to the same answers.

- A county no longer outranks a city of the same name. `Albany, New York` returned Albany County
  and `york` returned York County, on nothing but importance - 1.000 against the city's 0.942,
  worth 0.003 of score. County and locality now share a deduplication bucket, so the two rows
  reading `Albany, NY, USA` collapse to one, and the county loses. Ranking between localities and
  localadmins is untouched.

### Measured

| | Before | After | Cases changed |
|---|---|---|---|
| Maine | 95.9% | **96.0%** | 2 improved, 0 regressed |
| New York | 94.9% | **95.5%** | 1 improved, 0 regressed |
| Arizona + Nevada | 92.4% | 91.9% | 0 improved, 1 regressed |
| Known-answer failures (all builds) | 4 | **0** | - |

The single Arizona regression is `Mesaa, Arizona`, a generated case whose ground truth is a venue
named "Mesa" inside the city of Mesa, scored against a 300 m radius. The query now answers with
the city, which is what someone typing it means; the case counts it wrong because the city centre
is further than 300 m from that venue. Recorded rather than argued away - the case set is the
measure, and one case it gets wrong does not entitle the code to ignore it.

## [0.12.1] - 2026-09-23

### Fixed
- A five-digit house number is no longer read as a postcode. `13023 E LIMA ST, PRESCOTT VALLEY`
  parsed as postcode `13023` with no house number, so the address lookup found nothing and the
  search fell back to the street - returning `East Lima Street` at confidence 1.0 while
  `13023 E LIMA ST` sat in the build. Both parsers now look for a postcode only past a leading
  house-number token. Western house numbers reach five digits far more often than New England's:
  on the Arizona-plus-Nevada accuracy set all sixteen cases beginning with a five-digit house
  number failed, and no case without one did. Fixed in `geocode.parse_rule` and
  `pgeo.api.parse`, which held the same assumption written twice.

  Arizona + Nevada: correct 84.8% -> 92.4%, addresses 77.1% -> 98.6%, with every other category
  unchanged case for case. Maine re-scored 95.9% on its 1,560 cases with zero changed outcomes
  in either direction, which is what a fix this narrow should look like.

## [0.12.0] - 2026-09-22

### Fixed
- The region a feature is in is now the feature's own, not a constant. `'Maine'`, `'ME'`,
  `', ME, USA'` in every label, and the Maine region gid were written into every row by the
  build; a New York build would have labelled Albany "Albany, ME, USA". The state comes from
  the feature's county, which is how Who's on First records it, so no extra point-in-polygon
  pass is needed; a feature with no county falls back to the build's own state when the build
  has one, and is left unset rather than guessed when it has several.
- County abbreviations and FIPS codes no longer cross state lines. `geocode.county_ref` holds
  Maine's counties, and county names repeat: New York has a Franklin and a Washington, which
  would have been given Maine's abbreviations and Maine's FIPS codes. The state must now match.
  For states other than Maine `county_a` and `county_fips` are null, which is true rather than
  wrong.
- `/v1/address` took `state_fips` from the literal `'23'` and defaulted `state` to `'ME'`.
  Both now come from the feature.
- The query parser stripped a trailing `me` or `maine` from the text. It now strips any state
  the build covers, written as the postal code or the full name - and does not strip a name
  that is also a town here, so "350 5th Ave, New York" keeps its locality while
  "Portland, Maine" still loses its state.
- `boundary.gid` treated the Maine region gid as "everywhere"; it now accepts any region the
  build covers.
- `/v1/attribution` said "serving the State of Maine" whatever the build held.

### Added
- `geocode.region_ref`: the states a build covers, filled by the loader from
  regions/regions.json, and read by the query functions. `pgeo-load functions` takes `--build`
  because it refills it.

All 1,560 Maine accuracy cases are unchanged, case by case, by the query-side half of this;
the build-side half is checked by rebuilding Maine and running the gate.

## [0.11.0] - 2026-09-22

### Added
- `pgeo.regions`: the states a build covers, read from `regions/regions.json`. `pgeo-load build
  --build ny` (or `--build me,nh,vt`, or `$PGEO_BUILD`) selects the Who's on First region ids,
  the OpenAddresses files, the processed CSVs and the OSM extracts. The build metadata records
  the build and its states.
- Several OSM extracts per build: the first creates the tables, the rest append.

### Changed
- OpenAddresses is read from `data/raw/<build>/oa/**/*.csv` - the archives OpenAddresses
  publishes - instead of the tree the Pelias interpolation step produced.
- `compose.yml` takes the stack name, database name and ports from the environment. The defaults
  are the original values, so the existing stack is unchanged.

### Fixed
- The OpenAddresses CSV dialect is stated rather than sniffed. DuckDB sampled 20,480 rows of New
  York's statewide file, saw no quote character, chose `quote=''`, and then failed on line 90,718
  at a unit field reading `"BLDG 16, Boys Girls Club Room"`.

## [0.10.0] - 2026-09-21

Performance, with output unchanged: **7,380 golden queries (47,962 result rows) return
byte-identical JSON before and after**, across all four endpoints, with and without filters and
focus points; 6,720 accuracy and fuzz cases show no change in verdict, distance, confidence or
result count on either front end. Accuracy stays 95.8%. Detail: docs/PERFORMANCE_OPTIMIZATION.md.

### Changed
- `geocode.autocomplete` costs 36% less CPU per request (50.3 s -> 32.2 s over a 2,920-keystroke
  workload), from four changes:
  - `keep()` is skipped when a request carries no filter. It holds an `EXISTS`, so it cannot be
    inlined, and takes the whole 780-byte row: it was 63% of the candidate stage while filtering
    nothing.
  - Candidates are ranked on a plain expression and hits are built only for the rows that survive
    the `LIMIT`. A 27-field record used to be built for every candidate, with the spheroidal
    distance computed twice, and all but `size` discarded.
  - Unfiltered requests read a new narrow table, `pgeo.feature_ac` (188 bytes a row against 780,
    hot columns first): 7,809 heap pages become 2,912 for a common prefix.
  - A one- or two-letter trailing prefix is kept out of the GIN scan and tested on the rows that
    come back. `s:*` used to be expanded to every token starting with "s" - including "street" -
    before the selective words could narrow anything: 44.8 ms -> 2.9 ms for the same 54 rows.
- `geocode.search` skips `keep()` when there is no filter and computes the distance to the focus
  once rather than twice. Its fuzzy-name stage deliberately still reads `pgeo.feature` (below).

### Added
- `pgeo.feature_ac`, built by `030_enrich_index.sql`: +60 MB on disk, 1.2 s of build time.
- `pgeo/tests/test_query_paths_sql.py` (82 tests) and `test_feature_ac_sql.py` (9): the fast and
  slow routes must agree on every keystroke; address mode is checked against a plain query with no
  optimization in it; the side table must be a faithful copy in the same physical order.

### Tried and rejected, because accuracy is the point
- **Firing the typo fallback only when the prefix match found nothing.** It would have made
  autocomplete 3.3x cheaper, and the 150 autocomplete accuracy cases did not move. The fuzz set
  found the hole: "Walker Ci", one character off "Walker Corner", still prefix-matches one wrong
  row, so the fallback was suppressed and the right town - fourth, among the "filler" - was lost.
  One case in 3,360. Reverted; a test now pins that query.
- **The narrow table in `search`'s fuzzy-name stage.** Generic names tie in their hundreds at one
  similarity, and which survive the 60-row cut is decided by physical row order. It changed the
  top result of 16 of 5,002 golden queries for a 17% gain on that stage. Reverted.

### Fixed
- `feature_ac` is built with `CREATE TABLE AS ... ORDER BY ctid`, not `CREATE TABLE` + `INSERT`.
  An `INSERT` consults the free-space map and backfills earlier pages: it left 660 of 203,399
  rows out of physical order, and because ties between equal candidates are broken by arrival
  order, that alone changed 12 of 4,018 golden autocomplete results. Caught by the golden diff
  before release; the accuracy percentage had not moved.

### Fixed
- The database password is percent-encoded into the DSN. A password containing `/` or `#`
  ended the URL authority, so the connection named a different host - silently, and only for
  a hand-set password, since generated ones are alphanumeric. Found by a new test.

### Added
- Tests for `settings.py` (23): secrets-file parsing, environment precedence, DSN building,
  URL-reserved characters in the password, parse-mode validation and the frozen dataclass.
- Tests for the ranking behaviours (28, `tests/test_ranking_sql.py`): one per tuning step, so
  a regression names the behaviour rather than only moving the accuracy score.

## [0.9.0] - 2026-09-20

### Added
- `/v1/attribution`: the data-licence page Pelias also serves, built in SQL
  (`geocode_api.v1_attribution`) and returned as HTML by both front ends. PostgREST serves it
  through a media-type domain (`geocode_api."text/html"`), and the edge sets `Accept: text/html`
  so every client gets the page as it does from Pelias. It names each source the build loads
  and its licence. The compatibility contract covers it (case 28 of 28); 17 unit tests cover
  the page itself.

## [0.8.0] - 2026-09-19

Note on provenance: the databases measured for the study report were built while this package
still read 0.7.0, so they stamp `geocode.engine_version() = 0.7.0` and the report records that
as the measured engine. A database reports 0.8.0 only after the next `pgeo-load build`; the
version is stamped by the build on purpose, and is not edited in place.

### Added
- `pgeo-tune verify` fails when the running database reports engine version `0+unknown`: the
  build stamps `geocode.engine_version()`, and an unstamped database puts that placeholder in
  every API response (it reached the study report's title block).
- `/v1/address`: the address point's `lat`/`lon` in the `usps` block (differs from the place for `nearest` matches).

## [0.7.0] - 2026-09-19

### Added
- Pelias API compatibility (docs/PELIAS_COMPATIBILITY.md): `boundary.circle.*`,
  `boundary.gid`, `boundary.country` and `categories` on search, structured, autocomplete
  (and gid/country/categories on reverse); `lang`, `api_key`, `debug` accepted; Pelias
  hierarchy properties (`*_gid`, `county_a`, `country_code`, `country_gid`) from WOF ids
  recorded at build time (`feature.hier`); counties named "X County" as in Pelias.
- Pelias-shaped HTTP 400 errors from the pure-SQL API (PostgREST `response.status`).

### Fixed
- `boundary.rect` returned no results (filter applied after the candidate cut).
- Reverse geocoding scanned all features per request: new index `feature_admin_idx`.

### Changed
- `/v1/address` returns input errors as a Pelias-style envelope (HTTP 400) instead of raising.

## [0.6.0] - 2026-09-19

### Added
- `GET /v1/address` (pgeo extension, both front ends): USPS Publication 28 components,
  delivery and last lines, municipality, county and FIPS codes, for a selected gid, a
  free-text address or a coordinate. Venues and streets get the nearest address point
  (`match: nearest`, `distance_m`); admin areas get place context only. SQL in
  `pgeo/sql/060_address.sql` with the C1, C2 and directional tables. Docs:
  `docs/ADDRESS_API.md`.
- The loader tells PostgREST to reload its schema cache after applying functions.

### Security
- PostgreSQL never logs bind parameters (`log_parameter_max_length = 0`, also on error):
  queries carry addresses.

## [0.5.0] - 2026-09-18

### Added
- `pgeo-tune`: measured tuning profiles (`pgeo/tuning/profiles/`: tiny, small, medium,
  large, workstation), `apply` (renders the PostgreSQL and front-end settings, restarts and
  checks they took effect), `auto` (extrapolate for another machine size), `show`, `verify`
  (known-answer queries). Profile settings are allowlisted and value-checked.
- The build runs `VACUUM (ANALYZE)` on the new tables after the swap, so index-only scans
  work from the first query.
- Engine version has a single source (`pyproject.toml`): FastAPI reads the package metadata;
  the loader stamps it into `geocode.engine_version()` for the SQL API.

### Changed
- `pgeo/docker/db/tuning/active.conf` is generated by `pgeo-tune` and no longer tracked.

## [0.4.2] - 2026-09-18

### Fixed
- Autocomplete: "st" before another word ("389 congress st portland") matched only "saint";
  it now matches "street" or "saint", and the last token also matches its raw form.

## [0.4.1] - 2026-09-18

### Fixed
- Ambiguous addresses ("21 Church St, Maine") looked unique: the house number is now looked
  up on the best street names in every town. Confidence when wrong 0.73 -> 0.69.

## [0.4.0] - 2026-09-18

### Changed
- Town-aware name ranking: the queried town is resolved to a location that anchors
  tie-breaks and counts as agreement by distance; the bare town is a name target only when
  no name was parsed; admin results auto-agree only for bare-town queries; same-named
  venues no longer make a town query ambiguous. Accuracy 93.1% -> 95.8% (venues 81% ->
  94%).

## [0.3.2] - 2026-09-18

### Fixed
- "Portlnd, ME" returned venues named "Portland, ME" instead of the town (trailing state
  words are dropped from name targets).
- "main st" with a focus point ignored the focus (candidates were cut before the focus
  applied).
- Confidence could rise down the result list; autocomplete typo fallback repeated towns.

## [0.3.1] - 2026-09-18

### Changed
- The build drops `feature_raw` and staging tables: database 971 MB -> 674 MB.

## [0.3.0] - 2026-09-18

### Added
- Ambiguity-aware confidence: ties between distinct places lower confidence (right/wrong
  0.94/0.90 -> 0.91/0.70).

## [0.2.1] - 2026-09-18

### Fixed
- `word_similarity` direction: one-word generic names ("Mountain") no longer match any
  query that contains the word.

## [0.2.0] - 2026-09-18

### Added
- Pure-SQL API (schema `geocode_api`: `v1_search`, `v1_search_structured`,
  `v1_autocomplete`, `v1_reverse`, `v1_place`) returning Pelias GeoJSON, with a PL/pgSQL
  port of the rule parser; PostgREST v16.3 gateway service in `compose.yml`.

## [0.1.0] - 2026-09-18

### Added
- First full build and working Pelias-compatible API (FastAPI + asyncpg): loaders for
  OSM, OpenAddresses, WOF, GNIS, ZCTA and Overture (DuckDB, ogr2ogr); atomic schema swap;
  read-only API role; search, structured search, autocomplete, reverse and place in SQL;
  libpostal as a service or extension, or a rule parser.
