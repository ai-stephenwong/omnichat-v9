# Project: OmniChat Web site Rebrand and Revamp

## Always-On (every session)

At the start of every conversation, read and follow `.claude/instructions/session-start.md` before doing anything else.

## Overview

OmniChat public web site — a rebrand and revamp of the OmniChat web presence, including a public-facing website, backend API, and CMS for content management.

## Client

- **Client:** OmniChat
- **Cloud:** Vercel + Railway
- **Environments:** dev

## Tech Stack

- **Backend:** Node.js + TypeScript + Express + PostgreSQL
- **Frontend:** React 18 + TypeScript + Tailwind CSS
- **Auth:** JWT (self-managed)
- **CI/CD:** GitHub Actions → Vercel (frontend) + Railway (API)

## Parent Framework

- **Framework:** The Genesis
- **Location:** `/Users/stephen.wong/Projects-AI-Agents/-The Genesis`
- **Standards source:** All `agent_docs/generic/` files in this project are inherited from The Genesis — **never directly edit Genesis files from this project**
- **Proposing improvements (tribute process):** When the `retrospective-analyst` identifies SDLC improvements, submit them as a **tribute** to The Genesis:
  1. Create a tribute folder: `/Users/stephen.wong/Projects-AI-Agents/-The Genesis/tributes/inbox/tribute-omnichat-v9-{YYYYMMDD}-{HHMM}/`
  2. Write a `TRIBUTE.md` cover document describing the problem, root cause, and proposed changes
  3. Place proposed modified files in a `proposed/` subfolder within the tribute folder
  4. **Do not modify this project's own copy** of `agent_docs/generic/` files — wait for The Genesis to process and propagate
  5. The Genesis maintainer reviews, approves/rejects, applies changes, and propagates to all active projects
- **What is NOT permitted:** Directly editing, writing to, or deleting any file inside The Genesis project folder except `tributes/inbox/`. This includes `agent_docs/generic/`, `.claude/`, and all other Genesis directories. See `agent-roles.md` Orchestration Rule #8

## Documentation

### Company Standards (generic — do not edit per project)
- `agent_docs/generic/api-conventions.md` — REST conventions, error format, HTTP status codes
- `agent_docs/generic/nfr-baseline.md` — performance, availability, and security baselines
- `agent_docs/generic/security-checklist.md` — pre-release security checklist
- `agent_docs/generic/deployment-standards.md` — deployment pipeline and environment rules
- `agent_docs/generic/deployment-vercel-railway.md` — Vercel + Railway deployment best practices
- `agent_docs/generic/git-workflow.md` — branching, commit, and PR conventions
- `agent_docs/generic/agent-roles.md` — agent pipeline roles, I/O contracts, separation-of-duty rules
- `agent_docs/generic/uiux-standards.md` — UI/UX design principles, accessibility, responsive design, sensitive data display rules
- `agent_docs/generic/pilot-spec.md` — Pilot orchestrator contract (Autopilot / Co-pilot / Manual modes)

### Project-Specific Docs (fill in per project)
- `agent_docs/project/stack.md` — exact versions and dependencies
- `agent_docs/project/architecture.md` — system design and data flow
- `agent_docs/project/commands.md` — build, test, and deploy commands
- `agent_docs/project/conventions.md` — project-specific rules and overrides
- `agent_docs/project/deployment.md` — environment URLs, service names, and runbook
- `agent_docs/project/git-workflow.md` — repo URL, reviewers, and branch protection settings
- `agent_docs/project/pipeline.md` — active agents, pipeline stages, paths, and pipeline status
- `agent_docs/project/specs/requirements.md` — requirements file registry (drift-checked each session)
- `agent_docs/project/specs/design.md` — UI/UX design references

## Project Status

- **Phase:** Development
- **Sprint:** —
- **Repo:** https://github.com/ai-stephenwong/omnichat-v9-web, https://github.com/ai-stephenwong/omnichat-v9-api, https://github.com/ai-stephenwong/omnichat-v9-cms-web
- **CI/CD:** TBD
- **Staging URL:** TBD
- **Production URL:** TBD
