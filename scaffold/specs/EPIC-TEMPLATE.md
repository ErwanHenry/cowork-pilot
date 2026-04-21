# Epic XXX — [Feature name]

**Status:** Draft | Approved | In progress | Done
**Linked PRD:** specs/prd-XXX-slug.md
**Created:** YYYY-MM-DD

## Architecture sketch

[Brief description of components involved. Link to ARCHITECTURE.md if deeper diagrams exist.]

```
[Optional: ASCII or mermaid sketch of components and data flow]
```

## Components affected

- **[Component name]** — [what changes]
- **[Component name]** — [what changes]

## External dependencies

Things outside our control that this feature depends on:
- [API / service / library]
- [...]

## Risks

- **[Risk name]** — [description]. Mitigation: [how we'll handle it]
- **[Risk name]** — [description]. Mitigation: [...]

## Tasks

Ordered list. Each task should be completable in one focused conversation (ideally 1-4 hours of work).

| # | Task | Spec file | Issue | Status |
|---|---|---|---|---|
| 1 | [Short description] | `specs/tasks/task-XXX-slug.md` | #__ | Todo |
| 2 | [Short description] | `specs/tasks/task-XXX-slug.md` | #__ | Todo |
| 3 | [Short description] | `specs/tasks/task-XXX-slug.md` | #__ | Todo |

## Definition of done for the epic

The epic is complete when:
- [ ] All tasks are merged to main
- [ ] All PRD success criteria are verified
- [ ] Documentation is updated
- [ ] [Any epic-specific criteria]

## Quick commands to create issues

```bash
# Create all GitHub issues from the task specs
for task in specs/tasks/task-XXX-*.md; do
  title=$(head -1 "$task" | sed 's/^# //')
  gh issue create --title "$title" --body-file "$task" --label "epic-XXX"
done
```

---

*After approval, each task is worked in its own NEW conversation. Upload: STEERING.md, the specific task spec, and relevant code files only.*
