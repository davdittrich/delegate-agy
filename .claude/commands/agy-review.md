---
command: agy-review
description: Adversarial critique via agy (Gemini 4 Carbon/Neon) — independent second opinion on code, diffs, or plans
version: 1.7.0
category: ai-delegation
tags: [agy, review, critique, adversarial, gemini, second-opinion]
---

Run an adversarial review inline via `Bash` with `agy-bridge --type review` (do not pre-Read files into Claude context and do not use foreground `ctx_shell` for >100s runs).

Target: $ARGUMENTS

## Steps

1. Choose the leanest input path in `Bash`:
   - If `$ARGUMENTS` names a directory or files in a subtree, pass `--add-dir <narrow-dir>` so `agy` reads them directly inside `--sandbox`.
   - If `$ARGUMENTS` names one small file or you are reviewing uncommitted changes, stream it inside `Bash` without loading it into Claude context first.
   - Add `--digest` when you want compact findings + `file:line` references; add `--effort low|medium|high|xhigh` if tuning reasoning depth.
2. Execute via `Bash`:

```bash
# Directory / codebase subtree — pointer-first via --add-dir
agy-bridge --type review --digest --add-dir "$TARGET_DIR" -- \
  "Critique $ARGUMENTS critically. Identify verified bugs, risks, assumptions, and weaknesses. Return file:line evidence."

# Uncommitted diff or inline target — piped inside Bash
{
  echo "Critique this critically. Identify all flaws, risks, assumptions, and weaknesses:"
  echo ""
  if [[ -f "$ARGUMENTS" ]]; then cat "$ARGUMENTS"; else printf '%s\n' "$ARGUMENTS"; fi
} | agy-bridge --type review --digest
```

3. Return the critique verbatim and surface every disagreement explicitly without softening findings.
