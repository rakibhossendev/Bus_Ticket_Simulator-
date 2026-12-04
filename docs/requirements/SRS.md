# Software Requirements Specification — Bus Ticket Booking Platform

**Status: PROPOSED — requires owner sign-off (Stage 1 exit criterion).**
Direction: professionally engineered bus ticket booking platform (owner brief 2026-12-01, DEC-005). Stack context: DEC-004.
Labels: `MUST` = required for v1 · `SHOULD` = desirable, cut first · status of every requirement is **proposed** until this document is approved.
Companions: [`USE_CASES.md`](./USE_CASES.md) · [`ACCEPTANCE_CRITERIA.md`](./ACCEPTANCE_CRITERIA.md) · [`REQUIREMENT_TRACEABILITY.md`](./REQUIREMENT_TRACEABILITY.md) · business rules in [`../domain/BUSINESS_RULES.md`](../domain/BUSINESS_RULES.md).

## 1. Product vision & purpose

A web platform where passengers search bus trips, choose seats, book, pay, and hold verifiable tickets — and where operators manage routes, schedules, seat inventory and disruptions; admin oversees the platform. Built as a solo portfolio project with production-grade engineering (auth, payments, concurrency correctness), **not** a Monte-Carlo simulation.

**Success:** a reviewer can book a seat end-to-end (search → seat → pay → ticket → cancel), two concurrent users cannot take the same seat, and payment success is only ever asserted by the gateway — never by the browser.

## 2. Stakeholders & user roles

| Role | Description | Primary needs |
|---|---|---|
| Guest (anonymous) | Visitor searching trips | Search, view seats/fares, register |
| Passenger (PASSENGER) | Registered customer | Book, pay, ticket, history, cancel |
| Operator staff (OPERATOR_ADMIN) | Staff of a bus operator | Manage routes, vehicles, seat layouts, trips, disruptions; view own bookings |
| Platform admin (PLATFORM_ADMIN) | Platform owner | Manage operators/users, oversee all bookings/payments, audit |
| System: SSLCommerz | Payment gateway | Initiate, notify (IPN), verify transactions |
| System: Gateway/webhooks | Callback sender | Same; treated as untrusted input |

## 3. Scope

**In scope (v1):** email/password auth + sessions (Better Auth); public trip search & seat map; seat hold with TTL; booking with passenger details; SSLCommerz payment (initiate → IPN → server-side verify → confirm); tickets with verification codes; cancellation + refund bookkeeping; operator CRUD (routes, stops, trips, vehicles, seat layouts); admin oversight; audit logging; four UI areas (public, passenger, operator, admin).

**Out of scope (v1):** multi-currency (BDT only — SSLCommerz), refunds executed *back through* the gateway (record + manual/admin action; see UNRES-03), seat resale/transfer, loyalty, mobile apps, microservices, multi-tenant SaaS pricing, real-time GPS tracking, native seat vendors' layouts, waitlists, group bookings, localization (English only).

## 4. Functional requirements

### 4.1 Authentication & accounts (FR-AUTH)
| ID | Requirement | Pri |
|---|---|---|
| FR-001 | Guest MUST be able to register with email + password via Better Auth. | MUST |
| FR-002 | Registered user MUST be able to log in / log out; sessions persist across restarts of the browser session and are revoked on logout. | MUST |
| FR-003 | The backend MUST validate every request's session server-side; frontend checks are UX only. | MUST |
| FR-004 | Roles MUST be PASSENGER, OPERATOR_ADMIN, PLATFORM_ADMIN; role assignment via registration default + admin grant. | MUST |
| FR-005 | Users MUST be able to view and edit their own profile (name, phone); email is immutable in v1. | SHOULD |

### 4.2 Search & browsing (FR-SEARCH)
| ID | Requirement | Pri |
|---|---|---|
| FR-010 | Guest/passenger MUST search trips by origin, destination, date (±0/1 day window). | MUST |
| FR-011 | Search results MUST show operator, departure/arrival times, duration, boarding/dropping points, fare, seats remaining (approximate: >0 / N). | MUST |
| FR-012 | Passenger MUST see a seat map for a trip: seat label, layout position, status (available/held/sold/blocked). | MUST |
| FR-013 | Search MUST exclude cancelled trips and trips whose departure has passed. | MUST |
| FR-014 | Search MUST support optional filters: operator, time-of-day band. | SHOULD |

### 4.3 Booking & seat reservation (FR-BOOK)
| ID | Requirement | Pri |
|---|---|---|
| FR-020 | Passenger MUST select boarding point, dropping point, seats and passenger details, then create a booking. | MUST |
| FR-021 | Selected seats MUST be reserved atomically at booking creation (hold) with a TTL; on expiry the hold releases automatically. | MUST |
| FR-022 | Two concurrent attempts for the same seat+segment MUST result in exactly one success (see BR-030). | MUST |
| FR-023 | Booking MUST enter PENDING_PAYMENT and be addressable by a stable booking reference shown to the user. | MUST |
| FR-024 | Booking creation MUST be idempotent per client request (Idempotency-Key header). | MUST |
| FR-025 | Passenger MUST be able to view their own bookings only (ownership enforced server-side). | MUST |
| FR-026 | Unpaid bookings MUST expire with the hold and release seats automatically. | MUST |

### 4.4 Payment — SSLCommerz (FR-PAY)
| ID | Requirement | Pri |
|---|---|---|
| FR-030 | Passenger MUST be able to initiate payment for a PENDING_PAYMENT booking → backend creates transaction with gateway, returns redirect URL. | MUST |
| FR-031 | Payment success MUST be determined **only** by gateway IPN/callback validated server-side against SSLCommerz — never by browser redirect. | MUST |
| FR-032 | Backend MUST handle success, failed, cancelled and pending gateway states and transition the payment record accordingly. | MUST |
| FR-033 | Duplicate IPN/callback deliveries MUST be idempotent (single transition, no double-confirmation). | MUST |
| FR-034 | On verified success: booking → CONFIRMED and seats → SOLD atomically. | MUST |
| FR-035 | Payment initiation MUST be idempotent per booking (one active transaction at a time). | MUST |
| FR-036 | Admin MUST be able to see payment records and match them against gateway references (reconciliation view). | SHOULD |

### 4.5 Tickets (FR-TICKET)
| ID | Requirement | Pri |
|---|---|---|
| FR-040 | On CONFIRMED booking the system MUST issue one ticket per passenger with a unique verification code. | MUST |
| FR-041 | Passenger MUST be able to view/print ticket details (trip, seat, code, passenger). | MUST |
| FR-042 | Operator/admin MUST be able to mark a ticket verified/used (and revert misuse via admin). | MUST |
| FR-043 | Tickets MUST NOT be issuable for cancelled/expired bookings. | MUST |

### 4.6 Cancellation & refund (FR-CANCEL)
| ID | Requirement | Pri |
|---|---|---|
| FR-050 | Passenger MUST be able to cancel their own CONFIRMED/TICKETED booking before the deadline (BR-060). | MUST |
| FR-051 | Cancellation MUST release seats and compute refund amount per policy (BR-061). | MUST |
| FR-052 | System MUST record refund status; if gateway refund is out of scope (UNRES-03), status is MANUAL_PENDING with admin action. | MUST |
| FR-053 | Passenger MUST NOT cancel after the deadline; system shows non-cancellable state. | MUST |

### 4.7 Operator operations (FR-OPERATOR)
| ID | Requirement | Pri |
|---|---|---|
| FR-060 | Operator staff MUST manage own routes: create/edit ordered stops (sequence, dwell time, fare legs). | MUST |
| FR-061 | Operator staff MUST manage vehicles and seat layouts (grid definition: rows, columns, layout string, seat types). | MUST |
| FR-062 | Operator staff MUST create/cancel trips (route + date + times + vehicle); cancel MUST trigger passenger handling (BR-070). | MUST |
| FR-063 | Operator staff MUST report a delay on a trip (delay minutes + reason), visible to passengers. | MUST |
| FR-064 | Operators MUST be scoped to their own data only (BR-075). | MUST |
| FR-065 | Operator staff MUST view bookings on their trips. | SHOULD |

### 4.8 Admin (FR-ADMIN)
| ID | Requirement |
|---|---|
| FR-070 | Admin MUST create/activate operators and grant OPERATOR_ADMIN to users. |
| FR-071 | Admin MUST view all bookings, payments, trips; resolve MANUAL_PENDING refunds. |
| FR-072 | Admin MUST read audit logs (auth events, payment events, cancellations, admin actions). |

## 5. Non-functional requirements

| ID | Requirement |
|---|---|
| NFR-001 | **Concurrency:** seat double-sell must not occur under concurrent load (verified by concurrency tests). |
| NFR-002 | **Security:** OWASP Top-10 basics covered — server-side authz, input validation, rate limiting, no secrets in repo; payment state never client-asserted. |
| NFR-003 | **Performance:** search and seat-map p95 < 500 ms at 100 concurrent users on modest hardware (target, not SLA). |
| NFR-004 | **Consistency:** booking/payment/seat state transitions are atomic and auditable; no terminal state reachable twice. |
| NFR-005 | **Availability:** single-region, single-instance acceptable for v1; graceful error page on backend failure. |
| NFR-006 | **Usability:** core journey completable without documentation; responsive from 360 px to desktop. |
| NFR-007 | **Observability:** structured logs with correlation id on every request; errors carry codes, not stack traces, to clients. |
| NFR-008 | **Data:** PII limited to name/phone/email; never logged; retained while account exists (deletion = admin task). |
| NFR-009 | **Testability:** every BR maps to at least one automated test (see traceability). |

## 6. Assumptions & unresolved items

| ID | Item | Status |
|---|---|---|
| UNRES-01 | Cancellation deadline / fee values (proposed in BR-061) need owner approval. | unresolved |
| UNRES-02 | Hold TTL value (proposed 10 min, BR-031). | unresolved |
| UNRES-03 | Whether gateway refund API is integrated or refunds are admin-manual in v1. | unresolved |
| UNRES-04 | SSLCommerz merchant credentials (sandbox vs production) and store password custody. | unresolved (external) |
| UNRES-05 | Deployment target (hosting provider, MongoDB Atlas vs self-hosted) — affects NFR-003/005. | unresolved |
| UNRES-06 | Fare computation exactness: proposed per-leg formula (BR-050) vs table-driven fares. | unresolved |
| ASSUM-01 | Single currency BDT; English-only UI; synthetic seed data only. | assumption |
