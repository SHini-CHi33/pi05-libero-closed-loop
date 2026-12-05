# Method: π0.5 Demonstration-Based Fine-Tuning

## Objective

Adapt a pretrained π0.5 policy on LIBERO demonstrations and evaluate the resulting policy through closed-loop task execution. This is supervised demonstration-based fine-tuning, not online reinforcement learning: no simulator reward was used to update the policy during this training run.

## Data and preprocessing

- Dataset: physical-intelligence/libero.
- The training data configuration uses task-derived language prompts and LIBERO normalization assets.
- extra_delta_transform=False because the LIBERO action representation is already in the intended delta convention.
- Raw demonstrations are not redistributed in this repository. Follow the dataset's access and license requirements.

## Model configuration

The OpenPI training configuration is named pi05_libero_lora.

| Component | Recorded variant |
|---|---|
| Policy | π0.5 (pi05=True) |
| PaliGemma | gemma_2b_lora |
| Action Expert | gemma_300m_lora |
| Action horizon | 10 |
| Model action dimension | 32 |

The model uses LoRA-enabled variants together with a configured trainable/freeze filter. Do not describe the run as updating only low-rank adapter matrices. The filter determines the full set of trainable parameters.

## Completed training run

| Hyperparameter / artifact | Value |
|---|---:|
| Training steps | **10,000** |
| Batch size | **16** |
| Accelerator | 1 × NVIDIA A100 40GB |
| Initial logged loss | 0.0916 |
| Final logged loss (step 9,999) | 0.0274 |
| Relative reduction from first to final logged loss | about 70.1% |
| Checkpoint identifier | base_lora_full_libero_bs16_10k_xla0_20261203_222120 / step 9999 |

The figure plots all 10,000 raw per-step loss values from the original training CSV and the original 50-step moving average. It decreases sharply in the early phase and changes more slowly in the later phase. The mean loss by 1,000-step segment is provided in the repository figure. One isolated event appears at step 9,923 (loss 0.2189; gradient norm 22.268); the following step returns to the surrounding range. This single event is not, by itself, evidence of sustained divergence.

![Actual per-step training loss with a 50-step moving average](../media/figures/training_loss_10k_actual.svg)

## Flow Matching objective

Let a be a demonstrated action target and epsilon a sampled noise vector. The interpolation path is:

$$
x_t = t \epsilon + (1-t)a
$$

with target velocity:

$$
v_t = \epsilon-a.
$$

The model predicts velocity conditioned on observation o and time t:

$$
L_{FM} = \mathbb{E}\left[\left\|v_\theta(x_t,t,o)-(\epsilon-a)\right\|_2^2\right].
$$

This objective fits demonstrated action distributions. It does not directly measure task completion after closed-loop execution.

## Normalization and action dimensions

Base and fine-tuned policies should use the same LIBERO normalization assets and client-side observation preprocessing for a controlled comparison. The Base model weights remain pretrained; benchmark-specific normalization assets should be disclosed when describing such an evaluation.

The recorded OpenPI configuration pads state/action representations to model-expected dimensions. The LIBERO environment boundary remains seven-dimensional for actions, while the model configuration uses action_dim=32. The additional delta transform is disabled as noted above.

## Interpretation

Training loss, per-task success, aggregate success and videos are different forms of evidence. A lower supervised Flow Matching loss does not guarantee better closed-loop task success. A matched Base evaluation is required to quantify the effect of this fine-tuning run.
