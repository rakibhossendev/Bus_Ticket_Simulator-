# Requirement Traceability

**Status: PROPOSED.** Matrix linking requirements → rules → use cases → acceptance/tests → design artifacts. Single source for coverage gaps.
Legend: ✅ covered · ⚠ partial · ❌ gap (must close before Stage 1 sign-off).

## 1. Main matrix

| FR | BR(s) | UC | AC | TC | Design location |
|---|---|---|---|---|---|
| FR-001…005 auth | BR-075,076,077 | UC-003 | AC-019 | TC-018 | api `/auth/*`; module `auth`; `users`,`sessions` |
| FR-010 search | BR-013 | UC-001 | AC-001,002 | TC-001 | `/trips/search`; module `trips` |
| FR-011 results | BR-036,050 | UC-001 | AC-001 | TC-002 | trips search response |
| FR-012 seat map | BR-035 | UC-002 | AC-003 | TC-003 | `/trips/:id/seats`; module `seats` |
| FR-020 create booking | BR-010,011,081 | UC-004 | AC-006 | TC-004 | `/bookings`; module `bookings` |
| FR-021 atomic hold | BR-030,031,032 | UC-004 | AC-004,005 | TC-005,006 | `seats` occupancy update (DB §transaction) |
| FR-022 concurrency | BR-032 | UC-004 | AC-005 | TC-007 | transaction strategy |
| FR-023 booking ref | BR-082 | UC-004 | — ❌ | — ❌ | bookings collection |
| FR-024 idempotent create | BR-084 | UC-004 | AC-007 | TC-008 | `idempotency_keys` |
| FR-025 ownership | BR-075,083 | UC-004 | AC-008 | TC-009 | authz middleware |
| FR-026 auto-expire | BR-031,080 | UC-004 | AC-004 | TC-010 | TTL index + expiry sweep |
| FR-030 initiate payment | BR-042,052 | UC-005 | AC-012 | TC-011 | `/payments/initiate` |
| FR-031 server verify | BR-040,041 | UC-005,014 | AC-009 | TC-012 | `/payments/ipn` + gateway client |
| FR-032 gateway states | BR-043,044 | UC-005 | ⚠ | TC-013 | payments state machine |
| FR-033 duplicate IPN | BR-045 | UC-014 | AC-011 | TC-014 | idempotent transition |
| FR-034 confirm atomic | BR-046,062 | UC-005 | AC-010 | TC-015 | Mongo transaction |
| FR-035 one active txn | BR-042 | UC-005 | AC-012 | TC-011 | unique partial index |
| FR-036 reconciliation | BR-048 | UC-013 | ❌ | ❌ | admin payments screen |
| FR-040 issue tickets | BR-066 | UC-006 | AC-013 | TC-016 | tickets collection |
| FR-041 view ticket | BR-068 | UC-006 | ⚠ | ❌ | passenger ticket screen |
| FR-042 verify ticket | BR-065,067 | UC-007 | AC-013 | TC-017 | `/tickets/verify` |
| FR-043 no ticket w/o pay | BR-040,066 | UC-005 | AC-009 | TC-012 | issuance guard |
| FR-050 cancel | BR-060,064 | UC-008 | AC-014,015 | TC-019 | `/bookings/:id/cancel` |
| FR-051 refund calc | BR-053,061,063 | UC-008 | AC-014 | TC-020 | refund policy service |
| FR-052 refund record | BR-063 | UC-008,013 | ⚠ | ❌ | refunds collection |
| FR-060 route CRUD | BR-001…005 | UC-009 | AC-018 | TC-021 | `/operators/me/routes` |
| FR-061 vehicle/layout | BR-033,034 | UC-009 | ❌ | ❌ | seat_layouts |
| FR-062 trip CRUD/cancel | BR-070,072,073,074 | UC-010 | AC-016 | TC-022 | trips + cascade |
| FR-063 delay | BR-071 | UC-011 | AC-020 | ❌ | trips.delay |
| FR-064 operator scoping | BR-075 | UC-012 | AC-017 | TC-023 | authz middleware |
| FR-070…072 admin | BR-075,079 | UC-012,013 | AC-021 | ❌ | admin module, audit_logs |
| NFR-001 concurrency | BR-032 | — | AC-005 | TC-007 | DB transactions |
| NFR-002 security | BR-041,076,047 | UC-014 | AC-009,019 | TC-024 | security design |

## 2. Coverage summary

- **❌ gaps (11):** FR-023 AC, FR-036 AC/TC, FR-041 TC, FR-052 TC, FR-061 AC/TC, FR-063 TC, FR-070…072 TC, AC-022 responsive TC. *Mechanical paths — must receive criteria/tests before Stage 1 sign-off and before Stage 5 respectively (owner may accept TC deferral to Stage 5).*
- **⚠ partial (3):** FR-032 (pending/gateway-retry states under-specified), FR-041 (print not specified), FR-052 (record-only refund flow).
- Every **BR** maps to ≥ 1 AC or TC except BR-002, BR-004, BR-012, BR-051, BR-073, BR-079 → currently covered by unit tests planned in `TEST_STRATEGY.md` §4 (marked ❌ there until written).

## 3. Change control

Adding an FR requires: new row here + at least one AC + BR links + design location + mention in SRS §4. Traceability is the canary — if this file is stale, the documentation set is not reviewable.
