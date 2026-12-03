---
name: review
description: "Review an MR/PR or the current branch diff against the issue's spec, the project rules in CLAUDE.md and .claude/workflow.yaml: target branch, naming, shared systems, migrations, contracts, security, docs. Reports findings by severity and can post them; never edits code and never merges. Trigger on: 'review this MR', 'review my branch', 'is this ready to merge', 'review PR #12'."
---

# MR review

A review never edits files and never merges. It checks the mechanical rules first so the human
reviewer spends time only on judgment.

## 1. Get the diff and the intent

- An MR number or URL: read the MR, its diff and its pipeline status.
- Nothing given: `git diff origin/<target>...HEAD`, where `<target>` is the integration branch
  (or the default branch if none is set).
- Read the linked issue (`Closes #<n>`) and its `## Spec`. The review compares the diff with
  the spec, not only with the rules.

## 2. Mechanical checks (changed files only)

**MR hygiene**
- Target is the integration branch, never `branches.default` (unless no integration branch).
- Branch name matches `<prefix><topic>-<n>`; the description links the issue.
- Pipeline status is known. If it failed: which job, and point to the ci-fix skill.

**Code rules** (from `CLAUDE.md` and the lane `rules`)
- Naming, language of identifiers, comment policy.
- No hardcoded values that belong in config.
- No parallel implementation of an existing shared system: check with the code graph or the
  docs.

**Lanes and contracts**
- Each changed file belongs to a lane, and a change spanning lanes has a matching contract
  update in `docs.contracts`, marked `[BREAKING]` when a shape changed.
- The contract skill's wiring check passes for every new operation.

**Database** (when migrations changed; see the migration skill)
- Location and file name match `migrations`.
- No edit to an already applied migration.
- Statements are repeat-safe where the runner needs it; header present; `BREAKING` /
  `DATA LOSS` marked when true.

**Security and hygiene**
- No secrets, tokens or passwords in code or config.
- No leftover debug code, test-only commands or local paths.
- New endpoints and handlers have an authorization check.

**Docs**
- New docs are listed in `docs.index`.
- A behaviour change has a test doc in `docs.testing`.
- Changed public interfaces are reflected in `docs.architecture`.

## 3. Judgment (short)

- Does the diff do what the spec says, and nothing more?
- Race conditions and partial failure around money, stock or other counters (read, check and
  write in separate statements without a guard).
- Existing data: does a migration plus backfill handle existing rows?
- Any public interface, event or shared structure changed: call it out as potentially breaking.

## 4. Output

Findings grouped by severity, each with file and line, what is wrong, why, and the fix in words
or short pseudocode:

1. **Blocking**: rule violations, wrong target, missing contract or migration, security.
2. **Should fix**: likely bugs, missing test doc or docs.
3. **Nit**: style only.

End with one line: ready for human review or not, and the first thing to fix.

Posting the review on the MR is a visible action: confirm first unless the owner already asked
for it. Post one summary note and inline comments for blocking findings only.

## Behavior notes

- Findings only; do not restate the diff.
- If something cannot be verified (pipeline still running, file too large), say so instead of
  passing it.
