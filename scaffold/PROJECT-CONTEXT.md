# Project context — {{PROJECT_NAME}}

> This file is your project's memory. Upload it at the start of every Cowork session.
> Update it at the end of every session. Commit it to your repo.
> Last updated: {{DATE}}

## Identity

- **Project:** {{PROJECT_NAME}}
- **Purpose:** [One sentence: what does this project do and for whom?]
- **Owner:** [Your name / team]
- **Repo:** [GitHub URL]
- **Status:** [Active / Paused / Archived]

## Stack

- **Language:** [Python 3.12 / Node 20 / etc.]
- **Framework:** [FastAPI / Next.js / n8n / etc.]
- **Database:** [Supabase / PostgreSQL / none]
- **Hosting:** [Vercel / VPS / Docker / local]
- **Key dependencies:** [list critical packages]

## Architecture summary

[2-3 sentences describing how the system works. Link to ARCHITECTURE.md if you have one.]

```
[Optional: ASCII diagram of main components]
```

## Current state

### What's working
- [Feature/module that's done and tested]
- [...]

### What's in progress
- [Current task or feature being built]
- [...]

### Known blockers
- [Anything preventing progress]
- [...]

## Required MCPs

List the MCP servers needed for this project. Activate them before starting work.

| MCP | Purpose | Required? |
|---|---|---|
| [e.g. GitHub] | [Push/pull repos] | Yes |
| [e.g. Google Drive] | [Access shared docs] | Optional |
| [e.g. Notion] | [Project docs] | Optional |

## Key decisions

[Link to DECISIONS.md for the full log. Summarize the 3 most recent/important here:]

1. **[YYYY-MM-DD]** [Decision summary] — because [rationale]
2. **[YYYY-MM-DD]** [Decision summary] — because [rationale]
3. **[YYYY-MM-DD]** [Decision summary] — because [rationale]

## Last session summary

**Date:** {{DATE}}
**Duration:** ~[X]h
**What was done:**
- [Summary point 1]
- [Summary point 2]
- [Summary point 3]

**Key output files:**
- [file1.py — description]
- [file2.md — description]

## Next actions

Priority-ordered list of what to do next:

1. [ ] [Most important next task]
2. [ ] [Second priority]
3. [ ] [Third priority]

## Environment notes

[Any setup steps needed to work on this project in a fresh VM:]

```bash
# Example setup commands
git clone git@github.com:USERNAME/{{PROJECT_NAME}}.git
cd {{PROJECT_NAME}}
# [install dependencies]
# [set up env vars]
```

## Secrets and credentials

[DO NOT put actual secrets here. Just list what's needed and where to find them:]

- `API_KEY` — stored in [1Password / Bitwarden / etc.]
- `DATABASE_URL` — stored in [...]
