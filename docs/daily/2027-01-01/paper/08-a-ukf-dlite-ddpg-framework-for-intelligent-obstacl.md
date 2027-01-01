---
candidateId: "openalex--W7255243043"
category: "Paper"
date: "2027-01-01"
rank: 8
title: "A UKF-DLite-DDPG Framework for Intelligent Obstacle Avoidance of Autonomous Underwater Vehicles"
authors:
  - "Mei Hong"
  - "Jinjie Li"
  - "Yang Wang"
  - "Yongchui Zhang"
  - "Hanlin Li"
  - "Longxia Qian"
  - "Hengqian Yan"
  - "Jun Hu"
research_direction: []
journal: "Drones"
publisher: "Multidisciplinary Digital Publishing Institute"
doi: "10.3390/drones0004743284"
publication_year: 2026
summary: "该论文针对自主水下航行器（AUV）在复杂不确定海洋环境中安全避障的需求，解决传感器测量误差累积、传统方法路径平滑性不足难以满足AUV运动约束、以及深度强化学习奖励稀疏导致训练困难等问题，提出UKF-DLite-DDPG框架。目标是通过状态估计、路径规划与深度强化学习结合，实现AUV智能避障与平滑可行路径生成。"
keywords: []
score: 56.6
sources:
  - name: "OpenAlex"
    url: "https://openalex.org/W7255243043"
  - name: "DOI"
    url: "https://doi.org/10.3390/drones0004743284"
previewImage: "/daily/2027-01-01/assets/openalex--W7255243043/preview.png"
---

## 核心内容

该论文针对自主水下航行器（AUV）在复杂不确定海洋环境中安全避障的需求，解决传感器测量误差累积、传统方法路径平滑性不足难以满足AUV运动约束、以及深度强化学习奖励稀疏导致训练困难等问题，提出UKF-DLite-DDPG框架。目标是通过状态估计、路径规划与深度强化学习结合，实现AUV智能避障与平滑可行路径生成。

## 关键技术与数据

关键技术包括无迹卡尔曼滤波（UKF）用于导航状态估计与误差抑制、D*Lite算法用于路径规划与平滑处理、深度确定性策略梯度（DDPG）用于避障策略学习；框架将UKF估计、D*Lite路径引导与DDPG决策相结合以缓解稀疏奖励问题。评估通常在AUV运动仿真环境中进行，考察避障成功率、路径平滑度、跟踪误差与训练收敛性等指标。

## 结果与结论

结果表明UKF-DLite-DDPG框架能够抑制传感器误差累积、生成满足AUV运动约束的平滑路径，并通过D*Lite引导改善DDPG的稀疏奖励训练问题，提高避障成功率与路径质量。创新点在于将UKF状态估计、D*Lite规划与DDPG学习有机融合，形成面向AUV智能避障的集成框架，兼顾估计精度、路径可行性与学习效率。

## 来源链接

- OpenAlex：https://openalex.org/W7255243043
- DOI：https://doi.org/10.3390/drones0004743284