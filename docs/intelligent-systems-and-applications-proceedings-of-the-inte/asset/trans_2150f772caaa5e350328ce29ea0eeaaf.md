

| 级别 | 分辨率 | 帧率 | 比特率 |
|---|---|---|---|
| 1 | QCIF | 15 | 64 kbps |
| 1b | CIF | 15 | 128 kbps |
| 1.1 | CIF | 7.5 | 192 kbps |
| 1.2 | CIF | 15 | 384 kbps |
| 1.3 | CIF | 30 | 768 kbps |
| 2 | CIF | 30 | 2 Mbps |

![](img/207b1156b3e1975e9436d1783250becc_1694_0.png)

图3. 多播组数量对总能耗的影响

![](img/207b1156b3e1975e9436d1783250becc_1694_1.png)

图4. 用户设备数量对总吞吐量的影响

根据仿真结果，我们的算法平均比[12]降低了13.5%的功耗。在吞吐量结果中，当UE数量小于400时，我们的算法吞吐量优于[12]，但在400之后下降。因为我们的算法考虑公平性，我们为所有多媒体视频分配基础层。当多播组增加时，基础层将占用更多资源且吞吐量较低。然而，参考文献[12]不考虑公平性，它分配多媒体视频的所有视频层，然后再分配下一个视频。[12]的吞吐量由信号良好的UE数量决定。如果我们比较我们提出的这两个吞吐量公式，可以看到资源块吞吐量算法优于层吞吐量算法，因为每一层的资源块需求不同，这意味着我们需要考虑一个资源块能传输多少吞吐量，这样每一层都能更公平地获得筹码。

## 6 结论

本文在LTE无线网络中提出了一种基于可扩展视频编码技术的贪婪候选算法和增强的最小成本优先算法。根据仿真结果，我们提出的方法可以有效降低能耗，但吞吐量必须由多播组数量决定。未来，我们希望利用系统资源、多播组和UE的特性来设计一个更好的分配算法，否则，最小成本优先算法目前专注于一维调度。我们将设计一个二维算法来大幅降低能耗。

## 7 致谢

该研究由中华民国科学技术部共同赞助，项目编号NSC102-2221-E-182-031。

## 参考文献

- 1. Oyman, J. Foerster, Y.J. Tchla, and S.C. Lee, “面向WiMAX和LTE的增强移动视频服务,” IEEE Comm. Magazine, vol. 48, no. 8, pp. 68-76, Aug. 2010.
- 2. E. Shih, P. Bahl, and M.J. Sinclair, “无线唤醒：面向电池供电设备的事件驱动节能策略,” Proc. ACM MobiCom, pp. 160-171, 2002.
- 3. Chandra S. Buntu 和 Ed Illidge, Nortel, “LTE中用于节能的DRX机制”, IEEE Communication Magazine, Vol.47, Issue 6, pp. 48-55, June 2009.
- 4. Wiegand, T., Nobel, L., Rovati, F., “IPTV服务的可扩展视频编码”, IEEE Transactions on Broadcasting, pp. 527-538, June 2009.
- 5. ITU-T Recommendation H.264 (03/09), “面向通用视听服务的高级视频编码”, ISO/IEC 14496-10:2009 信息技术 - 视听对象编码 - 第10部分：高级视频编码.
- 6. H. Xu, H. Tian, B. Huang, and P. Zhang, “LTE系统改进的动态用户设备节能机制及性能分析,” Science China Information Sciences, vol. 53, no. 10, pp. 2075–2086, 2010.
- 7. E. Liu, J. Zhang, and W. Ren, “超越3G移动手持设备的自适应DRX方案”, IEEE Global Telecommunications Conference (GLOBECOM), pp. 1–5, 2011.
- 8. S. Gao, H. Tian, J. Zhu, and L. Chen, “LTE中更节能的自适应不连续接收机制”, IEEE Vehicular Technology Conference (VTC), pp.1–5, 2011.
- 9. Jia-Ming Liang, 国立交通大学计算机科学系, 新竹, 台湾, Po-Chun Hsieh, Jen-Jee Chen, Yu-Chee Tseng, “3GPP LTE-Advanced无线网络中多播传输的节能DRX调度”, Wireless Communications and Networking Conference (WCNC), 2013.
- 10. Araniti, G., Condoluci, M., Militano, L., Iera, A., “LTE系统中多播服务的自适应资源分配,” IEEE Transaction on Broadcasting, Dec. 2013
- 11. Peilong Li, Honghai Zhang, Baohua Zhao, “面向宽带无线数据系统的自适应调制与编码可扩展视频多播,” Journal IEEE/ACM Transactions on Networking (TON), Feb 2012
- 12. Ya-Ju Yu, Pi-Cheng Hsi, Ai-Chun Pang, “4G无线系统中节能视频多播,” IEEE Transaction on Mobile Computing, Vol.11, No.10, October 2012
- 13. David Astely, Erik Dahlman, Anders Furuskär, Ylva Jading, Magnus Lindström, 和 Stefan Parkvall, Ericsson Research, “LTE：移动宽带的演进,” IEEE Communications Magazine, April 2009.
- 14. 3GPP TSG RAN WG2 LTE contribution, R2-071285, “LTE中的DRX参数,” ITU-T 和 ISO/IEC JTC 1, “面向通用视听服务的高级视频编码, ITU-T Recommendation H.264 和 ISO/IEC 14496-10 (AVC),” Version 8, July 2007.

## 带有虫洞机制的数据收集无线网络链表路由算法

Jih-Ching Chiu, Wen-Shin Wang, Chien-Lung Chen

国立中山大学, 高雄, 台湾

timandtony0516@hotmail.com
leo80205@gmail.com

**摘要.** 数据收集是物联网中重要的应用之一。如何在短时间内收集数据是一个重要问题。然而，现有的路由协议大多用于数据传输，如果以轮询方式用于数据收集则效率低下。本文提出了一种带有虫洞机制的链表路由算法用于数据收集。使用链表拓扑构建数据收集网络，数据收集行为可以在同一路径上完成，从而我们可以通过数据融合操作一次性收集数据。由于传统链表拓扑的跳数过多，我们使用虫洞概念构建到目标节点的捷径以减少跳数。数据可以通过捷径快速返回数据收集器，因此数据收集时间减少。仿真结果表明，我们的协议比增加机制更高效。

**关键词:** 物联网, 数据收集, 链表网络, 虫洞

## 1 引言

无线传感器网络[1]（WSN）由许多小型、低成本、低功耗的嵌入式传感器设备组成。WSN通常没有基础设施，节点通过无线与其他节点通信。它最初用于军事情报收集。近年来，WSN逐渐广泛应用于工业自动控制、环境、生态和电力等多种领域的数据收集和监测。架构如图1所示。通常有一个数据收集器来发送命令或收集数据，以及一个由许多无线传感器设备组成的传感器场。用户或管理者可以通过互联网控制数据收集器，与另一个节点通信，从每个节点收集数据并监控其状态。因此，数据收集和监测的范围可以扩展到恶劣环境，用户或管理者无需身处数据收集器所在地。为了实现这一目的，传感器设备必须能够自我组织，并且必须有一个好的路由协议，该协议可以让传感器节点在传感器节点之间自动组织通信网络。节点可以通过此通信网络将其数据发送到数据收集器，如果它们收到命令。

因此，路由协议是无线传感器网络中的重要研究课题。无线自组织网络（WANET）的架构与WSN最相似。它们都没有基础设施。WANET中有许多提出的路由协议，如AODV、DSR等。本文在第2节中讨论如果使用这些路由协议进行数据收集可能遇到的问题。然后在第3节中提出一种新的数据收集路由协议，并在第4节中使用NS2进行仿真。第5节总结全文并展望未来工作。

![](img/207b1156b3e1975e9436d1783250becc_1698_0.png)

图1. WSN架构

## 2 相关研究

### 2.1 现有路由协议概述与比较

在数据收集应用中，由于网络范围广且节点部署远离汇聚节点，我们需要一种支持多跳方式的路由协议以适应这种拓扑。无线传感器网络中使用的支持多跳方式的现有路由协议包括网格路由和树路由。在本节中，我们讨论使用这些路由协议进行数据收集时可能遇到的困难，并将其与链表路由协议进行比较。

在传统的树路由[2]中，由于传感器节点数量可能会变化，因此不容易预先定义Cm或Rn等参数。尽管路径发现耗时较少，但简单选择下一跳地址（无论是父节点还是子节点）可能会造成大量延迟。因此，提出了许多改进的树路由，例如捷径树路由[3]和RPL [4]、[5]。捷径树路由是一种在每个节点中包含邻居表的树路由。每当源节点需要向另一个节点传输数据时，源节点的每个邻居都会计算到目标的路由成本，并选择路由成本较低的节点作为源节点的下一跳。因此，下一跳地址不仅仅是父节点或子节点，它可以是其邻居中跳数较少的任何节点。然而，如果节点数量巨大，计算路由成本将花费太多时间。RPL路由协议是一种用于有向无环图的协议。RPL是一种每个节点包含其自身邻居表和路由表的路由协议。但是没有 appropri-

