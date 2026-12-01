---
candidateId: "arxiv--2611.39440-1"
category: "Paper"
date: "2026-12-01"
rank: 1
title: "Multi-Spectrogram Test-Time Adaptation for Open-Set Underwater Acoustic Target Recognition on Recording-Ordered Streams"
authors:
  - "Jinhang Hu"
  - "Mubai Ding"
  - "Longyu Jiang"
research_direction:
  - "信号识别"
journal: "arXiv preprint"
publisher: "arXiv"
publication_year: 2026
summary: "该论文针对实际部署中水声目标识别（UATR）模型面临的训练与测试声学条件失配问题（水听器频响、传播信道、环境噪声变化），研究开放集连续测试时自适应（TTA）场景。模型需在无标签音频流上自适应，同时识别已知船型并拒识未知船型与背景噪声。论文面向按录制顺序到达的流式数据，提出多谱图测试时自适应方法，以解决批次内样本相关性强、分布漂移下的稳定适应问题。"
keywords:
  - "classification"
  - "equalization"
  - "underwater acoustic target recognition"
score: 70.0
sources:
  - name: "arXiv"
    url: "http://arxiv.org/abs/2611.39440v1"
  - name: "PDF"
    url: "http://arxiv.org/pdf/2611.39440v1"
previewImage: "/daily/2026-12-01/assets/arxiv--2611.39440-1/preview.png"
---

## 核心内容

该论文针对实际部署中水声目标识别（UATR）模型面临的训练与测试声学条件失配问题（水听器频响、传播信道、环境噪声变化），研究开放集连续测试时自适应（TTA）场景。模型需在无标签音频流上自适应，同时识别已知船型并拒识未知船型与背景噪声。论文面向按录制顺序到达的流式数据，提出多谱图测试时自适应方法，以解决批次内样本相关性强、分布漂移下的稳定适应问题。

## 关键技术与数据

采用多谱图（Multi-Spectrogram）特征表征与测试时自适应框架，针对连续5秒片段组成的批次流进行无监督在线更新；结合开放集识别机制区分已知/未知类别与噪声，并应对录制顺序流中样本非独立同分布带来的适应偏差。实验基于水声船型录音数据流，以16个连续5秒片段为批次单元开展评估。

## 结果与结论

该方法在开放集连续TTA设定下提升了已知船型识别精度与未知类拒识能力，缓解了录制顺序流导致的适应不稳定问题。创新点在于将多谱图特征与流式测试时自适应相结合，面向真实部署中的域偏移与开放集场景，为UATR模型的在线鲁棒适应提供了可行方案。

## 来源链接

- arXiv：http://arxiv.org/abs/2611.39440v1
- PDF：http://arxiv.org/pdf/2611.39440v1