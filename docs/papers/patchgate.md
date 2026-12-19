---
title: "Your VLM Knows the Objects It Won't Mention: Recovering Omission in a Single Pass while Reducing Hallucination"
title_aliases:
  - "PatchGate: Narrowing the Verbalization Gap with Intrinsic Object Inventories in Frozen Vision-Language Models"
description: 从常规 prefill 的图像位置读出对象清单，联合双向 logit 编辑与图像贡献门控
authors: [Jihyung Ko, Eunji Jung, Hyeongsub Kim, Ziseok Lee, Jae Won Cho, Sanghyun Jo, Kyungsu Kim]
venue: arXiv
year: 2026
resource_type: 方法论文
direction: Token / Logit
secondary_directions: [Representation / Activation, Evaluation / Recall Trade-off]
hallucination_type: [Object hallucination, Object omission]
method_level: [Patch-level, Logit-level]
training: Training-free
status: 已精读
source_status: arXiv v2 预印本，正文与附录已核对。作者标注 Under Review，未核实正式录用
review_state: automated
arxiv_id: "2608.21819"
arxiv_version: v2
added_at: 2026-09-05
last_verified: 2026-12-19
paper_url: https://arxiv.org/abs/2608.21819v2
overview_figure: null
overview_figure_source: arXiv v2 Figure 3，未单独确认图中媒体转载授权，使用本站等价抽象
external_dependency: [WordNet, Benchmark object vocabulary, Labeled calibration images]
evidence_type: [Position and image controls, Factorial component ablation, Paired object counts, Runtime measurement]
baseline_suitability: High for recall-preserving decoding comparisons, medium for exact reproduction pending public implementation
tags: [PatchGate, VEX, VIED, Logit lens, Object inventory, Coverage, CHAIR, AMBER, POPE, Training-free]
---

# PatchGate

<div class="paper-meta"><span>arXiv v2 · 预印本</span><span>Patch / Logit</span><span>Training-free</span><span>已精读</span></div>

[arXiv v2 正文与附录](https://arxiv.org/html/2608.21819v2){ .kb-button .primary } [作者项目](https://jihyungko.github.io/patchgate/){ .kb-button } [v1 历史版本](https://arxiv.org/abs/2608.21819v1){ .kb-button }

<div class="paper-tldr"><strong>一句话总结</strong><p>v2 用常规 prefill 的图像位置状态构造清单，再以对象词 logits 编辑和图像贡献门控联合校准。AMBER Table 5 的 LLaVA-7B 对象覆盖提高 4.31 点、含幻觉描述率降低 6.30 点，同时引入 215 个基线未提及的错误对象。POPE adversarial 上召回提高，但负例误报也提高。</p></div>

## 官方方法概览图

<div class="paper-figure">arXiv v2 Figure 3 为作者方法图。图中媒体的转载权限未单独核验，以下为本站等价抽象。</div>

```mermaid
flowchart TD
    A["固定前缀、图像与后置指令"] --> B["常规 prefill 与 KV cache"]
    B --> C["图像位置词汇读出和对象清单"]
    B --> D["当前步 logits 与注意力值向量"]
    C --> E["ESI 提升与 EDE 抑制"]
    D --> E
    E --> F["候选首子词的图像贡献门控"]
    D --> F
    F --> G["选择 token 或计算二元答案边际"]
```

开放描述依次应用 logits 编辑和门控。二元 QA 直接组合被问对象的证据以调整 Yes–No 边际。

## 1. 论文速览

| 维度 | 内容 |
|---|---|
| 问题 | Caption 中的对象遗漏和错误对象提及，及二元对象存在问答 |
| 假设 | 图像位置含有生成位置尚未表达的词汇信息；利用它可恢复遗漏，同时用弱支持信号抑制错误 |
| 干预位置 | prefill 图像位置词汇读出，当前解码 logits，被选候选词的直接图像注意力分量 |
| 训练与依赖 | 冻结模型、WordNet 单 token 词表、基准对象名映射与有标签校准；无需外部检测器或在线 LLM 裁判 |
| 比较用途 | 覆盖率与错误率联合审计的推理解码基线；对象级候选路由的组件对照 |

## 2. 研究背景与核心矛盾

VLM 可能编码了可读出的对象，却在短回答中不提及它。片段可解码也可能来自类别共现与词频。论文把候选来源和生成干预分开，通过同预算从图像位置或生成位置取候选，检验哪种来源更能补回标注实体。

| 假设 | 作者证据 | 本站备择解释 |
|---|---|---|
| 遗漏对象在图像位置更易读出 | Table 2 等候选量，7B 图像位置覆盖 50.1%，生成位置 32.2% | 词表、位置数与池化仍影响可读性。对象词可读性与原生成器的因果使用量应独立检验 |
| 对象清单帮助恢复正确对象 | Table 4 固定解码规则，换生成位置或他图清单 | 同时比较 Cover 与 Hal。召回损失可以伴随更低 Hal，不能只看后者 |
| 门控可剔除部分弱证据候选 | Table 5 八组合，Gate 单用 Hal 28.10、Cover 51.17 | 模块也会压制真对象。词表匹配、固定阈值和持久拒绝都可能改变后续生成 |

## 3. 方法详解

### 3.1 VEX 的读取与输入顺序

正常图文 prefill 一次，读取 decoder 图像位置隐藏状态。固定图像前缀，图像位置先于任务指令。在该 causal mask、逐位置归一化与 MLP 条件下，后置任务词无法改变这些图像位置的状态（附录 A.1.1 的逐层依赖论证）。这一定义的 prompt-free 依赖实际模板和掩码。作者在 AMBER 1,004 图上核对原先独立 image-only 分支与常规 prefill 清单一致，见 §3.1。

### 3.2 关键量与公式

对图像位置 $p$ 和层 $\ell$ 的向量 $h_p^{(\ell)}\in\mathbb R^d$，冻结 unembedding $W_U\in\mathbb R^{|V|\times d}$ 产生全词表分布 $q_p^{(\ell)}=\operatorname{softmax}(W_U\operatorname{RMSNorm}(h_p^{(\ell)}))$。保留全词表 top-1 落在 $V_{obj}$ 的单词候选，对每个对象词 $c$ 取 $PCS(c)=\max_{p,\ell}q_p^{(\ell)}(c)$。去掉排序尾部异常间隔后，以最大相邻差中点和下限的较大值裁剪（Eqs. 2–5，Appendix A.1.1）。

VIED 用 ESI 加 $\alpha e(c)$ 到尚未提及的清单对象，其中 $e(c)$ 是每 patch 一票的归一化面积代理。EDE 在整个对象词表减 $\gamma\operatorname{ReLU}(g_t[c]-\operatorname{median}_v g_t[v])(1-PCS(c))$。基准是当前步的原始 logits $g_t$，两项相加后排序（Eqs. 6–8）。

对候选起始子词 $v$，用 KV cache 与当前 query 重建相应注意力，汇总图像位置的 value。$r_t\in\mathbb R^d$ 是各层、各 head 在图像位置的注意力加权 value 经各 head 的输出投影 $W_O^{(\ell,k)}$ 后的和。门控用 $I_t(v)=r_t^\top(\omega\odot u_v)/\lVert\omega\odot u_v\rVert_2$，其中 $u_v$ 是 unembedding 行，$\omega$ 是最终 RMSNorm gain（Eqs. 9–10）。按排序检查对象词的首子词，低于阈值即拒绝。拒绝词留在本条 caption 的集合中，未输出 token，无需回滚。$I_t$ 只度量直接读自图像位置的这一投影，文本位置与 MLP 转发的图像信息未计入。

### 3.3 QA 路径和成本

QA 在同一次前向取被问对象 $c$ 的 $I_t(c)$。附录 Eqs. D–E 将原始 Yes–No logit margin 加上 $\alpha^{qa}\max(0,I_t(c)-\theta^{qa})$，对属于 $V_{obj}$ 且不在库存的对象减 $\gamma^{qa}$，正边际输出 Yes。开放描述的 gate 跟踪逐步候选与持久拒绝，QA 只有最终边际，二者分别校准。

v2 Table B 对 7B/13B 分别设层 22–32/27–40、ESI 8/16，EDE 0.5、词表分数下限 0.02、caption gate 1.136/2.984。7B 的阈值从贡献 logit $G_t^{img}$ 的第 5 百分位取数值，再作用到 $I_t$，约对应后者的第 0.70 百分位。13B 直接取 $I_t$ 第 5 百分位。两种校准口径应同代码一起固定。RTX A6000 的 Table N 报 1.00× forward-equivalent、2.75→2.94 秒/图、14.6→17.0 GB 峰值。时间受实际输出长度影响，读取词汇及重建注意力还有计算和缓存成本。

## 4. 实验设计与关键结果

### 4.1 设置

| 项目 | v2 协议 |
|---|---|
| 模型 | LLaVA-v1.5-7B/13B 为主；ShareGPT4V-7B、InternVL3-9B 为附录跨模型比较 |
| Caption 数据 | AMBER 1,004 图，100 校准、904 评测。指令 Describe this image in detail.，最多 512 个新 token，greedy。OPERA 使用其 5 beams 与 5 attention candidates |
| 二元 QA | 官方 POPE 500 图，三个负采样 split 各 3,000 题；另 300 个不重叠 COCO 图、5,400 题用于校准。使用对象存在问题和一词回答指令 |
| 指标 | Cover 为已标注对象覆盖，CHAIR 为未支持的对象比例，Hal 为含任何此类对象的回答比例。FaithCover 是 Cover 与 $100-\mathrm{Hal}$ 的调和平均。POPE 单独报 Acc、P、R、F1 |
| 基线 | 默认冻结模型、VCD、M3ID、SPARC、HulluEdit、PND、DeCo、VGA、VISTA、OPERA、MARINE、ProjectAway、SHIELD 等。按正文 Table 3 与附录 B 核查版本和任务支持 |
| 统计 | 论文报告预设比较判据，Table 5 对全八组合及逐对象计数。主表未列按图置信区间、跨 seed 方差或显著性检验 |

### 4.2 主结果

| 设置与指标 | 原模型 | PatchGate v2 | 变化 | 原文 |
|---|---:|---:|---:|---|
| 7B AMBER Cover ↑ | 51.09 | 55.40 | +4.31 点 | Table 5 |
| 7B AMBER Hal ↓ | 34.40 | 28.10 | −6.30 点 | Table 5 |
| 7B AMBER CHAIR ↓ | 7.35 | 5.12 | −2.23 点 | Table 5 |
| 7B AMBER FaithCover ↑ | 57.4 | 62.6 | +5.2 点 | Table 5 |
| 7B AMBER 幻觉对象数 ↓ | 412 | 303 | −109 个 | Table 5 |
| 7B POPE adversarial F1 ↑ | 82.3 | 84.0 | +1.7 点 | Table E |
| 7B POPE adversarial Acc ↑ | 83.6 | 83.4 | −0.2 点 | Table E |
| 7B POPE adversarial 阳性 Recall ↑ | 76.3 | 87.2 | +10.9 点 | Table E |
| 7B POPE adversarial Precision ↑ | 89.4 | 81.0 | −8.4 点 | Table E |
| 7B POPE adversarial FPR ↓（本站估计） | 约 9.1% | 约 20.4% | +11.3 点 | Table E 四舍五入数值及官方题集 |

官方 [COCO adversarial 题集](https://github.com/RUCAIBox/POPE/blob/main/output/coco/coco_pope_adversarial.json) 实核 1,500 Yes 和 1,500 No。正负各半时，$\mathrm{Acc}=(\mathrm{Recall}+1-\mathrm{FPR})/2$，由 Table E 推算 FPR，舍入误差约 ±0.15 个百分点。POPE 是独立对象存在题，FPR 统计整个负类，无法读出同图其他正确事实转成错误的样本配对。AMBER Caption 的对象计数亦使用自己的协议。

### 4.3 消融与分析实验

| 实验 | 原文证据 | 可解释范围 |
|---|---|---|
| 来源位置 | Table 4 固定解码，改用生成位置 Cover 55.40→50.49，净恢复差 −246；换他图清单 Cover 52.12，净恢复差 −164 | 说明给定规则下，候选来源改变了召回。仍需相同前缀的对象局部反事实 |
| 清单硬拒绝 | Table 4 的 ESI＋EDE 配置将清单外对象全部拒绝，Cover 56.01→43.31，Hal 34.96→24.78 | 清单有漏检，Hal 与 Cover 必须联合看 |
| 全因子组件 | Table 5，ESI 单用 Cover 57.21、Hal 38.83；EDE 单用 50.63、29.87；门控单用 51.17、28.10 | ESI 贡献覆盖，EDE/门控控制部分命中后的错误代价；配对变化仍需单独审计 |
| 错误流向 | Table 5，full 的 303 个错误对象包括 **109 direct＋106 path＝215 新增**，由本站据表反算延续 88、去除 324 | direct 指首次提及的 token 受 ESI 提升，path 是其余随生成轨迹分叉的新错误。标签是轨迹分类，不能当作单步反事实因果归因 |
| 模型与质量 | Table L 的两种附加模型 Cover 60.3→61.1、66.7→67.3。Table M 的 7B 平均长度 77.27→72.84，Rep-4 0.27→0.35，GPT-2 PPL 13.29→15.91 | 优化幅度随模型改变。自动 fluency 与人工视觉忠实度分开解释 |
| 失败与阈值 | §5.4 报告 full 的 303 个错误中，92 个归于清单错误；提高针对 promoted token 的阈值损失 2.63 点 Cover，未带来可靠 Hal 收益 | 错误清单可能让强图像贡献分数继续放行错误对象；阈值迁移缺证据 |

### 4.4 解读

在给定 AMBER 的词表和评估协议下，等模型调用次数的编辑可以同时提高覆盖并降低错误。POPE 的 recall、F1 与负类 FPR 变化显示相同推理策略也能重排肯定与否定的代价。直接 image-attention 贡献、词汇可读性与真实图像依赖应分别验证；这批结果不足以确认属性、关系、数量、自然图外分布或长文推理的收益。

## 5. 亮点与贡献

最有复用价值的证据是把候选位置干预与逐步解码分开，再用八组合和同图错误对象的去留审计 trade-off。即使总错误下降，只读差值也会漏掉大量新错误。读图位置、实际单步资源、基于输出的覆盖指标应分别记录。

## 6. 局限与审稿风险

- 对象清单取跨 patch、层的最大词汇概率，容易受到偶发高分、对象常见性和同义词影响。WordNet 单 token 清单与基准词表有结构接近性；属同类的复数、多词和长尾实体应独立核查。
- 前缀顺序、图像 token、隔离掩码与阈值都依赖架构；同图不同提示及跨模型的迁移需要冻结阈值再查。
- AMBER/COCO 标注可能漏掉画面对象。GPT-2 PPL 是措辞代理。建议盲审新增和删去的对象，分层汇报句长、覆盖、重复、质量和重排后漏检。训练数据与 COCO 图重叠程度未知。
- 校准使用标签及基准对象名。公开资料给出样本数与协议，发布方未公开可核查的实现和完整 split 清单。作者项目标注代码随发表发布。截至 2026-12-19 未发现公开评审页面；OpenReview 标题查询返回 403。以下意见均为本站推断。

## 7. 与我的研究关系

| 用途 | 证据 |
|---|---|
| Baseline | 等解码预算对照 vanilla、仅 ESI、仅 EDE、仅 gate 和完整版本；复用其图像位置词汇读出及对象恢复/损失统计 |
| Comparison | 论文 Table 3 直接比较 [M3ID](m3id.md)、[HulluEdit](hulluedit.md)、[MARINE](marine-image-grounded-guidance.md)。进一步对齐提示、token 上限、基准词表与额外计算 |
| Related work / motivation | [VISOR](visor.md) 用真实与空白图的 logit margin；[SADT](same-attention-different-truths.md) 研究注意区域的词汇语义。可把固定前缀的 real/null/removed $\Delta$logit、PCS、head 级分量、POT/VR/PD/RBC 分数在共同对象位置上对照 |
| 个人未公开研究适配 | UNKNOWN |

### 面向 CVPR 投稿的可借鉴证据

| 证据层 | 内容 |
|---|---|
| 官方审稿指南 | 评审应给出有出处的最近邻和具体相似处，并按证据评估主张。 [CVPR 2027 Reviewer Guidelines](https://cvpr.thecvf.com/Conferences/2027/ReviewerGuidelines) |
| 论文证据 | 有同预算来源位置对照、模块全组合、多模型及效率记录。新增错误的轨迹标签、阈值泛化与实际延迟仍有边界 |
| 本站建议 | 将最近邻对照固定于同一对象、前缀、候选集和输出预算；同时汇报修复、破坏、无变化、覆盖与分层区间，展示提高 recall 后的具体错例 |

## 8. 可执行的后续实验

| 实验 | 对照与读数 | 失败条件 | 低算力预算估计 |
|---|---|---|---|
| PCS 反事实 | 同前缀的真图、空白、目标删除、同面积非目标删除，记录对象 PCS 与 logit margin | 目标删除反应不大于同面积随机删除 | 100 组、约 400 次 prefill，单卡 1–3 小时 |
| 固定首分歧 | 选 100 条成对输出，保留相同前缀，在首分歧仅替换候选分数再观察后续 | 事后 direct/path 不能预测局部替换的效果 | 单卡 2–4 小时 |
| 阈值稳定性 | 小规模同图配对 caption，按图 bootstrap 修复与新增，复算 FPR、覆盖、长度与重复 | 相近检测预算下，结论仅对调阈值的 split 成立 | 每臂约 150 图，单卡 2–4 小时 |
| 真实对象保留 | 对新增和消失对象分层盲核样例，加入词频匹配随机清单及固定长度 | 正确对象保留与基准收益方向相反 | 约 100 组，单卡 1–2 小时与人工 3–5 小时 |

## 9. 复现清单

- [x] 核对定版 arXiv v1、v2、v2 附录、作者项目与 POPE 官方 adversarial 标签。
- [x] 保存 v2 表号、校准与评估协议、方法图许可边界及原收录日。
- [ ] 等公开实现后核对注意力重建、持久拒绝、阈值尺度、WordNet 版本和图级 split。
- [ ] 独立核对真实输出的配对错误、置信区间、显存和固定生成长度的吞吐。

## 10. 综合评分

| 维度 | 1–5 | 证据 |
|---|---:|---|
| 相关性 | 5 | 同时评估对象遗漏与幻觉的解码 |
| 新颖性 | 4 | 从 prefill 图像位置建清单，加入单步图像贡献门控 |
| 机制证据 | 3 | 有来源位置、错图和组件控制，尚缺共同前缀因果归因 |
| 实验完整性 | 4 | 有跨模型、错误流向和效率，区间和自然标签不足 |
| 可复现性 / 低算力 | 3 | 单路解码，具体实现、校准 ID 尚缺 |
| 知识库增量 | 5 | 同时记录总错误、引入错误和负类误报 |

## 11. 来源边界与版本变更

v1 旧标题及稳定 slug 保留。arXiv 记录 v2 提交于 2026-12-12 19:50:49 UTC（UTC+8 为 12 月 13 日），记录为版本提交时间。作者主页标注 Under Review，归为预印本。作者项目结果已采用当前修订，页脚仍提 v1，版本与表号以 arXiv v2 为准。[版本历史](https://arxiv.org/abs/2608.21819) · [作者项目](https://jihyungko.github.io/patchgate/)

v2 用常规 prefill 替换独立 image-only forward，增加 image-contribution gate、重做校准与评测、增加错误流向和资源开销。v1 的 7B Caption Table 2 Cover/Hal/CHAIR 49.4→56.0、31.4→34.3、7.5→6.6，只作为历史报告保留。基线、指令、划分和方法均变动，表值不能当作对两版本的同协议实验。没有运行新的模型实验。
