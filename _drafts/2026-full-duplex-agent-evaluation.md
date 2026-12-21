# 全双工语音 Agent 评测：从播放边界到长对话状态
<!-- domain: realtime-interactive-agent -->
<!-- edition_date: 2026-08-23 -->
<!-- revised_date: 2026-11-01 -->
<!-- revision_note: 补入长会话 KV 锚点退化、事务记忆与连续流参与窗口实验，收敛为九项实证与单层反事实核查表。 -->

全双工语音评测若直接沿用单轮或回合制日志（按服务端生成文本记上下文、按整轮终局给分、按短对话测稳定性），会在四处发生状态错位：转写文本丢失副语言时序线索；服务端生成速度超过客户端播放速度时，未播文本污染后续上下文；打断与跨段合成切断声学连续性或淹没下一轮局部反馈；短轮次全部通过的模型，在数十分钟长会话中因 KV 初始化锚点被滑窗驱逐或事务记忆覆盖率极低（最佳仅 **2.01%**）而失效。

`[本文归纳]` 定位上述失败需要把评测状态拆成逐播放切点的三条记录（实际输入证据、客户端已播区间、下一轮局部反应）以及跨切点的长会话快照（KV 首个锚点、版本化记忆与响应窗口）。文中 `[论文]`、`[本文归纳]` 等标签仅标识出处角色，定义见 [本站约定](../../meta/#claim-tags)。

## 1. 输入证据：转写固定时的副语言反事实

`[论文]` [Counterfactual Audits](#ref-miller2026)（Boston University，Miller et al. 2026）测试音频评测模型是否真正消费了声音信号：固定逐字 transcript 与候选回答，仅改变情绪、韵律或情绪转折发生的时机。论文区分两种测试口径——直接对单段音频判分的 `native one-context judgment`，以及将正反音频并列呈现的 `contrastive recoverability`。实测显示 contrastive 准确率系统性高估 native 判分可靠性：模型在成对显式对比中能找出的声音差异，在单样本部署判分中常被忽略，仅依赖文本表面风格作答（该实验针对音频 Judge，不直接衡量完整全双工系统）。

## 2. 播放边界：以客户端已播区间作为共享上下文提交点

`[论文]` [PACE](#ref-wang2026)（Alibaba Group，Wang et al. 2026）定位了服务端生成时钟与客户端播放时钟脱节引发的 `Generative Context Mis-anchoring`：当生成快于播放且用户中途打断时，若模型把尚未播放的后半段回复留在对话历史中，后续指代消解就会锚定在用户从未听到的内容上。PACE 将模型可见上下文的提交点从生成完成推迟到客户端播放边界（`playback boundary`），打断时裁掉未越过播放边界的 `queued / cancelled` 片段并保留已播前缀。在 108 个 `GCM-Bench` 案例上，指代锚定准确率从仅取消音频播放的基线 **25.0%** 升至 **96.3%**，并在 200 个 `Full-Duplex-Bench v1` 打断样本上保持原有打断响应质量。

## 3. 打断与流式合成：KV 生成态与跨段声学态继承

打断不仅截断文本上下文，还会切断语音合成状态：

- **打断后的生成态保留**：`[论文]` [VoiceChat-TTS](#ref-casanova2026)（NVIDIA，Casanova et al. 2026）针对整句 TTS 遇打断即丢弃状态、而端到端双工模型又把识别/打断/合成耦合在同一黑盒的问题，让 TTS 直接消费 LLM 文本 token 流，通过显式控制 token 执行句中打断、无文本时输出静音，并在打断后保留合成侧 KV cache，使打断控制与声学合成可独立灰度和验收。
- **跨切段的声学态继承**：`[论文]` [X2Streaming-TTS](#ref-wen2026)（X Square Robot，Wen et al. 2026）解决严格逐 token 合成中的未知前缀歧义与分段边界音色断裂：用 `causal commitment` 将歧义前缀暂标为待定并按容量与标点切段，再通过 `speech-state inheritance` 跨段传递完整 `Code2Wav` 状态与选定 `Talker` 历史状态，单请求中位首帧延迟（TTFT）达 **15.8 ms**（128 并发下 **260.8 ms**），主客观连续性优于整句伪流式基线。

## 4. 局部信用与场景分轴：下一轮用户反应与三轴正交终态

`[论文]` [FACA](#ref-zhao2026)（复旦大学、蚂蚁国际，Zhao et al. 2026）针对终局标量奖励把有效澄清、中途失误与事后补救混为同一分数的问题，将用户的**下一轮反应（next-turn reaction）**对齐到前一个 `user-to-user` 交互片段，构造局部归一化的反应优势并与已验证终局优势相加。在相同模拟器、初始化与采样预算下，FACA 较纯终局奖励的 Interactive GRPO 在九个领域将 8B 与 14B 模型平均成功率分别提高 **+5.91** 与 **+10.22 个百分点**（收益主要集中于 Telecom 排障场景；在 8B 上随机打乱反应极性会彻底消除该增益，验证了信用来自反应方向信号，但模拟器反应不等同于真实语音用户偏好强度）。

在完整任务层面，`[论文]` [DuplexWorld](#ref-bhosale2026)（Centific、马里兰大学，Bhosale et al. 2026）在金融、医保、物流等 6 个领域、156 个场景与 **350+ 小时**语音交互上并行测量任务完成（`Pass@1`）、话轮协调（`turn-taking`）与语音自然度（`DNSMOS`）：最优被测系统的三项得分分别为 **0.490**、**0.653** 与 **3.378**，各轴失败分布互不共线，合并单一总分会掩盖抢话或任务漏执行。

## 5. 长对话退化：KV 初始化锚点驱逐、事务记忆权衡与参与窗口

短回合基准无法暴露数十分钟运行后的状态退化，近期三项工作分别定位了长会话中的三类独立失效：

- **滑窗驱逐首 KV 锚点与近期自回声强化**：`[论文]` [FD-LHB](#ref-kimcollapse2026)（KAIST、庆熙大学，Kim et al. 2026）指出，全双工模型在监听期也逐帧生成 token，常规上下文窗口数分钟即耗尽；五个被测全双工模型在受控长重放或与 LLM 对手交互中均发生退化。受控实验证明，滑窗模型的乱码与长沉默源于**首个 KV 条目被驱逐（Initialization-Anchor Eviction，训练分块始终以该锚点起手）**，而复读源于近期自生成词元的自强化。仅固定首 KV 条目并更新其位置索引（`IAP`，无需像 StreamingLLM 重排整块缓存），配合带延长 `<PAD>` 沉默保护的双工重复惩罚（`DRP`），零重训、零额外显存即可在 1 小时实时重放与交互中显著压低复读、沉默与乱码。
- **版本化事务记忆与打断停止速度的权衡**：`[论文]` [DuplexLedger](#ref-li2026)（南洋理工大学、北京大学等，Li et al. 2026）用 1,094 个双语持久会话、显式 `Write / Update / Ignore / Retain` 事件标注及 6,564 次同会话核查测试持久记忆：五个全双工模型最佳全会话末态事实覆盖率仅 **2.01%**。在冻结 `MiniCPM-o 4.5` 上外挂 8.92M 参数的 `ACT-Mem` sidecar（事件控制器 + 版本化账本 + 类型化检索器）后，219 个留出会话的最新值准确率（latest-value accuracy）从 **4.11%** 升至 **8.68%**（`+4.57 pp`，95% CI `[1.60, 7.53]`），过时断言与干扰采纳分别下降 `0.22 pp` 与 `2.28 pp`；但全会话完整覆盖率仅从 `1.27%` 变至 `2.00%`（95% CI `[-0.49, 1.99]`，跨零），且**拖慢了打断停止响应（interruption stopping）**。
- **低平均延迟下的窗口漏响与中途改口失败**：`[论文]` [DIVE](#ref-chen2026)（华中科技大学、Princeton University，Chen et al. 2026）在 525 个带精细时间窗的连续音视频流上拆分响应质量、参与决策与时机：头部实时模型（`Gemini-3.1-Flash-Live` 均分 `56.38`、`GPT-Realtime-2.1` `51.93`、`Qwen3.5-Omni-Plus-Realtime` `47.07`）平均响应延迟均已低于 1 秒，但有效窗口响应率仍 **≤53.77%**，且三款模型在接收新信息时动态修改进行中回复的子项（`ORA`）上得分一致最低。

## 6. 分层记账与单层反事实定位

<figure class="diagram">
<svg width="100%" viewBox="0 0 820 620" xmlns="http://www.w3.org/2000/svg" role="img" aria-labelledby="ledger-title ledger-desc">
<title id="ledger-title">全双工 Agent 评测的三本账</title>
<desc id="ledger-desc">证据账本记录模型实际取得的输入，播放账本记录生成内容是否越过播放边界，反应账本把用户下一轮反应对齐到已播放内容。</desc>
<defs>
<linearGradient id="panelGrad" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#131922"/><stop offset="1" stop-color="#1a2230"/></linearGradient>
<linearGradient id="nodeGrad" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#131922"/><stop offset="1" stop-color="#1a2230"/></linearGradient>
<linearGradient id="pseudoGrad" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#10151d" stop-opacity=".78"/><stop offset="1" stop-color="#151b25" stop-opacity=".7"/></linearGradient>
<filter id="shadow" x="-20%" y="-20%" width="140%" height="140%"><feDropShadow dx="0" dy="5" stdDeviation="7" flood-color="#05080d" flood-opacity=".36"/></filter>
<marker id="arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5fd0c8"/></marker>
<style>.t{font-family:-apple-system,'PingFang SC','Microsoft YaHei',sans-serif}.main{fill:#e6edf3}.sub{fill:#8b97a4}.mint{fill:#5fd0c8}.panel{fill:url(#panelGrad);stroke:#2a3441;stroke-width:1.05}.node{fill:url(#nodeGrad);stroke:#3a4655;stroke-width:1}.pseudo{fill:url(#pseudoGrad);stroke:#8b97a4;stroke-width:1;stroke-dasharray:1 7}.edge{fill:none;stroke:#5fd0c8;stroke-width:1.35;marker-end:url(#arrow)}.soft{fill:none;stroke:#2a3441;stroke-width:1.05}.dash{fill:none;stroke:#5fd0c8;stroke-width:1.2;stroke-dasharray:7 5}</style>
</defs>
<rect x="10" y="10" width="800" height="600" rx="22" fill="#0d1219" stroke="#2a3441"/>
<text class="t main" x="36" y="50" font-size="24" font-weight="700">全双工 Agent 评测的三本逐切点账</text>
<text class="t sub" x="36" y="75" font-size="13">单切点冻结输入证据、已播区间与下轮反应；跨切点用快照追踪 KV 锚点与事务记忆。</text>
<rect class="panel" x="30" y="98" width="760" height="126" rx="18" filter="url(#shadow)"/>
<text class="t mint" x="50" y="126" font-size="14" font-weight="700">1 · EVIDENCE LEDGER</text>
<text class="t sub" x="224" y="126" font-size="12.5">模型实际消费的输入线索</text>
<rect class="node" x="50" y="146" width="132" height="52" rx="11"/>
<text class="t main" x="116" y="168" text-anchor="middle" font-size="14">原始音频</text>
<text class="t sub" x="116" y="187" text-anchor="middle" font-size="11.5">capture clock</text>
<rect class="node" x="228" y="146" width="132" height="52" rx="11"/>
<text class="t main" x="294" y="168" text-anchor="middle" font-size="14">ASR 转写</text>
<text class="t sub" x="294" y="187" text-anchor="middle" font-size="11.5">字面语义</text>
<rect class="node" x="406" y="146" width="142" height="52" rx="11"/>
<text class="t main" x="477" y="168" text-anchor="middle" font-size="14">韵律 · 情绪</text>
<text class="t sub" x="477" y="187" text-anchor="middle" font-size="11.5">timing cut</text>
<rect class="node" x="594" y="140" width="170" height="64" rx="12" stroke="#5fd0c8"/>
<text class="t main" x="679" y="166" text-anchor="middle" font-size="14">输入 receipt</text>
<text class="t sub" x="679" y="187" text-anchor="middle" font-size="11.5">反事实检验副语言敏感度</text>
<path class="edge" d="M182 172 H218"/><path class="edge" d="M360 172 H396"/><path class="edge" d="M548 172 H584"/>
<rect class="panel" x="30" y="242" width="760" height="154" rx="18" filter="url(#shadow)"/>
<text class="t mint" x="50" y="270" font-size="14" font-weight="700">2 · PLAYBACK LEDGER</text>
<text class="t sub" x="232" y="270" font-size="12.5">越过客户端播放边界的区间</text>
<rect class="node" x="50" y="290" width="116" height="48" rx="11"/>
<text class="t main" x="108" y="320" text-anchor="middle" font-size="14">generated</text>
<rect class="node" x="214" y="290" width="116" height="48" rx="11"/>
<text class="t main" x="272" y="320" text-anchor="middle" font-size="14">queued</text>
<rect class="node" x="378" y="290" width="116" height="48" rx="11"/>
<text class="t main" x="436" y="320" text-anchor="middle" font-size="14">played</text>
<path class="edge" d="M166 314 H204"/><path class="edge" d="M330 314 H368"/>
<path class="dash" d="M532 278 V370"/>
<text class="t mint" x="544" y="301" font-size="11.5">playback boundary</text>
<text class="t sub" x="544" y="320" font-size="11.5">共享上下文提交点</text>
<rect class="node" x="610" y="334" width="154" height="40" rx="10" stroke="#5fd0c8"/>
<text class="t main" x="687" y="359" text-anchor="middle" font-size="14">played-span receipt</text>
<path class="edge" d="M494 314 H522 V354 H600"/>
<rect class="pseudo" x="214" y="350" width="116" height="32" rx="10"/>
<text class="t sub" x="272" y="371" text-anchor="middle" font-size="12.5">cancelled</text>
<path class="soft" d="M272 338 V350"/>
<text class="t sub" x="342" y="371" font-size="11.5">播放前截断，禁止写入对话历史</text>
<rect class="panel" x="30" y="414" width="760" height="130" rx="18" filter="url(#shadow)"/>
<text class="t mint" x="50" y="442" font-size="14" font-weight="700">3 · REACTION LEDGER</text>
<text class="t sub" x="230" y="442" font-size="12.5">对齐上一段已播内容的局部反应</text>
<rect class="node" x="50" y="465" width="160" height="48" rx="11"/>
<text class="t main" x="130" y="486" text-anchor="middle" font-size="14">上一段 played span</text>
<text class="t sub" x="130" y="504" text-anchor="middle" font-size="11.5">信用归因单位</text>
<path class="edge" d="M210 489 H256"/>
<rect class="node" x="266" y="465" width="104" height="48" rx="11"/>
<text class="t main" x="318" y="494" text-anchor="middle" font-size="14">接受</text>
<rect class="node" x="384" y="465" width="104" height="48" rx="11"/>
<text class="t main" x="436" y="494" text-anchor="middle" font-size="14">澄清</text>
<rect class="node" x="502" y="465" width="104" height="48" rx="11"/>
<text class="t main" x="554" y="494" text-anchor="middle" font-size="14">纠正</text>
<rect class="node" x="620" y="465" width="144" height="48" rx="11" stroke="#5fd0c8"/>
<text class="t main" x="692" y="486" text-anchor="middle" font-size="14">局部结果 receipt</text>
<text class="t sub" x="692" y="504" text-anchor="middle" font-size="11.5">含打断与退出</text>
<path class="soft" d="M370 489 H384 M488 489 H502 M606 489 H620"/>
<path class="dash" d="M679 204 V232 M687 374 V404"/>
<rect x="132" y="566" width="556" height="34" rx="17" fill="#101a20" stroke="#5fd0c8" stroke-width="1.1"/>
<text class="t main" x="410" y="588" text-anchor="middle" font-size="14">单切点三本账 + 跨切点 KV 锚点/事务记忆快照 → 隔离各模块故障</text>
</svg>
<figcaption>图 1：逐切点冻结输入证据、已播区间与下轮反应，跨切点追踪 KV 锚点与版本化记忆。</figcaption>
</figure>

`[本文归纳]` 全双工链路耦合紧密，端到端汇总分无法定位责任模块；评测时应固定上游状态、单次只扰动一层边界：

| 故障定位层 | 必记状态字段 | 单层反事实 / 受控对照 | 对应指标与实证锚点 |
|---|---|---|---|
| **副语言感知** | 原始音频、转写、情绪/韵律切点 | 固定转写与候选，仅替换韵律或转折时点 | native vs contrastive 判分差（Counterfactual Audits） |
| **上下文提交** | generated / queued / played / cancelled 时间戳 | 固定输入与模型，切换生成提交 vs 播放边界提交 | 打断后指代锚定率 25.0%→96.3%（PACE） |
| **合成连续性** | 打断点 TTS KV cache 与跨段声学状态哈希 | 固定文本流与打断点，对比状态重置 vs 状态继承 | 首帧延迟 15.8 ms、跨段音色连续性（VoiceChat / X2Streaming） |
| **局部交互信用** | 上一段 played span 与下一轮用户反应极性 | 固定轨迹与终局奖励，随机打乱反应极性作消融 | 九域成功率 +5.91/+10.22 pp（FACA） |
| **长会话与记忆** | 首 KV 锚点存活、pre/post 事务账本、响应时间窗 | 1 小时滑窗锚点固定（IAP/DRP）；记忆外挂前后打断耗时对比 | time-to-collapse、latest-value 4.11%→8.68%、窗口命中 ≤53.77%（FD-LHB / DuplexLedger / DIVE） |

`[本文归纳]` 上述九项实验均未在本地独立复现，且现有文献在底层连续性（播放对齐、TTS 状态继承、首 KV 锚点保留）与高层多轮任务恢复率之间仍缺乏统一的端到端联合消融；实操中更稳妥的做法是先分轴保留上述五层指标（如 DuplexWorld 的任务/话轮/音质三轴与 DuplexLedger 的记忆/打断双指标），避免加权总分掩盖负向权衡。

## Reference

<a id="ref-miller2026"></a>
**[Do Audio Language Models Use Paralinguistic Evidence? Counterfactual Audits for Response Evaluation]** Kevin Miller, Arjun Chandra, Venkatesh Saligrama；Boston University；2026. [arXiv:2608.06718](https://arxiv.org/abs/2608.06718)。固定 transcript 的副语言反事实，以及 native 与 contrastive judge 偏差诊断。[arXiv 论文]

<a id="ref-wang2026"></a>
**[PACE: A Playback-Aligned Context Engine for LLM-Based Full-Duplex Voice Dialogue]** Shibo Wang, Zicheng Zhang, Libo Wang, Junfeng Ma；Alibaba Group；2026. [arXiv:2608.07631](https://arxiv.org/abs/2608.07631)。客户端播放边界上下文提交与打断后指代锚定（25.0%→96.3%）。[arXiv 论文]

<a id="ref-bhosale2026"></a>
**[DuplexWorld: Can voice agents help you get through the day?]** Aryan Vijay Bhosale, Harshit Rajgarhia, Akhil Pothanapalli, Asif Shaik, Abhishek Mukherji, Dinesh Manocha；Centific Global Solutions Inc.、University of Maryland；2026. [arXiv:2608.10716](https://arxiv.org/abs/2608.10716)。350+ 小时多场景 agentic、conversational 与 speech-naturalness 三轴正交评测。[arXiv 论文]

<a id="ref-casanova2026"></a>
**[VoiceChat-TTS: A Low-Latency Continuous Speech Synthesis Model for Interactive Agents]** Edresson Casanova, Jaehyeon Kim, Mariana Graterol Fuenmayor, Shehzeen Hussain, Viacheslav Klimkov, Valentin Mendelev, Mikyas Desta, Paarth Neekhara, Piotr Zelasko, Chen Chen, Elena Rastorgueva, Ke Hu, Ankita Pasad, Xuesong Yang, Aya Alja'fari, Rajarshi Roy, Rohan Badlani, Jason Roche, Jason Li, Zhehuai Chen；NVIDIA Corporation；2026. [arXiv:2608.13831](https://arxiv.org/abs/2608.13831)。逐 token 连续 TTS、控制 token 句中打断与打断后 KV cache 保留。[arXiv 论文]

<a id="ref-zhao2026"></a>
**[Towards Better Agents for Multi-Turn User Interaction: The Next User Turn Is More Than Context]** Yiwen Zhao, Zhihao Wen, Yuchen Mao, Mingxuan Jiang, Yihao Hu, Pan Wang, Xin Zhang, Wei Wu；Fudan University、Ant International, Ant Group；2026. [arXiv:2608.17499](https://arxiv.org/abs/2608.17499)。下一轮用户反应对齐前一片段的 FACA 局部信用分配与极性打乱消融。[arXiv 论文]

<a id="ref-wen2026"></a>
**[X2Streaming-TTS: Causal Token-Level Text-to-Speech from Streaming Text with Speech-State Inheritance]** Rime Wen, Zehan Liu, Shawn Qin, Lights Shi, Roy Gan, Hao Wang, Qian Wang；X Square Robot；2026. [arXiv:2608.18661](https://arxiv.org/abs/2608.18661)。causal commitment、跨切段 speech-state inheritance 与 15.8 ms TTFT 评测。[arXiv 论文]

<a id="ref-kimcollapse2026"></a>
**[Why Full-Duplex Speech Models Collapse in Long Conversations]** Yeonju Kim, Bella Godiva, Se Jin Park, Yong Man Ro；KAIST、Kyung Hee University；2026. [arXiv:2610.32349](https://arxiv.org/abs/2610.32349)。长会话退化诊断（首 KV 锚点驱逐与自回声强化）及 IAP / DRP 零重训缓解实验。[arXiv 论文]

<a id="ref-li2026"></a>
**[DuplexLedger: Benchmarking Transactional Memory in Full-Duplex Speech Agents]** Yuxuan Li, Xiangchen Guan, Kunrong Li, Jin Wang, Kaiwen Luo, Yang Xiao, Yufei Guo, Zhisheng Chen, Liang Lin, Kun Wang；Nanyang Technological University、Peking University、Beijing University of Technology 等；2026. [arXiv:2610.27581](https://arxiv.org/abs/2610.27581)。1,094 会话事务记忆基准、ACT-Mem latest-value 修订增益与打断停止延迟权衡。[arXiv 论文]

<a id="ref-chen2026"></a>
**[DIVE: Benchmarking Full-Duplex Interaction with Visual Engagement in Continuous Streams]** Yuhang Chen, Guangyue Liu, Shilong Liu；Huazhong University of Science and Technology、Princeton University；2026. [arXiv:2610.28405](https://arxiv.org/abs/2610.28405)。连续流参与决策、响应时间窗命中率（≤53.77%）与进行中改口（ORA）分轴评测。[arXiv 论文]
