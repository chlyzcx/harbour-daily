---
candidateId: "openalex--W7242510016"
category: "Paper"
date: "2026-12-05"
rank: 8
title: "Diagnosing a Persistent Class-Pair Confusion in Side-Scan Sonar Image Classification"
authors:
  - "Zhang Biqi"
  - "Bo Liu"
research_direction: []
journal: "Research Square"
doi: "10.21203/rs.3.rs-11152287/v1"
publication_year: 2026
summary: "针对侧扫声呐图像分类中总体性能良好却掩盖特定类别间反复混淆的问题，本文聚焦中国近海SSS-AI基准数据集上水下残留土丘（URM）与海底表面（SS）之间的分类混淆现象，通过多模型一致性分析与特征空间诊断，揭示该持续存在的类对混淆问题。"
keywords:
  - "classification"
  - "localization"
score: 56.6
sources:
  - name: "OpenAlex"
    url: "https://openalex.org/W7242510016"
  - name: "DOI"
    url: "https://doi.org/10.21203/rs.3.rs-11152287/v1"
previewImage: "/daily/2026-12-05/assets/openalex--W7242510016/preview.svg"
---

## 核心内容

针对侧扫声呐图像分类中总体性能良好却掩盖特定类别间反复混淆的问题，本文聚焦中国近海SSS-AI基准数据集上水下残留土丘（URM）与海底表面（SS）之间的分类混淆现象，通过多模型一致性分析与特征空间诊断，揭示该持续存在的类对混淆问题。

## 关键技术与数据

基于中国近海SSS-AI基准数据集，训练三个独立ResNet18模型进行侧扫声呐图像分类；采用特征邻域分析与质心距离分析诊断URM-SS混淆原因；统计54张URM测试图像在各次运行中的误分类情况。

## 结果与结论

URM-SS是最大的双向混淆类对，54张URM测试图像中有10张在所有运行中均被误分为SS；特征邻域与质心距离分析表明该混淆源于两类特征空间分布重叠，属于系统性偏差而非随机误差，提示聚合性能指标可能掩盖特定类对的持续性误判，需针对性改进。

## 来源链接

- OpenAlex：https://openalex.org/W7242510016
- DOI：https://doi.org/10.21203/rs.3.rs-11152287/v1