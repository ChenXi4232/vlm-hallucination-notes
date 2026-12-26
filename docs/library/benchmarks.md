---
title: Benchmark 与 Metric
tags:
  - Benchmark
  - Metric
---

# Benchmark 与 Metric

本页是评测资产目录，记录“测什么、怎么报、哪里容易误读”。跨 benchmark 的最低实验报告规范与入口位于 [Benchmarks / Datasets](../benchmarks/index.md)，两页不复制论文列表。

## 核心评测表

| Benchmark | 形式 | 主要测量 | 必须补充的审计 |
|---|---|---|---|
| CHAIR | COCO caption | object hallucination | object recall、length、repetition |
| POPE | Yes/No QA | object existence | yes-ratio、三种负例采样 |
| ROHE | 原图/对象移除图成对 Yes/No QA | 相关场景中的 object absence | positive/negative 分项、LaMa 伪影、paired $acc^+$ |
| CountBench-PIH | 正确计数图 + $N+k$ 冲突 prompt | prompt-induced counting hallucination | baseline 计数、offset、无数字回答率 |
| AMBER | 生成 + 判别 | object/attribute/relation | 分类别结果与 coverage |
| [VCD 对照](../papers/vcd.md) | POPE 三数据源与三种负采样 | 对象存在性、F1、正负类指标 | 同图聚类、Yes 偏置及真实对象遗漏 |
| [HallusionBench](../papers/hallusionbench.md) | 视觉依赖/补充二元问答 | 原图、编辑图、适用的无图对照 | 单题/逐图/同题组聚合，拒答规则与 Yes 偏差 |
| [HalLoc](../papers/halloc.md) | 单图 VQA、指令与描述 | 对象、属性、关系、场景词级定位 | 词/子词对齐、类别基率、合成与自然输出差异 |
| [OSI-Bench](../papers/osi-bench.md) | 室外视频，选择与数值 | 关系、静态度量、运动 | 定义近零、题目加权、视觉预算与无效回答 |
| [FINER](../papers/finer.md) | 单图、正负五选一成对 | 对象、属性、关系与错误前提 | 两臂、配对区间、选项结构和 text-only |
| [MIOH](../papers/mioh.md) | 多图多选问答 | 对象存在、计数、属性与位置 | 空选项率、图号错绑、同图逐张基线和配对区间 |
| MMHal-Bench | 开放回答 | 多类型幻觉 | judge 模型与提示敏感性 |
| SHR / HalluBench | sentence/word | 细粒度幻觉 | 标注一致性与 evaluator 误差 |

## 索引完整性

| 评测对象 | 已有入口 | 当前缺口 |
|---|---|---|
| Object caption | CHAIR | 同义词映射、length 与 recall 必须并报 |
| Object existence QA | POPE | random/popular/adversarial 与 yes-ratio 必须并报 |
| Removed-object QA | ROHE | 必须并报原图 positive accuracy、移除图 negative accuracy 与 inpainting artifact control |
| Prompt–image conflict | CountBench-PIH / Visual CounterFact | 必须分开计数/属性、冲突方向与 baseline 正确子集 |
| Attribute / relation | AMBER | 应按 existence/attribute/relation 分层 |
| Open-ended multi-type | MMHal-Bench | judge model、prompt 与版本必须冻结 |
| Token/sentence detection | SHR / HalluBench | 需报告类别基率、AUROC 与 AUPRC |

## Detector 指标

- **AUROC**：衡量整体排序能力，但类别极不平衡时可能看起来偏高。
- **AUPRC**：更关注正类稀少的检测场景，应与幻觉基率一起报告。
- **Recall@Precision**：适合部署阈值选择，直接反映漏检与误报权衡。
- **Bootstrap CI**：避免只报告单点 AUROC/AUPRC。

## 干预指标

建议始终输出一张 Pareto 表：CHAIRi/CHAIRs、Recall/Coverage、平均 tokens、循环率、长度上限触发率和通用能力。
