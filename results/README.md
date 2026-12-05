# Results

This directory contains compact, reviewed summaries for the completed 10K-step, batch-size-16 fine-tuned π0.5 run.

## Files

- per_task_results_5trials.csv — all 130 task-level results (five trials per task), including successes, timeouts, errors and success rate.
- suite_summary_5suite.csv — five-suite episode counts, success rates and descriptive Wilson intervals.
- task_success_distribution.csv — number of tasks grouped by their number of successes out of five trials.
- training_loss_1k_segment_mean.csv — mean training loss for each 1,000-step segment of the 10K run.

## Headline result

Across Spatial, Object, Goal, LIBERO-10 and LIBERO-90:

- 130 tasks, 650 episodes.
- 234 successes, 416 timeouts, 0 recorded execution errors.
- Episode-weighted aggregate success rate: 36.0%.
- First four suites only: 123/200 = 61.5%. This is a subset, not the five-suite aggregate.

## Data handling

The full local archive contains episode-level records, per-task CSV files, summary JSON files and selected videos. The complete archive is retained outside this repository because it includes hundreds of video files. Do not publish private host paths, raw datasets, simulator state dumps or model checkpoints.

All task-level rates use five trials and therefore change in 20-percentage-point increments. The Wilson intervals are descriptive episode-level approximations and do not account for within-task dependence. A matched Base evaluation for the current 10K checkpoint is not present; do not claim a measured improvement over Base from these files alone.
