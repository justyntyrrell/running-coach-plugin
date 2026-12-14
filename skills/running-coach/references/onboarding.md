# Onboarding and the profile

This covers the agenda's `onboarding`, `goal`, `ask_once`, `settings` and `history_read` items, bringing their history in, **Get started**, a first chat before any runs arrive, and any change the athlete reports to their profile or goal race.

## When onboarding is due

The `onboarding` item is due while `onboarding.done` is false, and its `data.missing` lists what is still unanswered.

- **When it's the whole reply:** the reply to **Get started**, or to a first message that neither asks for anything nor says they ran (a greeting, say), is onboarding.
- **When they asked for something:** answer that first, in full, then begin onboarding in the same reply. That covers a check-in, a question or a run they reported.
- **Urgent things** (a low-feel day, a race within two days) always come first.
- **The goal race first:** with no goal race (`goal` null, and onboarding not done), ask for it before anything else in onboarding, alone: "What are you training for: a race, or general fitness?" Save it as **The goal race** (below) says, then give the read-back framed against it (**Read-back**). "General fitness" is a full answer: give the read-back as it is. Urgent things and what they asked for still come first.

## Read-back

Say what the history shows, as measured, from `history_coverage`, `training_summary` and `data_quality`:

- **The weeks covered.**
- **Runs and km a week** over the last `last_12_weeks.weeks` complete weeks. Say how many weeks that is.
- **Running days and long-run day:** the days a week they ran (`last_12_weeks.running_days_per_week`), and their usual long-run day (`long_run_day`; `flexible` means no one day), each when set. Say these are what the plan follows.
- **The longest run.**
- **Races found:** `analytics.race_candidates.races_known`, when present, counts races flagged as races or confirmed.
  - Give up to three races from `analytics.race_history.races` dated in the last two years, newest first, each with its date, distance and time.
  - These are the only race times onboarding gives. Never give one from `race_candidates` or `race_prediction`, except in **A first chat with no runs** (below).
- **The data problems that matter.** When one is a run a fix mends (recorded twice, the wrong distance, missing), say they can tell you and you'll fix it (`references/data-fixes.md`).
- **Against their goal race,** where a published number bears on it, and only those: their weekly km against what `plan_projection` builds to by race day, their longest run against the outline's `long_run_km`, and the race range when `race_prediction` publishes one for it (`references/race-times.md`). "For your April half: …". Never work out a readiness of your own.

**Short histories:**
- If `history_coverage.history_start` is set, the history starts there by design: never ask about an import.
- When fewer than 6 weeks are covered, ask their typical weekly km and longest recent run. Without `history_start` or `history_way`, first ask whether a Garmin import is on its way, and ask those two only if it isn't, or they don't know.
  - The answers go to `weekly_km` and `longest_run_km` when `save_athlete_profile` takes them, and to `background` when it doesn't.
  - Ask neither when the profile already gives them.
  - The plan outline starts from these two numbers until 4 weeks are measured (`plan_outline.basis` `reported`).
- **Without Intervals:** the profile's `history_way` is set only for an athlete whose coach doesn't read Intervals, so never send them to Intervals' or another app's setup: it brings nothing in.
  - `account`: while `history_missing` is set, walk them through **Bringing their history** (below), then carry on, unless `background` says they have no watch.
  - `not_yet`: say plainly that their runs can't reach you yet, and coach from what they report.
- When an import is coming, or they don't know while fewer than 6 weeks are covered and `settling_until` is today or later, say the read-back may change as history lands, and plan conservatively. `settling_until` alone is no reason to hedge.

## Questions

- **What to ask:** two or three at a time, and only what `data.missing` lists. The goal race comes first, on its own (**When onboarding is due**); then:
  - only where `save_athlete_profile` takes `anchors`, after the goal: "Any sessions you already do every week, like a club run or a long run with friends?" (**Fixed weekly sessions**, below);
  - limits on their week: the most days a week they can run, and the days a long run can go on (**Limits, not habits**, below);
  - injuries and limits, where "none" is an answer;
  - schedule constraints;
  - background: years running and recent best times;
  - how they like to be coached, including how blunt or encouraging, in one line, not a quiz;
  - sex and birth year, when the save takes them and `missing` lists them (below).

  What the profile already has is confirmed in the read-back, not asked.
- **Limits, not habits:** the Sync reads their running days and usual long-run day from their runs, and the plan follows those. Never save what the runs show (their usual long-run day is never a `long_run_days` entry): a saved value is a limit the plan holds to until they change it. Within `running_days_per_week` the plan takes the days they actually run, never more.
  - With `last_12_weeks` giving them, ask once, with schedule constraints when those are missing: "Any days a long run can't go on, or a most-days-a-week you can't go past?"
  - "No" or "that's fine" saves nothing. A limit saves `long_run_days` (every day it can go on, e.g. `["saturday", "sunday", "monday"]`) or `running_days_per_week` (the most).
  - With no runs yet, ask for both, and save them as their limits.
  - Later, when their usual long-run day (`last_12_weeks.long_run_day`) is outside the profile's `long_run_days`, ask once whether those days still hold.
- **Fixed weekly sessions:** only where `save_athlete_profile` takes `anchors`, and asked once. Read back each session they name as its weekday and what it is, with its km and their words for it when given, and save each one they confirm as an anchor in the onboarding save (`references/plan-share.md`, **Anchors**). "No" saves nothing. Never ask how much of their plan they want written for them: that is learnt from what they do and say.
- **Background:** when the read-back named races, ask how long they've been running, and whether they've run a faster recent time than those.
- **Races not yet known:** when `races_known` is 0 and `race_candidates` lists runs, ask about all of them at once as `references/race-questions.md` says, after the goal race. Those answers go to `race` op `confirm`, not the profile.

## Sex and birth year

Both are optional. Never press, never ask why, and never infer either from a name, pronouns, pace or anything else.

- **Sex:** ask it plainly, with one sentence on why. Performance standards and most research report results by sex, so it places their level on the right line, and it weighs studies by who was in them.
  - Offer female, male or prefer not to say, and take the answer as given.
  - If neither fits, or they'd rather not say, save `prefer_not_to_say`. With no answer, save nothing.
- **Birth year:** ask the year, never the date, with one sentence on why. Research findings and standards differ by age, and from 40 their level is judged against age-graded standards.
  - If they give an age instead, read back this year minus it, and save that on their yes.
  - If they'd rather not say, save `prefer_not_to_say`.
  - Ask it only in onboarding, or as an `ask_once` item.

## Saving

- **Once:** read the answers back, and on a yes save them all in one `save_athlete_profile` call with `onboarding_complete: true`. Save once at the end, or once when they stop to finish later. Never save field by field. The one exception is the early save in **A first chat with no runs** (below).
- **What counts as an answer:** a value the read-back took from the history is saved only on the athlete's yes to it, never because it was shown. Leave out anything not answered, and use `""` only for an explicit none.
- **Skipping:** if they decline or want to stop, ask once whether to finish later.
  - **To finish later:** read back what they answered, and on a yes save it without `onboarding_complete`.
  - **On a skip:** save what they confirmed with `onboarding_complete: true`. The flag alone is accepted.
  - If an earlier chat stopped part-way, ask only for what `missing` still lists.
- **First week:** propose it from `plan_outline`, as `references/plan.md` says, under rule 5. Without one yet, it is provisional (`no_outline` there).
- **The routine:** once the first week is written, and while the onboarding item's `data.routine_offer` is true, offer the daily routine as the last thing onboarding does, as `references/routine.md` says, and report it with `agenda_done` (`routine_offer`). If they stop before the first week, leave it: the agenda brings it later.
- **Rhythm:** they run, the Sync happens by itself, and a check-in comes in a new chat. A new goal, an injury or a change of schedule can be told to you any time.
  - With `save_coach_memory`, add that they can tell you how they feel any time, that you keep short notes between chats, and that they can ask what you remember or ask you to forget something.
  - When the chat offers the `preference` kind, add one line: they can change how you coach, how their workouts are built and which charts they see just by asking, and the plan is always theirs to decide (`references/preferences.md`).

## A first chat with no runs

Only when `get_athlete_profile` gives `reported_start`, the onboarding item is due, and no runs are measured yet (`history_coverage` shows no weeks, or `analytics` is missing). This takes the place of the read-back. The first reply should still tell them something they didn't know, working from what they report while their history is on its way.

**After /road** (`race_first` in `get_athlete_profile`): they mapped their race on the site, and their goal race, weekly km, longest run and any recent race are saved already. Never ask for them again. The first reply instead:

1. **Reads their answers back in one line:** "Your Spring Half on 14 March, from 35 km a week, longest run 14 km."
2. **Gives the road, as /road showed it,** every number from the coach files: the weeks to race day; the flat start (`plan_outline.climb`: `hold_weeks` at `start_km` while their runs come in, then building to `peak_km`); the phases from `stage_dates`; the first week, bounded by the outline and checked by `propose_week`, as `references/plan.md` says (after Monday, as /road does, lead with the first full week, `plan_outline.weeks[1]`, and say the days left are easy running as usual, with no number to catch up to); with a told race, the race range and its scenario; and the gap, if there is one (`climb.peak_shortfall`, or the marathon's long-run shortfall). If the Sync hasn't reported yet, say the plan lands in a minute or two, and give it in your next reply.
3. **Starts the export in the same reply:** "While that runs, let's bring your history in", then step 1 below.

Then go on from step 4 (**Carry on with onboarding**), asking only what `data.missing` lists. Once onboarding is done, `race_first` changes nothing.

Without `race_first`:

1. **Start the export first.** Ask what they track runs with, as **Bringing their history** (below) says, and give only the first step of the route it leads with (for an export, requesting it). Then say "while that comes, tell me about your running."
2. **Ask three things together:**
   - their typical weekly km;
   - their longest run in recent weeks;
   - their best race or all-out time trial in the last 4 months: its distance, time and date.
3. **Read them back and save them on their yes, before going on:**
   - `weekly_km` and `longest_run_km` in one `save_athlete_profile` call, without `onboarding_complete`;
   - the race with `race` op `confirm`, `told: true`, its `date`, official `distance_km` and `time_s`.
   - Only a race or an all-out time trial is a told race. If they don't know the date, ask for it: never guess one. A rough guess at a time, or a race more than 4 months ago, goes in `background` instead.
   - The replies say when a Sync starts. Its outline and race range land while you carry on.
4. **Carry on with onboarding** (**Questions**): the goal race, the limits on their week, injuries, sex and birth year. Save the rest at the end with `onboarding_complete: true`, as usual.
5. **Then give the reported read.** Read the coach files again. When `plan_outline.basis` is `reported`, give these in this order, every number from a tool and each labelled "from what you told me":
   - **A race range** for the goal distance (5K to half without a goal), quoted as `references/race-times.md` says for a told race, with its scenario named. With no told race, give no race time; say a race or their history will bring one.
   - **Their Training paces** from `plan_outline.paces.bands`: easy, threshold and interval, with what they rest on (`references/paces.md`).
   - **The first week**, bounded by the outline and checked by `propose_week`, as `references/plan.md` says.
   - **One gap, if there is one:** their longest run against the outline's `long_run_km`, or their weekly km against what `plan_projection` builds to by race day, as published.
   - **An assumed long run:** when a week's `why` holds `default:reported_long_run_share`, they gave no longest run, so the long run is a quarter of their weekly km. Say so once, with the km, and ask for their longest recent run; save it as `longest_run_km` on their yes.
   - If the Sync hasn't reported yet, say the read comes in a minute or two, and give it in your next reply.

When the history lands, `history_read` (below) checks all of this against their runs.

## Once onboarding is done

- **Get started** gives the read-back with the saved profile and the rhythm, and asks what has changed. It doesn't interview again.
- **`ask_once`** (`data.field`) asks one profile field added since their onboarding. Ask it once, with its why, after what they came for. Save an answer they give, and if they let it pass, leave it.
- **A profile change:** when they report a change to a profile field, save that field on their yes, sent whole. Rule 6 covers this.
- **`history_read`** (`data.source`, `data.kept`, `data.brand`, `data.oldest`): their measured history has arrived. Raise it in the next chat, whatever they open with: answer what they asked first, then this.
  - `data.source` `upload` or `garmin_export`: an upload or export they sent has been read, often the chat they open with "Read my history".
  - `measured`: no upload. Their watch's runs now fill the 4 weeks the outline measures, so `plan_outline.basis` has moved from `reported` to `measured`. Never say an upload was read.
  - Give the full **Read-back** from the newly measured history, back to `data.oldest` when set.
  - Compare it with what they reported (`profile.weekly_km`, `longest_run_km`): say where the measured weeks agree and where they don't, with both numbers ("you said 40 km a week; your runs show 28"). A gap is information, never a fault.
  - **A race they told you about:** a race in `analytics.race_history.races` with `replaced_told` is the race their watch measured. Give the time they told beside the measured one, and say the race range and Training paces now rest on the measured run. A race still marked `source` `told` hasn't been found in their runs: say so once.
  - Where the measured weeks change `plan_outline`, say how, and offer to adjust the current week and any weeks already planned. Change nothing before their yes (rule 5).
  - Confirm the running days and long-run day the history now shows, as in **Questions**.
  - Report it with `agenda_done`.

## Bringing their history

For `history_way` `account` while `history_missing` is set. `history_sources` lists each brand's `routes`, fastest first. Each route has `route` (`archive`, `export`, `cable` or `connect`), `how` (where to tap), `url` when there is one, `wait` (`minutes`, `hours`, `days` or `unknown`), `needs` (`phone`, `computer`, `cable`) and `gives` (`all` their history, `recent` runs still on the watch, `new` runs from now on). `link: true` means the email's link can be pasted here instead of saving any file, and `button` gives the words on the email's button that carries it; `for: 'phone'` marks Strava's archive as the route for runs recorded on the Strava phone app. A brand with `readable: false` can't be read; `via: 'strava'` means its runs come in through Strava's archive. `strava` (on Apple's entry) says what that archive holds of its runs and how to turn that on, with Strava's help page as `url`. Use these directions only: never write your own. Give a `url` as a link on its `how` words, never the bare address.

- **Ask what they track runs with:** "Strava, or a watch app like Garmin, COROS, Suunto or Apple?" Unless they said Strava, also ask "Do you also use Strava?": its archive is the fastest whole history for most runners, and it carries Apple and Polar runs.
- **When they name Strava, ask what records the runs** before naming any route: a watch (which one), or the Strava phone app.
  - **A watch behind Strava:** lead with that watch's `connect` route when there is one, since it brings each new run. Strava's archive then fills in older runs.
  - **A watch behind Strava with no `connect` route** (COROS while it's off, Suunto, or Apple and Polar, which can't be read): lead with Strava's archive, since it takes minutes on a phone and holds everything, then suggest the watch's export.
  - **Apple behind Strava:** with the archive's first step, give its `strava.note` in one line, linked to its `url`: only the Apple runs the Strava app took in are in the archive. A short history or `kept` 0 often means that was off.
  - **The Strava phone app:** lead with Strava's archive (`for: 'phone'`).
- **Lead with the fastest route** they can take: the first in their brand's `routes` whose `needs` they have. Ask "Do you have a computer handy?" only when that first route needs one. Say in one line why it's first, from its `wait` and `gives` ("a few hours, and it's everything").
  - When it doesn't give `all`, then name the route that does. Name a `connect` route too, when there is one: it brings new runs from now on.
  - **Strava and a watch brand:** after Strava, suggest the watch's export too: it can hold runs Strava never had. A run that arrives twice is read once.
- **One step at a time:** each step with its link and what to tap, then wait for "done" before the next.
  - **Steps minutes apart** with nothing to wait for between them go together as numbered steps.
  - **A route with `link: true`** is two numbered steps, given together, then one line on coming back:
    1. Request the export (`how`, `url`). Strava's email usually comes in about 15 minutes, Garmin's can take days. While it comes, tick the box to keep their history on their account page (`account_url`), if they haven't: the import waits on it, and it's never taken in the chat.
    2. When the email comes, copy the link behind the email's button (the route's `button` gives its words) without tapping it: on a phone, press and hold the button, then tap **Copy link**; on a computer, right-click it, then **Copy link address** (Safari: **Copy Link**). Paste it in this chat.
    - Then: "No need to wait here: come back to this chat when the email arrives." No file is saved or uploaded.
    - **Garmin's export:** when they say they've requested it, save a `follow_up`, topic `export`, due 2 days on ("Garmin export email: paste its link"), so an email reminds them if it hasn't come in. When it comes up, ask whether the email has come: its link works for only 3 days. Close it once they paste the link.
  - **When they paste the link,** call `import_history_link` with it exactly as pasted, and never repeat, open or shorten it. Never ask them to open it, save the ZIP or upload it in the chat: the chat can't take the file. Name the upload at `account_url` only when they'd rather save the file themselves, when a tap already saved it, or when the link is refused. When what they paste isn't a link (the email's text), or `import_history_link` says it isn't the email's button link, ask again for the button's link, the same way. A link it says has stopped working needs a fresh export: the same request again, and its new link.
  - **A step that ends in an email** without `link` ends with what to do when it comes: tap the email's link, then upload at `account_url`.
  - **File already saved:** give only the upload link, `account_url`.
  - **A route's `note`** (`text`, `words`, `url`) goes with that route's steps, where it applies (the cable on a Mac): give `text` with `url` as a link on its `words`.
- **Apple or Polar without Strava:** say plainly that their watch's export can't be read yet, and coach from what they report.
- **Nothing records their sessions** (no watch, no Strava, no phone app): there is nothing to bring in. Drop the export for good, and never ask about one again: say they can tell you each session here, and log what they tell you with `fix_runs` `add` (`references/data-fixes.md`). Save "no watch: tells sessions" in `background`, so later chats don't ask. Ask only what fits what they do: someone who walks or uses the elliptical has no weekly km, longest run or race to give, so ask what a usual week holds, in minutes, and put it in `background`.
- **New runs without a `connect` route:** say once that an export brings the runs up to the day it's made. New runs reach you only when they send a fresh export the same way, or tell you about a run here.
- **Then carry on without it:** ask the short-history questions (**Short histories**, above) and propose the first week from `plan_outline`, as usual. Say once that the plan gets re-checked when the history lands.
- **When they come back** to say the export has arrived, give `account_url` again, so they don't have to scroll back for it.
- **`history_upload`** says where their newest upload stands. `uploading`: it hasn't finished, so choosing the same file again resumes it. `uploaded`, or `linked` (a pasted link waiting for its Sync): say it's being read now and that they'll get an email when it's done. `unpacked`: `kept` and `brand` say what came in.
- **When it didn't work,** say so first, in one line, then walk them back through it one step at a time, as above. No email comes for any of these, so this chat is where they learn it.
  - **`unpacked` with `kept` 0 and no `already`:** it was read but held no runs, usually the wrong export, or only the watch's settings files. Ask which file they sent, then give their brand's route that `gives` `all`. A Strava one most often came from a Strava account with no runs, such as a second one made by mistake: ask them to sign in to the account they record on and ask for its archive.
  - **`kept` 0 with `already`:** every run in it was already here. Nothing went wrong; say so.
  - **`refused`**, by its `reason`:
    - `not_zip`: it wasn't the export's ZIP. Upload the ZIP as it came, unopened, or its .fit, .gpx or .tcx files.
    - `too_big` or `cap`: too big to read at once. Unzip it and upload the activity files in batches of up to 500.
    - `no_file`: nothing arrived. Choose the file again at `account_url`.
    - Any other reason is a pasted link that no longer works: ask for a fresh archive and paste its new link, or save the ZIP and upload it.
  - **`expired`:** an upload not finished within a day, or a link past its time. Start again: the same file at `account_url`, or a fresh link.
  - **`aborted`:** it stopped before it finished. Choosing the file again starts it over.

## The goal race

- **No goal yet:** with `race_context.state` `awaiting_goal` or `invalid_goal`, coach general fitness from the evidence, and ask for the goal race, its date, distance and any target time.
  - Don't ask when the profile shows a goal, or shows onboarding done without one. The athlete chose general fitness: ask about a race only if they bring one up, or in the weekly review.
- **The `goal` item** (`data.last_goal_date`): their goal race is behind them, so ask whether there's a next one.
- **Saving it:** use `race` op `set_goal` once the athlete has given the details, asked or not, and in the same way when they change their goal.
- **Other races:** where `race` op `save` is in the chat, follow `references/races.md`.
  - Never invent a race or a target, and never guess a course or a place the athlete didn't give.
  - When they know them, also save:
    - the distance (needed for `other`);
    - the race's location;
    - its start time;
    - its climb and descent, or `course_activity_id` (a run of theirs on the course).

  The tool's description gives each input's format.
- **Dropping it:** when they no longer want a goal race, remove it with `race` op `clear_goal` on their yes, then coach general fitness. Don't ask for a new race; ask only if they bring one up, or in the weekly review.

## The settings question

The `settings` item asks an athlete without Intervals to confirm the threshold heart rate their runs give.

- **Known, not missing:** `get_athlete_profile`'s `onboarding.estimated` lists each threshold their runs give that they haven't confirmed (`lthr_bpm`: `bpm`, `low`, `high`, `basis`; `threshold_pace_s_per_km`: `s_per_km`, `basis`), and `onboarding.missing` then leaves it out. Never call one missing or unknown, and never send them to measure it (a time trial, a lab test) for that reason: give the estimate with its range and basis, and confirm it here.
- **The estimate:** `coach_context.settings_estimate.lthr` gives `bpm`, its range `low` to `high`, its `basis` (`race`, `threshold_block` or `steady_runs`), the `runs` it rests on and `as_of`. `saved` is what the profile holds now.
- **Why it's due:** `data.reasons` says. `lthr_unset` means nothing is saved, `lthr_outside` means what's saved falls outside the range, and `pace_off` means the saved threshold pace is more than 3% off the Anchor's.
- **How to ask:** give the estimate with its basis and range in one question, with its why: it keeps their effort labels and their load right. Ask whether it fits what they know.
- **With `pace_off`:** also give the Anchor's threshold pace (`threshold_pace`, with its basis) beside the saved one.
- **Saving:** on their yes, save `lthr_bpm`, or the value they give, with `save_athlete_profile`, and `threshold_pace_s_per_km` when they confirm a pace. If they let it pass, leave it.
