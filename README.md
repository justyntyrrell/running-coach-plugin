# Pace Puffin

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

## What its tools can change

Most of the coach's tools only read your data. These ones write, send or delete, always in your own Pace Puffin account, and the coach asks for your yes in the chat first:

- **Your training calendar** (on Intervals.icu if you train there): add and change planned workouts, or write a whole week, which can delete the workouts it replaces (create_planned_workout, update_planned_workout, plan_week). propose_week only stores a draft week for you to approve, and decline_proposal records your no.
- **Your races and profile**: save, change and remove your goal race and other races, their course file and your race answers, and save your profile (race, save_athlete_profile).
- **The coach's memory**: save check-ins, agreements and notes, and delete them for good (save_coach_memory, forget_coach_memory); agenda_done records which questions were asked.
- **Your run history**: drop, edit, join or add runs after showing you a preview, and every fix can be undone (fix_runs); import your history from a Strava or Garmin export link you paste (import_history_link, import_garmin_export); start a Sync (sync_now).
- **Messages to us**: send_feedback sends your message to Pace Puffin support, who may email you back. Its leave kind asks us to delete your account and all your data, within 7 days.

No tool publishes anything, takes a payment, or gives anyone else access to your data.

## Setup

Install the plugin, then connect its server (https://pacepuffin.com/mcp) when Claude asks: you sign in to your Pace Puffin account there. Then try:

- Give me today's check-in.
- How did my last run go?
- Plan my next week.

Help: https://pacepuffin.com/help · Support: https://pacepuffin.com/support · Privacy: https://pacepuffin.com/privacy · Terms: https://pacepuffin.com/terms
