# Business Rules — Bus Ticket Booking Platform

**Status: PROPOSED — every rule needs owner sign-off.** `unresolved` flag = policy value or choice not yet decided (see SRS §6).
Each rule is written testable; `→ tests` links TC IDs in [`../testing/TEST_STRATEGY.md`](../testing/TEST_STRATEGY.md).

## A. Route & stop ordering (BR-001…009)

| ID | Rule | Status |
|---|---|---|
| BR-001 | Each route stop has a `sequence` unique within its route; list order = ascending sequence. → AC-018 | proposed |
| BR-002 | Sequences start at 1 and are contiguous; reordering renumbers atomically (no gaps). | proposed |
| BR-003 | A route becomes *publishable* (usable by trips) only with ≥ 2 stops. | proposed |
| BR-004 | Once a route has **future** trips, its stop set and order are immutable; only dwell time and fares remain editable (prevents retroactively changing sold itineraries). | proposed |
| BR-005 | Stops are platform-level entities shared across routes; deleting a stop used by future trips is forbidden (soft-archive instead). | proposed |

## B. Boarding / dropping validation (BR-010…019)

| ID | Rule | Status |
|---|---|---|
| BR-010 | Boarding and dropping points must be stops of the trip's route (membership check). | proposed |
| BR-011 | Boarding ≠ dropping, and `board_seq < drop_seq` (a segment always advances forward). → AC-006 | proposed |
| BR-012 | A booking covers exactly one segment per trip (multi-segment journeys out of scope v1 — UNRES-06). | proposed |
| BR-013 | Trips whose departure time ≤ now are not bookable; past segments never searchable. | proposed |

## C. Fare (BR-050…059)

| ID | Rule | Status |
|---|---|---|
| BR-050 | Fare = Σ over route legs between board and drop of `leg_fare`, plus class multiplier (if fare classes introduced). Legs stored per route-stop pair. | proposed (UNRES-06) |
| BR-051 | Fare is **snapshotted on the booking** at creation; later route price changes never alter existing bookings/refunds. | proposed |
| BR-052 | Fare must be > 0 and match the amount sent to the gateway (payment amount = booking amount, verified at IPN). → BR-041 | proposed |
| BR-053 | Refund/cancellation never exceeds amount actually paid. | proposed |

## D. Seat allocation & concurrency (BR-030…039)

| ID | Rule | Status |
|---|---|---|
| BR-030 | **Segment occupancy:** a seat may hold at most one *active* occupancy (held or sold) per trip whose `[board_seq, drop_seq)` **intervals do not overlap**. Non-overlapping reuse of the same seat on one trip is allowed by model, but v1 recommendation = **no reuse** (see UNRES-07). → AC-005 | proposed |
| BR-031 | A hold expires after **TTL = 10 min** (UNRES-02); expiry releases the seat and auto-cancels the booking (state EXPIRED). | proposed (value unresolved) |
| BR-032 | Seat reservation must be **atomic**: exactly one of N concurrent claimants wins; losers receive CONFLICT, nothing partial is written. | proposed |
| BR-033 | Seats are generated per trip from the vehicle's seat layout at trip creation; layout edits after that do not affect existing trips. | proposed |
| BR-034 | Operator-blocked seats (driver, maintenance, wheelchair denial if any) are `BLOCKED`, never sellable. | proposed |
| BR-035 | Seat-map statuses shown to users are truthful: sold/held/blocked excluded from selectable set. → AC-003 | proposed |
| BR-036 | Seat count for a trip = number of non-blocked seats; seats remaining on search results = count of seats free for the queried segment. | proposed |
| BR-037 | Overbooking is **not** performed: capacity is a hard ceiling (no factor > 1.0). | proposed |

## E. Booking lifecycle (BR-080…089)

| ID | Rule | Status |
|---|---|---|
| BR-080 | States: `PENDING_PAYMENT → CONFIRMED → COMPLETED`, with `→ CANCELLED` / `→ EXPIRED` exits; only listed transitions are legal (see [`../domain/DOMAIN_LIFECYCLES.md`](../domain/DOMAIN_LIFECYCLES.md)). | proposed |
| BR-081 | Booking requires ≥ 1 passenger with name, phone, age ≥ 0; passenger count ≤ seats held. | proposed |
| BR-082 | Booking reference is stable, human-quotable, unique; reused never (even after cancellation). | proposed |
| BR-083 | Only the owner (passenger) may read/cancel own bookings; operators see bookings **on their own trips**; admin sees all. → BR-075 | proposed |
| BR-084 | Duplicate-booking prevention: same `Idempotency-Key` → same response; same user+trip+seats re-attempted after expiry creates a *new* booking (no implicit resurrect). | proposed |

## F. Payment — SSLCommerz (BR-040…049)

| ID | Rule | Status |
|---|---|---|
| BR-040 | No CONFIRMED booking and no ticket without a **verified SUCCESS payment**. | proposed |
| BR-041 | Gateway redirect/IPN payload is untrusted: backend must re-validate txn via SSLCommerz validation API — matching `txnId`, amount, store currency. Mismatch → PENDING_REVIEW, never auto-confirm. | proposed |
| BR-042 | Exactly one *active* payment transaction per booking; re-initiation returns the existing session until terminal. → AC-012 | proposed |
| BR-043 | Payment states: `INITIATED → PENDING → SUCCESS \| FAILED \| CANCELLED`; `SUCCESS → REFUNDED/MANUAL_PENDING` only via admin. | proposed |
| BR-044 | User-closed browser / dead session ≠ failure: booking stays PENDING_PAYMENT until hold expiry; success later confirmed if valid IPN arrives before expiry. | proposed (edge policy) |
| BR-045 | Callback processing is **idempotent**: duplicate IPNs acknowledged and no-op after first transition. → AC-011 | proposed |
| BR-046 | Confirmation (payment SUCCESS → booking CONFIRMED + seats SOLD + tickets) is a single atomic unit; partial application impossible. → AC-010 | proposed |
| BR-047 | Secrets (store password, API keys) live only in env config; never logged, never in repo, never sent to client. | proposed |
| BR-048 | Reconciliation: admin can search payments by gateway txn id and compare gateway state (manual for v1). | proposed |

## G. Cancellation & refund (BR-060…064)

| ID | Rule | Status |
|---|---|---|
| BR-060 | Passenger cancellation allowed from CONFIRMED until **2 h before departure** (UNRES-01). Operator-caused cancellation bypasses the deadline (always cancellable/refundable). | proposed (value unresolved) |
| BR-061 | Refund = paid − fee; fee = **10% if > 24 h before departure, 50% if ≤ 24 h**; zero fee when operator cancels the trip. → AC-014 | proposed (values unresolved) |
| BR-062 | Cancelling releases all seats (occupancy removed), voids tickets, writes audit — atomically. | proposed |
| BR-063 | Refund amount is recorded with reference to the original payment txn; gateway refund execution = admin manual action in v1 (UNRES-03). | proposed |
| BR-064 | Completed (used) bookings cannot be cancelled by passenger; admin override logged only. | proposed |

## H. Ticket issuance & verification (BR-065…069)

| ID | Rule | Status |
|---|---|---|
| BR-065 | Verification code: unique, non-sequential, checked against trip+passenger; first valid verification → `VERIFIED`; repeat → shows prior result (idempotent); used at wrong trip/operator → rejected. → AC-013 | proposed |
| BR-066 | One ticket per passenger on the booking; issued only in CONFIRMED state, never for CANCELLED/EXPIRED. | proposed |
| BR-067 | Voided tickets (cancelled booking) fail verification permanently. | proposed |
| BR-068 | Ticket code is not a bearer secret for cancellation (cancellation requires session + ownership). | proposed |

## I. Trip operations (BR-070…074)

| ID | Rule | Status |
|---|---|---|
| BR-070 | Cancelling a trip cancels every non-cancelled booking on it with **full refund flag** (fee = 0), voids tickets, releases seats, audits each. → AC-016 | proposed |
| BR-071 | Delay = integer minutes ≥ 0 + reason; visible to passengers; scheduled times remain stored (delay is an overlay, not a rewrite). → AC-020 | proposed |
| BR-072 | Trip cancel/cannot be undone; a replacement trip must be created new (link `replaces_trip`). | proposed |
| BR-073 | A trip must reference a vehicle whose seat layout exists before publishing (seats generated at creation). | proposed |
| BR-074 | Departure validation: departure > now, arrival > departure, both within service date window. | proposed |

## J. Authorization & ownership (BR-075…079)

| ID | Rule | Status |
|---|---|---|
| BR-075 | **Ownership matrix (server-side enforced):** Guest → public search/trips only. Passenger → own profile, bookings, tickets, payments-initiation. OPERATOR_ADMIN → own operator's routes/vehicles/trips/seat-verification/bookings-on-own-trips. PLATFORM_ADMIN → everything + role grants + refund resolution + audit. | proposed |
| BR-076 | Frontend hiding of UI is never authorization; every protected route validates session **and** role **and** resource scope. | proposed |
| BR-077 | Role escalation impossible via payload (role field ignored on update by non-admin). | proposed |
| BR-078 | Payment callbacks are unauthenticated-by-session: authorization = gateway verification (BR-041), never cookies. | proposed |
| BR-079 | Audit-required events: login success/failure, booking create/cancel, payment transitions, ticket verify, trip cancel, role change. | proposed |

## Unresolved policy values (need owner decision, not engineering)

1. **UNRES-01** cancellation deadline & fee tiers (BR-060/061 values)
2. **UNRES-02** hold TTL (BR-031 value)
3. **UNRES-03** gateway refund integration vs manual
4. **UNRES-07** segment seat reuse: allow (yield) vs forbid (simplicity) — v1 recommendation: **forbid** (one seat = one trip occupancy)
