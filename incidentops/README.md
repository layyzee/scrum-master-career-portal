# IncidentOps

Calm command for bad nights. One incident, one timeline spine: declare, assign commander/comms/tech lead, post status updates, resolve into a blameless postmortem with owned follow-ups.

**Live:** https://layyzee.github.io/scrum-master-career-portal/incidentops/

## What it does

- **Active incident command view** — timeline spine (alerts, acknowledgements, notes, status updates), roles rail, on-call, matching runbook.
- **Declare / update / resolve** flows with a severity matrix; resolving auto-drafts an editable postmortem.
- **All incidents** list with search and keyboard triage (J/K, C declare, U/E update, R resolve, Cmd+K palette).
- **On-call** schedule with escalation policy, **runbooks** with step check-off, **metrics** (MTTR/MTTA by severity and service) computed from the incident data.
- Copy incident summary or postmortem as text.
- Edits persist in your browser (localStorage); reset demo data from the Landing view. Nothing is uploaded.

## Brand

Timeline-spine mark: black rounded square, white spine, one red node (the alert), two white nodes (response, resolution). Porcelain light / true-black dark, General Sans. Favicon and OG in `assets/`.

## Honest limits

- Shipped incidents are labelled example data, not real incidents.
- Paging, Slack, status-page and alert integrations are mock — labelled as such in the UI. No backend, accounts or sync; saving is in-browser only.
- Team pricing on the Landing view is mock; checkout is not live.

Built by Balaji Palani. Part of his portfolio at https://layyzee.github.io
