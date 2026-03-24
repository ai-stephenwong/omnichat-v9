# Agent Pipeline — OmniChat Web site Rebrand and Revamp

> Generic agent role definitions and I/O contracts are in `agent_docs/generic/agent-roles.md`.

---

## Pipeline Configuration

| Setting | Value | Notes |
|---|---|---|
| `api-spec-required` | `true` | |

---

## Active Agents

| Agent | Active? | Notes |
|---|---|---|
| `requirements-analyst` | ✅ | |
| `solution-architect` | ✅ | Must produce all 6 mandatory deliverables before developer starts |
| `developer` | ✅ | |
| `devops-engineer` | ✅ | Runs in parallel with developer |
| `code-reviewer` | ✅ | Must be different instance from developer |
| `tester` | ✅ | Must be different instance from developer |
| `uiux-reviewer` | ✅ | |
| `security-auditor` | ✅ | |
| `compliance-officer` | ✅ | Quality gate — must PASS before any deployment |
| `retrospective-analyst` | ✅ | Meta-pipeline — triggered by bug batches |

---

## Project Paths

| Path | Purpose |
|---|---|
| `agent_docs/project/specs/requirements-include-files/` | Raw requirements files |
| `agent_docs/project/specs/api-spec.yaml` | **OpenAPI 3.1 API spec — produced by solution-architect; MUST NOT be pre-created** |
| `agent_docs/project/architecture.md` | Architecture diagram + platform constraints |
| `agent_docs/project/er-diagram.md` | **ER diagram — mandatory deliverable of solution-architect** |
| `agent_docs/project/specs/functional-specs.md` | **Functional specifications — mandatory deliverable of solution-architect** |
| `agent_docs/project/stack.md` | Tech stack and versions |
| `agent_docs/project/conventions.md` | Project-specific coding conventions |
| `agent_docs/generic/` | Company standards (read by all agents) |
| `src/omnichat-v9-web/` | Public website frontend |
| `src/omnichat-v9-api/` | Backend API |
| `src/omnichat-v9-cms-web/` | CMS frontend |
| `artifacts/requirements/` | requirements-analyst outputs |
| `artifacts/architecture/` | solution-architect design snapshots |
| `artifacts/development/` | developer implementation notes + bug reports + API spec change requests |
| `artifacts/code-review/` | code-reviewer reports |
| `artifacts/uiux-review/` | uiux-reviewer reports |
| `artifacts/test/` | tester results |
| `artifacts/security/` | security-auditor reports |
| `artifacts/devops/` | devops-engineer setup notes + deploy records |
| `artifacts/compliance/` | compliance-officer reports |
| `artifacts/retrospective/` | retrospective-analyst scored reports |

---

## Pipeline Stages & Dependencies

```
[requirements-analyst]
  in:  agent_docs/project/specs/requirements-include-files/*.md
  out: artifacts/requirements/analysis-YYYYMMDD-HHmm.md
        ↓
[solution-architect]                   ← GATE: api-spec.yaml must be approved before developer starts
  in:  artifacts/requirements/analysis-*.md (latest)
       agent_docs/generic/nfr-baseline.md
       agent_docs/generic/api-conventions.md
       agent_docs/generic/deployment-vercel-railway.md
  out: agent_docs/project/architecture.md
       agent_docs/project/specs/api-spec.yaml
       artifacts/architecture/design-YYYYMMDD-HHmm.md
        ↓
[developer] ─────────────────────────── [devops-engineer]  ← parallel
        ↓
[code-reviewer] ─── [tester] ─── [uiux-reviewer]   ← all parallel
        ↓
[security-auditor]
        ↓
[compliance-officer]                           ← quality gate
        ↓
[deploy-staging]
        ↓
[deploy-production]
```

---

## Conflict of Interest Rules

| Pair | Rule |
|---|---|
| developer ↔ code-reviewer | Must be **different** agent instances |
| developer ↔ tester | Must be **different** agent instances |
| developer ↔ uiux-reviewer | Must be **different** agent instances |
| developer ↔ security-auditor | Must be **different** agent instances |
| code-reviewer ↔ compliance-officer | Must be **different** agent instances |
| retrospective-analyst ↔ any reviewed agent | Must be **different** agent instances |

---

## Pipeline Status

| # | Stage | Last Run | Artifact | Status |
|---|---|---|---|---|
| 1 | requirements-analyst | — | — | Not started |
| 2 | solution-architect | — | — | Not started |
| 3a | developer | — | — | Not started |
| 3b | devops-engineer | — | — | Not started |
| 4a | code-reviewer | — | — | Not started |
| 4b | tester | — | — | Not started |
| 4c | uiux-reviewer | — | — | Not started |
| 5 | security-auditor | — | — | Not started |
| 6 | compliance-officer | — | — | Not started |
| 7 | deploy-staging | — | — | Not started |
| 8 | deploy-production | — | — | Not started |

## Retrospective History

| Round | Date | Bug Report | Overall Score | Artifact |
|---|---|---|---|---|
| — | — | — | — | — |

## Agent Scores by Round

| Agent | Round 1 | Round 2 | Round 3 | Trend |
|---|---|---|---|---|
| *(populated by retrospective-analyst after each run)* | — | — | — | — |
