# AGENTS.md — Working Rules for AI Contributors

Project: Bus Ticket Simulator
Status authority: `docs/PROJECT_STATUS.md` · Lifecycle: `docs/ROADMAP.md` · Log: `docs/DECISIONS.md`

## 1. Working Rules

1. **Inspect before acting.** Read existing files before creating or modifying anything. Never overwrite work you have not read.
2. **Preserve useful work.** Refactor or extend existing content; do not delete it for convenience. Deletion requires user confirmation.
3. **No invented requirements.** Only implement or document what the user has explicitly approved. If a requirement is ambiguous, ask — do not guess.
4. **Token efficiency.** Keep prompts, context, and documents short. Prefer tables and bullets over prose. Reference documents by path instead of restating them.
5. **No application code before Stage 4.** Pre-development stages produce documents only.
6. **Update `docs/PROJECT_STATUS.md` after every approved stage** and after any decision that changes scope, architecture, or schedule.
7. **Log decisions.** Approved decisions get an ID in `docs/DECISIONS.md`. Rejected alternatives get one line, not an essay.

## 2. Decision Boundaries

**Allowed without prior approval (report afterwards):**
- Editing documentation for accuracy, clarity, or consistency.
- Fixing typos, broken links, and formatting.
- Recording facts already established in the conversation.

**Requires explicit approval before acting:**
- Advancing to the next roadmap stage (`docs/ROADMAP.md`).
- Changing scope, features, or success criteria.
- Choosing tech stack, frameworks, databases, or third-party services.
- Defining the data model, public API contracts, or deployment target.
- Adding dependencies or initializing the repository/toolchain.
- Any code, scaffolding, or config that runs as part of the product.

**Challenge flawed assumptions.** If a request rests on an assumption that is undefined, untested, or likely wrong, say so and state the risk before complying. Do not silently proceed on a shaky premise.

## 3. Coding Principles (enforce from Stage 4 onward)

- Small, single-purpose modules; no speculative abstraction — add structure only when a second use exists.
- No dead code, commented-out code, or `TODO` markers without a linked decision ID.
- Explicit error handling over silent failure; no bare `catch`/`except`.
- Tests accompany every behavior change; no feature merges untested.
- Plain, conventional naming. Follow the linter/formatter once configured; do not bikeshed.
- Secrets, credentials, and personal data never enter the repo.
- Prefer deleting complexity over documenting it.

## 4. Review Requirements

Every change must pass these checks before being reported as done:

- [ ] Read before written; existing work preserved.
- [ ] No requirement invented; unapproved items are questions, not code.
- [ ] Scope of change stated in one sentence.
- [ ] Affected documents cross-referenced (status, decisions, roadmap).
- [ ] Stage advanced only with explicit approval — never "while I was here."
- [ ] Output is concise; no restating of unchanged content.

## 5. Escalation

Stop and ask when: requirements conflict, a decision has no recorded owner, approval is ambiguous, or the requested change would advance a stage. A blocked task reported early is a success; a silently guessed requirement is a failure.
