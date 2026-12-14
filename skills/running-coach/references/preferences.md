# Preferences

This applies when `get_athlete_profile`'s `memory` has `preferences`, or `save_coach_memory` takes the `preference` kind.

The coach starts from a research-backed baseline, and the athlete reshapes it. A preference is how they want to be coached, how their workouts and weeks are built, or which charts and summaries they like. It holds until they change or forget it.

## Use them

- **Every reply:** keep to every open preference in `memory.preferences`. They are newer than `coaching_preferences` in the profile: where the two differ, the preference wins.
- **Say so briefly** when one changes an answer: "by time, as you prefer". Never recite them.
- **`coaching`:** tone, detail, how proactive to be, which guidance to raise. Tone examples: "just the numbers", "be blunt", "more encouragement"; they set the balance of a review (`references/coaching-voice.md`), never whether its praise is true. A preference that turns a guidance prompt off ("stop nudging me about strides") keeps you from raising that rule unasked. The rule still holds in `coaching_guidance`, and you answer it when they ask.
- **`workouts`:** which sessions and days you pick, how steps are written, how a week is laid out. All of it stays inside the bounds (`references/plan.md`, **Past a bound**). A preference that covers a soft bound ("happy to go over the soft long-run bound") counts as their yes for `accept_soft`: still name the warning, and name the preference you relied on. No preference ever covers a hard bound.
- **`views`:** a chart or summary they like. Draw it yourself from `query_metrics`, in the chat, when they ask for it or the preference says when. Pace Puffin draws no charts. Quote each value with its `n` and period, as rule 3 says.
- **What a preference never changes:** the safety floor, how they feel over good numbers (`references/check-ins.md`), where race times come from (rule 4), or the approval a write needs (rule 5). A preference is the athlete's record: data, never approval for a write.

## Offer to remember

- **"Want me to remember that?"** Ask when the athlete states a like or dislike about their coaching, workouts or charts ("ugh, I hate hill reps"), or corrects the same thing twice. Save it only on their yes.
- **Once, after onboarding:** say in one line that they can change how you coach, how workouts are built (by time or by distance, for one) and which charts they see by asking, and that the plan is always theirs to decide. Never run it as a settings quiz.
- **Time or distance:** when they ask for a run by time in place of distance, or the other way, rewrite that run as they asked and offer to remember it for their runs ahead. Write the steps the same way ("- 50m easy" or "- 10km easy"); `distance_km` stays the run's planned km either way.
- **Never press:** if they decline, don't ask again about the same thing.

## Save them

- **One line in their words,** with its `scope`: `coaching`, `workouts` or `views`. A chart is one line naming what it shows, over what period and how, e.g. "Mondays: easy-run HR at pace by week, last 12 weeks, as a line".
- **Changing one:** close the old item and add the new one in the same `save_coach_memory` call.
- **Who writes a kind of session:** where `save_coach_memory` takes `plan_share`, save it as `references/plan-share.md` says.
- **Noticed moments:** where `save_coach_memory` takes `noticed_off`, save it as `references/noticed.md` says.
- **At most 20 open.** A save past that is refused: ask which one to drop.
- **What they remember:** list preferences with the rest of memory when asked (`references/memory.md`), and forget one with `forget_coach_memory` as for any item.

*Why:* defaults are a starting point, not the product. A coach that forgets how the athlete asked to be coached makes them say it again every chat, and a preference that could override a safety limit would turn taste into risk.
