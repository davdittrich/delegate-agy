---
command: agy
description: Delegate any task inline to agy (Google Antigravity CLI) via Bash with pointer-first --add-dir and auto model routing
version: 1.7.0
category: ai-delegation
tags: [agy, antigravity, gemini, delegate, multi-model]
---

Delegate the following task directly via `Bash` using `agy-bridge` (do not spawn wrapper subagents and do not pre-Read target files into Claude context; avoid foreground `ctx_shell` for runs over 100s).

Task: $ARGUMENTS

## Steps

1. Classify `--type`:
   - `search`: grounded web lookup needing real source URLs (for general web search, use `WebSearch`)
   - `code`: code analysis, debugging, or technical answers
   - `analysis`: large multi-file / >300-line codebase analysis
   - `review`: adversarial critique of code, diffs, or plans
   - `implement`: write file changes inside granted `--add-dir` paths
2. Pick efficiency flags:
   - Pass `--add-dir <narrow-dir>` so `agy` reads repository files directly inside `--sandbox`.
   - Pass `--digest` for concise `file:line` findings unless full text is needed.
   - Optionally pass `--effort low|medium|high|xhigh|max` or `--json-schema JSON|PATH`.
3. Run via `Bash`:

```bash
# search — web grounded
agy-bridge --type search -- "$ARGUMENTS"

# code / analysis — pointer-first via --add-dir (no pre-Read bloat)
agy-bridge --type code --digest --add-dir "$TARGET_DIR" -- "$ARGUMENTS"

# review — pipe diff directly in Bash or point --add-dir
{ git diff main...HEAD; echo; echo "Critique this: $ARGUMENTS"; } | agy-bridge --type review --digest
```

4. Return results concisely. Preserve source URLs on `search`. On `code`/`review`, apply accepted fixes yourself or report findings without softening disagreements.
