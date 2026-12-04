# Acceptance Criteria — Bus Ticket Booking Platform

**Status: PROPOSED.** Testable Given/When/Then for the highest-risk requirements. `TC-xxx` IDs link to [`../testing/TEST_STRATEGY.md`](../testing/TEST_STRATEGY.md); full mapping in [`REQUIREMENT_TRACEABILITY.md`](./REQUIREMENT_TRACEABILITY.md).

| ID | FR / BR | Given | When | Then |
|---|---|---|---|---|
| AC-001 | FR-010 | Guest on search page | enters origin "Dhaka", dest "Chattogram", date tomorrow, submits | results list only active, future trips with fare, times, seats-left, boarding/drop points |
| AC-002 | FR-013 | a trip cancelled by operator | passenger runs same search | cancelled trip absent from results |
| AC-003 | FR-012 | trip with 40-seat layout, 7 sold, 2 held | passenger opens seat map | exactly those seats marked sold/held; rest available; layout positions match vehicle grid |
| AC-004 | FR-021 / BR-031 | passenger selects seat A1 | completes hold within TTL | seat becomes held; expiry timestamp set; after expiry (simulated clock) seat returns to available |
| AC-005 | FR-022 / BR-030 | two clients request same seat+segment simultaneously | both submits race | **exactly one** booking succeeds; other gets 409; final seat state = held by winner (concurrency test, N runs ≥ 50) |
| AC-006 | FR-020 / BR-011 | boarding sequence > dropping sequence chosen | booking submitted | 422 validation error naming both points; no booking created; no seat held |
| AC-007 | FR-024 | same Idempotency-Key replayed | second identical request | original response returned; **no second booking or seat hold** |
| AC-008 | FR-025 | user A owns booking B1 | A requests another user's booking id | 404/403; never the other's data |
| AC-009 | FR-031 | browser hits success redirect URL without IPN | backend checks booking | booking remains PENDING_PAYMENT; no ticket issued |
| AC-010 | FR-034 | valid verified IPN for booking | payment SUCCESS | payment=SUCCESS, booking=CONFIRMED, seats=SOLD, tickets issued — all in one transaction; single audit trail |
| AC-011 | FR-033 / BR-045 | same IPN delivered 3 times | subsequent callbacks | first confirms; other two return ack, change nothing (payment history shows 1 transition) |
| AC-012 | FR-035 / BR-042 | booking already has INITIATED payment | initiate again | returns existing session (idempotent); never two live transactions for one booking |
| AC-013 | FR-040 / BR-065 | booking confirmed | ticket issued | unique code per passenger; unknown/duplicate verification attempts behave per BR-065 |
| AC-014 | FR-050 / BR-061 | confirmed booking, cancel before deadline | cancel | refund = paid − fee per policy; seats released; tickets VOID; status CANCELLED |
| AC-015 | FR-053 / BR-060 | cancel attempt after deadline | submit | 409 NOT_CANCELLABLE; booking unchanged |
| AC-016 | FR-062 / BR-070 | operator cancels trip with 12 active bookings | confirms cancel | all 12 → CANCELLED with full-refund flag, seats released, tickets VOID, audit entries |
| AC-017 | FR-064 / BR-075 | operator staff of operator X | requests operator Y's trip/booking | 403; cross-operator data never readable |
| AC-018 | FR-060 / BR-001 | stops saved with duplicate sequence | save | rejected (unique sequence per route); ordering preserved on read |
| AC-019 | FR-003 | request with no/invalid session | hits protected endpoint | 401; role-gated endpoint with wrong role → 403 |
| AC-020 | FR-063 | operator reports 45 min delay | passenger reopens trip | delay badge + reason visible; original schedule retained |
| AC-021 | FR-072 | payment events occurred | admin opens audit log | ordered entries with actor, entity, before/after state, correlation id |
| AC-022 | NFR-006 | viewport 360 px | complete core journey | all steps operable, no horizontal scroll, tap targets ≥ 44 px |

**Coverage gap (honest):** ACs above cover the risk-heavy paths; every FR must still receive at least one AC before Stage 1 sign-off — remaining FRs (profile, filters, admin CRUD) are mechanical and listed as pending in [`TEST_STRATEGY.md`](../testing/TEST_STRATEGY.md) §5.
