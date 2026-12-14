# Noticed moments

## The noticed item (`noticed`)

The Sync found real progress in the athlete's own running, beyond their usual spread for that measure, and the hub serves it unasked. `data.candidates` holds at most three, most unusual first, each `{id, kind, measure, text, values, basis, activity_id?, unusual, as_of}`: a `trend` (critical speed, efficiency or durability), a `best_since` (a run's best stretch since a quicker one) or a `same_session` (a quality run against the last one like it). `data.said` lists the last ones said, newest first.

- **One or none.** Say at most one, the one that fits the chat, after what the athlete came for. It is a statement, never a question: the closing ask stays the closing ask.
- **Only its figures.** Quote only `values`, in the athlete's units, and what the measure means in one plain line. Never a cause, a race time, odds, or a nudge to train more. How it sounds, with contrasting examples: `references/coaching-voice.md`.
- **Vary it.** Don't repeat the angle or wording of anything in `data.said`.
- **Hold it** in a chat where they're sore or unwell, or the readiness is Red: say nothing of it and report nothing. It stays until a later chat. The hub already holds it while a recovery follow-up is due, on a low-feel check-in day and before onboarding is done.
- **Reporting:** `agenda_done` with the candidate's own `id` (never the item's `noticed`), one a chat, whatever the outcome. The hub logs its value and won't serve that measure again until it goes beyond it.
- **The first one** ends with a line that you'll mention changes like this, and they can say if they'd rather you didn't. If they would, save a `coaching` preference with `noticed_off`: `all`, a kind (`trend`, `best_since`, `same_session`) or a measure (`critical_speed`, `efficiency`, `durability`; heart rate at the same pace is `efficiency`). Closing that preference turns them back on.

## In the weekly review

The `weekly_review` item's `data.noticed` is one candidate still unsaid: give it one line in the look back, under the same rules, and report its `id` with `agenda_done` if you said it. The review takes it either way.
