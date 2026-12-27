# Agentic Ecosystem 🤖
> **A Production-Grade Multi-Agent Framework for Spec-Driven Development (SDD), Deterministic Test Harnesses, and Multi-Disciplinary Autonomous Engineering (Android, Backend, Web).**

[![CI Verification](https://github.com/joshluq/agentic-ecosystem/actions/workflows/agentic-verification.yml/badge.svg)](https://github.com/joshluq/agentic-ecosystem/actions)
[![Python Version](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![Antigravity](https://img.shields.io/badge/Antigravity-Plugins%201.1.0%20%7C%20Swarm-blueviolet.svg)](AGENTS.md)
[![Architecture](https://img.shields.io/badge/Architecture-SDD%20%2B%20MVI%20%2B%20Supabase%20%2B%20Astro-orange.svg)](AGENTS.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 🌟 Executive Overview

The **Agentic Ecosystem** transforms AI-assisted software engineering across **Android**, **Backend (Supabase/Deno)**, and **Web (Astro/Tailwind)** from stochastic chat into a **deterministic, verifiable engineering pipeline**.

By combining **OpenSpec Living Specifications**, **Draft-07 JSON Schema handoffs**, **Antigravity lifecycle hooks & `run_workflow` / `/swarm` orchestration**, and **role-based FinOps model routing** (`core/models.yaml`), it enforces strict quality, security, and traceability gates from ticket refinement to release.

```
       ┌────────────────────────────────────────────────────────┐
       │                THE TRIAD OF RIGOR                      │
       ├────────────────────────────────────────────────────────┤
       │  1. SDD (Spec-Driven Development)                      │
       │     OpenSpec + Draft-07 Schemas & Markdown Contracts   │
       │                                                        │
       │  2. Deterministic Harness & Lifecycle Hooks            │
       │     PreToolUse Draft-07/Secret Guard + SessionStart    │
       │                                                        │
       │  3. Autonomous Subagents & Hybrid Orchestration        │
       │     14 Least-Privilege Agents + run_workflow + /swarm  │
       └────────────────────────────────────────────────────────┘
```

---

## 🏛️ Architecture: 2-Stage HITL SDD + Harness + Hybrid Orchestration

```mermaid
sequenceDiagram
    autonumber
    actor User as Engineer
    participant PO as 👔 Product Owner (Gemini Neon)
    participant Arch as 🏛️ Architect (Gemini Carbon)
    participant Dev as 💻 Senior Dev (Gemini Helium / Orchestrator)
    participant Sec as 🛡️ Security Reviewer (Gemini Neon)
    participant QA as 🧪 QA Engineer (Gemini Helium)
    participant Harness as 🛡️ Harness (PreToolUse + verify_ecosystem)

    User->>PO: Stage 1: "Refina <TICKET>" (run_workflow sdd_stage1_plan)
    PO->>Harness: Validate po_to_architect_<id>.json (Draft-07)
    Harness-->>Arch: File Handle Dispatch (Clean Slate)
    Arch->>Harness: Validate architect_to_dev_<id>.json (Draft-07)
    Harness-->>User: 🛑 HITL Gate + HITL-REVIEW.html (Awaiting "Aprobado")

    User->>Dev: Stage 2: "Aprobado" (run_workflow single-platform OR /swarm cross-platform)
    Note over Dev: Context7 live docs lookup -> Code + Unit Tests
    Dev->>Sec: Audit git diff (OWASP, Secrets, RLS, Ghost Code)
    Sec-->>QA: Security PASS + dev_to_qa_<id>.json
    QA->>QA: Verify 100% AC-xx + Chrome DevTools (Web) / Gradle (Android)
    QA->>Harness: Validate qa_verdict_<id>.json + OpenSpec Archive + GitHub PR
    Harness-->>User: 🎉 VERDICT: PASS (Ready to Merge)
```

### 1. Spec-Driven Development (SDD) & Clean-Slate Handoffs
- **6 Draft-07 Schemas** in [`core/schemas/`](core/schemas/) (`po_to_architect`, `architect_to_dev`, `dev_to_qa` with `security_review` & `swarm_metadata`, `dev_to_architect_escalation`, `qa_verdict`, `deployment`).
- **Cache-Stable File Handles**: `run_workflow` scripts pass validated disk artifact paths (`handoffs/*.json`) rather than inlining large JSON blobs into downstream prompts.

### 2. Deterministic Harness & Lifecycle Hooks (`.agents/hooks.json`)
- **`SessionStart` (`scripts/hooks/session_start_hook.py`)**: Audits context budget (`<24KB` rule cap), platform purity, and schema validity on session startup.
- **`PreToolUse` (`scripts/hooks/pre_tool_hook.py`)**: Intercepts `write_file` and `edit_file` (including `Edits[]` batch edits) to enforce Draft-07 schema compliance on `handoffs/*.json` and block accidental hardcoded secrets before hitting disk.

### 3. Model Routing & FinOps (`core/models.yaml` v3.1.0)
- **Stage 1 Planners**: `product_owner` (`Gemini Neon (Medium)`), `solutions_architect` & platform `*-architect` (`Gemini Carbon (High)`), omitting `run_command` for least-privilege.
- **Stage 2 Executors & Verifiers**: `senior_developer` & `qa_testing_engineer` (`Gemini Helium (High)` / `Orchestrator (Neon)`), `security_code_reviewer` (`Gemini Neon (High)`), and high-fan-out `workers` (`Gemini Helium (Low)`).

---

## ⚡ Core Capabilities, Subagents & Workflows

- **14 Declarative Subagents** (`.agents/agents/*.md` and `packs/*/agents/*.md`):
  - Universal: `product-owner`, `solutions-architect`, `security-code-reviewer`, `ecosystem-optimizer`.
  - Android: `mobile-architect`, `senior-android-developer`, `android-qa-engineer`.
  - Backend: `backend-architect`, `senior-backend-developer`, `backend-qa-engineer`, `supabase-devops-specialist`.
  - Web: `web-architect`, `senior-web-developer`, `web-qa-engineer`.
- **Dynamic `run_workflow` Pipelines (`scripts/workflows/`)**:
  - `sdd_stage1_plan.py`: Deterministic PO → Architect Stage 1 pipeline with Draft-07 `finish` enforcement.
  - `sdd_stage2_build_qa.py`: Single-platform Stage 2 Dev → QA remediation loop (`<= 3` cycles).
  - `parallel_skill_audit.py`: Concurrent `flash_lite` skill & progressive-disclosure auditor.
  - `scheduled_ecosystem_audit.py`: Periodic health & rule-cap audit for Antigravity `schedule`.
- **Native `/swarm` + Blast Radius Auto-Routing**:
  - `python scripts/workflow.py blast-radius <CHANGE_ID>` detects impacted platforms and recommends `run_workflow` (single-platform, `workspace:"branch"`) or `/swarm` (cross-platform, `workspace:"share"`).
- **Interactive HITL Card**:
  - `python scripts/workflow.py hitl-card <CHANGE_ID>` generates `openspec/changes/<ID>/HITL-REVIEW.html` for Stage 1 review.

---

## 📂 Repository Directory Layout

```
agentic-ecosystem/
├── .agents/                               # Active Antigravity agents, skills, and hooks.json
├── core/                                  # Core schemas, models.yaml (v3.1.0), contracts, templates
├── packs/                                 # Discipline packs: android/, backend/, web/
├── openspec/                              # Living specs (specs/), active changes/, archive/
├── schemas/                               # Mirror of Draft-07 JSON schemas
├── scripts/
│   ├── hooks/                             # session_start_hook.py & pre_tool_hook.py
│   ├── workflows/                         # run_workflow Python pipelines
│   ├── workflow.py                        # Unified SDD CLI (plan, approve, build, verify, audit, hitl-card, blast-radius)
│   ├── build_plugins.py                   # Packages core/ & packs/ as Agent Plugins 1.1.0
│   ├── install_to_project.py              # Hub-and-Spoke deployer for satellite repos
│   ├── schema_validator.py                # Draft-07 validation engine
│   └── verify_ecosystem.py                # Master verification runner
├── docs/adr/                              # Global Architecture Decision Records (incl. ADR-SOL-ANTIGRAVITY-2026-12.md)
├── tests/                                 # Unittest suite, empirical stress suites, and FEAT-001 walkthrough
├── AGENTS.md                              # Multi-Agent Operating Charter (<24KB)
└── README.md
```

---

## 🚀 Quickstart & Verification

### Prerequisites
- Python 3.10 or higher
- `pip install jsonschema pyyaml`

### 1. Run the Full Ecosystem Verification Harness
```bash
python scripts/verify_ecosystem.py
python scripts/workflow.py audit
```
Verifies all 58 unit tests, empirical Draft-07 stress suites, context budget (`<24KB`), platform purity, and the end-to-end walkthrough pipeline (`FEAT-001`).

### 2. Package as Antigravity Agent Plugins 1.1.0
```bash
python scripts/build_plugins.py
# Or build and install globally into ~/.gemini/config/plugins/:
python scripts/build_plugins.py --install
```
Generates 4 self-contained plugin bundles (`ecosystem-core`, `ecosystem-pack-android`, `ecosystem-pack-backend`, `ecosystem-pack-web`) under `dist/plugins/`.

### 3. Deploy / Sync Satellite Spoke Projects
```bash
python scripts/install_to_project.py --target ../KmSafe --profile android
python scripts/install_to_project.py --target ../kilomenos --profile backend
python scripts/install_to_project.py --target ../kilomenos-static --profile web
```

---

## 🛡️ Escalation & Circuit Breaker Protocol

Agents never guess past a blocker: they emit a typed escalation (`core/schemas/dev_to_architect_escalation.schema.json`) and the harness routes it deterministically per the Precedence Hierarchy (`Product Owner` → `Software Architect` → `Senior Developer`). See [AGENTS.md](AGENTS.md) for normative rules.

---

## 📄 License
This project is open-source under the [MIT License](LICENSE).
