

![](img/05f64174de24f24a990b134b347a6569_233_0.png)

![](img/05f64174de24f24a990b134b347a6569_233_1.png)

图 9.15 活跃站点数量对 BUMA 和 802.11b DCF 丢包率的影响：(a) 自组网络和 (b) 基础设施网络。

wireless devices, including laptops and APs. These buffer units can easily be created (for storing packets) and destroyed (after successful transmissions) at runtime. Therefore, no additional hardware is required to implement the BUMA protocol.

With faster CPUs and RAM, the packetization delay at the stations will be minimal compared to the packet transmission time. The frame format of BUMA is designed in such a way that processing time for combining and decomposing frames is insignificant. The mechanisms for empty slot detection, slot synchronization, packet transmission, and packet reception can be implemented by firmware, as is used in 802.11 [37]. When the destination station receives the BUMA frame, it decomposes the combined frame into normal frames, and acknowledges the last frame only. The destination station can easily identify boundaries of the combined frames using preambles and CRC.

In heavy traffic, BUMA performs better since the buffer unit can be filled up quickly with data from the upper protocol layers (e.g., IP datagram can be encapsulated up to the maximum length of the buffer unit), and hence carries larger payload with respect to protocol overheads. In light traffic BUMA performs as well as DCF by adapting buffer unit length to just one frame.

## 进一步阅读

有关本章讨论主题的更多详细信息，我们推荐以下书籍和参考文献。[] 中的项目指本书末尾的参考文献列表。

### 书籍

- [171] 第 6 章——计算机网络：自顶向下方法，作者 Kurose 和 Ross
- [275] 无线网络，作者 Nicopolitidis, Obaidat, Papadimitriou, 和 Pomportisis

### 书籍章节

- [253–255]

### 研究论文

- [276–279]

## 摘要

本章通过在 MAC 层引入临时缓冲单元（用于累积多个数据包以进行传输），扩展了原始 802.11 功能，该缓冲单元不仅消除了退避过程中的带宽浪费，还显著改善了平均分组延迟、吞吐量、丢包率和 MDT 公平性。

在 BUMA 中，合并的数据包格式设计使得合并和分解帧的处理时间变得微不足道。缓冲单元的最佳长度被发现为 4,534 字节，相当于三个标准无线以太网数据包（每个 1,500 字节）加上首部和尾部的组合。本文对 BUMA 中协议开销对单用户吞吐量的影响进行了分析。BUMA 的平均分组延迟和吞吐量显著优于 DCF。

通过大量仿真实验进行了 BUMA 和 DCF 的性能比较。仿真结果表明，在中度到高负载流量的自组网络和基础设施网络中，BUMA 的吞吐量比 DCF 高出多达 45%，平均分组延迟低多达 96%，丢包率低多达 28.5%，MDT 公平性高出多达 50%。

BUMA 可用于改进所有 802.11 变体（包括 802.11a/b/g）的性能，并且是提供时延界定服务（如无线多媒体网络）的良好候选方案。此外，BUMA 简单且不改变 PHY 层的操作。因此，该协议可以轻松在 802.11 中实现，无需更改任何现有硬件。

已讨论了 BUMA 的实现方面。无线设备中的 RAM 可用于在站点上实现链路层缓冲单元，而无需产生任何额外的硬件成本。快速的现代处理器和 RAM 使站点的分组延迟变得微不足道。接下来，在第 10 章中，将研究 AP 配置和放置对 WLAN 性能的影响。

## 关键术语

| 确认 (ACK) | 隐藏站点 |
| :--- | :--- |
| 按需距离矢量自组网 (AODV) | IEEE 802.11 |
| 退避窗口大小 | MAC 协议数据单元 (MPDU) |
| 缓冲单元 | MAC 分段数据单元 (MSDU) |
| 缓冲单元多路访问 (BUMA) 协议 | 吞吐量平均偏差 (MDT) |
| 载波侦听多路访问 (CSMA) | 介质访问控制 (MAC) 协议 |
| 清除发送 (CTS) | 网络拓扑 |
| 串联 | 分组延迟 |
| 循环冗余校验 (CRC) | 分组丢弃率 |
| 数据报 | 分组生成 |
| | 捎带 |
| | 有效载荷 |

- DCF 帧间间隔 (DIFS)
- 分布式协调功能 (DCF)
- 以太网 LAN
- 暴露站点
- 公平性网络流量
- 帧
- 泊松过程
- 发送请求 (RTS)
- 短帧间间隔 (SIFS)
- 传输开销
- 吞吐量
- 无线局域网 (WLAN)

## 复习问题

- 1. 传统的 802.11 网络存在各种局限性。列出并讨论 802.11 网络的三个主要局限性。
- 2. 描述 BUMA 协议的操作原理。
- 3. 比较和对比 802.11 和 BUMA 协议的帧结构。
- 4. 讨论 BUMA 协议的潜在局限性。
- 5. 比较和对比 802.11 和 BUMA 协议的传输开销。
- 6. 解释如何通过修改 MAC 协议来改进 802.11 的性能。

## 小型项目

以下小型项目旨在通过文献综述和实证研究，对本章涵盖的主题提供更深入的理解。

- 1. 对无线 MAC 协议进行深入文献综述，以扩展“改进 802.11 的先前工作”部分所呈现的工作。
- 2. **缓冲单元长度优化：** 通过进行以下仿真实验，扩展“缓冲单元长度优化”部分所呈现的工作。在所有实验中，考虑基础设施网络、泊松数据包到达、UDP 流量和均匀负载。

| 实验 | 站点数量 | 数据包长度 (字节) |
| :--- | :--- | :--- |
| 1 | 10 | 500, 1,000, 1,500, 2,000, 2,500, 3,000 |
| 2 | 20 | 500, 1,000, 1,500, 2,000, 2,500, 3,000 |
| 3 | 50 | 500, 1,000, 1,500, 2,000, 2,500, 3,000 |
| 4 | 100 | 500, 1,000, 1,500, 2,000, 2,500, 3,000 |
| 5 | 200 | 500, 1,000, 1,500, 2,000, 2,500, 3,000 |

- 3. 协议开销和吞吐量分析：通过考虑多个用户，扩展“协议开销和吞吐量分析”部分所呈现的工作。
- 4. ns-2 结果验证：使用另一个模拟器（例如，OPNET Modeler）验证“仿真结果和比较”部分所呈现的 ns-2 仿真结果。
- 5. BUMA 实现：使用 Linux/FreeBSD 实现“拟议 BUMA 协议描述”部分所呈现的 BUMA 协议并测试其性能。将测试结果与“仿真结果和比较”部分所呈现的仿真结果进行比较。
- 6. TCP 流量：“仿真结果和比较”部分所呈现的结果基于 UDP 流量。通过考虑传输控制协议 (TCP) 流量，扩展该部分所呈现的工作。
- 7. 分析模型：为 BUMA 协议开发一个分析模型。将分析结果与 ns-2 仿真结果进行比较。

## AP 配置和放置对 WLAN 性能的影响

### 学习成果

阅读并完成本章后，您将能够：

- 描述 WLAN 常用的接入点配置方法
- 配置接入点 (AP) 以建立基础设施 WLAN
- 定位 AP 以优化 WLAN 性能
- 进行传播测量以研究 AP 配置和放置对 WLAN 性能的影响

### 引言

在第 9 章中，概述了通过重新设计无线介质访问控制 (MAC) 协议来提高 WLAN 性能的技术。本书旨在识别和测量影响 WLAN 性能的主要因素。为实现这一目标，需要研究 AP 配置和放置对 802.11 网络性能的影响，以协助此类系统的高效规划和部署。本章考虑一个 802.11g 基础设施网络来研究

