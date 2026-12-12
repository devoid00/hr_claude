# hr_claude

Version-controlled Claude Code customizations (skills; later commands/hooks).

This repo is a Claude Code **plugin** (`hr`) and its own local **marketplace**
(`.claude-plugin/plugin.json` + `.claude-plugin/marketplace.json`). Skills in
`skills/` are auto-discovered and invoked namespaced: `/hr:ticket`, `/hr:brainstorm`, …

The plugin loads **in place** from this checkout: edits apply on `/reload-plugins`
or the next session, no version bump or reinstall needed.

Install on a new machine:

```sh
claude plugin marketplace add ~/repos/hr_claude
claude plugin install hr@hr
```

For a one-off session against a different checkout: `claude --plugin-dir <path>`.

Obsidian note templates are still symlinked into the vault (Templater reads them there):

```sh
ln -s ~/repos/hr_claude/skills/travel/templates ~/Documents/notes/templates/travel
ln -s ~/repos/hr_claude/skills/ticket/templates ~/Documents/notes/templates/ticket
ln -s ~/repos/hr_claude/skills/wiki/templates   ~/Documents/notes/templates/wiki
ln -s ~/repos/hr_claude/skills/brainstorm/templates ~/Documents/notes/templates/brainstorm
```

## Skills

### `ticket`
Author, review, and sync project tickets in the Obsidian vault at
`~/Documents/notes`. One skill, three auto-routed modes:

- **new** — create a well-formed ticket, grounded in the project's design docs.
- **review** — grade a ticket against the quality bar and suggest fixes.
- **sync** — reconcile tickets with design docs; auto-fix safe drift, flag the rest.

Router: `skills/ticket/SKILL.md`; modes: `skills/ticket/references/{new,review,sync}.md`.
See the vault's `tickets/Tickets Overview.md` for the ticket schema and the
`Tickets.base` dashboard.

### `decide`
Generic candidate-comparison workspaces in `~/Documents/notes/decisions/` — housing
search, job search, purchases. `new` interviews for criteria (starter packs per
domain) and scaffolds a folder + hub + per-decision candidate template + Candidates.base
(table/cards/board/map views, optional weighted score column); then `add` (URL
best-effort or manual), `update` (after viewings/interviews), `compare` (ranked
verdict into the hub), `decide` (record the choice).

### `commit`
Review the current git diff and create grouped Conventional Commits (feat,
fix, chore, refactor, ...) — one commit per logical component, always
confirmed with you before anything is staged or committed. Optional `prune`
argument instead reviews the current branch's commits since it diverged from
main and consolidates them into a small set of feature-level commits, for
cleaning up history before a PR (rewrites local history; leaves a backup ref;
never force-pushes on its own).

Router: `skills/commit/SKILL.md`; modes: `skills/commit/references/{commit,prune}.md`.

### `brainstorm`
The step before tickets: exploring and researching ideas into vault notes.
Four auto-routed modes:

- **explore** — short interview, then a brainstorm note with angles, risks, and open questions.
- **research** — answer a focused question with web/API/vault sources into a cited research note.
- **capture** — append a quick idea to an inbox (`brainstorm/Inbox.md` or a project's `research/Inbox.md`).
- **promote** — hand a mature note to `ticket`, `decide`, or `wiki`, with links both ways.

Project notes go in `projects/<project>/research/<topic>/`; the rest in `brainstorm/`.
`brainstorm/Brainstorm.base` (copied from `skills/brainstorm/resources/` on first use)
lists them all. Router: `skills/brainstorm/SKILL.md`; modes: `skills/brainstorm/references/`.

### `budget`
Claude on top of the `budget` CLI (`~/Documents/budget-tracker`: SimpleFIN → SQLite,
alerts, weekly notes, goals, investments). Seven auto-routed modes:

- **review**: categorize uncategorized merchants. It generalizes them into `rules.yaml` regexes (previewed with `budget rule-test`) instead of only one-off mappings.
- **weekly**: add an `## Analysis` section to the weekly note: drivers, budget risk, recurring changes, one suggestion.
  - `budget report --analyze` calls it headless as `/hr:budget weekly --stdin`.
- **ask**: answer spending questions with read-only SQL (`budget sql --json`).
- **tune**: propose monthly limits from the median of full months; edits `budgets.yaml` only after you approve.
- **subscriptions**: audit recurring charges for price increases, overlaps, renewals and stopped charges; optionally saves an audit note.
- **goals**: set up savings goals tied to their own savings accounts (trip targets from travel notes) and check whether they're on track.
- **invest**: monthly investment and retirement review: allocation drift, fees, concentration, emergency fund, retirement math. Suggestions only; never trades.
  - `budget monthly` calls it headless as `/hr:budget invest --stdin`.

It changes data only through the CLI (`map`, `override`, `recategorize`) and in-place YAML edits.
Router: `skills/budget/SKILL.md`; modes: `skills/budget/references/`.

### `groceries`
Turns the cookbook's shopping list into a Safeway pickup cart, in your own logged-in Chrome (Claude in Chrome):
- **cart** (default):
  - takes the unchecked items and skips your staples
  - converts recipe amounts to store units (9 cloves garlic → 1 head)
  - reuses saved product picks and asks once for new ones
  - adds everything to the cart
  - reports the subtotal against the month's Groceries budget
  - **stops at the cart; it never checks out**

  `cart --dry-run` shows the plan without opening the browser.
- **products**: review or edit saved picks and staples in `lists/Grocery Products.md`.

Router: `skills/groceries/SKILL.md`; modes: `skills/groceries/references/`.
