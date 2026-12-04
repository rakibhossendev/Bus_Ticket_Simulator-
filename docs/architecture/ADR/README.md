# ADR Index — Architecture Decision Records

**Status: index only.** Format follows `DECISIONS.md`: one-line records here until a decision is complex enough to need a file (`DEC-004`…); then create `ADR-NNN-title.md` in this folder **and** add an index row.
Status values: `approved` · `proposed` · `superseded` · `rejected`.

| ID | Decision | Status | Record / content lives in |
|---|---|---|---|
| DEC-004 | Tech stack: Next.js+TS, shadcn/Tailwind, Express+TS, MongoDB, Better Auth, SSLCommerz | approved (owner brief 2026-12-01) | [`../../DECISIONS.md`](../../DECISIONS.md) |
| DEC-005 | Product direction: bus **ticket booking platform** (not a Monte-Carlo simulator); solo portfolio scope | approved | [`../../DECISIONS.md`](../../DECISIONS.md) |
| DEC-006 | Modular monolith, no microservices | approved | [`../SYSTEM_ARCHITECTURE.md`](../SYSTEM_ARCHITECTURE.md) §1 |
| ADR-001 | Layered module structure (routes/services/repositories) + strict collection ownership | proposed | [`../MODULE_BOUNDARIES.md`](../MODULE_BOUNDARIES.md) |
| ADR-002 | Seat occupancy = embedded interval array on per-trip seat document; atomic overlap-guarded update | proposed | [`../../database/TRANSACTION_STRATEGY.md`](../../database/TRANSACTION_STRATEGY.md) |
| ADR-003 | Booking confirmation is payment-driven (IPN-verified), never redirect-driven | proposed (BR-040/041) | [`../../domain/BUSINESS_RULES.md`](../../domain/BUSINESS_RULES.md) F |
| ADR-004 | REST `/api/v1`, cookie-session auth, zod validation, standard error envelope | proposed | [`../../api/API_DESIGN.md`](../../api/API_DESIGN.md) |
| ADR-005 | Better Auth for auth; backend re-validates sessions; roles in `users.role` (no RBAC engine) | proposed | [`../../security/SECURITY_DESIGN.md`](../../security/SECURITY_DESIGN.md) |
| ADR-006 | Mongoose (vs native driver) for models+validation | proposed | `SYSTEM_ARCHITECTURE.md` §6 |
| ADR-007 | Seat-map freshness = poll on demand (no websockets) | proposed | `SYSTEM_ARCHITECTURE.md` §6 |
| ADR-008 | Segment seat reuse **forbidden** in v1 (one seat, one occupancy per trip) | proposed (UNRES-07) | `DOMAIN_MODEL.md` §3 |

## Rules

1. Before coding at Stage 4, every `proposed` ADR above must be `approved` or explicitly superseded — that is a Stage 2 exit condition (`ROADMAP.md`).
2. New architecture decision → row here first; promote to file when options/trade-offs no longer fit one line (same rule as `DECISIONS.md`).
3. This index and `DECISIONS.md` must not disagree; project-level (scope/process) decisions stay in `DECISIONS.md`, architecture-only decisions may live here.
