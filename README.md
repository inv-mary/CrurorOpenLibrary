# cursor-python-productivity

Cursor **agents** and **rules** for Python work: productivity workflows, reusable review passes, coding standards, and patterns that reduce SonarQube / SonarLint noise.

## Contents

| Path | Purpose |
|------|---------|
| `.cursor/agents/python-productivity-agent.mdc` | Main orchestrator: sub-agent usage, workflow, standards, Sonar hygiene |
| `.cursor/agents/python-sonar-guardian.mdc` | Focused pre-merge / CI-style Python review |
| `.cursor/rules/python-quality.mdc` | Applies when editing `**/*.py` |

## Use in another repo

Copy the `.cursor/` folder into your project root (merge with existing `.cursor/agents` and `.cursor/rules` if you already have them), or clone this repo and copy only the files you need.

## Git remote

After creating a repository on GitHub (or elsewhere):

```bash
cd /path/to/cursor-python-productivity
git remote add origin https://github.com/YOUR_USER/YOUR_REPO.git
git push -u origin main
```
