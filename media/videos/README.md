# Representative LIBERO-90 Rollouts

These short clips are selected visual examples from the completed five-trial-per-task evaluation. They are illustrative excerpts, not exhaustive recordings or a matched policy comparison.

## Same task, two different initial states

**Suite / task:** LIBERO-90, Task 07 — `open the top drawer of the cabinet`

| Outcome | Episode | Initial-state index | Control steps | Result |
|---|---:|---:|---:|---|
| Success | 04 | 4 | 258 / 400 | Success predicate reached |
| Timeout | 00 | 0 | 400 / 400 | Step limit reached before success |

- [Watch successful rollout (12-second excerpt)](libero90_task07_open_top_drawer_success.mp4)
- [Watch timeout rollout (12-second excerpt)](libero90_task07_open_top_drawer_timeout.mp4)

Each video places the Scene view on the left and Wrist view on the right. Both are compact 240×136, 4-fps H.264 excerpts for repository preview; the original evaluation recordings remain in the local experiment archive.

The two episodes belong to the same task but use different initial-state indices (4 and 0). This is an illustrative success/timeout contrast, **not** a paired controlled comparison. Task 07 achieved 1/5 successes overall in this run. The timeout label records that the success predicate was not reached within 400 control steps; the clip alone does not identify the underlying cause.

## Provenance

Run: `pi05_10k_libero_90_5trials`  
Checkpoint: `base_lora_full_libero_bs16_10k_xla0_20261203_222120`, step 9999  
Seed: 7  
Input resize: 224×224  
Action horizon: 10; replanning interval: 5 executed actions  
