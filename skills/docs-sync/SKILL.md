---
name: docs-sync
description: "Bring the human-facing docs in step with a code change, driven by the diff: README, the docs index, architecture, runbook and the other docs listed in .claude/workflow.yaml. Edits only the affected sections, never code, never contracts or test docs. Trigger on: 'update the docs', 'docs are stale', 'refresh the readme', or as the last step before opening an MR."
---

# Docs sync

Diff-driven: a change to one area touches only the docs about that area. Docs-only work, so it
may run in the main session.

## Scope

In scope: `README.md`, `docs.index`, `docs.architecture`, `docs.runbook`, `docs.others`.

Owned elsewhere, only report problems: contracts (contract skill), test docs (testdoc skill),
`docs.tech_debt` (debt skill), migration history (each migration carries its own header).

## 1. What changed

```bash
git fetch origin
git diff --name-status origin/<target>...HEAD
```

Group by area. Note new or removed modules, changed dependencies, new or removed public
interfaces, new migrations, changed build, run or deploy steps, CI changes.

## 2. Facts from the source, not from memory

Code graph first if configured; then the manifests, the public interfaces, the new migrations,
and the real commands in package scripts, compose files and CI config. Never document something
you did not find.

## 3. Update only what is affected

| Change | Update |
| --- | --- |
| New, removed or renamed module | `docs.architecture`, `README.md` if it lists modules |
| New or changed public interface | `docs.architecture`, and `docs.others` that describe it |
| Changed dependencies | the module's entry in `docs.architecture` |
| New table or migration | the module's section in `docs.architecture` |
| Changed build, start or deploy steps | `README.md` and `docs.runbook` |
| New doc file | one row in `docs.index` |

- Edit the affected section in place. Do not reflow untouched text or invent new sections.
- The docs index is additive: never delete a row unless its file is gone.
- When `README.md` and `docs.runbook` give the same command, it must be identical.

## 4. Verify

Every link you touched resolves; every command you documented exists in the repo or is a
standard tool; every interface you named still exists.

## Report

Docs changed with a one-line reason each; stale things found out of scope; anything you could
not verify. No changes needed is a valid result. Never commit or push unless asked.
