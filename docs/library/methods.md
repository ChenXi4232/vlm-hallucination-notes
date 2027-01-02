---
title: 方法论文
tags:
  - Method
---

# 方法论文

本页是已通过 Deep Paper Note 校验的论文目录；方法细节、主结果、消融与局限只在对应论文页维护。当前共 53 篇，全部带有可追溯的官方方法图或明确来源边界的等价抽象/缺图说明与实验登记。

## Logit / decoding

- [VCD](../papers/vcd.md) — 用原图与噪声图的词表差分重排候选，逐项审计阈值、噪声与负例拒绝。
- [LEAD](../papers/lead-entropy-aware-decoding.md) — 按熵切换输入嵌入和离散解码；静态图像特殊词先验、潜在态与停止条件需独立对照。
- [VisER](../papers/viser.md) — post-hoc 对象存在性检测；融合 logit-lens 图像证据和文本前缀相似度，需按正类口径和上下文重算协议比较。

- [PatchGate](../papers/patchgate.md) — v2 用常规 prefill 构造对象清单，结合 ESI/EDE 与图像贡献门控。
- [DiVE](../papers/dive.md) — 在单次前向内解耦层内视觉证据，构造语言先验参考做对比解码。
- [Attention-Guided Switching (AGS)](../papers/attention-guided-switching.md) — 以视觉—文本注意力比在显式逻辑与潜在感知之间动态路由。
- [Risk-aware Selective Prompting (RSP)](../papers/risk-aware-selective-prompting.md) — 用校准集学习层级风险分数，只在高风险输入上追加视觉描述提示。
- [Same Attention, Different Truths](../papers/same-attention-different-truths.md) — LLCC + HARM + VEED 的分型检测与缓解。
- [VISOR](../papers/visor.md) — 属性 logit signal 分解与机制路由修复。
- [M3ID](../papers/m3id.md) — visual prompt amplification。
- [Self-Introspective Decoding](../papers/self-introspective-decoding.md) — least-important token contrastive branch。
- [Curing Semantic Drift](../papers/curing-semantic-drift.md) — external visual referee 与 dynamic logits calibration。
- [OPERA](../papers/opera.md) — over-trust penalty 与 retrospection-allocation。
- [MARINE](../papers/marine-image-grounded-guidance.md) — 外部 detector/tagger guidance 与双分支 logit 控制。

## Head / path intervention

- [Devils in Middle Layers](../papers/devils-in-middle-layers.md) · 对中层图像键分数做跨头增益，分别记录检测、幻觉下降和对象保留。
- [Reallocating Attention](../papers/reallocating-attention.md) — 按层深和视觉份额分型后增强head输出；不是attention概率守恒搬移。无官方实现commit，功能归因和理论条件仍有缺口。
- [AdaIAT](../papers/adaiat.md) — 用离线真实/幻觉对象注意统计构造逐层门控和逐头增益，条件性增强已生成文本注意。
- [HEAL](../papers/heal-synergy-heads.md) — 以图文四状态反事实分解非冗余 head 的模态贡献，并动态校准 synergy-head visual/text values。
- [VIB-Probe](../papers/vib-probe.md) — 以变分信息瓶颈检测幻觉，并用梯度敏感度定位干预头。
- [ICT](../papers/ict.md) — 图像级与对象级可信头定位及 activation-shift intervention。
- [Dual-Pathway Circuits](../papers/dual-pathway-circuits.md) — 跨五种 VLM 的 activation patching、双路径识别与组件缩放因果验证。
- [Mechanisms of Prompt-Induced Hallucination](../papers/prompt-induced-hallucination.md) — 图文计数冲突中的 PIH heads 与 mean-ablation 修复。
- [PAS](../papers/pas-prelim-attention-score.md) — 以 layer-0 prelim attention 做单 pass 对象幻觉检测。
- [NOTICE](../papers/notice.md) — 用 SIP/STR 语义腐蚀替代 Gaussian noise，定位跨任务 universal heads。
- [Attention-Space Contrastive Guidance (ACG)](../papers/attention-space-contrastive-guidance.md) — 在自注意力分布空间构造对比分支，以一次额外注意力计算校正候选分布。
- [CausalLens](../papers/causallens.md) — 用敏感度筛选头，并以多头因果干预增强视觉证据路径。
- [Role-Break](../papers/role-break-attention-heads.md) — faithful head role residual 与轻量线性 detector。
- [Modular Attribution & Intervention](../papers/modular-attribution-intervention.md) — hallucination head attribution 与 AD-HH/TF-HH。
- [Vision-aware Head Divergence](../papers/vision-aware-head-divergence.md) — VHD 诊断与 VHR 增强。
- [Intervene-All-Paths](../papers/intervene-all-paths.md) — 多因果路径联合干预。
- [Hallucination Begins Where Saliency Drops](../papers/hallucination-begins-where-saliency-drops.md) — attention×gradient 诊断、SGRS 与 LocoRE。

## Representation editing

- [HulluEdit](../papers/hulluedit.md) — 在线构造视觉、反先验与残差正交子空间，在顶层逐 token 执行低秩收缩。
- [MemVR](../papers/memvr.md) — 在中层不确定时向 FFN memory space 动态重注入视觉表征。
- [Locate-then-Sparsify](../papers/locate-then-sparsify.md) — 用双粒度幻觉归因将全层 steering 转为逐层稀疏强度。
- [VES-RFT](../papers/ves-rft.md) — 将有图/无图熵差与对象正确性组合为 GRPO 训练奖励。
- [Pixels Versus Priors](../papers/pixels-versus-priors.md) — Visual CounterFact 与双向 pixel/prior activation steering。
- [MESA](../papers/mesa-mitigating-entangled-steering.md) — 将幻觉方向与内容语义解耦，在保留任务表征的同时执行选择性 steering。
- [Beyond Global Editing](../papers/beyond-global-editing.md) — cluster-specific HalluSpaces 与 per-instance adaptive projection。
- [HIRE](../papers/hire-intermediate-representation-edit.md) — learned Editor、token Router 与可调表示编辑。
- [DMAS](../papers/dynamic-multimodal-activation-steering.md) — 语义动态 truthfulness vector 与逐图 visual vector。

## Benchmark 与 Benchmark-guided training

- [HallusionBench](../papers/hallusionbench.md) — 原图、编辑图与无图条件的同题组对照，可分开报告逐题与组内一致性。
- [HalLoc](../papers/halloc.md) — 幻觉类型与词范围标注，监督检测器可对照生成器状态和独立视觉文本编码。
- [OSI-Bench](../papers/osi-bench.md) — 关系、静态和动态空间问答，拆分盲测、异常尺度与几何对照。
- [FINER](../papers/finer.md) — 单项文本反事实与成对 MCQ，正负查询联合 DPO。核对训练信号、题型分布与选项解析。
- [MIOH](../papers/mioh.md) — 多图对象分层评测，Figure 5 给同图联合与逐图汇总对照。
- [THRONE](../papers/throne.md) — 面向自由生成、类别平衡的对象级 hallucination benchmark。
- [HALVA](../papers/halva.md) — 对象短语级正负对齐与分布保持训练。
- [OPA-DPO](../papers/opa-dpo.md) — 当前策略采样、最小纠错与 image-focused DPO。
- [LPOI](../papers/lpoi.md) — 由对象可见度序列构造 listwise visual preference。
- [CF-VLM](../papers/cf-vlm.md) — 图文双侧反事实与细粒度因果对齐训练。
- [ROHE 与 oDPO](../papers/removed-object-hallucination-odpo.md) — 对象移除成对评测与原图优于移除图的多模态偏好优化。

## Baseline 选择建议

| 研究层级 | 最小 baseline 组 | 主要用途 |
|---|---|---|
| Logit | Vanilla + M3ID/SID + MARINE + RSP + PatchGate | 比较内部反事实、外部视觉 guidance、风险门控与 recall-aware 双向编辑 |
| Head | Vanilla + random-head + PAS/NOTICE + PIH/Dual-Pathway + ACG/CausalLens + AdaIAT/HEAL | 验证检测信号、腐蚀方案、头集合、路径、prefix注意与模态贡献分解 |
| Representation | global vector + PvP + HIRE + DMAS + MESA + HulluEdit/multi-subspace | 拆解学习式、检索式、解耦式、在线低秩与逐样本方向 |
| Dynamic | static intervention + risk-gated intervention | 检查收益是否来自避免全程过强干预 |
| Training | standard DPO/GRPO + oDPO + VES-RFT | 分离训练数据、视觉奖励、verifier 与推理成本 |

## 2026-10-03：初始证据与缓存

- [First Logit Boosting](../papers/first-logit-boosting.md)：首步词表logits复用；需对照β-only和The-only。
- [Prefill-Time Intervention](../papers/prefill-time-intervention.md)：离线对象方向与prefill KV编辑；需审计F1与输出长度。

## 2026-10-10：文本历史与在线子空间

- [AdaIAT](../papers/adaiat.md)：已生成文本可作为视觉信息的语言域代理；必须控制对象位置、重复与错误prefix放大。
- [HulluEdit](../papers/hulluedit.md)：正交投影保护是定义内保证；新模型Recall/AMBER Cover和代码—公式差异必须同时审计。
