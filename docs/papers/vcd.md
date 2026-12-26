---
title: "Mitigating Object Hallucinations in Large Vision-Language Models through Visual Contrastive Decoding"
title_aliases: [VCD, Visual Contrastive Decoding]
description: 以原图和噪声图的双路 logits 对比缓解对象幻觉，并审计候选筛选和负类误报
authors: [Sicong Leng, Hang Zhang, Guanzheng Chen, Xin Li, Shijian Lu, Chunyan Miao, Lidong Bing]
venue: CVPR
year: 2024
resource_type: 方法论文
direction: Token / Logit
secondary_directions: [Evaluation / Benchmark]
hallucination_type: [Object hallucination, Attribute hallucination]
method_level: [Input-level, Logit-level]
training: Training-free
status: 已精读
source_status: CVPR 2024 主会正文、arXiv v1 附录、出版者 DOI 元数据和作者代码已核对
review_state: automated
arxiv_id: "2311.16922"
arxiv_version: v1
doi: "10.1109/CVPR52733.2024.01316"
added_at: 2026-12-26
last_verified: 2026-12-26
paper_url: https://openaccess.thecvf.com/content/CVPR2024/papers/Leng_Mitigating_Object_Hallucinations_in_Large_Vision-Language_Models_through_Visual_Contrastive_CVPR_2024_paper.pdf
code_url: https://github.com/DAMO-NLP-SG/VCD/tree/d6568ff81b8fd306a49e630df44f2db5c2300191
overview_figure: null
overview_figure_source: CVF 正文 Figure 1；图内媒体转载许可未独立核实，使用本站等价抽象
external_dependency: [Second image-conditioned branch, GPT-4V for open-ended evaluation only]
evidence_type: [Image perturbation, Decoding ablation, Multi-run evaluation]
benchmarks: [POPE, MME, LLaVA-Bench]
baseline_suitability: High for visual contrastive decoding with matched generation budgets
tags: [VCD, Contrastive decoding, Visual perturbation, Language prior, POPE, MME]
---

# Visual Contrastive Decoding（VCD）

<div class="paper-meta"><span>CVPR 2024 主会</span><span>Token / Logit</span><span>Training-free</span></div>

[CVF 正文](https://openaccess.thecvf.com/content/CVPR2024/papers/Leng_Mitigating_Object_Hallucinations_in_Large_Vision-Language_Models_through_Visual_Contrastive_CVPR_2024_paper.pdf){ .kb-button .primary } [arXiv v1 正文及附录](https://arxiv.org/abs/2311.16922v1){ .kb-button } [作者实现](https://github.com/DAMO-NLP-SG/VCD/tree/d6568ff81b8fd306a49e630df44f2db5c2300191){ .kb-button }

<div class="paper-tldr"><strong>一句话总结</strong><p>VCD 在共享生成前缀上对比原图和噪声图的下一词分数，并以原图分布约束候选。CVF Table 1 中，LLaVA-1.5 在 A-OKVQA adversarial 的 F1 从 75.15 升至 77.73，precision 从 72.08 降至 70.01。正负分开报告才能看清干预代价。</p></div>

## 官方方法概览图

<div class="paper-figure">CVF Figure 1 展示原图与扰动图的对比。图中媒体的转载权限未单独核验，以下为本站等价抽象。</div>

```mermaid
flowchart TD
    A["图像、问题与共享前缀"] --> B["原图 logits"]
    A --> C["高斯噪声图 logits"]
    B --> D["logit 差与原图候选集合"]
    C --> D
    D --> E["掩蔽后归一化采样"]
    E --> F["新 token 写入共同前缀"]
```

## 1. 论文速览

| 维度 | 内容 |
|---|---|
| 目标 | 对象存在误报与漏报，兼查颜色、位置、计数等视觉问题 |
| 干预 | 构造全图扰动作为对比分支，在词表 logits 上重排候选 |
| 模型 | 同一冻结 VLM，两条条件不同的分支，共享生成出的文本前缀 |
| 依赖 | 双路计算和缓存。GPT-4V 仅用于论文中的开放描述评测 |
| 主要价值 | 检验输入级反事实与双路解码的低门槛经典基线 |

## 2. 研究背景与核心矛盾

作者观察到扰动加重时，模型更容易输出高频或与图中对象共现的词。比如在 Figure 2 的异常颜色图像案例中，噪声增大后正确颜色的相对概率降低。Figure 3 的词频和共现统计支持这一路径作为候选解释。噪声也同时改变可辨认性、视觉编码分布和模型置信度，单凭扰动结果无法把变化分解为语言记忆与视觉信息缺失。

| 假设 | 论文证据 | 备择解释 |
|---|---|---|
| 低质量视觉会放大语言和统计先验 | CVF Figures 2、3、6 对比颜色、对象共现和噪声强度 | 全图噪声可能使模型遭遇分布外输入，或同时破坏多对象之间的所有线索 |
| 对比重排能够提升答案质量 | Table 1 多骨干对比，Table 3 开放描述 | 正类召回变化、输出格式或候选裁剪也会贡献分数 |
| 候选约束减少不合理词被抬高 | arXiv Appendix B 的 $\beta$ 消融 | 单独用原分布截断也可能起效，需要 $\alpha=0$ 并开启相同 mask 的对照 |

## 3. 方法详解

给定预处理图像 $x_0$、噪声时间步 $T$、文本问题 $q$ 与生成前缀 $y_{<t}$，按 Eqs. 1–2 得到 $x_T=\sqrt{\bar a_T}x_0+\sqrt{1-\bar a_T}\epsilon$，其中 $\epsilon$ 为与图像张量同形状的标准高斯噪声，$\bar a_T$ 是方差日程累积保留系数。作者代码在图像处理后向像素张量注噪，一次合成噪声图，无需运行扩散模型或逐步采样 $T$ 次。

用同一冻结解码器，分别读取原图与噪声图的当前步 logits $z_t, z'_t\in\mathbb R^{|V|}$。Eqs. 3–5 的重排为
$$
\widetilde z_t(w)=z_t(w)+\alpha[z_t(w)-z'_t(w)],\qquad
H_t=\{w:z_t(w)\ge\max_u z_t(u)+\log\beta\}.
$$
其中 $V$ 是输出词表，$\alpha$ 调节视觉差分的权重，$\beta>0$ 时集合 $H_t$ 等价于原图概率至少达到最大概率的 $\beta$ 倍。$\beta=0$ 表示不裁剪。对集合之外置负无穷，集合内归一化采样。对当前词的原图支持高、噪声图支持低时，词相对更可能被选中。用同一个新 token 更新两支的文本前缀，并各自更新 KV cache。

发布代码的 `vcd_sample.py` 在原词分数上做 $\log\beta+\max z_t$ 的阈值，之后调用 logits processor/warper 和 multinomial。独立 `model_kwargs_cd` 给噪声支路保存生成状态。需要能读取两路完整词表 logits。预计每生成 token 需要两次模型分支计算，额外显存取决于图片和文本长度、KV 布局与批处理。论文没有给出可直接复用的墙钟或显存主表。

### 3.1 正文、附录与代码参数

| 来源 | 可复现参数 |
|---|---|
| CVF §4.1、arXiv Appendix A | 主实验 $\alpha=1,\beta=0.1,\gamma=0.1$。POPE $T=999$，MME 与 LLaVA-Bench $T=500$。默认直接采样 |
| 公开脚本 | `llava1.5_pope.bash` 默认 $\alpha=1,\beta=0.2$、noise step 500。采样内部未传权重时另有 $\alpha=0.5$ 回退 |
| 公开实现 | 日程在 1,000 个索引上对 sigmoid 曲线缩放到约 $10^{-5}$ 至 $0.005$，再累乘。接口没有将论文 $\gamma$ 作为显式 CLI 参数。LLaVA 评测入口默认 temperature 1、top-p 1、不显式设 top-k、新 token 上限 1,024 |

表格复现应固定代码版本、噪声索引、采样器和模型适配器，再比对 noisy 分支的实际像素统计与论文设置。公开脚本的默认分值不能当作 Table 1 的冻结配置。

## 4. 实验设计与关键结果

### 4.1 设置

| 项目 | 论文口径 |
|---|---|
| 模型和基线 | LLaVA-1.5、InstructBLIP、Qwen-VL 的 7B 级模型，和同一骨干的 Regular direct sampling 对比。附录含 13B |
| POPE | MSCOCO、A-OKVQA、GQA 各数据源 500 图，随机/热门/对抗三种负采样。每个数据源每个设置 3,000 问，九组共 27,000。正负题各半 |
| MME | Existence、Count、Position、Color 关注幻觉；分数为官方 Acc 与 Acc+ 之和，其中 Acc+ 按每图两题全对 |
| 公共问法 | POPE 使用对象存在的是/否问句。对话模板随模型适配。公开 LLaVA 入口将问题包装成该模型的图文对话 |
| 开放描述 | LLaVA-Bench 24 张图、60 条问题，GPT-4V 按 10 分制评价准确性和详细性，见 Appendix E。开放任务与 POPE 二元评价分列 |
| 统计 | 作者在 POPE/MME 报告 5 次运行的均值与标准差。种子波动不能取代按图划分的配对置信区间 |

### 4.2 主结果

| 模型、任务、指标 | Regular | VCD | 变化 | 原文 |
|---|---:|---:|---:|---|
| LLaVA-1.5，MSCOCO random F1 ↑ | 81.33 ± 0.41 | 87.16 ± 0.41 | +5.83 点 | CVF Table 1 |
| LLaVA-1.5，A-OKVQA adversarial F1 ↑ | 75.15 ± 0.23 | 77.73 ± 0.29 | +2.58 点 | CVF Table 1 |
| 同设置，Precision ↑ | 72.08 ± 0.53 | 70.01 ± 0.40 | −2.07 点 | CVF Table 1 |
| 同设置，Recall ↑ | 78.49 ± 0.38 | 87.36 ± 0.15 | +8.87 点 | CVF Table 1 |
| 同设置，Accuracy ↑ | 74.04 ± 0.34 | 74.97 ± 0.39 | +0.93 点 | CVF Table 1 |
| 同设置，FPR ↓（本站从表估计） | 约 30.41% | 约 37.42% | +7.01 点 | CVF Table 1，正负平衡 |
| LLaVA-1.5，MME 四子任务合计 ↑ | 565.33 ± 32.92 | 604.66 ± 18.76 | +39.33 分 | CVF Table 2 |
| LLaVA-1.5，开放描述 GPT-4V 准确性 / 详细性 ↑ | 3.23 / 3.54 | 4.15 / 3.85 | +0.92 / +0.31 | CVF Table 3 |

在作者发布的 A-OKVQA adversarial 文件中核对正负计数。正负各半时 $\mathrm{FPR}=1+\mathrm{Recall}-2\mathrm{Accuracy}$。这是按组平均值反算的负例误报率，精度受舍入影响。F1 上升和误报增加能够同时发生；该边际变化无法确认哪个具体描述事实被破坏。

### 4.3 消融与分析实验

| 原文证据 | 结果与边界 |
|---|---|
| arXiv Table 4，噪声强度 | MME 幻觉子集 $T=500$ 得到 591.67，$T=999$ 得到 557.78。大噪声非单调有益，且感知总分可能呈不同方向 |
| arXiv Table 6，候选约束 | $\beta=0$ 得 577.22，$\beta=0.1$ 得 591.67，$\beta=0.5$ 得 635.00。该样本上的最优值应与调参划分一同报告 |
| arXiv Table 7，采样 | POPE random 的 greedy 对照 F1 85.54→88.02。噪声本身有随机性，greedy 的 VCD 仍有运行间波动 |
| CVF Table 2，子任务退化 | Qwen-VL Position 131.67→128.00，InstructBLIP Position 66.67→64.00。不能把整体 MME 提升外推到每项视觉能力 |
| CVF Table 3，打开输出的评测 | GPT-4V 评分改善提供开放任务的早期证据。没有同图完整对象标注与每样本人工一致率，无法估计覆盖、长度或重复带来的偏差 |

### 4.4 解读

这组实验支持使用同一骨干的视觉条件差分重排输出，在几种对象问答和感知评测上获得收益。噪声图依然含视觉信息，也可能带来训练分布外信号。要判定某个 token 的差分是因为对象真实变化，需要语义局部反事实、固定前缀与无关区域对照。要评估选择性修复，还应对每图统计修复、误伤、无变化和新错误。

## 5. 亮点与贡献

VCD 把原图和扰动图的差异落实到每一步的词表打分，构成无需训练的公开基线。候选约束和差分权重的实现解耦，方便检查正类召回、负类拒绝和文本保留是否分别来自同一组件。研究价值在于明确了双路解码的输入、干预和成本标准。

## 6. 局限与审稿风险

- **代理效度。** 噪声负支的打分同时包含语言、共享图像特征和受扰视觉信息。强噪声也会删除本来支持正确候选的局部证据。
- **基准与数据重叠。** POPE 依赖对象标注和同现难负例。原图可能包含漏标对象或训练中见过的类别、模板。记录人工核验的负例子集、同图聚类和语义最小对。
- **生成与评判。** 开放描述的准确性和详细性来自 GPT-4V。应同时报告正确事实覆盖、句长、重复、任务质量、外部裁判一致率。稀有对象、多词属性和长文本的迁移缺少相同协议的证据。
- **效率与复现。** 双分支需要相同前缀并行或串行执行。缓存共享错位会改变结果，官方公开脚本默认值也与论文不同。旧代码依赖的 Transformers 调用方式需固定。
- 截至 2026-12-26 未发现公开评审页面。公开搜索核到论文与作者实现，OpenReview 公开页面未提供可确认的该篇评审。局限分析为本站判断。

## 7. 与我的研究关系

| 用法 | 证据与选择 |
|---|---|
| Baseline | 使用同一冻结模型和相同采样器，与 vanilla、原图截断、两步对比等预算设置并列 |
| Comparison | [M3ID](m3id.md) 采用视觉信息差和时间权重，属于相关 token/logit 基线。 [PatchGate](patchgate.md) Table 3 直接比较 VCD，同样报告对象幻觉与覆盖 |
| Related work | [VISOR](visor.md) 用 real/null 边际处理属性，而 VCD 用全图噪声作为负支。给语义对象删除图时应保持词表和前缀不变，再量化分差 |
| Motivation | 用候选对的 $\Delta$logit、head/视觉位置局部干预及 POT/VR/PD/RBC 并行审计视觉依赖，比较这些代理在图像变化和词频变化下的稳定性 |
| 个人未公开研究适配 | UNKNOWN |

### 面向 CVPR 投稿的可借鉴证据

| 证据层 | 内容 |
|---|---|
| 官方评审材料 | 评审应对实质性技术贡献、证据和可复现性作具体判断。 [Reviewer Guidelines](https://cvpr.thecvf.com/Conferences/2027/ReviewerGuidelines) · [Reviewer Training Material](https://cvpr.thecvf.com/Conferences/2027/ReviewerTrainingMaterial) |
| 论文实际证据 | 有三骨干、三数据源、多次运行、采样与噪声消融。某些属性任务和难负例指标退化，开放描述的人工与逐图统计有限 |
| 本站建议 | 用相同算力比较全图噪声、语义反事实和固定随机对照，记录基线和干预的 TP、FP、覆盖、响应长度、延迟与按图配对区间 |

## 8. 可执行的后续实验

| 实验 | 对照和主要读数 | 失败条件 | 低算力成本估计 |
|---|---|---|---|
| 负支有效性 | 100 个题组固定共同前缀，比较全图噪声、空白、目标删除和同面积非目标扰动的 Yes–No margin | 目标删除效果不强于无关扰动 | 约 400 次短前向，单卡 1–3 小时 |
| 候选 mask 贡献 | 同一正负分层集合比较 vanilla、仅 mask、仅差分、full，报各臂 confusion matrix | full 的收益在只开 mask 时已解释或负例误报明显增加 | 150 对，单卡 2–4 小时 |
| 词频与模板 | 保持图像，重新排列回答选项并用多个同义题模板，分组误报及校准 | 取词方向或模板变化改变方法排名 | 100 组，单卡 1–3 小时 |
| 开放输出保留 | 100 图冻结采样和 token 预算，统计原输出真事实保留、错误移除和新增，并人工抽查 | 幻觉率降低主要由丢失真对象或截短造成 | 单卡 2–4 小时及约 3 小时人工 |

## 9. 复现清单

- [x] 核对 CVF 正文、出版者 DOI 记录、arXiv v1 正文与附录 A–E、作者代码与题集。
- [x] 静态核对分支缓存、候选 mask、采样和公开 Bash 参数，保留正文与默认值的差别。
- [ ] 按同图分层和冻结解码配置逐样本重算，记录 FPR、正确覆盖、置信区间及时间和显存。
- [ ] CVF 独立补充文件直连返回 403，本文补充表引用绑定 arXiv v1 完整附录，待独立文件可访问时核对对应关系。

## 10. 综合评分

| 维度 | 分值 | 理由 |
|---|---:|---|
| 相关性 | 5 | CVPR 视觉差分解码必比基线 |
| 新颖性 | 4 | 同骨干内直接对比原/扰动视觉条件 |
| 机制证据 | 2 | 行为扰动与概率诊断，机制定位仍开放 |
| 实验覆盖 | 4 | 三骨干、POPE 多源、MME、参数消融和开放样例 |
| 低算力复现 | 4 | 作者脚本和题集可用，双前向及参数口径需要对齐 |
| 站内新增 | 5 | 补齐多个现有 CVPR 方法直接使用的视觉对比基线 |

## 11. 来源边界

CVF 正文页码 13872–13882 与 IEEE 出版者提交的 DOI 元数据一致。主表数值取 CVF 正文，消融表号取 arXiv v1 完整附录，额外误报率是本站按平衡题集反算。代码以固定提交为准。未运行模型实验。 [出版者 DOI](https://doi.org/10.1109/CVPR52733.2024.01316)
