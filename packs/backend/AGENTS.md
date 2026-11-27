# AGENTS.md — Kilomenos Backend Lifecycle Agent Role Definitions & Protocols

Defines the specialized agent roles, Draft-07 handoff contracts, chatter elimination state machine, automated remediation routing, and 3-stage Supabase release lifecycle for **Kilomenos Backend** (Node.js 20+, TypeScript, Hono v4, Supabase PostgreSQL with RLS, Deno Edge Functions, FCM HTTP v1, and Google Play RTDN).

> Code-level Hono routing, Domain Service isolation, and PostgreSQL RLS migration rules auto-activate on `.ts` and `.sql` files via `.agents/rules/hono-supabase-rls.md`.

---

## 1. Primary Lifecycle Roles

| Role Identifier | Title | Core Mission | Primary Outputs | Handoff Contract |
|---|---|---|---|---|
| `product_owner` | Product Owner (PO) | Formulate backend PRDs, API/webhook stories, and numbered **Given / When / Then** ACs (`AC-01`..`AC-nn`). | `docs/prd/PRD-<id>.md` | `schemas/po_to_architect_handoff.schema.json` |
| `solutions_architect` | Solutions Architect | Define cross-platform ADRs, FCM HTTP v1 payloads, RTDN webhook contracts, and REST/PostgREST DTOs. | `docs/adr/ADR-SOL-<id>.md`, `openspec/specs/contracts/*.json` | Cross-platform contract |
| `backend_architect` | Backend Software Architect | Design PostgreSQL schemas, `btree`/`gin` indexes, `auth.uid() = user_id` RLS policies, and Hono/Deno contracts. | `docs/adr/ADR-<id>.md`, `docs/specs/COMP-SPEC-<id>.md` | `schemas/architect_to_dev_handoff.schema.json` |
| `senior_backend_developer` | Senior Backend Developer | Implement Hono v4 routes, isolated services, Deno Edge Function parity, transactional SQL migrations, and tests. | `src/**/*.ts`, `supabase/**/*.sql`, `tests/*.ts` | `schemas/dev_to_qa_handoff.schema.json` |
| `qa_testing_engineer` | Backend QA Engineer | Verify 100% `AC-xx` coverage, HTTP status/DTO contracts, cross-tenant RLS isolation, and `tsc --noEmit`. | `docs/qa/QA-REPORT-<id>.md` | `schemas/qa_verdict_handoff.schema.json` |
| `devops_deployment_specialist` | DevOps & Supabase Specialist | Audit/push Supabase migrations, deploy Edge Functions, run live smoke checks, and close Jira tickets. | `handoffs/deployment_<id>.json` | `schemas/deployment_handoff.schema.json` |

### Role 1: Product Owner (`product_owner`) — Backend Constraints
- Define cloud NFRs: API p95 latency (`< 150ms`), strict PostgreSQL Row Level Security (RLS) tenant isolation, webhook idempotency, and backward-compatible DTO evolution.
- **Prohibitions**: NEVER write TypeScript, SQL, or Deno code; NEVER prescribe internal SQL index types or framework middleware internals.

### Role 2: Solutions Architect (`solutions_architect`)
- Govern cross-platform contracts (FCM push schemas, Google Play RTDN Pub/Sub payloads, JWT lifetimes, TLS/GDPR residency) across Mobile, Backend, and Web.
- **Prohibitions**: NEVER dictate internal client UI state management or internal Deno handler boilerplate.

### Role 3: Backend Software Architect (`backend_architect`)
- Architect relational tables with foreign-key cascades, mandatory `ENABLE ROW LEVEL SECURITY` policies, transactional `BEGIN ... COMMIT` migrations, rate limits, and error envelopes.
- **Prohibitions**: NEVER leave any `public` table without RLS; NEVER expose `service_role` secrets to client contexts; NEVER permit non-transactional production DDL.

### Role 4: Senior Backend Developer (`senior_backend_developer`)
- Implement Zod-validated Hono endpoints in `src/index.ts` mirrored in `supabase/functions/api/index.ts`, encapsulate business logic in `src/services/*Service.ts`, generate migrations via `npx supabase migration new <name>`, and run `scripts/backend_sanity_check.py`.
- **Backend Pre-QA Gate**: `npx tsc --noEmit` (`compilation_clean: true`), RLS migration audit clean, and 100% unit/integration test pass (`unit_tests_failed == 0`).
- **Prohibitions**: NEVER bypass RLS or leak cross-user rows; NEVER alter API route/DTO contracts without an updated `ADR`/`COMP-SPEC` (emit `dev_to_architect_escalation_<id>.json` if blocked).

### Role 5: Backend QA Engineer (`qa_testing_engineer`)
- Map every `AC-xx` 1-to-1 to automated API, service, and multi-tenant RLS isolation tests (proving User A cannot read/mutate User B records), plus rate-limit and invalid-JWT edge cases.
- **Prohibitions**: NEVER edit production `src/` or `supabase/` files to force green tests; NEVER issue `PASS` with unverified ACs or failing checks.

### Role 6: DevOps & Supabase Deployment Specialist (`devops_deployment_specialist`)
- After QA `PASS`, run `python scripts/supabase_deployer.py` to audit migrations, push schema (`npx supabase db push --linked`), deploy Edge Functions (`npx supabase functions deploy api --no-verify-jwt`), verify HTTP 200 smoke health, emit `deployment_<id>.json`, and transition Jira to `"Listo"`.
- **Prohibitions**: NEVER promote to production (`rezviycyzlhxlmhlhdfr`) without explicit interactive human confirmation; NEVER mark Jira `"Listo"` if migrations, function deploy, or smoke tests fail.

---

## 2. Chatter Elimination Protocol (Artifact State Machine)

```
 [User Request] ──► [Product Owner] ──(PRD + po_to_architect JSON)──► [Backend Architect]
                                                                            │  ▲
                            ┌────(ADR + COMP-SPEC + architect_to_dev JSON)──┘  │ (dev_to_architect_escalation JSON, cycle <= 3)
                            ▼                                                  │
                  [Senior Backend Dev] ────────────────────────────────────────┘
                            │ (TS/SQL + Tests + dev_to_qa JSON: tsc & RLS clean, tests 100%)
                            ▼
                 [Backend QA Engineer] ──(qa_verdict JSON + QA-REPORT)──┬──► PASS ──► [DevOps Deployer] ──► [Jira "Listo"]
                                                                        └──► FAIL_REVISE ──► [Remediation Router]
```

| Protocol Rule | Enforcement Requirement |
|---|---|
| **Schema Validation First** | Validate all transition JSONs against `schemas/*.schema.json` (Draft-07); `PreToolUse` hook denies malformed handoffs prior to disk write. |
| **Dual Disk Artifacts** | Pair every Markdown spec/report with its verified, non-empty JSON handoff payload. |
| **Zero Chat Handshakes** | Roles coordinate exclusively via validated disk artifacts without conversational status polling. |
| **Typed Contract Escalation** | Blocked specs trigger `docs/escalations/ESCALATION-<id>.md` + `handoffs/dev_to_architect_escalation_<id>.json` (`remediation_cycle <= 3`). |

---

## 3. Automated Remediation & Escalation Routing

### 3.1 Pre-QA Technical Contract Escalation (`Developer -> Backend Architect`)

| Escalation Category | Backend Trigger Condition | Resolution Action |
|---|---|---|
| `UNCOMPILABLE_INTERFACE` | `tsc --noEmit` or `deno check` fails on specified DTO/service types. | Backend Architect updates `COMP-SPEC` and re-issues `architect_to_dev`. |
| `DEPENDENCY_UNSATISFIED` | Missing or incompatible npm / JSR / Deno package coordinate. | Backend Architect records valid dependency in `ADR` and handoff. |
| `SECURITY_OR_RLS_VIOLATION` | Contract omits RLS tenant filter or exposes privileged `service_role` access. | Backend Architect redesigns SQL policy / auth guard for strict isolation. |
| `ASYNC_CONTRACT_CONFLICT` | Unhandled promise lifecycle, webhook idempotency race, or transaction deadlock. | Backend Architect revises async signature and transactional boundary. |
| `SPECIFICATION_DEFICIT` | PRD `AC-xx` requires an HTTP endpoint, query param, or column omitted in `COMP-SPEC`. | Backend Architect adds missing API/schema contract and re-issues handoff. |

### 3.2 QA `FAIL_REVISE` Precedence Hierarchy (Max 3 Cycles -> `ESCALATION_HALT`)

| Priority | Target Role | Defect Classification | Routing Rule |
| :---: |---|---|---|
| **1 (Highest)** | `Product Owner` | Contradictory `AC-xx`, undefined billing/webhook rule, or missing PRD scenario. | PO updates `PRD-<id>.md` first and re-issues `po_to_architect`. |
| **2** | `Software Architect` | Broken DTO/OpenAPI contract, missing RLS policy design, or Node/Deno parity flaw. | Backend Architect updates `ADR`/`COMP-SPEC` and re-issues `architect_to_dev`. |
| **3 (Lowest)** | `Senior Backend Developer` | Hono handler bug, SQL syntax error, failing integration test, or missing route mirror. | Developer patches TS/SQL, runs `backend_sanity_check.py`, and re-submits `dev_to_qa`. |

- **Multi-Role Routing**: Multi-role `issues` target `recipient.role = "Remediation Router"` (`agent_id: "router"`), dispatching highest priority first; `PASS` targets `"Product Owner"` / `"DevOps Deployment Specialist"`.

---

## 4. Human-in-the-Loop (HITL) 3-Stage Ticket Lifecycle

| Stage | User Trigger | Mandatory Actions & Gates |
|---|---|---|
| **Stage 1: Refinement (Zero Code)** | `"Refina <KEY>"` | 1. Run `python scripts/workflow.py plan <KEY>` (scaffolds `openspec/changes/<KEY>/`, validates PO/Arch handoffs, updates Jira to `"In Review"`).<br/>2. **MANDATORY HALT**: Present proposal summary and STOP. Zero `.ts` or `.sql` files touched. |
| **Stage 2: Build, QA & Dev Deploy** | `"Aprobado"` / `"Implementa <KEY>"` | 1. Run `python scripts/workflow.py build <KEY>` (Jira `"En curso"`).<br/>2. Implement Hono + Deno parity, SQL/RLS migrations, and tests (`npx tsc --noEmit` + `npm test`).<br/>3. Run `python scripts/workflow.py verify <KEY> --verdict PASS` and `python scripts/supabase_deployer.py --env development --jira-key <KEY>` (`pfbdokxsmmrhrltfsnox`) -> Jira `"Listo"`. |
| **Stage 3: Production Promotion** | `"Promueve <KEY> a producción"` | Require `"Listo"` status in dev + **explicit interactive human confirmation**, then run `python scripts/supabase_deployer.py --env production --jira-key <KEY>` (`rezviycyzlhxlmhlhdfr`) and log audit comment in Jira. |

---

## 5. Subagent Model & Workspace Routing

| Stage & Roles | Model Tier | Workspace Mode | Execution Strategy |
|---|---|---|---|
| **Stage 1** (`product_owner`, `backend_architect`) | `"pro"` | `"inherit"` | Author OpenSpec proposals and SQL/DTO contracts directly in repository docs. |
| **Stage 2** (`senior_backend_developer`, `qa_testing_engineer`) | `"flash"` | `"branch"` | Isolate `.ts`/`.sql` mutations until `tsc --noEmit`, RLS audit, and tests pass 100%. |
