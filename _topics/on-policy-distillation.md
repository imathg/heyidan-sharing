# 在线蒸馏 OPD：抗遗忘、能力合并与训练失效

理解 OPD 的学生采样、OPSD 的特权信息和师生匹配，可以先读 [《OPD 与 OPSD：学生采样、特权信息与抗遗忘边界》](../../briefs/on-policy-distillation/)。它从 OPSD 原论文的双条件策略出发，再比较 current-student refresh 与 initial-student cache、抗遗忘观察、高概率 token 匹配和 loss 下降却没有效果的情形，说明 on-policy rollout 何时是优势、何时会把低匹配 pair 推得更离 teacher。

## 为领域模型继续叠加能力

[《用 OPD 给领域后训练模型继续叠加能力：组件已有先例，组合仍待验证》](../../briefs/capability-merge-distillation/) 面向已有业务模型的增量训练：从当前领域模型继续，还是回到通用后训练模型重新合入能力？文章按学生起点和旧能力保留方式比较先例；完整组合与两条路径的直接对比仍待验证。

## 区分学生离域、教师偏差与训练控制问题

[《OPD 失效诊断：学生离域、教师偏差与旧轨迹》](../../briefs/opd-training-pathologies/) 适合训练已经运行、但曲线与任务效果脱节时阅读。它先检查 rollout 是否该持续刷新，再把 feedback loop 拆成 signal-to-update 的 conversion 与 update-to-rollout 的 broadcast，区分 student state 覆盖、teacher 差分、learning signal 衰减和算力口径。训练曲线能下降，不代表下一轮 rollout 或端到端 compute 已经变好。

## 采样多遍复用、单步目标解耦与多专家跨深度合并

[《OPD 与多专家合并的三个机制修正：轨迹多遍复用、局部目标解耦与跨深度融合》](../../briefs/opd-target-projection-and-mopd/) 面向需要压低采样开销、细化逐 token 目标或把多个同源 RL 专家合回单一学生的阶段。它从 OPD `0.98` 的跨批梯度余弦与锚定多遍重算出发，拆开 on-policy 正向修正的 `exp(-a)` 尾界、语义类内残差、`Q2` 分叉点续写倾斜与特权步级信念折现，再比较同构多专家合并中的离线权重合并热启、已验证正例负优势折半与高损中间层动态融合。

四篇分别用于理解基础机制、选择增量叠加路径、排查训练失稳和升级采样/目标/多专家合并算子；第一篇回答 OPSD 与特权风格差是什么，第三篇排查训练闭环何处失真，第四篇给出单教师提效与同源多专家 MOPD 的具体改造项。
