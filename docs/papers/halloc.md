---
title: "HalLoc: Token-level Localization of Hallucinations for Vision Language Models"
description: 用分类型词级标注和独立视觉文本检测器评估生成内容中的局部幻觉
authors: [Eunkyu Park, Minyeong Kim, Gunhee Kim]
venue: CVPR
year: 2025
resource_type: Benchmark 论文
direction: Evaluation / Benchmark
secondary_directions: [Token / Logit, Long-form]
hallucination_type: [Object hallucination, Attribute hallucination, Relation hallucination, Scene hallucination]
method_level: [Evaluation-level, Representation-level]
training: Auxiliary detector training
status: 已精读
source_status: CVPR 2025 主会正文、独立补充、arXiv v1、作者代码与数据卡已核对
review_state: automated
arxiv_id: "2506.10286"
arxiv_version: v1
doi: "10.1109/CVPR52734.2025.02782"
added_at: 2026-12-12
last_verified: 2026-12-12
paper_url: https://openaccess.thecvf.com/content/CVPR2025/html/Park_HalLoc_Token-level_Localization_of_Hallucinations_for_Vision_Language_Models_CVPR_2025_paper.html
code_url: https://github.com/dbsltm/cvpr25_halloc/tree/0e29e609772261f301c8537d3b35004bb5726e51
overview_figure: null
overview_figure_source: CVF Figures 2 和 4，第三方图像转载权限未独立确认，使用本站等价抽象
external_dependency: [GPT-4 dataset construction, VisualBERT, ResNet-50, Optional generator hidden states]
evidence_type: [Synthetic text injection, Trained detector comparison, Calibration, Human spot check]
baseline_suitability: High for in-domain localization, limited for natural caption transfer
tags: [HalLoc, Token localization, Calibration, Visual evidence, Long-form, Hallucination detection]
---

# HalLoc: Token-level Localization of Hallucinations for Vision Language Models

<div class="paper-meta"><span>CVPR 2025 主会</span><span>Benchmark 与监督检测器</span><span>词级位置与类型</span></div>

[CVF 正式论文](https://openaccess.thecvf.com/content/CVPR2025/html/Park_HalLoc_Token-level_Localization_of_Hallucinations_for_Vision_Language_Models_CVPR_2025_paper.html){ .kb-button .primary } [正式补充 ZIP](https://openaccess.thecvf.com/content/CVPR2025/supplemental/Park_HalLoc_Token-level_Localization_CVPR_2025_supplemental.zip){ .kb-button } [arXiv v1](https://arxiv.org/abs/2506.10286v1){ .kb-button } [作者项目](https://dbsltm.github.io/HalLoc.github.io/){ .kb-button } [数据卡](https://huggingface.co/datasets/uunicee/HalLoc){ .kb-button }

<div class="paper-tldr"><strong>一句话总结</strong><p>HalLoc 给同一段回答标注对象、属性、关系和场景错误的位置。Table 4 中，Caption 的对象 F1 从使用 InternVL 表征时的 0.58 升至仅用图像和回答文本时的 0.68。检测器需要在自然错误、固定图像对照与跨模型阈值迁移上另行验证。</p></div>

## 官方方法概览图

<div class="paper-figure">CVF Figure 2 展示数据构造，Figure 4 展示检测器。第三方图像的转载权限未独立确认。下图为本站等价抽象。</div>

~~~mermaid
flowchart TD
    A["同图问答和参考回答"] --> B["构造错项并替换或插入"]
    B --> C["验证类型与词范围"]
    C --> D["图像和回答，或图像和生成器状态"]
    D --> E["双向 VisualBERT 与分类型分类头"]
    E --> F["逐位置风险分数"]
~~~

## 1. 论文速览

| 维度 | 内容 |
|---|---|
| 预测单位 | 给定图像与回答，给每个评测位置输出四种幻觉风险。底层 WordPiece 与报告用词位置需要对齐 |
| 错误类型 | 对象缺失、现存对象的错误属性或关系，以及场景错配 |
| 技术位置 | 生成器旁路的监督检测模块。可用最后一层回答位置状态，或直接重编码回答 |
| 成本 | 正文 §5.3 报告 4 张 A6000、约 10 小时。构数使用 GPT-4；运行已训练检测器需要额外图像/文本编码 |
| 适用性 | 合成标注的词级检测基线、类型标注与错误分层参考；自然跨模型校准仍待确认 |

## 2. 研究背景与核心假设

句级判断会把正确描述和错误描述折叠成一个标签。对象名词匹配也难覆盖属性修饰、空间谓词和多个词共同表达的错误。HalLoc 把合理但错误的答案注入同图的参考描述，以记录原本模糊的错误起止位置。论文另用先验诱饵测试 VLM 给错误候选分配多少概率，分析概念联想、图文共现和语言先验。

| 问题 | 论文证据 | 本站备择解释 |
|---|---|---|
| 合成错项是否像模型的真实错误 | 同图问答诱饵、正文 Table 3 的偏差探测、Table 5 人工抽查 | 替换词频、插入语法与 GPT-4 风格也可暴露标签；概率偏差属于行为证据 |
| 辅助检测器是否需要生成器内部状态 | Tables 4、7 比较缓存状态与直接读取回答的变体 | 两臂的文本编码接口也改变；视觉编码和上下文变化有可能共同解释差异 |
| 检测概率能否表示证据模糊 | 正式补充 §C 对区域或整图加噪，Table 1 报分数变化 | 图像分布偏移也可能让检测器提高普遍风险；同一物体是否仍存在没有变化 |

## 3. 方法详解

### 3.1 数据与标注流程

1. 在 GQA 的问答、场景图和诱饵上建立 HQA 数据库。用 VLM 错答或合理的干扰项作为对象、属性、关系与场景的反例。正文 §4.2 报告 159,612 个 HQA 问题。
2. 按参考图共享配对问答与任务文本。VQA 取 GQA 答案，Instruct 取 GQA 的陈述加生成指令，Caption 取 Stanford Image Paragraphs 和 Localized Narratives。GPT-4 找到可替换的位置或建议插入句段，进行替换或补写并最多重试三次。正式补充 §§D–F 给数据格式、起始任务指令、插入和核验模板。
3. 对能表达完整错误的词范围记录标签。关系指向缺失对象时，数据约定优先标对象；因此提示词问了什么与真值属于哪类可以不同。基于原词索引的正例需映射到各模型分词位置，并保护同词的多个子词、边界重复和标点。

### 3.2 检测器的计算位置

记回答位置数为 $T$、视觉表示输入数为 $V$、检测隐藏宽度为 $d$。生成器变体把原模型末层回答状态 $H\in\mathbb R^{T\times d_g}$ 做线性投影。直接文本变体将回答转成 VisualBERT 的输入 ID。两支均提供独立图像特征；公开代码从 ResNet-50 的 $2048\times7\times7$ 特征展平后投影成一个 2,048 维视觉输入 token。双向融合输出 $Z\in\mathbb R^{(T+V)\times d}$。

以下记法由本站依据正文 §5 与公开模型代码整理。对回答位置 $i$ 和类型 $c$，计算

$$
s_{i,c}=W_c z_i+b_c\in\mathbb R^2,\qquad
p_{i,c}=\operatorname{softmax}(s_{i,c})_1.
$$

四个类型头分别得到二分类分数。依类型和子集在验证集选阈值，再锁定测试。分类分数来自检测器头，生成器 softmax 中原词的 log probability 是另一种量。正文列 VisualBERT 和分类头为可训练组件，公开模型前向可见 ResNet 与视觉投影，未找到明确的冻结开关。复现时需检查梯度和 optimizer 参数组。公开实现还有 `other` 和聚合 `all` 两个头，正文 Table 4 的比较口径为四类型。同时看代码的 `halloc.py`、`halloc_text.py` 和逐模型对齐脚本。

### 3.3 训练、延迟与复现边界

正文 §5.3 固定序列上限 512、batch size 64、25 epochs、AdamW，学习率 $10^{-6}$、余弦调度。报告训练约 40 A6000 GPU 小时。状态版先缓存生成器特征，缓存计算、I/O 与上游 GPT-4 构数成本未在该 GPU 小时中单列。直接文本版省去生成器状态缓存，仍需训练检测器与做视觉编码。双向编码可读取未来回复词，按前缀在线运行会改变输入并可能要求反复编码。论文未给等长度、等硬件的首 token、单步延迟或峰值显存测量。可见训练/评测入口；作者仓库没有公开 Release 权重条目。

## 4. 实验设计

### 4.1 设置

| 项目 | 正式原文与复现口径 |
|---|---|
| 划分 | §4.2 报 155,953 样本，训练/验证/测试分别 124,528/16,271/15,154。任务数 55,854/60,862/39,237，平均词数 1.05/7.21/57.53 |
| 正类率 | 全样本的 VQA、Instruct、Caption 平均幻觉词比例在 §4.2 约 91%、28%、5%。分类型使用 Table 4 Always 1 的 precision 读该类基率，避免混用补充 §B.4 的子集口径 |
| Baseline 与模型 | Always 1、CHAIR 对象检查、MiniGPT4、InstructBLIP、LLaVA、InternVL 和无生成器 embedding。Table 6 的 log-prob 对照用 LLaVA，补充校准对照用 InternVL |
| metric | 每类报告 P/R/F1。验证集按子集、按头固定阈值，补充还报分正负类 ECE、ACE 与温度缩放 |
| prompt 与生成 | 主表识别已有参考文本中人工构造的错位，非各 VLM 自由采样排行榜。补充 §§E–F 给示例 prompt，§G.3 给 LLaVA 自然输出案例。正文未列可跨模型对比的统一温度、长度和采样配置 |

### 4.2 主结果

以下均取 CVF 正文 Table 4 的 F1。CHAIR 和 Always 1 的用途是锚定对象匹配与类别基率。

| 子集 | 配置 | 对象 | 属性 | 关系 | 场景 |
|---|---|---:|---:|---:|---:|
| VQA | InternVL + VisualBERT | 0.71 | 0.94 | 0.71 | 0.93 |
| VQA | 无生成器 embedding | 0.69 | 0.77 | 0.60 | 0.81 |
| Instruct | InternVL + VisualBERT | 0.79 | 0.95 | 0.84 | 0.94 |
| Instruct | 无生成器 embedding | 0.82 | 0.97 | 0.83 | 0.94 |
| Caption | InternVL + VisualBERT | 0.58 | 0.37 | 0.46 | 0.25 |
| Caption | 无生成器 embedding | 0.68 | 0.64 | 0.71 | 0.76 |
| Caption | CHAIR | 0.04 | — | — | — |

Caption 中场景标签基率低。无生成器 embedding 路径的场景 precision 0.85、recall 0.69；表内 InternVL 路径为 0.26、0.25。比较依赖于构造集和各自调过的阈值。无 embedding 路径仍有图像输入，所以收益可用于设计独立重编码对照，无法用于判断纯文本检测能达到同等效果。

### 4.3 消融与分析实验

| 来源 | 可核对证据 | 解读边界 |
|---|---|---|
| 正文 Table 5 | 三个子集各抽 100 条，六位 AMT 工人。平均错项有效性 0.91、注入合适性 0.98 | 人工核对标准只涵盖两项二元判断。汇总一致率缺少分类型、分长度和自然输出的交叉统计 |
| 正文 Table 6 | VQA 两种 detector 的合并口径 F1 均为 0.95。Caption 的 VisualBERT 0.71，LLaVA LogProb 0.17 | 类型汇总与架构不同。只比较了已报告的置信度基线 |
| 正文 Table 7 | VQA 属性 F1 在 VisualBERT、LVLM、两者合用时为 0.77、0.95、0.94 | Caption 场景 VisualBERT 在 Table 7 为 0.71，在 Table 4 为 0.76。来源均保留，本页不合并这两个数值 |
| 正式补充 Table 2 | InternVL + VisualBERT 的 VQA 属性平均 ECE 经温度缩放由 6.50% 变为 7.83% | 温度缩放并非每列都改善；InternVL 的总量校准与检测器类型校准不可直接当作完全匹配比较 |
| 正式补充 Table 1 | 随噪声强度从原图、$\sigma=5$ 到 $\sigma=20$，平均分从 19.70 到 19.99、20.81 | 扰动反应能提示敏感性。需要区域等面积噪声、同域错图和人类可见性作对照 |
| 正式补充 Figure 24、25 | 错类、部分 span 命中与长描述全漏检；另展示自然 LLaVA 描述 | 个案可用于分类错误，无法估计跨域误差率。正文未报告按图置信区间或种子波动 |

## 5. 亮点与贡献

该工作提供具有类型和位置的局部错误真值，将整条回答是否有错与错误具体落在哪分开评估。对于训练后检测或选择性干预，明确的 span 可以统计真对象保留、假属性消除及关系漏检。公开的长回答样例也使对比能覆盖极不均衡的正例。正文结果支持 HalLocalizer 在同分布数据上的检测能力和分任务选择模型的必要性。自然长描述的普适性、校准阈值跨模型迁移和生成器的因果视觉利用仍需独立实验支持。

## 6. 局限与审稿风险

- **代理和偏差。** GPT-4 生成候选、编辑并验证，步骤间误差相关。判别器可利用插入局部风格、候选词频、任务指令、标签前后的固定转折。按图、来源数据集、题型、实体频率及扰动模板隔离，比随机逐条划分更能检验捷径。正文未量化基础模型预训练与这些公开图文的重合。
- **视觉与先验。** 双向视觉文本编码器的分数同时受文本自洽性和图像输入影响。对同一句话比较真实、空白、错配、局部对照图像，才能估计其图像条件贡献。上下文支持与可见性需分别标记。
- **评价员与正例噪声。** 人工抽查支持合成管线的总体质量。遮挡、局部裁切、隐含关系和开放场景仍可能有合理分歧。需要保留“不足以判断”，并观察稀有类的 AUPRC、precision@固定 recall、负类误报及 reliability curve。
- **长度与生成质量。** 整段 F1 混合不同基率，重复实体可多次计分，严格 span 与宽松 span 可给出相反排序。若将分数接入重写或路由，必须同时记录正确对象/属性/关系覆盖、长度、重复与回答任务质量，防止只靠删减改善幻觉率。
- **审稿证据。** 截至 2026-12-12 未发现公开评审页面。OpenReview 公开接口的本次查询返回 403，CVF 正式论文页可确认发表。此处的风险是本站推断。

## 7. 与我的研究关系

| 用途 | 价值与对应证据 |
|---|---|
| 监督 baseline / comparison | 在同图同文本同 span 启用 HalLocalizer、生成器 LogProb、语言捷径基线、[VisER](viser.md) 或 [PAS](pas-prelim-attention-score.md)。后两者聚焦对象存在，需要统一对象子集和幻觉正类。此关系依据共同检测问题 |
| Related work | [FINER](finer.md) 固定图像、替换语义项，测试问答正确和错项拒绝。HalLoc 固定图像、标注答案中错误位置。可共享对照原则，各指标分别解释 |
| Motivation | 把独立视觉文本交叉校验与生成器原位分数并列。token/logit、real vs null 与同图反事实固定前缀。若评估 head/路径，对高分位置做局部替换并加同层随机等预算对照；POT/VR/PD/RBC 只在预注册比较中充当额外代理 |
| 个人未公开工作的适配 | UNKNOWN |

### 面向 CVPR 投稿的可借鉴证据

| 证据层 | 含义 |
|---|---|
| 官方评审指南 | CVPR 2027 请评审核对技术可靠性、主要主张和证据所支持的范围。引用官方指南的评审建议；会议对具体文章的审稿意见未取得。 [CVPR 2027 Reviewer Guidelines](https://cvpr.thecvf.com/Conferences/2027/ReviewerGuidelines) |
| 论文实际证据 | 有三类任务、四类标签、多生成器特征对比和人工抽查。长输出下仍有错类、漏检和阈值迁移缺口；线上效率只有架构陈述 |
| 本站建议 | 将问题定位为 span 检测、校准或生成干预，再分别与同能力基线比较。至少用自然输出与人工核对的同图对照，锁跨模型阈值，按图 bootstrap；效率单报缓存、生成与额外检测载荷，并公开典型失败案例 |

## 8. 可执行的后续实验

以下为低算力登记，成本为本站量级估计，未运行。

| 优先级 | 实验及对照 | 成功信号及失败条件 | 估计成本 |
|---|---|---|---|
| P0 | 在 150–300 个图文对上对齐词与子词，检查文本 n-gram、词频、长度和注入位置信号 | 应检测实际错位。若按图和模板划分后接近文本捷径基线，标注泄漏仍可能解释结果 | CPU 约 1–2 小时 |
| P0 | 固定回答与前缀，给真实、空白、同域错图及相关/不相关等面积遮挡，比较 span logit 与检测分数 | 同图真伪变化应大于无关遮挡。若乱序图仍可分或相关遮挡与随机遮挡无差异，视觉解释失败 | 100–200 个 span，单卡约 2–4 小时 |
| P1 | 在两种生成器的 150 条自然描述上标注对象与属性，计算 AUPRC、分类型误报、覆盖与按图区间 | 测试前冻结阈值；若只在重调阈值后有效，记录校准迁移失败 | 单卡约 2–4 小时，双人审核约 6–10 人时 |
| P1 | 对相同已生成前缀比较离线整段检测与每 8 或 16 词批量评分，开放相同预算的 log-prob 路由 | 降低代价需伴随局部 recall；若延迟翻倍或漏掉短跨度，缩小适用范围 | 100 条，单卡约 2–3 小时 |

## 9. 复现清单

- [x] 核对 CVF 正文、独立补充 ZIP 内 PDF、arXiv v1、Crossref 与作者项目归属。
- [x] 固定[作者仓库提交](https://github.com/dbsltm/cvpr25_halloc/tree/0e29e609772261f301c8537d3b35004bb5726e51)，静态核对模型、训练、提取与阈值脚本入口。
- [x] 核对[作者数据卡](https://huggingface.co/datasets/uunicee/HalLoc/tree/a56200109c44c45a7d2d53d2d33bae7e173f3b1e)的三个任务文件和 HQA 文件。按底层数据源分别判断再分发权限。
- [ ] 完成按图去重和生成器 tokenizer 对齐后重算阈值、阳性校准和固定预算指标。
- [ ] 核对各 checkpoint、图像源与测试冻结配置，记录正式表 4 与消融表 7 的 Caption 场景差异。

## 10. 综合评分

| 维度 | 分数（1–5） | 可核对理由 |
|---|---:|---|
| 直接相关性 | 5 | 四类逐位置检测，含长描述 |
| 新颖性 | 4 | 系统化合成 span 标签与概率检测基线，检测架构主要复用现成编码器 |
| 机制证据 | 2 | 有先验与噪声探测，视觉路径缺少直接因果验证 |
| 实验完整性 | 4 | 三任务、多骨干、消融、校准、人工抽查和可定位失败案例 |
| 可复现与低算力适配 | 3 | 数据与实现可访问，完整检测器需训练或取得权重 |
| 相对本站新增 | 5 | 补足关系、属性和场景的词级评测与独立检测校准 |

## 11. 来源边界

CVF 正式标题、作者、2025 主会、页码 29893–29903 与 DOI [10.1109/CVPR52734.2025.02782](https://doi.org/10.1109/CVPR52734.2025.02782) 的出版社注册记录相符。代码 README 用不同标题措辞，由论文直接链接，可作别名。CVF 主会集标 2025-06-03 公开；Crossref 的 2025-06-10 为书目出版字段，arXiv v1 提交于 2025-06-12。表号使用具体版本。正式补充的 Tables 1–4 对应 arXiv 附录的 Table 8 和 Tables 9–11，正式补充 Figures 24–25 对应 arXiv Figures 28–29。独立补充 ZIP 另含数据 ZIP，本站仅索引。结果均为作者报告；建议实验和审稿风险是本站解读。
