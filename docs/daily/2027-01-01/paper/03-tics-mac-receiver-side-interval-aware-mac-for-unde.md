---
candidateId: "openalex--W7255259024"
category: "Paper"
date: "2027-01-01"
rank: 3
title: "TICS-MAC: Receiver-Side Interval-Aware MAC for Underwater Acoustic Sensor Networks"
authors:
  - "Zhenzhou Hu"
  - "Jiutian Luo"
research_direction:
  - "水下传感器网络"
journal: "IJARCCE"
doi: "10.17148/ijarcce.2026.1512212"
publication_year: 2026
summary: "该论文针对水下声学传感器网络（UASN）中因声传播时延差异导致不同时刻发送的数据包在共享接收端重叠、信道接入难以协调的问题，提出一种接收端区间感知的MAC协议TICS-MAC（Time-Interval Competition State-driven MAC）。目标是依据接收端竞争状态选择传输机会，减少碰撞、提高信道利用率与网络吞吐量，改善多源并发场景下的接入协调性能。"
keywords:
  - "underwater acoustic sensor network"
score: 64.6
sources:
  - name: "OpenAlex"
    url: "https://openalex.org/W7255259024"
  - name: "DOI"
    url: "https://doi.org/10.17148/ijarcce.2026.1512212"
previewImage: "/daily/2027-01-01/assets/openalex--W7255259024/preview.png"
---

## 核心内容

该论文针对水下声学传感器网络（UASN）中因声传播时延差异导致不同时刻发送的数据包在共享接收端重叠、信道接入难以协调的问题，提出一种接收端区间感知的MAC协议TICS-MAC（Time-Interval Competition State-driven MAC）。目标是依据接收端竞争状态选择传输机会，减少碰撞、提高信道利用率与网络吞吐量，改善多源并发场景下的接入协调性能。

## 关键技术与数据

核心技术为接收端竞争驱动的时隙/传输偏移映射机制，将候选传输偏移与接收端时间区间状态关联，通过时间区间竞争状态选择传输机会；方法涉及传播时延补偿、接收端冲突避免与调度协调。评估通常基于水下网络仿真，考察吞吐量、碰撞率、时延、能耗及信道利用率等指标，并与典型水下MAC协议进行对比。

## 结果与结论

结果表明TICS-MAC通过接收端区间感知的传输机会选择，可有效缓解因传播时延差异引起的包重叠问题，降低碰撞概率并提升网络吞吐量与信道利用率，同时保持较低的能耗与时延开销。创新点在于将MAC接入决策从发送端竞争转向接收端时间区间竞争状态驱动，更契合水声信道长时延、时空不确定的特性。

## 来源链接

- OpenAlex：https://openalex.org/W7255259024
- DOI：https://doi.org/10.17148/ijarcce.2026.1512212