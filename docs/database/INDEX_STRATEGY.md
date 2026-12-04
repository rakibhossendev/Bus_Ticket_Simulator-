# Index Strategy

**Status: PROPOSED.** Every index exists because of a query pattern (Q) or invariant (U). Names are indicative.

## 1. Unique / partial — invariants the DB enforces (U)

| Collection | Index | Enforces |
|---|---|---|
| `users` | unique `email` | U: one account (Better Auth expects it) |
| `seats` | unique `{tripId, label}` | U: one seat doc per trip per label |
| `bookings` | unique `ref` | BR-082 never-reused reference |
| `bookings` | unique `{userId, idempotencyKey}` | BR-084 duplicate prevention |
| `payments` | unique `storeOrderId` | idempotent gateway ordering |
| `payments` | unique `gatewayTxnId` (sparse) | one record per gateway txn |
| `payments` | partial unique `{bookingId}` where `state ∈ {INITIATED,PENDING}` | BR-042 one active transaction |
| `tickets` | unique `code` | BR-065 |
| `route_stops` | unique `{routeId, sequence}` | BR-001 |
| `idempotency_keys` | unique `key` | replay guard |
| `audit_logs` | — (no unique) | append-only by convention |

**Overlap caveat (honest):** the segment-overlap rule (BR-030) **cannot** be a unique index — it is enforced by the atomic filter in `TRANSACTION_STRATEGY.md`. Indexes support it (query the seat by PK first); they do not replace it.

## 2. Query-pattern indexes (Q)

| # | Query (pattern) | Collection → index |
|---|---|---|
| Q1 | search: route/origin/dest/date, status active, dep > now | `trips {operatorId, serviceDate, status, departureAt}`; `route_stops {stationId, sequence}` for origin/dest resolution → route set, then `routes {_id}` |
| Q2 | trip detail + stops | `trip_stops {tripId, sequence}` |
| Q3 | seat map for trip | `seats {tripId}` (+ PK covers label) |
| Q4 | seats remaining hint | `seats {tripId, "occupancy.state"}` (covered by Q3 in practice; keep Q3) |
| Q5 | passenger booking history | `bookings {userId, createdAt:-1}` |
| Q6 | booking by reference | `bookings {ref}` (unique) |
| Q7 | operator's bookings on trips | `bookings {operatorId, "tripId", state}`; `trips {operatorId, serviceDate}` |
| Q8 | payment lookup by booking / gateway | covered by U-rows + `payments {bookingId}` |
| Q9 | expiry sweep | `seats {"occupancy.expiresAt": 1}` (TTL-ish; TTL monitors **root** `expiresAt` only — see §3), `bookings {holdExpiresAt, state}` |
| Q10 | audit browse | `audit_logs {at:-1, entity, entityId}` |
| Q11 | admin user/operator list | `users {role, createdAt:-1}`, `operators {name}` |

## 3. TTL

- Mongo TTL monitors work on **top-level or array-of-dates** fields: `seats.occupancy.expiresAt` is an array of dates → TTL index applies (monitor evaluates each), **but** TTL removal semantics delete *whole documents* — unacceptable for `seats`. **Decision (proposed): TTL on `idempotency_keys.expiresAt` only; seat-hold release = in-process sweeper** (`seats.releaseExpired()` every 30 s) + lazy release at read time. Documented in TRANSACTION_STRATEGY §5.
- `sessions` expiry handled by Better Auth's own TTL convention.

## 4. Index discipline

1. No index without a named query or invariant above (write cost).
2. Explain-plan check (Stage 3 tooling) for Q1/Q3/Q5 — flagged in NFR-003 verification.
3. Compound index order follows equality → range → sort.
