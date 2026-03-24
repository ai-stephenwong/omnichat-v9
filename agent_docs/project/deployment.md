# Deployment — OmniChat Web site Rebrand and Revamp

> Generic company standards: @agent_docs/generic/deployment-standards.md
> Platform best practices: @agent_docs/generic/deployment-vercel-railway.md

## Cloud Provider & Region

- **Provider:** Vercel (frontend) + Railway (backend API)
- **Primary Region:** TBD
- **Disaster Recovery Region:** N/A (dev only)

## Environments

| Environment | URL | Service | Branch |
|---|---|---|---|
| dev | TBD | Vercel + Railway | `develop` |

## Services

| Service | Platform | Repo | Port | Notes |
|---|---|---|---|---|
| Web Frontend | Vercel | omnichat-v9-web | — | Public website |
| CMS Frontend | Vercel | omnichat-v9-cms-web | — | Content management |
| API Server | Railway | omnichat-v9-api | 8080 | Backend API |

## CI/CD Pipeline

- **CI/CD Tool:** GitHub Actions
- **Deployment rule:** ALL deployments triggered by git push. No direct deploys.

## Secrets & Configuration

| Secret Name | Description | Environment |
|---|---|---|
| `DATABASE_URL` | PostgreSQL connection string | dev |
| `JWT_SECRET` | JWT signing key | dev |

- **Secret Manager:** Doppler + Railway env vars + Vercel env vars
- **Doppler project:** `omnichat-v9`

## Health Checks

| Service | Health Endpoint | Expected Response |
|---|---|---|
| API Server | `GET /health` | `200 { "status": "ok", "version": "x.y.z" }` |
| Web Frontend | `GET /` | `200` |
| CMS Frontend | `GET /` | `200` |

## Rollback Procedure

- Railway: `railway rollback` or redeploy from dashboard
- Vercel: `vercel rollback` or promote previous deployment from dashboard
- **Maximum rollback time target:** 15 minutes

## Monitoring & Alerting

| Tool | Purpose |
|---|---|
| Sentry | Error tracking |
