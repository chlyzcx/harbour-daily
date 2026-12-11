---
candidateId: "crossref--10.3390-jimaging12120631"
category: "Paper"
date: "2026-12-11"
rank: 8
title: "Navigation-Supervised Contrastive Learning for Cross-View Matching of Side-Scan Sonar Images"
authors:
  - "Fadi Abdeladhim Zidi"
  - "Andrea De Salve"
  - "Cosimo Distante"
research_direction: []
journal: "Journal of Imaging"
publisher: "MDPI AG"
doi: "10.3390/jimaging12120631"
publication_year: 2026
summary: "该论文研究侧扫声呐（SSS）图像的跨视角匹配问题。侧扫声呐测量需识别不同测线成像的同一海底区域，以支持图像镶嵌、闭环检测和变化检测，但航向反转会改变海底成像外观。论文提出一种由测量导航监督的对比学习框架，利用不同测线地理参考足迹重叠的图块构成正样本对，实现无需人工标注的跨视角匹配。"
keywords:
  - "detection"
score: 55.0
sources:
  - name: "DOI"
    url: "https://doi.org/10.3390/jimaging12120631"
previewImage: "/daily/2026-12-11/assets/crossref--10.3390-jimaging12120631/preview.png"
---

## 核心内容

该论文研究侧扫声呐（SSS）图像的跨视角匹配问题。侧扫声呐测量需识别不同测线成像的同一海底区域，以支持图像镶嵌、闭环检测和变化检测，但航向反转会改变海底成像外观。论文提出一种由测量导航监督的对比学习框架，利用不同测线地理参考足迹重叠的图块构成正样本对，实现无需人工标注的跨视角匹配。

## 关键技术与数据

采用对比学习框架，以测量导航信息监督正负样本对构建：不同测线地理参考足迹重叠的图块作为正对，按重叠度加权，无需标注；网络骨干采用ConvNeXt-V2-Tiny；在BenthiCat数据集上训练与评估；通过地理参考足迹重叠度定义样本权重，解决航向反转导致的表观差异问题。

## 结果与结论

实验表明，导航监督对比学习训练的ConvNeXt-V2-Tiny在侧扫声呐跨视角匹配任务上取得良好性能，能够有效识别不同测线成像的同一海底区域，支持镶嵌与闭环检测。结论指出利用测量导航信息作为监督信号可避免人工标注成本，为侧扫声呐图像跨视角匹配提供了可扩展的自监督学习方案。

## 来源链接

- DOI：https://doi.org/10.3390/jimaging12120631