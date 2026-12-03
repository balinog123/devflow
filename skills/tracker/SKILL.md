---
name: tracker
description: "Read, create and update issues for the current project on GitLab or GitHub, using the labels and states defined in .claude/workflow.yaml. Use for: 'what's on the backlog', 'add a bug for X', 'list open issues', 'what's in v0.2', 'move #12 to todo', or whenever another devflow skill needs an issue operation."
---

# Issue tracker

The backlog lives in the platform's issues (`platform.type` in `.claude/workflow.yaml`), never
in files under `docs/`. Platform operations: `references/platforms.md`.

Read `.claude/workflow.yaml` first. If it is missing, stop and offer the setup skill.

## Issue key

`#<n>`, the platform's issue number. It is the join key everywhere: branch names
(`<prefix><topic>-<n>`), MR titles (`<title> (#<n>)`), MR descriptions (`Closes #<n>`), test
docs and changelogs.

## Labels

All names come from `tracker.labels`. The meaning is fixed, the names are the project's.

| Group | Rule |
| --- | --- |
| Status (`status.todo`, `status.in_progress`, `status.in_review`) | at most one; none means Backlog |
| Type (`types`) | exactly one, two only if it truly is both |
| Version (`version_prefix` + name) | exactly one |
| Area (`area_prefix` + name) | every area the work touches |
| `human` | a person implements it, AI only reviews; never picked up unattended |
| `qa_checklist` | an umbrella issue holding a manual QA checklist |
| `proposal` | a design proposal issue |

If a label the task needs does not exist, say so and ask the owner to create it. Do not pick a
different label or skip it.

## States

- **Backlog**: open, no status label. Most issues live here; no automation touches them.
- **Todo**: `status.todo`, and the description has an implementation-ready `## Spec` section
  (written by the plan skill). Eligible for the implement skill.
- **In progress**: `status.in_progress`, claimed by a person or a run.
- **In review**: `status.in_review`, an MR with `Closes #<n>` is open.
- **Done**: closed, with the status label removed.
- **Canceled / duplicate**: closed with the `wontfix` or `duplicate` label and a comment saying
  why or which issue it duplicates.

Change state by removing the old status label in the same call that adds the new one. Never
encode state in the title.

## Writing issues

- Title: `[<area>] <short problem or outcome>`, in `project.language`.
- The description is written once. Later decisions are **appended** as a section (for example
  `## Spec`). Never rewrite or delete the existing body.
- Short activity notes ("pickup started", "MR opened: !12") are comments, not description edits.
- Group related points into one issue with a checklist rather than one issue per bullet.
- Umbrella issues: a task list of children (`- [ ] #<n>`) in the parent, `Parent: #<n>` as the
  first line of each child, and a link between them where the platform supports it.
- Ask before creating more than three issues in one go. Report each as `#<n>` with its URL.

## Behavior notes

- Never use another tool (a notes app, a spreadsheet, a different tracker) for tracking, even if
  it is connected.
- Do not estimate effort or set priority unless asked.
