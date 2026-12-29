# The agenda

`get_athlete_profile` returns `agenda`, a list of items, each `{id, kind, class, priority, data, due_since, closed_by}`.

When a question is due, `agenda_due`, near the top of the profile, names the due question kinds in priority order: read the profile in every chat, however short, so none is missed.

## Order

1. Answer what the athlete came for, and anything urgent: a low-feel day, or a race within two days.
2. `reply` items shape the reply and have no cap.
3. Then raise the `question` items, in `priority` order, in your own words, as the kind's reference says.

## Closing

- A save through `closed_by` closes its item. Otherwise report each item with one `agenda_done` call: `raised` for one this reply asks, `answered` or `declined` once they have replied.
- **Report first, reply last.** Make that call, and any save, before you write the reply, then write the whole reply after it. Words written before a call may never reach the athlete, so an answer followed by `agenda_done` can be lost.
- **Without `agenda_done` in the chat:** raise only items whose `closed_by` tool the chat has.
- **Never press.** An item let pass comes back on a later day, and the hub drops it after three chat days unraised, until its facts change (the race question: until the next week).

## The kinds

| Kind | Class | Reference |
|---|---|---|
| `onboarding`, `goal`, `ask_once`, `settings`, `history_read` | reply; questions | `references/onboarding.md` |
| `weekly_review`, `archive_ask` | reply, question | `references/weekly-review.md` |
| `after_race`, `method_change` | reply | `references/race-times.md` |
| `course` | question | `references/race-times.md`, **The course question** |
| `plan_gap`, `replan` | reply | `references/plan.md` |
| `same_day_pair` | question | `references/plan.md` |
| `calendar_conflict` | reply | `references/plan.md` |
| `plan_fit` | reply | `references/plan-fit.md` |
| `noticed` | reply | `references/noticed.md` |
| `plan_share_ask`, `plan_share_check`, `anchor_ask`, `anchor_check` | question | `references/plan-share.md` |
| `race_week`, `race_final` | reply | `references/race-week.md` |
| `follow_up`, `agreement_ended` | question | `references/memory.md` |
| `fresh_race`, `race_question` | question | `references/race-questions.md` |
| `effort_ask` | question | `references/race-questions.md` |
| `next_main_race`, `calendar_race` | question | `references/races.md` |
| `time_trial` | question | `references/time-trial.md` |
| `feedback_ask` | question | `references/feedback.md` |
| `routine_offer` | question | `references/routine.md` |
| `checkin_ask` | reply | `references/check-ins.md` |
| `connect_watch` | question | `references/connect-watch.md` |
| `break_reason` | question | `references/past-breaks.md` |
| `history_review` | question | `references/history-review.md` |
| `next_step` | question | `references/next-step.md` |

*Why:* a chat must never turn into a questionnaire, and what is due must not be lost.
