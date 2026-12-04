---
candidateId: "openalex--W7242224384"
category: "Paper"
date: "2026-12-04"
rank: 3
title: "A Physics-Informed EKF with Cross-Covariance Awareness for Underwater Navigation"
authors:
  - "Arup Kumar Sahoo"
  - "Itzik Klein"
research_direction:
  - "水下导航"
journal: "arXiv"
publisher: "arXiv"
doi: "10.48550/arxiv.2612.01340"
publication_year: 2026
summary: "针对自主水下航行器（AUV）导航中惯性传感器与多普勒速度计程仪组合导航问题，研究物理信息惯性航位推算引入的量测噪声与过程噪声相关性。提出一种具有互协方差感知的物理信息扩展卡尔曼滤波（EKF）框架，目标是消除噪声相关性假设不成立导致的滤波不一致性，提升水下导航精度与鲁棒性。"
keywords:
  - "Doppler velocity log"
  - "doppler"
  - "underwater navigation"
score: 64.6
sources:
  - name: "OpenAlex"
    url: "https://openalex.org/W7242224384"
  - name: "DOI"
    url: "https://doi.org/10.48550/arxiv.2612.01340"
previewImage: "/daily/2026-12-04/assets/openalex--W7242224384/preview.png"
---

## 核心内容

针对自主水下航行器（AUV）导航中惯性传感器与多普勒速度计程仪组合导航问题，研究物理信息惯性航位推算引入的量测噪声与过程噪声相关性。提出一种具有互协方差感知的物理信息扩展卡尔曼滤波（EKF）框架，目标是消除噪声相关性假设不成立导致的滤波不一致性，提升水下导航精度与鲁棒性。

## 关键技术与数据

在物理信息EKF框架中显式建模并传播量测噪声与过程噪声之间的互协方差，修正标准EKF中噪声独立的假设，利用惯性死推算得到的外部派生更新量构建相关性感知的滤波更新。数据基于AUV惯性传感器与DVL实测组合导航数据。

## 结果与结论

互协方差感知框架改善了滤波一致性与导航精度，避免了噪声相关条件下标准EKF的过度自信与估计偏差。创新点在于将物理信息更新引起的噪声互协方差纳入EKF传播与更新，为AUV组合导航提供了一致性更优的滤波方案。

## 来源链接

- OpenAlex：https://openalex.org/W7242224384
- DOI：https://doi.org/10.48550/arxiv.2612.01340