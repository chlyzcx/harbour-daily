---
candidateId: "openalex--W7221635720"
category: "Paper"
date: "2026-12-06"
rank: 2
title: "Dominant Source Identification in the Propagation of Upper-Ocean Observation Uncertainty to Underwater Detection Performance: A Differentiable End-to-End Framework"
authors:
  - "Shuangxin Wang"
  - "Zhen Yang"
  - "Xinmin Han"
research_direction:
  - "被动声呐"
journal: "Journal of Marine Science and Engineering"
publisher: "Multidisciplinary Digital Publishing Institute"
doi: "10.3390/jmse14232350"
publication_year: 2026
summary: "水下探测性能受海洋观测不确定性经声速剖面（SSP）反演、声传播损失（TL）预测到声呐性能估计的非线性传播所制约。论文构建可微分端到端框架，将上层海洋观测不确定性贯穿SSP反演、声传播与被动声呐检测概率（Pd），实现给定观测条件下不确定性来源的定量排序，识别对探测性能影响最大的主导源。"
keywords:
  - "detection"
  - "passive sonar"
score: 64.6
sources:
  - name: "OpenAlex"
    url: "https://openalex.org/W7221635720"
  - name: "DOI"
    url: "https://doi.org/10.3390/jmse14232350"
previewImage: "/daily/2026-12-06/assets/openalex--W7221635720/preview.svg"
---

## 核心内容

水下探测性能受海洋观测不确定性经声速剖面（SSP）反演、声传播损失（TL）预测到声呐性能估计的非线性传播所制约。论文构建可微分端到端框架，将上层海洋观测不确定性贯穿SSP反演、声传播与被动声呐检测概率（Pd），实现给定观测条件下不确定性来源的定量排序，识别对探测性能影响最大的主导源。

## 关键技术与数据

采用可微分端到端建模，将SSP反演、声场传播（TL预测）与被动声呐Pd估计串联为可反向传播的计算图，利用梯度进行不确定性源敏感性分析与排序。涉及海洋观测数据/SSP样本、声传播模型及声呐方程参数，通过梯度归因量化各观测不确定性对Pd的贡献。

## 结果与结论

框架能够定量给出各上层海洋观测不确定性源对探测概率的影响排序，识别主导不确定性来源，并揭示非线性传播路径中的关键环节。结论表明可微分端到端方法为水下探测性能的不确定性归因与观测资源优化提供了有效工具，创新在于将观测不确定性到探测性能的链路统一为可微框架。

## 来源链接

- OpenAlex：https://openalex.org/W7221635720
- DOI：https://doi.org/10.3390/jmse14232350