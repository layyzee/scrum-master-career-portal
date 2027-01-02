# Side Door

One link closes every side door. Stakeholders submit unplanned requests in 20 seconds instead of DMing engineers; the Scrum Master triages in one inbox, and every accept names exactly which planned work it displaces from sprint capacity.

**Live:** https://layyzee.github.io/scrum-master-career-portal/side-door/

## What it does

- **Guest intake** — name, request, urgency, needed-by, and "where did this ask start?" Receipt with reference (SD-…) and queue position. No account.
- **Triage inbox** — estimate chips, accept / defer / reject with a requester-visible reason (required for defer/reject), arrived-via correction, keyboard triage (`j/k/a/d/x/u`), undo.
- **Capacity tank** — canvas liquid with spring slosh, waves and bubbles; amber shadow layer over planned work, dashed reserve line, overflow state. Accepting past capacity names the displaced planned work *before* you commit.
- **Leak Map** — every side door (Slack DM, hallway, email, VP escalation, intake link) as a pipe into the tank, thickness by estimated shadow points, "close this door first" insight, tap-a-pipe filtering. Doors counted, never people.
- **Sprint Replay** — ~10-second time-lapse from planning to now; end frame equals current state exactly.
- **What-if simulator** — three accept-scenarios with projected tank, ghost displacement and a compare table; Apply accepts for real, one Undo reverses the whole scenario.
- **Capacity forecast** — weather-style overflow risk with assumptions stated plainly. An estimate, not a proven model.
- **Shadow Report** — one-page shareable summary: shadow % of capacity, decision counts, top side door, displaced work and its cost; copy-summary and print/PDF.
- Porcelain light / true-black dark / system themes, mobile tab bar, reduced-motion support, print-clean report.

## Honest limits (v1)

- **Static, single-browser.** This is a GitHub Pages app with `localStorage` persistence — no backend, no account, ₹0. Data lives in the browser you used; clearing site data deletes it (export JSON in Settings first).
- **Guest intake is same-device in v1.** A guest submitting on another phone will not reach your inbox yet. Multi-user submission, auth and Apex Agile sync are phase 2 and need a backend (planned: Render free API + Neon Postgres, set up by the owner). Nothing in v1 pretends that backend exists; the Apex panel is labelled phase 2 and no token exists.
- First load shows **labelled example data** (34/40 pts loaded, 6 in triage) so the tank, leak pipes and replay tell their story immediately. Settings → "Start empty workspace" begins a real sprint; "Reset to example data" restores the demo.
- Forecast is a labelled estimate from intake rate and acceptance share; unestimated requests are excluded and named.

## Ship notes

- Single self-contained `index.html`, no build step, no external requests, no secrets.
- Rollback: revert the Side Door commit/PR; the rest of the portal is untouched.
- Portfolio tile on layyzee.github.io is gated on the owner's separate word and is not part of this ship.
