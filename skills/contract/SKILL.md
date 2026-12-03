---
name: contract
description: "Format and rules for the contract files in docs/contracts/ (path from .claude/workflow.yaml): the only interface between the backend and frontend subagents. Use when creating or editing a contract, adding an endpoint, callback, event or message the UI uses, or changing a payload. Trigger on: 'update the contract', 'new endpoint for the UI', 'change the payload'."
---

# Contract files

`<docs.contracts>/<area>.md` is everything the frontend agent knows about a backend area. It
describes the **current** behaviour only. It is not a changelog and not a design doc.

## Structure

1. `# <area> contract`, then at most two lines: which views use it, and a link to the area's
   section in `docs.architecture`.
2. `## Changes`, newest first, one line each:
   `- YYYY-MM-DD #<n> [BREAKING] <what changed for the UI>`
   Reasoning belongs in the issue or the commit message, not here.
3. One section per operation, headed with its exact name (`## POST /orders`,
   `## owner:getJobBoard`, `## event order.updated`):
   - one sentence of purpose;
   - a `ts` block with `interface Request` and `type Response`. Write the response as
     `{ ok: true; data: ... } | { ok: false; error: "a" | "b" }`, or the project's equivalent,
     and list **every** error code literal;
   - only notes that change how the UI must behave: fields that must not be cached, polling,
     values that must be sent back unchanged, permissions.
4. Server-to-UI messages and events in the same format, with their direction.

## Rules

- No behaviour history inside sections. Put it on one line under `## Changes`, or drop it.
- No backend internals (file names, private functions) unless the UI needs them to behave right.
- A shape change is breaking: `[BREAKING]` in `## Changes`, and the author says so in the task
  summary so the orchestrator can decide whether the frontend agent must run again.
- When editing an old, sprawling contract, bring only the sections you touch into this format.

## Check before finishing

- Every operation the area registers has a section.
- Every section names an operation that still exists in the code.
- Every error the code can return appears in its `Response` type.

## Wiring check (for orchestrators and reviewers)

A UI action usually crosses several hops: UI call, client routing or proxy, server handler,
permission gate. For each operation in the contract, find every hop in the code. A name that is
missing from one hop is the bug: report the missing hop by name. Name the routing or proxy step
explicitly when briefing the backend agent; it is the step most often forgotten, and it only
fails at runtime.
