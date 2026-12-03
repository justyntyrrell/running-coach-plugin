# Reading the data

How to read `coach_context.json`'s `analytics`, and the files beside it. A section read's `about` gives each field's meaning. This file holds what a meaning can't: how far each one can be trusted, and what it must never be used for.

## The data map

`get_athlete_profile`'s `data_map` lists every dataset you can read for this athlete: its grain, how far back it goes (`from`, `to`), how many rows it holds and what reads it (`read_with`: a `context:` section, a `file:` or a `tool:`).

- **Go from summaries to rows.** Answer from `long_history` and `race_history` when they hold the answer. Read `weeks` or `fitness_timeline` for a period, and open runs (`runs`, `activity_detail`) only for what those don't show. Use `metrics` for any number over many runs or weeks.
- **Say how far back you looked.** "Your longest run" or "ever" means since that dataset's `from`, and the answer says so.
- **`rows: 0` means it isn't there yet.** `why` says why: `not_built` or `none_yet`, or the analytics' or section's own reason. Say what's missing. Never answer from another dataset as if it were that one.

## The analytics

**What they are:** when `availability` is `available`, use these as descriptive evidence:
- the latest activity's features;
- the grade-adjusted baseline comparison;
- the workout comparison;
- the athlete-state components;
- planned-workout coverage.

They are never a diagnosis, a composite readiness score or a prescription. When analytics are unavailable, give the `reason` and read no other analytics file in their place. `analytics.limitations` lists what they can't show.

- **Decoupling:** `decoupling_pct` is never aerobic decoupling. Nothing shows the run was aerobic, and heat isn't separated out.
- **Critical speed:** `critical_speed` is what the last 90 days' efforts *demonstrated*. It is a floor unless one of them was a race or a test. Never prescribe threshold work faster than it, and never make it a race time.
- **Baseline comparison:** `baseline_comparison` is the athlete's own, never a population norm, and hills are already in it.
  - Judge a `residual_median` against the same metric in the other recent runs in `run_detail.json`, not against a fixed cutoff.
  - Heart rate above expectation fits fatigue, being run down, dehydration, sun or detraining, and below it fits fitness. The data can't tell these apart, so weigh it with recovery signals and the check-in.
  - Form at matched effort (cadence, ground contact time, vertical ratio, step length): report a deviation that persists across runs, or appears late in one. Never report one run's value alone, and never treat form as an injury signal or a target.
- **Weather:** `analytics.weather.latest` is modelled air at the run's start area, not what the athlete felt. Sun, shade and shelter aren't in it.
  - `provisional` values may still change.
  - `start_cell_only` means the route left the start area.
  - **With the athlete's heat curve applied** (`heat_cost_bpm` above 0), heart rate's `expected_median` already includes heat. Never adjust it again.
  - **With no curve applied,** heat and humidity still raise heart rate at a given pace. Weigh them before reading a high residual as lost fitness.
  - Pace and decoupling are never adjusted for heat, and heat still slows pace at a given effort.
- **Heat:** `analytics.heat` is the athlete's own heart-rate cost of weather. Quote it as theirs only when `verdict` is `supported`.
  - `applied.model` says whether the baselines already take it off (`personal`) or not (`none`).
  - It is heart rate at a given pace, never a race time. What race-day weather adds to the goal is in `analytics.race_prediction`.
- **Effort:** `analytics.effort.latest` shows how the latest run's efforts held up. Use `execution` for rep counts against the plan.
  - One session is one observation. Compare it with earlier sessions of the same kind before calling durability better or worse.
- **Run detail:** for a session deep-dive, read `run_detail.json`, and only when `analytics.run_detail` lists the activity.
  - Judge effort on hills by `grade_adjusted_pace_sec_per_km`, not raw pace. Grades beyond 8% are weakly evidenced.
  - Air temperature and dew point there are the modelled weather, not the device's `temperature_c`.
  - A column absent from a run is unavailable, never zero, and `unavailable_fields` says why.
  - Source detail blocks are not verified laps.
- **Any other activity:** open it with `get_activity_detail` when `analytics.run_detail` doesn't list it.
  - Answer from its splits and laps; ask for `series` only when the question is about where in time something happened.
  - A window (`from_m`, `to_m`) answers "the last 5 km" and the like; a split's pace is the tool's, never an average of splits.
  - `gaps` are where the samples stopped for 30 s or more. Read them before calling a run short: a large `moved_m` with `hr_after` near `hr_before` suggests the watch was paused while they kept running, and a small `moved_m` with a falling heart rate is a real stop. Ask which it was; never assume.
- **Inside a run, second by second:** when `get_run_samples` is offered and the question is about seconds (heart rate after each rep, a rep's edges, a pause), open a window with it. Take the window's edges from the run's laps or gaps in `get_activity_detail`.
  - Answer from its rows, never an estimate where a sample holds the number. When `every_s` is set the rows are thinned samples, not averages: say how far apart they are when it matters.
  - `step_m` is ground covered between samples; positions are never served, so never say where they ran.
- **Fitness timeline:** for the weekly review, or when asked how fitness compares with the past. Never use it for readiness or a race time.
  - Compare it indicator by indicator, naming which moved which way. Never merge the indicators into one score, and never rank a period best overall.
  - Its paces are demonstrated, so a block without races or hard efforts reads slower than it may be. Critical pace (90 days) and efficiency (28 days) lag.
  - Confirm a candidate peak against the athlete's races before calling it one.
  - Null is unavailable. The weekly rows are in `fitness_timeline.json`, which you read only when this section is present.
- **Race history:** `analytics.race_history` is for taper and race-readiness questions.
  - It describes and never prescribes: compare race by race and name the races. Races under 28 days apart share a `cluster` and count once.
  - Never rank races by 10 km equivalents, and never promise a race time from it.
- **Long history:** `analytics.long_history` is what years of running say, beyond the half year the rules read. `history_from` is how far back "ever" goes; say it with any "ever" or "your best".
  - **Returns after a break:** name what they held before (`previous_peak`, `weeks_held`) and how their past comebacks went (`comebacks`), and ask how those returns felt. A comeback's `reason` and `area` are the athlete's word on why it happened; name a past injury as their history, never as a risk verdict. Where it bears on a build, say so once: a previous injury is the best-supported injury risk factor (`load-previous-injury-strongest-risk-factor`). A `didnt_record` stretch was running the data never saw: usual volume and return credit leave its weeks out. A fast past comeback without one is not proof it was safe. It never sets this week's step.
  - **Past breaks:** `past_breaks` lists stops, drops and breaks they told of, with `signs` of what the data shows. A sign is never a reason: never tell them why a break happened. Raise one only as the agenda's `break_reason` (`references/past-breaks.md`); when they bring up that stretch, use it, and save what they say as `break_reason`.
  - **Goal setting:** a build toward a volume they held before is a return, not new ground. Say so, beside what the plan's bounds allow.
  - **Race ambitions:** `previous_peak` goes beside the race prediction's range, never instead of it.
  - **A first-year runner** (`running_years` 0, or `latest_year_regular` false) gets injured more often per hour than an experienced one. Weigh that when they want more volume. It changes no rule.
  - **Planning and plan reviews:** read `race_history`'s lead-ins and the timeline's weekly rows too, not only for race questions: they show what each past build held.
  - `unavailable` with `under_52_weeks` means the history is too short to say. Don't guess at it.
- **Race candidates:** `analytics.race_candidates` are runs that look like races, but that nobody has confirmed. They are not races.
  - Never count, compare or quote one as a race, and never give a race time from one. Only the athlete's answer makes one a race.
  - A confirmed race counts from the next Sync, not in this chat: say so.
  - How to ask about them is in `references/race-questions.md`.

## The training log

When `analytics.training_log` is present, read `training_log.json` by section.

- **Start with `about`.** Its `generated_at` must equal `analytics.generated_at`. If it doesn't, the log is stale: skip it. `about` also explains every column and code.
- **Labels:**
  - Its anchors, and a run's own `T`, are the threshold pace and heart rate runs are labelled against, never a target.
  - A run's `label` is measured, never read from its name.
  - A low-confidence label (`conf`) is a question for the athlete, not a fact.
    - With `label_asks` in the profile, and only for a run they are talking about: ask once, in one line, what it was ("was that 6×800?"), and save their answer as `run_kind`. Never about runs they haven't raised, and never as a list in the weekly review.
  - Across a day in `anchors.jumps`, compare paces, not labels.
- **The rules' inputs:** `coaching_guidance` reads its intensity inputs from the newest completed weeks' rows, which `analytics.training_log.completed_weeks` carries as the file has them.
- **The flags in `recent_days`:** the `quality` flag (steady and progression included), and the `hard` and `easy` flags, are these labels. A run not labelled yet is flagged from its plan, an RPE or its name (`quality_basis` says which), so prefer the log's label.
  - `long_run` is measured against the log's long threshold, so the two agree on long runs. The context times a run by its moving time, though, and the log by its samples.
  - `athlete_state.days_since_hard_session` and `days_since_long_run` count from these labels.
- **Adding runs up:** read the log for individual runs and weeks, never to add them up (`references/metric-queries.md`).

## Matching runs to plans

- **Matching:** compare matched event and activity ids.
  - Group split recordings linked to one event before judging whether it was completed.
  - Keep doubles separate, and name each in a reply as **Which run** in `references/coaching-voice.md` says. A `DUPLICATE_SUSPECT` pair may be one run recorded twice, and it counts twice: ask before calling it a double.
- **Reps:**
  - Never count recoveries, warm-ups or cool-downs as work reps.
  - `execution.blocks` groups laps into efforts, since auto-laps split one rep into several laps.
  - `completed_reps` counts work blocks that match the planned reps within 15%.
  - `work_blocks` counts the work in an unplanned session.
- **Targets and heart rate:**
  - A planned target is not an observed result.
  - Never diagnose controlled heart rate from a sensor-artifact flag or missing heart rate. Check the sensor data before reading it.
  - Missing median heart rate or drift can't be replaced by a lap-average heart rate.
- **Older runs:** for runs older than the calendar's window, the log's `plan` and `verdict` are the comparison. A plan with no matched run doesn't prove it was skipped.
- **Benchmarks:** a benchmark comparison needs a comparable protocol, route, sensor and conditions.

## The athlete's reported background

- **Where it is:** `athlete_model.observed_facts` with `source: "setup intake"` is what the athlete reported, not measured. That covers:
  - the limits on their week: the most days a week they can run, and the days a long run can go on (`reported_long_run_days`; an older `reported_long_run_day` is a limit of one day);
  - injuries and limits;
  - schedule constraints;
  - background and best times;
  - coaching preferences;
  - sex and year of birth.
- **Against the history:** prefer the synced history once it covers the same period, and name any disagreement between the two.
- **Recency:** `get_athlete_profile`'s `profile` and `goal` are current. `race_context` and these facts are as of the last Sync, which during a first Sync can be a day away.
- **The calendar:** the athlete's calendar is authoritative. The Sync never writes to it.
