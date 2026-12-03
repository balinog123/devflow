---
name: ci-fix
description: "Diagnose a failed GitLab pipeline or GitHub Actions run: read the failed job logs, map each failure to its job in the CI config, explain the cause and propose the smallest fix. Never weakens the pipeline. Trigger on: 'pipeline failed', 'CI is red', 'why did the checks fail', 'fix the build', 'lint errors in CI'."
---

# CI failure triage

Read `.claude/workflow.yaml` (`ci`) and the CI config it names. Platform operations:
`${CLAUDE_PLUGIN_ROOT}/skills/tracker/references/platforms.md`.

## 1. Find the failure

- Get the MR's (or branch's) latest pipeline, its jobs, and the log of each failed job.
- Jobs allowed to fail (`allow_failure: true`, `continue-on-error: true`) are reported
  separately as non-blocking.
- No pipeline at all: check the config's trigger rules (`workflow:rules`, `on:`) against the
  branch and event before assuming something is broken.

## 2. Map job to cause

For each failed job, read its definition in the CI config and the script it runs. Most check
scripts print which rule failed; quote that line. Typical classes:

| Class | Usual fix |
| --- | --- |
| Type or compile error | the first error in the log is usually the real one; fix that file |
| Lint or format | run the formatter on the touched files only |
| Test failure | read the assertion, decide whether the code or the test is wrong, say which |
| Repo policy check (naming, migrations, registration) | follow the rule the script enforces, see the matching devflow skill |
| Secret detection | remove the secret, **rotate it**, and say that git history still holds it |
| Infrastructure (runner offline, network, cache, quota) | report the log line and suggest a retry, not a code change |

## 3. Reproduce when cheap

Run the matching `ci.local_checks` entries, or the lane's `build` / `test` command, inside the
worktree. Never run anything in `ci.never_run`, deploy steps, or commands needing `sudo`.

## 4. Report

For each blocking failure: job, failing rule, file and line, the cause in one sentence, the fix
in words or a short snippet. Then one line: the single change that should turn the pipeline
green.

Offer to apply the fix. Code changes follow the lane routing of the implement skill, including
its inline exception for tiny edits.

## Behavior notes

- Never make a pipeline pass by weakening it: no new `allow_failure`, no deleted check, no
  ignored secret finding. A pipeline change is only ever a separate, explicit proposal.
- A green pipeline is not permission to merge. Merging follows `merge` in the config.
