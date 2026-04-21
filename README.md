# Cowork Pilot

**Persistent project management for Claude Cowork.**

> Every Cowork user hits the same wall: you're productive for a session, then you start a new conversation and everything is gone. Your project context, your decisions, your MCP configurations — all lost. You spend the first 15 minutes of every session re-explaining what you're building.
>
> Cowork Pilot fixes this.

## The problem

Cowork has **no built-in project continuity**. Here's what's ephemeral:

| Layer | What happens |
|---|---|
| **Conversations** | Context resets completely between conversations. MCPs configured in one conversation are unknown in the next. |
| **VM filesystem** | Deleted when you clean up space. All your files, configs, and work — gone. |
| **Memory** | Claude's memory captures fragments, not structured project state. |

The only truly persistent storage in Cowork is **skills** (read-only, managed by Anthropic) and **external services** (GitHub, Google Drive, etc.).

## The solution

Cowork Pilot is a skill that adds a project management layer to Cowork using the only two durable storage options available:

1. **This skill** — encodes the *protocol* (how to work with projects)
2. **Your GitHub repos** — store the *state* (what you've done, what's next)

### What it gives you

- **Session continuity** — Upload a context file at session start, generate an updated one at session close. Never re-explain your project.
- **Cross-project search** — Find past decisions across all your projects using GitHub as a searchable knowledge base.
- **MCP tracking** — Each project lists its required MCPs. No more guessing which tools to activate.
- **VM hygiene** — Cross-platform cleanup scripts that protect your important files.
- **Visual dashboard** — Generate a project overview artifact showing all your projects, their status, and next actions.

### How it works

```
┌─────────────────────────────────────────┐
│  Skills (permanent)                      │
│  → Cowork Pilot lives here              │
│  → Protocol, templates, procedures       │
├─────────────────────────────────────────┤
│  GitHub repos (durable)                  │
│  → PROJECT-CONTEXT.md per project       │
│  → Session logs, decision registry       │
├─────────────────────────────────────────┤
│  VM filesystem (ephemeral)               │
│  → Active workspace only                │
│  → Nothing precious stored here          │
├─────────────────────────────────────────┤
│  Conversations (volatile)                │
│  → Execution context only               │
│  → Skill + context file = full memory    │
└─────────────────────────────────────────┘
```

## Installation

### Option 1: Install the .skill file (recommended)

1. Download the latest `cowork-pilot.skill` from [Releases](https://github.com/YOUR_USERNAME/cowork-pilot/releases)
2. Open Claude (claude.ai or Claude app)
3. Go to **Settings** → **Skills** → **Install skill**
4. Select the downloaded `.skill` file

### Option 2: Manual install (for contributors)

1. Clone this repo
2. Copy the `cowork-pilot/` folder to your Cowork skills directory
3. The skill will be available in your next conversation

## Quick start

### 1. Start your first managed project

Tell Claude:
> "I want to set up cowork-pilot for my project [name]"

Claude will:
- Generate a `PROJECT-CONTEXT.md` for your project
- Walk you through filling in the details
- Give you the file to commit to your repo

### 2. Resume a project in a new conversation

Tell Claude:
> "Resume project [name]"

Then upload your `PROJECT-CONTEXT.md` when asked. Claude picks up exactly where you left off.

### 3. Close a session

Tell Claude:
> "Close session" or "Save and wrap up"

Claude generates:
- Updated `PROJECT-CONTEXT.md` (commit this)
- Session log in `sessions/YYYY-MM-DD.md` (commit this too)

### 4. Search across projects

Tell Claude:
> "What did we decide about the API routing?"

Claude searches your conversations and (if uploaded) your session logs and decision registry.

## Project structure

```
your-project-repo/
├── PROJECT-CONTEXT.md      ← Upload this at session start
├── DECISIONS.md             ← Key decisions with rationale
├── sessions/
│   ├── 2026-04-21.md        ← Session log
│   ├── 2026-04-22.md
│   └── ...
└── [your code]

project-hub/                 ← Optional central repo
├── INDEX.md                 ← All projects with status
├── DECISIONS.md             ← Cross-project decisions
└── MCP-REGISTRY.md          ← MCPs per project
```

## Compatibility

- **macOS** Cowork ✅
- **Windows** Cowork ✅
- **Claude.ai web** ✅
- **Claude mobile app** ✅ (limited — no file upload on some platforms)

## FAQ

**Q: Is this trying to turn Cowork into Claude Code?**
A: No. Claude Code has native filesystem persistence and CLAUDE.md auto-loading — that's a different product for developers in a terminal. Cowork Pilot fills the *project memory gap* that Cowork has for everyone else. It's a bridge, not a replacement.

**Q: Do I need GitHub?**
A: You need *some* external durable storage. GitHub is the default because `git` is available in Cowork VMs and most developers already have an account. You could adapt the workflow to use Google Drive or Notion instead.

**Q: What if I forget to close a session?**
A: Your last committed `PROJECT-CONTEXT.md` still works — you just lose the latest session's updates. The skill handles stale context files gracefully by checking conversations for recent work.

**Q: Does this cost anything?**
A: No. It's a free skill that uses free tools (GitHub, git). No paid services required.

**Q: Can I use this with Claude Code too?**
A: The skill is designed for Cowork, but the `PROJECT-CONTEXT.md` format works anywhere. If you use both Cowork and Claude Code, you can share context files between them via your repos.

## Contributing

This is an open-source project born from real frustration. Contributions welcome:

- **Bug reports** — If the skill doesn't trigger when it should, or triggers when it shouldn't
- **Protocol improvements** — Better session management patterns
- **Platform support** — Windows-specific fixes, mobile workflows
- **Templates** — Better context file templates for specific use cases (data science, web dev, etc.)
- **Translations** — The skill works in any language, but templates are English-first

## License

MIT — use it, fork it, improve it.

## Credits

Created by [Your Name] after losing weeks of work to VM deletions and context resets. If this saves you even one "wait, what were we working on?" moment, it was worth it.

---

*Built with frustration, shipped with hope. If you find this useful, star the repo and share it — there are a lot of people hitting the same walls.*
