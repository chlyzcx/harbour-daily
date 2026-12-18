---
candidateId: "openalex--W7252632595"
category: "Paper"
date: "2026-12-18"
rank: 4
title: "Single-Hydrophone Multi-Vessel TDOA Estimation Using AIS-Derived Information under Lloyd's-Mirror Interference"
authors:
  - "Amit Arie Rozenkrantz"
  - "Oren Gal"
research_direction: []
journal: "arXiv"
publisher: "arXiv"
publication_year: 2026
summary: "该论文研究单水听器多船场景下的到达时间差（TDOA）轨迹估计问题。孤立船只在大幅劳埃德镜干涉下可提取TDOA轨迹，但多船场景中声学贡献同时叠加导致估计模糊。论文考虑部分观测的双船场景：一艘船播发AIS信息，另一艘不播发，利用AIS先验信息辅助解耦多船TDOA估计。"
keywords:
  - "time-varying"
score: 56.6
sources:
  - name: "OpenAlex"
    url: "https://openalex.org/W7252632595"
previewImage: "/daily/2026-12-18/assets/openalex--W7252632595/preview.png"
---

## 核心内容

该论文研究单水听器多船场景下的到达时间差（TDOA）轨迹估计问题。孤立船只在大幅劳埃德镜干涉下可提取TDOA轨迹，但多船场景中声学贡献同时叠加导致估计模糊。论文考虑部分观测的双船场景：一艘船播发AIS信息，另一艘不播发，利用AIS先验信息辅助解耦多船TDOA估计。

## 关键技术与数据

采用倒谱分析将周期性声学调制特征变换至倒谱域以提取TDOA信息；利用AIS提供的船位与运动信息作为先验约束，辅助区分播发船与非播发船的声学贡献；针对劳埃德镜干涉引起的多径干涉结构进行建模与抑制。数据为部分观测双船场景下的单水听器实测声学数据与AIS信息。

## 结果与结论

研究表明，在劳埃德镜干涉显著条件下，结合AIS派生信息的倒谱分析可缓解多船声学贡献叠加造成的TDOA估计模糊，实现部分观测双船场景下的TDOA轨迹提取。创新点在于将AIS先验信息与倒谱分析结合用于单水听器多目标TDOA解耦，拓展了单水听器被动定位在密集航运场景中的适用性。

## 来源链接

- OpenAlex：https://openalex.org/W7252632595