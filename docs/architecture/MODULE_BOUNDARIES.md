# Module Boundaries — Backend

**Status: PROPOSED.** Rules enforced by review (`AGENTS.md` §4) and, where practical, lint/import checks. Context: [`SYSTEM_ARCHITECTURE.md`](./SYSTEM_ARCHITECTURE.md).

## 1. Modules

| Module | Responsibility | Owns collections | Public service API (others may call) | May depend on |
|---|---|---|---|---|
| `auth` | register/login/logout, sessions, roles (Better Auth glue) | `users`, `sessions`, `accounts` | `getSessionUser`, `requireRole` | shared |
| `trips` | routes, stops, vehicles, seat layouts, trips, delays | `operators`(read), `stations`, `routes`, `vehicles`, `seat_layouts`, `trips` | `getTrip`, `assertTripBookable`, `cancelTripCascade` | shared, audit |
| `seats` | per-trip seats, occupancy, atomic reserve/release | `seats` | `reserve`, `release`, `snapshot`, `releaseForBooking` | shared, audit |
| `bookings` | booking lifecycle, passengers, expiry, idempotency | `bookings`, `booking_passengers`, `idempotency_keys` | `create`, `get`, `cancel`, `expireIfDue` | seats, trips, audit |
| `payments` | SSLCommerz initiate/IPN/verify, refund records | `payments`, `refunds` | `initiate`, `processIpn`, `getForBooking` | bookings, trips(read), audit |
| `tickets` | issuance, verification, usage | `tickets` | `issueForBooking`, `verify`, `voidForBooking` | shared, audit |
| `operator` | operator-scoped admin surfaces (route/trip CRUD facades, own bookings view) | — (delegates) | — | trips, bookings, tickets |
| `admin` | user/operator management, refunds resolution, audit read | `operators`(write), `audit_logs`(read) | `grantRole`, `resolveRefund` | auth, bookings, payments, audit |
| `shared` | config, db, errors, logger, audit writer | `audit_logs` (via audit) | `audit.record`, `AppError`, `db` | — |

## 2. Dependency rules

1. **No cross-module repository access.** A module never reads/writes another module's collections directly — always via that module's service API.
2. **No cyclic dependencies.** Dependency direction: `admin/operator → bookings/tickets/trips → seats → trips → shared`. `payments → bookings` is allowed; `bookings` must **never** import `payments` (confirmation is pushed *in* by payments, not pulled).
3. **Domain events, not deep call chains** (only where a chain appears): `payments` emits `payment.succeeded` consumed by `bookings`/`tickets` inside the same process — declared in each module's public API, no generic event bus library.
4. **`shared/` stays domain-free.** No entities, no business rules, no collections other than audit.
5. **Frontend never imports backend internals** and vice versa; only `/api/v1` contract ([`../api/API_DESIGN.md`](../api/API_DESIGN.md)) connects them.
6. New module = must declare: responsibility, owned collections, public API, allowed deps (table update = part of the PR).

## 3. Why these seams

- Collections are partitioned so **transactions stay visible**: `seats` owns the race-critical document; `bookings`+`payments` coordinate the confirm transaction across their own collections only.
- `operator`/`admin` are *facade* modules (authorization-scoped surfaces) to avoid leaking cross-module query logic into routes.
- Rejected alternative: "one services folder, no module structure" — rejected because collection ownership blurs and the seat race becomes unreviewable (logged in DECISIONS.md).

## 4. Out-of-scope modules (do not build in v1)

notification/email dispatcher · search index service · reporting/analytics · multi-tenancy · recommendation. Each may be added later as a module if requirements demand (re-enter Stage 1).
