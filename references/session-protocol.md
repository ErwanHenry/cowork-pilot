# Session protocol — detailed reference

## Session start checklist

### Standard resume

1. User says "resume project X" or equivalent
2. Ask: "Can you upload the PROJECT-CONTEXT.md from the X repo?"
3. Read the context file completely — pay attention to:
   - [ ] Current state (what's working, what's in progress)
   - [ ] Known blockers (address these first)
   - [ ] Required MCPs (list them for the user to activate)
   - [ ] Next actions (propose starting with #1 unless user has other priorities)
4. Confirm: "Here's where we left off: [2-sentence summary]. MCPs needed: [list]. Ready?"
5. If MCPs are missing, remind: "You'll need to activate [X] in the tools menu for this session."

### First-time setup (no context file exists)

1. Read `scaffold/PROJECT-CONTEXT.md` for the template
2. Fill it interactively:
   - "What's the project name?"
   - "One sentence — what does it do?"
   - "What stack are you using?"
   - "What's the current state — anything already built?"
3. Generate the `PROJECT-CONTEXT.md` file
4. Instruct: "Save this file in your repo root and commit it."

### Cold start (context file is stale)

Signs of a stale context file:
- Last updated date is more than 2 weeks old
- "In progress" items sound like they might be done
- Next actions don't match what the user is asking about

Recovery:
1. Note the staleness: "This context file is from [date]. Let me check if anything has happened since."
2. Use `conversation_search` to find recent conversations about this project
3. Ask the user: "Has anything changed since [date] that I should know about?"
4. Rebuild the context file with updated information

## Session close checklist

### Standard close

1. Generate updated `PROJECT-CONTEXT.md`:
   - [ ] Updated "Current state" section
   - [ ] Moved completed items from "In progress" to "What's working"
   - [ ] Updated "Next actions" based on today's work
   - [ ] Added any new MCPs discovered
   - [ ] Updated "Last session summary"
   - [ ] Updated the date

2. Generate `sessions/YYYY-MM-DD.md`:
   - [ ] Accurate summary of work done
   - [ ] All decisions captured with rationale
   - [ ] MCPs listed
   - [ ] Next actions (should match PROJECT-CONTEXT.md)

3. Check if DECISIONS.md needs updating:
   - Any significant technical or architectural decisions? → Add entry
   - Any reversal of a previous decision? → Add entry noting the reversal

4. Present files and give commit commands

### Interrupted session (user has to leave suddenly)

If the session ends abruptly:
1. Generate a minimal `PROJECT-CONTEXT.md` update (even if incomplete)
2. Generate a brief session log tagged `[INTERRUPTED]`
3. Add a "Resume note" at the top: "Session was interrupted. Verify [X] before continuing."

### Multi-project session

If the user works on multiple projects in one conversation:
1. Track which project is "active" at each point
2. Generate separate context files and session logs for each project
3. In each session log, note: "Also worked on [other project] in this session"

## Conversation URL tracking

When closing a session, suggest the user paste the Claude conversation URL into the session log. This creates a direct link back to the conversation where work happened. The URL format is: `https://claude.ai/chat/[conversation-id]`

## Git commit conventions

Recommend these prefixes for context file commits:
- `session: YYYY-MM-DD — [summary]` for session close commits
- `context: update after [event]` for ad-hoc context updates
- `decision: [title]` for decision log updates
