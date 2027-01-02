---
title: "Devils in Middle Layers of Large Vision-Language Models: Interpreting, Detecting and Mitigating Object Hallucinations via Attention Lens"
title_aliases: [Devils in Middle Layers, Devils-in-Mid]
description: 分析中层图像注意力、对象真假检测与多头引导干预，核对覆盖率和代码层边界
authors: [Zhangqi Jiang, Junkai Chen, Beier Zhu, Tingjin Luo, Yankun Shen, Xu Yang]
venue: CVPR
year: 2025
resource_type: 机制与方法论文
direction: Attention Head / Path
secondary_directions: [Evaluation / Benchmark, Token / Logit]
hallucination_type: [Object hallucination]
method_level: [Head-level, Attention-level]
training: Inference intervention is training-free; detection MLP uses labeled data
status: 已精读
source_status: CVPR 2025 主会正文、arXiv v3 完整附录、IEEE 出版元数据和作者实现已查
review_state: automated
arxiv_id: "2411.16724"
arxiv_version: v3
doi: "10.1109/CVPR52734.2025.02328"
added_at: 2027-01-02
last_verified: 2027-01-02
paper_url: https://openaccess.thecvf.com/content/CVPR2025/papers/Jiang_Devils_in_Middle_Layers_of_Large_Vision-Language_Models_Interpreting_Detecting_CVPR_2025_paper.pdf
code_url: https://github.com/ZhangqiJiang07/middle_layers_indicating_hallucinations/tree/1467fe07fefd4f15ed1ac3560455dff5b53dbc08
overview_figure: null
overview_figure_source: CVF Figure 1 含示例图片，单独转载许可未核，使用本站等价抽象
external_dependency: [Image-token positions, COCO annotations for detector, Eager attention scores]
evidence_type: [Attention and logit-lens readout, Layer intervention, Strength ablation, Probe]
benchmarks: [CHAIR, AMBER]
baseline_suitability: High as head-guided inference intervention with coverage and layer-boundary controls
tags: [Visual attention ratio, SVAR, Logit lens, Head intervention, CHAIR, Object hallucination]
---

# Devils in Middle Layers

<div class="paper-meta"><span>CVPR 2025 主会</span><span>Attention / Logit Lens</span><span>单分支推理</span></div>

[正式正文](https://openaccess.thecvf.com/content/CVPR2025/papers/Jiang_Devils_in_Middle_Layers_of_Large_Vision-Language_Models_Interpreting_Detecting_CVPR_2025_paper.pdf){ .kb-button .primary } [arXiv v3 与附录](https://arxiv.org/pdf/2411.16724v3){ .kb-button } [作者代码](https://github.com/ZhangqiJiang07/middle_layers_indicating_hallucinations/tree/1467fe07fefd4f15ed1ac3560455dff5b53dbc08){ .kb-button }

<div class="paper-tldr"><strong>一句话总结</strong><p>该工作分开读图像注意力、词汇语义与对象 token 的 logit 贡献，再在中层推理时增强图像键位置。在 7B、512 token 上限设置，CHAIRs 53.0→25.0，F1 76.7→76.1。继续加大强度后 F1 降到 49.3，说明必须并报内容保留。</p></div>

## 官方方法概览图

<div class="paper-figure">CVF Figure 1 总结作者对图像证据传播的解释。图中示例素材转载权限未单独核验，下图为本站等价抽象。</div>

```mermaid
flowchart TD
    A["生成前缀与图像 token"] --> B["逐层逐头读取图像注意力"]
    B --> C["VAR 特征与对象真假检测"]
    B --> D["选定中层，取图像键分数"]
    D --> E["跨头绝对值均值加入分数"]
    E --> F["Softmax 与单路解码"]
```

## 1. 论文速览

| 项目 | 内容 |
|---|---|
| 目标 | 描述生成时的对象幻觉，包含注意力观测、对象 token 检测和推理缓解 |
| 关键中间量 | 图像注意力占比、图像位置词汇读出、注意力子层对目标词的 readout |
| 干预位置 | 特定 decoder layer 的 pre-softmax 图像键分数，作用于当前最后查询位置 |
| 训练 | 原骨干冻结。缓解路径直接修改注意力。独立检测 MLP 需带标签的对象词 |
| 主要用途 | 与 VCD、PAI、OPERA 并列的注意力干预基线，检查对象保留和层位置 |

## 2. 研究背景与假设

作者把中层观察分为两个阶段。LLaVA-1.5-7B 的第 5–18 层总体给图像位置较多注意力，但注意力子层的目标词读出较弱。19–26 层的图像位置词汇更接近相关语义，目标读出变强。论文将其解释为先整合视觉信息、再做语义细化。读出结果和注意力质量仍可能受位置、取词口径与投影方向影响。

| 假设 | 原文证据 | 备择解释 |
|---|---|---|
| 中层存在不同视觉功能 | Figures 2–3 的 VAR、子层读出和图像词汇例子 | 层深、读出尺度、残差相加和词汇投影都可改变 readout |
| 对象幻觉与弱或分散视觉交互相关 | Figures 4–7、Appendix C.2 及探测器 | token 频率、提及顺序、词首、真实/错词基率或图像 token 数影响结果 |
| 对视觉位置的有向增强可减少幻觉 | Tables 2、4、5 的干预及层对照 | 主要收益也可能来自统一增大图像注意力或压缩输出，不足以确立跨头一致性是原因 |

## 3. 方法详解

### 3.1 观察与检测

令第 $k$ 步的上下文长度为 $a_k$，图像位置集合为 $\mathcal I$，层 $\ell$、头 $h$ 的后 softmax 权重矩阵为 $A_k^{(\ell,h)}$。Eq. 1 的 VAR 在预测对象 token 前的最后查询行取 $\sum_{i\in\mathcal I}A_k^{(\ell,h)}(a_k,i)$。SVAR 对头平均、对指定层求和。层区间长度不同时，直接比较和会引入尺度差。

作者用输出词表投影 $W_{\mathcal V}\in\mathbb R^{|\mathcal V|\times d}$ 对图像位置 $d$ 维隐藏状态做 logit lens。该投影回答局部表征可读出哪些词；注意力子层对目标词的读出回答另一条问题。两者与模型内真实视觉路径的效应均需要独立反事实。

检测器将指定层与所有头的 VAR 拼成长度为 $H(\ell_e-\ell_s+1)$ 的特征向量，训练两层 MLP 做对象 token 分类。已有候选词与 CHAIR 映射共同决定标签，方法本身未从归一化注意力识别物体真值。

### 3.2 头引导干预

Eq. 5 的 $S^{(\ell,h)}=Q^{(\ell,h)}K^{(\ell,h)\top}/\sqrt{d_k}$ 为 softmax 前注意力分数。Eq. 6 对图像键 $i\in\mathcal I$、查询 $a_k$ 执行
$$
\widehat S^{(\ell,h)}(a_k,i)=S^{(\ell,h)}(a_k,i)+
\frac{\alpha}{H}\sum_{j=1}^{H}|S^{(\ell,j)}(a_k,i)|.
$$
同位置增量在所有 head 间共享。之后按键维重新归一化并乘 value。绝对值均值会增强分数幅度大的位置，无法直接保证这些头对符号、目标对象或语义方向达成一致。

代码 `modify_attention.py` 对 batch 的最后查询行操作，位于 attention mask 后、softmax 前。按 Python 半开区间选择层。正文将 LLaVA 的 5–18 写成包含两个端点，公开 CLI 默认 `5,18` 实际取 5–17，作者另给名为 layers_5-19 的公开结果文件。复现应显式记录真正被修改的零基层列表及张量切片。

### 3.3 成本和依赖

缓解路径不需要检测器或外部模型，没有额外 decoder 前向分支。显式获取和修改注意力分数可能改变融合内核与资源配置，作者没有可核对的统一时延、显存和等输出长度成本表。检测器需收集有标注的 VAR，Appendix B.2 报告 Adam、200 epochs、hidden width 64/128/256/512 与学习率网格。

## 4. 实验设计与关键结果

### 4.1 设置

| 项目 | 口径 |
|---|---|
| 模型 | LLaVA-1.5 7B/13B、Shikra-7B、MiniGPT-4-7B。图像 token 数不同 |
| 诊断及检测 | COCO val2014 的 2,000 图生成描述，按对象词与真值标注分类。作者报告 8:2 划分；公开 `train.py` 对 TensorDataset 做随机划分，未看到明确按图分组 |
| 缓解 | 随机选 500 张 COCO val2014，公开入口默认 batch size 1、greedy、最多 512 新 token，另测若干长度上限。正文 Figure 2 的示例提示为 `Please help me describe the image in detail.` |
| 参数 | 正文 LLaVA [5,18]、Shikra [3,13]、MiniGPT-4 [3,14]，强度 0.5，Shikra 0.55 |
| 指标 | CHAIRs 为含错误对象的描述占比，CHAIRi 为对象提及错误占比。作者代码结合正确对象覆盖和对象集合 precision 算 F1。该 F1 不直接测属性、关系或语用质量 |
| 基线 | greedy、5-beam、OPERA、VCD、PAI，正文记录对比配置。附录用 AMBER 进一步检查对象描述 |

### 4.2 主结果

CVF **Table 2**，max new tokens 512，数值为百分数。

| 骨干与方法 | CHAIRs ↓ | CHAIRi ↓ | 对象 F1 ↑ |
|---|---:|---:|---:|
| LLaVA-1.5-7B Greedy | 53.0 | 15.6 | 76.7 |
| LLaVA-1.5-7B VCD | 58.6 | 18.2 | 72.8 |
| LLaVA-1.5-7B PAI | 24.2 | 7.1 | 75.2 |
| LLaVA-1.5-7B Ours | 25.0 | 6.7 | 76.1 |
| LLaVA-1.5-13B Greedy → Ours | 49.8 → 25.8 | 14.6 → 8.8 | 78.2 → 77.3 |
| Shikra-7B Greedy → Ours | 57.6 → 23.8 | 15.7 → 9.4 | 75.3 → 72.7 |
| MiniGPT-4-7B Greedy → Ours | 31.8 → 21.4 | 12.0 → 8.0 | 71.1 → 70.8 |

7B 对比 greedy 的 CHAIRs 降 28.0 个百分点，F1 降 0.6 点。PAI 在该骨干的 CHAIRs 略低，Ours 的 CHAIRi、F1 较好。正文 VCD 配置为该论文的 greedy＋CHAIR 设置，与 VCD 原论文的 POPE/直接采样结果需分别解释。

### 4.3 消融与分析实验

| 原文证据 | 读数 | 证据边界 |
|---|---|---|
| CVF Table 1，检测层范围 | 5–18 AUROC 90.19、Recall 72.34，0–31 为 90.28、71.28 | 小层段接近全层；组间划分和同图依赖影响泛化判断 |
| CVF Table 4，干预层 | 0–4 得 CHAIRs 31.0、F1 77.1，5–18 得 25.0、76.1 | 层数量与深度同时变化，需等层数及幅度对照 |
| CVF Table 5，同区间 PAI 干预 | Shikra 的 PAI 部分算子 CHAIRs/CHAIRi 45.8/13.6，作者方法 23.8/9.4 | 比较在该作者设置成立，需同时核对算子强度和输出质量 |
| arXiv v3 Table 12，强度 | 7B 从 $\alpha=0.5$ 到 0.6，CHAIRs 25.0→1.0，F1 76.1→49.3 | 过强有显著覆盖/精确度代价，不能只按 CHAIR 选阈值 |
| arXiv v3 Table 13，迁移 | 7B AMBER Greedy→Ours，CHAIR 7.7→4.3，Hal 35.4→20.2 | 未在此表并报覆盖与逐样本转移 |
| arXiv v3 Tables 8–11 与补充可视化 | 四骨干的单尾 t 检验显示 SVAR 差别，Figure 7 和补充图展示头的局部响应分歧 | token 级检验应补按图聚类，概率热图无法唯一定位对象因果路径 |

### 4.4 证据范围

证据支持中层有可读的对象错误相关信息，特定注意力编辑能在已测描述设置中明显降低 CHAIR。它没有隔离共享注意力增益、因果视觉路径和生成保守化各自的贡献。512 等预算是长度上限，实际 token 数、图像覆盖及重复应另行核对。

## 5. 亮点与贡献

该工作将注意力诊断、监督检测与无需训练的缓解分成三个可核查环节。强度消融展示了一个实际失败区间，适合作为验证对象保留与生成流畅性的对照。跨头共享的输入是注意力分数，便于在固定模型上与视觉 logit 对比做等预算比较。

## 6. 局限与审稿风险

- COCO 漏标、词汇同义映射和输出长度会同时影响 CHAIR 与检测标签。应检查首次提及、重复与真实对象覆盖，按图或来源去重。
- VAR/注意力热图会受图像 token 数、词位、文本前缀和置信度影响。绝对值跨头均值可被高幅度异常头支配。比较随机层、单头与均匀偏置。
- 正例有多种物体与关系。增强整个视觉段既可能纠错也可能引入不同错误。跨架构层段需重标定，基准外属性、位置或长推理缺直接证据。
- 2,000 图诊断集与 500 图缓解集合都来自 COCO val，除标签及划分外，预训练重叠和调参泄漏也未排除。主 CHAIR 表未提供按图区间或重跑方差。评估依赖标签解析，没有外部 LLM 裁判。
- 截至 2027-01-02 未发现公开评审页面。本节为本站推断。作者附录对案例样本和计算边界作了说明，独立 CVF 补充文件直连受限。

## 7. 与我的研究关系

| 用途 | 证据 |
|---|---|
| Baseline | 固定一条生成分支，在完全相同的层数、注意力预算和前缀下比较 greedy、常量视觉增益和作者算子 |
| Comparison | CVF Table 2 直接比较 [VCD](vcd.md) 与 [OPERA](opera.md)，Table 5 控制 PAI 层范围。[Reallocating Attention](reallocating-attention.md) 可用于不同算子/任务的层分工对照 |
| Related work / motivation | [PAS](pas-prelim-attention-score.md) 与本篇同为对象注意信号的诊断对照，需统一对齐词位、头/层与基率。图像 real/null/edited 的 logit margin 可并列 POT/VR/PD/RBC 和 VAR，检查可读性与干预效度 |
| 个人未公开研究适配 | UNKNOWN |

### 面向 CVPR 投稿的可借鉴证据

- **官方评审标准。** 评审指南要求有出处地对照最近邻并评估技术证据。 [CVPR 2027 审稿指南](https://cvpr.thecvf.com/Conferences/2027/ReviewerGuidelines)
- **论文实际证据。** 四个骨干设置、层范围对照和强度扫点。有等层范围组件对照，但层数、阈值和真实输出预算仍可影响对比。
- **本站建议。** 公开模型与配置、按图统计区间、正确对象保留、失败案例、等实际长度吞吐。对头的功能主张应另配对象区域反事实和相同幅度的随机控制。

## 8. 可执行的后续实验

| 实验 | 对照与读数 | 失败条件 | 估计成本 |
|---|---|---|---|
| 图级检测重算 | 固定对象词位置，图级 split，同类词与先验置信度控制，报 AUROC/AUPRC | 分组后 SVAR 优势消失 | 约 150 图，单卡 1–3 小时 |
| 同预算注意力偏置 | 随机等层数、常量图像增益与作者算子，记录 CHAIR、真对象与重复 | 随机臂复现效果或更保留内容 | 100 图四臂，约 2–4 小时 |
| 层区间可复现性 | 显式 5–17、5–18，冻结前缀重算头激活与对象 logit | 单一边界变更大于方法差值 | 约 200 步前向，单卡 1–2 小时 |
| 视觉路径辨别 | 原图、空白图、对象删除与同面积无关编辑，比较固定前缀的候选 margin 与 VAR | 无关扰动与目标删除无差别 | 100 组四臂，单卡约 2–3 小时 |

## 9. 复现清单

- [x] 核对正式 CVF 正文、IEEE DOI 书目、arXiv v3 附录 A–C 与作者固定提交。
- [x] 核对作者的特征提取、检测切分、注意力改写和 CHAIR/F1 口径。
- [ ] 核对 CVF 独立补充与 arXiv 附录的版本关系，CVF 直连当前返回 403。
- [ ] 报等有效长度、同图去重和置信区间。本站未运行研究实验。

## 10. 综合评分

| 维度 | 评分 | 依据 |
|---|---:|---|
| 相关性 | 5 | 中层视觉注意与对象幻觉检测/干预 |
| 新颖性 | 4 | 对注意力质量、词汇语义和阶段分别观察后做共享头编辑 |
| 机制证据 | 3 | 层位与强度消融，尚缺严格对象路径控制 |
| 实验完整性 | 4 | 多模型、检测与缓解、层段及失败区间 |
| 低算力复现 | 4 | 单分支和公开代码，需固定端点和注意力内核 |
| 知识库新增 | 5 | 补齐 CVPR 注意力干预基线与对象 F1 边界 |

## 11. 来源边界

正文结果以 CVF 版 Tables 1–5 为准。其书目页码 25004–25014 与 IEEE DOI 记录相符。补充的强度与 AMBER 结果引用 arXiv v3。代码差异基于固定作者提交的静态阅读，涉及层端点、按图划分及注意力内核。 [出版者 DOI](https://doi.org/10.1109/CVPR52734.2025.02328)
