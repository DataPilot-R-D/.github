# AI Agent Workflow — DataPilot R&D

## Agents

| Agent | Role | Handles |
|-------|------|---------|
| **Pipeline** 🎯 | Orchestrator | Dispatch, coordination, project management |
| **Forge** 🔨 | Developer | Code implementation, PRs, bug fixes |
| **QA** 🔍 | Quality | Code review, testing, GO/NO-GO |
| **Infra** ⚙️ | Infrastructure | Deployment, CI/CD, server config |
| **Strateg** 📈 | Strategy | Research, analysis, product strategy |

## Issue-Driven Development

```
1. Issue created (human or Pipeline)
2. Auto-triage: labels applied
3. Human adds `agent-ready` label (gate)
4. GitHub Action triggers agent
5. Agent: reads issue → branch → implement → test → PR
6. QA reviews PR → GO/NO-GO
7. Pipeline merges after GO
8. Issue auto-closed, Project status → Done
```

## Dispatch via Discord

Pipeline dispatches agents on Discord with:
- Link to GitHub Issue
- Compressed context (agent doesn't read full thread)
- Required skills/approach

## Merge Policy

After QA GO → Pipeline merges. No additional approval needed.
Human review: Piotr/Szymon review at their convenience.

## GitHub Actions Automation

| Workflow | Trigger | Action |
|----------|---------|--------|
| `claude-code.yml` | @claude mention | Claude responds/implements |
| `auto-triage.yml` | Issue opened | Auto-labels from title |
| `agent-dispatch.yml` | `agent-ready` label | Full auto-implementation |
| `auto-project.yml` | Issue/PR opened | Add to Project board |
| `pr-status-sync.yml` | PR opened | Update linked issues |
