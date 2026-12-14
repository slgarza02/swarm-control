# X Prize Official Run — Controller & Target Summary

## Overview

- **Swarm Controller Repository:** `slgarza02/swarm-control` (branch `main` / `feat/scale-up-to-999-agents`, latest hardening commit `c56c45d`).
- **Official Target Repository:** `team-telnyx/pylon-account-priority-sync-xprize` (internal visibility inside `team-telnyx`, `all-telnyx` read access enabled; isolated copy of `team-telnyx/pylon-account-priority-sync` with upstream production deploy workflows removed prior to initial push).
- **Operator / Integrator Identity:** `slgarza02` (commits and PRs created by the trusted local integration pipeline with `feat(swarm): [<TASK_ID>] <title>`, `Closes #<issue>`, and `Swarm-*` trailers; workers inside Modal sandboxes never hold GitHub credentials or push directly).

## Controller Scale & Reliability Hardening (`2026-12-14`)

1. **Bounded Cohort Scale (1–999 Agents):**
   - `MAX_TASKS = 999`, `MAX_BUDGET_USD = 1800`, gateway concurrency up to `999` (`cpu=1.0`, `memory=1024`, `@modal.concurrent(max_inputs=min(1000, max(120, MAX_UPSTREAM_REQUESTS + 20)))`), `asyncio.Semaphore(32)` for run token issuance, and full-cohort barrier support (`--synchronized`).
2. **Gateway Settlement & Pacing:**
   - Added recursive `usage_cost_with_reason()` validation (`_validate_usage_details`) accepting nested OpenAI Responses usage dictionaries (`cache_write_tokens_details` inside `input_tokens_details`), converting probe settlement from retained worst-case holds (`$0.43`) to exact actual usage (`$0.054677`, `retained_usd: 0.0`).
   - Added shared `httpx.AsyncClient` lifecycle, `stop:<run_id>` hot-path stop checks, `5s` rate-limit persistence throttling, and explicit paired TPM/RPM gateway pacing (`920,000 TPM` / `4,500 RPM` on the official target gateway `https://sergiolozano--pylon-sync-xprize-gateway-gateway.us-east.modal.run`).
3. **Hermetic Security & Bundle Transport:**
   - Target repository uses `source_transport = "bundle"` (single frozen Git v2 bundle per run uploaded to Modal sandboxes with zero GitHub tokens).
   - Gateway secret `pylon-sync-xprize-openai` isolates `CODEX_API_KEY` from worker containers (`model = "gpt-6.1-sol"`).

## Target Backlog & Execution Results (`2026-12-14` UTC)

- **Backlog:** 120 disjoint NOC tasks (`N001`–`N120`) across six domain subpackages (`normalization`, `validators`, `policies`, `diagnostics`, `reporting`, `analytics`), each backed by GitHub Issues `#2`–`#121`, disjoint source/test `ownership`, and frozen `acceptance_checks` plus CI (`pytest -q` and `compileall -q src tests` on Python 3.12).
- **Verified execution stages:**
  1. `probe-f79937d9faee4c60` passed (`probe_passed`, `committed_usd: $0.054677`, `retained_usd: $0.0`).
  2. Pre-wave batches: `batch-d23e8d508b7f` (`N001`–`N005`, `18:19:13Z` UTC, `live_process_peak: 5`, `$2.342957` committed) and `batch-8d8a447748b6` (`N119`–`N120`, `18:24:33Z` UTC, `live_process_peak: 2`, `N119` validated, `$1.030295` committed). Task specs tightened in PR `#124` (`8864df1`).
  3. **Official 110-agent simultaneous wave (`batch-5c68a080224a`, `2026-12-14T18:35:36Z`–`19:06:21Z` UTC):** `live_process_peak: 110`, `sessions_after_first_command_peak: 110`, `session_overlap_at_or_above_100_seconds: 1450.40s`, `all_sandboxes_terminated: true`; **78** clean patches passed both `check_exit: 0` & `acceptance_exit: 0`; `$23.623587` committed + `$1.344465` retained.
  4. **36-agent completion wave (`batch-1f96760601a7`, `2026-12-14T19:08:58Z`–`19:28:53Z` UTC):** `live_process_peak: 36`, `sessions_after_first_command_peak: 36`, **`36 / 36 validated (100%)`**, `all_sandboxes_terminated: true`; `$17.923225` committed + `$0.459327` retained.
  5. **Green PR merges (`2026-12-14T19:40:09Z`–`19:56:44Z` UTC):** **`120 / 120` green PRs (`#125`–`#244`)** squash-merged into `main` (`af9da80`). Combined `main` suite: **`8,839 passed in 31.71s`**, GitHub Actions `Checks` (`49378707123`) **`success`**. Total OpenAI gateway spend: **`$46.778533` USD**.
