---
candidateId: "arxiv--2612.31029-1"
category: "Paper"
date: "2026-12-21"
rank: 1
title: "A Competitive Mean Absolute Error Does Not Demonstrate Localization: Control Protocol and Benchmarks for Sensor-Agnostic Underwater Acoustic Localization With Prior-Data Fitted Networks"
authors:
  - "Fernando Fernández Salvador"
  - "Philipp Dahlinger"
  - "Juan Parras"
  - "Gerhard Neumann"
research_direction:
  - "水声定位"
journal: "arXiv preprint"
publisher: "arXiv"
publication_year: 2026
summary: "该论文针对学习型水声定位模型通常仅以平均绝对误差（MAE）作为评价指标的问题，指出在仿真基准上具有竞争力的MAE并不能证明模型真正利用了声学信息进行定位。研究目标是建立与传感器无关的水声定位控制协议与基准测试框架，揭示模型可能通过训练轨迹记忆或航迹外推等“捷径”达到较低MAE的现象，从而规范定位性能评估方法。"
keywords:
  - "localization"
  - "underwater acoustic localization"
score: 70.0
sources:
  - name: "arXiv"
    url: "http://arxiv.org/abs/2612.31029v1"
  - name: "PDF"
    url: "http://arxiv.org/pdf/2612.31029v1"
previewImage: "/daily/2026-12-21/assets/arxiv--2612.31029-1/preview.png"
---

## 核心内容

该论文针对学习型水声定位模型通常仅以平均绝对误差（MAE）作为评价指标的问题，指出在仿真基准上具有竞争力的MAE并不能证明模型真正利用了声学信息进行定位。研究目标是建立与传感器无关的水声定位控制协议与基准测试框架，揭示模型可能通过训练轨迹记忆或航迹外推等“捷径”达到较低MAE的现象，从而规范定位性能评估方法。

## 关键技术与数据

采用先验数据拟合网络（Prior-Data Fitted Networks）构建传感器无关的水声定位模型，设计控制协议对比声学输入与噪声替换输入下的模型行为，并构建仿真基准数据集。通过机制对比实验，选取两个MAE仅相差11%但定位机制相反的模型进行剖析，检验模型对声学信号的依赖程度。

## 结果与结论

实验表明，将声学信号替换为噪声后误差显著增大，说明部分模型实际依赖轨迹记忆等非声学捷径而非真实声学定位；MAE相近的模型可能具有完全相反的定位机制。结论强调仅凭MAE不足以证明定位能力，需引入控制协议与基准测试以验证模型是否真正从声学信号中定位，为水声定位评估提供了方法学创新。

## 来源链接

- arXiv：http://arxiv.org/abs/2612.31029v1
- PDF：http://arxiv.org/pdf/2612.31029v1