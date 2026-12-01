# Documentation Index

Project: Bus Ticket Simulator — document-driven engineering workspace.

| Document | Purpose | When to read |
|---|---|---|
| [`PROJECT_STATUS.md`](./PROJECT_STATUS.md) | Current stage, decisions in force, pending work, open questions | Start of every session |
| [`ROADMAP.md`](./ROADMAP.md) | Staged lifecycle, exit criteria, stage gates | Before proposing stage advance |
| [`DECISIONS.md`](./DECISIONS.md) | Decision log index (IDs, status, one-line summaries) | Before making or challenging a decision |
| [`PRODUCT_DISCOVERY.md`](./PRODUCT_DISCOVERY.md) | Discovery hypotheses: problem, users, goals, metrics, open questions — *unvalidated draft* | Stage 1 work; before validating scope |
| [`DOMAIN_RESEARCH.md`](./DOMAIN_RESEARCH.md) | Bus ticketing domain facts, assumptions, design options — *cited research, not requirements* | Before Stage 1–2 design debates |
| [`../AGENTS.md`](../AGENTS.md) | AI working rules, decision boundaries, review checklist | Before any change |

## Conventions

- **Document-driven:** the repository state in `docs/` is the source of truth for scope and status. Code (later) must match documented decisions, not the reverse.
- **Decision records:** full write-ups live in `docs/decisions/` (created on first approved decision); `DECISIONS.md` stays a one-page index.
- **Status is append-only in spirit:** strike through or supersede; never rewrite history to look clean.
- **Stage gates:** a stage is complete only when its exit criteria in `ROADMAP.md` are met *and* the user approves the advance.

## Reading order for a new session

1. `PROJECT_STATUS.md` (2 min) → 2. `AGENTS.md` (2 min) → 3. `ROADMAP.md` current stage only → 4. `DECISIONS.md` if a design question arises.
