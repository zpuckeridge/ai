---
name: rc
description: >-
  Bugbot, security review and bun run check as three parallel subagents, fix
  every issue with up to 6 subagents at a time, loop until React Doctor 100% and
  Ultracite clean, then commit and push. Always fix, commit and push — the user
  never needs to ask. /review-and-check is an alias for this.
disable-model-invocation: true
---

# rc (review + check)

**Default behaviour: always fix all issues, then commit and push. The user never needs to ask for this.**

Read and follow the **rc** skill end to end. That file is the only copy of the workflow:

1. `skills/rc/SKILL.md` in this repository
2. `~/.cursor/skills/rc/SKILL.md` or `.cursor/skills/rc/SKILL.md` after `bunx skills add zpuckeridge/ai`

Use `$ARGUMENTS` for extra instructions (diff scope, skip areas, or an explicit `no commit`).

If the skill file cannot be read, stop and say it is missing. Do not reconstruct the workflow from memory.
