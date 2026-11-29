# Prompting Gemini 4 through agy-bridge

`agy-bridge` drives `agy` in headless `--print` mode (`0600` per-run `GEMINI.md` with a `--- TASK:` block, off `argv`/`ps`). `agy` runs one-shot and cannot ask clarifying questions, so put every constraint in the prompt.

## Core Prompting Principles

1. **Pointer-first via `--add-dir`:** Pass `--add-dir <narrow-dir>` and tell `agy` which paths to inspect (`read_file`, `grep_search`, or `ctx_read`/`ctx_search`). Use stdin only for small prompts, diffs (`git diff | ...`), or files you must keep unexposed.
2. **Literal target behavior:** State exact deliverables and acceptance checks ("return line-numbered bugs with proposed fixes") instead of open-ended prompts ("check this").
3. **Structured material first, ask after:** When piping diffs or excerpts, place content first and anchor the instruction immediately below ("Based on the diff above, ...").
4. **Negative constraints last:** Place "Do NOT ..." exclusions at the end of the prompt. `--digest` appends its output contract at the very end for the same reason.
5. **Single markup structure:** Use clean Markdown headings or bullet lists; avoid mixing XML and Markdown tags.

## Speed and Token Levers

- **`--effort low|medium|high|xhigh|max`**: Use `low` or `medium` for triage/scans and search lookups; reserve `high` (default) or `xhigh` (Neon/Hydrogen) for hard architecture critique or deep debugging.
- **`--digest`**: Appends a strict contract asking for findings and `file:line` references without echoing file contents or narration.
- **`--json-schema JSON|PATH`**: Forces `--output-format json` on `agy` and unwraps `structured_output` directly so downstream scripts need zero regex parsing.
- **Orchestrator (`--model orchestrator`)**: Combines multiple reasoning passes; incompatible with `--effort`.

## Compact 5-Part Brief

```text
Goal: <one-sentence outcome>
Acceptance: <verifiable criteria>
Where: <narrow file/dir paths via --add-dir or piped section>
Output: <format expectations; pair with --digest or --json-schema>
Do NOT: <strict scope exclusions — put LAST>
```

## Examples

```bash
# Fast low-effort code audit letting agy read directly via --add-dir
agy-bridge --type review --effort medium --digest --add-dir ./src -- \
  "Where: ./src/auth. Goal: find race conditions on token refresh. Do NOT comment on style."

# Adversarial diff critique via pipe in Bash
{ git diff main...HEAD; printf '\nReview the diff above for logic bugs and regressions. Do NOT suggest refactors.\n'; } \
  | agy-bridge --type review --digest

# Machine-readable extraction
agy-bridge --type code --add-dir ./config --json-schema '{"type":"object","properties":{"ports":{"type":"array"}}}' -- \
  "Extract every configured port and file:line from ./config."
```
