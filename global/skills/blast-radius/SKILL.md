---
description: Optional. Lists the WordPress pages that the current ticket can affect and gives QA a short checklist. Use after /validate, only in projects whose .cptk/project-config.md has a "Tool" path under "Blast Radius".
---

Run Blast Radius on the ticket identified by `$ARGUMENTS`.

Blast Radius is a separate tool, and CPTK does not need it. If it is not set up or does not run, the ticket continues as normal.

## Settings

Find `.cptk/project-config.md`. Git ignores `.cptk/`, so a ticket worktree often has no copy. In that case, read the copy in the main checkout, which is the first path that `git worktree list` prints.

Read its "Blast Radius" section:

- `Tool`: the folder that holds the Blast Radius repository
- `Inventory`: the site's `inventory.json`. It may be blank. Without it, the report cannot name pages.

If the file or section is missing, or `Tool` is blank, stop and return STATUS: NOT SET UP. Do not install anything.

Read `Base` from `.cptk/tickets/$ARGUMENTS.md`. If it is missing, use the branch named by the ticket or the project config. If neither names one, return STATUS: NOT RUN and say that the base is unknown. Do not guess.

## Run

Leave out `--inventory` when that setting is blank.

If `git status --short` shows no changes:

```bash
node "<tool>/src/cli.ts" analyze --repo . --base "<base>" --head HEAD --merge-base --inventory "<inventory>" --ticket "$ARGUMENTS" --out ".cptk/blast-radius/$ARGUMENTS"
```

If there is uncommitted work, find the starting commit with `git merge-base "<base>" HEAD`, then run:

```bash
node "<tool>/src/cli.ts" analyze --repo . --working-tree --include-untracked --base "<starting commit>" --inventory "<inventory>" --ticket "$ARGUMENTS" --out ".cptk/blast-radius/$ARGUMENTS"
```

Then read `.cptk/blast-radius/$ARGUMENTS/report.md`. For the reason behind an item, read `details.md` in the same folder.

## Rules

- If the command fails, return STATUS: FAILED with the error. Never describe a missing report as "nothing affected".
- A listed page is a page to check, not a broken page. A page that is not listed is not proven safe.
- Keep the files in `.cptk/`. They can hold client data.

Return:

STATUS: DONE | FAILED | NOT RUN | NOT SET UP

## Pages to check
- copy the checklist from report.md

## Ask the engineer
- anything the report could not work out

## Files
- path to report.md
