---
candidateId: "openalex--W7248774648"
category: "Paper"
date: "2026-12-10"
rank: 9
title: "Zero-Shot Fault-Tolerant Trajectory Tracking and Station-Keeping of 6-DOF AUVs Under Severe Hydrodynamic Disturbances via Recurrent Deep Reinforcement Learning"
authors:
  - "Mahmut Mol"
  - "Ahmet Karaarslan"
research_direction: []
journal: "Journal of Marine Science and Engineering"
publisher: "Multidisciplinary Digital Publishing Institute"
doi: "10.3390/jmse14242381"
publication_year: 2026
summary: "该论文针对自主水下航行器（AUV）在动态流体环境中面临非线性水动力阻力、Fossen-Munk力矩及执行器退化等挑战，提出一种基于循环深度强化学习的零样本容错轨迹跟踪与定点保持方法，实现六自由度AUV在严重水动力扰动下的鲁棒控制，无需显式故障检测观测器即可适应突发非对称推力损失。"
keywords:
  - "detection"
  - "tracking"
score: 56.6
sources:
  - name: "OpenAlex"
    url: "https://openalex.org/W7248774648"
  - name: "DOI"
    url: "https://doi.org/10.3390/jmse14242381"
previewImage: "/daily/2026-12-10/assets/openalex--W7248774648/preview.png"
---

## 核心内容

该论文针对自主水下航行器（AUV）在动态流体环境中面临非线性水动力阻力、Fossen-Munk力矩及执行器退化等挑战，提出一种基于循环深度强化学习的零样本容错轨迹跟踪与定点保持方法，实现六自由度AUV在严重水动力扰动下的鲁棒控制，无需显式故障检测观测器即可适应突发非对称推力损失。

## 关键技术与数据

研究采用无中间件、分层式循环近端策略优化（Recurrent PPO）架构，结合循环神经网络处理时序观测信息，实现零样本容错控制。方法针对六自由度AUV动力学模型（含非线性水动力阻力与Fossen-Munk力矩）进行训练，考虑执行器非对称推力损失场景，具体仿真环境与训练数据见原文。

## 结果与结论

所提分层循环PPO架构在严重水动力扰动与突发非对称推力损失下实现了零样本容错轨迹跟踪与定点保持，无需显式故障检测即可适应执行器退化，性能优于传统控制架构。创新点在于将循环深度强化学习与分层控制相结合，实现无中间件的容错控制，为AUV在复杂流体环境中的鲁棒导航提供了新方案。

## 来源链接

- OpenAlex：https://openalex.org/W7248774648
- DOI：https://doi.org/10.3390/jmse14242381