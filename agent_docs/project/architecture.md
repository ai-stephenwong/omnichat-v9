# Architecture — OmniChat Web site Rebrand and Revamp

## System Overview

```mermaid
graph TD
    Browser["Browser"]
    Vercel["Vercel (Frontend Hosting)"]
    Railway["Railway (API Backend)"]
    DB[("PostgreSQL (Railway)")]
    Auth["JWT Auth"]

    Browser --> Vercel
    Vercel --> Railway
    Railway --> DB
    Railway --> Auth
```

## Components

| Component       | Technology | Responsibility                      | Local port |
|-----------------|------------|-------------------------------------|------------|
| Web Frontend    | React 18 + Vite | Public website UI               | 5173       |
| CMS Frontend    | React 18 + Vite | Content management UI           | 5174       |
| API Server      | Node.js + Express | Backend API                   | 8080       |
| Database        | PostgreSQL | Persistent storage                  | 5432       |
| Auth            | JWT        | Authentication & token management   |            |

## Data Flows

### Authentication
1. User submits credentials → `POST /api/v1/auth/login`
2. API validates → returns access token (15 min) + sets refresh token cookie (httpOnly, 7 days)
3. Frontend stores access token in memory only
4. On expiry → silent refresh via `POST /api/v1/auth/refresh`
5. Logout → `POST /api/v1/auth/logout` → revokes refresh token

## Platform Runtime Constraints

### Target Runtime

- **Frontend:** Vercel (Node.js runtime)
- **Backend / API:** Railway (Docker container — full Node.js runtime)

### Known Runtime Limitations

- Railway: full Node.js runtime — no limitations on Node.js APIs
- Vercel: serverless functions have 10s timeout on Hobby, 60s on Pro

### Platform Runtime Compatibility Matrix

| Library / Capability | Required by | Works in runtime? | Alternative if not |
|---|---|---|---|
| <!-- Add all planned libraries --> | | | |

**Sign-off:** <!-- Architect name + date — development must not start until this is signed -->

## Constraints & Known Limitations

<!-- Decisions forced by client, budget, timeline, or legacy systems. -->
