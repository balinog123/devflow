---
name: sync
description: "Find and repair drift between issues and MRs/PRs: status labels that lag behind, issues left open after their MR merged into the integration branch, unlinked MRs, wrong MR targets, double status labels. Reports first, fixes only on request. Trigger on: 'sync issues and MRs', 'what is stuck in review', 'tracker drift', 'close the merged issues', or after a batch of merges."
---

# Issue and MR sync

`Closes #<n>` closes an issue only when the MR merges into the **default** branch. MRs into an
integration branch leave issues open and status labels drift. This skill finds and fixes that.
Issue rules: the tracker skill. MR rules: the branch skill.

Join keys: `#<n>` in branch names (`<prefix><topic>-<n>`), MR titles and descriptions. Legacy
keys from earlier trackers may appear too; match them through a text search, never by guessing.

## 1. Collect

- Issues: open ones with a status label, and recently closed ones.
- MRs: open ones and recently merged ones, with the issue keys found in branch, title and
  description.

## 2. Find drift

| Finding | Expected |
| --- | --- |
| MR open, issue not `in_review` | label `in_review` |
| All MRs of an issue merged, issue still open | close it, remove the status label |
| Issue `in_review`, no open MR | stale, or the MR was closed unmerged: flag it |
| Issue `in_progress`, no branch or MR for a long time | possibly abandoned claim: flag it |
| More than one status label | keep the one that matches reality |
| MR with no issue key | unlinked MR |
| MR targeting anything but the integration branch | wrong target: flag to the owner |
| Docs or skills naming a retired tracker or remote as live | stale reference |

An issue with several MRs is done only when all of them are merged.

## 3. Report, then fix on request

First pass is a table only: issue, current state, expected state, evidence (MR link). Change
nothing.

When the owner says to fix it, do only these:

- fix status labels, and close issues whose MRs are all merged;
- comment the MR reference on an issue whose link was missing;
- comment the likely issue key on an unlinked MR, when the match is unambiguous.

Never: merge or close an MR, change an MR target, delete a branch, or rewrite an issue body.

## Behavior notes

- One pass per run. Read-only by default.
- A missing link may be a naming mistake rather than a missing MR: say which you think it is.
