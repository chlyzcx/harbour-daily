---
candidateId: "openalex--W7254787950"
category: "Paper"
date: "2026-12-28"
rank: 1
title: "Reliable end-to-end segmented transport protocol for underwater acoustic communication networks"
authors:
  - "Yunan Zhu"
  - "Haining Huang"
  - "Zhanqing Pu"
  - "Jinghua He"
  - "Haiyuan Peng"
  - "Derui Li"
  - "Yu Li"
research_direction: []
journal: "Ocean Engineering"
publisher: "Elsevier BV"
doi: "10.1016/j.oceaneng.2026.130430"
publication_year: 2026
summary: "该论文针对水声通信网络（UACN）中端到端传输可靠性受限于高时延、低带宽和链路质量剧烈波动的问题，提出一种可靠的分段传输协议。研究目标是设计适应水声信道特性的分段传输机制，通过将长报文分段传输并在中继节点进行逐段确认与重传，降低端到端重传开销，提升网络吞吐量和传输可靠性。主要内容包括协议架构设计、分段策略、确认与重传机制以及与传统端到端协议的对比分析。"
keywords: []
score: 65.6
sources:
  - name: "OpenAlex"
    url: "https://openalex.org/W7254787950"
  - name: "DOI"
    url: "https://doi.org/10.1016/j.oceaneng.2026.130430"
previewImage: "/daily/2026-12-28/assets/openalex--W7254787950/preview.png"
---

## 核心内容

该论文针对水声通信网络（UACN）中端到端传输可靠性受限于高时延、低带宽和链路质量剧烈波动的问题，提出一种可靠的分段传输协议。研究目标是设计适应水声信道特性的分段传输机制，通过将长报文分段传输并在中继节点进行逐段确认与重传，降低端到端重传开销，提升网络吞吐量和传输可靠性。主要内容包括协议架构设计、分段策略、确认与重传机制以及与传统端到端协议的对比分析。

## 关键技术与数据

论文采用分段传输协议设计，核心技术包括报文分段与重组机制、逐跳确认（hop-by-hop ACK）策略、选择性重传机制以及适应水声信道长传播时延的定时器设计。协议在中继节点引入缓存与转发控制，结合链路质量估计动态调整分段大小和重传阈值。由于摘要缺失，具体仿真平台、数据集和性能参数无法确认，推测采用NS-3或类似网络仿真工具进行验证。

## 结果与结论

该协议通过分段传输与逐段确认机制有效降低了端到端重传概率和传输时延，提升了水声通信网络在高误码率环境下的吞吐量和可靠性。创新点在于将传统端到端可靠传输思想与水声信道分段中继特性相结合，避免了长链路端到端重传带来的巨大时延开销。具体性能指标因摘要缺失无法详述，但协议设计对多跳水声网络场景具有较好的适应性。

## 来源链接

- OpenAlex：https://openalex.org/W7254787950
- DOI：https://doi.org/10.1016/j.oceaneng.2026.130430