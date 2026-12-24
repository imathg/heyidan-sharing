# OPD 与 OPSD：学生采样、特权信息与抗遗忘边界

<!-- domain: agentic-rl -->
<!-- edition_date: 2026-05-27 -->
<!-- revised_date: 2026-12-06 -->
<!-- revision_note: 补入特权信号风格差与可达性拆解、FKL/RKL 散度理论及已会题退化实证，把设计选择与失效边界具体化。 -->

`[论文]` [OPSD 原论文](#ref-opsd2026)（Zhao et al. 2026）把“自己教自己”拆成了更准确的双条件结构：student 只看问题并生成轨迹，teacher 在同一条 student 前缀上多看一份已验证的参考答案，并输出全词表分布作为密集监督信号。两者从同一初始模型出发，但论文实验将 teacher 固定在初始参数、只更新 student，因此并非单模型在训练全程共享参数的自训练。

`[tech report]` [DeepSeek-V4](#ref-deepseek-v4) 与 [MiMo-V2-Flash](#ref-mimo) 进一步用 OPD 合并多个领域专家的能力，`[论文]` [SDAR](#ref-sdar) 则把挂载特权技能检索的 OPSD 接入 Agent RL。`[本文归纳]` 对比这些工作可以看到，轨迹从哪一版 student 采样、teacher 额外看什么信息、每个状态监督多少 token、选用哪种散度，四者彼此耦合：持续从更新后的 student 采样，虽能覆盖当前访问状态，却可能把初始重叠度低的组合越推越偏离 teacher；teacher 看到的额外信息若伴随强烈的语言风格差异、负权重集中落在答案外的解释文本上，或遇到 reverse-KL 在低概率区的梯度消失，监督反而会拉低下游表现。采样来源、散度方向与监督范围需要按师生初始分布和验证信号联合选型，不能把 OPD、OPSD 或某一种散度当成默认方案。

> 正文每条 claim 都带 `[论文]` / `[tech report]` / `[个人实验]` / `[本文归纳]` 四档 tag 之一。tag 体系见 [本站约定](../../meta/#claim-tags)。

## OPSD 的核心不是“同一个模型”，而是同一条轨迹上的信息差

`[论文]` [Self-Distilled Reasoner](#ref-opsd2026) 把同一个初始 LLM 实例化为两种条件策略：student 负责探索生成，teacher 负责在给定参考答案的条件下逐位置评估，训练梯度只流经 student。

| 角色 | 可见上下文 | 训练中的状态 | 对轨迹的作用 |
|---|---|---|---|
| student | 问题 $x$ | 持续更新 | 生成 on-policy 轨迹 |
| teacher | 问题 $x$ + 已验证参考答案 $y^*$ | 论文实验中固定为初始参数 | 在同一条 student 前缀上给出下一 token 分布 |

这种拆法把“能否探索到有用前缀”和“在该前缀上能否给出更优的下一 token 分布”分离开来。`[论文]` 在 `Qwen3-1.7B` 的 AIME24、AIME25、HMMT25 三项 `Avg@12` 上，原论文报告 base 为 **37.1**、GRPO 为 **37.7**、OPSD 达 **43.4**；效率对照中，OPSD 每题仅采样 1 条 1,024-token 轨迹并在 100 步内收敛，而 GRPO 基线每题采样 8 条、单条最长 16k token。由于两组生成预算与采样配置不同，该对照反映的是论文设定下的样本与 token 效率，不能直接折算为通用算力倍率。

`[论文]` 原论文的消融实验也表明，OPSD 并不是把参考答案塞进 prompt 就能生效：在 `Qwen3-1.7B` 的 AIME25 对照中，forward KL 优于 reverse KL 与 JSD；表面风格词上的巨大散度会淹没关键数学 token 的信号，必须做逐位置裁剪（pointwise clipping）；在 `Qwen3-4B` 对照中，全词表蒸馏优于仅监督采样 token；把轨迹从 1,024 延长到 4,096 token 也没有稳定收益。换言之，特权信息能制造密集监督，但梯度如何限幅、teacher 是否固定、监督覆盖多少词表，仍直接决定信号能否被学生吸收。更完整的闭环失稳分析见[《OPD 失效诊断》](../opd-training-pathologies/)。

## 特权信号什么时候才算有效监督：风格差与序列可达性

`[论文]` OPSD 在数学推理里靠逐位置裁剪压住了表面风格词的噪声，但 [AdaOPD](#ref-wan2026)（Cornell / Weill Cornell Medicine，Wan et al. 2026）证明，在多模态领域蒸馏中，语言风格差异足以在几步内拖垮整轮训练。将胸部 X 光报告专家 `UniRG-CXR-8B` 蒸馏到通用小模型 `Qwen3-VL-2B-Instruct` 时，标准 OPD 迅速退化为原地复读：MIMIC-CXR（3 个随机种子）的 $1/\mathrm{RadCliQ}$ 跌至 **0.726**（截断率 22.4%，4B 学生截断率更达 66.9%），反而不如离线知识蒸馏（0.841）；换成语言风格接近学生的推理 VQA 教师 `MediX-R1-8B` 时则不会崩塌。

作者在同一条 student 前缀上额外做了一次**隐去图像输入**的 teacher 前向传播，把每个 token 的惩罚拆解为视觉证据贡献 $e$ 与残余语言风格差 $g$：报告教师在新生成词上的平均风格差高达 **3.05 nats/token**（视觉证据贡献为 $-0.44$），而对重复 4-gram 的风格惩罚只有 $+0.30\text{ nats/token}$。于是模型只要原地重复上文就能大幅压低 OPD loss，导致训练损失持续下降、生成的报告却彻底崩坏。`[论文]` [AdaOPD](#ref-wan2026) 据此按无图前向测得的风格差，动态混合 teacher 输出上的 SFT 与 OPD：当风格差高于阈值（2B 设 $\tau = 1$，4B 设 $\tau = 0$）时提高 SFT 权重先拉齐表述形式，差距收敛后再平滑退回纯 OPD。在 `Qwen3-VL-2B`（3 个随机种子）下，AdaOPD 在 MIMIC-CXR 与 IU X-ray 上的 $1/\mathrm{RadCliQ}$ 分别达到 **0.931** 与 **1.950**；在双教师蒸馏或给 VQA 学生增量补充报告能力时，也能保住原有 VQA 准确率（PMC-VQA 49.5% / 49.8%）。该方法要求师生共享 tokenizer，且阈值 $\tau$ 仍需按模型规模重新标定。

`[论文]` 即使在文本证据明确的推理任务里，阻碍特权监督生效的也不只是表面文风。[Huang et al.](#ref-huang2026)（中科院自动化所、国科大，2026）在多跳 RAG（HotpotQA、2WikiMultiHopQA、MuSiQue）中对比了“仅给答案”与“金标证据 + 答案”两种特权 teacher：加入金标证据后，teacher 在 782 组配对轨迹中挑出正确答案的准确率确实升至 **60.36%**（随机挑选为 56.14%，高出 4.22 个百分点）；但固定同一学生模型（`Qwen3-14B` LoRA）、同一批检索文档和训练预算后，HotpotQA 完整开发集（3 个随机种子均值）的 F1 反而下降 **2.05 个点**（$69.33\% \to 67.28\%$），跨家族的 `Llama-3.2-3B`（单种子）在 MuSiQue 上也下降了 5.88 个点。

问题出在**特权教师挑得更准，不等于学生采样到的 token 能收到正向梯度**，两者之间隔着三道损耗：

| 损耗环节 | 论文实测现象（HotpotQA / 多跳 RAG） | 对 OPD 监督的直接影响 |
|---|---|---|
| Reachability（答案可达性） | 仅采样 32 token 时金标答案出现率为 69.3%，延长到 128 token 升至 81.1% | 学生自己采不到包含答案的路径时，特权 teacher 再准也只能在错误轨迹上打分 |
| Projection（短答可抽取性） | 128-token 轨迹即使包含答案线索，能抽取成精确短答的仅占 **47.3%** | 冗长解释与目标短答形态错位，监督信号难以聚焦到关键判别词 |
| Compatibility（梯度方向兼容） | 在 teacher 挑中的 472 条正确轨迹里，**57.63%** 的答案片段和 **78.18%** 的整条轨迹净权重为负，且 **89.42%** 的负权重落在答案之外的解释文本上 | 最终答案虽对，但解释措辞偏离 teacher 习惯，导致 OPD 总体上仍在惩罚正确轨迹 |

`[论文]` 当作者改让 OPD 与 SFT 在同一段标准短答序列上计算梯度时，四套数据集中全部 37 层里有 36 至 37 层的梯度方向差异收窄了 **93.8%–99.3%**；而单纯对奖励做标准化或中心化缩放（reward rescaling），无法扭转“金标证据 + 答案”教师弱于“仅给答案”教师的倒挂。在 Qwen 检索对照下，作者提出的 `ASA-OPD` 先从轨迹中抽取短答，再仅保留两位特权教师一致支持的 token 更新，在 HotpotQA、2Wiki、MuSiQue 上分别比相同更新比例的随机门控高出 14.21、14.62、7.37 个 F1 点，但在封闭短答集 QASC 上低 1.65 个点。需要注意，`ASA-OPD` 改写了实际参与评分的序列，且抽取失败时会回退到参考答案做有监督训练，目前仅在抽取式多跳问答中验证，未覆盖开放式长文本生成。

`[本文归纳]` 这两项实验指出了特权监督生效的共同前提：teacher 多看到的信息，必须同时满足表述风格可对齐、学生能采样到目标答案、且负向惩罚不误伤正确轨迹的解释部分；当额外信息与学生当前的表达分布不兼容时，信息更丰富的特权教师在原生 student 轨迹上反而可能带来负收益。

## Minimal Code Editing 实验

`[个人实验]` [@nrehiew_](#ref-nrehiew2026) 在一篇博客长文中设计了「Minimal Code Editing」对照实验：给定含 bug 的函数，要求模型修好 bug 并尽量少改动其余代码。作者先分别用 SFT 和 RL 训练出两个 teacher：

| Teacher | 任务表现 | 通用代码基准（LiveCodeBench） |
|---|---|---|
| SFT | 学会 | 明显退化（灾难性遗忘） |
| RL | 学会 | 几乎不退化 |

随后用这两个 teacher 各自做 OPD，观察 student 的表现：

| 路径 | 任务表现 | 通用代码基准 |
|---|---|---|
| SFT teacher → OPD student | 略超 RL teacher | 几乎不退化 |
| RL teacher → OPD student | 略超 RL teacher | 几乎不退化 |

> 即使 SFT teacher 自己在通用代码上已经退化，从它蒸出来的 OPD student 仍然不退化。

`[本文归纳]` 这组对照表明，teacher 自身在通用任务上的退化未必会同样传给 OPD student。作者将其归因于训练轨迹始终由 student 自己采样生成；不过该实验未对目标函数、更新步幅和任务分布做独立消融，不能排除这些因素的影响。

<a id="几何视角-on-policy-data-自带-kl-minimal-约束"></a>

## 学生采样与抗遗忘：已有观察及外推边界

`[论文]` [RL's Razor](#ref-shenfeld2025)（MIT Improbable AI，Shenfeld et al. 2025）从几何角度解释了在线 RL 为何遗忘更少：

> 在所有能够解决新任务的策略中，policy gradient 隐式偏向其中「和当前策略 KL 最近」的那一个。

该工作在 LLM 与机器人基座模型上比较了策略 KL 距离与旧能力保留率，可作为理解在线采样的理论参照，但并不是对任意 OPD 更新的逐步硬约束，不能由此推导每一步 OPD 都停留在固定 KL 邻域内或必定保留旧能力。

`[论文]` [Dong Nie 2026](#ref-nie2026)（独立研究者，arXiv:2605.22731）从训练状态分布的来源对比了三类后训练范式：

| 方法 | 训练状态分布来源 |
|---|---|
| SFT | 外部固定数据集 |
| RL | 由当前模型采样生成 |
| OPD | 由当前 student 采样生成 |

`[本文归纳]` OPD 在 student 实际访问到的前缀上接受 teacher 监督，避免了离线拟合外部固定轨迹的分布偏移，但这并不自动等于不会遗忘。

`[论文]` [SSA](#ref-liu2026)（四川大学、华中科技大学、京东零售，Liu et al. 2026）在可验证数学推理上给出了直接反例：固定 `Qwen3-1.7B` 为学生，在 `DAPO-Math-17K` 上分别向 `Qwen3-4B-RL`、`8B-RL`、`32B-RL` 教师做标准 OPD。随着教师规模增大、师生分布差距拉宽，学生在 7 个未见测试集上**原本能稳定做对的题目**（初始 12 次采样至少答对 10 次），**退化率依次升至 $6.4\% \to 9.5\% \to 12.0\%$**，而新题习得率则从 9.2% 降至 6.7% 和 5.7%。

根因在于 reverse-KL 的隐式奖励在 $\log \pi_T(y_t \mid c_t) < \log \pi_S(y_t \mid c_t)$ 时会对学生采样 token 施加无上界的负惩罚——哪怕整条轨迹最终算出了正确答案，只要学生的合法推导措辞不是 teacher 偏好的写法，原本可行的解题路径就会被压掉。`[论文]` [SSA](#ref-liu2026) 用两条约束缓解这一退化：仅在最终答案验证正确（$R = 1$）的轨迹上启用保护，并将 $\log \pi_S > \log \pi_T$ 冲突位置上的负奖励压缩为有界饱和函数（在 `8B-RL -> 1.7B` 上把原有掌握题目的退化率从 9.5% 压至 6.9%，7 榜均分从 27.5 提至 31.6；在 `8B-RL -> 8B` 上结合 $R = 1$ 筛选达到 58.4，高于未加结局门控的 42.6 与教师自身的 42.7）。该方案强依赖确定性结局奖励 $R$ 来识别正确轨迹，暂不适用于缺乏二值验证器的开放式生成，且实验仅覆盖非 thinking 模式的 Qwen3 数学任务。

`[本文归纳]` 因此，“OPD 天然抗遗忘”的说法需要收紧：学生自采样只改变了“在哪些状态上更新”，并不保证“不误伤原本做对的路径”；当师生分布冲突较大时，仍需借助可验证结局或负向惩罚限幅来保护既有能力，不依赖 $R$ 的通用防护方案尚待实证。

## 学生自己采样，不等于每一步都要刷新 rollout

`[论文]` [Semi-OPD](#ref-semiopd2026) 同样使用学生自己生成的轨迹，但把轨迹池固定为训练开始前由初始 student 采样的一次离线缓存；训练过程中，当前 student 的对数概率与逐 token 优势仍按最新参数实时重算。它并非拿 teacher 轨迹做离线 SFT，而是专门隔离“训练轨迹是否随 student 持续刷新”这一变量与标准 OPD 对照。

论文在 17 组师生配对（覆盖 Qwen3、DeepSeek-R1-Distill 与 Nemotron-Cascade-2）上做了数学推理对比：Semi-OPD 在 **14 组**配对上优于持续刷新轨迹的 OPD，最高提升 **+13.6%** 准确率并取得 **11.4×** 训练加速；其余 3 组的差距在 0.1%–2.6% 之间。Semi-OPD 相对标准 OPD 的收益与初始 top-64 输出 token 重叠率呈明显负相关（Pearson $r = -0.73$）：初始重叠率低时，持续从更新中的 student 采样虽让轨迹紧跟当前学生，却可能离 teacher 的高置信区域越来越远；只有初始重叠率较高时，持续刷新才更容易保住优势。

`[本文归纳]` 这把“on-policy”拆成了两层要求：训练轨迹既要覆盖 student 实际会走到的状态，又要留在 teacher 能给出可靠监督的区域内。缓存初始 student 轨迹是用“对 teacher 的分布兼容性”去换“对当前 student 的新鲜度”，属于按初始重叠度取舍的设计选择。上述结论主要来自 `DAPO-Math` 推理配对，不能直接外推到多轮 Agent 或其他蒸馏目标，论文也未给出跨任务通用的重叠率切换阈值。

<a id="token-视角-高概率交集承担学习"></a>

## 师生高概率 token 的交集提供了哪些学习信号

`[论文]` [Rethinking OPD](#ref-li2026)（清华 THUNLP，Li et al. 2026）指出，OPD 中真正承载有效梯度的是 student 高概率 token 与 teacher 高概率 token 的**交集**——在成功训练的配置里，这一共享集合占据了 **97%–99% 的概率质量**，而词表绝大多数位置在 student 端概率接近零，对 reverse-KL 梯度的贡献几乎可忽略。以 `R1-Distill-1.5B` 为 student，分别向 `JustRL-1.5B` 与更强的 `R1-Distill-7B` 蒸馏时出现了明显反差：

| Teacher | 整体基准强弱 | OPD 结果 |
|---|---|---|
| JustRL-1.5B | 中 | 提升明显 |
| R1-Distill-7B | 强 | 失败 |

作者进一步把每个位置上的 top-$k$ 候选拆为 overlap（与 teacher top-$k$ 重合）和 non-overlap 两部分分别消融：

| 训练监督范围 | 训练效果 |
|---|---|
| 仅优化 overlap 部分 | 几乎等同于完整 top-$k$ OPD |
| 仅优化 non-overlap 部分 | 几乎无效 |

`[本文归纳]` 需要注意，特定前缀上的高概率 token 交集与前文讨论的策略整体 KL 散度并非同一个量：前者衡量单步局部候选重合度，后者衡量整条策略分布的偏移。两者可能相关，但现有文献并未证明等价关系，也缺乏同时追踪这两个量与旧任务遗忘率的联合实验。

`[论文]` [Rethinking OPD](#ref-li2026) 还对比了推理展开风格的匹配度：以 `Qwen3-1.7B-Base` 为 student，分别用 non-thinking 教师和经 GRPO 训练的 thinking 教师蒸馏。基准分数未必更高的 GRPO 教师，蒸馏效果反而更好；作者将其归因于该教师与 base student 的推理展开模式一致、初始高概率 token 重叠度更高：

> 面对两个能力接近的 teacher，基准分数稍弱但推理展开风格与 student 更兼容的那个，OPD 效果反而更好。

<a id="伪收敛的微观签名"></a>

## loss 下降但任务表现不升：检查师生分布失配

`[论文]` [Rethinking OPD](#ref-li2026) 在失效分析中记录了一种典型伪收敛：训练期逐 token reverse-KL 持续下降，下游指标却停滞不前。原因在于 reverse-KL 无需向 teacher 高概率区靠拢也能在数值上变小——只要 student 把概率质量从一个非 teacher 偏好的错误 token 挪到另一个错误 token 上，逐 token 损失依然下降，但师生高概率词的重叠度丝毫未变，student 始终在 teacher 的低概率区内部重排概率。

排查这类停滞时，需要把损失曲线与局部重叠度放到一起核对（文中 97%–99% 指共享集合承载的概率质量，并非 top-$k$ 集合重叠率的通用验收线）：

| 训练状态 | 逐 token reverse-KL | top-$k$ 重叠度 | 下游任务指标 |
|---|---|---|---|
| 有效对齐 | 下降 | 师生高概率 token 逐步靠拢 | 上升 |
| 伪收敛 | 下降 | 持平不动 | 无提升 |

`[本文归纳]` 单看 KL 损失下降不足以判断蒸馏生效；一旦重叠度持平且下游指标不涨，应优先排查师生初始分布失配。[Rethinking OPD](#ref-li2026) 在失配配置中尝试先做一轮简短的离线蒸馏拉齐先验、再恢复 OPD；[Zhang et al.](#ref-zhang2026dyna) 则从学习动力学角度解释了这轮 SFT 热启的作用，并给出了按状态切换散度的训练配方。

## 粒度与散度怎么选：FKL、RKL 与按状态切换

`[论文]` [Strauss et al.](#ref-strauss2026)（Princeton、Bar-Ilan，2026）沿“监督粒度”和“散度方向”两条轴对比了 OPD 目标函数的行为差异：

1. **序列级 vs token 级（Future Agreement Bias）**：序列级 OPD 会优先抬高那些“后续生成容易与 teacher 迅速达成一致”的短前缀或模板化前缀，哪怕 teacher 在当前步并不偏好该前缀本身。在 WildJailbreak 混合安全对齐实验中（`Qwen3-1.7B` 向 `Qwen3-8B` 蒸馏），teacher 对良性请求的误拒率仅为 17.5%，但序列级 OPD 因“一旦拒答、后续措辞极易与 teacher 一致”而退化为几乎全盘拒答良性请求；逐 token 目标则不会诱发这种反向捷径（反过来，若某类起手式的后续路径天然集中导向正确结果，这一偏置也可能加快收敛）。
2. **Forward KL vs Reverse KL / JS**：逐 token FKL 对 logit 的梯度正比于 $\pi_T - \pi_\theta$，只有在学生逼近教师时才趋于零；而 RKL 与 JS 在学生对教师目标 token 的初始概率极低（例如 $\le 10^{-3}$）时曲面高度平坦，极易发生梯度消失。在 **96 个**发布时间晚于 `Qwen2.5-1.5B-Base` 预训练截点的 Python 新 API 补全任务上，FKL 与 50/50 `FKL+RKL` 均能顺利注入新 API 知识，RKL 与 JS 则明显停滞。相反，当学生**已具备部分解题基础**且**师生容量差距拉大**时（`Qwen3-0.6B/1.7B` 在 `MATH500` 上向 `4B -> 32B` 教师学习），FKL 会强行把小模型拉向容量无法支撑的复杂解法，随教师放大反而掉点（0.6B 从 $49.9\% \to 47.5\%$）；RKL 按学生当前概率加权，反而能守住小模型自身可达的解法（$51.6\% \to 51.5\%$）。需要留意，文中关于两类散度收敛速率分离的理论证明基于独立表格化 logit（tabular logits）推导，深层网络参数共享带来的跨状态耦合仍需实验补充。

`[论文]` [Zhang et al.](#ref-zhang2026dyna)（UMN、OSU、Amazon、Virginia Tech，2026）进一步把散度差异落到了具体训练配方上：在学生对 teacher `top-p`（$p = 0.9$）概率质量覆盖极低的状态上，全局采样 token RKL 会先压垮学生原有的推理路径，却无法把概率质量搬到 teacher 偏好的 token 上。这也解释了为什么 OPD 前做一轮 SFT 热启**不同于 RL 前“播种多样解法”**——它的核心作用是先把学生的概率支撑域拉进目标 teacher 的高置信区。基于这一诊断，作者提出**按状态切换 KL 方向**：仅在学生对 teacher `top-p` 覆盖率过低或低估质量严重的状态上切换为局部 `top-K`（$K = 16$）forward KL，其余状态保留常规采样 token OPD。在 `Qwen3-1.7B/4B/8B` 上，该方案相对全局采样 token OPD 在数学（Base 与 SFT 起点 `Avg@8` 均值提升 $+1.38\text{--}2.50\text{ pp}$）与 `CodeR1-12k` 代码生成（`HumanEval+`、`MBPP+`、`LiveCodeBench v6` 的 `Avg@8` 均值提升 $+2.92\text{--}3.44\text{ pp}$）上均取得稳定增益，代价是额外引入了 $p$、$K$ 与状态路由阈值等超参数。

<a id="五个正交维度"></a>

## 比较采样、监督范围与 teacher 使用方式

`[本文归纳]` 把现有 OPD 变体放到同一张表里，可以按五个设计维度对照它们实际改动的位置：

| 维度 | 关注问题 | 代表取值 |
|---|---|---|
| K1 | student 访问哪些状态、何时刷新轨迹 | 当前 student 实时采样 / 初始 student 轨迹缓存（Semi-OPD）/ 难度均衡采样（Uni-OPD）/ SFT 支撑域热启 |
| K2 | 每个状态监督多少 token、选用哪种散度 | 采样单 token RKL / top-$k$ 局部支撑域 / 全词表 / FKL（注入新知识）vs RKL（守住可达解）/ 按状态切换 FKL |
| K3 | teacher 信号来源与特权信息形式 | 常规 teacher logits / OPSD 参考答案 / SDAR 检索技能 / ROPD 语义评分细则 / 无图去风格差 SFT 混合 / 短答序列投影 |
| K4 | 何时采纳或抑制 teacher 信号 | 全量采纳 / OPSD 逐位置裁剪 / Uni-OPD 结局边界校准 / SDAR sigmoid 软门控 / ASA 双教师一致门控 / SSA 正确轨迹自我锚定 |
| K5 | OPD 在后训练流水线中的位置 | 独立自蒸馏 / 多领域专家训后合并 / 与 RL 同步双轨融合 / RL 主干上的门控辅助项 |

下面按这五个维度梳理代表方案的取舍：

**K1（状态覆盖与刷新频率）**。标准 OPD 用当前 student 持续刷新轨迹；[Semi-OPD](#ref-semiopd2026) 复用初始 student 缓存，强调先测师生初始重叠度，而非默认“越新鲜越好”。`[论文]` [Uni-OPD](#ref-hou2026)（浙大、腾讯，Hou et al. 2026）进一步在题目难度上做动态均衡，让 student 集中访问“既非全对也非全错”的高信息量状态，避免密集 token 监督浪费在已饱和或完全够不着的状态上。`[论文]` [SDAR](#ref-sdar)（美团、浙大，Lu et al. 2026）则从 teacher 端拓宽覆盖面：给 teacher 挂载检索到的特权技能说明，将其高概率分布引导至 student 单靠自身探索难以触及的区域，再蒸馏回 student 权重。

**K2（监督密度与散度方向）**。除了决定每个前缀监督单个采样 token、top-$k$ 还是全词表，还需匹配散度方向（[Strauss et al.](#ref-strauss2026) 区分了注入新知识与跨容量蒸馏时 FKL / RKL 的相反表现；[Zhang et al.](#ref-zhang2026dyna) 在低覆盖状态局部切换为 top-16 FKL）：

| 监督粒度 | 梯度估计性质 | 工程开销 | 代表采用方 |
|---|---|---|---|
| sampled-token | 单样本无偏估计，方差较大；配合 RKL 在低初值区易梯度消失 | 低 | `[论文]` [GKD](#ref-gkd)（Google DeepMind，Agarwal et al. 2023，ICLR 2024）；`[工程博客]` [Thinking Machines Lab](#ref-tml-opd)；`[tech report]` 小米 [MiMo-V2-Flash](#ref-mimo) |
| top-$k$ | 截断到 teacher top-$k$ 局部支撑域；可配合按状态 FKL/RKL 切换 | 中等 | `[论文]` [Revisiting OPD](#ref-fu2026)（中科院自动化所、国科大，Fu et al. 2026，长前缀自报 $+19.8\%$）；[Zhang et al.](#ref-zhang2026dyna) 按状态 top-16 FKL |
| full-vocab | 固定前缀下对全词表精确求和，无 token 子采样方差；仍受轨迹采样与散度方向制约 | 高；常需 logits 量化或隐状态缓存优化 | `[论文]` [OPSD](#ref-opsd2026)（采用 FKL）；`[tech report]` [DeepSeek-V4](#ref-deepseek-v4)；[Strauss et al.](#ref-strauss2026) FKL+RKL 对照 |

**K3（监督信号来源）**。经典 OPD 直接读取更大教师的 logits（[GKD](#ref-gkd)）。`[论文]` [OPSD](#ref-opsd2026) 省去了更大模型：从同一初始权重分出两条条件策略，固定参数的 teacher 多看一份参考答案，在 student 采样的前缀上提供全词表分布。不过正如 `[论文]` [AdaOPD](#ref-wan2026) 与 [Huang et al.](#ref-huang2026) 所示，一旦特权侧引入强烈的语言风格差异，或长解释文本掩盖了核心短答，仍需按实测风格差混入 SFT 或先投影到短答序列。`[论文]` [ROPD](#ref-fang2026)（中科大、腾讯，Fang et al. 2026）则彻底去掉了白盒 logits 依赖：teacher 只提供文本参考答案，由 rubricator 生成逐题定制的语义评分细则（rubric），再由 verifier 给 student 轨迹打分充当 GRPO 奖励（论文自报约 $10\times$ 样本效率，并可直接对接闭源黑盒教师）。

**K4（信号过滤与限幅）**。`[论文]` [OPSD](#ref-opsd2026) 对逐 token 散度做逐位置裁剪，防止少数风格词淹没推理信号；多模态报告与多跳 RAG 实验进一步表明，仅靠幅度裁剪并不够，还需结合 [AdaOPD](#ref-wan2026) 按无图前向剥离出的风格差调节 SFT 混合比、[Huang et al.](#ref-huang2026) 用双教师答案一致性做 token 门控，或如 `[论文]` [SSA](#ref-liu2026) 在验证正确（$R = 1$）的轨迹上对学生高置信冲突 token 做有界衰减。此外，`[论文]` [Uni-OPD](#ref-hou2026) 通过结局引导的边界校准（margin calibration）强制恢复“正确轨迹的 OPD 总回报高于错误轨迹”的序关系；`[论文]` [SDAR](#ref-sdar) 则用连续 sigmoid 门控 $g_t = \sigma(\beta \cdot \operatorname{sg}(\Delta_t))$ 调节逐位置权重（属于按信号幅度软加权，不直接检验 top-$k$ 集合重叠度）。

**K5（后训练流水线位置）**。现有工作主要将 OPD 放在四类训练阶段：

| 流水线位置 | 代表方案 | 设计目的 |
|---|---|---|
| 独立自蒸馏 | `[论文]` [OPSD](#ref-opsd2026) | 学生采样 + 参考答案条件下的固定教师，用密集 token 监督替代稀疏结局奖励 |
| 多领域专家训后合并 | `[tech report]` [DeepSeek-V4](#ref-deepseek-v4) | 先用 SFT / GRPO 独立训出单域专家，再用 OPD 将各域能力合入单一模型 |
| 与 RL 双轨融合 | `[tech report]` [MiMo-V2-Flash](#ref-mimo) MOPD | 逐 token reverse-KL 与验证器稀疏结局奖励同步叠加更新 |
| RL 主干的门控辅助项 | `[论文]` [SDAR](#ref-sdar) | 主干仍为 GRPO，OPSD 梯度由 sigmoid 门控连续调节（自报 ALFWorld $+9.4\%$、WebShop $+10.2\%$、Search-QA $+7.0\%$） |

`[本文归纳]` 上述五项选择在实际训练中彼此耦合——例如给 teacher 增加特权信息既会改变其输出分布，也会连带改变门控的放行比例，调优时不能默认各项改动的收益可以独立相加。

## 开放问题

`[本文归纳]` 结合近期的特权监督、散度分析与退化实验，仍有三个工程问题尚未闭合：

1. **轨迹刷新、SFT 热启与短答投影如何联合选型？** [Semi-OPD](#ref-semiopd2026) 用初始 top-64 重叠率决定是否缓存轨迹；[AdaOPD](#ref-wan2026) 用无图前向估计的风格差 $\hat{g}$ 动态调节 teacher SFT 占比；[Zhang et al.](#ref-zhang2026dyna) 说明 SFT 热启的本质是将学生支撑域拉向目标 teacher。但在既不能剥离图像输入、也没有标准短答抽取器的多轮 Agent 轨迹里，如何低成本区分“学生根本采不到正确路径”与“路径正确但措辞风格被误罚”，仍缺少通用诊断算子。
2. **缺乏二值验证器时，如何防止跨容量 OPD 侵蚀既有能力？** [SSA](#ref-liu2026) 已证实单纯依赖学生自采样无法阻止原有掌握题目的退化（随教师放大升至 12.0%），但其保护机制依赖确定性结局 $R = 1$；在没有二值验证器的长对话与开放工具调用中，同时追踪策略整体 KL、局部高概率词交集与通用旧能力退化的受控实验仍然缺失。
3. **如何降低特权监督的解释区负权重与门控超参数敏感性？** [AdaOPD](#ref-wan2026) 测出 3.05 nats/token 的语言风格差，[Huang et al.](#ref-huang2026) 发现 89.42% 的负权重集中落在答案外的解释词上，说明单靠奖励线性缩放或固定阈值裁剪远远不够；而现有修复方案中的 $\tau$、$p$、$K$ 与路由阈值 $\epsilon$ 均依赖任务级验证集标定，尚缺跨模型家族免重调的自适应判据。

`[本文归纳]` 对已经积累了验证器或评分细则（rubric）资产的团队，[ROPD](#ref-fang2026) 还提示了一条替代路线：这些原本用于 RL 奖励打分的资产，同样可以转化为 OPD 的教师信号——**在这条路径下，是否拥有更大尺寸的白盒对话 teacher 已不再是必要前提。**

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
