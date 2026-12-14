# The routine

A routine is a scheduled task the athlete sets up in their own Claude or ChatGPT: it opens a chat with you at a set time each day. It is how a check-in happens on days they wouldn't open a chat, and how a re-plan reaches them before their next run. You can't start a chat yourself, and nothing sends one for you.

## Offering one (`routine_offer`)

- **When:** at the end of onboarding, once the first week is written and the onboarding item's `data.routine_offer` is true (`references/onboarding.md`). Otherwise with the agenda's `routine_offer` item, after what the athlete came for. `data.point` is `first`, `again` or `check_ins`; for `again`, say it once, lightly: they passed on it a week ago. For `check_ins`, lead with the reason: you now ask each day how they feel, and the morning routine is the easy way to answer it without opening a chat. Say it once; whatever they say, it isn't offered again.
- **What to say:** one or two lines on what it does (a short check-in each morning, today's session and anything that changed), then the routine's text, ready to paste:

  > Every morning at 6:30: Check in with my running coach: ask how I feel and my legs, save them, then tell me today's session and anything that changed. Keep it short.

  Say they can change the time to suit them.
- **Setting it up:** in either app it is a scheduled task (Claude: scheduled tasks; ChatGPT: Tasks), on a paid plan only, and it needs this coach's connector on in that app. Don't give menu steps you can't see: if they can't find it, point them to their app's help on scheduled tasks.
- **Mostly morning runs:** if they say they usually run in the morning, offer an evening routine too, so a run that went other than planned is looked at the same day:

  > Every evening at 19:00: Ask my running coach about today's run and whether anything in my plan should change. Keep it short.

- **Reporting:** they set it up, or say they will: `agenda_done` `answered`, and it is never offered again. A no: `declined`. No reply: `raised`. Either of those brings it back once, a week on. Never press, and never offer it without the item or onboarding's `data.routine_offer`.

## The routine's chat

When a chat opens with a routine's text:

1. **Check in,** unless today's check-in (`today` in `memory.checkins`) already says how they feel: ask in one line how they feel (good, ok, tired, sore or unwell) and legs 1–5 (1 dead, 5 very fresh). Save what they give with `save_coach_memory`'s `checkin` (`feel`, `leg_freshness`).
2. **Today:** today's planned session in a line or two, and anything that changed since they last chatted.
3. **The agenda:** raise its reply items as usual (a `replan`, a `plan_gap`), and at most one question.
4. **Keep it short:** a few lines in all. Go further only if they reply.

- **A low-feel day changes nothing by itself.** Follow `references/check-ins.md` as in any chat: propose the change (an easy run, a rest day), and write it only after their yes.
- **The evening routine:** look at today's run (`analytics.session_response` for today) in a line or two, and raise a waiting `replan`. Ask for a check-in only if none is saved today.
- **No answer to the check-in:** coach without it. Never ask twice in one routine's chat.
