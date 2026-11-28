---
title: 2026-11-28：FINER、JMLR 与视觉幻觉增量
description: CVPR 成对评测精读、JMLR 新论文页和近期 arXiv 摘要筛查
tags: [Literature audit, CVPR, JMLR, Visual grounding]
---

# 2026-11-28 来源核验

在上次成功截止 2026-11-21 后做增量核对，同时继续已有 CVPR 待读队列。[PR #19](https://github.com/ChenXi4232/vlm-hallucination-notes/pull/19)、[对应 Pages 构建](https://github.com/ChenXi4232/vlm-hallucination-notes/actions/runs/44850734332) 和 [MIOH 公开页](../papers/mioh.md) 已确认。公开来源、首次观察和游标详见[扫描账本](https://github.com/ChenXi4232/vlm-hallucination-notes/blob/main/docs/reading-notes/research-atlas-scan-20261128.json)。

## CVPR 正式收录

旧候选 [FINER](../papers/finer.md) 晋升为本轮唯一精读。它固定图像与大部分语义，只替换一处对象、属性或关系，要求正负两臂均答对。正式 Table 1 中，InternVL3.5-14B 的 CompreCap Multi-rel 为 **47.0%→71.2%**，DOCCI Multi-rel 为 **41.4%→57.0%**。补充 Table 15 同时报三种骨干的 AMBER G CHAIR 和 COVER。Table 2 的 LLaVA-1.6 在 DASH 有小幅退化，跨骨干和任务仍要分开解读。

最大的复现差异在生成和解析。论文给 3 tokens，公开脚本默认 2，某个 InternVL3.5-8B 例子给 4。解析取首个 A–E 字符，异常长输出可能误计。公开代码按相邻正负行构成题对，重排必须用稳定配对键。公式和论文结果均按对应协议登记。FINER 在比较前后模型时没有直接隔离语言捷径，建议在独立验证中固定选项和词序，加无图、同尺寸 blank 与视觉反事实。公开评审页面未发现，以上是本站审计事项。

## 论文集、期刊与投稿政策

根据 [CCF 第七版发布页](https://www.ccf.org.cn/Academic_Evaluation/By_category/2026-03-31/870181.shtml) 附[正式勘误 PDF](https://www.ccf.org.cn/ccf/contentcore/resource/download?ID=112CF3BF7E1140ACEB271ADAED12A67ADFABB8FF099E40C2759502A85C8A281F) 复核。人工智能 A 类相关会议包括 AAAI、NeurIPS、ACL、CVPR、ICCV、ICML、ICLR，期刊包括 Artificial Intelligence、TPAMI、IJCV、JMLR。ACM MM 属图形学与多媒体类别 A。EMNLP、ECCV、IJCAI 位于相关 B 类。主会、Findings、Workshop 分轨处理。

| 正式来源 | 2026-11-28 核验 |
|---|---|
| [CVF](https://openaccess.thecvf.com/menu) | CVPR 2026 主会、Workshop、Findings 首发分别为 05-23、05-26、05-27。无新 CVPR 正式卷。三届主会旧题名游标 4,042 / 2,871 / 2,716，保留，继续旧队列。ICCV 2025 主会为 2025-10-14。 |
| [CVPR 2027](https://cvpr.thecvf.com/Conferences/2027/Dates) | 注册/摘要 11-10、全文 11-16、补充 11-23（均为 2026 年 AoE，均已截止），录用决定 2027-02-25 AoE，主会 06-22 至 06-24。正式论文集待公开。 |
| [NeurIPS 2026 Downloads](https://neurips.cc/Downloads/2026) / [Dates](https://neurips.cc/Conferences/2026/Dates) / [Proceedings](https://proceedings.neurips.cc/) | 2026 官方活动链接快照与 11-21 比对，9,276 个去重 event ID 无新增/删减，含非论文活动。同 ID 修订没有穷尽。正式索引仍至 2025。录用通知、系统导入与论文集上线分别登记。 |
| [EMNLP 主会](https://aclanthology.org/volumes/2026.emnlp-main/) / [Findings](https://aclanthology.org/volumes/2026.findings-emnlp/) / [ACL](https://aclanthology.org/events/acl-2026/) | 正式卷可查。EMNLP 去卷首 2,704 / 2,478，末尾 ID 与前轮相同。ACL 正式卷入口同前，无新批次证据。没有逐项核查修订。 |
| [ICML 2026 PMLR 306](https://proceedings.mlr.press/v306/) | 正式出版日 2026-09-29，沿用 6,552 题名和 19 条直接摘要的旧游标。 |
| [AAAI-26](https://aaai.org/proceeding/aaai-40-2026/) / [AAAI-27](https://aaai.org/conference/aaai/aaai-27/submission-instructions/) | 2026 分期正式卷已有。2027 主技术轨最终录用通知定于 2026-11-30 AoE，未确认新正式卷。 |
| [ICLR 2026](https://iclr.cc/virtual/2026/papers.html) / [ICLR 2027](https://iclr.cc/Conferences/2027/Dates) | 2026 正式可读。2027 仍在评审，未核验到正式录用批次。 |
| [ICCV 2027](https://iccv.thecvf.com/Conferences/2027) / [ECCV 2026](https://eccv.ecva.net/Conferences/2026) / [IJCAI 2026](https://ijcai.org/proceedings/2026/) | ICCV 2027 为会议信息。ECCV/IJCAI 已有正式入口，无新批次证据，IJCAI 首发日仍待核。 |
| [ACM MM 2026](https://doi.org/10.1145/3767308) | Crossref 的出版方记录为 11-09 在线、11-10 纸本。继续保留相应 DOI 历史批次和缺失摘要的游标。 |
| [JMLR 27](https://jmlr.org/papers/v27/) | 去重正式 paper page 入口由 239 增至 244。5 个新入口的题名和摘要均已逐条核查。发布年份为 2026，精确首发日期未知，本轮首次观察为 11-28。五篇均无足够直接的 VLM 研究联系。 |
| [IJCV Online First](https://link.springer.com/journal/11263/online-first) / [TPAMI Early Access](https://www.computer.org/csdl/journal/tp/early-access) / [AI Articles in Press](https://www.sciencedirect.com/journal/artificial-intelligence/articles-in-press) | IJCV 可达页面返回陈旧条目，TPAMI 未取得完整逐篇条目，AI 入口为 403。期刊覆盖游标未前推。 |

CVPR 2027 [作者指南](https://cvpr.thecvf.com/Conferences/2027/AuthorGuidelines) 与 [审稿指南](https://cvpr.thecvf.com/Conferences/2027/ReviewerGuidelines) 均复核。未确认匿名 LLM 使用声明、互惠审稿资格或同期工作规则比上一轮有实质变更。补充阶段已按原定时间关闭。

## 增量候选

在 arXiv cs.CV、cs.AI、cs.CL 本轮可见索引中覆盖 **11-23 至 11-26 的公告批次**。去重 2,502 个 arXiv ID，经固定题名词筛出 25 条，25 条官方摘要均核对。索引公告日与首次提交、版本修订时间分别保存。无词命中的工作、其他类别、未出现在快照的公告以及同 ID 的额外审稿状态均未穷尽。JMLR 五篇另作小批次筛查，未示作整卷扫描。

25 条 arXiv 摘要中有 **10 条形成新候选**。六项分数依次为直接相关性、新颖性、机制证据、实验完整性、复现/低算力、知识库增量。摘要评分仅反映已核验证据，候选均为预印本。

| 候选 | 分数 | 处置与理由 |
|---|---|---|
| [CONCOR v2](https://arxiv.org/abs/2611.30460v2) | 5/4/2/2/3/5 | P1。正确与错误候选的修正 margin 可审计解码本身；需核对共同前缀、候选过滤和配对真值。 |
| [CLOSE v1](https://arxiv.org/abs/2611.28589v1) | 5/4/1/2/2/5 | P1。自询分数、在线阈值与拒绝后回退。需拆分伪标签和拒绝预算，以及测试时记忆更新的顺序依赖。 |
| [RelPRM v1](https://arxiv.org/abs/2611.33903v1) | 5/4/2/2/2/5 | P1。关系反转、无关编辑与释义覆盖可检验步骤证据；核对自动真值和开源版本。 |
| [SEAM v1](https://arxiv.org/abs/2611.34598v1) | 4/4/1/2/2/4 | P2。自适应能找更多模型特有错误；需公平计算调用预算、测试冻结点与选择偏差。 |
| [STAR v1](https://arxiv.org/abs/2611.32472v1) | 4/4/2/2/1/4 | P2。局部编辑的双世界 rollout；需核对遮挡是否只改证据，训练成本偏高。 |
| [LLMs Memorize Their Own Hallucinations v1](https://arxiv.org/abs/2611.26863v1) | 3/4/2/2/1/4 | P2。文本 RL 的经验性发现；可启发看被强化的中间视觉假陈述，VLM 转移尚待验证。 |
| [Beyond Logits v1](https://arxiv.org/abs/2611.34207v1) | 4/2/1/2/2/2 | 暂缓。先与已收录 Attention-Space Contrastive Guidance 比对 attention 算子、成本及独立 Recall 指标。 |
| [RAVEC v1](https://arxiv.org/abs/2611.29142v1) | 4/3/2/2/1/3 | 暂缓。视觉抑制和同前缀对照有价值，需先分离 VES-RFT 等现有视觉行为奖励及资源差异。 |
| [More Powerful, Less Verifiable? v1](https://arxiv.org/abs/2611.32055v1) | 4/3/1/2/1/3 | 暂缓。人类难察觉错误与事实准确的区别仍要核对来源质量、盲测和评分配置。 |
| [SAVERA v1](https://arxiv.org/abs/2611.32828v1) | 3/3/1/2/1/3 | 暂缓。对齐架构与结果相关，摘要未支撑具体机制归因及低算力比较。 |

其余 15 条关键词命中留在账本，主要涉及动作策略、领域化定位、科学图像生成、医疗任务和文本代理记忆。JMLR 的新增五篇为随机收敛、逆强化学习、决策依赖优化、时序可辨识性与通用特征交互综述。本轮未晋升严格理论 Note。已有 Beyond the Global Scores 的模型及解码口径冲突仍按前轮记录处理。

## 覆盖与站点

合入前 47 篇，主方向覆盖 Head/Path 17、Token/Logit 12、Representation/Activation 10、Training/Alignment 4、Evaluation/Benchmark 3、Long-form 1。对象/属性/关系标签 43/13/8，允许重叠。17 篇标作 CVPR，另 1 篇 CVPR Findings。常用干预层级为 Head 与 Logit 各 10，表示 7。训练字段中有 23 个 training-free 及额外细分值，需结合方法层级解释。外部依赖、证据类型和 baseline suitability 独立字段各 2 篇，benchmark 和论文关系目前多在正文和现有明确出处的矩阵中。没有检测到需要迁移的稳定新家族或显著妨碍检索的标签堆叠。

新增 FINER 1 篇，旧 47 篇的 added_at 原样保留。Evaluation/Benchmark 与 Training/Alignment 可承载新增内容。同步现有目录、首页、导航、数据与评测表、方向和 CVPR 矩阵。本月已有结构检查，新增论文数不到 10，也没有发现现有检索无法定位 FINER 的证据。沿用既有站点组件。
