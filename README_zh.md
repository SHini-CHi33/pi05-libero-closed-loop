# π0.5 在 LIBERO 上的微调与闭环评估

**基于 LIBERO 演示数据适配预训练 VLA 模型，并在仿真环境中进行受控闭环评估。**

[English](README.md) · [方法](docs/method.md) · [评估协议](docs/evaluation_protocol.md) · [环境配置](docs/environment.md)

> **项目状态：** 已完成 30,000 steps 演示数据微调；LIBERO 闭环评估与记录管线已经准备好，Base 与 Fine-tuned 的受控对照评估正在进行。只有在 episode 完成并核对后才会填写成功率。

## 研究问题

使用 LIBERO 演示数据微调预训练 π0.5，能否提升其**闭环操作成功率**？

- **Base：** 预训练 π0.5 checkpoint。
- **Fine-tuned：** 基于 LIBERO 演示数据微调后的 π0.5。

比较依据是仿真任务完成情况，而不是只看训练 loss。Base 使用与 Fine-tuned 相同的 LIBERO 观测/动作归一化流程，但模型权重仍是原始预训练 checkpoint。

## 微调配置

| 项目 | 配置 |
|---|---|
| 基础模型 | π0.5 |
| 数据集 | physical-intelligence/libero |
| PaliGemma | gemma_2b_lora |
| Action Expert | gemma_300m_lora |
| 训练步数 | **30,000** |
| Batch size | **1** |
| Action horizon | **10** |
| Warmup steps | **10,000** |
| 配置的 peak / decay LR | 5e-5 |
| EMA | 关闭 |

这是 **LoRA-enabled** 配置。可训练参数由 freeze-filter 决定，因此不能声称本次实验只训练低秩 adapter 矩阵。记录的 shape-only 参数统计约为 3.40B 总参数、466.96M 可训练参数。

训练目标是基于演示数据的监督式 Flow Matching，**不是强化学习微调**；训练过程中没有使用仿真 reward 更新策略。详见[方法说明](docs/method.md)。

## 闭环评估

初始比较使用 libero_spatial（10 个任务）。Base 和 Fine-tuned 应采用匹配的任务顺序、初始状态索引、seed、图像预处理、动作执行/重规划设置和 episode 步数上限。

- Scene/agent-view 与 Wrist 两路图像都作为策略输入。
- 仿真图像以 256×256 渲染，再 resize 到 224×224 作为策略输入。
- 每个 episode 记录为 success、timeout 或 error；运行异常单独统计。
- 保存 episode 级、任务级 CSV/JSON 汇总以及精选成功/失败视频。

### 实验结果

| 模型 | Episode 数 | 成功次数 | 成功率 |
|---|---:|---:|---:|
| Base π0.5 | 待评估 | — | — |
| Fine-tuned π0.5 | 待评估 | — | — |

匹配评估完成前，不宣称微调带来性能提升。发布结果时同时报告样本量和逐任务结果。

## 范围与局限

- 微调不保证改善每一个 LIBERO 任务。
- Flow Matching loss 下降不等同于闭环成功率提高。
- 小规模评估适合探索；更强结论需要更大规模、条件匹配的实验。
- 不上传 checkpoint、原始数据集、凭据、私人机器信息或未经审核的第三方代码。

## 参考项目

- [OpenPI](https://github.com/Physical-Intelligence/openpi)
- [LIBERO](https://github.com/Lifelong-Robot-Learning/LIBERO)
- [Robosuite](https://github.com/ARISE-Initiative/robosuite)
- [MuJoCo](https://mujoco.org/)

## License

暂未添加 License。项目代码、上游代码、模型权重和 benchmark 资源可能受不同许可约束，核对后再决定。