# Full LIBERO Evaluation Analysis

## 1. Run scope

This report summarizes the completed fine-tuned π0.5 evaluation:

- Checkpoint identifier: base_lora_full_libero_bs16_10k_xla0_20261203_222120, step 9999.
- Five suites: libero_spatial, libero_object, libero_goal, libero_10 and libero_90.
- 130 tasks; five trials per task; 650 episodes.
- Evaluation settings recorded in the suite summaries: seed 7, resize 224, replan interval 5, initial wait 10, Wrist-video recording enabled.
- Every scheduled task received five attempts; all 650 episodes had a valid outcome record.

This is a fine-tuned-policy evaluation, not a matched Base-vs-Fine-tuned comparison.

## 2. Suite-level results

| Suite | Tasks | Episodes | Successes | Timeouts | Errors | Success rate | Wilson 95% interval |
|---|---:|---:|---:|---:|---:|---:|---:|
| Spatial | 10 | 50 | 25 | 25 | 0 | 50.0% | 36.6–63.4% |
| Object | 10 | 50 | 42 | 8 | 0 | 84.0% | 71.5–91.7% |
| Goal | 10 | 50 | 36 | 14 | 0 | 72.0% | 58.3–82.5% |
| LIBERO-10 | 10 | 50 | 20 | 30 | 0 | 40.0% | 27.6–53.8% |
| LIBERO-90 | 90 | 450 | 111 | 339 | 0 | 24.7% | 20.9–28.9% |
| **All five suites** | **130** | **650** | **234** | **416** | **0** | **36.0%** | **32.4–39.8%** |

The headline rate is episode-weighted: 234/650 = 36.0%. The unweighted mean of the five suite rates is 54.1%; it answers a different question because it gives the 50-episode suites and the 450-episode LIBERO-90 suite equal weight.

The first four suites sum to 123/200 = 61.5%. LIBERO-90 contributes 450/650 = 69.2% of episodes and 339/416 = 81.5% of all timeouts. Its lower success rate therefore has a large effect on the full aggregate.

## 3. Task-level outcome distribution

Each of the 130 tasks was attempted five times.

| Successes per task | Number of tasks | Share |
|---:|---:|---:|
| 0/5 | 59 | 45.4% |
| 1/5 | 13 | 10.0% |
| 2/5 | 10 | 7.7% |
| 3/5 | 11 | 8.5% |
| 4/5 | 17 | 13.1% |
| 5/5 | 20 | 15.4% |

The complete per-task table is available in [per_task_results_5trials.csv](../results/per_task_results_5trials.csv).

- 72/130 tasks (55.4%) had at most one success.
- 37/130 tasks (28.5%) had at least four successes.
- In LIBERO-90 specifically, 55/90 tasks (61.1%) had 0/5 successes and 8/90 (8.9%) had 5/5 successes.

With only five attempts per task, task-level rates have 20-percentage-point granularity. These counts are descriptive and should not be treated as stable estimates of task difficulty.

## 4. Representative task outcomes

Examples of tasks with 5/5 successes:

- Spatial task 2: pick up the black bowl from table center and place it on the plate.
- Object task 1: pick up the cream cheese and place it in the basket.
- Goal task 3: open the top drawer and put the bowl inside.
- LIBERO-10 task 7: put both the alphabet soup and cream cheese box in the basket.
- LIBERO-90 task 28: close the top drawer of the cabinet.

Examples with 0/5 successes:

- Goal task 0: open the middle drawer of the cabinet.
- LIBERO-10 task 3: put the black bowl in the bottom drawer and close it.
- LIBERO-10 task 8: put both moka pots on the stove.
- LIBERO-10 task 9: put the yellow and white mug in the microwave and close it.
- LIBERO-90 tasks 3–5: place different objects in the top drawer and close it.

These examples motivate follow-up video analysis but do not establish a general causal explanation. For example, success/failure differences across drawer tasks may depend on object, drawer, initial state and instruction composition.

## 5. Outcome and video accounting

- Successes: 234.
- Timeouts: 416.
- Recorded execution errors: 0.
- All unsuccessful episodes were labeled timeout and reached their task-specific max_steps.
- Video archive: 362 MP4 files, representing 181 selected episodes with Scene and Wrist pairs.
- The selected videos cover 71 successful and 110 timeout episodes. They are not a complete recording of all 650 episodes.

### Representative Task 07 excerpts

The repository includes the original, un-re-encoded Scene and Wrist recordings for LIBERO-90 Task 07, `open the top drawer of the cabinet`:

- Success: episode 04, initial-state index 4, success after 258/400 control steps; Scene and Wrist are each 224×224 at 10 fps, 25.8 seconds long.
- Timeout: episode 00, initial-state index 0, reached 400/400 control steps without success; Scene and Wrist are each 224×224 at 10 fps, 40 seconds long.

The two views are stored as separate original MP4s; they were not resized, downsampled or re-encoded.

Task 07 had 1/5 successes overall. The clips are from different initial states and are not a paired controlled comparison. They are included to make the rollout behavior inspectable, not to support a causal explanation. The timeout label alone does not identify whether the underlying cause was visual grounding, object localization, approach motion, grasp/contact, manipulation, placement or multi-step planning. See [video provenance and links](../media/videos/README.md).

A timeout means that the success predicate was not reached before the episode horizon.

## 6. Statistical cautions

The overall Wilson 95% interval is 32.4%–39.8%; suite-level intervals are included in suite_summary_5suite.csv. These are episode-level binomial approximations. Because trials are grouped by task and may share initial-state structure, the intervals do not model cluster dependence and may understate uncertainty.

No matched Base π0.5 evaluation is included for this 10K, batch-size-16 checkpoint. Earlier exploratory runs used a different training configuration and evaluation sample count; they must not be pooled with this run or used as a substitute for a matched baseline.

## 7. Training and closed-loop interpretation

The training CSV records loss falling from 0.0916 to 0.0274 over 10,000 steps (about 70.1%). The repository now includes the [original per-step loss curve](../media/figures/training_loss_10k_actual.svg), containing all 10,000 recorded loss values and the original 50-step moving average. This demonstrates lower supervised training objective values, not a direct measure of closed-loop improvement. The wide differences among suite success rates reinforce the need to inspect task-level failures and run matched baselines before making comparative claims.

## 8. Next experiments

1. Run a matched Base π0.5 baseline using the same suite/task order, seed, initial-state indices, image preprocessing, action horizon, replanning interval and episode limits.
2. Repeat selected suites with more trials per task, especially tasks near 0/5 or 5/5.
3. Review paired Scene/Wrist videos for representative successes and timeouts; annotate observable failure stages rather than inferring causes from timeout labels.
4. Stratify failures by task attributes: object identity, target location, drawer/door interaction, placement, multi-step instruction and spatial relation.
5. Keep training loss, task-wise success, aggregate success and video interpretation as separate evidence streams.
