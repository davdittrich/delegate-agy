---
name: gemini-3-prompting
description: How to write effective prompts when delegating to or reviewing with agy (Gemini via the Antigravity CLI). Use when constructing an agy-bridge prompt for --type search/code/analysis/review/implement, when a delegated result comes back off-target, or when writing an adversarial review brief for Gemini. Triggers on: delegate to agy, ask Gemini, agy prompt, second opinion, review with Gemini.
---

# Prompting Gemini through agy-bridge

You drive `agy` (Antigravity, Gemini 4: `Hydrogen`, `Neon`, `Carbon`, and `Orchestrator`) in headless **print mode** through `agy-bridge`. `agy` runs one-shot and **cannot ask a clarifying question**, so the prompt you send is the complete work order.

## How Prompts and Files Reach agy

`agy-bridge` embeds your assembled brief into a per-run `0600` `GEMINI.md` (`--- TASK:` section) and invokes `agy` inside a temporary workdir with `--sandbox`, passing only a static `--print` pointer so large or sensitive inputs stay off `argv` and `ps`. By default `agy` cannot see your repository — pass `--add-dir <narrow-dir>` so `agy` reads target files itself instead of burning Claude context reading and piping whole files, or pipe only targeted diffs (`git diff ...`).

Invoke `agy-bridge` directly via `Bash` (avoid foreground `ctx_shell` for >100s runs due to ~110s auto-detach).

## How Gemini Behaves — and How to Prompt It

1. **Literal instruction following:** Specify exact behavior and acceptance checks ("find off-by-one bugs and return `file:line` + patch") rather than vague asks.
2. **Data first, question last:** When piping a diff or snippet, put the artifact first and anchor your request directly after ("Based on the diff above, ...").
3. **Negative constraints last:** Put exclusions ("Do NOT comment on formatting", "Do NOT edit files") at the very end so long context does not dilute them. (`--digest` appends its contract last automatically.)
4. **Right-size reasoning and output via flags:**
   - `--effort low|medium|high|xhigh|max`: Tunes Gemini 4 tier selection (`low`/`medium` for quick triage, `high` default, `xhigh` on Neon/Hydrogen for hard synthesis; invalid on `orchestrator` or mismatched suffixed `--model`).
   - `--digest`: Collapses output to findings + `file:line` references without raw file echoes.
   - `--json-schema JSON|PATH`: Forces `--output-format json` and unwraps `structured_output`.
   - `--model "ID|Display Name|alias"`: Override auto-routing (`hydrogen`, `neon`, `carbon`, `argon`, `orchestrator`, `flash`, `pro`).
5. **Single markup format:** Use plain Markdown sections or labels; avoid mixing XML and Markdown tags.

## Five-Part Prompt Structure

1. **Goal** — one sentence naming the exact outcome.
2. **Acceptance criteria** — checkable proof of correctness.
3. **Where to look** — specific file/dir paths (paired with `--add-dir`).
4. **Output format** — desired shape (or pair with `--digest` / `--json-schema`).
5. **Scope exclusions (LAST)** — what NOT to touch or include.

## Choosing `--type`

| Need | `--type` | Model class (fallback) |
|------|----------|------------------------|
| Grounded web lookup with URLs | `search` | `hydrogen-high` (`flash-high`) |
| Read-only coding/root-cause analysis | `code` / `analysis` | `neon-high` (`carbon-high` -> `pro-high` -> `hydrogen-high`) |
| Adversarial critique on diffs or plans | `review` | `carbon-high` (`neon-high` -> `pro-high` -> `hydrogen-high`) |
| Write files inside granted `--add-dir` | `implement` | `neon-high` (`carbon-high` -> `pro-high` -> `hydrogen-high`) |

Always verify `agy`'s output independently. Empty stdout (`exit 3`) is classified as `quota`, `auth`, or `empty_output` rather than silent success.

## Examples

```bash
# Pointer-first investigation (keeps Claude context free of file dumps)
agy-bridge --type analysis --effort medium --digest --add-dir ./src/auth -- \
  "Explain how token refresh triggers in src/auth and identify any race conditions. Do NOT propose unrelated refactors."

# Adversarial diff critique via Bash pipe
{ git diff main...HEAD; printf '\nCritique the diff above for correctness and edge cases. Do NOT comment on style.\n'; } \
  | agy-bridge --type review --digest

# Structured output extraction
agy-bridge --type code --add-dir ./src --json-schema '{"type":"object","properties":{"bugs":{"type":"array"}}}' -- \
  "List verified bugs in ./src with file:line and severity."
```

See also: [`skills/agy-delegate/SKILL.md`](../agy-delegate/SKILL.md) and [`skills/agy-delegate/references/prompting.md`](../agy-delegate/references/prompting.md).
