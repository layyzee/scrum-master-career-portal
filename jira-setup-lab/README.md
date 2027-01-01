# Jira Setup Lab

Design a Jira project setup — workflow, board, fields, permissions, notifications, JQL filters and automation — and let a validator warn you about the classic admin mistakes *before* you configure anything in real Jira. Then export an implementation blueprint and build it in that order.

**Live:** https://layyzee.github.io/scrum-master-career-portal/jira-setup-lab/

## What it does

- Start from a template (Scrum software team, Kanban support, Service desk) and edit everything: workflow statuses/transitions on a canvas (diagram or text), board columns with WIP limits, work types and fields, a role permission matrix, notification events, saved JQL filters, and trigger → condition → action automation rules.
- A live validator (14 checks) pins numbered faults on the exact node, column or cell that is wrong — too many statuses, orphan statuses, no path to Done, anyone-can-close, missing WIP limits, unmapped statuses, field sprawl, permission grants to everyone, ownerless automation, notification noise, unbounded JQL. Fixing a fault clears its pin and the health score counts up.
- A 60-second guided demo walks the seeded example from 80/100 (two deliberate faults) to 100/100.
- Export the blueprint as Markdown, a clean A4 print view, or JSON. Share a setup as a link that carries the whole design in the URL. Edits save in your browser (localStorage); nothing is uploaded.
- Each module is tagged with its ACP-120 (Jira Administration for Cloud) exam domain, so the tool doubles as study practice.

## Honest limits

- This is a **design tool only**. It does not connect to, read from, or change any Jira site, and it is **not affiliated with Atlassian**. The blueprint is a checklist you implement manually in Jira.
- Validator rules are guidance from published Jira admin practice, not gospel — a regulated 10-status workflow can be right. The score is a checklist result, not a certification.
- The seeded "Northwind Payments" setup is labelled example data with two deliberate faults, not a real team.
- Static page, no account, no backend, hosted free on GitHub Pages. Saved setups live only in the browser you used; export or share a link to keep a copy.

Built by Balaji Palani. Part of his portfolio at https://layyzee.github.io
