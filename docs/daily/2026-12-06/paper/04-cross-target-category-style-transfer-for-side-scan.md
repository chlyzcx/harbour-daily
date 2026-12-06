---
candidateId: "openalex--W7242592027"
category: "Paper"
date: "2026-12-06"
rank: 4
title: "Cross-Target-Category Style Transfer for Side-Scan Sonar Image Augmentation Based on PCM-CycleGAN"
authors:
  - "Chengyang Peng"
  - "Shaohua Jin"
  - "Gang Bian"
  - "Yang Cui"
  - "Meina Wang"
research_direction: []
journal: "Journal of Marine Science and Engineering"
publisher: "Multidisciplinary Digital Publishing Institute"
doi: "10.3390/jmse14232334"
publication_year: 2026
summary: "针对侧扫声呐（SSS）目标样本获取成本高、目标尺度变化大，以及仿真域与真实域类别不完全对应导致样本域迁移困难的问题，论文提出基于PCM-CycleGAN的SSS目标图像增强方法，实现跨目标类别的风格迁移，以扩充训练样本、提升目标检测/识别数据支撑能力。"
keywords:
  - "detection"
score: 56.6
sources:
  - name: "OpenAlex"
    url: "https://openalex.org/W7242592027"
  - name: "DOI"
    url: "https://doi.org/10.3390/jmse14232334"
previewImage: "/daily/2026-12-06/assets/openalex--W7242592027/preview.png"
---

## 核心内容

针对侧扫声呐（SSS）目标样本获取成本高、目标尺度变化大，以及仿真域与真实域类别不完全对应导致样本域迁移困难的问题，论文提出基于PCM-CycleGAN的SSS目标图像增强方法，实现跨目标类别的风格迁移，以扩充训练样本、提升目标检测/识别数据支撑能力。

## 关键技术与数据

基于CycleGAN框架引入PCM改进，构建可调Patch尺度判别器以适配不同尺度水下目标的纹理细节与结构特征，实现跨目标类别风格迁移与域适配。数据为侧扫声呐目标图像（仿真与真实域），以生成图像质量、域迁移效果及下游任务性能为评价指标。

## 结果与结论

方法在目标尺度变化与类别不完全对应条件下实现了有效的SSS图像增强与风格迁移，缓解了样本稀缺与域差异问题，生成样本可提升下游任务表现。结论表明PCM-CycleGAN为SSS目标样本扩充提供了可行途径，创新在于可调Patch尺度判别器与跨类别风格迁移设计。

## 来源链接

- OpenAlex：https://openalex.org/W7242592027
- DOI：https://doi.org/10.3390/jmse14232334