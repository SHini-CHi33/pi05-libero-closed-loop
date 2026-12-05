# π0.5 在 LIBERO 上的 LoRA 微调与闭环评测

**基于 LIBERO 演示数据微调预训练视觉-语言-动作策略，并在仿真环境中进行多任务闭环评测。**

[English](README.md) · [方法说明](docs/method.md) · [评测协议](docs/evaluation_protocol.md) · [完整结果分析](docs/results_analysis.md) · [环境配置](docs/environment.md)

> **项目状态：五个 Suite 的评测已全部完成。** 当前微调 checkpoint 在 Spatial、Object、Goal、LIBERO-10、LIBERO-90 上共评测 130 个任务、650 个 episode，成功 234 次（36.0%），超时 416 次，记录到的执行错误为 0。

## 项目问题

本项目研究使用 LIBERO 演示数据对预训练 π0.5 进行监督微调，并通过机器人与仿真环境连续交互，评估微调策略的闭环任务执行表现。主要评价依据是任务是否完成；训练 Loss 单独报告，不将其等同于任务成功率。

本仓库记录的是一轮微调模型的实验结果。**当前 10K checkpoint 没有对应的同条件 Base π0.5 评测**，因此不能根据本次结果声称相对于原始预训练模型取得了确定的提升。

## 核心结果

| Suite | 任务数 | Episodes | 成功 | 超时 | 错误 | 成功率 |
|---|---:|---:|---:|---:|---:|---:|
| LIBERO-Spatial | 10 | 50 | 25 | 25 | 0 | 50.0% |
| LIBERO-Object | 10 | 50 | 42 | 8 | 0 | **84.0%** |
| LIBERO-Goal | 10 | 50 | 36 | 14 | 0 | 72.0% |
| LIBERO-10 | 10 | 50 | 20 | 30 | 0 | 40.0% |
| LIBERO-90 | 90 | 450 | 111 | 339 | 0 | 24.7% |
| **五个 Suite 合计** | **130** | **650** | **234** | **416** | **0** | **36.0%** |

[130 个任务完整结果 CSV](results/per_task_results_5trials.csv) · [Suite 汇总 CSV](results/suite_summary_5suite.csv) · [任务分布 CSV](results/task_success_distribution.csv) · [训练 Loss 分段均值](results/training_loss_1k_segment_mean.csv)

五个 Suite 按 episode 加权后的总体成功率为 36.0%。前四个 Suite 的子集结果为 123/200（61.5%），不能将其称为五 Suite 完整结果。LIBERO-90 占全部 episode 的 450/650，且贡献了 416 次超时中的 339 次，因此对总体加权结果影响很大。

![五个 Suite 成功率](media/figures/suite_success_rates.svg)

在 130 个任务中，每个任务进行了五次尝试：59 个任务为 0/5，20 个任务为 5/5，其余 51 个任务成功 1–4 次。因此逐任务成功率的分辨率较粗（每次尝试对应 20 个百分点）。

![任务成功次数分布](media/figures/task_success_distribution.svg)

## 微调配置

| 项目 | 本次记录配置 |
|---|---|
| 基础策略 | π0.5 |
| 数据集 | physical-intelligence/libero |
| 微调方式 | OpenPI LoRA-enabled 配置 |
| PaliGemma | gemma_2b_lora |
| Action Expert | gemma_300m_lora |
| 训练步数 | **10,000** |
| Batch size | **16** |
| Action horizon | 10 |
| 模型动作维度 | 32 |
| 计算设备 | 1 × NVIDIA A100 40GB |
| 训练目标 | 基于演示数据的监督式 Flow Matching |

图中直接绘制了原始训练 CSV 的全部 10,000 个逐 step Loss 数值，并叠加原始 50-step 移动平均。Loss 从 step 0 的 0.0916 下降到 step 9,999 的 0.0274，下降约 70.1%。step 9,923 曾出现一次孤立尖峰（Loss 0.2189，Gradient Norm 22.268），下一步恢复到相邻步骤附近。详见[方法与训练记录](docs/method.md)。

![10,000 个真实 step 的训练 Loss 与 50-step 移动平均](media/figures/training_loss_10k_actual.svg)

这里的准确描述是 **LoRA-enabled 配置**，不能将其简化成“只有 LoRA 低秩矩阵参与训练”；实际更新参数由配置中的 trainable/freeze filter 决定。本次是基于演示数据的监督式 Flow Matching，不是在线强化学习。

## 闭环评测协议

- 五个 Suite：Spatial、Object、Goal、LIBERO-10、LIBERO-90。
- 每个任务 5 次尝试：共 130 个任务、650 个 episode。
- Seed：7；输入图像 resize 到 224 × 224。
- Action chunk horizon：10；每执行 5 个动作后重新规划。
- 初始等待：10 steps。
- Scene/agent-view 与 Wrist 两路观测均输入策略；精选录像包含两个视角。
- Episode 结果分为 success、timeout、error。650 次尝试均有有效结果，其中 416 次超时、0 次执行错误。

本次归档包含 362 个 MP4 文件，对应 181 个被选中的 episode（71 个成功、110 个超时），分别保存 Scene 和 Wrist 视角；并非每个 episode 都有录像。详见[完整结果分析](docs/results_analysis.md)和[评测协议](docs/evaluation_protocol.md)。

## 代表性闭环视频

仓库现已加入 **LIBERO-90 Task 07：打开柜子的上层抽屉** 的四个原始视角视频，没有缩放或重新编码：

| 成功案例 | 超时案例 |
|---|---|
| Episode 04 · 初始状态 4 · 258/400 步<br>[Scene · 224×224 · 10 fps · 25.8 秒](media/videos/libero90_task07_open_top_drawer_success_scene.mp4) · [Wrist](media/videos/libero90_task07_open_top_drawer_success_wrist.mp4) | Episode 00 · 初始状态 0 · 400/400 步<br>[Scene · 224×224 · 10 fps · 40 秒](media/videos/libero90_task07_open_top_drawer_timeout_scene.mp4) · [Wrist](media/videos/libero90_task07_open_top_drawer_timeout_wrist.mp4) |

两段视频属于同一任务，但初始状态不同，不构成严格配对对照。Task 07 本轮总体为 1/5 成功。超时只表示在 400 个 control steps 内未达到成功条件，不能单凭视频确定具体物理失败原因。详见[视频来源与说明](media/videos/README.md)。

## 复现与产物

本仓库是围绕上游 OpenPI 与 LIBERO 项目的实验记录和文档，不是它们的替代品或完整分支。8.9 GB 模型 checkpoint、原始数据集和完整视频归档不提交到此仓库。Checkpoint 单独保存在训练服务器；公开仓库只保存经过核对的摘要和轻量图表。

策略服务与 LIBERO 客户端分开运行，具体环境和渲染记录见[环境配置](docs/environment.md)。results/ 下的 CSV 摘要由完整评测记录整理得到。

## 局限性

- 当前 10K、batch size 16 checkpoint 没有同条件 Base 策略评测，不能将本次结果表述为相对 Base 的性能提升。
- 每个任务仅有五次尝试，任务级成功率粒度较粗，任务排名只作描述性参考。
- 总体 Wilson 区间（32.4%–39.8%）是 episode 级二项近似区间，没有建模同一任务内多次尝试的相关性。
- Timeout 表示任务未能在对应步数上限内完成；仅凭 timeout 标签不能判断根因是感知、定位、抓取、接触、轨迹执行还是规划。
- 训练 Loss 下降不保证闭环成功率同步提高。

## 参考项目

- [OpenPI](https://github.com/Physical-Intelligence/openpi)
- [LIBERO](https://github.com/Lifelong-Robot-Learning/LIBERO)
- [Robosuite](https://github.com/ARISE-Initiative/robosuite)
- [MuJoCo](https://mujoco.org/)

## License

尚未添加 License。项目文档与派生结果摘要、上游源代码、模型权重、数据集和 benchmark 资源可能分别受到不同许可约束，需遵守各自条款。
