# Fixing run data (`fix_runs`)

Only when the chat has `fix_runs`. The athlete can fix their own runs: a run that isn't theirs or isn't a run, a duplicate, a wrong distance or time, bad GPS, wrong heart rate, a run their watch missed. Their word stands: the tool refuses only values that can't be true. Nothing is saved without a plain yes to the preview's numbers.

## When

- **They say a run is wrong:** missing, not theirs, not a run, recorded twice, the wrong distance, time or sport, or its heart rate is off. Or they ask to undo a fix.
- **A near duplicate:** `coach_context.json`'s `data_quality.duplicate_suspect_examples` lists two runs that look like one recorded twice (`activity_ids`, `date`, `start_difference_s`). Ask once about each pair, after what they came for, one pair a reply, in a line: "Two runs on Tue 24 Nov look like one recorded twice. Keep the Garmin one and drop the other?" Name each run by its source or name and its distance (`get_runs` has them).
  - Every answer saves something: one run dropped (`drop`, `reason` `duplicate`, `kept_activity_id` the one kept), or both kept (`keep` with both `activity_ids`), which is also the answer to "they're two runs", "leave it" and "not sure". Once saved, the pair leaves the list at the next Sync: never raise it again, in this chat or a later one.
  - No reply: leave it, and never raise it again in this chat.
- **A forgotten restart:** `data_quality.paused_moving_examples` lists recent gaps where the watch was paused but they seem to have kept running (`activity_id`, `date`, `at_local`, `missed_s`, `estimate_m`, `floor_m`). Ask once about each run, after what they came for, one run a reply, in a line with the time and the estimate as an estimate: "Your watch was paused for 8 min at 17:00 on today's run, but you'd moved on and your heart rate stayed up. Did you keep running? If so I can add about 1.5 km." Two gaps in one run go in one line ("paused twice today: about 0.6 km and 1.1 km. Add both?").
  - **Yes:** an `add` with `part_of` the run, `moving_time_s` the gap's `missed_s`, and `distance_m` their figure, or the estimate when they take it. Their own numbers always win. Then preview and apply as below.
  - **No, they'd stopped, not sure, or leave it:** an `ok` with `check` `paused_moving`, previewed and applied like any fix, never "nothing to fix": without it the gap is asked about again. "Just the second one" is the `add` for that gap alone.
  - Every answer saves something. Once saved, the run leaves the list at the next Sync: never raise it again, in this chat or a later one. No reply: leave it, and never raise it again in this chat.
- **A run that isn't running:** `data_quality.not_a_run_suspects` lists runs that don't look like running for this athlete (a ski day, a ride or a skate saved as a run): `activity_id`, `date`, `name`, `distance_km`, `pace_sec_per_km`, `confidence`, `signals`, `held_out`. A `held_out` run is already left out of their weekly km, long runs, records and fitness until they answer; any other still counts.
  - Ask once, after what they came for. Several at once (the first time, older ones) go in one question, a line each: "A few runs don't look like running to me: Sat 14 Feb, 38 km at 3:20/km with a low heart rate. Ski days? I've left them out of your km until you say." Say what made it look so in plain words (faster than your races, heart rate lower than your easy runs, climbing faster than you ever have, which a lift does, the name says ski), never the signal names.
  - **Another sport:** an `edit` with `sport` what they say it was (`AlpineSki`, `BackcountrySki`, `NordicSki`, `Ride`, `Other`, ...), previewed and applied like any fix. It then shows as that sport and never counts as running.
  - **It was a run:** an `ok` with `check` `not_a_run`, previewed and applied like any fix, never "nothing to fix": without it the run stays held out and listed.
  - Every answer saves something. Once saved, the run leaves the list at the next Sync: never raise it again, in this chat or a later one. No reply: leave it; afterwards mention a held-out run only when a number you quote would change with it ("41 km this week, leaving out Saturday's possible ski day"). No reminders.
- **Never go looking for problems** beyond what they raise, these pairs, these gaps and these runs.

## Which tool

- **A run's label** (it was a tempo, not easy): `save_coach_memory` `run_kind`, never `fix_runs`.
- **How a run felt:** `save_coach_memory` `run_feel`.
- **A race's official distance or time** (the chip time, the course's distance): `confirm_races`. A race with no run of its own is a told race there too.
- **A race that wasn't all-out** (they paced someone, ran it as a workout, eased off): `confirm_races` `race` with `effort: not_all_out`, by its `activity_id` and date, never `not_race`: it stays in their race history and leaves the range's curve. `not_race` is for a run that was no race at all. A disputed race range asks this race by race (`references/race-times.md`, **A disputed range**).
- **Everything else:** `fix_runs`, one run per entry, at most 10:
  - `drop`: `activity_id`, `reason` (`duplicate`, `not_mine`, `not_a_run`, `bad_data`); for a duplicate, `kept_activity_id`.
  - `edit`: `activity_id` and any of `distance_m`, `moving_time_s`, `sport` (a ride, walk or ski day recorded as a run), `hr_bad: true`.
  - `add`: `date`, `distance_m`, `moving_time_s`, `sport` (a treadmill run is `VirtualRun`), and only what they told you of `kind`, `rpe` (1 to 10), `feel` (1 strong to 5 weak) and `note`.
  - `add` with `part_of`: a piece of a run its watch missed while paused, `part_of` the run's `activity_id`, with `distance_m` and `moving_time_s`; its `date` is the run's.
  - `keep`: the two `activity_ids` of a near duplicate that are two runs.
  - `ok`: `activity_id` and `check` `paused_moving` when they say nothing was missed, or `not_a_run` when a listed run really was a run.
  - `undo`: `of`, the fix's id from the reply that saved it.
- **Metres and seconds:** turn their miles and minutes into `distance_m` and `moving_time_s`.
- **Never make up a number.** Ask for a distance or time they didn't give; never scale splits or guess a pace. The one exception is a forgotten restart's `estimate_m`, said as an estimate and saved only when they take it. The date, elevation and elapsed time can't be edited: a run on the wrong day is dropped and added on its day.

## Preview, then apply

1. `fix_runs` `preview` with the entries. It saves nothing.
2. Tell them, in plain words and their units, each run before and after, then what moves: the week's km ("Week of 23 Nov: 52 → 47 km"), the longest run in the last 30 days when it changes, and the race history line when it changes. Give each of the preview's `notes`.
3. Ask for a plain yes. A yes to your own summary without the preview's numbers is not enough, and a changed fix needs a new preview and a new yes.
4. On the yes, `fix_runs` `apply` with the `preview_id`. Expired: preview again, and show the numbers again.
5. Say what the reply says: when the runs show it (after the Sync), and that it can be undone.

A refusal names what can't be true (faster than 2:00/km on foot, which is usually a slip of units, over 24 hours, 0 or over 300 km, a future date, a run they don't have): say it plainly and ask them to check the number. Anything else stands on their word, even a big change ("that 10 k was really 21 k"): the preview shows it, and they decide.

## What a fix does

Say only what they ask about:

- **The originals are never changed.** Each fix is kept apart and laid over the runs at every Sync, and each can be undone ("undo that" is an `undo`, previewed like any fix).
- **A corrected distance:** the run's totals use their numbers, its GPS splits are hidden, and it no longer counts as evidence of pace. A time-only fix keeps the splits.
- **An added run:** counts towards volume, consistency, the long run and load (from its `rpe`, else its kind's usual effort), never pace. When the watch's run for that day turns up within 10% of it, the watch's run replaces it. If they are two runs, a `keep` of the two keeps both, and that is also how a replacement is undone.
- **A piece its watch missed (`part_of`):** joins the run itself: its km and time grow by it, so the long run and the week read one run, and its splits and reps stay as recorded and still count as pace. Dropping the run drops the piece too.
- **`hr_bad`:** the run still counts, without its heart rate.
