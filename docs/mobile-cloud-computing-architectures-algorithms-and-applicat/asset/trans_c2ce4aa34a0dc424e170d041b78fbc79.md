

- 16. F. R. Dogar, P. Steenkiste, and K. Papagiannaki, Catnap: 利用高带宽无线接口为移动设备节省能源, 载于第八届移动系统、应用与服务国际会议论文集, San Francisco, CA, ACM, pp. 107–122, 2010.
- 17. X. Lu, E. Erkip, Y. Wang, and D. Goodman, 无线信道上的节能多媒体通信, IEEE 通信选区杂志, 21(10), 1738–1751, 2003.
- 18. S. A. Baset, J. Reich, J. Janak, P. Kasparek, V. Misra, D. Rubenstein, and H. Schulzrinne, IP 电话有多环保, 载于第一届 ACM SIGCOMM 绿色网络研讨会论文集, New Delhi, India, ACM, pp. 77–84, 2010.
- 19. J. He, P. Loskot, T. O’Farrell, V. Friderikos, S. Armour, and J. Thompson, 绿色无线接入网络的节能架构与技术, 载于第五届国际 ICST 通信与网络会议, Beijing, China, IEEE, pp. 1–6, 2010.
- 20. A. Mukherjee, S. Bhattacharjee, S. Pal, and D. De, 基于飞秒小区的移动网络绿色能源消耗方法, Computer Networks, Elsevier, 57(1), 162–178, 2012.
- 21. M. Kaur, G. Kaur, and P. Singh, 绿色云的激进节能框架, International Journal of Emerging Trends and Technology in Computer Science, 2(1), 171–175, 2013.
- 22. J. Baliga, R. W. Ayre, K. Hinton, and R. S. Tucker, 绿色云计算：平衡处理、存储和传输中的能源, IEEE 论文集, 99(1), 149–167, 2011.
- 23. A. Beloglazov and R. Buyya, 云数据中心中虚拟机的节能分配, 载于第十届 IEEE/ACM 集群、云和网格计算国际会议, Melbourne, Australia, pp. 577–578, 2010.
- 24. M. Rahman, J. Gao, and W. Tsai, 移动云计算中的节能, 载于 IEEE 云工程国际会议论文集, Redwood City, CA, pp. 285–291, 2013.
- 25. B. Li, J. Li, J. Huai, T. Wo, Q. Li, and L. Zhong, EnaCloud: 云计算环境中节能的应用实时部署方法, 载于 IEEE 云计算国际会议, Bangalore, India, pp. 17–24, 2009.
- 26. P. A. Miettinen and J. K. Nurminen, 云计算中移动客户端的能源效率, 载于第二届 USENIX 云计算热点会议论文集, USENIX Association, New York, p. 4, 2010.
- 27. K. Kumar and Y. Lu, 面向移动用户的云计算：卸载计算能否节省能源？Computer, 43(4), 51–56, 2010.
- 28. N. Vallina-Rodriguez and J. Crowcroft, ErdOS: 实现移动操作系统的节能, 载于第六届 MobiArch 国际研讨会论文集, Bethesda, MD, ACM, pp. 37–42, 2011.
- 29. A. Mukherjee, P. Gupta, and D. De, 基于移动云计算的飞秒小区网络节能卸载策略, Applications and Innovations in Mobile Computing, 2014, 28–35, 2014.
- 30. A. Ravi and S. K. Peddoju, 移动云计算中的节能无缝服务提供, 载于 IEEE 第七届面向服务系统工程国际研讨会, Redwood City, CA, pp. 463–471, 2013.
- 31. X. Ma, Y. Cui, and I. Stojmenovic, 移动云计算中基于位置的应用的能源效率：一项综述, Procedia Computer Science, 10, 577–584, 2012.
- 32. M. B. Kjaergaard, J. Langdal, T. Godsk, and T. Toftkjerr, EnTracked: 移动设备的节能鲁棒位置跟踪, 载于第七届移动系统、应用与服务国际会议论文集, Krakow, Poland, ACM, pp. 221–234, 2009.
- 33. M. B. Kjaergaard, S. Bhattacharya, H. Blunck, and P. Nurmi, 移动设备的节能轨迹跟踪, 载于第九届移动系统、应用与服务国际会议论文集, Washington, DC, ACM, pp. 307–320, 2011.
- 34. J. Paek, K. Kim, J. P. Singh, and R. Govindan, 基于小区 ID 序列匹配的智能手机节能定位, 载于第九届移动系统、应用与服务国际会议论文集, Washington, DC, ACM, pp. 293–306, 2011.
- 35. I. Constandache, S. Gaonkar, M. Sayler, R. Roy Choudhury, and L. Cox, EnLoc: 移动电话的节能定位, 载于 INFOCOM, Rio de Janeiro, Brazil, IEEE, pp. 2716–2720, 2009.

## 移动云计算中的资源分配

![](img/d3b5170e189cada47beca3ef7379bd74_167_0.png)

**摘要** 移动云计算中快速资源分配与释放是一个充满挑战的领域。本章讨论了移动云计算的各种资源分配方案，包括节能资源管理。还介绍了不同的任务调度方法。探讨了资源分配领域面临的挑战。

**关键词：** 移动云计算，资源，能源，调度。

### 6.1 引言

移动计算和云计算这两个不同但重要的领域的出现，催生了移动云计算（MCC）这一新概念。移动设备在存储和处理能力方面存在局限性。在 MCC 中，移动设备通过将其任务和数据卸载到资源丰富的云端来增强自身能力。云是内存、存储、处理能力、网络、服务器、数据库和应用程序等资源的丰富集合。云用户以“按使用付费”或“弹性”的方式使用这些资源。当用户向云端发送服务请求时，云服务提供商将所需资源分配给用户。因此，云服务提供商采用合理的资源分配策略以维持云的服务质量（QoS）至关重要。

已经开发出多种资源分配方法[1–3]、策略、算法和中间件。本章将讨论有关 MCC 资源分配的各种框架和问题。

### 6.2 移动云计算中资源分配的重要性

资源分配[4]在 MCC 中具有重大意义。只有适当的资源分配才能增强移动设备并满足用户需求。因此，云能够维持其 QoS。如果没有资源分配策略，可能会出现多种不同的情况。最优资源分配策略可以避免以下情况：

- 资源争用：当两个应用程序同时尝试访问同一资源时，会出现这种情况。
- 资源稀缺：当资源有限时，会出现这种情况。
- 资源碎片化：当资源孤立时，会出现这种情况。尽管资源丰富，但无法将其分配给需要的应用程序。
- 资源过度配置：当应用程序获得的资源多于其需求时，会出现这种情况。
- 资源配置不足：当分配给应用程序的资源少于其需求时，会出现这种情况。

因此，资源分配在 MCC 中发挥着重要作用。

### 6.3 移动云计算中的资源分配策略

许多资源分配策略（如图 6.1 所示）已经为 MCC 开发出来。

![](img/d3b5170e189cada47beca3ef7379bd74_169_0.png)

图 6.1 资源分配策略。

#### 6.3.1 基于半马尔可夫决策过程（SMDP）的 MCC 资源分配

云根据资源或位置包含多个域。动态选择相邻云域的步骤如下：

- 步骤 1：接收来自客户端的服务请求。
- 步骤 2：决定本地域是否可以容纳该请求。
- 步骤 3：如果本地域可以容纳该请求，则接受服务请求并为其分配资源。
- 步骤 4：如果本地域无法容纳该请求，则向相邻域发送跨域传输请求。
- 步骤 5：收集相邻域的决定。如果至少有一个相邻域可以接受，则选择可以容纳该请求的域，并将服务转移到所选的相邻域。如果相邻域无法接受，则拒绝服务请求。

当服务请求到达云端时，云控制器根据用户位置将请求转移到本地云域。然后，根据用户请求为其分配单个或多个虚拟机（VM）。如果本地域不足以满足用户请求的需求，则将请求转移到其他资源丰富的云域。在不同域中管理云资源是一项关键任务。Liang 等人[5]提出了一种服务决策系统，使用 SMDP（半马尔可夫决策过程）进行跨域服务转移，以在多个云域之间平衡计算负载。与贪婪方法[5]相比，它通过最大限度地减少显著降低云系统和用户满意度的服务拒绝次数来最大化奖励。

根据决策过程算法，当新的移动云服务请求到达时，云控制器会检查几个事项，例如预期系统收益和预期系统开支，包括计算期间占用 VM 的成本、云与移动设备之间的通信成本，以及

