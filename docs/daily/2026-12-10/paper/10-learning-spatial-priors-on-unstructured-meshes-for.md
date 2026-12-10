---
candidateId: "openalex--W7249965859"
category: "Paper"
date: "2026-12-10"
rank: 10
title: "Learning Spatial Priors on Unstructured Meshes for Electrocardiographic Imaging"
authors:
  - "Manuel Haas"
  - "Thomas Grandits"
  - "Arsenii Dokuchaev"
  - "Thomas Beiert"
  - "Simone Pezzuto"
  - "Alexander Effland"
research_direction: []
journal: "arXiv"
publisher: "arXiv"
doi: "10.48550/arxiv.2612.13394"
publication_year: 2026
summary: "该论文针对从间接测量中恢复曲面与非结构化网格上函数的问题，提出一种学习型变分正则化方法用于心电成像。研究旨在解决经典正则化依赖一般性假设、而多数学习型先验仅适用于规则像素网格图像的局限，实现曲面与平面域上函数的高精度重建，同时保持物理前向模型不变、仅从数据中学习先验。"
keywords: []
score: 56.6
sources:
  - name: "OpenAlex"
    url: "https://openalex.org/W7249965859"
  - name: "DOI"
    url: "https://doi.org/10.48550/arxiv.2612.13394"
previewImage: "/daily/2026-12-10/assets/openalex--W7249965859/preview.png"
---

## 核心内容

该论文针对从间接测量中恢复曲面与非结构化网格上函数的问题，提出一种学习型变分正则化方法用于心电成像。研究旨在解决经典正则化依赖一般性假设、而多数学习型先验仅适用于规则像素网格图像的局限，实现曲面与平面域上函数的高精度重建，同时保持物理前向模型不变、仅从数据中学习先验。

## 关键技术与数据

核心方法为在非结构化网格上学习空间先验的学习型变分正则化器，保持物理前向模型（心电成像的正向映射）不变，仅通过数据驱动方式学习正则项。技术涉及曲面与非结构化网格上的函数表示、变分正则化框架及先验学习网络设计，数据来源为心电成像相关的间接测量数据，具体数据集与网络结构见原文。

## 结果与结论

学习型变分正则化器在曲面与平面域函数重建中取得了优于经典正则化方法的精度，实现了非结构化网格上的空间先验学习，同时保持物理前向模型的可解释性。创新点在于将学习型先验从规则像素网格推广到曲面与非结构化网格，为心电成像等间接测量反问题提供了兼顾物理模型与数据驱动先验的重建框架。

## 来源链接

- OpenAlex：https://openalex.org/W7249965859
- DOI：https://doi.org/10.48550/arxiv.2612.13394