# Media

This directory contains compact, reviewed figures for the completed 10K-step, batch-size-16 evaluation.

## Figures

- figures/suite_success_rates.svg — success rate for each of the five LIBERO suites.
- figures/task_success_distribution.svg — distribution of task-level outcomes across 130 tasks.
- figures/training_loss_10k_actual.svg — original curve with all 10,000 per-step loss records and the original 50-step moving average, sourced from the training run's loss-curve SVG.

The charts are derived from the CSV summary and recorded training-loss data. Their source values and limitations are documented in [the results analysis](../docs/results_analysis.md).

## Videos

Two compact Scene/Wrist excerpts are published under `videos/`:

- `videos/libero90_task07_open_top_drawer_success.mp4` — Task 07, episode 04, initial state 4, success in 258/400 control steps.
- `videos/libero90_task07_open_top_drawer_timeout.mp4` — the same task, episode 00, initial state 0, timeout at 400/400 control steps.
- `videos/README.md` documents provenance and the non-paired nature of this illustrative contrast.

The complete local evaluation archive contains selected Scene/Wrist recordings for 181 episodes (362 MP4 files). The full video set is not mirrored into this repository to keep it lightweight. These excerpts are illustrative evidence, not a substitute for the episode-level records; the timeout label does not identify the physical failure cause. Do not upload credentials, private machine details, raw datasets or unreviewed third-party media.
