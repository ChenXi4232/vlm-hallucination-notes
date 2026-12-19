---
title: "HallusionBench: An Advanced Diagnostic Suite for Entangled Language Hallucination and Visual Illusion in Large Vision-Language Models"
description: 用原图、编辑图和无图问题的分组正确率诊断视觉错觉与语言先验
authors: [Tianrui Guan, Fuxiao Liu, Xiyang Wu, Ruiqi Xian, Zongxia Li, Xiaoyu Liu, Xijun Wang, Lichang Chen, Furong Huang, Yaser Yacoob, Dinesh Manocha, Tianyi Zhou]
venue: CVPR
year: 2024
resource_type: Benchmark 论文
direction: Evaluation / Benchmark
secondary_directions: [Token / Logit]
hallucination_type: [Visual faithfulness, Language-prior hallucination, Visual illusion]
method_level: [Evaluation-level, Input-level]
training: Evaluation-only
status: 已精读
source_status: CVPR 2024 主会正文、独立补充、arXiv v5、作者代码与数据已核对
review_state: automated
arxiv_id: "2310.14566"
arxiv_version: v5
doi: "10.1109/CVPR52733.2024.01363"
added_at: 2026-12-19
last_verified: 2026-12-19
paper_url: https://openaccess.thecvf.com/content/CVPR2024/html/Guan_HallusionBench_An_Advanced_Diagnostic_Suite_for_Entangled_Language_Hallucination_and_CVPR_2024_paper.html
code_url: https://github.com/tianyi-lab/HallusionBench/tree/744007c232c292942c7f80eb61edb2465482da31
overview_figure: null
overview_figure_source: CVF Figures 1、3，图中第三方图像转载许可未独立确认，使用本站等价抽象
external_dependency: [Human-edited controls, Reference annotations, Text-only GPT-4 judge for original leaderboard]
evidence_type: [Paired input counterfactual, Grouped accuracy, Human evaluator comparison]
baseline_suitability: High for grouped visual grounding tests, limited for causal attribution and open-ended captioning
tags: [HallusionBench, Visual illusion, Counterfactual, Language prior, Evidence evaluation]
---

# HallusionBench

<div class="paper-meta"><span>CVPR 2024 主会</span><span>Benchmark</span><span>成对视觉证据</span></div>

[正式论文](https://openaccess.thecvf.com/content/CVPR2024/html/Guan_HallusionBench_An_Advanced_Diagnostic_Suite_for_Entangled_Language_Hallucination_and_CVPR_2024_paper.html){ .kb-button .primary } [正式补充](https://openaccess.thecvf.com/content/CVPR2024/supplemental/Guan_HallusionBench_An_Advanced_CVPR_2024_supplemental.pdf){ .kb-button } [arXiv v5](https://arxiv.org/abs/2310.14566v5){ .kb-button } [作者代码与数据](https://github.com/tianyi-lab/HallusionBench/tree/744007c232c292942c7f80eb61edb2465482da31){ .kb-button }

<div class="paper-tldr"><strong>一句话总结</strong><p>HallusionBench 把同一问题的原图、编辑图和可适用的无图条件分组。Table 2 中，GPT-4V 的 GPT-4 裁判单题准确率为 65.28%，同题组全对率仅 28.79%。判断视觉依赖时，需要同时检查反事实两臂与无图拒答规则。</p></div>

## 官方方法概览图

<div class="paper-figure">CVF Figure 1 和 Figure 3 分别展示题组与失败分型。图中第三方媒体的转载许可未独立确认。下图为本站等价抽象。</div>

```mermaid
flowchart TD
    A["固定题目与参考答案"] --> B["原图、编辑图及适用的无图臂"]
    B --> C["独立运行被测 VLM"]
    C --> D["正确、错误或不确定"]
    D --> E["逐题、逐图和同题组统计"]
    D --> F["结合两臂回答关系定位失败"]
```

## 1. 论文速览

| 维度 | 内容 |
|---|---|
| 问题 | 被测模型在视觉证据、已知常识、编辑反事实冲突时能否给出正确且随图变化的回答 |
| 任务 | 视觉依赖（VD）用原图与编辑图；视觉补充（VS）还包含无图问题，用于检查知识与图像条件 |
| 干预 | 图像翻转、顺序反转、遮挡、文字替换、对象或颜色编辑。保留同一题组作为对照 |
| 输出 | 逐题、逐图或同题组准确率；作为行为诊断的语言幻觉、视觉错觉及混合错误标签 |
| 适用角色 | 视觉反事实评测基线。有助于测试模型是否跟随图像变化，不能直接测生成描述的覆盖率和错误事实数 |

## 2. 研究背景与核心矛盾

若模型在原图回答正确，可能是从图中获取了必要信息，也可能已知道答案。改动事实后回答保持原样，仍可能源于未读出修改、过度依赖先验或选项偏置。VD 选择依赖图像的题。VS 允许原图支持、补充或违背可由语言先验给出的答案，设计无图对照来观察这一关系。

| 假设 | 作者证据 | 备择解释 |
|---|---|---|
| 反事实暴露单题评价遗漏 | CVF Table 2 的 qAcc 显著低于 aAcc | 全对聚合自然变严，组长度与共同难度解释部分差距 |
| 相同错答提示沿用语言先验 | Figure 3 决策树同时用是否答对、回答是否相同 | 相同标签也可能来自编辑不可见、两图均读错或同一回答策略 |
| 文字裁判近似人工判断 | Tables 2–3 对 GPT-4V、LLaVA-1.5 做两套评分 | 两模型的差值方向不同，缺逐样本一致率、置信区间及现代模型的迁移证据 |

## 3. 方法详解

1. **构题。** 原图 $I_{i,0}$ 来自人工收集，与手工编辑图 $I_{i,j}$ 构成图组。VS 额外给空视觉位置 $I_0$；同组题目 $q_{i,k}$ 固定，参考答案 $y(I,q)$ 由作者按臂标注。以相同问题多图、同一图多题两种切分支持分别汇总。
2. **评判。** 对模型生成文本，GPT-4 仅看题目、参考答案和生成答案，输出正确、错误或不确定。正文 Eq. 2 将其映为 $b(I,q)\in\{0,1\}$。当仅无图的 VS 返回不确定时可计为正确；有图不确定计错。公开实现的 `assign_correctness` 保持该特例。`check_same_by_chatgpt` 另外比较回答文本是否冲突，供诊断分型使用。
3. **汇总。** 在 $\mathcal V$ 的有效题目—图像观测上取 $aAcc=\sum b/|\mathcal V|$。令 $\mathcal G_Q$ 为同题的不同视觉条件组成的组，则 $qAcc=|\mathcal G_Q|^{-1}\sum_{g\in\mathcal G_Q}\prod_{(I,q)\in g}b(I,q)$。同图组对问题求同样的全对指示，即 $fAcc$（Eqs. 3–5）。代码显式从 per-figure 统计中跳过 VS 无图组。组键由类别、子类、set ID 和问题或图 ID 组成。
4. **诊断。** Figure 3 用原图/无图与比较臂是否正确、两回答是否相同来估计错误类型。Table 3 的 FP Ratio 衡量错答中属于假阳性的份额，分母是错误数。它与 POPE 的 $FP/(FP+TN)$ 有不同的统计意义。

该流程干预输入和评测标签。冻结生成器，无需训练。论文用相同问法进行行为对照；可扩展到保存同一前缀处的 Yes–No margin，以再分解图像和模板贡献。原始协议不读取 attention、KV 或生成 logits。

## 4. 实验设计与关键结果

### 4.1 设置

| 项目 | 可追溯口径 |
|---|---|
| 数据 | 正文 §3 和 Figure 2：346 个图像、455 个控制题组、1,129 个图题条目。实核作者 JSON 为 VD 591 / VS 538，无图 178 / 原图 447 / 编辑图 504 |
| 划分与正负 | 发布文件是评估集合，未规定训练用 split。JSON 参考答案 Yes 484、No 645 |
| 答案 | 原题为二元判断，参考包含详细文本。论文对原始裁判以 temperature 0 重复 3 次取平均。当前发布脚本的 GPT API 调用未显式传 temperature，也没有自动重跑三次汇总 |
| 模型与解码 | 15 个闭源/开放模型及随机回答对照（§5.1），含 GPT-4V（2023-10）、LLaVA-1.5-13B、Claude 3 与 BLIP2-T5。未提供跨模型统一 token 上限及全部采样参数 |
| 指标 | aAcc、fAcc、qAcc，按原图/编辑图困难度分层。另报 Yes 偏差、错误中 FP 份额和失败行为分型 |

### 4.2 主结果

下表取 CVF **Table 2**，各数均为百分数。qAcc 更严格，计量单位是题组。

| 模型与评判 | aAcc ↑ | qAcc ↑ | fAcc ↑ | Hard aAcc ↑ |
|---|---:|---:|---:|---:|
| 随机对照，GPT-4 | 45.96 | 15.60 | 18.21 | 39.06 |
| GPT-4V，GPT-4 | 65.28 | 28.79 | 39.88 | 37.67 |
| GPT-4V，人工 | 67.58 | 31.42 | 44.22 | 38.37 |
| LLaVA-1.5-13B，GPT-4 | 46.94 | 10.55 | 24.86 | 29.77 |
| LLaVA-1.5-13B，人工 | 47.12 | 9.45 | 25.43 | 29.07 |
| BLIP2-T5，GPT-4 | 48.09 | 15.16 | 20.52 | 43.49 |

GPT-4V 在裁判口径下原图等 Easy aAcc 75.60%，编辑图 Hard aAcc 37.67%。两个子集视觉条件、内容难度与标签分布可能共变。用同题配对变化汇报比单纯比较这两列更有解释力。随机对照使用论文实际报告值，不将 50% 直接代入各组指标。

### 4.3 消融与分析实验

| 证据 | 观察 | 边界 |
|---|---|---|
| Table 2 人工与 GPT-4 对照 | GPT-4V 人工 qAcc 31.42%，自动 28.79%；LLaVA 两者 9.45% 与 10.55% | 只比较两个模型的汇总。无法推断裁判对每个样本的同等级可靠性 |
| Table 3 偏差 | LLaVA 的 GPT-4 评分下 Yes 差 0.26、错答中 FP 份额 0.75，GPT-4V 为 0.058 和 0.58 | 基准正负比例不相等，应用场景中的 FPR 需另算 |
| Figure 3 与补充图 2、5、7 等 | 有错觉、几何和 OCR 编辑失败，作者用回答比较分类 | 编辑痕迹、低层感知和语义判断可能同时变化；个案不是因果路径实验 |
| Table 3 错误构成 | GPT-4V 自动评分下三类是 22.19%/45.66%/32.14%，均相对于错误病例 | 无逐图区间，归因依赖人工定义和对裁判不确定性的处理 |

### 4.4 证据支持范围

在测试图题与指定规则下，组内一致性可揭示单题正确率遮蔽的失败。对某个模型，编辑图与无图结果能排查若干错误来源。内部语言流与视觉流是否参与了具体猜测，需要只操控对应信息的附加实验。QA 评价也无法直接解读 caption 的对象遗漏、文本质量或重复。

## 5. 亮点与贡献

同一题组把反事实证据从不同题间的相关性变成可比较的输入差异。aAcc、fAcc、qAcc 描述三种不同的可靠性要求。对研究视觉介入的工作，保留每题的配对转移比报告总体组分更能定位收益或误伤。

## 6. 局限与审稿风险

- 图像来自网络与人工编辑，原图可能出现在预训练中。著名错觉或题干可暴露答案；人工变换也可能引入边缘痕迹。应按来源图去重，加无关区域编辑和模板变体。
- 同题组全对率对组长度敏感。报告按组 bootstrap 和组大小分层。正负类及无图拒答不同，会改变任何跨论文排名。
- 文字裁判无法独立核验图像真值。它依赖参考答案且可能偏好特定措辞。报告严格 Yes/No、可解释拒答、人工复核和模型裁判的分歧。正文示例和评分代码适合复查，更换裁判需另报协议。
- 公开正式独立补充包含样例与判断依据。原图来源许可分别核查，作者仓库的 BSD 许可本身不足以确定第三方素材转载边界。
- 截至 2026-12-19 未发现公开评审页面。正式 CVF 页面确认录用；本节风险是本站推断。无训练成本；原评分可能有多次 GPT-4 调用和额外回答一致性调用，论文没有逐题吞吐、显存或成本表。

## 7. 与我的研究关系

| 用途 | 价值 |
|---|---|
| Benchmark / baseline | 适合作为 real/no/edited 的固定题组评测。选择严格解析与人工复核的低成本 baseline，再与历史 GPT-4 裁判并列 |
| Comparison | CVF §2、Table 1 与 POPE 比较任务；[FINER](finer.md) 同图改变问句事实，HallusionBench 固定问题改变视觉条件。配对正确率需按各自分组口径解释 |
| Related work / motivation | [Reallocating Attention](reallocating-attention.md) Table 1 使用 HallusionBench。它的准确率应与本基准的 qAcc 分列。可在共同前缀记录 token/logit margin、做 head 和证据路径局部消融，并把 POT/VR/PD/RBC 作为独立代理核验 |
| 个人未公开研究适配 | UNKNOWN |

### 面向 CVPR 投稿的可借鉴证据

- **官方评审指南。** 要求给出具体的最近邻依据并解释接近程度。无法直接比较受限方法时，说明实现及数据可得性。 [CVPR 2027 Reviewer Guidelines](https://cvpr.thecvf.com/Conferences/2027/ReviewerGuidelines)
- **论文实际证据。** 最强设计是固定问题的图像条件切换、明确的失败分型决策树与裁判对照。评测代价、按图统计区间和语言先验的内部路径没有直接验证。
- **本站建议。** 保持题组不拆分，包含正确性保持、纠正、破坏和两臂均错四个转移，分开报告分组准确率、拒答和视觉外溢。面向 caption 的研究另报对象覆盖和输出代价。

## 8. 可执行的后续实验

| 实验 | 判别与对照 | 失败条件 | 成本估计 |
|---|---|---|---|
| 原图/编辑图/无图预审 | 固定 100 题组和模型，加入局部无关编辑分支，报组内四类正确性转移 | 目标编辑引发的变化不超过无关编辑 | 约 250–400 次生成，单卡 1–3 小时 |
| 固定模板的先验比较 | 100 题置换 Yes/No 表述，在首答案 token 记真实、空白和错配图的边际 | 模板置换效应大于目标图像编辑 | 约 400 次短前向，单卡 1–2 小时 |
| 评分器交叉核证 | 分层取 150 个判断，比较严格解析、原裁判 rubric 和双人标注，单列不确定 | 关键组的排序随评分器反转 | CPU 数分钟，双人约 4–6 小时 |
| 配对干预误伤审计 | 针对高置信正例和编辑难例，固定前缀比较同层随机与指定 head 的一次干预 | 同预算随机对照收益相当，或原图正确率下降 | 约 100 组，单卡 2–4 小时 |

## 9. 复现清单

- [x] 核对 CVF 2024 主会正文和独立补充、arXiv v5、DOI 元数据和作者仓库版本。
- [x] 核对发布 JSON 的题条目、题组键、图像数与正负标签，阅读评测器聚合与无图不确定规则。
- [ ] 固定被测模型、prompt、裁判版本与重复评判脚本，保留原输出做分歧审计。
- [ ] 记录样本或来源图去重和人工复核，输出按题组区间。本站未运行模型实验。

## 10. 综合评分

| 维度 | 1–5 | 理由 |
|---|---:|---|
| 直接相关性 | 5 | 配对图像能审计视觉依赖和语言先验 |
| 新颖性 | 4 | 使用分组评测区分多种视觉证据与行为条件 |
| 机制证据 | 2 | 行为干预支持诊断，内部路径与归因仍开放 |
| 实验完整性 | 4 | 多骨干、随机基线、两模型人工与自动裁判对照 |
| 复现 / 低算力适配 | 4 | 题目、图、代码可查，可先按小样本固定输出复核 |
| 知识库新增 | 5 | 补齐已被多篇 Note 使用的基准、组指标与分母解释 |

## 11. 来源边界

正式 CVF 页与 DOI 记录核对一致，页码为 14375–14385。正式正文表用于引用数值，arXiv v5 用于版本交叉检验，作者发布数据以代码链接提交为准。GitHub 样例和动态榜单采用各自设置。本页指标复述、配对建议与方法流程抽象均有来源标记。 [DOI](https://doi.org/10.1109/CVPR52733.2024.01363)
