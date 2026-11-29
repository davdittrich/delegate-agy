---
command: agy-search
description: Grounded web search with source citations via agy (for general search prefer WebSearch)
version: 1.7.0
category: ai-delegation
tags: [agy, search, web, gemini, citations, grounded]
---

Run a grounded `agy` search (real source URLs); for general web search without citation requirements, prefer the native `WebSearch` tool.

Query: $ARGUMENTS

Invoke `agy-bridge` inline via `Bash` (avoid foreground `ctx_shell` for >100s runs and do not spawn a wrapper subagent):

```bash
agy-bridge --type search -- "$ARGUMENTS"
```

Return the full response including every source URL verbatim without paraphrasing citations.
