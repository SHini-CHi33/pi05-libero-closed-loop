# Closed-Loop Evaluation Protocol

## Goal and completed run

Evaluate the fine-tuned π0.5 checkpoint in LIBERO simulation using a consistent policy-server/client setup. The completed run covers five suites:

- libero_spatial: 10 tasks
- libero_object: 10 tasks
- libero_goal: 10 tasks
- libero_10: 10 tasks
- libero_90: 90 tasks

Each task was attempted 5 times, for 130 tasks and 650 episodes total.

**Important scope note:** the archived run contains the fine-tuned policy only. It does not contain a matched Base π0.5 evaluation for this 10K, batch-size-16 checkpoint. Therefore, this run measures the fine-tuned policy's absolute performance under the recorded protocol; it does not establish a Base-to-fine-tuned improvement.

## Recorded settings

| Setting | Value |
|---|---|
| Checkpoint run | base_lora_full_libero_bs16_10k_xla0_20261203_222120 |
| Training step | 9,999 |
| Trials per task | 5 |
| Seed | 7 |
| Input resize | 224 × 224 |
| Action horizon | 10 |
| Replanning interval | 5 executed actions |
| Initial wait | 10 steps |
| Wrist observations | Enabled as policy input |
| Video views | Selected Scene and Wrist recordings |
| Rendering backend in recorded run | OSMesa |

A common seed supports reproducibility but does not guarantee bit-for-bit identical simulator states by itself. For future Base/Fine-tuned comparisons, pair the same task and initial-state index, use the same seed and reset procedure, and record the client code revision.

## Controlled variables for future comparisons

Base and Fine-tuned runs should match on:

1. Task suite, task order and per-task initial-state indices.
2. Environment seed and reset procedure.
3. Camera settings, image rotation and resize behavior.
4. State construction and action interface.
5. Initial wait steps, action-chunk execution and replanning interval.
6. Per-task maximum episode steps.
7. Success detection and outcome accounting.

The client supplies both Scene/agent-view and Wrist images to the policy. Simulator images are resized to 224 × 224 for policy input. Disabling Wrist video recording must not remove Wrist observations from policy input.

## Outcome definitions

- **success:** the environment's task-success predicate is satisfied.
- **timeout:** the episode reaches its configured step limit without success.
- **error:** an exception or infrastructure/runtime failure interrupts execution.

For valid episodes:

$$
\text{Success Rate} = \frac{N_{success}}{N_{success}+N_{timeout}}.
$$

Always report attempted episodes and errors separately. A zero-error run is not the same as a 100%-success run.

## Completed results

| Suite | Tasks | Attempted | Valid | Successes | Timeouts | Errors | Success rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| libero_spatial | 10 | 50 | 50 | 25 | 25 | 0 | 50.0% |
| libero_object | 10 | 50 | 50 | 42 | 8 | 0 | 84.0% |
| libero_goal | 10 | 50 | 50 | 36 | 14 | 0 | 72.0% |
| libero_10 | 10 | 50 | 50 | 20 | 30 | 0 | 40.0% |
| libero_90 | 90 | 450 | 450 | 111 | 339 | 0 | 24.7% |
| **All suites** | **130** | **650** | **650** | **234** | **416** | **0** | **36.0%** |

The first four suites alone yield 123/200 = 61.5%; this subset must not be reported as the five-suite aggregate. LIBERO-90 contributes 450/650 episodes and 339/416 timeouts.

The overall Wilson 95% interval is 32.4%–39.8% using an episode-level binomial approximation. This interval does not model dependence among repeated trials within the same task.

See [suite summaries](../results/suite_summary_5suite.csv), [task-success distribution](../results/task_success_distribution.csv) and [detailed analysis](results_analysis.md).

## Video and record outputs

The local evaluation archive contains:

- 650 episode records across the five suites.
- 130 task-level summaries.
- 5 suite-level summary JSON files.
- 362 MP4 files: Scene/Wrist pairs for 181 selected episodes (71 successes and 110 timeouts).

The video collection is a selected subset, not one video pair per episode. The full archive is retained outside this repository; only reviewed aggregate data and compact figures are committed here.

## Staged sample sizes

| Episodes per task per model | Per model on Spatial | Use |
|---:|---:|---|
| 5 | 50 | Exploratory sweep |
| 10 | 100 | More informative project comparison |
| 50 | 500 | Larger evaluation |

Five trials per task are useful for an initial sweep but give coarse per-task rates in 20-point increments. More trials and matched Base/Fine-tuned runs are needed for stronger comparative claims.
