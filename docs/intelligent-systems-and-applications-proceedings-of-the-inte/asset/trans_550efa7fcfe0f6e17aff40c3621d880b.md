

在未来工作中，可以通过引入令牌概念来减少由间接授权关系引起的多跳 IBP，从而缩短 IBP 并提升性能。在仿真中，授权由对等方认可，以分配‘谁’被授权使用闲置带宽。授权应扩展为基于规则的授权策略，以识别‘何时’、‘何地’以及‘如何’共享闲置带宽，并且还计划实施一些约束以增强灵活性，例如跳数、并发共享、时间段约束等。

## References
- 1. Enhua Tan, Lei Guo, Songqing Chen, and Xiaodong Zhang, “CUBS: 住宅网络中的协调上传带宽共享,” IEEE International Conference on Network Protocols, pp. 193-202, 2009年10月13-16日
- 2. Guang Tan, Javis, and S.A., “面向点对点流媒体广播的基于支付的激励与服务差异化方案,” IEEE Trans. Parallel and Distributed Systems, vol. 19, no. 7, pp. 940-953, 2008年7月
- 3. Chuan Wu, Baochun Li, and Zongpeng Li, “基于网络编码的多叠加 P2P 流媒体中的动态带宽拍卖,” IEEE Trans. Parallel and Distributed Systems, vol. 19, no. 6, pp. 806-820, 2008年6月
- 4. Kun Yang, Shumao Ou, Hsiao-Hwa Chen, and Jianghua He, “面向基于 IEEE 802.16 的车载网络的具有公平性保证的多跳对等通信协议,” IEEE Trans. Vehicular Technology, vol. 56, no. 6, pp. 3358-3370, 2007年11月
- 5. A. Baig, L. Libman, and M. Hassan, “车载通信网络中由移动路由器实现的公平性控制,” IEEE International Conference on Vehicular Technology, pp. 753-757, 2007年4月22-25日
- 6. G. Korkmaz, E. Ekici, and F. Ozguner, “面向车载网络的具有公平性保证的跨层多跳数据传输协议,” IEEE Trans. Vehicular Technology, vol. 55, no. 3, pp. 865-875, 2006年5月
- 7. M. Bechler, L. Wolf, O. Storz, and W.J. Franz, “未来车载通信系统中因特网网关的高效发现,” IEEE International Conference on Vehicular Technology, vol. 2, pp. 965-969, 2003年4月22-25日
- 8. R. Barody, A. Rashid, N. Al-Holou, and S. Hariri, “下一代车载网络 (NGVAN): 使用动态发现协议的因特网接入,” IEEE/ACS International Conference on Pervasive Services, pp. 81-88, 2004年7月19-23日
- 9. Yunpeng Zang, E. Weiss, L. Sibori, Hui Chen, and Xi Cheng, “使用增强型 WAVE 设备的车载环境下机会性无线因特网接入,” Future Generation Communication and Networking (FGCN 2007), vol. 1, pp. 447-452, 2007年12月6-8日
- 10. J.L. Shieh, and H.C. Kuo, “VANET 中的多跳因特网带宽分配,” FEU JCSIE, pp. 37-42, 2010年7月
- 11. J.L. Shieh, W.S. Lee, and Y.H. Kuo, “车载自组网络中的基于授权的闲置带宽共享方法,” International Conference on Transportation and Information Security, 2011年6月29日-7月2日
- 12. T. H. Cormen, C. E. Leiserson, R. L. Rivest, and C. Stein, 算法导论, 第2版. The MIT Press, Cambridge, Massachusetts, 2001, pp. 643-664.
- 13. http://www.isi.edu/nsnam/ns

## 自组网中典型路由协议的性能比较

Jian Shen\(^{1,2*}\), Chen Wang\(^2\), Anxi Wang\(^2\), Lei Li\(^2\), Yu Yang\(^2\), Jin Wang\(^2\)

\(^1\) 江苏省网络监测工程技术研究中心, 南京信息工程大学计算机与软件学院, 南京 210044, 中国

\(^2\) 江苏气象传感器网络技术与工程中心, 南京信息工程大学, 南京 210044, 中国

s_shenjian@126.com

**摘要.** 移动自组网络（MANET）是一种持续自配置、无基础设施的网络。MANET中的每个设备独立且频繁移动，设备之间的链路是可变的，整个网络拓扑是不确定的。为了提高此类网络的可行性，大量网络层协议已被设计用于建立可靠连接。在本文中，我们比较了三种典型路由协议：目的地排序距离向量路由（DSDV）、动态源路由（DSR）和按需距离向量路由（AODV），从分组投递比、归一化路由开销和平均端到端时延三个方面进行了比较。仿真结果表明，AODV性能最佳，但会话数超过10的情况除外。此外，我们开发了一款名为自组网路由协议性能分析工具（PATAPro）的性能分析软件，可帮助我们轻松分析协议性能。PATAPro的描述见本文附录。

**关键词:** 自组网络, 性能分析, 路由协议

## 1 引言

移动自组网络（MANET）[1] [2] 是一种持续自配置、无基础设施的网络。此类多跳、点对点网络的基本特征是完全缺乏固定基础设施，因此节点既被视为主机也被视为路由器以传输消息。由于网络中没有集中控制器，大量网络层协议已被设计用于建立可靠连接。一些研究人员在设计新路由协议方面付出了巨大努力，以提高传输效率并降低成本和延迟。本文旨在对三种典型路由协议进行比较分析：目的地排序距离向量路由（DSDV）[3]、动态源路由（DSR）[4] 和按需距离向量路由（AODV）[5]。通过比较分组投递比、归一化路由开销和平均端到端时延，我们得出结论：AODV性能最佳，但会话数超过10的情况除外。值得注意的是，跟踪文件的分析非常耗时，我们需要详细分析传输过程的记录。因此，我们开发了一款名为自组网路由协议性能分析工具（PATAPro）的工具，以便我们轻松分析协议性能。PATAPro的详细描述见本文附录。

## 2 典型路由协议的关键属性

MANET 是一种无线网络，其中通信节点是移动的，网络拓扑持续变化。路由协议的设计是 MANET 中的一个热门话题。良好的路由协议可以在某些极端环境下确保网络性能，例如军事通信、环境监测、应急救援、车载通信等，在这些环境中，固定基础设施难以构建。特别是，DSDV、DSR 和 AODV 是 MANET 中三种著名的路由协议 [6]。这些路由协议可以帮助我们建立具有高可靠性和灵活性的网络。我们阐述了三种著名路由协议的关键属性，并进一步列出了这些协议的优缺点。

### 2.1 DSDV

DSDV 协议是一种表驱动（主动式）路由协议。该协议由 C. Perkins 和 P. Bhagwat 于 1994 年在 Bellman-Ford 路由机制和路由信息协议（RIP）的基础上开发。它适用于自组网络，可有效避免路由环路。

使用此算法时，网络中的节点通过传输路由表快速构建从源到所需目的地的路径，路由表项由序列号标记，并列出所有可用目的地。具有更新序列号或相同序列号但最小度量的路由将被选中并使用。算法中使用了两种类型的信息来减少数据包中的信息。一种是“全量转储”，另一种是“增量”。定期更新其路由表将删除过期的条目。

