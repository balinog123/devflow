---
name: debt
description: "Keep the tech debt file (docs.tech_debt) and the cleanup issues in sync: verify every entry against the code, find entries with no issue, issues with no entry, and entries already fixed; propose the changes and apply them on approval. Trigger on: 'tech debt review', 'sync the tech debt', 'is this debt still true', 'turn the debt into issues'."
---

# Tech debt sync

`docs.tech_debt` lists known shortcuts and deviations so nobody assumes a pattern is fully
migrated. An entry nobody will act on needs an issue; a fixed one needs removing.

## 1. Read both sides

- Every entry in `docs.tech_debt`: the claim, the areas named, the links.
- Issues with the cleanup type label, and issues that mention a debt entry, including recently
  closed ones.

## 2. Verify each entry against the code

An entry is a factual claim: check it with the code graph and targeted searches.

| Status | Meaning |
| --- | --- |
| open | still true |
| fixed | no longer true: propose removing it |
| partial | partly migrated: propose rewording to what remains |
| unverifiable | cannot be decided from code: say why |

Dead links in an entry are a finding too.

## 3. Cross-reference

| Entry | Code status | Issue | Action |
| --- | --- | --- | --- |
| short title | open / fixed / partial | `#<n>` or none | create issue / close issue / remove entry / keep |

Also list cleanup issues already fixed in code (propose closing) and cleanup issues with no
entry (propose one).

## 4. Act on approval

Default output is the report. After the owner approves specific rows:

- create issues with the tracker skill: cleanup type, areas, version chosen by the owner, no
  status label, a checklist body linking the entry. Group related entries into one issue.
- edit `docs.tech_debt`: remove fixed entries, reword partial ones, add the issue key to open
  ones, keeping the file's existing style.

Show the list and wait for a go-ahead before creating more than three issues. This is docs and
tracker work only; it never changes code.

## Behavior notes

- Architecture decisions are not cleanup issues: they go through the plan skill.
- An inconclusive check is reported as such. Never close or remove on a guess.
- When another skill leaves a deliberate shortcut (a redundant column, a dead table), offer to
  add the entry here with the issue link.
