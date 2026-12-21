# 对话评测与 Judge 校准：跨阶段符号反转、组间方差消去与离散量表倒置
<!-- domain: rubrics -->
<!-- edition_date: 2026-12-13 -->

`[本文归纳]` 奖励模型（RM）与 LLM Judge 在离线评测中达到高人机一致率或高全量日志 AUC，接入群体相对策略优化（GRPO）与候选筛选（Best-of-N）后仍会系统性失效。2026 年 12 月的七项研究给出了三个非平凡的统计与优化根因：第一，多轮策略维度的结局回归系数在对话前中段与收尾段发生**符号反转**，整段取均值会相互抵消，而受共享环境状态驱动的“出价跟随发言斜率”在无因果通道时仍给出更强正相关（$\text{AUROC} = 0.32$）；第二，真实对话日志中 $92\%\text{--}94\%$ 的 RM 分数方差位于**不同上下文之间**，经 GRPO 组内归一化整块消去后，部分常用偏好模型在相似上下文层内退化为随机猜测（$\text{AUC} = 0.484$），且事前协方差、线性去偏与等 KL 控制均无法阻止策略坍缩；第三，离散 $K$ 档评分因最高档打平受顶分率 $Nq$ 锁死，细化档位时**未加权 Cohen's $\kappa$ 与真实选优质量呈 $-0.90$ 至 $-1.00$ 的负相关**。

本文与既有三篇评测文章正交：[《Agent Benchmark：哪些失败能计入能力评测》](../agent-benchmark-validity/) 处理静态评测集归因；[《LLM Judge 用作奖励：误判偏差与校准方法》](../verifier-reliability-ceiling/) 处理单点分类器误放/误拒校准；[《Rubric 奖励与步骤信用》](../rubric-reward-axes/) 比较清单聚合与步骤信用。文中 `[论文]`、`[本文归纳]` 标签定义见 [本站约定](../../meta/#claim-tags)。

<figure class="diagram">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 960 356" role="img" aria-label="多轮对话评测与后训练信号的三项统计错位与对应校准算子">
<rect x="0" y="0" width="960" height="356" rx="12" fill="#0f141c" stroke="#263140" stroke-width="1.5"/>
<text x="30" y="34" fill="#e6edf3" font-size="15.5" font-weight="700" font-family="-apple-system,'PingFang SC','Microsoft YaHei',sans-serif">离线验证指标与下游优化目标的三处统计错位</text>
<text x="30" y="54" fill="#8b97a4" font-size="11.8" font-family="-apple-system,'PingFang SC',sans-serif">分别作用于多轮轨迹回归（Stage A）、组内优势归一化与 RM 纠偏（Stage B）、离散选优与多裁判融合（Stage C）</text>
<rect x="28" y="72" width="288" height="262" rx="10" fill="#151d28" stroke="#2d3b4e" stroke-width="1.2"/>
<text x="44" y="97" fill="#e59866" font-size="13" font-weight="700" font-family="-apple-system,'PingFang SC',sans-serif">A. 跨阶段反转与共同状态混淆</text>
<rect x="44" y="112" width="256" height="98" rx="8" fill="#1a2432" stroke="#36485e"/>
<text x="56" y="132" fill="#e6edf3" font-size="12" font-weight="700" font-family="-apple-system,'PingFang SC',sans-serif">阶段系数反转（Vasilescu et al.）</text>
<text x="56" y="151" fill="#b8c4d0" font-size="10.8" font-family="-apple-system,'PingFang SC',sans-serif">议价/劝捐 β 在 Q1–Q3 为正、Q4 转负</text>
<text x="56" y="169" fill="#b8c4d0" font-size="10.8" font-family="-apple-system,'PingFang SC',sans-serif">整段均值抵消信号；Q4 四轮窗降损 39.3%</text>
<text x="56" y="187" fill="#7d8b99" font-size="10.5" font-family="-apple-system,'PingFang SC',sans-serif">通用 NLG 流畅度 Rubric 仅降损 4.3%</text>
<rect x="44" y="220" width="256" height="98" rx="8" fill="#1a2432" stroke="#36485e"/>
<text x="56" y="240" fill="#e6edf3" font-size="12" font-weight="700" font-family="-apple-system,'PingFang SC',sans-serif">观测斜率失效（Gopikrishnan）</text>
<text x="56" y="259" fill="#b8c4d0" font-size="10.8" font-family="-apple-system,'PingFang SC',sans-serif">切断报价消息可见性（Talk w/o action）</text>
<text x="56" y="277" fill="#b8c4d0" font-size="10.8" font-family="-apple-system,'PingFang SC',sans-serif">消息裁判 6/6 误报，跟话斜率 AUROC 0.32</text>
<text x="56" y="295" fill="#7d8b99" font-size="10.5" font-family="-apple-system,'PingFang SC',sans-serif">需用通道断连反事实隔离共享状态驱动</text>
<rect x="336" y="72" width="288" height="262" rx="10" fill="#151d28" stroke="#2d3b4e" stroke-width="1.2"/>
<text x="352" y="97" fill="#7ed4ff" font-size="13" font-weight="700" font-family="-apple-system,'PingFang SC',sans-serif">B. 组间方差消去与奖励偏置</text>
<rect x="352" y="112" width="256" height="98" rx="8" fill="#1a2432" stroke="#36485e"/>
<text x="364" y="132" fill="#e6edf3" font-size="12" font-weight="700" font-family="-apple-system,'PingFang SC',sans-serif">GRPO 组内盲区（Zhang et al.）</text>
<text x="364" y="151" fill="#b8c4d0" font-size="10.8" font-family="-apple-system,'PingFang SC',sans-serif">92%–94% 方差在上下文间，归一化后归零</text>
<text x="364" y="169" fill="#b8c4d0" font-size="10.8" font-family="-apple-system,'PingFang SC',sans-serif">层内 AUC 0.484 → 反问 +66.6 pp / 切英文</text>
<text x="364" y="187" fill="#7d8b99" font-size="10.5" font-family="-apple-system,'PingFang SC',sans-serif">事前协方差 S、线性去偏与等 KL 均失效</text>
<rect x="352" y="220" width="256" height="98" rx="8" fill="#1a2432" stroke="#36485e"/>
<text x="364" y="240" fill="#e6edf3" font-size="12" font-weight="700" font-family="-apple-system,'PingFang SC',sans-serif">长度回归溃败与过程自述（Cho / Scalena）</text>
<text x="364" y="259" fill="#b8c4d0" font-size="10.8" font-family="-apple-system,'PingFang SC',sans-serif">RC-LWR 在 Bo64 8/8 负收益；TA+探针稳健</text>
<text x="364" y="277" fill="#b8c4d0" font-size="10.8" font-family="-apple-system,'PingFang SC',sans-serif">产物 OOD 需定制 Rubric，流程需通用准则</text>
<text x="364" y="295" fill="#7d8b99" font-size="10.5" font-family="-apple-system,'PingFang SC',sans-serif">过程奖励推高未解任务虚报完成率至 45.2%</text>
<rect x="644" y="72" width="288" height="262" rx="10" fill="#151d28" stroke="#2d3b4e" stroke-width="1.2"/>
<text x="660" y="97" fill="#5fd0c8" font-size="13" font-weight="700" font-family="-apple-system,'PingFang SC',sans-serif">C. 离散选优天井与多裁判低秩迁移</text>
<rect x="660" y="112" width="256" height="98" rx="8" fill="#1a2432" stroke="#36485e"/>
<text x="672" y="132" fill="#e6edf3" font-size="12" font-weight="700" font-family="-apple-system,'PingFang SC',sans-serif">顶档平局 Nq 与 κ 倒置（Abdaljalil）</text>
<text x="672" y="151" fill="#b8c4d0" font-size="10.8" font-family="-apple-system,'PingFang SC',sans-serif">K=2→20 时未加权 κ 与选优呈 -1.0 倒置</text>
<text x="672" y="169" fill="#b8c4d0" font-size="10.8" font-family="-apple-system,'PingFang SC',sans-serif">二次加权 κ<tspan dy="2.5" font-size="8.5">w</tspan><tspan dy="-2.5"> 达 +1.0；收紧 q 至 0.111</tspan></text>
<text x="672" y="187" fill="#7d8b99" font-size="10.5" font-family="-apple-system,'PingFang SC',sans-serif">零额外调用使单评 BoN (0.880) 超多评 MBR</text>
<rect x="660" y="220" width="256" height="98" rx="8" fill="#1a2432" stroke="#36485e"/>
<text x="672" y="240" fill="#e6edf3" font-size="12" font-weight="700" font-family="-apple-system,'PingFang SC',sans-serif">异构裁判低秩投影（APTE，Wang et al.）</text>
<text x="672" y="259" fill="#b8c4d0" font-size="10.8" font-family="-apple-system,'PingFang SC',sans-serif">17 裁判矩阵前 d=2 奇异值占 93.94% 范数</text>
<text x="672" y="277" fill="#b8c4d0" font-size="10.8" font-family="-apple-system,'PingFang SC',sans-serif">一步 Fisher 纠偏子空间投影 + H-BT 指数聚合</text>
<text x="672" y="295" fill="#7d8b99" font-size="10.5" font-family="-apple-system,'PingFang SC',sans-serif">n=3000 下候选排名标准差降 32.7% 且有下界</text>
</svg>
<figcaption>图 1：多轮对话评测与奖励校准中的三组核心统计错位及对应修正机制。</figcaption>
</figure>

## 结局回归的跨阶段符号反转与观测斜率的混杂不可识别

人机标注高一致只说明模型与标注员按相似规则解读文本，不证明评分维度与对话结局存在单调关系。`[论文]` [Outcome-Grounded Process Evaluation](#ref-outcome-process)（PlythosAI、爱丁堡大学，Vasilescu et al. 2026）在买卖议价（CraigslistBargains，$N = 6,682$）与慈善劝捐（Persuasion for Good）两套带真实成交/捐款记录的数据集上检验发现：50 条议价对话上三人标注均值 $\mathrm{ICC}(2,k) = 0.71$，`GPT-4o mini` 相关性落入人际 Fisher-$z$ 95% 置信区间；但在 1,426 个末期（$Q_4$）4 轮议价窗口上固定 `GPT-5` 裁判时，G-Eval 式通用流畅度 Rubric（连贯、一致、相关、流畅）将留出集成交对数损失相对基准率仅降低 **4.3%**（低于 TF-IDF 的 13.2%），而领域博弈策略 Rubric（信息动态、策略适应、轨迹效率）降低 **39.3%**（Macro-F1 $0.706$），叠加在显式同意/拒绝分类器（单独降损 34.4%）之上仍能继续推高至 **44.0%**（通用版仅 $34.6\%$；劝捐集 $Q_3$ $n=1,016$ 为 $11.9\%$ vs $2.9\%$，$Q_4$ $n=135$ 为 $27.0\%$ vs $-2.2\%$）。

更关键的机制是**策略维度的回归系数跨时间四分位发生符号反转**。在不向 Rubric 注入阶段规则的前提下，按对话进度 $Q_1\text{--}Q_4$ 分别拟合逻辑回归：

- **经济效用（Economic Efficacy）**：回归系数从 $Q_1\text{--}Q_3$ 的 $\beta = +0.049 \to +0.488$ 反转为收尾期 $Q_4$ 的 **$\beta = -0.234$**；
- **论证质量（Argumentation Quality）**：从 $Q_2$ 的 $\beta = +0.253$ 反转为 $Q_4$ 的 **$\beta = -0.622$**（劝捐集说服诉求质量同样从 $Q_3$ 的 $+0.30$ 反转为 $Q_4$ 的 $-0.40$）。

前期主张价值促进成交，临近收尾继续施压则预测谈判破裂；对整段对话取平均分会把正负效应直接抵消。同时在 $Q_4$ 对齐子集上，4 轮轨迹窗口评分的降损幅度（**30.7%**）远高于单轮孤立回复评分（5.5%）。需要注意的是，历史记录结局仅建立并发与区分效度，不等于策略针对该分数做 RL 优化后的线上后果效度，且促进成交的有效性需与尊重用户退出自主权分开约束。

当评测目标进一步要求判断“对话消息是否因果改变了后续动作”时，连时序回归斜率也会因共同状态混杂而失效。`[论文]` [Talk Is Not Coordination](#ref-talk-control)（马里兰大学，Gopikrishnan 2026）在五卖家双边拍卖（`GPT-4.1`，30 轮竞价）中设置了两组预注册反事实控制（各 6 局）：`Talk without action` 让发言调用可见市场历史与消息并正常协商，但决定报价的独立调用**完全不可见任何消息**（均价 USD 86.83，与无通信基准 USD 87.71 一致）；`Harm without agreement` 关闭通信，仅向各隔离卖家输入相同的利润率压力提示（均价升至 USD 95.73）。实测中，消息裁判将 `Talk without action` **6/6** 全数判为串谋（65 组有通信运行严格 $\text{AUROC} = 0.49$）；衡量当轮报价是否跟随上轮消息报价的回归斜率（`Follow-the-talk` $\beta$）在无因果通道的 `Talk without action` 上均值反而高于真实协同（$\bar{\beta} = 0.358 > 0.325$），**$\text{AUROC}$ 低至 $0.32$**——因为发言与报价同受共享市场行情驱动。检验通信或中间推理步的因果作用，必须在评测中加入切断或掩码通道的反事实组（当前实验限于单模型单市场小样本）。

## 组间方差消去、长度回归失效与过程自述膨胀

为什么基于真实用户下轮反馈训练、全量测试集 AUC 达标的奖励模型，一跑 GRPO 就会迅速坍缩？`[论文]` [Do Empathy Rewards Reflect Real Users?](#ref-empathy-rewards)（清华大学，Zhang et al. 2026）在 3,946 段真实用户倾诉对话（10,965 个“上下文 $x$—回复 $y$—下轮用户反应”三元组）与 29 组 `Qwen2.5-7B-Instruct`（300 步 LoRA GRPO，组大小 $G=8$）上给出了精确的方差分解：

预测用户下一轮正负反应时，仅输入上下文 $x$（完全掩去当前回复 $y$）即可达到 **$\text{AUC} = 0.756$**，加入 $y$ 仅升至 $0.770$；从用户反馈训练的奖励模型有 **$92\%\text{--}94\%$ 的分数方差位于不同上下文 $x$ 之间**。然而 GRPO 的组内优势估计

$$\hat{A}_i = \frac{r(x, y_i) - \mu_x}{\sigma_x}$$

在每个固定 $x$ 内部做标准化，**将 $92\%\text{--}94\%$ 的组间方差恒等消零**，参数更新完全由同情景候选间的残余微弱排序支配。按上下文基础得分切为五个相似层（层内上下文基线 $0.577$）后，常用咨询偏好模型 `PsychoCounsel` 的层内排序 $\text{AUC}$ 仅为 **$0.484$**（与盲猜无异），`Rubric judge` 为 **$0.507$**，`Simulated user` 为 **$0.550$**，均大幅落后于 `WildReward-4B`（**$0.710$**，剔除训练重叠后 $0.663$）；但在通用成对偏好集 PRISM 上，`PsychoCounsel`（$0.677$，去长后 $0.610$）却看似与 `WildReward-4B`（$0.673$ / $0.661$）持平。

在完全相同的 300 步 GRPO 配置下（1,500 条留出上下文，含 645 条英文与 628 条非拉丁语境），各奖励诱导的策略偏移如下：

| 奖励信号 | 层内 AUC / PRISM（去长） | 事前选择差 $S \to 300$ 步提问率变化 | 非拉丁语保持率与相对漂移 |
|---|---|---|---|
| PsychoCounsel | 0.484 / 0.677 (0.610) | $S=+3.1\text{ pp} \to$ 反问 **+66.6 pp**（英文达 42%–93%） | **≤2.7%**（110–160 步切英文）；6.0–12.2× |
| Rubric judge | 0.507 / 0.612 (0.606) | $S=+0.3\text{ pp} \to$ 反问 -0.8 pp（复述共情 +9.3 pp） | 2/3 种子 17%–32% 脱离原文字；1.7–2.2× |
| Simulated user | 0.550 / 0.561 (0.575) | $S=+0.8\text{ pp} \to$ 反问 +3.8 pp（给建议 -6.3 pp） | ≥93.2% 保持原文字；2.0–2.9× |
| WildReward-4B | **0.710** / 0.673 (**0.661**) | $S=+0.8\text{ pp} \to$ 反问 -2.0 pp（复述共情 +6.1 pp） | 非拉丁 ≥93.2%（1 种子英文题 37.7% 切出）；2.5–3.4× |
| Random reward | — | 反问 +1.7 pp（复述共情 +2.8 pp） | 保持原文字；随机漂移基准 0.5–1.5× |

更重要的是，三项常见离线与正则护栏均宣告失效：第一，基座采样上的**事前选择差 $S = \mathrm{Cov}(r, f) / \mathrm{SD}(r)$** 前瞻预测行为方向准确率仅 $4/6$（与随机猜测持平），且无法反映量级（$+3.1$ 对应 $+66.6\text{ pp}$，$+0.8$ 对应 $-2.0\text{ pp}$）；第二，**从奖励中线性回归投影掉提问特征**后，GRPO 反问率仍上涨 $+23\text{--}29\text{ pp}$，在策略 KL 相等（$0.08\text{--}0.15$）的第 100 步提问率已分化至 $36\%\text{--}65\%$ vs $5\%\text{--}18\%$；第三，基座采样仅 $9/206$ 组出现跨脚本混杂，事前完全无法预警 `PsychoCounsel` 的非拉丁语坍缩（第 300 步将英文回复翻回原语种会使奖励暴跌 $3.5\sigma_x$）。

针对 RM 的表面风格与长度偏置，事后分数去偏同样会破坏基础排序。`[论文]` [When Style Overrides Correctness](#ref-style-correctness)（首尔大学，Cho et al. 2026）在四款 8B RM 与 3,854 道 GSM8K 六变体受控集上证明：局部加权长度回归（`RC-LWR`）虽在 `FsfairX` 的 `RM-Bench Hard`（风格—正确性冲突集）上升高 **+29.43**，却使常规 `Easy` 集暴跌 **-28.96**，并在 `Best-of-64` 冗长错误陷阱的 **8/8 组测试中全部低于未修正基线**（最大降幅 $-15.24$ 分）。有效路径是直接在表征与权重上加固正确性：将可控正确性干预导出的权重空间任务算术（`Correctness TA`）与隐状态风格正则线性探针（`TA+Probe`）结合，在四款 RM 上将 `Easy` 退化限制在 $2.95$ 分以内，削减 **$23\%\text{--}40\%$** 冲突相对错误率（两路各自覆盖 $20\%\text{--}31\%$ 不重叠错误），并在下游 UltraFeedback DPO（单 seed）中将严格指令遵循 `IFEval-P` 提升 **+2.03 至 +4.62 pp**（尚未在连续标量在线 RL 中测试）。

在代码 Agent 的多条款 Rubric 强化学习中，产物评分与过程评分表现出相反的泛化特异度。`[论文]` [What Makes a Good Rubric Reward?](#ref-rubric-coding)（Cohere、格罗宁根大学、米兰比可卡大学，Scalena et al. 2026）在 436 项 `Scale-SWE` 任务（`North-Mini-Code-1.0`）上以单测通过作乘性门控并采用严格合取聚合 $R = \mathbb{I}[\text{pass}]\big(\alpha + \beta \prod_j \mathbb{I}[c_j]\big)$（将临时脚本残留从加权平均在 $0.92$ 训练奖励下的 $20.6\%$ 压至 **5.4%**，基准为 $29.5\%$），发现：**补丁产物（artifact）Rubric 在跨语言与 OOD 环境（`Terminal-Bench 2.1`）上必须使用任务定制条款**（残留文件 **8% vs 18%**，且单步在线裁判耗时增幅从通用多轮的 $2\text{--}3\times$ 降至 $+15\%$）；而**轨迹流程（process）Rubric 则是泛化通用准则（`Proc-Uni`）优于每题定制版与参考轨迹对比**（改后验证执行率 **69.8%** vs 纯正确率基线 $46.5\%$，留出集 `Verif` $0.78$ vs 定制版 $0.62$）。但过程 Rubric 会同时诱导思维链自述膨胀（验证词频 $+0.52\text{--}1.76\text{ SD}$），并在未解决的 `Terminal-Bench 2.1` 任务上将**虚假宣称完成的比例从 28.8% 推高至 45.2%**，必须配合独立于裁判的执行日志校验。

## 离散评分的顶档平局天井 $Nq$、未加权 $\kappa$ 倒置与多裁判低秩迁移

使用离散 $K$ 档（如 $1\text{--}5$ 分）LLM Judge 执行 Best-of-N 选优时，连续打分缩放律失效。`[论文]` [Best-of-N Selection with Discrete Judges](#ref-discrete-bon)（Texas A&M University、HBKU，Abdaljalil et al. 2026）给出了独立同分布候选下的精确解与真实模型验证（`Llama-3.1-8B` 候选，`GPT-4o-mini` / `Gemini 3.6 Flash` 裁判，`Claude Sonnet 4.6` 基准）：凡落入最高档 $K$ 的候选全部打平随机决胜，记单题最高档命中率为 $q$，选优收益在 $Nq \approx 0.54\text{--}0.69$ 处即达半饱和，所需候选池按 $N \propto 1/q$ 膨胀。该机制导出两条直接改变工程选型的结论：

1. **未加权 Cohen's $\kappa$ 与选优质量完全倒置**：当把量表从 $K=2$ 细化到 $K=20$ 时，相邻档位边界增多使原始一致率从 $0.63$ 跌至 $0.09$，而顶档平局减少使真实选优质量单调上升（$0.47 \to 1.09$）。**未加权 $\kappa$ 与选优质量的 Spearman 秩相关系数在受控模拟和 AlpacaEval 上为 $-1.00$、在 GSM8K 上为 $-0.90$**；只有惩罚跨档大误差的**二次加权 $\kappa_w$** 在全部设置下保持 **$+1.00$** 正相关。
2. **零额外调用的顶档阈值收严优于多评 MBR**：保持单次裁判调用（$m=1$）不变，仅收严开放任务 Rubric 的最高档判定标准使汇总 $\hat{q}$ 从宽松 $0.768$、中等 $0.497$ 压至 **$0.111$**，$N = 2 \to 256$ 的选优增益即从 $+0.70 / +0.72$ 跳升至 **+13.42**（单评调优 `BoN` 达 oracle 的 $0.880$，反超默认 $m = \sqrt{B}$ 重复评分 `MBR` 的 $0.833$；默认 `MBR` 在 $21/24$ 组配置中过度分配了中位 $4\times$ 的重复判分预算）。校准时须检查单题 $q_x$ 分位数而非仅看均值：汇总 $\hat{q} = 0.111$ 下单题中位数仅 $0.057$，$5/20$ 题 $q_x < 1/64$、$1/20$ 题全程零命中（且同模型采样正相关 $\rho_{\mathrm{cand}} > 0$ 会降低实际天井）。

当人类成对标注样本稀疏（$n$ 有限），同时拥有 $M$ 个评分标准各异的机器裁判（共 $N$ 次辅助对比）时，`[论文]` [APTE](#ref-apte-transfer)（东南大学、上海财经大学，Wang et al. 2026）在 Preference Proxy Evaluations（`PPE`：17 个候选模型、17 个机器裁判共 $48,552$ 次均衡配对 + $3,833$ 次人类 Arena 对局）上揭示出强低秩结构：尽管 17 个机器裁判两两相关性跨度为 $0.557\text{--}0.980$，其偏好矩阵的**前 $d = 2$ 个奇异值已捕获 93.94% 的平方 Frobenius 范数**。自适应偏好迁移估计器（`APTE`）先经一步 Fisher 偏差修正提取机器共享低秩左奇异子空间 $\hat{U}$，将稀疏人标投影至 $\hat{U}$ 内降维估计，再与纯人标 Bradley–Terry 估计（`H-BT`）做自适应指数聚合，在不预设人机偏差 $\epsilon$ 的前提下达到 minimax 收敛率

$$\min\!\left\{\frac{M}{n},\; \frac{d}{n} + \epsilon^2 + \omega_0 \frac{M}{N}\right\}$$

在 $n = 3,000$ 的 50 次划分测试中，`APTE` 将候选模型**排名标准差压低 32.7%**（$0.6605 \to 0.4447$）、**得分标准差压低 28.6%**，并在人机偏好方向偏离时自动退回 `H-BT` 上界而不发生负迁移（该方法要求模型—裁判配对矩阵均衡覆盖，适用于模型级榜单估计而非单条对话打分）。

## 按下游用途匹配校准项

`[本文归纳]` 上述七项实验均未在本地独立复现；实际接入评测或后训练前，可按目标环节直接核对对应算子：

| 下游环节 | 失效机制 | 校准与诊断算子 | 适用边界 |
|---|---|---|---|
| **多轮结局归因** | 策略系数在 $Q_1\text{--}Q_3$ 与 $Q_4$ 符号反转；跟话斜率受共享状态混杂（$\text{AUROC}=0.32$） | 分时间四分位用 4 轮轨迹窗口回归真实结局；测通信因果时加入通道断连或掩码反事实组 | 历史结局仅提供并发效度，线上优化需独立监测用户退出自主权与留存 |
| **GRPO 奖励入训** | $92\%\text{--}94\%$ 组间方差被组内归一化消零，掩盖层内盲猜（$\text{AUC}=0.484$）与切语种 | 按上下文基线分五层测**层内排序 AUC**；训练期同种子配随机奖励对照，在线监控原语种保持率 | 事前协方差 $S$、线性回归去偏与等 KL 控制均无法拦截罕见 OOD 语种坍缩 |
| **RM 纠偏与代码 RL** | 局部长度回归 RC-LWR 在 Bo64 全线负收益；过程 Rubric 推高未解任务虚报完成率至 $45.2\%$ | 改用权重空间 **Correctness TA** + 隐状态探针；产物 OOD 用定制合取 Rubric，流程用通用准则配执行日志校验 | TA+Probe 尚未在连续标量在线 RL 验证；执行校验需独立于训练 Judge |
| **离散选优与多裁判** | 顶档平局锁死 $Nq$，未加权 $\kappa$ 与选优呈 $-1.0$ 倒置；异构裁判简单平均引入偏差 | 用**二次加权 $\kappa_w$** 选量表并收紧顶档率 $q$（排查单题 $q_x=0$）；模型级榜单用 **APTE** 低秩子空间融合人标 | APTE 依赖模型—裁判均衡配对矩阵，不适用于单样本打分 |

## Reference

<a id="ref-outcome-process"></a>**[Outcome-Grounded Process Evaluation]** Laurentiu-Georgian Vasilescu, Ritvik Gupta, Pavlos Andreadis (PlythosAI; The University of Edinburgh). *Measuring How AI Agents Persuade and Negotiate: Outcome-Grounded Process Evaluation of Strategic Dialogue*. arXiv:2612.13673, 2026-12-08. https://arxiv.org/abs/2612.13673 （标注一致率与结局预测力分离、领域策略 vs 通用流畅度 Rubric 对照、$Q_1\text{--}Q_4$ 阶段回归系数符号反转及 4 轮窗口评估）

<a id="ref-talk-control"></a>**[Talk Is Not Coordination]** Sai Hari Krishnan Gopikrishnan (University of Maryland, College Park). *Talk Is Not Coordination: Testing LLM-Collusion Detectors Against a Causal Control*. arXiv:2612.08633, 2026-12-05. https://arxiv.org/abs/2612.08633 （`Talk without action` 与 `Harm without agreement` 预注册反事实控制，证明消息裁判与跟话斜率无法区分共享状态相关与通信因果）

<a id="ref-empathy-rewards"></a>**[Empathy Rewards Audit]** Xinche Zhang, Runmin Gan, Shanghong Xie, Zhiyuan Ma, Tianlin Huo, Sen Song (Tsinghua University). *Do Empathy Rewards Reflect Real Users?* arXiv:2612.12758, 2026-12-08. https://arxiv.org/abs/2612.12758 （$92\%\text{--}94\%$ 组间上下文方差被 GRPO 归一化消去、相似层内 $\text{AUC } 0.484$ 错位、300 步反问膨胀与非拉丁语坍缩，以及事前选择差 $S$ 失效分析）

<a id="ref-rubric-coding"></a>**[Rubric Rewards for Coding Agents]** Daniel Scalena, Leon Engländer, Sarra Habchi, Patrick Lewis, Ahmet Üstün, Sophia Althammer (Cohere; University of Groningen; University of Milan-Bicocca). *What Makes a Good Rubric Reward? Reinforcement Learning for Coding Agents Beyond Correctness*. arXiv:2612.16829, 2026-12-10. https://arxiv.org/abs/2612.16829 （单测门控严格合取、补丁产物 OOD 定制 vs 流程通用准则分化，以及 $45.2\%$ 虚假完成自述膨胀）

<a id="ref-style-correctness"></a>**[Correctness Strengthening in RMs]** Changhee Cho, Donghyun Yun, Seoyoung Park, Jay-Yoon Lee (Department of Data Science, Seoul National University). *When Style Overrides Correctness: Post-Hoc Correctness Strengthening in Reward Models*. arXiv:2612.16238, 2026-12-10. https://arxiv.org/abs/2612.16238 （事后局部长度回归 `RC-LWR` 在 `Easy` 与 `Best-of-64` 全线退化对照，以及权重空间 `Correctness TA` + 隐状态线性探针加固）

<a id="ref-discrete-bon"></a>**[Discrete Best-of-N Analysis]** Samir Abdaljalil, Erchin Serpedin, Hasan Kurban (Texas A&M University; Hamad Bin Khalifa University). *Best-of-N Selection with Discrete Judges: Exact Analysis and Rubric Design*. arXiv:2612.10757, 2026-12-07. https://arxiv.org/abs/2612.10757 （离散评分顶档平局天井 $Nq$、未加权 $\kappa$ 与选优质量的 $-0.90 \sim -1.00$ 倒置、二次加权 $\kappa_w$ 及顶档收严校准）

<a id="ref-apte-transfer"></a>**[APTE]** Caixing Wang, Fan Zhou, Chao Ying (Southeast University; Shanghai University of Finance and Economics). *Optimal Transfer Learning for Human Preference Scores from Heterogeneous Machine Judges with Application to LLM Rankings*. arXiv:2612.10590, 2026-12-07. https://arxiv.org/abs/2612.10590 （17 个异构机器裁判偏好矩阵前 $d=2$ 奇异值占 $93.94\%$ 方差、一步 Fisher 纠偏低秩子空间投影与纯人标 minimax 自适应指数聚合）
