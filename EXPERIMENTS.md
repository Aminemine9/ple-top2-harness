# Experiments

| # | Date | Version | Change | Result |
|---|------|---------|--------|--------|
| 0 | 2026-12-03 | custom-openai (official) | Baseline as shipped, model gpt-oss-120b | kit validate equivalent; not run on dev set locally (no Docker/GCP/HF access on this VM) |
| 1 | 2026-12-03 | ple-top2-harness v1 | Model -> claude-opus-5-5; new engineering system prompt; explicit env | kit validate: PASS. Local mock-model WebSocket smoke: PASS (write_file via protocol, hello.txt created, done sent) |

Planned experiments (need Docker + GCP Vertex proxy + HF token):
E1 baseline custom-openai on dev set, E2 v1 on dev set, E3 Gemini 3.1 Pro / Gemini 4 Argon comparison on weakest tasks, E4 plan-verify 3-role wrapper if rubric tasks lag.
