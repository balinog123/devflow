# devflow

An issue-to-merge workflow for [Claude Code](https://claude.com/claude-code), packaged as a
plugin. It plans work as GitLab or GitHub issues, implements them through contract-first
subagents in isolated git worktrees, reviews the result, triages CI failures, writes manual test
docs and prepares releases. Every project-specific value lives in one config file,
`.claude/workflow.yaml`, so the same skills work across projects.

```mermaid
flowchart LR
    idea([Idea]) --> plan[plan: PROPOSE]
    backlog([Backlog issue]) --> spec[plan: SPEC]
    plan --> backlog
    spec --> todo([Todo issue with ## Spec])
    todo --> impl[implement]
    impl --> be[backend-dev agent]
    be -- writes --> contract[(contract file)]
    contract -- read by --> fe[frontend-dev agent]
    be --> mr([MR / PR into integration branch])
    fe --> mr
    mr --> review[review]
    mr --> ci[ci-fix]
    review --> human{{Owner merges}}
    human --> sync[sync] --> release[release]
```

## Why

I built this while developing a FiveM game server on my own (Lua backend, a shared React UI,
MariaDB, GitLab CI). Letting an AI agent write code was fast, but without structure it produced
duplicated logic, invented event names and drifting docs. The workflow that fixed that ended up
as about fifteen project-specific skills. This repository is the project-independent version, so
I can use it on my next projects too.

The ideas that made the difference:

- **Contract-first subagents.** The backend and frontend agents never read each other's code.
  The backend agent writes a contract file (every operation, payload shape and error code)
  before implementing; the frontend agent builds strictly against it and stops instead of
  guessing when something is missing. This cut token use and stopped interface drift.
- **Spec as the approval gate.** Planning is interactive and ends in a `## Spec` section on the
  issue. Implementation is then unattended (it can run as a scheduled task) and ends in an MR,
  never in a merge.
- **Humans keep the irreversible steps.** Agents never merge into the default branch, merge
  into the integration branch only when the owner names the MR, and never tag, deploy or weaken
  CI.
- **Look before writing.** Every implementation step first checks the code graph and the docs
  for an existing implementation, so shared systems get reused instead of rewritten.
- **Docs move with the code.** Test docs, the docs index, architecture notes and tech debt are
  updated in the same branch as the change, by dedicated skills.

## Install

In Claude Code:

```text
/plugin marketplace add balinog123/claude-dev-flow
/plugin install devflow@devflow
```

Then, in your project:

```text
/devflow:setup
```

`setup` reads the git remote, branches, CI config and layout, asks only what it cannot infer,
and writes `.claude/workflow.yaml`. The annotated template is
[`examples/workflow.yaml`](examples/workflow.yaml).

Requirements: a connected GitLab MCP server, or the `gh` CLI (GitHub) / `glab` CLI (GitLab),
authenticated. Optional: [graphify](https://github.com/safishamsi/graphify) for code-graph
navigation (`code_graph.tool: graphify`).

## Skills

| Skill | What it does |
| --- | --- |
| `setup` | Creates `.claude/workflow.yaml` from the repo plus a few questions |
| `tracker` | Issue operations and label/state rules on GitLab or GitHub |
| `plan` | PROPOSE: idea → proposal issue + task issues. SPEC: Backlog → Todo with a `## Spec` |
| `implement` | Picks one Todo issue, implements it in a worktree through the lane agents, opens the MR |
| `branch` | Worktree and branch naming, MR creation, cleanup after merge |
| `contract` | Format of the contract files between lanes, plus a wiring check |
| `review` | Mechanical and judgment review of an MR against spec and rules; never edits |
| `ci-fix` | Maps failed CI jobs to causes and proposes the smallest fix |
| `migration` | Schema change procedure: naming, repeat-safe SQL, markers, bookkeeping |
| `scaffold` | Skeleton of a new module, mirroring a reference module |
| `testdoc` | Manual test document with concrete expected values |
| `docs-sync` | Diff-driven update of README, architecture, runbook and the docs index |
| `debt` | Verifies the tech-debt file against the code and syncs it with cleanup issues |
| `sync` | Repairs drift between issues and MRs (labels, unclosed issues, unlinked MRs) |
| `release` | Readiness check, changelog, proposed tag and release notes |
| `qa-run` | Works through a manual QA checklist issue with the available tools |

Agents: `backend-dev` and `frontend-dev`, each limited to the paths of its lane in the config.

Skills are invoked as `/devflow:<skill>`, or picked automatically from their descriptions.

## Configuration

`.claude/workflow.yaml` holds everything project-specific:

- **platform**: `gitlab` or `github`, the repo path, MCP or CLI access;
- **branches**: default branch, optional integration branch, work-branch prefix, worktree folder;
- **tracker labels**: status, type, version and area labels, mapped to your names;
- **lanes**: which agent owns which paths, with build and test commands and extra rules;
- **docs**: where contracts, test docs, architecture, runbook and tech debt live;
- **migrations**, **ci**, **scaffold**, **qa**: the facts those skills need.

## Status

`v0.1.0`. Generalised from a workflow used daily on one project (GitLab, Lua + React). The
GitHub paths follow the same operations through `gh` and are less battle-tested. Issues and
suggestions are welcome.

## Credits

[graphify](https://github.com/safishamsi/graphify) by Safi Shamsi, which the code-graph steps
are designed around.

## License

[MIT](LICENSE)
