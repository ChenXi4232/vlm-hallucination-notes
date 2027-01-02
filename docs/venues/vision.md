---
title: CVPR / ICCV / ECCV
tags:
  - CVPR
  - Vision conference
---

# CVPR / ICCV / ECCV

- [Devils in Middle Layers](../papers/devils-in-middle-layers.md) · CVPR 2025 主会，中层视觉注意力诊断、对象检测和推理干预。
- [VCD](../papers/vcd.md) — CVPR 2024 主会，原图与噪声图的词级对比解码。
- [HallusionBench](../papers/hallusionbench.md) — CVPR 2024 主会，用原图、编辑图和无图问答做分组视觉诊断。
- [HalLoc](../papers/halloc.md) — CVPR 2025 主会，分类型词级定位与独立视觉文本检测。
- [OSI-Bench](../papers/osi-bench.md) — CVPR 2026 主会，用度量真值和分步几何提示分解空间任务误差。
- [FINER](../papers/finer.md) — CVPR 2026 主会，以同图单项文本替换测试细粒度幻觉，并用正负查询 DPO。
- [MIOH](../papers/mioh.md) — CVPR 2026 主会，组织多图对象、计数、属性和关系评测，核对同图逐张作答与联合输入。
- [LEAD](../papers/lead-entropy-aware-decoding.md) — CVPR 2026 主会，用 token 熵门控潜在嵌入解码；重点核对等生成预算和代码中的锚点实现。
- [Reallocating Attention](../papers/reallocating-attention.md) — CVPR 2026主会，长推理模型中的head输出增益；理论与归因位置需额外审计。
- [AdaIAT](../papers/adaiat.md) — CVPR 2026，以离线对象级注意统计门控并增强已生成文本注意。
- [HulluEdit](../papers/hulluedit.md) — CVPR 2026，以在线正交子空间分解编辑顶层hidden state。
- [Attention-Space Contrastive Guidance](../papers/attention-space-contrastive-guidance.md) — CVPR 2026 Findings，以注意力空间对比分支实现低开销解码 guidance。
- [CausalLens](../papers/causallens.md) — CVPR 2026，以敏感度筛选和多头因果干预缓解幻觉。
- [VES-RFT](../papers/ves-rft.md) — CVPR 2026，以视觉证据熵差和可验证奖励做 GRPO 微调。
- [PAS](../papers/pas-prelim-attention-score.md) — CVPR 2026，以 prelim attention 做对象词级幻觉检测。
- [Same Attention, Different Truths](../papers/same-attention-different-truths.md) — CVPR 2026，以 Logit-Lens 检查高注意区域的证据语义。
- [M3ID](../papers/m3id.md) — CVPR 2024。
- [OPERA](../papers/opera.md) — CVPR 2024 Highlight。

视觉会议中的方法通常更强调 image grounding、caption benchmark 和视觉工具，但仍需检查是否把 CLIP/detector 类别先验误当成 LVLM 内部机制。

## CVPR 主题阅读路径与比较矩阵 {#cvpr}

先明确问题和评测单位，再选择方法；以下比较来自已链接Note及其中原文表号，不按不同实验设置下的分数给论文排名。主会、Findings和Workshop分别登记；Findings不视为CCF目录所称主会正式长文。

| 问题 → 阅读顺序 | 方法族 | 已有证据 | 必查局限 | 可复现基线 / 关系依据 |
|---|---|---|---|---|
| 中层视觉增益能否保留真实对象 → [Devils in Middle Layers](../papers/devils-in-middle-layers.md) → [Reallocating Attention](../papers/reallocating-attention.md) | 单分支注意力编辑 | CVF Table 2 显示 CHAIR 降低且 F1 近似持平；arXiv v3 Table 12 显示更强增益牺牲 F1 | 图像键注意力是代理，需检验长度、对象召回与层切片端点 | 共享 CHAIR 与图像注意力编辑问题；分别从两篇正文的缓解实验核对强度与位置 |
| 扰动图能否改善原图预测 → [VCD](../papers/vcd.md) → [M3ID](../papers/m3id.md) | 图像条件对比解码 | VCD Table 1 的 F1、precision、recall；公开代码可核候选 mask | 噪声破坏语义，负例误报可增加，两个分支有额外成本 | 同一问题为词级视觉条件重排，PatchGate Table 3 直接比较两者 |
| 同题换图能否可靠改答 → [HallusionBench](../papers/hallusionbench.md) → [FINER](../papers/finer.md) | 图像反事实 / 文本最小对 | HallusionBench Table 2 的 qAcc 与 aAcc，FINER Table 1 的成对准确率 | 题组长度、无图拒答和编辑伪迹 | 同属成对事实核验，干预轴不同。可复用原图/编辑图/无图和输入不变对照 |
| 哪些词出错、错在哪里 → [HalLoc](../papers/halloc.md) → [PAS](../papers/pas-prelim-attention-score.md) | 监督 span 检测 / attention 分数 | HalLoc Tables 4、6，分类型 F1 及生成器 log-prob 对照 | 合成构数、稀疏类别、双向上下文与自然迁移 | 相同问题为对象词定位；在同图同 span 上比较独立检测、log-prob 和 PAS |
| 空间失分来自定位、自运动还是计算 → [OSI-Bench](../papers/osi-bench.md) → [MIOH](../papers/mioh.md) | 度量 oracle / 多图条件 | OSI-Bench Tables 3–4，两种输入消融 | 公式和额外真值改变任务，近零计分随版本 | 同属空间误差诊断，数据与任务不同。本矩阵采用同题 oracle 对照 |
| 固定图像后能否拒绝单个错项 → [FINER](../papers/finer.md) → [ROHE](../papers/removed-object-hallucination-odpo.md) | 文本最小对 / 视觉删除 | FINER Table 1 成对准确率、Table 4 正负训练消融 | 文本可预测性、选项解析、训练分布 | 两者共享存在性问题，反事实轴不同。FINER §4.2 直接对照 OPA-DPO |
| 同样的对象信息能否跨图正确归属 → [MIOH](../papers/mioh.md) → [THRONE](../papers/throne.md) | 跨图选择题 / 开放描述 | MIOH Table 2 分层，Figure 5 同图逐张对照 | 逐图改变调用数和提示，MCQ 不能替代自由生成覆盖 | MIOH §2 引用 THRONE，作为不同评测单位比较。可先复用逐图 OR |
| 高熵阶段如何改变下一步输入 → [LEAD](../papers/lead-entropy-aware-decoding.md) | token 熵门控与 embedding 混合 | Table 1 锚点强度、Table 2 任务结果 | 图像特殊词是静态词向量；公开实现与论文锚点、门限及停止条件存在差异 | 与 Reallocating 共享长推理幻觉问题，干预位置不同 |
| 层深分工是否可靠 → [AdaIAT](../papers/adaiat.md) → [Reallocating Attention](../papers/reallocating-attention.md) | 历史attention / head output增益 | Reallocating Table 1任务收益、Table 2非加性消融、Supplement Table 2时延 | 视觉mass不是功能真值；投影后reshape不是原始head；无caption Recall证据 | 本站按相同控制问题组织，不宣称互引或算子相同 |
| 长输出对象错误 → [M3ID](../papers/m3id.md) → [FLB](../papers/first-logit-boosting.md) | 对比解码 / 首步logit回注 | FLB Tables 1–3同报幻觉、recall与长度 | The-only、β-only、greedy掉覆盖 | FLB直接比较M3ID；Table 1–2 |
| 干预应发生在哪 → [OPERA](../papers/opera.md) → [PTI](../papers/prefill-time-intervention.md) | 解码搜索 / prefill KV | PTI Table 1跨三种解码；Supplement Table 9延迟 | PTI Table 5 F1下降，输出缩短 | PTI在beam设置直接比较OPERA；不是相同机制 |
| 对象证据怎样进入表示 → [ICT](../papers/ict.md) → [PTI](../papers/prefill-time-intervention.md) | steering / KV | PTI按模态、位置、K/V做消融 | 同时改变多变量不能只归因于时机 | PTI Related Work引用ICT；实现均需位置对齐 |
| attention是否等于真证据 → [PAS](../papers/pas-prelim-attention-score.md) → [SADT](../papers/same-attention-different-truths.md) | 对象检测proxy / 语义诊断 | 各Note登记对象词级检测与语义证据 | proxy与因果使用区别、对象词标签 | 本站按相同检测问题组织，不宣称作者互引 |
| 历史文本能否保存视觉证据 → [AdaIAT](../papers/adaiat.md) | 逐层门控 / 逐头attention增强 | CHAIR同时报告F1与Distinct-1；附录给强度崩坏曲线 | 校准标签、位置/重复混淆、错误prefix雪崩 | 与图像attention干预直接比较；Table 1/4/6 |
| 正交子空间能否避免误伤 → [Beyond Global Editing](../papers/beyond-global-editing.md) → [HulluEdit](../papers/hulluedit.md) | 逐样本低秩投影 / 在线逐token收缩 | HulluEdit Table 4组件消融、Supplement Table 9 Recall | 代数保护不等于语义保护；论文—代码gate差异 | 本站按低秩编辑问题组织；不宣称机制等价 |
| 偏好优化数据从哪里来 → [OPA-DPO](../papers/opa-dpo.md) | Training / Alignment | Note登记on-policy偏好数据和比较 | 数据来源、模型policy匹配和recall | 与无需参数训练方法不直接比成本 |

PTI与FLB共享“早期证据如何影响后续输出”的问题，但本轮未发现直接互引，也没有证据证明二者机制等价。AdaIAT与HulluEdit分别增加prefix注意和在线子空间两条路线；阅读时先查主表、失败条件与代码边界。最新论文集、来源与 CVPR 2027 指南核对见 [2027-01-02 核验](../reading-notes/research-atlas-20270102.md)。
