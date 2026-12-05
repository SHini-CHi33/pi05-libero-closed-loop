# Representative LIBERO-90 Rollouts

These original recordings are selected visual examples from the completed five-trial-per-task evaluation. They are illustrative examples, not exhaustive recordings or a matched policy comparison.

## Same task, two different initial states

**Suite / task:** LIBERO-90, Task 07 — `open the top drawer of the cabinet`

| Outcome | Episode | Initial-state index | Control steps | Result |
|---|---:|---:|---:|---|
| Success | 04 | 4 | 258 / 400 | Success predicate reached |
| Timeout | 00 | 0 | 400 / 400 | Step limit reached before success |

**Original recordings (no resizing or re-encoding):**

- Success, episode 04: [Scene · 224×224 · 10 fps · 25.8 s](libero90_task07_open_top_drawer_success_scene.mp4) · [Wrist](libero90_task07_open_top_drawer_success_wrist.mp4)
- Timeout, episode 00: [Scene · 224×224 · 10 fps · 40 s](libero90_task07_open_top_drawer_timeout_scene.mp4) · [Wrist](libero90_task07_open_top_drawer_timeout_wrist.mp4)

The Scene and Wrist views are kept as separate original MP4 files rather than composited or downsampled. This preserves their native resolution, frame rate and full episode duration.

The two episodes belong to the same task but use different initial-state indices (4 and 0). This is an illustrative success/timeout contrast, **not** a paired controlled comparison. Task 07 achieved 1/5 successes overall in this run. The timeout label records that the success predicate was not reached within 400 control steps; the clip alone does not identify the underlying cause.

## Provenance

Run: `pi05_10k_libero_90_5trials`  
Checkpoint: `base_lora_full_libero_bs16_10k_xla0_20261203_222120`, step 9999  
Seed: 7  
Input resize: 224×224  
Action horizon: 10; replanning interval: 5 executed actions  
