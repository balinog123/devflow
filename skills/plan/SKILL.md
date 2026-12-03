---
name: plan
description: "Plan work as platform issues in two modes. PROPOSE: turn an idea, feature or new module into a proposal issue plus implementation issues. SPEC: turn Backlog issues into implementation-ready Todo issues with a ## Spec section. Interactive: asks clarifying questions, never writes code. Trigger on: 'propose X', 'plan the next issues', 'what should we work on next', 'write a spec for #12', 'move X to todo'."
---

# Planning: propose and spec

Both modes end the same way: issues labeled `status.todo` whose `## Spec` is concrete enough
for the implement skill to build unattended. Issue operations: the tracker skill.

Run it interactively, with the owner present. Never as an unattended routine.

## 0. Context

Read `.claude/workflow.yaml` and the project `CLAUDE.md`. Open other docs only when the work
touches their area.

## Pick the mode

- An idea or request with no issue yet, or an issue with a `design_only_types` label:
  **PROPOSE**.
- One or more existing Backlog issues that are concrete enough: **SPEC**.
- Unsure: ask one question. Do not start both.

## A. PROPOSE

1. **Check what exists.** Query the code graph if configured, then `docs.architecture`,
   `docs.tech_debt`, and open and closed issues on the topic. Report overlaps before designing.
   Never propose a parallel version of an existing shared system.
2. **Ask clarifying questions**: scope, out of scope, approach, dependencies that must land
   first, which lanes are touched. Use multiple-choice questions where possible. Never invent
   the answers.
3. **Pressure-test real tradeoffs.** If two designs for a shared system genuinely compete, lay
   both out with their costs (or use a multi-perspective review skill if one is installed)
   before writing the proposal. A simple additive change skips this.
4. **Write the proposal** as an issue titled `Proposal: <topic>`, labeled `proposal`, one type,
   one version, the areas. Sections:
   - **Why**: the problem, one paragraph.
   - **Scope / Out of scope**.
   - **Affected areas** and the lane each one needs.
   - **Reuses**: the existing systems used, with the doc or code that proves they exist.
   - **Data**: tables or columns touched, and whether a migration is needed.
   - **Contract**: operations that change, and which are `[BREAKING]`.
   - **Risks and open questions**.
   - **Tasks**: the list that becomes issues, later rewritten as `- [ ] #<n>`.
5. **Split into issues.** One issue = one MR = one lane dispatch where possible. Backend before
   its frontend. Each states: areas touched, expected behaviour, migration yes/no, contract
   change yes/no, and the test doc expected.
6. **Create them** in Backlog with `Parent: #<proposal>` as the first line, linked to the
   proposal, and update the proposal's task list. Show the list and wait for a go-ahead before
   creating more than three.

## B. SPEC (Backlog to Todo)

1. **Rank** open issues without a status label:
   1. a blocker or prerequisite before what depends on it;
   2. finishing a half-built area before starting a new one;
   3. the active version before later ones;
   4. lowest number, only as the final tie-break.
   Skip `design_only_types` and `human`; surface the design-only ones as "needs a proposal".
2. **Ask** about whatever is really ambiguous.
3. **Check the code** on the target branch for the current state of every area the spec touches.
4. **Append `## Spec`** to the description, never replacing the body: files and areas touched,
   expected behaviour, migration, contract changes, edge cases from step 2, the test doc to
   write.
5. **Label it `status.todo`** and leave a one-line comment.

## Behavior notes

- One issue or a small batch per run.
- Duplicate, already done or obsolete: say so and ask whether to close it as `duplicate` or
  `wontfix`.
- Planning never edits code and never creates a branch.
- If the plan changes a documented shared system, note that the docs-sync skill must run after
  implementation.
