---
description: Runs a scoped engineering ticket from context gathering through implementation, validation, independent review, and handoff. Use when starting work on a prepared ticket in its own branch or worktree.
---

Work on the ticket identified by `$ARGUMENTS`.

## Locate context

First look for:

```text
.cptk/tickets/$ARGUMENTS.md
```

If the exact filename does not exist, inspect `.cptk/tickets/` and identify the intended ticket from the argument.

If that file names a Teamwork task (an id or URL under "Teamwork task") and Teamwork MCP tools are available in this session, fetch that task's current title, description, and comments and treat them as the authoritative goal/acceptance criteria. Treat the file's own Goal/Acceptance/etc. sections as supplementary CPTK-specific notes, not a substitute — use them to fill in anything Teamwork doesn't cover (out-of-scope boundaries, validation expectations). If no Teamwork task is named, or no Teamwork tools are available, work from the file as written and ask for missing details rather than guessing.

Also read:

- `CLAUDE.md`
- `.cptk/project-config.md` if present

## Workflow

1. Confirm the repository/branch/worktree state with `git status --short --branch`.
2. Read the ticket completely.
   - Optional: if `.cptk/project-config.md` (here, or in the main checkout when this worktree has no copy) has a "Double Take" section with a `Tool` path, run `/double-take $ARGUMENTS before` now, before anyone changes a file. If it fails or does not run, report that and continue. If there is no `Tool` path, skip this and do not mention it.
3. Delegate focused codebase investigation to the `researcher` agent when repository discovery is needed.
4. Resolve ordinary implementation questions from existing code and documented project conventions.
5. Escalate only genuinely product-, architecture-, scope-, security-, or destructive-operation decisions.
6. Delegate implementation to the `implementer` agent or perform it in the main session when delegation would add unnecessary overhead.
7. Run `/validate`.
   - Optional: if `.cptk/project-config.md` (here, or in the main checkout when this worktree has no copy) has a "Blast Radius" section with a `Tool` path, also run `/blast-radius $ARGUMENTS`. Add the pages it lists to the browser check in step 8. If it fails, report that and continue. If there is no `Tool` path, skip this and do not mention it.
   - Optional: if you ran `/double-take $ARGUMENTS before`, now run `/double-take $ARGUMENTS check`. Look into every change that the ticket does not explain. Its results do not replace step 8.
8. If the ticket touches UI, frontend behavior, or visual output, verify it directly yourself in real browsers before continuing: start the project's dev server (use the project's own launch skill, or Claude Code's built-in `run` skill, when available) and exercise the changed behavior in every browser in the matrix (see [Browser matrix](#browser-matrix)). `implementer` and `reviewer` subagents cannot do this — passing type-checks/tests/build is not evidence the UI actually works. Perform this in the main session, not a subagent.
9. Delegate an independent review to the `reviewer` agent.
10. If frontend interaction or UI behavior changed, also delegate to the `accessibility-reviewer` agent.
11. If either reviewer finds material issues, fix them and repeat the relevant validation/review/browser-check cycle.
12. Stop only when the implementation is ready for human inspection.

Do not push code, force-reset, delete branches, or modify shared infrastructure unless explicitly instructed.

## Common Rationalizations

| Excuse | Reality |
|--------|---------|
| "The build/tests passed, so the UI must work" | Passing tests is not evidence the UI works. Drive it in a real browser yourself — step 8 exists because tests can't see the screen. |
| "It works in Chrome, the other browsers will be the same" | Layout, form controls, and newer CSS/JS features differ by engine. Check every browser in the matrix, not just the first one. |
| "It's a small change, the independent review is overkill" | Small changes hide regressions too. Delegate to `reviewer` regardless of change size. |
| "The reviewer found one minor thing, close enough" | Any material finding gets fixed and the relevant validation/review cycle repeated, not waved through. |
| "I already validated once, no need to re-run after the fix" | A fix can introduce a new failure. Re-run `/validate` after every fix, not just once. |

## Browser matrix

Use the ticket's "Browsers" line if it has one. Otherwise use the "Browser matrix" section of `.cptk/project-config.md`. If neither exists, use Chrome, Firefox, Safari, and Edge.

Each browser has its own MCP server, set up by `cptk-init` in `.mcp.json`:

| Browser | MCP server |
|---|---|
| Chrome | `browser-chrome` |
| Firefox | `browser-firefox` |
| Safari | `browser-safari` (Playwright WebKit) |
| Edge | `browser-edge` |

Run the same checks in each browser. If a browser's server is missing or fails to launch, report that browser as "not checked" with the error. Never count it as passed, and keep checking the others. The Safari server runs WebKit, not Safari itself, so list a real-Safari check under "Human review requested" when the change depends on Safari-specific behavior.

Before returning, write the same status to `.cptk/tickets/$ARGUMENTS.status` so `cptk-status` can report progress across parallel worktrees without opening each session:

```text
STATUS: <same value as below>
UPDATED: <current UTC time, ISO 8601>
SUMMARY: <one line>
```

Return:

STATUS: READY FOR HUMAN REVIEW

## Summary
- ...

## Validation
- ...

## Browser verification
- what you exercised, then one line per browser: Chrome / Firefox / Safari (WebKit) / Edge — pass, fail with details, or not checked with the reason
- or why browser verification did not apply

## Pages to check
- only if Blast Radius or Double Take ran: the checklist, or the error if a tool failed. Use the Double Take checklist if there is one, because it includes the Blast Radius checklist

## Review result
- ...

## Human review requested
- ...
