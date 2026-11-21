

## 前言

much of a consideration。这在很大程度上是一个需要考虑的问题。Most firewalls in that time period implemented policies based on ports and IP addresses, and later applications。那个时期的大多数防火墙都基于端口和 IP 地址实施策略，后来又加入了应用程序。

While more and more organizations are making use of the cloud in various capacities, the traditional on-premise firewall is still a critical security control in many organizations。越来越多的组织以各种方式使用云，但传统的本地防火墙在许多组织中仍然是关键的安全控制。We still expect them to block traffic that isn’t explicitly allowed, but what is explicitly allowed cannot be defined in terms of just ports and IP addresses。我们仍然期望它们阻止未明确允许的流量，但明确允许的内容不能仅用端口和 IP 地址来定义。This definition requires a deeper inspection of traffic, both for the things we want to allow (specific applications), and the things we don’t want to allow (malicious content or exfiltration of sensitive data)。这种定义需要对流量进行更深入的检查，无论是我们想要允许的内容（特定应用程序），还是我们不想要允许的内容（恶意内容或敏感数据外泄）。As more and more of this traffic is encrypted, we may need to decrypt that traffic to perform proper inspection。随着这类流量越来越多地被加密，我们可能需要解密流量以进行适当的检查。

Deeper inspection of traffic comes at a cost。对流量进行更深入的检查需要付出代价。In some cases, organizations are bearing this cost, but many organizations have chosen to forego the deeper inspection, prioritizing fast connectivity over security。在某些情况下，组织承担着这一成本，但许多组织选择放弃更深入的检查，将快速连接置于安全之上。Given that the number of reported breaches keeps increasing year after year with rapidly escalating remediation costs, prioritizing fast connectivity over security is a deeply flawed long-term strategy。鉴于报告的安全漏洞数量年年增加，且修复成本迅速攀升，将快速连接置于安全之上是一种深层次有缺陷的长期策略。

Given the need for speed and security, Check Point has made a number of recent changes to the product in the last few years around CoreXL, SecureXL, and other related technologies used to process connections optimally while providing best-in-class security。鉴于对速度和安全性的需求，Check Point 在过去几年中围绕 CoreXL、SecureXL 及其他相关技术对产品进行了多项近期更改，这些技术用于在提供一流安全性的同时最优地处理连接。Tim takes you through all this in detail in the Third Edition of Max Power, along with the timeless basic network troubleshooting needed to verify traffic is flowing to and through the firewall smoothly。Tim 在《Max Power》第三版中详细介绍了所有这些内容，以及验证流量顺利流向和通过防火墙所需的永恒基本网络故障排除方法。

Between his consulting projects, his teaching of official Check Point courses, and participating on Check Point’s Cybersecurity Community CheckMates (https://community.checkpoint.com), I don’t know how he found the time to complete this third book of his。在他的咨询项目、教授官方 Check Point 课程以及参与 Check Point 网络安全社区 CheckMates（https://community.checkpoint.com）之间，我不知道他是如何找到时间完成这第三本书的。It’s required reading if you maintain Check Point security gateways running R80.30 and above! 如果您维护运行 R80.30 及以上版本的 Check Point 安全网关，这是必读书籍！

Dameon D. Welch-Abernathy

a.k.a. “PhoneBoy”

## 前言

> 知识是唯一不受边际收益递减影响的生产工具。
> - J.M. Clark

### 为何编写本书？

作为一名既为 Check Point 授权培训中心（ATC）教授 Check Point 防火墙课程，又进行防火墙咨询项目的人，我注意到我遇到的几乎每个客户防火墙都没有针对最佳性能进行适当调优。事实上，一个有趣的讽刺是：防火墙越大、越昂贵，就越可能没有得到适当调优，网络性能也因此受损。虽然 Check Point 的 SecureKnowledge 网站上有关于防火墙性能优化的详尽参考文档，但似乎没有现成的逐步指南来最大化防火墙性能。

大多数尺寸合适的 Check Point 防火墙在客户网络中部署时表现非常好。然而，每个客户的网络都有截然不同的网络设计和优先级，可能出现阻碍防火墙性能的情况，例如：

- 您最近在防火墙上启用了几个新功能，这些功能在最初对防火墙进行规模设计和采购时未曾预料到
- 您的组织正在经历快速增长，网络安全需求正在迅速超出安全预算
- 您的防火墙将在明年资本预算可用时更换，但您需要为旧防火墙“争取一些时间”以在性能上撑到更换设备到达
- 对防火墙周围网络进行重大重新设计或清理，使防火墙承担的流量负载远超原计划
- 您继承了一个已经在生产中运行的现有防火墙（对此了解非常有限），感知到的防火墙性能突然下降，但没有明显原因

随着时间的推移，我发现自己一直在为反复出现的相同常见性能问题遵循发现、分析和修复的序列。我的经验已在您正在阅读的这本书中得到扩展和记录。我没有任何保留；多年来我发现的关于 Check Point 防火墙性能优化的每一个技巧、技术和知识点都在这本书中。

### 第三版说明

2015 年 4 月《Max Power》第一版出版时，可用的最新 Check Point 代码版本是 R77.20，而早至 R75.20 的代码版本仍然得到官方支持。《Max Power》第二版于 2018 年 1 月出版，并同时涵盖了 R80.10 和 R77.30 版本，这两个版本在当时仍然得到官方支持。由于第二版只是在第一版已发布的内容基础上添加了新内容，同时扩展了 R80.10 版本中的重大更改，因此在第二版出版时，第一版已从分发中撤回，不再提供销售。《Max Power》第一版和第二版之间实际上很少有内容被删除。

然而，本第三版将采取不同的方向：假设您的组织在防火墙上使用的代码版本至少为 R80.30，以及新的 Gaia 3.10 内核。印刷时，R77.30 版本不再由 Check Point 官方支持。R77.30 和 R80.10 版本（以及 Gaia 内核 2.6.18）在《Max Power》第二版中得到了详尽的介绍，该版本将在本第三版出版后继续提供购买。本书不会涵盖 R77.30、R80.10、R80.20 或 Gaia 内核版本 2.6.18。在某些情况下，在讨论默认行为和设置的变化时会提及这些早期版本，但它们不会是本书的主要关注点。

## 如何使用本书

本书不旨在作为 Check Point 防火墙的入门指南；Check Point 初始设置、策略和配置的基础知识不在本书涵盖范围内。假设本书读者至少有 6 个月在生产环境中管理 Check Point 防火墙的经验。如果您在寻找良好的 Check Point 入门指南，您首选的 Check Point 授权培训中心（ATC）提供的为期 3 天的 Check Point 认证安全管理员（CCSA）课程做得非常好。厚颜无耻的插播提醒：我为我的公司 Shadow Peak Inc.（一家 Check Point ATC）教授所有课堂和在线 Check Point 课程。如果您为 Check Point 合作伙伴工作，您甚至可能能够使用 CO-OP 市场资金免费参加由 ATC 主办的官方 Check Point 课程！

如果您是 Check Point 产品的新手，CheckMates（community.checkpoint.com）有一个名为“Check Point for Beginners”的优秀免费培训材料系列，在应用本书所呈现的材料之前，花时间浏览一遍非常值得。印刷时，这些视频可在此位置找到：Check Point for Beginners。

章节的排列非常有意图；它们采用自底向上的方法优化性能，我强烈建议您在开始工作时按顺序阅读各章。随着防火墙和周围网络的较低 OSI 层得到优化，您的更改可能实际上会将更多错误和问题推向上层，以便在后续章节中加以解决。我认为提供不仅仅是“什么”和“怎么做”，还有“为什么”至关重要。我无法预测您运行发现命令时可能遇到的每一种可能结果，并提供输出为何重要的背景信息将帮助您在遇到本书未涵盖的“脱轨”异常情况时做出正确决策。

某些章节开头设有“Make the Call”部分，用于检查该章节内容与您防火墙配置的适用性，并建议您可以跳过该章节或花费大幅减少的时间阅读该章节。

除非另有说明，本书提供的命令在生产环境中运行应该是安全的，但您有责任跟踪修改了什么，以便在出现问题时能够快速更改回来。

