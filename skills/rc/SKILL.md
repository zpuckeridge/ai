---
name: rc
description: >-
  Kick off Bugbot, security review and project checks together, split check
  parts and run them concurrently, start fixes as findings arrive (up to 8
  disjoint-file subagents), one parallel verification pass, then commit and
  push. Always fix, commit and push — the user never needs to ask. Use for
  /rc or pre-merge cleanup. /review-and-check is an alias for this skill.
disable-model-invocation: true
---

# rc (review + check)

**Default behaviour: always fix all issues, then commit and push. The user never needs to ask for this.**

Do not stop after listing issues. Do not ask for confirmation before fixing, committing or pushing. Fix every finding; skip one only when you state a reason (for example a proven false positive). Then verify, commit and push the current branch.

Run on the **active workspace repo root**. Do not delay launching Bugbot or security review while you inspect the repo.

**Diff default:** `branch changes` (merge-base with the repo default branch: committed, staged and unstaged). Use `uncommitted changes` only when the user asks to review dirty/local work only.

**Hard gate:** never finish, commit or push until **all** of these hold on the current tree:

1. `bun run check` exits **0** (or every part of that script, run concurrently, exits 0 — same work, no extra serial rerun).
2. **React Doctor** score is **100%**.
3. **Ultracite** reports **zero errors and zero warnings**. Warnings are failures.
4. No open Bugbot or security finding remains (fixed, or shown to be a false positive with evidence).

Anything less is failure. Do not accept "mostly green". Passing the gate and then stopping before commit and push is also failure, unless `$ARGUMENTS` explicitly says not to commit (e.g. `no commit`, `skip commit`).

Go fast without weakening the gate: run independent work in parallel, start fixing as soon as a finding arrives, do not repeat a check that already passed unless a later fix could have broken it, and do not wait on remote CI.

## 0. Prepare in the parent (same turn as §1)

Do this in the parent, in parallel with launching §1 — never as a serial prelude that blocks reviews.

- Read `package.json` scripts. If `scripts.check` is a chain of lint, typecheck, test, build, React Doctor, Ultracite or similar, treat each leaf as its own part. If `check` is a single opaque command, run that command as one part.
- List changed files vs the merge-base (or vs `HEAD` for uncommitted-only). Use this for scoped lint/tests on the *initial* pass.
- Skip `bun install` (or npm/pnpm/yarn) when `node_modules` exists and the lockfile (`bun.lock`, `bun.lockb`, `package-lock.json`, `pnpm-lock.yaml`, or `yarn.lock`) is unchanged vs `HEAD` and not dirty. Install once only when the lockfile changed or `node_modules` is missing.

## 1. Kick off everything at once

In the **same turn**, start all of the following together:

| # | Work | How |
| --- | --- | --- |
| A | Bugbot | Subagent `bugbot`, `description: Bugbot` |
| B | Security review | Subagent `security-review`, `description: Security Review` |
| C | Project check parts | Run **in the parent** as parallel Shell commands. Do **not** wrap them in a subagent, and do **not** also run `bun run check` if you are already running its parts. |

**A. Bugbot prompt:**

```
Full Repository Path: <absolute workspace path>
Diff: branch changes | uncommitted changes
Base Branch: <optional>
Change Description: <optional>
Custom Instructions: <optional>
```

**B. Security review prompt:**

```
Full Repository Path: <absolute workspace path>
Diff: branch changes | uncommitted changes
Custom Instructions: <optional>
```

**C. Project checks** — run each identified part concurrently:

- **Lint / Ultracite:** on the initial pass, pass the changed-file list when the tool supports it. Otherwise run the full lint.
- **Typecheck:** prefer incremental mode (`tsc --incremental`, existing `tsbuildinfo`, or the repo's typecheck script as written if it is already incremental). Do not replace a project typecheck with ad-hoc per-file `tsc`.
- **Tests:** on the initial pass, use the runner's changed-only / impacted mode, or the changed test files, when the tool supports it.
- **Build / React Doctor / anything else in `check`:** run as their own parallel commands.
- Capture full stdout/stderr, exit codes, React Doctor score, and every Ultracite error/warning as `path:line — rule — message`.

If `bun` or a `check` script is missing, say so and the workflow stops at the gate (do not invent a substitute unless the user names one). If Bugbot or security review fails, retry it **once**; if it still fails, say so and do not claim a clean pass.

## 2. Fix as findings arrive

Do **not** wait for all reviews and checks to finish before fixing. Do not fix in the parent, except a single trivial one-line fix in one file.

Keep a running, deduplicated issue list (table below). Append rows as each stream returns. The table is a progress report, not a stopping point.

| # | Severity | Source | Location `file:line` | Issue |
| --- | --- | --- | --- | --- |

- **Source:** `Bugbot`, `Security`, `React Doctor` or `Ultracite` (combine sources when the same issue is reported twice).
- Every Ultracite warning and every failing React Doctor check is its own row.

As soon as a stream reports issues:

- Dispatch fix subagents immediately for issues whose files are not already in flight.
- Batch by file or subsystem. **Two fixers running together must never touch the same file.** Queue a finding if its file is already being edited; start it when that file is free.
- Launch with `subagent_type: "generalPurpose"`, **at most 8 in parallel**. If there are more disjoint batches, wait for a slot, then launch the next.
- Prompt shape:

  ```
  Full Repository Path: <absolute path>
  Task: Fix the following issues. Apply minimal, correct diffs. Match repo conventions. Do not commit or push.
  Gate: the result must keep React Doctor at 100% and Ultracite at zero errors and zero warnings.

  Issues:
  - [#] [Severity] [Source] path:line — description

  When done: list what you changed (file + one line each). If an issue is a false positive, say why and what you verified instead of changing code.
  ```

- Parent skims the diffs and marks each row fixed or false positive.
- Fix every listed issue. Skip one only with a stated reason (a proven false positive with evidence, or a one-line why it is out of scope).

## 3. One final verification pass

When the current fix wave is done **and** Bugbot, security review and the project checks have all reported in, run **one** verification pass: Bugbot, security review, and **all** project check parts, **in parallel**, in the same turn.

- Final project checks are **full** scope (the same work as `bun run check`), not changed-file-only. Incremental typecheck caches are fine. Do not run `bun run check` as a serial extra if the parts already cover it.
- If everything is green, go straight to §4.
- If anything fails, fix it under the §2 rules, then **re-run only the checks that failed**, plus any other check whose scope includes a file just edited. Do not re-run an already-green Bugbot or security review unless a just-applied fix could reasonably have introduced a new issue there (for example a behaviour or auth change). Do not repeat a long serial loop of every check.
- If the **same** errors remain after **two** fix-and-verify passes, stop: report them verbatim and state that `/rc` did **not** pass. Do **not** commit or push in that case.

## 4. Commit and push

This step is the default. Do not ask whether to commit or push. Only skip it when the hard gate failed, or when `$ARGUMENTS` explicitly says not to commit (e.g. `no commit`, `skip commit`).

Only after the hard gate passes:

1. Review `git status` and `git diff`.
2. Commit in **sensible grouped conventional commits** of the form `type(scope): description` (e.g. `fix(auth): …`, `fix(ui): …`). Group by concern rather than one commit per file or one giant commit. Never use a blanket `chore` message that hides the real change. Never commit secrets or unrelated files.
3. Push the current branch (`git push`, or `git push -u origin HEAD` if it has no upstream). **Never force-push.** Never push straight to `main` or `master` if the repo protects that branch; in that case push a new branch and report the branch name. If the current branch is already a non-protected branch, push it.
4. **Do not wait for remote CI.** Push and go to §5. Report the branch; do not poll checks, Actions or a PR status.

## 5. Close

One short recap:

- **Issues:** total found, fixed, false positives (by source).
- **Gate:** React Doctor %, Ultracite errors/warnings, `bun run check` (or its parallel parts) exit code. **Pass** only if all hold.
- **Commits:** list of commit subjects and the pushed branch.
