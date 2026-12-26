---
candidateId: "openalex--W7254218913"
category: "Paper"
date: "2026-12-26"
rank: 4
title: "Outlier Rejection for 3D Imaging Sonar via Isotonic Regression"
authors:
  - "Jiayi Su"
  - "Haodi Zhu"
  - "Jingyu Qian"
  - "Yan Wei"
  - "Fengzhong Qu"
  - "Shijian Gao"
  - "Liuqing Yang"
research_direction: []
journal: "arXiv"
publisher: "arXiv"
doi: "10.48550/arxiv.2612.38246"
publication_year: 2026
summary: "该论文针对三维成像声呐测量易受多径效应和旁瓣效应污染而产生离群点的问题，提出一种基于保序回归的单视图离群点剔除方法。现有方法多依赖多视图一致性（需精确里程计）或跨模态一致性（需额外三维传感器），在水下环境中均难以获取。论文目标是仅利用单视图声呐数据实现可靠感知所需的离群点抑制。"
keywords: []
score: 56.6
sources:
  - name: "OpenAlex"
    url: "https://openalex.org/W7254218913"
  - name: "DOI"
    url: "https://doi.org/10.48550/arxiv.2612.38246"
previewImage: "/daily/2026-12-26/assets/openalex--W7254218913/preview.png"
---

## 核心内容

该论文针对三维成像声呐测量易受多径效应和旁瓣效应污染而产生离群点的问题，提出一种基于保序回归的单视图离群点剔除方法。现有方法多依赖多视图一致性（需精确里程计）或跨模态一致性（需额外三维传感器），在水下环境中均难以获取。论文目标是仅利用单视图声呐数据实现可靠感知所需的离群点抑制。

## 关键技术与数据

核心方法为保序回归（isotonic regression），对三维成像声呐单视图测量数据进行单调性约束拟合以识别并剔除离群点。方法不依赖多视图几何一致性或外部传感器，适用于水下里程计不可靠、跨模态传感器缺失的场景。摘要未给出具体数据集、声呐型号或定量评价指标。

## 结果与结论

论文提出的单视图离群点剔除方法克服了多视图和跨模态方法在水下环境中的适用性限制，创新点在于将保序回归引入三维成像声呐离群点抑制。摘要未提供具体实验性能数据，结论强调该方法对水下可靠感知的实用价值。

## 来源链接

- OpenAlex：https://openalex.org/W7254218913
- DOI：https://doi.org/10.48550/arxiv.2612.38246