# AGENTS.md — Android Lifecycle Agent Role Definitions & Protocols

Defines the specialized agent roles, Draft-07 handoff contracts, chatter elimination state machine, automated remediation routing, and HITL lifecycle for **Modern Android (`KmSafe`)** development (Kotlin, Jetpack Compose, Coroutines/Flow, Hilt, FoundationKit MVI).

> Code-level FoundationKit MVI (`ScreenViewModel`), UseCase, and Compose 4-Layer rules auto-activate on Kotlin files via `.agents/rules/foundationkit-compose.md`.

---

## 1. Primary Lifecycle Roles

| Role Identifier | Title | Core Mission | Primary Outputs | Handoff Contract |
|---|---|---|---|---|
| `product_owner` | Product Owner (PO) | Formulate Android PRDs, user stories, and numbered **Given / When / Then** ACs (`AC-01`..`AC-nn`). | `docs/prd/PRD-<id>.md` | `schemas/po_to_architect_handoff.schema.json` |
| `solutions_architect` | Solutions Architect | Define cross-platform integration ADRs, FCM push payloads, and REST/PostgREST DTO schemas. | `docs/adr/ADR-SOL-<id>.md`, `openspec/specs/contracts/*.json` | Cross-platform contract |
| `software_architect` | Mobile Software Architect | Design Clean Architecture boundaries, `@Immutable` MVI contracts (`UiState`, `UiEvent`, `UiEffect`), and UseCase interfaces. | `docs/adr/ADR-<id>.md`, `docs/specs/COMP-SPEC-<id>.md` | `schemas/architect_to_dev_handoff.schema.json` |
| `senior_android_developer` | Senior Android Developer | Implement Kotlin/Compose routes, `ScreenViewModel`s, Hilt bindings, and MockK/Turbine unit tests. | Module `.kt` sources, `*Test.kt` | `schemas/dev_to_qa_handoff.schema.json` |
| `qa_testing_engineer` | Android QA / Testing Engineer | Verify 100% `AC-xx` coverage via JUnit, Turbine, Compose semantics tests, and `:app:assembleDevDebug`. | `docs/qa/QA-REPORT-<id>.md` | `schemas/qa_verdict_handoff.schema.json` |

### Role 1: Product Owner (`product_owner`) — Android Constraints
- Define Android NFRs: `minSdk >= 24`, `targetSdk >= 34`, offline resilience, frame budget (`<= 16ms` / 60fps), and TalkBack + `48x48dp` touch targets.
- **Prohibitions**: NEVER write Kotlin, XML, or Gradle code; NEVER dictate package hierarchies, class names, or library choices (Room vs. DataStore).

### Role 2: Solutions Architect (`solutions_architect`)
- Map end-to-end mobile/cloud flows (e.g., Supabase subscription state change -> Edge Function -> FCM HTTP v1 push -> Android background sync) and enforce TLS/JWT lifetimes.
- **Prohibitions**: NEVER dictate internal Jetpack Compose state hoisting or Deno handler implementation details.

### Role 3: Mobile Software Architect (`software_architect` / `android_architect`)
- Define `@Immutable` UI state classes, `sealed interface` events/effects, stateless Composable signatures (`modifier: Modifier = Modifier`), `UseCase` / `FlowUseCase` contracts, and module boundaries (`:feature:<name>`, `:core:ui`, `:core:domain`, `:core:infrastructure`).
- **Prohibitions**: NEVER expose `var` properties or `MutableStateFlow` across boundaries; NEVER write full implementation bodies; NEVER let UI bypass `:core:domain`.

### Role 4: Senior Android Developer (`senior_android_developer`)
- Implement `FeatureRoute.kt` coordinators and stateless `FeatureScreen.kt` composables using `CanvasKitTheme` tokens, inject `CoroutineDispatcher` for testability, bind UseCases in `UseCaseModule.kt`, and author MockK + Turbine tests.
- **Android Pre-QA Gate**: `compilation_clean: true`, `ktlint_clean: true`, `detekt_clean: true`, `unit_tests_run > 0`, `unit_tests_failed == 0`.
- **Prohibitions**: NEVER mutate architectural contract signatures unilaterally (emit `dev_to_architect_escalation_<id>.json` instead); NEVER run blocking I/O on `Dispatchers.Main` or hardcode dispatchers.

### Role 5: Android QA / Testing Engineer (`qa_testing_engineer`)
- Build a 1-to-1 `AC-xx` traceability matrix backed by Turbine StateFlow tests, `ComposeContentTestRule` semantics assertions (`assertIsDisplayed`, `assertContentDescriptionEquals`), `android layout` checks, and full APK verification (`./gradlew :app:assembleDevDebug`).
- **Prohibitions**: NEVER modify production `.kt` files to make tests pass; NEVER issue `PASS` if `:app:assembleDevDebug` fails or any `AC-xx` is unverified.

---

## 2. Chatter Elimination Protocol (Artifact State Machine)

```
 [User Request] ──► [Product Owner] ──(PRD + po_to_architect JSON)──► [Mobile Architect]
                                                                            │  ▲
                            ┌────(ADR + COMP-SPEC + architect_to_dev JSON)──┘  │ (dev_to_architect_escalation JSON, cycle <= 3)
                            ▼                                                  │
                  [Senior Android Dev] ────────────────────────────────────────┘
                            │ (Code + Tests + dev_to_qa JSON: compile/ktlint/tests 100%)
                            ▼
                 [Android QA Engineer] ──(qa_verdict JSON + QA-REPORT)──┬──► PASS ──► [PO Release Signoff]
                                                                        └──► FAIL_REVISE ──► [Remediation Router]
```

| Protocol Rule | Enforcement Requirement |
|---|---|
| **Schema Validation First** | Validate every JSON payload against `schemas/*.schema.json` (Draft-07) prior to handoff; `PreToolUse` hook blocks invalid writes. |
| **Dual Disk Artifacts** | Pair every Markdown deliverable (`PRD`, `ADR`, `COMP-SPEC`, `QA-REPORT`, `ESCALATION`) with its non-zero-byte JSON handoff on disk. |
| **Zero Chat Handshakes** | Never ask conversational status questions between roles; state transitions occur strictly via persisted artifacts. |
| **Typed Contract Escalation** | On uncompilable or defective specs, emit `docs/escalations/ESCALATION-<id>.md` + `handoffs/dev_to_architect_escalation_<id>.json` (`blocks_implementation: true`, `remediation_cycle <= 3`). |

---

## 3. Automated Remediation & Escalation Routing

### 3.1 Pre-QA Technical Contract Escalation (`Developer -> Architect`)

| Escalation Category | Android Trigger Condition | Resolution Action |
|---|---|---|
| `UNCOMPILABLE_INTERFACE` | `kotlinc` error on contract generics, platform types, or signatures. | Architect revises `COMP-SPEC` and re-issues `architect_to_dev`. |
| `DEPENDENCY_UNSATISFIED` | Missing Gradle coordinate or version conflict in module build. | Architect updates `dependencies` in `architect_to_dev` and `ADR`. |
| `UDF_CONTRACT_VIOLATION` | Contract exposes mutable collections or forces direct UI state mutation. | Architect refactors contract to strict `@Immutable` MVI / UDF. |
| `CONCURRENCY_MODEL_CONFLICT` | Contract blocks Main thread or omits `CoroutineDispatcher` injection. | Architect adds dispatcher/scope seams to component contract. |
| `SPECIFICATION_DEFICIT` | PRD `AC-xx` requires a `UiEvent` or `UiState` field missing from `COMP-SPEC`. | Architect adds missing state/event members and re-issues handoff. |

### 3.2 QA `FAIL_REVISE` Precedence Hierarchy (Max 3 Cycles -> `ESCALATION_HALT`)

| Priority | Target Role | Defect Classification | Routing Rule |
| :---: |---|---|---|
| **1 (Highest)** | `Product Owner` | Contradictory `AC-xx`, Android-impossible UX, or missing PRD scenario. | Remediate upstream first; PO updates PRD and re-issues `po_to_architect`. |
| **2** | `Software Architect` | MVI contract flaw, missing sealed action, DI/module boundary violation. | Architect updates `ADR`/`COMP-SPEC` and re-issues `architect_to_dev`. |
| **3 (Lowest)** | `Senior Android Developer` | Runtime crash, failed Turbine/Compose test, recomposition or lint defect. | Developer fixes `.kt` code, re-runs sanity check, and re-submits `dev_to_qa`. |

- **Multi-Role Defects**: QA sets `recipient.role = "Remediation Router"` (`agent_id: "router"`); highest-priority role executes first while preserving downstream issues. On `PASS`, `recipient.role = "Product Owner"`.
- **Defect Ticket Fields**: `issue_id`, `severity` (`BLOCKER`|`CRITICAL`|`MAJOR`|`MINOR`), `target_role_for_remediation`, `upstream_artifact_ref`, `reproduction_steps`, `expected`, `actual`.

---

## 4. Human-in-the-Loop (HITL) 2-Stage Ticket Lifecycle

| Stage | User Trigger | Mandatory Actions & Gates |
|---|---|---|
| **Stage 1: Refinement (Zero Code)** | `"Refina <KEY>"` / `"Analiza <KEY>"` | 1. Run `python scripts/workflow.py plan <KEY>` (fetches Jira, scaffolds `openspec/changes/<KEY>/`, validates `po_to_architect` & `architect_to_dev`, posts refinement to Jira `"In Review"`).<br/>2. **MANDATORY HALT**: Present summary and STOP. Zero `.kt` or `.kts` files created or modified. |
| **Stage 2: Build & Verify** | `"Aprobado"` / `"Implementa <KEY>"` | 1. Run `python scripts/workflow.py build <KEY>` (transitions Jira to `"En curso"`).<br/>2. Implement Kotlin/Compose code + MockK/Turbine/UI tests and verify `./gradlew :app:assembleDevDebug`.<br/>3. Run `python scripts/workflow.py verify <KEY> --verdict PASS` (generates `QA-REPORT`, archives OpenSpec, transitions Jira to `"Listo"`). |

---

## 5. Subagent Model & Workspace Routing

| Stage & Roles | Model Tier | Workspace Mode | Execution Strategy |
|---|---|---|---|
| **Stage 1** (`product_owner`, `software_architect`) | `"pro"` | `"inherit"` | Author specs and handoffs directly in repository docs. |
| **Stage 2** (`senior_android_developer`, `qa_testing_engineer`) | `"flash"` | `"branch"` | Isolate `.kt` mutations until `:app:assembleDevDebug` and unit/UI tests pass 100%. |
