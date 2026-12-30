# Autonomous Distributed Training Orchestrator

A read-only control plane that runs **around** distributed training workloads (`Miles`, `SGLang`, `TorchTitan`, `Megatron-LM`, `vLLM`) on **Nebius AI Cloud**. It provides 60-second telemetry with provenance on every value, anomaly and stop rules, cost tracking, a run lifecycle with gates, and a live Command Centre UI. It never launches, stops or changes training.

**Current program:** Muse Glimmer 1.5 (30B) LoRA RL as a native RLM in nano-rlm. Miles + SGLang share one Nebius H200 first, then the program scales. Rollouts run in Nebius Token Factory Sandboxes.

**Status (2026-12-29):** demo mode works end to end. Live integration is designed but not built. See [SYSTEM_DESIGN.md](./SYSTEM_DESIGN.md) §21 (what exists) and §22 (build plan); [BLOCKERS.md](./BLOCKERS.md) for what's waiting on others; [OBSERVABILITY_AGENTS.md](./OBSERVABILITY_AGENTS.md) for the fixed platform base (agents, callable actions, hash registry, the live monitor panel); and [TELEMETRY_TRACES.md](./TELEMETRY_TRACES.md) for every stream each run stores. Minimal Nebius infrastructure (two VMs, a bucket, the sidecar): [infra/nebius/](./infra/nebius/README.md).

## Documentation
- **[SYSTEM_DESIGN.md](./SYSTEM_DESIGN.md): the design being built (v0.3).** It covers requirements, the run lifecycle and roles, the experiment program, platform components, data contract, API, deployment, security, cost, scaling, testing, risks and decisions.
- **[BLOCKERS.md](./BLOCKERS.md):** external blockers and draft emails.
- [NEBIUS_SINGLE_H200_INTEGRATION.md](./NEBIUS_SINGLE_H200_INTEGRATION.md): short summary of the platform changes.
- [ORCHESTRATOR_ARCHITECTURE.md](./ORCHESTRATOR_ARCHITECTURE.md) and [CTO_DELEGATION_AND_ORCHESTRATION_v1.0.md](./CTO_DELEGATION_AND_ORCHESTRATION_v1.0.md): the multi-node vision (phase 3).
- [SMALL_TASKS_ORCHESTRATOR_GUIDE.md](./SMALL_TASKS_ORCHESTRATOR_GUIDE.md): the 70-task method (phase 3).
- [PLAN.md](./PLAN.md): archived 27B–70B plan; its carried-forward ideas are listed at its top.
- `runs/`: per-run records (run card, preflight, notes, review) and the program ledger (to be created).
- Generated Operational Memory & Markdown Reviews:
  - `reports/INCIDENT_HISTORY.md`
  - `reports/EXPERIMENT_REVIEW.md`
  - `reports/IMPROVEMENT_BACKLOG.md`
  - `reports/PLAYBOOK_IMPROVEMENTS.md`
  - `reports/BENCHMARK_ANALYSIS.md`
  - `reports/reviews/YYYY-MM-DD_HHMMSS_distributed_training_review.md`

## Quickstart & Commands

### 1. Environment Setup
Copy [.env.example](./.env.example) to `.env` if customizing ports, live read-only mode, or Gemini API keys:
```powershell
Copy-Item .env.example .env
```
- When `GEMINI_API_KEY` is set, Tier-1/2/3 agents call live Google Gemini models configured via aliases in [configs/orchestrator_config.yaml](./configs/orchestrator_config.yaml).
- When `GEMINI_API_KEY` is empty, agents run on the `DETERMINISTIC_SIMULATED_AGENT` engine with explicit provenance labels.

### 2. Start the Backend & Live Frontend Command Centre
```powershell
$env:ORCHESTRATOR_ENV_MODE="DEMO_MODE"
python -m orchestrator.app
```
Open **`http://127.0.0.1:8765`** in your browser. It opens directly into the live simulated experiment overview.

### 3. Reset or Rerun the Full 20-Stage Simulated Demonstration
- **From the UI**: Click **`Reset & Rerun Demo`** in the top-right header bar.
- **From the Terminal / REST API**:
  ```powershell
  Invoke-RestMethod -Method Post -Uri "http://127.0.0.1:8765/api/v1/demo/reset-and-run"
  ```
- **Offline CLI Execution (populates `data/demo_orchestrator.db` & `reports/*.md`)**:
  ```powershell
  python -c "from orchestrator.app import OrchestratorRuntime; print(OrchestratorRuntime().demo_runner.reset_and_execute_full_demo())"
  ```

### 4. Run Acceptance Test Suite
```powershell
python -m pytest -v
```
