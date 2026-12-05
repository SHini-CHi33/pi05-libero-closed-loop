# Media

This directory contains compact, reviewed figures for the completed 10K-step, batch-size-16 evaluation.

## Figures

- figures/suite_success_rates.svg — success rate for each of the five LIBERO suites.
- figures/task_success_distribution.svg — distribution of task-level outcomes across 130 tasks.
- figures/training_loss_10k_actual.svg — original curve with all 10,000 per-step loss records and the original 50-step moving average, sourced from the training run's loss-curve SVG.

The charts are derived from the CSV summary and recorded training-loss data. Their source values and limitations are documented in [the results analysis](../docs/results_analysis.md).

## Videos

Four original Scene/Wrist recordings are published under `videos/` for LIBERO-90 Task 07 (`open the top drawer of the cabinet`):

- `videos/libero90_task07_open_top_drawer_success_scene.mp4` and `_wrist.mp4` — episode 04, initial state 4, success in 258/400 control steps; 224×224, 10 fps, 25.8 seconds.
- `videos/libero90_task07_open_top_drawer_timeout_scene.mp4` and `_wrist.mp4` — episode 00, initial state 0, timeout at 400/400 control steps; 224×224, 10 fps, 40 seconds.
- These files are the original evaluation recordings: no resize, frame-rate reduction or re-encoding was applied. `videos/README.md` documents provenance and the non-paired nature of this illustrative contrast.

The complete local evaluation archive contains selected Scene/Wrist recordings for 181 episodes (362 MP4 files); only these two representative episodes are mirrored here. The videos are illustrative evidence, not a substitute for episode-level records; the timeout label does not identify the physical failure cause. Do not upload credentials, private machine details, raw datasets or unreviewed third-party media.
