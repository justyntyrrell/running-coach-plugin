# Plan outline defaults

Rendered from the coaching knowledge (version 6e6b6cf6fb1d); never edited by hand.

Each value the plan outline's `why` names as `default:<key>`, with its kind and basis. The kind says what sort of number it is (running-coach-hub#867): a plan setting, a detector, a window, how much data is enough (sufficiency), goal ambition, the safety envelope, sourced canon or plumbing.

- **return_credit:** capacity_weeks 26, kept_share 0.667, stopped_share 0.333, half_after 3, gone_after 8 (setting; claim load-detraining-front-loaded-after-stop).
- **odds:** likely_from 0.667, out_of_reach_below 0.2 (ambition; design inference).
- **recovery_week:** every 4, share 0.75, absorbed 0.8 (setting; design inference).
- **long_run_growth:** 0.08 (setting; claim load-single-session-spike-vs-30day-longest).
- **long_run_share:** 0.5 (setting; design inference).
- **reported_long_run_share:** 0.25 (setting; design inference).
- **easy_day_min_km:** 3.0 (setting; design inference).
- **long_run_target:** 5K minutes 90, 10K minutes 90, half_marathon km 22, minutes 135, marathon km 32, minutes 180, general minutes 90 (setting; claim longrun-longest-run-marathon-time-plateau; claim longrun-longest-run-half-marathon-time; claim longrun-economy-durability; design inference).
- **marathon_long_runs:** km 32, count 3 (setting; claim longrun-marathon-training-dose).
- **peak_km_factor:** anchors_km [30, 100], 5K [1.25, 1.1], 10K [1.25, 1.1], half_marathon [1.3, 1.15], marathon [1.4, 1.2] (setting; design inference).
- **peak_km_floor:** marathon 40 (setting; design inference).
- **key_long_runs:** half_marathon 2, marathon 3 (setting; claim longrun-marathon-training-dose; claim longrun-longest-run-half-marathon-time; design inference).
- **taper_depths:** [0.75, 0.5] (canon; claim taper-elite-distance-runner-practice).
- **hard_sessions:** base 1, develop 2, sharpen 2, taper 1, post_race 0 (setting; design inference).
- **block_days:** 84 (window; design inference).
- **no_goal_weeks:** 4 (plumbing; design inference).
- **km_band:** 0.1 (setting; design inference).
- **edge_margin:** share 0.03, evidence_min 3 (setting; design inference).
- **personal_evidence:** weeks 8, step_min 4, usual_day_share 0.5 (sufficiency; design inference).
- **return_ramp:** start 0.6, growth 0.3 (setting; claim load-return-after-bone-stress-graded; design inference).
- **low_feel_caps:** hard_sessions 0, week_km_over_previous 1.0 (envelope; operator decision; claim recovery-self-report-tracks-load-best).
- **threshold_vo2_fraction:** 0.88 (canon; design inference).
- **elevation_cost:** 0.02 (setting; design inference).
- **threshold_range:** [-0.01, 0.02] (setting; design inference).
- **interval_cs_floor:** cs_error_share 0.05, effort_s 720 (setting; design inference).
- **threshold_sessions:** days 42, block_minutes [5, 20], work_minutes 20, recovery_minutes 3 (setting; design inference).
- **return_to_quality:** race_days 10, no_hard_days 10, hard_sessions 2 (window; claim postrace-marathon-damage-markers-week; claim postrace-marathon-aerobic-capacity-7-days; design inference).
- **lthr_race_margin:** bpm 4, race_minutes [45, 90] (detector; design inference).
- **race_effort_range:** [0.0, 0.015] (setting; design inference).
- **search:** run_km 60, week_km 300 (plumbing; design inference).
- **session_shapes:** kinds easy week_kinds ["easy"], work_bands ["E"], warmup_minutes null, cooldown_minutes null, max_work_share null, recovery week_kinds ["easy"], work_bands ["E"], warmup_minutes null, cooldown_minutes null, max_work_share null, long week_kinds ["long"], work_bands ["E", "M"], warmup_minutes null, cooldown_minutes null, max_work_share null, strides week_kinds ["easy"], work_bands ["R"], warmup_minutes 10, cooldown_minutes null, max_work_share null, marathon_pace week_kinds ["easy", "long"], work_bands ["M"], warmup_minutes 10, cooldown_minutes 5, max_work_share null, sub_threshold week_kinds ["hard"], work_bands ["S"], warmup_minutes 15, cooldown_minutes 10, max_work_share null, threshold week_kinds ["hard"], work_bands ["T"], warmup_minutes 15, cooldown_minutes 10, max_work_share 0.1, intervals week_kinds ["hard"], work_bands ["I"], warmup_minutes 15, cooldown_minutes 10, max_work_share 0.08, repetition week_kinds ["hard"], work_bands ["R"], warmup_minutes 15, cooldown_minutes 10, max_work_share 0.05, race_specific week_kinds ["hard"], work_bands ["goal"], warmup_minutes 15, cooldown_minutes 10, max_work_share 0.15, goal_range [-0.02, 0.02] (setting; design inference).
- **threshold_structure:** rep_minutes [3, 20], recovery_minutes [0.5, 3], work_minutes [15, 40] (setting; claim intensity-threshold-intervals-elite-model; design inference).
- **sub_threshold_structure:** rep_minutes [3, 15], recovery_minutes [0.5, 2], work_minutes [20, 45] (setting; claim intensity-threshold-intervals-elite-model; design inference).
- **interval_structure:** rep_minutes [2, 5], recovery_minutes [1, 4], work_minutes [12, 30] (setting; claim intensity-long-intervals-over-sprints; claim intensity-long-reps-most-time-near-vo2max; claim intensity-30-30-hr-overstates-time-near-vo2max; design inference).
- **repetition_structure:** rep_minutes [0.2, 2], recovery_minutes [0.5, 6], work_minutes [4, 20] (setting; design inference).
- **marathon_pace_structure:** rep_minutes null, recovery_minutes null, work_minutes [10, 110] (setting; design inference).
- **work_floor:** threshold 20, sub_threshold 20, intervals 12 (setting; claim intensity-session-duration-dose-response-vo2max; design inference).
- **double_threshold:** min_week_km 80, min_run_days 6, max_days_per_week 1 (envelope; design inference).
- **base_covers:** ["threshold"] (setting; claim intensity-elite-pyramidal-to-polarized; design inference).
- **runner_normal:** weeks 16, half_life_weeks 6, established_weeks 8, capacity_weeks 52, capacity_run 4, credit_floor 0.25, down_share_max 0.5, report_gap_share 0.25 (setting; operator decision).
- **threshold_cs_ratio:** 0.95 (canon; operator decision).
- **climb:** block_gain 0.1, full_gain_weeks 12 (setting; operator decision).
- **credibility:** km_share 0.85, long_run_share 0.9, run_days 1, threshold_share 0.04, weeks 2 (detector; operator decision).
