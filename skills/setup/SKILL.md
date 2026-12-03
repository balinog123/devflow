---
name: setup
description: "Create or update .claude/workflow.yaml, the project config every devflow skill reads: platform, branches, labels, implementation lanes, docs paths, migrations, CI. Inspects the repo first, then asks only what it cannot find. Trigger on: 'set up devflow', 'configure the workflow', 'init devflow', or when another devflow skill finds no config."
---

# devflow setup

Produces `.claude/workflow.yaml`. The annotated template is
`${CLAUDE_PLUGIN_ROOT}/examples/workflow.yaml`: read it first, it defines every key.

## 1. Inspect before asking

Find as much as possible from the repo itself:

- `git remote -v`: platform (`gitlab.com` or `github.com`, or a self-hosted host) and repo path.
- `git branch -r` and the remote HEAD: default branch, any long-lived integration branch, the
  prefix existing work branches use.
- CI config (`.gitlab-ci.yml`, `.github/workflows/*.yml`): job names, local check scripts, deploy
  jobs that must never run.
- Project layout: where server, client, database and infra code live; package manifests and
  their build and test scripts. These become `lanes`.
- Migrations folder and the naming of the newest files.
- Existing docs: `CLAUDE.md`, `README.md`, `docs/`.
- Existing labels on the platform (see the tracker skill's `references/platforms.md`).
- Whether the session has the GitLab or GitHub MCP tools, or `gh` / `glab` on the path:
  that decides `platform.access`.

## 2. Ask what is left

Ask only what the repo cannot answer, as multiple-choice questions where possible:

- Is there an integration branch, or do MRs target the default branch?
- May agents ever merge (into the integration branch, on explicit owner request)?
- Which lanes should get their own subagent, and is the frontend/backend split right?
- Label names: keep the defaults, or map them to the project's existing labels?
- Language for issues and docs.

## 3. Write the file

- Write `.claude/workflow.yaml` with only the keys that apply. Keep the template's comments for
  keys the owner may want to change later.
- If a file already exists, show the diff and change only what the owner agreed to.
- Add the worktrees folder (`branches.worktrees`) to `.gitignore` if it is not there.

## 4. Point CLAUDE.md at it

Add a short section to the project `CLAUDE.md` (create it if missing):

```markdown
## Workflow

This project uses the devflow plugin. Project settings: `.claude/workflow.yaml`.
Implementation goes through the lane subagents listed there; planning, review and tracking
through the devflow skills.
```

If `docs.index` points at `CLAUDE.md` and it has no docs index table yet, add an empty one with
the columns `File | Purpose`.

## 5. Labels

List the labels from the config that are missing on the platform. On GitHub, offer to create
them with `gh label create`. On GitLab over MCP, give the owner the list to create by hand.

## Report

The file written, the values inferred versus answered, the missing labels, and the first skill
to try (usually the plan skill on one Backlog issue).
