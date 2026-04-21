---
name: cowork-pilot
description: "Persistent project management for Cowork — session continuity, cross-project memory, and VM hygiene. Use this skill whenever the user mentions resuming work on a project, starting a session, closing a session, searching for past decisions, cleaning up the VM, checking project status, or asking 'what did we do/decide about X'. Also triggers on: 'resume project', 'open project', 'close session', 'save context', 'project dashboard', 'what projects do I have', 'find where we discussed', 'clean VM', 'VM is slow', or any reference to losing context between conversations. This skill is the operating system for Cowork project work — if the user is doing anything project-related beyond a one-off question, this skill should be active."
---

# Cowork Pilot

> Project memory and session continuity for Cowork.
> Cowork conversations are ephemeral. This skill makes your work persistent.

## The problem this solves

Cowork has no built-in project continuity. Every new conversation starts from zero — no memory of past decisions, no project state, no MCP configurations. The VM filesystem is ephemeral (deleted when you clear space). The only persistent storage is **skills** (read-only, Anthropic-managed) and **external repos** (GitHub).

Cowork Pilot bridges this gap using two durable layers:
1. **This skill** — encodes the protocol (how to work)
2. **GitHub repos** — store the state (what you've done, what's next)

## Core concepts

### The 4 persistence layers

| Layer | Durability | Role |
|---|---|---|
| **Skills** | Permanent (survives VM deletion) | Protocol, templates, procedures |
| **GitHub repos** | Durable (external) | Project context, session logs, decisions |
| **VM filesystem** | Ephemeral (deleted on cleanup) | Active workspace only |
| **Conversations** | Volatile (no cross-session memory) | Execution context |

### Key files per project repo

Each project repo managed by Cowork Pilot has these files:

- `PROJECT-CONTEXT.md` — The "brain" of the project. Current state, stack, architecture decisions, active MCPs, next actions. Uploaded at session start, regenerated at session close.
- `sessions/YYYY-MM-DD.md` — Session logs. What was done, decisions made, blockers hit. Enables cross-project search.
- `DECISIONS.md` — Registry of key technical/business decisions with rationale. Searchable across projects.

### The hub repo (optional but recommended)

A central `project-hub` repo acts as the index across all projects:
- `INDEX.md` — All projects with status, stack, last activity
- `DECISIONS.md` — Aggregated decisions tagged by project
- `MCP-REGISTRY.md` — Which MCPs are needed for which project

## Protocols

### 1. Session start — "Resume project X"

**Trigger phrases:** "resume project", "continue working on", "open project", "let's work on", "pick up where we left off", "on reprend"

**Steps:**

1. Ask the user which project to resume (if not specified)
2. Ask the user to upload the project's `PROJECT-CONTEXT.md` from their repo
3. Read the context file thoroughly — it contains:
   - Current project state and active branch
   - Stack and dependencies
   - MCPs required (remind the user to activate them)
   - Last session summary and open items
   - Known blockers
4. Confirm understanding with a brief status summary
5. Ask: "Ready to continue, or should we review something first?"

**If no PROJECT-CONTEXT.md exists** (new project or first use):
- Read `scaffold/PROJECT-CONTEXT.md` from this skill for the template
- Help the user fill it in interactively
- Generate the initial context file for them to commit

### 2. Session close — "Save and close"

**Trigger phrases:** "close session", "save context", "done for now", "wrap up", "let's stop here", "on arrête", "save progress"

**Steps:**

1. Generate an updated `PROJECT-CONTEXT.md` reflecting:
   - What was accomplished this session
   - Current state of the codebase
   - Updated next actions list
   - Any new MCPs discovered/used
   - Open blockers or questions
2. Generate a session log `sessions/YYYY-MM-DD.md` with:
   - Date and approximate duration
   - Summary of work done (3-5 bullet points)
   - Key decisions made (with rationale)
   - MCPs used
   - Files created or modified
   - Next actions
3. If `DECISIONS.md` needs updating (new significant decisions), generate the updated version
4. Present all generated files to the user
5. Remind: "Commit these files to your repo before closing. Commands:"
   ```
   git add PROJECT-CONTEXT.md sessions/ DECISIONS.md
   git commit -m "session: YYYY-MM-DD — [brief summary]"
   git push
   ```
6. If a hub repo is configured, remind to update `INDEX.md` with last activity date

**Important:** Read `references/session-protocol.md` for the full checklist including edge cases (interrupted sessions, multi-project sessions, pair sessions).

### 3. Cross-project search — "What did we decide about X?"

**Trigger phrases:** "what did we decide", "where did we discuss", "find where", "do you remember when we", "in which project", "qu'est-ce qu'on avait fait pour"

**Steps:**

1. **First:** Use `conversation_search` to search past Claude conversations for the topic — this is the fastest path
2. **If insufficient:** Ask the user to upload relevant `DECISIONS.md` or session logs from the likely project repos
3. **If the user has the hub repo:** Ask them to upload `project-hub/DECISIONS.md` for a cross-project search
4. Synthesize findings: quote the decision, its rationale, the date, and which project/session it came from
5. If nothing found, say so honestly — don't fabricate history

**For advanced users with `gh` CLI access on the VM:**
```bash
# Search across all repos for a keyword
gh search code "SMTP verification" --owner=USERNAME --filename="DECISIONS.md"
# Or clone the hub and grep locally
git clone git@github.com:USERNAME/project-hub.git /tmp/hub
grep -ri "smtp" /tmp/hub/
```

Read `references/search-protocol.md` for the full search cascade.

### 4. Project dashboard — "Show me my projects"

**Trigger phrases:** "project dashboard", "show projects", "what am I working on", "project status", "overview", "tableau de bord"

**Steps:**

1. Ask the user to upload their `project-hub/INDEX.md` (or individual `PROJECT-CONTEXT.md` files)
2. Generate a visual HTML dashboard (artifact) showing:
   - Project cards with status indicators (active/paused/archived)
   - Last activity date per project
   - Current blockers
   - Next action per project
   - Quick-resume buttons (using `sendPrompt`)
3. The dashboard is a snapshot — regenerated on demand, not persistent

Read `references/dashboard-template.md` if available, or generate a clean React artifact with project cards.

### 5. VM hygiene — "Clean up" or "VM is slow"

**Trigger phrases:** "clean VM", "VM slow", "disk space", "out of space", "cleanup", "free space", "ménage"

**Steps:**

1. Run diagnostics (cross-platform):
   ```bash
   # Disk usage
   df -h /
   # Largest directories
   du -sh /home/*/ 2>/dev/null | sort -rh | head -20
   # Claude Code transcripts (common space hog)
   du -sh ~/.claude/projects/ 2>/dev/null
   # Node modules
   find /home -name "node_modules" -type d -maxdepth 4 2>/dev/null | xargs du -sh 2>/dev/null | sort -rh
   ```
2. **Before deleting anything:**
   - Check `git status` in every project directory — uncommitted work?
   - List what will be deleted and ask for explicit confirmation
   - Never delete `.git/` directories, `PROJECT-CONTEXT.md`, or `sessions/`
3. Safe cleanup targets (delete without worry):
   - `node_modules/` (can be reinstalled)
   - `__pycache__/`, `.pytest_cache/`
   - `~/.claude/projects/*/session.jsonl` files over 100MB (transcripts)
   - `/tmp/` contents
   - Build artifacts (`dist/`, `build/`, `.next/`)
4. Report space freed and current usage

Read `references/vm-cleanup.md` for platform-specific scripts and the quarantine pattern (move to `/tmp/quarantine/` before final delete).

### 6. New project bootstrap

**Trigger phrases:** "new project", "start a project", "create a project", "init project"

**Steps:**

1. Defer to the `bootstrap-cowork-project` skill if available — it handles repo creation, git init, and hygiene rules
2. If that skill is not installed, use the scaffold from this skill:
   - Read `scaffold/PROJECT-CONTEXT.md` for the context template
   - Read `scaffold/SESSION-LOG.md` for the session log template
   - Create the project structure and first context file
3. Add the project to the hub repo `INDEX.md` if it exists

## Cross-platform notes

This skill works on both **macOS** and **Windows** Cowork environments:

- All file paths use forward slashes (works on both)
- Shell commands default to bash; for Windows, provide PowerShell alternatives in `references/vm-cleanup.md`
- Git operations are identical on both platforms
- The `gh` CLI works on both platforms

## Decision log format

When logging decisions, use this structure:

```markdown
## [YYYY-MM-DD] Decision title

**Context:** Why this decision was needed
**Decision:** What was decided
**Rationale:** Why this option was chosen over alternatives
**Consequences:** What this means going forward
**Project:** project-name
**Tags:** #architecture #api #database (for searchability)
```

## What this skill does NOT do

- It does not auto-commit to GitHub (the user controls their repos)
- It does not replace Claude Code or its CLAUDE.md system (different tool, different use case)
- It does not persist data inside the skill itself (skills are read-only)
- It does not require any paid tools or services beyond a GitHub account

## Failure modes and recovery

| Signal | What happened | Recovery |
|---|---|---|
| No `PROJECT-CONTEXT.md` uploaded | User forgot or is new | Generate one interactively using the template |
| Context file is stale (weeks old) | User didn't close sessions properly | Use `conversation_search` to find recent work, rebuild context |
| VM deleted with uncommitted work | The #1 problem this skill prevents | Check GitHub for last push, `conversation_search` for what happened since |
| Hub repo out of sync | User forgot to update INDEX | Rebuild from individual project repos |
| MCP not activated | User didn't check the MCP list | Remind politely, list required MCPs from context file |

## Language

The skill operates in whatever language the user speaks. Context files and session logs are written in the user's language. The templates include both English and French examples.

## References

For detailed procedures, read these files from the `references/` directory:
- `references/session-protocol.md` — Full session start/close checklists with edge cases
- `references/search-protocol.md` — Cross-project search cascade and query strategies
- `references/vm-cleanup.md` — Platform-specific cleanup scripts and quarantine pattern
- `references/context-template.md` — Annotated PROJECT-CONTEXT.md with field explanations

For project scaffolding templates:
- `scaffold/PROJECT-CONTEXT.md` — Template for new projects
- `scaffold/SESSION-LOG.md` — Template for session logs
- `scaffold/hub/INDEX.md` — Template for the hub repo index
- `scaffold/hub/DECISIONS.md` — Template for the cross-project decisions registry
