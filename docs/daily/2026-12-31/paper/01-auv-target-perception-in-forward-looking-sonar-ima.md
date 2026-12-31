---
candidateId: "openalex--W7225899943"
category: "Paper"
date: "2026-12-31"
rank: 1
title: "AUV target perception in forward-looking sonar images: Low-pixel dataset and multiframe segmentation network"
authors:
  - "Jingfeng Yu"
  - "Chen Liang"
  - "Kailai Sun"
  - "Jiugen Lin"
  - "Zhongju Sun"
  - "Ruiming Wang"
  - "Qianchuan Zhao"
research_direction:
  - "水声成像"
journal: "Journal of Intelligent and Connected Vehicles"
publisher: "Tsinghua University Press"
doi: "10.26599/jicv.2026.9210108"
publication_year: 2026
summary: "该论文研究固定前视声呐（FLS）观测下运动自主水下航行器（AUV）的低像素分割问题，将其建模为低像素与噪声干扰条件下的像素级分割任务。作者发布了水下声呐运动目标（USMT）数据集，包含在受控湖泊环境中用固定FLS观测单一AUV采集的21个时间有序序列和7136帧标注FLS图像，旨在利用多帧信息提升低像素目标感知能力。"
keywords:
  - "forward-looking sonar"
score: 64.6
sources:
  - name: "OpenAlex"
    url: "https://openalex.org/W7225899943"
  - name: "DOI"
    url: "https://doi.org/10.26599/jicv.2026.9210108"
previewImage: "/daily/2026-12-31/assets/openalex--W7225899943/preview.png"
---

## 核心内容

该论文研究固定前视声呐（FLS）观测下运动自主水下航行器（AUV）的低像素分割问题，将其建模为低像素与噪声干扰条件下的像素级分割任务。作者发布了水下声呐运动目标（USMT）数据集，包含在受控湖泊环境中用固定FLS观测单一AUV采集的21个时间有序序列和7136帧标注FLS图像，旨在利用多帧信息提升低像素目标感知能力。

## 关键技术与数据

核心为多帧分割网络，利用时序帧间运动信息增强低像素目标特征表达；数据集USMT含21个时序序列、7136帧标注前视声呐图像，采集自受控湖泊环境，目标为单一运动AUV，图像目标像素占比低且伴随声呐噪声干扰。

## 结果与结论

论文构建了面向低像素运动AUV的前视声呐分割基准数据集USMT，并提出多帧分割网络以克服低像素与噪声干扰；创新点在于将AUV目标感知形式化为低像素时序分割问题并公开数据集，为水下声呐小目标感知研究提供数据与方法支撑。

## 来源链接

- OpenAlex：https://openalex.org/W7225899943
- DOI：https://doi.org/10.26599/jicv.2026.9210108