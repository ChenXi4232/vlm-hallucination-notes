---
title: Dataset
tags:
  - Dataset
---

# Dataset

本页只按“数据在实验中承担什么角色”建索引；同一数据若同时用于训练与评测，必须在实验记录中显式区分 split，避免把评测标签泄漏到 detector/router 的选择过程。

## 当前常用数据角色

| 数据 | 在研究中的角色 | 风险 |
|---|---|---|
| MS COCO | caption、CHAIR、对象标注与反事实对象编辑 | 类别范围有限、同义词映射敏感 |
| POPE | 对象存在性判别与语言先验压力测试 | 模板化、不覆盖开放式详细回答 |
| Visual Genome | 属性、关系、region-level grounding | 标注噪声与长尾分布 |
| NoCaps | out-of-domain caption 泛化 | 对象覆盖和评测工具依赖 |
| AMBER data | 多类型生成/判别评测 | 需按版本核查标签与协议 |
| Visual CounterFact | 颜色/大小的 pixel–prior 反事实冲突与 steering | GPT-4o 筛选、SAM2 编辑伪影、仅两类属性 |
| CountBench-PIH | 对 baseline 计数正确样本施加 $N+k$ prompt 冲突 | 491 图规模小、任务定义依赖提示语义 |
| ROHE | MSCOCO 2017 对象移除后的成对存在性评测 | LaMa 伪影、人工筛选偏差、仅 object existence |
| HallusionBench | [1,129 条原图、编辑图和无图问答](../papers/hallusionbench.md) | 按完整题组划分，核对图像编辑痕迹与来源许可 |
| HalLoc | [VQA、Instruct、Caption 的注入式 span 标签](../papers/halloc.md) | 共享参考图与标注模板，数据与来源图像许可分别检查 |
| OSI-Bench | [有尺度的多传感器室外视频问答](../papers/osi-bench.md) | 标定、共享场景、对象编号与近零真值 |
| CompreCap / DOCCI / Pixmo-caption | [FINER](../papers/finer.md) 用前两者构造评测，用 Pixmo 构造偏好数据 | 评测与训练分别版本化，DOCCI 文本与源图像需配对，核对重合和上游许可 |
| COCO-ReM / PACO / SVG | [MIOH](../papers/mioh.md) 的存在/计数、属性、空间关系标注源 | 关注重复图、遗漏关系和源数据差异。完整派生题库与许可待查 |
| SVO-Probes / MIT States / Facial Expressions | NOTICE 的 Semantic Image Pair 机制评测 | 自然配对背景差异与二选一任务简化 |

源数据许可与派生题库分发许可应分别核对。

## 建议新增的数据视图

- 对象 token 与生成跨度对齐表；
- real/blank/no-image/counterfactual 图像对；
- safe onset 与 hallucination onset 窗口；
- 每个 claim 的 CHAIR label、POT/CLIP grounding 分数与内部 visual-dependence features。
