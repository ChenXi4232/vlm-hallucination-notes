---
title: "FINER: MLLMs Hallucinate under Fine-grained Negative Queries"
description: 固定图像与其余语义，仅替换一个对象、属性或关系，用成对问答审计细粒度误接受与偏好训练
authors: [Rui Xiao, Sanghwan Kim, Yongqin Xian, Zeynep Akata, Stephan Alaniz]
venue: CVPR
year: 2026
resource_type: Benchmark 与方法论文
direction: Evaluation / Benchmark
secondary_directions: [Training / Alignment]
hallucination_type: [Object hallucination, Attribute hallucination, Relation hallucination, False premise]
method_level: [Evaluation-level, Training-level]
training: LoRA DPO
status: 已精读
source_status: CVPR 2026 主会。正文、独立补充、arXiv v1、作者代码和公开数据卡已核对
review_state: automated
arxiv_version: v1
added_at: 2026-11-28
last_verified: 2026-11-28
paper_url: https://openaccess.thecvf.com/content/CVPR2026/html/Xiao_FINER_MLLMs_Hallucinate_under_Fine-grained_Negative_Queries_CVPR_2026_paper.html
code_url: https://github.com/ExplainableML/finer/tree/d67831696e122d01c9823114835f7f50fa07b44c
overview_figure: null
overview_figure_source: CVF 正文 Figures 2–3。图内第三方来源素材的转载许可未核验，使用本站等价抽象
external_dependency: [Gemini-2.0-Flash, Qwen3-14B, Qwen2.5-VL-72B, Phi-4-14B, Human validation]
evidence_type: [Paired question counterfactual, Training ablation, Human subset]
baseline_suitability: High for paired evaluation
tags: [FINER, Visual grounding, Minimal pairs, Attribute binding, Spatial relations, DPO, CompreCap, DOCCI, Pixmo]
---

# FINER: MLLMs Hallucinate under Fine-grained Negative Queries

<div class="paper-meta"><span>CVPR 2026 主会</span><span>Benchmark 与方法</span><span>成对问答</span><span>LoRA DPO</span></div>

[CVF 正文](https://openaccess.thecvf.com/content/CVPR2026/papers/Xiao_FINER_MLLMs_Hallucinate_under_Fine-grained_Negative_Queries_CVPR_2026_paper.pdf){ .kb-button .primary } [补充材料](https://openaccess.thecvf.com/content/CVPR2026/supplemental/Xiao_FINER_MLLMs_Hallucinate_CVPR_2026_supplemental.pdf){ .kb-button } [arXiv v1](https://arxiv.org/abs/2603.17662v1){ .kb-button } [作者项目](https://explainableml.github.io/finer-project/){ .kb-button } [固定代码版本](https://github.com/ExplainableML/finer/tree/d67831696e122d01c9823114835f7f50fa07b44c){ .kb-button }

<div class="paper-tldr"><strong>一句话总结</strong><p>FINER 在同图、同语义骨架下只替换一处对象、属性或关系。正负两题都答对才计分。微调后 InternVL3.5-14B 的 CompreCap 多关系成绩从 47.0% 升至 71.2%，仍需用无图、题型重写和视觉反事实排除语言捷径。</p></div>

## 官方方法概览图

<div class="paper-figure">官方 Figures 2–3 分别展示评测构造和偏好训练。第三方图片的转载边界未逐项核验，以下为本站等价抽象。</div>

~~~mermaid
flowchart TD
    A["图像与正场景图"] --> B["单项替换和视觉抽查"]
    B --> C["正负 MCQ 成对计分"]
    D["Pixmo 描述与语义替换"] --> E["正负查询的偏好答案"]
    E --> F["LoRA DPO 后独立评测"]
~~~

上路在输入题的语义层操控错项，下路用独立图像描述语料构造训练偏好对。两项工作共享对象、属性、关系与错误前提的题型设计。

## 1. 论文速览

| 维度 | 内容 |
|---|---|
| 对象 | 多个真实实体或描述中嵌入一个错误成分，或在 Wh 问句中嵌入错误属性 |
| 输入和输出 | 单图、带一个可核查事实差异的两道五选一题，各自独立预测答案字母 |
| 归因层级 | 评测层面的语义粒度与拒绝错误前提。训练修改 q_proj 与 v_proj 的 LoRA 参数 |
| 数据和指标 | FINER-CompreCap、FINER-DOCCI，按题对统计准确率；另测 POPE、AMBER、MMHal-Bench 等 |
| 外部依赖 | 场景图和来源图像、候选生成与判别模型、人工抽查。固定题库选项评测可直接和答案键比对 |
| 最合适角色 | 与视觉编辑评测互补的文本反事实基准。训练方法可作为同骨干对齐比较 |

## 2. 研究背景与核心矛盾

POPE 或 DASH 的对象存在性问题有助于测单项误报。FINER 关心当查询里大部分事实正确时，模型是否能指出唯一不符的对象、属性或关系，并给出正确替代。Wh 题则检验含错误前提的问题如何被纠正。这里的「负」指查询描述与图像不匹配，并不要求问句含语法否定。

| 假设 | 作者给出的证据 | 类型 | 备择解释 |
|---|---|---|---|
| 错项越来越细时更易被接受 | Figure 1 的 7 级 Yes/No 对照及补充 Figure 12 的 MCQ 版本 | 输入级行为证据 | 问题长度、对象频率、错误类型和文本合理性一起变化 |
| 正负查询都参与偏好训练可提高辨别 | Table 4 的 InternVL3.5-8B 析因比较 | 训练消融 | 两组查询的数据覆盖可能不同，SFT 和 DPO 的损失、学习率和监督内容不同 |
| 图像依赖变强 | Table 1/2 的性能提升及错误实例 | 间接证据 | 学习到模板、答案极性、选项结构或语言先验也能提高分数。缺配对图像干预证据 |

## 3. 方法详解

### 3.1 输入、构造与干预

1. **正标签。** CompreCap 使用现有人工场景图，图像源为 COCO。DOCCI 从人写长描述由 Gemini-2.0-Flash 抽取对象、属性、关系，再用 Qwen2.5-VL-72B 和人工抽样核验。抽取只覆盖描述及核验到的内容，图中未标注实体仍可能存在。
2. **负标签。** 各实体生成四个看似合理的替项，CompreCap 用 Qwen3-14B，DOCCI 用 Gemini-2.0-Flash。对正项和四个替项的五选一，Qwen2.5-VL-72B 若低熵选中负项，则触发复查或重生成。每组阈值由人工抽样确定，细节见补充 §B.3、Tables 7–8。
3. **构造选择题。** 固定图和题干骨架，将某个对象、属性或关系换成负项得到另一题。加入正确修正项及干扰项并打乱选项。两道题分别送入模型，要求一个 A–E 字母。
4. **训练。** 使用 Pixmo-caption 和 Phi-4-14B 抽正项、替换单项、构造正负查询。对每种查询生成 accepted/rejected 答案，答案同时含极性和视觉描述。DPO 使用同图同问的两个答案。§3 声明排除 COCO 和 DOCCI training split，且训练与评测构造使用不同 LLM。

### 3.2 指标与训练目标

正文 Eq. 1 的配对准确率为

$$
A_{\mathrm{pair}}=\frac{1}{N}\sum_{i=1}^{N}
C_\theta(x_i,q_i^+)\,C_\theta(x_i,q_i^-).
$$

$x_i$ 是图像，$q_i^+,q_i^-$ 是正、负查询的两个独立输入，$C_\theta$ 是预测字母匹配真值的二值变量，$N$ 是题对数。对五选一各自独立均匀猜测是 4.0%。补充 §E.6 又给出用 Yes/No 选项结构的规则型随机基线 6.25%。配对分数必须与正答率、负答率及四格联合分布合用，才能分辨漏报和误接受。

构造阶段的 $p\in\mathbb R^5$ 为视觉判别模型在五个选项上的分布，$H(p)=-\sum_{j=1}^5p_j\log p_j$（补充 Eq. 6）。低熵说明判别器自信，只在判错时参与筛出可疑负例。补充 Figure 9 中，同样的低熵既可能出现在真实可见的错误标注上，也可能来自判别器自身的自信误判。

训练用标准 DPO（正文 Eq. 5）：

$$
\mathcal L_{\mathrm{DPO}}=-\mathbb E_{x,q,a^+,a^-}
\log\sigma\left(\beta(\Delta_\theta-\Delta_{\mathrm{ref}})\right),\quad
\Delta_\theta=\log\pi_\theta(a^+\mid x,q)-\log\pi_\theta(a^-\mid x,q).
$$

$\Delta_{\mathrm{ref}}$ 为冻结参考模型的同量，$\sigma$ 为 sigmoid，$\beta=0.1$。序列 log probability 在答案 token 的因果语言模型输出上累计，选中和拒绝答案的上下文一致。训练在 query 和 value 投影中使用 rank-32 LoRA，$BA$ 的尺寸与被更新的投影矩阵相同，$r=32$ 是瓶颈。论文没有在线挑选 visual token、改 head 权重或增加推理分支。

### 3.3 计算和复现位置

补充 Table 10 为 1 epoch、global batch 64、AdamW、学习率 $5\times10^{-6}$、余弦调度与 0.5% 验证比例。LLaVA-1.6、Qwen2.5-VL、InternVL 系列分别用 40K、120K、160K 偏好对。补充 §C 报告 14B 用 4 张 H100 94GB、其他模型用 2 张 H100，未给总 GPU 小时或单位样本时延。只跑基准无需训练，每题对两次短回答；选项对数几率前向可作为再分析指标。

## 4. 实验设计与关键结果

### 4.1 设置

| 项目 | 公开证据 |
|---|---|
| 模型 | LLaVA-NeXT 7B、Qwen2.5-VL-7B-Instruct、InternVL3.5-8B/14B 同骨干训练前后，38B、Gemini-2.5-Flash 和旧对齐模型作参照 |
| 样本 | 补充 Table 9 的 CompreCap 8,542 对、DOCCI 35,558 对，单位是题对。商用模型的抽样比较口径需对齐，Table 1 中 Gemini 在 DOCCI 每类只评 3K 道 MCQ |
| FINER 推理 | 补充 §D 指定 greedy、温度 0、无采样、最多 3 tokens 和单一大写 A–E |
| 评测外依赖 | FINER 按答案键。MMHal-Bench 替换为 GPT-4.1-mini judge，HaloQuest 替换为 Gemini-2.0-Flash，跨文排名须对齐 judge 与提示 |
| 统计 | 主表缺多 seed、配对 CI 与检验。补充 Table 17 的人工小样本为 90.0–97.5%，A/B 卷拆开正负臂，不能当全库真值质量估计 |

### 4.2 主结果

各行均为同骨干原模型对照 +FINER-Tuning。差值为百分点。AMBER G 的 COVER 表示对象覆盖。

| 模型与指标 | Baseline | FINER-Tuning | 差值 | 来源 |
|---|---:|---:|---:|---|
| InternVL3.5-14B，CompreCap Multi-rel 成对准确率 ↑ | 47.0 | 71.2 | +24.2 | Table 1 |
| InternVL3.5-14B，DOCCI Multi-rel 成对准确率 ↑ | 41.4 | 57.0 | +15.6 | Table 1 |
| InternVL3.5-14B，DOCCI Wh 成对准确率 ↑ | 15.6 | 23.0 | +7.4 | Table 1 |
| LLaVA-1.6-7B，DASH 准确率 ↑ | 58.0 | 57.4 | −0.6 | Table 2 |
| LLaVA-1.6-7B，AMBER 判别准确率 ↑ | 78.1 | 85.0 | +6.9 | Table 2 |
| InternVL3.5-14B，AMBER G CHAIR ↓ / COVER ↑ | 7.9 / 68.6 | 7.4 / 68.7 | −0.5 / +0.1 | 补充 Table 15 |

同骨干训练前后是最直接的比较。14B 的六项通用指标平均值为 68.0→69.4（Table 3），但个别骨干和任务仍有退化。补充 Table 16 同为 LLaVA-1.5-7B 时，FINER-Tuning 的 HaloQuest Score 高于 REVERSE（38.8 vs 32.3），其 MMHal-Bench HR 更高（49.0 vs 30.0，越低越好）。不同方法的构造数据和成本仍需对齐。

### 4.3 消融与分析实验

| 实验 | 对照与结果 | 证据和边界 | 来源 |
|---|---|---|---|
| 查询极性 | InternVL3.5-8B 的 DPO 只用负查询 vs 同用正负，多关系 52.4→64.1，RePOPE 93.1→93.1 | 正查询训练信号在该消融中有帮助。使用同表对照，勿拼接 Table 1 的配置 | Table 4 |
| 训练子集 | 固定 160K，关系-only 66.7 vs 全题型 64.1（关系），但 Wh 24.1 vs 36.1 | 全题型更均衡，单题型更强仍可能依赖对应题型分布 | Table 5 |
| 错项位置 | 同样三个实体轮换被替换项，模型对位置敏感，微调后仍残留 | 错项字面难度和出现位置可能相关，可用同一替换词轮换表面顺序加强 | 补充 Figure 6 / §E.1 |
| 失败和标注 | 人类会把部分成立的复杂属性选为真，判别器会自信选错空间关系 | 人工与模型均有模糊案例，标签质量不能用判别器命中率直接推断 | 补充 Figures 9、13 / Tables 6–8 |

### 4.4 结果解读

论文支持细粒度输入错项的配对测量，以及对应偏好训练在多种骨干和样本集上的实证收益。收益幅度因骨干与题型而异，Wh 仍较难。训练改变了回答偏好，内部视觉通路贡献、生成长度分布、重复率和对所有开放任务的稳健性需要额外证据。

## 5. 亮点与贡献

最小文本替换能在固定图像下直接比较正负行为。成对准确率将修正错项与保留真项放在同一个计分约束中。与只统计负问句拒绝率相比，联合计分揭示了只拒绝、只接受以及同时回答错误的模式。

## 6. 局限、指标漏洞与审稿风险

- **模板捷径。** 选项文字和问句相似度会暴露极性。需加 text-only、无图与真实图、选项洗牌、回答格式相同的对照。错项位置、查询长度、实体稀有度与精细程度应正交控制。
- **标注和循环测量。** Qwen2.5-VL-72B 筛选会影响题目和难度分布，后续与 Qwen 家族的比较尤需独立审查。补充 Table 8 为筛选链上的判别准确率。DOCCI 的自动抽取、空间描述歧义和正负短语语义近邻需要随机复标。
- **样本依赖和泄漏。** 训练和评测源区分是已报告的措施，仍缺跨语料近重复、原始基础模型训练重合和按共享图像聚类的区间。多道同图问题会放大题级独立假设错误。
- **发布实现。** 作者 README 中的 finer-comprecap-mcq 经 Hugging Face API 解析为 [finer-comprecap](https://huggingface.co/datasets/xiaorui638/finer-comprecap)，与运行脚本的主 ID 相符。论文最多生成 3 tokens，公开入口默认 2，InternVL3.5-8B 示例显式给 4。代码用首个 A–E 字符作结果，长输出或解释文本可能被误解析。评估实现要求相邻正负行同图同题型，重排时应保留 pair ID 或先重建配对。论文表格的具体运行脚本仍待核。
- **覆盖与外部评判。** AMBER G 有覆盖指标，尚缺统一的开放生成长度、重复、按事实类型召回和 judge 替更敏感性。冻结解析器、模型快照、视觉预算，逐项给出失败率及覆盖。

## 7. 与我的研究关系

未公开研究适配 **UNKNOWN**。以下为公开领域的比较。

- **高优先比较基线。** 可直接用有答案键的小份 FINER-CompreCap，保留图像组内的完整正负臂。以 [ROHE](removed-object-hallucination-odpo.md) 的同问视觉删除为互补对照，形成图像×文本交叉设计。[MIOH](mioh.md) 关心多图归属与逐图汇总。三者有对象存在性的共同问题，所操控因素和评测单位不同。
- **机制。** 正负题在实图和 blank 下的正确选项 margin 差，可以区分文本可预测性和表观视觉依赖。进一步用可控对象换位、关系方向反转、局部遮盖和视觉 token/hook 中间量检验信息使用。POT/VR/PD/RBC 可作互补诊断，需和盲注释及随机区域对照独立核验。FINER 未运行这些机制实验。
- **训练比较。** 作为同骨干 DPO baseline 的价值中高，复算成本优先使用作者权重。FINER §4 明示比较 [OPA-DPO](opa-dpo.md)，补充 Table 16 对照 [HALVA](halva.md)。若要归因于成对错项，应对齐训练步数、参数、图像与问题分布，并区分训练信号和生成策略。

### 面向 CVPR 投稿的可借鉴证据

| 层次 | 证据或建议 |
|---|---|
| 官方指南 | [CVPR 2027 Reviewer Guidelines](https://cvpr.thecvf.com/Conferences/2027/ReviewerGuidelines) 要求具体评价技术贡献、证据与相关工作。 |
| 论文证据 | Table 1 给同骨干和多模型主表，Tables 4–5 给训练和子集消融，补充 Figures 6、9、13 揭示偏置、判别器错误和歧义。 |
| 本站建议 | 对照 POPE/coarse 与 FINER/fine、text-only、真实图和图像反事实。附同图题对的分组 CI、四格分布、同预算延迟、失败类型和开放生成 coverage。 |

## 8. 可执行的后续实验

以下为单模型推理请求估算，按需要记录实际 GPU 时延，不含训练。

| 实验 | 对照与记录 | 判据与失败条件 | 成本 |
|---|---|---|---|
| E1 文本捷径 | 100 对 CompreCap，原图、同尺寸 blank、仅文本，冻结选项顺序。记录四格分布和无效率 | 视觉臂在正负两侧均有净增益。若与文本臂持平，应优先查模板泄漏 | 600 次短推理 |
| E2 排除位置 | 60 对三实体题，保持替换词不变，轮换短语的位置与选项编号 | 以共享原图作配对区间。若效应只跟随字母或模板，则不能支持细粒度视觉解释 | 360 次推理 |
| E3 视觉×文本反事实 | 人工核验 60 组对象数不变的关系换位对。交叉相反的两个问句，记录 margin 与对象读出 | 两种视觉图上优先答案应反转，且对象可识别性稳定。若识别掉点，单列感知失败 | 240 次前向，加对象识别检查 |
| E4 公开权重复核 | 同一 7B 原模型和 LoRA 发布权重，100 对 FINER 加 50 张 AMBER 描述。分开计召回、长度、重复和无效 MCQ | 低幻觉伴随覆盖下降时登记权衡。若生成上限或解析规则解释收益，先冻结同协议 | 约 500 次推理 |

## 9. 复现清单

- [x] CVF 正文、补充、arXiv 版本、关键表号与作者代码提交。
- [x] [FINER-CompreCap](https://huggingface.co/datasets/xiaorui638/finer-comprecap)、[FINER-DOCCI](https://huggingface.co/datasets/xiaorui638/finer-docci)、[FINER-Tuning](https://huggingface.co/datasets/xiaorui638/FINER-Tuning-data) 以及原始 DOCCI 图像需求。
- [x] 正文和发布代码的解码、配对和解析差异。
- [ ] 固定生成参数和模型版本，复算主表并核对模型实例是否对应发布权重。
- [ ] 对齐源图像和派生数据许可，冻结稳定样本 ID、分组和 judge 配置。
- [ ] 补分层 CI、拒答/解析率、通用质量与生成长度。

## 10. 综合评分

| 维度 | 评分（1–5） | 理由 |
|---|---:|---|
| 直接相关性 | 5 | 用单项替换区分对象、属性、关系与错误前提 |
| 新颖性 | 4 | 成对 MCQ 联合约束与细粒度偏好数据 |
| 机制证据 | 3 | 输入级成对干预和训练消融，内部因果证据仍缺 |
| 实验完整性 | 4 | 双套评测、多骨干、通用任务、训练子集与人类小样本，缺配对区间 |
| 可复现性与低算力 | 4 | 公开评测与权重可复用，完整 DPO 较重且脚本默认值需对齐 |
| 知识库增量 | 5 | 补齐固定图像文本反事实，与图像编辑和多图评测互补 |

## 11. 检索标签与来源边界

- **论文事实。** CVF 主会 2026 pp. 36235–36244，书目、作者和 arXiv:2603.17662 v1 一致，v1 提交于 2026-03-18 UTC。IEEE DOI 未核实。数字以 CVF 正文和独立补充为准。
- **作者材料。** 项目、公开代码和数据卡支持评测和训练资源归属。派生数据卡的许可不能替代所用图像和上游资源各自许可。此处未重发数据或图。
- **公开评审。** 截至 2026-11-28 未发现公开评审页面。本文观察、风险分析与实验建议为本站推断，未运行研究实验。
