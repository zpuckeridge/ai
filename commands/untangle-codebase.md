---
name: untangle-codebase
description: >-
  Untangle a whole codebase in one pass, so agents working in it read less
  per change, break less without noticing, and debug faster. Copied from
  caldoai/skills (MIT, Copyright (c) 2026 Maze).
disable-model-invocation: true
---

# untangle-codebase

**Default behaviour: always clean up tests and comments without asking the user to confirm.**

Read and follow the **untangle-codebase** skill end to end. That file is the only copy of the workflow:

1. `skills/untangle-codebase/SKILL.md` in this repository
2. `~/.cursor/skills/untangle-codebase/SKILL.md` or `.cursor/skills/untangle-codebase/SKILL.md` after `bunx skills add zpuckeridge/ai`

Use `$ARGUMENTS` as the optional area or concern.

Source: https://github.com/caldoai/skills/blob/442c29918339cc8dbf09ae27aaf17b05745465a3/skills/untangle-codebase/SKILL.md

Copyright (c) 2026 Maze. MIT Licence: `skills/untangle-codebase/LICENSE` (copyright notice and permission notice).

If the skill file cannot be read, stop and say it is missing. Do not reconstruct the workflow from memory.
