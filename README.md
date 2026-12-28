# CPTK — Claude Parallel Ticket Kit
```bash
   █████████  ███████████  ███████████ █████   ████
  ███░░░░░███░░███░░░░░███░█░░░███░░░█░░███   ███░ 
 ███     ░░░  ░███    ░███░   ░███  ░  ░███  ███   
░███          ░██████████     ░███     ░███████    
░███          ░███░░░░░░      ░███     ░███░░███   
░░███     ███ ░███            ░███     ░███ ░░███  
 ░░█████████  █████           █████    █████ ░░████
  ░░░░░░░░░  ░░░░░           ░░░░░    ░░░░░   ░░░░ .
```                                            
                                                   
**CPTK (Claude Parallel Ticket Kit)** is a lightweight toolkit for running multiple engineering tickets through Claude Code at once, unattended. Each ticket gets its own git worktree and its own Claude session — spin up five terminals, kick off five tickets, and let them work in parallel instead of babysitting one linear conversation. A small set of reusable agents (researcher, implementer, reviewer, debugger, accessibility-reviewer) and skills (`/start-ticket`, `/review-ticket`, `/validate`, `/integrate`) turn "do this ticket" into a repeatable pipeline — investigate, implement, validate, independently review, report status — with `git push`, force-push, and other destructive operations locked out by default. You stay the reviewer and integrator; Claude does the parallel legwork.

The goal is deliberately simple:

- **Worktree = one ticket**
- **Claude session = one worker**
- **Agent = reusable specialist**
- **Skill = reusable procedure**
- **You = reviewer/integrator**

## Install the personal Claude defaults

From this repository:

```bash
mkdir -p ~/.claude/agents ~/.claude/skills

cp global/agents/*.md ~/.claude/agents/
cp -R global/skills/* ~/.claude/skills/
```

Review `global/settings.json` before copying it. It intentionally grants only read-only git commands plus a baseline of common, local, non-destructive validation commands (lint/typecheck/test/build across a few ecosystems) — nothing that pushes, installs packages, or touches git history.

`git push` (and `git push --force`) are explicitly **denied**, not just left off the allow list. That's a real difference: an unlisted command still prompts for your approval and you can say yes in the moment; a `deny` rule is a hard block that Claude Code refuses outright, and no in-session approval can override it. If you ever want a session to push, do it yourself in a separate terminal, or deliberately remove that rule first — don't expect an approval prompt to offer it as a choice.

```bash
cp global/settings.json ~/.claude/settings.json
```

If you already have `~/.claude/settings.json`, merge it instead of overwriting it.

## Initialize a project

From a project repository:

```bash
/path/to/cptk/scripts/cptk-init
```

This creates:

```text
CLAUDE.md
.cptk/
  project-config.md
  tickets/
.claude/
  settings.json
.mcp.json
```

and adds a `.gitignore` entry for `.cptk/` — the whole directory is local-only and never touches shared repo history. Only `CLAUDE.md`, `.claude/settings.json` and `.mcp.json` are meant to be committed:

```bash
git add CLAUDE.md .claude .mcp.json .gitignore
git commit -m "Add CPTK project scaffolding"
```

It will not overwrite existing files.

Edit `CLAUDE.md` and `.cptk/project-config.md` with the real project commands, architecture, and constraints. `project-config.md` stays local (it's under `.cptk/`) — if you want that documentation shared with your team, fold the relevant parts into `CLAUDE.md` instead, since that one is committed.

### Setup checklist for Claude

If you are Claude and someone asks you to set up a project with CPTK, work through this list in the project's main checkout:

1. Look at the project before you change anything: its package manager, scripts, framework and existing `CLAUDE.md`.
2. If it is a WordPress project, ask whether to use Blast Radius. For any website, ask whether to use Double Take. Ask for the path to each tool if you do not have it.
3. Run `cptk-init`. Add `--blast-radius <path>` and `--double-take <path>` for the tools that the person wants.
4. Fill in `CLAUDE.md` and `.cptk/project-config.md` with commands that exist in the project. Leave a line blank if you do not know the answer. Do not guess.
5. Put the same validation commands in `permissions.allow` in `.claude/settings.json`. Keep the `mcp__browser-*` entries.
6. If Blast Radius is on, follow the inventory steps that `cptk-init` prints. The site must be running. Set `Inventory` only after the file exists. If Double Take is on, install it and fill in `Site`. Fill in `Pages` if there is no inventory.
7. Check that `~/.claude/skills` and `~/.claude/agents` hold the CPTK files. If they are missing or out of date, say so and ask before you copy them.
8. Report what you set up, what you left blank, and what the person still has to do. Do not commit unless they ask.

### Allow-list your validation commands

`.claude/settings.json` ships with a few example `npm` entries. **Replace them with the project's actual validation commands** (the same ones you documented in `.cptk/project-config.md`) — different package manager, different script names, a Makefile target, `pytest`, `cargo test`, whatever the project really runs.

**Keep the four `mcp__browser-*` entries in that list.** They let the browser checks run without approval prompts. See [Cross-browser checks](#cross-browser-checks).

This matters because of how Claude Code permissions work: a subagent's `permissionMode: acceptEdits` (used by `implementer` and `debugger`) auto-approves file edits, but it does **not** auto-approve arbitrary Bash commands. Any validation command not covered by an `allow` rule — in this file or in `global/settings.json` — stops the session and waits for interactive approval, every time it runs. For one ticket that's a minor nuisance; across several parallel worktrees it means every session stalls waiting on you, which defeats the point of running them unattended.

`global/settings.json` (copied to `~/.claude/settings.json`) ships with a baseline of common cross-ecosystem validation commands (`npm run lint`, `pytest`, `go test ./...`, `cargo test`, etc.) already allow-listed. Treat that as a starting point, not a substitute for the project-specific list in `.claude/settings.json`.

### Cross-browser checks

`/start-ticket` checks UI changes in Chrome, Firefox, Safari and Edge. `cptk-init` writes a `.mcp.json` with one Playwright MCP server per browser:

| Browser | MCP server | Engine |
|---|---|---|
| Chrome | `browser-chrome` | Your installed Google Chrome |
| Firefox | `browser-firefox` | Playwright's Firefox build |
| Safari | `browser-safari` | Playwright's WebKit build |
| Edge | `browser-edge` | Microsoft Edge |

Install the browsers once per machine. Playwright MCP needs Node 18 or later.

```bash
npx playwright install firefox webkit msedge
```

`.claude/settings.json` enables these four servers and allow-lists their tools, so browser checks do not stop for approval. Each server runs headless with `--isolated`, which keeps the browser profile in memory. Parallel worktrees therefore never fight over one profile on disk.

To drop a browser for one project, remove it from the "Browser matrix" section of `.cptk/project-config.md`. To change the list for one ticket, fill in the "Browsers" line in that ticket's context file.

#### Projects initialized before cross-browser checks

`cptk-init` never overwrites existing files, so running it again in an older project adds `.mcp.json` but leaves `.claude/settings.json` as it was. Add these entries to that file by hand:

```json
"enabledMcpjsonServers": [
  "browser-chrome",
  "browser-firefox",
  "browser-safari",
  "browser-edge"
],
```

and, inside `permissions.allow`:

```json
"mcp__browser-chrome",
"mcp__browser-firefox",
"mcp__browser-safari",
"mcp__browser-edge"
```

Then copy the updated `start-ticket` skill into `~/.claude/skills/` again, as in [Install the personal Claude defaults](#install-the-personal-claude-defaults).

#### Limits

Some limits apply:

- **Safari is WebKit, not Safari.** WebKit is the engine inside Safari, so it catches most Safari layout and JavaScript bugs. It does not cover Safari-only features or iOS. `/start-ticket` lists a real-Safari check for you when a change depends on them.
- **Chrome and Edge are only as current as your machine.** They use the installed branded browsers, so keep them updated.
- **Firefox and WebKit follow the Playwright MCP version.** `.mcp.json` pins `@playwright/mcp@0.0.83`. Raise that version to get newer Firefox and WebKit builds, then run the install command again.

### Optional: Blast Radius

[Blast Radius](https://github.com/NickOrtiz/BlastRadius) is a separate tool that shows which WordPress pages a change can affect. CPTK works without it.

To get it, you need Node 24 or later and pnpm:

```bash
git clone https://github.com/NickOrtiz/BlastRadius.git
cd BlastRadius && pnpm install
```

To turn it on, run this in the project's main checkout:

```bash
/path/to/cptk/scripts/cptk-init --blast-radius /path/to/blast-radius
```

This works for new projects and for projects that already use CPTK. It fills in `Tool` below, allows the command in `.claude/settings.json`, and prints the steps to make the page inventory. It keeps a `Tool` path that is already set.

`/start-ticket` runs Blast Radius only when `.cptk/project-config.md` gives its location:

```markdown
## Blast Radius (optional)

- Tool: /path/to/blast-radius
- Inventory: /path/to/inventory.json
```

`Inventory` is the site's saved page list. Fill it in after you make one. Without it, the report shows what changed but cannot name pages.

The permission stops approval prompts in unattended sessions. It holds a path on your computer, so look at it before you commit `.claude/settings.json`:

```json
"Bash(node \"/path/to/blast-radius/src/cli.ts\" analyze *)"
```

Tickets record the branch they started from on a `Base` line, which `cptk-ticket` fills in. For a ticket made before this line existed, add it by hand: `- Base: develop`.

### Optional: Double Take

[Double Take](https://github.com/NickOrtiz/DoubleTake) is a separate tool that photographs a website before and after a ticket and shows which pages really changed. CPTK works without it, and it works without Blast Radius. Together, they give QA one checklist with pictures.

To get it, you need Node 24 or later and pnpm:

```bash
git clone https://github.com/NickOrtiz/DoubleTake.git
cd DoubleTake && pnpm install && pnpm exec playwright install chromium
```

To turn it on, run this in the project's main checkout:

```bash
/path/to/cptk/scripts/cptk-init --double-take /path/to/double-take
```

You can give `--blast-radius` in the same command. Then fill in the section in `.cptk/project-config.md`:

```markdown
## Double Take (optional)

- Tool: /path/to/double-take
- Site: https://example.test
- Pages:
- Options: --block-outside --allow images.example.com
```

- `Site` is the address of the site that runs the main checkout.
- `Pages` is a JSON list, such as `["/", "/about/"]`. Leave it blank if Blast Radius has an `Inventory`, because that file already lists every page.
- `Options` are extra options for saving pictures. Both are optional.

**Each ticket needs a site that runs its own worktree.** A site that runs the main checkout does not show the ticket's changes. Give the address when you create the ticket:

```bash
/path/to/cptk/scripts/cptk-ticket ABC-123 hero --base develop \
  --path "~/Local Sites/project-hero/app/public/wp-content" --site https://project-hero.test
```

If a ticket has no such site, `/start-ticket` says that Double Take did not run and continues.

`/start-ticket` saves the "before" pictures before it changes any file. For a site with 240 pages, expect about 7 minutes and 400 MB for each ticket. The pictures are in the ticket's `.cptk/` folder, and `cptk-clean` removes them with the worktree.

## Create a ticket worktree

```bash
/path/to/cptk/scripts/cptk-ticket ABC-123 hero
```

By default this creates a sibling directory similar to:

```text
../project-ABC-123-hero
```

and a branch:

```text
feature/ABC-123-hero
```

Inside the new worktree it creates:

```text
.cptk/tickets/ABC-123.md
```

### Choosing the path, branch and base

Four options work in both single and `--multi` mode:

| Option | Default | Use it when |
|---|---|---|
| `--base <branch>` | the current branch | You start from a branch other than the one checked out. The old third positional argument still works. |
| `--branch <name>` | `feature/<ticket-id>-<short-name>` | The project names branches its own way, such as `team/hero`. |
| `--path <dir>` | `../<project>-<ticket-id>-<short-name>` | The worktree must live somewhere specific. For example, a local WordPress site serves only its own `wp-content`, so each ticket gets a cloned site and its worktree goes in that clone's `wp-content`. |
| `--site <address>` | blank | A local site runs this worktree. Double Take photographs it (see [Optional: Double Take](#optional-double-take)). |

```bash
/path/to/cptk/scripts/cptk-ticket 19813778 hero \
  --base epic/redesign \
  --branch redesign/hero \
  --path "~/Local Sites/project-hero/app/public/wp-content"
```

`--path` accepts a directory that does not exist yet, or one that exists and is empty. Move a site tool's own copy of the folder out of the way first. A relative path resolves from where you run the command, and `~` expands to your home directory. The parent directory must already exist.

It refuses to run from inside another ticket's worktree (preventing accidental nesting), and after creating the worktree it auto-detects the project's package manager/build tool (npm/yarn/pnpm, Cargo, Go modules, Poetry/pip) and runs install plus a baseline test pass, so a broken starting state is caught immediately instead of being mistaken for something the ticket broke. A failed baseline step is reported as a warning — the worktree is still created either way.

### Tickets tracked in Teamwork (or another tracker)

If tickets already live in Teamwork, you don't need to duplicate them into markdown. The ticket-context template has a "Teamwork task" field at the top — fill in the task id or URL and leave the rest blank. `/start-ticket` and `/review-ticket` fetch that task's current title, description, and comments via the Teamwork MCP tools and treat them as authoritative; the file's other sections are only for CPTK-specific notes Teamwork doesn't capture (out-of-scope boundaries, validation expectations) or for tickets with no Teamwork task at all. If Teamwork MCP tools aren't available in a given session, it falls back to asking for details instead of guessing.

Fill in the ticket context, then:

```bash
cd ../project-ABC-123-hero
claude
```

Inside Claude:

```text
/start-ticket ABC-123
```

Repeat for other tickets to run several in parallel, each in its own terminal/session — that's the whole point of CPTK.

### Grouping several tickets into one branch

A worktree doesn't have to map to exactly one ticket. When a group of tickets are tightly related and likely to touch the same files — several small tickets under one larger issue, a set of changes to a shared tokens/config file — putting them on separate branches just creates merge conflicts to untangle later for no benefit. Use `--multi` to scaffold one worktree/branch for the whole group instead:

```bash
/path/to/cptk/scripts/cptk-ticket --multi ISSUE-B typography TYPO-01 TYPO-02 TYPO-03 --base develop
```

This creates a single branch (`feature/ISSUE-B-typography`) and worktree, with one ticket-context file per id: `.cptk/tickets/ISSUE-B.md` (fill this in as the issue-level overview) plus `.cptk/tickets/TYPO-01.md`, `TYPO-02.md`, `TYPO-03.md`. Work through them one at a time in the same session:

```text
/start-ticket TYPO-01
/start-ticket TYPO-02
/start-ticket TYPO-03
```

Each still gets the full `/start-ticket` treatment — research, implementation, validation, browser check, independent review — and writes its own `.status` file, so `cptk-status` shows every sub-ticket's progress under that one worktree. You lose intra-group parallelism (they run sequentially, not concurrently) but gain a single merge at the end instead of one per ticket — worth it whenever the tickets would otherwise collide.

**Only run one `claude` session per worktree at a time.** Two sessions editing the same worktree concurrently will collide on uncommitted changes and git state — grouping tickets trades parallelism *within* the group for safety, it doesn't let you run them all at once in the same worktree.

## Check active worktrees

```bash
/path/to/cptk/scripts/cptk-status
```

Beyond `git worktree list` and the current worktree's git state, this also aggregates every ticket's `STATUS:` result across **all** worktrees for the repo — no need to check each parallel Claude session individually:

```text
Ticket status (all worktrees)
------------------------------
ABC-123        READY FOR HUMAN REVIEW       2026-09-18T14:32:00Z     ../project-ABC-123-hero
               Implemented hero carousel, all validation passing.
ABC-124        CHANGES REQUIRED             2026-09-18T14:40:00Z     ../project-ABC-124-footer
               Reviewer flagged missing focus trap in footer modal.
```

This comes from `.cptk/tickets/<TICKET_ID>.status`, a short `STATUS:`/`UPDATED:`/`SUMMARY:` file that `/start-ticket` and `/review-ticket` write when they finish. Nothing to configure — it's part of those skills' return contract. It's local-only, along with the rest of `.cptk/` — see [Initialize a project](#initialize-a-project) above.

## Clean up a finished worktree

```bash
/path/to/cptk/scripts/cptk-clean ../project-ABC-123-hero
```

The cleanup script refuses to remove a worktree with uncommitted changes unless you explicitly use `--force`.

## Included agents

### researcher
Read-only codebase investigation. Use it to find patterns, dependencies, architectural context, and likely implementation surfaces.

### implementer
Focused implementation role. Makes the smallest correct change and validates it.

### reviewer
Read-only independent review against the ticket, project conventions, and diff.

### debugger
Reproduce → isolate root cause → fix → validate.

### accessibility-reviewer
Read-oriented accessibility review with emphasis on semantics, keyboard behavior, focus, names/roles/states, and responsive interactions.

## Included skills

### /start-ticket
Runs the normal ticket workflow: inspect context, research, implement, validate, independent review, fix findings, hand off. For UI/frontend changes it also drives the app in Chrome, Firefox, Safari (WebKit) and Edge directly in the main session before handoff (see [Cross-browser checks](#cross-browser-checks)) — subagents have no browser access, so passing tests/build is never treated as proof the UI works — and delegates to `accessibility-reviewer` when interaction or markup changed. Writes `.cptk/tickets/<id>.status` on completion (see `cptk-status` above).

### /review-ticket
Performs an independent review against the ticket and current diff. Writes `.cptk/tickets/<id>.status` on completion.

### /validate
Runs the project's documented validation commands and reports failures clearly.

### /blast-radius (optional)
Lists the WordPress pages a ticket can affect and gives QA a short checklist. It needs the separate Blast Radius tool. Projects that do not set it up are not affected (see [Optional: Blast Radius](#optional-blast-radius)).

### /double-take (optional)
Saves pictures of the site before a ticket starts, then shows which pages really changed. It needs the separate Double Take tool. Projects that do not set it up are not affected (see [Optional: Double Take](#optional-double-take)).

### /integrate
Helps integrate already-reviewed ticket branches. It does not push, force-push, or delete branches.

## Safety defaults

These files encourage Claude to take local, reversible actions while keeping these actions behind human approval:

- pushing code
- force pushing
- destructive Git operations
- deleting branches/worktrees
- changing shared infrastructure
- modifying secrets or environment files
- broad refactors outside ticket scope
