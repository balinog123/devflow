# Platform operations: GitLab and GitHub

Every devflow skill describes platform work as an operation ("list open issues with a label",
"open a merge request"). This table maps each operation to the platform named in
`platform.type` and the access mode in `platform.access` of `.claude/workflow.yaml`.

MCP tool names differ between servers and can carry a connector prefix. Discover them at
runtime and match by purpose. The names below are the ones the GitLab MCP server and the `gh`
CLI use today.

Terms: GitLab calls a change request a **merge request (MR, `!<n>`)**, GitHub a **pull request
(PR, `#<n>`)**. devflow skills say "MR" for both.

## Issues

| Operation | GitLab (MCP) | GitHub (`gh` CLI) |
| --- | --- | --- |
| List open issues with a label | `list_work_items` `state: "opened"`, `label_name: [<label>]` | `gh issue list -R <repo> --state open --label <label> --json number,title,labels` |
| Search issues by text | `list_work_items` `search: <text>` | `gh issue list -R <repo> --search "<text>" --state all` |
| Read one issue (body, labels) | `get_work_item` `work_item_iid` | `gh issue view <n> -R <repo> --json number,title,body,labels,state` |
| Create an issue | `save_work_item` `type_name: "Issue"`, `title`, `description`, `labels` | `gh issue create -R <repo> --title ... --body-file ... --label a,b` |
| Add or remove labels | `save_work_item` `add_labels` / `remove_labels` | `gh issue edit <n> -R <repo> --add-label a --remove-label b` |
| Append to the description | `save_work_item` `description_edits` | `gh issue view` the body, append, `gh issue edit <n> --body-file` |
| Comment | `save_note` | `gh issue comment <n> -R <repo> --body-file ...` |
| Close | `save_work_item` `state: "closed"` | `gh issue close <n> -R <repo>` (`--reason "not planned"` for wontfix) |
| Link two issues | `link_work_items` `relates_to` / `blocks` | a `Related: #<n>` line in a comment |
| Check a label exists | `search_labels` | `gh label list -R <repo> --search <label>` |
| Create a missing label | not possible over MCP: ask the owner | `gh label create <label> -R <repo>` only after the owner agrees |

Lists on GitLab return rows without labels or description. Call `get_work_item` on each row
before filtering on labels or body. A label cannot be filtered as "missing": read the labels and
filter yourself.

## Merge requests and pipelines

| Operation | GitLab (MCP) | GitHub (`gh` CLI) |
| --- | --- | --- |
| Open an MR | `save_merge_request` `source_branch`, `target_branch`, `title`, `description` | `gh pr create -R <repo> --base <target> --head <branch> --title ... --body-file ...` |
| Read an MR and its diff | `get_merge_request` (with changes) | `gh pr view <n> --json ...` and `gh pr diff <n>` |
| List open or merged MRs | `list_merge_requests` `state` | `gh pr list -R <repo> --state open\|merged --json number,title,headRefName,baseRefName,body` |
| Pipeline status of an MR | `list_pipelines` / `get_pipeline` | `gh pr checks <n>` |
| Logs of a failed job | `get_job` (trace) | `gh run view <run-id> --log-failed` |
| Post a review | `save_merge_request_review` or `save_note` | `gh pr review <n> --comment --body-file ...` |
| Merge | `accept_merge_request` | `gh pr merge <n>` |

Merging is governed by `merge` in the config: never into `branches.default`, and into the
integration branch only when the owner names that MR in the current conversation and its
pipeline is green. Unattended runs never merge.

## Behaviour that is the same on both

- `Closes #<n>` in an MR description closes the issue only when the MR merges into the
  **default** branch. MRs into an integration branch leave the issue open: the sync skill
  closes it.
- Neither platform runs quick actions from text written by the agent reliably. On GitLab a
  description or comment line starting with `/` is rejected by the MCP tool: indent or reword it.
- Images: the agent cannot upload images to GitLab over MCP. Ask the owner, or attach them to
  the MR by hand.

## When access fails

- `access: mcp` and no matching tools in the session: say which server is missing and stop.
  Do not improvise raw REST calls with a token from the environment.
- `access: cli` and `gh` / `glab` not authenticated: say so and stop. Do not ask the user to
  paste a token into the conversation.
