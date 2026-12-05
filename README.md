# π0.5 LoRA Fine-Tuning and Closed-Loop Evaluation on LIBERO

**Demonstration-based adaptation of a pretrained Vision-Language-Action policy, followed by multi-suite closed-loop evaluation in simulation.**

[中文说明](README_zh.md) · [Method](docs/method.md) · [Evaluation protocol](docs/evaluation_protocol.md) · [Results analysis](docs/results_analysis.md) · [Environment](docs/environment.md)

> **Status: five-suite evaluation completed.** The current fine-tuned checkpoint was evaluated on Spatial, Object, Goal, LIBERO-10 and LIBERO-90: 130 tasks, 650 episodes, 234 successes (36.0%), 416 timeouts and zero recorded execution errors.

## Project question

This project studies demonstration-based fine-tuning of pretrained π0.5 on LIBERO and evaluates the resulting policy through closed-loop robot interaction in simulation. The primary evidence is task completion under a recorded evaluation protocol; training loss is reported separately and is not treated as a proxy for success rate.

This repository documents one fine-tuned run. **It does not contain a matched Base π0.5 evaluation for this 10K checkpoint**, so the reported results do not establish a causal improvement over the pretrained model.

## Results at a glance

| Suite | Tasks | Episodes | Successes | Timeouts | Errors | Success rate |
|---|---:|---:|---:|---:|---:|---:|
| LIBERO-Spatial | 10 | 50 | 25 | 25 | 0 | 50.0% |
| LIBERO-Object | 10 | 50 | 42 | 8 | 0 | **84.0%** |
| LIBERO-Goal | 10 | 50 | 36 | 14 | 0 | 72.0% |
| LIBERO-10 | 10 | 50 | 20 | 30 | 0 | 40.0% |
| LIBERO-90 | 90 | 450 | 111 | 339 | 0 | 24.7% |
| **All five suites** | **130** | **650** | **234** | **416** | **0** | **36.0%** |

[Full 130-task results CSV](results/per_task_results_5trials.csv) · [Suite summary CSV](results/suite_summary_5suite.csv) · [Task distribution CSV](results/task_success_distribution.csv) · [Training loss segment means](results/training_loss_1k_segment_mean.csv)

The episode-weighted five-suite success rate is 36.0%. The first four suites alone have 123/200 successes (61.5%); this is a subset result, not the complete benchmark result. LIBERO-90 accounts for 450/650 episodes and 339/416 timeouts, so it has a large effect on the overall aggregate.

![Suite-level success rates](media/figures/suite_success_rates.svg)

Across 130 tasks (five trials per task), 59 tasks had 0/5 successes, 20 had 5/5 successes, and the remaining 51 had between one and four successes. The per-task resolution is therefore coarse (20 percentage points per trial).

![Distribution of task success counts](media/figures/task_success_distribution.svg)

## Fine-tuning setup

| Item | Recorded configuration |
|---|---|
| Base policy | π0.5 |
| Dataset | physical-intelligence/libero |
| Fine-tuning | LoRA-enabled OpenPI configuration |
| PaliGemma variant | gemma_2b_lora |
| Action Expert variant | gemma_300m_lora |
| Training steps | **10,000** |
| Batch size | **16** |
| Action horizon | 10 |
| Model action dimension | 32 |
| Accelerator | 1 × NVIDIA A100 40GB |
| Training objective | Supervised Flow Matching on demonstrations |

The figure plots all 10,000 recorded per-step loss values from the original training CSV, together with the original 50-step moving average. Loss decreased from 0.0916 at step 0 to 0.0274 at step 9,999 (about 70.1%). One isolated spike was recorded at step 9,923 (loss 0.2189, gradient norm 22.268); the next step returned to the surrounding range. See [method and training notes](docs/method.md).

![Actual per-step training loss with a 50-step moving average](media/figures/training_loss_10k_actual.svg)

This is a **LoRA-enabled** configuration, not a claim that only the low-rank adapter matrices were trainable. The configured trainable filter also determines which parameters are updated. The training objective is demonstration-supervised Flow Matching, not online reinforcement learning.

## Closed-loop evaluation protocol

- Five suites: Spatial, Object, Goal, LIBERO-10 and LIBERO-90.
- 5 trials per task: 130 tasks and 650 attempted episodes.
- Seed: 7; image input resized to 224 × 224.
- Action chunk horizon: 10; replanning interval: 5 executed actions.
- Initial wait: 10 steps.
- Scene/agent-view and Wrist observations were supplied to the policy. Selected recordings include both views.
- Outcomes are success, timeout or error. All 650 attempts were recorded as valid; there were 416 timeouts and zero execution errors.

The evaluation archive contains 362 MP4 files: paired Scene and Wrist recordings for 181 selected episodes (71 successes and 110 timeouts). This is a selected subset, not a recording of every episode. See the [full results analysis](docs/results_analysis.md) and [evaluation protocol](docs/evaluation_protocol.md).

## Representative closed-loop videos

Original, un-re-encoded Scene and Wrist recordings are included for **LIBERO-90 Task 07 — open the top drawer of the cabinet**:

| Success example | Timeout example |
|---|---|
| Episode 04 · initial state 4 · 258/400 steps<br>[Scene · 224×224 · 10 fps · 25.8 s](media/videos/libero90_task07_open_top_drawer_success_scene.mp4) · [Wrist](media/videos/libero90_task07_open_top_drawer_success_wrist.mp4) | Episode 00 · initial state 0 · 400/400 steps<br>[Scene · 224×224 · 10 fps · 40 s](media/videos/libero90_task07_open_top_drawer_timeout_scene.mp4) · [Wrist](media/videos/libero90_task07_open_top_drawer_timeout_wrist.mp4) |

These are two different initial states, not a matched comparison. Task 07 achieved 1/5 successes in this run. The timeout label only means the task was not completed within 400 control steps; it does not identify the physical failure cause. See [video provenance and notes](media/videos/README.md).

## Reproduction and artifacts

This repository is an experiment record and documentation layer around the upstream OpenPI and LIBERO projects; it is not a fork or replacement for either codebase. The 8.9 GB model checkpoint, raw dataset and complete video archive are not committed here. The checkpoint is retained separately on the training server; public repository artifacts contain reviewed summaries and compact figures only.

See [environment notes](docs/environment.md) for the separated policy-server/client setup and host-specific rendering notes. The CSV summaries in results/ are derived from the completed evaluation records.

## Limitations

- No matched Base-policy evaluation is included for this 10K, batch-size-16 checkpoint. The results must not be presented as a measured Base-to-fine-tuned gain.
- Five trials per task give coarse task-level estimates. Task rankings are descriptive, not statistically conclusive.
- The overall Wilson interval (32.4%–39.8%) is an episode-level binomial approximation; it does not account for dependence among trials within the same task.
- A timeout shows that the task was not completed within its configured step limit. It does not, by itself, identify whether the cause was perception, localization, grasping, contact, trajectory execution or planning.
- A lower training loss does not guarantee higher closed-loop success.

## References

- [OpenPI](https://github.com/Physical-Intelligence/openpi)
- [LIBERO](https://github.com/Lifelong-Robot-Learning/LIBERO)
- [Robosuite](https://github.com/ARISE-Initiative/robosuite)
- [MuJoCo](https://mujoco.org/)

## License

No license has been added yet. Project documentation and derived result summaries are distinct from upstream source code, model weights, datasets and benchmark assets; their respective licensing terms must be respected.
