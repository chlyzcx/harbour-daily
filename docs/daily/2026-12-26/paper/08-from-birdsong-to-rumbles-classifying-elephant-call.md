---
candidateId: "openalex--W7160185759"
category: "Paper"
date: "2026-12-26"
rank: 8
title: "From birdsong to rumbles: classifying elephant calls with out-of-species embeddings"
authors:
  - "Christiaan M. Geldenhuys"
  - "Thomas R. Niesler"
research_direction: []
journal: "Bioacoustics"
publisher: "Taylor & Francis"
doi: "10.1080/09524622.2026.2763512"
publication_year: 2026
summary: "该论文针对生物声学标注数据稀缺、监督学习易过拟合且域偏移下泛化差的问题，研究利用预训练声学嵌入对大象叫声进行分类，无需微调嵌入模型。论文目标是验证跨物种（out-of-species）预训练嵌入在象声分类中的有效性，并与端到端监督神经网络进行比较。研究背景在于标注生物声学数据获取成本高、数量有限。"
keywords:
  - "classification"
  - "neural network"
score: 49.5
sources:
  - name: "OpenAlex"
    url: "https://openalex.org/W7160185759"
  - name: "DOI"
    url: "https://doi.org/10.1080/09524622.2026.2763512"
previewImage: "/daily/2026-12-26/assets/openalex--W7160185759/preview.png"
---

## 核心内容

该论文针对生物声学标注数据稀缺、监督学习易过拟合且域偏移下泛化差的问题，研究利用预训练声学嵌入对大象叫声进行分类，无需微调嵌入模型。论文目标是验证跨物种（out-of-species）预训练嵌入在象声分类中的有效性，并与端到端监督神经网络进行比较。研究背景在于标注生物声学数据获取成本高、数量有限。

## 关键技术与数据

评估了来自通用音频、语音和生物声学领域的多种预训练声学嵌入模型，均属于域外（未使用生物声学数据）或跨物种设置，在不微调嵌入模型的条件下用于大象叫声分类。分类性能与端到端监督神经网络进行对比。摘要未给出具体模型名称、大象叫声数据集规模或分类类别数。

## 结果与结论

实验表明，预训练声学嵌入在不微调的情况下对大象叫声的分类性能接近端到端监督神经网络，创新点在于证明跨物种/域外声学嵌入可用于标注稀缺的生物声学分类任务，降低对大量标注数据和模型微调的依赖。摘要未提供具体准确率数值，结论强调该方法在数据稀缺与域偏移场景下的实用价值。

## 来源链接

- OpenAlex：https://openalex.org/W7160185759
- DOI：https://doi.org/10.1080/09524622.2026.2763512