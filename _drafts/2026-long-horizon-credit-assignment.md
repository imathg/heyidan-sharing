# 长程 Agent RL：如何给中间步骤分配信用

<!-- domain: agentic-rl -->
<!-- edition_date: 2026-06-28 -->

一次有用的记忆写入，可能因为后续工具调用失败而连带受罚；一次多余的工具调用，也可能因为最终碰巧答对而分到正奖励。把同一个轨迹级 advantage 均匀分给所有 token，无法区分这些中间步骤各自的实际贡献——这正是长程 Agent RL 的信用分配（credit assignment）问题。

2026 年 6 月的七项研究与 [GLM-5.2](#ref-glm52) 技术报告给出了两条应对路径：前者大多在不训练 critic 的前提下，从同组成功轨迹、当前策略自身或同类动作聚类中构造局部反事实信号，并检验内生信号失效时引入外部监督的代价；[GLM-5.2](#ref-glm52) 则在上下文压缩（compaction）把 rollout 切成数量与长度高度可变的子轨迹（sub-trace）后，重新引入显式 critic 估计逐 token 优势。各方案的收益均依赖各自的轨迹结构与实验环境，不能仅凭信用粒度更细就默认效果更好。

> **核心论点：GRPO 将一条轨迹的成败汇总为一个数，再均匀分配到轨迹里的每个 token。长程、稀疏奖励下，这个数无法区分「失败轨迹上的好步」和「成功轨迹上的坏步」。七篇论文大多在不训练 critic 的前提下给每个 step 估一个反事实基线；GLM-5.2 则说明，当 compaction 后的 trace 数量和长度方差足够大时，回到 critic-based PPO 也是同一组设计选择里的合理端点。**

> 正文每条 claim 都带 `[论文]` / `[tech report]` / `[个人实验]` / `[本文归纳]` 四档 tag 之一。tag 体系见 [本站约定](../../meta/#claim-tags)。

<svg viewBox="0 0 780 500" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="GRPO 将轨迹级 advantage 均匀分配到每个 token；七个方法按附着粒度（横轴）和反事实参照系（颜色）分布">
  <defs>
    <linearGradient id="lhbg" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0" stop-color="#131922"/>
      <stop offset="1" stop-color="#1a2230"/>
    </linearGradient>
    <marker id="lharrow" markerWidth="9" markerHeight="9" refX="7" refY="4" orient="auto">
      <path d="M0 0 L8 4 L0 8 Z" fill="#5b6a76"/>
    </marker>
  </defs>
  <rect x="0" y="0" width="780" height="500" rx="14" fill="url(#lhbg)"/>
  <text x="390" y="36" text-anchor="middle" font-family="-apple-system,Segoe UI,sans-serif" font-size="18.5" font-weight="600" fill="#e8eef2">长程 credit assignment：七篇论文补同一个基线缺口</text>
  <text x="390" y="59" text-anchor="middle" font-family="-apple-system,Segoe UI,sans-serif" font-size="12.5" fill="#8a96a0">失败模式 → 缺失的 per-step 反事实基线 → 三种取法（颜色） × 附着粒度（横轴）</text>
  <g font-family="-apple-system,Segoe UI,sans-serif">
    <rect x="36" y="80" width="206" height="36" rx="8" fill="#222d36" stroke="#3a4550"/>
    <text x="139" y="98" text-anchor="middle" font-size="11.5" font-weight="600" fill="#c2ccd4">GRPO：轨迹级 advantage</text>
    <text x="139" y="111" text-anchor="middle" font-size="11" fill="#8a96a0">一条轨迹压成一个数</text>
    <line x1="242" y1="98" x2="286" y2="98" stroke="#5b6a76" stroke-width="1.6" marker-end="url(#lharrow)"/>
    <circle cx="306" cy="98" r="6" fill="#4a5560"/>
    <circle cx="332" cy="98" r="6" fill="#4a5560"/>
    <circle cx="358" cy="98" r="6" fill="#4a5560"/>
    <circle cx="384" cy="98" r="6" fill="#4a5560"/>
    <circle cx="410" cy="98" r="6" fill="#4a5560"/>
    <text x="440" y="102" text-anchor="start" font-size="11.5" fill="#f0a868">每个 token 同值，分不清好步与坏步（秩退化）</text>
  </g>
  <line x1="36" y1="134" x2="744" y2="134" stroke="#2a343d" stroke-width="1"/>
  <line x1="110" y1="392" x2="110" y2="158" stroke="#27313a" stroke-width="1" stroke-dasharray="3 4"/>
  <line x1="320" y1="392" x2="320" y2="158" stroke="#27313a" stroke-width="1" stroke-dasharray="3 4"/>
  <line x1="500" y1="392" x2="500" y2="158" stroke="#27313a" stroke-width="1" stroke-dasharray="3 4"/>
  <line x1="648" y1="392" x2="648" y2="158" stroke="#27313a" stroke-width="1" stroke-dasharray="3 4"/>
  <g font-family="-apple-system,Segoe UI,sans-serif">
    <rect x="42" y="222" width="136" height="42" rx="8" fill="#1c2630" stroke="#4d5a64" stroke-dasharray="4 3"/>
    <text x="110" y="241" text-anchor="middle" font-size="12" font-weight="600" fill="#8a96a0">GRPO 基线</text>
    <text x="110" y="256" text-anchor="middle" font-size="10" fill="#6b7785">同一数分给整条</text>
    <rect x="252" y="166" width="136" height="42" rx="8" fill="#1c2630" stroke="#5fd0c8"/>
    <text x="320" y="185" text-anchor="middle" font-size="12.5" font-weight="600" fill="#5fd0c8">SCPO</text>
    <text x="320" y="200" text-anchor="middle" font-size="10" fill="#8a96a0">成功 sibling 语义一致</text>
    <rect x="252" y="218" width="136" height="42" rx="8" fill="#1c2630" stroke="#a89af0"/>
    <text x="320" y="237" text-anchor="middle" font-size="12.5" font-weight="600" fill="#a89af0">BiPACE</text>
    <text x="320" y="252" text-anchor="middle" font-size="10" fill="#8a96a0">行为聚类 + 动作反事实</text>
    <rect x="252" y="270" width="136" height="42" rx="8" fill="#1c2630" stroke="#f0a868"/>
    <text x="320" y="289" text-anchor="middle" font-size="12.5" font-weight="600" fill="#f0a868">Progress Advantage</text>
    <text x="320" y="304" text-anchor="middle" font-size="10" fill="#8a96a0">训练/参考策略对数比</text>
    <rect x="432" y="166" width="136" height="42" rx="8" fill="#1c2630" stroke="#5fd0c8"/>
    <text x="500" y="185" text-anchor="middle" font-size="12.5" font-weight="600" fill="#5fd0c8">HSD</text>
    <text x="500" y="200" text-anchor="middle" font-size="10" fill="#8a96a0">成功 peer 分叉处定位</text>
    <rect x="432" y="218" width="136" height="42" rx="8" fill="#1c2630" stroke="#f0a868"/>
    <text x="500" y="237" text-anchor="middle" font-size="12.5" font-weight="600" fill="#f0a868">VIMPO</text>
    <text x="500" y="252" text-anchor="middle" font-size="10" fill="#8a96a0">策略隐含 value，终止锚定</text>
    <rect x="580" y="166" width="136" height="42" rx="8" fill="#1c2630" stroke="#a89af0"/>
    <text x="648" y="185" text-anchor="middle" font-size="12.5" font-weight="600" fill="#a89af0">HiMPO</text>
    <text x="648" y="200" text-anchor="middle" font-size="10" fill="#8a96a0">仅 memory token 单独通道</text>
  </g>
  <line x1="56" y1="392" x2="724" y2="392" stroke="#3a4550" stroke-width="2" marker-end="url(#lharrow)"/>
  <g font-family="-apple-system,Segoe UI,sans-serif">
    <circle cx="110" cy="392" r="5" fill="#5b6a76"/>
    <circle cx="320" cy="392" r="5" fill="#5fd0c8"/>
    <circle cx="500" cy="392" r="5" fill="#5fd0c8"/>
    <circle cx="648" cy="392" r="5" fill="#5fd0c8"/>
    <text x="110" y="413" text-anchor="middle" font-size="11.5" fill="#c2ccd4">轨迹</text>
    <text x="320" y="413" text-anchor="middle" font-size="11.5" fill="#c2ccd4">step</text>
    <text x="500" y="413" text-anchor="middle" font-size="11.5" fill="#c2ccd4">token</text>
    <text x="648" y="413" text-anchor="middle" font-size="11.5" fill="#c2ccd4">动作子集</text>
    <text x="732" y="396" text-anchor="start" font-size="10.5" fill="#6b7785">附着粒度（粗→细）</text>
  </g>
  <g font-family="-apple-system,Segoe UI,sans-serif" font-size="11">
    <rect x="36" y="440" width="13" height="13" rx="3" fill="#5fd0c8"/>
    <text x="55" y="451" fill="#c2ccd4">成功轨迹参照（别的轨迹同处怎么做对）</text>
    <rect x="400" y="440" width="13" height="13" rx="3" fill="#f0a868"/>
    <text x="419" y="451" fill="#c2ccd4">当前策略参照（相对起点进步多少）</text>
    <rect x="36" y="464" width="13" height="13" rx="3" fill="#a89af0"/>
    <text x="55" y="475" fill="#c2ccd4">同类动作/状态参照（结构等价处本该如何）</text>
    <rect x="400" y="464" width="13" height="13" rx="3" fill="#e57373"/>
    <text x="419" y="475" fill="#c2ccd4">成本另一端：内生信号失效时需外部监督（tool-use 失稳分析）</text>
  </g>
</svg>

## 失败模式：轨迹级 advantage 均摊到整条轨迹

GRPO 这类 group-based RL 的基本做法，是从同一 prompt 采样多条 rollout，根据每条轨迹的终局成败估计 trajectory-level advantage；这个 advantage 随后落到轨迹内所有 token 上。

单步问答里，这个近似问题不大：答案就是终点，token 序列基本对应同一次决策。长程 agent 则不同，一条轨迹可能包含几十步工具调用或多轮对话，奖励却只在末尾出现；用一个数覆盖整条轨迹，会抹平各 step 的实际贡献差异。

`[论文]` [SCPO](#ref-scpo) 把这一症结表述得最直接：每个步骤的信用绑定在整条 rollout 的终局上，导致语义几乎相同的两个中间步，仅因所在轨迹最终一成一败而拿到符号相反的更新信号。`[论文]` [HiMPO](#ref-himpo) 指出了长程 agent 中的具体后果：一次有效的 memory 写入会因下游工具报错或观测噪声被整条失败轨迹的负优势连带惩罚，迫使模型学会丢弃有用证据。`[论文]` [VIMPO](#ref-vimpo) 则从算法结构点出根因：组相对（group-relative）方法省掉了 critic，代价是只能算出整条轨迹共享的标量优势，序列内每个 token 拿到完全相同的值。

`[tech report]` [GLM-5.2](#ref-glm52) 从长程训练系统的角度补充了另一层困难：超长轨迹经上下文压缩（compaction）切分成多个 sub-trace 后，同一 prompt 下不同 rollout 产出的可训练片段数量不一、长度方差极大。此时同一组内的训练片段之间缺乏可比性，难以继续维持稳定的组内归一化，GLM-5.2 因而改用带显式 critic 的 PPO，在单条 rollout 上直接学习逐 token 优势。

这四处观察指向同一个结构缺陷：轨迹级 advantage 是一种秩退化的信用信号，在「当前这一步本身贡献了多少」的维度上没有分辨率。轨迹越长、终局奖励越稀疏，退化越重。`[论文]` [多步 tool-use RL 失稳分析](#ref-tooluse-collapse) 记录了退化的极端情形：在多步工具调用任务上单纯运行终局 RL，训练常常中途坍缩，或几乎拿不到有效增益。

| 论文 | 同一失败模式的不同说法 |
|---|---|
| `[论文]` SCPO | 语义近乎相同的中间步，因终局成败拿到符号相反的 credit |
| `[论文]` HiMPO | memory 写入因下游工具失败一并受罚，归因失真，模型丢掉有用证据 |
| `[论文]` VIMPO | group-relative 免 critic，代价是只有轨迹级 advantage，每个 token 同值 |
| `[tech report]` GLM-5.2 | compaction 后同 prompt 下 trace 数量和长度不齐，group-wise optimization 改成 critic-based PPO |
| `[论文]` tool-use 失稳分析 | 多步工具调用上只靠 RL 常导致训练不稳定，或拿不到增益 |

<a id="缺失对象-critic-本会给的-per-step-基线"></a>

## 不训练 critic 时，局部信用信号从哪里来

在 actor-critic 框架中，这个问题原本由 critic 负责：critic 估计「从当前步往后的期望回报」，为每个步骤提供独立基线，实际回报减去该基线即得局部优势。但独立 critic 需要额外显存与单独训练，本身也容易失稳；GRPO 借组内均值省掉了 critic 以简化训练，也一并丢掉了逐步骤的局部基线。

`[tech report]` [GLM-5.2](#ref-glm52) 展示了何时应当退回显式 critic：重新训练 critic，用 critic-based PPO 承载单 rollout 学习，把压缩切分后的 sub-trace 全部纳入训练。它恰好标出了设计空间的另一端——七篇论文主要回答「不训 critic 时，如何补上逐步骤的基线缺口」，GLM-5.2 则回答「什么情况下这个缺口大到值得重新为 critic 付成本」。

`[本文归纳]` 七篇论文中有六篇明确主打 critic-free、value-free 或 annotation-free。它们都在逼近同一个缺失量：原本由 critic 提供的逐步骤反事实基线。按代理信号的来源，可分为三种取法：

`[本文归纳]` **取自同组的成功轨迹。** `[论文]` [HSD](#ref-hsd) 不依赖外部标准答案充当 teacher，而是以当前采样组内的成功轨迹（peer rollout）为条件，把监督信号集中到失败路径与成功路径分叉的 token 上。`[论文]` [SCPO](#ref-scpo) 采用同一参照系但落在步骤层：给定一个中间步，到同组成功轨迹里匹配语义对应的步骤，检查该动作是否出现在成功路径中。这一路线的反事实参照是「同组别的轨迹走到这里时是怎么做对的」。

`[本文归纳]` **取自当前策略自身。** `[论文]` [VIMPO](#ref-vimpo) 从 KL 正则 RL 的最优性条件反推出策略隐含的价值函数——在自回归生成下，该价值可直接写成当前策略与参考策略的对数概率比，再由「轨迹终点之后无未来奖励」的边界条件锚定，无需训练独立 critic 即可构造价值损失。`[论文]` [Progress Advantage](#ref-progress-advantage) 则直接拿当前训练策略与参考策略的对数概率比充当步骤级优势，并证明它能恢复最优优势函数。这一路线的反事实参照是「当前策略相对初始策略进步了多少」，所需信号本来就在训练管线内。

`[本文归纳]` **取自同类的动作或状态。** `[论文]` [BiPACE](#ref-bipace) 按行为相似度对步骤聚类，为每类动作维护专属基线，使单步信用与「同类动作在其他轨迹中的平均表现」对齐。`[论文]` [HiMPO](#ref-himpo) 专门针对 memory 写入估计局部效用，对比同一写入前状态下，旧 memory 与更新后的 memory 各自能保留多少任务关键信息。这一路线的反事实参照是「结构等价的动作或状态本该达到什么水平」。

| 反事实参照系 | 方法 | 对应的反事实参照 |
|---|---|---|
| 同组成功轨迹 | HSD、SCPO | 同组成功轨迹走到同一处时怎么做对的 |
| 当前策略自身 | VIMPO、Progress Advantage | 当前策略相对初始参考策略进步了多少 |
| 同类动作或状态 | BiPACE、HiMPO | 结构等价的动作或状态本该达到什么水平 |

这三派回答的是同一个问题的不同侧面，原则上可以叠加，例如以同组成功 sibling 初步定位，再用 action-cluster 基线在该位置上细化。

<a id="四个维度"></a>

## 对照信用粒度、参照信号与额外训练成本

`[本文归纳]` 这七项研究与 GLM-5.2 的设计差异，可以按附着粒度、反事实参照系、额外部件成本与时序方向四个维度对照：

| 维度 | 取值范围 | 各方法落点 |
|---|---|---|
| 附着粒度 | 轨迹 / token / step / 动作子集 | 轨迹（GRPO 基线）；token（HSD、VIMPO、GLM-5.2 PPO 的 critic advantage）；step（SCPO、BiPACE、Progress Advantage）；动作子集（HiMPO 只管 memory token） |
| 反事实参照系 | 成功轨迹 / 当前策略 / 同类动作 | 见上一节三派 |
| 额外部件成本 | 零成本到外部监督 | 管线副产物零成本（Progress Advantage）；解析 value 无新增部件（VIMPO）；critic-free 但加一道塑形或聚类（HSD、SCPO、BiPACE、HiMPO）；显式 critic（GLM-5.2 PPO）；需要外部监督注入（tool-use 失稳分析） |
| 时序方向 | 回溯 / 前瞻 | 回溯，用已实现的终局或成功 sibling（HSD、SCPO、HiMPO）；前瞻，估未来期望（VIMPO、Progress Advantage、GLM-5.2 PPO critic） |

附着粒度是最直观的一维。从整条轨迹细化到单个 token，信用分辨率越来越高，但准确定位的难度也随之上升。`[论文]` [HSD](#ref-hsd) 在 token 层靠成败分叉点定位关键位置，它在简答数学题（AIME）上增益更明显，说明分叉集中时定位成本低；到了分叉分散的长链任务上，这项收益就会回落。`[论文]` [HiMPO](#ref-himpo) 则采取了更克制的切法：不追求全轨迹细粒度分配，只把最容易被失败轨迹连带误伤的一类动作（memory 写入）单独拎出，走独立的去纠缠信用通道，其余 token 仍沿用轨迹级优势。用覆盖范围换取信号干净度，边界反而更清楚。

`[tech report]` [GLM-5.2](#ref-glm52) 则落在另一端：逐 token 优势、显式 critic、单 rollout 更新，专门适配 compaction 后的可变长子轨迹。它标出了免 critic 路线的工程折返点——当轨迹切分、长度方差与奖励投机（reward hacking）风险同时升高时，省掉 critic 节省的开销，可能还抵不上重新训练 critic 换来的稳定性。

时序方向这条轴和反事实参照系有关联。用同组成功轨迹当参照的方法本就是回溯的，因为「成功」是已实现的事实。用当前策略当参照的方法偏前瞻，估的是期望。两条轴在已知的七个样本里没完全分开，正交性要更多方案才能判定。

## 成本那一端：什么时候需要 critic 或外部监督

前六篇的共同主张是减少 critic 依赖。`[tech report]` [GLM-5.2](#ref-glm52) 位于成本轴的较高位置：它仍依赖内部训练信号，但在长程 compaction 场景里采用 critic-based PPO。理由来自训练单位的形态：同一个 prompt 的 rollout 被切成不同数量、不同长度的 sub-trace 后，group-wise optimization 很难维持稳定比较；single-rollout PPO 对同 prompt 下 trace 数量或相对长度的一致性没有硬性要求，token-level loss 也能处理长度不均衡。

`[论文]` [多步 tool-use RL 失稳分析](#ref-tooluse-collapse) 对应成本轴的另一类情形：有些情况下需要外部信号。论文先诊断多步 tool-use RL 为何失稳，再考察哪些监督信号能稳定训练，包括 off-policy 监督和 hint-based 引导。

`[本文归纳]` 对照这些方法可得到一条边界：内生的反事实基线（从成功轨迹、当前策略或同类动作里提取的信号）在奖励虽稀疏、但同组存在成功路径且 trace 仍可比时具备使用条件；当 compaction 让同 prompt 下训练单位的可比性下降时，显式 critic 的收益开始超过成本；当一组 rollout 全错、没有成功 sibling 可对照，或动作空间稀疏到缺少可靠的同类聚类时，内生信号本身就失效了，这时需要引入 off-policy 数据或 hint。成本最低的 Progress Advantage 是零成本管线副产物，中间是 GLM-5.2 这种显式 critic，成本最高的一端需专门准备外部监督数据。

## 与单步 RLVR、与蒸馏的边界

`[本文归纳]` 本文讨论的 credit-assignment 轴和单步 RLVR 的目标函数变体（GRPO 的裁剪、归一化、优势估计等轴）落在不同层。目标函数变体改变单步损失如何计算，credit-assignment 轴改变 credit 沿一条长轨迹如何附着。在单步任务上两者重合，因为终局就是唯一的 step；任务越长，这条轴越独立。GLM-5.2 的信号尤其清楚：compaction 将一条超长轨迹切成多个训练样本后，核心从「group 内如何归一化」转到「训练样本的单位能否 group-wise 比较」。

`[本文归纳]` 这个 credit-assignment 轴和 on-policy 蒸馏也有结构上的呼应。on-policy 蒸馏的核心是「用 teacher 信号在 student 自己的状态分布里做选择性强化」，本文的核心是「在 student 自己的轨迹里做选择性 credit 分配」。HSD 将蒸馏的形式（teacher 以成功 peer 为条件）迁移到 credit 定位，是两者交汇的一个具体点。一个开放问题是这两套维度能否归入同一个更大的框架，都看成「在 student 自分布里，按某个反事实参照做选择性加权」。

> **一句话收束：长程 agent 的 credit assignment 问题，是 GRPO 去掉 critic 后留下的 per-step 基线缺口。2026 年 6 月这一批方法都在补这个缺口；补法的差异可以归入四个维度，最关键的一个是反事实基线从哪里取，以及什么时候应该转向显式 critic、直接为 token-level advantage 付成本。**

## Reference

<a id="ref-hsd"></a>
**[Localizing Credit at the Divergence: Path-Conditioned Self-Distillation for LLM Reasoning]** Yu Li, Shu Hong, Tian Lan，George Washington University（Dept. of Electrical and Computer Engineering），2026. [arXiv:2606.15576](https://arxiv.org/abs/2606.15576)。用于支撑：以同组成功 peer rollout 为条件，将 token 级信用定位在失败与成功路径的分叉处。`[arxiv 论文]`

<a id="ref-himpo"></a>
**[HiMPO: Hindsight-Informed Memory Policy Optimization for Less-Entangled Credit in Long-Horizon Agents]** Jiangze Yan, Yi Shen, Wenjing Zhang, Jieyun Huang, Zhaoxiang Liu, Ning Wang, Kai Wang, Shiguo Lian，China Unicom（Unicom Data Intelligence / Data Science & AI Research Institute），2026. [arXiv:2606.16285](https://arxiv.org/abs/2606.16285)。用于支撑：memory 写入动作的信用去纠缠设计，仅对 memory token 施加独立优势并用后验相关性做有界过滤。`[arxiv 论文]`

<a id="ref-vimpo"></a>
**[VIMPO: Value-Implicit Policy Optimization for LLMs]** Zhewei Kang, Aosong Feng, Sergey Levine, Dawn Song, Xuandong Zhao，UC Berkeley（Aosong Feng 在 Yale），2026. [arXiv:2606.20008](https://arxiv.org/abs/2606.20008)。用于支撑：从 KL 正则 RL 最优性条件导出策略隐含价值、以终止条件锚定并将奖励吸收与策略改进解耦。`[arxiv 论文]`

<a id="ref-scpo"></a>
**[Semantic Consistency Policy Optimization for Reinforcement Learning of LLM Agents]** Peng Xu, Sijia Chen, Junzhuo Li, Xuming Hu，The Hong Kong University of Science and Technology (Guangzhou)，2026. [arXiv:2606.25852](https://arxiv.org/abs/2606.25852)。用于支撑：免价值模型地从同组成功轨迹恢复步骤级信用，1.5B 模型在 ALFWorld 达 $93.7 \pm 4.1\%$、WebShop 达 $74.8 \pm 2.0\%$。`[arxiv 论文]`

<a id="ref-progress-advantage"></a>
**[Neglected Free Lunch from Post-training: Progress Advantage for LLM Agents]** Changdae Oh, Wendi Li, Seongheon Park, Samuel Yeh, Tanwi Mallick, Sharon Li，University of Wisconsin–Madison（Tanwi Mallick 在 Argonne National Laboratory），2026. [arXiv:2606.26080](https://arxiv.org/abs/2606.26080)。用于支撑：直接用训练策略与参考策略的对数概率比充当免标注的步骤级信号，恢复最优优势函数。`[arxiv 论文]`

<a id="ref-bipace"></a>
**[BiPACE: Bisimulation-Guided Policy Optimization with Action Counterfactual Estimation for LLM Agents]** Hanyang Wang, Weijieying Ren, Yuxiang Zhang, Ding Cao, Zhizhao Zeng, Ke Zeng, Tianxiang Zhao，University of Chicago / Stanford University / HKUST (Guangzhou) / USTC / Meituan，2026. [arXiv:2606.25556](https://arxiv.org/abs/2606.25556)。用于支撑：按互模拟（bisimulation）行为相似度对步骤聚类，为每类动作估计专属反事实基线。`[arxiv 论文]`

<a id="ref-glm52"></a>
**[GLM-5.2: Built for Long-Horizon Tasks]** Z.AI，2026. [official blog on Hugging Face](https://huggingface.co/blog/zai-org/glm-52-blog) / [Z.AI blog](https://z.ai/blog/glm-5.2)。用于支撑：长程 RL 训练中 compaction 后同 prompt 下的可训练 sub-trace 数量和长度高度可变，因而从组相对优化转向带显式 critic 的 PPO，估计逐 token 优势并用 token 级损失处理长度不均。`[tech report / official blog]`

<a id="ref-tooluse-collapse"></a>
**[Why Multi-Step Tool-Use Reinforcement Learning Collapses and How Supervisory Signals Fix It]** Yupu Hao, Zhuoran Jin, Huanxuan Liao, Kang Liu, Jun Zhao，中科院自动化所（认知与决策智能重点实验室）+ 中国科学院大学人工智能学院，2026. [arXiv:2606.26027](https://arxiv.org/abs/2606.26027)。本文用作成本轴另一端的对照：多步 tool-use RL 失稳诊断、off-policy 与 hint-based 外部监督稳住训练。`[arxiv 论文]`
