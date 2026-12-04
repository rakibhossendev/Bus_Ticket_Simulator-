# Use Cases — Bus Ticket Booking Platform

**Status: PROPOSED.** Actors: Passenger (P), Operator (OP), Admin (AD), System/Gateway (SYS). Each case links FRs and BRs; full matrix in [`REQUIREMENT_TRACEABILITY.md`](./REQUIREMENT_TRACEABILITY.md).

## UC-001 Search trips
- **Actors:** Guest/Passenger · **FRs:** FR-010, FR-011, FR-013, FR-014
- **Pre:** origin, destination and date supplied.
- **Main:** 1) submit search → 2) backend validates input → 3) queries active trips with departure > now → 4) returns results with fare + seats remaining.
- **Alt:** no results → empty state with suggestions; invalid date → validation error.
- **Post:** results displayed; no state change.

## UC-002 View seat map
- **Actors:** Guest/Passenger · **FRs:** FR-012 · **BRs:** BR-035
- **Pre:** trip exists and is bookable.
- **Main:** 1) open trip → 2) backend returns seat layout + live statuses → 3) UI renders grid (available/held/sold/blocked).
- **Alt:** all sold → sold-out state + alternative trips.
- **Post:** none. Seat status is live; UI refreshes after holds expire (polling or on-demand).

## UC-003 Register / Login — *see FR-001…005* (Better Auth standard flows; no invented ceremony).

## UC-004 Create booking (hold seats)
- **Actors:** Passenger · **FRs:** FR-020–FR-024 · **BRs:** BR-010, BR-011, BR-081, BR-030, BR-031
- **Pre:** logged in; valid trip; boarding < dropping sequence (BR-011); at least one seat.
- **Main:** 1) select points, seats, passenger details → 2) client sends `Idempotency-Key` → 3) backend validates → 4) **atomically reserves seats** → 5) creates booking PENDING_PAYMENT with reference + expiry → 6) returns booking.
- **Alt (concurrency):** seat taken → 409 CONFLICT with seat list, UI refreshes map. **Alt (dup key):** same key → same response replayed. **Alt (validation):** boarding ≥ dropping → 422.
- **Post:** seats HELD until expiry; audit entry.

## UC-005 Pay for booking
- **Actors:** Passenger, SYS (SSLCommerz) · **FRs:** FR-030–FR-035 · **BRs:** BR-040, BR-041, BR-045
- **Pre:** booking PENDING_PAYMENT, not expired.
- **Main:** 1) initiate payment → 2) backend creates payment INITIATED + gateway session → 3) redirect to gateway → 4) user pays → 5) gateway sends IPN → 6) backend **verifies with gateway API** → 7) payment SUCCESS → 8) booking CONFIRMED + seats SOLD (atomic) → 9) tickets issued → 10) UI polls booking and shows success.
- **Alt (failure/cancel at gateway):** payment FAILED/CANCELLED → booking stays PENDING_PAYMENT until hold expiry; user may retry. **Alt (duplicate IPN):** second callback matches already-transitioned payment → acknowledged, no-op (BR-045). **Alt (user closes gateway):** pending state; IPN or expiry resolves.
- **Post:** success redirect is *display only* — ticket shown only after backend confirms.

## UC-006 View ticket
- **Actors:** Passenger · **FRs:** FR-040, FR-041 · **Pre:** booking CONFIRMED. **Main:** open booking → ticket(s) with seat, code, QR-ready string. **Post:** none.

## UC-007 Verify ticket (boarding)
- **Actors:** Operator/AD · **FRs:** FR-042 · **BRs:** BR-065
- **Pre:** staff authenticated with role. **Main:** 1) enter/scan code → 2) backend validates ticket+trip → 3) mark VERIFIED/USED → 4) shows passenger+seat.
- **Alt:** unknown code → not-found error; already used → shows who/when (idempotent warning); ticket of another operator → 403.
- **Post:** usage recorded; cannot be silently reverted (admin only).

## UC-008 Cancel booking
- **Actors:** Passenger, AD · **FRs:** FR-050–FR-053 · **BRs:** BR-060, BR-061, BR-062
- **Pre:** CONFIRMED/TICKETED, before deadline, own booking.
- **Main:** 1) request cancel → 2) system evaluates deadline/fee → 3) refund amount computed → 4) booking CANCELLED, seats released, tickets VOID, refund record created → 5) confirmation shown.
- **Alt:** past deadline → 409 NOT_CANCELLABLE. **Alt:** unpaid booking → simply expire/release.
- **Post:** audit entry; refund status MANUAL_PENDING or SUCCESS per policy.

## UC-009 Manage routes & stops (operator)
- **Actors:** OP · **FRs:** FR-060 · **BRs:** BR-001–BR-005
- **Main:** create route → add stops with sequence auto-assign → edit order → save; validation rejects duplicate/out-of-range sequences and boarding/drop inversions.
- **Post:** route usable by trips only when ≥2 stops (BR-003).

## UC-010 Create / cancel trip (operator)
- **Actors:** OP · **FRs:** FR-062, FR-063, FR-065 · **BRs:** BR-070, BR-071
- **Main (create):** pick route, date, times, vehicle → validate layout/vehicle fit → trip SCHEDULED; seats generated from layout.
- **Main (cancel):** reason + **affected bookings listed** → confirm → trip CANCELLED → all non-cancelled bookings auto-CANCELLED with full refund flag → passengers notified (log/UI state).
- **Post:** audit; passengers see status in history.

## UC-011 Report delay (operator)
- **Actors:** OP · **FRs:** FR-063 · **Main:** set delay minutes + reason → trip DELAYED → visible on search/detail. **Alt:** clearing delay returns SCHEDULED.

## UC-012 Admin: manage operator & roles
- **Actors:** AD · **FRs:** FR-070, FR-071 · **Main:** create operator → assign staff account → audit log entry. Ownership matrix: see BR-075.

## UC-013 Admin: reconciliation & refund resolution
- **Actors:** AD · **FRs:** FR-036, FR-071, FR-052 · **Main:** list payments by gateway txn id → compare state → mark refund DONE for MANUAL_PENDING records (with note).

## UC-014 Process gateway callback (system)
- **Actors:** SYS · **FRs:** FR-031, FR-033, FR-034 · **BRs:** BR-040, BR-045
- **Main:** receive IPN → verify signature + call gateway validation endpoint with received txn id → if VALID & SUCCESS → transition payment → confirm booking (atomic) → 200 ACK.
- **Alt:** verification fails → log, respond 200/acknowledged-but-pending (retry-safe), payment stays PENDING. Unknown txn → 404 logged. **Never trusts payload amounts alone** (BR-041).
- **Post:** exactly-once booking confirmation.
