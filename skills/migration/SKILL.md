---
name: migration
description: "Procedure for any database schema change: new table, column, index, foreign key, drop or backfill. File location and naming, repeat-safe SQL, header markers, docs bookkeeping, using the migrations section of .claude/workflow.yaml. Trigger on: 'write the migration', 'add a column', 'drop table', 'schema change'."
---

# Migration procedure

Settings: `migrations` in `.claude/workflow.yaml` (`dir`, `naming`, `runner_notes`,
`markers`). The `runner_notes` describe how this project's runner behaves; they override the
generic advice below wherever they differ.

## Before writing

1. Rebase onto the integration branch. Files usually run in file name order, so you are the one
   who knows the logical dependency order.
2. List `migrations.dir`, look at the newest files, and search for the table you are about to
   change in case another branch touches it.

## File

- Name it with `migrations.naming`, timestamps in UTC.
- Never rename or edit a migration that has been applied anywhere. Applied files are usually
  tracked by name, so an edit never re-runs: add a new file instead.
- One logical change per file.
- Copy table options (engine, charset, collation, ownership) from the newest migration that
  creates a table.

## SQL

- Make statements safe to run twice where the database allows it (`IF NOT EXISTS`,
  `IF EXISTS`), unless `runner_notes` says each file runs in a transaction.
- Respect the runner's parsing limits from `runner_notes` (for example, a runner that splits on
  `;` cannot handle `;` in strings, comments, triggers or procedures).
- Name constraints predictably (`fk_<table>_<column>`, `idx_<table>_<columns>`); some databases
  need constraint names unique per database.
- A backfill goes in the same file after the DDL. A temporary staging column is dropped at the
  end of that file.
- Check how the application driver returns the column types you add (booleans, decimals,
  timestamps) and read them that way in code.

## Header comment

Start the file with a short comment:

- one to three lines on what changes and why;
- each marker from `migrations.markers` that applies, for example `BREAKING:` when existing code
  stops working until updated, `DATA LOSS:` when data is dropped.

## Bookkeeping

- A deliberately redundant column or dead table: an entry in `docs.tech_debt`.
- Tables touched by an area changed: update that area in `docs.architecture`.
- A contract shape changed because of the schema: update the contract and mark it `[BREAKING]`.

## Report

End the task summary with the file name, whether it is `BREAKING` or `DATA LOSS`, and how to
apply it to an existing database (from `runner_notes` or `docs.runbook`).
