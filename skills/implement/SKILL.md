---
name: implement
description: "Pick one Todo issue (or the one named), implement it end to end in its own worktree through the lane subagents, and open an MR into the integration branch, without mid-flow approval. Never merges. Trigger on: 'implement the next issue', 'work on #42', 'ship the next todo', 'run the implement pipeline'. Safe to run as a scheduled task."
---

# Issue to MR

Composes the tracker skill (issues), the branch skill (worktree and MR) and the lane subagents
from `.claude/workflow.yaml`. The issue's `## Spec` is treated as a sufficient spec: there is
no approval gate in the middle. Autonomy means not pausing for sign-off. It never means
skipping the project's rules.

## 1. Choose the issue

If the owner named one, use it, but still apply the exclusions below and say why if it is not
eligible.

Otherwise list open issues labeled `status.todo` and read each one (labels and body). Exclude,
even if mislabeled:

- `design_only_types`, `human`, `qa_checklist` and `proposal` issues;
- umbrella issues (the body holds a task list of other issues);
- issues with no `## Spec` section.

Pick the lowest issue number. If nothing is eligible, stop: "no Todo issues ready". Never fall
back to a Backlog issue.

## 2. Claim it

Swap `status.todo` for `status.in_progress` and comment "Automated pickup started."

## 3. Worktree

Follow the branch skill, step 1. All further work happens inside the worktree.

## 4. Implement

1. Look before writing: the code graph if configured, then the docs, for anything the spec
   overlaps with.
2. Route by what the change touches, not by the issue's labels:
   - files in one lane: dispatch that lane's agent;
   - files in several lanes: run them in `lanes` order. The producing lane (usually backend)
     writes the contract first, the consuming lane builds against it;
   - the inline exception: a single file, under `inline_edit_limit` changed lines, touching no
     contract, migration, public interface or shared type, may be edited in the main session.
3. Brief each agent with: the issue number, the spec, the files and areas, the contract file,
   and anything the contract skill's wiring check says is easy to forget.
4. Check the final diff against the routing. If it touched a lane whose agent did not run, run
   it now.
5. Write the test doc (testdoc skill) and refresh the docs (docs-sync skill) in the same branch.

## 5. MR

Push and open the MR (branch skill, step 2): target the integration branch, `Closes #<n>`.

## 6. Update the issue

Swap `status.in_progress` for `status.in_review` and comment `MR opened: !<n>`.

## 7. Report

Which issue, what changed, the MR link, and anything the spec did not cover.

## Behavior notes

- One issue per run unless the owner asks for a batch.
- Never merge, in any run. Unattended runs have no owner request to merge.
- Spec incomplete or contradictory: stop, comment on the issue with what is missing, remove the
  status label (back to Backlog), tell the owner. Do not fill the gap with a guess.
