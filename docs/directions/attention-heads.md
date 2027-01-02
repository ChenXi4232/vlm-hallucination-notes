---
title: Attention Head / Path
tags:
  - Attention head
  - Causal pathway
  - Intervention
---

# Attention Head / Path

## 核心问题

- vision-aware head 是否在幻觉发生前失活或被其他路径覆盖？
- 幻觉相关 head 的作用来自 attention routing，还是 value/output 中写入的语义？
- 静态全程缩放为什么容易降低 recall、产生重复或拉长输出？

## 关键阅读

- [Devils in Middle Layers](../papers/devils-in-middle-layers.md) · 检测用视觉注意力比例，干预用 softmax 前图像键分数。层位消融与代码切片端点都需要核对。
- [Reallocating Attention](../papers/reallocating-attention.md)：CVPR 2026长推理head-output增强；主表、联合消融、理论假设与投影位置审计分开登记。
- [AdaIAT](../papers/adaiat.md)：按真实/幻觉对象的历史文本注意统计构造层门控和逐头增益；降低CHAIR且少于图像放大方法的重复，但依赖离线标签校准。
- [HEAL](../papers/heal-synergy-heads.md)：先以 head-output perturbation 排除冗余头，再用视觉/文本四状态分解 synergy 贡献并逐步校准 values；机制对照完整，但墙钟成本显著。
- [Dual-Pathway Circuits](../papers/dual-pathway-circuits.md)：跨五种 VLM 做 activation patching 与定向缩放；v2 更新记录了论文与发布脚本在样本划分上的差异。
- [Mechanisms of Prompt-Induced Hallucination](../papers/prompt-induced-hallucination.md)：定位传播错误 prompt 数量/颜色的早层 PIH heads。
- [PAS](../papers/pas-prelim-attention-score.md)：把对 prelim tokens 的 layer-0 attention 作为轻量对象幻觉检测信号。
- [NOTICE](../papers/notice.md)：用 SIP/STR 分布内语义腐蚀审计 Gaussian-noise patching，并比较 BLIP/LLaVA universal heads。
- [Attention-Space Contrastive Guidance](../papers/attention-space-contrastive-guidance.md)：在注意力分布空间生成退化对比分支，以轻量 guidance 校正解码。
- [CausalLens](../papers/causallens.md)：以梯度敏感度筛选关键 heads，并执行多头因果干预。
- [Role-Break](../papers/role-break-attention-heads.md)：将每个 head 相对自身 faithful source-allocation baseline 的偏离作为统一检测特征。
- [Same Attention, Different Truths](../papers/same-attention-different-truths.md)：说明 attention quantity 本身不能区分 grounded 与 hallucinated object，需要读取高注意区域语义。
- [Modular Attribution & Intervention](../papers/modular-attribution-intervention.md)：组件消融与 hallucination heads。
- [Vision-aware Head Divergence](../papers/vision-aware-head-divergence.md)：有图/无图 head-output divergence。
- [Intervene-All-Paths](../papers/intervene-all-paths.md)：I2I、I2T、T2T 路径的联合识别与干预。
- [OPERA](../papers/opera.md)：summary-token aggregation 与 over-trust penalty。
- [Hallucination Begins Where Saliency Drops](../papers/hallucination-begins-where-saliency-drops.md)：attention×gradient saliency、候选拒绝与局部输出记忆强化。
- [DMAS](../papers/dynamic-multimodal-activation-steering.md)：按 activation difference 选择 heads，并注入动态真值/视觉向量。

## 推荐因果验证

1. 对高分 head、随机 head 与低分 head 做等数量消融。
2. 分开修改 attention weights、head value/output 和 residual contribution。
3. 只在 hallucination onset 前的局部窗口干预。
4. 在原图、空图和对象删除图之间做 head-output activation patching。
5. 同时画 CHAIRi–Recall、CHAIRs–length 和 hallucination–repetition 曲线。
6. 把固定周期 head 分型与 noun-onset/event-triggered 更新做等算力比较。
7. 对基于已生成文本的门控按对象位置、首次/重复提及和prefix污染分层，避免把语言记忆当成新视觉证据。
