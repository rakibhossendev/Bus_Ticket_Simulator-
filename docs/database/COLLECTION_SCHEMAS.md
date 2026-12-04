# Collection Schemas

**Status: PROPOSED.** Field-level contract for v1. `PK`/`FK` = index-backed (see [`INDEX_STRATEGY.md`](./INDEX_STRATEGY.md)). Types in Mongoose-ish notation. Money = integer poisha, currency `BDT`.

## 1. Auth (Better Auth managed)

**`users`** — `id`, `email` (PK, unique), `name`, `phone?`, `role` ∈ {PASSENGER, OPERATOR_ADMIN, PLATFORM_ADMIN} (default PASSENGER), `operatorId?` (FK → operators, required when role=OPERATOR_ADMIN), `status` ∈ {ACTIVE, SUSPENDED}, `createdAt/updatedAt`, `image?`, `emailVerified`.
**`sessions`, `accounts`, `verifications`** — managed by Better Auth; treated as read-only by other modules (BR-076 relies on session validation).

## 2. Network & inventory

**`operators`** — `name`, `code` (PK), `status` ∈ {ACTIVE, SUSPENDED}, `contact{phone,email}`, `address?`, timestamps.
**`stations`** — `name`, `code` (PK), `city`, `address?`, `geo{lat,lng}?`, `status` ∈ {ACTIVE, ARCHIVED} (BR-005).
**`routes`** — `operatorId` (FK), `name`, `code` (PK, per operator), `status` ∈ {DRAFT, PUBLISHED}, `stopCount`, timestamps.
**`route_stops`** — `routeId` (FK), `sequence` (PK combo, BR-001), `stationId` (FK), `dwellMinutes` (≥0), `legFareToNext` (poisha, >0, null on last), `isBoarding`, `isDrop`.
**`vehicles`** — `operatorId` (FK), `regNo` (PK), `type` ∈ {MINIBUS, COACH, DOUBLE_DECKER}, `seatLayoutId` (FK), `status` ∈ {ACTIVE, RETIRED}.
**`seat_layouts`** — `operatorId`, `name`, `rows`, `columns`, `pattern` (e.g. `"2+2"`, `"2+1"`), `seats[{label, deck, row, col, type∈{STANDARD, PREMIUM, WHEELCHAIR, BLOCKED}}]`, `blockedLabels[]`.
**`trips`** — `routeId` (FK), `vehicleId` (FK), `operatorId` (FK, denormalized for scoping), `serviceDate` (YYYY-MM-DD), `departureAt`, `arrivalAt`, `status` ∈ {SCHEDULED, DELAYED, DEPARTED, ARRIVED, CANCELLED}, `delayMinutes` (≥0), `delayReason?`, `replacesTripId?`, `seatsTotal`, `seatsAvailable`, `version` (optimistic), timestamps.
**`trip_stops`** — `tripId` (FK), `sequence`, `stationId`, `schedArrivalAt`, `schedDepartureAt`, `isBoarding`, `isDrop`. Snapshot (BR-004).
**`seats`** — `tripId` (FK), `label` (e.g. "A1"), `deck`, `row`, `col`, `type`, `status` ∈ {FREE, BLOCKED}, `occupancy[]` where occupancy = `{boardSeq, dropSeq, state ∈ {HELD, SOLD}, bookingId, userId, expiresAt?, holdId}`, timestamps. **PK = (tripId, label).**

## 3. Commerce

**`bookings`** — `ref` (PK, human string e.g. `BT-8F2K4Q`), `idempotencyKey` (FK), `userId` (FK), `tripId` (FK), `operatorId` (denorm), `boardSeq`, `dropSeq`, `boardStationId`, `dropStationId`, `passengers[{pid, name, phone, age, seatLabel}]`, `fareBreakdown{base, total}`, `currency:'BDT'`, `state` ∈ {PENDING_PAYMENT, CONFIRMED, CANCELLED, EXPIRED, COMPLETED} (BR-080), `holdExpiresAt`, `cancelledAt?`, `cancelReason?`, `refundId?`, `departureAt` (denorm for sorting/expiry), timestamps.
**`idempotency_keys`** — `key` (PK, header value), `userId`, `endpoint`, `responseStatus`, `responseBody`, `expiresAt` (TTL 24h).
**`payments`** — `bookingId` (FK), `storeOrderId` (PK, our id sent to gateway), `gatewayTxnId?` (unique, sparse), `amount` (== booking total, BR-052), `currency`, `state` ∈ {INITIATED, PENDING, SUCCESS, FAILED, CANCELLED, EXPIRED, PENDING_REVIEW, MANUAL_PENDING, REFUNDED} (BR-043), `method?`, `rawIpnLog[] {at, payloadHash, verified}`, `validatedAt?`, `updatedAt`, timestamps. **Unique partial: (bookingId) where state ∈ {INITIATED,PENDING}** (BR-042).
**`refunds`** — `bookingId`, `paymentId`, `amountDue`, `fee`, `reason` ∈ {USER_CANCEL, TRIP_CANCEL, DUPLICATE}, `state` ∈ {MANUAL_PENDING, DONE, REJECTED}, `resolvedBy?`, `note?`, timestamps.
**`tickets`** — `bookingId` (FK), `pid` (passenger id), `code` (PK, unique, non-sequential), `seatLabel`, `tripId`, `state` ∈ {ISSUED, VERIFIED, USED, VOID} (BR-066/067), `verifiedBy?`, `verifiedAt?`, timestamps.
**`audit_logs`** — `actorId?`, `actorRole`, `action` (enum per BR-079), `entity`, `entityId`, `before?`, `after?`, `correlationId`, `ip?`, `at`. Append-only.

## 4. Validation floor (DB-level)

Mongoose schemas validate on write; JSON-Schema `validationLevel:'moderate'` recommended for `bookings`, `payments`, `seats` (state enums, amount > 0, required refs). Unknown fields stripped; every write path must go through its owning module's repository (MODULE_BOUNDARIES rule 1).

## 5. Notes / proposals

- `trips.seatsAvailable` is a **denormalized hint** recomputed on occupancy change *within the same atomic write where possible*; authoritative count = query over `seats.occupancy` (conservative rule: hint may lag, never exceed truth). *(proposed; risk RISK-006 tracks the alternative — authoritative counter document.)*
- Passenger PII lives only in `bookings.passengers` + `users` (NFR-008); never in `audit_logs` payloads.
