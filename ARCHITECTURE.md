# Architecture

serve.py (agent loop, from official custom-openai)
  -> WebSocket (taskbridge.py, official, unmodified) -> evaluator -> task container (exec / read_file / write_file / http to MCP)
  -> Model API (OpenAI-compatible) -> google-cloud/claude-opus-5-5 only

Flow per task:
1. Evaluator sends {type: task, instruction, workdir, limits, mcp_servers}
2. Harness builds system prompt (engineering protocol) + task, exposes bash/read_file/write_file/edit_file + MCP tools (direct if catalog small, else mcp_find/mcp_call)
3. Streaming model calls, retries on 429/5xx/timeout with backoff, no retry on 400 without change, context trimming then summarisation-compaction when prompt exceeds COMPACT_AT_TOKENS
4. Claude cache_control marks on system + newest message
5. Deadline management: wrap-up 180s before agent_timeout_sec, final text becomes done.final_message
6. Cancel handling via taskbridge: on cancel, latest final_message is sent as done

Engineering protocol in the system prompt (the competitive differentiator):
read-first -> extract exact deliverables + hard constraints + objective -> plan -> early complete deliverable -> compute with reproducible Python scripts + unit checks -> optimise only inside feasible region -> constraint register -> mandatory MCP system actions -> independent re-verification + cross-file consistency -> concise graded final summary.

Scoring awareness (from official rules): constraint/design tasks score s = 0.4*p + 0.6*G*O' per item, G=0 if any hard constraint fails. Hence hard constraints are treated as a gate before optimisation.
