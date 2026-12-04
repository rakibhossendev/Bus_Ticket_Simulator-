# Domain Lifecycles — State Machines

**Status: PROPOSED.** Transitions are enforced server-side; illegal transitions rejected (BR-080 family). Guards reference [`BUSINESS_RULES.md`](./BUSINESS_RULES.md).

## 1. Booking

```mermaid
stateDiagram-v2
    [*] --> PENDING_PAYMENT : create + seats HELD (BR-032)
    PENDING_PAYMENT --> CONFIRMED : verified IPN success (BR-046)
    PENDING_PAYMENT --> EXPIRED : hold TTL elapsed (BR-031)
    PENDING_PAYMENT --> CANCELLED : user cancels unpaid
    CONFIRMED --> COMPLETED : trip ARRIVED + tickets used
    CONFIRMED --> CANCELLED : user cancel ≤ deadline (BR-060)\nor trip cancelled (BR-070)
    EXPIRED --> [*]
    CANCELLED --> [*]
    COMPLETED --> [*]
```

| From | To | Trigger | Guard | Side effects |
|---|---|---|---|---|
| — | PENDING_PAYMENT | `POST /bookings` | BR-010/011/030/081, idempotency | seats HELD, holdExpiresAt set, fare snapshot |
| PENDING_PAYMENT | CONFIRMED | verified IPN | BR-040/041/045 | seats SOLD, tickets issued, payment SUCCESS (one transaction) |
| PENDING_PAYMENT | EXPIRED | TTL sweep | BR-031 | seats released, payment (if any) left PENDING→CANCELLED |
| CONFIRMED | CANCELLED | user/admin | BR-060/061, or BR-070 | seats released, tickets VOID, refund record |

`DELAYED` is **not** a booking state — delays are a trip overlay (BR-071). `COMPLETED` is reached by trip arrival (operator action), not by ticket verification alone.

## 2. Payment (SSLCommerz)

```mermaid
stateDiagram-v2
    [*] --> INITIATED : /payments/initiate (BR-042)
    INITIATED --> PENDING : gateway session created, user redirected
    PENDING --> SUCCESS : IPN + server validation OK (BR-041)
    PENDING --> FAILED : gateway reports failure
    PENDING --> CANCELLED : user aborts at gateway
    PENDING --> EXPIRED : booking expired, no callback (BR-044)
    SUCCESS --> MANUAL_PENDING : refund recorded (BR-063)
    MANUAL_PENDING --> REFUNDED : admin confirms gateway refund done
    FAILED --> [*]
    CANCELLED --> [*]
```

- **Idempotency:** every terminal transition is `findOneAndUpdate(state=X → Y)`; duplicate IPNs match no document → no-op (BR-045).
- `SUCCESS` is the **only** state that can confirm a booking (BR-040).
- Amount/txn mismatch during validation → `PENDING_REVIEW` (admin) — state exists in BR-041 note; not drawn above for brevity.

## 3. Ticket

`ISSUED → VERIFIED` (first successful verification, BR-065) → `USED` (operator confirms boarding) ; `ISSUED|VERIFIED → VOID` (booking cancelled, BR-067). Verify on wrong trip/operator → rejected, state unchanged.

## 4. Trip

`SCHEDULED → DELAYED` (operator reports, BR-071) → `SCHEDULED` (delay cleared) ; `SCHEDULED|DELAYED → CANCELLED` (BR-070, cascade) ; `→ DEPARTED → ARRIVED` (operator, time-graded) ; `CANCELLED` terminal (BR-072).

## 5. Seat occupancy (within a trip)

`(free) → HELD (booking create) → SOLD (payment success)` ; `HELD → free (expiry/cancel)` ; `SOLD → free (cancelled booking)` ; any → `BLOCKED` (operator, BR-034). All transitions happen under the atomic guard of [`../database/TRANSACTION_STRATEGY.md`](../database/TRANSACTION_STRATEGY.md).

## 6. Seat hold (UX-level)

Hold TTL is stored **inside** the occupancy (`expiresAt`), not as a separate collection; the sweeper releases `HELD` past expiry (BR-031). A separate `seat_holds` entity was considered and **rejected** (would double-write the occupancy source of truth) — logged in `DECISIONS.md`.
