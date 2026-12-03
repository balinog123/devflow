---
name: qa-run
description: "Work through a manual QA checklist issue end to end: build the state each item needs, act and observe with the tools listed in .claude/workflow.yaml (MCP servers, browser, scripts), judge the result, tick passed items, draft issues for failures and write a run report. Asks the human only for input it cannot do itself. Trigger on: 'run the QA checklist', 'playtest #50', 'verify the checklist items', 'continue the QA run'."
---

# QA checklist run

A QA checklist is an issue labeled `tracker.labels.qa_checklist`, holding `- [ ]` items that
each point at a test doc in `docs.testing`. This skill runs the items with the tools in
`qa.tools`, so the human only does what the agent cannot: physical input, a second account,
judging feel or timing.

## 0. Pick and resume

- Named issue: use it. Otherwise the open checklist issue; if several, ask which.
- Read the issue and the test doc of every item you will run.
- `- [x]` items are done and skipped unless the owner asks for a re-run.
- Read the newest report for this issue in `qa.reports` (`<date>-qa-<n>.md`): take over its
  results, filed issues and open notes. Items it recorded as `FAIL` or `NEEDS-HUMAN` are still
  unticked: run those first, the fix may have landed.
- Tell the owner in one line where you continue ("12 of 20 done, last run 2026-12-02, starting
  at item 13").

## 1. Preflight (stop and report on failure)

Check with the available tools that the system under test is up, on the expected build, with
pending migrations applied, and that you can observe it (a screenshot, a page snapshot, a log
tail). If a tool from `qa.tools` is missing from the session, say how to connect it and stop.
Never fall back to guessing results.

## 2. Each item

1. Read what the item and its test doc require.
2. Build the state with the tools (test setup, seed, admin actions). Name test data with a
   `[TEST]` prefix so it can be cleaned up.
3. Act, and read results from the tools. A refusal is a normal answer to check against the doc.
4. Ask the human only for real input you cannot produce. Say exactly what to do, wait, continue.
   Never ask the human to run a command or read a value you can run or read yourself.
5. Observe: screenshot or snapshot, state, logs. Judge it like a reviewer, not only for the
   asserted behaviour: wrong numbers, `undefined` / `NaN`, truncated text, empty states with no
   explanation, wrong language. Extras go to the polish list, not the verdict.
6. Verdict: `PASS` (every Expected line holds), `FAIL` (one is violated, or an error appears),
   `NEEDS-HUMAN` (cannot be judged by the agent; say what to look at).
7. Tick the box only on `PASS`, by replacing exactly that line in the description. If the line
   does not match once, tell the owner instead of rewriting the description. Never untick.

Clean up test state between items unless the next one needs it.

## 3. Failures

Draft an issue per real bug and show it to the owner before creating it: title
`[<area>] <short problem>`, `Parent: #<checklist>` first, then steps (the exact tool calls),
expected, actual, evidence, the test doc. Search for an existing issue on the symptom first.
After creation, add it under `## Findings` in the checklist issue.

## 4. Close the run

1. Write `<qa.reports>/<YYYY-MM-DD>-qa-<n>.md`: header (with `Continues:` the previous report
   when there is one), results table, issues filed, polish list, evidence names, items not run
   and why.
2. Post a summary comment on the checklist issue: counts per verdict, the table, links.
3. Leave the system as you found it, and release any lock or session you took.

## Rules

- Never merge, never close the checklist issue, never tick anything but a verified `PASS`.
- Only ever act on a development or test environment. State-changing tools act on real data
  there: clean up after yourself.
- Another agent holding the test environment is a stop condition, not an obstacle.
