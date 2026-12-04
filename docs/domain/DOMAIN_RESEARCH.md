# Domain Research — Bus Ticketing

**Status: research reference, not a requirements document.** Nothing here is approved scope; every design option needs a Stage 2 decision (`AGENTS.md` §2).
**Researched:** 2026-11-29 · **Method:** direct fetch of primary sources (web search unavailable this session — see §10 for gaps this caused).

**Labels:** `VERIFIED` = traceable to a cited source · `ASSUMPTION` = plausible but unsourced here · `DESIGN OPTION` = a choice we have not made.

## 1. Core entities: operator, route, stop, trip, schedule

| Concept | Label | Finding |
|---|---|---|
| Agency vs operator | VERIFIED | GTFS `agency` is a *brand*, "often synonymous with a transit agency… in some cases agencies and brands are distinct" — brand, operator, and owner can be three different entities [S1]. |
| Route | VERIFIED | "A route is a group of trips that are displayed to riders as a single service" — a route is *not* a physical path; geometry lives in `shapes.txt` [S1]. |
| Trip | VERIFIED | One vehicle run at a specific time: "a sequence of two or more stops that occur during a specific time period" — `route_id` → many `trip_id` [S1]. |
| Stop | VERIFIED | Location where passengers board/alight; hierarchy via `location_type`: stop/platform, station, entrance, generic node, **boarding area** [S1]. |
| Schedule | VERIFIED | GTFS has *no* schedule entity: schedule = trips × service calendar (`calendar.txt` / `calendar_dates.txt`). A service day may exceed 24:00 [S1]. |
| Stop sequence | VERIFIED | `stop_times` keyed by (`trip_id`, `stop_sequence`) with arrival/departure per stop [S1]. |
| Block (vehicle duty) | VERIFIED | "A block consists of a single trip or many sequential trips made using the same vehicle" — the vehicle-scheduling primitive [S1]. |
| Operator economics | ASSUMPTION | Revenue split, charter vs scheduled service, marketplace intermediaries: **not researched.** |

## 2. Boarding and dropping points

- **VERIFIED:** pickup/drop-off per stop is an explicit enum: `REGULAR`, `NONE`, `PHONE_AGENCY`, `COORDINATE_WITH_DRIVER` — not every stop may be boarded [S1].
- **VERIFIED:** continuous pickup/drop-off exists (board/alight anywhere along a path) — relevant to hop-on/hop-off products [S1].
- **VERIFIED:** `location_type=4` "Boarding Area" is a distinct child of a platform — a stop can have multiple named boarding points; `location_groups` + `locations.geojson` model zones where riders request pickup/drop-off, paired with `booking_rules.txt` for on-demand service [S1].
- **ASSUMPTION:** intercity coach boarding points are often informal (meeting points, kerbside) rather than formal stops; not sourced.
- **DESIGN OPTION:** (a) boarding/drop points as first-class entities attached to trips (enables per-pair inventory, §4); (b) plain stop list (simpler, cannot express "same stop, different gate").

## 3. Seat layouts and seat inventory

- **VERIFIED:** typical coach layouts are 2+2 (standard), 2+1 or 1+1 (premium), 3-single (overnight); coaches are forward-facing with **no standing capacity**, high-floor with underfloor luggage [S2].
- **VERIFIED:** door count is a capacity tradeoff — "tradeoff between faster passenger boarding/alighting times and having 2-4 extra seats" [S2].
- **VERIFIED:** wheelchair spaces exist and reduce/alter seat availability; accessibility is per-trip in GTFS (`wheelchair_accessible`) [S1][S2].
- **VERIFIED (coarse occupancy only):** GTFS-RT `OccupancyStatus` (EMPTY → MANY_SEATS → FEW_SEATS → STANDING_ROOM_ONLY → FULL → NOT_ACCEPTING_PASSENGERS) and `occupancy_percentage` — vehicle-level aggregates explicitly *not* a per-seat inventory, and precision is deliberately limited so individuals cannot be tracked [S3].
- **VERIFIED (behavioural):** overbooking is a normal travel-industry practice compensating for no-shows; rail instead contrasts *advance-purchase (seat guaranteed, often non-refundable)* vs *walk-on (no seat guarantee)*; non-refundability and termination fees are the alternative to overbooking [S4].
- **ASSUMPTION:** no bus seat-map data standard was located this session; real systems' seat-map formats are unresearched.
- **DESIGN OPTIONS:** seat as first-class identity (rows/decks, selectable) vs **count-based inventory** (N seats per boarding→drop pair); fare classes/seat tiers; deliberately blocked seats (driver, wheelchair, held); overbooking factor vs strict capacity vs walk-on.

## 4. Journey segments and seat reuse

- **VERIFIED:** GTFS defines **Leg** = travel boarding→alighting between a pair of subsequent locations; **Journey** = overall travel including all legs and transfers; **Sub-journey** = ≥2 legs treated together (also "effective fare leg") [S1].
- **VERIFIED:** the PNR was invented *for interlining* — one itinerary spanning providers; a master PNR holds the itinerary, copies are opened in other carriers' systems and tied together by record locators so status changes propagate [S5]. A PNR's segment record carries a status code (e.g. `HK1` = confirmed for one passenger) [S5].
- **ASSUMPTION (flagged, weakly sourced):** **seat reuse** — reselling seat X for A→B and again for B→C on the same trip. Logically follows from segment-based selling, but no source fetched this session states it for buses. Do not treat as an industry fact.
- **DESIGN OPTIONS:** (a) seat locked for the whole trip (simplest, sacrifices yield); (b) seat occupied by time intervals → allows reuse; (c) no seat identity, only per-pair counts (automatically handles reuse).

## 5. Reservation holds

- **VERIFIED:** a PNR is not a ticket — completion requires "ticketing details, either a ticket number or a **ticketing time limit**"; TTL advice arrives via vendor remarks, and PNR element `8` is reserved for the time limit [S5]. So the industry pattern is: *hold inventory → confirm within TTL → else release*.
- **ASSUMPTION:** hold duration values, auto-release mechanics, and waitlists (e.g., airline GNL/waitlist codes) are **not verified for buses** — search was unavailable.
- **DESIGN OPTIONS:** hold-on-select with configurable TTL; hold vs immediate-purchase only; waitlist (needs a re-check — currently unverified).

## 6. Booking, payment, ticket, cancellation lifecycles

- **VERIFIED:** PNR creation yields a stable **record locator**; five parts are required to complete a booking (passenger name, contact, ticketing details, ≥1 itinerary segment, booking agent) [S5].
- **VERIFIED:** form of payment is recorded and "will usually restrict any refund if the ticket is not used" — payment method constrains refund path [S5].
- **VERIFIED:** GTFS models fares as `fare_products` (purchasable products used to pay for/validate travel) + `fare_media`, separate from route/trip data — i.e., *the product sold* is distinct from *the service* [S1].
- **VERIFIED:** no-shows drive overbooking and penalty design; cancellation policy levers are non-refundability and termination fees [S4].
- **ASSUMPTION:** the canonical state machine `DRAFT → HELD → CONFIRMED/PAID → TICKETED → CANCELLED/REFUNDED → COMPLETED/NO_SHOW` is borrowed from air/rail practice; **no bus-specific source confirms these exact states.** Treat as a starting vocabulary, not truth.
- **DESIGN OPTIONS:** booking vs payment vs ticket as separate entities (recommended by the evidence: PNR ≠ ticket in air/rail) or one fused record; partial cancellation per passenger/segment; refund = f(fare rule, deadline, payment method).

## 7. Trip delays, cancellations and bus replacement

- **VERIFIED:** GTFS-RT `TripUpdate` carries delay in seconds (±) and per-stop `StopTimeUpdate`s; a stop can be `SKIPPED`; trips have `schedule_relationship` values including **canceled**, added (`NEW`), unscheduled, and **REPLACEMENT** — a replacement trip that stands in for a scheduled one [S3].
- **VERIFIED:** delays propagate to later trips in the same vehicle block: producers are encouraged to publish TripUpdates for downstream trips "since the known delay exceeds planned layover times" — an operational coupling between §1 blocks and realtime delay [S3].
- **VERIFIED:** `Alert` with `cause` (TECHNICAL_PROBLEM, STRIKE, ACCIDENT, WEATHER, HOLIDAY…) and `effect`, scoped to `informed_entity` — the standard disruption-notification shape [S3].
- **VERIFIED:** `TripModifications` + `ReplacementStop` model detours (marked experimental) [S3].
- **VERIFIED (cross-domain):** "bus replacement service" / *bustitution* / *bus bridge* substitutes for suspended rail service due to maintenance, breakdown, accident or strike; sometimes inherits the replaced line's number with a prefix [S6].
- **ASSUMPTION:** passenger-handling policy when *our* bus trip is cancelled (rebook vs refund vs replacement seat) — per-operator policy, unresearched.
- **DESIGN OPTIONS:** disruption = alert attached to trip; replacement = new trip linked to cancelled trip; whether delays are simulated at all (scope-relevant to interpretation (b) in `../product/PRODUCT_DISCOVERY.md` §2).

## 8. Operator operations

- **VERIFIED:** block-based vehicle scheduling (§1) is the GTFS-native operations model; `direction_id`, `trip_headsign`, `frequencies.txt` (headway-based service) describe service patterns [S1].
- **VERIFIED:** `wheelchair_accessible` / `bikes_allowed` are per-trip capabilities — a fleet is heterogeneous [S1].
- **ASSUMPTION / research gap:** depots, driver rostering/duties, maintenance, fueling, and revenue accounting were **not researched** — no source fetched. If "operator operations" means these, that is a new research task (and a scope alarm: see §9).
- **DESIGN OPTION:** operations = vehicle-block assignment only (bounded), full ops simulation (unbounded), or out of scope.

## 9. Challenge: what this research implies

1. **The domain is two products fused:** *inventory/scheduling* (GTFS-shaped, well-specified) and *commerce* (PNR/ticket/hold/refund, mostly air/rail-sourced here). Building both is a different project from building either — this reinforces `../product/PRODUCT_DISCOVERY.md` §0.
2. **No bus-specific reservation standard was found** in this session. Every §5–§6 claim is borrowed from air/rail or unsourced; flagging honestly beats fake authority.
3. **"Simulator" scope pressure:** §7–§8 are where a simulation would live; §3–§6 are where a booking app lives. Research does not resolve which one we are building — only you can.
4. **Search was unavailable**, so citations are six fetched sources, not a systematic survey. Claims beyond them are labeled `ASSUMPTION` rather than dressed up.

## 10. Research gaps (for a later, approved research pass)

Bus-specific: seat-map/inventory data formats · hold TTL norms & waitlists · boarding-point conventions · cancellation/refund rules of real operators · PNR-alike standards for road passenger transport (e.g., NeTEx, if applicable — unverified) · payment flows and compliance obligations · depot/duty management.

## Sources

| ID | Source | Quality note |
|---|---|---|
| S1 | [GTFS Schedule Reference](https://gtfs.org/documentation/schedule/reference/) (rev. 2026-11-26) | Normative spec — strongest. |
| S2 | [Wikipedia: Coach (bus)](https://en.wikipedia.org/wiki/Coach_(bus)) | Layout/door claims cited by Wikipedia; page carries "unsourced statements" tags. |
| S3 | [GTFS Realtime Reference](https://gtfs.org/documentation/realtime/reference/) | Normative spec; several fields marked *experimental*. |
| S4 | [Wikipedia: Overselling](https://en.wikipedia.org/wiki/Overselling) | Flagged by Wikipedia as containing original research; use for concepts, not figures. |
| S5 | [Wikipedia: Passenger name record](https://en.wikipedia.org/wiki/Passenger_name_record) | Its "Parts" section is explicitly **uncited** (since 2009) — TTL/segment claims are best-available, not authoritative. |
| S6 | [Wikipedia: Rail replacement bus service](https://en.wikipedia.org/wiki/Rail_replacement_bus_service) | Concept definition solid; cross-domain (rail→bus). |
