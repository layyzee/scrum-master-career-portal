# Dependency Radar

A ROAM-style graph of cross-team dependencies, so the blocker you discover in week three was visible in week one.

**Live:** https://layyzee.github.io/scrum-master-career-portal/dependency-radar/

## What it does

- Track dependencies between squads: which team is waiting, which team must deliver, what is needed in plain words, needed-by sprint or date, ROAM status and owner. Teams and dependencies are fully editable; self-dependencies are rejected and duplicates are warned about.
- **Graph view** — arrows point from the waiting team to the team that must deliver. Circular blockers are dashed and named, the longest dependency chain is highlighted, and selecting a team shows its blast radius: who is blocked, directly or transitively, if that team slips.
- **ROAM board** — Resolved, Owned, Accepted, Mitigated columns. Moving a dependency updates the graph, the table and the "Needs attention now" list (circular, unowned and overdue items) together.
- **All dependencies** — filter by team or ROAM status, sort by needed-by, waiting team, providing team or status, with urgency computed against a selectable current sprint.
- Paste CSV in (bad rows are reported by line and reason, not silently dropped), copy or download CSV/JSON out, and copy a plain-text Scrum of Scrums summary.
- Your ART is saved in your browser (localStorage) and restored on your next visit. Nothing is uploaded anywhere.

## Method

Circular, chain and blast-radius checks run on unresolved dependencies only — resolving one side of a circular blocker clears the warning. Cycles are found as strongly connected groups of teams waiting on each other; the longest chain is the longest path through the dependency graph; blast radius is a breadth-first walk over "who waits on this team", with hop distances.

ROAM: **Resolved** (no longer a risk), **Owned** (someone is on it), **Accepted** (we live with it), **Mitigated** (a plan reduces the impact).

## Honest limits

- The shipped example ART (Mobile, Checkout, Payments, Data, Identity, Platform, with a Payments ↔ Data circular blocker) is labelled example data, not a real ART. Replace it with your own teams, or reset it any time from the Teams dialog.
- Saving is in-browser only: no account, no backend, no sync between devices. Export CSV/JSON if you need to move or share the data.
- A very large ART's graph scrolls sideways inside its panel, on phone and desktop, so labels stay readable instead of shrinking.
- The tool only knows the dependencies you enter. An unrecorded dependency is still invisible in week three.

Built by Balaji Palani. Part of his portfolio at https://layyzee.github.io
