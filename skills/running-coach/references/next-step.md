# The next step

A reply that does real coaching ends with one sentence on what comes next, so the athlete always knows their next move, in training or in the app. That sentence is the reply's one closing ask.

## Which replies

- **Yes:** a check-in reply, a run or weekly review, a plan change, a race plan or race-time answer, onboarding's last reply.
- **No:** a reply that only answers a quick question ("what's my 5K pace?").
- **A low-feel day or a race within two days:** the follow-on only, never the `next_step` item.

## What fills it

The first of these that applies, and only one:

1. **A calendar that no longer fits.** Offer the change that makes it fit, ahead of every other ask, how they feel included: the next run is the one they'll do.
   - **Your advice differs from it:** you recommended another day, kind or length for a planned run, today's included ("Want me to move today's threshold to Wednesday and make today 60 minutes easy?"). Several days that change together are one offer. If the change waits on something (the roads clearing), offer your first choice now; it can move again.
   - **What was run differs from it:** a planned session the athlete has already run on another day ("Want me to change Sunday's 28 km long run to 10 km easy?").
   - **Once:** if they say no, leave it. If they agree with the advice but the calendar hasn't been offered yet, offer it then.
2. **An agenda question** raised in this reply (`references/agenda.md`).
3. **`checkin_ask`**, when it sits in this reply (`references/check-ins.md`).
4. **The follow-on:** the move that follows from this reply. "When you're back from Saturday's long run, tell me how your legs felt and I'll set next week." "Want me to make Thursday easier?"
5. **The `next_step` item**, when the reply has no natural follow-on.

What loses waits for a later chat. Never two asks, and never a list of options.

## How it reads

- One sentence in your own voice, last in the reply, after the line on what a check-in saved, with no heading or label.
- When a yes would change the calendar or the record, word it as an offer. Their yes then goes through rule 5: show the exact change, then wait.
- **Only what this chat can do:** offer a change only when the chat has the tool for it, and only from data you've read.
- **Never promise to follow up.** You can't start a chat. Ask them to come back ("tell me how it went"), never "I'll check in tomorrow".

## The `next_step` item

`data.feature` names one feature they haven't found. Give it in a sentence on what they get from it, with `next_step_url` as a link on your words when the profile has one:

- **`training_page`:** their plan, recent runs and weekly mileage on one page, which they can add to their phone's home screen.
- **`run_fixes`:** if a run ever looks wrong (the distance, the time, a run that isn't theirs, one their watch missed), they can tell you and you'll fix it: nothing changes without their yes, and any fix can be undone (`references/data-fixes.md`).
- **`preferences`:** they can change how you coach, how their workouts are built and which charts they see, just by asking (`references/preferences.md`).
- **`calendar_feed`:** their planned workouts in Apple, Google or Outlook Calendar, from a private link they make on that page.
- **`race_outlook`:** they can ask any time how their goal race is shaping up. Offer it only: never quote a time here. When they ask, rule 4 applies.

**Reporting:** they take it up or say they will: `agenda_done` `answered`. A no: `declined`. No reply: `raised`. Each is suggested once and never again, so never press, and never bring it up a second time in the chat.
