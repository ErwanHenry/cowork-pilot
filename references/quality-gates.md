# Quality gates (agentic-sdlc-inspired)

## The core idea

agentic-sdlc-plugin uses an 8-agent QA loop with subagents in isolated contexts to prevent a single agent from marking its own work correct. Cowork has no subagents, so the Cowork-native equivalent is **phase boundaries = new conversations**.

A quality gate is a moment where you:
1. Close the current conversation (session close protocol)
2. Open a new conversation
3. Upload only what the next phase needs
4. Ask for a fresh look

## When to trigger a quality gate

**Phase transition (hard rule)**
- PRD written → close, open new conversation for epic
- Epic written → close, open new conversation per task
- Task implemented → close, open new conversation for review

**Soft signals (judgment call)**
- Conversation has been going for more than ~30 turns on one topic
- You've been debugging the same issue for more than 45 minutes without progress
- The model's suggestions are starting to repeat or contradict earlier work
- You're about to merge something significant to main
- You've changed the plan mid-conversation and the old context is no longer relevant

**Red flags that demand a new conversation immediately**
- You notice the model has forgotten a critical constraint from earlier
- The model is citing code that doesn't exist
- Responses are getting vaguer or more hedged
- You catch yourself re-explaining something you already said

## Why this matters

Three things happen in long conversations:
1. **Context dilution** — important details from turn 3 weigh less than noise from turn 47
2. **Reasoning drift** — early wrong assumptions compound across turns
3. **Token inefficiency** — each new turn re-processes everything before it

A fresh conversation with 10k tokens of curated context outperforms a 100k-token conversation that's been going for hours.

## The review gate specifically

When a task is "done" (tests pass, code is written), the review gate is:

1. Close the implementation conversation
2. Open a new conversation
3. Upload: `STEERING.md`, the task spec, the git diff (or changed files)
4. Ask: "Review this implementation against the task's acceptance criteria. Does it meet them? What's missing or wrong?"

Because the reviewing conversation has no memory of the implementation work, it evaluates the result on its own merits. This is the single biggest quality improvement available in Cowork.

## The "bug in production" gate

When something breaks in production:

1. Close whatever conversation you're in
2. Open a new conversation dedicated to the incident
3. Upload: `STEERING.md`, the failing code, the error logs, the user report
4. Do NOT upload unrelated code, session history, or the current feature work
5. Focus exclusively on diagnosis and minimal fix

After the fix is deployed, **open yet another new conversation** for the post-mortem. Upload the incident conversation summary + the fix. Write the post-mortem in `DECISIONS.md` with the `#incident` tag.

## The "I don't know what I'm doing anymore" gate

When you realize the last hour of conversation went sideways:

1. Stop. Save what's salvageable.
2. Close the conversation with a session log that honestly says "this direction didn't work because..."
3. Open a new conversation
4. Re-read the last `DECISIONS.md` entries relevant to the problem
5. Re-approach from scratch

This is the Cowork equivalent of `git reset`. Use it without shame. The cost of a 20-minute fresh start is much lower than the cost of 3 more hours of compounding confusion.

## The "approaching token budget" gate

Cowork contexts are large, but practical reasoning quality declines well before you hit any hard limit. Heuristic:
- Under 30% of context used: all good
- 30-60%: be intentional about new uploads
- 60-80%: close-session breakpoint approaching, start planning the handoff
- 80%+: force close, do not start a new task

## What not to do

- **Don't** "just add one more thing" to an already-long conversation. That's how 2-hour conversations become 6-hour ones.
- **Don't** reopen a closed conversation to continue. The context file is the bridge, not scrollback.
- **Don't** skip quality gates because they feel like friction. The friction is the feature.
