# ple-agent-harness

Agent harness for the [Physical-Engineering's Last Exam](https://ple-bench.com)
competition on Kaggle
([google-research/ple](https://github.com/google-research/ple)).

## Entry

- `model_api`: `google-cloud/gemini-4-neon` (Gemini 4 Neon, highest reasoning
  effort)
- Harness: [Antigravity CLI](https://antigravity.google) (`agy` 1.4.10) running
  headless, adapted from the official `agy-gemini` sample submission. The model
  reaches the task container only through MCP tools (`shell`, `read_file`,
  `write_file`, `edit_file` plus the task's own MCP servers), proxied over the
  competition WebSocket protocol by `taskbridge.py`.

## Layout

| File | Purpose |
|---|---|
| `submission.yaml` | Entry name, model, build and serve commands |
| `install.sh` | Downloads the pinned `agy` binary (SHA-512 verified) and creates the Python venv |
| `serve.py` | Per-task `agy` runner: settings, MCP wiring, stall/rate-limit resume |
| `task_mcp.py` | Stdio MCP server exposing task-container tools to `agy` |
| `taskbridge.py` | Serve-protocol WebSocket server and local task relay (shared with the official samples) |
| `artifacts/` | Dev-set outputs written by `eval/run.py` (excluded from the build bundle) |

## License

Apache-2.0. `taskbridge.py`, `serve.py`, `task_mcp.py`, and `install.sh` derive
from the Apache-2.0 licensed sample submissions in
[google-research/ple](https://github.com/google-research/ple).
