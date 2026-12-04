# System Architecture — Modular Monolith

**Status: PROPOSED (Stage 2 artifact).** Direction approved by owner brief: Next.js + Express + MongoDB + Better Auth + SSLCommerz (DEC-004), avoid overengineering (DEC-006). Module rules: [`MODULE_BOUNDARIES.md`](./MODULE_BOUNDARIES.md).

## 1. Topology

```mermaid
flowchart LR
    subgraph Client["Browser"]
        UI["Next.js App (TypeScript, shadcn/ui, Tailwind)"]
    end
    subgraph BE["Backend — single Express process (modular monolith)"]
        MW["Middleware: request id, logger, auth, validate, rate-limit, error"]
        subgraph Modules["Domain modules"]
            AUTH[auth] TRIPS[trips] SEATS[seats] BOOK[bookings]
            PAY[payments] TICK[tickets] OPS[operator] ADM[admin]
        end
        SH["shared: config, db, errors, audit"]
    end
    DB[(MongoDB)]
    GW["SSLCommerz gateway"]
    UI -->|"REST /api/v1 (session cookie)"| MW --> Modules
    PAY <-->|"server-to-server verify + IPN"| GW
    Modules --> SH --> DB
```

- **Deployment boundaries (v1):** 3 parts — frontend (Node/Next), backend (Node/Express), MongoDB (Atlas or local replica set). No queues, no cache layer, no microservices. Background work = in-process interval sweeper (hold expiry).
- **Why monolith:** solo dev, transactional booking domain (seat+booking+payment must be atomic) — distributed services would buy failure modes, not value (DEC-006).

## 2. Backend layers (every module follows)

```
routes/    HTTP layer: parse+validate input (zod), authz check, call service, map result→response
services/  domain logic: state machines, rules (BR-*), transactions; no Express types here
repositories/  persistence: Mongo driver/Mongoose queries, indexes; only layer touching collections
```

1. **Routes** never touch repositories; **services** never import Express; **repositories** never contain business rules.
2. Cross-module calls go through the target module's `service` interface (composition root wires dependencies in `app.ts`).
3. `shared/` = config (env), db client, error types + error handler, logger, audit writer. Nothing domain-specific may live there.

## 3. Request flows

**Booking creation:** `routes/bookings.create` → auth(session) → validate(zod) → `bookingService.create` → `seatService.reserve` (atomic occupancy guard, BR-032) → `bookingRepo.insert` → audit → 201.

**IPN callback (no session):** `routes/payments.ipn` → parse → `paymentService.processIpn` → gateway validation API (BR-041) → transition payment (idempotent) → **one transaction**: booking CONFIRMED + seats SOLD + tickets issued (BR-046) → 200 ack.

**Auth check:** `requireAuth` (Better Auth session via `auth.api.getSession`) → `requireRole(…)` → `requireResourceOwner(scope)`; frontend guards are cosmetic (BR-076).

## 4. Cross-cutting concerns

| Concern | Approach |
|---|---|
| Logging | Structured JSON (pino) with `correlationId` per request; PII-free (NFR-008); errors logged with stack, response carries code only |
| Errors | `AppError(code, status, details)` → single error middleware → envelope `{error:{code,message,details}}`; unexpected errors → 500 INTERNAL, no leak |
| Validation | zod schemas at route boundary; same schema shapes reused by frontend for forms |
| Config | typed env loader at boot; missing required vars → fail fast (BR-047) |
| Rate limiting | per-IP + per-session on auth/payment endpoints (see SECURITY_DESIGN) |
| Audit | `auditService.record()` on BR-079 events, same request context (correlation id) |

## 5. Frontend structure (Next.js App Router)

Route groups: `(public)` search/trip/checkout-intro · `(passenger)` bookings/tickets/profile · `(operator)` routes/vehicles/trips · `(admin)` users/operators/payments/audit. Server components for read-only pages; client components for forms/seat map. API client = typed fetch wrapper with credentials + error mapping. **No authorization logic trusted** (route guards are UX only).

## 6. Explicit non-decisions (open, tracked)

- ORM/driver: Mongoose *vs* native driver — **proposed: Mongoose** (schema validation + TS models; native driver acceptable if transactions simpler) → ADR pending.
- Realtime seat map (websocket) vs polling — **proposed: poll on open + on action** (cheap, adequate for v1).
- Hosting target — unresolved (UNRES-05).
