---
title: 2026-12-12：HalLoc、ACCV 正式卷与视觉反事实候选
description: CVPR 词级幻觉检测精读，ACCV 正式卷分轨扫描与近期理论和机制候选
tags: [Literature audit, CVPR, ACCV, Token localization, Visual evidence]
---

# 2026-12-12 来源核验

从已部署的 [PR #21](https://github.com/ChenXi4232/vlm-hallucination-notes/pull/21) 继续。复核其 [Pages 运行](https://github.com/ChenXi4232/vlm-hallucination-notes/actions/runs/47462053079) 和 [OSI-Bench 页面](../papers/osi-bench.md)。[扫描账本](https://github.com/ChenXi4232/vlm-hallucination-notes/blob/main/docs/reading-notes/research-atlas-scan-20261212.json) 记录版本、初次观察时间、游标、候选判定与发布核验条件。

## CVPR 历史补齐

本轮新增 [HalLoc](../papers/halloc.md) 一篇。CVPR 2025 主会、四类词级幻觉定位。正文 Table 4 报告 Caption 的对象/属性/关系 F1 分别从 InternVL＋VisualBERT 的 0.58/0.37/0.46 变为用图像与文本的 VisualBERT 变体的 0.68/0.64/0.71。VQA 属性 F1 在两组却是 0.94 与 0.77。比较应分别控制隐藏状态、任务、词粒度和正类率。

论文结果给出的基线适用于合成注入后的词级检测。对自然回答，需要按图和模板分组，锁阈值，检查 span 边界、正确事实保留与额外延迟。Table 4 与 Table 7 的 Caption 场景分数 0.76/0.71 分别登记。公开实现的 ResNet 冻结状态待复现核证。已核对正式正文与独立补充、arXiv v1、作者项目、代码和数据卡。截至 2026-12-12 未发现公开评审页面。

## 论文集与投稿政策

依 [CCF 第七版发布页](https://www.ccf.org.cn/Academic_Evaluation/By_category/) 与此前核存的同版[官方勘误 PDF](https://www.ccf.org.cn/ccf/contentcore/resource/download?ID=112CF3BF7E1140ACEB271ADAED12A67ADFABB8FF099E40C2759502A85C8A281F) 核对分类。相关人工智能 A 类会议包括 AAAI、NeurIPS、ACL、CVPR、ICCV、ICML、ICLR；期刊包括 Artificial Intelligence、TPAMI、IJCV、JMLR；ACM MM 为图形学与多媒体 A 类。EMNLP、ECCV、IJCAI 为 B 类，ACCV 为 C 类。正式长文、Findings 和 Workshop 分轨。PDF 直连本轮返回 503，核验使用上次下载的官方同版文件。

| Venue / 官方来源 | 2026-12-12 状态 |
|---|---|
| [CVF](https://openaccess.thecvf.com/menu) | CVPR 2026 主会、Workshop、Findings 已分别于 05-23、05-26、05-27 公开。三届主会目录可访问；本轮按严格正式 HTML 链接去重为 4,042 / 2,871 / 2,715，旧 2024 题名计数为 2,716。保留历史题名游标。 |
| [CVPR 2027 日期](https://cvpr.thecvf.com/Conferences/2027/Dates) / [作者指南](https://cvpr.thecvf.com/Conferences/2027/AuthorGuidelines) / [审稿指南](https://cvpr.thecvf.com/Conferences/2027/ReviewerGuidelines) | 摘要注册、全文、补充为 2026-11-10、11-16、11-23 AoE。评审释放 2027-01-25 AoE，最终决定 02-25 AoE，主会 06-22 至 06-24。未发现已公布的正式论文集或已登记提交规则的新变化。 |
| [ACCV 主会](https://openaccess.thecvf.com/ACCV2026?day=all) / [Workshop](https://openaccess.thecvf.com/ACCV2026_workshops/menu) / [官方日历](https://accv2026.org/) | 两轨实际公开 2026-12-07，本站账本首次观察 12-12。录用通知为 09-20，会议主会为 12-16 至 12-18，两者均单独登记。 |
| [NeurIPS 2026 会议页](https://neurips.cc/Downloads/2026) / [正式卷](https://proceedings.neurips.cc/) | 2026 有公开活动入口 9,275 个，包括非论文活动。比对历史快照，无新 ID，旧索引的 152989 未在本次列表出现；原因待核。正式卷索引仍至 NeurIPS 2025。 |
| [AAAI-27 日历](https://aaai.org/conference/aaai/aaai-27/submission-instructions/) / [OpenReview](https://openreview.net/group?id=AAAI.org/2027/Conference) / [正式卷归档](https://ojs.aaai.org/index.php/AAAI/issue/archive) | 11-30 录用通知日已过。OpenReview 公共接口返回 403，归档直连为验证页。未核实新主会正式论文批次；2027 年会议日期 02-16 至 02-23。 |
| [ACL 2026](https://aclanthology.org/events/acl-2026/) / [ACL 2027](https://2027.aclweb.org/) / [EMNLP 主会](https://aclanthology.org/volumes/2026.emnlp-main/) / [EMNLP Findings](https://aclanthology.org/volumes/2026.findings-emnlp/) | ACL 2027 于 12-10 发布第二次主会征稿，ARR 截止仍为 2027-01-04 AoE。EMNLP 2026 两卷去卷首后为 2,704/2,478，同 URL 修订待核。 |
| [ICML 2026](https://proceedings.mlr.press/v306/) / [ICLR 2027](https://iclr.cc/Conferences/2027/Dates) / [ICCV 2027](https://iccv.thecvf.com/Conferences/2027) | ICML 既有正式卷，保留历史游标。ICLR 2027 仍处评审阶段；ICCV 2027 会议官网已可查，未核实新正式卷。 |
| [IJCAI 2026](https://ijcai.org/proceedings/2026/) / [ECCV 2026](https://eccv.ecva.net/Conferences/2026) / [ACM MM 2026](https://doi.org/10.1145/3767308) | 既有正式入口。ACM MM 的出版元数据维持 11-09 在线、11-10 纸本。保留既有扫描覆盖边界。 |
| [JMLR 27](https://jmlr.org/papers/v27/) / [IJCV Online First](https://link.springer.com/journal/11263/online-first) / [TPAMI Early Access](https://www.computer.org/csdl/journal/tp/early-access) / [AI 在版论文](https://www.sciencedirect.com/journal/artificial-intelligence/articles-in-press) | JMLR 244 个 URL 与 11-21 快照加 11-28 已核的五页一致；同 URL 修订待核。IJCV、TPAMI、AI 的近期逐文覆盖有缺口，未推进各自全文游标。 |

ACCV 主会和 Workshop 触发批量扫描。公开列表主会 373 个链接，11 个 Workshop 下共 85 个去重链接；题名筛出主会 23 条、Workshop 4 条，核到 26 条官方摘要。1 条视频情绪识别摘要请求返回 503，保留缺口。筛查范围是词表加命中摘要，未穷尽全卷摘要。主要新证据线索是压缩前后对象事实的成对变化，以及辅助信号的门值与实际行为干预分离。目前均为候选。

arXiv cs.CV、cs.AI、cs.CL 可见公告日 12-07 至 12-11 共 3,090 个去重 ID，查验题名命中的 38 条摘要与版本历史。提交日、公告日和修订日分别入账。结合正式批次，本轮有 17 个新增待读候选，另 48 条经范围、材料可得性或优先级筛出。HalLoc 属 CVPR 历史补齐。正式或预印本未满足深读证据门槛的条目均保留在候选层。本轮没有新增理论 Note。

表内六项依次为相关性、新颖性、机制证据、实验完整性、低算力复现价值、知识库增量。处置依据来自官方摘要与可核查的实验线索，正文复核前保留分数暂定状态。

## ACCV 2026 正式论文候选

| 优先级 | 来源 | 六项评分 | 证据与待核验项 |
|---|---|---|---|
| P1 | [The Gate Always Closes](https://openaccess.thecvf.com/content/ACCV2026/html/Farazi_The_Gate_Always_Closes_On_Injecting_Auxiliary_Signals_into_Frozen_ACCV_2026_paper.html)（主会） | 5/5/3/3/4/5 | 门值、实际干预和损失不等价，提供多骨干和公开资源线索；需核归一化对照和命题假设。 |
| P1 | [Same Outputs, Opposite Verdicts](https://openaccess.thecvf.com/content/ACCV2026/html/GyeomSoo_Same_Outputs_Opposite_Verdicts_Object-Claim_Churn_in_Compressed_Vision-Language_Models_ACCV_2026_paper.html)（主会） | 5/5/2/3/3/5 | 成对计量新添和消失的对象 claim；需核预注册端点、部分复制失效、人工核验与 COCO 缺失标签。 |
| P1 | [Purified Attended Evidence](https://openaccess.thecvf.com/content/ACCV2026/html/Wang_Knowing_Where_to_Look_Is_Not_Enough_Purified_Attended_Evidence_ACCV_2026_paper.html)（主会） | 5/4/2/2/3/4 | 剔除 attention sink 后回注证据；需比无过滤、等预算随机区域与上下文保留。 |
| P1 | [Spatial Head-guided Contrastive Decoding](https://openaccess.thecvf.com/content/ACCV2026/html/Huang_Spatial_Head-guided_Contrastive_Decoding_for_Hallucination_Mitigation_in_Large_Vision-Language_ACCV_2026_paper.html)（主会） | 5/4/2/2/3/4 | 区域特定 head 增益与负支遮蔽；需核等预算拆分消融、正确对象保留。 |
| P2 | [Query-Driven Contrastive Decoding](https://openaccess.thecvf.com/content/ACCV2026/html/Shimomura_Query-Driven_Contrastive_Decoding_for_Hallucination_Mitigation_in_LVLMs_ACCV_2026_paper.html)（主会） | 5/3/2/2/4/4 | 按问题名词遮蔽构造固定对比分支；需核属性或关系场景的覆盖。 |
| P2 | [Can You Trust the Benchmark?](https://openaccess.thecvf.com/content/ACCV2026W/TrustFMI/html/Pakull_Can_You_Trust_the_Benchmark_Stress-Testing_the_Evaluation_of_VLM-generated_ACCVW_2026_paper.html)（Workshop） | 4/4/2/2/3/4 | 放射描述基准压力测试可借鉴评价器稳健性；需核领域假设和通用可迁移性。 |
| P2 | [Fourier Transcoder](https://openaccess.thecvf.com/content/ACCV2026/html/Cho_FTC_Fourier_Transcoder_for_Monosemantic_Sparse_Feature_Decomposition_in_Vision_ACCV_2026_paper.html)（主会） | 4/4/2/3/2/4 | 以视觉概念激活做等剂量 steering；需核可读性、因果控制与自然 hallucination 标签的桥接。 |
| P2 | [ExpVG](https://openaccess.thecvf.com/content/ACCV2026/html/Kang_ExpVG_Investigating_the_Design_Space_of_Visual_Grounding_in_Multimodal_ACCV_2026_paper.html)（主会） | 4/3/2/2/3/4 | grounding 设计空间有迁移价值；需核定位真值、视觉开销与关系细粒度。 |

## arXiv 增量候选

| 优先级 | 来源 | 六项评分 | 证据与待核验项 |
|---|---|---|---|
| P1 | [Bigger Is Not Better](https://arxiv.org/abs/2612.12852v1)（预印本） | 5/4/2/3/3/5 | 配对反事实、不同规模与线性 probe 可区分可读信息和使用；待核同家族 scaling 与 steering 对照。 |
| P1 | [RIVEL](https://arxiv.org/abs/2612.10960v1)（预印本） | 5/4/2/3/3/5 | 语义 span 干预用于选图像区域；待核敏感度与充分性、等调用随机区域。 |
| P1 | [Seeing Is Not Necessary](https://arxiv.org/abs/2612.06700v1)（预印本） | 5/4/2/3/2/5 | 盲训练、有图评估与合成任务给出 RLVR 备择解释；待核训练预算、视觉必要性和策略迁移。 |
| P1 | [When Reasoning Overrides Seeing](https://arxiv.org/abs/2612.16726v1)（预印本） | 5/4/2/3/3/4 | 保持答案与图像条件并比较冲突推理链，待核人审真值、位置偏差与盲评。 |
| P1 | [CaL-VCD](https://arxiv.org/abs/2612.16828v1)（预印本） | 5/4/2/2/3/4 | 候选各用局部视觉对比，待核负对照和每 token 额外前向。 |
| P2 | [EgoIDK](https://arxiv.org/abs/2612.11598v1)（预印本） | 4/4/2/3/3/4 | 借 Ego4D 的不确定标记构造自然缺证，待核答不出的人工判据及领域偏移。 |
| P2 | [RoCA](https://arxiv.org/abs/2612.16296v1)（预印本） | 5/4/2/2/3/4 | 比较继续观察和校准，待核触发代价、正确对象保留和回退分支。 |
| P2 | [Counting-Sensitive Visual Enhancement](https://arxiv.org/abs/2612.16722v1)（预印本） | 5/3/2/2/3/4 | 数词与对象检测可分层，需排除候选数偏好并对照无计数推理。 |
| P2 | [Say What You See](https://arxiv.org/abs/2612.07587v1)（预印本） | 5/4/2/2/2/4 | 视觉 SAE 提供概念候选的一致性线索；待核训练代价、随机特征和对象覆盖。 |

## 元数据覆盖与站点范围

合入前 49 篇均覆盖来源、主方向、训练或推理口径与干预层级。主方向为 Head/Path 17、Token/Logit 12、Representation/Activation 10、Evaluation/Benchmark 5、Training/Alignment 4、Long-form 1。对象、属性、关系标签为 44/14/10，可重叠。Head 与 Logit 层各 10，Representation 7，Token 与 Training 各 6。显式 Training-free 23 篇；亦有单独训练模块或推理前校准。CVPR 19 篇，CVPR Findings 单独记录。CHAIR、POPE、AMBER 分别有 27/24/7 篇标签覆盖。外部依赖、证据类型和 baseline suitability 各有 4 篇显式登记。benchmark 与研究关系主要通过标签、正文和带出处的阅读矩阵维护。保留原有 49 个首次收录日期。

12 月已做过一次结构审核。新增 Note 可经现有首页、总索引、方向、方法目录与 CVPR 矩阵定位；现有 Evaluation / Benchmark 类别表达其用途。本轮将证据填入原页面，分类结构与 UI 组件未触发改动。
