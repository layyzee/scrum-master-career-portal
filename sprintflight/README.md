# SprintFlight

Monte Carlo sprint forecasting from real throughput, so "when will it be done?" gets a probability instead of a shrug dressed as a date.

**Live:** https://layyzee.github.io/scrum-master-career-portal/sprintflight/

## What it does

- Enter your squad's throughput history — items completed per sprint, oldest first. Edit rows, add/remove sprints, or paste a comma/space-separated list (non-numeric entries are reported, not silently dropped).
- **When will N items be done?** — 50/70/85/95% confidence dates for a given number of remaining items, plus the chance of hitting an optional target date.
- **How many by a date?** — how many items fit before a target date at each confidence level. Higher confidence means a smaller, safer promise.
- Histogram and cumulative-probability charts drawn from the same trials as the table, a ±20% throughput sensitivity view, and a copyable stakeholder summary.
- Inputs are saved in your browser (localStorage) and restored on your next visit. Nothing is uploaded anywhere.

## Method

Each of 10,000 simulated futures builds future sprints by drawing at random, with replacement, from the throughput history you entered. Percentiles are read off those trials, so the charts and the table always agree. The random seed is fixed — the same inputs always give the same answer. Dates are sprint boundaries: start date plus whole sprints.

## Honest limits

- Resampling assumes the future resembles the past — same team, same kind of work, same definition of "done". A team change, a holiday sprint or a shift in item size breaks that assumption, and the forecast will not know.
- The shipped example squad (5, 12, 6, 13, 7, 4, 10, 8) is labelled example data, not a real team. Replace it with your own throughput.
- Short histories produce optimistic spreads: with fewer than four sprints the tool warns you, because the simulation can only repeat the values it has seen.
- Throughput counts items, not story points, and treats every item as equal. If your items vary wildly in size, split them or count something more uniform.
- Static page, no account, no backend. Saved inputs live only in the browser you used.

Built by Balaji Palani. Part of his portfolio at https://layyzee.github.io
