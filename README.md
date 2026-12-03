# ple-top2-harness — PLE Agent Harness

Top-2-targeted harness for Google – Agent Harness on Physical-Engineering's Last Exam (PLE).
Deadline (user target): 5 January 2027. Target is an aspiration, not a guarantee — the system is optimised for measured dev-set score and generalisation to the 56 hidden tasks.

## Base and improvements
Base: official `custom-openai` sample (the most complete reference harness: streaming, retries with backoff, context compaction, Claude prompt caching, MCP discovery with mcp_find/mcp_call, edit_file, deadline wrap-up).
Improvements over the base:
- Model upgraded from gpt-oss-120b to `google-cloud/claude-opus-5-5` (strongest reasoning / tool-calling model in the samples; used by pi-opus, hermes-opus and plan-verify).
- A much stronger engineering system prompt (see ARCHITECTURE.md): read-first, exact-deliverable extraction, plan in /tmp, early deliverable, compute-with-code, hard-constraint gate, constraint register, MCP-mandatory actions, independent verification, time budgeting.
- COMPACT_AT_TOKENS set explicitly for Claude's large context (150000).

## Files
- `submission.yaml` — entry declaration (validated by `kit validate`)
- `serve.py` — agent loop
- `taskbridge.py` — official WebSocket protocol implementation (unmodified)
- `requirements.txt` — pinned openai / websockets

## Local checks (requires Docker + uv + a Google Cloud project for the model proxy)
```bash
# in the competition repo clone:
uv run python -m kit validate ../my-harness        # no Docker needed — PASSED 2026-12-03
uv run python -m kit check ../my-harness           # needs Docker
uv run python eval/run.py ../my-harness            # needs Docker + Harbor + HF_TOKEN, writes artifacts/
```

## Status
See EXPERIMENTS.md for the experiment log and PROGRESS in the project folder.
