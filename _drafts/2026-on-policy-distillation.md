# OPD 与 OPSD：学生采样、特权信息与抗遗忘边界

<!-- domain: agentic-rl -->
<!-- edition_date: 2026-05-27 -->
<!-- revised_date: 2026-12-06 -->
<!-- revision_note: 补入特权信号风格差与可达性拆解、FKL/RKL 散度理论及已会题退化实证，把设计选择与失效边界具体化。 -->

`[论文]` [OPSD 原论文](#ref-opsd2026)（Zhao et al. 2026）提供了一个比“自己教自己”更精确的起点：student 只看问题并生成轨迹，teacher 在同一条 student prefix 上多看一份已验证参考答案，再把全词表分布作为密集监督。两者从同一模型出发，但论文实验中的 teacher 固定在初始策略，只有 student 更新；因此，它不是训练过程中始终共享参数的单模型自训练。

`[tech report]` [DeepSeek-V4](#ref-deepseek-v4) 与 [MiMo-V2-Flash](#ref-mimo) 又把 OPD 用于多个 specialist 的能力合并；`[论文]` [SDAR](#ref-sdar) 则把带 privileged skill 的 OPSD 接到 agent RL 上。`[本文归纳]` 这些材料共同说明 rollout 从哪一版 student 来、teacher 多看什么信息、每个 state 监督多少 token、采用哪类散度，都是相互耦合的设计变量。本文按这四个变量拆解现有方法，并结合多模态报告、多跳 RAG 与数学/代码对照实验，给出特权风格差、答案可达性、散度梯度景观与已会能力退化的实测边界：student rollout 本身既可能被持续刷新推离 teacher，也可能在强风格差、非答案负权重和 reverse-KL 零强迫下失真；现有证据支持按条件选择采样来源、散度与监督对象，而非把 OPD、OPSD 或任一种散度当成默认解。

> 正文每条 claim 都带 `[论文]` / `[tech report]` / `[个人实验]` / `[本文归纳]` 四档 tag 之一。tag 体系见 [本站约定](../../meta/#claim-tags)。

## OPSD 的核心不是“同一个模型”，而是同一条轨迹上的信息差

`[论文]` [Self-Distilled Reasoner](#ref-opsd2026) 把同一个初始 LLM 实例化为两种条件策略。student 负责探索，teacher 负责在额外信息条件下评估；训练梯度只流经 student。

| 角色 | 可见上下文 | 训练中的状态 | 对轨迹的作用 |
|---|---|---|---|
| student | 问题 `x` | 持续更新 | 生成 on-policy rollout |
| teacher | 问题 `x` + 已验证参考 `y*` | 论文实验中固定为初始策略 | 对同一条 student prefix 给出 token 分布 |

这项设计把“会不会探索到有用 prefix”和“在这个 prefix 上能不能给出更好的下一 token 分布”分开。`[论文]` 在 Qwen3-1.7B 的 AIME24、AIME25、HMMT25 三项 Avg@12 上，论文报告 base 为 **37.1**、GRPO 为 **37.7**、OPSD 为 **43.4**；其效率对照使用每题 1 条 1,024-token OPSD rollout，而 GRPO baseline 使用每题 8 条、每条最多 16k token 的 rollout，并报告 OPSD 在 100 steps 内收敛。这个对照只说明论文设置下的样本与 token 效率，不能外推成通用算力倍率。

`[论文]` 原论文的消融也说明 OPSD 不是只把参考答案塞进 prompt 就结束了：在其 Qwen3-1.7B AIME25 对照中，forward KL 优于 reverse KL 和 JSD；style token 的巨大 divergence 会压过数学 token 信号，因此需要 pointwise clipping；Qwen3-4B 对照中，full-vocabulary distillation 优于 sampled-token；把 rollout 从 1,024 延长到 4,096 token 也没有稳定增益。换言之，特权信息能制造密集监督，但信号怎样加权、teacher 是否固定、监督覆盖到哪些 token，仍然决定它是否可学。更完整的失效分析见[《OPD 失效诊断》](../opd-training-pathologies/)。

## 特权信号什么时候才算有效监督：风格差与序列可达性

`[论文]` OPSD 在数学推理里用 pointwise clipping 压过表面风格词的噪声，但 [AdaOPD](#ref-wan2026)（Cornell / Weill Cornell Medicine，Wan et al. 2026）证明，在多模态领域蒸馏中，语言风格差可以直接把整条训练压垮。当把胸部 X 光报告专家 `UniRG-CXR-8B` 蒸馏到通用小模型 `Qwen3-VL-2B-Instruct` 时，标准 OPD 在几步内退化为重复复读，MIMIC-CXR（3 seeds）的 `1/RadCliQ` 跌至 **0.726**（截断率 `22.4%`，4B 学生更是达到 `66.9%` 截断率），反而落后于 Offline KD（`0.841`）；而蒸馏语言风格更接近的推理 VQA 教师 `MediX-R1-8B` 时却不会崩塌。

作者在同一条 student prefix 上额外做了一次**不给图像**的 teacher 前向传播，把 token penalty 拆为视觉证据贡献 `e` 与残余语言风格差 `g`：报告教师在新词上的平均风格差高达 **3.05 nats/token**（视觉证据贡献 `-0.44`），而重复 4-gram 的风格惩罚只有 `+0.30 nats/token`。结果模型只要原地复读就能压低 OPD loss，造成“数值降、报告毁”。`[论文]` [AdaOPD](#ref-wan2026) 据此按实测风格差动态混合 teacher 输出上的 SFT 与 OPD：当差距高于阈值（2B 设为 `τ=1`、4B 为 `τ=0`）时提高 SFT 权重拉齐语言形式，差距收敛后平滑退回纯 OPD。在 `Qwen3-VL-2B`（3 seeds）下，AdaOPD 在 MIMIC-CXR 与 IU X-ray 上分别达到 **0.931** 与 **1.950** 的 `1/RadCliQ`，在双教师和继续给 VQA 学生加挂报告能力时也能保住 VQA 精度（PMC-VQA `49.5%` / `49.8%`）。不过该方法要求师生共享 tokenizer，且阈值仍需按模型规模验证。

`[论文]` 在有明确证据输入的文本推理里，问题同样不只是“风格”。[Huang et al.](#ref-huang2026)（中科院自动化所 + UCAS，2026）在多跳 RAG（HotpotQA、2WikiMultiHopQA、MuSiQue）中对照“仅给答案”与“金标证据+答案”两种 privileged teacher：加入金标证据后，teacher 在 782 条配对轨迹上挑选正确答案的准确率确实升至 **60.36%**（随机挑选 `56.14%`，`+4.22 pp`），但在完全同学生（`Qwen3-14B` LoRA）、同检索文档与同预算下，3-seed 完整开发集的 HotpotQA F1 反而下降 **2.05 个点**（`69.33% -> 67.28%`）；单 seed 跨家族对照的 `Llama-3.2-3B` 在 MuSiQue 上也掉 `5.88 F1`。

原因在于**特权判断改善 ≠ 被更新的 student token 收到正确梯度**，中间隔着三道断点：

| 断点维度 | 论文实测现象（HotpotQA / 多跳 RAG） | 对 OPD 监督的直接含义 |
|---|---|---|
| Reachability（可达性） | 仅采样 32 token 时金标答案出现率只有 `69.3%`，拉长到 128 token 升至 `81.1%` | 学生自己采不到有效答案路径时，特权 teacher 再准也只能对着错误轨迹评分 |
| Projection（短答投影） | 128 token rollout 里虽有答案片段，能抽成精确短答的只占 **47.3%** | 长解释与目标答案形态错位，监督难聚焦到关键判别片段 |
| Compatibility（信用兼容） | 在 472 条被 teacher 挑中的正确轨迹上，**57.63%** 的答案 span 和 **78.18%** 的整条轨迹净权重为负，其中 **89.42%** 负权重落在答案之外的解释文本 | 整句对、但解释用词偏离 teacher 风格，导致 OPD 反而惩罚正确答案 |

`[论文]` 当作者让 OPD 与 SFT 在完全相同的标准短答序列上算梯度时，四套数据集 36–37/37 层的层间梯度一致差立刻收窄 **93.8%–99.3%**；单纯对 reward 做标准化/中心化调尺（reward rescaling）无法逆转答案-only 与全证据 teacher 的排序。在 Qwen 检索对照下，对应的干预 `ASA-OPD` 通过抽取短答并保留双教师一致支持 token，在 HotpotQA、2Wiki、MuSiQue 上分别比同更新比例随机门控高出 `14.21`、`14.62`、`7.37` F1，但在短答案封闭集 QASC 上反而低 `1.65` F1。需要注意的是，`ASA-OPD` 改变了实际评分序列，且抽取失败时会回退到参考答案做有监督训练，仍只验证于抽取式多跳问答而非开放长生成。

`[本文归纳]` 两项工作共同收敛出一个边界：teacher 看到的额外信息，只有穿过语言形式、序列可达性与关键 token 信用兼容这三层过滤后，才能转成学生可用梯度；信息更多但与学生表达载体不兼容时，privileged teacher 在原生 student rollout 上的净效果可以是负的。

## Minimal Code Editing 实验

`[个人实验]` 出处：[@nrehiew_](#ref-nrehiew2026) 在 X 长文里设计的个人实验任务「Minimal Code Editing」：给定 buggy function，目标是只修 bug，并尽量少改其他代码。他先训练两个 teacher：

| Teacher  | 任务表现 | 通用代码 benchmark (LiveCodeBench) |
|----------|----------|-------------------|
| SFT      | 学会     | 明显退化（catastrophic forgetting） |
| RL       | 学会     | 几乎不退化         |

然后用这两个 teacher 各自做 OPD，观察 student 的结果：

| 路径                   | 任务表现             | 通用代码 benchmark   |
|------------------------|----------------------|---------------------|
| SFT teacher → OPD student | 略超 RL teacher       | 几乎不退化           |
| RL teacher → OPD student  | 略超 RL teacher       | 几乎不退化           |

> 即使 SFT teacher 自己在通用代码上已经退化，从它蒸出来的 OPD student 仍然不退化。

`[本文归纳]` 这个对照说明，teacher 的通用能力退化并不必然按同样方式传给 student。作者将学生自身生成的训练轨迹视为重要解释；但上述对照并未独立消融所有变量，不能排除训练目标、更新幅度和任务配置的影响。

<a id="几何视角-on-policy-data-自带-kl-minimal-约束"></a>

## 学生采样与抗遗忘：已有观察及外推边界

`[论文]` [RL's Razor](#ref-shenfeld2025)（MIT Improbable AI，Shenfeld et al. 2025）给出几何机制：

> 在所有能够解决新任务的策略中，policy gradient 隐式偏向其中「和当前策略 KL 最近」的那一个。

该论文研究在线 RL 的隐式偏置，并在 LLM 与机器人 foundation model 设置中比较策略 KL 距离与遗忘。它为理解在线采样提供了理论参照，但不是对任意 OPD 更新的硬约束：不能由此推导每一步 OPD 都停留在固定 KL 邻域，或一定保留旧能力。

`[论文]` [Dong Nie 2026](#ref-nie2026)（独立研究者，arXiv:2605.22731）从 state distribution 的角度写了同一件事：

| 方法 | 训练 state 来源 |
|------|----------------|
| SFT  | 外部固定数据集 |
| RL   | 当前模型 induced |
| OPD  | 当前模型 induced（student 端） |

`[本文归纳]` OPD 在 student 自己访问的 prefix 上接受 teacher 监督，这与离线拟合 teacher 固定轨迹不同；但它并不自动等同于不遗忘。

`[论文]` [SSA](#ref-liu2026)（四川大学 + 华科 + 京东零售，Liu et al. 2026）在可验证数学推理上给出了直接的反面实测：固定学生为 `Qwen3-1.7B` 在 `DAPO-Math-17K` 上向 `Qwen3-4B-RL`、`8B-RL`、`32B-RL` 做标准 OPD 时，随着 teacher 规模增大、师生分布裂口拉宽，学生在 7 个未见测试集上**原本已稳会题**（初始 12 次采样至少对 10 次）的**退化率依次升至 6.4% → 9.5% → 12.0%**，同时新题习得率从 `9.2%` 降至 `6.7%` 和 `5.7%`。

原因在于 reverse-KL 隐式奖励在 `log π_T(y_t|c_t) < log π_S(y_t|c_t)` 时对学生轨迹施加无界负惩罚——哪怕这条轨迹最终给出了正确答案，teacher 也会因为自己偏好别的措辞而把学生原本可行的解法压掉。`[论文]` [SSA](#ref-liu2026) 用两条约束缓解该问题：只在结局验证正确（`R=1`）的轨迹上激活，并在 `log π_S > log π_T` 的冲突 token 上把负奖励衰减为有界饱和函数（`8B-RL -> 1.7B` 退化率由 `9.5%` 降至 `6.9%`，7 基准均分从 `27.5` 提至 `31.6`；在 `8B-RL -> 8B` 上结合 `R=1` 选择达到 `58.4`，高于未用 outcome 门控的 `42.6` 与 teacher `42.7`）。需要看清边界：SSA 强依赖可验证结局奖励 `R` 识别正确轨迹，对没有确定性 verifier 的开放生成任务暂不适用，且仅在非 thinking 的 Qwen3 数学设置上验证。

`[本文归纳]` 到这一步，关于“OPD 天然抗遗忘”的说法需要收紧：学生自采样只改变了“在哪儿更新”（state coverage），不保证“不伤及已会路径”；在师生冲突大的位置，仍然需要结合可验证信号或策略约束控制负向压制，至于不依赖 `R` 的联合实测仍有待补齐。

## 学生自己采样，不等于每一步都要刷新 rollout

`[论文]` [Semi-OPD](#ref-semiopd2026) 保留 student-generated data，但把 rollout 固定为训练开始前由 initial student 生成的一次缓存；优化过程中，current student 的 log-prob 和 per-token advantage 仍会重算。它不是把 teacher 轨迹拿来做离线 SFT，而是在“轨迹是否随 student 更新”这一处与标准 OPD 做对照。

论文比较了 **17 个** teacher–student pair，覆盖 Qwen3、DeepSeek-R1-Distill 与 Nemotron-Cascade-2。在其数学推理设置里，Semi-OPD 有 **14 个** pair 超过持续刷新 rollout 的 OPD，最高报告 **+13.6%** accuracy 与 **11.4×** training speedup；剩余 3 个 pair 的差距为 0.1%–2.6%。Semi-OPD 相对 OPD 的收益与 initial top-64 output-token overlap 呈负相关（Pearson `r=-0.73`）：初始 overlap 低时，持续从 evolving student 采样会让轨迹更贴近 current student，却可能更偏离 teacher；初始 overlap 高时，标准 OPD 才更可能保留优势。

`[本文归纳]` 这把“on-policy”拆成两层：训练轨迹要覆盖 student 会访问的 state，也要处在 teacher 能给出有效监督的区域。固定 initial-student rollout 是一项用 teacher compatibility 换 student freshness 的设计选择，不是普适替代。上述结果主要来自 DAPO-Math 上的 reasoning pair，不能直接外推到 agent、多域或其它 distillation objective，也没有给出跨设置通用的 overlap 阈值。

<a id="token-视角-高概率交集承担学习"></a>

## 师生高概率 token 的交集提供了哪些学习信号

`[论文]` [Rethinking OPD](#ref-li2026)（清华 THUNLP，Li et al. 2026）报告：OPD 中主要承担学习的部分，是 student 高概率 token 与 teacher 高概率 token 的**交集**，这个集合上承载了 **97-99% 的概率质量**。词表绝大部分位置在 student 端就接近 0 概率，对 reverse-KL 的贡献趋零。具体实验在 R1-Distill-1.5B (student) + JustRL-1.5B / R1-Distill-7B (teacher) 这一组配置上得到：

| Teacher              | 整体强弱 | OPD 结果 |
|----------------------|----------|----------|
| JustRL-1.5B          | 中       | 提升明显 |
| R1-Distill-7B        | 强       | 失败     |

同一篇工作把 top-k token 拆成 overlap（和 teacher top-k 重合）和 non-overlap，单独做消融：

| 训练范围         | 效果              |
|------------------|-------------------|
| 只在 overlap     | 几乎等于完整 top-k OPD |
| 只在 non-overlap | 几乎无效          |

`[本文归纳]` 这里的 token 交集与前面讨论的策略 KL 不是同一个量。前者比较师生在特定 prefix 上的高概率 token，后者比较策略分布的变化；它们可能相关，但现有材料没有给出等价关系，也没有联合实验说明它们如何共同影响遗忘。

`[论文]` [Rethinking OPD](#ref-li2026) 的另一组实验：Qwen3-1.7B-Base 做 student，用 non-thinking teacher 和 GRPO 后的 thinking teacher 分别蒸馏，基准表现未必更强的 GRPO teacher 蒸馏效果反而更好，论文归因于它和 base student 的 thinking pattern 一致、初始 overlap 更高。

这给出一种 teacher 选型直觉：

> 在两个 teacher 中，基准表现稍弱但与 student thinking pattern 更兼容者，OPD 效果反而更好。

<a id="伪收敛的微观签名"></a>

## loss 下降但任务表现不升：检查师生分布失配

`[论文]` [Rethinking OPD](#ref-li2026) 的 failure mode 分析：per-token reverse-KL 持续下降，loss 数值收敛，downstream 却没有提升。机制是 reverse-KL 可以在很多形态下数值下降：student 将概率从一个错误的非 teacher token 移到另一个错误的非 teacher token 上，per-token loss 仍然下降，overlap 完全不变。student 始终在 teacher 的低概率区重新分配自己的高概率。

诊断时可以同时看下列指标。论文报告的 97–99% 是共享 token 集合承载的概率质量，不是 top-k 集合重叠率的通用验收阈值。

| 训练状态 | per-token reverse-KL | top-k overlap 占比 | downstream metric |
|----------|---------------------|---------------------|-------------------|
| 支持有效学习的现象 | 下降 | 师生高概率 token 逐步对齐 | 上升 |
| 伪收敛    | 下降                | 持平                | 无提升            |

`[本文归纳]` 仅 KL 下降不足以判断训练有效。如果 overlap 持平且下游指标不升，应检查师生分布失配，而不是宣布收敛。[Rethinking OPD](#ref-li2026) 在其失配配置中尝试先做短暂 off-policy 对齐、再恢复 OPD；[Zhang et al.](#ref-zhang2026dyna) 进一步把这一直觉机制化为更具体的目标函数与 SFT 热启选择。

## 粒度与散度怎么选：FKL、RKL 与按态路由

`[论文]` [Strauss et al.](#ref-strauss2026)（Princeton + Bar-Ilan，2026）沿两条正交轴刻画 OPD 目标函数的差异：

1. **序列级 vs token 级（Future Agreement Bias）**：sequence-level OPD 会优先拉高那些“后续能和 teacher 快速达成一致”的短或模板化前缀——即使 teacher 对该前缀本身并不高看。在 WildJailbreak 混合安全对齐实验里（`Qwen3-1.7B` 学 `Qwen3-8B`），teacher 对良性请求的误拒率只有 `17.5%`，sequence-level OPD 却因拒答前缀后续极易与 teacher 一致而几乎全盘拒答良性请求；token-level 目标则没有这种反向学习顺序。（相反，当某条起手的后续分布与 teacher 高度一致且集中导向正确结果时，该偏置反而可能加速学通。）
2. **Forward KL vs Reverse KL / JS**：token-level FKL 的 logit 梯度正比于 `π_T - π_θ`，只有趋近 teacher 时才消失；而 RKL 和 JS 在学生对 teacher 目标 token 初概率极低（如 `≤ 10^-3`）时目标景观趋于平坦、发生梯度消失。在包含 **96 个**发行晚于基座模型 `Qwen2.5-1.5B-Base` 的 Python API 补全任务上，FKL 与 50/50 `FKL+RKL` 均能迁入新 API，RKL 和 JS 明显停滞。反之，在学生**已经具备部分能力**且**师生能力差距拉大**的场景（`Qwen3-0.6B/1.7B` 在 `MATH500` 学 `4B→32B` 教师），FKL 强行拉向学生够不着的高难度路径，随教师放大反而退步（0.6B：`49.9% → 47.5%`），RKL 按学生现有概率加权，稳守可达解法（`51.6% → 51.5%`）。需要说明的是，该工作的优化时间分离定理基于 tabular logits 参数化推导，深层网络参数共享的耦合效应仍需实验补充。

`[论文]` [Zhang et al.](#ref-zhang2026dyna)（UMN + OSU + Amazon + Virginia Tech，2026）把这种共享参数耦合与散度差异接到了具体训练配方上：在学生对 teacher `top-p`（`p=0.9`）概率质量覆盖极低的状态，全局 sampled-token RKL 会先压垮学生原本的推理模态，却没能把质量搬到 teacher 偏好 token 上。这解释了为什么 OPD 前做一轮 SFT warmup **不同于 RL 前“播种多样解法”**——它本质上是先把学生概率支撑域对齐到特定 teacher。基于同一诊断，作者提出**按态 KL 路由**：只在 student 对 teacher `top-p` 覆盖过低或严重低估状态切到 `top-K`（`K=16`）forward KL，其余状态保留 sampled-token OPD。在 `Qwen3-1.7B/4B/8B` 上，较 sampled-token OPD 在数学（Base 与 SFT 起点 Avg@8 均值 `+1.38–2.50 pp`）与 `CodeR1-12k` 代码生成（`HumanEval+`、`MBPP+`、`LiveCodeBench v6` 均值 `+2.92–3.44 pp` Avg@8）上均取得稳定增益，代价是引入 `p`、`K` 与路由阈值超参。

<a id="五个正交维度"></a>

## 比较采样、监督范围与 teacher 使用方式

`[本文归纳]` 下表帮助比较文中方案的设计选择。各项可能相互影响，并非已证明独立或穷尽所有方法的坐标系。

| 维度 | 含义 | 主要取值 |
|---|---|---|
| K1 | student 访问什么训练状态、何时刷新 | current-student rollout / initial-student cache（Semi-OPD）/ Uni-OPD data balancing / SFT teacher-support 热启 |
| K2 | 每个 state 上监督多少 token 与用什么散度 | sampled-token RKL / top-k local support / full-vocab / FKL（迁入新知识）vs RKL（保可达解）/ 按态 FKL 路由 |
| K3 | teacher 信号与额外信息 | teacher logits / OPSD reference / SDAR privileged context / ROPD rubric / 去风格差 SFT 混合 / 短答投影 |
| K4 | 什么时候相信 teacher | 直接接受 / OPSD clipping / Uni-OPD margin calibration / SDAR sigmoid gate / ASA 双师门控 / SSA 正确轨迹自我锚定 |
| K5 | OPD 在 pipeline 里的位置 | 独立 self-distillation / domain experts 后 consolidation / 与 RL 融合 / RL 的 gated 辅助 |

这五个维度的取值分别对应外部源中的具体设计。

**K1（state coverage）**。标准 OPD 用 current student 持续刷新 rollout；[Semi-OPD](#ref-semiopd2026) 复用 initial-student cache，要求先测量 student 与 teacher 的初始匹配，而不是把 freshness 当作无条件收益。`[论文]` [Uni-OPD](#ref-hou2026)（浙大 + 腾讯 LLM Department，Hou et al. 2026）进一步做 data balancing，让 student 持续访问“既不全对也不全错”的 informative state，防止 dense token signal 浪费在饱和或全错的 state 上。`[论文]` [SDAR](#ref-sdar)（美团 + 浙大，Lu et al. 2026）走到另一端，给 teacher 端挂载 privileged retrieved skills，把 teacher 的高概率分布拉到 student 单凭自己无法到达的区域，再蒸馏回 student 权重。

**K2（signal density & divergence）**。除了每个 prefix 覆盖多少 token，还要决定采用 forward KL 还是 reverse KL，以及是否做按态切换（[Strauss et al.](#ref-strauss2026) 证明新知识引入与能力差扩大时 FKL/RKL 分工相反；[Zhang et al.](#ref-zhang2026dyna) 在低 overlap 态局部路由到 `top-K` FKL）：

| 取值 | 估计性质 | 工程代价 | 默认采用方 |
|---|---|---|---|
| sampled-token | 单样本无偏估计，方差大；与 RKL 耦合在低初值易梯度消失 | 成本低 | `[论文]` [GKD](#ref-gkd)（Google DeepMind，Agarwal et al. 2023，ICLR 2024）方法学起源；`[工程博客]` [Thinking Machines Lab](#ref-tml-opd) 工程化导读；`[tech report]` 小米 [MiMo-V2-Flash](#ref-mimo) |
| top-k | 截断到 teacher top-k 上的局部监督；可配合按态 FKL/RKL 路由 | 中等 | `[论文]` [Revisiting OPD](#ref-fu2026)（CASIA SKL-MAIS + UCAS，Fu et al. 2026），自报长 prefix `+19.8%`；[Zhang et al.](#ref-zhang2026dyna) 按态 top-16 FKL |
| full-vocab | 固定 prefix 下对全词表求和，不引入 token 子采样误差；仍受轨迹随机性与散度选择约束 | 成本高；需 logits 量化、hidden-state cache 等优化 | `[论文]` [OPSD](#ref-opsd2026)（用 FKL）；`[tech report]` [DeepSeek-V4](#ref-deepseek-v4)；[Strauss et al.](#ref-strauss2026) FKL+RKL 理论对照 |

**K3（signal source）**。经典 OPD 用 teacher logits（[GKD](#ref-gkd) 范式）。`[论文]` [OPSD](#ref-opsd2026) 不要求更大的 teacher：两个条件策略从同一初始模型出发，student 只看问题，固定 teacher 多看已验证参考答案，并在 student 生成的同一 prefix 上给出分布。参数规模相同不代表监督没有外部来源；但正如 `[论文]` [AdaOPD](#ref-wan2026) 与 [Huang et al.](#ref-huang2026) 所示，如果语言风格差过强或长解释导致序列不可达，仍需按实测风格差混入 teacher SFT 或投影到可用短答序列。`[论文]` [ROPD](#ref-fang2026)（中科大 + 腾讯，Fang et al. 2026）走得更远：teacher 只给文本答案，rubricator 生成 prompt-specific 的语义评判标准，verifier 用 rubric 给 rollout 打分作为 GRPO-style reward。论文自报 ~10× sample efficiency，黑盒 teacher 也支持。

**K4（signal acceptance）**。`[论文]` [OPSD](#ref-opsd2026) 对 per-token divergence 做 pointwise clipping，避免少量 style token 压过数学信号；但多模态报告和 RAG 实证说明仅有裁剪不够——还需要[AdaOPD](#ref-wan2026) 按去条件风格差调混合比、[Huang et al.](#ref-huang2026) 用双师答案一致性门控，或 `[论文]` [SSA](#ref-liu2026) 在正确轨迹（`R=1`）上对学生高置信冲突 token 做有界自我锚定。`[论文]` [Uni-OPD](#ref-hou2026) 的 outcome-guided margin calibration 显式恢复"正确轨迹的 OPD return > 错误轨迹"顺序；`[论文]` [SDAR](#ref-sdar) 用 sigmoid gate `g_t = σ(β · sg(Δ_t))` 连续调权，仍属软调权而非 top-k 集合对齐检测。

**K5（pipeline position）**。四种 pipeline 位置：

| 取值 | 代表方案 | 设计动机 |
|------|---------|---------|
| 独立 self-distillation | `[论文]` [OPSD](#ref-opsd2026) | student rollout + reference-conditioned fixed teacher，以密集 token 监督替代稀疏 outcome reward |
| domain experts 后 consolidation | `[tech report]` [DeepSeek-V4](#ref-deepseek-v4) on-policy distillation consolidation | 先用 SFT / GRPO 独立培养 domain experts，再用 OPD 把不同 domain 的能力合并进单一模型 |
| 与 RL 融合    | `[tech report]` [MiMo-V2-Flash](#ref-mimo) MOPD | dense token reverse-KL 和 sparse outcome reward 双轨叠加 |
| RL 的 gated 辅助 | `[论文]` [SDAR](#ref-sdar) | 主干仍是 GRPO，OPSD 的梯度贡献由 sigmoid 权重连续调节；自报 ALFWorld +9.4%、WebShop +10.2%、Search-QA +7.0% |

`[本文归纳]` 这些项目用于拆开比较，不构成通用分类定理。例如，给 teacher 增加信息会改变其分布，也可能改变 gate 的权重分布；不能假设这些改动的收益可以独立叠加。

## 开放问题

`[本文归纳]` 结合上述特权信息、散度设计与退化实测，原先留下的三个问题各自推进了一步，但仍未封闭：

1. **rollout、SFT warmup 与答案投影怎么联合选型？** [Semi-OPD](#ref-semiopd2026) 测 initial top-64 overlap 决定是否刷新 rollout；[AdaOPD](#ref-wan2026) 用去条件 `g_hat` 动态调节 teacher SFT 占比；[Zhang et al.](#ref-zhang2026dyna) 说明 SFT warmup 本质上是将学生支撑域拉到目标 teacher。仍缺跨任务方案的是：在没有图片切分或短答抽取器的多轮 Agent 轨迹里，如何低成本识别“学生轨迹可达但措辞不兼容”。
2. **脱离可验证 reward 后，策略 KL 能否预测抗遗忘？** [SSA](#ref-liu2026) 已证明单纯学生采样不防退化（数学已会题退化随 teacher 放大升至 `12.0%`），并给出依靠 `R=1` 的防护路径；但在没有二值结局 verifier 的长对话和工具调用中，同时测量策略 KL、高概率交集与通用旧任务退化的受控实验仍然缺失。
3. **如何避免特权信息的非答案负权重与过参数化敏感度？** [AdaOPD](#ref-wan2026) 揭示 `3.05 nats/token` 风格差，[Huang et al.](#ref-huang2026) 揭示 `89.42%` 负权重集中在答案外的解释 token，说明仅仅调奖励尺度或做阈值裁剪还不够；目前 `τ`、`p/K/ε` 均依赖任务级验证集选择，尚缺跨模型家族免重调的通用兼容判据。

`[本文归纳]` 对已经有 verifier 或 rubric 资产的团队，[ROPD](#ref-fang2026) 给出的范式提供了一条额外路径：这些资产原本服务于 RL reward，原则上也可以充当 OPD 的 teacher 替代。**在这条路径下，白盒对话 teacher 的规模不再是必要条件。**

## Reference

<a id="ref-nrehiew2026"></a>
**[SFT, RL, and On-Policy Distillation Through a Distributional Lens]** [@nrehiew_](https://nrehiew.github.io/blog/sft_rl_opd) 个人 X 长文 / 博客长文，2026-05-10。本文只采用其中的 "Minimal Code Editing" 个人实验与作者解释；OPSD 方法本身改引原论文。`[个人实验 / X 长文]`

<a id="ref-deepseek-v4"></a>
**[DeepSeek-V4: Towards Highly Efficient Million-Token Context Intelligence]** DeepSeek-AI，2026. [technical report](https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro/blob/main/DeepSeek_V4.pdf)。本文用到它的两阶段 post-training：先通过 SFT 和 GRPO 独立培养 domain experts，再通过 on-policy distillation 做统一 consolidation。`[tech report]`

<a id="ref-mimo"></a>
**[MiMo-V2-Flash Technical Report]** Xiaomi LLM-Core，2026. [arXiv:2601.02780](https://arxiv.org/abs/2601.02780)。309B 总 / 15B active MoE；MOPD merging（per-token reverse-KL + verifier outcome reward 双轨）。`[tech report]`

<a id="ref-opsd2026"></a>
**[Self-Distilled Reasoner: On-Policy Self-Distillation for Large Language Models]** Siyan Zhao, Zhihui Xie, Mengchen Liu, Jing Huang, Guan Pang, Feiyu Chen, Aditya Grover，2026. [arXiv:2601.18734v3](https://arxiv.org/abs/2601.18734)。用于支撑：同起点的双条件策略、固定初始 teacher、student rollout 上的全词表监督、Qwen3 数学推理结果，以及 KL 方向、clipping、监督粒度和 rollout 长度消融。结果限于论文的 OpenThoughts、Qwen3 Instruct 与 LoRA 设置。`[arxiv 论文]`

<a id="ref-sdar"></a>
**[SDAR: Self-Distilled Agentic Reinforcement Learning]** Zhengxi Lu et al.，美团 + 浙江大学，2026. [arXiv:2605.15155](https://arxiv.org/abs/2605.15155)。OPSD as gated auxiliary on top of GRPO；privileged context + sigmoid gate。`[arxiv 论文]`

<a id="ref-shenfeld2025"></a>
**[RL's Razor: Why Online Reinforcement Learning Forgets Less]** Idan Shenfeld, Jyothish Pari, Pulkit Agrawal，MIT Improbable AI Lab，2025. [arXiv:2509.04259](https://arxiv.org/abs/2509.04259)。Anti-forgetting 的 KL-minimal 几何机制；在 LLM + robotic foundation model 两类 setting 上验证。`[arxiv 论文]`

<a id="ref-nie2026"></a>
**[Post-Training is About States, Not Tokens]** Dong Nie（独立研究者，ex-UNC），2026. [arXiv:2605.22731](https://arxiv.org/abs/2605.22731)。把 SFT / RL / OPD 重写为 state distribution 上的差异。`[arxiv 论文 / 独立研究者单人]`

<a id="ref-li2026"></a>
**[Rethinking On-Policy Distillation of Large Language Models: Phenomenology, Mechanism, and Recipe]** Yaxuan Li et al.（Ning Ding lab），清华大学 THUNLP，2026. [arXiv:2604.13016](https://arxiv.org/abs/2604.13016)。共享 token 集合承载 97–99% 概率质量；overlap / non-overlap 消融；thinking pattern 选型机制；伪收敛 failure mode 分析。`[arxiv 论文]`

<a id="ref-semiopd2026"></a>
**[When Do We Need On-Policy Distillation? Distilling on Offline Student Rollouts Is Often Better]** Siyan Zhao, Yonggan Fu, Jindong Jiang, Shih-Yang Liu, Song Bian, Byung-Kwan Lee, Sharath Turuvekere Sreenivas, Wenliang Dai, Hanrong Ye, Aditya Grover, Pavlo Molchanov，2026. [arXiv:2610.11291v1](https://arxiv.org/abs/2610.11291)。用于支撑：17 个 teacher–student pair 的 OPD / Semi-OPD 对照、initial top-64 overlap 的选择信号，以及 student on-policyness 与 teacher compatibility 的区分。主要结果限于论文的 DAPO-Math 与 reasoning benchmark 设置。`[arxiv 论文]`

<a id="ref-hou2026"></a>
**[Uni-OPD: Unifying On-Policy Distillation with a Dual-Perspective Recipe]** Wenjin Hou, Hehe Fan et al.，浙江大学 + 腾讯 LLM Department，2026. [arXiv:2605.03677](https://arxiv.org/abs/2605.03677)。Data balancing（K1）+ outcome-guided margin calibration（K4）。`[arxiv 论文]`

<a id="ref-gkd"></a>
**[On-Policy Distillation of Language Models: Learning from Self-Generated Mistakes (GKD)]** Rishabh Agarwal, Nino Vieillard et al.，Google DeepMind，ICLR 2024（arXiv 2023-06）. [arXiv:2306.13649](https://arxiv.org/abs/2306.13649)。OPD 方法学起源；sampled-token reverse-KL 工程实现；students 超越 teacher 的 GSM8K observation。`[arxiv 论文 / 同行评审]`

<a id="ref-tml-opd"></a>
**[On-Policy Distillation]** Thinking Machines Lab 博客，2025 下半年。OPD 范式工程化导读，sampled-token 路径的 reference 实现。`[工程博客]`

<a id="ref-fu2026"></a>
**[Revisiting On-Policy Distillation: Empirical Failure Modes and Simple Fixes]** Yuqian Fu, Dongbin Zhao et al.，中国科学院自动化所（CASIA SKL-MAIS）+ 中国科学院大学 UCAS，2026. [arXiv:2603.25562](https://arxiv.org/abs/2603.25562)。sampled-token 在 long rollout 的 failure modes；teacher top-K local support matching；自报 +19.8%。`[arxiv 论文]`

<a id="ref-fang2026"></a>
**[Rubric-based On-Policy Distillation (ROPD)]** Junfeng Fang, Mao Zheng et al.，中国科学技术大学 USTC + 腾讯，2026. [arXiv:2605.07396](https://arxiv.org/abs/2605.07396)。Rubric-based teacher，黑盒 teacher 支持，自报 ~10× sample efficiency。`[arxiv 论文]`

<a id="ref-wan2026"></a>
**[AdaOPD: Mitigating Language-Style Gap in On-Policy Distillation for Medical VLM Post-Training]** Cheng Wan, Chenjun Li, Haomiao Chen, Rachit Saluja, Fengbei Liu, Johannes C. Paetzold, Qingyu Zhao，Cornell University + Weill Cornell Medicine + Cornell Tech，2026. [arXiv:2612.02892](https://arxiv.org/abs/2612.02892)。无图前向拆出语言风格差（3.05 nats/token）与重复崩塌机制，提出按风格差自适应混入 teacher SFT 的 AdaOPD。`[arxiv 论文]`

<a id="ref-huang2026"></a>
**[More Informed Teachers, Less Reliable Supervision: An Empirical Analysis of Privileged On-Policy Distillation for Retrieval-Augmented Generation]** Shaoping Huang, Chenhui Hu, Zhuoran Jin, Jiachun Li, Chenhao Yuan, Tianyi Men, Shizhu He, Jun Zhao，中国科学院自动化所 + UCAS，2026. [arXiv:2611.36826](https://arxiv.org/abs/2611.36826)。多跳 RAG 中金标证据提升挑选率（60.36% vs 56.14%）却拉低 HotpotQA F1（-2.05）；拆解 reachability / projection / credit compatibility 与 ASA-OPD。`[arxiv 论文]`

<a id="ref-liu2026"></a>
**[Student Decisions Also Matter in On-Policy Distillation]** Ziwei Liu, Zhiyu Pan, Xiliang Zhang, Ai Han，四川大学 + 华中科技大学 + 京东零售，2026. [arXiv:2612.01081](https://arxiv.org/abs/2612.01081)。教师放大时未见已会题退化升至 12.0% 的实证，以及基于可验证结局 R=1 与有界锚定的 Selective Self-Anchoring (SSA)。`[arxiv 论文]`

<a id="ref-strauss2026"></a>
**[Which Tokens, in What Order, and How Fast? A Theoretical Analysis of On-Policy Distillation Objectives]** Hubert Strauss, Liam Fowl, Noam Razin，Princeton University + Bar-Ilan University，2026. [arXiv:2611.23397](https://arxiv.org/abs/2611.23397)。sequence-level future agreement bias（WildJailbreak 良性过拒）与 token-level FKL/RKL/JS 在新 API 迁入 vs 能力差扩大的梯度 landscape 分离分析。`[arxiv 论文]`

<a id="ref-zhang2026dyna"></a>
**[When Students Fail to Learn from Teachers: Learning Dynamics of On-Policy Distillation]** Xinnan Zhang, Zeyi Liao, Siliang Zeng, Jiaxiang Li, Zhongruo Wang, Xinyan Zhao, Huan Sun, Mingyi Hong，University of Minnesota + The Ohio State University + Amazon + Virginia Tech，2026. [arXiv:2611.27125](https://arxiv.org/abs/2611.27125)。解释 SFT 热启的支撑域对齐作用，并用按态 top-K FKL 路由提升 Qwen3 数学与 CodeR1-12k 代码性能。`[arxiv 论文]`
