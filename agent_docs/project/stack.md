# Tech Stack — OmniChat Web site Rebrand and Revamp

<!-- Fill in all placeholders before starting development -->

## Conflict Resolutions

<!-- Agent instruction: When any conflict between project requirements and company standards arises
     (framework choice, library selection, hosting, auth token expiry, etc.), stop and follow the
     Standards Conflict Resolution Policy in CLAUDE.md. Record every decision here — even when the
     company standard is kept unchanged. This is a permanent audit trail; never delete entries. -->

_No conflicts logged yet._

---

## Backend

- **Language / Framework:** Node.js 20 + TypeScript + Express
- **Database:** PostgreSQL 15
- **ORM / Query layer:** Prisma
- **Migration tool:** Prisma Migrate
- **Auth:** JWT (Passport.js or custom middleware)
- **Cache:** None
- **Message queue:** None
- **Key libraries:**
  - <!-- library@version — why it's used -->

## Frontend

- **React:** 18.x
- **Build tool:** Vite
- **Language:** TypeScript 5.x
- **State management:** Zustand (client state) + TanStack React Query (server state)
- **Styling:** Tailwind CSS 3.x
- **Component library:** Shadcn/ui (Radix + Tailwind)
- **Routing:** React Router v6
- **HTTP client:** TanStack React Query + fetch
- **Key libraries:**
  - <!-- library@version — why it's used -->

## QA / Testing

- **Backend unit tests:** Jest
- **Backend integration tests:** Supertest
- **Frontend unit tests:** Vitest + React Testing Library
- **E2E:** Playwright
- **API tests:** Postman / Newman
- **Performance:** None

## Infrastructure

- **Cloud:** Vercel (frontend) + Railway (backend API)
- **Container:** Docker + Docker Compose (local dev)
- **Orchestration:** Railway (managed)
- **IaC:** GitHub Actions + Vercel CLI + Railway CLI
- **Container registry:** Railway (built-in)
- **CI/CD:** GitHub Actions
- **Secrets:** Doppler + Railway env vars + Vercel env vars
- **Monitoring:** Sentry
