# Pace Puffin Running Coach

Coaching from your own runs.

Pace Puffin is a running coach that works from your own training history. It reads the runs your watch recorded, and the heart rate, sleep and HRV where your watch shares them, and answers from those numbers rather than from rules of thumb.

Ask it:
- what today's session should be, from how you feel and your recent runs;
- what your last run showed, compared with your usual;
- what time your goal race is likely to take, as a range with the odds of your goal;
- to plan your next two weeks around that race, then adjust after each run.

Every figure comes from your data, with how much data it rests on. Race times are always ranges, never a single promise. When you say you feel sore or run down, that outweighs good recovery numbers. Nothing in your plan is added, moved or deleted without your explicit yes in the chat, and the coach reads back what it changed.

What it keeps is yours: your profile and the notes you agree to save are listed on your account page, where you can edit or delete any of them. Pace Puffin trains no AI model on your data.

Before you connect: you make your Pace Puffin account the first time you connect. Add the coach, then sign in with your email address and the six-digit code we email you; there is no password. Then upload your watch's history export (Garmin, COROS, Suunto or Strava) on your account page, and the coach starts from that.

Pace Puffin is a training tool, not medical advice.

## What it can change

Most of what the coach does only reads your data. A few things write, send or delete, always in your own Pace Puffin account and only after you say yes in the chat:

- **Your training calendar** in Pace Puffin. It can add or change a workout, or write a whole week, which replaces and so deletes the workouts already in it. A draft week waits for your yes, and a no is recorded. Tools: create_planned_workout, update_planned_workout, plan_week, propose_week, decline_proposal.
- **Your races and profile.** It can save, change or remove a race, its course and your answers about past races, and save your profile. Tools: race, save_athlete_profile.
- **What the coach remembers.** It can save a check-in, an agreement or a note, and delete one for good. It also marks which questions it has asked. Tools: save_coach_memory, forget_coach_memory, agenda_done.
- **Your run history.** It can drop, edit, join or add runs after showing you a preview, and any fix can be undone. It can bring in your history from a Strava or Garmin export link you paste, and start a fresh sync. Tools: fix_runs, import_history_link, import_garmin_export, sync_now.
- **Messages to us.** It can send your message to Pace Puffin support, who may email you back, including a request to delete your account and all your data, done within 7 days. Tool: send_feedback.

Nothing it does publishes anything, takes a payment, or gives anyone else access to your data.

## Setup

Add the plugin from Customize → Plugins in Claude. Claude then connects the coach, or asks you to sign in: use your email address and the six-digit code we email you. Its server is https://pacepuffin.com/mcp. Then try:

- Give me today's check-in.
- How did my last run go?
- Plan my next week.

Help: https://pacepuffin.com/help · Support: https://pacepuffin.com/support · Privacy: https://pacepuffin.com/privacy · Terms: https://pacepuffin.com/terms
