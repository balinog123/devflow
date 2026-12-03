---
name: scaffold
description: "Create the empty, correct skeleton of a new module or service by mirroring the reference module named in .claude/workflow.yaml: folders, manifest, entry files, registration, contract stub, docs entries. No business logic. Trigger on: 'new module', 'scaffold X', 'create a new service', 'start a new resource'. Use only after the plan says a new module is needed."
---

# Module scaffold

Settings: `scaffold` in `.claude/workflow.yaml` (`reference_module`, `name_pattern`,
`registration`). Creates structure only; behaviour is written afterwards by the lane agents.
A skeleton with no logic touches no interface, so it may run in the main session.

## 0. Pre-checks (stop if one fails)

1. A plan exists: an issue or proposal says this module is needed.
2. No overlap: code graph, `docs.architecture`, the other docs. If something existing already
   covers it, stop and say so.
3. The name matches `scaffold.name_pattern` and does not exist yet.
4. It is not a second copy of something the project allows only once (for example a second UI
   app when the project has one shared UI). Check `CLAUDE.md` for such rules.

## 1. Mirror the reference module

Read `scaffold.reference_module` and copy its **structure**, not its logic:

- the same folder layout and entry files;
- the same manifest or package file shape, with name, description and only the dependencies the
  plan needs;
- no files for features the plan does not include. Add optional files later, when needed.

Do not declare a dependency that creates a load-order problem. Check how the reference module
and `docs.tech_debt` handle soft dependencies.

## 2. Register it

Add it to `scaffold.registration` in the right position (after everything it depends on). If a
CI check enforces registration, run it from `ci.local_checks`.

No schema here. A table goes through the migration skill, run by the backend agent.

## 3. Docs stubs

- A contract stub in `docs.contracts` (header and empty `## Changes`) only if the module will be
  called by the UI or other modules.
- A short entry in `docs.architecture`: purpose and dependencies.
- Then run the docs-sync skill to catch anything else.

## 4. Verify

- The manifest lists every file that exists and no file that does not.
- Registration and naming checks pass.
- Code graph updated if configured.

## Report

Files created, dependencies chosen and why, the registration position, and the next step:
the backend agent for the logic, contract first if a UI follows. Do not start implementing.
