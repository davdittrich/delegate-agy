# AGY (Google Antigravity CLI) — Provider Configuration

## Provider Identity

- **Name**: Google Antigravity CLI
- **Command**: `agy`
- **Binary**: `~/.local/bin/agy`
- **Version**: requires `agy >= 1.5.x` (Go CLI; verified live on `agy 1.5.19`)
- **Config dir**: `~/.gemini/antigravity-cli/` (global config + `~/.gemini/config/mcp_config.json` for MCP)
- **MCP config**: `~/.gemini/config/mcp_config.json` (with legacy fallbacks `~/.gemini/antigravity-cli/mcp_config.json`, `~/.gemini/antigravity/mcp_config.json`; `"disabled": true` entries are skipped)

## Authentication

Authentication is handled by the Antigravity CLI itself. Run `agy` interactively once to complete OAuth flow. Credentials are stored under `~/.gemini/`.

## CLI Interface (for automation)

```bash
# Non-interactive bridge invocation (preferred from Claude via Bash)
agy-bridge --type code --add-dir ./src --digest -- "prompt text"

# Reasoning tier + structured JSON Schema output
agy-bridge --type review --effort medium --json-schema '{"type":"object"}' -- "prompt text"

# Underlying agy non-interactive flags used by the bridge
agy --print "<pointer>" --model "model-id" --sandbox --add-dir "<workdir>"
```

`agy-bridge` and the `gemini` shim do NOT pass your prompt as `--print` text or via stdin: they embed it into a per-run `0600` `GEMINI.md` (`--- TASK:` section) loaded by `agy` from `--add-dir`, passing only a static `--print` pointer so large or sensitive prompts stay off `argv` and `ps`.

## Models (Gemini 4, verified against agy 1.5.19)

| Model | Tiers / Variants | Best For | Fallback |
|-------|------------------|----------|----------|
| Gemini 4 Hydrogen | `low`, `medium`, `high`, `xhigh` | Fast search, triage, high-volume tasks | `gemini-*-flash-high` |
| Gemini 4 Neon | `low`, `medium`, `high`, `xhigh` | Primary coding, deep analysis, implementation | `carbon` -> `pro` -> `hydrogen` |
| Gemini 4 Carbon | `low`, `medium`, `high` | Skeptical code review, synthesis | `neon` -> `pro` -> `hydrogen` |
| Orchestrator | `gemini-pro-orchestrator-neon`, `gemini-pro-orchestrator` | Multi-pass orchestration (no `--effort`) | — |

Note: `Gemini 3.8 Flash`, `Gemini 4 Argon`, and legacy `GPT-OSS-120b` retire on November 30, 2026; `config/model-map.json` resolves legacy and `argon` aliases dynamically to active Gemini 4 classes.

## Strengths

1. **Web Search with Citations** — Native `search_web` tool with URL sources
2. **Extended Context + Direct Reads** — Gemini 4 reads granted `--add-dir` paths directly under `--sandbox`
3. **MCP Integration** — When active `lean-ctx` is detected in global MCP config (`disabled` != `true`), MCP-enabled modes (`code`, `review`, `analysis`, `implement`) receive read-only `ctx_read`/`ctx_search` preference hints
4. **Structured Output + Effort Control** — `--json-schema` forces `--output-format json` on `agy` and unwraps `structured_output`; `--effort` selects reasoning depth or forwards when supported
5. **File Operations** — File writes are restricted to `--type implement` (or `gemini --yolo`) using `write_file`, `edit_file`, `create_file`, and `replace_file_content` within `--add-dir` paths

## Enforcement model

`agy` tool policies operate at two layers:

- **Prompt-advisory (`GEMINI.md`)**: `PERMITTED` and `FORBIDDEN` lists (plus allowlist catch-alls in `search` and shim modes) instruct `agy` to refuse shell execution (`run_command`, `run_shell_command`), `edit_file`/`create_file` on read-only modes, delegation tools (`start_subagent`, `invoke_subagent`, `swarm`, `run_workflow`, `schedule`), and non-read MCP tools (`ctx_shell`, `ctx_execute`, `ctx_patch`, `ctx_edit`, `ctx_call`, non-read `call_mcp_tool`, `mcp__*`). Only read-only `ctx_read`/`ctx_search` are permitted on `code`/`review`/`analysis`/`implement`.
- **API-level filesystem floor (`--sandbox`)**: `--sandbox` confines every file read/write to `--add-dir` granted directories. The bridge always passes `--sandbox`; read-only shim modes pass `--sandbox --add-dir "$PWD"`; `shim-yolo` omits `--sandbox` (`--dangerously-skip-permissions`).

## Timeout and Execution Guidance

| Query Type | Recommended Timeout | Transport Note |
|------------|---------------------|----------------|
| Web search (`--type search`) | 300s (5 min) | Invoke via `Bash` |
| Code / analysis / review / implement | 600s (10 min) | Invoke via `Bash`; avoid foreground `ctx_shell` for >100s runs (~110s auto-detach) |

## Error Patterns

| Error | Cause | Fix |
|-------|-------|-----|
| Exit 2: `unknown --model ...` | Unrecognized ID, display name, or alias | Run `agy models` to list active IDs and display names |
| Exit 2: `--effort` conflict or Orchestrator error | Suffixed `--model` disagrees with `--effort`, or `--effort` used with Orchestrator | Omit `--effort`, match the tier suffix, or use an unsuffixed model/type auto-selection |
| Exit 2: `no gemini model` | Account lacks matching tier even after fallback | Check `agy models` or adjust `--effort`/`--model` |
| Exit 3: `empty_output` / `quota` / `auth` | `agy` exited 0 with empty stdout (e.g. `429` / `UNAUTHENTICATED`) | Inspect `error_class` / stderr; wait for quota reset or re-authenticate `agy` |
| Exit 124: timeout | Call exceeded `--timeout` bound | Raise `--timeout`, lower `--effort`, or narrow `--add-dir` |
| Exit 137: killed (signal 9) | External OOM or SIGKILL before timeout | Reduce workload size or system memory pressure |

## Integration Notes

- Global `agy` settings/auth live under `~/.gemini/`; MCP server config lives in `~/.gemini/config/mcp_config.json` (workspace `.agents/mcp_config.json` is project-local and never cached globally by `agy-bridge`).
- `agy_bridge.sh` suppresses healthy `agy models` progress spinner stderr once `^gemini-` IDs are parsed, while preserving degraded and failed stderr diagnostics.
