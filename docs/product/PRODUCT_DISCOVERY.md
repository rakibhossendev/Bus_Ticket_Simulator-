# Product Discovery — Bus Ticket Simulator

**Status: DRAFT — hypothesis set, not a requirements document.**
Nothing below is a confirmed requirement. Every section is marked `CONFIRMED`, `HYPOTHESIS`, or `UNKNOWN` and requires your validation. This file does **not** satisfy the Stage 1 exit criteria and does not advance any stage (`ROADMAP.md`).
Governing rules: `AGENTS.md` §1.3 (no invented requirements), §2 (success criteria need approval).

## 0. Concept challenge (read first)

1. **The name is not a requirement.** "Bus Ticket Simulator" tells us the domain (tickets/buses) but not the artifact. All three readings in `PROJECT_STATUS.md` §4 remain open, and they are mutually exclusive at the architecture level.
2. **Simulator ≠ ticketing app.** A *simulator* earns its name only if it has a model: inputs (demand, schedules, prices, disruptions) → computation → outputs (occupancy, revenue, missed sales, delays) that inform a decision. If the product just issues tickets through a UI, it is a booking prototype — cheaper to build, but it should be named honestly, because the word "simulator" hides the hardest and most valuable part.
3. **A problem may not exist.** We do not know whether this is (i) a real tool for a real user, (ii) a learning/portfolio exercise, or (iii) a prototype preceding a real product. These have *different* definitions of success — adoption vs. demonstrated skill vs. validated concept. **This is the single most important unanswered question and it gates every section below.**
4. **Ticketing touches money and personal data.** If any part is meant to be "real" (payments, passenger identity, live inventory), compliance and integration scope dwarf the rest of the product. If fully simulated, say so explicitly — that is a scope decision, not a detail.
5. **Discovery without a user is fiction.** No user has been named by anyone. Personas below are *derived from interpretations*, not evidence. Treat them as interview starting points, not targets.

## 1. Problem statement

**Status: HYPOTHESIS (placeholder — cannot be confirmed until §0.3 and `PROJECT_STATUS.md` §4 are answered).**

> *Candidate framing:* People who need to understand or exercise bus-ticketing behavior — booking flow, seat allocation, or schedule/load outcomes — currently have no way to do so without a live system, real inventory, or real money. A contained, simulated environment would let them practice, teach, or explore that behavior safely.

- Why it exists / who stated it: **UNKNOWN.** No problem statement has been given by any stakeholder.
- Evidence the problem is real: **NONE.** Not validated with any user.
- If false: the product becomes a demo with no audience; effort is unrecoverable.

## 2. Product vision

**Status: BLOCKED on §0.3.** Cannot be singular while the interpretation is open. Working template: *“Give [user] the ability to [job] so that [outcome], without [current pain].”*

| If interpretation is… | Candidate vision (HYPOTHESIS) |
|---|---|
| (a) booking app w/ mocked data | A believable, fully clickable ticketing experience for demo/teaching — no backend risk, no real money. |
| (b) Monte-Carlo schedule/load model | A tool that turns schedule and demand assumptions into occupancy/revenue/delay outputs a planner can compare. |
| (c) game-like practice tool | A fast, repeatable practice arena where users make ticketing/ops decisions and see consequences. |

## 3. Target users & stakeholders

**Status: HYPOTHESIS — no user named by any stakeholder.**

| Persona | Derives from | Core job | Confirmed? |
|---|---|---|---|
| Learner/trainee (CS or ops) | (a) or (c) | Practice flows without touching a real system | No |
| Instructor/facilitator | (a) or (c) | Demo or assign exercises repeatably | No |
| Planner/analyst | (b) | Test schedule/pricing changes before committing | No |
| Prospective passenger | (a) | (Only if UI is a public-facing prototype) | No |

Stakeholders: **project owner/requester — UNKNOWN identity and UNKNOWN success definition** (this gap itself is a risk: an ownerless project cannot resolve scope disputes). Builder: this agent + you. Future operators/users: unknown.

## 4. User needs & pain points

**Status: HYPOTHESIS.** Validate by interview, not by reading this table.

- (a) *Needs:* complete a booking end-to-end, see confirmation, reset state. *Pain:* existing demos need real accounts/backends, or break on edge cases.
- (b) *Needs:* set assumptions, run scenarios, compare outputs, export results. *Pain:* spreadsheets or full-scale planning tools are too heavy or too real.
- (c) *Needs:* short rounds, feedback on decisions, visible consequences. *Pain:* real systems punish mistakes; no safe sandbox.
- Cross-cutting pain candidate: **edge cases (cancellations, overbooking, delays) are exactly what people want to practice — and exactly what naive prototypes omit.** Whether we model them is a scope decision for Stage 1.

## 5. Product goals

**Status: HYPOTHESIS — success criteria require your approval (`AGENTS.md` §2).**

1. Define and ship the smallest artifact that satisfies the chosen interpretation — not all three.
2. Produce a demonstrable "it works" against stated success criteria (criteria TBD).
3. Keep scope honest: simulated boundaries stated explicitly (no implied real payments/data).
4. (Only if goal type is *exercise/portfolio*): prioritize clarity and completeness of implementation over scale.

## 6. Success metrics

**Status: PROPOSED — no metric is set.** Chosen only after the goal type (§0.3) is fixed; otherwise these are vanity numbers.

| Candidate metric | Definition | Valid only if… |
|---|---|---|
| Task success rate | % of users completing core flow unaided | (a) or (c) — a user exists to test |
| Scenario fidelity | outputs match a stated model/known reference | (b) — a reference dataset exists (currently: none) |
| Edge-case coverage | % of documented edge cases handled by tests | any interpretation |
| Time-to-first-result | minutes from launch to meaningful output | (b) or (c) |
| Scope integrity | zero unapproved features shipped | all stages |

## 7. Assumptions & unanswered questions

**Assumptions (each would invalidate downstream work if wrong):**

| ID | Assumption | If wrong | Validation |
|---|---|---|---|
| A1 | The requested artifact matches one of interpretations (a)–(c) | Entire direction reset | Confirm with owner first |
| A2 | This is simulated end-to-end (no real payments/PII/live inventory) | Compliance + integration scope appears | Owner statement |
| A3 | Single-user, offline/local is acceptable initially | Auth, hosting, concurrency enter scope at Stage 2 | Owner statement |
| A4 | Data can be synthetic | Data sourcing becomes a workstream | Owner statement |
| A5 | Owner can define "done" | Scope disputes become unresolvable | Require an answer |
| A6 | One primary persona | Conflicting needs and UI | Owner statement |

**Unanswered questions:** the five in `PROJECT_STATUS.md` §4 remain open (simulator definition, user/success criteria, interaction model, persistence, ticket semantics). Newly surfaced:

- **Q6 (highest priority):** Why does this exist — real tool, learning exercise, or prototype? What would make it a failure?
- **Q7:** Who is the project owner, and what do *they* consider success?
- **Q8:** Is there a deadline, budget, or hosting constraint?
- **Q9:** Single-user or multi-user? Local only, or deployed?
- **Q10:** Any reference material (existing ticketing system, schedule data, rules) — or is this greenfield by design?
- **Q11:** If (b): what outputs must be trustworthy, and against what ground truth?
- **Q12:** What is explicitly *out* of scope (payments? seat maps? refunds? routes?)?

## 8. Product constraints

**CONFIRMED (governance — from approved decisions):** document-driven; stage-gated; no code before Stage 4; no invented requirements; decisions logged; docs token-efficient (`AGENTS.md` §1, `DECISIONS.md` DEC-001…003).

**UNKNOWN (must not be assumed):** platform/target device · programming language · performance/scale · accessibility bar · data retention/privacy · licensing · timeline · budget · deployment/ops · localization · offline support.

---

**Validation owed before this becomes requirements:** answers to Q6–Q7 (top priority), then the five open questions in `PROJECT_STATUS.md` §4. On approval, confirmed lines migrate into `docs/requirements/SRS.md` (Stage 1); unconfirmed lines stay here or are discarded.

> **Update 2026-12-01 (owner brief):** Q6/Q7 are now effectively answered by the owner — direction is a **bus ticket booking platform** (interpretation (a)), built as a serious solo portfolio project; owner = project owner. §1–§6 remain hypotheses until the SRS is formally approved. Assumptions **A2 (fully simulated payments), A3 (single-user/offline), A4 (synthetic-only data)** are now **challenged** by the stated stack (SSLCommerz, Better Auth, MongoDB) — see `DECISIONS.md` DEC-004.
