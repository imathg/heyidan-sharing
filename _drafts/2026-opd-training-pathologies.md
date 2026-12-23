# OPD 失效诊断：学生离域、教师偏差与旧轨迹

<!-- domain: agentic-rl -->
<!-- edition_date: 2026-07-19 -->
<!-- revised_date: 2026-11-08 -->
<!-- revision_note: 补入 conversion/broadcast、coupled rollout 与算力对照，把 loss 下降拆成参数响应、rollout 反馈和总成本三层验收。 -->

`[本文归纳]` OPD（on-policy distillation）的损失来自 teacher 与 student 的逐 token 分布差。这个分布差并不天然等于“student 缺少的能力”，loss 下降也不等于训练闭环在变好：teacher 监督要先转化为有效的参数更新，再经由更新后的预测改变下一批 rollout。训练开始前还要先判断 rollout 是否值得随当前 student 持续刷新——持续刷新能让轨迹紧贴 student，但也可能让初始匹配度较低的师生组合越采越偏离 teacher。进入训练后，student 状态覆盖、teacher 差分信号和跨轮反馈传播都可能失灵；即便剩余 loss 仍然很高，可学习信号也可能已经提前衰减。

> `[本文归纳]` 排查 OPD 训练信号，要依次确认五件事：这批 rollout 是否同时贴近 student 与 teacher；teacher 在当前 student 状态上能否给出可靠判别；分布差有没有转成有效的参数更新；参数更新有没有把下一批 rollout 推向更好的状态；teacher 相对 student 的分布差，反映的是能力差距还是 teacher 自身的行为变化。单看 KL 下降无法替代这些诊断。

下文用“稳定域”（目前尚无统一数学指标）代指 teacher 能可靠判别的 student 状态范围——它只覆盖进入 OPD 后的状态诊断，不能解释全部训练失效。基础的采样来源、高概率 token 交集与伪收敛见姊妹篇 [OPD 机制篇](../on-policy-distillation/)。

> 正文每条 claim 都带 `[论文]` / `[tech report]` / `[个人实验]` / `[本文归纳]` 四档 tag 之一。tag 体系见 [本站约定](../../meta/#claim-tags)。

<figure class="diagram">
<svg width="100%" viewBox="0 0 820 650" xmlns="http://www.w3.org/2000/svg" role="img" aria-labelledby="opd-diagram-title opd-diagram-desc" font-family="-apple-system, 'PingFang SC', 'Microsoft YaHei', sans-serif">
<title id="opd-diagram-title">OPD 监督可靠性的状态与信号诊断</title><desc id="opd-diagram-desc">完成 rollout source 与 feedback loop 预检后，上层展示生成、模型与时间三条 student 状态离域路径；下层展示 teacher 行为偏移、context 内化、置信度校准与参数几何等稳定域无法解释的问题。</desc>
<defs><linearGradient id="panelGrad" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stop-color="#131922"/><stop offset="100%" stop-color="#1a2230"/></linearGradient><linearGradient id="nodeGrad" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stop-color="#131922"/><stop offset="100%" stop-color="#1a2230"/></linearGradient><linearGradient id="pseudoGrad" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stop-color="#10151d"/><stop offset="100%" stop-color="#151b25"/></linearGradient><marker id="arrowMuted" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto"><path d="M0,0 L7,3.5 L0,7 Z" fill="#2a3441"/></marker><marker id="arrowCyan" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto"><path d="M0,0 L7,3.5 L0,7 Z" fill="#5fd0c8"/></marker></defs>
<rect width="820" height="650" fill="#0d1117"/>
<text x="410" y="36" text-anchor="middle" fill="#e6edf3" font-size="24" font-weight="650">OPD 监督可靠性的状态与信号诊断</text>
<text x="410" y="58" text-anchor="middle" fill="#8b97a4" font-size="13">先查 conversion / broadcast，再查 state 与 teacher 差分</text>
<rect x="60" y="80" width="210" height="85" rx="12" fill="url(#nodeGrad)" stroke="#2a3441"/>
<text x="78" y="108" fill="#e6edf3" font-size="14" font-weight="600">沿生成轴</text><text x="78" y="130" fill="#8b97a4" font-size="12.5">prefix 变长 → teacher 分布趋平</text><rect x="78" y="140" width="35" height="16" rx="8" fill="#202b37"/><text x="95.5" y="152" text-anchor="middle" fill="#8b97a4" font-size="11.5">SFD</text>
<rect x="305" y="80" width="210" height="85" rx="12" fill="url(#nodeGrad)" stroke="#2a3441"/>
<text x="323" y="108" fill="#e6edf3" font-size="14" font-weight="600">沿模型轴</text><text x="323" y="130" fill="#8b97a4" font-size="12.5">分布差过大 → 梯度不可靠</text><rect x="323" y="140" width="84" height="16" rx="8" fill="#202b37"/><text x="365" y="152" text-anchor="middle" fill="#8b97a4" font-size="11.5">TrOPD · TRB</text>
<rect x="550" y="80" width="210" height="85" rx="12" fill="url(#nodeGrad)" stroke="#2a3441"/>
<text x="568" y="108" fill="#e6edf3" font-size="14" font-weight="600">沿时间轴</text><text x="568" y="130" fill="#8b97a4" font-size="12.5">rollout 变旧 → 信号过期</text><rect x="568" y="140" width="65" height="16" rx="8" fill="#202b37"/><text x="600.5" y="152" text-anchor="middle" fill="#8b97a4" font-size="11.5">AsyncOPD</text>
<path d="M165 195 L165 165" fill="none" stroke="#2a3441" stroke-width="1.05" marker-end="url(#arrowMuted)"/><text x="178" y="184" fill="#8b97a4" font-size="11.5">离域</text>
<path d="M410 195 L410 165" fill="none" stroke="#2a3441" stroke-width="1.05" marker-end="url(#arrowMuted)"/><text x="423" y="184" fill="#8b97a4" font-size="11.5">离域</text>
<path d="M440 195 L440 181 L655 181 L655 165" fill="none" stroke="#2a3441" stroke-width="1.05" marker-end="url(#arrowMuted)"/><text x="584" y="176" fill="#8b97a4" font-size="11.5">离域</text>
<rect x="60" y="195" width="380" height="135" rx="18" fill="url(#panelGrad)" stroke="#2a3441"/>
<text x="84" y="228" fill="#e6edf3" font-size="14" font-weight="650">稳定域</text><text x="84" y="258" fill="#8b97a4" font-size="12.5">token 级监督可靠</text><text x="84" y="282" fill="#8b97a4" font-size="12.5">有效梯度集中在 student/teacher 高概率交集</text>
<rect x="500" y="195" width="260" height="175" rx="18" fill="url(#panelGrad)" stroke="#2a3441"/>
<text x="522" y="220" fill="#e6edf3" font-size="14" font-weight="650">修复：四类信号调控</text>
<rect x="520" y="231" width="220" height="24" rx="10" fill="url(#nodeGrad)" stroke="#2a3441"/><text x="532" y="248" fill="#e6edf3" font-size="12.5">限域 / 补覆盖 · trust / coupled</text>
<rect x="520" y="265" width="220" height="24" rx="10" fill="url(#nodeGrad)" stroke="#2a3441"/><text x="532" y="282" fill="#e6edf3" font-size="12.5">重加权 · drift / overlap gate</text>
<rect x="520" y="299" width="220" height="24" rx="10" fill="url(#nodeGrad)" stroke="#2a3441"/><text x="532" y="316" fill="#e6edf3" font-size="12.5">信号替换 · 重算 / delta / 对消</text>
<rect x="520" y="333" width="220" height="24" rx="10" fill="url(#nodeGrad)" stroke="#2a3441"/><text x="532" y="350" fill="#e6edf3" font-size="12.5">目标几何 · direction / distance</text>
<path d="M500 282 L440 282" fill="none" stroke="#5fd0c8" stroke-width="1.5" stroke-dasharray="7 5" marker-end="url(#arrowCyan)"/><text x="470" y="270" text-anchor="middle" fill="#5fd0c8" font-size="11.5">回归域内</text>
<path d="M250 330 L250 385" fill="none" stroke="#2a3441" stroke-width="1.05" marker-end="url(#arrowMuted)"/><text x="263" y="362" fill="#8b97a4" font-size="11.5">离域后的表现</text>
<rect x="60" y="385" width="700" height="60" rx="12" fill="url(#panelGrad)" stroke="#2a3441"/>
<text x="84" y="421" fill="#e6edf3" font-size="14" font-weight="650">行为签名</text>
<rect x="180" y="398" width="160" height="34" rx="10" fill="url(#nodeGrad)" stroke="#2a3441"/><text x="260" y="420" text-anchor="middle" fill="#e6edf3" font-size="12.5">长度捷径 · reward 上升</text>
<rect x="352" y="398" width="185" height="34" rx="10" fill="url(#nodeGrad)" stroke="#2a3441"/><text x="444.5" y="420" text-anchor="middle" fill="#e6edf3" font-size="12.5">后缀重复 · rollout 变长</text>
<rect x="549" y="398" width="185" height="34" rx="10" fill="url(#nodeGrad)" stroke="#2a3441"/><text x="641.5" y="420" text-anchor="middle" fill="#e6edf3" font-size="12.5">伪收敛 · KL 降</text>
<path d="M150 445 L150 505" fill="none" stroke="#8b97a4" stroke-width="1.05" stroke-dasharray="1 7" stroke-linecap="round" opacity="0.58"/><path d="M325 445 L325 505" fill="none" stroke="#8b97a4" stroke-width="1.05" stroke-dasharray="1 7" stroke-linecap="round" opacity="0.58"/><path d="M500 445 L500 505" fill="none" stroke="#8b97a4" stroke-width="1.05" stroke-dasharray="1 7" stroke-linecap="round" opacity="0.58"/><path d="M675 445 L675 505" fill="none" stroke="#8b97a4" stroke-width="1.05" stroke-dasharray="1 7" stroke-linecap="round" opacity="0.58"/>
<g opacity="0.82"><rect x="60" y="505" width="165" height="92" rx="12" fill="url(#pseudoGrad)" stroke="#2a3441"/><text x="75" y="532" fill="#e6edf3" font-size="13" font-weight="600">teacher / style 偏移</text><text x="75" y="554" fill="#8b97a4" font-size="11.5">正确性与表达、长度</text><text x="75" y="572" fill="#8b97a4" font-size="11.5">置信度混在同一差分</text></g>
<g opacity="0.78"><rect x="235" y="505" width="165" height="92" rx="12" fill="url(#pseudoGrad)" stroke="#2a3441"/><text x="250" y="532" fill="#e6edf3" font-size="13" font-weight="600">context 内化</text><text x="250" y="554" fill="#8b97a4" font-size="11.5">context 重现时</text><text x="250" y="572" fill="#8b97a4" font-size="11.5">性能反而下降</text></g>
<g opacity="0.78"><rect x="410" y="505" width="165" height="92" rx="12" fill="url(#pseudoGrad)" stroke="#2a3441"/><text x="425" y="532" fill="#e6edf3" font-size="13" font-weight="600">置信度校准</text><text x="425" y="554" fill="#8b97a4" font-size="11.5">生成前后可靠性</text><text x="425" y="572" fill="#8b97a4" font-size="11.5">随位置变化</text></g>
<g opacity="0.78"><rect x="585" y="505" width="175" height="92" rx="12" fill="url(#pseudoGrad)" stroke="#2a3441"/><text x="600" y="532" fill="#e6edf3" font-size="13" font-weight="600">参数空间视角</text><text x="600" y="554" fill="#8b97a4" font-size="11.5">off-principal update</text><text x="600" y="572" fill="#8b97a4" font-size="11.5">与低维子空间锁定</text></g>
</svg>
</figure>

## 先决定 rollout 是否要持续刷新

`[论文]` [Semi-OPD](#ref-semiopd2026) 把 rollout 固定为初始 student 在训练前一次性生成的缓存，优化时仍用当前 student 重算 log-prob 与逐 token advantage。论文在 17 组师生模型上对比了它与标准 OPD：Semi-OPD 在 **14 组**上表现更好，准确率最高提升 **+13.6%**，训练最高提速 **$11.4\times$**；相对收益与训练前 top-64 输出 token 重叠度呈负相关（Pearson $r = -0.73$）。

`[本文归纳]` 这并不是说“旧 rollout 总比新 rollout 好”，而是把 on-policy 匹配度拆成了两侧：标准 OPD 让轨迹紧贴当前 student，但在初始重叠度较低的师生组合里，随训练演化的 rollout 可能反而离 teacher 越来越远；固定初始 student 的缓存轨迹牺牲了一部分策略同步度，换来了与 teacher 的分布兼容。训练前应先在目标 prompt 上测量初始重叠度，把“持续刷新 rollout”与“固定初始缓存”设为同预算基线对照，而不是默认开启持续刷新、失败后才去调学习率或裁剪阈值。论文主结果来自 DAPO-Math 和推理评测集，不能据此直接给 agent 或其他领域设定通用的重叠度阈值。

## 把 feedback loop 拆成 conversion 与 broadcast

`[论文]` [Learning Dynamics of OPD](#ref-hong2026) 将 on-policy 训练闭环拆成两个阶段：**conversion** 指师生分布差能否转化为有效的参数更新；**broadcast** 指这些更新如何跨前缀改变预测，进而重塑下一批 rollout 分布。这一拆分解释了两种看似矛盾的失败：一种是师生分布差仍大，student 参数却几乎没有响应；另一种是局部与 teacher 的一致度提高了，却同时抬高了失败续写（continuation）的概率，使后续 rollout 落入监督更不可靠的区域。

`[本文归纳]` 因此，诊断不能只盯一条 loss 曲线。查 conversion 至少要同时看梯度或参数变化量、局部师生一致度与留出集任务效果；查 broadcast 则要看更新后新采样续写的成功率、状态覆盖和长度分布。论文还观察到，离线蒸馏即便尚未让留出集准确率立即上升，也能为后续 OPD 改善初始条件；这说明“没有即时涨点”不等于 conversion 没发生，但是否值得切入 on-policy 阶段，仍需靠新采样 rollout 的实际表现验证。该结论来自论文的语言模型实验，不能直接当作通用 warmup 配方。

## 先查 student 是否离开 teacher 的有效区域

`[本文归纳]` student 状态失稳可以按离开稳定域的方式分成四条路径，它们共同回答一个前置问题——teacher 在当前状态上能否给出可靠信号：

| 失真路径 | 触发条件 | 机制 | 代表论文 |
|---|---|---|---|
| 沿生成轴 | prefix 变长 | teacher next-token 分布趋平，纠偏项衰减 | SFD（中科院软件所 + 小红书） |
| 沿模型轴 | teacher-student 分布差大 | reverse-KL 估计器给出不可靠梯度 | TrOPD（三星北京研究院） |
| 沿时间轴 | rollout 变旧（异步训练） | reverse-KL 信号基于过期的 student 分布计算 | AsyncOPD（FuriosaAI） |
| 覆盖盲区 | student 从未访问 teacher 可达 state | teacher 没有机会在这些 state 上提供监督 | CoRD |

`[论文]` [SFD 论文](#ref-liu2026)（中科院软件所 + 小红书，Liu et al. 2026）将沿生成轴的失真命名为 Supervision Fidelity Decay：student 自生成的前缀越长，teacher 对下一个 token 的分布置信度越低、判别力越弱，reverse-KL 中依赖 teacher 的纠偏信号随之衰减，student 的漂移便沿推理链逐步累积。这解释了为什么生成越长失真越重。为此，作者改用下一步的 teacher 置信度评估 top-$K$ 候选 token，按组归一化后作为奖励；该方案在 39k token 的 AIME-26 上取得 **+4.92** 的最大增益，六个数学与代码 benchmark 平均提升 +2.57。

`[论文]` [TrOPD](#ref-xing2026)（三星北京研究院，Xing et al. 2026）刻画了沿模型轴的失真：teacher 与 student 分布差距过大时，在 student 采样 token 上用 teacher 监督算出的策略梯度会失真，直至优化失败。对应的做法是只在 teacher 监督可靠的区域运行 OPD，区域外改用梯度裁剪、掩码或 forward-KL。`[个人实验]` 工程侧也有一致经验：[@nrehiew_](#ref-nrehiew2026) 在 X 推文中指出 teacher 应选同族模型，否则分布距离过大。`[论文]` [TRB](#ref-plyusov2026)（T-Tech，Plyusov et al. 2026）处理的是同一路径在训练初期的特例：student 起点弱、rollout 质量差，导致 teacher 监督集中在低质量前缀上。做法是在 warmup 阶段以 student 为中心划定 KL 信赖域，从中选取最接近 teacher 的行为策略来生成 rollout，待 KL 预算退火到零后再回到纯 on-policy 采样。

`[论文]` 沿时间轴的失真来自异步训练系统：rollout 生成与 learner 更新解耦后，训练数据来自过期的 student 分布。[AsyncOPD](#ref-kang2026)（FuriosaAI，Kang et al. 2026）的系统结论是 KL 方向决定脆弱性：teacher 加权的 forward KL 对陈旧轨迹稳健，student 加权的 reverse KL 对陈旧轨迹脆弱。直接照搬异步 RL 的稳定化手段收效有限；更有效的做法是在 learner 更新时用当前 student 重算 reverse-KL 信号。配合多样本 Monte Carlo 估计压低方差后，异步管线吞吐提升 **1.6 到 3.8 倍**，精度与同步训练相当。

`[论文]` [Prompt Breadth and Rollout Refresh Interact](#ref-hu2026) 把“数据更广”与“状态刷新”放进同一个 $3 \times 3$ 对照实验：固定 14,080 条轨迹与 110 步优化器更新，只改变 prompt 数量和生成回复所用的策略快照。冻结初始策略的回复时，扩大 prompt 覆盖面反而让平均准确率从 21.16% 降到 19.05%；每次更新都刷新回复时，扩大覆盖面则让准确率从 23.61% 升到 25.57%。两者的交互效应达 **4.07 个点**（95% 配对区间 $[2.00, 6.28]$）。可见 prompt 多样性不能脱离 rollout 刷新频率单独解释；覆盖更多题目，不等于 student 实际访问了更多当前策略下的新状态。

`[论文]` [CoRD](#ref-chen2026) 处理的是另一类覆盖缺口：纯 student 自采样很少经过“teacher 能到达、student 尚未访问”的状态。它保留 on-policy 损失，只借投机解码中的最大耦合（maximal coupling）把训练状态分布向 teacher 侧平移——在两分布重叠的概率区间内保留 student token，超出部分才改从被 student 低估的目标分布区间采样替换。论文在六个 Qwen3 / Qwen3.5 base student 和五个数学 benchmark 上，以相同步数和数据量相对标准 OPD 取得 pass@1 **+0.9 到 +2.0**、pass@8 **+1.2 到 +3.4** 的提升；在 4B 模型的固定 teacher 可达状态对照实验中，CoRD 训 16 步缩小的差距，标准 OPD 训到 80 步仍未追上。这组结果说明仅靠 student 自采样确实存在状态盲区，但并不意味着应当用 teacher 轨迹整体替代 student rollout。

`[论文]` [O2PD](#ref-zu2026) 进一步把可靠性拆到单条 rollout 内部：teacher 面对 student 生成的上文时本就处于 off-policy 状态，序列前后位置的引导可靠性并不一致。该方案只在每条 rollout 的前 **20%** token 上施加对齐，并用 overlap gate 平衡词表支撑集重叠与分布散度。20% 只是该实验的设定，不是跨模型通用阈值；它的诊断价值在于，不能只给整条轨迹算一个平均 teacher 置信度或重叠度，就默认序列每个位置都同样可学。

## 再查 teacher 差分是否就是要学的能力

即便 student 没有离域，师生分布差也不一定能原样照搬学习。`[论文]` [OPSD 原论文](#ref-opsd2026) 的设置正好提供了基线：student 与 teacher 从同一模型初始化，student 只看问题并生成轨迹、持续更新；teacher 额外读取已验证的参考答案，参数固定在初始策略，对同一 student 前缀给出全词表分布。两者并非训练中始终共享参数的同一个模型，而是同一起点、不同输入条件、随后参数分离的两种策略。

`[论文]` 原论文的消融实验已经表明 teacher 差分并非纯粹的能力信号：少数风格词（style token）上的巨大散度会盖过数学推理 token 的信号，因此需要逐位置裁剪（pointwise clipping）；在其 Qwen3-1.7B AIME25 消融中，forward KL 优于 reverse KL 与 JSD；Qwen3-4B 对照中，全词表蒸馏优于采样 token 蒸馏，而把 rollout 从 1,024 延长到 4,096 token 并无稳定收益。固定 teacher、裁剪异常位置和覆盖全词表都能稳定或增强信号，但仍不能证明裁剪后剩下的差分全都对应目标能力。

`[论文]` [On Repulsive and Attractive Teachers](#ref-baumann2026) 用吸引（attractive）与排斥（repulsive）两类自蒸馏拆开了特权 teacher 的作用：靠近给定正确答案的 teacher 时，模型输出变短、置信度升高，探索随之减少；远离特权 teacher 时，输出变长，可能切入潜在思考模式（latent thinking mode），但训练最终失稳。将“靠近正确答案条件下的 teacher”与“远离错误答案条件下的 teacher”结合后，两类特权提示共有的行为偏移在论文设置下大体抵消，留下的 token 信号更接近真正的正确性差异。

`[论文]` [Cal-OPD](#ref-he2026) 通过正负特权干预估计 teacher 自身的偏移区间（deviation region），只保留超出该区间的师生分布差。在数学推理实验中，保留下来的信号约占原分布差的 **52%–65%**，在论文测试的模型规模上仍优于标准 OPD 及对比变体。这一比例本身不是通用配方；更关键的结论是，必须把特权信息引起的 teacher 自身似然偏移与真实的师生能力差分开估计。

`[本文归纳]` 这会直接改变故障归因。看到输出变短、置信度升高或思考模式消失时，不能只在 student 侧排查长度捷径（length exploitation），还要检查这些变化是否本来就存在于带特权信息的 teacher 中。前者靠限制状态范围、调整 rollout 刷新或损失重加权来修；后者则需要抵消或校准 teacher 侧的固有偏移。

## 行为签名：训练曲线与真实能力脱钩

`[本文归纳]` student 状态离域、teacher 自身行为偏移与可学习信号耗尽，都会让训练曲线与真实能力脱钩。排查时至少要区分六种表现：

| 签名 | 表象 | 实际发生的事 | 检测量 |
|---|---|---|---|
| 长度捷径 | reward 上升 | student 用截断或冗余填充套取聚合目标的奖励 | 长度分布 vs 任务正确率 |
| 后缀重复 | rollout 变长 | 恢复预算花在低信息量的重复后缀上 | teacher 确认的重复后缀占比 |
| 伪收敛 | KL 下降 | 高概率 token 交集不动，能力无迁移 | top-$K$ overlap（见[机制篇](../on-policy-distillation/)） |
| 信号耗尽 | loss 高位停滞 | gradient-based learning-signal proxy 提前衰减 | loss 剩余量、signal proxy、gap recovery |
| style-token 主导 | loss 被少量位置支配 | privileged teacher 的表达差异压过数学 token 信号 | token 类型切片的 divergence 与 clipping 前后收益 |
| teacher 行为偏移 | 响应更短、更自信，或反向变长 | privileged intervention 改了生成行为，不只补充正确性 | 正负 intervention 的共享变化与对消后信号 |

`[论文]` [Vanishing Learning Signals](#ref-vanish2026) 展示了“信号耗尽”的训练曲线：在代码与数学实验中，使用更大尺寸 teacher 时 loss 很早就停止下降，200 步更新后平均最终 loss 降幅仅为 **25.1%**，而同尺寸 self-RL teacher 对照组达 **96.2%**；前者只追回 **13.0%–47.5%** 的师生性能差距。基于梯度的学习信号代理指标在剩余 loss 仍很高时就已提前衰减。论文同时观察到 student 参数相对变化仅 **0.025%–0.098%**、各层线性 CKA 均高于 **0.98**，据此提出表征适应受限可能参与了信号坍缩，但明确指出尚未证明因果关系；实验采用的固定学习率、top-16 reverse-KL 与理想化小学习率分析也限制了结论外推。

`[论文]` 长度捷径由 [Demystifying OPD](#ref-ruiwang2026)（港中文 + 腾讯 AI Lab，Rui Wang et al. 2026）系统刻画。论文先界定 OPD 的角色：它是探索催化剂（exploration catalyst），靠密集的 token 级引导把 student 引向正确推理路径，并不扩展能力上限；prompt 多样性比单题采样数更重要。在这一前提下，两类常见病理有了统一解释：师生失配（Student-Teacher Mismatch）指引导信号与任务正确性错位（即沿模型轴失真的行为表现）；长度套取（Length Exploitation）指聚合 token 目标诱发的长度捷径，student 转去拟合退化的长度模式而非有效推理策略。作者的核心判断不再围绕 teacher 规模：**决定 OPD 成败的是调控后的信号质量，而非 teacher 大小**。

`[论文]` 后缀重复来自模型压缩后的恢复场景。[ShortOPD](#ref-zhang2026)（字节跳动 + 中科院软件所，Zhang et al. 2026）观察到，结构化剪枝后模型的贪心 pass@1 几乎归零，但多次采样下的 pass@k 仍显著回升，说明剪枝只是压低了有效生成路径的概率，并未将其从分布中抹除，靠重复采样仍能找回。该可恢复区间的主要失效模式是后缀重复，长 rollout 会把早期的恢复预算耗在低信息量的重复后缀上。修复做法是检测经 teacher 确认的重复后缀，把重复开始前的有效前缀作为实际可用长度，按由短到长（short-to-long）的日程分配采样预算：最终将得分提升至剪枝后未恢复基线的约 **9 倍**，仅用四分之一训练时间（8.5 小时 vs 35.9 小时）就达到了固定 8192-token 方案相当的性能。

<a id="修复方案收敛为三类信号调控"></a>

## 修复方法：调 state、权重、监督量与目标几何

`[本文归纳]` 选定持续刷新 rollout 的路径后，2026 年各篇工作提出的修复动作可按调控对象归为四类：在哪里训练（限域与补覆盖）、给各位置多大权重（重加权）、用什么量做监督（信号替换或重算），以及目标分布往哪里推、推多远（目标几何）。工程实践中这些手段常组合使用，并非彼此独立。

| 类别 | 做法 | 代表方案 |
|---|---|---|
| 限域与补覆盖 | 只在可靠区域训练，或补足 student-only rollout 漏掉的 state | TrOPD 信赖域、TRB warmup、CoRD coupled rollout、O2PD reliable prefix |
| 重加权 | 按可靠性缩放各位置的损失 | OPSD pointwise clipping、按块漂移门控（blockwise drift gating）、优势裁剪（advantage clipping）、对数压缩（log-scale compression） |
| 信号替换或重算 | 换一个更可靠的监督量 | learner 时重算（AsyncOPD）、delta signal（OPD²）、contrastive / calibrated teacher discrepancy |
| 目标几何 | 分开控制更新方向与目标距离 | D2-OPD 的 per-prefix hard KL 与自适应方向 |

`[论文]` 重加权类里有一个完全取自 student 自身漂移的控制信号。[Blockwise Policy-Drift Gating](#ref-zheng2026)（独立研究者 Zheng & Jiang 2026）在 rollout 复用场景下，统计行为 student 与当前 student 在采样路径上的 log-prob 偏移（按 64-token 块聚合、停止梯度并做均值归一化），以此重加权各位置损失；在不改 teacher 目标也不改采样策略的前提下，四个数学 benchmark 的平均 pass@8 从 0.4978 升至 **0.5160**。控制信号完全来自 student 一侧，说明即便不查 teacher 分布，也能靠 student 自身的策略漂移识别离域位置。

`[论文]` 信号替换类的代表方案之一是 [OPD²](#ref-heo2026)（NAVER AI Lab，Heo et al. 2026）：不再直接拟合 teacher 的输出分布，改用 teacher 与其推理微调前 base model 之间的分布差（delta signal）。这一信号只保留推理后训练带来的分布变化，剔除了 teacher 固有分布中与推理能力无关的成分，在数学、科学、代码 benchmark 上稳定优于常规 OPD。

`[论文]` [D2-OPD](#ref-fangd2opd2026) 说明“目标往哪个方向推”和“推多远”也不应绑在同一个旋钮上。以往的外推式（extrapolative）OPD 会让 teacher 偏移的幅度同时决定目标距离；D2-OPD 改用逐前缀的硬性 KL 上界单独约束步长，再结合 teacher 后训练偏移与初始师生差距确定更新方向，最后用 forward KL 优化。论文在三类数学推理设置中均优于对比基线，最高提升 **+9.45** 个点。这一结果验证了方向与距离解耦的价值，但实验仅覆盖外推式 OPD，不能直接把硬性 KL 目标当作标准 OPD 的默认修复。

横向比较不同修复方案时，控制变量本身也可能制造假结论。`[论文]` [A Shared Learning Rate Is Not a Neutral Control](#ref-zhu2026) 在 GSM8K（Qwen2.5-1.5B student / 7B teacher，LoRA）的八档学习率扫描中发现：全量监督（dense supervision）仅波动 1.8 个点，而选择性监督（selective arms）波动达 5.4–17.7 个点；切换到相邻学习率就能翻转部分 token 筛选器的显著性判断。这一学习率敏感性并未在 MATH-500 的 LoRA 设置中复现，论文也并非论证“选择性监督无效”，而是指出对比时不能让所有筛选器共用单一学习率只比一列结果，更稳妥的做法是报告“方法 × 学习率”矩阵。

`[论文]` 工程实现层面的碎片化也侧面反映出 OPD 可调环节众多：[EasyOPD](#ref-sun2026)（中科大 + 腾讯，Sun et al. 2026）指出现有 OPD 实现「在监督形式、tokenizer 兼容性、teacher 访问方式、监督粒度上差异巨大，难以复现和扩展」，作者据此基于 verl 构建了统一框架。

## 稳定域之外：内化与校准仍是独立问题

`[本文归纳]` 除了 teacher 自身的行为偏移，还有两类问题也无法靠约束 student 状态解决，根源在于蒸馏目标的使用方式。

`[论文]` 第一类涉及 context 内化。OPD 可以把训练期才提供的 system prompt 或任务提示（privileged context）内化进 student 参数，使推理时不再依赖这些提示。[When Context Returns](#ref-xunwang2026)（清华 IIIS，Xun Wang et al. 2026）报告了一个反直觉现象：在许多设置下，推理时重新把原 context 提供给内化后的 student，性能反而下降，连原本不给 context 也能答对的样本都会受损。作者提出将上下文可移除性（context removability）作为稳健内化的必要条件，即原 context 再次出现时 student 行为仍保持稳定。对应的修复是加入一致性正则——以无 context 时的输出为固定参照，用 forward KL 惩罚带 context 时的输出偏离——在 12 种配置中的 **11 种**里缓解了这一退化；表征分析也显示，成功内化后 student 的隐藏状态几乎不再受 context 是否在场影响。

`[论文]` 第二类涉及置信度校准。[三阶段校准分析](#ref-shuhaoli2026)（宁波东方理工 + 港理工，Shuhao Li et al. 2026）对比了 SFT、RL、OPD 三种后训练方法对置信度的改造：OPD 在推理开始前（pre-reasoning）给出的置信度最利于后续决策，但在生成后段可能出现反向校准（置信度越高，答案反而越容易错）。在较紧的 token 预算下，只在可靠的相对位置区间读取置信度（PosConf），可将 OPD 早停策略的收益提升至 **4.3 个点**。因此，拿 OPD student 的置信度做早停或投票聚合时，必须把 token 的相对位置一并纳入条件。

## 参数空间视角：OPD 有自己的更新几何

`[论文]` [几何分析](#ref-shen2026)（HKUST，Shen et al. 2026）从参数空间为稳定域图景补充了一个视角：OPD 涉及的权重更新少于 SFT，更能避开主方向，受到的优化约束也弱于 RLVR（reinforcement learning with verifiable rewards）；累计更新会迅速进入一个低维窄通道（子空间锁定，subspace locking）。将训练约束在早期形成的子空间内，能够保住 OPD 性能，却不能保持 SFT 性能。稀疏化更新 token、将 rollout 偏向 off-policy 都不改变这种秩的演化（rank dynamics），混入 RLVR 目标才会改变。结论是 OPD 在参数空间里有独立的更新几何，与 SFT 和 RLVR 都不同。原文尚未建立这组诊断与行为层病理之间的因果联系，这仍是一个开放问题。

## 把学习效率与端到端算力账分开

`[论文]` [Unpacking the Compute Efficiency of Strong-to-Weak OPD against GRPO](#ref-liucompute2026) 直接按训练 FLOPs 对齐比较留出集准确率。在给定同等外部后训练 teacher 的设置下，标准 reverse-KL OPD 的单位算力准确率收益通常不如 GRPO，且经常伴随回复长度膨胀。可见逐 token 的密集监督并不天然带来算力优势。

一旦改变 teacher 来源与使用目的，算力账也会随之改变。若用 student 自身的 GRPO checkpoint 当 teacher，在数学任务上只需约 **1/50** 的蒸馏 FLOPs 就能恢复该 checkpoint 的准确率；但训练这个 checkpoint 的 GRPO 成本已经发生，在单一领域内再蒸馏一遍只会增加总开销。跨域多专家合并（consolidation）才是真正省算力的场景：两域和四域合并中，蒸馏阶段分别只占专家训练 FLOPs 的 **5.2%** 与 **8.0%**，两域完整管线的总 FLOPs 较联合 GRPO 减少 **42.0%**。`[本文归纳]` 因此，验收算力效率时必须写清统计口径是蒸馏单阶段、专家训练还是完整多域管线；不能拿蒸馏单阶段的低开销去证明端到端训练更便宜。

## 边界与未决问题

`[本文归纳]` 落地诊断时还需留意三道边界。其一，稳定域目前没有统一可测指标：teacher 置信度、初始重叠度、KL 信赖域、轨迹陈旧度与策略漂移门控只是不同侧面的代理量；OPSD 的风格词散度、teacher 自身偏移、conversion / broadcast 分离以及信号提前耗尽也说明，单一的状态距离指标不可能覆盖全部失效。其二，采样策略与修复旋钮不能默认正交：prompt 宽度与 rollout 刷新已测出受控交互，token 筛选器也会与学习率耦合；Semi-OPD、CoRD 与 O2PD 的结论均来自特定推理实验，尚不能给出跨场景通用的采样来源或可靠前缀比例。其三，各篇的量化收益来自不同基座、benchmark、teacher 来源与训练预算，横向只能对比机制方向；评估成本时必须分开统计蒸馏单阶段与完整管线总 FLOPs，不能把单篇涨点直接排成方法优劣榜。

## Reference

<a id="ref-opsd2026"></a>
**[Self-Distilled Reasoner: On-Policy Self-Distillation for Large Language Models]** Siyan Zhao, Zhihui Xie, Mengchen Liu, Jing Huang, Guan Pang, Feiyu Chen, Aditya Grover，2026. [arXiv:2601.18734v3](https://arxiv.org/abs/2601.18734)。用于支撑：同起点双条件策略、固定初始 teacher、student rollout 上的全词表监督，以及 KL 方向、pointwise clipping、监督粒度与 rollout 长度的稳定化证据。结果限于论文的 OpenThoughts、Qwen3 Instruct 与 LoRA 设置。`[arxiv 论文]`

<a id="ref-liu2026"></a>
**[Your Teacher Can't Help You Here: Combating Supervision Fidelity Decay in On-Policy Distillation]** Yanjiang Liu, Jie Lou, Xinyan Guan, Yuqiu Ji, Hongyu Lin, Ben He, Xianpei Han, Le Sun, Xing Yu, Yaojie Lu，中国科学院软件研究所中文信息处理实验室 + 中国科学院大学 + 小红书，2026. [arXiv:2605.30833](https://arxiv.org/abs/2605.30833)。用于支撑：SFD 命名与长生成增益数据。`[arxiv 论文]`

<a id="ref-plyusov2026"></a>
**[Trust-Region Behavior Blending for On-Policy Distillation]** Daniil Plyusov, Alexey Gorbatovski, Alexey Malakhov, Nikita Balagansky, Boris Shaposhnikov, Daria Korotyshova, Daniil Gavrilov，T-Tech，2026. [arXiv:2605.31159](https://arxiv.org/abs/2605.31159)。用于支撑：早期弱 rollout 的病理与信赖域 warmup 方案。`[arxiv 论文]`

<a id="ref-xing2026"></a>
**[Trust Region On-Policy Distillation]** Xingrun Xing, Haoqing Wang, Boyan Gao, Ziheng Li, Yehui Tang，三星北京研究院 + 牛津大学 + 北京大学，2026. [arXiv:2606.01249](https://arxiv.org/abs/2606.01249)。用于支撑：分布差失稳机制与可靠域限定方案。`[arxiv 论文]`

<a id="ref-shen2026"></a>
**[On the Geometry of On-Policy Distillation]** Zhennan Shen, Yanshu Li, Qingyu Yin, Chak Tou Leong, Zhilin Wang, Yanxu Chen, Rongduo Han, Sunbowen Lee, Yi R. Fung，香港科技大学等，2026. [arXiv:2606.07082](https://arxiv.org/abs/2606.07082)。用于支撑：偏离主方向的区域（off-principal regime）与子空间锁定（subspace locking）的诊断。`[arxiv 论文]`

<a id="ref-zheng2026"></a>
**[Blockwise Policy-Drift Gating for On-Policy Distillation]** Liwen Zheng, Haiyun Jiang，独立研究者，2026. [arXiv:2606.24084](https://arxiv.org/abs/2606.24084)。用于支撑：student 侧 drift 门控与 pass@8 数据。`[arxiv 论文 / 独立研究者]`

<a id="ref-kang2026"></a>
**[AsyncOPD: How Stale Can On-Policy Distillation Be?]** Wonjun Kang, Kevin Galim, Seunghyuk Oh, Minjun Kang, Sanghyun Park, Donghoon Kim, Minjae Lee, Minseo Kim, Rishabh Tiwari, Yuchen Zeng, Hyung Il Koo, Kangwook Lee，FuriosaAI + Ajou University + UC Berkeley + Microsoft Research + KRAFTON，2026. [arXiv:2606.24143](https://arxiv.org/abs/2606.24143)。用于支撑：KL 方向脆弱性结论与 learner 更新时重算方案。`[arxiv 论文]`

<a id="ref-xunwang2026"></a>
**[When Context Returns: Toward Robust Internalization in On-Policy Distillation]** Xun Wang, Ruishuo Chen, Zhuoran Li, Yu Chen, Longbo Huang，清华大学交叉信息研究院，2026. [arXiv:2606.11627](https://arxiv.org/abs/2606.11627)。用于支撑：context-induced degradation 现象与一致性正则结果。`[arxiv 论文]`

<a id="ref-ruiwang2026"></a>
**[Demystifying On-Policy Distillation: Roles, Pathologies, and Regulations]** Rui Wang, Hongru Wang, Yi Chen, Boyang Xue, Tianqing Fang, Wenhao Yu, Kam-Fai Wong，香港中文大学 + 腾讯 AI Lab，2026. [arXiv:2607.13399](https://arxiv.org/abs/2607.13399)。用于支撑：探索催化剂定位、两个病理现象的命名与信号调控方案。`[arxiv 论文]`

<a id="ref-shuhaoli2026"></a>
**[Post-Training Shifts Confidence: A Three-Stage Analysis of How SFT, RL, and OPD Shape Pre-, Intra-, and Post-CoT Calibration]** Shuhao Li, Guodong Du, Anhao Zhao, Wanyu Lin, Tianyu Yuan, Xiaoyu Shen，宁波东方理工大学 + 香港理工大学，2026. [arXiv:2607.13753](https://arxiv.org/abs/2607.13753)。用于支撑：OPD 置信度位置依赖结论与 PosConf 数据。`[arxiv 论文]`

<a id="ref-heo2026"></a>
**[On-Policy Delta Distillation]** Byeongho Heo, Jaehui Hwang, Sangdoo Yun, Dongyoon Han，NAVER AI Lab，2026. [arXiv:2607.15161](https://arxiv.org/abs/2607.15161)。用于支撑：作为信号替换类代表的 delta signal 设计。`[arxiv 论文]`

<a id="ref-sun2026"></a>
**[EasyOPD: An Easy-to-use On-Policy Distillation Framework for Large Language Models]** Jie Sun, Mao Zheng, Mingyang Song, Qiyong Zhong, Gengsheng Li, Zhepei Hong, Chang Wu, Pengfei Liu, Junfeng Fang, Xiang Wang，中国科学技术大学 + 腾讯 LLM 部门 + 上海创智学院 + 新加坡国立大学，2026. [arXiv:2607.11012](https://arxiv.org/abs/2607.11012)。用于支撑：OPD 实现碎片化。`[arxiv 论文]`

<a id="ref-zhang2026"></a>
**[ShortOPD: Recovering Pruned LLMs with Short-to-Long On-Policy Distillation]** Qingyu Zhang, Qianhao Yuan, Hongyu Lin, Yaojie Lu, Xianpei Han, Le Sun, Xiang Li, Ming Xu, Jiarui Li, Xiuying Zhao，字节跳动 + 中国科学院软件研究所 + 中国科学院大学，2026. [arXiv:2607.13124](https://arxiv.org/abs/2607.13124)。用于支撑：后缀重复这一失效签名与恢复效率数据。`[arxiv 论文]`

<a id="ref-nrehiew2026"></a>
**[@nrehiew_ 关于 OPD teacher 选择的 X 推文]** [原推](https://x.com/nrehiew_/status/2072318210788245649)，2026-07。观点：teacher 应选同族模型，否则分布距离过大。`[个人实验 / X 推文]`

<a id="ref-baumann2026"></a>
**[On Repulsive and Attractive Teachers: Separating Correctness from Behavior in Self-Distillation]** Anton Baumann, Akmal Ashirmatov, Leo Schmidt-Traub, Frederike Lübeck, Jonas Hübotter, Thomas Kleine Buening, Andreas Krause，2026. [arXiv:2609.21561](https://arxiv.org/abs/2609.21561)。用于支撑：privileged teacher 的正确性与行为偏移会混在同一蒸馏差分中。`[arxiv 论文]`

<a id="ref-he2026"></a>
**[Calibrating Teacher--Student Discrepancy for On-Policy Distillation]** Qiangqiang He, Jin Li, MingCai Chen，2026. [arXiv:2609.21619](https://arxiv.org/abs/2609.21619)。用于支撑：teacher self-deviation region、52%–65% 信号保留与校准结果。`[arxiv 论文]`

<a id="ref-zhu2026"></a>
**[A Shared Learning Rate Is Not a Neutral Control in Selective On-Policy Distillation]** Chencheng Zhu，2026. [arXiv:2609.22109](https://arxiv.org/abs/2609.22109)。用于支撑：selector-rate entanglement 与 arm × rate 对照要求。`[arxiv 论文 / 单作者预印本]`

<a id="ref-hu2026"></a>
**[Prompt Breadth and Rollout Refresh Interact in On-Policy Distillation]** Lingxiang Hu, Tianle Xia, Ming Xu, Yiding Sun, Linfang Shang，2026. [arXiv:2609.25048](https://arxiv.org/abs/2609.25048)。用于支撑：固定轨迹与更新预算下 prompt breadth × rollout refresh 的 3×3 交互。`[arxiv 论文]`

<a id="ref-semiopd2026"></a>
**[When Do We Need On-Policy Distillation? Distilling on Offline Student Rollouts Is Often Better]** Siyan Zhao, Yonggan Fu, Jindong Jiang, Shih-Yang Liu, Song Bian, Byung-Kwan Lee, Sharath Turuvekere Sreenivas, Wenliang Dai, Hanrong Ye, Aditya Grover, Pavlo Molchanov，2026. [arXiv:2610.11291v1](https://arxiv.org/abs/2610.11291)。用于支撑：17 个 teacher–student pair 的 OPD / Semi-OPD 对照、initial top-64 overlap 与双重 on-policyness 解释。主结果限于论文的 DAPO-Math 和 reasoning benchmark 设置。`[arxiv 论文]`

<a id="ref-vanish2026"></a>
**[Why On-Policy Distillation Sometimes Fails: Vanishing Learning Signals]** Lei Zhao, Qichao Zhao, Bowen Zuo, Qishi Zhan，2026. [arXiv:2610.11247v1](https://arxiv.org/abs/2610.11247)。用于支撑：code / math run 中的 early loss plateau、learning-signal proxy、gap recovery 与参数/表示变化诊断。limited adaptation 是待验证假设，不是已证明原因。`[arxiv 论文]`

<a id="ref-hong2026"></a>
**[Learning Dynamics of On-Policy Distillation]** Guan Zhe Hong, Sumeet Ramesh Motwani, Liang Chen, Yangchen Pan, Junchi Yu, Jialin Yu, Philip Torr, Yi Ren，2026. [arXiv:2611.08016v1](https://arxiv.org/abs/2611.08016)。用于支撑：conversion / broadcast 两阶段、局部 teacher agreement 与后续 rollout 退化可以分离，以及 offline preparation 的作用边界。`[arxiv 论文]`

<a id="ref-chen2026"></a>
**[CoRD: Coupled Rollouts Fill the Blind Spot of On-Policy Distillation]** Guhan Chen et al.，2026. [arXiv:2611.07959v1](https://arxiv.org/abs/2611.07959)。用于支撑：student-only state coverage 盲区、maximal coupling 设计与等步数等数据对照。结果限于论文的 Qwen3 / Qwen3.5 数学推理设置。`[arxiv 论文]`

<a id="ref-zu2026"></a>
**[O2PD: Overlap-Gated On-Policy Distillation on Reliable Prefix]** Shuaishuai Zu, Jihao Zhao, Pengfei Li, Guanghuan Fang, Ben Feng, Yuhan Liu, Biao Qin, Baochuan Yang，2026. [arXiv:2611.07731v1](https://arxiv.org/abs/2611.07731)。用于支撑：rollout 内位置可靠性、top-k support 缺口与 overlap gate；20% prefix 是论文设置，不是通用阈值。`[arxiv 论文]`

<a id="ref-fangd2opd2026"></a>
**[D2-OPD: Separating Direction and Distance in Extrapolative On-Policy Distillation]** Bowen Fang, Dingmin Wang, Hengzhi Pei，2026. [arXiv:2611.07241v1](https://arxiv.org/abs/2611.07241)。用于支撑：extrapolative OPD 的方向/距离解耦、per-prefix hard KL 与数学推理对照。`[arxiv 论文]`

<a id="ref-liucompute2026"></a>
**[Unpacking the Compute Efficiency of Strong-to-Weak OPD against GRPO]** Zeyu Leo Liu et al.，2026. [arXiv:2611.08453v1](https://arxiv.org/abs/2611.08453)。用于支撑：external teacher 下的 OPD / GRPO accuracy-per-FLOP 对照、self-checkpoint distillation 与 multi-teacher consolidation 的分层算力账。`[arxiv 论文]`
