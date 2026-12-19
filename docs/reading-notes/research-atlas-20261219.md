---
title: 2026-12-19：HallusionBench、PatchGate v2 与 JMLR 新论文页
description: CVPR 视觉证据配对基准、PatchGate 复核、JMLR 正式页和 arXiv 候选
tags: [Literature audit, CVPR, PatchGate, HallusionBench, Counterfactual]
---

# 2026-12-19 来源核验

从 [PR #22](https://github.com/ChenXi4232/vlm-hallucination-notes/pull/22) 的已部署版本继续。核对了对应 [Pages 运行](https://github.com/ChenXi4232/vlm-hallucination-notes/actions/runs/48917025487) 与 [HalLoc 页面](../papers/halloc.md)。[扫描账本](https://github.com/ChenXi4232/vlm-hallucination-notes/blob/main/docs/reading-notes/research-atlas-scan-20261219.json) 登记正式来源、论文版本、覆盖游标与候选处置。

## CVPR 补齐与版本更新

- **收录 HallusionBench，CVPR 2024 主会。** Table 2 的 GPT-4V 自动评分逐题 aAcc 65.28%，同题组全对率 qAcc 28.79%，人工评分为 67.58% 与 31.42%。同组变换能暴露单题均值掩盖的问题，也受组长度和满分规则影响。代码核查补充了无图不确定的判定、分组键以及历史裁判 API 配置缺口。六项评分 5/4/2/4/4/5。[精读](../papers/hallusionbench.md)
- **更新现有 PatchGate。** v2 用常规 prefill 的图像位置读出替换独立 image-only forward，增加逐候选图像贡献门控，沿用原 slug 和 2026-09-05 收录日。AMBER Table 5，7B Cover 51.09→55.40、Hal 34.40→28.10、CHAIR 7.35→5.12，412→303 个错误对象中新增 215 个。POPE adversarial Table E 的阳性 Recall 76.3→87.2，F1 82.3→84.0，Acc 83.6→83.4；官方 split 正负各半，FPR 据舍入值估为 **9.1%→20.4%**。Caption 的对象计数和二元问题的负类误报应单独解释。六项评分 5/4/3/4/3/5。[精读](../papers/patchgate.md)
- **暂缓 VisRes Bench。** 正文、补充与作者数据入口已定位，CVF 接收版页码 33185–33195，IEEE 出版者提交给 DOI 注册机构的页码 32957–32967。标题与作者吻合，最终分页对应关系待核。此前的 CVPR 2026 待读条目保留。[CVF](https://openaccess.thecvf.com/content/CVPR2026/html/Tortei_VisRes_Bench_On_Evaluating_the_Visual_Reasoning_Capabilities_of_VLMs_CVPR_2026_paper.html) · [出版者 DOI 元数据](https://api.crossref.org/works/10.1109/cvpr54509.2026.03095)

截至 2026-12-19 未发现上述两篇已入库工作的公开评审页面。标题查询遇到 OpenReview 403，正式发表状态由 CVF 核对，PatchGate 经 arXiv 和作者项目核对为预印本。关键审稿风险分别为题组与裁判口径、错误周转与负类误报、阈值迁移。无新模型实验。

## 正式来源与投稿窗口

复核 [CCF 第七版发布](https://www.ccf.org.cn/Academic_Evaluation/By_category/2026-03-31/870181.shtml) 及本轮下载的[官方勘误 PDF](https://www.ccf.org.cn/ccf/contentcore/resource/download?ID=112CF3BF7E1140ACEB271ADAED12A67ADFABB8FF099E40C2759502A85C8A281F)。相关人工智能 A 类会议含 CVPR、ICCV、NeurIPS、ICML、ICLR、AAAI、ACL，期刊含 TPAMI、IJCV、JMLR、Artificial Intelligence。ACM MM 为图形学与多媒体 A 类，EMNLP、ECCV、IJCAI 为 B 类，ACCV 为 C 类。会议长文、Workshop 与 Findings 分开维护。

| 官方来源 | 2026-12-19 核验 |
|---|---|
| [CVF](https://openaccess.thecvf.com/menu) | CVPR 2026 的主会、Workshop、Findings 分别于 05-23、05-26、05-27 公开。ACCV 2026 两轨首发仍为 12-07，保留已筛题名与摘要游标。 |
| [CVPR 2027 日期](https://cvpr.thecvf.com/Conferences/2027/Dates) / [作者指南](https://cvpr.thecvf.com/Conferences/2027/AuthorGuidelines) / [审稿指南](https://cvpr.thecvf.com/Conferences/2027/ReviewerGuidelines) | 摘要注册 11-10、全文 11-16、补充 11-23 AoE，均为 2026 年。评审发布 2027-01-25、最终决定 02-25 AoE。已登记规则未见实质变化，正式论文集未公布。 |
| [ICLR 2027 日历](https://iclr.cc/Conferences/2027/Dates) / [论文索引](https://iclr.cc/virtual/2027/papers.html) / [OpenReview](https://openreview.net/group?id=ICLR.cc/2027/Conference) | 最终决定日表列 12-16；论文索引返回页面框架，快照无正式逐篇入口。OpenReview venue 可访问，公共 API 返回验证要求。正式论文页批次待核。 |
| [AAAI-27](https://aaai.org/conference/aaai/aaai-27/) / [OpenReview](https://openreview.net/group?id=AAAI.org/2027/Conference) / [OJS](https://ojs.aaai.org/index.php/AAAI/issue/archive) | 主技术轨 11-30 录用通知、12-14 camera-ready 截止。OJS 本轮可访问，归档最新主技术轨条目为 AAAI-26；AAAI-27 API 返回验证要求。 |
| [NeurIPS 2026 活动](https://neurips.cc/Downloads/2026) / [正式卷](https://proceedings.neurips.cc/) | 会议入口快照 9,274 个去重活动链接，包括非论文活动，未逐项判断替换或移除。正式卷索引仍至 2025。VGDPO 有官方 poster 和新 arXiv 入口，证据已合并。 |
| [ACL 2027](https://2027.aclweb.org/) / [ACL 2026](https://aclanthology.org/events/acl-2026/) / [EMNLP 主会](https://aclanthology.org/volumes/2026.emnlp-main/) / [Findings](https://aclanthology.org/volumes/2026.findings-emnlp/) | ACL 2027 的 ARR 截止仍为 2027-01-04 AoE。ACL 2026 活动目录当前见 88 个卷链接；EMNLP 两卷去除卷首仍为 2,704/2,478，保留同 URL 修订与卷级详细比较的覆盖缺口。 |
| [ICML 2026](https://proceedings.mlr.press/v306/) / [ICCV 2027](https://iccv.thecvf.com/Conferences/2027) / [ECCV 2026](https://eccv.ecva.net/Conferences/2026) / [IJCAI 2026](https://ijcai.org/proceedings/2026/) / [ACM MM 2026](https://doi.org/10.1145/3767308) | ICML、ECCV、IJCAI 与 ACM MM 既有正式入口可达。ACM MM 官方书目期为 11-09 在线、11-10 纸本。ICCV 2027 官网会议入口可达，未确认新正式卷。 |
| [JMLR 27](https://jmlr.org/papers/v27/) / [IJCV](https://link.springer.com/journal/11263/online-first) / [TPAMI](https://www.computer.org/csdl/journal/tp/early-access) / [AI](https://www.sciencedirect.com/journal/artificial-intelligence/articles-in-press) | JMLR 从 244 到 278 个去重文章 URL。34 个新增正式页全部核对题名和摘要。官方逐篇日期未见可核证，首次观察日单列为 12-19。IJCV 与 TPAMI 的近期列表覆盖待核，Artificial Intelligence in-press 入口返回 403。 |

JMLR 新增论文页触发批量扫描。涵盖优化、统计推断、校准、因果推断和强化学习。新页中，策略梯度收敛在固定折扣 MDP 与精确评估下分析，测试时增强的变分聚合关注分类预测。两者均缺少直接可迁移的图像语义或生成 hallucination 证据，本轮不晋升理论 Note。

## 增量候选

arXiv cs.CV、cs.AI、cs.CL 的 12-14 至 12-18 可见公告共 2,960 个去重 ID，读取题名命中的 19 条官方摘要和版本历史。另单独复核 PatchGate 修订与历史 CVPR 队列。9 条新候选进入待读，1 条更新原 VGDPO 候选。9 条 arXiv 范围筛出，加 JMLR 34 条共 43 条筛出。该范围覆盖三类可见公告的题名筛查，未穷尽其他分类或相同 URL 的内容修订。

评分顺序为直接相关性、新颖性、机制证据、实验完整性、低算力复现、知识增量。表中均为预印本，分数来自摘要证据整理。

| 优先级 | 来源 | 六项评分 | 判断与复核重点 |
|---|---|---|---|
| P1 | [Looking Without Seeing](https://arxiv.org/abs/2612.18988v2) | 5/5/3/3/3/5 | 分别屏蔽 prompt/生成时视觉和换图 KV；须核遮蔽强度、选项任务和生成样本，v2 需与 v1 区分。 |
| P1 | [ORBIT](https://arxiv.org/abs/2612.20803v1) | 5/5/3/3/3/5 | Caption 与二元存在判断的子空间几何及交叉干预；须核任务配平、维度与随机方向，防止把低夹角随机基准当机制。 |
| P1 | [CrossExam](https://arxiv.org/abs/2612.20789v1) | 5/5/2/3/3/5 | 分开测量答案、原子视觉前提和区域证据；待核独立标注、文本猜测和前提覆盖。 |
| P1 | [InVEST](https://arxiv.org/abs/2612.20913v1) | 5/4/2/3/3/5 | LM-head 读出查询相关的视觉位置，再按层内证据变化 steering；对比 PatchGate、随机子空间和等预算冻结前缀。 |
| P1 | [History-Vision Mixture Decoding](https://arxiv.org/abs/2612.24565v1) | 5/4/2/3/2/4 | 全历史、无历史有图与仅问题三分支；需核文字指代保留、图文干预独立性与成本。 |
| P2 | [Do Words Outweigh Visual Evidence?](https://arxiv.org/abs/2612.25499v1) | 4/4/2/3/3/4 | 病理 VLM 配对文本和有图、词汇读出与视觉干预有迁移线索；需跨领域验真。 |
| P2 | [COHPB](https://arxiv.org/abs/2612.22157v1) | 5/4/2/3/1/4 | 合成长描述错误的前驱与传播控制；核对固定共同前缀、轨迹对照和训练成本。 |
| P2 | [Consequent-LRP](https://arxiv.org/abs/2612.22226v1) | 4/4/2/2/3/4 | 从分类信号中分离对象归因；待核目标变化、上下文及向 LVLM 解码的迁移。 |
| P2 | [When Seeing Overrides Hearing](https://arxiv.org/abs/2612.21914v1) | 4/4/2/2/2/4 | 视觉主导及音视冲突对照，对可观测替代解释有参考价值；需核对对称输入与干预成本。 |

## 元数据覆盖与站点

合入前为 50 篇。主方向覆盖 Head/Path 17、Token/Logit 12、Representation/Activation 10、Evaluation/Benchmark 6、Training/Alignment 4、Long-form 1。对象、属性、关系分别 45/15/11，可重叠。常见干预层为 Head 和 Logit 各 10、Representation 8、Token 和 Training 各 6。23 篇显式标为 Training-free，原有 CVPR 条目 20 篇，Findings 单独识别。外部依赖、证据类型和 baseline suitability 各 5 篇显式登记，benchmark 与研究关系由标签、部分 front matter、正文和有出处的比较矩阵承载。

本轮新增 1 篇 Benchmark Note 并更新既有 PatchGate 版本。首页、索引、目录、方向和 CVPR 比较矩阵已补对应入口。12 月结构审计已完成，现有检索路径可定位新增文章，未触发 Taxonomy 分类迁移或界面组件调整。
