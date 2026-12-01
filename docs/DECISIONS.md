# Decision Log

Index only — one line per decision. Full record (context, options, consequences) goes in `docs/decisions/DEC-XXX.md` once the decision is **approved**; rejected alternatives get a single line here.

Status values: `approved` · `proposed` · `superseded` · `rejected`

| ID | Date | Decision | Status | Record |
|---|---|---|---|---|
| DEC-001 | 2026-11-29 | Adopt a document-driven workspace; `docs/` is the source of truth for scope and status. | approved | inline |
| DEC-002 | 2026-11-29 | Use a stage-gated lifecycle (`ROADMAP.md`); no stage advances without explicit user approval. | approved | inline |
| DEC-003 | 2026-11-29 | No application code before Stage 4; no requirements may be invented at any stage. | approved | inline |

## Record format

Until a decision needs a full file, "inline" means the summary above plus its context in `PROJECT_STATUS.md` §2. Promote to `docs/decisions/DEC-XXX.md` when a decision is complex enough that the one-liner loses information (options considered, trade-offs, reversal cost).

## Rejected / deferred

| ID | Candidate | Outcome | Why |
|---|---|---|---|
| — | Selecting a tech stack during Stage 0 | rejected | No requirements exist; a stack chosen now is a guess with lock-in cost. Deferred to Stage 2. |
| — | Writing application scaffolding during pre-development | rejected | Violates DEC-003; code before requirements produces rework, not progress. |
