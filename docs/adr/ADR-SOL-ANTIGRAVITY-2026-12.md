# ADR-SOL-ANTIGRAVITY-2026-12: Evolución del Ecosistema a Antigravity Dic 2026

- **Estado:** Propuesto (Plan de Adopción)
- **Fecha:** 2026-12-27
- **Ámbito:** Universal (`core/`, `packs/*`, `scripts/workflows/`, `.agents/`)

## 1. Contexto
El ecosistema se actualizó por última vez el 26/11/2026 (`c6a75a7`) sobre los tiers genéricos `pro` / `flash` / `flash_lite` y pipelines secuenciales `run_workflow`. Las actualizaciones de Antigravity de diciembre de 2026 introducen **Gemini Helium**, **Gemini Neon**, **Orchestrator**, el tablero nativo **`/swarm`**, **Agent Plugins 1.1.0** (con `hooks.json` y *plugin sync*), **`schedule`**, **`agy server`** y **Generative UI / MCP Apps**.

## 2. Decisiones Arquitectónicas

### D1. Enrutamiento de Modelos y FinOps (`core/models.yaml` v3.1.0)
* **Implementado:** Se mantiene `agy_model_tier` (`pro`, `flash`, `flash_lite`) por compatibilidad con `run_workflow` y `tests/test_scripts.py`, añadiendo `agy_native_model` y `orchestrator_pair`.
* **Mapeo:**
  * `product_owner` -> `Gemini Neon (Medium)`
  * `solutions_architect` / `software_architect` -> `Gemini Carbon (High)`
  * `senior_developer` -> `Gemini Helium (High)` (o `Orchestrator (Neon)` en sesiones interactivas)
  * `qa_testing_engineer` -> `Gemini Helium (High)`
  * `workers` (fan-out) -> `Gemini Helium (Low)`

### D2. Hibridación `run_workflow` (Stage 1) + `/swarm` (Stage 2 Cross-Platform)
* **Stage 1 (`sdd_stage1_plan.py`):** Se mantiene en `run_workflow` porque exige secuencia determinista (`product-owner` -> `*-architect`), *least-privilege* sin `run_command` y validación estricta Draft-07 en `finish`.
* **Stage 2 Multi-Plataforma (`/swarm`):** Para tickets que impactan simultáneamente Android, Backend y Web:
  * Usar `swarm action:"add"` con `workspace:"share"` (o `"branch"`) para `android-dev`, `backend-dev` y `web-dev` en paralelo.
  * Usar `fork:"<architect>"` cuando un worker requiera contexto profundo de diseño sin re-leer todo el repositorio.
  * Usar `swarm action:"model"` para conmutar en caliente si un worker alcanza cuota sin perder su historial.
  * Designar un `qa-verifier` adversarial que valide `AC-xx` antes de integrar las ramas.

### D3. Empaquetado Hub-Spoke como Agent Plugins 1.1.0
* **Objetivo:** Sustituir progresivamente la copia de archivos de `scripts/install_to_project.py` + `.agentic.lock` por plugins nativos (`plugin.json` + `hooks.json` + `skills/` + `agents/`):
  1. `agentic-core` (reglas universales, `product-owner`, `solutions-architect`, `hooks.json`).
  2. `agentic-pack-android`, `agentic-pack-backend`, `agentic-pack-web`.
* **Beneficio:** Versionado atómico, activación por proyecto y *plugin sync* automático con Remote Agents.

### D4. Observabilidad HITL y Auditoría Autónoma
* **HITL Visual:** Reemplazar la salida JSON plana de Stage 1 por un widget de **Generative UI** o **MCP App** en el *HTML Auxiliary Pane* con matriz `AC-xx`, diagrama Mermaid del ADR y estado de contratos.
* **Auditoría Programada (`schedule` + `agy server`):** Ejecutar `scripts/workflow.py audit` y `parallel_skill_audit.py` mediante `schedule` (`IsDaemon: true`) para detectar desviaciones del límite de `24KB` y *platform leakage* de forma continua.
