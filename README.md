# Agent skills

This repository holds **Cursor agent skills**: markdown instructions the agent loads when your message matches the skill’s purpose. Skills stay **off the default context** until they’re relevant, so long workflows do not clutter every chat.

---

## Install

### CLI (recommended)

Install skills with the **[skills](https://github.com/vercel-labs/skills)** CLI (`skills` on npm—the open agent skills ecosystem). It adds skills from a GitHub repo into Cursor (and other agents, depending on the tool).

```bash
bunx skills add zpuckeridge/ai
```

That pulls this repository and registers its skill folders under `~/.cursor/skills/`. After install, type **`/rc`**, **`/untangle-codebase`** or **`/ui-smells`** in Agent chat. All three should appear in the slash menu. `ui-smells` also loads on its own when you design or review UI.

Use `bunx skills --help` for other commands (e.g. list, remove). You can also use `npx skills` if you are not using Bun.

**Already installed?** Re-run the same command to pick up new skills (`rc`, `untangle-codebase`, `ui-smells`). Then reload Cursor (or start a new Agent chat) so they show in the picker.

**`/review-and-check` is an alias for `/rc`.** The skill and command with that name only point at `skills/rc/SKILL.md`. Cursor and the skills CLI have no alias field, so the old name stays as that thin pointer. If a copy from before this repo still sits in Cursor → **Customize → Commands** (or `~/.cursor/commands/review-and-check.md`) and it contains its own workflow, delete that copy and use **`/rc`**.

### Manual install

If you prefer not to use the CLI:

1. **Clone or copy** this repo, or add it as a submodule where the team should pin versions.

2. **Point Cursor at each skill** by copying or symlinking so each skill is `<skills-root>/<name>/SKILL.md`.

   | Location | Scope |
   | --- | --- |
   | `~/.cursor/skills/<name>/` | All projects on your machine (personal) |
   | `.cursor/skills/<name>/` | Single project only (commit if the team should share it) |

3. **Folder layout** (skill id = folder name, file must be `SKILL.md`):

   ```text
   .cursor/skills/
     rc/
       SKILL.md
     untangle-codebase/
       SKILL.md
     ui-smells/
       SKILL.md
   ```

4. **Symlink example** (from this repo’s root, project-scoped):

   ```bash
   mkdir -p .cursor/skills
   ln -sf "$(pwd)/skills/rc" .cursor/skills/rc
   ln -sf "$(pwd)/skills/untangle-codebase" .cursor/skills/untangle-codebase
   ln -sf "$(pwd)/skills/ui-smells" .cursor/skills/ui-smells
   ```

### Verify

In Cursor Agent chat, type `/` and look for **rc**, **untangle-codebase** and **ui-smells**. You can also open a `SKILL.md` and confirm the YAML frontmatter `name` and `description` fields are present.

---

## Quick reference

| Skill | One-line purpose | Typical triggers |
| --- | --- | --- |
| [**rc**](#rc) | Kick off Bugbot and security (Grok 4.7 High Fast), UI Smells (when UI changed) and project checks together, install missing gate tools, fix as findings arrive (mechanical fixes in the parent, up to 8 Composer 2.5 Fast subagents for the rest, without waiting on the baseline label), reuse a cached baseline, verify once (skip when the tree is unchanged, otherwise scope to the fix diff), pre-commit safety, then always commit and push (you never need to ask) | **`/rc`** |
| [**untangle-codebase**](#untangle-codebase) | Untangle a codebase so a later change lands in one place. Always cleans tests and comments without asking. Copied from caldoai/skills (MIT) | **`/untangle-codebase`** |
| [**ui-smells**](#ui-smells) | Design, build or review UI without LLM UI smells (eyebrows, context leakage, fake telemetry, purple gradients, card inception, emoji, marketing copy). The repo's design system always wins | **`/ui-smells`**, or loads itself when designing or reviewing UI |
| [**review-and-check**](#review-and-check) | Alias for rc. Points at the rc skill and holds no workflow of its own | **`/review-and-check`** |

---

## rc

**File:** [`skills/rc/SKILL.md`](skills/rc/SKILL.md)

**What it does**

1. **Prepare:** installs missing gate tools (Ultracite in any JS/TS repo, React Doctor in React repos) and wires them into `check` in their own `build(rc): …` commit. Reads `.rc-ignore` for known false positives. Classifies issues against a merge-base baseline, cached by merge-base commit, lockfile and tool versions (inside the git directory, never committed) and reused when the key matches. The baseline runs in parallel and never blocks reviews.
2. **Kick off together:** Bugbot and security review (both on Grok 4.7 High Fast), a **UI Smells** review (when `.tsx`, `.jsx`, `.vue`, `.svelte`, CSS or user-facing copy changed, using the [ui-smells](#ui-smells) skill), and the project check parts (lint, typecheck, tests, build). Checks run in the parent, split and concurrent. The first pass scopes lint/tests to changed files where the tools allow, and uses incremental typecheck caches.
3. **Fix as findings arrive:** dispatched as each finding arrives, introduced or pre-existing. Origin is filled in for the recap once the baseline is known. The parent applies mechanical fixes itself (one Ultracite or Biome autofix, formatting, unused imports). Judgement fixes are batched by file, **up to 8 Composer 2.5 Fast subagents at a time**, never two writers on the same file. Fixers may refactor beyond the diff if behaviour doesn't change; behaviour, API or data-shape changes are reported, not applied. Each confirmed Bugbot bug gets a small regression test. Proven false positives are appended to `.rc-ignore`.
4. **One verification pass:** when the tree is unchanged since the first review, those review results are reused. When it has changed, reviewers see the files changed since that review and their diff, with enough context to judge them. Full-scope checks still cover the whole tree. Retries re-run only failed (or affected) checks. Stops if the same errors survive two passes.
5. **Pre-commit safety:** gitleaks (or a pattern scan) on the staged diff, blocks `.env*` (except `.env.example`), root `OAK-*.md` reports and binaries over 5 MB, and runs a dependency audit when the lockfile changed. Any failure is a gate failure.
6. **Commit and push immediately:** grouped conventional commits, then push the current branch. Do not wait on remote CI. This is the default; you never need to ask for a fix + commit + push.

The recap splits issues into introduced and pre-existing, records elapsed time for each step, and lists the safety results and regression tests added.

**When to use it**

- Pre-merge quality loop. Type **`/rc`** in Agent chat. `/rc` always fixes every issue it finds, then commits and pushes, unless you pass `no commit`.

**How to invoke**

- **`/rc`**. **`/review-and-check`** is an alias that reads this same skill.
- Options: `no commit`, `no push` (commit only), `only:<stream>` (`bugbot`, `security`, `ui` or `checks`, still fixes), `full` (whole repo instead of the branch diff).

**Requirements / notes**

- Target repo needs `bun`. `/rc` creates or extends `bun run check` with Ultracite and (React repos only) React Doctor if they are missing, splits that script into parallel parts when `package.json` allows, and skips a reinstall when the lockfile is unchanged.
- Hard gate: exit 0, React Doctor **100%** (React repos), Ultracite zero errors **and** zero warnings, no open review findings, pre-commit safety passed. The gate covers the whole tree, pre-existing issues included. Nothing is committed or pushed until it passes.
- If the same errors survive two fix-and-verify passes, `/rc` stops and reports failure without committing. Never force-pushes, never waits on remote CI, and never pushes straight to a protected `main`/`master`; it pushes a branch and reports instead.

---

## untangle-codebase

**File:** [`skills/untangle-codebase/SKILL.md`](skills/untangle-codebase/SKILL.md)

**Credit:** copied from [caldoai/skills](https://github.com/caldoai/skills) at commit [`442c29918339cc8dbf09ae27aaf17b05745465a3`](https://github.com/caldoai/skills/blob/442c29918339cc8dbf09ae27aaf17b05745465a3/skills/untangle-codebase/SKILL.md). Copyright (c) 2026 Maze. **MIT Licence** — the copyright notice and permission notice are in [`skills/untangle-codebase/LICENSE`](skills/untangle-codebase/LICENSE). `SKILL.md` is based on that commit, with a local change: comment and test cleanup always run without asking for confirmation. See [`skills/untangle-codebase/NOTICE.md`](skills/untangle-codebase/NOTICE.md).

**What it does**

Untangle a codebase in one pass so later agent changes stay local: pieces that change together live together, pieces that change for different reasons are not tied, and surplus wrappers, config and dead code go. It always also strips restating, stale, redundant, obvious and commented-out comments, and cleans up tests that guard no behaviour (dead, redundant, implementation-detail or duplicate), without asking. It never deletes tests that cover real behaviour without replacing them, and the check suite must still pass. Then it lists structural problems, redesigns from the current requirements, and repeats until a typical change lands in one place.

**When to use it**

- Before a large refactor, or when agents are reading too much of the tree to make a small change. Type **`/untangle-codebase`** in Agent chat.

**How to invoke**

- **`/untangle-codebase`**. Optional argument: an area or concern to focus on.

---

## ui-smells

**File:** [`skills/ui-smells/SKILL.md`](skills/ui-smells/SKILL.md)

**What it does**

1. **Rule zero:** read the repo's own design system (`DESIGN.md`, tokens, brand doc) first. It overrides every smell, so deliberate brands are never flagged.
2. **Eight smells** with fixes: monospace eyebrows, context leakage, pulsing badges and fake telemetry, purple and aurora gradients, fingernail cards and card inception, emoji decoration, performative marketing copy, and the cream, serif and terracotta "tasteful AI" trap.
3. **Do this instead:** one accent colour, a clear type scale, spacing over borders, real empty, loading and error states, visible focus states, WCAG AA contrast.
4. **Procedure:** read the design system, build, audit every string and decoration against the checklist, fix every red flag before calling it done. Reviews report location, smell, why and the fix, grouped by severity.

**When to use it**

- Designing, building or reviewing any UI, page, component or interface copy. The agent loads it automatically for UI work, or type **`/ui-smells`** with a screen, PR or file.

---

## review-and-check

**Files:** [`skills/review-and-check/SKILL.md`](skills/review-and-check/SKILL.md), [`commands/review-and-check.md`](commands/review-and-check.md)

**Alias for [rc](#rc).** Neither file contains the review loop. Both tell the agent to read and follow [`skills/rc/SKILL.md`](skills/rc/SKILL.md).

The skills CLI discovers every `skills/<name>/SKILL.md`, and Cursor plugin manifests have no alias field (see [Plugins reference](https://cursor.com/docs/reference/plugins)). A thin skill plus a thin command is how this repo keeps the old slash name without a second copy of the workflow. `.cursor-plugin/plugin.json` lists `./skills/review-and-check` so the plugin still loads that pointer. The canonical procedure is only in `skills/rc/SKILL.md`. `commands/rc.md` points at that file.

---

## Skill vs Cursor rule

| | **Skill** | **Rule** |
| --- | --- | --- |
| **Loads when** | Your message matches the skill’s topic | Always, or when glob/file patterns match (if configured) |
| **Best for** | Long or rare workflows (e.g. the `/rc` review and check loop) | Always-on standards, short reminders (“before merging, run `/rc`”) |
| **Tradeoff** | Stays out of the way until relevant | Always-on rules can add noise if they embed huge procedures |

A one-line rule pointing at “before merging → run `/rc`” is fine; pasting the entire `/rc` checklist as an always-apply rule is usually too heavy—use the skill instead.

---

## Repo layout

```text
skills/
  rc/SKILL.md                         # canonical /rc workflow
  untangle-codebase/SKILL.md          # copied from caldoai/skills
  untangle-codebase/LICENSE           # MIT notice, Copyright (c) 2026 Maze
  untangle-codebase/NOTICE.md
  ui-smells/SKILL.md                  # LLM UI smells checklist for UI work
  review-and-check/SKILL.md           # alias → skills/rc/SKILL.md
commands/
  rc.md                               # slash command → skills/rc/SKILL.md
  untangle-codebase.md                # slash command → the vendored skill
  ui-smells.md                        # slash command → skills/ui-smells/SKILL.md
  review-and-check.md                 # alias → skills/rc/SKILL.md
README.md
```

There is no `package.json` here—this repo is **only** skill definitions. Dependent projects keep their own tooling.
