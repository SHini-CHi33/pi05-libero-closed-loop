# Closed-Loop Evaluation Protocol

## Goal and benchmark

Compare pretrained Base π0.5 and LIBERO-demonstration-fine-tuned π0.5 under matched simulation conditions. The initial suite is libero_spatial (10 tasks). The primary outcome is task success, not training loss.

For each run, record the model label, run name, task ID, trial/initial-state index, seed, checkpoint identifier, attempted/valid episode counts, successes, timeouts, errors, episode length and wall-clock duration when available.

## Controlled variables

Base and Fine-tuned runs should match on:
1. Task suite, task order and per-task initial-state indices.
2. Environment seed and reset procedure.
3. Camera settings, image rotation and resize behavior.
4. State construction and action interface.
5. Initial wait steps, action-chunk execution and replanning interval.
6. Per-task maximum episode steps.
7. Success detection and outcome accounting.

The client supplies both Scene/agent-view and Wrist images to the policy. Simulator images are rendered at 256×256 and resized to 224×224 for policy input. Disabling Wrist video recording must not remove Wrist observations from policy input.

The current client uses a 10-step initial wait and replans every 5 executed actions. Confirm the exact script revision used for each run.

### Seeds and initial states

A shared seed supports reproducibility but does not prove bit-for-bit identical simulator states by itself. Pair the same task and initial-state index, use the same seed and record reset behavior. Different policies are expected to produce different trajectories after initialization.

## Outcome definitions

- **success:** the environment's task-success predicate is satisfied.
- **timeout:** the episode reaches the configured step limit without success.
- **error:** an exception or infrastructure/runtime failure interrupts execution.

Report errors separately. For valid episodes:

$$ Success\ Rate = N_{success}/(N_{success}+N_{timeout}) $$

Also publish attempted episodes and errors, so excluding execution errors cannot make a run appear artificially strong.

## Outputs

- episodes.csv — one record per episode.
- per_task.csv — task-wise summary.
- summary.json — run-level summary.
- Selected videos — first success and first normal timeout/failure per task, with optional Wrist-camera video.

Keep model runs in separate unique directories; never overwrite previous runs. Video selection must not alter the images passed to the policy.

## Staged sample sizes

| Episodes per task per model | Per model | Combined | Use |
|---:|---:|---:|---|
| 5 | 50 | 100 | Exploratory comparison |
| 10 | 100 | 200 | More informative project comparison |
| 50 | 500 | 1,000 | Larger evaluation |

A 50+50 run is useful for end-to-end validation and trend discovery, but uncertainty remains large. 100+100 is a reasonable next milestone. 500+500 is not a prerequisite for publishing the project or beginning job applications; it is a later strengthening step.

Report task-wise rates and sample counts. For statistical interpretation, consider paired analysis using matched task/initial-state trials.

## Reporting template

| Model | Suite | Attempted | Valid | Successes | Timeouts | Errors | Success rate |
|---|---|---:|---:|---:|---:|---:|---:|
| Base | libero_spatial | — | — | — | — | — | Pending |
| Fine-tuned | libero_spatial | — | — | — | — | — | Pending |

Only fill values from saved summaries and cross-check them against episode-level records.