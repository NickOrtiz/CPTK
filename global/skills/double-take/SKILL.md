---
description: Optional. Saves pictures of the site before a ticket starts, then shows which pages really changed. Use only in projects whose .cptk/project-config.md has a "Tool" path under "Double Take". Arguments are the ticket ID, then "before" or "check".
---

Run Double Take for `$ARGUMENTS`. The first word is the ticket ID. The second word is `before` or `check`. Below, `<ticket>` means the ticket ID only.

Double Take is a separate tool, and CPTK does not need it. If it is not set up or does not run, the ticket continues as normal.

## Settings

Find `.cptk/project-config.md`. Git ignores `.cptk/`, so a ticket worktree often has no copy. In that case, read the copy in the main checkout, which is the first path that `git worktree list` prints.

Read its "Double Take" section:

- `Tool`: the folder that holds the Double Take repository
- `Site`: the address of the site that runs the main checkout
- `Pages`: a JSON list of pages. It may be blank if Blast Radius has an `Inventory`
- `Options`: extra options for `save`, such as `--block-outside --allow images.example.com`

If the file or section is missing, or `Tool` is blank, stop and return STATUS: NOT SET UP. Do not install anything.

**Find the site that runs this code.** Pictures of any other site prove nothing about this ticket.

1. Use `Site` from `.cptk/tickets/<ticket>.md` if it has one.
2. If it has none, use `Site` from the project config, but only when this folder is the main checkout.
3. Otherwise return STATUS: NOT RUN and say that no site runs this ticket's code.

**Find the pages.** Use the `Inventory` file from the "Blast Radius" section with `--inventory`. If there is none, use `Pages` with `--pages`. If there is neither, return STATUS: NOT RUN and say that there is no page list.

## before

Do this before anyone changes a file.

1. If `.cptk/double-take/<ticket>/before/snapshot.json` exists, return STATUS: DONE. Never replace it.
2. Check that no work has started. Read `Base` from the ticket file. `git status --porcelain` must print nothing, and `git rev-parse HEAD` must equal `git merge-base "<base>" HEAD`. If not, return STATUS: NOT RUN and say that the work has already started. Never save "before" pictures of changed code.
3. If the site uses compiled assets, run the project's build command.
4. Save the pictures. This can take several minutes, so use a time limit of 10 minutes, or run it in the background and wait for it to finish. Nobody may change a file until it finishes.

```bash
node "<tool>/src/cli.ts" save --site "<site>" --inventory "<inventory>" --repo . --title "<ticket>" --concurrency 5 <options> --out ".cptk/double-take/<ticket>/before"
```

If it stopped early, keep what it saved and say how many pictures are missing.

## check

Do this after `/validate` passes and after `/blast-radius`, if the project uses it.

1. If `.cptk/double-take/<ticket>/before/snapshot.json` does not exist, return STATUS: NOT RUN and say that there are no before pictures. Do not make them now.
2. If code changed after the last `/blast-radius` run, run `/blast-radius <ticket>` again first.
3. If the site uses compiled assets, run the project's build command.
4. Compare. Use the first free number for the output folder: `check-1`, `check-2` and so on.

If `.cptk/blast-radius/<ticket>/verification-plan.json` exists:

```bash
node "<tool>/src/cli.ts" compare --plan ".cptk/blast-radius/<ticket>/verification-plan.json" --saved ".cptk/double-take/<ticket>/before" --after "<site>" --after-repo . --concurrency 5 --out ".cptk/double-take/<ticket>/check-1"
```

If it does not exist, or if Double Take says that Blast Radius found no page, compare every saved page:

```bash
node "<tool>/src/cli.ts" compare --saved ".cptk/double-take/<ticket>/before" --after "<site>" --after-repo . --title "<ticket>" --concurrency 5 --out ".cptk/double-take/<ticket>/check-1"
```

5. Read `checklist.md` in the output folder. Without a plan there is no checklist, so read the results in `visual-evidence.json`.
6. Look at the before, after and difference pictures of each page that changed. Compare them with the ticket. Say which changes the ticket asks for and which it does not.

## Rules

- Exit code 0 means that the run finished, even if pages changed. Code 1 means that some pages have no certain result, or that the run failed: read the output to see which. Code 2 means that the input is wrong.
- Never call a page fine because it has no result. "Not certain", "could not be compared" and "no before picture" all need a person.
- "No change" covers the full page as it first loads. It says nothing about hover, menus, forms, the keyboard or other browsers. The browser checks in `/start-ticket` still apply.
- Do not tick boxes on the checklist for QA.
- Keep the files in `.cptk/`. The pictures can hold client data.

Return:

STATUS: DONE | FAILED | NOT RUN | NOT SET UP

## Changes that the ticket asks for
- page and what changed

## Changes that the ticket does not explain
- page and what changed

## No certain result
- page and reason

## Files
- path to checklist.md and report.html
