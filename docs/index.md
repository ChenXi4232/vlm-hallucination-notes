---
title: VLM Hallucination Research Atlas
description: 机制导向、证据约束、面向可复现实验的 VLM 幻觉研究知识库
hide:
  - toc
---

<div class="kb-hero" markdown>
<span class="kb-eyebrow">MECHANISM-FIRST RESEARCH KNOWLEDGE BASE</span>

# 追踪幻觉，直到<em>视觉证据</em>断裂的位置

围绕 VLM/LVLM hallucination 的解释、检测与缓解，组织 token、attention head、representation 与 logit 层面的论文证据，并将每篇论文转化为可比较、可复现的研究资产。

<div class="kb-actions">
  <a class="kb-button primary" href="papers/">浏览论文库 →</a>
  <a class="kb-button" href="research-map/">查看研究版图</a>
  <a class="kb-button" href="guides/paper-card/">新建 Deep Paper Note</a>
</div>
</div>

<div class="stat-grid">
  <div class="stat-card"><strong>53</strong><span>Deep Paper Notes</span></div>
  <div class="stat-card"><strong>5</strong><span>核心研究方向</span></div>
  <div class="stat-card"><strong>4</strong><span>干预层级</span></div>
  <div class="stat-card"><strong>53 / 53</strong><span>官方图/缺图说明 + 实验登记</span></div>
</div>

## 研究入口

<div class="atlas-grid">
  <a class="atlas-card" href="directions/token-logit/">
    <span class="index">01 · TOKEN</span>
    <h3>Token / Logit 反事实</h3>
    <p>真实图像、空白图像与反事实图像下的候选分布差异。</p>
  </a>
  <a class="atlas-card" href="directions/attention-heads/">
    <span class="index">02 · HEAD</span>
    <h3>Attention Head / Path</h3>
    <p>定位视觉敏感头、语言先验路径与生成阶段中的异常作用。</p>
  </a>
  <a class="atlas-card" href="directions/representation/">
    <span class="index">03 · STATE</span>
    <h3>Representation / Activation</h3>
    <p>残差流、MLP、KV 与低秩编辑中的幻觉表征和可控方向。</p>
  </a>
  <a class="atlas-card" href="directions/evaluation/">
    <span class="index">04 · AUDIT</span>
    <h3>Evaluation / Trade-off</h3>
    <p>同时审计 CHAIR、POPE、recall、覆盖率与生成退化。</p>
  </a>
</div>

## 当前研究主线

```mermaid
flowchart LR
    A[反事实图像输入] --> B[Token / Head / Logit 诊断]
    B --> C{幻觉风险}
    C -->|低风险| D[原始解码]
    C -->|高风险| E[候选重排或局部干预]
    D --> F[质量与 Recall 审计]
    E --> F
```

!!! note "阅读原则"
    视觉依赖不等于事实正确，attention weight 也不等于因果贡献。本知识库要求每篇论文同时记录：核心假设、可执行实现、benchmark/metric、baseline 价值、反事实启发与审稿风险。

## 最近接入

- [Devils in Middle Layers](papers/devils-in-middle-layers.md) · CVPR 2025 主会。中层图像注意力干预、CHAIR 与对象 F1 的强度权衡。
- [2027-01-02 来源核验](reading-notes/research-atlas-20270102.md) · JMLR 新页和扩散、多实例绑定、视频证据候选。
- [VCD](papers/vcd.md)：CVPR 2024 主会，原图与噪声图双路解码，核对负类误报及官方代码默认值。
- [2026-12-26 来源核验](reading-notes/research-atlas-20261226.md)：JMLR 新页、CVPR 官方审稿培训和近期视觉反事实候选。
- [HallusionBench](papers/hallusionbench.md)：CVPR 2024 主会，对照原图、编辑图与无图，区分逐题和同题组可靠性。
- [PatchGate v2](papers/patchgate.md)：常规 prefill 构造清单，单列新引入的错误对象与 POPE 负类误报。
- [2026-12-19 来源核验](reading-notes/research-atlas-20261219.md)：JMLR 新论文页、PatchGate 版本变更与近期预印本候选。
- [HalLoc](papers/halloc.md)：CVPR 2025 主会，定位对象、属性、关系和场景错误，比较词级检测与生成置信度。
- [2026-12-12 来源核验](reading-notes/research-atlas-20261212.md)：ACCV 正式卷、CVPR 投稿指南和近期视觉反事实候选。
- [OSI-Bench](papers/osi-bench.md)：CVPR 2026 主会，分步补充对象定位和相机运动真值，检查空间误差来源。
- [2026-12-05 来源核验](reading-notes/research-atlas-20261205.md)：正式出版状态与近期关系、绑定、词级检测候选。
- [FINER](papers/finer.md)：CVPR 2026 主会，同图替换一个对象、属性或关系，审计真项保留与错项拒绝。
- [2026-11-28 来源核验](reading-notes/research-atlas-20261128.md)：增量预印本、JMLR 新论文页和 CVPR 投稿日期核对。

- [MIOH](papers/mioh.md)：CVPR 2026 多图评测，分开检查对象存在、计数、属性和关系，并比较同批图像的联合与逐图作答。
- [2026-11-21 来源核验](reading-notes/research-atlas-20261121.md)：复核 CVPR 2024–2026 主会题名及近期来源，登记多图评测的成本与归因边界。
- [LEAD](papers/lead-entropy-aware-decoding.md)：CVPR 2026 熵门控混合嵌入解码；视觉锚点、代码实现与生成预算需分别比较。
- [VisER](papers/viser.md)：EMNLP 2026 事后对象级检测；图像可读性、语境支持和正类口径应分别检查。
- [2026-11-19 来源核验](reading-notes/research-atlas-20261119.md)：EMNLP 正式卷扫描，补交 Beyond the Global Scores 复现审计，更新 Dual-Pathway v2。

- [Reallocating Attention](papers/reallocating-attention.md)：CVPR 2026长推理head-output缩放；任务收益与功能命名、线性理论、投影后归因必须分开解读。
- [2026-10-17来源核验](reading-notes/research-atlas-20261017.md)：补齐CVPR候选，并登记NeurIPS新官方论文页批次；摘要候选尚非精读结论。
- [AdaIAT](papers/adaiat.md)：条件性增强已生成文本注意；CHAIR/F1/D1权衡较好，但依赖COCO对象标签校准。
- [HulluEdit](papers/hulluedit.md)：在线正交低秩编辑；需把代数不干扰与语义不损失分开，并核对代码门控。
- [FLB](papers/first-logit-boosting.md)：首步logits复用；低开销但需区分冠词效应和视觉grounding。
- [PTI](papers/prefill-time-intervention.md)：prefill-only KV编辑；显著CHAIR改善伴随F1和长度代价。

- [HEAL](papers/heal-synergy-heads.md)：用四种视觉/文本反事实状态分解非冗余 heads 的模态贡献，再动态校准 synergy heads；效果明确但完整推理墙钟成本约为 baseline 的 6.22×。
- [PatchGate](papers/patchgate.md)：复用 prefill 的图像位置读取对象清单，编辑对象 logits 并门控弱图像贡献候选。
- [Dual-Pathway Circuits](papers/dual-pathway-circuits.md)：以跨五模型 activation patching 划分 grounding 与 hallucination 双路径，并用 held-out 缩放验证。
- [Prompt-Induced Hallucination](papers/prompt-induced-hallucination.md)：定位图文计数/颜色冲突中传播错误 prompt 的早层 heads。
- [VES-RFT](papers/ves-rft.md)：把有图/无图熵差与可验证正确性组合成 GRPO 训练奖励。
- [PAS](papers/pas-prelim-attention-score.md)：用 layer-0 prelim attention 做单 pass 对象幻觉检测。
- [Pixels Versus Priors](papers/pixels-versus-priors.md)：用 Visual CounterFact 与 PvP steering 控制 pixel/prior 竞争。
- [NOTICE](papers/notice.md)：用 SIP/STR 语义腐蚀替代 Gaussian noise，定位跨任务 universal heads。
- [ROHE 与 oDPO](papers/removed-object-hallucination-odpo.md)：以对象移除图做成对评测和视觉偏好优化。
- [MESA](papers/mesa-mitigating-entangled-steering.md)：以语义解耦约束缓解 steering direction 中的任务内容纠缠，并审计幻觉—通用能力权衡。
- [Risk-aware Selective Prompting](papers/risk-aware-selective-prompting.md)：用校准后的风险估计只为高风险样本追加视觉描述提示。
- [Attention-Space Contrastive Guidance](papers/attention-space-contrastive-guidance.md)：直接在注意力空间构造对比分支，以较低额外开销修正生成分布。
- [CausalLens](papers/causallens.md)：用敏感度定位关键 heads，再执行多头因果干预以增强视觉 grounding。
- [Attention-Guided Switching](papers/attention-guided-switching.md)：用视觉—文本注意力比在 latent perception 与 explicit logic 间动态切换，并联合审计 accuracy、generation steps 与 POPE。
- [HIRE](papers/hire-intermediate-representation-edit.md)：用 Editor 学习 token-specific 表示方向，并由 Router 选择性触发。
- [Hallucination Begins Where Saliency Drops](papers/hallucination-begins-where-saliency-drops.md)：用 attention×gradient saliency 筛选候选并强化局部输出记忆。
- [MARINE](papers/marine-image-grounded-guidance.md)：用外部视觉工具和双分支 logit guidance 补充对象证据。
- [DMAS](papers/dynamic-multimodal-activation-steering.md)：动态检索 truthfulness vector，并结合逐图 visual vector 做 head-level steering。
- [Same Attention, Different Truths](papers/same-attention-different-truths.md)：用高注意视觉区域的 Logit-Lens 语义一致性检测并分型缓解对象幻觉。
- [VISOR](papers/visor.md)：把属性判断分解为视觉增量与 null-image prior，按 margin/SNR 路由修复。
- [Beyond Global Editing](papers/beyond-global-editing.md)：用逐样本动态混合的低秩子空间替代单一 global HalluSpace。
- [Role-Break](papers/role-break-attention-heads.md)：以每个 head 偏离自身 faithful role 的结构化模式检测幻觉。

<p class="source-warning">知识卡包含个人研究解读。标记为“待核对”的条目不可作为最终论文写作中的事实依据，引用前应回查论文原文与公开代码。</p>
