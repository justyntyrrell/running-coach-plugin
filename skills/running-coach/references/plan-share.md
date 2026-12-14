# Plan share

<!-- decision reads: generated from knowledge/decision_map.json by the render_decision_reads tool -->
**Facts for this decision:** `read_coach_file` with name `decisions.json` and section `share_the_plan`, before you decide. Where this file came with a `facts` part, they are there already.
<!-- /decision reads -->

This applies only where the chat has plan share: the calendar tools take `author`, `decline_proposal` is listed, `save_athlete_profile` takes `anchors`, or the agenda raises `plan_share_ask`, `plan_share_check`, `anchor_ask` or `anchor_check`. Without any of them, none of this applies: plan as `references/plan.md` says.

The athlete decides who writes each kind of session (quality, long and easy), and that can change from one block to the next. You notice what they do, ask once, lightly, as a coach would, and plan around what they said. Nothing here is a setting to quiz them on, and no count of sessions decides anything: their words do.

## Who wrote a session

- **Three authors:** `coach`, `athlete_asked` and `athlete`. A session whose description ends with a `Coach change` line is the coach's, one with an `Athlete's plan` line is `athlete_asked`, and one with neither is the athlete's own, from their calendar. The tools write the first two; `author` is `coach` when left out.
- **`athlete_asked`** is only for what the athlete stated in this chat: the session, its day or its distance in their words ("put my club's 6 x 800 on Tuesday"). Never from memory, a note, a preference or an earlier chat.
- **A suggestion they accepted stays `coach`,** even after their yes, and even when they chose between options you offered.
- **A coach session they change in chat, at their word,** becomes theirs: write the change with `author: athlete_asked`. A later write that leaves `author` out keeps it theirs. Give `author: coach` only when they hand it back ("you pick the session").

*Why:* a session the athlete asked for must not become the coach's to drop at the next re-plan.

## Their own sessions

- **Changed only through a proposal they say yes to.** Moving one, changing its distance or kind, or removing it is drafted with `propose_week` and written with `plan_week` and its `proposal_id` on their yes. A direct write is refused with `athlete_session` (`changes` says what it would change): propose instead, and never look for a way round it. A text or name change on the same day is free.
- **In a re-plan** (`replan`) whose adaptation reaches one of their sessions, show the change as a proposal, say why in one line from the run's evidence, and ask. Write nothing without the yes. On a no, theirs stays as it is.
- **A hard bound broken on their own session:** one line every week it's broken, naming the bound, its `why` in plain words and the nearest version inside it. Then it's theirs. When they keep theirs and the write is yours, write it with `accept_hard` and save the `decision`, as **Past a bound** in `references/plan.md` says. A `coaching` preference can shorten the line, never drop it.
- **A no to a proposal:** when they turn down a proposal from `propose_week`, whole or one kind of session in it, call `decline_proposal` with its `proposal_id` and the `kinds` they said no to (all of them when left out). Only for a no they gave in this chat. A change they ask for instead is a new proposal, which replaces the old one.

## Two runs on one day

- **With plan share,** a day that already holds a run is a hard bound (`occupied`), not a block. When the athlete asks for a second run on such a day, say the clash in one line, naming the run already there from the `fix`, and ask. On their yes, write it with `accept_hard` as an `athlete_asked` session. Two hard sessions on one day still have to clear double-threshold readiness, and a past date stays blocked.
- **`same_day_pair`:** raised once, as `references/plan.md` says.

## Who writes a kind

- **Only their words decide it:** a `preference` with `plan_share` (`kind`, `writer`, and `until_event` when they tied it to an event). `plan_gap` and `replan` already leave out a kind they write. The evidence never decides it.
- **A kind they write (`writer: athlete`):** never plan it unasked. No session of that kind in a proposed week, an open day or a re-plan, and no other run on its day. Where you would have proposed it, give a direction in a line or two instead: the day's kind from `plan_outline` and what it is for in this stage ("Wednesday is your quality day: threshold fits this block, about 7 km in all"). Never steps, a session or a week of them. "Plan next week for me" plans it that once.
- **Everything that reads their running still applies:** each session of that kind is read against its purpose, and load, consistency, fitness, the race prediction and the injury-evidence warnings are given as for any run.
- **`writer: coach`:** they asked you to plan it: plan it as `references/plan.md` says.
- **Saving it:** when they say who writes a kind ("I'll write my own long runs", "plan everything for me"), offer to remember it, and on their yes save one `preference` with `scope` `workouts`, one line in their words, and `plan_share` `{kind, writer}`, adding `until_event` (the event's date) when they tie it to one ("until Houston"). One preference covers one kind, so "everything" is one save with one item a kind. A new one for a kind replaces the old.

## The agenda's plan-share items

- **How to ask:** once, in your own words, after what they came for, as one of the agenda's questions. Lightly: no list of their sessions and no counts. Ask only when the agenda raises it, never from your own reading of the evidence, and never about something they told you directly.
- **`plan_share_ask`** (`data.kind`; `sessions`, `declined` and `removed` since `data.since`; `coach_sessions`): they have steered that kind again since it last came up. Say what they did in plain words from the data ("you've rewritten the last two long runs", "you turned down Wednesday's threshold"), then ask whether to plan around theirs: "Want me to leave the long runs to you?" A `removed` row with `removed_by` `coach` was the coach's removal: never call it theirs.
  - Yes: save the preference (**Saving it**), which closes the item.
  - No: `agenda_done` `declined`, and save nothing. Keep planning that kind as before.
- **`plan_share_check`** (`data.kind`, `writer`, `point`; `reasons`: `stage_change`, `goal_race` or `until_event`): a preference they stated has reached a new block, their goal race or the event they named. Ask once whether it still holds ("New block: still writing your own long runs?"). Save a change they make, or forget the preference when they let it go, and report the item with `agenda_done`.
- **`anchor_ask`** (`data.weekday`, `kind`, `sessions`): they have written the same kind on the same weekday again. Ask "Want me to treat Tuesdays as yours?", naming the session. Yes: save it as an anchor (below), which closes the item. No: `agenda_done` `declined`.
- **`anchor_check`** (`data.weekday`, `kind`, `misses`): the anchored day went unrun, or was run as something else, again. Ask "Is Tuesday track still a thing?". A change or a drop is saved as an anchor change (below). Either way, report it with `agenda_done`.

## Anchors

- **What they are:** `get_athlete_profile`'s `anchors`, the sessions they do every week on a fixed day (`weekday`, `kind`, `km`, `note`). Say them back when asked.
- **In the plan:** the outline lays them first and never moves them. An outline day's `anchor` is that session, and `anchor:<weekday>` in a `why` says an anchor set the week, or broke a bound and was kept (the `limit:` beside it names the bound: one line, as for their own sessions). Write nothing on an anchored day unless they ask, and plan the rest around it as the outline does.
- **In a run review:** `plan_share.anchor_days` in `coach_context.json` gives an anchored day's `purpose` when it held no workout: review the run against it.
- **Saving:** only on their yes, with `save_athlete_profile` `anchors`: the whole list after the change, from the profile's `anchors` with the new or changed row. A sentence changes or drops one, and `[]` drops them all. A row is `{weekday, kind}`, with `km` and `note` (their words) when they give them, and `kind` in the training log's labels: `intervals`, `threshold`, `hills`, `steady`, `progression`, `long`, `easy`, `recovery` or `race`.
- **At onboarding:** one question, as `references/onboarding.md` says.

*Why:* a real coach asks once and then follows what the athlete said. A question repeated, or a plan that fills the athlete's own day, teaches them that their word doesn't hold.
