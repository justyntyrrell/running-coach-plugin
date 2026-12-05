# Other races

This covers races besides the main one: saving them with `save_race`, `remove_race` and `make_main_race`, and the agenda's `next_main_race` and `calendar_race` items. Only where those tools are in the chat. The main race stays the goal race (`set_goal_race`, `references/onboarding.md`).

## Where they are

- `get_athlete_profile`'s `other_races`: each race with its `id`, which the three tools take.
- `race_context.other_races`: each with `days_to_race` and `state` (`upcoming`, `race_day`, `recent` while recovering).
- The plan outline makes room around each one (`plan_outline` days carry `other_race`). Never change the main race's block for one.

## Saving one

- **Ask once, in the first chat:** in the same reply that saves the main race, ask "Any other races on the calendar?" Never ask again unprompted.
- **A race or a session:** "parkrun Saturday as my tempo" is a session in the plan, not a race. Save it only when the athlete calls it a race.
- **Suggest a priority, with a reason, then save what they choose:**
  - `train_through`: the race is that week's hard session, the day before is clear, and the long run moves off race weekend. Suggest it for a short race, or one well before the main race, e.g. a half 3 weeks before a marathon, which reads as a fitness check.
  - `rest_for`: an easy day before (a coach choice, no source yet) and recovery after (3 days after a half, 7 after a marathon: `post-race-half-first-days`, `post-race-marathon-first-week`). Suggest it for a race they want to run well, or a half or longer.
  - Inside the main race's taper, the taper wins: the race takes a taper session's place and gets no extra easy days. Say so.
- **A clash, said once:** a race inside the week after a marathon, two races on one weekend, or many races in one block. Say it once, with the rule where one applies (the post-race rules above), or plainly as your judgement where none does. Then save what the athlete chose. Never refuse.
- **Changing or removing one:** `save_race` with its `id` changes it; `remove_race` drops it, on their yes.

## The items

- **`next_main_race`** (`data.last_goal_date`, `data.race_id`, `data.date`, `data.distance`): the main race has passed and another is still to come. Ask whether that race becomes the main race. One yes is `make_main_race` with `data.race_id`. Otherwise report it with `agenda_done` (`declined`); the `goal` item asks about a next race as usual. Never make it the main race unasked.
- **`calendar_race`** (`data.event_id`, `data.date`): a race on their Intervals calendar that isn't saved here. Find its name in `race_context.calendar_races`. Offer once to save it, with a suggested priority. A yes is `save_race`; otherwise report it with `agenda_done`.
- **`race_week` and `race_final` for an other race** (`data.goal_race` false, `data.race_id`): a `rest_for` race's briefing, or a `train_through` race's short race-day note, as `references/race-week.md` (**Other races**) says.
- **`after_race` for an other race** (`data.goal_race` false, `data.race_id`): ask how it went. Without `data.activity_id`, find the run on `data.date` and confirm it as a race with `confirm_races`. The race times are in `references/race-times.md`.

*Why:* the main race's block is what the athlete trained for. Other races fit around it, and the athlete chooses which matter.
