# π0.5 Fine-Tuning and Closed-Loop Evaluation on LIBERO

**Demonstration-based adaptation of a pretrained Vision-Language-Action policy, followed by controlled closed-loop evaluation in simulation.**

[中文说明](README_zh.md) · [Method](docs/method.md) · [Evaluation protocol](docs/evaluation_protocol.md) · [Environment](docs/environment.md)

> **Status:** The 30,000-step fine-tuning run is complete. The LIBERO evaluation and recording pipeline is prepared; matched Base-versus-Fine-tuned evaluation is in progress. Success-rate results will be published only after the corresponding episodes have completed and been checked.

## Research question

Does fine-tuning a pretrained π0.5 policy on LIBERO demonstrations improve its **closed-loop manipulation success rate**?

- **Base:** pretrained π0.5 checkpoint.
- **Fine-tuned:** π0.5 after demonstration-based fine-tuning on LIBERO.

The comparison measures task completion in simulation, not training loss alone. The Base policy uses the same LIBERO observation/action normalization pipeline as the fine-tuned policy; its model weights remain the pretrained checkpoint.

## Pipeline

```text
LIBERO demonstrations
        |
        v
π0.5 demonstration-based fine-tuning (Flow Matching, 30K steps)
        |
        v
Fine-tuned policy checkpoint
        |
        +-----------------------------+
        |                             |
        v                             v
Pretrained Base policy        Fine-tuned policy
        |                             |
        +--------------+--------------+
                       |
                       v
             LIBERO closed-loop rollout
             MuJoCo / Robosuite
                       |
                       v
         Episode records, task summaries,
                  selected videos
```

## Fine-tuning snapshot

| Item | Configuration |
|---|---|
| Base model | π0.5 |
| Dataset | physical-intelligence/libero |
| PaliGemma variant | gemma_2b_lora |
| Action Expert variant | gemma_300m_lora |
| Training steps | **30,000** |
| Batch size | **1** |
| Action horizon | **10** |
| Warmup steps | **10,000** |
| Configured peak / decay LR | 5e-5 |
| EMA | Disabled |

This is a **LoRA-enabled** configuration. The configured freeze filter determines trainable parameters; this run must not be described as training only the low-rank adapter matrices. A shape-only parameter count recorded for this configuration was approximately 3.40B total / 466.96M trainable parameters.

The objective is supervised Flow Matching on demonstrations, **not reinforcement-learning fine-tuning**. No simulator reward was used to update the policy during this training run. See [method](docs/method.md).

## Closed-loop evaluation

The initial comparison targets libero_spatial (10 tasks). Base and Fine-tuned runs should use matched task order, initial-state indices, seed, image preprocessing, action/replanning settings and episode limits.

- Both Scene/agent-view and Wrist observations are policy inputs.
- Simulator images are rendered at 256×256 and resized to 224×224 for policy input.
- Episode outcomes are success, timeout or error. Runtime errors are reported separately.
- The evaluation pipeline records episode-level and task-level CSV/JSON summaries and selected success/failure videos.

See [evaluation protocol](docs/evaluation_protocol.md).

### Results

| Model | Episodes | Successes | Success rate |
|---|---:|---:|---:|
| Base π0.5 | Pending | — | — |
| Fine-tuned π0.5 | Pending | — | — |

No improvement claim is made before matched evaluation runs are complete. Report sample counts and task-wise results alongside aggregate rates.

## Repository structure

```text
README.md
README_zh.md
docs/
  method.md
  evaluation_protocol.md
  environment.md
results/README.md
media/README.md
```

Project-specific source files will be added after extracting the minimal changes from the working OpenPI checkout and reviewing upstream licensing and third-party notices. This repository is not a replacement for OpenPI or LIBERO.

## Reproduction overview

Run the OpenPI policy server and LIBERO client as separate processes. For each run, record the run name, checkpoint, task suite, seed and trial count; preserve episodes.csv, per_task.csv and summary.json. Exact commands are documented in [environment notes](docs/environment.md) and will be synchronized with the sanitized scripts committed here.

## Scope and limitations

- Fine-tuning does not necessarily improve every LIBERO task.
- A lower Flow Matching loss does not prove higher closed-loop success.
- Small evaluation batches are exploratory; larger matched runs are needed for stronger conclusions.
- Do not upload checkpoints, raw datasets, credentials, private machine details or unreviewed third-party code.

## References

- [OpenPI](https://github.com/Physical-Intelligence/openpi)
- [LIBERO](https://github.com/Lifelong-Robot-Learning/LIBERO)
- [Robosuite](https://github.com/ARISE-Initiative/robosuite)
- [MuJoCo](https://mujoco.org/)

## License

No license has been added yet. Project code, upstream code, model weights and benchmark assets may have different licensing terms; a license will be selected after review.