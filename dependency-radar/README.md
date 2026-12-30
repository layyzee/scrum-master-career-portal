# Dependency Radar

**See the blocker in week one.**

A program board, radar brief, ROAM board and capacity view for cross-team
dependencies — so the blocker you would discover in week three is visible in
week one, with an owner and a next step.

**Live:** https://layyzee.github.io/scrum-master-career-portal/dependency-radar/

## What it does

- **Overview** — what the tool is, how it works, and honest pricing: Free is
  ₹0 with no account; the Team tier shown in the app is a labelled mock with
  no checkout.
- **Program board** — 7 teams × 5 iterations. Select any feature or
  dependency and only its chain is drawn as wires: upstream, downstream and
  blast radius. Filters by status, team, type and text; circular pairs are
  flagged.
- **Radar brief** — leads with the worst blocker and the decision it needs,
  plus needs-attention queue, blast radius, longest chain and circular check.
- **Dependencies** — declare provider → consumer dependencies (self-dependencies
  and duplicates rejected, circular pairs warned about), escalate, resolve,
  reassign owners and change status. Counts reconcile across every view.
- **ROAM board** — Resolved, Owned, Accepted, Mitigated. Drag cards or open
  one to move and reassign it.
- **Capacity** — planned load against team capacity per iteration, with
  over-capacity team-iterations called out.
- **Your data** — edits save in your browser (localStorage, versioned key)
  and are restored on your next visit; first visit opens the overview,
  returning visits go straight to the board. Export CSV/JSON, import CSV
  (bad rows are reported and skipped, never silently dropped), copy a
  plain-text Scrum of Scrums summary, or reset the demo data any time.
- Keyboard: `⌘K` command palette, `N` declare, `T` theme, `[` collapse
  sidebar, `/` filter, `G` then `O/B/D/R/C` to switch views, `?` for the list.

## Honest limits

- The shipped ART (Atlas, Beacon, Compass, Drift, Ember, Foundry, Grove in
  PI 27.1) is **example data**, labelled as such in the app. Teams, features
  and capacity are the example set; dependencies and ROAM risks are editable
  and persist locally.
- Saving is in-browser only: no account, no backend, no sync between
  devices. Export CSV/JSON if you need to move or share the data.
- Integrations (Jira, Slack, Confluence, Linear, GitHub) are **labelled
  mocks** — nothing is connected, imported or sent anywhere.
- The board scrolls sideways inside its panel on small screens, with the
  team column pinned, so labels stay readable instead of shrinking.
- The tool only knows the dependencies you declare. An unrecorded dependency
  is still invisible in week three.

Built by Balaji Palani. Part of his portfolio at https://layyzee.github.io
