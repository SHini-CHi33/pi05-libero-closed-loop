# Method: π0.5 Demonstration-Based Fine-Tuning

## Objective

Test whether adapting pretrained π0.5 on LIBERO demonstrations changes closed-loop manipulation performance. This is supervised demonstration-based fine-tuning, not online reinforcement learning; no LIBERO reward is used to update the policy during this run.

## Data and preprocessing

- Dataset: physical-intelligence/libero.
- The training data configuration uses task-derived prompts and LIBERO normalization assets.
- extra_delta_transform=False because the LIBERO action representation is already in the intended delta convention.
- Raw data are not redistributed here. Follow the dataset's access and license requirements.

## Model configuration

The OpenPI training configuration is named pi05_libero_lora:

| Component | Variant |
|---|---|
| Policy | π0.5 (pi05=True) |
| PaliGemma | gemma_2b_lora |
| Action Expert | gemma_300m_lora |
| Action horizon | 10 |

The model uses LoRA-enabled variants plus the configured freeze filter. Do not describe this run as training only adapter matrices.

Recorded shape-only parameter count:
- Total: 3,403,421,456
- Marked trainable: 466,957,072
- Marked frozen: 2,936,464,384

These are configuration-time counts, not a claim that all trainable parameters are LoRA matrices.

## Training snapshot

| Hyperparameter | Value |
|---|---:|
| Steps | 30,000 |
| Batch size | 1 |
| Warmup | 10,000 steps |
| Peak LR | 5e-5 |
| Decay steps | 1,000,000 |
| Decay LR | 5e-5 |
| Gradient clipping norm | 1.0 |
| EMA decay | None |

The configured peak and decay learning rates are equal; do not describe this as a conventional decay to a lower final learning rate.

A complete 30K-step loss log was not retained. A few terminal observations are not a substitute for the full curve and are not presented as one.

## Flow Matching objective

Let a be a demonstrated action target and epsilon sampled noise. The interpolation path is:

$$
x_t = t epsilon + (1-t)a
$$

with target velocity:

$$
v_t = epsilon-a.
$$

The model predicts the velocity conditioned on observation o and time t:

$$
L_FM = E[ || v_theta(x_t,t,o) - (epsilon-a) ||_2^2 ].
$$

This objective fits demonstrated action distributions; it does not directly measure task completion after closed-loop execution.

## Normalization and action dimensions

Base and Fine-tuned policies must use the same LIBERO normalization assets and client-side observation preprocessing during evaluation. The Base model weights remain pretrained; disclose the use of benchmark-specific normalization assets when describing the setup.

The recorded OpenPI configuration pads state/action representations to the model's expected dimensions. The LIBERO environment boundary remains seven-dimensional for actions. The additional delta transform is disabled as noted above.

## Interpretation

Training loss, per-task success, aggregate success and videos are different forms of evidence. A small LIBERO Spatial run can reveal trends but cannot establish general improvement across all manipulation tasks.