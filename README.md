# Timberland Acquisition Console — Product Requirements Document

Date: 2026-03-12
Status: Draft v1
Owner: Matt / Maertbot
Scope: Lane County + Douglas County, Oregon
Product type: Internal decision-support application / acquisition intelligence console

---

## 1. Product summary

**Timberland Acquisition Console** is an internal map-first software product for identifying, ranking, and investigating timberland acquisition opportunities in **Lane and Douglas Counties, Oregon**.

The product combines:
- county parcel geometry and assessor-linked parcel data
- zoning and planning overlays
- topography / slope / operability signals
- wildfire and environmental friction overlays
- transportation / haul-proxy layers
- curated strategic layers (mills, public land adjacency, watchlists)
- a configurable scoring engine
- parcel-level diligence cards and exportable memos

The goal is not to replace deep diligence. The goal is to make the **first 90% of acquisition triage dramatically faster and more intelligent**.

In plain English:
> show me which timberland parcels in Lane and Douglas deserve attention, why they rank well, what the obvious risks are, and how to explain the opportunity to a decision-maker.

---

## 2. Problem statement

Timberland acquisition screening in western Oregon is fragmented, slow, and manually stitched together.

A human trying to evaluate candidate parcels typically has to jump across:
- county parcel viewers
- assessor/property records
- zoning maps
- wildfire maps
- slope / terrain tools
- transportation context
- fish/habitat/environmental overlays
- listings / broker pages
- internal knowledge about mills, haul economics, and adjacency strategy

This creates four problems:

1. **Slow triage**
   - too much time is spent gathering basic context before judgment begins

2. **Inconsistent evaluation**
   - parcel quality depends on who looked at it and which overlays they happened to check

3. **Weak portfolio visibility**
   - hard to compare many parcels at once against a consistent strategy

4. **Poor institutional memory**
   - reasoning stays in heads, spreadsheets, and ad hoc notes rather than a repeatable system

The product should solve the front end of that workflow:
- assemble the context
- rank the opportunities
- surface the tradeoffs
- preserve the reasoning

---

## 3. Product vision

### Vision statement
Create a **beautiful, map-native timberland acquisition instrument panel** for western Oregon that lets a user explore the landscape, tune investment logic, and instantly understand why a parcel is attractive or risky.

### Product philosophy
- **Map first.** The map is the main canvas, not a side feature.
- **Acquisition triage first.** Start narrow; do not attempt full forestry ERP.
- **Human judgment stays central.** The software ranks and frames opportunities; it does not pretend to make the final decision.
- **County truth over generic data.** County-native parcel and zoning data are authoritative.
- **Scoring should be inspectable.** Every score must be decomposable into reasons.
- **Aesthetic quality matters.** This should feel like serious institutional software with taste, not a GIS homework project.

---

## 4. Goals and non-goals

### Primary goals
1. Let a user view all candidate parcels across Lane and Douglas on one performant map.
2. Rank parcels using a configurable acquisition scoring model.
3. Show parcel-level diligence context in a compact, decision-useful format.
4. Make risks visible early: slope, wildfire, zoning, habitat, flood/geologic hazard, access.
5. Produce exportable parcel memos for further review.
6. Support watchlists so promising parcels can be monitored over time.

### Secondary goals
1. Create a normalized county data foundation that can later expand to more western Oregon counties.
2. Preserve scoring logic and parcel commentary in a durable system.
3. Build an extensible architecture for future listing ingestion, seller-likelihood heuristics, and alerting.

### Non-goals for v1
1. Full timber inventory / stand-level silviculture analysis
2. Full cash-flow / discounted harvest model
3. Automated appraisal or valuation replacement
4. Real-time routing/haul optimization engine
5. Statewide Oregon coverage
6. Public-facing productization
7. Perfect owner-likelihood prediction

---

## 5. Users

### Primary user
**Matt / strategy / acquisitions-oriented operator**
Needs to:
- scan the map quickly
- rank parcels by strategy
- investigate why a parcel scored well
- identify hidden landmines early
- create a clean summary for discussion or next-step diligence

### Secondary users (future)
- acquisitions analyst
- land team / business development
- executive reviewer / committee member
- outside counsel / diligence support

### User sophistication assumptions
The primary user is comfortable with maps, business judgment, and strategy, but does **not** want to operate a raw GIS workstation.

The software should feel like:
- an investment instrument
- not a county GIS viewer

---

## 6. Core use cases

### UC1 — Find candidate parcels worth attention
User opens the map, sees all Lane + Douglas parcels, filters for larger parcels with attractive composite scores, and identifies a handful of top candidates.

### UC2 — Investigate a specific parcel deeply
User clicks a parcel and immediately sees acreage, owner, zoning, assessed values, slope, wildfire, proximity context, and major regulatory overlays.

### UC3 — Tune the scoring model for a strategy
User increases the weight on haul-to-mill, reduces tolerance for wildfire, and reranks the map in real time.

### UC4 — Compare nearby parcels / assemblage opportunities
User spots adjacent ownership clusters and can evaluate whether an assemblage strategy exists.

### UC5 — Produce a review memo
User exports a parcel summary for internal discussion with score breakdown, map snapshot, and key risks.

### UC6 — Track parcels of interest
User adds parcels to a watchlist for follow-up, future listing checks, or ownership changes.

---

## 7. Product scope for v1

### Geography
- Lane County, Oregon
- Douglas County, Oregon

### Core parcel universe
All available county parcel polygons from the county parcel services, with filtering to focus the product on likely timberland-relevant parcels.

### v1 layers
#### Foundation
- parcel geometry
- owner / assessor-linked parcel fields (where legally/permissibly used)
- acreage
- situs / mailing context
- zoning
- plan designation where available

#### Operational overlays
- roads / highways
- slope / terrain metrics
- wildfire hazard
- fire history if feasible
- floodplain / geologic hazard
- fish habitat / salmonid habitat / riparian / wetland friction

#### Strategic overlays
- mills (manually curated in v1)
- public land adjacency
- county/city/UGB context

#### Product features
- map explorer
- filter panel
- scoring engine
- parcel detail card
- score breakdown panel
- watchlist
- memo export

---

## 8. Product requirements

## 8.1 Map explorer
### Requirements
- Full-screen interactive map
- Fast pan/zoom across both counties
- Parcel polygons render at useful zoom levels
- Satellite and simplified basemap modes
- Overlay toggles for key layers
- Selection state clearly highlights clicked parcel

### UX expectations
- Smooth and modern, not clunky GIS UI
- Support large result sets without obvious lag
- Clear visual differentiation between parcel selection, watchlist state, and score intensity

## 8.2 Filtering
### Users must be able to filter by:
- county
- acreage min/max
- score min/max
- zoning / land-use category
- wildfire hazard band
- slope band
- proximity to highway threshold
- proximity to mill threshold
- watchlist status

### Nice-to-have for v1 if easy
- owner-name text search
- parcel id / map-taxlot search
- situs search

## 8.3 Parcel detail panel
When a parcel is clicked, the product must show:
- parcel id / county id(s)
- county
- owner name
- mailing address
- situs address if available
- acreage values
- zoning / planning designation
- assessed / market values
- score breakdown
- wildfire / slope / environmental flags
- nearby mills / transport context
- watchlist state
- notes field (if implemented in v1)

### Strong preference
This should read like a tight institutional dossier, not a dump of raw GIS fields.

## 8.4 Scoring engine
The product must calculate a **composite acquisition score** from configurable sub-scores.

### v1 sub-scores
1. **Acreage / scale score**
2. **Operability score** (terrain/slope driven)
3. **Haul / access score**
4. **Wildfire risk score**
5. **Regulatory friction score**
6. **Strategic adjacency / assemblage score**
7. **Zoning / land-use fit score**

### Scoring requirements
- each sub-score visible to user
- weights adjustable in UI
- composite score recomputes quickly
- scoring logic stored in a transparent way
- parcel panel explains *why* the score landed where it did

## 8.5 Memo export
User can export a parcel review memo containing:
- parcel identifiers
- owner
- acreage
- zoning
- values
- map image / thumbnail
- score breakdown
- top reasons it ranks well
- key caution flags

### Export format
- v1: PDF or printable HTML
- optional: markdown export for internal AI workflows

## 8.6 Watchlist
User can add/remove parcels from a watchlist.

Watchlist should support:
- saving a parcel list
- viewing watchlist-only map mode
- exporting watchlist entries

### Future extension
alerts for listings / transfers / zoning changes

---

## 9. Data requirements

## 9.1 Canonical parcel schema
The product should use the normalized cross-county schema already drafted in research, including:
- identity
- ownership
- situs
- geometry
- acreage
- valuation
- zoning / planning
- legal / transaction fields
- derived overlays
- scoring fields

## 9.2 County sources
### Lane
Primary technical source candidates:
- `https://lcmaps.lanecounty.org/arcgis/rest/services/LaneCountyMaps/AddressParcel/MapServer/2`
- related public parcel service variants
- RLID/LCOG for licensing and richer official access path

### Douglas
Primary technical source candidates:
- `https://gis.co.douglas.or.us/server/rest/services/Parcel/Parcels/MapServer/0`
- `https://gis.co.douglas.or.us/server/rest/services/Planning/DouglasCountyPlanData/MapServer/29`
- related planning overlays in the same service

## 9.3 Overlay sources
- DOGAMI DEM / hillshade / lidar-derived terrain
- ODF wildfire hazard and, if feasible, fire occurrence
- ODOT transportation layers
- ODFW / Oregon Explorer fish habitat
- DSL essential salmonid habitat
- floodplain / geologic hazard / riparian / wetland overlays from county/state sources

## 9.4 Curated layers
- mills / strategic facilities
- optionally major Roseburg-adjacent operational touchpoints

## 9.5 Legal / licensing requirement
Before operationalizing owner-name/address-heavy workflows beyond private experimentation, verify:
- Lane County / RLID terms
- Douglas County terms
- any restrictions on redistribution / commercial/internal business use
- whether onX use is purely validation or can lawfully support product workflows

---

## 10. Data model and ETL requirements

### ETL v1 must:
1. Query county parcel services
2. Normalize fields into canonical schema
3. Reproject to **EPSG:2992 (Oregon Lambert)**
4. Store geometry + attributes in a queryable spatial store
5. Join overlay layers spatially
6. Compute derived parcel metrics
7. Compute scores
8. Emit map-friendly tiles / API responses

### ETL quality requirements
- log source URL + ingestion time
- preserve raw county identifiers
- support full refresh + incremental refresh strategy later
- fail loudly when county schema changes

### Recommended storage
- PostGIS for authoritative parcel + overlay joins
- vector tiles for frontend performance
- optional parquet snapshots for archival/debugging

---

## 11. Functional spec by module

## 11.1 Parcel ingestion module
**Input:** county ArcGIS REST layers  
**Output:** normalized parcel table with geometry

Must handle:
- county-specific field mappings
- county-specific spatial references
- null/missing acreage values
- owner / situs formatting differences

## 11.2 Overlay ingestion module
**Input:** state/county overlay layers  
**Output:** normalized overlay tables + joined parcel attributes

Must support:
- polygon overlap
- nearest-feature distance calculations
- area-weighted overlap where relevant

## 11.3 Scoring module
**Input:** normalized parcel + derived metrics + user weights  
**Output:** sub-scores + composite score + explanation fragments

Should support:
- deterministic formula-based scoring in v1
- no opaque ML dependency required

## 11.4 API / backend module
Exposes:
- parcel list query endpoints
- map tile endpoints / vector tiles
- parcel detail endpoint
- score config endpoint
- watchlist endpoints
- export endpoint

## 11.5 Frontend module
Should provide:
- full-screen map
- left/right panel system or command-center layout
- filter controls
- parcel detail view
- score explanation view
- export action
- watchlist interaction

---

## 12. Proposed scoring logic (v1 draft)

### 12.1 Acreage / scale score
Signals:
- total acreage
- contiguity / shape simplicity (future)

Interpretation:
- bigger, more coherent parcels generally score better
- tiny fragmented parcels likely score worse unless in an assemblage cluster

### 12.2 Operability score
Signals:
- mean slope
- max slope
- terrain roughness
- geologic hazard overlap

Interpretation:
- flatter / more operable terrain scores higher
- steep, rough, geologically constrained ground scores lower

### 12.3 Haul / access score
Signals:
- distance to state highway
- road adjacency / county road proximity
- distance to nearest mill

Interpretation:
- better logistics score higher

### 12.4 Wildfire risk score
Signals:
- wildfire hazard class
- fire occurrence proximity/history

Interpretation:
- lower hazard scores higher
- high hazard can be penalized heavily depending on weight settings

### 12.5 Regulatory friction score
Signals:
- fish habitat overlap
- salmonid habitat overlap
- wetland overlap
- floodplain overlap
- riparian overlay
- bird/big game habitat overlays
- zoning/planning constraints

Interpretation:
- lower friction scores higher

### 12.6 Strategic adjacency / assemblage score
Signals:
- adjacency to public/private land blocks
- clustering with nearby candidate parcels
- proximity to existing strategic holdings (future/manual layer)

Interpretation:
- parcels that fit a larger map strategy score higher

### 12.7 Zoning / land-use fit score
Signals:
- zoning code
- plan designation
- forest / EFU / rural categories
- obvious incompatible designations

Interpretation:
- parcels whose county land-use posture fits timberland strategy score higher

---

## 13. UX / design requirements

### Design goal
The product should feel like **serious modern strategic software**, not an ugly county GIS wrapper.

### UI principles
- map should dominate
- score color language should be restrained and legible
- parcel cards should feel editorial / investment-grade
- overlays should be understandable without GIS training
- every view should answer: “is this interesting, and why?”

### Desired aesthetic references
- premium map/data products
- institutional tools with taste
- calm, dark, high-information interface

### Anti-goals
- geoprocessing-jargon-heavy UI
- 1990s county map aesthetic
- overdecorated dashboards
- mystery scores with no explanation

---

## 14. Success metrics

### Product success metrics (v1)
1. User can identify top 20 candidate parcels in Lane + Douglas in one session.
2. User can understand why a parcel is ranked highly within 30 seconds of clicking it.
3. Memo export is good enough for internal discussion without manual rewrite of basic facts.
4. Map remains responsive with both counties loaded.
5. Score changes respond quickly enough to feel interactive.

### Technical success metrics
1. County parcel ETL completes reliably.
2. Canonical schema normalizes both counties without ad hoc hacks every run.
3. Overlay joins are reproducible.
4. Frontend can render parcel selection and filtering without obvious lag.

---

## 15. Risks

### Data/legal risks
- county owner/address data may have reuse restrictions
- public service schemas may change
- county services may rate-limit or block heavy use

### Product risks
- too many scoring dimensions too early creates fake precision
- poor explainability undermines trust
- lack of curated mill/strategy layers limits usefulness

### UX risks
- product becomes a “GIS toy” instead of acquisition software
- cluttered overlay stack overwhelms the user

### Operational risks
- stale data if refresh process is brittle
- overly ambitious v1 scope delays actual use

---

## 16. Dependencies

### Technical dependencies
- ArcGIS REST county services
- state overlay services/downloads
- PostGIS or equivalent spatial backend
- map frontend stack (likely React + MapLibre/Mapbox GL JS + tile pipeline)

### Human dependencies
- decisions on score philosophy
- legal comfort around county owner data use
- manual curation of mills / strategic facilities
- future internal testing by Matt

---

## 17. Open questions

1. Is owner-name/address usage acceptable for the intended internal workflow under source terms?
2. What exact mills/facilities should be in the first strategic layer?
3. Do we want listing integration in v1 or defer it entirely?
4. How opinionated should the initial score weights be?
5. Do we want memo export in PDF, HTML, or markdown first?
6. Should the first release optimize for desktop only?
7. Should Roseburg-specific holdings/strategy be encoded, or should v1 stay general-purpose?

---

## 18. Recommended v1 milestone plan

### Milestone 1 — Data foundation
- build ETL for Lane parcels
- build ETL for Douglas parcels
- build ETL for Douglas zoning
- normalize to canonical schema
- create sample dataset and QA it

### Milestone 2 — Overlays
- slope/terrain
- wildfire hazard
- roads/highways
- fish/salmonid/wetland/flood/geologic overlays
- compute derived parcel metrics

### Milestone 3 — Scoring
- implement first scoring formulas
- expose tunable weights
- generate score breakdowns

### Milestone 4 — Product surface
- build map UI
- build parcel detail cards
- build filters
- build watchlist

### Milestone 5 — Memo export + polish
- add exportable parcel memo
- tune interaction design
- test with real parcel review workflow

---

## 19. Build recommendation

### Strong recommendation
Build this as a **tight, map-first internal product** with a narrow v1 focused on acquisition triage.

### Do not do this yet
- statewide Oregon
- full market/listings ecosystem
- machine-learning seller prediction
- timber inventory / stand simulation
- broad public SaaS packaging

### Do this first
- prove the county ingestion + overlay stack
- prove that the score explanations feel useful
- prove that the parcel detail card helps real decision-making

---

## 20. Immediate next steps

1. Approve this PRD as the working v1 target.
2. Build the ETL prototype for Lane + Douglas parcels/zoning.
3. Produce a normalized sample dataset and QA report.
4. Draft initial score formulas and weight defaults.
5. Write the frontend design brief before coding the map UI.

---

## Appendix A — one-sentence positioning

**A map-first acquisition intelligence console for ranking and investigating timberland opportunities in Lane and Douglas Counties, Oregon.**

## Appendix B — one-sentence user promise

**Open the map, find the parcels worth caring about, understand why they matter, and export a clean memo without stitching ten systems together by hand.**

## Related Notes
- [[27-communication-preferences]] - grounds this project decision in Matt's primary context
- [[10-values-and-ethics]] - grounds this project decision in Matt's values context
- [[17-daily-routines]] - grounds this project decision in Matt's useful context
- [[21-hobbies]] - grounds this project decision in Matt's active context
- [[28-information-diet]] - grounds this project decision in Matt's useful context
