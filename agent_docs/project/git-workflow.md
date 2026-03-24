# Git Workflow — OmniChat Web site Rebrand and Revamp

> Company-wide GitFlow standards: @agent_docs/generic/git-workflow.md

## Repositories

| Repo | URL | Purpose |
|------|-----|---------|
| omnichat-v9-web | https://github.com/ai-stephenwong/omnichat-v9-web | Public website frontend |
| omnichat-v9-api | https://github.com/ai-stephenwong/omnichat-v9-api | Backend API |
| omnichat-v9-cms-web | https://github.com/ai-stephenwong/omnichat-v9-cms-web | CMS frontend |

- **Default Branch:** `main`
- **Integration Branch:** `develop`

## Branch → Environment Mapping

| Branch | Deploys to | Notes |
|---|---|---|
| `develop` | dev | Automatic on push |
| `release/*` | staging | Automatic on push |
| `main` | production | Automatic on merge via approved PR |

## Ticket / Issue Tracker

- **Tool:** GitHub Issues
- **Ticket prefix:** OMNI
- **Branch naming example:** `feature/OMNI-123-user-login`

## Versioning Scheme

- **Format:** Semantic Versioning — `vMAJOR.MINOR.PATCH`
- **Current version:** v0.1.0

## Project-Specific Overrides

[None]
