# Context hygiene (GSD-inspired)

## The core idea

Every file uploaded into a conversation consumes tokens and influences reasoning. "Upload everything just in case" is the default instinct — and it's wrong.

Good context hygiene:
- **Minimizes** token cost
- **Prevents** past-context contamination of current thinking
- **Clarifies** what the current task is by excluding what it isn't

GSD formalizes this as "context engineering." Cowork Pilot applies it via the injection matrix below.

## The injection matrix

| Phase | Required | Optional | Forbidden |
|---|---|---|---|
| Session start / resume | `STEERING.md`, `PROJECT-CONTEXT.md` | Active task file | Old sessions, other projects, code |
| Write a PRD | `STEERING.md`, `PROJECT-CONTEXT.md` | User research, analytics | Old PRDs, code, implementation details |
| Write an epic | `STEERING.md`, `PROJECT-CONTEXT.md`, the PRD | Architecture docs | Other epics, code, unrelated specs |
| Work on a task | `STEERING.md`, the task file, directly relevant code | Related test files | Other tasks, full specs folder, epic |
| Review code | `STEERING.md`, the PR diff, the related task | Acceptance criteria | Other code, history, other tasks |
| Debug an issue | `STEERING.md`, the failing code, the error output | Related task if unclear | Unrelated code, session history |
| Cross-project search | Only the `DECISIONS.md` files queried | `INDEX.md` from hub | Everything else |
| VM cleanup diagnostic | Nothing — just diagnostic commands | | Any project files |

## Rationale per rule

**Why forbid old sessions at session start?**
Old session logs describe work done in the past. The current state is in `PROJECT-CONTEXT.md`. Uploading old sessions makes the model confuse "done" with "to do."

**Why forbid code during PRD writing?**
Code biases you toward what's currently feasible with the current architecture. A PRD should describe the product outcome, leaving room for architectural change in the epic phase.

**Why forbid other tasks during task implementation?**
Other tasks dilute focus and introduce irrelevant acceptance criteria. Each task should be implementable in isolation; if it's not, the epic breakdown was wrong.

**Why forbid full history during debugging?**
Debugging needs a tight focus on the failing piece. Session history and unrelated code force the model to speculate about causes outside the actual bug area.

## Token budget awareness

Approximate token cost of common uploads:
- `STEERING.md` (100 lines) — ~800 tokens
- `PROJECT-CONTEXT.md` (200 lines) — ~1,600 tokens
- A task file (50 lines) — ~400 tokens
- A single code file (200 lines) — ~2,000 tokens
- A full specs folder (10 files) — 8,000-15,000 tokens
- An entire repo — often 50,000+ tokens

Cowork contexts are large but not infinite. More importantly: **signal-to-noise ratio degrades with size**. A conversation with 80k tokens of loosely-relevant context will produce worse reasoning than one with 10k tokens of tightly-relevant context.

## The "clear and reload" pattern

When a conversation starts going off-track:
1. Close the session (write session log, update context)
2. Open a new conversation
3. Upload only what's needed for the current phase
4. Describe the current problem in one paragraph

This is the Cowork equivalent of GSD-2's "clear context between tasks." It costs a minute to set up but often saves hours of misguided work.

## Anti-patterns to avoid

**The kitchen sink upload**
"I'll upload the whole repo so Claude has full context." → Actually produces worse output than a targeted upload, and costs 10-20x more tokens.

**The nostalgic session log**
"Let me upload last month's session logs to remind Claude where we are." → `PROJECT-CONTEXT.md` already contains the relevant state. Old sessions add noise without adding signal.

**The over-eager spec dump**
"Let me upload all 15 PRDs so Claude understands the product." → Only the PRD for the current feature is relevant. Others dilute focus.

**The "just in case" code**
"I'll upload 20 files in case we need them." → Upload 3-5. If you need more, you can add them mid-conversation.

## When to break the matrix

The matrix is a default, not a law. Exceptions:

- **Cross-cutting refactor:** yes, upload multiple modules
- **Architecture review:** yes, upload the full `specs/` folder
- **Incident response:** upload whatever's needed to debug fast; hygiene is secondary to restoration

Otherwise, default to minimalism.
