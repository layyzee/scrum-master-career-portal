# StandupCopilot

60-second async standups: today's board shows who has checked in, who hasn't,
who is on leave, and which blockers still need an owner — readable in ten seconds.

**Live:** https://layyzee.github.io/scrum-master-career-portal/standupcopilot/

## How it works

- **Check-ins** — each team member adds yesterday / today / blockers for a date.
  Saving again for the same person and day edits that entry instead of duplicating
  it. An optional 60-second timer guides the update; it does not enforce anything.
- **Voice** — where the browser supports speech recognition, dictation fills the
  field you last tapped. Where it doesn't, the app says so plainly and typing
  always works. Voice is not recorded or stored.
- **Blockers routed** — a blocker typed in a check-in stays visible there until
  it is promoted to a tracked blocker with an owner, raised-by, raised date and
  status (Open / Waiting / Resolved). Age in days is computed from those dates
  and stops at the resolved date. Unowned and untracked blockers are flagged
  in words, oldest first.
- **Digest** — Markdown and plain-text digests for Slack/Teams are generated
  from the actual board entries: checked in x/y, missing members named, on-leave
  separated, blockers with owners. The counts reconcile with the board because
  both come from the same entries.
- **History** — participation counts and last check-in per member over 7, 14 or
  30 days, computed from the entries. No invented metrics.

## Honest limits

- The team you first see is a **labelled example** spanning five days — replace
  it with yours in Team, or clear it entirely.
- Data **saves in this browser only** (localStorage). It is a single-browser
  tool, not multi-user sync: teammates do not see each other's entries unless
  the digest is shared with them.
- Voice dictation depends on browser support and microphone permission; it was
  not microphone-tested before shipping. Typing is the always-available path.
- There is no AI summarisation — the digest is assembled from what people typed.
