---
candidateId: "openalex--W7252632344"
category: "Paper"
date: "2026-12-19"
rank: 1
title: "PGFDet: Native Polar-Domain Geometric Fusion for Underwater RGB-Sonar Object Detection"
authors:
  - "Yi Xu"
  - "Ruichao Hou"
  - "Tongwei Ren"
research_direction:
  - "目标检测"
  - "水声成像"
journal: "arXiv"
publisher: "arXiv"
doi: "10.48550/arxiv.2612.26023"
publication_year: 2026
summary: "该论文针对水下RGB相机与前视声呐成像几何差异大、跨视角融合困难的问题，提出一种原生极域几何融合检测框架PGFDet。研究目标是利用光学与声学互补信息提升复杂海洋环境下的水下目标检测性能，重点解决现有方法将声呐图像预渲染为笛卡尔坐标后丢失透视-极坐标几何对应关系、在单模态严重退化时特征融合失效的问题。"
keywords:
  - "detection"
  - "forward-looking sonar"
  - "underwater object detection"
score: 72.6
sources:
  - name: "OpenAlex"
    url: "https://openalex.org/W7252632344"
  - name: "DOI"
    url: "https://doi.org/10.48550/arxiv.2612.26023"
previewImage: "/daily/2026-12-19/assets/openalex--W7252632344/preview.png"
---

## 核心内容

该论文针对水下RGB相机与前视声呐成像几何差异大、跨视角融合困难的问题，提出一种原生极域几何融合检测框架PGFDet。研究目标是利用光学与声学互补信息提升复杂海洋环境下的水下目标检测性能，重点解决现有方法将声呐图像预渲染为笛卡尔坐标后丢失透视-极坐标几何对应关系、在单模态严重退化时特征融合失效的问题。

## 关键技术与数据

论文提出极域原生几何融合机制，直接在声呐极坐标域与RGB透视域之间建立几何对应，避免笛卡尔重采样带来的信息损失；采用特征级融合架构结合几何约束实现跨视角特征对齐。实验基于水下RGB-声呐配对目标检测数据集，在单模态退化（如浑浊水体、声呐噪声）条件下评估检测性能。

## 结果与结论

结果表明PGFDet在跨视角融合检测中优于基于预渲染笛卡尔声呐图像的现有检测器，在单模态严重退化场景下仍能利用完好视角保持检测鲁棒性，验证了保留透视-极坐标原生几何关系对水下多模态检测的有效性，为RGB-声呐协同感知提供了新的几何融合范式。

## 来源链接

- OpenAlex：https://openalex.org/W7252632344
- DOI：https://doi.org/10.48550/arxiv.2612.26023