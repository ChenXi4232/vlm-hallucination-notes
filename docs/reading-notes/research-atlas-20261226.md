---
title: 2026-12-26：VCD、JMLR 新文章与视觉裁剪候选
description: CVPR 双路对比解码精读、期刊正式页及近期幻觉机制候选
tags: [Literature audit, CVPR, Contrastive decoding, Visual evidence]
---

# 2026-12-26 来源核验

承接 [PR #23](https://github.com/ChenXi4232/vlm-hallucination-notes/pull/23) 和其已成功的 [Pages 构建](https://github.com/ChenXi4232/vlm-hallucination-notes/actions/runs/50426317185)。公开 PatchGate 已包含 v2，原收录日仍为 2026-09-05。本轮该项完成去重。 [扫描账本](https://github.com/ChenXi4232/vlm-hallucination-notes/blob/main/docs/reading-notes/research-atlas-scan-20261226.json)

## CVPR 历史补齐

本轮新增 **VCD，CVPR 2024 主会**。它是已有多篇视觉对比解码工作的基线。核对 CVF 正式正文、IEEE 出版者 DOI 元数据、arXiv v1 完整附录 A–E、作者代码和题集。CVF 独立补充文件直连返回 403，补充证据逐项绑定至公开 arXiv 附录。六项评分 5/4/2/4/4/5。 [VCD 精读](../papers/vcd.md)

CVF Table 1 的 LLaVA-1.5 在 A-OKVQA adversarial 上 F1 75.15→77.73，precision 72.08→70.01，recall 78.49→87.36。按平衡标签从表值反算 FPR 约为 30.41%→37.42%。作者脚本的 POPE 默认噪声索引与候选阈值和论文设置不同，均已逐项登记。关键审稿风险是噪声分支的代理效度、负例误报、不同输出预算和真实对象保留。截至 2026-12-26 未发现公开评审页面。

VisRes Bench 保留既有待核状态，需确认 CVF 接收版与出版者记录的分页关系。Beyond the Global Scores 保留已记录的模型和解码设置缺口。本轮优先补齐正文、实验和代码口径可独立核对的共享基线。

## 正式论文页与投稿窗口

复核 [CCF 第七版官方发布](https://www.ccf.org.cn/Academic_Evaluation/By_category/2026-03-31/870181.shtml) 与已核存的[官方勘误 PDF](https://www.ccf.org.cn/ccf/contentcore/resource/download?ID=112CF3BF7E1140ACEB271ADAED12A67ADFABB8FF099E40C2759502A85C8A281F)。本轮 PDF 直连返回 403。相关人工智能 A 类为 CVPR、ICCV、NeurIPS、ICML、ICLR、AAAI、ACL 以及 TPAMI、IJCV、JMLR、Artificial Intelligence。ACM MM 为图形学与多媒体 A 类，EMNLP、ECCV、IJCAI 为 B 类，ACCV 为 C 类。主会、Workshop 和 Findings 分轨记录。

| 官方来源 | 2026-12-26 状态 |
|---|---|
| [CVF](https://openaccess.thecvf.com/menu) | 主会、Workshop、Findings 已核存的 CVPR 2026 首发为 05-23、05-26、05-27。ACCV 2026 主会和 Workshop 为 12-07。本轮 CVF 目录直连返回 403，保留以往题名游标；VCD 正文可由已索引的 CVF PDF 核对。 |
| [CVPR 2027 日期](https://cvpr.thecvf.com/Conferences/2027/Dates) / [作者指南](https://cvpr.thecvf.com/Conferences/2027/AuthorGuidelines) / [评审指南](https://cvpr.thecvf.com/Conferences/2027/ReviewerGuidelines) | 摘要注册、全文、补充分别为 2026-11-10、11-16、11-23 AoE。评审发布 2027-01-25、最终决定 02-25 AoE。已登记投稿规则未见变化。CVPR 首页标明 12-18 发布[评审培训材料](https://cvpr.thecvf.com/Conferences/2027/ReviewerTrainingMaterial)，本轮已核对；正式论文集未公布。 |
| [NeurIPS 2026 Downloads](https://neurips.cc/Downloads/2026) / [正式卷](https://proceedings.neurips.cc/) | 可见活动链接 9,274 个，数量与上轮一致，包含非论文活动。正式卷索引仍至 2025，内容替换未逐条查验。 |
| [ICLR 2027 日期](https://iclr.cc/Conferences/2027/Dates) / [论文索引](https://iclr.cc/virtual/2027/papers.html) / [OpenReview](https://openreview.net/group?id=ICLR.cc/2027/Conference) | 最终决定日为 12-16。会议论文索引框架可达，快照无逐篇链接。OpenReview venue 可达，正式论文集发布待核。 |
| [AAAI-27](https://aaai.org/conference/aaai/aaai-27/) / [OpenReview](https://openreview.net/group?id=AAAI.org/2027/Conference) / [OJS](https://ojs.aaai.org/index.php/AAAI/issue/archive) | 主技术轨 11-30 通知、12-14 camera-ready。OJS 可见最新主技术轨仍为 AAAI-26，AAAI-27 正式论文页批次待核。 |
| [ACL 2027](https://2027.aclweb.org/) / [ACL 2026](https://aclanthology.org/events/acl-2026/) / [EMNLP 2026 主会](https://aclanthology.org/volumes/2026.emnlp-main/) / [Findings](https://aclanthology.org/volumes/2026.findings-emnlp/) | ACL 2027 于 12-24 发布联合 tutorial 征集；ARR 主会截止仍为 2027-01-04 AoE。ACL 2026 的卷链接数及 EMNLP 主会/Findings 的 2,704/2,478 个逐篇入口数量未变，同 URL 修订待查。 |
| [ICML 2026](https://proceedings.mlr.press/v306/) / [ICML 2027](https://icml.cc/Conferences/2027/Dates) / [ICCV 2027](https://iccv.thecvf.com/Conferences/2027) | ICML 2026 正式卷可达。ICML 2027 主会摘要、全文分别 01-14、01-22 AoE，录用通知 05-03。ICCV 2027 官方会议入口可达，未核到新正式卷。 |
| [IJCAI 2026](https://ijcai.org/proceedings/2026/) / [ECCV 2026](https://eccv.ecva.net/Conferences/2026) / [ACM MM 2026](https://doi.org/10.1145/3767308) | 使用既有正式入口，ACM MM 出版者元数据仍列 11-09 在线、11-10 纸本；未穷尽同 URL 内容修订。 |
| [JMLR 27](https://jmlr.org/papers/v27/) / [IJCV](https://link.springer.com/journal/11263/online-first) / [TPAMI](https://www.computer.org/csdl/journal/tp/early-access) / [Artificial Intelligence](https://www.sciencedirect.com/journal/artificial-intelligence/articles-in-press) | JMLR 由 278 增至 285 个正式页，新增 7 个的题名、摘要均已核。出版日未知，首次观察为 12-26。IJCV 返回 503，AI 返回 403，TPAMI 近期逐篇覆盖待核。 |

JMLR 批次包含代理辅助的因果估计、masked diffusion 误差界与强化学习谱表示等。现有正式摘要未给出直接可迁移到视觉幻觉的评价协议，7 篇均未晋升。

## arXiv 增量和待读

cs.CV、cs.AI、cs.CL 的 12-21 至 12-25 可见公告共 2,966 个去重 ID，读取 31 条题名命中的官方摘要与版本。11 条进入待读，另 20 条按相关性或优先级筛出。连同期刊 7 条，总计筛出 27 条。覆盖范围为上述公告内的词表筛查，其他分类与同链接改动仍待补查。

表内对应直接相关性、新颖性、机制证据、实验完整性、低算力复现与知识增量。参照各预印本摘要暂评，正式录用与逐项机制证据以精读核验为准。

| 优先级 | 预印本 | 六项评分 | 证据线索和待核点 |
|---|---|---|---|
| P1 | [The Relevance Trap](https://arxiv.org/abs/2612.34553v1) | 5/5/3/3/4/5 | 在负例上追踪裁剪前正确、裁剪后误报的转移。需核同预算随机裁剪、图像条件与跨骨干。 |
| P1 | [Attending Yet Hallucinating](https://arxiv.org/abs/2612.40377v1) | 5/5/3/3/3/5 | 相关区域的相反候选及抑制证据。需核 token contribution、干预归因、同候选和随机 token 对照。 |
| P1 | [Visual Dependence and Answer-Order Bias](https://arxiv.org/abs/2612.31439v1) | 5/4/3/4/3/5 | 文本、单帧、多帧、错配和选项顺序控制。需核盲测口径、病人聚类区间及通用任务迁移。 |
| P1 | [CounterSign](https://arxiv.org/abs/2612.33263v1) | 5/4/2/3/3/5 | 用文本生成状态报警，再用图像证据决定是否修正。需核固定前缀误伤、真实覆盖、阈值外推和预算。 |
| P1 | [Arbiter](https://arxiv.org/abs/2612.34290v1) | 4/4/2/3/3/5 | 单列替换正确框造成的损失，值得核对风险控制的校准假设、交叉模型与呼叫预算。 |
| P2 | [FLEET](https://arxiv.org/abs/2612.34542v1) | 3/4/2/3/4/4 | 线性 probe 可累积早期分数。需核词位可比性和哪些 probe 能分开语言与视觉。 |
| P2 | [Talked Out of What They See?](https://arxiv.org/abs/2612.33710v1) | 4/4/3/3/2/4 | 固定意见票数、替换解释，单列纠正率及误伤率。需核脚本、作者解释构造、独立视觉判断。 |
| P2 | [Answer Collapse Certificates](https://arxiv.org/abs/2612.32432v1) | 3/4/2/2/4/4 | 只有不同实体具有唯一不同真值时，回答碰撞才给错误数下界。需核匹配证明与图像问题中大量合法共享答案。 |
| P2 | [FoRSE](https://arxiv.org/abs/2612.32055v1) | 4/4/2/3/2/4 | 视频时序证据的保留与读出可区分，需核时间反转、相同帧预算与空间差异对照。 |
| P2 | [HeadAxis](https://arxiv.org/abs/2612.34434v1) | 3/4/2/3/3/4 | 文本上下文用 head 输出探测，需要冻结图像和共同先验条件验证是否可迁移。 |
| P2 | [Med-GraphCURE](https://arxiv.org/abs/2612.32899v1) | 4/4/2/3/2/4 | 按关键区域构造视觉反事实。需核 MedSAM 地域错配、ROI 语义偏差和外部开销。 |

## 元数据与站点范围

合入前 51 篇，主方向 Head/Path 17、Token/Logit 12、Representation/Activation 10、Evaluation/Benchmark 7、Training/Alignment 4、Long-form 1。方法论文 32，机制与方法 6，Benchmark 5。对象、属性、关系标签 45/15/11，可重叠。Head 和 Logit 各 10，Representation 8，Training 和 Evaluation 各 6；23 篇明确 Training-free。CVPR 21 篇，Findings 分轨。外部依赖、证据类型、baseline suitability 各有 7 篇显式登记；2 篇有 benchmarks 字段，其余由标签与正文呈现。研究关系用带出处的阅读矩阵承载。

本轮首页、论文总索引、方法/Benchmark 目录、方向页、研究图谱与 CVPR 比较矩阵均更新。12 月的结构审计已完成，现有入口可定位新增 Note，未触发分类迁移或组件调整。
