

Rx) 受墙壁和家具对系统性能的影响。本书调查了三居室木结构郊区住宅中 LOS 阻塞对 802.11b 自组网吞吐量的影响。第 7 章“Environment C”部分的分析结果表明，房屋墙壁、家具和柜子造成的 LOS 阻塞对 802.11b 网络吞吐量有显著影响，与办公环境类似。例如，卧室和车库中的吞吐量均明显低于参考吞吐量，在这两个区域，LOS 路径（Tx 与 Rx 之间）受房屋家具、柜子和墙壁严重阻塞。已证明，802.11 自组网不适合为 Environment C 中位于卧室和车库的用户提供无线连接。良好的性能需要精心布置的 AP。图 15.2 以地图形式展示了 WY 大楼一楼办公区块的吞吐量测量结果。总体而言，靠近接入点（AP）处可获得更好的吞吐量。

## Summary of Findings

## 调查结果摘要

Table 15.1 summarizes the empirical results obtained, for the impact of propagation environments on WLAN performance, from studies in this book. The throughput of an 802.11b ad hoc network in the suburban residential house is very similar to the throughput obtained in the obstructed office space and computer laboratory. Clearly, throughputs are significantly lower in non-LOS conditions for all three propagation environments.

表 15.1 总结了本书研究中获得的关于传播环境对 WLAN 性能影响的实证结果。郊区住宅中 802.11b 自组网的吞吐量与受阻办公空间和计算机实验室中获得的吞吐量非常相似。显然，在所有三种传播环境中，非 LOS 条件下的吞吐量均显著降低。

TABLE 15.1 Impact of Propagation Environments on WLAN Performance Examined in This Book (802.11b ad hoc networks)

表 15.1 本书考察的传播环境对 WLAN 性能的影响（802.11b 自组网）

| Tx-Rx 分离距离 (m) | LOS/非 LOS | 受阻办公空间 (Mbps) | 实验室 (Mbps) | 住宅 (Mbps) |
| :--- | :--- | :--- | :--- | :--- |
| 1 | LOS | 4.5 | 4.95 | 4.49 (休息室) |
| 9.5 | LOS | 4.63 | 4.98 | 4.57 (走廊) |
| 9.55 | 非 LOS | — | — | 3.79 (车库) |
| 11 | LOS | 4.64 | 4.96 | 4.57 (走廊) |
| 11.05 | 非 LOS | — | — | 2.42 (卧室) |
| 11.09 | 非 LOS | — | — | 2.94 (卧室) |
| 17.5 | 非 LOS | — | 4.77 | — |
| 35 | LOS | 4.5 | — | — |
| 35.01 | 非 LOS | 0.8 | — | — |
| 35.03 | 非 LOS | 连接丢失 | — | — |

![](img/05f64174de24f24a990b134b347a6569_382_0.png)

FIGURE 15.2 Layout of floor 1 of the Duthie Whyte (WY) building and measurement locations. Measurement results in a throughput map.

图 15.2 Duthie Whyte (WY) 大楼一楼布局及测量位置。吞吐量地图中的测量结果。

## DEPLOYING HIGH-PERFORMANCE WLANS

## 部署高性能 WLAN

Although physical layer (PHY), medium access control (MAC), and upper protocol layers individually play an important role in determining WLAN performance, research has shown that WLANs optimized on a single-layered protocol architecture do not provide high performance, especially for multimedia applications [209, 224, 300, 322]. To overcome network performance problems, CLD approaches (sharing information between two or more protocol layers) have been shown to be very promising and have attracted a lot of attention in recent years. When deploying high-performance WLANs, system designers and planners need to adopt a CLD framework to improve network performance. A CLD framework for estimating as well as improving WLAN performance was developed in this book (Chapter 12). This section presents guidelines for improving WLAN performance using CLD optimization.

虽然物理层（PHY）、介质访问控制（MAC）和上层协议各自在决定 WLAN 性能方面发挥着重要作用，但研究表明，基于单层协议架构优化的 WLAN 无法提供高性能，尤其是针对多媒体应用 [209, 224, 300, 322]。为克服网络性能问题，CLD 方法（在两个或多个协议层之间共享信息）已被证明非常有前景，并在近年来引起了广泛关注。在部署高性能 WLAN 时，系统设计师和规划者需要采用 CLD 框架来提升网络性能。本书（第 12 章）开发了一种用于估计和改进 WLAN 性能的 CLD 框架。本节介绍了使用 CLD 优化改进 WLAN 性能的指南。

### Joint PHY-MAC Layer Design

### 联合 PHY-MAC 层设计

CLD approaches are needed to optimize WLAN system performance. This book has developed a joint PHY-MAC CLD framework to improve WLAN performance. The MAC protocol developed in the proposed framework is channel-aware buffer unit multiple access (C-BUMA), which is a cross-layer MAC protocol developed as a minor modification of the BUMA protocol (Chapter 12). Analysis results from the “Simulation Results and Comparison” section in Chapter 12 show that networks using CLD offer significantly better performance than networks without CLD for both Transmission Control Protocol (TCP) and User Datagram Protocol (UDP). For example, networks achieved up to 13.5% higher throughput and 56% lower packet delays when using CLD. Therefore, to maintain a better quality of service (QoS), when deploying WLANs, especially in harsh propagation environments, system planners should consider deploying these high-performance WLANs optimized with a CLD.

CLD 方法对于优化 WLAN 系统性能是必需的。本书开发了一种联合 PHY-MAC CLD 框架以改进 WLAN 性能。所提框架中开发的 MAC 协议是信道感知缓冲单元多路访问（C-BUMA），它是 BUMA 协议（第 12 章）的一种小修改而开发的跨层 MAC 协议。第 12 章“仿真结果与比较”部分的分析结果表明，对于传输控制协议（TCP）和用户数据报协议（UDP），使用 CLD 的网络性能显著优于不使用 CLD 的网络。例如，使用 CLD 时，网络吞吐量最高可提高 13.5%，分组延迟降低 56%。因此，为了保持更好的服务质量（QoS），在部署 WLAN 时，尤其是在恶劣传播环境中，系统规划者应考虑部署这些经过 CLD 优化的高性能 WLAN。

## Combined Effect of RSS and Traffic Type

## RSS 与流量类型的综合影响

With the growing popularity of multimedia streaming applications over WLANs, system planners need to quantify the impact of real-time audio and video traffic on WLAN performance for different received signal strength (RSS) values and bit rates. This book has investigated the combined effect of RSS and traffic type on 802.11g WLANs using a variety of propagation measurements (Chapter 14). In particular, this book has examined the sensitivity of voice and video QoS parameters (e.g., playback delay) to changes in channel conditions. Analysis results in the “Empirical Results” section in Chapter 14 confirm that RSS has an effect on the playback delays of voice and video traffic, especially for higher bit rates. It was also shown that an 802.11g AP performs better without contention than with contention at RSS ≥ –82 dBm, irrespective of bit rate. It was also observed that the video transmission failed at RSS of –91 dBm in both ad hoc and infrastructure networks. Therefore, when planning for multimedia WLANs, system planners need to consider deploying high-performance WLANs optimized with CLD to achieve a better QoS.

随着 WLAN 上多媒体流媒体应用的日益普及，系统规划者需要量化不同接收信号强度（RSS）值和比特率下实时音频和视频流量对 WLAN 性能的影响。本书利用多种传播测量（第 14 章）调查了 RSS 与流量类型对 802.11g WLAN 的综合影响。特别是，本书考察了语音和视频 QoS 参数（例如播放延迟）对信道条件变化的敏感性。第 14 章“实证结果”部分的分析结果证实，RSS 会影响语音和视频流量的播放延迟，尤其是在较高比特率下。还表明，在 RSS ≥ –82 dBm 时，无论比特率如何，802.11g AP 在无竞争情况下的性能优于有竞争的情况。还观察到，在自组网和基础设施网络中，RSS 为 –91 dBm 时视频传输会失败。因此，在规划多媒体 WLAN 时，系统规划者需要考虑部署经过 CLD 优化的高性能 WLAN，以实现更好的 QoS。

## RECOMMENDATION FOR FUTURE DEVELOPMENT

## 未来发展建议

This book provides a significant contribution in answering the research question: What are the key factors influencing WLAN performance, and how can these performance-limiting factors be quantified? This section outlines a number of possible future researches that could help further understanding of the problem.

本书在回答研究问题方面做出了重要贡献：影响 WLAN 性能的关键因素是什么，如何量化这些限制性能的因素？本节概述了一些可能的未来研究，这些研究有助于进一步理解该问题。

## WLAN Performance Evaluation in the Presence of Hidden and Exposed Stations

## 隐藏站和暴露站存在下的 WLAN 性能评估

This book has focused on the performance estimation of WLANs by assuming no hidden and exposed station problems in the network. This assumption basically simplifies simulation models for performance analysis. However, wireless networks in real environments may have both hidden and exposed stations that limit the performance of WLANs. Although there have been some attempts to address both the hidden and exposed station problems in WLANs in the networking literature [58, 62, 323], an in-depth study (both analytical and simulation) on the impact of hidden and exposed stations on WLAN performance under realistic scenarios would be a useful contribution.

本书主要通过假设网络中不存在隐藏站和暴露站问题来关注 WLAN 性能估计。这一假设基本上简化了用于性能分析的仿真模型。然而，实际环境中的无线网络可能同时存在限制 WLAN 性能的隐藏站和暴露站。尽管网络文献中已有一些尝试解决 WLAN 中隐藏站和暴露站问题 [58, 62, 323]，但在现实场景下对隐藏站和暴露站对 WLAN 性能影响进行深入研究（包括分析和仿真）将是一项有价值的贡献。

## Performance Study of 802.11a Networks

## 802.11a 网络性能研究

In this book, the key WLAN performance-limiting factors were quantified, including MAC protocols, radio propagation environments, and traffic type and their distributions using 802.11b/g equipment. Both 802.11b and 802.11a operate at 2.4 GHz, and they support up to 11 and 54 Mbps, respectively. However, 802.11a operates at 5 GHz and has different radio propagation characteristics than 802.11b/g. The impact of using 5-GHz signals on WLAN performance, especially in obstructed office spaces and residential houses, has not been investigated in this book because of the unavailability of 802.11a cards and APs. As an extension to the work presented in this book, the impact of key performance-limiting factors on WLAN performance needs to be quantified, focusing on noise and co-channel interference using 802.11a equipment.

本书量化了关键 WLAN 性能限制因素，包括使用 802.11b/g 设备的 MAC 协议、无线传播环境以及流量类型及其分布。802.11b 和 802.11a 均在 2.4 GHz 下运行，分别支持最高 11 Mbps 和 54 Mbps。然而，802.11a 在 5 GHz 下运行，其无线传播特性与 802.11b/g 不同。由于缺乏 802.11a 网卡和 AP，本书未调查使用 5 GHz 信号对 WLAN 性能的影响，尤其是在受阻办公空间和住宅中。作为本书所介绍工作的扩展，需要量化关键性能限制因素对 WLAN 性能的影响，重点是使用 802.11a 设备研究噪声和同频道干扰。

## Rate Adaptation QoS-Aware MAC Protocol for Multimedia WLANs

## 多媒体 WLAN 的速率自适应 QoS 感知 MAC 协议

In this book, a particular emphasis was to improve WLAN performance by modifying wireless MAC protocols. A new MAC protocol called BUMA was developed as a minor modification of the existing 802.11 distributed coordination function (DCF) and showed promising results (Chapter 9). C-BUMA, a second MAC protocol, was developed by extending the BUMA protocol for CLD optimization (Chapter 12). A robust rate-adaptive QoS-aware MAC protocol is required to assist efficient design and deployment of WLAN systems to support multimedia applications. The design and performance evaluation of such a rate-adaptive multimedia MAC protocol would be an important extension to this research.

本书特别强调通过修改无线 MAC 协议来改进 WLAN 性能。一种名为 BUMA 的新 MAC 协议作为现有 802.11 分布式协调功能（DCF）的小修改而开发，并取得了有希望的结果（第 9 章）。第二种 MAC 协议 C-BUMA 是通过扩展 BUMA 协议进行 CLD 优化而开发的（第 12 章）。需要一种强大的速率自适应 QoS 感知 MAC 协议，以帮助高效设计和部署支持多媒体应用的 WLAN 系统。此类速率自适应多媒体 MAC 协议的设计和性能评估将是这项研究的重要扩展。

## Cross-Layer Design with Adaptive Payload and Rate Adaptation for Multimedia WLANs

## 多媒体 WLAN 的自适应载荷和速率自适应跨层设计

In this book, a joint PHY-MAC CLD framework was developed and presented in Chapter 12. The channel prediction and transmission control

本书在第 12 章开发并介绍了一种联合 PHY-MAC CLD 框架。信道预测和传输控制

