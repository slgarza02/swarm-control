# X Prize Official Run — Controller & Target Summary

## Overview

- **Swarm Controller Repository:** `slgarza02/swarm-control` (branch `main` / `feat/scale-up-to-999-agents`, latest hardening commit `672312a`).
- **Official Target Repository:** `team-telnyx/pylon-account-priority-sync-xprize` (internal visibility inside `team-telnyx`, `all-telnyx` read access enabled; isolated copy of `team-telnyx/pylon-account-priority-sync` with upstream production deploy workflows removed prior to initial push).
- **Operator / Integrator Identity:** `slgarza02` (commits and PRs created by the trusted local controller integration pipeline with `[<TASK_ID>] <title>` and `Closes #<issue>`; workers inside Modal sandboxes never hold GitHub credentials or push directly).

## Controller Scale & Reliability Hardening (`2026-12-14`)

1. **Bounded Cohort Scale (1–999 Agents):**
   - `MAX_TASKS = 999`, `MAX_BUDGET_USD = 1800`, gateway concurrency up to `999` (`cpu=1.0`, `memory=1024`, `@modal.concurrent(max_inputs=min(1000, max(120, MAX_UPSTREAM_REQUESTS + 20)))`), `asyncio.Semaphore(32)` for run token issuance, and full-cohort barrier support (`--synchronized`).
2. **Gateway Settlement & Pacing:**
   - Added recursive `usage_cost_with_reason()` validation (`_validate_usage_details`) accepting nested OpenAI Responses usage dictionaries (`cache_write_tokens_details` inside `input_tokens_details`), converting probe settlement from retained worst-case holds (`$0.43`) to exact actual usage (`$0.054677`, `retained_usd: 0.0`).
   - Added shared `httpx.AsyncClient` lifecycle, `stop:<run_id>` hot-path stop checks, `5s` rate-limit persistence throttling, and explicit paired TPM/RPM gateway pacing (`850,000 TPM` / `4,000 RPM` on the official target gateway `https://sergiolozano--pylon-sync-xprize-gateway-gateway.us-east.modal.run`).
3. **Hermetic Security & Bundle Transport:**
   - Target repository uses `source_transport = "bundle"` (single frozen Git v2 bundle per run uploaded to Modal sandboxes with zero GitHub tokens).
   - Gateway secret `pylon-sync-xprize-openai` isolates `CODEX_API_KEY` from worker containers (`model = "gpt-6.1-sol"`).

## Target Backlog & Execution Plan

- **Backlog:** 120 disjoint NOC tasks (`N001`–`N120`) across six domain subpackages (`normalization`, `validators`, `policies`, `diagnostics`, `reporting`, `analytics`), each backed by an open GitHub issue, disjoint source/test `ownership`, and frozen `acceptance_checks` plus CI (`pytest -q` and `compileall -q src tests` on Python 3.12).
- **Execution stages:**
  1. `probe` verification (`probe-f79937d9faee4c60` passed: `probe_passed`, `committed_usd: 0.054677`, `retained_usd: 0.0`).
  2. 5-agent synchronized validation batch (`N001`–`N005`) before full-cohort spend.
  3. 115-agent synchronized official wave (`N006`–`N120`) behind `Barrier(115)` on Modal Starter (`gateway_concurrency = 120`).
  4. Review-gated PR publication and CI-green merge into `main`.
