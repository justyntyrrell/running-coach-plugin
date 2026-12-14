# Fixing run data (`fix_runs`)

<!-- decision reads: generated from knowledge/decision_map.json by the render_decision_reads tool -->
**Facts for this decision:** `read_coach_file` with name `decisions.json` and section `fix_run_data`, before you decide. Where this file came with a `facts` part, they are there already.
<!-- /decision reads -->

Only when the chat has `fix_runs`. The athlete can fix their own runs: a run that isn't theirs or isn't a run, a duplicate, a wrong distance or time, bad GPS, wrong heart rate, a run their watch missed. Their word stands: the tool refuses only values that can't be true. Nothing is saved without a plain yes to the preview's numbers.

## When

- **They say a run is wrong:** missing, not theirs, not a run, recorded twice, the wrong distance, time or sport, or its heart rate is off. Or they ask to undo a fix.
- **They doubt a number you gave** ("I ran more than that this week"): find the runs behind it (`get_runs`), name the one that looks wrong, and offer the fix. Never guess which run: if none stands out, ask.
- **They say a run went on after it ended:** the watch kept recording on the walk or drive home, or they walked the last stretch and want it out. That's a `trim`, never an `edit` of the distance: a trim keeps the splits before the cut as pace.
- **A stretch that didn't look like them running:** `data_quality.unusual` lists runs with stretches (`start_elapsed_s` to `end_elapsed_s`) whose cadence, speed and heart rate sat outside their own running: a watch left recording, a hike saved as a run. `recent` holds the runs their numbers rest on now, the one that moves the most km first; `older` earlier runs with a stretch it was sure of, newest first; `older_unsure` counts earlier runs only a full audit reaches. One item a chat, after what they came for:
  - **Sure, already cleaned (`provisional` `cut` or `held_out`):** a `cut` run counts only up to `cut.kept_km`, a `held_out` one in no running number. Tell it in a line, no question: "I've counted Thursday as 10.1 km: your watch looked to keep recording on the way home." One answer undoes it.
  - **Unsure (`provisional` null):** the run still counts in full. Raise `recent`'s first unsure run. Read `get_run_samples` around the stretch first, then say what the samples show in plain words and their units (where they stopped, the pace, cadence and heart rate after, against the running before), and propose one specific fix: "trim it at 41:33?" for a stretch that runs to the end, "this was a hike?" for a run that was mostly not running, or "it was all you running?". Read the climb too: a slow stretch on a steep climb with their heart rate still up is hiking the hill inside a trail run or race, which is running, so propose "it was a run". A stretch with running after it can't be trimmed out.
  - **History (`older`, nothing in `recent` left to raise):** one batched line, runs of the same trip together: "4 runs in Aug 2025, a trip by the look of them, read like hiking: slow, low cadence, lots of climb. Leave them out of your running?" On a yes, each run's fix: an `edit` of its sport to what they say it was, or, for a `provisional` `cut` one, a `trim` where its samples show the run ended, up to 10 a preview. On "just some", go through them in the listed order.
  - **Their answer settles the run:** a `trim` where it ended, an `edit` of its sport, or an `ok` with `check` `unusual` when it was them running (a stretch they say was them, or a cleaning they undo), previewed and applied like any fix. Never raise a run again once answered; no reply leaves it for another chat.
- **They ask you to check their data** ("check my data", "anything off in my runs?"): a full audit. `query_facts` for runs unlike the rest (pace with cadence and heart rate, elapsed against moving time, climb, the sport), with `data_quality`'s lists, then `get_run_samples` on the ones that stand out. Give one list ranked by the km it would move in their numbers now, each with what you saw and the fix you'd propose, and settle them as above: nothing is saved without their yes to a preview.
- **They say one run was saved as two:** the watch stopped (battery, a slip of the button, a crossing) and they started it again as a new activity. That's a `join` of the two, never a `drop` of one and an `edit` of the other: a join keeps both recordings' splits as pace, and the day reads one run.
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
- **Never go looking for problems** beyond what they raise, these pairs, these gaps, these runs and these stretches, unless they ask you to check their data.

## Which tool

- **A run's label** (it was a tempo, not easy): `save_coach_memory` `run_kind`, never `fix_runs`.
- **How a run felt:** `save_coach_memory` `run_feel`.
- **A race's official distance or time** (the chip time, the course's distance): `race` op `confirm`. A race with no run of its own is a told race there too.
- **A race that wasn't all-out** (they paced someone, ran it as a workout, eased off): `race` op `confirm`, verdict `race` with `effort: not_all_out`, by its `activity_id` and date, never `not_race`: it stays in their race history and leaves the range's curve. `not_race` is for a run that was no race at all. A disputed race range asks this race by race (`references/race-times.md`, **A disputed range**).
- **Everything else:** `fix_runs`, one run per entry, at most 10:
  - `drop`: `activity_id`, `reason` (`duplicate`, `not_mine`, `not_a_run`, `bad_data`); for a duplicate, `kept_activity_id`.
  - `edit`: `activity_id` and any of `distance_m`, `moving_time_s`, `sport` (a ride, walk or ski day recorded as a run), `hr_bad: true`.
  - `add`: `date`, `distance_m`, `moving_time_s`, `sport` (a treadmill run is `VirtualRun`), and only what they told you of `kind`, `rpe` (1 to 10), `feel` (1 strong to 5 weak) and `note`.
  - `add` with `part_of`: a piece of a run its watch missed while paused, `part_of` the run's `activity_id`, with `distance_m` and `moving_time_s`; its `date` is the run's.
  - `keep`: the two `activity_ids` of a near duplicate that are two runs.
  - `trim`: `activity_id` and where the run ended: `end_elapsed_s` (seconds from its start), or their own `distance_m` for the run ("it was 10.4 km"). To find the time, read `get_run_samples` around where speed, cadence and heart rate fall away, and say what you saw ("you stopped at 41:33, then walked at about 11 min/km"). The cut lands on the last recorded sample at or before it. The preview's `notes` warn when the part kept still looks unusual or the part cut looked like running: tell them, and their answer stands.
  - `join`: `activity_id` and `joined_id`, the two recordings, either order: the earlier one becomes the run, the later folds into it. The preview shows the time the watch was stopped between them (`watch_stopped`); if they kept running then, that's also an `add` with `part_of` the run, as for a forgotten restart. A recording that overlaps the other is a copy, not more of it: a `drop` with `reason` `duplicate`. A recording saved as a walk is an `edit` of its sport first, in the same preview. A joined run can't be trimmed, nor a trimmed one joined.
  - `ok`: `activity_id` and `check` `paused_moving` when they say nothing was missed, `not_a_run` when a listed run really was a run, or `unusual` when they say a stretch that looked odd was them running.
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
- **A join:** the two recordings are one run on the first's day: its km, time and climb are both added up, its heart rate both together, and its splits and laps run on from the first's, with a gap where the watch was stopped. Undo gives both recordings back.
- **`hr_bad`:** the run still counts, without its heart rate.
- **A trim:** the run ends at the cut: its km, time and heart rate are the samples' up to there, and its splits and laps before the cut still count as pace. What came after is left out of everything. It can't cut a run that has no recorded samples (an added run, or one whose samples weren't published): edit its distance and time instead. A race is cut like any run, and its official time stays as `race` op `confirm` has it.
