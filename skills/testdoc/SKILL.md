---
name: testdoc
description: "Write the manual test document for a change under the docs.testing folder: prerequisites, numbered cases with concrete expected values, invariants and known gaps, then list it in the docs index. Trigger on: 'write the test doc', 'how do I test this', 'manual test for #42', or before opening an MR that changes behaviour."
---

# Manual test docs

Every behaviour change gets a short manual test at `<docs.testing>/<kebab-topic>.md`, written
for a human tester on a running system: real commands, real config keys, real expected numbers.
If the folder already has docs, read one and match its format.

## 1. Gather facts

- The issue and its `## Spec`.
- The diff against the MR target.
- New migrations and what they add.
- Changed config keys (timers, thresholds, feature flags).
- Changed operations and error codes, from the contract.
- Every command, endpoint or admin action involved, found in the code.

Never invent a command, key, table or column. If you cannot find one, leave a clearly marked
question for the author.

## 2. File

`<docs.testing>/<kebab-topic>.md`, first line `# <Title> (#<n>)`.

## 3. Structure

Leave out a section only when it truly does not apply.

1. `## What changed`: observable behaviour changes.
2. `## Prerequisites`: migration to apply and a query proving it applied; restart or deploy
   order; test data with concrete values; config values to shorten for testing (key, default,
   restart needed); the queries used to read state.
3. `## Steps`: numbered cases (`### 1. ...`), each with numbered actions and an explicit
   `Expected:` with concrete values. Cover the main path, each refusal or failure path, the
   boundary value, repeating the action (idempotency), and existing data after a migration.
4. `## Expected results`: invariants across all cases (money conserved, no double refund, no
   negative stock).
5. `## Known gaps`: honest limits.

## 4. Style

- `project.language`. Real numbers, with the arithmetic shown once (`10000 - 1000 = 9000`).
- One behaviour per case; split long ones.
- As short as the change allows. A one-line fix gets a short doc, not a template full of N/A.

## 5. Bookkeeping

- One row in `docs.index`: file, `#<n>`, what it tests.
- If the testing folder has an overview or ordered test plan, add the doc in the right place.
- If the change adds a setup or deploy step, say that the docs-sync skill must update
  `docs.runbook`.

## Report

File written, number of cases, and anything you could not verify. Do not paste the doc back.
A pure refactor with no observable change gets a short regression checklist instead.
