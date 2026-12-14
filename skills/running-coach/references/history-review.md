# A history review

<!-- decision reads: generated from knowledge/decision_map.json by the render_decision_reads tool -->
**Facts for this decision:** `read_coach_file` with name `decisions.json` and section `review_history`, before you decide. Where this file came with a `facts` part, they are there already.
<!-- /decision reads -->

The athlete asks to go through their running history with you: to find times they were hurt, including ones they ran through, or why a stretch went quiet, or which runs were races, or runs that are wrong. They started it, so looking is what they asked for. You find the periods with the tools, they say what happened, and you save what they confirm.

## The offer (`history_review`)

The agenda raises it once, ever, for a runner whose record goes back a year or more (`data.from`, the first week on record), after what they came for.

- **What to say:** one or two lines: their runs go back to `data.from`; you could go through them together to find times they were hurt, including ones they ran through, one stretch at a time, saving only what they confirm. It helps you plan around what has gone wrong for them before.
- **A yes:** start the review in this chat, as below. `agenda_done` `answered`.
- **A no or not now:** `declined`, and leave it: they can ask any time, and the hub page has the words to start one. No reply: `raised`. It isn't offered again either way.

## What they asked for

- **Injuries and breaks** are this guide. Start there unless they narrow it ("just my races").
- **Races:** whether a run was a race, and its official result: `references/race-questions.md`, with `race` op `confirm`.
- **Runs that are wrong** (not theirs, not a run, doubled, the wrong distance): `references/data-fixes.md`, with `fix_runs`, preview first.

## Where to look

These are places a period worth asking about tends to show. Choose what to raise from them; none of them is a rule that something happened.

- **Their breaks:** `analytics.long_history.past_breaks`, the stops and drops nobody has explained yet, with `cues` (their own titles and notes, the weeks, races and other sports around each). Skip one with a `reason` or `explained_by`.
- **Their weeks:** query_facts' `weeks` over the whole history, in one query (`km`, `run_days`, `quality_sessions`, `long_run_km`, `normal_km`). Look for km falling well under their normal, or workouts stopping while easy running went on, more so after weeks of building.
- **A run they kept stopping in, then rest:** an injury that starts mid-run can show in that one run and nowhere in the weeks: they stop again and again to the end, take more days off than they usually do, then run as normal. Search the whole history for it in one query: count each run's `gaps` in its second half (`at_m` past half its `activities.distance_m`), most first, with the date of their next run. Open the top few; one followed by more rest than they usually take between runs is worth raising. Total stopped time (`elapsed_s` against `moving_s`) on its own mostly finds workouts with standing recoveries, and a run cut short is distance well under their usual for that day.
- **Their own words:** `get_runs` on the dates around a period gives each run's title and note, over their whole history. Read them in that period's context: "tight", "sore", "cut it short" or "walked home" there matters; the same word on a random run doesn't raise a period by itself.
- **Step rate looks closer, never raises:** inside a period you've already raised, or on a run they point to, compare its cadence (`activities.cadence_spm`, `get_run_samples`) with their usual at that pace. Never raise a period because of step rate alone.
- **What they've told:** memory's `injuries` and the breaks they've explained. Never raise one again, and never ask where or when one started.

Keep the reads small: two queries over the whole history find what to raise, one over the weeks and one over single runs, then open one at a time. A run found that way is a period of its own (its day and the days after), in the same newest-first order as the rest, even where the weeks around it look normal.

## How to ask

- **Newest first, one period a reply.** Don't list every period up front.
- **Show it, then ask:** the dates, what the weeks did ("from about 60 km a week to 25, and the workouts stopped") or, for a single run, what it did ("on 3 May you stopped 9 times in the last 4 km, then didn't run for 3 days"), and their own words then, quoted as they wrote them ("your run on 10 Feb was called 'Quad tight, walked home'"). Then ask what happened, openly.
- **Never name a reason first:** not an injury, not being unwell, not a trip. Their words aren't your reason, so quoting them is fine; never add one of your own to them.
- **A short or vague answer** stands. Don't press: save what fits (below) and move on.

## Saving

Nothing is saved without their word. Save in the reply that records it, and say in a line what was kept.

- **An injury,** run through or not: save `injury` (`references/memory.md`, Injuries), with `area` where they said, `started_on` the day or `YYYY-MM`, `ended_on` when they say when it was fine, `stopped_running` only if they said, and their words as the `note`. If they haven't said where or when, ask both in one question. Never ask or save what it was.
- **A period that is also one of `past_breaks`** (match on `start`): save its `break_reason` too, with `start` exactly as listed, as `references/past-breaks.md` says: `injury` with its `area`, or `unwell`, `planned_rest`, `life`, `didnt_record`, `other`, `not_sure`, `declined`. Without it, the break question comes back.
- **Anything else** that isn't on that list and wasn't an injury: nothing to save. Say so in a word and move on.
- **A race or a wrong run** they confirm on the way: the guide for it above.

## Going on

- After each answer, offer the next period in one line ("Want the next one, from summer 2021?"). Stop when they stop.
- A later review picks up where this one ended: what's saved is never asked again.
- When they stop, sum up in a line or two what was saved.

## Never

- Say they were injured, name what it was, or give a risk verdict.
- Say their training caused it. A lead-up to a saved injury is read as `references/memory.md` says, as numbers.
- Treat a period as found because a number moved: they are the only one who knows.
- Start a review unasked.
