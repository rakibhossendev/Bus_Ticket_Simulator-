# Roadmap — Bus Ticket Simulator

Staged lifecycle. **A stage advances only when its exit criteria are met AND the user explicitly approves.** Doing the work does not close the stage. Advancing a stage without approval violates `AGENTS.md` §2.

## Stages

| # | Stage | Deliverable | Exit criteria (all required) |
|---|---|---|---|
| 0 | **Workspace Initialization** | 5 documents (`AGENTS.md`, `docs/*`) | Docs exist and are consistent; **approval to close: ⬜ pending** |
| 1 | **Requirements & Scope** | `docs/REQUIREMENTS.md` with in/out-of-scope, user, success criteria | "Simulator" definition resolved; open questions in `PROJECT_STATUS.md` §4 answered by the user; scope signed off |
| 2 | **Architecture & Design** | Tech-stack decision, data model, API/CLI contract, key ADRs in `DECISIONS.md` | Stack chosen *from requirements*, not preference; interfaces documented; approval to close |
| 3 | **Development Setup** | Repo init, toolchain, CI, test harness, lint/format | Empty project builds and tests run green; approval to close |
| 4 | **Implementation** | Vertical slices, each slice: feature + tests + updated status doc | Every slice satisfies `AGENTS.md` §3–4; per-slice approval |
| 5 | **Test & Harden** | Coverage of success criteria, edge cases, failure paths | Success criteria in `REQUIREMENTS.md` demonstrably met; approval |
| 6 | **Release** | Versioned artifact, run/deploy notes | Known-issues list accepted; approval |
| 7 | **Operate & Maintain** | Bug fixes, small enhancements under normal decision rules | Ongoing; each scope change re-enters at Stage 1 |

## Current position

**Stage 0 — deliverables complete, awaiting approval to close.** Nothing may start in Stage 1 until that approval is given.

## Stage-gate protocol

1. Agent states: stage, exit criteria met (checklist), evidence (file paths).
2. User replies with explicit approval (e.g., "approve stage N").
3. Agent updates `ROADMAP.md` gate line + `PROJECT_STATUS.md` (stage, date, change log), logs any new decision.
4. Only then does work on the next stage begin.

## Risks / anti-patterns

- **Scope creep in Stage 1:** features proposed before a user and success criteria exist. Reject — a feature list without a purpose is fiction.
- **Premature stack choice** (Stage 0/1): reversed only at high cost. Blocked until Stage 2.
- **Stage-skipping "to save time":** produces rework and unreviewable diffs. Blocked by protocol above.
- **Documentation drift:** status file stale relative to actual state. Mitigated by change-log rule in `AGENTS.md` §1.6.
