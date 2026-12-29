# IncidentOps

Incident timelines, blameless post-mortems and MTTR tracking — for when production has opinions at 2am.

**Live:** https://layyzee.github.io/scrum-master-career-portal/incidentops/

## What it does

- Track incidents with title, service, severity (SEV1–SEV4, defined in plain words), status, commander, and the lifecycle timestamps: started, detected, acknowledged, mitigated, resolved. Incidents are fully editable; times that run out of order are rejected in plain words.
- **Timeline** — each incident's detail view is built on that lifecycle spine, with the duration between each step and timestamped entries showing elapsed time since the incident started.
- **Needs attention** — open incidents and overdue post-mortem action items surface first, above the list.
- **Blameless post-mortem** per incident: summary, impact, root cause, what went well, what went poorly, where we got lucky — prompted toward systems and conditions, not people. Action items carry an owner, a due date and a status; overdue ones are flagged.
- **Follow-ups** — every open action item across all incidents, overdue first, so post-mortem promises don't quietly expire.
- **Reliability** — median and mean MTTR and median MTTA overall, by severity and by service, in plain tables that reconcile with the incident list.
- Copy or download any post-mortem as Markdown (timeline, durations, sections, action items), generated from the actual data, plus a copyable one-line stakeholder summary.
- Your incidents are saved in your browser (localStorage) and restored on your next visit. Nothing is uploaded anywhere.

## Method

All durations come only from the timestamps you enter, in whole minutes:

- **Time to detect** = started → detected
- **MTTA** (mean time to acknowledge) = detected → acknowledged
- **Time to mitigate** = detected → mitigated
- **MTTR** (mean time to resolve) = detected → resolved
- **Total** = started → resolved

Aggregates use resolved incidents only. An open incident never enters MTTR. A resolved incident missing a detected or resolved time is counted in the resolved total but excluded from the averages — a missing timestamp is shown as missing, never estimated. Medians are reported alongside means because one long incident can drag a mean a long way.

## Honest limits

- The shipped example incidents (an open SEV2, overdue action items, one record with a missing acknowledgement time) are labelled example data, not real incidents. Remove them with one click, or edit them into your own.
- Saving is in-browser only: no account, no backend, no sync between devices. Export the Markdown post-mortem if you need to move or share a record.
- The numbers are only as good as the timestamps entered. IncidentOps does no monitoring, paging or alerting — it records and learns from incidents, it does not detect them.

Built by Balaji Palani. Part of his portfolio at https://layyzee.github.io
