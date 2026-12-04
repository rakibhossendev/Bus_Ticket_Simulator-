# Domain Model — Bus Ticket Booking Platform

**Status: PROPOSED (Stage 2 design artifact).** Entity concepts from [`DOMAIN_RESEARCH.md`](./DOMAIN_RESEARCH.md); rules from [`BUSINESS_RULES.md`](./BUSINESS_RULES.md); lifecycles in [`DOMAIN_LIFECYCLES.md`](./DOMAIN_LIFECYCLES.md). This model is the source for [`../database/COLLECTION_SCHEMAS.md`](../database/COLLECTION_SCHEMAS.md).

## 1. Entity overview

```mermaid
erDiagram
    OPERATOR ||--o{ ROUTE : owns
    ROUTE ||--o{ ROUTE_STOP : "ordered stops"
    ROUTE_STOP }o--|| STATION : references
    OPERATOR ||--o{ VEHICLE : owns
    VEHICLE ||--|| SEAT_LAYOUT : "has"
    ROUTE ||--o{ TRIP : "instantiates"
    VEHICLE ||--o{ TRIP : assigned_to
    TRIP ||--o{ TRIP_STOP : "timed stops"
    TRIP ||--o{ SEAT : "per-trip seat"
    TRIP ||--o{ BOOKING : carries
    SEAT ||--o{ OCCUPANCY : "segment intervals"
    BOOKING ||--o{ BOOKING_PASSENGER : contains
    BOOKING ||--|| PAYMENT : "1 active"
    BOOKING ||--o{ TICKET : "1 per passenger"
    BOOKING ||--o{ REFUND : possibly
    USER ||--o{ BOOKING : places
    USER }o--|| OPERATOR : "staff of (optional)"
```

## 2. Entities & key invariants

| Entity | Key fields | Invariants (BR) |
|---|---|---|
| **User** | email*, role, name, phone, status | email unique (Better Auth); role ∈ enum (BR-075) |
| **Operator** | name, status(ACTIVE/SUSPENDED), contact | only ACTIVE operators' trips searchable |
| **Station** (terminal/stop location) | name, city, code, geo | soft-archived if referenced (BR-005) |
| **Route** | operatorId, name, code, status | ≥2 stops to publish (BR-003); stop order immutable once future trips exist (BR-004) |
| **RouteStop** | routeId, sequence*, stationId, dwellMinutes, legFareToNext | sequence unique/contiguous per route (BR-001/002); legFare > 0 (BR-052) |
| **Vehicle** | operatorId, regNo, type, active | layout required before trips (BR-073) |
| **SeatLayout** | vehicleId, name, rows, columns, pattern, seats[] | seats unique labels; BLOCKED types flagged (BR-034) |
| **Trip** | routeId, vehicleId, serviceDate, depTime, arrTime, status, delayMin, delayReason, replacesTrip? | status ∈ {SCHEDULED, DELAYED, DEPARTED, ARRIVED, CANCELLED}; dep>now for booking (BR-013); arr>dep (BR-074) |
| **TripStop** | tripId, sequence, stationId, schedArr, schedDep, isBoarding, isDrop | mirrors route order at creation (snapshot) |
| **Seat** (per trip) | tripId, label, deck, row, col, type, occupancy[] | ≤1 active non-overlapping occupancy (BR-030); never BLOCKED sold (BR-034) |
| **Occupancy** (embedded in Seat) | boardSeq, dropSeq, state(HELD\|SOLD), bookingId, expiresAt? | atomic write (BR-032); release on cancel/expire (BR-062) |
| **Booking** | ref*, userId, tripId, boardSeq, dropSeq, fare, state, holdExpiresAt, idempotencyKey | state machine (BR-080); ref unique/never reused (BR-082); ownership (BR-083) |
| **BookingPassenger** | bookingId, name, phone, age, seatLabel | count ≤ seats held (BR-081); seatLabel unique per booking |
| **Payment** | bookingId, gatewayTxnId*, storeOrderId, amount, currency(BDT), state, rawLog[] | 1 active per booking (BR-042); state machine (BR-043); verify-before-confirm (BR-041) |
| **Ticket** | bookingId, passengerId, code*, state, verifiedBy, verifiedAt | unique code (BR-065); issued only if CONFIRMED (BR-066); void on cancel (BR-067) |
| **Refund** | bookingId, paymentId, amount, fee, reason, state(MANUAL_PENDING/DONE) | ≤ paid (BR-053); fee per BR-061 |
| **IdempotencyKey** | key*, userId, endpoint, responseHash, expiresAt | replay → stored response (BR-084) |
| **AuditLog** | actorId, actorRole, action, entity, entityId, before, after, correlationId, at | append-only, never deleted (BR-079) |

## 3. Design decisions embedded (all **proposed**)

1. **Seat = per-trip document with embedded occupancy intervals** — enables the atomic overlap-guarded update (single-document atomicity, no multi-doc transaction for the race itself). Rationale: [`../database/TRANSACTION_STRATEGY.md`](../database/TRANSACTION_STRATEGY.md).
2. **TripStop snapshots route stop order** — later route edits can't corrupt sold trips (supports BR-004).
3. **Segment modelled as two sequences on booking** (`boardSeq`,`dropSeq`) — no separate JourneySegment entity in v1 (BR-012); research option "seat reuse across segments" not adopted (UNRES-07 recommends forbid).
4. **Payment is a child of Booking with one active txn** — mirrors PNR≠ticket evidence (DOMAIN_RESEARCH §6).
5. **Refund as its own record** — booking stays the source of truth for money paid; keeps reconciliation possible (BR-048).

## 4. Explicitly not modelled (v1)

Fare classes/promotions · waitlists · multi-trip itineraries · seat transfer/resale · seat map visual geometry beyond row/col · loyalty · real vehicle telemetry · gateway refunds execution (BR-063 manual).
