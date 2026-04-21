# MCP registry

> Tracks which MCP connectors each project requires.
> Workaround for the Cowork bug (#30385) where MCPs lose state between sessions.
> At session start, check here and toggle the right MCPs on.

## By project

| Project | Required MCPs | Optional MCPs |
|---|---|---|
| [project-name] | GitHub, Google Drive | Notion |
| [project-name] | GitHub | — |
| [project-name] | GitHub, Slack, Linear | — |

## By MCP

Reverse lookup — which projects need each MCP:

| MCP | Purpose | Used by |
|---|---|---|
| GitHub | Repo operations, issue management | All projects |
| Google Drive | Shared docs, specs | [project-name], [project-name] |
| Slack | Team notifications | [project-name] |
| Notion | Project docs | [project-name] |

## Session-start checklist

Before starting any session:
1. Open Cowork settings / tools menu
2. Check this registry for the active project
3. Toggle required MCPs ON
4. Verify they're actually connected (sometimes they show ON but aren't working — toggle OFF then ON to force refresh)

## Known issues

- **#30385** — Gmail, Slack, Calendar connectors lose state. Workaround: toggle each OFF and ON at the start of every session.
- **#26259** — Desktop Extension MCP servers aren't passed to the Cowork VM. Affects filesystem, Context7, Control-your-Mac extensions.
- **#39125** — `user_config` env vars aren't injected into MCP processes. Affects extensions using extension-settings credentials.
