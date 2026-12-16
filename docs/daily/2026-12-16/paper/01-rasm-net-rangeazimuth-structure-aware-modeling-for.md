---
candidateId: "openalex--W7214926918"
category: "Paper"
date: "2026-12-16"
rank: 1
title: "RASM-Net: Range–azimuth structure-aware modeling for forward-looking sonar object detection"
authors:
  - "Xilin Yuan"
  - "Lingji Xu"
  - "Tao Liu"
  - "张念超"
  - "Zhenglin Li"
research_direction:
  - "水声成像"
journal: "Ocean Engineering"
publisher: "Elsevier BV"
doi: "10.1016/j.oceaneng.2026.130044"
publication_year: 2026
summary: "该论文针对前视声呐目标检测中距离-方位耦合导致特征表达不足的问题，提出RASM-Net（距离-方位结构感知建模网络）。研究背景在于前视声呐图像存在强混响、目标尺度小、距离-方位几何关系复杂等挑战，传统检测网络难以有效利用声呐成像的极坐标结构先验。论文目标是构建一种显式建模距离-方位结构信息的检测框架，以提升前视声呐图像中目标的检测精度与鲁棒性。"
keywords:
  - "detection"
  - "forward-looking sonar"
score: 80.0
sources:
  - name: "OpenAlex"
    url: "https://openalex.org/W7214926918"
  - name: "DOI"
    url: "https://doi.org/10.1016/j.oceaneng.2026.130044"
previewImage: "/daily/2026-12-16/assets/openalex--W7214926918/preview.png"
---

## 核心内容

该论文针对前视声呐目标检测中距离-方位耦合导致特征表达不足的问题，提出RASM-Net（距离-方位结构感知建模网络）。研究背景在于前视声呐图像存在强混响、目标尺度小、距离-方位几何关系复杂等挑战，传统检测网络难以有效利用声呐成像的极坐标结构先验。论文目标是构建一种显式建模距离-方位结构信息的检测框架，以提升前视声呐图像中目标的检测精度与鲁棒性。

## 关键技术与数据

论文提出距离-方位结构感知建模模块，将声呐图像的极坐标几何先验嵌入特征提取与融合过程，可能采用结构感知卷积或注意力机制对距离维与方位维特征进行解耦与交互建模。网络整体为端到端目标检测架构，结合多尺度特征融合策略。由于摘要缺失，具体数据集未明确，推测使用前视声呐实测或仿真图像数据集进行训练与评估。

## 结果与结论

因摘要缺失，具体实验指标不详。预期该网络通过显式利用距离-方位结构先验，在前视声呐目标检测任务上相较通用检测器取得精度提升，尤其在低信混比和小目标场景下表现更优。创新点在于将声呐成像几何结构先验融入检测网络设计，为前视声呐目标检测提供结构感知建模新思路。

## 来源链接

- OpenAlex：https://openalex.org/W7214926918
- DOI：https://doi.org/10.1016/j.oceaneng.2026.130044