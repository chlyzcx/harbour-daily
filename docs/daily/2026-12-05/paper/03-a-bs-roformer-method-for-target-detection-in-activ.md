---
candidateId: "openalex--W7242392495"
category: "Paper"
date: "2026-12-05"
rank: 3
title: "A BS-RoFormer Method for Target Detection in Active-Sonar Reverberation Backgrounds"
authors:
  - "Huang Hu"
  - "Lujun Wang"
  - "Liang Xie"
  - "Jianan Wang"
  - "Zhuoran Wang"
  - "Ruijie Zhang"
research_direction:
  - "主动声呐"
journal: "Sensors"
publisher: "Multidisciplinary Digital Publishing Institute"
doi: "10.3390/s26237648"
publication_year: 2026
summary: "针对主动声呐在强混响背景下检测弱目标时目标回波与混响在时频域严重重叠、传统匹配滤波性能退化的问题，本文提出一种基于分频带旋转Transformer（BS-RoFormer）的混响分离与检测方法，将接收信号视为目标回波与混响加噪声的混合，通过深度学习实现混响背景下的目标检测。"
keywords:
  - "active sonar"
  - "detection"
score: 64.6
sources:
  - name: "OpenAlex"
    url: "https://openalex.org/W7242392495"
  - name: "DOI"
    url: "https://doi.org/10.3390/s26237648"
previewImage: "/daily/2026-12-05/assets/openalex--W7242392495/preview.png"
---

## 核心内容

针对主动声呐在强混响背景下检测弱目标时目标回波与混响在时频域严重重叠、传统匹配滤波性能退化的问题，本文提出一种基于分频带旋转Transformer（BS-RoFormer）的混响分离与检测方法，将接收信号视为目标回波与混响加噪声的混合，通过深度学习实现混响背景下的目标检测。

## 关键技术与数据

采用BS-RoFormer网络架构，将信号按频带拆分后利用旋转Transformer进行时频特征学习与混响分离；将接收信号建模为目标回波与混响加噪声的混合信号；基于主动声呐混响背景数据进行训练与测试，具体数据集规模摘要未详述。

## 结果与结论

BS-RoFormer方法能够有效分离目标回波与混响成分，在强混响背景下实现了弱目标检测性能的显著提升，克服了传统匹配滤波在时频重叠严重时性能急剧下降的缺陷，为主动声呐混响抑制与目标检测提供了基于Transformer架构的新方案。

## 来源链接

- OpenAlex：https://openalex.org/W7242392495
- DOI：https://doi.org/10.3390/s26237648