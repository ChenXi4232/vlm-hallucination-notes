---
title: Token / Logit 反事实
tags:
  - Token-level
  - Logit-level
  - Counterfactual
---

# Token / Logit 反事实

## 核心问题

在对象或属性 token 出现前，模型的候选分布是否真正随视觉输入变化？

$$
\Delta z_t(w)=z_t(w\mid I_{real},x,y_{<t})-z_t(w\mid I_{cf},x,y_{<t})
$$

其中 (I_{cf}) 可以是空白图像、无图分支、对象删除图、属性替换图或 mismatched image。不同反事实对应不同因果问题，不能混为统一的“language prior”。

## 关键阅读

- [VCD](../papers/vcd.md)：以固定共同前缀比较原图与噪声图，解耦候选 mask 与差分权重。
- [HalLoc](../papers/halloc.md)：将分类型监督检测器作为原始 log-prob 的对照。固定回答和前缀做图像干预，检查检测分数的视觉条件贡献。
- [VisER](../papers/viser.md)：对象状态与视觉 token readout、生成前缀嵌入分别打分；适合事后检测对照，需另固定前缀验证视觉依赖。
- [LEAD](../papers/lead-entropy-aware-decoding.md)：逐步熵决定潜在或离散解码；比较静态图像锚点、等预算及停止规则单因素。

- [HallusionBench](../papers/hallusionbench.md)：以固定问题的原图、编辑图、无图对照测行为，再在共同前缀比较词级 logit。
- [PatchGate](../papers/patchgate.md)：v2 从常规 prefill 的图像位置读出对象清单，联合双向 logits 编辑和图像贡献门控。
- [Risk-aware Selective Prompting](../papers/risk-aware-selective-prompting.md)：用层级隐藏状态估计输入风险，只对高风险样本追加视觉描述提示。
- [Same Attention, Different Truths](../papers/same-attention-different-truths.md)：对高注意视觉区域做 Logit-Lens 一致性检查，并按 mask 反事实分型。
- [VISOR](../papers/visor.md)：用 real/null-image logit margin 分解属性判断，区分方向、margin 与 SNR。
- [M3ID](../papers/m3id.md)：有图/无图分布差异与 mutual-information decoding。
- [Self-Introspective Decoding](../papers/self-introspective-decoding.md)：基于 least-important visual tokens 的对比分支。
- [Curing Semantic Drift](../papers/curing-semantic-drift.md)：top-k candidates 的视觉重排与 selection failure。
- [MARINE](../papers/marine-image-grounded-guidance.md)：外部 detector/tagger prompt 与双分支 logit guidance。

## 最小实验记录

| 层面 | 必须保存 |
|---|---|
| Token | token id、字符跨度、对象 claim、hallucination label |
| Distribution | chosen logit/prob/rank、entropy、top-k candidates |
| Counterfactual | real/blank/no-image/edited image 的差分 |
| Quality | recall、coverage、caption length、循环率 |

!!! warning "解释边界"
    较大的 real-vs-blank logit gap 说明“输入条件改变了输出分布”，但不保证改变来自正确视觉证据；视觉编码器也可能稳定地读错属性或对象。

SADT、VISOR 与 PatchGate 都进一步说明：视觉依赖的**方向、语义质量和最终 verbalization**比绝对强度更重要。前两者检查所读视觉语义和 real/null 增量方向；PatchGate 则暴露“内部可读但未说出”与“证据弱却被说出”的双向缺口。

## 首步证据复用

[FLB](../papers/first-logit-boosting.md) 不增加模型forward，适合作为低开销基线；The-only消融表明语言形式可能解释大部分收益。参见[CVPR问题—证据比较矩阵](../venues/vision.md#cvpr)。
