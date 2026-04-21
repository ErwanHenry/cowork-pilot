# Spec-driven workflow (CCPM-inspired, Cowork-adapted)

## Philosophy

Specifications are the primary artifact. Code is a generated output.

This means:
- Every significant feature starts with a written spec
- Every commit traces back to a spec
- Specs are version-controlled alongside code
- When the team (or future you) asks "why does this exist?", the answer is in a spec

## The three-phase pipeline

```
PRD (product intent)
   ↓  [new conversation — quality gate]
Epic (technical breakdown)
   ↓  [new conversation per task — quality gate]
Task → GitHub Issue → Code → Commit (with #issue reference)
```

Each arrow is a quality gate: a **new conversation** with only the files needed for that phase. This prevents the previous phase's context from contaminating the next.

## Phase A — PRD (Product Requirements Document)

**Goal:** capture the WHY and WHAT, not the HOW.

**Upload to the conversation:** `STEERING.md`, `PROJECT-CONTEXT.md`
**Do NOT upload:** existing code, other PRDs, implementation details

**Trigger:** user says "new feature" or "I want to build X"

**Steps:**
1. Ask the user for the high-level goal, target user, and success criteria
2. Draft `specs/prd-XXX-slug.md` using `scaffold/specs/PRD-TEMPLATE.md`
3. User reviews, edits in place, commits:
   ```bash
   git add specs/prd-XXX-slug.md
   git commit -m "prd: XXX — [feature name]"
   ```
4. Close this conversation — the PRD is done, epic is next

## Phase B — Epic (Technical Breakdown)

**Goal:** translate the PRD into an architecture and a task list.

**Upload to a NEW conversation:** `STEERING.md`, `PROJECT-CONTEXT.md`, `specs/prd-XXX-slug.md`
**Do NOT upload:** other epics, old code, unrelated specs

**Steps:**
1. Propose an architecture sketch (components, data flow, external dependencies)
2. Identify risks and open questions
3. Break into tasks — aim for 4-8 tasks, each ideally doable in one conversation
4. Generate `specs/epic-XXX.md` using `scaffold/specs/EPIC-TEMPLATE.md`
5. User reviews, commits
6. For each task, also generate `specs/tasks/task-XXX-slug.md`
7. Create GitHub Issues:
   ```bash
   for task in specs/tasks/task-XXX-*.md; do
     title=$(head -1 "$task" | sed 's/^# //')
     gh issue create --title "$title" --body-file "$task" --label "epic-XXX"
   done
   ```

## Phase C — Task → Code

**Goal:** implement one task completely, with tests, then commit.

**Upload to a NEW conversation:** `STEERING.md`, the specific task file, and any code files directly relevant
**Do NOT upload:** other tasks, the full specs folder, the epic (unless specifically needed)

**Steps:**
1. Read the task's acceptance criteria
2. Write tests first (if the project uses TDD — check `STEERING.md` conventions)
3. Implement
4. Verify against acceptance criteria
5. Commit with issue reference:
   ```bash
   git commit -m "feat(scope): description (#ISSUE_NUMBER)"
   ```
6. Close the GitHub issue
7. Update `PROJECT-CONTEXT.md` if the task is significant

## Why new conversations between phases?

Three reasons, all rooted in how LLMs handle context:

1. **Recency bias** — information late in a conversation weighs more heavily. If spec thinking and implementation live in the same conversation, the spec gets progressively forgotten.
2. **Reasoning pollution** — implementation details considered during spec writing lock you into decisions you shouldn't make yet.
3. **Token cost** — each phase's full context in every subsequent phase multiplies token use for nothing.

The agentic-sdlc philosophy in Claude Code uses subagents with isolated contexts. Cowork doesn't have subagents. New conversations are the Cowork equivalent.

## Trade-offs vs. CCPM

| Aspect | CCPM (Claude Code) | Cowork Pilot |
|---|---|---|
| Parallel task execution | Git worktrees + subagents | Sequential, one conversation per task |
| Task creation | `/pm:epic-oneshot` command | Manual `gh issue create` loop |
| Context isolation | Worktree + subagent | New conversation per phase |
| Traceability | Same — commits reference issues | Same |
| Spec storage | Same — markdown in repo | Same |

Cowork Pilot is slower in wall-clock time (no parallelism), but arguably produces higher-quality output because each task gets the user's full attention.

## When to skip the full pipeline

Not every change needs a PRD + Epic. Judgment rules:

- **Bug fix under 30 min:** skip specs, just commit with a clear message referencing the issue
- **Tiny feature (one file change):** skip PRD, write a task file directly
- **Refactor:** skip PRD, write an ADR in `DECISIONS.md`
- **Exploration / spike:** skip specs, mark the commit as `spike: ...`, revisit if it becomes real

Rule: if the work will take more than a day, use the full pipeline. If it's smaller, just log the decision.
