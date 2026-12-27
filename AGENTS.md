# AGENTS.md — Multi-Agent Lifecycle Role Definitions & Protocols

Index and state machine charter for the Agentic Ecosystem across platforms. Declarative subagents reside in `.agents/agents/*.md` and `packs/<pack>/agents/*.md`.

---

## 1. Primary Lifecycle Roles & Native Subagents

| Role Identifier | Native Subagent (`TypeName`) | Platform | Model Tier | Specification Reference |
|---|---|---|---|---|
| `product_owner` | `product-owner` | Universal | `"pro"` | [product-owner.md](.agents/agents/product-owner.md) |
| `solutions_architect` | `solutions-architect` | Universal | `"pro"` | [solutions-architect.md](.agents/agents/solutions-architect.md) |
| `security_code_reviewer` | `security-code-reviewer` | Universal | `"pro"` | [security-code-reviewer.md](.agents/agents/security-code-reviewer.md) |
| `ecosystem_optimizer` | `ecosystem-optimizer` | Universal | `"flash"` | [ecosystem-optimizer.md](.agents/agents/ecosystem-optimizer.md) |
| `software_architect` | `mobile-architect` | Android | `"pro"` | [software_architect.md](packs/android/roles/software_architect.md) |
| `senior_android_developer` | `senior-android-developer` | Android | `"flash"` | [senior_android_developer.md](packs/android/roles/senior_android_developer.md) |
| `qa_testing_engineer` | `android-qa-engineer` | Android | `"flash"` | [qa_testing_engineer.md](packs/android/roles/qa_testing_engineer.md) |
| `backend_architect` | `backend-architect` | Backend | `"pro"` | [backend_architect.md](packs/backend/roles/backend_architect.md) |
| `senior_backend_developer` | `senior-backend-developer` | Backend | `"flash"` | [senior-backend-developer.md](packs/backend/agents/senior-backend-developer.md) |
| `backend_qa_engineer` | `backend-qa-engineer` | Backend | `"flash"` | [backend-qa-engineer.md](packs/backend/agents/backend-qa-engineer.md) |
| `devops_deployment_specialist` | `supabase-devops-specialist` | Backend | `"flash"` | [supabase-devops-specialist.md](packs/backend/agents/supabase-devops-specialist.md) |
| `web_architect` | `web-architect` | Web | `"pro"` | [web_architect.md](packs/web/roles/web_architect.md) |
| `senior_web_developer` | `senior-web-developer` | Web | `"flash"` | [senior-web-developer.md](packs/web/agents/senior-web-developer.md) |
| `web_qa_engineer` | `web-qa-engineer` | Web | `"flash"` | [web-qa-engineer.md](packs/web/agents/web-qa-engineer.md) |

### 1.1 Product Owner (PO)
- **Role Identifier**: `product_owner` (`product-owner`)
- **Objective**: Translate business requirements into unambiguous PRDs and valid handoff payloads.
- **Key Responsibilities**:
  1. Author numbered Acceptance Criteria (AC-01, AC-02, ...) in strict **Given / When / Then** format.
  2. Define Functional Requirements (`FR-xx`), Business Rules (`BR-xx`), and Non-Functional Requirements (NFRs).
  3. Declare Out-of-Scope boundaries.
  4. Emit handoff payload conforming to `core/schemas/po_to_architect_handoff.schema.json`.
- **Negative Constraints**: NEVER write implementation code. NEVER dictate internal technical architecture or class names.

### 1.2 Solutions Architect (Macro-Architecture & Cross-Platform Integration)
- **Role Identifier**: `solutions_architect` (`solutions-architect`)
- **Objective**: Define cross-platform technical strategy, shared contracts, and end-to-end integration flows across Mobile, Backend, and Web.
- **Key Responsibilities**:
  1. Author Global System Architecture ADRs (`docs/adr/ADR-SOL-<id>.md`).
  2. Define immutable cross-platform communication contracts (`core/contracts/`).
  3. Ensure security boundaries (TLS, JWT lifetimes, API scopes).
- **Negative Constraints**: NEVER dictate internal framework syntax (Compose UI hoisting, Deno internal handler syntax).

### 1.3 Ecosystem Optimizer & AgentOps Specialist
- **Role Identifier**: `ecosystem_optimizer` (`ecosystem-optimizer`)
- **Objective**: Maintain ecosystem health, 24KB rule caps, token budgets, domain purity, and schema integrity.
- **Key Responsibilities**:
  1. Audit context and byte budgets via `audit_context_budget.py` (`python scripts/workflow.py audit`).
  2. Enforce platform domain purity via `lint_platform_leakage.py`.
  3. Validate Draft-07 schemas and hub-spoke sync (`.agentic.lock`).
- **Negative Constraints**: NEVER introduce conversational prose that inflates prompt tokens. Keep platform rules strictly isolated.

---

## 2. Chatter Elimination Protocol

All agent transitions are governed by an **Artifact-Driven State Machine**:

```
 ┌────────────────┐
 │ User Request   │
 └───────┬────────┘
         │
         ▼
 ┌────────────────────────┐
 │ Product Owner          │
 └───────┬────────────────┘
         │ Hand-off: po_to_architect_<id>.json + PRD-<id>.md
         │ Gate: Draft-07 schema valid, ACs Given/When/Then
         ▼
 ┌────────────────────────┐
 │ Software Architect     │◄────────────────────────────────────────┐
 └───────┬────────────────┘                                         │
         │ Hand-off: architect_to_dev_<id>.json + ADR / COMP-SPEC   │
         │ Gate: Draft-07 schema valid, immutable state, UDF        │
         ▼                                                          │
 ┌────────────────────────┐                                         │
 │ Senior Developer       │                                         │
 └───────┬────────────────┴─────────────────────────────────────────┤
         │                                                          │
         │ (Code Compiles & Tests Pass)                             │ (Uncompilable / Defective Contract)
         │ Hand-off: dev_to_qa_<id>.json                            │ Escalation: dev_to_architect_escalation_<id>.json
         │ Gate: compilation_clean == true, unit tests 100%         │ Gate: Draft-07 schema valid, cycle <= 3
         ▼                                                          │
 ┌────────────────────────┐                                         │
 │ QA / Testing Engineer  │                                         │
 └───────┬────────────────┘                                         │
         │ Hand-off: qa_verdict_<id>.json + QA-REPORT-<id>.md       │
         │ Gate: 100% AC coverage verified, 0 test failures         │
         │                                                          │
         ├──────────────────────────────────────────┐               │
         │ (PASS)                                   │ (FAIL_REVISE) │
         ▼                                          ▼               │
 ┌────────────────────────┐             ┌────────────────────────┐  │
 │ Release Delivery       │             │ Automated Remediation  ├──┘ (Architectural Flaw)
 │ (Product Owner Signoff)│             │ Router                 │
 └────────────────────────┘             └───────────┬────────────┘
                                                    │
                   ┌────────────────────────────────┴────────────────┐
                   ▼                                                 ▼
       [Target: Senior Developer]                           [Target: Product Owner]
       Implementation Bugs                                  Ambiguous / Flawed Spec
```

### Protocol Rules:
1. **Schema Validation Before Dispatch**: No agent dispatches without passing Draft-07 schema validation against the contract (`PreToolUse` hook enforces compliance before disk write).
2. **Dual Artifacts**: Every transition requires a human-readable Markdown artifact and a machine-readable JSON payload.
3. **Physical File Verification**: All referenced artifact paths in JSON payloads must physically exist on disk with non-zero bytes.
4. **Zero Conversational Handshakes**: Transitions occur strictly through persisted disk payloads, never through chat questions.
5. **Non-Conversational Technical Escalation**: Downstream agents blocked by uncompilable contracts emit `dev_to_architect_escalation.schema.json` directly to the Architect.

---

## 3. Automated Remediation Routing (Failure State Machine)

On `FAIL_REVISE`, defects in `qa_verdict_handoff.json` are routed deterministically:

| Defect Classification | Root Cause Description | Target Role | Routing Action |
|---|---|---|---|
| **Implementation Bug** | Production code fails unit tests, throws runtime exception, fails state transition. | `Senior Android Developer` | Developer modifies implementation, verifies tests, re-submits `dev_to_qa`. |
| **Architectural / Contract Flaw** | Component interface cannot satisfy state flow, missing action, concurrency conflict. | `Software Architect` | Architect updates ADR/COMP-SPEC, re-issues `architect_to_dev`. |
| **Requirement Gap / Ambiguity** | Acceptance Criterion contradictory, impossible, or scenario missed in PRD. | `Product Owner` | PO updates PRD, re-issues `po_to_architect`. |

### Precedence Hierarchy:
```
Priority 1 (Highest): Product Owner       — Requirement Gaps, Contradictory ACs
      ↓
Priority 2:           Software Architect  — Contract Flaws, Incompatible Interfaces
      ↓
Priority 3 (Lowest):  Senior Developer    — Implementation Bugs, Logic Errors
```
Upstream defects are remediated first. Multi-role defects route to `"Remediation Router"`, which dispatches to highest priority first. Maximum remediation loop limit is 3 cycles.

---

## 4. Human-in-the-Loop (HITL) 2-Stage Lifecycle

```
[User: "Refina <KEY>"]  ──► Stage 1 (PO & Arch): Ingest Jira, formulate OpenSpec, HALT & AWAIT APPROVAL
[User: "Aprobado"]      ──► Stage 2 (Dev & QA): Implement code, 100% tests, archive spec, finalize Jira
```
- **Zero Ghost Code**: Never write unrequested code.
- **Zero Implementation Before Stage 1 Sign-Off**: No production code files created or modified during Stage 1.

---

## 5. Native Subagents, Gemini 4 Tiers & Dynamic Workflows (`run_workflow`)

### 5.1 Least-Privilege Subagent Enforcement
- **Stage 1 Subagents** (`product-owner`, `solutions-architect`, `mobile-architect`, `backend-architect`, `web-architect`) omit `run_command` in `.agents/agents/*.md`, enforcing *Zero Code Before Sign-Off* at the platform permission layer.
- **Stage 2 Subagents** (`senior-*-developer`, `*-qa-engineer`, `supabase-devops-specialist`) include `run_command` and `manage_task` for compilation and verification gates.

### 5.2 Semantic Model Tier Routing (`core/models.yaml`)
- **`Model: "pro"` (`Gemini Carbon (High)` / `Gemini Neon (Medium)`)**: `product-owner`, `solutions-architect`, and platform `*-architect` subagents.
- **`Model: "flash"` (`Gemini Helium (High)` / `Orchestrator (Neon)`)**: `senior-*-developer`, `*-qa-engineer`, and `supabase-devops-specialist`.
- **`Model: "flash_lite"` (`Gemini Helium (Low)`)**: High-fan-out parallel lint, skill, and compliance inspections.

### 5.3 Workspace Isolation & Executable `run_workflow` Pipelines
- **Stage 1 (`Workspace: "inherit"`)**: Execute `scripts/workflows/sdd_stage1_plan.py` via `run_workflow` to chain `product-owner` -> `*-architect` with native Draft-07 `finish` schema enforcement, then halt for human approval.
- **Stage 2 (`Workspace: "branch"`)**: Execute `scripts/workflows/sdd_stage2_build_qa.py` via `run_workflow` to isolate single-platform code changes in a branched workspace, verify via independent QA, and run bounded (`<= 3`) remediation cycles.
- **Parallel Audits**: Execute `scripts/workflows/parallel_skill_audit.py` via `run_workflow` to fan out concurrent `flash_lite` checks across repository modules.
- **Reactive Wakeup**: Never poll with shell `sleep` loops; Antigravity reactively resumes execution when subagents or background tasks finish.

### 5.4 Cross-Platform Stage 2 via Native `/swarm`
For approved Stage 2 features spanning **multiple platforms simultaneously** (e.g., Android + Backend + Web):
- **Coordinator & Shared Board**: Use `/swarm` with `swarm_pane` so workers collaborate over the shared message board (zero token burn while `waiting`).
- **Isolated Worktrees**: Spawn platform implementers (`android-dev`, `backend-dev`, `web-dev`) with `workspace:"share"` (or `"branch"`) and `Gemini Helium (High)` to prevent concurrent edit/build collisions.
- **Context Forking & Live Model Switching**: Use `fork` from the architect when a worker needs deep design context, and `swarm action:"model"` to switch models mid-flight on quota limits without losing conversation history.
- **Adversarial QA Gate**: Assign an independent `qa-verifier` on the board to validate `AC-xx` coverage and `qa_verdict_handoff.json` before merging branches.
