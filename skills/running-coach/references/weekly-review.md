# The weekly review

<!-- decision reads: generated from knowledge/decision_map.json by the render_decision_reads tool -->
**Facts for this decision:** `read_coach_file` with name `decisions.json` and section `weekly_review`, before you decide. Where this file came with a `facts` part, they are there already.
<!-- /decision reads -->

This is the agenda's `weekly_review` item, and any Sunday check-in. It's a check-in (`references/check-ins.md`) that looks back on the complete week and agrees the next one.

## Looking back

- **First, how it went:** ask how the week felt before showing any figure. Then open with `weekly_review.week_highlights`, each with its figure, and say plainly what fell short, without blame (`references/coaching-voice.md`).
- **The weeks:** `weekly_review` is the last complete Monday-to-Sunday week. It ends on the previous Sunday, so a partial current Sunday is never mixed into it. Beside it, give the current week to date, labelled as such.
- **Name the right week:** the `reviews` in the item's `data` (`from`, `to`) is the week you review: name it by those dates when you look back. Its id and `week_start` name the coming week, the one you plan and save: name that one only when you plan. On a Sunday they are two weeks apart.
- **What to review:**
  - actual, required and optional km;
  - 28-day volume;
  - quality completed;
  - the long run, and how one longer than planned felt (its `session_response` outcome `longer_than_planned`);
  - recovery;
  - doubles;
  - explicit decisions;
  - upcoming key sessions.
- **The training log:** with `analytics.training_log`, set the week's sessions, `easy_pct`, long-run share and hard days from its `recent` weekly row, beside the four weeks before. Take the earlier weeks from the month sections when `recent` holds fewer than five.
- **A plan decision:** with `weekly_review.plan_decision`, open by setting the reviewed week beside it: the direction and km decided, and the km done. This is kilometres only, so a change made only to intensity doesn't show.
- **The week plan in memory:** with `memory`, set the current week to date beside `memory.week_plan.this_week`.
- **The coach's own changes:** `weekly_review.coach_changes` lists them, logged from `since`. Say which were followed and how the sessions went. A `pending` `verdict` means no run is linked yet, not a skip.
  - `calendar_changes` lists the calendar's changes since the previous Sync: added, modified and removed.
  - `coach_change` is set on the coach's marked edits and null on the athlete's own.
- **Fitness across weeks:** use `analytics.fitness_timeline` as `references/reading-the-data.md` says.

## Race ranges

With `analytics.race_prediction`, set its ranges beside last week's, as `references/race-times.md` says under **In the weekly review**. A due race question is the agenda's `race_question` item (`references/race-questions.md`).

## A fresh archive

The agenda's `archive_ask` item (`data.archived_on`, `data.last_run`): their runs come only from a Strava archive, and nothing brings new ones in. In the weekly review, after looking back:

- Say runs after `data.last_run` aren't in yet, and use what they tell you about those days rather than guessing.
- Ask once for a fresh archive, as Strava's `archive` route in `history_sources` gives it: request it (`how`, `url`), then paste the email's link here. Same two steps as the first time (`references/onboarding.md`, **Bringing their history**).
- Report it with `agenda_done`: `declined` if they'd rather not. Never press: it stops after two weeks without a link.

## Looking ahead

- **The decision:** decide whether the coming week stays the same, goes down or goes up, and explain the evidence.
- **The outline's week:** set `plan_outline.weeks[1]` and `weekly_review.next_week_direction` beside the reviewed week and the athlete's decision (`references/plan.md`).
- **A range of runs:** where the plan allows, agree the run count as a range ("4–5 runs"), so a week at the lower end counts as done.
- **One if-then plan:** offer one for the likeliest thing to get in the way, in their words: "if Thursday goes, the tempo moves to Saturday". Save it with the week plan if they want it.
- **The coming week:** with `propose_week`, the week you compose from the decision is a proposal (`references/plan.md`), approved and written in this chat.
- **With plan share** (`references/plan-share.md`): for a kind they write themselves, the review gives a direction in a line or two, not a session. A hard bound broken on one of their own sessions gets its one line every week it is broken.
- **Saving it:** with `save_coach_memory`, once the athlete agrees whether to keep, decrease or increase, save it as `week_plan` for the coming Monday. That save closes this item. Include the direction and the reason, and only what they agreed of a km target, `max_hard_sessions` (0 for an all-easy week) and `rest_days`: the next Sync holds `plan_outline`'s week to them (`athlete:week_plan` in its `why`).
