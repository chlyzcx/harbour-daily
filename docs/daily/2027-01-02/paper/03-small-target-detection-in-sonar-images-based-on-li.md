---
candidateId: "openalex--W7255429096"
category: "Paper"
date: "2027-01-02"
rank: 3
title: "Small Target Detection in Sonar Images Based on Lightweight DAN‐YOLOv8"
authors:
  - "Chunxiao Dong"
  - "Bin Wang"
  - "Bo Gao"
  - "Bin Yang"
  - "Jingjing Liu"
  - "Youshan Zhang"
research_direction: []
journal: "IET Radar, Sonar & Navigation"
publisher: "Institution of Engineering and Technology"
doi: "10.1049/rsn2.70296"
publication_year: 2026
summary: "本文针对前视声呐图像中强混响、斑点噪声、小目标信杂比低及边缘模糊等问题，提出轻量化检测框架DAN-YOLOv8。以YOLOv8m为基线，通过嵌入DeCBAM注意力模块、优化特征融合与检测头等三项改进，实现对声呐图像中小目标的精确检测，满足水下实时检测需求。"
keywords:
  - "detection"
score: 56.6
sources:
  - name: "OpenAlex"
    url: "https://openalex.org/W7255429096"
  - name: "DOI"
    url: "https://doi.org/10.1049/rsn2.70296"
previewImage: "/daily/2027-01-02/assets/openalex--W7255429096/preview.svg"
---

## 核心内容

本文针对前视声呐图像中强混响、斑点噪声、小目标信杂比低及边缘模糊等问题，提出轻量化检测框架DAN-YOLOv8。以YOLOv8m为基线，通过嵌入DeCBAM注意力模块、优化特征融合与检测头等三项改进，实现对声呐图像中小目标的精确检测，满足水下实时检测需求。

## 关键技术与数据

以YOLOv8m为基线网络，在骨干浅层嵌入DeCBAM注意力模块以联合建模通道与空间特征；引入去噪增强自适应机制抑制混响与斑点噪声；采用轻量化结构降低模型参数量；使用前视声呐图像数据集进行训练与测试，并与基线模型对比检测精度与推理速度。

## 结果与结论

实验表明DAN-YOLOv8在强混响与低信杂比条件下对小目标的检测精度优于基线YOLOv8m，同时保持轻量化特性与实时推理能力；创新点在于针对声呐成像特性设计的去噪增强注意力机制，有效提升了小目标检测的鲁棒性与边缘定位精度。

## 来源链接

- OpenAlex：https://openalex.org/W7255429096
- DOI：https://doi.org/10.1049/rsn2.70296