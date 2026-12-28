---
candidateId: "openalex--W7254472753"
category: "Paper"
date: "2026-12-28"
rank: 3
title: "A Geometrically Consistent Matching Framework for Side-Scan Sonar Mapping"
authors:
  - "Can Lei"
  - "Hayat Rajani"
  - "Nuno Gracias"
  - "Rafael García"
  - "Huigang Wang"
research_direction: []
journal: "IEEE Transactions on Image Processing"
publisher: "Institute of Electrical and Electronics Engineers"
doi: "10.1109/tip.2026.3765744"
publication_year: 2026
summary: "该论文针对侧扫声呐图像匹配受视角相关后向散射、声影和几何畸变影响而导致对应关系估计精度下降的问题，提出一种几何一致性匹配框架。研究目标是利用物理引导的分解表示和几何一致性约束，在无训练流程中实现跨视角声呐图像的鲁棒匹配，提升海底测绘中图像配准与拼接的准确性。主要内容包括海底反射率图构建、分解表示学习和几何一致性匹配流程设计。"
keywords: []
score: 56.6
sources:
  - name: "OpenAlex"
    url: "https://openalex.org/W7254472753"
  - name: "DOI"
    url: "https://doi.org/10.1109/tip.2026.3765744"
previewImage: "/daily/2026-12-28/assets/openalex--W7254472753/preview.svg"
---

## 核心内容

该论文针对侧扫声呐图像匹配受视角相关后向散射、声影和几何畸变影响而导致对应关系估计精度下降的问题，提出一种几何一致性匹配框架。研究目标是利用物理引导的分解表示和几何一致性约束，在无训练流程中实现跨视角声呐图像的鲁棒匹配，提升海底测绘中图像配准与拼接的准确性。主要内容包括海底反射率图构建、分解表示学习和几何一致性匹配流程设计。

## 关键技术与数据

论文采用物理引导的分解表示方法，将原始侧扫声呐图像分解为海底反射率图作为稳定匹配域，避免直接在原始图像上匹配。框架为无训练（training-free）流程，结合几何一致性约束进行对应关系估计。关键技术包括声呐成像物理模型引导的特征分解、反射率图提取和几何一致性验证。具体数据集和仿真参数因摘要截断无法完全确认，推测使用实测侧扫声呐数据或仿真声呐图像进行验证。

## 结果与结论

该框架通过物理引导分解和几何一致性约束显著提高了跨视角侧扫声呐图像匹配的对应关系估计精度，克服了视角相关后向散射和声影干扰。创新点在于将声呐成像物理模型嵌入匹配流程，以海底反射率图替代原始图像作为匹配域，实现了无需训练的鲁棒匹配。具体性能指标因摘要截断无法详述，但方法对海底测绘中的图像配准具有较好的泛化能力。

## 来源链接

- OpenAlex：https://openalex.org/W7254472753
- DOI：https://doi.org/10.1109/tip.2026.3765744