# DataPilot R&D — Conventions

## Source of Truth

- **GitHub Issues/Projects** = source of truth (decisions, rationale, acceptance criteria, code review)
- **Discord** = operational communication (dispatch, pings, quick questions)
- If something has long-term value → GitHub. If it's an operational ping → Discord.

## Git Conventions

### Branches
- `<type>/<short-description>` (e.g., `feat/joint-viz`, `fix/ws-reconnect`)
- Base branch per project (check repo README)

### Commits
[Conventional Commits](https://www.conventionalcommits.org/):
- `feat:` — new feature
- `fix:` — bug fix
- `chore:` — maintenance, deps, config
- `docs:` — documentation
- `test:` — tests only
- `refactor:` — code restructuring
- `ci:` — CI/CD changes

### Pull Requests
- Title follows conventional commits
- Body links issue: `Closes #XX`
- Checklist: tests pass, lint clean, types check
- Review required before merge

## Issue Conventions

### Templates
All repos inherit org-wide templates:
- **✨ Feature Request** — with acceptance criteria, file hints
- **🐛 Bug Report** — with steps to reproduce, severity
- **📋 Task** — agent-friendly with definition of done
- **🔬 Spike** — research with timebox and deliverable

### Labels
| Category | Labels |
|----------|--------|
| Agent workflow | `agent-ready`, `agent-working`, `agent-blocked`, `human-only` |
| Complexity | `complexity:low`, `complexity:medium`, `complexity:high` |
| Type | `type:bug`, `type:feature`, `type:chore`, `type:spike` |
| Area | `area:frontend`, `area:backend`, `area:infra`, `area:ros` |
| Priority | `P0` (critical), `P1` (high), `P2` (medium), `P3` (low) |

### Workflow
```
Issue created → Auto-triage → Backlog → agent-ready label → Agent implements → PR → Review → Merge → Done
```

## AI Agent Conventions

### CLAUDE.md
Every repo should have a `CLAUDE.md` with:
- Project description & stack
- Build/test/lint commands
- Code conventions
- Architecture overview
- Constraints (what NOT to do)

### Agent-Ready Issues
For an AI agent to pick up an issue, it needs:
- Clear acceptance criteria (checkboxes)
- File hints (which files to modify)
- Reference patterns ("look at X for inspiration")
- Negative constraints ("do NOT modify Y")
- Label: `agent-ready`

### Review Gate
- AI creates PR → human/QA reviews → merge
- No auto-merge without review
- QA GO required for non-trivial changes

## Project Board

GitHub Project: https://github.com/orgs/DataPilot-R-D/projects/1

### Statuses
`Triage` → `Todo` → `In Progress` → `In Review` → `Done` (+ `Blocked`)

### Custom Fields
- **Priority:** P0-P3
- **Agent:** Pipeline / Forge / QA / Infra / Strateg / Human
- **Task Type:** Feature / Bug / Chore / Spike / Infra / Docs
- **Estimate:** Story points / hours
- **Owner:** Client who requested
