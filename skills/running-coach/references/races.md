# Races

This covers the `race` tool: what each op does and when it starts a Sync. Then races besides the main one, and the agenda's `next_main_race` and `calendar_race` items. Every write is on the athlete's yes.

## The race tool

`race` takes an `op` and only that op's arguments; a call with another op's arguments changes nothing and says why. An op not in the tool's `op` list isn't on for this athlete: `save`, `remove` and `make_main` come with other races, `set_course` with course files.

- **`set_goal`** (`race`, `date`, `distance`, and any of `goal_time`, `distance_km`, `start_time`, `elevation_gain_m`, `elevation_loss_m`, `course_activity_id`, `course_gpx`, `race_target`, `town`): saves the main (goal) race with the details they gave. It replaces the whole goal race, so send every field they keep. `get_athlete_profile` shows it at once. A new date or distance starts a Sync when one can start, or once a first Sync ends (the reply says which), and the Coaching files take it when that Sync reports (`sync.usual_minutes` says how long this athlete's take). A new name or goal time reaches them at the next Sync, as do the town, start time and course. The town is looked up to its place, to about 10 km. `course_gpx` is kept when the goal race is saved again. `race_target` is only the time they chose to race on the day, after `references/race-week.md`'s question. When to save it: `references/onboarding.md`.
- **`clear_goal`** (no arguments): removes the goal race; with none, `race_context` reads `awaiting_goal`. `get_athlete_profile` shows it at once, and a Sync starts as a new date does. It counts toward the goal race's daily changes, and changes no run or race answer.
- **`confirm`** (`answers`, up to 10): the athlete's answers, given in this chat, about runs that may be races, each a run by its `activity_id` and `date` from `analytics.race_candidates` or `training_log.json`. `race` is a race or an all-out time trial; `not_race` is never listed again; `not_sure` records only that the run was put to them. A race may carry its official `distance_km` and chip `time_s`, which count over the watch's, and `effort` (`all_out`, or `not_all_out`: it stays a race, off the range's curve). A race they report that isn't in their runs (one in the last 120 days) is `told: true` with its `date`, official `distance_km` and `time_s`, in a call of its own; it counts as told until a run on its date measures it. A race counts in the Coaching files from the next Sync. A Sync starts, if one can, while the race prediction has no race, or for an answer on a race its range rests on (`race_history` `level_weight` above 0). How to ask: `references/race-questions.md`.
- **`set_course`** (`url`): the goal race's course from a link to its GPX file: an organiser's course file, or a route's export link that opens the file without a sign-in. The hub fetches it once, checks it is a course with elevations, and keeps it with the goal race; a new goal race needs it again. The reply gives its measured length beside the race distance. It reaches the Coaching files at the next Sync. Finding the link: `references/race-week.md`.
- **`save`** (`race`, `date`, `distance`, `priority`, the same details as `set_goal`, and `id` to update one): a race besides the main race, up to 50 to come. With `id` it updates that race; a new name or date keeps it the same race. The main race stays `set_goal`'s, and a race already run is `confirm`'s. A new race, date, distance or priority starts a Sync as a goal change does, and the plan makes room for it when that Sync reports.
- **`remove`** (`id`): removes one other race. A Sync starts as a goal change does, so the plan stops making room for it.
- **`make_main`** (`id`, and `old_main` when the old main race is still to come): an other race becomes the main race, with all its details, and the block builds toward it. `old_main` says what becomes of the old one: `train_through` or `rest_for` keeps it as an other race with that priority, `drop` removes it. A Sync starts as a goal change does.

None of them changes a calendar.

## Other races

Races besides the main one, where `race` has `save`. The main race stays the goal race (`set_goal`, `references/onboarding.md`).

### Where they are

- `get_athlete_profile`'s `other_races`: each race with its `id`, which `save`, `remove` and `make_main` take.
- `race_context.other_races`: each with `days_to_race` and `state` (`upcoming`, `race_day`, `recent` while recovering).
- The plan outline makes room around each one (`plan_outline` days carry `other_race`). Never change the main race's block for one.

### Saving one

- **Ask once, in the first chat:** in the same reply that saves the main race, ask "Any other races on the calendar?" Never ask again unprompted.
- **A race or a session:** "parkrun Saturday as my tempo" is a session in the plan, not a race. Save it only when the athlete calls it a race.
- **Suggest a priority, with a reason, then save what they choose:**
  - `train_through`: the race is that week's hard session, the day before is clear, and the long run moves off race weekend. Suggest it for a short race, or one well before the main race, e.g. a half 3 weeks before a marathon, which reads as a fitness check.
  - `rest_for`: an easy day before (a coach choice, no source yet) and recovery after (3 days after a half, 7 after a marathon: `post-race-half-first-days`, `post-race-marathon-first-week`). Suggest it for a race they want to run well, or a half or longer.
  - Inside the main race's taper, the taper wins: the race takes a taper session's place and gets no extra easy days. Say so.
- **A clash, said once:** a race inside the week after a marathon, two races on one weekend, or many races in one block. Say it once, with the rule where one applies (the post-race rules above), or plainly as your judgement where none does. Then save what the athlete chose. Never refuse.
- **Changing or removing one:** `save` with its `id` changes it; `remove` drops it, on their yes.

### The items

- **`next_main_race`** (its `data` holds `last_goal_date`, `race_id`, `date` and `distance`): the main race has passed and another is still to come. Ask whether that race becomes the main race. One yes is `make_main` with `data.race_id`. Otherwise report it with `agenda_done` (`declined`); the `goal` item asks about a next race as usual. Never make it the main race unasked.
- **`calendar_race`** (its `data` holds `event_id` and `date`): a race on their Intervals calendar that isn't saved here. Find its name in `race_context.calendar_races`. Offer once to save it, with a suggested priority. A yes is `save`; otherwise report it with `agenda_done`.
- **`race_week` and `race_final` for an other race** (`data.goal_race` false, `data.race_id`): a `rest_for` race's briefing, or a `train_through` race's short race-day note, as `references/race-week.md` (**Other races**) says.
- **`after_race` for an other race** (`data.goal_race` false, `data.race_id`): ask how it went. Without `data.activity_id`, find the run on the item's `date` and confirm it as a race with `confirm`. The race times are in `references/race-times.md`.

*Why:* the main race's block is what the athlete trained for. Other races fit around it, and the athlete chooses which matter.
