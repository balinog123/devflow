---
name: release
description: "Close out a version: collect the merged MRs and closed issues of a version label, check release readiness (open work, pipeline, migrations, breaking contracts, test docs, runbook), write the changelog and propose the tag and release notes. Never tags, pushes or deploys by itself. Trigger on: 'prepare the release', 'changelog for v0.2', 'release notes', 'what shipped', 'is v0.2 ready'."
---

# Release and changelog

A release is a version label bucket (`tracker.labels.version_prefix` + name) whose MRs landed
on the integration branch, and later a tag on the default branch. Read-only until the owner
confirms. Tagging, pushing and deploying are human actions.

## 1. Scope

Ask or infer the version and the range: by default the active version, the integration branch,
compared with its last tag (or with the default branch when untagged).

## 2. Collect and cross-check

- Closed issues with that version label, with type, areas and linked MRs.
- MRs merged into the integration branch in the same period, with their `Closes #<n>`.
- `git log <last-tag>..<branch>` for anything merged without an MR.

An MR without an issue, or a closed issue without an MR, goes to a "to review" list, not
silently into the changelog. The sync skill fixes the links.

## 3. Readiness

Report each as pass, fail or unknown, with evidence:

- No issue of the version is `in_progress` or `in_review`. Open Todo and Backlog items are listed
  as "not in this release".
- Every MR merged; the latest pipeline on the branch is green (from the pipeline, not assumed).
- Migrations since the last tag, with every `BREAKING` / `DATA LOSS` header flagged and the
  upgrade step named.
- `[BREAKING]` entries added to `docs.contracts` since the last tag.
- Every behaviour change has a test doc in `docs.testing`.
- `docs.runbook` and `README.md` match the real setup.
- No release blocker in `docs.tech_debt`.

## 4. Changelog

```
## <version> - <date>
### Features
- <area>: <user-visible change> (#<n>)
### Fixes
### Cleanup
### Breaking changes
- <what breaks, and what an operator must do>
### Upgrade steps
1. <migrations, config, restart order>
```

One line per issue, in user-visible words. Do not copy commit messages, do not invent items.
Write it to the changelog file the repo already uses; if none exists, propose a location and ask.

## 5. Propose, do not perform

The tag name (following the existing tag scheme), the exact commit, and the release text.
Creating the tag, the release or any announcement happens only after the owner says so. Never
deploy from this skill. If the integration branch is not merged into the default branch yet, say
so.
