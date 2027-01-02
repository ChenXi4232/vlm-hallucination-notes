---
title: 2027-01-02：Devils in Middle Layers、JMLR 新页与视觉证据候选
description: CVPR 中层注意力机制精读、期刊正式页与近期视觉证据增量
tags: [Literature audit, CVPR, Attention Head, Visual evidence]
---

# 2027-01-02 来源核验

上次成功 cutoff 为 2026-12-26，对应 [PR #24](https://github.com/ChenXi4232/vlm-hallucination-notes/pull/24) 和 [Pages 部署](https://github.com/ChenXi4232/vlm-hallucination-notes/actions/runs/51877964010)。[PatchGate](../papers/patchgate.md) 已在原 slug 发布 v2，保留 2026-09-05 的收录日，本轮只去重。扫描覆盖、候选处置与待确认的本轮 cutoff 见[扫描账本](https://github.com/ChenXi4232/vlm-hallucination-notes/blob/main/docs/reading-notes/research-atlas-scan-20270102.json)。

## CVPR 历史补齐

新增 [Devils in Middle Layers](../papers/devils-in-middle-layers.md)，CVPR 2025 主会。依次核对 CVF 正文、IEEE DOI 元数据、arXiv v3 的附录 A–C 及作者代码固定提交。CVF 独立补充文件直连返回 403，补充表格引用作者 arXiv 版本。六项评分为 5/4/3/4/4/5。CVF Table 2 中 LLaVA-1.5-7B 的 CHAIRs 从 53.0 到 25.0，对象 F1 从 76.7 到 76.1。arXiv v3 Table 12 更强干预下 CHAIRs 从 25.0 到 1.0，同时 F1 从 76.1 到 49.3。对投稿最有价值的对照是同预算并报幻觉指标、对象保留与长度，并做层位和增益匹配。公开脚本层段右端排除，复现时需与论文的闭区间记法分别报告。关于注意力代理与图像级切分的风险详见 Note。截至 2027-01-02 未发现公开评审页面。

VisRes Bench 的 CVF 和 IEEE 分页冲突尚待解释。Beyond the Global Scores 的模型和解码口径仍待核。本轮按可追溯证据优先补齐一篇；两项留队。

## 论文集与投稿窗口

以 [CCF 第七版官方发布](https://www.ccf.org.cn/Academic_Evaluation/By_category/2026-03-31/870181.shtml) 和此前核存的[官方勘误 PDF](https://www.ccf.org.cn/ccf/contentcore/resource/download?ID=112CF3BF7E1140ACEB271ADAED12A67ADFABB8FF099E40C2759502A85C8A281F) 为分级依据。PDF 本轮直连返回 403。人工智能 A 类包括 CVPR、ICCV、NeurIPS、ICML、ICLR、AAAI、ACL、TPAMI、IJCV、JMLR、Artificial Intelligence。ACM MM 属图形学与多媒体 A 类。相关 B 类为 EMNLP、ECCV、IJCAI，ACCV 为 C 类。

| 官方来源 | 2027-01-02 状态 |
|---|---|
| [CVF](https://openaccess.thecvf.com/menu) | 最新已核存的 CVPR 2026 主会、Workshop、Findings 首发分别为 2026-05-23、05-26、05-27，ACCV 2026 主会与 Workshop 为 12-07。CVF 目录直连返回 403，保留近三届题名游标。 |
| [CVPR 2027 日期](https://cvpr.thecvf.com/Conferences/2027/Dates)、[作者指南](https://cvpr.thecvf.com/Conferences/2027/AuthorGuidelines)、[评审指南](https://cvpr.thecvf.com/Conferences/2027/ReviewerGuidelines) | 主会摘要注册、全文、补充截止为 2026-11-10、11-16、11-23 AoE。评审 2027-01-25，最终决定 02-25 AoE。已记录的投稿规则未见变化；正式论文集未公布。 |
| [NeurIPS 2026 Downloads](https://neurips.cc/Downloads/2026)、[正式卷](https://proceedings.neurips.cc/) | 活动链接仍为 9,274 个，包含非论文活动；正式卷索引仍至 2025。未核同数量链接的替换。 |
| [ICLR 2027](https://iclr.cc/virtual/2027/papers.html)、[OpenReview](https://openreview.net/group?id=ICLR.cc/2027/Conference) | 官方最终决定日为 2026-12-16。[会议摘要端点](https://iclr.cc/static/virtual/data/iclr-2027-abstracts.json) 返回空对象，未确认正式论文页批次。 |
| [AAAI-27](https://aaai.org/conference/aaai/aaai-27/)、[OpenReview](https://openreview.net/group?id=AAAI.org/2027/Conference)、[OJS](https://ojs.aaai.org/index.php/AAAI/issue/archive) | 主技术轨 2026-11-30 通知，12-14 camera-ready。OJS 可见最新为 AAAI-26，有 25 个 technical-track 卷期链接；AAAI-27 正式卷待核。 |
| [ACL 2027](https://2027.aclweb.org/)、[ACL 2026](https://aclanthology.org/events/acl-2026/)、[EMNLP 主会](https://aclanthology.org/volumes/2026.emnlp-main/)、[Findings](https://aclanthology.org/volumes/2026.findings-emnlp/) | ACL 2027 主会 ARR 截止为 01-04 AoE。ACL 2026 事件页 88 个卷或书目链接，EMNLP 主会/Findings 2,704/2,478 个逐篇入口，数量未变。 |
| [PMLR 306](https://proceedings.mlr.press/v306/)、[ICML 2027](https://icml.cc/Conferences/2027/Dates)、[ICCV 2027](https://iccv.thecvf.com/Conferences/2027/Dates) | ICML 2026 正式卷可达。ICML 2027 摘要 01-14、全文 01-22 AoE。ICCV 2027 注册 03-04、全文 03-11、补充 03-18、最终决定 06-09，均为 AoE。两会 2027 正式卷均待发布。 |
| [IJCAI 2026](https://ijcai.org/proceedings/2026/)、[ECCV 2026](https://eccv.ecva.net/Conferences/2026)、[ACM MM 2026](https://doi.org/10.1145/3767308) | 使用既有正式入口。ACM MM 出版元数据列 2026-11-09 在线与 11-10 纸本，同 URL 修订未逐条检查。 |
| [JMLR 27](https://jmlr.org/papers/v27/)、[IJCV](https://link.springer.com/journal/11263/online-first)、[TPAMI](https://www.computer.org/csdl/journal/tp/early-access)、[Artificial Intelligence](https://www.sciencedirect.com/journal/artificial-intelligence/articles-in-press) | JMLR 27 由 285 增至 291 个正式页，新增 6 个均核对题名与摘要。逐篇公开日未知，首次观察 2027-01-02。JMLR 28 直连返回 404。IJCV 列表未给出可确认的近期批次，TPAMI 近期逐篇覆盖待核，Artificial Intelligence 返回 403。 |

JMLR 新页涉及贝叶斯优化、非参数域适应、工具变量回归、双层优化、单调集合表征和概率滤波。摘要未给出能直接改变视觉幻觉归因或评测的协议，六篇均未晋升。

## arXiv 增量与候选 {#arxiv}

检查 cs.CV、cs.AI、cs.CL 在 2026-12-29 至 2027-01-01 可见的公告，合计 2,100 个去重 ID，核对 29 条词表命中的官方摘要和版本。留队 9 条、筛出 20 条。12-28 在本轮可见列表中无对应日段，其他学科、未在公告中的旧链接修订及代码更新的全量覆盖仍待补查。分数对应直接相关性、新颖性、机制证据、实验完整性、低算力复现、知识增量，均为摘要筛查暂评。正式发表状态无独立来源时按预印本记录。

| 优先级 | 预印本 | 六项评分 | 证据线索与待核点 |
|---|---|---|---|
| P1 | [DrstiBench](https://arxiv.org/abs/2612.49252v1) | 5/5/3/4/4/5 | 同类多实例的属性误绑定。需核裁剪参考的真值效度、分辨率差异和注意力与对象读出的区分。 |
| P1 | [The Confidence Trap](https://arxiv.org/abs/2612.44766v1) | 5/5/3/4/3/5 | 视觉 PMI 与语言置信度可分，固定单步候选后改解掩码顺序；需核跨步序列一致性、语义召回和双支成本。 |
| P1 | [Where Does the Video Go?](https://arxiv.org/abs/2612.44641v1) | 5/4/3/3/3/5 | 按 query 筛检索头，以抑制其视觉读出构造负支。需核随机头、同帧预算和时序打乱。 |
| P1 | [Don't Lose the Reference](https://arxiv.org/abs/2612.41930v1) | 5/5/3/4/3/5 | 坐标原点可从位置或内容读出。需核三通路分解的假设、匹配保留集与同 token 预算。 |
| P1 | [Beyond Complex Agents](https://arxiv.org/abs/2612.43800v1) | 5/4/2/4/4/5 | 隔离前提检查并报告错误否决。挑战赛成绩来自 NeurIPS Workshop，论文正式发表待核；需核数据独立性与跨模型阈值。 |
| P2 | [SVG-OPD](https://arxiv.org/abs/2612.42597v1) | 5/4/2/3/2/4 | 原子主张的生成与自验差异通过蒸馏回流。需核验证误差、测试泄漏和匹配训练开销。 |
| P2 | [Momentum Visual Margin](https://arxiv.org/abs/2612.48331v1) | 5/4/2/3/3/4 | 扩散模型按相对图像支持选择承诺位置。需与 Visual-PMI 排序用同骨干、同前向次数比较。 |
| P2 | [PROVE](https://arxiv.org/abs/2612.45335v1) | 4/4/2/4/3/4 | 保持中间视觉证据为软概率。需核条件依赖、校准和各组件成本，避免把推理增强都归于证据保留。 |
| P2 | [Learning to Verify](https://arxiv.org/abs/2612.46054v1) | 5/4/2/3/2/4 | 反事实修改 verifier 准则并做留出回放，需核误伤、拒答预算和迭代调用成本。 |

## 覆盖与结构

合入前 52 篇。主方向 Head/Path 17、Token/Logit 13、Representation/Activation 10、Evaluation/Benchmark 7、Training/Alignment 4、Long-form 1。方法 33，机制与方法 6，Benchmark 5。对象、属性、关系分别标签 46、16、11，可重叠。Logit、Head、Representation 层分别 11、10、8 条，训练与评估各 6 条。24 篇明列 Training-free。CVPR 主会 22 篇，Findings 单列 1 篇。外部依赖、证据类型和 baseline suitability 各有 8 篇显式字段，3 篇有 benchmarks 字段，其余以正文和标签给出。研究关系以带证据的比较矩阵表达。

1 月结构复核涉及总索引、研究方向页和 CVPR 阅读入口。新增 Note 可沿上述入口检索，并由既有 Head/Path 分类清楚表达。此次增量没有形成新的稳定方法族、可证实的重复归类或发现障碍。更新导航、首页、方法目录和比较矩阵。
