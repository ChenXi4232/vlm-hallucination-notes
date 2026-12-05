---
title: "From Indoor to Open World: Revealing the Spatial Reasoning Gap in MLLMs"
description: 用有尺度的室外视频真值、盲测、异常场景及几何信息逐项提供，分解空间问答错误
authors: [Mingrui Wu, Zhaozhi Wang, Fangjinhua Wang, Jiaolong Yang, Marc Pollefeys, Tong Zhang]
venue: CVPR
year: 2026
resource_type: Benchmark 论文
direction: Evaluation / Benchmark
secondary_directions: [Token / Logit]
hallucination_type: [Spatial reasoning, Relation hallucination, Visual faithfulness]
method_level: [Evaluation-level, Input-level]
training: Evaluation-only
status: 已精读
source_status: CVPR 2026 主会正文、独立补充、arXiv v2、作者项目与评测代码已静态核对
review_state: automated
arxiv_version: v2
added_at: 2026-12-05
last_verified: 2026-12-05
paper_url: https://openaccess.thecvf.com/content/CVPR2026/html/Wu_From_Indoor_to_Open_World_Revealing_the_Spatial_Reasoning_Gap_CVPR_2026_paper.html
code_url: https://github.com/mingrui-wu/OSI-Bench/tree/e391fab13eecf6e0b03607ff84f38f7ed5a3ec87
overview_figure: null
overview_figure_source: CVF Figure 3，未单独核验图中街景媒体转载许可，使用本站等价抽象
external_dependency: [Stereo, LiDAR, IMU/GPS, ORB-SLAM3, CoTracker, MLLM-assisted annotation]
evidence_type: [Input ablation, Synthetic counterfactual, Geometric oracle]
baseline_suitability: High for spatial diagnostic protocols, medium for full benchmark
tags: [OSI-Bench, Spatial reasoning, Visual dependence, Metric geometry, Kinematics, Counterfactual]
---

# From Indoor to Open World: Revealing the Spatial Reasoning Gap in MLLMs

<div class="paper-meta"><span>CVPR 2026 主会</span><span>Benchmark</span><span>空间证据诊断</span></div>

[正式原文](https://openaccess.thecvf.com/content/CVPR2026/html/Wu_From_Indoor_to_Open_World_Revealing_the_Spatial_Reasoning_Gap_CVPR_2026_paper.html){ .kb-button .primary } [独立补充](https://openaccess.thecvf.com/content/CVPR2026/supplemental/Wu_From_Indoor_to_CVPR_2026_supplemental.pdf){ .kb-button } [arXiv v2](https://arxiv.org/abs/2512.19683v2){ .kb-button } [作者项目](https://mingrui-wu.github.io/osi-bench/){ .kb-button } [公开数据](https://huggingface.co/datasets/HarmlessSR07/OSI-Bench){ .kb-button }

<div class="paper-tldr"><strong>一句话总结</strong><p>OSI-Bench 从有度量尺度的室外视频构造关系、静态度量和运动问答。对不共视对象的距离题，Qwen3-VL-32B 得分从 17.5 升至 98.8，当提供全部几何量但移除公式时降至 59.2。实验把可得的几何信息与计算提示都变成了可检查的变量。</p></div>

## 官方方法概览图

<div class="paper-figure">正式论文 Figure 3 给出数据管线。街景媒体的转载范围未单独核验，下图为本站等价抽象。</div>

~~~mermaid
flowchart TD
    A["同步多传感器视频"] --> B["相机位姿与度量深度"]
    B --> C["对象身份与世界坐标轨迹"]
    C --> D["模板问答与人工抽查"]
    D --> E["原视频、盲测与几何信息对照"]
~~~

上游传感器与专家工具用于构造真值。常规评测给被测模型视频和问题，诊断实验才删除视频或额外给出几何真值。

## 1. 论文速览

| 维度 | 内容 |
|---|---|
| 任务 | 室外视频的定性关系、静态度量、动态度量。涉及相对方向与距离、对象距离、深度条件计数、位移与速度 |
| 输入和输出 | 视频或抽帧，加带对象编号与时间信息的题目。输出字母或数值 |
| 干预位置 | 输入层，操控图像可用性、场景几何，以及文本中提供的坐标与变换 |
| 外部依赖 | 同步双目、LiDAR 和 IMU，以及 SLAM、目标语义与掩膜、关键点跟踪、人工筛查 |
| 价值 | 空间关系和度量真值的诊断设计，可拆分对象匹配、定位、相机运动与计算 |

## 2. 研究背景与核心矛盾

室内数据中的类别大小、布置和物体用途常能缩小答案范围。高分可能同时来自视觉测量、熟悉类别的统计先验或题目语义。OSI-Bench 把这种解释转成几种可比较的输入操作。

| 假设 | 作者证据 | 证据类型 | 备择解释 |
|---|---|---|---|
| 部分题可以靠文本先验 | Table 3 同题提供或移除视频 | 行为干预 | 去掉视觉改变了输入分布，ID 和文字可透露答案，低增益也可能来自视觉臂本身能力弱 |
| 尺寸先验和实际视觉证据冲突时模型退化 | 正常与异常合成视频，Figure 5 与补充 Table 6 | 合成反事实 | 异常大小与渲染外观、遮挡和共视变化可能共变 |
| 信息提取与计算可分别测量 | Table 4 给出几何真值及公式 | 外部信息干预 | 文本提示格式和推理任务改变，无法据此定位视觉编码器或内部组件 |

## 3. 方法详解

### 3.1 图像到问答

1. 同步切分多传感器流。双目与 IMU 支持 ORB-SLAM3 相机位姿，校准 LiDAR 给度量深度。按时间抽取关键帧。
2. 模型为目标生成文字描述并辅助检测/分割，CoTracker 用于跨帧跟踪。将对象掩膜内的深度点通过相机位姿对齐到世界坐标，形成带对象 ID 的时空轨迹。
3. 由几何量计算真值，以模板生成问答。持续显示的数字标签消除同类对象指代歧义。人工处理低置信或编号不稳定样本。补充 §D 分析标定、位姿和 3D 注册三类误差。
4. 原视频用于主表。盲测保留题目并移除视觉。合成对照分别渲染正常与异常尺寸，保留场景布局和相机路径。几何信息实验筛选两物体不共视的距离题，并按臂向提示加入真实坐标、相机运动或公式。

### 3.2 关键量与公式

正文 Eq. 1 将对象 2 在时刻 $t_2$ 的相机坐标变换到 $t_1$ 的相机坐标系：

$$
d=\lVert R p_2+T-p_1\rVert_2 .
$$

$p_1,p_2,T\in\mathbb R^3$，坐标与平移用米。$R\in SO(3)$ 把 $t_2$ 方向变换到 $t_1$。错误可能来自选错对象、估错 $p_i$、估错相机变换，或已给足信息后算错。该式仅作用于几何真值计算和 oracle 对照，主模型无需显式输出这些张量。

普通非零数值题，补充 Eq. 2 的 Relative Accuracy 为

$$
a(\hat y,y)=\frac1{10}\sum_{k=1}^{10}
\mathbf1\left[\frac{|\hat y-y|}{y}<0.05k\right].
$$

预测 $\hat y$ 与非负真值 $y$ 采用同一单位。$k$ 表示相对误差容忍等级，MRA 为汇总得分。论文对动态题近零真值加特殊评分，实际代码差异见 §6。关系题使用四选一 Accuracy，有均匀猜测 25% 的参照。数值题需用开发集独立估计类别典型值来做文本先验基线，应避免以测试真值拟合基线。

### 3.3 成本与执行边界

被测模型无需训练或修改 KV/attention。开源和 GPT 模型常用 32 帧，Gemini 可原生接收 MP4。正文报告 GPT 图像 low-detail 模式每帧 85 tokens；实际成本还受接口、分辨率和上下文约束。作者代码说明全量数据至少需要约 160 GB 可用空间。小规模诊断可抽少量已许可片段，记录每帧规格、推理时长和错误解析频率。全量构建依赖传感器、若干专家模型和人工工作，资源需求不等于小样本评测成本。

## 4. 实验设计与关键结果

### 4.1 设置

| 项目 | 论文与补充可核对内容 |
|---|---|
| 数据 | 1,000 个室外视频剪辑，8,736 个 QA，九项任务。合成对照为 20 场景，正常与异常分别 120 题 |
| 模型 | Qwen2.5/3-VL、InternVL2/3.5、LLaVA-OneVision、LLaVA-Video、Gemini 等。骨干、抽帧、接口不完全一致 |
| Prompt | 问题与格式约束，短答案为单一字母或数值。视频模型可附帧顺序、时长与对象数字标签 |
| 对照 | 无图、正常/异常、几何信息逐项提供。人类主表子集 270 题（每任务 30），五名评估者，允许重看与预先校准 |
| 统计 | 表格为点估计。未核验到按视频或场景聚类的 paired CI。主表、盲测、合成设置需分别解读 |

### 4.2 主结果

| 实验 / 原文指标 | Baseline | 对照臂 | 差值 | 来源 |
|---|---:|---:|---:|---|
| Qwen3-VL-32B，不共视绝对距离 | Vanilla 17.5 | 双对象定位 33.8 | +16.3 | Table 4 |
| 同上 | Vanilla 17.5 | 仅相机运动 32.5 | +15.0 | Table 4 |
| 同上 | 全几何量、不提供公式 59.2 | 全几何量及公式 98.8 | +39.6 | Table 4 |
| Gemini-2.5-Pro，合成尺寸 MRA | 正常 54.7 | 异常 29.7 | −25.0 | 补充 Table 6 |
| Qwen2.5-VL-32B，合成尺寸 MRA | 正常 54.5 | 异常 28.3 | −26.2 | 补充 Table 6 |
| Human，合成尺寸 MRA | 正常 62.5 | 异常 60.5 | −2.0 | 补充 Table 6 |

正文 §4.1 行文把 Gemini 的异常尺寸写为 28.3，补充 Table 6 的 Gemini 行为 29.7、Qwen 行为 28.3。上表按可追溯的补充表分模型登记。Figure 5 的 Gemini 图注差值也与补充表不一致，因此不用于转录。CVF 正文与 arXiv v2 的 Table 4 均列 Qwen3-VL-32B 与 Gemini-2.5-Pro，本页几何主结果采用前者。

### 4.3 消融与分析实验

| 实验 | 可核验结果 | 支持与边界 | 来源 |
|---|---|---|---|
| Vision-enabled − vision-disabled | 汇总 Gemini +12.4、GPT +2.2、Qwen3-VL +5.3、人类子集 +22.6 | 输入可用性影响结果。仅给差值不能换算个人题目的视觉贡献，人类和模型需对齐样本 | Table 3 |
| 帧数增加 | Qwen3-VL-32B 的综合分 8 帧 30.2、32 帧 32.2、64 帧 32.5 | 在该实验中多帧总体增益有限，个别任务方向不一致 | 补充 Table 9 |
| 输出格式失败 | 补充 §F.1 将部分模型的低分主要归到格式不遵守 | 应分开无效回答、可解析但数值错误和关系错误 | 补充 §F.1 / Table 8 |
| 异常尺度 | 人类尺寸降 2.0，而两个模型下降约 25–26 个点 | 显示该样本域脆弱性；不能排除渲染、遮挡和相机共同影响 | 补充 Table 6 / Figure 12 |

### 4.4 结果应该如何解读

论文支持测试「提供哪些信息能修复任务表现」，并显示关系、静态数值和运动推断的误差不能混成单一机制。给出所有几何量与公式的成绩表明受测模型能完成明确的计算流程。仅凭行为消融无法把错误定位到视觉编码器、跨模态连接或特定 head。更低的开放世界得分也不能单凭两个数据集比较归为训练集过拟合。

## 5. 亮点与贡献

同题盲测、可控异常尺度和分步几何 oracle 对准三种不同失效：依赖文本、依赖物体典型大小、缺失坐标或变换信息。动态真值来自有尺度的多传感器流程，上游模型和标定误差可单列，避免用一个 VLM 的描述替代测距真值。

## 6. 局限、指标漏洞与审稿风险

- **标注与生态有效性。** 数字标记可降低对象匹配难度并改变图像分布。遮挡、标定偏移、相机位姿误差和远处稀疏深度都可能影响答案。训练语料、来源地与摄像条件的覆盖未公开到可排除泄漏的程度。
- **论文与代码。** 补充 §E.2 写近零真值低于 $ST$ 时走特殊分支，发布代码只判断真值等于零。动态 $ST$ 为位移/速度 0.30、轨迹长度 2.0。代码用“小于等于”比较、从输出取最后一个数值，须分开核算边界样本。代码总分按问题取均值，展示的跨任务均值应明确是否等权。没有结果生成环境可证明公开提交就是主表版本。
- **语言、代理与开放生成。** 全空、错视频、仅取首帧和保留原 ID 的盲测应区分。固定数字或选项命中不直接衡量对象幻觉、长期漂移、生成长度、重复或开放召回。固定基准评分依赖数值/字母解析，数据构造另有模型辅助。增加全链路误差类别与无效分母。
- **公平比较。** 原生视频与统一抽帧各有实际用途。机制推断应分别固定视野、像素、视觉 token、时长与生成上限。人工可回放与预校准，模型若仅单次看固定帧应显式登记。

## 7. 与我的研究关系

个人未公开研究适配 **UNKNOWN**。公开比较如下。

- **Baseline 价值。** 几何 oracle 与盲测协议 High，整卷复算 Medium，开放物体幻觉的直接主基准 Low。[MIOH](mioh.md) 同样拆分空间任务和对象来源，这里增加度量和相机运动真值。[FINER](finer.md) 固定图像改文本，本工作固定题目改视觉可用性或提供几何量。关系是本站按共通问题组织。
- **机制衔接。** 对定性题，可在固定前缀上记录正确与对手选项的 logit margin，在真实、空白、同域错图和几何反事实间比较。token/head 层可做局部遮蔽与等预算随机对照。POT/VR/PD/RBC 等可作补充代理，其分数须与可测几何真值独立核验。不能把“可读出位置”作为模型在解答中使用位置的证明。

### 面向 CVPR 投稿的可借鉴证据

| 层次 | 证据 |
|---|---|
| 官方指南 | [CVPR 2027 Reviewer Guidelines](https://cvpr.thecvf.com/Conferences/2027/ReviewerGuidelines) 要求针对贡献、方法、证据和限制给出具体评价 |
| 论文实际证据 | Table 3 盲测，Table 4 逐项几何 oracle，补充 Table 6 与 9 约束尺度与帧数解释 |
| 本站建议 | 对齐同骨干和视觉预算，报告正常/异常两臂、关系与计数、配对 CI、格式错误和近零真值。相邻工作比较应覆盖室内基准与有尺度的室外基准 |

## 8. 可执行的后续实验

| 实验 | 数据与比较 | 记录及失败条件 | 预计成本 |
|---|---|---|---|
| E1 视觉依赖 | 60 个公开视频片段，真实/同域错视频/空白，题目与选项不变 | 配对 margin、两端均正确、错误解析。若错视频与真实相当，无法支持该视觉依赖 | 180 次推理 |
| E2 分开定位与计算 | 50 道不共视距离题，原始、定位、相机运动、全信息、全信息加公式 | 保存分数和原始答案，按共享场景聚类。若只换输出格式也提升，应保留格式效应 | 250 次短答 |
| E3 关系与数量反事实 | 50 组公开可复核合成图，分别做固定数量的换位与固定关系的增减 | 先确认对象可辨认。若改动同时破坏可见性，剔除或独立标注 | 200 次短答，另计人工抽查 |
| E4 计分敏感性 | 冻结已有公开预测或离线手工构造边界值，同批按论文和代码评分 | 按近零、阈值边界、非法输出分层；若排序变化，结论需绑定计分版本 | 无模型推理 |

## 9. 复现清单

- [x] CVF 正文、补充、arXiv v2、作者项目和评测代码版本。
- [x] 主表、控制变量、失败例及计分差异分别记录。
- [ ] 冻结数据与模型快照、温度和生成上限、近零策略与完整样本 ID。
- [ ] 取得逐样本结果或按同配置复算，补充配对 CI、错误解析率与实际成本。
- [ ] 核对源视频及衍生样本的许可范围。需要开放生成比较时单独测覆盖、长度、重复和通用能力。

## 10. 综合评分

| 维度 | 分数 | 根由 |
|---|---:|---|
| 直接相关性 | 4 | 拆解空间、计数和视觉依赖；任务中心是空间问答 |
| 新颖性 | 4 | 开放世界有尺度视频与分阶段几何对照 |
| 机制证据 | 3 | 行为干预与真值 oracle 清晰，缺内部定位 |
| 实验完整性 | 4 | 跨模型、反事实、人工子集和帧数分析，缺聚类统计 |
| 可复现性/低算力 | 3 | 开源评测可抽小样本，整库成本高且代码和论文评分有差异 |
| 知识库增量 | 5 | 给对象、位置、相机运动与计算分离提供新入口 |

## 11. 检索标签与来源边界

- **来源。** Mingrui Wu 等，CVPR 2026 主会 16789–16799。arXiv:2512.19683 v2（2025-12-29）已核对。IEEE DOI 未核实。主结果引自 CVF 正文与独立补充。
- **作者实现及数据。** [固定代码提交](https://github.com/mingrui-wu/OSI-Bench/tree/e391fab13eecf6e0b03607ff84f38f7ed5a3ec87) 的 OSIBench 目录给出模板和计分。由作者项目直接链接的数据仓库标记 Apache-2.0。上游街景媒体许可仍需另查，未下载或重发完整视频。
- **公开评审与本站推断。** 截至 2026-12-05 未发现公开评审页面。证据范围、基线判断、混淆说明和后续实验为本站分析，未运行模型实验。
