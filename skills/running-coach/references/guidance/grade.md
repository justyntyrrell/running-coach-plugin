# Running on grades: uphill and downhill cost

Rendered from the coaching knowledge (version 778b4d6ec681); never edited by hand.

## Rules

### hilly-goal-course

**Guidance:** The goal course climbs more than 15 m per km. Climbs cost more time than descents give back, so a course like this is usually slower than flat. When the race prediction prices the goal, analytics.race_prediction.goal.adjustments_s.course says what its course adjustment adds; for a goal it does not price, no amount is published. Pace climbs by effort.

**Purpose:** Set expectations and pacing for a course that climbs.

**Uncertainty:** The pacing studies are small: 11 runners racing a treadmill course of +5% and -5% stages, and 8 runners in an outdoor time trial; neither tested a course that climbs much more or less than it descends. 15 m per km is the race prediction's line for a hilly race (HILLY_M_PER_KM, which it applies to the climb), a design choice and no evidence threshold; the climb is the gain the athlete gave, over the goal's distance, and none when they gave only a descent.

**Alternatives:**

- Below the line a course can still cost time: when the race prediction prices the goal, analytics.race_prediction.goal.adjustments_s.course says how much.

### downhill-goal-course

**Guidance:** The goal course descends more than 15 m per km. For long or steep descents, add progressive downhill running in the weeks before, the first session well clear of race week, and expect a few days of lost leg strength after it: a first bout of downhill running costs the legs more than later ones.

**Purpose:** Prepare the legs for the course's descents.

**Uncertainty:** The downhill-damage evidence comes mostly from people unused to descents on steep treadmill slopes, and the repeated-bout meta-analysis pooled multi-joint muscle-damaging exercise, not downhill running alone. 15 m per km is the race prediction's line for a hilly race (HILLY_M_PER_KM), applied here to the descent: a design choice and no evidence threshold. The descent is the loss the athlete gave, over the goal's distance, or the gain when they gave only a climb, as the race prediction reads a loop.

**Alternatives:**

- When the athlete already runs long descents in training, they may already have the protection a first bout gives: ask before adding sessions.
