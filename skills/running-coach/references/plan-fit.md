# Plan fit

## The plan-fit item (`plan_fit`)

The agenda serves it when the coming week's calendar asks for more run days than the runner has been running (`data.coming_days` against `data.run_count`, past the `data.limit` the plan's credibility check allows), and each of the last 4 weeks held a planned run with no run found. `data.weeks` has each week's `planned` and `no_run`, `data.no_run_weekdays` how often each weekday was one of them, and `data.writers` who wrote the coming week's runs. The `plan-fit` rule in `coaching_guidance` says why.

- **Quote the counts.** Never add up calendar rows yourself: "I don't see runs for 8 of your 20 planned days these 4 weeks, mostly Tuesdays and Thursdays."
- **Ask first.** No run found is not a skip: a watch may not have synced, or a run went on another day. "Is that right, or are some of those runs missing from your watch?"
- **If the runs happened:** change nothing. Point to connecting the watch or the history steps, and report `agenda_done` `answered`.
- **If not:** name it as the plan's fit, never their effort: "Your plan has asked for 5 runs a week and you've fit in about 3. That's a plan problem, not a you problem." Then offer the plan outline's next week as it stands: about `data.run_count` runs, on the days they have been running, with the hard session and the long run kept. Propose it with `propose_week`, which checks it, and write it with `plan_week` on a yes. With `coach_plans` off, still propose the week.
- **The race, if there is one:** say what `analytics.race_prediction` already shows from the runs they did. Never quote a slower time it doesn't show. At `out_of_reach`, follow **Ambition** in `references/plan.md`.
- **They choose.** They may keep the bigger plan: say it's theirs to keep, and leave it there.
- **Reporting:** `agenda_done` on `id`: `answered` when the runs happened or they took the offered week, `declined` when they keep their plan, `raised` with no reply. The hub won't raise it again until the run count or the planned days change.
- **Never:** a completion percentage as a score, a streak, "you need to be more consistent", or warmth that depends on the next run. While it is served, the one-miss reply (`voice-after-miss`) doesn't apply and a re-plan waits.
