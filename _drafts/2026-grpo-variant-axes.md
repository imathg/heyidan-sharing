# GRPO 变体比较：归一化、裁剪与轨迹信用分配

<!-- domain: agentic-rl -->
<!-- edition_date: 2026-05-29 -->

`[本文归纳]` 2026 年再看 GRPO，一连串新缩写容易让人误以为算法空间变得零散：Dr-GRPO 去掉标准化，DAPO 调整裁剪与采样，BPPO 只更新最短正负前缀，CARL 把工具调用 rollout 按片段（segment）切分。这些变体其实都在回答同一组问题：**更新信号由谁承载、在哪里归一化、与什么参照系比较**。五个设计轴既可以独立组合，又会在小采样组、单样本载体、多步工具片段等边界条件下相互耦合。

> 正文每条 claim 都带 `[论文]` / `[tech report]` / `[个人实验]` / `[本文归纳]` 四档 tag 之一。tag 体系见 [本站约定](../../meta/#claim-tags)。

<figure style="margin: 18px 0 24px;">
<svg viewBox="0 0 760 250" width="100%" role="img" aria-label="GRPO variant axes map" style="border:1px solid #2a3441;border-radius:4px;background:#0a1018;">
  <defs>
    <style>
      .axis{fill:#e6edf3;font:600 16px Charter,Georgia,serif}
      .small{fill:#8b97a4;font:13px Charter,Georgia,serif}
      .tag{fill:#5fd0c8;font:12px JetBrains Mono,monospace}
      .box{fill:#131922;stroke:#3aa89f;stroke-width:1.2}
      .muted{stroke:#2a3441;stroke-width:1}
    </style>
  </defs>
  <line x1="80" y1="126" x2="680" y2="126" class="muted"/>
  <rect x="40" y="36" width="125" height="78" rx="4" class="box"/>
  <text x="58" y="66" class="tag">A1</text><text x="58" y="91" class="axis">normalization</text>
  <rect x="185" y="136" width="125" height="78" rx="4" class="box"/>
  <text x="203" y="166" class="tag">A2</text><text x="203" y="191" class="axis">ratio / clip</text>
  <rect x="330" y="36" width="125" height="78" rx="4" class="box"/>
  <text x="348" y="66" class="tag">A3</text><text x="348" y="91" class="axis">baseline</text>
  <rect x="475" y="136" width="125" height="78" rx="4" class="box"/>
  <text x="493" y="166" class="tag">A4</text><text x="493" y="191" class="axis">carrier / group</text>
  <rect x="620" y="36" width="100" height="78" rx="4" class="box"/>
  <text x="638" y="66" class="tag">A5</text><text x="638" y="91" class="axis">credit</text>
  <text x="48" y="236" class="small">Dr-GRPO / DAPO / CISPO / BPPO / CARL 是五个设计轴上的不同位点。</text>
</svg>
</figure>

## 先把名字归入五个设计轴

`[本文归纳]` 拆解任何一个 GRPO 变体，都可以先问下面五个问题；没有触及这些问题的改动，通常只是具体实现细节。

| 轴 | 问题 | 典型改法 | 代表 |
|---|---|---|---|
| A1 normalization scale | advantage 如何缩放 | 去掉 group std、去掉回复长度归一化 | Dr-GRPO |
| A2 ratio / clip channel | 概率比如何裁剪 | Clip-Higher、CISPO 非对称裁剪 | DAPO / CISPO |
| A3 baseline / value source | advantage 和谁比 | group mean、greedy baseline、segment critic | GRPO / ReMax / CARL |
| A4 update carrier / group key | 哪些样本或 token 承载梯度 | full group、shortest correct/incorrect prefix、state-aligned group | BPPO / GiGPO / Tree-GRPO |
| A5 credit granularity / reward pressure | reward 或 credit 落在哪个粒度 | trajectory、token、segment、overlong shaping | DAPO / CARL |

`[论文]` [DAPO](#ref-yu2025)（ByteDance Seed + AIR Tsinghua + HKU + SIA-Lab，Yu et al. 2025）很适合作为对照入口，因为它在同一套系统消融里逐一改动了多条设计轴：Naive GRPO 在 AIME 2024 上得分为 30，依次叠加 Overlong Filtering、Clip-Higher、Soft Overlong、Token-level loss 与 Dynamic Sampling 后升至 50。这组消融说明，GRPO 更像一条可以按模块替换的更新信号管线。

`[tech report]` [Dr-GRPO pin](#ref-drgrpo) 则指向另一条设计轴：原帖将 Cursor Composer 2 技术报告里的改法概括为去掉组内标准差归一化（group std normalization）与回复长度归一化（response length normalization）。单看这条动态不足以构成完整的论文级结论，但足以说明不少新变体的核心改动其实落在 A1。

<a id="bppo-是边界最清楚的-a4-案例"></a>

## BPPO：保留组内采样，只更新正负样本的短前缀

`[论文]` [BPPO](#ref-zhao2026)（TeleAI + 上海交通大学，Zhao et al. 2026）切入的问题很集中：同一组采样里，是否每条回复都提供同等价值的梯度信号？其梯度相似度分析显示，同为正确或同为错误的回复梯度方向高度重合，真正提供区分信号的是正负样本配对（correct-incorrect pair）。因此 BPPO 只取组内最短的正确回复与最短的错误回复组成紧凑更新单元，且仅在前缀（prefix）上回传梯度。

`[论文]` 这项设计的分析价值在于控制了单一变量。[BPPO](#ref-zhao2026) 明确保留全组采样、奖励计算与组内优势归一化，只改变梯度更新的作用载体。在 MATH 设置下，BPPO 的平均回复长度缩短 50.6%，训练墙钟时间提速 **$6.08\times$**；论文摘要将 30%–50% 的长度降幅归因于聚焦前缀的优化。它单独剥离出来的正是 A4 设计轴：**由谁承载更新信号**。

`[本文归纳]` 这也给出了判定“独立设计轴”的标准：像 BPPO 一样固定其余组件、只移动单一变量，并能观测到对应的机制效应——训练 token 减少、回复变短、训练加速，而准确率仍接近标准 GRPO。如果一项方案同时改动奖励、裁剪、样本过滤和损失聚合，即便最终有效，也很难据此确认哪一部分构成了独立设计轴。

## DAPO / CISPO 解释长 CoT 的 clip 压力

`[论文]` [DAPO](#ref-yu2025) 的 Clip-Higher 直接作用于 A2。标准上界裁剪（upper clip）会限制低概率 token 的单步概率增幅，而长思维链（long CoT）中的探索与转折词初始概率往往偏低。放宽上界裁剪为这类 token 留出了更大的抬升空间；同文的 Dynamic Sampling 则滤除组内全对或全错的 prompt，防止无有效梯度的样本占满批次。

`[论文]` [DAPO](#ref-yu2025) 同时触及了 A5：样本级（sample-level）损失会把长思维链内各位置的梯度按序列长度摊薄，改用 token 级损失则让长序列按实际 token 数贡献权重；Soft Overlong 与 Overlong Filtering 再通过奖励塑形或超长过滤施加长度约束。这些改动直接改变了长推理序列在批次内的梯度分配，并非表层的奖励微调。

`[tech report]` [CISPO 发现过程](#ref-cispo) 来自前 MiniMax 贡献者的经验复盘，虽非同行评审论文，但机制链条很清晰：off-policy 更新下常规的裁剪阈值（$\text{clip} = 0.2$）会压制回复长度增长，而被截断的极少数 token 恰好包含 `wait`、`but`、`let me` 等触发长思维链涌现的关键转折词。因此 CISPO 初版损失对正优势（$A > 0$）采用截断后停止梯度（detach-clip）的重要性采样权重乘以 $\log \pi_\theta$，让小概率探索词仍能持续回传梯度；对负优势（$A < 0$）走标准重要性比率项，既无需额外限制负例抑制幅度，负向梯度也更利于维持策略熵。

`[本文归纳]` DAPO 与 CISPO 共同说明 A2 会直接改变探索 token 的成长路径。在长思维链训练中，比率裁剪、优势归一化与长度聚合方式会共同决定低概率探索词是获得有效放大，还是被提前截断或被长度分母稀释。

## agentic RL 把 group 从 prompt 迁到 state / segment

`[tech report]` [Long-horizon GRPO 综述](#ref-longhorizon) 将多步 agentic GRPO 的核心演进归结为「把哪些样本放进同一个组里比较」。Vanilla GRPO、Search-R1 与 RAGEN-StarPO 仍按同一 prompt 下的完整轨迹分组；GiGPO 改为按 episode 加锚点状态（anchor state）聚合；HGPO 要求历史上下文一致；Tree-GRPO 在树搜索的兄弟分支（sibling branches）间对比；ARPO 与 AEPO 则把采样预算集中到高熵的工具调用分叉点。

`[论文]` [CARL](#ref-kumar2026)（Microsoft AI，Kumar et al. 2026）把这一迁移落到了更明确的片段结构上：整条轨迹共享一个终局奖励时，既分不清成功轨迹里哪次工具调用真正起效，也无法惩罚多余调用。CARL 因此按工具调用的自然边界把 rollout 切成片段（segment），用 critic 估计每个片段对最终正确率的边际增减。在 7B 设置下，Exact Match（EM）从 GRPO 切到 PPO 提升 +4.0，从 PPO 切到 CARL 再提升 +6.7；在无需工具的 Tier2 简单题上，CARL 的工具调用率从 GRPO 的 87.5% 降至 38.6%，同时保持了更高的 EM。

`[本文归纳]` 可见在 agentic 场景下 A4 与 A5 咬合得很紧：分组键一旦从整题迁到局部状态或分支，信用分配粒度也随之从完整轨迹细化到片段。两者仍可分别分析，但边界不像单轮推理中的 BPPO 那样泾渭分明。多步 Agent 任务的自然比较单位是「同一个可决策局面」，而非最初那条 prompt。

<a id="baseline-value-source-是第三条主线"></a>

## 优势基线：与组均值、贪心回答还是 critic 比较

`[tech report]` [ReMax 背后的故事](#ref-remax) 回顾了更早期的基线设计：ReMax 额外做一次贪心解码（greedy decoding）作为 baseline，既让基线只依赖 prompt、避免与随机采样回复耦合而引入梯度偏差，也省去了当时成本高昂的单题多条 rollout 采样。到 GRPO，基线变成同 prompt 采样组内的均值比较；到 CARL，价值来源又变成片段级 critic。

`[本文归纳]` A3 因此值得作为独立轴保留。A1 归一化问的是 advantage 按什么尺度缩放，A3 基线来源问的是 advantage 与什么参照系作差。组均值、贪心回复与片段级 critic 各自带有不同的方差与偏差特性，也决定了局部信用能解释到哪一层。

<a id="退化角-小-group-会让-a1-a3-a4-数值重合"></a>

## 小 group 下，归一化、基线与更新样本会相互影响

`[本文归纳]` 采样组大小（group size）是决定各轴能否分离的结构超参数。GRPO 的「组相对性」建立在同 prompt 多条轨迹的对比之上；一旦有效组变小，A1 归一化、A3 基线与 A4 更新载体会同时退化。极端到 $G = 1$ 时，组均值不再提供相对参照，标准差缩放失去统计意义，全组更新载体也只剩单个样本。

`[论文]` [BPPO](#ref-zhao2026) 之所以能成为干净的单变量案例，正是因为它保留了全组采样下的优势归一化，只把更新载体收窄为最短的正负样本前缀。`[tech report]` [Dr-GRPO pin](#ref-drgrpo) 之所以单独列出，则是因为它直接改动 A1，去掉了组内标准差归一化与回复长度归一化。把两者放在一起就能看清这个退化角：一旦组内对比本身变弱，基线、归一化与更新载体就不再像五轴表里那样彼此独立。

| 边界条件 | A1 | A3 | A4 |
|---|---|---|---|
| 正常 group | advantage 可缩放 | group mean / critic | 多样本、多 token |
| 小 group / 单一 completion | std 不稳或被移除 | group mean 变弱 | carrier 近单样本 |
| agentic segment | 按 state / segment 重定 | critic 更自然 | key 迁到 state / branch / segment |

`[本文归纳]` 这就是各轴在边界条件下的耦合：一项方案若同时调整 group size、去掉标准差缩放并收缩更新载体，表面看是三处改动，实际可能都在应对同一个小样本退化点。

<a id="伪轴的判据-独立性和干净性"></a>

## 区分独立改动与多组件耦合，检查收益是否伴随副作用

`[本文归纳]` 一个改法有效，不代表它引入了独立的优化变量，也不代表它没有副作用。阅读消融结果时，需要分开检查这两件事。

`[本文归纳]` 第一关是**独立性**：改动能否被既有设计轴组合解释。BPPO 满足独立性，因为它固定采样、奖励和组内相对归一化，只移动 A4 更新载体。实验虽然测出了明显的长度缩短，但 BPPO 并没有把长度作为目标变量直接优化，因此长度变化在这里只是 A4 的副产物，不构成新的设计轴。

`[本文归纳]` 第二关是**干净性**：优化代价是否被转嫁到了相邻指标。一项改法可以变量独立，却并不干净——压低目标代理指标的同时，把优化压力挤向了相邻指标。overlong shaping、显式长度惩罚和熵触发机制常常落入这一类。它们在实践中可能有效，但验收时必须同步监控回复长度、准确率、策略熵与工具调用率，确认收益没有靠牺牲相邻行为换取。

`[论文]` [BPPO](#ref-zhao2026) 恰好提供了反方向的参照：完全不加显式长度惩罚，平均长度也能下降 30%–50%。这说明回复长度本身并不自动构成独立设计轴——它既可以是奖励塑形的直接目标，也可以是更新载体收缩后的副产物，还可以是裁剪与归一化改变探索词更新幅度后的间接结果。

`[本文归纳]` 看到一个新的 GRPO 变体名称时，可以先按下面五问填入轴表：若改动只落入单一格子，它就是该轴上的局部改进；若横跨多个格子，先看消融实验能否把各格的贡献拆开；若通过了变量独立性但伴随明显的指标转嫁，就先记为优化压力重分配（pressure routing），暂不认定为独立新轴。

| 新方法读法 | 应问的问题 |
|---|---|
| A1 | advantage 的缩放尺度有没有变，是否改变了 std / 长度 / group-size 敏感性 |
| A2 | probability ratio 的正负梯度通路有没有变，低概率 token 是否更容易上升 |
| A3 | baseline/value 的参照系来自 group、greedy rollout、critic 还是外部 judge |
| A4 | update 到底落在 full group、pair、prefix、state group 还是 branch group |
| A5 | reward/credit 是 trajectory、token、segment，还是通过 shaping 间接施压 |

## 工程读法：论文名和实践配置落在同一张轴表

`[本文归纳]` 论文名适合检索，配置名适合落地；二者宜使用同一套语言。工程上遇到训练症状时，先填轴表，再决定读哪篇论文。

| 症状 | 先查的轴 | 对应读法 |
|---|---|---|
| 长 CoT 不长、探索词起不来 | A2 + A1 | 看 Clip-Higher、CISPO、去 std / length normalization |
| token 开销大、response 变啰嗦 | A4 | 优先看 BPPO 的 prefix carrier，再考虑 length penalty |
| tool call 太多且 easy question 也调用 | A4 + A5 | 看 CARL 的 segment boundary 和 competence critic |
| 方差大、同组 advantage 不稳 | A1 + A3 | 区分 normalization 问题和 baseline/value source 问题 |
| reward shaping 看起来生效但副作用变多 | A5 的干净性 | 查相邻 proxy 是否承接了优化压力 |

`[本文归纳]` 按此阅读，Dr-GRPO / DAPO / CISPO / BPPO / CARL / ReMax 可视为同一组设计轴的不同取值。新论文若只改一个轴，可按该轴吸收；若同时改多个轴，应先要求拆分 ablation；若声称开辟新轴，则应给出独立性和干净性证据。

## 可证伪问题

`[本文归纳]` 本文的归纳可由三类实验证伪。第一，若出现主流 GRPO 变体无法映射到 A1–A5 任一轴，则五轴划分不完备。第二，若 BPPO 改用随机配对或同类配对（全对配对/全错配对）仍能取得同等收益，则 A4 依赖正负样本对比的解释就不成立。第三，若在多步工具任务上 token 级 PPO 完全追平 CARL 的片段级 critic，则 agentic 场景的核心收益来源就要从「按工具边界对齐信用」转向其他机制。

`[本文归纳]` 在这些反例出现前，将 GRPO 变体视为五个 update-signal 设计轴，比按论文名罗列更能直接指导选型：要省 token，先看 A4；要改善长 CoT 探索，先看 A2 和 A1；要做 tool-use agent，先看 A4/A5 的 state 或 segment 边界；要解释方差和 bias，先看 A3。

## Reference

<a id="ref-yu2025"></a>
**[DAPO: An Open-Source LLM Reinforcement Learning System at Scale]** Qiying Yu et al.，ByteDance Seed / Institute for AI Industry Research (AIR), Tsinghua University / The University of Hong Kong / SIA-Lab，2025. [arXiv:2503.14476](https://arxiv.org/abs/2503.14476) / [Project](https://dapo-sia.github.io/)。本文用它定位 GRPO baseline、Clip-Higher、Dynamic Sampling、token-level loss 和 overlong shaping。`[论文]`

<a id="ref-zhao2026"></a>
**[BPPO: Binary Prefix Policy Optimization for Efficient GRPO-Style Reasoning RL with Concise Responses]** Qingfei Zhao, Huan Song, Shuyu Tian, Jiawei Shao, Xuelong Li，TeleAI / Shanghai Jiao Tong University，2026. [arXiv:2605.28028](https://arxiv.org/abs/2605.28028)。本文用它作为 update carrier 轴的 clean case。`[论文]`

<a id="ref-kumar2026"></a>
**[Knowing When to Ask: Segment-Level Credit Assignment for LLM Tool Use]** Abhijit Kumar, Zoey Wu, Mohit Suley，Microsoft AI，2026. [arXiv:2605.27788](https://arxiv.org/abs/2605.27788)。本文用它说明 agentic RL 里 group key 和 credit granularity 如何迁到 segment。`[论文]`

<a id="ref-longhorizon"></a>
**[Long-horizon Agentic RL 中 GRPO / GRPO-like 算法调研]** Curtis，知乎长文，2026. [Zhihu](https://zhuanlan.zhihu.com/p/2040798695432647193)。本文用它整理 agentic GRPO 的 group construction 分类。`[tech report]`

<a id="ref-cispo"></a>
**[CISPO 的发现过程]** 炼熵师（前 MiniMax），知乎长文，2026. [Zhihu](https://zhuanlan.zhihu.com/p/1962307894105048283)。本文用它说明 off-policy clipping 对 long-CoT response length 的压力。`[tech report]`

<a id="ref-drgrpo"></a>
**[Composer 2 技术报告里的 Dr-GRPO 去标准化]** 香港市民董先生（知乎用户），知乎想法，2026. [Zhihu pin](https://www.zhihu.com/pin/2029888667460822187)。本文用它标注 group std normalization 和 response length normalization 这条设计轴。`[tech report]`

<a id="ref-remax"></a>
**[ReMax 背后的故事]** 李子牛，知乎长文，2026. [Zhihu](https://zhuanlan.zhihu.com/p/1963218041199387877)。本文用它说明 greedy decoding baseline 的历史动机。`[tech report]`
