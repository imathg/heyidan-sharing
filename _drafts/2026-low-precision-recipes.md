# 4-bit LLM 的精度损失：格式偏置、激活异常值与关键 token

<!-- domain: training-infra -->
<!-- edition_date: 2026-06-21 -->
<!-- revised_date: 2026-09-06 -->
<!-- revision_note: 将不同量化失效机制分开，不再把格式偏置、低熵token和激活异常值视为已验证的统一“尖锐度”规律。 -->

同样使用 4-bit，问题可能发生在不同位置：数值格式带来累积舍入偏置，少量激活异常值扩大量化范围，关键数字或运算符被改写后使推理出错。诊断对象不同，改格式、旋转激活分布和补训练信号就不能当作可互换的修法。

同属 4-bit 路线的工作分布在预训练、QAT、训练后量化和推理各阶段；KV cache 容量压缩与小批量解码加速也一并纳入对照，但这两项解决的是硬件效率问题，不能反推背后的精度损失服从同一机制。

> **先定位误差落在哪个对象上，再选量化修复方法。网格偏置、激活异常值和低熵 token 测量的是三类不同属性，现有材料没有证明它们服从同一个“尖锐度”指标。**

> 正文每条 claim 都带 `[论文]` / `[tech report]` / `[个人实验]` / `[本文归纳]` 四档 tag 之一。tag 体系见 [本站约定](../../meta/#claim-tags)。

<svg viewBox="0 0 760 430" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="六个低精度配方按生命周期位置分布，底部列出尖锐处的三种语言">
  <defs>
    <linearGradient id="lpbg" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0" stop-color="#131922"/>
      <stop offset="1" stop-color="#1a2230"/>
    </linearGradient>
    <marker id="lparrow" markerWidth="9" markerHeight="9" refX="7" refY="4" orient="auto">
      <path d="M0 0 L8 4 L0 8 Z" fill="#5b6a76"/>
    </marker>
  </defs>
  <rect x="0" y="0" width="760" height="430" rx="14" fill="url(#lpbg)"/>
  <text x="380" y="36" text-anchor="middle" font-family="-apple-system,Segoe UI,sans-serif" font-size="19" font-weight="600" fill="#e8eef2">4-bit LLM：不同失效机制与对应修复</text>
  <text x="380" y="60" text-anchor="middle" font-family="-apple-system,Segoe UI,sans-serif" font-size="12.5" fill="#8a96a0">按应用阶段比较配方；分别核对误差来源与硬件收益</text>
  <line x1="140" y1="215" x2="140" y2="90" stroke="#2f3b46" stroke-width="1.5"/>
  <line x1="320" y1="215" x2="320" y2="148" stroke="#2f3b46" stroke-width="1.5"/>
  <line x1="480" y1="215" x2="480" y2="148" stroke="#2f3b46" stroke-width="1.5"/>
  <line x1="620" y1="215" x2="620" y2="90" stroke="#2f3b46" stroke-width="1.5"/>
  <g font-family="-apple-system,Segoe UI,sans-serif">
    <rect x="74" y="90" width="132" height="44" rx="8" fill="#1c2630" stroke="#33414c"/>
    <text x="140" y="110" text-anchor="middle" font-size="13" font-weight="600" fill="#5fd0c8">UFP4</text>
    <text x="140" y="126" text-anchor="middle" font-size="10.5" fill="#8a96a0">换网格几何</text>
    <rect x="74" y="148" width="132" height="44" rx="8" fill="#1c2630" stroke="#33414c"/>
    <text x="140" y="168" text-anchor="middle" font-size="13" font-weight="600" fill="#5fd0c8">Nemotron 3 Ultra</text>
    <text x="140" y="184" text-anchor="middle" font-size="10.5" fill="#8a96a0">NVFP4 + 后训练</text>
    <rect x="254" y="148" width="132" height="44" rx="8" fill="#1c2630" stroke="#33414c"/>
    <text x="320" y="168" text-anchor="middle" font-size="13" font-weight="600" fill="#5fd0c8">ReQAT</text>
    <text x="320" y="184" text-anchor="middle" font-size="10.5" fill="#8a96a0">token-selective 训练</text>
    <rect x="414" y="148" width="132" height="44" rx="8" fill="#1c2630" stroke="#33414c"/>
    <text x="480" y="168" text-anchor="middle" font-size="13" font-weight="600" fill="#5fd0c8">TWLA</text>
    <text x="480" y="184" text-anchor="middle" font-size="10.5" fill="#8a96a0">正交旋转</text>
    <rect x="554" y="90" width="132" height="44" rx="8" fill="#1c2630" stroke="#33414c"/>
    <text x="620" y="110" text-anchor="middle" font-size="13" font-weight="600" fill="#5fd0c8">UltraQuant</text>
    <text x="620" y="126" text-anchor="middle" font-size="10.5" fill="#8a96a0">UE8M0 group scale</text>
    <rect x="554" y="148" width="132" height="44" rx="8" fill="#1c2630" stroke="#33414c"/>
    <text x="620" y="168" text-anchor="middle" font-size="13" font-weight="600" fill="#5fd0c8">ReSET</text>
    <text x="620" y="184" text-anchor="middle" font-size="10.5" fill="#8a96a0">step-entropy 调温</text>
  </g>
  <line x1="56" y1="215" x2="700" y2="215" stroke="#3a4550" stroke-width="2" marker-end="url(#lparrow)"/>
  <g font-family="-apple-system,Segoe UI,sans-serif">
    <circle cx="140" cy="215" r="5" fill="#5fd0c8"/>
    <circle cx="320" cy="215" r="5" fill="#5fd0c8"/>
    <circle cx="480" cy="215" r="5" fill="#5fd0c8"/>
    <circle cx="620" cy="215" r="5" fill="#5fd0c8"/>
    <text x="140" y="238" text-anchor="middle" font-size="12" fill="#c2ccd4">预训练</text>
    <text x="320" y="238" text-anchor="middle" font-size="12" fill="#c2ccd4">QAT</text>
    <text x="480" y="238" text-anchor="middle" font-size="12" fill="#c2ccd4">训练后量化</text>
    <text x="620" y="238" text-anchor="middle" font-size="12" fill="#c2ccd4">推理</text>
    <text x="708" y="219" text-anchor="start" font-size="11" fill="#6b7785">生命周期</text>
  </g>
  <text x="380" y="288" text-anchor="middle" font-family="-apple-system,Segoe UI,sans-serif" font-size="13" font-weight="600" fill="#f0a868">三类机制测量不同对象，不能直接等同</text>
  <g font-family="-apple-system,Segoe UI,sans-serif">
    <rect x="62" y="306" width="196" height="86" rx="10" fill="#20191320" stroke="#4a3a2c"/>
    <text x="160" y="332" text-anchor="middle" font-size="13" font-weight="600" fill="#f0a868">几何</text>
    <text x="160" y="354" text-anchor="middle" font-size="11" fill="#b9c3cb">E2M1 网格不对称</text>
    <text x="160" y="374" text-anchor="middle" font-size="10.5" fill="#7d8893">UFP4 · 高幅值区欠表示</text>
    <rect x="282" y="306" width="196" height="86" rx="10" fill="#20191320" stroke="#4a3a2c"/>
    <text x="380" y="332" text-anchor="middle" font-size="13" font-weight="600" fill="#f0a868">语义</text>
    <text x="380" y="354" text-anchor="middle" font-size="11" fill="#b9c3cb">low-entropy token</text>
    <text x="380" y="374" text-anchor="middle" font-size="10.5" fill="#7d8893">ReQAT · 数字 / 运算符掉点</text>
    <rect x="502" y="306" width="196" height="86" rx="10" fill="#20191320" stroke="#4a3a2c"/>
    <text x="600" y="332" text-anchor="middle" font-size="13" font-weight="600" fill="#f0a868">分布</text>
    <text x="600" y="354" text-anchor="middle" font-size="11" fill="#b9c3cb">激活 outlier</text>
    <text x="600" y="374" text-anchor="middle" font-size="10.5" fill="#7d8893">TWLA · heavy-tail 限制精度</text>
  </g>
  <text x="380" y="414" text-anchor="middle" font-family="-apple-system,Segoe UI,sans-serif" font-size="10.5" fill="#5b6a76">格式、激活与输出 token 的误差需要分别检验</text>
</svg>

*图：六个配方按应用阶段排列；底部区分数值格式、输出 token 与激活分布三类失效机制，不将它们视为同一个量。*

<a id="同一个损伤-三种语言"></a>

## 三类精度损失，发生在不同对象上

三篇代表工作分别从数值网格、输出 token 和激活分布切入：

| 层 | 工作 | 损伤描述 |
|---|---|---|
| 几何 | [UFP4](#ref-ufp4) | E2M1 的可表示值间距不等，高幅值区系统性欠表示 |
| 语义 | [ReQAT](#ref-reqat) | low-entropy token（数字、运算符）被量化噪声放大成级联错误 |
| 分布 | [TWLA](#ref-twla) | heavy-tailed 激活 outlier 把激活钉在高精度 |

`[论文]` [UFP4](#ref-ufp4) 分析 NVIDIA/AMD 硬件使用的 E2M1（FP4）格式：可表示值之间间距不等，量化时会产生系统性的负向舍入误差（论文称为 shrinkage bias）。这一偏置逐层乘性累积，训练中常用的随机 Hadamard 变换（Random Hadamard Transform，RHT）还会进一步放大它，进而导致既有 E2M1 训练配方失稳。问题落在格式的网格几何上。

`[论文]` [ReQAT](#ref-reqat) 检查的是输出 token 分布：把权重、激活与 KV cache 全部量化到 4-bit 后，错误集中在数字、运算符等 low-entropy token 上。模型在这些位置原本几乎没有不确定性，一旦被量化噪声改写预测结果，就会触发后续推理的级联错误。问题落在分布最尖锐的那批 token 上。

`[论文]` [TWLA](#ref-twla) 看的是激活值的分布形态：长尾（heavy-tailed）分布中少数 outlier 撑大了量化范围，迫使既有方法把激活留在高精度，限制了端到端加速。问题落在激活分布的长尾上。

`[本文归纳]` 这些结果支持按失效位置选择修法，不支持把三种测量直接等同。token 熵描述输出分布的不确定性，激活异常值描述张量中的数值范围，网格偏置描述数值格式与舍入误差；不能由其中一项推算另外两项。

<a id="把精度预算挪到尖锐处的四种机制"></a>

## 对应修法：改格式、旋转分布、细化scale或补训练

| 机制 | 代表 | 做法 |
|---|---|---|
| 换网格几何 | [UFP4](#ref-ufp4) | 用均匀 4-bit（E1M2/INT4）替代非均匀 E2M1，对训练中的三个 matmul 均做 RHT，只对梯度做 stochastic rounding |
| 旋转分布 | [TWLA](#ref-twla) | 用 Kronecker 结构的正交旋转把权重重塑为适合三值量化的三峰分布，并借同一旋转在统计上压低激活 outlier |
| 加细 scale 粒度 | [UltraQuant](#ref-ultraquant) | FP4 KV + FP8 query + UE8M0 group scale，利用 CDNA4 的 native scaled-MFMA |
| 偏置训练信号 | [ReQAT](#ref-reqat) | Trace-Aligned QAT 沿同一条推理轨迹对齐关键决策，Selective Entropy Minimization 强化 low-entropy 位置的预测置信度 |

`[论文]` [UFP4](#ref-ufp4) 直接更换数值格式，用均匀 4-bit 网格替代非对称的 E2M1。在 Dense 1.5B、MoE 7.9B、MoE 124B 三个规模的长程预训练中，均匀格式相对 BF16 的训练 loss 退化（BF16-relative loss degradation）均小于强 E2M1 基线。

`[论文]` [TWLA](#ref-twla) 不改动底层编码格式，而是先重塑张量分布：用 Kronecker 结构的正交旋转把权重旋成适合三值量化的三峰分布，同一旋转还在统计意义上摊平激活 outlier，使训练后量化无需重训即可把权重压到 **1.58-bit**、激活降到 **4-bit**。

`[论文]` [UltraQuant](#ref-ultraquant) 处理的对象是 KV cache，目标是缓解长前缀在多轮复用时的显存驻留压力。它对 KV 用 FP4、query 用 FP8、group scale 用 UE8M0，在 AMD CDNA4 上将多轮后段的 P50 首 token 延迟降至原来的 **1/3.47**（全轮次整体降至 **1/2.3**），输出吞吐提升至 FP8 KV 基线的 **1.63 倍**。这组效率收益不能用来证明输出 token 或激活异常值服从同一误差规律。

`[论文]` [ReQAT](#ref-reqat) 针对集中在 low-entropy token 上的精度损失，把训练信号向这些位置倾斜：Trace-Aligned QAT 在同一条 reasoning trace 上反复对齐关键的低熵决策，Selective Entropy Minimization 强化这些位置的预测置信度。在同等训练预算下，它恢复并超过了 BF16 微调精度，同时在 NVIDIA DGX Spark 和 B200 上分别达到 **3.9 倍**与 **3.1 倍**吞吐加速。

## 格式几何本身也是维度

4-bit 并不等价于 E2M1，网格几何本身是一个可检验的设计维度。[UFP4](#ref-ufp4) 在相同 4-bit 预算下对比了非均匀 E2M1 与均匀格式在各数值区间的表示误差及训练稳定性；这一对照限于其所测预训练设置，不能外推为均匀网格对任意权重、激活或输出分布都更优。

同一套 NVFP4 网格到了推理解码端，也会暴露精度与延迟问题。`[论文]` [ReSET](#ref-reset) 同时面对两处瓶颈：量化后 reasoning 准确率下降，以及小批量（small-batch）自回归解码拿不到低精度应有的延迟收益。它按 token 级和 step 级熵在线估计每一步的不确定性并自适应调节解码温度，再配合面向 small-M 的 NVFP4 CUDA-core kernel 补齐延迟表现。跨多个 reasoning 基准与模型规模，其准确率较 NVFP4 基线最高回升约 **2 个百分点**。熵在这里再次充当分配判据：高熵步可以容忍更宽松的采样，低熵步则需收紧温度。

工业级大模型也在直接采用 NVFP4 预训练。`[tech report]` [Nemotron 3 Ultra](#ref-nemotron3)（总参数 550B、激活参数 55B 的混合 Mamba-Attention MoE）在 20T token 预训练阶段即使用 NVFP4，后训练依次串联 SFT、RL 和多教师在线蒸馏（MOPD），自报推理吞吐约为同类公开 LLM 的 **6 倍**，且已开源权重与训练配方。不过公开摘要未提供归因消融，只能确认低精度预训练与这套后训练管线可以配合落地，不能单独断定量化损失是由 MOPD 追回的。

<a id="四个正交维度"></a>

## 配方对照：应用阶段、张量、格式与修复方法

`[本文归纳]` 把六个方案放进同一张表，按应用阶段、量化张量、数值格式与配套方法做横向对照：

| 方案 | 应用阶段 | 量化张量 | 格式 | 修复或效率方法 |
|---|---|---|---|---|
| [UFP4](#ref-ufp4) | 预训练 | weight+activation+gradient | 均匀 INT4/E1M2 | 换网格 + RHT |
| [Nemotron 3 Ultra](#ref-nemotron3) | 预训练 | weight+activation | 非均匀 NVFP4 | SFT / RL / MOPD 后训练 |
| [ReQAT](#ref-reqat) | QAT | weight+activation+KV | FP4 | token-selective 训练信号 |
| [TWLA](#ref-twla) | 训练后量化 | weight+activation | ternary + INT4 | 正交旋转 |
| [UltraQuant](#ref-ultraquant) | 推理（KV cache） | KV | 非均匀 FP4 | UE8M0 group scale |
| [ReSET](#ref-reset) | 推理（解码） | weight+activation | 非均匀 NVFP4 | step-entropy 调温 |

横向对比时需要注意两层边界：一是各阶段汇报的指标不同——预训练看相对 BF16 的 loss 差距，QAT 看下游推理准确率，推理方案看首 token 延迟或解码吞吐，不能脱离原实验直接比数字；二是这四列既未穷尽全部低精度方案，也并非彼此独立，格式选择受硬件指令、张量分布和训练方式共同制约，表中的空白组合只有在明确了硬件可实现性与待修误差后才值得检验。

## 边界：低精度之外的效率杠杆

`[tech report]` [DeepSeek-V4](#ref-deepseekv4)（DeepSeek-AI，2026）适合作为边界对照。这个总参数 1.6T、激活参数 49B 的 MoE 模型将上下文推到 100 万 token，单 token 推理 FLOPs 降至前代的 **27%**、KV cache 降至 **10%**。这些效率收益主要来自 Compressed Sparse Attention、Heavily Compressed Attention 等注意力与 KV 架构压缩，数值精度在这份报告里并非主轴。推理提效有多条路径，数值格式只是其中一个杠杆，注意力架构压缩是另一个。

低精度 kernel 这一杠杆本身也能跨模态迁移。`[论文]` [Ideogram 4.0 的 fused INT8 GEMM](#ref-int8dit)（Ideogram，Asaria et al. 2026）在消费级 GPU 上对图像 diffusion transformer 做 W8A8，单次 GEMM 比 bf16 快 **2.8 到 4.2 倍**，1024px 出图比 FP8 基线快约 **9.5%**，反量化输出与 bf16 余弦相似度为 1.0，画质指标无可测退化。自回归 LLM 与图像 DiT 的生成过程不同，但底层线性层同样受低精度 GEMM kernel 驱动，说明这条优化主线不限于语言模型。

## 开放问题

`[本文归纳]` 现有材料还留下三个待验证的问题：

其一，能否在同一模型与数据上联合测量格式舍入偏置、token 熵和激活异常值，比较三者对精度损失的独立解释力？现有实验还不足以把它们归约为单一的“尖锐度”（sharpness）指标。

其二，数值格式与修复算子怎样耦合？[UFP4](#ref-ufp4) 的均匀网格与 RHT 配套生效，[TWLA](#ref-twla) 的正交旋转也是围绕三值权重与低比特激活设计的；两者之间需要联合消融，不能默认彼此正交。

其三，[Nemotron 3 Ultra](#ref-nemotron3) 将低精度预训练和后训练蒸馏串联在同一管线中。蒸馏究竟改善了哪些能力、其中多少可归因于量化损失的恢复，仍需匹配训练预算的消融对照，不能仅凭管线串联就断定后训练修复的正是前端量化引入的那批误差。

## Reference

<a id="ref-ufp4"></a>
**[Rethinking Shrinkage Bias in LLM FP4 Pretraining: Geometric Origin, Systemic Impact, and UFP4 Recipe]** Qian Zhao, Kunlong Chen, Changxin Tian et al.，蚂蚁集团 Ling Team，2026. [arXiv:2606.20381](https://arxiv.org/abs/2606.20381)。本文用到它的 shrinkage bias 几何成因，以及均匀 4-bit 格式 + RHT + 梯度 stochastic rounding 的配方。`[arxiv 论文]`

<a id="ref-nemotron3"></a>
**[Nemotron 3 Ultra: Open, Efficient Mixture-of-Experts Hybrid Mamba-Transformer Model for Agentic Reasoning]** NVIDIA，2026. [arXiv:2606.15007](https://arxiv.org/abs/2606.15007)。本文用到它组合采用 NVFP4 预训练与 MOPD 等后训练的报告；未据此确认量化损失的恢复量。`[tech report]`

<a id="ref-reqat"></a>
**[ReQAT: Achieving Full-Precision Reasoning Accuracy with 4-bit Floating-Point Quantization-Aware Training]** Janghwan Lee, Sihwa Lee, Jungwook Choi et al.，韩国 Hanyang University AIHA Lab，ICML 2026. [arXiv:2606.15682](https://arxiv.org/abs/2606.15682)。本文用到它的 low-entropy token 失效定位，以及 Trace-Aligned QAT + Selective Entropy Minimization。`[arxiv 论文 / 同行评审]`

<a id="ref-twla"></a>
**[TWLA: Achieving Ternary Weights and Low-Bit Activations for LLMs via Post-Training Quantization]** Zhixiong Zhao, Zukang Xu, Xing Hu, Dawei Yang et al.，Houmo AI，2026. [arXiv:2606.13054](https://arxiv.org/abs/2606.13054)。本文用到它的 Kronecker 正交旋转压制激活 outlier，以及 1.58-bit 权重 + 4-bit 激活。`[arxiv 论文]`

<a id="ref-ultraquant"></a>
**[UltraQuant: 4-bit KV Caching for Context-Heavy Agents]** Inesh Chakrabarti, David Limpus et al.，AMD（含 UCLA / Purdue 实习），2026. [arXiv:2606.20474](https://arxiv.org/abs/2606.20474)。本文用到它的 FP4 KV + FP8 query + UE8M0 group scale，以及 CDNA4 上的 TTFT / 吞吐数据。`[arxiv 论文]`

<a id="ref-reset"></a>
**[ReSET: Accurate Latency-Critical NVFP4 Reasoning via Step-Aware Temperature Scaling]** Sihwa Lee, Janghwan Lee, Jungwook Choi et al.，Hanyang University + Xenoscube，2026. [arXiv:2606.13233](https://arxiv.org/abs/2606.13233)。本文用到它的 step-entropy 自适应调温 + small-M NVFP4 CUDA kernel。`[arxiv 论文]`

<a id="ref-int8dit"></a>
**[Realizing Native INT8 Compute for Diffusion Transformers on Consumer GPUs: A Fused INT8 GEMM Kernel for Ideogram 4.0]** Ali Asaria, Tony Salomone, Deep Gandhi，Ideogram，2026. [arXiv:2606.14598](https://arxiv.org/abs/2606.14598)。本文用作跨域对照：低精度 kernel 这个维度在图像 DiT 上同样成立。`[arxiv 论文]`

<a id="ref-deepseekv4"></a>
**[DeepSeek-V4: Towards Highly Efficient Million-Token Context Intelligence]** DeepSeek-AI，2026. [arXiv:2606.19348](https://arxiv.org/abs/2606.19348)。本文用作边界对照：长上下文效率主要来自注意力架构压缩这一杠杆。`[tech report]`
