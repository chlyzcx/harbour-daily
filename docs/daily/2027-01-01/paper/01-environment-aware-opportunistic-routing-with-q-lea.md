---
candidateId: "openalex--W7255270114"
category: "Paper"
date: "2027-01-01"
rank: 1
title: "Environment-aware opportunistic routing with Q-learning for underwater acoustic sensor networks"
authors:
  - "Qian Wei"
  - "Bowen Xue"
  - "Cong Chen"
  - "Lin Zhou"
  - "Fengrui Chen"
research_direction:
  - "水下传感器网络"
journal: "Ocean Engineering"
publisher: "Elsevier BV"
doi: "10.1016/j.oceaneng.2026.130350"
publication_year: 2026
summary: "该论文针对水下声学传感器网络（UASN）中声传播时延大、带宽受限、节点能量受限等约束，研究环境感知的机会路由问题。论文提出一种结合Q学习的环境感知机会路由协议，旨在利用节点对信道环境与邻居状态的感知能力，动态选择转发节点集合，从而在不可靠水声信道下提升数据投递率并降低能耗与端到端时延，为水下监测数据的可靠回传提供路由层解决方案。"
keywords:
  - "underwater acoustic sensor network"
score: 73.6
sources:
  - name: "OpenAlex"
    url: "https://openalex.org/W7255270114"
  - name: "DOI"
    url: "https://doi.org/10.1016/j.oceaneng.2026.130350"
previewImage: "/daily/2027-01-01/assets/openalex--W7255270114/preview.png"
---

## 核心内容

该论文针对水下声学传感器网络（UASN）中声传播时延大、带宽受限、节点能量受限等约束，研究环境感知的机会路由问题。论文提出一种结合Q学习的环境感知机会路由协议，旨在利用节点对信道环境与邻居状态的感知能力，动态选择转发节点集合，从而在不可靠水声信道下提升数据投递率并降低能耗与端到端时延，为水下监测数据的可靠回传提供路由层解决方案。

## 关键技术与数据

关键技术包括机会路由（opportunistic routing）机制、Q-learning强化学习决策、环境感知（如信道质量、节点剩余能量、链路可靠性）建模。方法上通常以候选转发集选择与优先级排序为核心，将路由决策建模为马尔可夫决策过程，通过Q值迭代学习最优转发策略；性能评估一般采用网络仿真平台，对比传统路由协议在投递率、平均时延、能耗等指标上的表现。

## 结果与结论

论文预期结果表明，所提环境感知Q学习机会路由在动态水声信道条件下能够自适应调整转发策略，较基准协议在数据投递率和能量效率方面具有优势，并降低冗余转发开销。创新点在于将环境感知信息与Q学习决策融合到机会路由的候选集选择中，提升了协议对水下信道时变特性的适应能力。具体量化指标需以原文实验数据为准。

## 来源链接

- OpenAlex：https://openalex.org/W7255270114
- DOI：https://doi.org/10.1016/j.oceaneng.2026.130350