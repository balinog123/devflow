---
name: branch
description: "Start a scoped piece of work in its own git worktree and branch off the integration branch, open the MR back into it, and clean up after merge, on GitLab or GitHub. Trigger on: 'new branch for X', 'create a worktree', 'open an MR/PR for this branch', 'clean up after merge'."
---

# Branch, worktree and MR

Read `.claude/workflow.yaml`. Below, `<target>` is `branches.integration`, or
`branches.default` when no integration branch is set. `<prefix>` is `branches.prefix`,
`<worktrees>` is `branches.worktrees`. Platform operations:
`${CLAUDE_PLUGIN_ROOT}/skills/tracker/references/platforms.md`.

Every scoped piece of work gets its own worktree and branch. Never start a feature in the main
checkout's branch.

## Branch name

`<prefix><topic>-<n>`: kebab-case topic plus the issue number, for example
`feat/v0.1-order-refund-42`. Swap the `feat/` part of the prefix for `fix/` or `chore/` when it
fits. One branch = one coherent MR.

## 1. Start

Run from the repo root:

```bash
git fetch origin
git worktree list
git worktree add "<worktrees>/<topic>" -b "<prefix><topic>-<n>" "origin/<target>"
```

Check `git worktree list` first: reuse nothing that belongs to another topic. If `code_graph`
is configured and its output folder is gitignored, copy it into the new worktree before querying
the graph there.

Then `cd` into the worktree for every edit and every subagent dispatch.

## 2. Push and open the MR

```bash
git push -u origin "<prefix><topic>-<n>"
```

Open the MR: source the work branch, target `<target>`, title `<title> (#<n>)`, description
starting with `Closes #<n>` and then a short summary.

Check the target field before sending. It is the one value most likely to default wrong, and a
wrong target skips the integration branch.

## 3. After merge

```bash
git fetch origin
git -C "<worktrees>/<topic>" status
git worktree remove "<worktrees>/<topic>"
git push origin --delete "<prefix><topic>-<n>"
```

`git worktree remove` refuses when there are uncommitted changes. Never discard uncommitted work
without asking the owner.

## Behavior notes

- Never branch off `branches.default` for integration work, unless no integration branch is set.
- Stacking on another work branch is allowed only when the owner asks for it.
- Commit and push on the branch that is checked out (or the MR branch the work belongs to).
  Do not create a new branch unless asked.
- Authentication: use the git credentials already configured. Never ask for, print or embed a
  token.
