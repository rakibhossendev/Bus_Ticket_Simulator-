# Project Status — Bus Ticket Simulator

**Current stage:** Stage 0 — Workspace Initialization · *deliverables complete, approval pending*
**Last updated:** 2026-11-29
**Source of truth:** this file. Update after every approved stage.

## 1. Where we are

| Item | State |
|---|---|
| Requirements | ❌ None defined |
| Architecture / tech stack | ❌ Not selected |
| Repository / toolchain | ❌ Not initialized |
| Application code | ❌ None (blocked until Stage 4) |
| Documentation workspace | ✅ Stage 0 deliverables created |

Stage 0 output: `AGENTS.md`, `docs/README.md`, `docs/PROJECT_STATUS.md`, `docs/DECISIONS.md`, `docs/ROADMAP.md`.

## 2. Decisions in force

Full index: [`DECISIONS.md`](./DECISIONS.md).

- **DEC-001** — Document-driven workspace; `docs/` is the source of truth for scope/status.
- **DEC-002** — Stage-gated lifecycle; no stage advance without explicit approval.
- **DEC-003** — No application code before Stage 4; no invented requirements at any stage.

## 3. Pending work

1. Close Stage 0 — requires your explicit approval.
2. Stage 1: define what "simulator" means, who it is for, and what "done" looks like (see open questions).
3. Decide the decision-record format (one-paragraph vs full ADR) before the first real design decision.
4. Validate `PRODUCT_DISCOVERY.md` — answer Q6–Q7 first (why this exists, who owns "done"); confirmed lines then migrate to `docs/REQUIREMENTS.md` at Stage 1.

## 4. Open questions & challenged assumptions

These block Stage 1. They are questions, not decisions — do not answer them on my behalf.

- **"Simulator" is undefined.** Does this mean (a) a booking/ticketing app with mocked data, (b) a Monte-Carlo simulation of schedules, loads, and revenue, or (c) a game-like practice tool? These have wildly different architectures. **Assumption challenged: the name alone is not a requirement.**
- **No user, no success criteria.** Who uses it and how do we know it works? Without this, every later scope argument is unwinnable.
- **Interactivity model unknown.** CLI, web UI, desktop, or headless library — affects stack choice, which is a Stage 2 decision. Do not pick a stack to "get ahead."
- **Data persistence unknown.** In-memory only vs. a database — a common place where scope quietly doubles.
- **"Ticket" semantics unknown.** Seat assignment, pricing rules, route graphs? Undefined until approved.

## 5. Change log

| Date | Change |
|---|---|
| 2026-11-29 | Stage 0 workspace created (5 documents). Status set to Stage 0, awaiting approval to close. |
| 2026-11-29 | Drafted `PRODUCT_DISCOVERY.md` at user request — hypothesis set, unvalidated; no stage advanced, no requirement confirmed. New question Q6 (why it exists) flagged as top blocker. |
| 2026-11-29 | Added `DOMAIN_RESEARCH.md` (6 cited sources; verified/assumption/design-option split). Research gaps logged in §10. No stage advanced. |
