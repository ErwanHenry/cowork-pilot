# Cross-project search protocol

## The search cascade

When the user asks "what did we decide about X?" or "where did we discuss Y?", follow this cascade from fastest to most thorough:

### Level 1: Conversation search (instant)

Use Claude's built-in `conversation_search` tool:
```
conversation_search(query="SMTP verification email-reacher")
```

Best for: recent discussions, specific technical terms, named decisions.
Limitation: only searches past Claude conversations, not structured data.

### Level 2: Context file review (fast, requires upload)

Ask the user: "Can you upload the PROJECT-CONTEXT.md from [likely project]?"

Check:
- "Key decisions" section
- "Last session summary"
- "Known blockers" (sometimes decisions are encoded here)

Best for: recent decisions, current state questions.
Limitation: only covers one project at a time, only the latest state.

### Level 3: Session logs (thorough, requires upload)

Ask the user: "Can you upload the `sessions/` folder from [project] repo?"

Or if they have shell access:
```bash
# Search session logs for a keyword
grep -ri "smtp" path/to/project/sessions/
```

Best for: historical decisions, "when did we change X?", rationale recovery.
Limitation: requires the user to have committed session logs consistently.

### Level 4: Hub search (cross-project, requires setup)

If the user has a `project-hub` repo:
```bash
# Clone and search
git clone git@github.com:USERNAME/project-hub.git /tmp/hub
grep -ri "keyword" /tmp/hub/DECISIONS.md
```

Or ask for the `DECISIONS.md` upload.

Best for: "in which project did we..." questions, cross-cutting decisions.

### Level 5: GitHub code search (broadest)

If the user has `gh` CLI configured:
```bash
# Search across all user repos
gh search code "SMTP verification" --owner=USERNAME
gh search code "SMTP verification" --owner=USERNAME --filename="DECISIONS.md"
gh search code "SMTP verification" --owner=USERNAME --filename="SESSION"
```

Best for: when you have no idea which project or when.
Limitation: requires `gh` auth, GitHub indexing delay.

## Query construction tips

When searching, prefer:
- Technical terms over conversational language ("FastAPI SMTP" not "the email thing")
- Decision keywords ("chose", "decided", "switched to", "dropped", "replaced")
- Proper nouns (library names, service names, tool names)

## Response format

When presenting search results:

> **Found in [project-name], session [YYYY-MM-DD]:**
> Decision: [what was decided]
> Rationale: [why]
> Context: [link to session log or conversation]

If multiple results across projects, present chronologically with project tags.

## When nothing is found

Be honest: "I couldn't find a record of this decision in your conversations or in the files you've shared. It's possible it was discussed in a conversation that's no longer searchable, or that it wasn't logged in a session file. Do you remember which project this was related to?"
