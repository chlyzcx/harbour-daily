---
candidateId: "openalex--W7252632344"
category: "Paper"
date: "2026-12-18"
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
publication_year: 2026
summary: "该论文针对水下RGB相机与前视声呐成像几何差异大、跨视角融合困难的问题，提出一种原生极域几何融合检测器PGFDet。现有方法将声呐图像预渲染为笛卡尔坐标后与RGB图像融合，丢失了透视-极坐标几何对应关系，在单一模态严重退化时特征融合失效。论文目标是直接在极坐标域实现光学与声学信息的几何一致融合，提升复杂海洋环境下水下目标检测的鲁棒性。"
keywords:
  - "detection"
  - "forward-looking sonar"
  - "underwater object detection"
score: 72.6
sources:
  - name: "OpenAlex"
    url: "https://openalex.org/W7252632344"
previewImage: "/daily/2026-12-18/assets/openalex--W7252632344/preview.png"
---

## 核心内容

该论文针对水下RGB相机与前视声呐成像几何差异大、跨视角融合困难的问题，提出一种原生极域几何融合检测器PGFDet。现有方法将声呐图像预渲染为笛卡尔坐标后与RGB图像融合，丢失了透视-极坐标几何对应关系，在单一模态严重退化时特征融合失效。论文目标是直接在极坐标域实现光学与声学信息的几何一致融合，提升复杂海洋环境下水下目标检测的鲁棒性。

## 关键技术与数据

提出原生极域几何融合框架，避免声呐图像笛卡尔重渲染带来的几何失真；构建透视-极坐标几何对应建模机制，实现RGB特征与声呐极域特征的空间对齐；采用特征级融合策略并针对单模态退化设计互补利用机制。摘要未完整给出数据集信息，实验应基于水下RGB-声呐配对检测数据集开展对比验证。

## 结果与结论

论文指出基于特征的融合在严重单模态退化下会丢失对应关系、无法利用完好视图，而PGFDet通过原生极域几何融合保持跨视角几何一致性，在单模态退化场景下仍能有效利用未退化模态信息。创新点在于首次在极坐标域原生融合RGB与声呐数据，克服预渲染笛卡尔融合的几何缺陷，提升水下目标检测在复杂环境下的可靠性。

## 来源链接

- OpenAlex：https://openalex.org/W7252632344