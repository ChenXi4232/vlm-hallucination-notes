---
title: 2026-12-05：OSI-Bench 与关系、绑定和词级检测候选
description: CVPR 空间评测精读、正式论文集状态与近期预印本证据筛查
tags: [Literature audit, CVPR, Spatial reasoning, Visual evidence]
---

# 2026-12-05 来源核验

从 2026-11-28 已部署的 [PR #20](https://github.com/ChenXi4232/vlm-hallucination-notes/pull/20) 继续。[Pages 构建](https://github.com/ChenXi4232/vlm-hallucination-notes/actions/runs/46096447468) 与 [FINER 公开页面](../papers/finer.md) 均复核。见[扫描账本](https://github.com/ChenXi4232/vlm-hallucination-notes/blob/main/docs/reading-notes/research-atlas-scan-20261205.json)。

## CVPR 补齐与最强证据

本轮新增 [OSI-Bench](../papers/osi-bench.md) 一篇。CVPR 2026 主会正文、独立补充、arXiv v2、作者项目与代码均核对。Table 4 的 Qwen3-VL-32B 在不共视对象距离题上，原始 17.5，给全几何量但不提供公式 59.2，给全几何量与公式 98.8。先分清对象匹配、定位、自运动与计算失败，再讨论模型视觉依赖。仅凭该实验不能把失分定位到某个内部组件。

补充 Table 6 的 Gemini 异常尺寸成绩为 29.7，正文行文写 28.3，后者是同表另一模型的分数。精读引用可定位的表格。近零真值、阈值边界和输出解析的论文与代码口径也分别标明。相对方向题对对象编号、视觉上下文和语言线索的敏感性仍需独立验证。截至 2026-12-05 未发现公开评审页面。未运行模型实验。

## 正式来源与投稿政策

依 [CCF 第七版发布页](https://www.ccf.org.cn/Academic_Evaluation/By_category/2026-03-31/870181.shtml) 的[正式勘误 PDF](https://www.ccf.org.cn/ccf/contentcore/resource/download?ID=112CF3BF7E1140ACEB271ADAED12A67ADFABB8FF099E40C2759502A85C8A281F)，相关人工智能 A 类会议包括 AAAI、NeurIPS、ACL、CVPR、ICCV、ICML、ICLR，期刊包括 Artificial Intelligence、TPAMI、IJCV、JMLR；ACM MM 是图形学与多媒体 A 类。EMNLP、ECCV、IJCAI 列于 B 类。主会正式长文、Findings 和 Workshop 分轨。

| 官方来源 | 本轮状态 |
|---|---|
| [CVF](https://openaccess.thecvf.com/menu) | CVPR 2026 正式主会、Workshop、Findings 已分别于 05-23、05-26、05-27 发布。2024–2026 历史题名游标保留，本轮从队列提升 OSI-Bench。 |
| [CVPR 2027 日期](https://cvpr.thecvf.com/Conferences/2027/Dates) / [作者指南](https://cvpr.thecvf.com/Conferences/2027/AuthorGuidelines) / [审稿指南](https://cvpr.thecvf.com/Conferences/2027/ReviewerGuidelines) | 注册/摘要、全文、补充仍为 2026-11-10、11-16、11-23 AoE，录用决定为 2027-02-25 AoE。未见正式论文集，未确认匿名 LLM 使用声明与同期工作等已记录规则有实质变化。 |
| [NeurIPS 2026 会议页](https://neurips.cc/Downloads/2026) / [日期](https://neurips.cc/Conferences/2026/Dates) / [正式卷](https://proceedings.neurips.cc/) | 会议记录可访问，快照 9,276 个去重活动入口，含非论文活动。未逐 ID 比对替换。正式索引仍至 2025，会议日期与正式出版日期独立。 |
| [AAAI-27 作者日历](https://aaai.org/conference/aaai/aaai-27/submission-instructions/) / [OpenReview](https://openreview.net/group?id=AAAI.org/2027/Conference) / [论文集归档](https://ojs.aaai.org/index.php/AAAI/issue/archive) | 主技术轨录用通知日为 2026-11-30 AoE，已过去。会议官网可用检索快照，OpenReview 公共接口在本轮返回 403，归档直连返回验证页。正式 2027 论文页批次待核，通知日期不作为上线日期。 |
| [ACL 2026](https://aclanthology.org/events/acl-2026/) / [ACL 2027](https://2027.aclweb.org/) / [EMNLP 主会](https://aclanthology.org/volumes/2026.emnlp-main/) 与 [Findings](https://aclanthology.org/volumes/2026.findings-emnlp/) | 既有 2026 正式卷。EMNLP 去卷首为 2,704/2,478，同 ID 修订未穷尽。ACL 2027 于 12-04 发布 Workshop 名单，主会仍在投稿窗口，ARR 截止为 2027-01-04。工作坊名单不是论文集。 |
| [ICML 2026 PMLR 306](https://proceedings.mlr.press/v306/) / [ICLR 2027 日期](https://iclr.cc/Conferences/2027/Dates) / [ICCV 2027](https://iccv.thecvf.com/Conferences/2027) | ICML 正式卷 2026-09-29，保留 6,552 题名、19 条摘要的历史游标。ICLR 2027 仍为评审阶段；ICCV 2027 官网会议信息可查。未确认新正式卷。 |
| [IJCAI 2026](https://ijcai.org/proceedings/2026/) / [ECCV 2026](https://eccv.ecva.net/Conferences/2026) / [ACM MM 2026](https://doi.org/10.1145/3767308) | 既有正式入口。ACM MM 出版方元数据仍标 11-09 在线、11-10 纸本，摘要历史游标未补齐。 |
| [JMLR 27](https://jmlr.org/papers/v27/) / [IJCV Online First](https://link.springer.com/journal/11263/online-first) / [TPAMI Early Access](https://www.computer.org/csdl/journal/tp/early-access) / [AI 在版论文](https://www.sciencedirect.com/journal/artificial-intelligence/articles-in-press) | JMLR 仍为 244 个去重入口，数量未变，同数量下的逐项替换未核查。IJCV 在线页未呈现完整近期条目，TPAMI 与 AI 的逐文覆盖有缺口。 |

本轮未确认可触发整批扫描的新正式论文集或论文页批次。未完成的期刊游标保留。

## 增量候选

从 arXiv cs.CV、cs.AI、cs.CL 可见公告日 2026-11-30 至 12-04 去重 3,794 个 ID，题名筛出并核对 37 条官方摘要。cs.AI 的 11-30 页面显示 409/410；保留这一覆盖缺口。首次提交、公告日和修订日分别登记。未穷尽未命中题名、其他分类及未公开版本。

37 条中，9 条进入候选，7 条入公开待读，2 条暂缓。其余 28 条排除或暂不优先，主要为相邻领域定位、工具代理、纯文本任务与非研究主线的应用。六项分数依次为直接相关性、新颖性、机制证据、实验完整性、低算力复现、知识库增量。候选均按预印本摘要核验。

| 预印本 | 六项分数 | 处置理由 |
|---|---|---|
| [When Text Lies, Patches Don't](https://arxiv.org/abs/2612.04517v1) | 5/4/2/2/2/5 | P1。核对视觉 token 的 Jacobian lens、梯度目标、冻结前缀和额外反向成本。 |
| [Beyond the Current Prediction](https://arxiv.org/abs/2612.04714v1) | 5/4/2/2/3/5 | P1。解码轨迹可补对象首次出现的单点信号，核对前驱特征可用时机与长度泄漏。 |
| [Seeing Objects Is Not Enough](https://arxiv.org/abs/2612.05017v1) | 5/4/2/2/3/5 | P1。显式区分对象识别和关系判断，需核对对象匹配控制、错误关系与等预算干预。 |
| [Can LLMs Recover Visual Evidence Lost to Token Compression?](https://arxiv.org/abs/2611.40030v1) | 4/4/2/2/3/5 | P1。固定压缩后输入的不可区分性可约束恢复主张。需核对精确碰撞与近似碰撞假设。 |
| [When Instruction-Visual Binding Weakens](https://arxiv.org/abs/2611.39304v1) | 5/4/2/2/2/4 | P1。核对指令—视觉绑定分数的条件依赖、替代解释、梯度与额外调用成本。 |
| [HalluWord](https://arxiv.org/abs/2611.40884v1) | 5/4/1/2/2/4 | P2。跨骨干词级定位。核对标注、词片映射及共享图问题是否跨 split。 |
| [Same Answer, Different Evidence](https://arxiv.org/abs/2611.40308v2) | 4/4/2/2/1/4 | P2。同答案的视觉证据对照有意义，需核查干预区域的独立验证和测试时训练预算。 |
| [LIVE](https://arxiv.org/abs/2611.35892v1) | 4/3/1/2/2/3 | 暂缓。与已有 MIOH 比对图源归属、图间干扰和评估器主张。 |
| [Modality-Aware Sparse Autoencoders](https://arxiv.org/abs/2611.36866v1) | 4/3/1/2/1/3 | 暂缓。分离的特征仍需视觉反事实验真，优先审计 SAE 与后训练成本。 |

压缩理论线索仅在候选层。固定瓶颈下的不可区分性与现实压缩近似必须分别核证。本轮没有晋升严格理论 Note。原 Beyond the Global Scores 继续等待模型和解码口径核验。

## 站点与验证范围

合入前 48 篇。主方向覆盖 Head/Path 17、Token/Logit 12、Representation/Activation 10、Training/Alignment 4、Evaluation/Benchmark 4、Long-form 1。对象、属性、关系标签为 44/14/9，允许重叠。常用干预层级为 Head、Logit 各 10，Representation 7，Training 6。显式 Training-free 23 篇，另有校准或 probe 等不同值。CVPR 18 篇，CVPR Findings 1 篇；常见 benchmark 标签 CHAIR 27、POPE 24、AMBER 7。外部依赖、证据类型和 baseline suitability 各有 3 篇显式记录，benchmark 与论文关系多沿用标签、正文和有出处的矩阵。

12 月本轮检查结构后，新增 Note 可由首页、总索引、方向和会议矩阵定位。现有 Evaluation / Benchmark 能覆盖该论文。未证实需要迁移的新方法族或显著妨碍查找的标签歧义，沿用现有分类和界面组件。保留 48 个原始收录日期。
