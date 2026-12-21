# OPD 与多专家合并的三个机制修正：轨迹多遍复用、局部目标解耦与跨深度融合
<!-- domain: agentic-rl -->
<!-- edition_date: 2026-12-20 -->

常规在线蒸馏（OPD）与多教师在线蒸馏（MOPD）管线通常默认三项设定：采样侧沿用可验证奖励强化学习（RLVR）的单遍调度，每批 student rollout 经 teacher 打分并执行一次梯度更新后即丢弃；目标侧在每个前缀直接最小化逐 token reverse-KL（或按绝对对数概率差 $|\log q_t - \log p_t|$ 全局筛选位置），特权蒸馏中也把参考答案诱导的全部差异压进同一 token 级损失；多专家合并侧从共享 SFT 模型起步，仅在末层输出分布上拟合各领域 RL 专家。

`[本文归纳]` 2026 年 12 月的一批受控实验从梯度几何、采样分布尾界与层间表征分化三个角度修正了上述设定。在采样侧，OPD 的跨 batch 梯度余弦在训练初期高达 **0.98**，配合重要性比率裁剪可在同一批轨迹上迭代 $2\text{--}8$ 遍；在目标侧，on-policy 采样使正向修正受 $e^{-a}$ 指数尾界约束，全局按幅度截断会系统性偏向负向抑制，而语义类内残差、$Q_2$（高学生熵、低师生 KL）分叉点与步级真值信念增益各自需要从逐 token 模仿损失中拆出；在合并侧，跨尺寸大教师会因脱离学生统计流形而停滞在低重叠区，同构专家上更高效的路径是先做离线权重合并热启，再叠加带正例负优势折半与停止符解耦的代理目标，或直接对齐分化峰值所在的中间层预测分布。

本文与既有三篇 OPD 文章正交：[《OPD 与 OPSD：学生采样、特权信息与抗遗忘边界》](../on-policy-distillation/) 讨论基础采样来源、特权风格差与已会题退化；[《OPD 失效诊断：学生离域、教师偏差与旧轨迹》](../opd-training-pathologies/) 处理生成/模型/时间轴离域与 conversion–broadcast 诊断；[《用 OPD 给领域后训练模型继续叠加能力》](../capability-merge-distillation/) 比较增量续叠起点。文中 `[论文]`、`[本文归纳]` 标签定义见 [本站约定](../../meta/#claim-tags)。

<figure>
<svg viewBox="0 0 960 390" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="OPD 与 MOPD 在采样复用、局部目标解耦与多专家跨深度合并三层的机制修正图">
<rect x="0" y="0" width="960" height="390" rx="12" fill="#0f141c" stroke="#263140" stroke-width="1.5"/>
<text x="32" y="34" font-family="-apple-system,'PingFang SC','Microsoft YaHei',sans-serif" font-size="16" font-weight="700" fill="#e6edf3">OPD / MOPD 三层默认假设的机制修正</text>
<text x="32" y="54" font-family="-apple-system,'PingFang SC','Microsoft YaHei',sans-serif" font-size="12" fill="#8b97a4">分别作用于轨迹缓冲区复用（Stage A）、前缀监督信号分解（Stage B）与多 RL 专家参数/深度整合（Stage C）</text>
<rect x="28" y="74" width="284" height="292" rx="10" fill="#151d28" stroke="#2d3b4e" stroke-width="1.2"/>
<text x="44" y="99" font-family="-apple-system,'PingFang SC',sans-serif" font-size="13.5" font-weight="700" fill="#7ed4ff">A. 轨迹复用与前瞻回放</text>
<text x="44" y="118" font-family="-apple-system,'PingFang SC',sans-serif" font-size="11" fill="#8b97a4">解除 1 batch : 1 step 单遍丢弃约束</text>
<rect x="44" y="132" width="252" height="104" rx="8" fill="#1a2432" stroke="#36485e" stroke-width="1"/>
<text x="56" y="153" font-family="-apple-system,'PingFang SC',sans-serif" font-size="12.5" font-weight="700" fill="#e6edf3">Encore · 锚定多遍重算</text>
<text x="56" y="172" font-family="-apple-system,'PingFang SC',sans-serif" font-size="11" fill="#b8c4d0">跨批梯度余弦 0.98（RLVR 无此性质）</text>
<text x="56" y="190" font-family="-apple-system,'PingFang SC',sans-serif" font-size="11" fill="#b8c4d0">每遍重算 log q<tspan dy="2.5" font-size="8.5">t</tspan><tspan dy="-2.5"> − log π</tspan><tspan dy="2.5" font-size="8.5">θ</tspan><tspan dy="-2.5"> 与比率 π</tspan><tspan dy="2.5" font-size="8.5">θ</tspan><tspan dy="-2.5"> / π</tspan><tspan dy="2.5" font-size="8.5">φ</tspan></text>
<text x="56" y="208" font-family="-apple-system,'PingFang SC',sans-serif" font-size="11" fill="#b8c4d0">PPO 比率裁剪防过冲，2–8 遍提速 4.4×</text>
<text x="56" y="225" font-family="-apple-system,'PingFang SC',sans-serif" font-size="10.5" fill="#7d8b99">同法用于 GRPO 会丢失 ≥50% 增益</text>
<rect x="44" y="248" width="252" height="102" rx="8" fill="#1a2432" stroke="#36485e" stroke-width="1"/>
<text x="56" y="269" font-family="-apple-system,'PingFang SC',sans-serif" font-size="12.5" font-weight="700" fill="#e6edf3">OPHD / MOPHD · 同轮前瞻回放</text>
<text x="56" y="288" font-family="-apple-system,'PingFang SC',sans-serif" font-size="11" fill="#b8c4d0">免预训教师、学生零独立 rollout</text>
<text x="56" y="306" font-family="-apple-system,'PingFang SC',sans-serif" font-size="11" fill="#b8c4d0">重要性加权回放 GRPO 教师历史 batch</text>
<text x="56" y="324" font-family="-apple-system,'PingFang SC',sans-serif" font-size="11" fill="#b8c4d0">窗口末冻结前瞻教师打 token 优势</text>
<text x="56" y="341" font-family="-apple-system,'PingFang SC',sans-serif" font-size="10.5" fill="#7d8b99">1.15–1.24× GRPO 耗时（标准 MOPD 1.99×）</text>
<path d="M 312 220 L 334 220" fill="none" stroke="#5fd0c8" stroke-width="1.8"/>
<polygon points="334,216 342,220 334,224" fill="#5fd0c8"/>
<rect x="342" y="74" width="284" height="292" rx="10" fill="#151d28" stroke="#2d3b4e" stroke-width="1.2"/>
<text x="358" y="99" font-family="-apple-system,'PingFang SC',sans-serif" font-size="13.5" font-weight="700" fill="#5fd0c8">B. 局部监督目标解耦</text>
<text x="358" y="118" font-family="-apple-system,'PingFang SC',sans-serif" font-size="11" fill="#8b97a4">拆开符号、语义类、能力边界与步级信念</text>
<rect x="358" y="132" width="252" height="52" rx="7" fill="#1a2432" stroke="#36485e" stroke-width="1"/>
<text x="370" y="151" font-family="-apple-system,'PingFang SC',sans-serif" font-size="12" font-weight="700" fill="#e6edf3">DSD · 正负符号分层各留 40%</text>
<text x="370" y="170" font-family="-apple-system,'PingFang SC',sans-serif" font-size="10.8" fill="#b8c4d0">修正 Pr(A<tspan dy="2.5" font-size="8.5">t</tspan><tspan dy="-2.5"> ≥ a) ≤ e</tspan><tspan dy="-3.5" font-size="8.5">−a</tspan><tspan dy="3.5"> 导致的负向偏置</tspan></text>
<rect x="358" y="191" width="252" height="52" rx="7" fill="#1a2432" stroke="#36485e" stroke-width="1"/>
<text x="370" y="210" font-family="-apple-system,'PingFang SC',sans-serif" font-size="12" font-weight="700" fill="#e6edf3">SCS-OPD · 类间主更新 + 残差试探门</text>
<text x="370" y="229" font-family="-apple-system,'PingFang SC',sans-serif" font-size="10.8" fill="#b8c4d0">降低后验 L<tspan dy="2.5" font-size="8.5">cat</tspan><tspan dy="-2.5"> 才纳用 L</tspan><tspan dy="2.5" font-size="8.5">intra</tspan><tspan dy="-2.5">（+15.5% 耗时）</tspan></text>
<rect x="358" y="250" width="252" height="52" rx="7" fill="#1a2432" stroke="#36485e" stroke-width="1"/>
<text x="370" y="269" font-family="-apple-system,'PingFang SC',sans-serif" font-size="12" font-weight="700" fill="#e6edf3">SCOUT-OPD · Q<tspan dy="2.5" font-size="9">2</tspan><tspan dy="-2.5"> 分叉点续写校准</tspan></text>
<text x="370" y="288" font-family="-apple-system,'PingFang SC',sans-serif" font-size="10.8" fill="#b8c4d0">探 0.004% Q<tspan dy="2.5" font-size="8.5">2</tspan><tspan dy="-2.5"> 分叉点，Pass@8 +2.95–4.66%</tspan></text>
<rect x="358" y="309" width="252" height="45" rx="7" fill="#1a2432" stroke="#36485e" stroke-width="1"/>
<text x="370" y="327" font-family="-apple-system,'PingFang SC',sans-serif" font-size="12" font-weight="700" fill="#e6edf3">DIGE · token 模仿 + 步级信念折现</text>
<text x="370" y="344" font-family="-apple-system,'PingFang SC',sans-serif" font-size="10.8" fill="#b8c4d0">分离特权答案信念增益，抑制推理期答案捷径</text>
<path d="M 626 220 L 648 220" fill="none" stroke="#5fd0c8" stroke-width="1.8"/>
<polygon points="648,216 656,220 648,224" fill="#5fd0c8"/>
<rect x="656" y="74" width="276" height="292" rx="10" fill="#151d28" stroke="#2d3b4e" stroke-width="1.2"/>
<text x="672" y="99" font-family="-apple-system,'PingFang SC',sans-serif" font-size="13.5" font-weight="700" fill="#f2b866">C. 多 RL 专家合并（MOPD）</text>
<text x="672" y="118" font-family="-apple-system,'PingFang SC',sans-serif" font-size="11" fill="#8b97a4">流形约束、合并热启与中间层对齐</text>
<rect x="672" y="132" width="244" height="66" rx="8" fill="#1a2432" stroke="#36485e" stroke-width="1"/>
<text x="684" y="152" font-family="-apple-system,'PingFang SC',sans-serif" font-size="12" font-weight="700" fill="#e6edf3">流形可达性与同构按域路由</text>
<text x="684" y="170" font-family="-apple-system,'PingFang SC',sans-serif" font-size="10.8" fill="#b8c4d0">跨尺寸教师卡在 ~0.75 overlap；同构</text>
<text x="684" y="186" font-family="-apple-system,'PingFang SC',sans-serif" font-size="10.8" fill="#b8c4d0">ER-OPD 保熵分叉 + 按强项路由达 0.9759</text>
<rect x="672" y="206" width="244" height="72" rx="8" fill="#1a2432" stroke="#36485e" stroke-width="1"/>
<text x="684" y="226" font-family="-apple-system,'PingFang SC',sans-serif" font-size="12" font-weight="700" fill="#e6edf3">Merge-Guided MOPD · 先合再蒸</text>
<text x="684" y="244" font-family="-apple-system,'PingFang SC',sans-serif" font-size="10.8" fill="#b8c4d0">权重合并热启 25 步超 SFT 全程；加</text>
<text x="684" y="260" font-family="-apple-system,'PingFang SC',sans-serif" font-size="10.8" fill="#b8c4d0">ρ<tspan dy="2.5" font-size="8.5">d</tspan><tspan dy="-2.5">(z</tspan><tspan dy="2.5" font-size="8.5">M</tspan><tspan dy="-2.5">−z</tspan><tspan dy="2.5" font-size="8.5">B</tspan><tspan dy="-2.5">)、停止解耦与正例负优势折半</tspan></text>
<rect x="672" y="286" width="244" height="68" rx="8" fill="#1a2432" stroke="#36485e" stroke-width="1"/>
<text x="684" y="306" font-family="-apple-system,'PingFang SC',sans-serif" font-size="12" font-weight="700" fill="#e6edf3">Depth-MOPD · 动态中间层融合</text>
<text x="684" y="324" font-family="-apple-system,'PingFang SC',sans-serif" font-size="10.8" fill="#b8c4d0">中间层 KL 达末层 2.3–9.1×；原生词表头</text>
<text x="684" y="340" font-family="-apple-system,'PingFang SC',sans-serif" font-size="10.8" fill="#b8c4d0">选高损层融合，较末层 MOPD +8.2–14.5 pp</text>
</svg>
<figcaption>图 1：OPD 与 MOPD 在轨迹复用、前缀目标解耦与多专家合并三个层面的机制修正及对应算子。</figcaption>
</figure>

## 跨批梯度余弦决定轨迹复用上限：OPD 不必沿用单遍采样

在 OPD 中，自回归生成与 teacher 前向打分占据主要墙钟耗时；但若直接在固定 rollout batch 上无约束重复执行标准 OPD 更新，当前策略 $\pi_\theta$ 会迅速偏离采样策略 $\pi_\phi$，引起生成长度震荡与准确率退化。

`[论文]` [Encore](#ref-encore)（UC Irvine、EPFL、UCLA、UCSD，Fei et al. 2026）将轨迹可复用性拆为两项测量：旧 batch 上的多遍更新方向是否仍与新采样 batch 共线，以及如何约束策略偏移。作者在同一检查点对 256 个 prompt 各采样 8 条响应，随机对半切分 35 次并在完全相同的轨迹上对比两种目标的跨半区梯度余弦：OPD 逐 token 密集奖励在训练起点的**跨批梯度余弦高达 0.98**，且全程显著高于使用组相对终局奖励的 GRPO。这意味着在 OPD 中对旧 batch 执行受控多遍更新，推进方向与重新采样高度重合。

`Encore` 在第 1 遍更新时缓存冻结的目标分布 $q_t$ 与采样策略对数概率 $\log \pi_\phi(y_t \mid c_t)$；在随后的第 $2\dots K$ 遍中，将当前 student $\pi_\theta$ 重新作用于缓存序列，**同步重算逐 token 动态奖励与相对采样器的重要性比率**：

$$A_t(\theta) = \log q_t(y_t \mid c_t) - \log \pi_\theta(y_t \mid c_t), \qquad r_t(\theta) = \frac{\pi_\theta(y_t \mid c_t)}{\pi_\phi(y_t \mid c_t)}$$

并对 $r_t(\theta)$ 施加 PPO 比率裁剪。在 14,116 条 DAPO 数学题、`Qwen3-1.7B`（base 与 non-thinking）向 `Qwen3-4B-Instruct-2507` 蒸馏及 `OPSD` 自蒸馏共 15 组运行（覆盖 `OPD`、`G-OPD`、`Semi-OPD`，$K \in \{2, 4, 8\}$）中，单遍训练较初态提升 16–29 个点，`Encore` 与单遍训练的平均分差为 **+0.2 个点**（区间 $[-1.5, +2.2]$，$2 / 4 / 8$ 遍均值分别为 $+0.2 / -0.1 / +0.6$），训练最高提速 **4.4×**。反之，把完全相同的锚定多遍复用套到无 teacher 的 GRPO 上（终局标量奖励无法随 $\pi_\theta$ 重算，且缺乏跨批梯度共线性），会直接损失单遍训练一半以上的增益。该实验建立在 1.7B 数学推理设置下，8 遍复用在 base student 上有 1 组出现 $-1.5 \pm 0.7$ 的回撤，工程上 $K \in [2, 4]$ 是更稳健的区间。

若进一步省去“先单独训完 RL teacher、再让 student 采第二套 rollout”的双阶段采样成本，`[论文]` [Off-Policy Hindsight Distillation（OPHD）](#ref-ophd)（Microsoft Research，Harne et al. 2026）给出了单轮 GRPO 内的闭环方案：online teacher 正常跑 GRPO，student **完全不生成独立 rollout**，而是按序回放 teacher 刚采集的轨迹批次并以重要性加权修正分布差；每到固定窗口末尾，将已见过这批数据的 teacher 冻结为**前瞻教师（look-ahead teacher）**，在相同前缀下为回放 token 计算裁剪且归一化的密集优势（可单独蒸馏，也可在不翻转符号的前提下塑形可验证终局奖励）。在 `Qwen3-8B`（thinking 模式，覆盖指令遵循、多轮检索问答与 `τ²-bench`）上，单教师 `OPHD` 将混合域与单域 `τ²-bench` 多轮工具调用分别提升 **+8.5 个点**（$1.19\times$ GRPO 步耗时）和 **+5.5 个点**（$1.24\times$ 耗时）；多域扩展 `MOPHD` 平均准确率超 GRPO +3.2 个点、超标准 `MOPD` +2.0 个点，总训练耗时仅为 GRPO 的 **1.15×**（标准 `MOPD` 为 $1.99\times$；代价是窗口更新期显存需同时驻留在线 teacher 与 student，且目前仅在单 8B 模型单 seed 二元可验证任务上验证）。

`[本文归纳]` 两项工作共同明确了 OPD 的采样复用条件：一是密集分布差赋予极高的跨批梯度共线性，二是缓存位置上的目标奖励本身随 $\pi_\theta$ 动态重算；配合 $\pi_\theta / \pi_\phi$ 信任域裁剪即可将采样频率与梯度步数解耦。

## 逐 token 监督的四项局部偏差：符号尾界、类内残差、能力分叉与信号粒度

记前缀为 $h_t$、当前 student 与目标分布分别为 $p_t(\cdot \mid h_t)$ 与 $q_t(\cdot \mid h_t)$。标准 OPD 对各位置无差别优化散度损失，近期四项工作证明逐 token 对数概率差 $A_t = \log \frac{q_t(y_t \mid h_t)}{p_t(y_t \mid h_t)}$ 内部耦合了四种性质迥异的梯度分量。

### 1. 全局按幅度选 token 的负向抑制偏置

为过滤低信噪比位置，常见做法是在轨迹内按绝对修正幅度 $|A_t|$ 全局排序并保留前 $\rho$ 比例的 token。`[论文]` [Direction-Stratified Distillation（DSD）](#ref-dsd)（复旦大学、百度，Xiong et al. 2026）证明，这种全局排序在 on-policy 采样 $y_t \sim p_t(\cdot \mid h_t)$ 下存在严格的正负尾界非对称：

- **正向修正（$A_t > 0$）受指数尾界约束**：因 $q_t(y_t \mid h_t) \le 1$，必有 $0 < A_t \le -\log p_t(y_t \mid h_t)$；在全词表满支撑 $p_t(v \mid h_t) > 0$ 下，由 Markov 不等式直接导出：

$$\mathbb{E}_{y_t \sim p_t}\!\left[e^{A_t} \;\middle|\; h_t\right] = \sum_{v \in \mathcal{V}} p_t(v \mid h_t)\frac{q_t(v \mid h_t)}{p_t(v \mid h_t)} = 1 \;\implies\; \Pr_{y_t \sim p_t}\!\left(A_t \ge a \;\middle|\; h_t\right) \le e^{-a} \quad (a > 0)$$

在学生自采样轨迹上，观测到大尺寸正向修正的概率随幅度呈指数衰减。
- **负向抑制（$A_t < 0$）无对称上界**：只要学生对某个 teacher 极少赋权的位置（$q_t(y_t \mid h_t) \ll p_t(y_t \mid h_t)$）给出了不可忽略的采样概率 $|A_t|$ 即可任意放大而不降低该 token 被采到的概率。

因此，按 $|A_t|$ 全局截断会系统性超额选入 $A_t < 0$ 的负向梯度。`DSD` 改为在每条 rollout 内先按 $\operatorname{sign}(A_t)$ 拆为正、负两区，再在各自分区内独立按幅度保留前 $\rho$ 比例的 token。梯度投影分析表明 **$\rho = 40\%$** 是拐点：保留的 40% token 几乎捕获了与全量更新对齐的全部梯度投影且梯度信噪比相当（继续提高保留率会因次要位置稀释主更新方向而使评测均分回落）。在 4 组数学与代码蒸馏实验（`JustRL-1.5B` $\to$ `R1-Distill-1.5B`、`Qwen3-14B` $\to$ `Qwen3-4B-Base` 于 `DAPO-Math-17K`；`Qwen3-14B` 及 `Qwen3-Coder-30B-A3B` $\to$ `Qwen3-4B-Base` 于 `Eurus-2`）中，`DSD`（40%）一致超越全量 OPD（相对增益 **1.81%–5.96%**）与全局 top-40% 截断。

### 2. 语义类内残差冲突与 $Q_2$（高熵、低 KL）分叉点失配

同一位置上的分布差还受词面同义残差与师生容量落差干扰：

- **类间质量与类内词形残差的梯度偏转**：`[论文]` [SCS-OPD](#ref-scsopd)（华为、清华、人大，Liu et al. 2026）将词表聚为语义类别，把损失拆为对类内重排不敏感的类间损失 $\mathcal{L}_{\mathrm{cat}}$ 与去梯度的类内条件残差 $\mathcal{L}_{\mathrm{intra}}$。机制探针显示，缩小 $\mathcal{L}_{\mathrm{intra}}$ 可在不改变当前前缀类别总质量的前提下偏转梯度、反而抬高更新后的 $\mathcal{L}_{\mathrm{cat}}$。作者对每个辅助块从完全相同的模型参数与优化器状态做双试探更新（仅 $\mathcal{L}_{\mathrm{cat}}$ vs $\mathcal{L}_{\mathrm{cat}} + \mathcal{L}_{\mathrm{intra}}$），仅当后者降低后验 $\mathcal{L}_{\mathrm{cat}}$ 时才纳用残差，在 `Qwen3-4B-RL-Math` $\to$ `Qwen3-1.7B`（3 seeds）四项数学榜上较 RKL-OPD 提升 **+0.4 至 +2.8 pp**（15/16 组聚类对比优于无条件保留残差；代价是依赖词面聚类近似且增加 **15.5%** 训练耗时）。
- **$Q_2$ 象限的教师 top-1 续写失配**：`[论文]` [SCOUT-OPD](#ref-scoutopd)（字节跳动、中山大学、清华大学，Dai et al. 2026）按学生熵与师生 KL 四象限切分前缀，定位出大容量差下最隐蔽的 **$Q_2$ 象限（高 student 熵 + 低师生 KL）**——此处局部散度梯度弱，但路径处于高不确定分叉点，teacher 首选词往往超出小模型收束能力（案例中 teacher 首选词 `"evenly"` 引导的 student 续写成功率仅 $1/4$，次优词 `"seated"` 达 $3/4$）。`SCOUT-OPD` 仅在 batch 全局筛出的极少数 $Q_2$ 前缀（**约占全部 token 的 0.004%**）上用 student 续写结果探测候选词，在成功率置信区间与局部风险界约束下，通过精确保质量的稀疏 reverse-KL 差分向高成功候选倾斜目标。在 `Qwen3-8B` $\to$ `Qwen3-{0.6B, 1.7B, 4B}` 六项数学基准上，Macro-6 `Pass@8` 较标准 OPD 分别提升 **+2.95%、+4.20% 和 +4.66%**，训练开销比三类结局校准 OPD 基线低 **2.0–7.6×**，并推广至 `InternVL3.5-8B` $\to$ `2B` 视觉几何推理（需训练期具备可判定续写正误的验证信号）。

### 3. 特权蒸馏中 token 级模仿与步级信念增益的粒度解耦

在向外部 teacher 注入真值答案的非对称特权 OPD 中，若所有分布差都在 token 粒度优化，面向答案的信用会集中在少数孤立 token 上，既低估推理步内的铺垫词，又诱发推理期的**特权信息捷径**（未经推导直接跳出与答案强相关的结论）。`[论文]` [DIGE](#ref-dige)（哈工大、鹏城实验室、清华大学，Mu et al. 2026）在第一阶段将监督拆为两路：在 **token 级**优化常规分布模仿，在**推理步（step）级**度量该步对 teacher 真值答案后验信念的提升量，并通过**折现未来信息回报（discounted future-information returns）**将后续信念增益回传给前序步骤；第二阶段撤掉 teacher 接续无教师 RLVR。在 `Qwen3-4B`（non-thinking）四基准消融中，均分从标准 OPD 的 46.00、`OPCD` 的 48.24，依次升至无未来折现 `DIGE` 的 49.01 与完整 `DIGE` 的 **49.92**；两阶段合计在 9 项基准上将 4B 与 8B 非思考模型分别提升 **+24.33 和 +21.77 pp** 并压低较 `OPCD` 的捷径触发率（在部分 8B 域外任务上 `G-OPD` / `EOPD` 仍占优，且依赖单轮精确真值答案）。

## 多专家合并蒸馏（MOPD）：流形可达性、权重合并热启与中间层监督

并行训练多个领域 RL 专家再经 MOPD 合回单一学生时，“从共享 SFT 起点仅在末层输出拟合更强或混合分布”存在三处结构损耗。

### 1. 学生统计流形边界：跨尺寸失配与保熵同构路由

`[论文]` [Not All Teachers Are Reachable](#ref-manifold-opd)（中兴通讯，Jing et al. 2026）从学生架构所能表征的输出分布集合（统计流形）切入，在 AIME 2025/2026 与 HMMT 2025/2026 四项竞赛数学集上给出了定量对照（`Qwen3-1.7B` 初态均分 7.89%）：

| 教师模型 | 教师四榜均分 | 蒸馏后 1.7B 均分 | 末态 top-16 overlap / KL |
|---|---|---|---|
| Qwen3-1.7B-RL（同构） | 29.96% | **29.81%** | **0.9816** / **0.0016** |
| Qwen3-4B-RL（跨尺寸） | 49.71% | **30.41%** | ~0.75 / 0.2907 |
| Qwen3-8B-RL（跨尺寸） | 57.17% | **33.47%** | ~0.75 / 0.1665 |

同构 `1.7B-RL` 教师按构造位于学生流形内，学生几乎无损回收全部能力；而 `4B-RL` 虽高出近 20 个点，其输出分布脱离 `1.7B` 流形，overlap 停滞在 0.75 附近，最终仅比同构蒸馏高 0.60 个点。构造 pre-RL（$\pi_S$）与同构 RL（$\pi_S^*$）的对数线性几何混合：

$$\pi_\lambda(v \mid h_t) = \operatorname{softmax}\!\Big((1 - \lambda)\log \pi_S(v \mid h_t) + \lambda \log \pi_S^*(v \mid h_t)\Big), \quad \lambda \in [0.8, 1.2]$$

可使目标始终贴近学生流形（1.7B/4B/8B 上 $\text{overlap} > 0.94$、$\mathrm{KL} < 0.01$）。扩展到数学+代码多教师合并时，**按域路由 MOPD** 的末态平均 overlap 达 **0.9759**（$\mathrm{KL} = 0.0036$，七榜均分 54.19%，外推变体 `ExOPD` 达 55.04%），显著优于把目标拉出单域流形的未路由概率混合 `ProbMix`（限于 `Qwen3` 1.7B–8B 家族）。

`[论文]` [Sumeru-4B](#ref-sumeru4b)（上海 AI 实验室，Tang et al. 2026）在 4B 科学推理管线中补上了同构分叉前的**熵恢复**环节：数学证明 SFT 会严重压低全词表前缀熵并锁死后续多学科 RL 探索；作者冻结 proof-SFT 教师，通过**熵正则在线蒸馏（ER-OPD，将 top-$k$ 之外的概率质量聚入带下界尾桶做熵约束）**重蒸回 4B base，在保持 $\sim 40.9\text{K}$ 响应长度不变的前提下恢复预测不确定性（`FrontierScience-Olympiad` 100 题 `pass@4` 解出 74 题 vs 标准 OPD 71 题）。随后从该高熵起点同构分叉出数、理、化生、科学编程 4 个 4B RL 专家，在 6,726 题池上按实测强项配对 prompt 做 MOPD，相较 `Qwen3.5-4B` 将 `FrontierScience-Olympiad` 从 42.0% 推至 **59.0%**、`IMO-ProofBench` 从 20.4 推至 **44.4**、`SciCode` 从 11.6 推至 **32.51**。

### 2. 离线权重合并热启，以及合并后蒸馏的负优势侵蚀修正

同构专家共享参数空间时，从 SFT 从头跑 MOPD 会浪费大量早期参数逼近步数。`[论文]` [Merge Once, Then Distill](#ref-merge-guided-mopd)（清华大学、腾讯混元、中山大学，Wei et al. 2026）对照发现：从 SFT 起点出发时，穿插在线权重合并可带来 +23.00（`SmolLM3-3B` 三专家）和 +31.57（`Qwen3-4B` 五专家）的步均恢复率增益；但一旦先做一次强离线权重合并（`SWUDI`）作为 student 初始化，在线合并的步均增益立刻塌缩至 **-0.58** 与 **+1.79**，且从该合并起点**仅跑 25 步普通 MOPD** 即超越从 SFT 完整训练的 `Open-MOPD` 与 `IM-MOPD`（步数提速 **8× 与 4×**）。

同时，强合并模型 $M$ 暴露了标准 MOPD 的后期能力侵蚀：在 $M$ 已持平或超越单域专家 $E_d$、或采取另一条合法解题路径的样本上，直接模仿 $E_d$ 会给正确响应中的内容 token 分配负优势 $A_{it} < 0$（即 $q_d(y_{it} \mid h_{it}) < p_\theta(y_{it} \mid h_{it})$），并混入跨领域终止长度偏移。`Merge-Guided MOPD` 将初始合并模型 $M$ 留作在线参考，引入三项正交修正：

1. **领域代理教师（Proxy Teacher）**：在内容词表 $\mathcal{V} \setminus \mathcal{T}_{\mathrm{stop}}$ 上为专家 logit 叠加相对共享基座 $B$ 的按域合并偏移 $z_{Q,d} = z_{E_d} + \rho_d(z_M - z_B)$（默认 $\rho_d = 0.5$，将 `SmolLM3-3B` 步均恢复率从 96.48% 提至 100.24%）；
2. **停止符解耦修正（Stopping Correction）**：代理分布原样保留单域专家在停止符集合 $\mathcal{T}_{\mathrm{stop}} = \{k_{\mathrm{think}}, k_{\mathrm{eos}}\}$ 上的概率，并在每个有效前缀用 forward-KL 单独对齐“结束思考、结束回答、继续生成”三态分布（将 `LiveCodeBench` 空推理率从 1.71% 压至 1.13%，`IFBench` 截断率从 0.97% 压至 0.58%）；
3. **已验证正例的负优势折半（Selective Down-Weighting）**：凡整条采样响应通过验证器，即将其采样内容 token 上的负优势 $A_{it} < 0$ 乘以 $w = 0.5$ 减半。

三项合用后，`SmolLM3-3B` 与 `Qwen3-4B` 的最终平均专家恢复率分别达 **102.49%** 与 **99.96%**，超 `Open-MOPD` **+14.31 pp**、超 `IM-MOPD` **+11.02 pp**（要求各专家从同一基座 $B$ 同构分叉并具备响应级验证器）。

### 3. RL 专家表征分化峰值在中间层：原生词表头动态深度融合

即便完成参数热启，仅对齐末层输出仍会漏掉主要表征差异。`[论文]` [Depth-MOPD](#ref-depth-mopd)（香港理工大学、四川大学、上海交大、华为，You et al. 2026）逐层测量各领域 RL 专家与共享基座 $B$ 的预测分布散度，发现分化沿深度呈强非单调分布：浅层差异极小，中后层达到峰值——**在 1.5B 与 7B 模型上中间层散度最高达末层输出 KL 的 $2.3\times$，在 3B 模型上达末层输出 KL 的 $6.3\times\text{--}9.1\times$**——随后在末层输出头重新收缩。仅监督末层的 MOPD 全程无法消解这些中间层峰值。

`Depth-MOPD` 直接复用原生语言模型词表头（native LM head）将第 $\ell$ 层隐状态投射至词表空间，在学生的局部候选集上按相对基座 $B$ 的对数概率偏移计算逐 token 多专家融合目标：

$$\hat{z}_{T,t}^{(\ell)}(v) = \sum_{m=1}^{M} w_{m,t}^{(\ell)}\, z_{T_m,t}^{(\ell)}(v)$$

同时维护各候选层的访问计数 $N(\ell)$ 与蒸馏损失指数滑动平均 $Q(\ell)$，每步动态选出 $k$ 个高损活跃层并保留 1 个探索槽给最少访问层 $\arg\min_\ell N(\ell)$。在 `DeepSeek-R1-Distill-Qwen`（1.5B、7B）和 `SmolLM3-3B` 的数学、代码、指令遵循三域评测中，`Depth-MOPD` 闭合了约 **90%** 的基座至专家差距，总体恢复率高出按域路由末层 MOPD **+8.2 至 +14.5 pp**，且动态选层比全层监督节省 **39.7%** 训练算力（要求白盒提取同主干各专家的中间层激活）。

## 按瓶颈位置匹配改造项

`[本文归纳]` 以上十项实验均未在本地独立复现；实际排布训练管线时，可按算力瓶颈、师生容量比与是否拥有同构专家树对号选型：

| 流水线瓶颈 | 机制根因 | 对应算子与核心改动 | 适用前提与代价边界 |
|---|---|---|---|
| **轨迹采样耗时占比高** | 单遍丢弃未利用 OPD $0.98$ 的跨批梯度共线性 | **Encore**：缓存 $q_t$ 与 $\log \pi_\phi$，重算奖励并用 $\pi_\theta/\pi_\phi$ PPO 裁剪跑 $2\text{--}4$ 遍 | 通用单/多教师 OPD；不可照搬至纯终局奖励 GRPO |
| **RL→蒸馏双阶段耗时翻倍** | 教师在线训练轨迹未被学生复用 | **OPHD / MOPHD**：学生重要性加权回放教师历史批次 + 窗口末前瞻教师打分 | 需双模型常驻显存；目前仅在 8B 二元可验证任务单 seed 验证 |
| **全局按幅度选 token 涨点受限** | 正向修正受 $e^{-a}$ 指数尾界约束，全局 $|A_t|$ 排序偏向负向抑制 | **DSD**：按 $\operatorname{sign}(A_t)$ 分正负两区，各自分区内独立保留幅度前 $40\%$ | 零额外前向开销，可作选择性 OPD 的默认基线 |
| **全词表对齐伤及语义类别准确率** | 类内残差 $\mathcal{L}_{\mathrm{intra}}$ 偏转梯度、抬高更新后 $\mathcal{L}_{\mathrm{cat}}$ | **SCS-OPD**：同参数/优化器双试探更新，仅在降低后验 $\mathcal{L}_{\mathrm{cat}}$ 时纳用 $\mathcal{L}_{\mathrm{intra}}$ | 增加 $15.5\%$ 训练耗时；依赖词面类别划分近似 |
| **大教师在不确定分叉点误导小模型** | 高学生熵、低师生 KL（$Q_2$）处局部散度弱且续写能力失配 | **SCOUT-OPD**：仅对约 $0.004\%$ 的 $Q_2$ 位置按续写成功率倾斜目标；或改用同构几何混合 $\pi_\lambda$ | SCOUT 需训练期可验证续写结局；$\pi_\lambda$ 限于同构 pre-RL/RL 对 |
| **特权答案蒸馏诱发推理捷径** | 答案诱导信念变化集中落在孤立 token 上，铺垫步欠归因 | **DIGE**：拆为 token 级分布模仿 + 推理步级真值信念增益（带折现未来回报）+ 二阶段 RLVR | 依赖精确真值答案；当前仅覆盖单轮推理 |
| **同源多专家从 SFT 蒸末层收敛慢或回退** | SFT 远离合并区；$M \ge E_d$ 处直接模仿产生错误负优势；中间层 KL 达末层 $2.3\text{--}9.1\times$ | **ER-OPD** 保熵同构分叉 → 离线权重合并热启 + $\rho_d(z_M - z_B)$ 代理/停止解耦/正例负优势折半（**Merge-Guided**）+ 动态高损中间层融合（**Depth-MOPD**） | 要求所有专家共享同一基座 $B$；Merge-Guided 与 Depth-MOPD 尚未在同一实验内联合消融 |

`[本文归纳]` 若按零额外模型开销与边际杠杆排序，**单教师 OPD** 可优先在同预算下验证“Encore $2\text{--}4$ 遍比率裁剪复用 + DSD 正负号分层 $40\%$ 截断”；**同源多专家 MOPD** 只要各领域 RL 专家从同一基座分叉，则应优先将**离线权重合并热启 + 已验证正例负优势折半**与**高损中间层原生头监督**分别纳入同预算对照。

## Reference

<a id="ref-encore"></a>**[Encore]** Yu Fei (UC Irvine), Simin Fan (EPFL), Genglin Liu (UCLA), Feng Yao, Jingbo Shang (UC San Diego), Sameer Singh (UC Irvine). *Why Use Rollouts Only Once? Encore: Efficient On-Policy Distillation with Anchored Rollout Reuse*. arXiv:2612.20324v1, 2026-12-13. https://arxiv.org/abs/2612.20324 （OPD 跨批梯度余弦 $0.98$ 实测、缓存采样器重要性比率裁剪、$2\text{--}8$ 遍复用提速 $4.4\times$ 及与 GRPO 的复用对比）

<a id="ref-ophd"></a>**[OPHD / MOPHD]** Sarthak Harne, Yash Pandya, Akshay Nambi (Microsoft Research). *Off-Policy Hindsight Distillation*. arXiv:2612.08251v1, 2026-12-04. https://arxiv.org/abs/2612.08251 （单轮 GRPO 内重要性加权按序回放教师批次、窗口末前瞻教师密集打分与 $1.15\text{--}1.24\times$ 成本对比）

<a id="ref-dsd"></a>**[DSD]** Jian Xiong (Fudan University; Baidu Inc.), Jingbo Zhou, Lemao Liu (Baidu Inc.; BEDI Cloud), Dejing Dou (Fudan University), Hua Wu (Baidu Inc.; BEDI Cloud). *Direction-Stratified Distillation: Directional Supervision and Gradient Concentration in On-Policy Distillation*. arXiv:2612.26111v1, 2026-12-16. https://arxiv.org/abs/2612.26111 （on-policy 采样正向修正的 $e^{-a}$ 尾界证明、全局幅度排序负偏置与正负分层各留 $40\%$ 梯度聚拢分析）

<a id="ref-scsopd"></a>**[SCS-OPD]** Yuhan Liu (Huawei Technologies Co., Ltd.), Lichao Ni (Tsinghua University), Shuaishuai Zu (Renmin University of China), Cen Yan, Pengfei Li, Guanghuan Fang, Jingyuan Zou (Huawei Technologies Co., Ltd.). *Structured Category-wise Selective On-Policy Distillation*. arXiv:2612.21381v1, 2026-12-14. https://arxiv.org/abs/2612.21381 （语义类间对齐 $\mathcal{L}_{\mathrm{cat}}$ 与类内残差 $\mathcal{L}_{\mathrm{intra}}$ 解耦及同参数/优化器双试探门控）

<a id="ref-scoutopd"></a>**[SCOUT-OPD]** Ling Dai (ByteDance), Le Chen (Sun Yat-sen University), Tianyi Zhao (ByteDance), Qingpeng Du (Tsinghua University), Lei Sun, Chao Feng (ByteDance). *Beyond Teacher Preference: Adapting On-Policy Distillation to Student Capability*. arXiv:2612.21617v1, 2026-12-14. https://arxiv.org/abs/2612.21617 （高熵低 KL $Q_2$ 象限教师 top-1 失配诊断、$0.004\%$ token 续写成功率倾斜与保质量稀疏 reverse-KL 更新）

<a id="ref-dige"></a>**[DIGE]** Rongchuan Mu, Zexin Wang, Qianyu Wang, Jiafeng Liang, Haoyuan Xu, Zhenyu Hu, Zhihao Zhu, Yaqi Li, Chenxing Li, Liqun Liu, Ming Liu (Harbin Institute of Technology; Pengcheng Laboratory; Suzhou Institute for Advanced Research, HIT; Tsinghua University). *DIGE: Granularity-Decoupled On-Policy Distillation for Reasoning Tasks*. arXiv:2612.20878v1, 2026-12-14. https://arxiv.org/abs/2612.20878 （非对称特权 OPD 的 token 级分布模仿与推理步级真值信念增益解耦、折现未来信息回报及捷径率评估）

<a id="ref-manifold-opd"></a>**[Statistical Manifold OPD]** Mohan Jing, Yue Yang, Kaili Zhang, Bo Tang, Tao Liu, Weiqing Li (ZTE Corporation). *Not All Teachers Are Reachable: A Statistical Manifold View of On-Policy Distillation*. arXiv:2612.11322v1, 2026-12-07. https://arxiv.org/abs/2612.11322 （同构 vs 跨尺寸 RL 教师的统计流形可达性、pre-RL/RL 几何混合目标 $\pi_\lambda$ 及按域路由 vs 输出混合 MOPD 对照）

<a id="ref-sumeru4b"></a>**[Sumeru-4B]** Shengji Tang, Haonan He, Yichen Jiang, Weihao Lin, Fangchen Yu, Wenlong Zhang, Shufei Zhang, Wanli Ouyang, Bo Zhang, Peng Ye (AI4SGI Team, Shanghai AI Laboratory). *Sumeru-4B: Pushing the Frontier of Scientific Reasoning at 4B Scale*. arXiv:2612.22238v1, 2026-12-14. https://arxiv.org/abs/2612.22238 （top-$k$ 加下界尾桶熵正则 `ER-OPD` 恢复 proof-SFT 预测熵，以及同构四学科 4B RL 专家按强项配对 MOPD）

<a id="ref-merge-guided-mopd"></a>**[Merge-Guided MOPD]** Yongxian Wei (Tsinghua University), Jiafei Lyu, Saiyong Yang (Tencent Hunyuan), Chun Yuan (Tsinghua University), Li Shen (Sun Yat-sen University). *Merge Once, Then Distill: Rethinking When to Use Expert Weights in Multi-Teacher On-Policy Distillation*. arXiv:2612.28478v1, 2026-12-17. https://arxiv.org/abs/2612.28478 （离线权重合并初始化 25 步超越 SFT 起步全程 MOPD，以及合并偏移代理 $\rho_d(z_M - z_B)$、停止符解耦与已验证响应负优势折半消融）

<a id="ref-depth-mopd"></a>**[Depth-MOPD]** Runyang You, Zhiyuan Liu, Juntao Cheng, Tiezheng Yu, Yongqi Li, Wenjie Li (The Hong Kong Polytechnic University; Sichuan University; Shanghai Jiao Tong University; Huawei Technologies Ltd.). *A Fusion of Minds: Multi-Teacher On-Policy Distillation across Dynamic Depth*. arXiv:2612.28238v1, 2026-12-17. https://arxiv.org/abs/2612.28238 （RL 专家中间层 $2.3\times\text{--}9.1\times$ 末层 KL 分化峰值测量、原生词表头逐 token 多专家中间层融合与动态高损层选择）
