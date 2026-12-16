---
candidateId: "openalex--W7252418238"
category: "Paper"
date: "2026-12-16"
rank: 3
title: "A shadow-geometric deformable attention detector for forward-looking sonar object detection"
authors:
  - "Gaoquan Gu"
  - "Jingjun Lou"
  - "Wei Jun Pan"
research_direction:
  - "水声成像"
journal: "Scientific Reports"
publisher: "Nature Portfolio"
doi: "10.1038/s41598-026-71864-w"
publication_year: 2026
summary: "该论文针对前视声呐目标检测中目标阴影特征利用不足的问题，提出一种阴影几何可变形注意力检测器。前视声呐图像中目标通常伴随声影，阴影的几何形态蕴含目标位置与尺度信息，但传统检测网络对阴影几何结构建模不足。论文目标是设计融合阴影几何先验的可变形注意力机制，以增强目标特征表达并提升检测性能。"
keywords:
  - "detection"
  - "forward-looking sonar"
score: 66.0
sources:
  - name: "OpenAlex"
    url: "https://openalex.org/W7252418238"
  - name: "DOI"
    url: "https://doi.org/10.1038/s41598-026-71864-w"
previewImage: "/daily/2026-12-16/assets/openalex--W7252418238/preview.png"
---

## 核心内容

该论文针对前视声呐目标检测中目标阴影特征利用不足的问题，提出一种阴影几何可变形注意力检测器。前视声呐图像中目标通常伴随声影，阴影的几何形态蕴含目标位置与尺度信息，但传统检测网络对阴影几何结构建模不足。论文目标是设计融合阴影几何先验的可变形注意力机制，以增强目标特征表达并提升检测性能。

## 关键技术与数据

论文提出阴影几何可变形注意力模块，利用可变形卷积/注意力的采样点自适应偏移特性，结合阴影几何约束引导特征采样聚焦于目标与阴影区域。网络采用端到端检测架构，将阴影几何信息嵌入注意力机制的特征聚合过程。由于摘要缺失，具体数据集与训练细节未明确，推测采用前视声呐实测图像数据集进行评估。

## 结果与结论

因摘要缺失，具体实验指标不详。预期该检测器通过阴影几何引导的可变形注意力机制，在前视声呐目标检测任务上提升检测精度，尤其在目标阴影明显、混响干扰较强的场景下表现更优。创新点在于将阴影几何先验与可变形注意力机制结合，为前视声呐目标检测提供利用声影信息的新方法。

## 来源链接

- OpenAlex：https://openalex.org/W7252418238
- DOI：https://doi.org/10.1038/s41598-026-71864-w