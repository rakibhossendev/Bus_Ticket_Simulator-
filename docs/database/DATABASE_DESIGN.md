# Database Design — MongoDB

**Status: PROPOSED (Stage 2 artifact).** Entities from [`../domain/DOMAIN_MODEL.md`](../domain/DOMAIN_MODEL.md); collections detailed in [`COLLECTION_SCHEMAS.md`](./COLLECTION_SCHEMAS.md); races in [`TRANSACTION_STRATEGY.md`](./TRANSACTION_STRATEGY.md); indexes in [`INDEX_STRATEGY.md`](./INDEX_STRATEGY.md).

## 1. Design principles

1. **Reference, don't embed** across ownership boundaries (booking embeds a fare *snapshot*, not the route).
2. **Embed what is read together and written together** (occupancy inside seat; passengers inside booking subcollection or array — see §3).
3. **The database enforces invariants** the app must not violate: unique indexes, state-transition filters, schema validation. App checks exist for *good errors*, DB checks exist for *correctness*.
4. **Transactions only where atomicity pays** — MongoDB needs a replica set; target = Atlas free tier or Docker single-node RS (dev). Standalone `mongod` ⇒ transactions fail; documented in dev setup (Stage 3, not created now).
5. IDs: ObjectId, with human-facing **string references** (`bookingRef`, `ticketCode`, `storeOrderId`) for gateway and support use.

## 2. Collection map (17)

| # | Collection | Owner module | Cardinality notes |
|---|---|---|---|
| 1 | `users` | auth | Better Auth standard fields + `role`, `operatorId?` |
| 2 | `sessions` / `accounts` / `verifications` | auth | Better Auth managed — **do not custom-mutate** |
| 3 | `operators` | admin | |
| 4 | `stations` | trips | shared library, soft-archive |
| 5 | `routes` | trips | 1 per route |
| 6 | `route_stops` | trips | 1 doc per stop-pair position (ordered) |
| 7 | `vehicles` | trips | |
| 8 | `seat_layouts` | trips | template for vehicle |
| 9 | `trips` | trips | instantiates route+vehicle+date |
| 10 | `trip_stops` | trips | snapshot of route order + times |
| 11 | `seats` | seats | **1 doc per seat per trip** (race document) |
| 12 | `bookings` | bookings | + embedded `passengers[]` |
| 13 | `idempotency_keys` | bookings | TTL-expired |
| 14 | `payments` | payments | 1 active per booking (partial unique) |
| 15 | `refunds` | payments | |
| 16 | `tickets` | tickets | 1 per passenger |
| 17 | `audit_logs` | shared/audit | append-only |

## 3. Key structural decisions (proposed)

| Decision | Choice | Why / rejected |
|---|---|---|
| Seat storage | **1 document per seat per trip** with `occupancy[]` | single-document atomic guard for concurrent booking (ADR-002). Rejected: one doc per trip containing all seats (concurrent updates to same doc serialize whole map; risk of contention & huge docs for 50+ seats is low but the *guard* is harder) and "booking-centric seats" (no atomic cross-booking exclusion without multi-doc tx) |
| Passengers | **embedded array** in booking | read/write together; ≤ ~10 items; no independent lifecycle. Rejected: separate collection (join on every read, little gain at this scale) |
| Segment | `boardSeq`/`dropSeq` on booking + occupancy | no join table; overlap check compares ints (BR-030) |
| Fare | snapshot fields on booking (`fareBreakdown`) | BR-051 price history immunity |
| Money | integer **poisha** (`amount`), currency `BDT` | float forbidden (GTFS/ISO currency guidance, DOMAIN_RESEARCH S1) |
| Timestamps | `createdAt/updatedAt` via timestamps option; all `at` fields UTC | consistent ordering, TTL compatibility |
| Validation | JSON Schema (Mongoose schema + `validator: 'jsonSchema'` in prod optionally) | DB-level floor for critical collections (`bookings`, `payments`, `seats`) |

## 4. Consistency strategy

| Scenario | Mechanism |
|---|---|
| Concurrent seat claim | atomic conditional `updateOne` with overlap-negating filter (ADR-002) — no transaction needed for the claim itself |
| Booking + seats + payment confirm | multi-document **transaction** (confirm path only) |
| Duplicate callback | idempotent state transition via `findOneAndUpdate({state:'PENDING'},…)`, unique `storeOrderId` |
| Expired holds | TTL index on `seats.occupancy.expiresAt` + interval sweeper reconciler (belt & braces: sweeper also cancels EXPIRED bookings) |
| Orphan PENDING_PAYMENT bookings | sweeper at hold expiry → EXPIRED, payment → EXPIRED |
| Read-your-writes (user sees booking status) | same primary; no secondaries used in v1 (single-node RS) |

## 5. Explicitly rejected for v1

Change streams · CQRS/read models · sharding · denormalized trip availability counters (counts are computed on query; revisit only if NFR-003 fails — flagged in `RISK_REGISTER` RISK-006).
