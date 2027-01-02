---
title: Evaluation / Recall Trade-off
tags:
  - Evaluation
  - Recall
  - CHAIR
  - POPE
---

# Evaluation / Recall Trade-off

## 基本审计矩阵

| 目标 | 推荐指标 | 主要漏洞 |
|---|---|---|
| 对象幻觉 | CHAIRi、CHAIRs | 对同义词映射和 COCO 类别覆盖敏感 |
| 对象存在性 | POPE Accuracy/F1/Yes-ratio | Yes/No 模板偏置，不代表开放生成 |
| 生成覆盖 | object recall / coverage | 依赖对象解析器和标注集合 |
| 文本质量 | length、repetition、distinct-n、人工检查 | 流畅不代表视觉忠实 |
| 检测器 | AUROC、AUPRC、Recall@Precision | 类别不平衡时 AUROC 可能过于乐观 |

## 最低报告要求

任何 mitigation 实验都应同时给出：

1. hallucination 指标；
2. object recall / coverage；
3. 平均生成长度与到达长度上限的比例；
4. 重复/循环率；
5. 至少一个通用能力或人工质量检查。

## 关键阅读

- [Devils in Middle Layers](../papers/devils-in-middle-layers.md) · 干预强度增加时并报 CHAIR、对象 F1 与真实对象覆盖，见 CVF Table 2 和 arXiv v3 Table 12。
- [VCD](../papers/vcd.md)：POPE 的 F1 与负例误报可以同时上升，建议按数据源与采样方式分列。
- [HallusionBench](../papers/hallusionbench.md)：联合逐题、逐图和同题组正确率，单列编辑图与无图拒答。
- [HalLoc](../papers/halloc.md)：分开报告类型、词范围和正类校准。Caption 的标注密度远低于 VQA，须按长度与类别基率分层。
- [OSI-Bench](../papers/osi-bench.md)：用盲测、异常尺度视频与几何真值对照拆分空间错误。
- [FINER](../papers/finer.md)：正负问答联合计分，另报两臂正确率、选项偏置和文本-only。
- [MIOH](../papers/mioh.md)：同图逐张作答再汇总的行为对照。单列对象错认、关系错判、计数错误与图号错绑，并核算联合与逐图 token 和调用预算。
- [VisER](../papers/viser.md)：grounded 为正类时的 AUPR 与幻觉为正时的 AUPR 对应不同任务；同时记录类别基率、对象位置和每图依赖。

- [PatchGate](../papers/patchgate.md)：v2 Table 5 同时改善 Cover、CHAIR 与 Hal，仍新增 215 个错误对象。另单列 POPE 二元问答的负例误报。
- [HEAL](../papers/heal-synergy-heads.md)：同时报告 CHAIRs/CHAIRi、Recall、Length 与系统吞吐；尤其提示显存增量很小并不等价于低推理成本，墙钟时间约为原模型 6.22×。
- [PAS](../papers/pas-prelim-attention-score.md)：对象 token 级检测应报告 AUROC/AUPRC、阈值校准和解码迁移，且需区分“部署 reference-free”与“评测有 annotation”。
- [ROHE 与 oDPO](../papers/removed-object-hallucination-odpo.md)：用原图/对象移除图的 paired accuracy 同时约束 yes 与 no，避免单侧回答偏差。
- [VES-RFT](../papers/ves-rft.md)：联合检查 CHAIR、POPE、AMBER coverage，并审计 verifier 与 metric 是否共享对象词表。

!!! danger "常见伪改进"
    更短、更保守或删除细节的回答经常降低 CHAIR，却没有增强视觉 grounding。若 recall 与 detailedness 同时下降，应把结论表述为 trade-off，而不是无条件缓解。

## 新增可核验的 trade-off 案例

- [PTI Table 5](../papers/prefill-time-intervention.md)：CHAIRs 47.4→15.4，而该消融的F1 75.3→72.7，不能与POPE主表F1混用。
- [FLB Supplement Table 16](../papers/first-logit-boosting.md)：greedy AMBER CHAIR 7.1→4.9、Cover 50.5→48.8；保覆盖结论依赖解码协议。
