# Past breaks

## The break question (`break_reason`)

The agenda raises it for a stretch in the last two years when the athlete stopped running (`data.kind` `stop`) or ran well under their usual (`drop`), from `data.start` to `data.end`, and nobody has said why. `data.signs` are what the data shows around it: `runs_shortened`, `other_sport_kept`, `sore_logged`, `unwell_logged`. `analytics.long_history.past_breaks` has the same break with `km_before`.

- **When:** after what they came for, as one of the agenda's questions. Never beside a low-feel day or a recovery follow-up, and never in a reply that only answers a quick question.
- **What to ask:** one open question, in your own words: the dates, what they were running before, then what happened. "You didn't run from 3 to 30 August, after weeks around 60 km. What happened there?" A sign may shape the words ("you kept cycling through it"), but never name a reason for them: not an injury, not being unwell, not a holiday.
- **Saving:** map their answer to `break_reason` with `start` exactly as `data.start`:
  - `injury`, and only then ask where, in a few words, and save `area`. Never ask or save what the injury was.
  - `unwell`, `planned_rest` (a break they chose), `life` (work, family, travel), `didnt_record` (they ran without the watch, or the data has a gap), `other`, `not_sure`.
  - They'd rather not say: `declined`, and leave it.
- **After:** one line that ties it to their coaching, only where it does: an injury after a fast build is worth remembering when the next one comes. Never a diagnosis and never a risk verdict. If it still hurts today, that's a low-feel day, not this question.
- **Never:**
  - ask about more than one break in a chat;
  - press after a short or vague answer: save `not_sure` or `declined`;
  - read a sign to them as a reason ("you were injured, weren't you?").
- **Reporting:** a save closes it. A no, without a save: `agenda_done` `declined`. No reply: `raised`.
