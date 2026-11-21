# Max Power 2020：Check Point 防火墙性能优化：Damon D. Welch-Abernathy（又名 PhoneBoy）序言





## 前言

漫长而奇异的旅程仍在继续。

我在以色列拉马特甘 Check Point Software Technologies 公司成立时，正在攻读计算机科学学士学位，并开始学习互联网知识。在大学期间，我维护了一个工程计算机实验室，里面有大约 30 台 Unix 工作站，全部直接连接到互联网并可从互联网访问。大学还有许多其他实验室，同样都可以从互联网访问。当然，今天没有人会理智地这样做，但那时候，谁在互联网上呢？有什么风险？

今天，在所有移动设备、台式机、笔记本电脑和天知道还有什么之间，我家里的计算能力比当年那台连接到互联网的旧计算机实验室还要大。事实上，任何拥有手机的人口袋里携带的计算能力和数据可能都比所有那些工作站加起来还要多！

我记得在旧的 Unix 工作站上看到第一个图形化网页浏览器时的情景。当时互联网上可用的内容真的不多，但这正是商业实体开始使用互联网之前。现在，我们可以从世界上几乎任何设备上进行网上银行、预订航班、叫出租车，以及更多操作！

更多的处理能力、更多的存储和更多的连接所创造的机会可以极大地改善我们的生活。它们也为罪犯创造了新的机会，罪犯会利用每一个可乘之机。网络安全比以往任何时候都更加重要，而我恰好在正确的时间出现在正确的地方，并于 1996 年与一家 Check Point 经销商一起从基层做起。

自 1996 年以来，发生了很多变化。随着组织以千兆比特（甚至不是兆比特或吉比特）的速度连接到互联网，他们开始在通用 Unix 工作站或 Windows NT 上实现防火墙。Check Point FireWall-1 产品运行在多种平台上。性能，不用说，并不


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





## 约定

本书假设您在防火墙上使用 Gaia 3.10 操作系统；Gaia 内核 2.6.18 在《Max Power》第二版中有所介绍。虽然我们希望查看的许多计数器和其他信息可以通过 clish 命令行界面获取，但通常我们将通过 bash Shell 使用专家模式命令来检查这些参数。

就防火墙硬件而言，本书中介绍的命令适用于 Check Point 设备系列 2200-26000（含）以及“裸金属”（即非虚拟化）开放硬件防火墙。本书中的优化步骤不专门适用于以下内容，但所介绍的总体原则大多数时候仍应适用：

- Azure/AWS/VSEC/Cloudguard IaaS 部署
- Crossbeam
- Embedded Gaia 600-1700 系列
- LTE/GX
- 运行 IPSO 的 Nokia IP 设备
- Sofaware/Edge 设备
- 41000-64000 型号及 Maestro
- VSX

关于 VSX 调优原则，Kaspars Ziebarths 在 CPX360 Vienna 2019 上发表了一篇名为“VSX Performance Optimization”的优秀演示文稿。可以在此访问：https://community.checkpoint.com/docs/DOC-3730。

虽然现在有些过时，Michael Endrizzi 创建了一门涵盖 VSX 调优的免费课程，内容非常详细且富有信息量。可以通过此链接访问：https://drezman.wordpress.com/2015/01/24/corexl-training-youll-love-the-price。

全书引用了 SecureKnowledge (SK) 文章，可供查阅更多信息。在每种情况下，都会提供 SK 编号（例如 sk131241）以及 SK 的标题。随着 Check Point 支持站点的发展，这些 SK 文章肯定可能会被删除、改版或合并。

如果您搜索特定的 SK 编号但已不存在，请尝试搜索所提供的 SK 文章标题。这希望能引导您找到所需内容的去向。

如果您阅读的是本书的电子 PDF 版本，SK 和 CheckMates 超链接是“热点”且可点击的；但请记住，并非所有 SK 文章都是公开的。如果在尝试访问超链接 SK 时收到错误消息，请使用您的 User Center 凭据登录 Check Point 网站并重试。SK 文章会不断更新。如果在运行发现命令时看到与本书中显示的内容不符的情况，可能需要查阅章节中引用的 SK 文章，以查看后续版本中是否有所变化。还请记住，第三版假设您运行的 Check Point 代码版本至少为 R80.30 且内核为 Gaia 3.10；在 Gaia 2.6.18 下以专家模式运行的命令输出可能与本书中显示的不同。

## 顺便一句

即使您碰巧通过 maxpowerfirewalls.com 以外的渠道获得本书的 PDF 副本（而非合法购买），我仍希望本书能帮助您和您的组织充分发挥 Check Point 防火墙的性能。没错，您没看错！我写这本书不是为了致富。本书的合法电子副本仅以一种格式分发：PDF。它没有烦人的数字版权管理 (DRM)；您可以在过去、现在和未来的所有设备上阅读本书，没有任何限制。

本书不是免费的；如果本书对您有所帮助（尤其是如果它帮您挽回了局面，或让您在客户、同事和/或管理层面前如明星般出色），我希望您能看到为自己和/或您的组织通过 maxpowerfirewalls.com 购买合法电子版或平装版的价值。谢谢！

## 关于作者

Timothy C. Hall, CISSP

Hall 先生从事计算机安全工作已有 25 多年，并自 1999 年起全职为美国科罗拉多前山脉沿线的组织提供安全咨询服务。他使用 Check Point 防火墙已有二十多年。Hall 先生持有科罗拉多州立大学计算机科学学士学位，并自 2003 年起持续教授 Check Point 防火墙课程。

作为 CheckMates 用户社区（community.checkpoint.com）中活跃度前十的参与者之一，拥有超过 1,400 篇帖子，Hall 先生经常将其专业知识用于解决全球 Check Point 管理员发布的问题。他还在 2018 年和 2019 年连续两年获得 CheckMates 用户社区颁发的“CheckMates 年度会员”荣誉，并且是每年各种 Check Point Experience 360 (CPX360) 会议的常驻演讲者。

## 致谢

特别感谢 **罗比·埃利奥特**，他是 Check Point 美国西部地区安全工程部 (SE) 主管。Robbie 是一位资深的 Check Point 人员，在 2006 年加入 Check Point 之前，他曾是最终用户和咨询工程师；加入 Check Point 后，他曾担任 SE、SE 经理、SE 主管，现任美国西部地区工程部主管。我与 Robbie 认识并合作了十多年，参与过大大小小的项目。感谢合作与思想分享，感谢他始终作为内容的良好倾诉对象。

同时感谢 **Check Point 研发部** 对本书部分内容进行技术准确性审阅。

# 第 1 章

# R80.30 简介与概念

> **安全**：它在自然界中不存在。没有哪种动物如此傲慢，以至于会觉得自己完全安全，只有人类相信他们可以通过设计与技术获得有保障的幸福……有些人甚至对此深信不疑。
> 
> - 吉姆·普罗菲特，系列 *Profit*，集数 “Security”

## 简介

性能调优并非一门精确的科学。事实上，这一过程常被称为性能调优的“艺术与科学”。在每一章中，首先会探讨即将要检查内容的背景。我承诺只提供手头任务所需的背景知识，而不会涉及晦涩或深奥的领域。如果您遇到本书未涵盖的情况，这些背景信息至关重要。有了必要的基础和背景，您希望能够就如何处理自己的发现做出明智的决定。

在许多章节中，下一节“发现与分析”将始终以一系列我们将在防火墙专家模式提示符下运行的快速命令开始。除非另有说明，这些命令在生产环境中运行应该是安全的。理想情况下，您应在防火墙最繁忙的时段运行其中大部分命令，并在高可用性 (HA) 配置中从活动集群成员运行；我们将在本章后面讨论如何确定防火墙最繁忙的时段。

通常建议仅实施特定章节的更改，然后在继续进行配置调优的下一章（或相关 OSI 层）之前重新评估系统的运行情况。当您调整防火墙的较低层时，这些较低层现在正常运行的情况，实际上可能会加剧较高层中出现的任何性能问题。本书中的方法论旨在避免将问题推回到您正在工作的较低层之下。

如果发生这种不幸情况，较高层所做的调优更改似乎对性能没有任何有意义的影响，因为实际问题出在较低层。出于同样的原因，我不建议尝试跳过章节，除非该章节的“决策要点”部分建议如此；如果网络级问题正在阻碍性能，您可以调整 CoreXL 和 SecureXL 直到脸都气青，但似乎毫无帮助。说这种情况令人沮丧是极其轻描淡写的说法。请按顺序遵循本书中的程序和章节，因为这些技巧对我很有帮助。

## 背景：Check Point 历史与架构

Check Point 于 1993 年开始提供防火墙软件，直到五年后的 1998 年，Check Point 防火墙的最终用户才被要求提供运行 Check Point 防火墙软件所需的硬件和操作系统。这导致 Check Point 的解决方案被称为“基于软件”的防火墙，而与思科和 Juniper 提供的防火墙相比，后者仍然作为硬件、操作系统和防火墙软件的单一集成包“全包式”销售。

虽然 Nokia 和 Check Point 本身分别于 1998 年和 2007 年开始提供一站式硬件解决方案，但在许多方面，Check Point 的核心仍然是基于软件的防火墙。Check Point 销售各种防火墙设备，从非常小的 SOHO 设备一直到能够传输数百 Gbps 数据的机箱式系统。使用所谓的“开放硬件”（例如 Dell 或 HP 服务器）作为防火墙仍然受到支持，但当今绝大多数新的 Check Point 防火墙安装都由 Check Point 制造的防火墙设备组成。





防火墙的操作系统（Gaia 内核版本 3.10 – 基于 Red Hat Enterprise Linux 7）与实际的 Check Point 防火墙检测代码（INSPECT & SecureXL）之间仍然存在清晰且易于观察的界限。在 Cisco 和 Juniper 等解决方案中，这种界限就不那么清晰了，因为它们向最终用户隐藏了操作系统的大部分内部细节。幸运的是，Check Point 不会向其防火墙管理员隐藏其内部细节，许多 Linux 实用程序和工具的全部功能都可供我们使用，这非常方便。因此，本书中详细介绍的许多技术（尤其是早期章节中的技术）也适用于大多数通用 Linux 系统。

## Gaia 3.10 内核更新

Check Point 版本 R80.30 提供了使用随 Gaia 内核 3.10 一起提供的 Red Hat Enterprise Linux (RHEL) 版本 7 发行版的选项，这取代了 Gaia 近 10 年来使用的基于 RHEL5 的旧 2.6.18 内核。预计未来版本的 Check Point 防火墙代码将需要使用新的 3.10 内核；安全管理服务器 (SMS) 和多域服务器 (MDS) 自版本 R80.20 起已默认使用 3.10 内核。本书将仅涵盖 Gaia 内核 3.10，虽然这里介绍的许多命令可能在旧的 2.6.18 内核上也能正常工作，但输出和结果的解释会略有不同。

## 提示：调整 Gaia 内核变量

许多 SecureKnowledge 文章建议修改各种内核变量的默认值，以纠正防火墙上的功能或其他类型问题。可能会修改的典型文件如下：

- $FWDIR/boot/modules/fwkern.conf
- $FWDIR/boot/modules/vpnkern.conf
- $PPKDIR/boot/modules/simkern.conf

进行必要的修改后，必须重新启动系统才能使变量更改生效，除非该值已通过 fw ctl set int 命令直接“写入”正在运行的内核。但是请记住，如果这些文件中的某一行存在语法错误，则错误后的所有变量设置都将被忽略。示例：

```
Variable1=1
Variable2=0
#Variable3=1
Variable4=255
Variable5=1
```

在这些文件中，使用井号（“#”）注释掉一行是无效的，并构成语法错误。变量 3、4 和 5 的设置将被静默忽略并保留其原始默认值。还请记住，如果防火墙进行升级，对这些文件所做的任何手动更改都可能会丢失。有关更多详细信息，请参阅以下 SK：sk106309: 配置在 $FWDIR/boot/modules/fwkern.conf 文件中的某些内核参数值未应用 和 sk26202: 更改 Check Point 安全网关的内核全局参数。

## 你的好朋友：GA Jumbo 热修复累积包

在排查防火墙性能问题时，我再怎么强调确保您使用最新的 Generally Available (GA) Jumbo Hotfix Accumulator (HFA) 的重要性都不为过。各种 Jumbo Hotfix Accumulator 已修复了成百上千种不同的性能问题。很少有事情比在辛苦工作数小时（甚至数天或数周）后隔离出一个棘手的防火墙性能问题，却发现该性能问题已被 Check Point 发现并修复更令人沮丧的了。

在我看来，只要最新的 GA Jumbo HFA 版本已连续可用至少 2 周，预先安装它就值得�这个风险。虽然我在安装 GA 版本时运气不错，但我见过某些被指定为“GA”的 Jumbo HFA 被突然撤回并替换为新版本号的情况。你大概可以猜到发生这种情况的原因，只要 GA Jumbo HFA 版本已连续可用 2 周，我认为 GA 版本安装起来相当安全。Jumbo HFA 可以通过 Check Point Upgrade Service Engine (CPUSE) 从 clish 命令行 shell 或 Gaia Web 界面轻松安装，如下所示：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_35_0.png)

图 1-1：使用 CPUSE 安装 Jumbo HFA

还有“持续”版本的 Jumbo HFA，但我使用那些版本的运气不太好。通常我不建议在防火墙上安装持续版本的 Jumbo HFA，除非它包含一个非常特定的修复程序来解决您当前遇到的关键问题，并且该所需修复程序尚未在 GA 版本中提供。持续版本 _不_ 应预先安装，通常只能在 Check Point TAC 的协助下获得。有关 Jumbo Hotfix Accumulator 的更多信息，请参见：sk98028: Jumbo Hotfix Accumulator FAQ。

最后，确保您始终运行最新版本的 SmartConsole GUI 软件可能会有所帮助，因为最近有许多修复和增强功能，详情请见：sk153153: R80.30 SmartConsole Releases。在付印时，SmartConsole GUI 软件没有自动更新机制，因此由您负责手动保持软件更新。

## 方法论

我们将采用自下而上的方法，确保防火墙的较低 OSI 层能够干净高效地传输数据包，然后再尝试对较高层进行任何调优操作。随着您对防火墙性能调优越来越熟悉并积累故障排除经验，您最终可能能够“稍微跳过”一些内容，而不必严格按照本书中呈现的主题顺序进行。但是，如果您是 Check Point 的新手，我强烈建议不要这样做。

## 延迟与丢包

在调优过程中，必须始终确定一个关键因素：不可接受的防火墙性能是由数据包转发的过度（或高度可变）延迟引起的，还是纯粹的数据包丢失？数据包延迟和丢失是各种可能发生的条件的最终结果（并不一定总是在防火墙上）；以下是我们将在本书中涵盖的该领域某些主题的非常高级别的概述：

- **持续过度延迟**：防火墙 CPU 过载，网络链路带宽饱和，持续高新连接速率，面向带宽的 DoS 攻击
- **高度可变延迟（抖动）**：大象流（又称重连接，将在第 12 章中介绍），防火墙内存不足，面向连接速率的 DoS 攻击
- **数据包丢失**：防火墙硬件 NIC 缓冲区溢出 (RX-OVR)，环形缓冲区丢失/丢弃 (RX-DRP)，损坏的帧 (RX-ERR)，NIC 不稳定

从性能角度来看，数据包丢失往往是最具破坏性的，但不要低估不一致的数据包传输延迟（抖动）对网络性能的影响。传统上，抖动最影响语音和视频等实时流媒体应用程序，但过度抖动可能会混淆 TCP 的拥塞控制机制，并严重降低 HTTP 和 FTP 等非流媒体协议的网络性能。

一个很好的技巧可以帮助您确定特定网络路径是遇到延迟还是丢包，即使用 `ping` 命令发送超大测试数据包，这类数据包擅长激怒任何潜在的网络问题，从而使问题更加明显且更容易识别：

```
Gaia/Linux: ping -s 1400 129.82.102.32
Windows: ping -l 1400 129.82.102.32
```

更棒的是，hping 和 hping2 命令默认包含在防火墙使用的 Gaia 3.10 操作系统中。这些工具可用于发送大量流量以帮助加剧各种网络问题并使其更容易定位，还具有许多其他有用功能，例如构建任意数据包和对接收到的响应数据包进行详细分析。如果您从未听说过这些免费的 Linux 工具，那么花时间了解它们并将其添加到您的故障排除工具箱中绝对值得。

## 有用的与性能相关的 CheckMates 社区工具

对于那些希望直接深入而不详细阅读本书的人，CheckMates 社区成员和 Check Point 创建了各种有用的“快捷方式”工具：

## “超级七项”性能评估命令

在诊断 CheckMates 用户发布的防火墙性能问题时，常见的建议是运行“超级七项”性能评估命令并发布输出。本书后面将介绍所有七个命令，以及



如何分析它们。Rick Hoppe 创建了一个 shell 脚本，可自动运行“超级七”命令，报告输出，并甚至提供《Max Power》第二版的页码参考以供进一步研究和分析。s7pac 工具可在 CheckMates 这里找到：Super Seven Performance Assessment Commands (s7pac)。

## 常用 Check Point 命令 (ccc)

如果你对 Check Point 还比较陌生，并且总是努力记住某个特定命令或其有效参数，CheckMates 用户 Danny Jung 正好有适合你的工具。ccc 是一个菜单驱动的 shell 脚本，允许防火墙管理员快速定位所需命令并执行；该工具中可用的许多命令都与性能相关。这个获奖工具可在 CheckMates 这里找到：常用 Check Point 命令 (ccc)。

## Check Point 提供的有用性能相关工具

### healthcheck.sh

虽然我仍然认为 Check Point 管理员有必要熟悉评估防火墙性能所需的所有底层命令，但 Check Point 的 Nathan Davideau 提供了一个名为 healthcheck.sh 的优秀工具：sk121447：如何对基于 Gaia 的系统进行自动化健康检查。执行时，此脚本会检查 Gaia 系统（无论是防火墙还是安全管理服务器），并突出显示可能对性能产生不利影响的区域以及许多其他系统健康相关问题，其中一部分示例如下所示：

```
[Expert@gw-34149F:0]# ./healthcheck.sh
Current Script Version: 7.08 12-13-2019
Hostname: gw-34149f
```

| 类别 | 标题 | 结果 |
| :--- | :--- | :--- |
| 系统 | 运行时间 | 信息 |
| 系统 | 操作系统版本 | 正常 |
| NTP | NTP 守护进程 | 警告 |
| 磁盘空间 | 可用磁盘空间 | 正常 |
| 内存 | 物理内存 | 正常 |
| 内存 | 交换内存 | 正常 |
| 内存 | 哈希内核内存 (hmem) | 正常 |
| 内存 | 系统内核内存 (smem) | 正常 |
| 内存 | 内核内存 (kmem) | 正常 |
| 内存 | 内存 30 天平均值 | 正常 |
| 内存 | 内存 30 天峰值 | 正常 |
| CPU | CPU 空闲率 | 正常 |
| CPU | CPU 用户率 | 正常 |
| CPU | CPU 系统率 | 正常 |
| CPU | CPU 等待率 | 正常 |
| CPU | CPU 中断率 | 正常 |
| CPU | CPU 30 天平均值 | 正常 |
| CPU | CPU 30 天峰值 | 警告 |
| 接口统计 | 接收错误 | 正常 |
| 接口统计 | 接收丢弃 | 正常 |
| 接口统计 | 接收丢失错误 | 正常 |
| 接口统计 | 接收溢出 | 正常 |
| 接口统计 | 发送错误 | 正常 |
| 接口统计 | 发送丢弃 | 正常 |
| 接口统计 | 发送载波错误 | 正常 |
| 接口统计 | 发送溢出 | 正常 |
| 连接表 | 峰值连接数 | 正常 |
| | 当前连接数 | 正常 |
| | NAT 连接数 | 警告 |
| ClusterXL | 集群状态 | 警告 |
| | 问题通知 | 正常 |
| | 同步状态 | 警告 |
| | 同步接口数量 | 警告 |
| | 集群故障转移 | 正常 |
| SecureXL | SecureXL 状态 | 警告 |
| | 激进老化 | 正常 |
| CoreXL | CoreXL 状态 | 正常 |
| | SND/FW 核心重叠 | 正常 |
| | SND/FW 核心分布 | 正常 |
| | SND 核心分布 | 正常 |
| | 动态分发器 | 正常 |
| 日志 | 本地日志 | 正常 |

图 1-2：healthcheck.sh 示例输出 1/2

## 健康检查摘要报告

### 系统

运行时间检查信息：
系统在上周内已重新启动。
如果系统不是手动重新启动的，请查看“/var/log/messages”文件（如果它们未滚动）。

### NTP

NTP 守护进程：无法与 NTP 守护进程通信。

### cpsizeme

如果未来有防火墙硬件更换项目，Check Point cpsizeme 工具在确定需要购买多大规模的防火墙设备时非常有帮助。有关更多详细信息，请参见 sk88160：Check Point 性能调整实用程序。

### cpview

如果你不熟悉这个惊人的实用程序，那么你现在就需要深入熟悉它。这个多功能工具可用于防火墙或 SMS/MDS，以实时和过去 30 天内探索各种统计信息，其中许多与性能直接相关。如果你以前从未运行过 cpview 工具，请在第一次看到 cpview 的基于文本的全屏字符用户界面 (CHUI) 时抵住想笑的冲动，它让人联想到 Windows 之前 80 年代和 90 年代的“绿屏”显示。

当你看到可用的大量有用信息时，你会很快停止笑。cpview 默认在所有基于 Gaia 的 Check Point 产品上安装并受支持（最近添加了对在 SMS/MDS 上使用 cpview 的支持），并且它会自动保留 30 天的可浏览历史记录。cpview 工具将在本书中频繁引用；有关更多信息，请参见以下内容：sk101878：CPView 实用程序。

### fw monitor 和 cppcap

长期以来，在 Check Point 防火墙上进行数据包捕获的推荐工具始终是 fw monitor，但在过去，它受到一个明显限制的制约：无法成功捕获由 SecureXL 加速的流量。我很高兴地报告，在 R80.20 Jumbo HFA Take 73 及更高版本（包括 R80.30+）中，fw monitor 现在默认能够捕获所有处理路径中的流量，包括 SXL/加速路径，而无需禁用 SecureXL。此外，还引入了一种用于捕获的新简化语法，请比较捕获所有 ICMP 流量的旧语法和新语法：

- fw monitor -e "accept icmp;"
- fw monitor -F "0,0,0,0,1"

关于数据包捕获能力这一重大变化的更多背景信息，可以在以下 SK 中找到，特别是在引用版本 R80.20 时：sk30583：什么是 FW Monitor？有时为 fw monitor 找出正确的过滤表达式可能有点棘手；CheckMates 用户 Danny Jung 创建了一个名为“FW Monitor SuperTool”的出色“单行”实用程序，可帮助你构建所需的过滤语法。它可在 CheckMates 这里找到：FW Monitor SuperTool。cppcap 是 Check Point 引入的相对较新的工具，旨在缓解使用 tcpdump 工具（当然仍然受支持）时有时会产生的高 CPU 负载。不幸的是，在出版时，cppcap 不支持与 Gaia 3.10 内核一起使用，有关更新请参见此处：sk141412：运行 tcpdump 会导致 CPU 使用率高 - 介绍 cppcap。

虽然在排查某些性能问题（尤其是应用程序级别）时，进行基于防火墙的数据包捕获当然很有用，但这个话题相当深入，超出了本书的范围。

## Check Point 性能测试结果：5600 型号

虽然 Check Point 通常不会发布其各个防火墙设备的性能测试方法论，但这里有一个值得一读的显著例外，以便熟悉本书将探讨的一些术语和概念：sk121256：5600 设备性能测试 RO。

## 性能测试环境设置

一般来说，你的测试工作站应尽可能靠近防火墙，以尽量减少内部网络的影响，如图所示：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_43_0.png)

图 1-4：测试工作站设置

理想情况下，你的测试工作站距离防火墙内部接口（大部分内部流量到达的地方）最多只有一个路由器跳数。虽然可以使用互联网速度测试网站（Comcast 的速度测试 [https://speedtest.xfinity.com/] 是我目前的最爱——我看到该工具可以轻松推送 900Mbps 下行和超过 800Mbps 上行），但你可能希望在防火墙外部接口连接的网络上设置自己的测试服务器，如上图所示。有一个名为 iPerf (https://iperf.fr) 的优秀免费工具，可用于测试工作站和测试服务器，以通过防火墙生成网络负载。互联网速度测试受互联网变化性的影响，可能无法提供像你自己的 iPerf 设置那样一致的结果。

## 发现

如前所述，希望你通过防火墙在测试工作站和速度测试服务器之间有短路径。你需要发现从测试工作站通过内部网络、通过防火墙，最后到达互联网测试服务器的交换和路由路径。可以使用 traceroute/tracert 命令识别逻辑路径，该命令将显示路径中的所有第 3 层路由器。Windows 中另一个有用的命令是 pathping；它是 traceroute 的增强版本，会向其发现的每个跳点发送大量流量，以查看该特定跳点是否是导致过度数据包延迟或丢失的罪魁祸首：



```
C:\>pathping -n 4.2.2.2

Tracing route to 4.2.2.2 over a maximum of 30 hops

  0  10.30.11.222
  1  10.30.11.254
  2  10.30.11.254
  3  205.214.4.1
  4  205.214.4.53
  5  *    4.53.14.89
  6  *    4.69.145.139
  7  4.2.2.2

Computing statistics for 175 seconds...
              Source to Here   This Node/Link
Hop  RTT    Lost/Sent = Pct  Lost/Sent = Pct  Address
  0  0ms     0/ 100 =  0%     0/ 100 =  0%  10.30.11.222
                                 0/ 100 =  0%
  1  0ms     0/ 100 =  0%     0/ 100 =  0%  10.30.11.254
                                 0/ 100 =  0%
  2  0ms     0/ 100 =  0%     0/ 100 =  0%  10.30.11.254
                                 0/ 100 =  0%
  3  0ms     0/ 100 =  0%     0/ 100 =  0%  205.214.4.1
                                 0/ 100 =  0%
  4  0ms     0/ 100 =  0%     0/ 100 =  0%  205.214.65.5
                                 0/ 100 =  0%
  5  28ms    0/ 100 =  0%     0/ 100 =  0%  4.53.14.89
                                 0/ 100 =  0%
  6  ---   100/ 100 =100%  100/ 100 =100%  4.69.145.139
                                 0/ 100 =  0%
  7  15ms    0/ 100 =  0%     0/ 100 =  0%  4.2.2.2

Trace complete.
```

### 图 1-5：Windows pathping 命令示例

如果防火墙跃点在 traceroute/pathping 输出中显示为星号（** *），则在安全策略中从测试工作站 IP 地址向防火墙对象本身允许服务“Any”会很有帮助。此规则需要是规则基中最早的规则之一，并置于防火墙隐匿规则之前。使用 netstat -rn 命令（适用于 Gaia 和 Windows）也有助于确定路由路径。

确定第 2 层交换路径稍微困难一些，可能需要追踪电缆。如果您在网络中使用 Cisco 交换机，可以从防火墙使用以下命令嗅探并解码连接到防火墙的交换机上的 Cisco Discovery Protocol (CDP) 帧：

```
tcpdump -vn -s 1500 -i (interface) 'ether[20:2] == 0x2000'
```

```
# tcpdump -vn -s 1500 -i Mgmt 'ether[20:2] == 0x2000'
03:57:11.920646 CDPv2, ttl: 180s, checksum: 692 (unverified), length
Device-ID (0x01), length: 7 bytes: 'Switch0'
Version String (0x05), length: 189 bytes:
Cisco IOS Software, C3550 Software (C3550-IPSERVICESK9-M),
Version 12.2(44)SE6, RELEASE SOFTWARE (fc1)
Copyright (c) 1986-2009 by Cisco Systems, Inc.
Compiled Mon 09-Mar-09 20:28 by gerendy
Platform (0x06), length: 17 bytes: 'Cisco WS-C3550-48'
Address (0x02), length: 13 bytes: IPv4 (1) 10.30.11.200
Port-ID (0x03), length: 16 bytes: 'FastEthernet0/10'
Capability (0x04), length: 4 bytes: (0x00000029) Router,
L2 Switch, IGMP snooping
Protocol-Hello option (0x08), length: 32 bytes:
VTP Management Domain (0x09), length: 14 bytes: 'shadowpeak.com'
Native VLAN ID (0x0a), length: 2 bytes: 11
Duplex (0x0b), length: 1 byte: full
AVVID trust bitmap (0x12), length: 1 byte: 0x00
AVVID untrusted ports CoS (0x13), length: 1 byte: 0x00
Management Addresses (0x16), length: 13 bytes:
IPv4 (1) 10.30.11.200
```

### 图 1-6：CDP 流量的 tcpdump 解码

从测试工作站，您可以在 Wireshark 中执行类似操作。在网络接口上启动捕获，并使用以下过滤器：

```
eth.dst == 01:00:0c:cc:cc:cc
```

![](img/5214c9d373b0b50ce0e82c177e1d30e2_47_0.png)

### 图 1-7：CDP 流量的 Wireshark 解码

CDP 流量应能提供足够的信息来识别本地连接的交换机。请记住，根据您的网络架构，测试工作站与防火墙之间的路径上可能有许多其他交换机；您需要全部发现它们。如果它们是 Cisco 交换机且您可以获得命令行访问权限，运行 Cisco IOS 命令 show cdp neighbors 对识别相邻交换机很有帮助。

根据您环境中使用的网络设备供应商（及版本），它们可能使用 IEEE 802.1AB 链路层发现协议 (LLDP) 而非 CDP。Cisco 命令 show lldp neighbors 对识别相邻交换机很有帮助；使用此命令查看和解码 LLDP 流量：

```
tcpdump -vn -s 1500 -i (interface) ether proto 0x88cc
```

为将来参考，绘制测试路径中所有设备的简要图表，因为您稍后会用到它。无需精美或好看。

## 网络设备运行状况检查

现在您已发现网络测试路径中所有中间设备（可能包括路由器、交换机、其他供应商的防火墙以及内联设备，如 IPS 和 Web 过滤器），是时候评估它们的运行状况了。此过程会因涉及的供应商而异，但中间设备通常是某种 Cisco 设备，或运行 Linux OS 变体的设备。将包含针对这两类常见设备的特定命令；如果您没有这些设备的管理访问权限，可能需要请网络团队中的某人为您运行这些命令。在评估网络设备运行状况时，有五个基本方面需要查看：

- CPU 负载（Cisco: show proc cpu; Linux: top, sar）
- 可用内存或不足（Cisco: show proc mem; Linux: free -m, top）
- 网络接口错误，例如 CRC/帧错误以及接口崩溃或重置。不要忘记检查网络流量的入方向接口（即 traceroute/tracert 中会显示的接口）和出方向接口。（Cisco: show interface 并查看“input error”、“output error”和“carrier transitions”计数器；Linux: netstat -ni 并查找 RX-ERR/RX-OVR；ifconfig (interface) 并检查“carrier”值）
- 网络缓冲区处理错误 - 不要忘记检查网络流量的入方向接口（即 traceroute/tracert 中会显示的接口）和出方向接口。（Cisco: show buffers 并查找 misses；Linux: netstat -ni 并查找 RX-DRP）
- 设备运行时间，以防设备不稳定或不断崩溃（Cisco: show version; Linux: uptime）

任何错误计数器非零（尤其是持续递增）、CPU 负载长期处于高利用率、可用内存异常低或运行时间可疑地短的设备，都应在开始对防火墙进行调优之前进行调查并尽可能纠正。您可能刚刚发现了主要的网络性能问题，而这一次防火墙并非完全要承担责任！太棒了！

## 监控模块是否存在？

您的安全管理服务器 (SMS) 或多域服务器 (MDS) 许可证中是否包含监控模块 (CPSB-MNTR)？如今，几乎所有新的 SMS 和 MDS 许可证捆绑包都包含监控模块许可证，但一些旧捆绑包可能不包含。最简单的判断方法是启动 SmartView Monitor GUI 应用程序。在 SmartConsole 中，选择 R80+ SmartConsole 中的“Tunnel & User Monitoring”链接，如下所示：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_50_0.png)

### 图 1-8：从 R80+ SmartConsole 调用 SmartView Monitor

现在查看 SmartView Monitor 显示的类别：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_51_0.png)

### 监控模块

### 无监控模块

### 图 1-9：监控模块附加报告

如果存在监控模块许可证，SmartConsole 可以通过右键单击“网关和服务器”选项卡上的防火墙对象并选择“Monitor”，直接提供与 SmartView Monitor 相同的流量/系统计数器功能。在需要时，将为 SmartView Monitor 缺失的任何功能提供命令行替代方案，但在 SmartConsole 或 SmartView Monitor 中以图形方式访问这些数据要方便得多。另一种选择是联系您的 Check Point 经销商，申请一个 30 天评估许可证，该许可证将启用增强的 SmartView Monitor 报告。一旦评估许可证正确关联，SmartView Monitor 的完整报告功能即可供您使用。如果您的预算中有一些年末剩余资金，我的首要建议始终是，如果您还没有监控模块，就购买它，因为其图表功能使性能故障排除容易得多。





## 确定一天中最繁忙的时段

一般而言，我们希望在防火墙最繁忙的时段以及（如果启用了高可用性）在活动集群成员上分析性能并运行各种命令。虽然可以使用第 13 章中详细介绍的 `sar` 和 `cpview` 等工具事后调查性能问题，但如果以历史模式使用这些工具，可用的粒度将大大降低。

如果您拥有监控 blade，确定一天中最繁忙的时段将非常简单；从 SmartConsole 网关与服务器选项卡...设备与许可信息屏幕，或在 SmartView Monitor GUI 左侧，选择系统计数器...防火墙历史记录报告。选择要检查的网关，报告出现后，将时间范围选择为“上周”。记下防火墙一天中最繁忙的时段。对于许多组织来说，这通常是在上午，以及午餐后立即。另一个非常繁忙的时期可能是每晚备份流量穿过防火墙时。

如果您没有监控 blade，请在防火墙上运行 `sar -u` 命令：

```
[Expert@gw-34149f:0]# sar -u
Linux 3.10.0-693cpx86_64 (gw-34149F) 12/01/19 _x86_64_ (8 CPU)

00:00:01     CPU    %user     %nice   %system  %iowait    %steal    %idle
00:10:01     all    0.02      0.00    0.08     0.00      0.00     99.90
00:20:01     all    0.02      0.00    0.08     0.00      0.00     99.90
00:30:01     all    0.02      0.00    0.08     0.00      0.00     99.90
00:40:01     all    0.02      0.00    0.09     0.00      0.00     99.88
00:50:01     all    0.02      0.00    0.08     0.00      0.00     99.90
01:00:01     all    0.02      0.00    0.08     0.00      0.00     99.90
01:10:01     all    0.02      0.00    0.08     0.00      0.00     99.90
01:20:01     all    0.02      0.00    0.08     0.00      0.00     99.90
01:30:01     all    0.02      0.00    0.08     0.00      0.00     99.90
01:40:01     all    0.02      0.00    0.09     0.00      0.00     99.89
01:50:01     all    0.02      0.00    0.08     0.00      0.00     99.90
02:00:01     all    0.02      0.00    0.08     0.00      0.00     99.90
02:10:01     all    0.02      0.00    0.08     0.00      0.00     99.90
02:20:01     all    0.02      0.00    0.08     0.00      0.00     99.90
02:30:01     all    0.02      0.00    0.08     0.00      0.00     99.90
02:40:01     all    0.02      0.00    0.08     0.00      0.00     99.90
02:50:01     all    0.02      0.00    0.08     0.00      0.00     99.90
03:00:01     all    0.02      0.00    0.08     0.00      0.00     99.90
03:10:01     all    0.02      0.00    0.09     0.00      0.00     99.90
03:20:01     all    0.02      0.00    0.08     0.00      0.00     99.90
03:30:01     all    0.02      0.00    0.09     0.00      0.00     99.90
03:40:01     all    0.02      0.00    0.09     0.00      0.00     99.90
03:50:01     all    0.02      0.00    0.08     0.00      0.00     99.90
04:00:01     all    0.02      0.00    0.08     0.00      0.00     99.90
04:10:01     all    0.02      0.00    0.08     0.00      0.00     99.90
04:20:01     all    0.02      0.00    0.08     0.00      0.00     99.90
04:30:01     all    0.02      0.00    0.08     0.00      0.00     99.90
04:40:01     all    0.02      0.00    0.08     0.00      0.00     99.90
```

图 1-10：sar 命令示例

sar 命令将每 10 分钟报告当天的 CPU 利用率；查看空闲百分比，并记下到目前为止今天的最低值。取当前日期，减去 1（例如，如果日期是 4 月 08 日，则减去 1 得到 07），并运行命令 sar -u -f /var/log/sa/sa07（如果日期是单个数字，不要忘记前导零）。对过去 7 天重复此过程。希望您应该开始看到一天中最繁忙时段的模式。记下它们以备将来参考。

确定一天中最繁忙时段的另一种方法是使用 cpview -t 以历史模式调用 cpview，进入“CPU”屏幕，然后使用“-”和“+”键在时间中前后移动，如下所示。cpview 的历史模式将在第 13 章中进一步介绍。

```
CPVIEW.CPU            02Dec2019 11:55:00
[02Dec2019 11:55:00] HISTORY. Use [-],[+] to change times
Overview SysInfo Network CPU I/O Software-blades >>
Overview Top-Protocols Top-Connections
Host
CPU:
```

| CPU | 用户 | 系统 | 空闲 | I/O 等待 | 中断 |
|---|---|---|---|---|---|
| 0 | 0% | 0% | 0% | 0% | 0 |
| 1 | 0% | 0% | 0% | 0% | 0 |
| 2 | 0% | 0% | 0% | 0% | 0 |
| 3 | 0% | 0% | 0% | 0% | 0 |
| 4 | 0% | 0% | 0% | 0% | 0 |
| 5 | 0% | 0% | 0% | 0% | 0 |
| 6 | 0% | 0% | 100% | 0% | 6 |
| 7 | 0% | 0% | 0% | 0% | 8 |

图 1-11：使用 cpview 确定防火墙最繁忙时段

## R80.30 简介与概念：要点

- 强烈建议在您的防火墙和安全管理服务器上安装最新的一般可用 (GA) Jumbo 修复程序累积包。
- 请记住，网络性能不佳通常由过度（或高度可变）的数据包延迟和/或数据包丢失引起。
- 来自 CheckMates 用户社区和 Check Point 的众多有用的性能相关工具（ccc、healthcheck.sh 等）可供下载。
- 充分记录您将用于性能测试的网络路径。
- 检查网络测试路径中的每个跳点，查找过度的 CPU 负载、可用内存不足、网络接口错误、网络缓冲区处理错误以及无法解释的崩溃/重启。
- 强烈建议使用监控 blade 来简化防火墙性能故障排除。
- 可以使用 SmartConsole 网关与服务器选项卡、SmartView Monitor、sar -u 命令以及历史模式下的 cpview 来确定防火墙一天中最繁忙的时段。

# 第 2 章

# 第 1 层和第 2 层性能优化

> 计算机编程中有一种称为“无限循环”的结构，它使计算机能够做其他任何物理机器都无法做到的事情——即不疲倦地永久运行。同样，它不知道疲惫，也不知道自己错了，并且可以不断重复做错事而不感到疲倦。
> >
> > - John Maeda

## 背景

在本章中，我们将检查与您网络的物理（OSI 第 1 层）和数据链路（OSI 第 2 层）部分相关的元素（包括防火墙本身）。但您可能会说，等等，这本书应该是关于防火墙性能优化的吗？当然是的，但如果底层物理网络丢失或损坏帧，防火墙的性能肯定会受到影响。您可能非常确定您的网络运行正常。但事实真的是这样吗？也许您从早已离职的前员工那里继承了防火墙和相关网络。也许另一支员工团队自己管理网络，而您只能接触防火墙。也许网络架构已经进行了重大更改，自更改以来，没有人检查过网络各个组件的运行情况。

我们将尽可能从防火墙和测试工作站进行发现，但根据您网络的复杂程度，您几乎肯定需要对网络中可管理的交换机和路由器进行命令行访问，以确保它们运行正常。或者，如果另一个人或团队管理您的网络基础设施，您可能需要他们为您运行列出的命令并提供输出。

## 发现

以专家模式登录您的防火墙。

**问题：** 您的防火墙上有哪些接口？

**答案：** 运行 `ifconfig -a`（除非您正在主动运行 `tcpdump`，否则确保任何接口上都不出现 PROMISC 标志）

**问题：** 您在所有接口上使用什么类型的 NIC 硬件？

**答案：** 运行以下命令：

```
ls -1 /sys/class/net | grep -v ^lo | xargs -i ethtool -i {} | grep driver
```

（注意：ls 命令后的选项是数字 1）





```
[Expert@FW0:0]# ls -1 /sys/class/net | grep -v ^lo | xargs -I {} ethtool -i {} | grep driver
driver: igb
driver: igb
driver: igb
driver: igb
driver: igb
driver: igb
driver: igb
driver: igb
driver: igb
driver: igb
driver: igb
driver: ixgbe
driver: ixgbe
driver: i40e
driver: i40e
driver: i40e
driver: i40e
driver: i40e
driver: i40e
driver: i40e
driver: i40e
driver: i40e
driver: i40e
driver: i40e
driver: i40e
driver: i40e
driver: i40e
driver: i40e
driver: i40e
```

图 2-12: 使用 ethtool 检查 NIC 驱动程序供应商

问题：您的 NIC 使用什么链路速度？

```
ls -1 /sys/class/net | xargs -i -t ethtool {} | grep -i speed
```

(注意：ls 命令后的选项是数字 1)

```
ls -1 /sys/class/net | xargs -i ethtool {} | grep -i speed
Speed: 1000Mb/s
Speed: 1000Mb/s
Speed: 1000Mb/s
Speed: 1000Mb/s
Speed: 1000Mb/s
Speed: 1000Mb/s
Speed: 1000Mb/s
Speed: 1000Mb/s
Speed: 1000Mb/s
Speed: 1000Mb/s
Speed: 1000Mb/s
Speed: 1000Mb/s
Speed: 1000Mb/s
Speed: 1000Mb/s
```

图 2-13: 显示所有网络接口的速度

问题：我的接口是否稳定，是否发生过载波器转换？

答案：运行 ifconfig -a | more。每个接口都有一个名为“carrier”的计数器，其值应为零：

```
[Expert@firewall:0]# ifconfig -a
eth0 Link encap:Ethernet HWaddr 00:0C:29:D0:BC:DA
inet addr:172.31.128.99 Bcast:172.31.128.255 Mask:255.255.255.0
UP BROADCAST RUNNING MULTICAST MTU:1500 Metric:1
RX packets:799844 errors:1 dropped:0 overruns:0 frame:0
TX packets:919880 errors:0 dropped:0 overruns:0 carrier:0
collisions:0 txqueuelen:1000
RX bytes:1070993267 (1021.3 MiB) TX bytes:81534121 (77.7 MiB)
Interrupt:75 Base address:0x2000
```

图 2-14: 使用 ifconfig 检测载波器转换

问题：是否有任何接口的 RX-OVR 或 RX-ERR 值非零？

答案：在防火墙的专家模式下运行 netstat -ni，并检查所有接口的 RX-OVR 和 RX-ERR 计数器。

问题：是否有防火墙接口使用非标准最大传输单元（MTU），即非 1500 的值？

答案：运行以下命令：

```
ifconfig -a | grep MTU | grep -v LOOPBACK | grep -v "MTU:1500"
```

## 首选 NIC 硬件：Intel 和 Mellanox

理想情况下，ethtool 命令显示您的防火墙使用全套 Intel NIC（驱动程序名称将为 e1000、e1000e、igb、i40e、i40evf、ixgbe 或 w83627）以及可能的 Mellanox NIC（驱动程序名称将为 mlx5_core、mlx_compat），这些是近期 Check Point 设备硬件上最常用的 NIC。只要您的防火墙运行的是最新的 Generally Available (GA) Jumbo Hotfix Accumulator，您的 NIC 将始终使用最新可用的受支持 NIC 驱动程序。旧版 NIC 驱动程序有时会导致防火墙出现性能和/或稳定性问题，尽管此类问题很少见。如果您不希望安装最新的 Jumbo Hotfix Accumulator，Check Point 技术援助中心 (TAC) 可以为您防火墙的版本提供最新的 NIC 驱动程序版本（以单个修复程序形式）。但是，如果您看到上述未提及的驱动程序名称怎么办？请参阅以下表格：

表 1: ethtool 显示的 NIC 驱动程序供应商摘要

| 驱动程序名称 | NIC 供应商 | 备注 |
|---|---|---|
| e1000, e1000e, igb, ixgbe, i40e, i40evf, w83627 | Intel | 建议加载最新 GA Jumbo Hotfix |
| mlx5_core, mlx_compat | Mellanox | 仅适用于较新设备的相对较新的 25/40Gbit+ 光纤卡 |
| bge, tg3 | Broadcom | 不建议用于生产流量 |
| be2net | Emulex | 不建议用于生产流量 |
| sk98lin | SysKonnect/Marvell | 已过时 |

## 不要这样做：Broadcom 和 Emulex NIC

如果您的防火墙 NIC 部分或全部由 Broadcom、Emulex 甚至非常老旧的 SysKonnect/Marvell 制造，那我有个坏消息要告诉您。每次处理这些品牌的 NIC 时，我都遇到了性能问题；出于这个原因，它们从未包含在较新的 Check Point 防火墙设备中。在涉及开放硬件防火墙的多次场景中，我将网络连接从这些糟糕的 NIC（通常集成在开放服务器主板上）转移到扩展插槽中添加的 Intel 品牌 NIC，并且即使不进行任何额外调优，性能也至少翻了一番。虽然本书中的调优原则仍然适用，但恐怕如果您的防火墙上使用的 NIC 品牌不是 Intel 或 Mellanox，您在性能方面将面临艰难的挑战。我甚至见过这种情况：这些其他 NIC 即使未使用（即 未配置，甚至未插入 NIC）也会降低性能，并且必须在服务器 BIOS 中禁用它们，因为存在某种总线竞争，才能从其他 Intel NIC 获得不错的性能！

如果您的开放硬件防火墙没有足够的空闲 NIC 端口供您的环境使用，并且您被迫使用非 Intel/Mellanox NIC，请仅将其用于防火墙集群同步或可能的防火墙管理；绝不要用于传输实际生产流量，因为性能几乎肯定会很糟糕。如果您必须使用它们，致电 Check Point TAC 获取您代码版本的最新 Broadcom 或 Emulex 驱动程序也是个好主意。如果可能，请坚持使用 Intel & Mellanox NIC！

## Mellanox NIC 固件更新

如果已经使用 Mellanox 25/40+ Gbps NIC 卡（尤其是即将首次部署它们），强烈建议更新卡的固件，以防止任何已知的性能或稳定性问题。请参阅：sk141812: 40GBE 和 100/25GBE 卡的固件更新修复程序。

## 注意：非标准防火墙接口 MTU

虽然在基于以太网的接口上使用非 1500 的 MTU 值绝非罕见，但在您的网络中需要注意这一点，因为它可能会在其他地方引起性能问题。使用 Jumbo 帧是需要将 MTU 值从标准值 1500 增加的一种情况。但是，如果此 MTU 值在贵组织内部网络中没有始终如一地使用，可能会导致大量 IP 分片。当然这并非世界末日，但 IP 分片和重新组装会造成额外的网络和防火墙开销，最好尽可能避免。

如果您在运行发现命令时检测到防火墙上正在使用非标准 MTU，目前无需采取任何操作；有关 SecureXL 的 IP 分片影响在第 7 章中介绍，IP 分片将在第 9 章讨论 IPSec VPN 性能时再次提及。

## Cisco Nexus 互操作性提示

作为一名多年来与各种 Cisco 设备打交道，并持有包括 CCNP 在内的许多 Cisco 相关认证的人，撰写本书这一节让我感到痛苦。不幸的是，Cisco 的 Nexus 产品尤其正在变得越来越挑剔，对默认能与之协同工作的第三方（即 非 Cisco）NIC 非常讲究。这导致了使用 Mellanox 等高级 NIC 的 Check Point 防火墙设备之间出现奇怪的稳定性和性能问题。这些通常是安装在最新 Check Point 设备扩展插槽中的 25Gbps 或更快的卡。

如果您将其中一张 Mellanox 卡连接到 Cisco Nexus 设备，并且在接口上看到载波器翻转，或者更糟的是它完全拒绝建立链路（我个人最喜欢的情况），您可能需要在 Cisco Nexus 侧运行以下命令才能使其正常工作并保持稳定：

- service unsupported-transceiver
- no lldp transmit
- no lldp receive

请参阅以下 SK 获取最新更新：sk117676: Gaia 是否支持链路层发现协议 (LLDP)？和 sk163267: 将 Intel X710 10G NIC 连接到 Cisco 5K 交换机时的 LLDP 问题。

此外，当连接到 Cisco 交换机端口时，我还见过一些相当奇怪的自动协商问题，其中 Check Point 接口必须手动设置为所需的最大速度，而不是默认的“Auto”设置。双工协商在 Gigabit Ethernet 规范中是强制性的，因此这样做不应导致



## 第 1 层和第 2 层性能优化

令人生畏的双工不匹配情况（本章后面将介绍），但硬编码接口速度仅应作为最后手段，如果您无法建立链接的话。

最后，某些设备（例如 Cisco Nexus 7000）会丢弃使用组播 MAC 地址的组播流量，如果它不同时也使用“传统”的 D 类组播 IP 地址（224.0.0.0-239.255.255.255），而这恰好是 ClusterXL 的默认行为。这种情况会导致 ClusterXL 中出现接口抖动并引起集群不稳定。请参阅以下 SK 以更改此行为：sk115142: 交换机丢弃。当 CCP 以组播模式工作时，Check Point CCP 数据包。

## NIC 卡插槽位置与性能

如果在 Check Point 设备或开放硬件防火墙中安装 NIC 卡，您可能有多个可用插槽可供选择，具体取决于防火墙的型号。一个长期存在的问题始终是：应以什么插槽顺序安装 NIC 卡以最大限度地提高防火墙的性能？不幸的是，这个问题很难回答，因为它高度依赖于系统的硬件和总线架构。关于此问题，sk98348: 最佳实践 - 安全网关性能 中有一些相当过时的笔记，此处完整引用如下：

- 如果使用带有多个 PCI 或 PCI-X 总线的主板，请确保每个网络接口卡安装在连接到不同总线的插槽中。
- 如果在只有两个 64 位/66 MHz PCI 总线的系统中使用超过两个网络接口卡，请确保使用率最低的卡安装在连接到同一总线的插槽中。

简短答案（依我之见）：NIC 卡本身的类型和质量（就其在与多队列配合使用时所支持的队列数量而言），以及它不是 Broadcom/Emulex 型号，似乎是最重要的因素。然而，在具有多个 CPU 插槽的防火墙上，每个可用的 NIC 扩展插槽仅连接到其中一个 CPU 插槽。如果可能，请尝试将 NIC 卡放置在直接连接到将为 SND/IRQ 职责分配其内核以服务 NIC 上所有端口的同一 CPU 插槽的扩展插槽中。

例如，26000 设备型号有 2 个 CPU 插槽，每个插槽有 18 个物理内核（如果启用 SMT/超线程，则每个 CPU 插槽有 36 个内核）。扩展插槽 1-4 似乎连接到 CPU 插槽 1，如果禁用 SMT，则对应物理内核 0-17，如果启用 SMT，则为内核 0-17 和 36-53。扩展插槽 5-8 似乎连接到 CPU 插槽 2，如果禁用 SMT，则对应物理内核 18-35，如果启用 SMT，则为内核 18-35 和 54-71。我承认，启用 SMT（默认设置）时这些内核编号配对看起来有点奇怪，有关这些相邻内核编号的计算说明，请参见第 6 章中的“分析：SMT/超线程”部分。

详细答案：知名 CheckMates 用户 Heiko Ankenbrand 在 HP 服务器上尝试了各种 NIC 插槽位置，发现整体性能差异微乎其微。您可以在此处阅读他详细的调查结果：CheckMates 上的 New! - R80.x 性能调优 — Intel 硬件。

## 帧生命周期中的一毫秒

在为网络性能调优防火墙之前，有必要基本了解 Gaia（基于 Red Hat Enterprise Linux）如何接收、处理和传输数据包。这已简化为我们调优工作所需了解的细节量，在确定这些阶段中哪一个失败并导致数据包丢失时，将多次引用。假设在本示例中，相关数据包是新连接的第一个数据包：

- **阶段 1：** 帧开始在线路上到达；NIC 检查传入帧上的目标 MAC 地址。如果目标 MAC 地址与 NIC 的匹配，或者目标 MAC 是广播/组播，或者 NIC 由类似 tcpdump 的数据包捕获实用程序设置为混杂模式，则 NIC 控制器将帧复制到 NIC 自身上的内置 RAM 的物理区域中。
- **阶段 2：** NIC 控制器向运行在 Gaia 操作系统内核中的 NIC 设备驱动程序发出信号，通过硬件中断 (hi) 从 NIC RAM 检索帧。
- **阶段 3：** NIC 内核驱动程序开始处理硬件中断，从 NIC 的硬件缓冲区检索帧，并对帧进行各种完整性检查。如果帧通过检查，它将帧放入主机 RAM 内存中称为“接收套接字缓冲区”的保留区域。
- **阶段 4：** NIC 驱动程序用描述符填充 RX 环形缓冲区槽，该描述符引用内存中新接收帧的位置。硬件中断处理完成。
- **阶段 5：** NIC 驱动程序与 CPU 调度软中断 (si/SoftIRQ)，以便在 CPU 有空时通过 RX 环形缓冲区检索帧。
- **阶段 6：** 稍后，CPU 开始 SoftIRQ 处理并查看环形缓冲区。如果存在描述符，CPU 将从关联的接收套接字缓冲区检索帧，清除环形缓冲区中引用该帧的描述符，并将帧发送给所有“注册接收器”，即 SecureXL 加速驱动程序。如果当前正在运行 **tcpdump** 捕获，libpcap 在这种情况下也将是“注册接收器”并获取帧的副本。SoftIRQ 处理将持续进行，直到所有环形缓冲区完全清空，或达到各种数据包计数或时间限制。
- **阶段 7：** 数据包首先到达 SecureXL 加速层。受吞吐量加速约束的现有连接在执行优化检查操作后，可立即转发到出站 SecureXL 层。
- **阶段 8：** 如果 SecureXL 无法仅在其加速路径中处理数据包，或者帧包含新连接的第一个数据包，则数据包将发送到 Check Point INSPECT 驱动程序 (F2F) 以在防火墙路径 (F2F) 中进行处理。
- **阶段 9：** Check Point 防火墙工作进程 (INSPECT) 处理数据包（规则基是否允许？数据包是否应进行 NAT？）。(i->I) 如果策略允许，数据包将继续并应用目标 NAT。
- **阶段 10：** 数据包转发到 Gaia IP 驱动程序进行路由；出站接口由 IP 路由表查找确定。
- **阶段 11：** Gaia IP 驱动程序将数据包发送到 Check Point INSPECT 驱动程序进行最终处理 (o->O)，包括任何源 NAT 操作
- **阶段 12：** 数据包到达出站 SecureXL 加速驱动程序。
- **阶段 13：** 数据包被复制到“发送套接字缓冲区”中，该缓冲区绑定到由 IP 路由查找确定的出站接口。
- **阶段 14：** Linux 数据包调度程序将描述符添加到 TX 环形缓冲区，指向内存中包含数据包的发送套接字缓冲区的位置。
- **阶段 15：** NIC 驱动程序获取数据包，添加以太网帧，并通过硬件中断将其发送到 NIC 的 RAM 缓冲区。
- **阶段 16：** NIC 通过出站接口在线路上传输帧。

大多数情况下，许多 Check Point 防火墙性能问题是由接收操作（阶段 1-6）期间的问题引起的，而几乎从不由发送操作（阶段 13-16）引起。缓冲区丢失、帧损坏或 NIC 卡溢出是接收操作期间遇到的问题示例，会导致帧丢失，这对防火墙性能可能造成毁灭性影响。

## RX“黑暗三联症”

在您的防火墙上运行命令 `netstat -ni`:

[Expert@firewall:0]# netstat -ni
Kernel Interface table

| Iface | RX-OK | RX-ERR | RX-DRP | RX-OVR | TX-OK | TX-ERR | TX-DRP | TX-OVR |
|-------|-------|--------|--------|--------|-------|--------|--------|--------|
| eth0 | 799796 | 1 | 0 | 0 | 917594 | 0 | 0 | 0 |
| eth1 | 521824 | 2 | 4 | 0 | 1342053 | 0 | 0 | 0 |
| eth2 | 467258 | 0 | 0 | 0 | 459184 | 0 | 0 | 0 |
| eth3 | 467032 | 0 | 0 | 0 | 5944661 | 0 | 0 | 0 |
| lo | 285998 | 0 | 0 | 0 | 285998 | 0 | 0 | 0 |

[Expert@firewall:0]#

## 图 2-15：netstat -ni 命令示例

请注意每个接口列出的三个字段 RX-ERR、RX-DRP 和 RX-OVR。我亲切地将这三个计数器称为“糟糕网络性能的黑暗三联症”。如果这三个计数器中有任何一个不为零，Gaia OS 就没有干净地将数据包交付给 Check Point 的防火墙代码进行处理。这些计数器不是 Check Point 软件的一部分，而是嵌入在 Gaia 所基于的 RHEL7 OS 中。“黑暗三联症”是我从心理学领域借用的一个学术术语，用来描述狡猾和反社会行为。我将三个 RX 计数器与这些特质联系起来：

- RX-OVR – (溢出) 自恋、傲慢与自我中心：我可以在全线速下处理我们巨大的网络负载，哦等等，我不行，啊啊啊啊，丢丢丢
- RX-ERR – (错误) 反社会人格：我是一个损坏的帧，玷污了整个网络社会
- RX-DRP – (丢弃) 马基雅维利主义和压倒性的自我利益，毫无道德：我不在乎你的愚蠢帧是否被丢弃，我有更重要的事情要做——在第 6 章中介绍

在尝试调优 CoreXL 和 SecureXL 等 Check Point 软件元素之前，我们必须确保 Gaia 将数据包干净地交付给 Check Point 的防火墙代码。





## 网络接口稳定性与错误计数器

`ifconfig -a` 显示的“carrier”计数器指示自防火墙启动以来，接口与连接的交换机端口物理丢失链路完整性的次数。通常，只有在交换机重启、网线被拔出或网线松动时，此计数器才会递增。如果计数器非零，请检查连接两端的网线连接是否牢固。还要检查交换机的运行时间（Cisco 交换机使用 `show version`），以查看交换机是否崩溃或重启过。在继续之前，纠正发现的任何问题，以确保网络连接稳固。

### 缓冲区溢出缓解（RX-OVR）：接口绑定与流量控制

`netstat -ni` 显示的所有接口的 RX-OVR 计数器应为零。非零值表示在第 1 阶段（“帧生命周期中的一毫秒”讨论）期间正在发生 NIC 硬件缓冲区溢出。溢出意味着来自网络的帧到达速度快于 NIC 卡在其本地 RAM 中缓冲它们的速度。你可能会认为，因为 NIC 可以以 1Gbps 的线速运行，所以在满载运行时它实际上可以跟上 RAM 缓冲需求。遗憾的是，事实并非如此，尤其是当大部分传入帧都是最小尺寸时。我亲眼见过 Intel 千兆 NIC 在持续接口吞吐量超过 950Mbps（链路速率为 1Gbps 时）开始累积溢出。不用说，这不是好事，会导致帧丢失，随后必须由 TCP 等高层协议恢复，这当然会降低性能。

针对这种情况，有两种可能的纠正措施：绑定接口或以太网流量控制。

### 使用 802.3ad 进行接口绑定

如果经常遇到 RX-OVR 情况，使用绑定接口（或如果可用，使用支持更高速率的接口）是推荐的做法。发生溢出的单个接口会与另一个物理接口配对（绑定）。两个绑定的物理接口现在在 Gaia Web 界面、CLI 和 SmartConsole 中显示为一个逻辑聚合以太网接口。绑定的物理接口共享相同的 IP 配置，但现在有两个独立的 NIC 硬件在处理同一帧流；绑定设置理应能实现零溢出条件。

有关设置绑定接口的信息，请查阅 Check Point 文档；可以非常轻松地从 Gaia Web 界面完成，如下所示：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_71_0.png)

图 2-16：创建绑定接口

确保绑定接口本身没有意外配置为 Active-Backup 模式，因为该设置实际上不会提供任何更多所需的带宽！如果交换机支持，802.3ad 是推荐的操作模式。再次检查绑定两端的发送哈希策略是否设置为“第 3 层 & 第 4 层”，如下所示，以帮助最大限度地实现交换机与防火墙之间绑定物理接口间的流量均衡。使用 netstat -ni 验证属于绑定的物理接口上的 RX 和 TX 帧计数是否彼此相当接近；绑定物理接口之间超过 25% 的不平衡应进一步调查。

![](img/5214c9d373b0b50ce0e82c177e1d30e2_72_0.png)

图 2-17：绑定发送哈希策略

还要确保显示的各种计时器与交换机上的计时器匹配，以确保当属于绑定的物理接口失败时能快速故障转移；严重不匹配的计时器也会导致绑定稳定性问题。

### 特殊情况：RX-OVR 与 RX-DRP 同步递增

你可能会遇到另一种特殊情况：对于特定的 NIC 接口，RX-OVR 和 RX-DRP 计数器始终相等；换句话说，这两个计数器彼此以“锁步”方式递增，且始终相同。这种情况表明来自已满 Gaia 内核环形缓冲区向下传递到 NIC 硬件缓冲区的所谓“背压”，并在第 6 章“RX-DRP 分析与讨论”部分中介绍。这种“锁步”状况的根本原因是 Gaia 网络环形缓冲区持续已满，并不一定需要使用绑定或更快的网络接口。

### 警惕：以太网流量控制机制（暂停帧）

或者，千兆以太网及更高速率在 NIC 与交换机之间提供流量控制功能；一般来说，此功能在防火墙的 NIC 中默认开启，但在大多数交换机中默认关闭。基本上，当 NIC 开始 RAM 缓冲不足时，它会向交换机发送一种称为“暂停帧”的特殊控制帧，基本上是在说“我跟不上了，暂时停止向我发送流量（XOFF）”。一旦 NIC 再次有足够的缓冲能力可用，它就会向交换机发送 XON，指示其重新发送帧。

此功能颇具争议，可能弊大于利；稍后将详细说明。让我们来看看防火墙的 NIC 是否已尝试与交换机进行流量控制。

后续问题：显示非零 RX-OVR 计数器的接口是否已尝试与交换机实现流量控制？

```
ethtool -S (interface) | grep -i flow_control
ethtool -a (interface)
```

```
# ethtool -S Lan1 | grep -i "flow_control"
rx_flow_control_xon: 0
rx_flow_control_xoff: 0
tx_flow_control_xon: 0
tx_flow_control_xoff: 0
```

图 2-18：使用 ethtool -S 检查流量控制计数器

```
[Expert@fw:0]# ethtool -a eth0
Pause parameters for eth0:
Autonegotiate: on
RX: off
TX: on
```

图 2-19：使用 ethtool -a 检查接口流量控制设置

如果 tx 流量控制参数非零，防火墙的 NIC 已尝试向交换机发出信号，表示它即将发生溢出，并请求“请减速”。但是，由于大多数交换机默认关闭流量控制，它们会忽略暂停帧并继续发送，因此除非交换机也启用了流量控制，否则 rx 值几乎肯定为零。实际上，netstat -ni 输出中的 RX-OVR 计数器可能为零，但 tx_flow_control_xon 和 tx_flow_control_xoff 计数器非零。这是怎么回事？基本上，NIC 向交换机发出信号，表示其 RAM 缓冲能力即将耗尽（从而导致 tx_flow_control 计数器非零），但实际上并未耗尽并丢弃任何帧。在这种情况下，无需立即采取行动；只需关注此接口的 RX-OVR 计数器，因为未来可能需要绑定配置。

为什么强烈偏好绑定而非使用流量控制？以太网流量控制基本上试图在 OSI 第 2 层执行拥塞管理以防止 NIC 溢出。然而，大多数网络中的绝大多数流量是面向 TCP 的，其在 OSI 第 4 层拥有自己的拥塞控制机制。由于启用 NIC 流量控制时正在实施两种不同的拥塞控制机制，它们可能以意想不到的方式相互作用，实际上会通过导致发送 TCP 系统减速过多而损害性能。这种现象的一个示例称为“队首阻塞”。（搜索“Beware Ethernet Flow Control”可找到描述此效果的优秀文章）因此，结论是：如果在某个接口上累积了 RX-OVR 事件，我只能在以下两种场景下推荐启用以太网流量控制来代替接口绑定：

- 你的网络中绝大多数流量是非 TCP（UDP、ICMP 等）且没有自己的拥塞控制机制
- 没有其他可用的空闲物理接口来实现绑定

即使存在一种或两种条件，启用以太网流量控制后也一定要仔细重新测试网络性能。启用它可能弊大于利的概率很大。

### 其他网络接口错误：RX-ERR

如果 netstat -ni 显示的 RX-ERR 计数器非零，则 NIC 正在接收以某种方式损坏并被 NIC 驱动程序丢弃的帧。要了解详细原因，请运行：

```
ethtool -S (interface) | grep -i errors
```





```
ethtool -S Lan1 | grep -i errors
    rx_errors: 0
    tx_errors: 0
    rx_length_errors: 0
    rx_over_errors: 0
    rx_crc_errors: 0
    rx_frame_errors: 0
    rx_missed_errors: 0
    tx_aborted_errors: 0
    tx_carrier_errors: 0
    tx_fifo_errors: 0
    tx_heartbeat_errors: 0
    tx_window_errors: 0
    rx_long_length_errors: 0
    rx_short_length_errors: 0
    rx_align_errors: 0
    rx_csum_offload_errors: 0
```

### 图 2-20: 使用 ethtool 查看网卡错误计数器

我们关注的具体字段如下：

- `rx_errors`: (带有错误的帧；下列所有值的总和)
- `rx_length_errors`
- `rx_crc_errors`
- `rx_frame_errors`
- `rx_align_errors`

这里的任何非零值都可能表明电缆故障，或网络电缆附近存在电磁干扰，尤其是当电缆布线长度超过 50 米时。尝试使用至少符合 Cat5 标准的新电缆用于短距离布线；如果使用 Cat5e 电缆时问题仍然存在，你可以尝试使用 Cat6 电缆，它在较长电缆布线中比 Cat5e 更能抵抗干扰。另外，如果该接口的“carrier”计数器非零，则可能是在接收帧期间链路完整性丢失时 RX-ERR 计数器递增，从而导致单个损坏的帧使 RX-ERR 计数器递增。

还有一个需要注意的特殊情况：如果你注意到有大量 RX-ERR 事件，并且已经在验证电缆/交换机端口和寻找电磁干扰来源方面把自己弄疯了，那么可能有一个简单的答案！RX-ERR 计数器是否正好每两秒递增 1？如果是，这是一个已知问题，即 Cisco 交换机的 BPDU 被错误地计为错误数据包。此问题很久以前已修复，但似乎仍然偶尔出现，有关更多详细信息，请参见以下内容：sk115963: “接收错误”，适用于连接到启用生成树协议（IEEE 802.1D）的 Cisco 交换机的 Check Point 机器接口。

## RX-DRP 怎么样？

你可能会好奇为什么本章没有介绍 RX-DRP，即 RX“黑暗三角”的最后一个成员。通常，此计数器与连接网络的健康状况没有直接关系，将在第 6 章中介绍。

## 越来越罕见但仍然致命：双工不匹配

你是否有任何接口以快速以太网（100Mbps）速度运行？

```
ethtool (interface)
```

```
[Expert@FW:0]# ethtool eth1-02
Settings for eth1-02:
        Supported ports: [ TP ]
        Supported link modes:   10baseT/Half 10baseT/Full
                                100baseT/Half 100baseT/Full
                                1000baseT/Full
        Supported pause frame use: Symmetric
        Supports auto-negotiation: Yes
        Supported FEC modes: Not reported
        Advertised link modes:  10baseT/Half 10baseT/Full
                                100baseT/Half 100baseT/Full
                                1000baseT/Full
        Advertised pause frame use: Symmetric
        Advertised auto-negotiation: Yes
        Advertised FEC modes: Not reported
        Speed: 100Mb/s
        Duplex: Full
        Port: Twisted Pair
        PHYAD: 1
        Transceiver: internal
        Auto-negotiation: on
        MDI-X: off (auto)
        Supports Wake-on: d
        Wake-on: d
                Current message level: 0x00000007 (7)
                                   drv probe link
Link detected: yes
```

### 图 2-21: 使用 ethtool 检查网卡速度

网络接口速度和双工可以轻松从防火墙的 Gaia Web 界面或 clish 中更改，通常会选择“自动协商”，但如果有必要，可以取消选中并将接口的速度/双工硬编码：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_79_0.png)

### 图 2-22: Gaia Web 界面网卡速度设置

希望你的防火墙上所有网卡都以千兆速度（1000Mbps）或更高运行。如果任何接口以快速以太网（100Mbps）速度运行，请警惕双工不匹配，这会导致这些接口的总吞吐量在负载增加时急剧下降，伴随着快速增加的帧丢失。双向网络性能都会受到影响，但从全双工端发送到半双工端的流量受到更严重的降级，因为第 2 层不会立即捕捉到更频繁的帧丢失。

## 两种双工的故事

假设设备 F 和设备 H 通过交叉电缆连接。F 硬编码为 100Mbps 全双工，H 硬编码为 100Mbps 半双工。如果 F 正在发送帧，而 H 在存在双工不匹配的同时开始发送帧，则会发生所谓的“半碰撞”。H 将检测到碰撞，将帧记录为延迟，然后在可忽略的退避延迟（通常远小于 1 毫秒）后再次尝试发送同一帧。但是，由于 F 设置为全双工且禁用了碰撞检测，F 不知道它刚刚发送的帧已损坏并丢失。现在由 F 上的 TCP 堆栈来确定该帧中包含的数据包已丢失并重新发送；不幸的是，此过程比让网卡简单重新传输要长几个数量级，在这种情况下，要成功将完整数据包从 F 传送到 H 所施加的延迟肯定会很明显。

随着网络流量总量的增加，半碰撞（因此也是数据包丢失）的速率会增加，有用的网络吞吐量会迅速下降。设备 H 将记录 CRC、帧和晚期碰撞接口错误；如果发生晚期碰撞，H 不会尝试再次发送帧，因此也会存在从 H 到 F 的帧丢失。设备 F 不会记录晚期碰撞，但倾向于记录短帧和帧错误，因为 H 在感觉到发生碰撞时会在帧中途突然停止传输。

希望上述示例已澄清确保不存在双工不匹配的必要性。下一个问题是，你的 100Mbps 接口是否能够以千兆速度运行？在现代 Check Point 硬件上，所有端口至少都支持千兆以太网。检查交换机的功能，它可能已升级以支持千兆速度，但防火墙的网卡仍硬编码为 100Mbps。修复它！如果防火墙和交换机都支持千兆并设置为自动，但它们似乎无法以 1000Mbps 建立链路，请检查你的网络电缆。普通的 5 类（Cat5）电缆无法以千兆速度建立链路，并会尝试回退到 100Mbps（或根本无法工作）。千兆速度需要 Cat5e 或更好的是 Cat6 电缆。千兆以太网及更高标准的一大显著优势是，双工不匹配极不可能发生，因为正确的双工协商从千兆以太网规范开始最终成为强制性要求。

## 防火墙硬件健康检查

硬件问题可能以你意想不到的方式严重影响防火墙性能。在防火墙上运行此命令：`cpsstat -f sensors os`。你将看到类似这样的输出：

```
[Expert@firewall:0]# cpsstat -f sensors os
```

| 名称 | 值 | 单位 | 类型 | 状态 |
|------|-------|------|------|--------|
| CPU 2 温度 | 87 | 摄氏度 | 温度 | 1 |
| 主板温度 | 29 | 摄氏度 | 温度 | 0 |
| CPU 1 温度 | 42 | 摄氏度 | 温度 | 0 |

| 名称 | 值 | 单位 | 类型 | 状态 |
|------|-------|------|------|--------|
| 机箱风扇 2 | 1985 | 转/分 | 风扇 | 0 |
| 机箱风扇 3 | 2033 | 转/分 | 风扇 | 0 |
| CPU 2 风扇 | 0 | 转/分 | 风扇 | 1 |
| CPU 1 风扇 | 6026 | 转/分 | 风扇 | 0 |
| 机箱风扇 1 | 2008 | 转/分 | 风扇 | 0 |

### 图 2-23: 使用 cpsstat 检查温度和风扇速度

看出问题了吗？CPU #2 的风扇已故障，因此它运行温度极高。CPU 几乎肯定正在被降频到较低时钟速度，以免真的起火冒烟。这可能看起来像是一个离奇的极端情况，但我在现场多次遇到过。显然需要为防火墙办理 RMA，但不要尝试打开 Check Point 设备的机箱以重新插拔 CPU 风扇电缆，因为这样做可能会使防火墙保修失效。硬件健康信息也可在



cpview 实时模式（但不是历史模式）在相对较新的“硬件健康”屏幕上。另一个需要留意的情况是各种电压电平及其状态，这也是 cpstat 命令输出的一部分：

## 电压传感器

| 名称 | 值 | 单位 | 类型 | 状态 |
|---|---|---|---|---|
| CPU0 Vcore | 1.79 | 伏特 | 电压 | 0 |
| CPU1 Vcore | 1.79 | 伏特 | 电压 | 0 |
| VDIMM ABC | 1.21 | 伏特 | 电压 | 0 |
| VDIMM DEF | 1.20 | 伏特 | 电压 | 0 |
| VDIMM GHI | 1.21 | 伏特 | 电压 | 0 |
| VDIMM JKL | 1.21 | 伏特 | 电压 | 0 |
| VCC 12V | 11.93 | 伏特 | 电压 | 0 |
| VCC 3.3V | 3.27 | 伏特 | 电压 | 0 |
| VCC 5V | 5.05 | 伏特 | 电压 | 0 |
| 3.3V STBY | 3.29 | 伏特 | 电压 | 0 |
| 5V STBY | 4.91 | 伏特 | 电压 | 0 |
| VBAT | 3.14 | 伏特 | 电压 | 0 |
| CPU0 I/O V | 1.03 | 伏特 | 电压 | 0 |

图 2-24：检查电源和主板电压

如果报告低电压或高电压且状态非零，可能表明各种主板组件（例如电容器）正在失效，并最终会影响防火墙的可靠性。另一个值得运行的有趣命令是 cpstat -f power_supply os，用于检查防火墙电源的状态。如果在 Check Point 设备上观察到任何异常，拨打 Check Point TAC 电话可能不是个坏主意，因为防火墙设备可能需要更换。

如果使用开放硬件防火墙，并在尝试运行上述命令时遇到“超出正常范围”错误，请参阅以下内容：sk94629：如何在开放服务器上为 SecurePlatform / Gaia OS 启用温度和风扇传感器。

## 防火墙开放硬件 BIOS 调优

如果为防火墙使用开放硬件而非 Check Point 设备，则进行若干 BIOS 配置调整以确保最佳性能非常重要。另一方面，所有 Check Point 防火墙设备的 BIOS 设置在出厂时均已适当调优；无论如何，只有 Check Point TAC 知道设备的 BIOS 密码，并且他们不会透露。更新 Check Point 防火墙设备的 BIOS 极为罕见（而且只有 Check Point TAC 可以实际执行升级），但为完整起见，包含了以下 SK 参考：sk120915：Check Point 设备 BIOS 固件版本映射。

如果使用开放硬件防火墙，可能可以通过 BIOS 更改呈现给 Gaia 硬件的每个 CPU 的核心数。在服务器的 BIOS 中，配置适当数量的每个 CPU 核心，使底层硬件呈现的核心总数与许可核心总数匹配。有关此设置如何影响 Check Point CoreXL 许可的更多信息，请参见第 6 节中的“试用许可核心瓶颈”部分。

以下是开放硬件防火墙的一般建议；特定 BIOS 设置名称在不同硬件供应商之间会略有不同，因此您可能需要进行一些研究和探索以找到要调整的相关设置。如果为防火墙使用带有多个电源的开放硬件，电源问题实际上可能导致系统 CPU 被置于禁用状态，这从性能角度来看绝对是灾难性的。有关此罕见但棘手的极端情况的解释，请参见以下 SK：sk130348：多处理器开放服务器上‘cat /proc/cpuinfo’命令和‘top’命令的输出仅显示一个 CPU 核心。

一般来说，任何允许 CPU 频率偏离其基础处理器速度（无论是更快还是更慢）的 BIOS 设置都应禁用。虽然 Gaia 操作系统本身在 CPU 频率变化的情况下运行良好，但 Check Point 防火墙代码的部分内容（如安全网络分发器 (SND)、动态分发器和 ClusterXL）假设所有核心在所有时钟速度和处理能力方面始终相等。

如果防火墙 CPU 时钟速度有任何微小变化，这些功能将以非最佳方式运行；CPU 时钟速度调整有多种形式，以下是开放硬件防火墙上应**禁用**的示例：

- Intel Turbo Boost/Turbo 模式
- Intel SpeedStep
- 节能：P-状态、C-状态和 HPC 优化
- SMT/超线程（仅受 Check Point 防火墙设备支持）
- IO 未发布预取
- X2APIC 支持
- 动态功率封顶功能
- Intel 虚拟化技术

其他要检查的相关 BIOS 设置：

- CPU 和内存速度：最大性能
- 内存通道模式：独立
- 温控/风扇模式：最大性能
- AES-NI 支持：已启用

> ** 使用 Intel 虚拟化技术 CPU 扩展来加速威胁模拟功能对可疑可执行文件的本地模拟，在开放防火墙硬件上不受支持，但在某些 Check Point 设备上受支持，如这里所述：sk92374：Check Point 设备上 Intel 虚拟化技术 (VT) 支持合规性。

## 生成树协议 (STP) 合理性检查

接下来我们将讨论交换机实现的生成树协议。你说什么？我以为这本书是关于防火墙性能优化的，为什么他妈的我们在谈论交换机使用的生成树协议？交换机上的生成树问题可能导致间歇性网络变慢和彻底中断，但防火墙总是被归咎于此。我参与过无数咨询项目来排查“防火墙上的间歇性性能问题”，结果却发现需要纠正的严重生成树问题。让我们直接深入：

**生成树协议 (STP)** 是一种**网络协议**，用于确保任何桥接**以太网局域网**的无环拓扑。STP 的基本功能是防止**桥环路**及其导致的**广播风暴**。生成树还允许**网络设计**包含备用（冗余）链路，以便在活动链路失败时提供自动备份路径，而不会有桥环路的危险，也不需要手动启用/禁用这些备份链路。

维基百科很好地概括了生成树协议 (STP)。虽然防火墙本身不直接参与 STP，但 STP 问题的性能影响会像影响网络其他部分一样影响防火墙。网络中的所有交换机都会从所有交换机端口发出称为网桥协议数据单元 (BPDUs) 的特殊控制帧，目的是选举根网桥并禁用（分区）任何必要的交换机端口，以确保无环架构。防火墙本身从不发送 BPDUs 或以其他方式参与生成树算法。被 STP 禁用的交换机端口在思科交换机上会显示琥珀色，而不是通常的绿色。标准 STP 有许多扩展，例如快速 STP、每 VLAN STP 和多实例 STP；为简单起见，我们将仅关注 IEEE 802.1D 标准中最初定义的 STP。

当交换机端口最初启动时，默认情况下生成树会在端口上进入“监听和学习”阶段。交换机会监听进入端口的流量，但不会转发任何帧。交换机正在“监听”接口上接收到的源 MAC 地址，试图确定相同的源 MAC 地址是否在不同的交换机端口上被“看到”。如果相同的单播 MAC 地址出现在多个交换机端口接口上，可能表明存在桥接环路，这可能会减慢或彻底使整个网络崩溃。在这种情况下，端口永远不会离开“监听和学习”阶段，并保持在分区/禁用状态，无法转发任何流量。

此监听和学习阶段通常持续 12-15 秒，在此期间端口 LED 在思科交换机前面板上会显示琥珀色。一旦计时器过期



未检测到任何冲突的MAC地址，交换机端口将变为绿色并进入转发状态。

通过将交换机端口设置为“portfast”模式，可将此监听和学习阶段缩短至几乎为零。启用后，portfast允许交换机端口跳过学习和监听阶段并立即进入活动状态。但是，必须注意确保没有其他交换机连接到启用了portfast的交换机端口，因为这可能会导致立即出现生成树问题和桥接环路，从而严重影响网络性能。可以在交换机上启用BPDU Guard（稍后讨论）以防止此问题发生。

### STP可能出什么问题？在排查最终被发现与STP相关的“防火墙性能问题”时，我遇到的最常见场景如下：

- 非法根桥
- 由于持续的网络抖动（尤其是在干线端口上）导致根桥不断切换
- STP已被完全禁用（这与在端口上设置portfast不同，后果要严重得多）
- 同一网络中使用了不同的STP变体（即PVSTP、RSTP、MST），且它们之间无法正确实现互操作

> 问题：STP的当前状态是什么？根桥是谁？

在防火墙上运行以下命令：

```
tcpdump -vvv -ni (interface) stp
```

```
[Expert@firewall:0]# tcpdump -vvv -ni Mgmt stp
04:21:17.046566 802.1d config 800b.00:0c:31:68:59:
Root 800b.00:0c:31:68:59:80
pathcost 0 age 0 max 20 hello 2 fdelay 15
```

图 2-25：使用tcpdump查看STP流量

如果启用了STP，每隔几秒钟你应该能看到本地交换机发送的BPDU。显示的信息之一将是根桥的MAC地址。请记下此MAC地址以备将来参考。

**问题：** 当前根桥担任根桥有多久了？
**答案：** 获取此信息的唯一方法是在思科交换机本身上运行**show spanning-tree detail**命令，除非发生了异常事件（断电、交换机更换），否则此处显示的时间应该是相当久以前的事了：

```
Switch0>show spanning-tree detail

VLAN0011 is executing the ieee compatible Spanning Tree protocol
Bridge Identifier has priority 32768, sysid 11,
  address 000c.3168.5980
Configured hello time 2, max age 20, forward delay 15
We are the root of the spanning tree
Topology change flag not set, detected flag not set
Number of topology changes 102 last change occurred 1d18h ago
from FastEthernet0/18
Times:  hold 1, topology change 35, notification 2
        hello 2, max age 20, forward delay 15
Times:  hello 0, topology change 0, notification 0, aging 300
```

图 2-26：显示思科生成树详细信息

否则，这可能表明网络中引入了非法根桥，或者存在某种网络抖动。思科交换机上可防止这两类事件影响网络的功能是Root Guard和BPDU Guard。Root Guard指定网络中一个或多个有资格成为根桥的关键交换机；其他交换机可以通过发送BPDU参与生成树，但如果它们试图将自己选为根桥，则会立即从网络中断开连接。另一方面，BPDU Guard会自动禁用任何接收到BPDU且已设置为portfast的交换机端口；回顾我们之前关于portfast的讨论，portfast绝不应启用在连接到另一台交换机的交换机端口上。

Root Guard和BPDU Guard是非常重要的功能，应在任何包含3台或更多交换机的网络中启用，以确保网络稳定性。思科命令**show spanning-tree summary**将指示Root Guard和/或BPDU Guard是否处于活动状态。

如果交换机上完全禁用了STP（在防火墙上运行tcpdump时根本看不到任何BPDU），那么两台或多台交换机之间可能会形成桥接环路。当形成桥接环路时，流量会在两台或多台交换机之间无休止地循环，从而消耗宝贵的交换机CPU资源和网络带宽；第3层路由器使用生存时间（TTL）值在经过过多路由跳数后检测并丢弃循环数据包流量。但是，交换机为第2层帧实现的没有等效的TTL机制。随着越来越多的流量被吸入桥接环路，网络性能会显著降低。最终，涉及的两台或多台交换机转发的流量量变得过大，导致至少其中一台崩溃，从而最终打破环路并造成全面网络中断。交换机恢复后，一切正常，直到当然这一切再次发生。

毫无疑问，在组织的交换机上禁用STP算法不是个好主意。如果希望交换机端口在插入网线后立即启动并开始转发，请将必要的交换机端口设置为portfast模式；完全禁用STP算法并非实现此目的的正确方式。

**问题：** 连接到防火墙的交换机端口上是否启用了portfast？
**答案：** 仅从防火墙无法评估这一点，除非你物理拔掉网线再插回去看看会发生什么（显然这会导致该接口中断）。如果思科交换机端口LED在插入时立即变为绿色，则表示启用了portfast；如果它保持琥珀色约15秒后变为绿色，则表示未启用portfast。在交换机上，使用spanning-tree portfast或set spantree portfast命令来在交换机端口上启用portfast。要检查思科上某个交换机端口是否设置为portfast，请运行思科IOS命令show run interface FastEthernet0/1，如果输出中出现spanning-tree portfast，如所示，则该端口确实已设置为portfast：

```
Switch0#show run interface FastEthernet0/1
Building configuration...
Current configuration : 136 bytes
!
interface FastEthernet0/1
switchport access vlan 11
switchport mode access
spanning-tree portfast
end
```

图 2-27：在思科上检查Portfast设置

一般来说，应在防火墙连接的所有交换机端口上设置portfast，尤其是当防火墙处于高可用性（HA）集群中时。如果未在连接到防火墙集群的交换机端口上设置portfast，则每次集群成员之间发生故障切换时，都可能导致12-15秒的网络中断。这些所谓的“慢”故障切换将在第5章中进一步探讨。

## 第1层和第2层性能优化：关键点

- 强烈建议仅在防火墙上使用英特尔或Mellanox制造的网卡；在大多数情况下，网卡插槽位置似乎对性能没有显著影响。
- 所有防火墙接口上的RX-ERR和RX-OVR计数器应为零。
- 通过确保“carrier”计数器为零，检查防火墙的网络接口（以及周围网络设备（如交换机）上的接口）是否稳定。
- 如果网卡接口被过载（非零RX-OVR计数器），请考虑使用802.3ad进行接口绑定。
- 通常不建议实现以太网流量控制（暂停帧），但在缺乏自身拥塞控制机制的协议占网络流量大部分的某些场景中可能会有所帮助。
- 确保所有防火墙接口都以其最大支持的线速运行（理想情况下为1Gbps或更高）。
- 注意快速以太网（100Mbps）线速下的双工不匹配问题。
- 检查防火墙的硬件传感器报告，以确定散热风扇是否故障或电压是否超出规格；对于防火墙开放硬件，请确保BIOS设置已适当调整。
- 网络交换机上的生成树协议问题可能会扼杀网络性能，但防火墙几乎肯定会为此被指责。
- 最常见的STP问题包括：完全关闭算法、根桥不断切换，或网络中某处存在抖动链路。
- 应在连接到防火墙的所有交换机端口上启用portfast模式，尤其是当防火墙是防火墙集群的一部分时。





# 第 3 章
# 第 3 层性能优化

> 人们认为计算机能阻止他们犯错。他们错了。
> 有了计算机，你犯错会更快。
>
> - Adam Osborne

## 背景

既然我们已确保网络的 OSI 第 1 层和第 2 层组件能可靠地交付帧，我们就沿 OSI 协议栈向上移动到第 3 层（网络层）。

## 发现与分析

**问题：** 防火墙是使用静态路由还是使用动态路由来填充其路由表？

**答案：** 我们希望确保防火墙的路由表稳定，且不会因网络中某处的路由震荡而持续未收敛。在静态路由防火墙上这不是问题。要判断你的 Gaia 防火墙是否为静态路由，请在 clish 中运行 `show route summary` 命令，该命令将提供防火墙路由表中路由的数量及其学习方式。如果在 Gaia 上显示的非零计数器仅为 `connected`、`kernel` 和 `static`，则你的防火墙为静态路由。

如果防火墙为动态路由，请使用 clish 中的 `show route` 命令检查动态路由的年龄。所有动态路由的年龄应为一个相当大的数字，对应上次发生网络中断或停机事件的时间。如果计数器不断重置，网络中很可能存在震荡，应予以纠正。

**问题：** 你的网络中是否存在活动的核心路由器超网环路？

**答案：** 从组织内部网络的某处，尝试 ping 一个你知道组织内未使用的子网上的 RFC1918 IP 地址。例如，如果你的组织内部仅使用 192.168.1.0/24、192.168.2.0/24 和 10.1.1.0/24，请尝试 ping 192.168.4.8。如果收到 "TTL Exceeded" 响应，则存在核心路由器超网环路。但即使未收到此特定响应，你也并未完全排除问题。尝试从未配置防火墙 NAT 的网络 ping 192.168.4.8。如果收到 "TTL Exceeded" 响应，则存在核心路由器超网环路。

## 双默认网关问题

防火墙是否通过专用 VLAN/段连接到你的核心内部路由器，且该段上没有其他系统？换句话说，你的防火墙是否通过仅用于在防火墙和核心路由器之间转发流量的中转网络连接到核心内部路由器，如下所示：

Internet 路由器

Internet

防火墙

中转网络

内部网络

核心路由器

WAN

图 3-28：私有防火墙-核心路由器中转网络

或者你是否有类似这样的情况：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_94_0.png)

图 3-29：防火墙与核心路由器之间的非私有中转网络

我可能有个坏消息要告诉你；后者这种网络架构因导致网络性能问题而臭名昭著。理想情况下，防火墙内部接口与你内部核心路由器之间的 VLAN 仅用于在两个实体之间中转流量。当该中转 VLAN 上存在其他系统时，这些系统有两个可能的路由网关，在路由方面处于一种“无人区”状态。那么这些系统的默认网关应该是什么？在大多数我见过的场景中，默认网关被设置为内部核心路由器，事情似乎运行正常。然而，这种设置会导致以下情况之一发生：

- 从这些系统发往 Internet 和/或防火墙 DMZ 的流量将与防火墙之间非对称流动
- 核心路由器将发出 ICMP 重定向数据包以动态更新无人区系统的路由表，鼓励它们将 Internet/DMZ 流量直接发送到防火墙，以避免非对称

让我们探讨这两种场景。前者是一个小问题，而后者从网络性能角度来看可能是一个大问题。

### 非对称路径问题

在第一种场景中，假设防火墙与内部核心路由器之间的一个无人区系统（用户工作站）需要向内部网络上的某个系统发送流量。目标 IP 被判定为非本地，因此工作站将数据包转发到其默认路由（内部核心路由器）（阶段 1）。数据包由核心路由器发送到网络内部的目标，在返回路径上，核心路由器将回复直接发送到工作站（阶段 2）。一切都是对称的且处理得当；这里没有问题：

Internet 路由器

Internet

WAN

防火墙

内部网络

核心路由器

图 3-30：从服务器到内部网络的对称流量路径

现在假设无人区中的一个系统发起到 Internet 的连接：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_98_0.png)

图 3-31：服务器到 Internet 的非对称流量路径

再次，目标 IP 被判定为非本地，因此工作站将数据包发送到其默认网关：内部核心路由器（阶段 1）。请注意，数据包最初是朝向内部网络而非 Internet 发送的。收到数据包后，假设核心路由器未配置发送 ICMP 重定向。在这种情况下，核心路由器会将数据包“发卡”或“掉头”从接收它的同一接口直接返回到防火墙（阶段 2）。假设防火墙接受数据包并将其转发到 Internet（阶段 3）。回复通过防火墙的外部接口返回（阶段 4）。然后防火墙将其直接发送到无人区系统（阶段 5）。请注意，前向路径和返回路径并不完全相同，这从定义上就是非对称的。从防火墙的执行角度来看，该连接是对称的，因为流量在前向和返回路径上都穿过了同一个防火墙内部接口。

通常，这种情况不会导致显著的性能问题，但一般来说，在网络中应避免非对称路由。举例来说，假设内部核心路由器因内部网络中多个 VLAN 之间运行大量备份而过载。无人区工作站上的一个用户发起到 Internet 的 FTP 并 GET 一个大文件。在这种情况下，主要的流量流（以及最大的数据包）是从 Internet 到工作站的返回方向，核心路由器不参与路由此重负载流量。系统通过核心路由器发送一串 ACK，返回到防火墙并到达 Internet 的前向方向，但这些是小的、相对不频繁的数据包，不受显著影响。在这种情况下，用户看到非常好的文件传输性能，并不直接受核心路由器重负载的影响。

然而，在同一个 FTP 连接会话中，用户尝试执行文件 PUT 操作。现在，最重的流量流是从用户工作站到 Internet 的前向方向，必须通过过载的核心路由器并再次通过防火墙。由于过载的核心路由器丢失和/或过度延迟重负载流量，用户现在看到极差的文件传输性能。这是为什么在网络中应避免非对称路由的典型示例；它可能导致奇怪、不一致的网络性能问题，例如这些。

### ICMP 重定向问题

在我们的双默认网关讨论中，第二种可能性远不明显，并且几乎肯定会导致间歇性性能问题，甚至在某些极端情况下导致短暂中断。让我们逐步分析：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_100_0.png)

图 3-32：核心路由器向服务器发送 ICMP 重定向以强制对称路径

所述工作站发起到 Internet 上某个系统的连接。假设目标 IP 地址是 129.82.102.32。再次，目标 IP 被判定为非本地，因此系统将数据包发送到其默认网关，即核心路由器（阶段 1）。请注意，数据包最初是朝向内部网络而非 Internet 发送的。收到数据包后，假设核心路由器配置为发送 ICMP 重定向。查询其路由表后，核心路由器注意到工作站将数据包发送到了“错误”的默认网关。

如果核心路由器配置为发出 ICMP 重定向，它将数据包转发到防火墙，并向工作站发送一种名为重定向（ICMP 类型 5）的特殊 ICMP 消息，基本上是在说“嘿，你走错路了，不要把我用作该目标主机地址的网关，而是将其发送到防火墙”（阶段 2）。收到此特殊 ICMP 数据包后，工作站动态地将一个针对地址 129.82.102.32/32 的临时静态主机路由添加到其路由表中，下一跳为防火墙的内部接口地址。所有发往 129.82.102.32 的后续数据包现在都直接发送到防火墙（阶段 3），从而确保网络路径对称。工作站到此 Internet 目标的 FTP 性能现在将完全不受内部核心路由器性能状态的影响。

这听起来很棒，但危险潜伏其中。这里有很多事情可能出错，所有这些都会影响用户工作站的网络性能。首先，我们如何知道我们的网络中是否存在这种情况？在用户工作站上，向几个 Internet 站点发起一些流量，然后运行 `netstat -s` 命令，在 ICMP 部分下查找名为 `Redirects` 的计数器。如果它非零且每次访问唯一 Internet 站点时都会递增，则所讨论的情况存在，你不应依赖此机制来维持网络正常运行。

然而，这种情况可能存在于你的网络中，但一切似乎运行良好。你很幸运，但最终这会在某个时刻让你吃苦头；这不是是否的问题，而是何时的问题。为什么？以下是一些可能出错的事情示例：

- 路由器允许发送的 ICMP 数量受到速率限制。如果它无法以足够快的速度发送 ICMP 来跟上需求，非对称性将在看似随机的间隔内返回，并可能伴随性能下降。





- ICMP 消息发送不可靠。没有直接机制来检测它们是否丢失并重新发送。
- 如果工作站正在与互联网上的大量目标 IP 地址通信，工作站的路由表可能会填满数百或数千条路由表项，从而降低主机上的路由查找性能。

从性能角度来看，像这里描述的双默认网关场景是有风险的，它可能正在影响您的网络性能，而您甚至没有意识到。除非您想要在所有位于“无人区”的工作站上开始硬编码静态路由，否则您需要按照以下步骤创建一个仅用于内部核心路由器和防火墙之间传输的隔离 VLAN：

1. 在停机窗口期间，将核心路由器和防火墙之间实现的 VLAN 及其 IP 寻址方案移动到网络内部的某个位置。被移动的无人区工作站不需要更改 IP 寻址或默认网关。
2. 接下来创建一个新的专用 VLAN。将防火墙内部接口插入此 VLAN 并为其分配一个新的 IP 寻址方案（来自专用 RFC1918 范围的任何地址均可，只要不与您的内部网络或任何连接的业务伙伴冲突）。同时为内部路由器在此新网络上分配一个新 IP 地址并将其接入。不要忘记在 SmartConsole 中使用此更改更新防火墙对象的拓扑，并重新安装策略。
3. 将核心路由器上的默认路由更改为指向防火墙的新内部地址。
4. 在防火墙上，将所有面向内部的路由（下一跳为内部核心路由器的路由）的下一跳更改为核心路由器在专用 VLAN 上的新 IP 地址。

## 特殊情况：同一 IP 子网中子网掩码不匹配

不对称也可能由同一 VLAN 和 IP 子网上的主机配置了不同的子网掩码引起。显然这是一种配置错误，如果使用类似 DHCP 的方式分配 IP 地址，就不应该发生，但如果手动分配静态 IP 地址，这种潜在风险肯定存在。如果使用的子网掩码不是“标准”的 255.255.255.0 掩码，或者 IP 子网中可能的主机地址数量在过去某个时间点被扩大过（例如从支持 254 台主机的 255.255.255.0 掩码改为 255.255.254.0，后者大约将可用主机地址数量翻了一番），那么子网掩码不匹配的可能性就会增加。

因此，如果主机 192.168.2.17 具有正确的子网掩码 255.255.254.0，它会认为 IP 地址 192.168.2.1-192.168.3.255 可直接通过本地 VLAN 访问。但是，如果同一 VLAN 上的主机 192.168.3.51 具有错误的子网掩码 255.255.255.0，它会认为只有地址 192.168.3.1-192.168.3.255 可直接访问。因此，如果主机 192.168.3.51 想要向 192.168.2.17 发送流量，流量不会直接投递，而是发送到默认网关/路由器。路由器随后会将流量“掉头”从同一接口直接发回，并投递到主机 192.168.2.17。然而，当 192.168.2.17 回复时，它会直接发送到 192.168.3.51，而不是通过路由器返回。不对称问题再次出现。这并非世界末日，但如前所述，这当然不是一种理想的情况。

如果防火墙是实际的默认网关/路由器，正在“掉头”处理不对称流量，则可以通过查看 SmartConsole 的“日志与监控”选项卡上的防火墙流量日志来检测此情况。对于我们之前的示例，只需设置一个过滤器，匹配源网络和目标网络相同的流量，如下所示：**src:192.168.2.0/23 AND dst:192.168.2.0/23**。除了一些广播流量外，除非存在子网掩码不匹配，否则您应该看到的内容非常少；任何返回的非广播日志的源 IP 都将指向罪魁祸首。

## 核心路由器超网环路

此问题的原因是将整个 RFC1918 私有地址空间的超网路由添加到防火墙的路由表中，并指向内部核心路由器。核心路由器通常有一个指回防火墙的默认路由。因此，假设防火墙已将所有 RFC1918 地址空间路由到内部核心路由器，并且当然还有一个通往互联网的默认路由。

防火墙路由：

- 10.0.0.0/8 -> 核心路由器
- 172.16.0.0/12 -> 核心路由器
- 192.168.0.0/16 -> 核心路由器
- default -> Internet 边缘路由器

在内部核心路由器上，有 10 个实际使用的 RFC1918 私有网络，通过直接连接或静态路由引用它们，并且有一个默认网关。

核心路由器路由：

- 192.168.0.0/21 -> 某个内部下一跳
- 192.168.9.0/24 -> 直接连接
- 192.168.10.0/24 -> 直接连接
- default -> 防火墙

现在假设一个数据包从内部 VLAN 到达核心路由器，目标地址为 192.168.66.11。核心路由器没有该网络的路由，因此数据包匹配默认路由并被发送到防火墙。假设防火墙安全策略允许，防火墙可能会对数据包的源 IP 地址执行 Hide NAT，然后根据 IP 路由将其从同一接口发回核心路由器，核心路由器随后又将数据包直接发回防火墙。如果之前已执行 Hide NAT，防火墙会在那时丢弃该数据包，因为它带着防火墙在 NAT 操作中分配的源 IP 地址返回到防火墙，这种情况本不应发生。

但是，如果没有匹配该流量的 Hide NAT 规则（或者它匹配了反 NAT 规则），数据包将在防火墙和核心路由器之间循环，直到 IP 头中的生存时间（Time-To-Live，TTL - 默认值 255）字段最终递减到零，此时数据包将被丢弃。现在想象一下，一种具有侵略性、会自传播的蠕虫正在您的网络内部肆虐。该蠕虫每秒向您内部网络中不存在的随机不存在的 RFC1918 地址发送数百或数千个探测数据包，而这些单独的数据包每个都会在核心路由器和防火墙之间循环 255 次。当 Code Red 和 Nimda 蠕虫在 1990 年代在各种网络中肆虐时，这种循环效应反复导致整个网络崩溃，一些组织花了数周时间才完全恢复并拥有功能正常的网络。解决此问题有两种方案：

1. 在防火墙上，仅将您实际使用的特定 RFC1918 网络路由到内部核心路由器。在我们的示例中，防火墙上唯一与 RFC1918 相关的路由应为 192.168.0.0/21、192.168.9.0/24 和 192.168.10.0/24。
2. 如果您 *必须* 从防火墙向核心路由器超网化所有 RFC1918 路由，则在核心路由器上添加以下 Null0 路由：

   - 192.168.0.0/16 -> Null0
   - 172.16.0.0/12 -> Null0
   - 10.0.0.0/8 -> Null0

![](img/5214c9d373b0b50ce0e82c177e1d30e2_105_0.png)

**警告：在添加 Null0 路由之前请安排维护窗口！**

如果您在防火墙 DMZ 网络上使用任何 RFC1918 地址空间（或通过站点到站点 VPN 访问这些 RFC1918 网络），请确保在添加上述 Null0 路由之前，在核心路由器上向这些网络添加特定静态路由（以防火墙作为下一跳）！另外，如果在您的网络中使用 OSPF 等动态路由协议，请确保静态 Null0 路由不会被重新分发！另外，请记住在动态路由场景中，如果并非所有直接连接和静态路由都被正确重新分发，那么当添加 Null0 路由时，当前正“搭便车”使用默认路由前往合法 RFC1918 网络的流量将停止工作！

## ICMP：煤矿中的金丝雀

ICMP 不仅仅关乎 *ping* 和 *traceroute*；ICMP 数据报的各种类型和代码值有时可以指示影响性能的状况



在网络中发生。在防火墙上运行 `netstat -s` 会显示 Gaia OS 在防火墙上接收到的不同类型 ICMP 消息的计数器。特别可能影响性能并值得进一步调查的包括：

- 片段化需要但 DF 已设置 (Type 1, Code 4)
- 优先级截止生效 (Type 1, Code 15)
- 源熄灭 (Type 4, Code 0) – 非常罕见
- 重定向 (Type 5)
- 时间超时 (Type 11)

如果在 `netstat -s` 输出中注意到这些中的任何一个具有非零值，则它们完全可能来自 Internet，而你无法控制其生成。但是，如果你通过 `tcpdump` 看到这些类型的 ICMP 数据报到达防火墙的任何内部接口，则绝对值得花时间进一步调查。要显示内部接口上与 ping 测试流量无关的所有 ICMP 流量，请使用此命令：

```
tcpdump -eni {interface name} icmp and not icmp[0]=0 and not icmp[0]=8
```

## ARP 邻居表溢出

在防火墙内部接口与内部核心路由器之间没有私有传输网络的一个有趣副作用是，防火墙必须在其 ARP 缓存中维护远比平时多得多的 IP 地址到 MAC 地址映射。如果有数百或数千台工作站/服务器位于直接连接到防火墙各个接口的 VLAN 上，情况尤其如此。如此大型的网络当然会向网络上的所有站点（包括防火墙）泛洪远多得多的广播流量，从而导致整体网络吞吐量降低。

但是，在这种情况下可能发生的一种情况会严重损害防火墙的性能（在某些情况下几乎看起来像滚动中断）：防火墙 ARP 缓存溢出。默认情况下，R80.30 Gaia OS 有 4096 个可用的 ARP 缓存插槽默认值。这些 ARP 缓存插槽由防火墙的所有接口（包括无标记和有标记接口）共享。如果 ARP 缓存表填满，防火墙将无法为第 4097 台工作站缓存 IP 地址到 MAC 地址映射。在 ARP 缓存插槽可用之前，该工作站与防火墙之间的成功通信将不可能。一旦映射最终形成并缓存在防火墙的 ARP 表中，与该工作站的通信将成功，但另一台工作站的 MAC 到 IP 地址映射将成为“被排除者”。该过程将继续，防火墙连接问题似乎会随机地在整个网络中滚动，严重影响性能。

另一种无论你将 ARP 缓存空间调高多少都可能耗尽防火墙可用 ARP 缓存空间的问题情况如下：将防火墙的默认路由配置为以本地网络接口作为下一跳，而不是使用实际网关 IP 地址作为下一跳。大多数时候尝试这样做根本不会起作用，但如果你的上游 Internet 路由器上启用了代理 ARP，它将欣然回答 Internet 上每个 IP 地址的 ARP 请求，并用其自身 MAC 地址进行回复。在防火墙 ARP 缓存耗尽之前，Internet 连接将正常，届时“滚动中断”行为将开始，性能将变得极差。要在防火墙上检查此情况，请运行 netstat -rn | grep ^0.0.0.0。如果网关地址（第二列）列为 0.0.0.0，你肯定需要在维护窗口期间修复它。删除基于网络接口的下一跳，并添加与你的上游 Internet 路由器对应的正确下一跳网关 IP 地址。

你的防火墙上是否正在发生这种 ARP 缓存溢出？在防火墙上运行 dmesg | grep -i “table overflow”。如果没有返回输出，你可能没问题；但是，如果你看到大量“neighbour table overflow”消息，则防火墙上正在发生或已经发生了 ARP 缓存溢出，并且你可能在某种程度上正在看到上述描述的“滚动中断”症状。此问题的另一个症状是，当尝试从防火墙本身 ping 或以其他方式与某些直接连接的 IP 地址交互时，收到错误消息“connect: No buffer space available”。对某些 IP 地址的 ping 成功（因为该特定 IP 地址已存在 MAC 到 IP 地址映射），而其他 IP 地址则因没有映射且 ARP 缓存已满而以此错误消息失败。请注意，存在一个已知问题（在 R80.30 Jumbo HFA 107+ 中修复），其中 ARP 条目泄漏并可能不当地填充 ARP slab 缓存：sk157252: ARP table size keeps increasing.

不过，作为额外的合理性检查，在防火墙最繁忙的期间执行 arp -an | wc -l 以获取当前使用的活动 ARP 缓存插槽数量：

```
[Expert@firewall:0]# arp -an | wc -l
3212
[Expert@firewall:0]#
```

### 图 3-33: 通过 arp 命令统计 IP-MAC 地址映射数量

现在，转到防火墙的 Gaia Web 界面，选择 网络管理...ARP。ARP 表设置下的“最大条目”字段将显示可用的 ARP 表插槽最大数量：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_108_0.png)

### 图 3-34: Gaia Web 界面 ARP 最大条目设置

将显示的值与你先前运行的 `arp -an | wc -l` 命令给出的 ARP 表当前计数进行比较。如果 `arp` 命令报告的数字超过“最大条目”值的 50%，我建议将此最大条目值加倍，以确保为 ARP 缓存的潜在未来增长留出足够的余量。

此建议的依据：默认情况下，当总 ARP 条目数超过最大条目值的一半（默认值为 2048，即 4096/2）时，Gaia 已跨越 ARP 驱动程序中称为“gc2”的阈值。随后，Gaia 会自动进行激进的垃圾回收，试图将 ARP 缓存中的条目数量降回 gc2 阈值以下。此垃圾回收会向网络发送大量 ARP 请求，从而占用防火墙大量 CPU 时间，试图确定哪些 ARP 条目可以在正常过期前提前从缓存中过期。一般来说，应尽可能避免频繁激活这种对 ARP 缓存的激进垃圾回收。可以通过检查 /proc/net/stat/arp_cache 文件来了解垃圾回收调用统计信息，但该文件的内容晦涩且相当难以解释。

![](img/5214c9d373b0b50ce0e82c177e1d30e2_109_0.png)

除非绝对必要，请抵制随意将 ARP 最大条目调至允许的最高值 16384 的冲动（该限制在 R80.30 Jumbo HFA Take 107+ 中已提高到 131072）。适当大小的 ARP 缓存将有助于确保防火墙最高效的运行；4096 是一个合理的默认值，在大多数情况下你不需要更改它。对于 NIC 驱动程序要传输的每个帧，它都必须在 ARP 缓存中执行查找，以确定要发送的帧的正确目标 MAC 地址。允许 ARP 缓存不必要地增长远超其所需大小，将为防火墙发送的每个帧带来轻微的性能惩罚，因为 NIC 驱动程序执行的 ARP 缓存查找将比平时花费更长时间。

## 第 3 层性能优化：关键点

- 如果参与诸如 OSPF 之类的动态路由协议，请确保防火墙的路由表保持正确收敛，并且网络中某处没有持续的路由震荡。
- 在防火墙和内部核心路由器之间使用专用传输 VLAN；其他工作站或服务器不应放置在传输 VLAN 上。
- 网络中的非对称路径可能导致间歇性的单向性能问题。
- 不要依赖 ICMP 重定向机制进行正确路由。
- 确保在同一 IP 子网内一致地应用子网掩码以避免非对称，特别是在不通过 DHCP 动态分配 IP 地址的网络上。
- 当防火墙上实现整个 RFC1918 地址空间的路由，且内部核心路由器作为下一跳时，可能会发生核心路由器超网环路。
- 如果大量与 ping 测试流量无关的 ICMP 数据包到达防火墙的内部和/或 DMZ 接口，可能表明你的网络其他部分存在性能问题。
- ARP 邻居表溢出可能导致间歇性防火墙连接问题，尤其是在防火墙和内部核心路由器之间未使用专用传输 VLAN 的情况下。





# 第 4 章

# 基本 GAIA 3.10 优化

> 构建一款出色的独立硬件设备与构建一款出色的网络设备所需条件并不相同。前者可以作为一个基本封闭的系统运行。后者则完全依赖于其开放性。
>
> -Douglas Rushkoff

## 背景

在本章中，我们将对防火墙的 CPU 和内存利用率进行分析，为 CoreXL/SecureXL 调优做准备，并执行各种与 CoreXL 和 SecureXL 是否启用无关的 Gaia 优化。

一个重要的概念是，处理开销是在每个数据包级别产生的最小量，而不是按实际发送的每字节数据计算。一个处理大量小数据包（每个数据包的有效载荷只有几个字节）的系统，其工作强度几乎与处理相同数量数据包（每个数据包包含典型的 1500 字节 MTU 限制数据）的系统一样大。显然，即使 CPU 负载看起来相同，这两种场景下的整体数据吞吐量也会截然不同。几乎所有 Check Point 防火墙都支持巨帧，且巨帧通常与 41000-64000 系列设备一起部署，有时也与 13000-26000 系列设备一起部署，但由于通常需要进行大规模的网络架构变更以避免分片，因此在较低端型号中使用得少得多。

## Gaia 3.10 内核更新

本章假设您的防火墙正在使用新的 3.10 (RHEL7) 内核。本章中提供的大多数命令在 2.6.18 (RHEL5) 内核防火墙上仍然有效，但输出可能略有不同。关于 Gaia 2.6.18 内核的内容，请参阅《Max Power》第二版的第 4 章。另请注意，Gaia 3.10 不再支持 32 位模式运行，操作系统必须使用 64 位模式。本章中的发现和分析过程理想情况下应在第 1 章确定的防火墙最繁忙期间进行。

## 简介：用户空间防火墙 (USFW)

在执行本章中的任何发现命令之前，您必须确定防火墙上是否启用了用户空间防火墙 (USFW)。此功能是否默认启用取决于多种因素，例如核心数量、Gaia 内核版本和代码级别。USFW 早在 R80.10 版本中就已提供，但直到 R80.30 版本才开始在某些使用 Gaia 3.10 内核的防火墙硬件上默认启用。对于未启用 USFW 的防火墙，防火墙上的绝大多数 CPU 周期将在内核/系统空间中消耗。当启用 USFW 时，更多的 CPU 周期将改为在进程/用户空间中消耗。这一区别将极大地影响本章后面 top 命令报告的 CPU 值的解读。

从功能上讲，启用 USFW 的防火墙与未启用 USFW 的防火墙基本上表现相同。主要区别在于 Gaia 系统中防火墙工作进程实例（也称为内核实例或 INSPECT）的位置。当 USFW 被禁用（R80.20 及更早版本始终为默认值）时，防火墙工作进程实例作为 fwmod 驱动程序的多个独立实例化存在于 Gaia 内核中。防火墙工作进程的 CPU 处理在 top 等各种工具中显示为内核/系统空间执行（top 输出中的 si/sy）。

但是，当启用 USFW 时，无论配置了多少个防火墙工作进程，Gaia 内核中只加载一份 fwmod 驱动程序副本。每个单独的防火墙工作进程现在实现为在 Gaia 操作系统进程/用户空间中运行的 fwk* 进程，所有 *fwk** 进程由名为 *fwk_forker* 的进程管理。因此，防火墙工作进程的所有处理在 top 等各种工具中都显示为进程/用户空间执行（*us*）。USFW 本质上是 Check Point 的虚拟系统扩展 (VSX) 代码，仅定义了一个虚拟系统 (VS)。即使启用 USFW，防火墙状态表存储以及 SND/IRQ 核心上的所有 SecureXL 处理仍位于内核中。

对于未启用 USFW 的防火墙，CoreXL 可利用的核心数量存在限制，这是由于 Linux 内核限制禁止将超过 2GB 的代码加载到内核中。由于此内核限制，最多只能加载 40 个独立的 *fwmod* 驱动程序副本（每个 fwmod 副本约 48MB，48MB×40=1.92GB）；长期存在的 CoreXL 40 核心限制正是由此得出。

USFW 通过将防火墙工作进程实现为内核外的 *fwk** 进程来避免此内核内存限制，从而允许同时使用远超 40 个核心。在 USFW 范式下，从 SND/IRQ 核心访问防火墙工作进程实例现在涉及一次离开内核的操作，与 USFW 被禁用且防火墙工作进程作为内核内模块实现相比，这会带来大约 20% 的性能损失。因此，仅当使用 Gaia 内核 3.10 的 R80.30 及更高版本防火墙上，超出 40 个核心可访问的额外核心带来的处理能力能够抵消 20% 的性能损失时，才会启用 USFW。

对于拥有 32 个或更少核心的防火墙（无论是 32 个物理核心，还是启用了 SMT/超线程的 16 个核心），应禁用 USFW 以获得更好的防火墙性能。如果存在 32 个或更少核心且您的防火墙上启用了 USFW，我建议在尝试禁用之前先与 Check Point TAC 联系，以确定启用 USFW 的原因。

## USFW：发现

**问题：我的防火墙上是否启用了 USFW？**

答案：运行 `lsmod` 命令，并参考以下截图，了解在默认 2/6 CoreXL 划分的 8 核心防火墙上结果的解释：

```
[Expert@FW:0]# lsmod
Module                  Size
vrrp_lkmmmod            299136
8021q                   56592
vmmemctl                44456
button                  40480
bfd_lkmmmod             187648
adpmod                  14107144
wrpmod                  43648
fwmod                   48409412
simmod_0                18540592
bridge                  103528
llc                     42160
```

```
[Expert@FW:0]# lsmod
Module                  Size
vrrp_lkmmmod            299136
vmmemctl                44456
button                  40480
bfd_lkmmmod             187648
adpmod                  14107144
wrpmod                  43648
fw_5                    48409412
fw_4                    48409412
fw_3                    48409412
fw_2                    48409412
fw_1                    48409412
fw_0                    48409412
simmod_0                18540592
bridge                  103528
llc                     42160
```

图 4-34：使用 `lsmod` 检查 8 核心防火墙上的 USFW 状态

## 软件 blade 性能影响

> 问题：防火墙上启用了哪些软件功能/blade，它们的一般性能影响是什么？

答案：确定这一点的最简单方法是在 SmartConsole 中打开防火墙对象进行编辑，在“网络安全”选项卡的“常规属性”屏幕底部，您将看到一系列复选框。功能旁边的勾选表示该功能已启用。或者，要通过 CLI 获取此信息，请运行 enabled_blades 命令。从 SmartConsole GUI 运行许可证报告也可以用于显示所有受管网关中启用了哪些 blade 的便捷摘要，生成单个 PDF 报告。许可证报告可在此处访问：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_115_0.png)

### 图 4-35：R80+ SmartConsole 许可证报告

以下是安全网关上可用 blade 的列表，并根据我的经验，列出了启用每个 blade 所带来的相对性能影响。目前，您只需记下防火墙上启用了哪些 blade 即可；在后续章节中，我们将探讨如何调优和优化这些 blade 的性能。





### 表 2：各防火墙功能的相对性能影响

| 功能 | 性能影响 | 备注 |
|---|---|---|
| 防火墙 & NAT | 低 | 始终启用 |
| IPSec VPN | 低->中 | 取决于加密/解密流量的大小，以及是否存在 AES-NI |
| 移动访问 | 低->中 | 取决于 VPN 流量的大小，Sticky Decision Function 在 ClusterXL 负载共享下被强制启用 |
| IPS | 低->高 | 变化很大 |
| 反僵尸 | 中** | |
| 反病毒 | 中->高** | |
| 身份感知 | 低 | 如果未使用 Identity Agent，在大型 Windows 域中会大量使用防火墙进程 |
| 监控 | 低 | |
| 应用程序控制 & URLF | 低** | |
| 内容感知 | 中->高** | 大量使用防火墙进程*** |
| DLP | 极高** | 大量使用防火墙进程*** |
| 威胁模拟 | 中** | 部分使用防火墙进程*** |
| 威胁提取 | 中** | 部分使用防火墙进程*** |
| QoS | 低 | 在 R80.20+ 中由 SecureXL 处理 |

** 如果通过 HTTPS 检查策略为该模块启用了 HTTPS 检查，则可能会产生极高的性能影响（在第 11 章中介绍）。

*** “进入进程空间的次数”用于流量处理的情况在第 11 章中介绍。

## "top" & "free" Gaia/Linux 命令

问题：当前防火墙的 CPU 负载是多少？

答案：从专家模式运行命令 top。您的整个屏幕将立即显示系统中最繁忙进程的列表。我们要关注的行如下：

```
top - 13:26:41 up 1:19, 2 users, load average: 0.21, 0.23, 0.23
Tasks: 202 total, 1 running, 201 sleeping, 0 stopped, 0 zombie
%Cpu(s): 0.1 us, 0.3 sy, 0.0 ni, 99.6 id, 0.0 wa, 0.0 hi, 0.0 si, 0.0 st
KiB Mem : 12179708 total, 9934580 free, 1152876 used, 1092272 buff/cache
KiB Swap: 8385924 total, 8385924 free, 0 used. 10276736 avail Mem
```

| 进程 ID | 用户 | 优先级 | 优先值 | 虚拟内存 | 常驻内存 | 共享内存 | 状态 | CPU 占用 | 内存占用 | CPU 时间 | 命令 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 17383 | admin | 0 | -20 | 214722 | 655816 | 202740 | S | 5.9 | 5.4 | 4:29.44 | 5 fwk0_dev- |
| 32011 | admin | 20 | 0 | 7038 | 1532 | 1024 | R | 1.0 | 0.0 | 0:00.33 | 5 top__ |
| 1 | admin | 20 | 0 | 2584 | 680 | 576 | S | 0.0 | 0.0 | 0:01.50 | 0 init |
| 2 | admin | 20 | 0 | 0 | 0 | 0 | S | 0.0 | 0.0 | 0:00.03 | 1 kthreadd |
| 3 | admin | 20 | 0 | 0 | 0 | 0 | S | 0.0 | 0.0 | 0:00.01 | 0 ksoftirqd/ |
| 4 | admin | 20 | 0 | 0 | 0 | 0 | S | 0.0 | 0.0 | 0:00.00 | 0 kworker/+ |
| 5 | admin | 0 | -20 | 0 | 0 | 0 | S | 0.0 | 0.0 | 0:00.00 | 0 kworker/+ |
| 7 | admin | rt | 0 | 0 | 0 | 0 | S | 0.0 | 0.0 | 0:00.03 | 0 migration+ |
| 8 | admin | 20 | 0 | 0 | 0 | 0 | S | 0.0 | 0.0 | 0:00.00 | 0 rcu_bh |
| 9 | admin | 20 | 0 | 0 | 0 | 0 | S | 0.0 | 0.0 | 0:03.19 | 0 rcu_sched |
| 10 | admin | 20 | 0 | 0 | 0 | 0 | S | 0.0 | 0.0 | 0:00.00 | 0 rcub/0 |
| 11 | admin | 20 | 0 | 0 | 0 | 0 | S | 0.0 | 0.0 | 0:00.19 | 0 rcus/0 |
| 12 | admin | rt | 0 | 0 | 0 | 0 | S | 0.0 | 0.0 | 0:00.02 | 0 watchdog+ |

图 4-36：显示聚合 CPU 负载的 top 命令

在 %Cpu(s) 行上，是您防火墙处理负载的实时摘要，已在所有核心之间平均。在大多数禁用了用户空间防火墙 (USFW) 的生产防火墙上，大部分 CPU 时间都花费在系统/内核空间 (sy) 和处理软中断 (si) 上。让我们详细检查每个字段。

### Top 输出：“us” – 进程空间

用于服务进程的 CPU 周期。如果禁用了 USFW，您可能会看到大量 fw_worker 进程；如果启用了 USFW，则会看到大量 fwk* 进程占用大量 CPU。在启用了 CoreXL 的系统上这是正常的（我们将在第 6 章详细介绍 CoreXL）。fw_worker 进程代表在禁用 USFW 的多核 Check Point 防火墙上利用 CoreXL 的防火墙工作器内核实例。fwk* 进程代表在启用 USFW 时在进程空间中运行的防火墙工作器。如果除 fw_worker/fwk* 以外的进程消耗了过多的 CPU 时间（>40%），则情况可能需要进一步检查。忽略显示在方括号 [ ] 中的任何进程，因为这些是 Gaia 内核/系统线程。在 top 显示的更下方，您将能够看到当前正在消耗 CPU 的顶级进程。查看 %CPU 列。是否有一个进程使用了大量 CPU？它可能是一个失控进程，或者是一个不断崩溃并重新启动的进程。运行命令 cpwd_admin list：

```
[Expert@firewall:0]# cpwd_admin list
APP         PID  STAT  #START  START_TIME           MON  COMMAND
HISTORYD    5695  E     1       [08:05:30] 15/3/2015 N  cpview_his
CPD         5698  E     1       [08:05:30] 15/3/2015 Y  cpd
MPDAEMON    5822  E     1       [08:05:31] 15/3/2015 N  mpdaemon ,
CPHAMCSET   6015  E     1       [08:05:35] 15/3/2015 N  cphamcset
CI_CLEANUP  6027  E     1       [08:05:40] 15/3/2015 N  avi_del_tm
CIHS        6031  E     1       [08:05:40] 15/3/2015 N  ci_http_se
FWD         6045  E     1       [08:05:41] 15/3/2015 N  fwd
FWM         6050  E     1       [08:05:41] 15/3/2015 N  fwm
STPR        6053  E     1       [08:05:41] 15/3/2015 N  status_prc
CPSM        6438  E     1       [08:05:44] 15/3/2015 N  cpsmon
CPVIEWD     6921  E     1       [08:05:59] 15/3/2015 N  cpviewd
SVR         7770  E     1       [08:05:41] 15/3/2015 N  SVRServer
CPSEAD      7852  E     1       [08:06:02] 15/3/2015 N  cpsead
CPWMD       7924  E     1       [08:06:04] 15/3/2015 N  cpwd -D -
CPHTTPD     7927  E     1       [08:06:04] 15/3/2015 N  cp_http_se
DASERVICE   7952  E     1       [08:06:04] 15/3/2015 N  DAService_
```

图 4-37：使用 cpwd_admin list 查找重新启动的防火墙进程

此命令显示关键防火墙进程上次重新启动的时间。Check Point 看门狗守护进程 (cpwd) 监控的所有进程的 START_TIME 值应彼此非常接近，并大致对应系统首次启动的时间。使用 uptime 命令进行确认。如果某个进程的 START_TIME 与其他进程不接近，请查看防火墙上的目录 /var/log/dump/usermode，因为可能存在任何已崩溃进程的核心转储。这些核心转储可以提交给 Check Point TAC 以确定根本原因。有进取心的个人可以尝试通过提取函数堆栈对核心文件本身进行一些事后分析，这可以指示在终止时正在尝试哪些特定操作。此过程需要安装 GDB 调试器，并在此处记录：sk77080：如何使用 GDB 从用户模式进程获取函数堆栈。此外，可以使用 cpview 工具跟踪由 cpwd 重新启动的监控进程的运行计数：

```
CPVIEW.Overview

Overview SysInfo Network CPU Software-blades Advanced
- More info available by scrolling up -
Concurrent connections          5
--------------------------------------------------------------------------------
Disk space (top 3 used partitions):

Partition   Total MB   Used MB   Free MB
/           14,878     8,059     6,051
/boot       288        23        250
/var/log    39,677     1,597     36,031
--------------------------------------------------------------------------------
Events:

# of monitored daemons crashes since last cpstart   0
```

图 4-38：从 cpview 查看监控守护进程崩溃

对于某些进程，有一个日志文件可用，如果进程在异常终止前正在记录任何错误，这可能会很有帮助：

- fwd: $FWDIR/log/fwd.elg
- vpnd: $FWDIR/log/vpnd.elg
- cpd: $CPDIR/log/cpd.elg
- dlpu: $FWDIR/log/dlpu.elg
- ted: $FWDIR/log/ted.elg
- scrubbd: $FWDIR/log/scrubbd.elg
- rad: $FWDIR/log/rad.elg

例如，要查看 **fwd** 进程日志的最新条目，请键入 `tail $FWDIR/log/fwd.elg`。要识别这些或可能遇到的任何其他守护进程名称的功能，请参阅 sk97638：Check Point 进程和守护进程。

但是，假设您在 **top** 输出中看到一个看起来奇怪的进程正在占用 CPU：

| 进程 ID | 用户 | 优先级 | 优先值 | 虚拟内存 | 常驻内存 | 共享内存 | 状态 | CPU 占用 | 内存占用 | CPU 时间 | 命令 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 15215 | admin | 25 | 0 | 660m | 180m | 144m | R | 94 | 0.0 | 2019:18:16 | /bin/cat |

图 4-39：正在消耗过多 CPU 的进程

嗯？为什么 **cat** 命令在吃掉这么多 CPU，是哪个进程启动了这个怪兽？内置的 Gaia 工具 **pstree** 可以帮助我们找到答案：

```
[Expert@gw:0]# pstree
init+-acpid
|-cpwd+-+-CpvnWMD
| |-fw_full+-+cp_file_convert---20*[cp_file_convert]
| |-scrubd---configure_scrub---configure_scrub-+-cat
| | |-fold
| | `-tr
|
```

图 4-40：使用 pstree 帮助识别占用 CPU 的进程

事实证明，此进程与 **scrubbd** 进程相关，sk97638：Check Point 进程和守护进程将其列为威胁提取模块功能的一部分。使用



pstree 可以帮助我们确定失控进程的来源，当进程本身的名称（或其参数）不足以确定其用途，以及我们是否应采取措施时。

另一个可为消耗过多 CPU 的神秘进程提供洞察的命令是 lsof（LiSt Open Files）。一旦确定了进程 ID（本示例中的 15215），请运行 lsof -p 15215。输出将显示进程当前正在访问的所有文件，以及进程当前正在监听的所有打开的网络连接和 TCP/UDP 端口（如有）。Linux 命令 peekfd 也可用于主动监视特定进程所有文件描述符上的读写操作，以获取更多洞察。

最后一个选项，保证能满足即使是最渴望获取有关烦人进程信息的用户，就是安装 strace 二进制文件（类似于 Solaris 上的 truss 命令），并使用 -p 选项将其动态附加到有问题的进程上。这允许实时监控进程发出的所有系统调用，以尝试确定它试图完成什么。strace 未默认包含在 Gaia 中（且其使用未获官方支持），但您可以安装此处提供的预编译 64 位 CentOS 版本的 strace：
http://vault.centos.org/3.8/os/x86_64/RedHat/RPMS/strace-4.5.14-0.EL3.1.x86_64.rpm

## Top 输出：“sy” & “si” – 系统空间

top 输出中用于服务内核驱动程序和模块的 CPU 周期。在未启用 USFW 的防火墙上，通过 top 看到绝大多数 CPU 周期消耗在这两个区域是正常的，因为 Check Point INSPECT 和 SecureXL 内核驱动程序在防火墙上执行大部分安全检查功能。在禁用 USFW 的防火墙上，防火墙路径/SPSLXL/CPASXL 路径处理通常显示为 sy 空间中的 CPU 使用率；加速路径和 SofaIQ 处理显示为 si 空间中的 CPU 使用率（各种处理路径在第 7 章中介绍）。与运行在进程空间中的进程不同，对系统空间中哪个服务或功能消耗过多 CPU 的可见性有限。但是，通过运行 cpview 并选择 CPU...Top Connections，可以按 CPU 消耗量查看顶级单个连接，从而获得一些洞察。此使用数据可以针对所有防火墙工作进程实例进行汇总，或在需要时针对单个实例查看。

## Top 输出：“wa” – 等待 I/O 操作

此值在您的防火墙上最多应在 0% 到 5% 之间。此字段指定 CPU 在等待某种 I/O 操作完成时被阻塞（无法执行其他任何操作）的时间量。最常见的原因是等待防火墙硬盘响应请求。在防火墙启动后不久，这可能会发生相当多次，因为所需的可执行代码正从硬盘调入并缓存在 RAM 中。在策略加载期间，此数字也会在几秒钟内激增，这完全正常。但是，在配置合适的防火墙上，此 wa 活动最终应几乎降至零。如果 CPU 持续有超过 5% 的时间浪费在等待状态中，那么您的防火墙几乎可以肯定 RAM 不足，或正在经历某种硬件外围设备的问题。

## Top 输出：“hi” & “st” – 硬件中断 & “被窃取” CPU 周期

用于服务硬件中断（hi）的 CPU 周期，以及在虚拟化环境中由虚拟机管理程序请求但被拒绝（st-“被窃取”）的 CPU 周期。在典型防火墙上，硬件中断不应超过总 CPU 利用率的 15%。大多数防火墙硬件中断是帧从 NIC 硬件缓冲区通过直接内存访问（DMA）传输到 Gaia 接收套接字缓冲区，如第 2 章“帧的生命周期中的一毫秒”第 3 阶段中所述。“hi”值大于 15% 应予以调查，可能表明硬件组件出现故障或即将失效。在 Check Point 防火墙设备或“裸机”（即非虚拟化）开放硬件防火墙上，报告的 steal（st）百分比应始终为零。

## Gaia 内存管理

运行命令 `free -m`。提供一些示例输出：

```
[Expert@gw-34149f:0]# free -m
              total        used        free      shared  buff/cache   available
Mem:        11894      1126       9699         4        1068       10034
Swap:        8189         0        8189
```

图 4-41：使用 free -m 查看 Gaia 内存统计信息

让我们详细讨论此输出；第二行的第一个数字（本示例输出中的 11894）是防火墙上安装的 RAM 总量，或者至少是操作系统识别的容量。第二个数字（1126）是为所有目的消耗的 RAM 总量，包括实际代码执行以及缓冲和缓存。`Free`（9699）表示根本没有用于任何目的的内存量。`shared` 通常是一个微不足道的小数字。`buff/cache` 表示为磁盘 I/O 操作的缓存和缓冲分配的 RAM。分配给缓冲和缓存的 RAM 未用于实际代码执行，如果需要更多 RAM 用于代码执行，大部分可以随时释放和重新分配。列在 `available` 下的最后一个数字（10034）显示可用于代码执行的真实内存量，这可能涉及部分回收当前用于缓冲和缓存的内存。它大致等于 `free` 指示的值，加上 `buff/cache` 中如果需要用于代码执行可以“放弃”的部分。

理想情况下，free 命令输出的第三行应报告交换使用量为零，如上一张屏幕截图所示。如果此值非零，则表示防火墙在某个时刻可用 RAM 不足，不得不将至少一部分分配给进程的系统内存分页到磁盘。此“交换使用”数字越大，性能损失越大。由于 RAM 不足而使用虚拟内存会对防火墙性能产生高度破坏性的影响，应尽可能避免。

问题：我的系统可用内存不足，如 free -m 输出第二行所示，且/或“交换使用”显示为非零。防火墙上是什么在消耗这么多内存？

答案：运行 top 命令，然后按 M（大写 M）。这将更改默认排序（通常先显示 CPU 使用率最高的进程），现在将先显示内存使用量最高的进程。再次忽略 fw_worker 进程（如果禁用 USFW）和 fwk* 进程（如果启用 USFW），我们将在后面章节中讨论这些进程。您是否在 RES 列中看到任何其他进程使用了极大量内存？该进程可能是失控进程，或者存在内存泄漏。根据有问题的进程的身份，您可能可以终止它（并让它自动重启）而不会导致服务中断。如需协助做出此判断，请联系 Check Point TAC。有关防火墙上各种进程和守护进程角色的更多信息，请参阅此 SK：sk97638: Check Point 进程和守护进程。

## 防火墙磁盘空间检查

问题：我的防火墙磁盘空间是否不足？

答案：运行命令 df -h。如果任何分区显示利用率超过 90%，则需要尝试清理文件。确定哪个分区几乎已满（以下示例中的 /var/log）并运行此命令：

```
find /var/log -mount -type f -size +1000000 -ls
```

查看最大的文件，如果可能请将其删除；旧的 cpinfo 或调试捕获经常占用大量磁盘空间，可以删除。如果 find 输出中没有显示文件，请从命令的 +1000000 部分中删除零，然后再次运行。如果您似乎找不到任何可删除的大型用户生成文件，请尝试 Check Point 提供的此处清理脚本：sk91060: 在 Security Gateway / Security Management Server 升级后删除旧的 Check Point 软件包和文件。如果您仍无法在 Gaia 上释放足够的磁盘空间，请考虑使用 lvm_manager 脚本重新分配分区大小，详情请见此处：sk95566: 通过管理分区大小。




Gaia OS 上的 LVM 管理器。请注意，在 R80 及更高版本中，`lvm_manager` 工具只有在系统先启动到维护模式后才能成功使用。

## 固态硬盘（SSD）注意事项

一些较新的 Check Point 设备可选配固态硬盘（SSD），而非“旋转铁锈”传统硬盘。SSD 与传统硬盘的使用对防火墙完全启动后的转发和检测性能绝无影响，也不会以任何方式影响我们的性能调优工作。然而，在防火墙中使用 SSD 将带来一些其他附加好处，例如：

- 计划重启、升级或崩溃后的启动时间将显著缩短。
- 策略安装时间中取决于防火墙完成策略存储和加载到防火墙工作进程的部分将显著缩短。
- 由于没有活动部件，SSD 的平均无故障时间（MTBF）值大得多，应更可靠。
- 相对而言，只要日志传输到 SMS/MDS 正常运行，防火墙极少向硬盘写入数据；因此，在防火墙硬件本身退役之前，SSD 因过多写操作而“磨损”的可能性可以忽略不计。
- 版本升级和以 CPUSE 形式应用 Jumbo HFA 将显著加快。

有关最新 SSD 相关更新，请参见此处：sk113053: FAQ - 固态硬盘（SSD）在 3200、5000、15000、23000 设备上。

## Check Point 特定命令

Check Point 的代码依赖于通过 Gaia 操作系统分配的内存可用性。在接下来的章节中，我们将确定是否存在可能严重影响整体防火墙性能的内存短缺。

## 内存分配失败

**问题：** 防火墙在处理流量时是否正在耗尽内存等资源？

**答案：** 在防火墙上运行命令 **fw ctl pstat**。关注 **系统/虚拟系统容量摘要**、**系统内核内存 (smem)** 和 **内核内存 (kmem)** 部分，请注意，输出将根据是否启用 USFW 而略有不同：

```
[Expert@R80.30:0]# fw ctl pstat
System Capacity Summary:
Memory used: 9% (545 MB out of 5804 MB) - below watermark
Concurrent Connections: 1 (Unlimited)
Aggressive Aging is enabled, not active

Hash kernel memory (hmem) statistics:
Total memory allocated: 608174080 bytes in 148480 (4096 bytes) blocks using 1 pool
Total memory bytes used: 0 unused: 608174080 (100.00%) peak: 88326636
Total memory blocks used: 0 unused: 148480 (100%) peak: 22395
Allocations: 1660489 alloc. 0 failed alloc. 1102104 free

System kernel memory (smem) statistics:
Total memory bytes: 1000758256 peak: 1016627560
Total memory bytes wasted: 172802326
Blocking memory bytes used: 12808540 peak: 12922172
Non-Blocking memory bytes used: 887949716 peak: 1003705388
Allocations: 9620 alloc. 0 failed alloc. 1277 free, 0 failed free
vmalloc bytes used: 977611160 expensive: no

Kernel memory (Kmem) statistics:
Total memory bytes used: 475353292 peak: 491295256
Allocations: 1667777 alloc 0 failed alloc
1103393 free, 0 Failed free

External Allocations: 0 for packets, 8234049 for SKXL
```

图 4-42：查看 Check Point 内核内存统计信息 – USFW 已禁用

```
[Expert@FW:0]# fw ctl pstat

Virtual System Capacity Summary:
Physical memory used: 25% (18419 MB out of 71447 MB) - below watermark
Kernel memory used: 1% (1375 MB out of 71447 MB) - below watermark
Virtual memory used: 18% (17149 MB out of 93357 MB) - below watermark
Used: 16591 MB by FW, 544 MB by zero
Concurrent Connections: 7 (Unlimited)
Aggressive Aging is enabled, not active

Hash kernel memory (hmem) statistics:
Total memory allocated: 1436233440 bytes in 352018 (4096 bytes) blocks
Total memory bytes used: 0 unused: 1436233440 (100.00%) peak: 1971117284
Total memory blocks used: 0 unused: 352018 (100%) peak: 439266
Allocations: 43369122 alloc, 0 failed alloc, 37729044 free

System kernel memory (smem) statistics:
Total memory bytes used: 4656468492 peak: 5861247884
Total memory bytes wasted: 315502068
Blocking memory bytes used: 1504797816 peak: 2105181648
Non-Blocking memory bytes used: 3151670676 peak: 3756066236
Allocations: 1061990 alloc, 0 failed alloc 599674 free, 0 failed free
vmalloc bytes used: 0 expensive: no

Kernel memory (kmem) statistics:
Total memory bytes used: 4410601548 peak: 5629152256
Allocations: 43907751 alloc, 0 failed alloc
38186661 free, 0 failed free
```

图 4-43：查看 Check Point 内核内存统计信息 – USFW 已启用

如果 **smem** 或 **kmem** 报告任何分配失败，则系统内存不足，这肯定会影响性能。在 **哈希内存 (hmem)** 下的分配失败不那么严重；基本上防火墙想要分配一些 RAM 以通过哈希优化状态表中的搜索，但由于 RAM 短缺而无法做到。防火墙状态表查找仍然会成功；它们只是不会那么优化。

## 连接表溢出

问题：在防火墙最繁忙的时期，我们看到间歇性的新连接失败。并发连接数的状态表限制是多少？我的防火墙是否已达到该限制？

答案：默认情况下，新 Gaia 防火墙安装上并发连接数没有配置硬限制。在 SmartConsole 中防火墙对象的容量优化屏幕上，新 Gaia 安装的默认设置为“自动”，如下所示：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_129_0.png)

图 4-44：容量优化屏幕 – “自动”设置

通常，启用“自动”设置时，唯一的限制因素是防火墙上可用于跟踪连接的物理内存数量。检查防火墙在此屏幕上的设置。如果它未设置为“自动”且您的防火墙使用 Gaia OS，则应立即将其设置为“自动”并安装策略。如果防火墙是从 SecurePlatform 或 IPSO 升级而来（不支持自动连接表大小），则升级后任何硬编码的连接表限制都将保留在 Gaia 中。

如果防火墙对象上仍然设置了硬限制（假设它是 SecurePlatform/IPSO 默认值 25,000），您可以通过在防火墙上执行命令 `fw tab -t connections -s` 来检查防火墙是否已达到该限制。如果 PEAK 的值为 25,000，则自启动以来的某个时间点，防火墙在状态表中已没有空间来跟踪新连接。在这种情况下，任何超过 25,000 的新连接尝试都会被丢弃，无论安全策略匹配了哪条规则，因为防火墙无法跟踪该连接。发生这种情况时，防火墙性能将非常糟糕，因为有些连接会成功（当有几个连接表空闲槽时），有些连接会失败（当达到限制时）。如果使用 Gaia，请务必确保此设置为“自动”！有关此屏幕上其他选项以及如何处理连接表限制的更多信息，请参阅：sk39555: 容量优化和连接表 和 sk35990: 连接表限制容量在 CoreXL 中的行为。

问题：我的连接表正在跟踪非常大量的连接，远超应有数量，并且正在影响防火墙性能。我如何查看哪些源 IP 地址占用了最多的连接表槽位？

答案：在防火墙上运行此命令：

```
fw tab -u -t connections |awk '{ print $2 }'|sort -n |uniq -c|sort -nr|head -10
```

这个实用命令将提供类似这样的输出：

12322 0a1e0b53
212 0a1e0b50
...

输出中的第一个数字将是消耗的连接表槽位数量，第二个值将是十六进制中的违规源 IP 地址。主要违规者将首先列出。在我们的示例中，主要违规者是 0a1e0b53（0a=10，1e=30，0b=11，53=83）或 10.30.11.83。此 IP 地址正在消耗连接表中约 12,322 个槽位，对于单个 IP 地址来说这相当过度，除非它是某个


某种代理服务器或终端服务器。要查看顶级目标 IP 地址，请在上述命令的 awk 部分中将“$4”替换为“$2”。如果违规 IP 地址不是某种服务器，则导致此行为的经典场景如下：

- 主机感染了某种自传播病毒或蠕虫，正在发送成千上万个短暂的连接请求
- 主机正在运行端口扫描，或者是正在执行某种网络发现的网络管理系统 (NMS)，该发现涉及发送非常大量的连接请求（例如审计员、渗透测试人员，或者是 CEO 极其无聊但非常聪明的孩子的情况）

要处理这种令人烦恼的情况（除了不太礼貌地告诉肇事者停止之外），诸如设置网络配额等补救措施在第 12 章中有介绍。如果您需要查看原始连接表条目以试图了解更多情况，即使使用 `-f`（格式）选项将十六进制 IP 地址转换为更易读的“点分十进制”表示法，解释 `fw tab -u -t connections` 命令的输出也可能很困难。在此命令的输出中，每个“连接”由至少两个“流”（c2s 和 s2c）表示，分别位于不同行上，如果连接经过 NAT 转换，则每个连接会显示四个独立的流。

一个可以以更易于人类阅读的方式显示连接状态表的替代命令是 `fw ctl conntab`。此命令已存在很长时间，但直到最近才由 Check Point 记录在案。此命令的输出为每个单独连接显示一行换行内容，并包含许多其他有用信息，例如连接空闲计时器的当前值（已圈出）和匹配的访问策略规则编号：

```
[Expert@fw:0]# fw ctl conntab
<(outbound, src=[172.31.128.251,40870], dest=[8.8.8.8,53], UDP);
18/40 rule=0, service=domain-udp(333), Ifnsin=2, Ifnsout=2, conn
modules: RTM2>
<(inbound, src=[192.0.2.222,1247], dest=[146.20.132.177,80], TCP);
3587/3600 rule=7, tcp state=TCP_ESTABLISHED, service=http(366),
Ifnsin=1, Ifnsout=2, conn modules: NAT, RTM2, SeqVerifier>
<(inbound, src=[192.0.2.222,1059], dest=[23.35.204.171,80], TCP);
3554/3600 rule=7, tcp state=TCP_ESTABLISHED, service=http(366),
Ifnsin=1, Ifnsout=2, conn modules: NAT, RTM2, SeqVerifier>
<(inbound, src=[192.0.2.222,1162], dest=[74.125.124.113,80], TCP);
3559/3600 rule=7, tcp state=TCP_ESTABLISHED, service=http(366),
Ifnsin=1, Ifnsout=2, conn modules: NAT, RTM2, SeqVerifier>
<(inbound, src=[192.0.2.222,1474], dest=[172.217.1.70,443], TCP);
3572/3600 rule=7, tcp state=TCP_ESTABLISHED, service=https(368),
Ifnsin=1, Ifnsout=2, conn modules: NAT, RTM2, SeqVerifier>
```

图 4-45: 使用 fw ctl conntab 查看连接空闲计时器

fw ctl conntab 命令确实有几个需要注意的限制，主要是有时空闲计时器可能会显示毫无意义的值（将在未来的 Jumbo HFA 中修复，请参阅 CheckMates 这里：R80.20 奇怪行为 - 随机 TCP 会话超时值 - fw ctl conntab），以及在某些情况下 fw ctl conntab 只会显示编号最低的防火墙工作器实例的连接，而不会显示所有实例，如这里所述：sk126573: 启用 CoreXL 时“fw ctl conntab”输出不正确。

另一个可提供有关谁正在占用连接表插槽的更多可见性的有用工具是 Craig Dods 编写的“Check Point Top Talkers”脚本：http://expert-mode.blogspot.com/2013/05/checkpoint-top-talkers-script-display.html.

## 使用 cpview 监控 Gaia OS

通过 cpview 工具可以获取关于防火墙 Gaia OS 的大量监控信息。更令人兴奋的是，cpview 提供的出色统计信息不仅可以实时查看，还可以查看历史统计信息。默认情况下，所有 Check Point 防火墙都会存储 30 天的历史统计信息，可通过 cpview 访问。cpview 的历史模式可以通过传递 -t 选项来访问；启用后，您可以在 cpview 的大多数可用屏幕上以 60 秒为增量“向前步进”或“向后步进”。您可能已经猜到，cpview 的历史模式对进行性能问题事后分析或在间歇性问题发生后进行故障排除绝对非常有价值。第 13 章详细介绍了 cpview 的这种历史模式。

目前我们将专注于使用 cpview 实时监控 Gaia 操作系统的健康状况和利用率；让我们直接通过一些截图进入主题，这些截图显示了可能是五个最有用的 Gaia 相关屏幕。这些屏幕没有附加评论，并且应该相当不言自明。

## CPVIEW 概览

概览 系统信息 网络 CPU I/O 软件刀片 硬件运行状况

CPU:

CPU 数量: 8

| CPU | 使用率 % |
| --- | --- |
| 2 | 3% |
| 3 | 2% |
| 4 | 2% |

内存:

| | 总计 MB | 已用 MB | 空闲 MB |
| --- | --- | --- | --- |
| 物理内存 | 7,843 | 3,627 | 4,216 |
| FW 内核 | 5,604 | 545 | 5,258 |
| 交换空间 | 8,189 | 0 | 8,189 |

网络:

| | |
| --- | --- |
| 比特/秒 | 27,536 |
| 数据包/秒 | 5 |
| 连接/秒 | 0 |
| 并发连接数 | 7 |

图 4-46: cpview 概览屏幕

## 概览 系统信息 网络 CPU I/O 软件刀片 硬件运行状况

### 配置信息:
- 平台: Gaia 64Bit
- 配置: Check Point 安全网关
- CoreXL 状态: 已启用
- CoreXL 实例数: 6
- SMT 状态: 不支持

### 常规信息:
- 系统运行时间: 0 天, 00:17:01
- 最后一次策略安装时间: 2019年12月16日 13:50:11
- 最后一次策略名称: 标准

### 版本信息:
- fwl_wrapper 软件包版本: R80.30

| | 分支名称 | 构建号 |
|---|---|---|
| FW 用户模式 | heat_main | 993000484 |
| FW 内核 | heat_main | 993000478 |
| 加速模块 | heat_main | 993000200 |
| Adpdrv 模块 | heat_main | 993000155 |
| SIM 模块 | heat_main | 993000202 |

## CPVIEW 网络.接口.流量 2019年12月16日

概览 系统信息 网络 CPU I/O 软件刀片 硬件运行状况

### 流量接口

### 流量概览

RX 流量:

| 接口 | 数据包 | pps | 峰值 | Mbits |
|---|---|---|---|---|
| lo | 44,222 | 1 | 360 | 378 |
| eth0 | 1,175 | 1 | 8 | 0 |
| eth1 | 2,678 | 0 | 11 | 21 |
| 总计 | 48,075 | 2 | 379 | 400 |

TX 流量:

| 接口 | 数据包 | pps | 峰值 | Mbits |
|---|---|---|---|---|
| lo | 44,222 | 1 | 300 | 378 |
| eth0 | 2,160 | 5 | 10 | 11 |
| eth1 | 2,224 | 1 | 15 | 1 |
| 总计 | 48,606 | 7 | 385 | 391 |

错误和丢弃:

| 接口 | RX 丢弃 | RX 错误 | TX 丢弃 | TX 错误 |
|---|---|---|---|---|
| lo | 0 | 0 | 0 | 0 |
| eth0 | 0 | 0 | 0 | 0 |

图 4-48: cpview 网络.接口.流量屏幕

## CPVIEW.CPU.顶级连接 12月16日

概览 系统信息 网络 CPU I/O 软件刀片 硬件运行状况

概览 顶级协议 顶级连接

实例 0-5

实例0 实例1 实例2 实例3 实例4 Instanc

### CPU 利用率

平均连接 CPU 利用率 0.00%

| 顶级连接 | 连接数 | CPU 利用率 |
|---|---|---|
| 顶级连接 | 0 | 0.00% |
| 其他连接 | 4 | 0.00% |
| 总连接数 | 4 | 0.00% |

顶级连接

连接 协议 CPU 占用百分比

图 4-49: cpview CPU.顶级连接屏幕

## CPVIEW.I/O

概览 系统信息 网络 CPU I/O 软件刀片 硬件-

### 概览

### 每秒请求数:

| 设备 | 合并读取 | 合并写入 | 读取 | 写入 |
|---|---|---|---|---|
| sda | 0.00 | 17.58 | 0.00 | 7.67 |
| dm-0 | 0.00 | 0.00 | 0.00 | 20.38 |
| dm-1 | 0.00 | 0.00 | 0.00 | 4.87 |

### 每秒读取/写入:

| 设备 | 读取 KB | 写入 KB |
|---|---|---|
| sda | 0.00 | 101.03 |
| dm-0 | 0.00 | 81.54 |
| dm-1 | 0.00 | 19.48 |

### 平均值:

| 设备 | 请求大小 | 队列大小 | 等待 | 服务 |
|---|---|---|---|---|
| sda | 13.15 | 0.00 | 1.97 | 0.43 |
| dm-0 | 4.00 | 0.00 | 1.25 | 0.13 |
| dm-1 | 4.00 | 0.00 | 1.40 | 0.09 |

### CPU 利用率:

图 4-47: cpview I/O 屏幕





## sar 命令

运行某种持续的系统监控脚本是系统管理员用来“现场”捕捉性能下降并保留统计数据以供审查的经典技术。尽管可监控的系统计数器和统计数据数量繁多，令人眼花缭乱，但从防火墙性能角度来看，在性能下降期间，我们首先要关注两个方面：

- 网络错误计数器 – 防火墙是否突然在网络层开始累积错误，从而导致丢包？
- CPU 利用率 – 一个或多个防火墙 CPU 是否被占满至 100% 利用率，从而导致网络延迟剧烈飙升？

但当我们不确定性能下降究竟何时发生时，如何在性能下降期间查看这些情况？我们可以事后使用 sar -n EDEV 命令来检查网络错误激增，如下所示：

```
[Expert@FW:0]# sar -n EDEV
Linux 3.10.0-693.cp8x86_64 (FW) 12/16/19 _x86_64_ (72 CPU)
```

| 时间 | 接口 | rxerr/s | txerr/s | coll/s | rxdrop/s | txdrop/s | txcarr/s | rxfram/s | rxfifo/s |
|---|---|---|---|---|---|---|---|---|---|
| 00:00:01 | Mgmt | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| 00:00:01 | lo | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| 00:10:01 | eth1-07 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| 00:10:01 | eth1-06 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| 00:10:01 | eth1-05 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| 00:10:01 | eth1-04 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| 00:10:01 | eth1-03 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| 00:10:01 | eth1-02 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| 00:10:01 | eth1-01 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| 00:10:01 | eth2-04 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| 00:10:01 | eth1-04 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| 00:10:01 | eth2-03 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| 00:10:01 | eth2-02 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| 00:10:01 | eth2-01 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| 00:10:01 | eth3-04 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| 00:10:01 | eth3-03 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| 00:10:01 | eth3-02 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| 00:10:01 | eth3-01 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| 00:10:01 | eth4-04 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| 00:10:01 | eth4-03 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| 00:10:01 | eth4-02 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| 00:10:01 | eth4-01 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| 00:10:01 | Mgmt | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| 00:10:01 | lo | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| 00:20:01 | Mgmt | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| 00:20:01 | lo | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |

### 图 4-48：使用 sar -n EDEV 确定网络错误发生时间

如果 sar 命令针对这些计数器的 10 分钟粒度周期不够精确，你也可以运行 netstat -c -ni 5 命令，它将每 5 秒连续显示一次网络统计信息。不幸的是，在不创建更复杂的 shell 脚本的情况下，无法直接让 netstat 命令在每次写入输出时打印时间戳，因此你可能只能盯着这个输出，等待性能方面出现问题。

sar 还可以通过运行 sar -P ALL 显示每个核心的历史 CPU 利用率：

| 时间 | CPU | %user | %nice | %system | %iowait | %steal | %idle |
|---|---|---|---|---|---|---|---|
| 11:40:01 | all | 1.95 | 0.01 | 1.80 | 0.04 | 0.00 | 96.20 |
| 11:40:01 | 0 | 0.00 | 0.00 | 0.52 | 0.17 | 0.00 | 99.30 |
| 11:40:01 | 1 | 0.00 | 0.00 | 0.03 | 0.00 | 0.00 | 99.97 |
| 11:40:01 | 2 | 2.65 | 0.01 | 2.32 | 0.03 | 0.00 | 95.00 |
| 11:40:01 | 3 | 2.45 | 0.03 | 2.24 | 0.02 | 0.00 | 95.26 |
| 11:40:01 | 4 | 2.62 | 0.01 | 2.19 | 0.02 | 0.00 | 95.15 |
| 11:40:01 | 5 | 2.70 | 0.01 | 2.37 | 0.02 | 0.00 | 94.91 |
| 11:40:01 | 6 | 2.56 | 0.00 | 2.32 | 0.02 | 0.00 | 95.09 |
| 11:40:01 | 7 | 2.64 | 0.02 | 2.37 | 0.02 | 0.00 | 94.95 |
| 11:50:01 | all | 0.80 | 0.00 | 0.55 | 0.01 | 0.00 | 98.64 |
| 11:50:01 | 0 | 0.00 | 0.00 | 0.12 | 0.04 | 0.00 | 99.84 |
| 11:50:01 | 1 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 100.00 |

### 图 4-49：使用 sar -P 查看历史 CPU 利用率

虽然这些 sar 统计数据默认收集且非常有用，但它们无法提供 cpview 命令所能提供的那么细致的粒度。例如，在上面的 sar 输出中，硬件中断处理（hi）、软件中断处理（si）和系统处理（sy）都合并在 %system 计数器下。但是，如果我们需要分别查看这三个元素，或者看到 %user 值间歇性飙升并想知道是哪个进程导致的，该怎么办呢？

## 需要更细粒度？使用 top 批处理模式

我们可以使用 top 命令的批处理模式在固定间隔监控 CPU 使用率，并将其输出持续重定向到文件，但是，要在 top 批处理模式下查看各个核心的利用率，需要进行一些设置。首先运行 top 命令：

```
top - 13:26:41 up 1:19, 2 users, load average: 0.21, 0.23, 0.23
Tasks: 366 total, 1 running, 365 sleeping, 0 stopped, 0 zombie
%Cpu(s): 0.1 us, 0.3 sy, 0.0 ni, 99.6 id, 0.0 wa, 0.0 hi, 0.0 si, 0.0 st
KiB Mem : 12179708 total, 9949390 free, 1152676 used, 1092742 buff/cache
KiB Swap: 8388604 total, 8388594 free, 10 used. 10276736 avail Mem

  PID USER      PR  NI    VIRT    RES    SHR S  %CPU %MEM     TIME+ COMMAND
17383 admin     20   0 2147228 655816 202740 S   5.9  5.4  4:29.44 5 fwk0_dev+
32011 admin     20   0   3708   1532   1024 R   1.0  0.0  0:00.33 5 top
  1 admin     20   0   2584    680    576 S   0.0  0.0  0:01.50 1 init
  2 admin     20   0    0      0      0 S   0.0  0.0  0:00.03 1 kthreadd
  3 admin     20   0    0      0      0 S   0.0  0.0  0:00.01 0 ksoftirqd/0
  4 admin     20   0    0      0      0 S   0.0  0.0  0:00.00 0 kworker/+
  5 admin     20  -20    0      0      0 S   0.0  0.0  0:00.00 0 kworker/+
  7 admin     rt   0    0      0      0 S   0.0  0.0  0:00.03 0 migration+
  8 admin     20   0    0      0      0 S   0.0  0.0  0:00.00 0 rcu_bh
  9 admin     20   0    0      0      0 S   0.0  0.0  0:03.19 0 rcu_sched
 10 admin     20   0    0      0      0 S   0.0  0.0  0:00.00 0 rcuob/0
 11 admin     20   0    0      0      0 S   0.0  0.0  0:00.19 0 rcuob/0
 12 admin     20   0    0      0      0 S   0.0  0.0  0:00.02 0 watchdog+
```

### 图 4-50：使用 top 显示汇总 CPU 利用率

现在按数字“1”键以显示各个 CPU 的使用率，然后按大写“W”键将当前显示配置写入 .toprc 文件：

```
top - 14:20:58 up 31 min, 2 users, load average: 1.56, 1.21, 1.03
Tasks: 226 total, 3 running, 223 sleeping, 0 stopped, 0 zombie
Cpu0 : 0.0%us, 0.3%sy, 0.0%ni, 99.7%id, 0.0%wa, 0.0%hi, 0.0%si,
Cpu1 : 0.0%us, 0.0%sy, 0.0%ni,100.0%id, 0.0%wa, 0.0%hi, 0.0%si,
Cpu2 : 0.3%us, 0.3%sy, 0.0%ni, 99.3%id, 0.0%wa, 0.0%hi, 0.0%si,
Cpu3 : 0.0%us, 0.7%sy, 0.0%ni, 99.3%id, 0.0%wa, 0.0%hi, 0.0%si,
Cpu4 : 0.0%us, 0.0%sy, 0.0%ni,100.0%id, 0.0%wa, 0.0%hi, 0.0%si,
Cpu5 : 0.0%us, 0.3%sy, 0.0%ni, 99.7%id, 0.0%wa, 0.0%hi, 0.0%si,
Cpu6 : 0.3%us, 0.7%sy, 0.0%ni, 99.0%id, 0.0%wa, 0.0%hi, 0.0%si,
Cpu7 : 0.3%us, 0.0%sy, 0.0%ni, 99.7%id, 0.0%wa, 0.0%hi, 0.0%si,
Mem: 8031896k total, 5443604k used, 2588292k free, 75872k buffers
Swap: 8385920k total, 0k used, 8385920k free, 1652820k cache
Wrote configuration to '/home/admin/.toprc'
```

| 进程ID | 用户 | 优先级 | 优先级数值 | 虚拟内存 | 常驻内存 | 共享内存 | 状态 | CPU占用率 | 内存占用率 | CPU时间 | 命令 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 6559 | admin | 18 | 0 | 1295m | 911m | 12m | S | 1 | 11.6 | 4:49.42 | java |
| 5776 | admin | 15 | 0 | 37176 | 13m | 9064 | s | 0 | 0.2 | 0:00.91 | confd |
| 5780 | admin | 15 | 0 | 7992 | 4800 | 2808 | S | 0 | 0.1 | 0:01.11 | monitord |

### 图 4-51：使用 top 默认显示各个 CPU 利用率

退出 top 并重新启动它。请注意，现在所有各个 CPU 核心的利用率统计信息都会默认显示，这将延续到我们的批处理模式监控中。现在假设你知道未来一小时（3600 秒）内可能会发生一段间歇性性能问题，并且你希望在此期间密切监控 CPU 利用率最高的进程。命令如下：top -b -d 5 -n 720 > outputfile。该命令将每 5 秒保存一次所有 CPU 统计信息的副本，共 720 次（总计 3600 秒），然后终止。非常重要的一点是，始终使用 -n 选项来指定迭代次数！否则，top 命令将一直运行，直到你使用 CTRL-C 停止它、防火墙重新启动、或防火墙磁盘空间耗尽，以先发生者为准。





## Basic Gaia 3.10 优化：关键点

- 如果启用了用户空间防火墙（USFW），大多数防火墙 CPU 周期将在进程/用户空间中消耗，如 top 等工具所示，而不是在内核/系统空间中。

- 启用某些防火墙 blade 可能会对防火墙性能产生巨大影响。

- 可以使用 top 命令来分析防火墙在进程空间和系统/内核空间中的 CPU 使用情况。

- 可以使用 free 命令来评估防火墙是否有足够的 RAM 可用，或者是否不得不使用严重影响性能的虚拟内存。

- 如果防火墙磁盘空间不足，请清理旧文件；使用 SSD 不会改善防火墙流量检查性能。

- 所有 Gaia 防火墙都应将容量优化设置为“自动”，以避免连接表条目耗尽。

- 可用内存不足会对 Gaia 操作系统以及 Check Point 防火墙代码产生不利影响。

- cpview 和 sar 是出色的工具，可以提供实时和历史防火墙性能统计信息。

- 在批处理模式下使用 top 命令可以对防火墙性能进行高度详细的实时监控。

# 第 5 章
# CLUSTERXL HA 性能调优

> 成功并非终点，失败也并非致命：重要的是继续前进的勇气。
- 温斯顿·丘吉尔

## 背景

在当今日益云化的世界中，防火墙故障会导致不可接受的中断，并可能产生深远影响。ClusterXL 允许在集群中部署多个防火墙，从而确保如果某个防火墙因任何原因故障，另一个防火墙可以立即接替其位置并继续传递流量。

对于那些按照引言中推荐的顺序逐章阅读的读者来说，您可能会发现我们这么早就深入 ClusterXL 有点奇怪。但是，如果您使用的是集群防火墙，而底层集群设置未正确完成，则可能会引入各种难以诊断的性能和稳定性问题，除非您确切知道在哪里查找。本章的目标是确保 ClusterXL 设置正确，并且集群处于稳定状态。您可以按照接下来几章的内容调优 CoreXL 和 SecureXL，直到筋疲力尽，但如果底层集群运行不正常，您的调优工作可能不会产生任何有意义的效果。如本书引言中所述，这种情况非常令人沮丧。

在防火墙实现中使用高可用性（HA）会引入确保最佳性能所需的一整套新挑战。监控和维护集群状态、加密集群控制协议（CCP）流量以及在集群成员之间同步状态表以确保无缝故障转移，都会引入额外的开销。此外，繁忙集群上的负载下集群（CUL）机制如果您不了解，可能会对故障转移时序行为产生一些令人惊讶的影响。然而，在深入优化细节之前，让我们先确定本章是否完全适用于您的环境，然后处理房间里的那头大象：HA 与负载共享。

## 做出决定：本章关注重点（或不关注）

要检查防火墙是否是集群成员，只需运行命令 cphaprob state。如果您看到集群状态的状态报告，则说明防火墙正在使用集群，本章值得您花时间阅读。如果您看到诸如“HA 模块未启动”之类的错误消息，则说明防火墙未使用集群，如果需要，可以跳到下一章。

## 防火墙集群：高可用性与负载共享

当今部署的绝大多数 Check Point 防火墙集群都使用 ClusterXL 高可用性，这是一种主备模式。单个活动防火墙处理 100% 的流量负载，而备用成员（或成员）处理 0% 的负载，仅从活动成员获取状态表同步更新。提高整体防火墙性能的常见建议是采用主动/主动模式，Check Point 称其为“负载共享”，如下所示：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_147_0.png)

## 图 5-51：防火墙集群负载共享选项

但出人意料的是，ClusterXL 负载共享的两种模式的官方支持实际上在最初的 R80.20 和 R80.30 版本中被撤销了！截至发稿时，ClusterXL 负载共享支持刚刚通过 Jumbo HFA（分别为 117+ 和 76+）重新引入 R80.20 和 R80.30 版本，但仍不支持 VPN。有关 ClusterXL 负载共享官方状态的最新信息，请参见：sk162637：R80.20 及更高版本中的 ClusterXL 负载共享模式。

迁移到负载共享模型能提高整体防火墙性能吗？能。额外的复杂性和故障排查的模糊性值得吗？在现实世界中，绝大多数网站的答案是坚决的否定。“但等等，两个头比一个好吗？”您可能会问。您的经理也可能问：“我们非常昂贵的备用防火墙为什么就坐在那里什么都不做？”

为了回答这些问题，让我们来看看 ClusterXL 负载共享的两种受支持模式：

- 1. 负载共享组播 – 这种主动/主动集群模式利用组播 MAC 地址高效地将流量分发到防火墙集群的所有成员。虽然它是最高效的负载共享方法，绝对可以提升整体集群性能和吞吐量，但它依赖于组播 MAC 地址，而集群直接相邻的交换机和路由器几乎从未正确处理过这些地址。为了使这种负载共享技术正常工作，可能需要在所有与防火墙集群相邻的交换机和路由器上对 IP 和 MAC 地址进行大量硬编码。这会通过要求对周围网络进行重大更改（这些更改对其他防火墙管理员或第三方可能并不明显）来大幅增加配置复杂性。这些硬编码更改几乎肯定会在最恼人、最不方便的时刻给您带来麻烦。此外，在使用这种 ClusterXL 负载共享模式时，通常必须启用“粘性决策功能”（SDF），某些功能（例如移动访问 blade）才能正常工作。启用 SDF 将几乎消除防火墙上的所有 SecureXL 加速，导致各个集群成员性能下降。

- 2. 负载共享单播 – 这种主动/主动技术避免了使用组播 MAC 地址所强加的硬编码配置混乱，但集群成员之间的流量分发方法效率要低得多！当存在 3 个或更多集群成员时，单播流量分发方法甚至可能使网络交换机必须承载的流量翻倍！在负载共享单播设置中，集群成员之一会被选举为“枢纽”，并且始终最初接收所有发往所有集群接口的流量。在默认情况下，2 成员负载共享单播集群中，枢纽会将 70% 的入站流量重定向到另一个集群成员进行处理，然后仅自行处理 30% 的网络负载。在 3 成员负载共享单播集群中，枢纽检查 20% 的网络负载，并将其余时间用于将剩余 80% 的流量以 40/40 的比例重定向到另外两个集群成员。在此场景中，被选举为枢纽的防火墙 80% 的时间不过是名副其实的负载均衡器，而且交换机端口利用率还大幅增加。

虽然 ClusterXL 负载共享集群中成员的理论最大数量为八个，但实际最大数量实际上是四个。在向负载共享集群添加最多四个成员的过程中，性能大约呈线性增长。但是，一旦存在超过四个成员，状态同步开销就会开始带来更高的代价，随着每个额外成员被添加到



集群。有关此主题的最新信息，请参见：sk81300: Check Point 集群支持的最大成员数量是多少？

根据前几段的整体语气，你可能已经隐约怀疑我本人并不喜欢负载共享。你猜对了。这并非专门针对 Check Point 对负载共享的实现；我也不喜欢所有其他防火墙厂商产品上的主动/主动实现。总的来说，在我看来，负载共享带来的复杂性通常不值得。

从设计角度来看，如果你仍打算推进负载共享配置，则至少需要 3 台防火墙。如果仅使用两台防火墙进行负载共享，其中一台发生故障，剩余的防火墙很可能无法单独处理 100% 的负载，并会以相当明显的方式崩溃。因此，你需要一台更大的防火墙来应对这种可能的意外情况。但如果你已经有了一台更大的防火墙，为什么不直接采用主动/备用高可用性，从一开始就省去负载共享的麻烦呢？负载共享绝不应仅为了让性能不足的防火墙勉强运行而采用。

## VRRP 怎么样？

虽然本章主要介绍 ClusterXL（这是新 Check Point 部署中最常用的集群技术），但还有一种可选方案：虚拟路由冗余协议（VRRP）。这种流行的集群协议最初在基于 IPSO 的 IP 系列设备（以前称为 Nokia 设备）上提供，VRRP 也受 Gaia 操作系统支持。

与 ClusterXL 相比，VRRP 有几个缺点（尽管 VRRP 仍有其忠实拥护者）：

- 集群 IP 地址（VRRP 将其称为“备份地址”）必须在 SmartConsole 和 Gaia Web 界面中分别设置，并手动保持同步。
- 由于 VRRP 实现中的配置错误，集群脑裂（两个高可用成员同时错误地处于活动/主状态）和路由“黑洞”发生的可能性要大得多。
- 从 SmartConsole 和 SmartView Monitor 等 Check Point GUI 工具监控 VRRP 集群状态的功能有限；VRRP 状态监控必须从防火墙 CLI 或 Gaia Web 界面进行。

ClusterXL 和 VRRP 在主动/备用功能方面大多提供相同的功能，但 ClusterXL 在日常操作中管理起来要容易得多，从配置角度来看也远不容易出错。不过，VRRP 确实有两个 ClusterXL 不具备的额外功能，即：

- VRRP 可以在同一物理接口或逻辑子接口上提供多个集群 IP 地址（有时称为辅助地址），而 ClusterXL 只能提供一个。不过，这是一个相对罕见的需求，因为它通常意味着同一 VLAN/网络段上使用了多个 IP 子网，这通常表明网络设计不佳。
- VRRP 可以允许外部实体（如负载均衡设备或动态路由协议，例如 OSPF、BGP）在集群成员之间平衡流量负载；ClusterXL 只能在负载共享模式下使用其自身的负载共享算法。

如果你的环境中不适用这两种 VRRP 用例，则强烈建议使用 ClusterXL。本章余下部分将重点介绍 ClusterXL，因为在大多数防火墙部署中，ClusterXL 的使用比 VRRP 更为普遍。

## 以正确方式执行管理故障转移

有时，希望引发不涉及拔掉网线或造成其他物理故障的管理故障转移。执行此操作有两种方式，即正确方式和错误方式：

- 1. 正确方式：在当前活动成员上，从网关 CLI 输入

```
clusterXL_admin down
```

```
[Expert@fw:0]# cphaprob state
Cluster Mode: High Availability (Active Up) with :
Number Unique Address Assigned Load State
1 (Local) 192.168.10.2 100% Active
2 192.168.10.3 0% Standby
Local member is in current state since Fri Oct 20 01
```

```
[Expert@fw:0]# clusterXL_admin down
Setting member to administratively down state ...
Member current state is Down
[Expert@fw:0]#
```

图 5-52：使用 clusterXL_admin 发起故障转移

这将安装一个名为“admin_down”的新关键设备（pnote），处于失败状态，这将导致立即故障转移到没有此类故障的备用成员。命令 clusterXL_admin up 将恢复正常操作，并可能根据防火墙的 ClusterXL 恢复设置导致故障转移回该成员。

- 2. 错误方式：从旧版 SmartView Monitor GUI 中，右键单击防火墙并选择“集群成员...停止成员”。选择“集群成员...启动成员”以恢复集群成员的正常操作：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_152_0.png)

图 5-53：使用 SmartView Monitor GUI 发起故障转移

在我看来，为什么使用 clusterXL_admin 命令引发管理故障转移被认为是“正确”方式？两种方法都会按预期导致故障转移，但如果你碰巧从 SmartView Monitor 意外停止所有集群成员，将会导致中断。如果你在所有集群成员上意外运行 clusterXL_admin down，它们都会出现“相同”的故障（admin_down），不会发生故障转移，流量将继续通过集群事件流动。

默认情况下，运行 clusterXL_admin down 命令时，其效果不会在重启后保留；一旦成员重新启动，失败的“admin_down”设备将不再存在，集群成员将恢复正常操作。在某些情况下（例如防火墙升级期间），希望此“admin_down”设备在集群成员重启后仍然保留。这可以通过鲜为人知的 -p 选项来实现，如下所示：clusterXL_admin down -p。现在，集群成员在重启后不会尝试变为活动状态（除非它是检测到的集群中唯一正常工作的成员），直到发出命令 clusterXL_admin up -p。在这种情况下，发出“up”命令时不要忘记 -p 选项，否则“admin_down”设备在重启后会回来找你麻烦！

虽然本节内容可能与防火墙性能调优没有直接关系，但不当使用 SmartView Monitor 引发 ClusterXL 故障转移可能会导致最糟糕的性能场景：中断。

## 探索：集群健康状况、状态和接口状态

在继续之前，确保集群配置正确并稳定运行至关重要。

问题：从 ClusterXL 角度看，集群成员是否健康且正常运行？答案：从集群的所有成员运行 cphaprob state。所有防火墙报告的正确状态应为“active”或“standby”，如下所示：

```
[Expert@GW1:0]# cphaprob state
Cluster Mode: High Availability (Active Up) with IGMP Membership
ID      Unique Address      Assigned Load   State     Name
1 (local) 192.168.10.2      100%            ACTIVE    A-GW-01
2       192.168.10.3        0%              STANDBY   A-GW-02
Active PNOTEs: None
Last member state change event:
  Event Code:           CLUS-114704
  State change:         STANDBY -> ACTIVE
  Reason for state change: No other ACTIVE members have been found
  Event time:           Wed Dec 18 11:10:54 2019
Last cluster failover event:
  Transition to new ACTIVE: Member 2 -> Member 1
  Reason:               ADMIN_DOWN PNOTE
  Event time:           Wed Dec 18 11:10:54 2019
Cluster failover count:
  Failover counter:     2
  Time of counter reset: Tue Dec 17 11:10:09 2019 (reboot)
```

图 5-54：使用 cphaprob state 检查集群状态

如果看到报告的其他状态，例如“ready”或“down”，则集群未正确设置或存在应在继续之前纠正的问题。请注意，此输出还包含大量其他信息，包括任何活动故障或故障（pnotes）、集群上次故障转移的时间和原因，以及启动以来的故障转移总数。查看这些信息应该能让你相当清楚地了解集群是否稳定且运行正常。

虽然进一步讨论“down”和“ready”状态以及如何纠正它们超出了本书的范围，但以下 SK 应该有所帮助：sk42096: 集群成员卡在“Ready”状态和 sk66527: ClusterXL 的推荐配置。





Question: 所有集群成员的所有网络接口是否都报告一致的“UP”状态？

Answer: 从集群的所有成员运行 cphaprob -a if，如果任何集群接口配置为 bond，还需运行 cphaprob show_bond：

```
[Expert@GW1:0]# cphaprob -a if

CCP mode: Manual (Unicast)
Required interfaces: 5
Required secured interfaces: 1

Interface Name:         Status:

eth0                    UP
eth1                    UP
eth2   (S)              UP
eth3                    UP
eth4                    UP

S - sync, LM - link monitor, HA/LS - bond type

Virtual cluster interfaces: 4

eth0                    192.168.11.1
eth1                    10.1.1.1
eth3                    203.0.113.1
eth4                    192.168.12.1
```

图 5-55: 使用 cphaprob -a if 检查集群接口状态

希望两个成员上的所有常规接口和 bonded 接口都显示“UP”状态。如果不是，您可能需要查明原因；可能是显示的接口已拔掉或不再使用。如果是这种情况，强烈建议从 SmartConsole 中的网关集群对象拓扑中移除它，但前提是您已验证该接口不再需要！如果一个或多个接口似乎不断上下抖动，这可能与 CCP 传输模式有关，本章后面将对此进行介绍。

有关集群接口故障排除的更多程序，请参见：sk114804: ClusterXL 成员上关键设备“接口活动检查”报告其状态为“problem” 和 sk117747: “cphaprob -a if” 命令输出显示其中一个集群接口为“Disconnected” 和 sk129672: ClusterXL Bond 接口处于“down”状态，而 CCP 正常工作。

Question: 集群是否稳定且不断续发生故障切换？
Answer: 在所有集群成员上运行以下命令：cphaprob show_failover 和 clish 命令 show routed cluster-state-detailed。这些命令将显示集群故障的简要历史及其发生原因。希望您没有看到不断的故障切换；本章后面将介绍可能导致集群状态抖动的常见情况。有关解读这些命令输出的更多信息，请参见：sk137472: 如何查看 ClusterXL 成员的故障切换历史。

## 魔术 MAC/全局集群 ID

然而，在配置错误的集群中，您可能会遇到一种值得在此提及的情况，因为它非常令人困惑。在所有集群成员上运行 cphaprob state 命令时，两个集群成员都报告它们是唯一存在的集群成员（即集群成员完全无法“看到”彼此），并且两者还都报告自己处于“active”状态！在设置新的 ClusterXL 集群时，怎么会发生这种“脑裂”情况呢？

这个问题与所谓的“魔术 MAC 地址”（是的，那是它的原始名称！）相关，但现在称为“集群全局 ID”。可以使用 cphaconf cluster_id get 命令在每个集群成员上检查全局集群 ID 值。通过一个称为“自动 MAC 魔法”的过程，所有集群成员的全局集群 ID 值会自动计算匹配。

这个相对较新的功能旨在防止与同一网络上其他现有防火墙集群发生冲突。可以使用 `cphaprob mmagic` 命令验证此新功能的状态（包括自动计算的全局集群 ID 值），该命令应报告“stable”状态。也可以在防火墙的 `cpview` 工具的“Advanced...ClusterXL”下检查状态。另一种有时会导致两个成员不适当地都变为 active 的情况是：一个成员启用了 Secure XL，而另一个成员禁用了，请参见：sk121753: 两个 ClusterXL 高可用性成员均为 Active。

## CCP：组播 vs. 广播 vs. 单播 & 接口抖动

接下来，我们将确定所有集群成员在 UDP 端口 8116 上使用的集群控制协议（CCP）的传输模式，因为这可能是集群抖动的常见来源，并可能影响性能。CCP 传输模式的总体默认设置为“Automatic”，这意味着 ClusterXL 将尝试在每个接口的基础上自动设置最有效的 CCP 传输模式。

Question: CCP 在两个集群成员上使用什么传输模式？ Answer: 在所有集群成员上运行命令 `cphaprob -a if`。在“CCP Mode”旁边，以下术语之一将指示集群成员的当前 CCP 传输模式：

- multicast – 大多数情况下的默认模式；CCP 流量仅由本地交换机转发到连接了其他 ClusterXL 成员的其他交换机端口。并非所有交换机都能正确转发此模式下传输的 CCP 流量，这可能导致接口抖动。
- broadcast – CCP 更新发送到广播 MAC 地址，并由交换机泛洪到同一 VLAN 的所有端口，略微降低整体网络性能。
- unicast – R80.20 引入的一种新模式，仅可由 2 成员集群使用，以避免组播和广播模式的各种陷阱。

Question: 我之前运行 cphaprob state 和 cphaprob -a if 命令时，看到关于集群中接口不断上下抖动的持续消息，伴随着虚假的故障切换和性能下降。哪里出了问题？

Answer: 首先，使用 ifconfig 命令检查报告抖动的接口的载波值是否非零，首先要确保网卡硬件本身不是因为网线松动或其他物理问题而改变链路状态。

如果发现接口稳定且未丢失链路完整性，那么防火墙在该接口上连接的交换机可能无法可靠地转发集群成员的集群控制协议（CCP）流量，因为其具有组播特性。结果，防火墙偶尔会失去彼此的联系，并将它们之间的接口声明为“down”，尽管物理接口本身是 up 的，并且两个集群成员之间在“down”接口上的一般网络连接实际上是正常的。

如果您的 ClusterXL HA 集群中只有 2 个节点（这非常典型），那么从 R80.20+ 全新加载开始，所有接口的默认 CCP 传输模式为 unicast，这是最有效的 CCP 形式，根本不应该导致接口抖动。但是，如果您的防火墙是从 R80.10 或更早版本升级而来，而早期版本的默认传输模式为组播，那么升级到 R80.20+ 完成后，CCP 传输模式将保持为组播。

如果您之前确定 CCP 传输模式为组播，并且确定您的 ClusterXL HA 集群中只有两个成员，建议使用命令 **cphaconf set_ccp unicast** 在所有集群成员接口上强制设置 CCP 模式为单播。该命令在生产环境中运行是安全的，立即生效，并且在重启后保持不变。

如果集群中有超过 2 个成员，或出于其他原因必须使用组播模式，则交换机可能需要配置 IGMP Snooping 以可靠地处理组播 CCP 流量。此外，某些设备（例如 Cisco Nexus 7000）会任意丢弃使用组播 MAC 地址但不同时也使用“传统”D 类组播 IP 地址（224.0.0.0-239.255.255.255）的组播流量，这是 ClusterXL 的默认行为。这将导致接口抖动和不断的集群故障切换。请参见以下 SK 以更改此行为：sk115142: 当 CCP 以组播模式工作时，交换机丢弃 Check Point CCP 数据包。

作为最后的手段，可以在两个集群成员上执行命令 `cphaconf set_ccp broadcast`，以永久将所有集群接口的 CCP 传输模式从组播更改为广播。请注意，将 CCP 设置为广播是效率最低的 CCP 模式，并将大幅增加所有集群防火墙接口上的交换机泛洪广播网络流量，除非万不得已，否则应避免。有关更多信息，请参见 sk20576: 如何在 ClusterXL 中将 ClusterXL 控制协议（CCP）设置为广播/组播模式。

此外，如果您在同一 VLAN 上有大量独立的 Check Point 集群，并且已将它们的 CCP 传输模式全部强制设置为广播，那么当它们试图不当地检查彼此的 CCP 数据包流时，可能会导致所有集群的 CPU 负载持续升高。有关更多详细信息和解决方法，请参见此 SK：sk132672: 由于检查 CCP 数据包导致 ClusterXL 上的高 CPU。

除了使用 `cphaprob state` 之外，您还可以查看更多历史记录，这些信息记录为 SmartConsole 的 Logs & Monitor 选项卡上可见的流量日志中的“Control”事件。使用日志过滤器“type:Control”来隔离与故障切换相关的日志消息以供查看。如果您仍然无法弄清楚集群为何随机故障切换，或无法理解您看到的与 ClusterXL 相关的错误消息，这些资源应该会有所帮助：sk56202: 如何排查 ClusterXL 中的故障切换 和 sk62570: 如何排查 ClusterXL 中的故障切换 - 高级指南 和 sk125152: ClusterXL 错误消息。

## 同步网络健康检查

一旦建立了集群的基本健康状况和稳定性，我们将继续进行状态同步网络，这可能是导致众多集群性能问题的原因。

**Question:** 我的防火墙集群很稳定，但 CPU 消耗巨大，整体性能迟缓。我的状态同步网络健康吗？
**Answer:** 防火墙的集群状态同步代码假设集群防火墙之间的同步网络是快速且相对无错误的。同步



网络丢包率超过 2-3%，或延迟大于 100ms（即使只是暂时的），都可能导致集群性能和稳定性问题。运行命令 cphaprob syncstat 并检查包含 "lost" 和 "retransmission" 字样的计数器：

```
[Expert@GW1:0]# cphaprob syncstat
Delta Sync Statistics
Sync status: OK

Drops:
Lost updates.................................... 0
Lost bulk update events......................... 0
Oversized updates not sent...................... 0

Sync at risk:
Sent reject notifications....................... 0
Received reject notifications................... 0

Sent messages:
Total generated sync messages................... 82533
Sent retransmission requests.................... 0
Sent retransmission updates..................... 0
Peak fragments per update....................... 1

Received messages:
Total received updates.......................... 117144
Received retransmission requests................ 0
```

图 5-56：集群同步网络统计

查看每组统计信息中的数据包总数与丢失或重传的数据包数量。如果大于 1%，您可能需要采用选择性同步（将在下一节中讨论）或添加另一个绑定物理接口来帮助承载繁重的状态同步流量。如果此区域出现问题，您还可能会在 /var/log/messages 文件中看到此 SK 中提到的类似 syslog 消息：sk23695："FW-1: State synchronization is in risk. Please examine your synchronization network to avoid further problems"。

如果您选择添加第二个同步网络，请通过 Gaia Web 界面（或 clish）将原始物理接口与另一个物理接口绑定，并在集群对象拓扑设置中将新的绑定聚合接口声明为 "1st Sync"。切勿简单添加一个新的非绑定接口并在集群拓扑中将其声明为 "2nd Sync"，因为此设置会严重降低集群性能。同时检查物理同步接口的 netstat -ni 统计信息，确保 RX-ERR 和 RX-OVR 的值为零。

R80.20 中添加的另一个有趣选项是能够延迟新连接的同步固定时间段，默认值为 3 秒：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_161_0.png)

图 5-57：延迟同步设置

短暂的快速连接众所周知会导致过多的同步网络流量，此新功能有助于减轻那些启动和结束时间少于 3 秒的连接的影响。如果您的同步网络过载并导致集群性能问题，请考虑增加此值（最大值为 3600），但请注意权衡利弊。

假设您将此值增加到 15 秒，现在看到成员之间的同步流量大幅减少。虽然您可能降低了同步流量水平，但权衡是，过去 15 秒内建立的任何连接在发生故障转移时都无法存活。如果您已将此值从默认值 3 秒增加，并且在短于您设置的值的时间段内开始发生快速集群切换，则此情况的结果可能看起来像中断！因此，我强烈建议在考虑增加此值以应对过载的同步网络之前，先为同步网络实施选择性同步和/或绑定接口。

在对同步网络性能进行改进修改后，请注意，可以通过运行 `cphaprob -reset syncstat` 命令在无需重启的情况下重置同步统计信息。有关解释同步统计信息的更多信息，请参阅：sk34475: ClusterXL Sync Statistics - 'cphaprob syncstat' 命令的输出。

## 服务的选择性同步

默认情况下，防火墙集群的成员会同步它们之间所有连接的状态。如果同步流量量大到防火墙 CPU 无法跟上，处理时间将浪费在重传和处理丢失的状态更新上。在大多数网络中，有三种协议特别构成了状态同步网络流量的至少 50%：HTTP、HTTPS 和 DNS。要确定您的网络是否存在此情况，请在 SmartView Monitor（或 `cpview`）中在防火墙最繁忙的时期实时执行“Top Services”报告。这三种协议是否占据了非常大量的新连接？可以禁用集群成员之间这些协议的同步，这将大幅减少同步流量并几乎肯定使同步网络重新变得健康，但有一个主要后果：如果发生故障转移，接管的防火墙将不知道任何活动的 HTTP、HTTPS 或 DNS 连接，因此会将其视为“out of state”并随后丢弃。

在大多数情况下这不是问题，因为如果 HTTP/HTTPS 连接或下载停滞，当用户点击刷新按钮时，新防火墙已完全运行，网页渲染或文件下载将从中断处继续。DNS 使用用户数据报协议 (UDP) 作为其传输。UDP 无论如何都不提供可靠性，因此 DNS 只会重新发送看起来丢失的查询。到那时，另一个防火墙已接管，重新传输的 DNS 查找将成功。

然而，我们可以以非常有用的方式进一步推进选择性同步。假设我们的网络中有两种 HTTP 流量：

- **摸鱼用户**：由内部摸鱼用户群体发起的指向互联网的出站 HTTP 连接，这些用户只是在 Facebook 上混日子，并未为公司创造任何收益
- **创收型**：由付费客户从互联网发起的指向我们 Web 服务器的入站 HTTP 连接，这些客户希望在日历季度最后一天向我们付款，并确保我们的高管获得奖金

不用说，出于职业安全考虑，我们可能希望在故障转移时保留后者 HTTP 连接（在客户花钱过程中让他们做额外操作（如点击刷新）从来都不是好主意），但在故障转移场景中，我们并不特别关心出站的“slacker” HTTP 连接。幸运的是，我们可以按单个服务指定同步。因此，在我们的示例中，我们创建两个名为“http_customer”和“http_slackers”的新服务对象，并在“常规”屏幕上将两者都设置为目标端口 80。虽然两项服务都设置为匹配端口 80，但在 http_customer 服务的“高级”屏幕上，我们确保“Synchronize connection on cluster”保持选中状态，而在 http_slackers 服务上，该同一选项未选中，如下所示：

### http_customer
输入对象注释

常规 | 高级

源端口：
[ ] 为 TCP 资源启用。
[ ] 匹配为 '任何'。
[ ] 策略应用后保持连接打开

虚拟会话超时
会话超时后（秒）：
(o) 默认 3600
( ) 特定 3600

积极老化
[x] 启用积极老化。
积极老化超时后（秒）：
(o) 默认 600
( ) 特定 600

集群和同步
[x] 在集群上同步连接。
开始同步 ... 秒

### http_slackers
输入对象注释

常规 | 高级

源端口：
[ ] 为 TCP 资源启用。
[ ] 匹配为 '任何'。
[ ] 策略应用后保持连接打开

虚拟会话超时
会话超时后（秒）：
(o) 默认 3600
( ) 特定 3600

积极老化
[x] 启用积极老化。
积极老化超时后（秒）：
(o) 默认 600
( ) 特定 600

集群和同步
[ ] 在集群上同步连接。
开始同步 ... 秒

图 5-58：选择性同步服务设置

还要确保如图所示，两项服务上的“Match for 'Any'”复选框均已取消选中。在我们的规则基础中，我们创建两条独立规则，利用这些新定义的服务：

| 序号 | 源 | 目标 | 服务和应用程序 | 动作 | 跟踪 |
|---|---|---|---|---|---|
| 1 | * 任何 | Ecommerce | http_customer | Accept | Log |
| 2 | internal_net | * 任何 | http_slackers | Accept | Log |

图 5-59：选择性同步策略规则





现在，关键客户端 HTTP 连接在发生故障转移时将保持存活，而非关键连接（“slackers”）则不会，同时显著降低同步网络负载并提高防火墙整体性能。

## 排查“缓慢”故障转移

希望到本章这里，您已验证集群设置及其关联接口稳定，并确保状态同步网络未过载。接下来我们讨论一个常见问题：集群运行良好……直到发生故障转移。理应流量几乎无感地切换到备用成员。但在您的环境中似乎并非如此；故障转移事件绝对会被察觉，因为流量在发生时似乎会中断一段时间。最终，流量似乎会在新的活动成员上稳定下来，一切又恢复常态。我将这种情况称为“缓慢”故障转移。

## 设置预期：ClusterXL 死计时器

ClusterXL 的默认“死”计时器约为 3 秒。如果活动成员遭遇灾难性故障（例如电源线被拔出或 Gaia 系统崩溃/宕机），备用成员必须等待死计时器间隔，才能断定活动成员已失败并接管。在等待期间，集群不会传递任何流量，活动连接似乎会“挂起”约 3 秒，然后恢复正常。这是“灾难性”故障转移的预期行为。死计时器可以增加，在某些环境中可能有必要，如 sk93454：增加 ClusterXL 死超时中所述，但这应仅在 Check Point TAC 的指导下进行。

但是，对于使用 clusterXL_admin down 进行的管理故障转移或其他部分故障（例如单个网络接口被拔出，或运行 fw unloadlocal 等影响服务的命令），故障转移到备用成员应几乎立即发生且丢包极少。如果未按预期发生，则表明存在应予以纠正的问题。

## “集群负载”机制

如果活动集群成员的 CPU 利用率达到 80% 或更高，默认情况下在 R80.10 网关及更高版本中会触发集群负载 (CUL) 机制，该机制将 ClusterXL 死计时器从 3 秒增加到 12 秒。CUL 的目的是避免因活动集群成员 CPU 负载高但暂时而导致不必要的故障转移。

毋庸置疑，如果 CUL 处于活动状态且活动成员发生灾难性故障，备用成员在接管前需要等待四倍的时间，在此期间所有试图穿过集群的流量都会停滞。要确定 CUL 机制是否当前（或以前）在集群上处于活动状态，请运行 `grep cul_load_freeze /var/log/messages*`，因为 CUL 会将其运行的所有信息记录到网关的 syslog 中。确保集群成员已按本书所述进行适当调优和优化，有助于将活动集群成员的 CPU 利用率保持在 80% 以下，并避免触发 CUL。有关 CUL 机制的更多信息，请参阅：sk92723：集群振荡预防。

## STP 和 Portfast

**问题：** 每当发生故障转移时，所有试图穿过防火墙集群的网络流量都会停止约 15 秒，然后恢复。当在短时间内发生多次故障转移时，这会严重破坏我们的网络性能。发生了什么？

**答案：** 在某些情况下，防火墙集群相邻交换机上的生成树协议 (STP) 算法在发生故障转移时可能会错误地感知到桥接环路。如第 2 章中首先提到的，默认情况下，交换机上的 STP 算法会阻止对问题端口的所有转发约 10-15 秒，以尝试打破感知到的桥接环路。在某些 Cisco 交换机上，在此期间，交换机端口的 LED 灯会呈现琥珀色，而不是通常的绿色。如果在集群对象属性中设置了“使用虚拟 MAC”选项（默认情况下处于禁用状态），则此情况更有可能发生。在连接到防火墙集群的所有交换机端口上设置“portfast”模式有助于避免此情况并确保及时故障转移。STP 和 portfast 在第 2 章中已详细介绍。

## 动态路由与“等待集群”

如果防火墙集群成员本身正在参与 OSPF 或 BGP 等动态路由协议（而不仅仅是使用静态路由——我们在第 3 章中已检查过这一点），缓慢故障转移可能表明网络中存在路由表收敛问题。特别是，应在两个集群成员上启用 Gaia 选项“等待集群”，以确保防火墙集群成员上的任何动态路由协议在集群状态稳定后再开始运行。“等待集群”设置从 R77.30 开始默认启用，但如果您的防火墙是从早期版本升级而来，则可能未启用。有关“等待集群”设置的更多信息，请参阅：sk92322：Gaia 集群中 OSPF、BGP、RIP 和 PIM 的邻居关系在重启后使用物理 IP 地址形成。

## 集群成员恢复模式设置

为帮助最大限度减少故障转移次数（尤其是在经历“缓慢”故障转移时，无论实际根本原因如何），作为最佳实践，强烈建议将“集群成员恢复后”设置设置为“保持当前活动集群成员”，如下所示：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_168_0.png)

## 图 5-60：集群成员恢复设置

此设置可确保，如果高优先级集群成员持续发生故障（例如由于硬件不稳定或电源问题），集群不会不断来回切换。如果设置了“切换到高优先级集群成员”，ClusterXL 将始终尝试确保高优先级成员（在“集群成员”屏幕上配置）处于活动状态。此概念类似于 VRRP 集群中的“抢占”选项。不幸的是，在这种情况下，高优先级成员将始终主动争抢并尝试始终保持活动状态，但由于它持续出现问题，集群会不断来回切换。使用推荐的“保持当前活动集群成员”设置，最稳定的成员将变为活动状态，而不稳定的成员会反复宕机，但这从备用状态进行，无害。

## CCP 加密

从 R80.30 版本（Gaia 内核版本 3.10）开始，所有 CCP 流量都会自动加密，以防止被篡改。您可以使用专家模式命令 `cphaprob ccp_encrypt` 确认 CCP 加密的配置状态。只要您的防火墙处理器架构中包含 AES 新指令 (AES-NI — 第 9 章中有介绍)，此 CCP 加密带来的额外负载预计可忽略不计，我的实验室测试似乎也证实了这一点。我建议保持 CCP 加密处于启用状态，因为它提供的安全性优势。

不过，假设您刚刚将集群升级到 R80.30 或更高版本（Gaia 内核 3.10），并注意到 CPU 利用率增加，但无法确定原因。如果您怀疑是新的 CCP 加密功能导致了无法解释的 CPU 负载（请记住，在不支持 AES-NI 的防火墙硬件上更有可能发生这种情况 — 参见第 9 章），请尝试以下步骤进行确认：

- 1. 获取防火墙 CPU 使用率基线
- 2. 在专家模式下，在所有集群成员上执行命令 `cphaconf ccp_encrypt off`
- 3. 检查防火墙 CPU 使用率，如果显著下降，请考虑保持 CCP 加密处于禁用状态，但要注意安全影响
- 4. 在专家模式下，在所有集群成员上执行命令 `cphaconf ccp_encrypt on`

## 问答：ClusterXL 杂项主题

**问题：** 我们的 HA 防火墙集群使用 802.1q 中继接口，同一物理接口上混搭了标记和非标记流量，网络性能很差。为什么？

**答案：** 不要这样做，因为不受支持。如果您有一个处理 VLAN 标记流量的接口，则入站到该接口的所有流量都应带有标记。接口上不应有任何非标记（有时称为原生）流量到达。参见


## sk101428: 使用原生/未标记 VLAN 时，单播负载共享 ClusterXL 性能不佳

Question: 我们遭遇了上游网络故障，该故障未发生在与防火墙直接相邻的网络/VLAN 上。由于 ClusterXL 无法检测到这种间接上游网络故障，因此未发生向备用成员（其拥有更上游的可用网络路径）的故障转移。我们是否可以配置 ClusterXL 来监控某些上游 IP 地址，并在无法再访问这些地址时触发故障转移？
Answer: 是的！请参阅 sk35780：如何在 Gaia / SecurePlatform OS 上配置 $FWDIR/bin/clusterXL_monitor_ips 脚本以自动运行。

Question: 我已经遵循了本书中的所有建议，但通过我的 ClusterXL 防火墙集群的性能仍然不可接受！我怀疑我的 ClusterXL 设置仍然存在问题，或者甚至是集群与周围网络组件交互的方式存在问题。是否有办法为 ClusterXL 本身开脱，或进一步将其认定为问题根源？
Answer: 当然可以。在维护窗口期间，优雅地关闭集群的备用成员。这样做会创建一个“单成员集群”，并使幸存的防火墙摆脱大量性能消耗任务（例如状态同步）。如果在此期间性能大幅改善，则强烈表明您的 ClusterXL 设置中存在某个问题元素，或者可能是集群成员连接到您的网络并同时与其交互的方式是罪魁祸首。即使执行此操作后性能仍不可接受，则除 ClusterXL 之外的防火墙配置某个元素，或周围网络中的问题正在导致性能问题。如果您已经阅读了本书中的所有建议，那么性能问题更有可能出在周围网络中，而非防火墙集群本身。

Question: 我很难记住所有这些与 ClusterXL 相关的命令！是否有现成的“速查表”汇总了所有可用的 ClusterXL 命令及其选项？
Answer: 知名 CheckMates 用户 Heiko Ankenbrand 汇编了一份非常出色的 ClusterXL 参考“速查表”，您可以在 CheckMates 上访问：R80.30 速查表 — ClusterXL。

## 最终选择：ccp_analyzer 工具

如果您已读完本章，并仍想深入了解 ClusterXL 的内部工作原理以解决特别棘手的问题，您可能需要查看内置于 Gaia 中的 ccp_analyzer 实用程序。此工具似乎未被 Check Point 正式记录，但可用于查看和分析运行该工具的防火墙发出的 CCP 流量，以及来自其他成员的 CCP 流量。它提供了 CCP 数据包每个位的精美 Wireshark 类似解码，并包含关于每个集群成员状态的大量信息以及关于 ClusterXL 内部工作原理的诱人线索。当使用 Ctrl-C 终止 ccp_analyzer 工具时，还会提供捕获会话期间接收的数据包数量和类型的快速统计摘要。

但是请记住，如果启用了 CCP 加密，则不会提供解码，所有接收到的 CCP 数据包都将被标识为“Unknown”。在使用 ccp_analyzer 工具之前，请执行专家模式命令 cphaconf ccp_encrypt off，并在完成后务必使用 cphaconf ccp_encrypt on 重新启用 CCP 加密！

## ClusterXL HA 性能调优：关键点

- 大多数情况下，推荐使用高可用性（主/备）而非负载共享（主/主）。
- 使用 clusterXL_admin 命令执行管理故障转移；不要使用 SmartView Monitor GUI 中的“启动/停止集群成员”功能。
- 在执行任何进一步的性能调优之前，必须验证防火墙集群的健康状况和稳定性。
- 遵循 Check Point 关于防火墙集群性能优化的最佳实践。确保同步网络健康，并警惕连接到同一 VLAN 的多个防火墙集群之间出现“Magic MAC”冲突。
- 仅包含两个成员的 ClusterXL 集群默认将使用新的单播 CCP 模式。
- 某些交换机可能无法正确处理多播 CCP 数据包流，这会导致集群中出现误故障转移。如果无法使用单播模式，可能需要将 CCP 设置为广播模式以确保集群行为可靠。
- 如果集群成员之间的同步网络过载，可以在集群成员之间采用 HTTP 和 DNS 等协议的选择性同步。
- 看似耗时较长并导致短暂中断的“缓慢”ClusterXL 故障转移可能由多种因素引起，例如 STP/portfast、集群负载（CUL）机制以及未收敛的防火墙路由表。
- 从 R80.30（Gaia 内核 3.10）开始，CCP 流量默认加密。
- 未记录的 ccp_analyzer 工具可用于分析明文 CCP 流量，并执行高级 ClusterXL 故障排除。

# 第 6 章

# COREXL & 多队列

> > 任何人都可以构建快速 CPU。诀窍在于构建快速系统。
> 
> - Seymour Cray

## 背景

现在我们已确保底层网络正在干净地传输数据包以供防火墙检查，已了解一些 Gaia 调优基础知识，并确保 ClusterXL 稳定，我们终于准备好着手进行可能占据调优工作大部分的任务：CoreXL 调优，SecureXL 将在下一章中介绍。CoreXL 是 Check Point 防火墙利用防火墙上多个 CPU 核心处理能力的方式。系统上的每个可用核心理想情况下应仅专用于以下两个功能之一：

- 1. 安全网络分发器（SND）和 IRQ（中断请求）处理（包括第 7 章中讨论的 SecureXL“加速路径”处理）该功能在 Check Point 文档中有时也称为“分发器”或“性能包”，还负责实现多队列功能。

- 2. 防火墙工作进程 INSPECT 处理，包括被动流式层路径（PSLXL）、Check Point 主动流式路径（CPASXL）、转发虚拟机路径（F2V）、防火墙路径（F2F）以及第 7 章中讨论的 QoS 路径，以及规则库查找。运行 `top` 命令时，输出中会显示大量 `fw_worker` 或 `fwk*` 进程，它们代表防火墙工作进程实例；您会看到哪种进程类型取决于是否启用了用户空间防火墙（USFW）。

我们的主要性能目标如下：启用 CoreXL，并分配足够数量的核心用于 SND/IRQ 处理，利用多队列，使所有接口上的 RX-DRP 速率低于 0.1%。所有接口的 RX 环缓冲区设置为默认值。启用 SecureXL，并且在防火墙最繁忙期间，所有核心都显示至少 50% 的空闲时间。

对于绝大多数网络来说，这是最佳配置，也是我们将努力实现的目标。您的防火墙是否超载且我们无法实现这些目标？是的！但这将在后面讨论。

到目前为止，我们已确保底层第 1 层网络正在干净地将数据包传输到我们的防火墙，并且数据包正在可靠地发送和接收。我们还通过检查交换机上的生成树算法运行情况，确保了网络第 2 层组件的稳定性，并且还对防火墙的 CPU 和内存利用率进行了分析，以便我们可以准确测量调优所带来的任何收益。我们还确保了 ClusterXL（如果存在）正在正常运行，并且没有引起任何底层性能问题。

终于，我们掌握了关于您防火墙设置所需的知识，可以开始进行重大的 CoreXL/SecureXL 调优调整。到目前为止的更改性质相对较小，包括纠正防火墙本身周围的任何现有网络问题以及其他一些优化。在本章中，我们将讨论“黑暗三重奏”的最后一个计数器 RX-DRP，它是黑暗三重奏中最阴险的成员，因为在大多数防火墙部署中它都不为零，并且经常被误解。然而，与“黑暗三重奏”的其他两个成员（RX-OVR 和 RX-ERR）不同，我们将零或极低值作为目标，而对于 RX-DRP，我们并不针对（或期望）RX-DRP 计数器应始终


为零。原因稍后将变得清晰，但我们必须先介绍 CoreXL 的基础知识，因为它与 RX-DRP 计数器密不可分。不过，先来一些发现...

## Discovery

- 问题：我的防火墙上有多少个物理核心？
  `grep -c ^processor /proc/cpuinfo`

- 问题：CoreXL 是否已启用？
  `fw ctl affinity -l`

- 问题：动态分发器是否已启用？
  `fw ctl multik dynamic_dispatching get_mode`

- 问题：SecureXL 是否已启用？
  `fwaccel stat`

- 问题：哪些接口启用了多队列？
  `mq_mng --show`

- 问题：RX 环形缓冲区是否已从 1Gbps 接口的默认值 256 或 10Gbps 接口的默认值 512 进行调整？
  `ls -l /sys/class/net |grep -v ^lo|xargs -i ethtool -g {} |less`
  (注意：`ls` 命令后面的选项是数字 1)

- 问题：超线程是否已启用？
  `/sbin/cpuinfo`

- 问题：是否已指定手动接口亲和性？
  `cat $FWDIR/conf/fwaffinity.conf | grep -v "^#"`
  `file $PPKDIR/boot/modules/sim_aff.conf`

问题：我的所有接口的 RX-DRP 速率是否都小于 0.1%？
`netstat -ni`
（用 RX-DRP 除以 RX-OK 并乘以 100，计算每个物理接口的 RX-DRP 百分比）

问题：我的防火墙上是否启用了用户空间防火墙（USFW）？
答案：运行 `lsmod` 命令，并参考以下截图，了解在默认 2/6 CoreXL 分割的 8 核防火墙上对结果的解读：

```
[Expert@FW:0]# lsmod
Module        Size
vrrp_lkmod    299136
8021q         56592
vmmemctl      44456
button        40480
bfd_lkmod     187648
adpmod        14107144
wrpmod        43648
fwmod         48409412
simmod_0      18540592
bridge        103528
llc           42160
USFW Enabled
```

```
[Expert@FW:0]# lsmod
Module        Size
vrrp_lkmod    299136
vmmemctl      44456
button        40480
bfd_lkmod     187648
adpmod        14107144
wrpmod        43648
fw_5          48409412
fw_4          48409412
fw_3          48409412
fw_2          48409412
fw_1          48409412
fw_0          48409412
simmod_0      18540592
bridge        103528
llc           42160
USFW Disabled
```

图 6-61：使用 `lsmod` 检查 8 核防火墙上的 USFW 状态

哎呀，发现工作量不小！我们的首要任务是关注防火墙上接口 IRQ 中断的处理方式，因为这是数据包缓冲区丢失及随后性能问题的最常见原因。基于上面的发现结果，让我们来看看 CoreXL 和 SecureXL 的四种可能配置状态。你需要确定以下四种组合中哪一种适用于你的防火墙：

## 场景 1：CoreXL 开启，SecureXL 开启

这是默认配置，因此也是多核防火墙环境中最可能的场景。`fw ctl affinity -l` 返回输出，且 `fwaccel stat` 报告状态为“启用”。

## 场景 2：CoreXL 开启，SecureXL 关闭

`fw ctl affinity -l` 返回输出，但 `fwaccel stat` 报告状态为“禁用”。在 R80.20+ 中，SecureXL 不再可以永久禁用。请转到第 7 章，确定你的环境中 SecureXL 为何关闭，并在 SecureXL 启用后返回本章。如果防火墙上似乎根本未安装 SecureXL 本身，请参见：sk101416：“cpconfig”菜单中未出现“启用 Check Point SecureXL”选项。

## 场景 3：CoreXL 关闭，SecureXL 关闭

如果 CoreXL 关闭（`fw ctl affinity -l` 命令无输出），这很可能表明系统只有一个核心，或者你的配置受第 9 章讨论的 VPN 限制影响。单核系统不符合使用 CoreXL 的条件。假设你有 4 个或更多核心以及适当的核心许可（仅适用于开放硬件防火墙的问题 – Check Point 设备始终捆绑适当的核心许可），在继续之前你几乎肯定希望启用 CoreXL。请务必检查第 9 章“VPN 限制”部分中的 CoreXL VPN 限制，如果它们不适用于你的环境，请在防火墙上运行 cpconfig 命令以使用默认设置启用 CoreXL，并重启防火墙。如果你有 2 核系统，则需要查看本章中的“特例：2 核”部分，因为 CoreXL 可能在 2 核系统上出于性能原因被故意关闭。

注意：你可能记得曾在防火墙中关闭过“某个东西”，因为它正在破坏网络中的关键应用程序。那个“某个东西”几乎肯定不是 CoreXL，很可能是 SecureXL。为什么有时会在 SecureXL 中发生这种情况，在第 7 章中有讨论。

如果 SecureXL 也处于关闭状态，你需要查明原因。在 R80.20+ 中，SecureXL 不再可以永久禁用。请转到第 7 章的介绍部分，确定你的环境中 SecureXL 被明确禁用的可能原因；它默认处于启用状态。SecureXL 启用后，返回本章。如果防火墙上似乎根本未安装 SecureXL 本身，请参见：sk101416：‘cpconfig’菜单中未出现“启用 Check Point SecureXL”选项。

## 场景 4：CoreXL 关闭，SecureXL 开启

如果 CoreXL 关闭（`fw ctl affinity -l` 命令无输出），这很可能表明系统只有一个核心，或者你的配置受第 9 章“VPN 限制”部分讨论的限制影响。单核系统不符合使用 CoreXL 的条件。假设你有 4 个或更多核心以及适当的许可（仅适用于开放硬件防火墙的问题 – Check Point 设备始终捆绑适当的核心许可），在继续之前你几乎肯定希望开启 CoreXL。请务必检查第 9 章中的 VPN 限制部分，如果它们不适用于你的环境，请在防火墙上运行 cpconfig 命令以使用默认设置启用 CoreXL，并重启防火墙。如果你有 2 核系统，则需要查看本章中的“特例：2 核”部分，因为 CoreXL 可能在 2 核系统上出于性能原因被故意关闭。

注意：你可能记得曾在防火墙中关闭过“某个东西”，因为它正在破坏网络中的关键应用程序。那个“某个东西”几乎肯定不是 CoreXL，很可能是 SecureXL。为什么有时会在 SecureXL 中发生这种情况，在第 7 章中有讨论。

## RX-DRP 分析与讨论

> 我们围成一圈起舞并猜测，但秘密坐在中间，心知肚明。
> - 罗伯特·弗罗斯特

我们终于来到了有史以来最被误解的网络计数器之一，以及 RX“黑暗三角”的最后一位成员。首先，让我们检查防火墙上接口 eth0 的 RX-DRP 速率：

```
[Expert@firewall:0]# netstat -ni | grep eth0
Ifac RX-OK RX-ERR RX-DRP RX-OVR TX-OK TX-ERR TX-DRP TX-OVR
eth0 3701 0 93 0 4896 0 0 0
```

图 6-62：使用 netstat -ni 检查 RX-DRP 计数器

我们想要检查的主要计数器是 RX-OK 和 RX-DRP。netstat -ni 命令显示这些计数器从防火墙启动以来的值。请记住，你也可以使用 sar -n EDEV 命令了解计数器实际递增的时间。它们是随着时间的推移缓慢但持续地累积，还是在一天中的某些时段突然爆发？在我们的示例中，RX-OK 为 3701，而 eth0 接口上的 RX-DRP 为 93。要计算百分比丢弃率，计算公式为 (RX-DRP/RX-OK)*100。在我们的示例中：(93/3701) * 100 = 2.51%。请记住，这里我们要检查的丢弃与防火墙安全策略中 Drop 或 Reject 动作阻止的流量无关。这些丢弃更准确的术语是“网络缓冲区未命中”。你可以在 Cisco 路由器上使用 `show buffers` 命令查看缓冲区未命中；这正是同一个概念。

一般来说，如果 RX-DRP 速率大于 0.1%，你应该从性能角度采取措施来缓解情况。根据我的经验，一旦丢弃率达到 0.1% 或更高，就会遇到对防火墙吞吐量的明显影响。0.1%（每 1,000 帧中有 1 帧被丢弃）可能看起来是微不足道的损失，不会显著影响整体吞吐量。如果丢弃均匀分布（即每第 1,000 帧以一致的方式被丢弃），那可能根本不会有什么影响。然而在现实世界中，这些丢弃几乎从不均匀分布，通常成簇出现，会严重损害整体网络吞吐量。*与之前讨论的 RX-OVR 和 RX-ERR 计数器不同，零 RX-DRP 速率不是我们的目标，在大多数环境中甚至可能不可能。你更有可能通过试图将 RX-DRP 计数器大幅调低至 0.1% 以下而损害整体性能。*

如果没有防火墙接口显示超过 0.1% 的 RX-DRP，那就太好了！（请确保防火墙已运行至少 1 周以确保数据准确 - 运行 `uptime` 命令检查）本节其余部分关于 RX-DRP 调整的内容对你来说大多只是参考信息。

## 网络缓冲区未命中

如果我们已识别出一个或多个接口具有不可接受的 RX-DRP 百分比，让我们具体看看是什么导致了它们。在我们的示例中，接口 `eth0` 显示的 RX-DRP 速率超过 0.1%。我们可以使用此命令更仔细地查看：`ethtool -S eth0`。

以下是输出中我们感兴趣的、可能导致 RX-DRP 递增的特定字段：

```
rx_missed_errors: 93
rx_fifo_errors: 0
rx_over_errors: 0
```



```
rx_length_errors: 0
rx_long_length_errors: 0
rx_short_length_errors: 0
```

非零的“missed”计数器是最常见的情况，表明没有可用的环形缓冲区插槽来接收帧。在上述其他字段中看到非零计数器的情况相对较少。因此，我们确定RX-DRP速率是不可接受的，需要由于缓冲区丢失而调整防火墙。首先，RX-DRP究竟是什么？让我们重新回顾第2章中的“帧的生命周期：一毫秒”：

**第3阶段：** NIC内核驱动程序开始处理硬件中断，从NIC的硬件缓冲区中检索帧，并对帧进行各种完整性检查。如果帧通过检查，它会将帧放入主机RAM内存中称为“接收套接字缓冲区”的保留区域。

**第4阶段：** NIC驱动程序使用指向内存中新接收帧位置的描述符填充RX环形缓冲区插槽。硬件中断处理完成。

**第5阶段：** NIC驱动程序与CPU调度软中断（si/SoftIRQ），以便在合适的时候通过RX环形缓冲区检索帧。

RX-DRP计数器在第4阶段递增，此时NIC驱动程序*无法*或*不愿意*将指向其在第3阶段刚从NIC硬件缓冲区接收到的帧的描述符放入RX环形缓冲区。在此处，*无法*意味着没有可用的空闲RX环形缓冲区插槽。*不愿意*意味着对帧执行的基本完整性检查失败；此情况将在本章后面的“RX-DRP Revisited: Still Racking Them Up？”部分中讨论。然而，“无法”场景是最常见的情况，并可能显著影响防火墙的网络性能，因此我们将详细介绍它。无论NIC驱动程序是“无法”还是“不愿意”，主题帧都会被丢弃且不会被处理；环形缓冲区中当前引用的所有帧都不会被触摸或覆盖。这有时被称为“尾部丢弃”事件，而环形缓冲区的整体排队策略始终是先进先出（FIFO）。可以使用`tc -s qdisc show`命令验证将FIFO用作默认排队策略的使用情况。丢失的最常见原因：在硬件中断处理期间，由于环形缓冲区已满，无处放置帧的描述符。问题的关键在于：在第5阶段调度的SoftIRQ处理没有足够快地从RX环形缓冲区中清空帧，导致其溢出并丢失传入帧。请注意，环形缓冲区中的插槽数量是固定值，无法动态增长，并假设帧使用标准以太网MTU 1500字节。如果防火墙上使用了巨帧，则存储单个“巨帧”将消耗多个环形缓冲区插槽，从而增加在SoftIRQ不能足够快地清空它们时耗尽可用环形缓冲区插槽的可能性，导致RX-DRP。

## 特殊情况：RX-DRP & RX-OVR同步递增

运行`netstat -ni`时，您可能会看到的另一个奇怪情况是：

`[Expert@firewall:0]# netstat -ni | grep eth0`

| 接口 | RX-OK | RX-ERR | RX-DRP | RX-OVR | TX-OK | TX-ERR | TX-DRP | TX-OVR |
|------|-------|--------|--------|--------|-------|--------|--------|--------|
| eth0 | 3701 | 0 | 93 | 93 | 4896 | 0 | 0 | 0 |

### 图6-63：RX-DRP & RX-OVR同步递增

注意RX-DRP和RX-OVR计数器是等价的，并且随着时间的推移，它们似乎总是以“同步”方式相互递增，并且始终相等。这表明来自满载网络环形缓冲区回到NIC硬件缓冲区的所谓“背压”。查看“帧的生命周期：一毫秒”摘录中的第4阶段，如果没有可用的环形缓冲区插槽，大多数NIC驱动程序会简单地丢弃帧并递增RX-DRP计数器，如所述。

然而，一些较新的NIC硬件和驱动程序组合掌握了一种新技巧：当遇到满载环形缓冲区时，能够保留帧；NIC只是将帧保留在其硬件缓冲区中，并稍后重试。在后续尝试中，如果环形缓冲区插槽已空出，则帧会成功传输且不会发生帧丢失。因此，本质上NIC正在使用其自身的板载硬件缓冲区作为环形缓冲区的扩展，并尽力防止帧被丢弃和RX-DRP递增。

然而，如果接口的环形缓冲区几乎持续满载，因为Gaia SoftIRQ处理无法跟上到达NIC的帧的洪流，会发生什么情况呢？最终，NIC硬件缓冲区开始填充无法足够快地传输到Gaia环形缓冲区的帧。当NIC硬件缓冲区接近其容量时，如果启用了以太网流量控制（在第2章中介绍），NIC将向交换机发送一个“暂停”帧，告诉它暂时停止发送，以便它可以尝试赶上进度且不会溢出其自身的硬件缓冲区。不幸的是，大多数交换机默认禁用以太网流量控制，因此大多数时候交换机会忽略暂停帧并继续发送。

最终，不可避免的事情发生了：一帧到达NIC，Gaia环形缓冲区已满，NIC硬件缓冲区也完全满了。传入帧无处可去，因此被丢弃，NIC驱动程序同时递增RX-DRP和RX-OVR，以指示导致帧丢失的“背压”。

本问题的补救策略将在下一节中介绍，无论RX-DRP是独立于防火墙上的其他网络错误计数器递增，还是如上所述与RX-OVR“同步”递增，策略都是相同的。

## 补救网络缓冲区丢失（RX-DRP）

如果发生缓冲区丢失，有三种方法可以降低RX-DRP速率：

- 1) 最佳方式：分配额外的核心处理资源以更及时地处理SoftIRQ，这会自动利用多队列将SoftIRQ负载分布到多个SND/IRQ核心上。
- 2) 不理想但在某些情况下不可避免：增加RX环形缓冲区的大小以获得更多接口缓冲能力。
- 3) 不支持且不推荐，除非在极端情况下：
  通过调整未记录的Gaia内核变量`net.core.netdev_budget`，增加在单个SoftIRQ处理运行期间处理帧的CPU“预算”。

### 这是一个陷阱！增加环形缓冲区大小

让我们从上述方法#2开始：在RX-DRP过多的情况下，一个常见的建议是将接口的RX环形缓冲区大小从默认值（1Gbps接口为256帧，10Gbps接口为512帧）增加到某个较大值（通常最大值为4096）。然而，增加RX环形缓冲区大小只是在解决问题的症状，而不是解决问题：实际问题是，在RX环形缓冲区变满之前，没有足够的CPU资源来清空它。最佳解决方案是分配足够的处理资源以及时清空缓冲区，而无需增加环形缓冲区本身的大小。

但是，在计算机中，更多的内存不总是件好事吗？这难道不也适用于环形缓冲区吗？在执行操作系统中的代码等典型处理操作中，拥有更多RAM总是更好的。与从RAM或CPU快速缓存中检索数据所需的时间相比，等待数据从硬盘中检索出来需要相对永恒的时间。

然而，这一格言在缓冲区处理的情况下不适用。缓冲区越大，服务该缓冲区所需的处理就越多，这将增加延迟。更糟糕的是，过度缓冲和数据包传输延迟的巨大差异（称为“抖动”）可能会使通信工作站上的TCP拥塞避免机制混乱，导致它们不恰当地“退避”其发送速率，从而进一步降低整体网络吞吐量。当抖动过大时，不仅语音和视频等实时流媒体应用程序会受到影响。由过大的网络缓冲区引起的网络吞吐量下降称为Bufferbloat。引用维基百科的话：



**缓冲膨胀（Bufferbloat）** 是分组交换网络中高延迟的一个原因，由数据包的过度缓冲引起。缓冲膨胀还可能导致数据包延迟变化（也称为抖动），并降低整体网络吞吐量。当路由器或交换机配置为使用过大的缓冲区时，即使是非常高速的网络，对于许多交互式应用程序（如 IP 语音（VoIP）、在线游戏，甚至普通的网页浏览）也可能几乎无法使用。

一些通信设备制造商在其部分网络产品中设计了不必要的大缓冲区。在此类设备中，当网络链路变得拥塞时，就会发生缓冲膨胀，导致数据包在这些过大的缓冲区中排队很长时间。在先进先出（FIFO）排队系统中，过大的缓冲区会导致更长的队列和更高的延迟，且不会改善网络吞吐量。缓冲膨胀现象最早在 1985 年就有描述。它从 2009 年开始获得了更广泛的关注。

为 SoftIRQ 处理正确分配 CPU 处理资源，远比增加网络缓冲更可取。您可以使用免费的 Berkeley netalyzr 测试工具中的“网络缓冲区测量”报告部分，来测试网络中是否存在缓冲膨胀：https://www.icsi.berkeley.edu/icsi/taxonomy/term/86.

请记住，我们的性能目标是正确分配 CPU 资源，以便及时处理 SoftIRQ，并且 RX-DRP 速率为 0.1% 或更低。在某些有限情况下，当防火墙性能不足导致根本没有足够的处理资源时，可能需要在有问题的接口上增加 RX 环形缓冲区大小。在所有环境中，RX-DRP 速率为零并不总是可取（或可能），并且在 RX-DRP 速率已经低于 0.1% 时尝试在此领域进行性能调优，降低性能的可能性与提高性能的可能性一样大。

## 过大环形缓冲区的影响 – 示例

您现在可能正在想：“所有的数据包丢失都不好，不是吗？我们不应该不惜一切代价来防止它吗？” 不！在这种情况下的“代价”是整体网络吞吐量的实际下降，不仅适用于试图消耗大量网络带宽的连接，也适用于每个试图穿过防火墙的数据包。维基百科的缓冲膨胀条目很好地解释了这一点，但让我们快速走通过一个示例：

两个基于 TCP 的数据流正在穿过防火墙。“Slowpoke”仅偶尔发送不频繁的数据，但对延迟敏感，而“Screamer”对延迟不敏感，但需要以高速发送许多太字节的数据。Screamer 一启动就会用大量帧淹没接收接口的 RX 环形缓冲区；在我们的示例中，“Screamer”表现出许多“象流”或“重连接”的属性，这在第 12 章中有所介绍。

假设入站接口的 RX 环形缓冲区设置为默认值 256。Screamer 几乎立即就会溢出 RX 环形缓冲区并遇到数据包丢失。Screamer 的 TCP 会非常快速地感知到丢失，Screamer 上的 TCP 拥塞控制算法会立即退让，感知到网络拥塞。退让后，Screamer 的 TCP 会缓慢尝试以越来越快的速度发送流量，直到再次遇到丢失。Screamer 会非常快速地稳定在不导致数据包丢失的最快速度，从而确保其连接以及所有穿过防火墙的其他连接都能最有效地利用网络资源。抖动非常低，Screamer 的 TCP 很少需要对其发送速率进行重大调整。如果较低带宽的流 Slowpoke 在 Screamer 的更重流量期间尝试发送几个数据包，则以下情况很可能成立：

- RX 环形缓冲区插槽很可能可用于接收 Slowpoke 的帧
- 将 Slowpoke 的帧从缓冲区读取并处理所产生的延迟，不会超过在 SoftIRQ 处理期间处理环形缓冲区中 1 到 254 个帧所需的时间（最佳情况为 1 个，最坏情况为 254 个）

现在假设接口上的 RX 环形缓冲区已被调至最大值 4096。相同的场景现在将如下出现：

Screamer 最初不会溢出 RX 环形缓冲区，而是会以全速发送帧，直到其 TCP 发送窗口完全关闭，消耗部分但并非全部 RX 环形缓冲区容量（TCP 发送窗口是 TCP 流在无需接收来自接收方的 ACK 即可发送的数据量）。Screamer 的 TCP 不会立即看到丢失，而是会看到相对较长的延迟。Screamer 的 TCP 必须停止发送，并等待来自接收方的 ACK 开始返回，然后才能发送更多数据。当 ACK 开始返回时，Screamer 会立即以全速发送尽可能多的数据，直到其 TCP 发送窗口再次关闭。在这种情况下，Screamer 流的流量模式是快速的、断断续续的数据包爆发，会反复启动和停止。

Screamer 的 TCP 看到网络中可能存在较长且看起来有些随机的延迟（由于与其他流量竞争以及过度缓冲延迟），因此会因感知到的网络性能不一致而退让远超过其应有的程度，但可能在发送大量不必要的重新传输之前不会这样做，从而使情况变得更糟。如果较低带宽的流 Slowpoke 在此期间尝试发送几个帧，则以下情况很可能成立：

- 应该有 RX 环形缓冲区插槽可用于接收 Slowpoke 的数据包，或者如果 Screamer 正处于“数据包爆发”过程中，该数据包可能会丢失
- 将 Slowpoke 的数据包从缓冲区读取所产生的延迟变化很大（最佳情况为 1，最坏情况为 4096）。Slowpoke（以及任何其他穿过防火墙的流）的抖动可能比先前的示例高出多达 16 倍（4096/256 = 16），Screamer 可能也会因队列处理延迟的剧烈波动而遭受损失

这是一个非常简单的示例，但希望您能明白，试图不惜一切代价避免数据包丢失而调大环形缓冲区大小，几乎从来都不是个好主意。当 TCP 流试图消耗过多带宽时，丢失是正常且预期的，因此它们会适应网络状况，并确保所有连接流有序地访问网络。随着网络负载增加，过大的环形缓冲区大小会破坏该机制。如果您仍然需要作为最后手段增加环形缓冲区大小（我们稍后将讨论这种不幸的情况），请参见 sk42181：如何在 SecurePlatform/Gaia 上为 Intel NIC 和 Broadcom NIC 增加缓冲区大小。

## 诱人但危险：增加 SoftIRQ 预算

![](img/5214c9d373b0b50ce0e82c177e1d30e2_188_0.png)

警告：篡改 net.core.netdev_budget Gaia 内核变量未被 Check Point 记录，也不受官方支持。Check Point 的 SND 代码与 SoftIRQ 例程运行在相同的 SND/IRQ 核心上，几乎可以肯定它期望相对于这些 SoftIRQ 服务例程能够访问一定量的核心处理资源，分配比默认值更大的 SoftIRQ CPU 预算可能会产生不可预测的性能结果。

现在让我们看看上面提到的方法 #3：通过调整 net.core.netdev_budget Gaia 内核变量，在单个 SoftIRQ 处理运行期间处理帧时增加 CPU“预算”。当计划的 SoftIRQ 处理运行开始时，将处理帧，直到出现以下三种条件之一，这将终止该特定的 SoftIRQ 运行：

- 所有可能的帧都已处理，并且该 CPU 正在清空的任何接口环形缓冲区中都不再存在帧。
- 已达到不可调整的绝对时间限制，即两个“jiffies”。“jiffy”的实际持续时间取决于 CPU 时钟速度。这有助于避免 SoftIRQ 例程不当地独占 CPU。
- 已达到 CPU 被指派清空的所有接口的总预算（net.core.netdev_budget）。此预算变量的默认值为 300 个帧。

在上面列出的最后两种情况下，SoftIRQ 处理运行在完全完成清空其所有分配的环形缓冲区之前就被提前终止，并且被迫



让出 CPU 以供其他希望使用它的操作。我们如何判断防火墙上是否发生了后两种情况中的任何一种，以及发生了多少次？使用 `cat /proc/net/softnet_stat | cut -c1-27` 命令，该命令以十六进制显示所有值：

```
[Expert@fw:0]# cat /proc/net/softnet_stat | cut -c1-27
0000d72e 0000006d 000006a2
000017aa 00000030 0000012a
000026b0 00000000 00000000
00003f38 00000000 00000000
00003040 00000000 00000000
00001624 00000000 00000000
000044a0 00000000 00000000
00005b20 00000000 00000000
```

图 6-64：检查 SoftIRQ 运行的早期终止

在此上下文中，输出的第三列是重要的。如果在第三列中看到的每一行都是一堆零（每行代表一个 CPU），则无需调整 SoftIRQ 预算。但是，如果第三列中存在显著较大的值，表明 SoftIRQ 处理有大量早期终止，那么第二列很可能也表明发生了大量 RX-DRP。此处报告的 RX-DRP 也可以通过 `netstat -ni` 看到，但 `netstat` 报告的是 _每个接口_ 的 RX-DRP 总数，而上面显示的统计数据则显示这些相同的 RX-DRP 事件 _每个 CPU_。

即使在第三列中看到显著的非零值，处理这种情况的正确方法也是首先通过为 SoftIRQ 处理分配更多 CPU 资源来解决 RX-DRP。增加 SoftIRQ 预算应作为最后手段。

## 为 SoftIRQ 处理分配更多 CPU 资源

因此，我们已观察到一个或多个接口上的 RX-DRP 速率 >0.1%，需要分配更多 CPU 资源以更及时地清空网络环形缓冲区。事实证明，从搭载 Gaia 内核 3.10 的 R80.30 版本开始，分配给 SND/IRQ 功能的所有核心将默认自动协同工作，以清空系统中所有支持该功能的接口（管理接口除外）的环形缓冲区。此功能称为 Multi-Queue，在使用 Gaia 内核 2.6.18 的 R80.30 及更早版本中，它并非在所有接口上默认启用。

### Multi-Queue 简介

本章对所谓的 RX“黑暗三重奏”中最阴险的成员——RX-DRP 计数器进行了详细讨论。防火墙过于频繁地丢弃大量不可接受的入站数据包。这并非因为它们违反了安全策略，而是因为分配用于及时服务网络接口环形缓冲区的 CPU 资源不足。在彻底剖析网络缓冲区机制以及 RX-DRP 计数器如何指示问题发生后，我们发现重新分配更多 CPU 核心用于 SND/IRQ 处理，以确保及时服务网络缓冲区，并将 RX-DRP 速率控制在 0.1% 以下，是一个“不容置疑”的决定。

### Gaia 3.10 中默认启用：Multi-Queue

从搭载 Gaia 内核版本 3.10 的 R80.30 开始，Multi-Queue 默认启用；所有接口上 Multi-Queue 的状态可以通过 `mq_mng --show` 命令检查。请注意，在 Gaia 内核版本 2.6.18 上，无论 Check Point 软件版本如何，Multi-Queue 均不默认启用，必须由管理员在需要的接口上手动启用。在 Gaia 内核 2.6.18 下，一次最多不能在 5 个物理接口上启用 Multi-Queue；此限制在 Gaia 内核 3.10 中已取消。不用说，这些是 Gaia 内核 3.10 下 Multi-Queue 处理方式的一些重大变更；有关最新更新，请参见：sk1533733：新增。Check Point R80.30 搭载 Gaia 3.10 内核的 Multi-Queue 管理。

当 Multi-Queue 被禁用时（这是 Gaia 内核 2.6.18 的默认设置），每个活动网络接口只有一个队列及其关联的环形缓冲区，且只允许一个 SND/IRQ 核心处理来自该特定环形缓冲区的帧。请注意，每个物理接口只有一个队列。从接口缓冲区角度来看，仅分配了一个 IP 地址并接收未标记流量的接口，以及通过 802.1q 中继 500 个 VLAN 的另一个接口，看起来完全相同：一个接口和一个队列。Multi-Queue 允许每个物理接口有多个队列；绑定/聚合接口也支持 Multi-Queue。

当为某个接口启用 Multi-Queue 时（这是 Gaia 3.10 中除管理接口外所有防火墙接口的默认设置），默认情况下现在可以有多个 SND/IRQ 核心处理来自该接口的帧，而不仅仅是一个。这是通过为同一接口创建多个并行队列来实现的；为每个物理接口创建的队列数等于分配的 SND/IRQ 核心总数（受下文讨论的一些限制约束）。因此，如果你有一个 16 核系统，采用 4/12 分割，Multi-Queue 为每个接口（管理接口除外）拥有 4 个并行队列；每个 SND/IRQ 核心一个。当流量到达启用 Multi-Queue 的接口时，NIC 驱动程序中的哈希算法会运行以决定哪个可用队列应接收帧进行处理。哈希算法始终会确保将与特定连接（或网络流）关联的数据包“粘”到同一个队列，每次都是如此。如果不这样做，可能会导致数据包乱序传送，这在涉及 TCP 时从性能角度来看是一场灾难。

自动将单个连接的数据包每次“粘”到同一队列的哈希算法会给 SND/IRQ 核心带来一些轻微的额外开销。在大多数情况下，这通过缓解非常繁忙的 10Gbps+ 接口上潜在的单核处理瓶颈，得到了充分补偿。

### Multi-Queue 并行队列限制

默认情况下，Multi-Queue 会为接口创建与 SND/IRQ 核心数量相同的并行队列。Gaia 内核 3.10 对单个接口可以创建的并行队列数量有上限，无论驱动程序支持与否：48。在 Gaia 内核 2.6.18 下，并行队列限制要低得多。

如果接口使用的是 Intel igb 驱动程序（通常与旧款 Intel 1Gbps 网卡相关），则无论 SND/IRQ 核心数量如何，该接口可创建的并行队列最大限制在 2 到 8 之间。igb 驱动程序的实际可能队列数取决于 NIC 硬件。

例如，对于 3000/5000/15000/23000 系列防火墙设备，板载（内置）Intel 1211 NIC 硬件存在限制；它使用 igb 驱动程序，但由于 NIC 硬件限制，每个接口最多只能有两个并行队列。因此，建议避免使用这些设备上的板载 NIC 来处理重负载流量，因为最多只有两个 SND/IRQ 核心可以同时处理来自这些接口的流量。有关更多信息，请参见 sk114625：Multi-Queue 在 3200 / 5000 / 15000 / 23000 设备上启用板载接口时无法工作。

对于使用 ixgbe 驱动程序的较新 Intel 接口（通常是 10Gbps+ 网卡），每个接口的限制是 16 个并行队列。另一种正在使用的较新基于 Intel 的驱动程序名为 i40e，支持最多 48 个并行队列。最新的 Check Point 防火墙设备（如 16000/26000 系列）还支持多种由 Mellanox 制造的扩展卡（驱动程序名称 mlx5_core），这些扩展卡也支持 Multi-Queue，每个接口可利用多达 48 个并行队列。

请注意，在某些罕见情况下，即使未达到上述限制，并非所有可用的 SND/IRQ 核心都会被正确用于 Multi-Queue；这是一个已知问题，有关更新请参见：sk154392：使用 Multi-Queue 时，可用 CPU 核心未处理任何队列。





## 进程亲和性

手动进程亲和性（即指定防火墙守护进程允许使用的核心）在本书第二版中已被移至附录。关于进程亲和性（即 Check Point 进程允许运行的核心），请运行 fw ctl affinity -l -r：

```
[Expert@gw-34149F:0]# fw ctl affinity -l -r
CPU 0: eth0 eth1
CPU 1: fw_5
mpdaemon fwd cprid cpd
CPU 2: fw_3
mpdaemon fwd cprid cpd
CPU 3: fw_1
mpdaemon fwd cprid cpd
CPU 4:
CPU 5: fw_4
mpdaemon fwd cprid cpd
CPU 6: fw_2
mpdaemon fwd cprid cpd
CPU 7: fw_0
mpdaemon fwd cprid cpd
ALL:
```

图 6-65：使用 fw ctl affinity -l -r 查看核心亲和性

在 R80.10+ 中，所有防火墙进程仅允许在专用于防火墙工作进程实例的核心上执行。在这种情况下，专用于 SND/IRQ 功能的物理核心永远不会有进程在其上执行。

这些进程亲和性旨在尽可能让 SND/IRQ 核心的 CPU 快速缓存保持“热”状态；这使得相对较小的 SND/IRQ 例程能够在 CPU 快速缓存中占据更多驻留空间，并且不会让这些 CPU 快速缓存被某个寻找空闲 CPU 的失控进程不断“污染”。但这些快速缓存究竟能有多“热”？Check Point 防火墙设备的 13000 系列及更高型号至少拥有 20MB 的 Intel 所称的“SmartCache”，这本质上是所有核心均可访问的 L2/L3 缓存。为作对比，下表显示了内核中用于防火墙流量检测的各种 R80.30 内核驱动程序的驻留内存大小：

| 功能 | 驱动程序名称 (lsmod) | 驻留代码内存大小 |
|---|---|---|
| SND/IRQ | simmod_X/SND<br>NET_RX_SOFTIRQ<br>NET_TX_SOFTIRQ | ~17.2 MB<br>< 1MB<br>< 1MB |
| 防火墙工作进程 | fw_X | 每个 FW 工作进程实例 45 MB（禁用 USFW 时） |
| 基于路由的 VPN | vpnmod | 50 KB |
| VRRP HA | vrrp lkmod | 250 KB |
| IP/网络控制 | ipsctlmod | 60 KB |

当可用 20MB 或更多 SmartCache 时，SND/IRQ 例程可以在 CPU 快速缓存中占据近乎永久的驻留空间，几乎永远不需要等待访问速度慢得多的 RAM，并且其快速缓存永远不会被讨厌的进程“污染”。当通过 SecureXL 结合完全加速和模板化连接时，在当今的现代处理器硬件上可以实现真正惊人的防火墙性能水平。

## 默认核心分配与 CPU 快速缓存

我们确定需要添加更多处理核心来处理 SoftIRQ 处理，这是一个非常常见的性能问题。近年来，处理器速度的提升远快于 RAM 访问速度；一个核心可能会花费大量时间处于阻塞状态，等待访问速度慢得多的 RAM。解决此阻塞问题的方法是使用位于核心本身附近的快速内存缓存。为了充分利用快速内存缓存，我们希望尽可能让两个相邻核心（如果禁用 SMT/超线程）或四个相邻核心（当启用 SMT/超线程时，实际上是 2 个物理核心）执行相同的功能。SMT/超线程将在下一章中深入讨论。

在许多 Intel 架构中，相邻核心之间共享 L2 快速缓存，如果相邻核心服务于相同的功能，可以实现显著的性能提升。相邻核心可以更频繁地从高速 L2 缓存中获取所需数据，而不是等待更长时间从 RAM 或 L3 缓存（如果存在）中检索数据。遵循这一“相邻核心”建议还可以最大化所有现代处理器架构中固有的一种称为“预取”的功能所带来的收益，这有助于确保核心花费尽可能少的时间处于等待内存访问的阻塞状态。

为了强调使用此相邻核心技术可以实现的收益，并尽可能保持核心快速缓存“热”状态（即持续填充核心执行有用工作所需的代码和数据，无需等待），请考虑以下内容：CPU 必须先将可执行代码及其关联数据集检索到其 L1 缓存中才能开始处理。以下是近似值，显示了系统中不同级别内存存储之间各种访问时间的差异。仅供参考，2GHz 处理器每秒拥有 20 亿（2,000,000,000）个时钟周期：

- 如果数据在 L1 缓存中，CPU 可以在大约 1-2 个时钟周期内访问它
- 如果数据在 L2 缓存中，CPU 可以在大约 10 个时钟周期内访问它
- 如果数据在 L3 缓存中，CPU 可以在大约 50 个时钟周期内访问它
- 如果数据在 RAM 中，CPU 可以在大约 100 个时钟周期内访问它
- 如果数据必须从固定磁盘存储中检索，将需要 100,000 到 10,000,000 个时钟周期

请注意，访问 RAM 所需的时间比从核心的 L2 或 L3 快速缓存中获取所需数据要长得多。不言而喻，让相邻核心专用于单一目的（无论是 SND/IRQ 处理还是防火墙工作进程实例）是可取的，以最大限度提高各快速缓存保持“热”状态的机会，而不是等待长达 10 倍的时间来访问 RAM。如果单个核心被配置为同时执行 SND/IRQ 和防火墙工作进程功能（这在 2 核防火墙上默认发生），那么每当处理器切换上下文以执行另一功能时，都会发生大量 L2/L3 缓存“未命中”。在缓存未命中的情况下，CPU 必须等待更长时间才能从 RAM 中检索所需的代码和数据，然后才能开始执行。当启用 SMT/超线程时，让单个核心（在 Gaia OS 中显示为两个逻辑核心）尝试执行两种不同的功能也是非常不可取的。

在我遇到的许多性能调优和部署场景中，默认分配给 SND/IRQ 功能的 CPU 核心不足。这些核心在高负载下会持续达到满载，导致发生 RX-DRP，并限制了可到达防火墙工作进程实例的流量量，因此这些实例几乎从不像 SND/IRQ 核心那样繁忙。

## 按核心数量的具体建议

下表包含启用 CoreXL 时的“开箱即用”默认核心分配，以及我部署新 Check Point 防火墙时使用的一般准则。在对现有 Check Point 防火墙进行调优调整的情况下，还提供了防火墙工作进程核心的最小空闲百分比以及相同的建议。请注意，在开放防火墙硬件（例如 Dell 或 HP 服务器）上，如果总核心数超过许可核心数，则出于 CoreXL 目的，它只会“看到”许可核心数，其余核心将不可用。此行为将在即将到来的“CoreXL 许可”部分中更详细地介绍。

### 表 4：推荐核心分配

| 核心总数 | 默认 SND/IRQ 核心 | 默认防火墙工作进程实例 | 最小空闲%：添加 SND/IRQ 核心的防火墙工作进程核心 | 如果 RX-DRP > 0.1% 需重新分配给 SND/IRQ 的核心数 | 新防火墙的目标基线初始配置 |
|---|---|---|---|---|---|
| 2 | 2 | 2 | 启用 CoreXL 时为 2/2，或禁用 CoreXL 时为 1/1 | 启用 CoreXL 时为 2/2，或禁用 CoreXL 时为 1/1 | 启用 CoreXL 时为 2/2，或禁用 CoreXL 时为 1/1 |
| 4 | 1 | 3 | 40% | +1 | 2/2 |
| 6 | 2 | 4 | 35% | +1 | 3/3 |
| 8 | 2 | 6 | 35% | +1 | 3/5 |
| 12 | 2 | 10 | 30% | +2 或 +3* | 4/8 或 5/7* |
| 16 | 2 | 14 | 25% | +2 或 +4** | 4/12 或 6/10** |
| 20 | 2 | 18 | 25% | +2 或 +4** | 4/16 或 6/12** |
| 24-38 | 4 | 20 | 20% | +4 或 +6*** | 8/16+**** |
| 40+ | 4 | 36+ (USFW) | 20% | +6 或 +8**** | 10/30+***** |

* 如果存在 2 个或更多 10Gig+ 接口且防火墙工作进程总空闲率 >45%，则总共重新分配 +3 个核心给 SND/IRQ
** 如果存在 2 个或更多 10Gig+ 接口且防火墙工作进程总空闲率 >40%，则总共重新分配 +4 个核心给 SND/IRQ
*** 如果存在 4 个或更多 10Gig+ 接口且防火墙工作进程总空闲率 >25%，则总共重新分配 +6 个核心给 SND/IRQ
**** 用户空间防火墙 (USFW) 将在 Gaia 内核 3.10 上默认启用

如果防火墙上正在使用 IPv6，则它必须拥有与 IPv4 防火墙工作进程实例分开的专用工作进程实例。请牢记以下准则：

- 如果防火墙上启用了 IPv6，则必须分配至少两个 IPv6 防火墙工作进程实例





- 分配的 IPv6 防火墙工作线程实例数量不能多于 IPv4 防火墙工作线程实例数量

## 特例：2 核心

只有 2 个核心的防火墙，在某种程度上，在 CoreXL 方面处于进退两难的境地。在 2 核心系统上使用 10Gbps 接口（即使可用）绝对不推荐。如上表所示，默认情况下有 2 个核心分配给防火墙工作线程/INSPECT 处理，启用 CoreXL 时，这两个核心也分配给 SND/IRQ 处理。核心功能缺乏专业化会导致大量的 CPU 快速缓存抖动，因为两个可用核心在 SND/IRQ 功能和防火墙工作线程/INSPECT 功能之间来回切换。在这种情况下，我们有两种可选方案：

- 默认：CoreXL 开启，2 个 SND/IRQ，2 个防火墙工作线程
- 选项：CoreXL 关闭，1 个 SND/IRQ，1 个防火墙工作线程

在 2 核心系统上，不可能保持 CoreXL 启用，但将防火墙工作线程实例数量从 2 减少到 1。在 2 核心系统上，关于 CoreXL 的唯二选择是开启或关闭（SecureXL 单独控制）。但是，如果任何接口的 RX-DRP 超过 0.1%，且您的防火墙配置为默认的 2 个 SND/IRQ 实例和 2 个防火墙工作线程/INSPECT 实例，请进行良好的性能和 CPU 利用率测量，使用 cpconfig 命令禁用 CoreXL，重启防火墙，然后再次测量性能。

在 2 核心防火墙上禁用 CoreXL 时，所有 SND/IRQ 处理都集中在 Core 0 上，单个防火墙工作线程实例放置在 Core 1 上。在某些环境中，这将提供显著的性能提升，因为 RX-DRP 速率会远低于 0.1%，这是由于 Core 0 上 CPU 快速缓存命中率大幅提高，因为它现在专门用于 SND/IRQ 处理。但是，干净的数据包传输现在可能会对唯一剩余的防火墙工作线程实例造成更高的负载，尽管它已经摆脱了 CoreXL 的额外开销。

在 2 核心防火墙上，应禁用动态分发器（本章末尾将介绍），因为动态分发器带来的额外开销实际上会因缺乏核心专业化而使性能变差。此外，优先级队列功能（第 12 章将介绍）在 2 核心防火墙上可能无法按预期运行，应保持禁用状态。

如果所有接口的 RX-DRP 百分比低于 0.1%，但在防火墙最繁忙期间防火墙工作线程实例的空闲时间仍低于 50%，请进入后续章节开始优化，希望能增加防火墙工作线程实例的空闲时间，然后再尝试进一步的 CoreXL 调整。

如果禁用 CoreXL 后 RX-DRP 仍超过 0.1%，并且后续章节中的 SecureXL 优化已经执行，这是少数几种增加问题接口的 RX 环缓冲区大小可能有帮助且值得权衡的情况之一。首先使用 clish 命令 `set interface eth0 rx-ringsize X` 将问题接口的环缓冲区大小从默认的 256/512 加倍。不要盲目将其调至最大允许值。

目标是调整环缓冲区大小，使其刚好足以在防火墙最繁忙期间以 <0.1% 的 RX-DRP 速率处理网络负载；随意将缓冲区调至最大实际上会在 SND/IRQ 核心上造成额外开销，并因抖动剧烈波动而损害整体吞吐量。如果增加环缓冲区后 RX-DRP 速率仍超过 0.1%，请再次加倍，依此类推，直到达到最大值。如果您的网卡环缓冲区达到最大大小，而 RX-DRP 速率仍大于 0.1%，很遗憾地通知您，您的防火墙不适合您的环境。您可以在执行 SecureXL 调整后尝试重新开启 CoreXL，但您很可能会得出相同的结论：您的防火墙为所需处理的网络负载超额订阅。是时候为新的防火墙硬件预算做准备了。Check Point cpsizeme 工具在确定需要购买多大的防火墙设备方面非常有帮助。有关更多详细信息，请参见 sk88160：Check Point 性能大小实用工具。

## 特例：4 核心

默认情况下，4 核心防火墙有 1 个核心专门用于 SND/IRQ 处理，3 个核心分配给防火墙工作线程/INSPECT 操作。请注意，核心 0 和 1 执行不同的功能，开箱即会出现 CPU 快速缓存抖动，而核心 2 和 3 仅专门用于防火墙工作线程/INSPECT 操作，运行效率更高。较新 CPU 架构上所有核心共享的 L3 缓存（如果存在）将在一定程度上缓解此问题。

通常在这种配置中，处理 SND/IRQ 的单个核心会迅速不堪重负，并在 3 个防火墙工作线程实例的利用率达到 60% 之前，就开始积累超过 0.1% 的 RX-DRP。核心 0 上处理资源不足基本上限制了防火墙工作线程实例可以接收的数据量，并使其空闲百分比保持较高；它几乎肯定会高于上表中规定的所需最小值。如果一个或多个接口上的 RX-DRP 超过 0.1%，在 4 核心系统上将防火墙工作线程实例数量从 3 减少到 2 是显而易见的选择。相邻的核心 0 和 1 现在仅处理 SND/IRQ 操作就会运行得更高效，并且仍然有 2 个防火墙工作线程实例可用。

在 2/2 分割下，4 核心系统不太可能需要增加 RX 环缓冲区大小（除非防火墙严重过载），但在某些情况下，增加接口环缓冲区大小是合理的。如果您决定增加接口的环缓冲区大小，请先尝试加倍。首先使用 clish 命令 `set interface eth0 rx-ringsize X` 将问题接口的环缓冲区大小从默认的 256/512 加倍。不要盲目将其调至最大允许值。

如果增加环缓冲区后 RX-DRP 速率仍超过 0.1%，请再次加倍，并继续直到达到最大值。如果您的网卡环缓冲区达到最大大小，很遗憾地通知您，您的防火墙可能不适合您的环境，并且可能是时候为新的防火墙硬件预算做准备了。Check Point `cpsizeme` 工具在确定需要购买多大的防火墙设备方面非常有帮助。有关更多详细信息，请参见 sk88160：Check Point 性能大小实用工具。

如果防火墙最繁忙期间剩余防火墙工作线程实例的空闲百分比仍低于 50%，请进入后续章节获取优化步骤，以提高该空闲百分比。

## 6-12 核心建议

此范围内的系统默认情况下有 2 个 SND/IRQ 实例，其余核心分配为防火墙工作线程实例。除非存在 10Gbps 接口或大量以高持续利用率（>90%）运行的 1Gbps 接口，否则默认 CoreXL 设置通常就足够了。但是，如果一个或多个接口上的 RX-DRP 超过 0.1%，建议分配更多核心给 SND/IRQ 处理。一般来说，在 6 个或更多核心的系统上增加 RX 环缓冲区不是个好主意；其他调优途径将提供更好的结果。

## 16-40 核心建议

默认情况下，16-20 核心系统有 2 个核心分配给 SND/IRQ，其余分配为防火墙工作线程实例。24 个或更多核心的系统有 4 个核心分配给 SND/IRQ，其余分配为防火墙工作线程实例。在这个级别处理任何大量网络流量的防火墙几乎总是需要分配更多 SND/IRQ 核心以获得 <0.1% 的 RX-DRP，尤其是当存在大量 10Gbps 或更快接口时。一般来说，在 16 个或更多核心的系统上增加 RX 环缓冲区不是个好主意；其他调优途径应该提供更好的结果。

## 40+ 核心：用户空间防火墙 (USFW)

在使用 Gaia 3.10 内核的防火墙上，存在 40 个或更多核心是导致用户空间防火墙 (USFW) 默认启用的条件之一。





从功能上讲，启用 USFW 的防火墙与未启用 USFW 的防火墙大致类似，但本章和第 12 章中详细说明了一些限制。主要区别在于 Gaia OS 中防火墙工作进程（Firewall Worker instances，也称为内核实例或 INSPECT）的位置。当 USFW 被禁用时（在 R80.20 及更早版本中始终为默认设置），防火墙工作进程作为 fwmod 驱动程序的许多独立实例存在于 Gaia 内核中。防火墙工作进程的 CPU 处理在 top 等各种工具中显示为内核/系统空间中的执行。

但是，当 USFW 启用时，无论配置了多少个防火墙工作进程，Gaia 内核中只加载一份 fwmod 驱动程序副本。防火墙工作进程现在实现为名为 fwk* 的进程，在 Gaia OS 的进程/用户空间中运行，所有 fwk* 进程均由名为 fwk_forker 的进程管理。因此，防火墙工作进程的所有处理在 top 等各种工具中都显示为进程/用户空间中的执行。USFW 本质上是 Check Point 的虚拟系统扩展（VSX）代码，仅定义了一个虚拟系统（VS）。即使启用 USFW，防火墙状态表存储和所有 SecureXL 处理仍位于内核中。

USFW 将防火墙工作进程实现为内核外的 fwk* 进程，从而允许同时使用远超 40 个核心的数量。在 USFW 模式下，从 SND/IRQ 核心接收防火墙工作进程实例现在涉及一次内核外出，与 USFW 禁用且防火墙工作进程作为内核内模块实现相比，这会带来大约 20% 的性能损失。因此，只有在使用 Gaia 内核 3.10 的 R80.30 及更高版本防火墙上，且超出 40 个核心之外可访问的额外核心的处理能力足以抵消 20% 的性能损失时，才应启用 USFW。

## USFW：优点和缺点

通常我不建议更改防火墙上 USFW 的默认状态。如果它是默认自动启用的，Check Point 的测试必定已确定这样做通常会在您的特定防火墙硬件上带来更好的性能。如果您的防火墙默认禁用 USFW，强行启用它将带来大约 20% 的性能损失，但会打开下文描述的一些其他有趣的功能选项。对于存在 32 个或更少核心的防火墙（无论是 32 个物理核心，还是启用了 SMT/超线程的 16 个核心），应禁用 USFW。

如果您的防火墙上存在 32 个或更少核心且 USFW 已启用，我建议在尝试禁用之前先与 Check Point TAC 联系，以确定启用 USFW 的原因，因为 TAC 可以检查您的特定配置并提出良好的建议。有关更新，请参见此处：sk149973：如何在 23900 设备上启用 USFW（用户空间防火墙）。

以下是 USFW 优缺点摘要，供您参考：

### USFW 启用的优点：

- 能够利用超过 40 个核心
- 可以从 cpconfig “实时”调整防火墙工作进程/实例数量，无需重启。参见 sk160872：如何在不重启系统的情况下实时执行 CoreXL 更改
- 可能提高系统的稳定性/可靠性，因为 fwk* 进程中的罕见致命错误和崩溃不会同时导致整个 Gaia 内核崩溃；崩溃的 fwk* 进程可以由 fwk_forker 重新生成
- 可能有更多内核内存可用于在基于内核的状态表中跟踪数百万或数千万个连接

### USFW 启用的缺点：

- 由于所有非加速流量的内核→进程空间切换，存在 20% 的性能损失
- Priority Queues 功能只能在静态模式下使用；实时负载不能用于降低大象/重型流的优先级。如果启用 USFW，也不支持仅 Evaluator 检测大象/重型流。有关处理大象流的这些 USFW 相关限制的更多信息，请参见第 12 章。

### USFW 禁用的优点：

- 除了安全服务器进程空间“跳转”（参见第 11 章）之外的所有处理都高效地在 Gaia 内核中进行
- 提供基于完整负载的 Priority Queues 和大象/重型连接的 Evaluator 检测（在第 12 章中介绍）。

### USFW 禁用的缺点：

- CoreXL 最多可利用 40 个核心
- 防火墙工作进程内核驱动程序中的罕见致命错误会导致整个系统崩溃
- 通过 cpconfig 调整防火墙工作进程/实例数量需要重启

为 40 核心以上启用 USFW 的防火墙分配 10 个 SND/IRQ 核心似乎是一个合理的起点；然而，对于 40 核心以上防火墙可能需要的其他类型特殊调优，几乎没有先例，超出了可扩展平台（型号 41000-64000）现有范围之外，这超出了本书的范围。

## 调整防火墙工作进程实例：cpconfig

调整防火墙工作进程实例数量（这直接影响 SND/IRQ 核心数量）的首选方法是从 CLI 运行 cpconfig 命令。选择 CoreXL 菜单项并输入所需的防火墙工作进程实例数量。任何未分配为防火墙工作进程实例的核心都将自动配置为 SND/IRQ 核心。编号最高的 CPU 核心将自动分配为防火墙工作进程实例，而编号最低的 CPU 核心将分配为 SND/IRQ 核心。以下是在禁用 SMT 的 8 核心防火墙上的示例：

```
[Expert@gw-3900f9:0]# fw ctl affinity -l -r
CPU 0: eth0 eth1
CPU 1:
CPU 2: fw_5
CPU 3: fw_4
CPU 4: fw_3
CPU 5: fw_2
CPU 6: fw_1
CPU 7: fw_0
```

### 图 6-66：查看 SND/IRQ 和防火墙工作进程核心分配

如果未启用 USFW，则任何核心分配更改生效都需要重启防火墙。如果您有防火墙集群，必须将更改核心分配视同版本升级来处理；一次处理一个成员，在新分配下进行测试，然后更改另一个成员的 CoreXL 分配：

### 配置 Check Point CoreXL...

```
CoreXL is currently enabled with 6 IPv4 firewall instances.

+   (1) Change the number of firewall instances
+   (2) Disable Check Point CoreXL
+   (3) Exit
+   Enter your choice (1-3): 1

This machine has 8 CPUs.

Note: All cluster members must have the same number of firewall instances enabled.

How many IPv4 firewall instances would you like to enable (2 to 8) [6]?
```

### 图 6-67：使用 cpconfig 更改防火墙工作进程核心分配

## 调整防火墙工作进程实例：Gaia Web 界面

但是，在某些防火墙上有一种更简单的方法。在防火墙的 Gaia Web 界面中，在 Network Management > Performance Optimization 下，可能会出现以下屏幕：

Network Management > Performance Optimization

设置这些选项以针对不同场景优化设备性能。

### 性能优化

- 针对软件 blade 优化
    最佳软件 blade 性能。大多数核心分配给 CoreXL 实例。如果启用的 blade 超过防火墙 blade 和 VPN blade，请选择此项。
- 针对会话速率优化
    模板连接的最佳会话速率。最多 4 个核心分配给性能包。将应用推荐的多队列接口配置。
- 针对数据包速率和吞吐量优化
    小型或大型数据包加速吞吐量的最佳性能。最多 6 个核心分配给性能包。将应用推荐的多队列接口配置。
- 自定义

### 核心拆分

核心拆分：

2 性能包：6 CoreXL 实例

### 图 6-68：通过 Gaia Web 界面更改核心分配

滑块可用于调整防火墙工作进程实例的数量（如果选择自定义，这里称为“CoreXL 实例”；SND/IRQ 核心在此屏幕上称为“性能包”），它甚至会显示结果数量的



基于此更改，SND/IRQ 核心也是如此！遗憾的是，此屏幕可能并非在所有防火墙型号上都可用；您的防火墙必须至少拥有六个核心 *并且* 至少拥有一个支持 Multi-Queue 的接口，此屏幕才会出现。如果您的防火墙上没有此 Gaia 网页，请改用 `cpconfig`。

## RX-DRP 再探：仍在持续增加？

希望到现在您已通过 `cpconfig` 调整了防火墙工作进程的数量（这一过程几乎肯定会创建更多 SND/IRQ 核心），并且现在有充足的 CPU 资源通过 Multi-Queue 来处理各种网卡的 SoftIRQ。您甚至可能已经在防火墙最繁忙期间实现了所有核心至少 50% 空闲的目标。

假设您的防火墙上所有 SND/IRQ 核心始终保持远高于 50% 的空闲率。但您却做出了一个令人不安的发现：一个或多个接口上的 RX-DRP 计数器仍在递增！更令人震惊的是，RX-DRP 计数器似乎无论何时，无论防火墙及周围网络的利用率如何，都在不断递增！检查有问题接口的 `ethtool -S` 输出，根本没有显示任何丢失、缓冲问题或任何其他类型的错误条件。这怎么可能呢？

本章前面在“RX-DRP 分析与讨论”部分中，我们将 RX-DRP 定义为：

> 当网卡驱动程序 *无法* 或 *不愿意* 将指向其刚从网卡硬件缓冲区接收到的帧的描述符放入 RX 环形缓冲区时，RX-DRP 计数器会递增。

本章前面已经相当详尽地讨论了方程中“无法”的部分；即 RX 环形缓冲区已满，SoftIRQ 处理未能及时清空。现在是时候讨论“不愿意”的部分了。回顾“帧的生平：一毫秒”中的第 3 阶段：

第 3 阶段：网卡内核驱动程序开始处理硬件中断，从网卡硬件缓冲区检索帧，并对帧进行各种完整性检查。如果帧通过检查，它会将帧放入主机 RAM 内存中一个称为“接收套接字缓冲区”的保留区域。

您可能怀疑，帧上的所谓“完整性检查”出于某种原因失败了，帧被丢弃，因此 RX-DRP 递增。在这种情况下，究竟什么构成“完整性检查”？您可能猜测帧本身带有 CRC 或帧错误而损坏，但并非如此！这种情况在第二章讨论的 RX-ERR 计数器中有所体现，而不是 RX-DRP。导致 RX-DRP 的帧完整性检查失败主要有两个原因：接收到的帧携带了未知或不需要的协议类型，或者以不当方式从网络接收 VLAN 标记的流量。让我们详细探讨每种情况，以及如何确定您的网络中是否存在这些情况。

## RX-DRP 罪魁祸首 1：未知或不需要的协议类型

每个以太网帧中都有一个名为“EtherType”的头部字段。该字段指定以太网帧所携带的 OSI 第 3 层协议。该头部字段的一个非常常见的值是 0x0800，表示帧正在携带互联网协议第 4 版（IPv4）数据包。请查看“帧的生平：一毫秒”第 6 阶段的摘录：

第 6 阶段：稍后 CPU 开始 SoftIRQ 处理并查看环形缓冲区。如果存在描述符，CPU 会从关联的接收套接字缓冲区检索帧，清除环形缓冲区中引用该帧的描述符，并将帧发送给所有“注册接收器”，即 SecureXL 加速驱动程序。如果当前正在运行 tcpdump 捕获，libpcap 在这种情况下也会是“注册接收器”并获取帧的副本。SoftIRQ 处理将持续进行，直到所有环形缓冲区完全清空，或达到各种数据包计数或时间限制。

在硬件中断处理期间，网卡驱动程序会检查 EtherType 字段，并验证帧头部中指定的协议是否存在“注册接收器”。如果不存在，帧会被丢弃，RX-DRP 递增。

示例：一个以太网帧到达，其 EtherType 为 0x86dd，表示以太网帧中存在 IPv6。如果防火墙上未启用 IPv6（默认情况下处于关闭状态），网卡驱动程序会丢弃该帧，RX-DRP 递增。现实世界中还有哪些其他协议已知会导致这种效果？让我们看看您可能看到的一些其他可能的“流氓”EtherType 的简要示例，这绝非完整列表：

- Appletalk (0x809b)
- IPX (0x8137 或 0x8138)
- 以太网流量控制 (0x8808) 如果禁用了网卡流量控制
- 巨帧 (0x8870) 如果防火墙未配置为处理巨帧

丢弃这些没有“注册接收器”的协议确实会在硬件中断处理期间对防火墙造成非常小的开销，但除非以这种方式丢弃的帧数超过所有入站数据包的 0.1%，否则您可能不必过于担心。确认缺乏注册接收器是 RX-DRP 原因的一个简单方法是执行以下测试：

- 1. 在 SSH 或终端窗口中，运行 `watch -d netstat -ni` 并确认 RX-DRP（在接口上）持续递增。
- 2. 在第二个 SSH 会话中，运行 `tcpdump -ni (interface) host 1.1.1.1`

只要 `tcpdump` 仍在运行，该接口上 RX-DRP 的近乎持续递增是否会突然停止，并在停止 `tcpdump` 时恢复？如果是，缺乏注册接收器确实是 RX-DRP 的原因。指定的过滤表达式（在我们的示例中为 host 1.1.1.1）实际上并不重要，因为 libpcap 会代表运行中的 tcpdump 注册以接收所有协议，然后根据提供的 tcpdump 表达式过滤数据包。只要 tcpdump 在运行，基本上就存在一个针对所有内容的注册接收器。

但是我们如何找出这些“流氓”协议是什么，更重要的是，弄清楚它们来自哪里？运行此 tcpdump 命令以显示基于 EtherType 头部字段不携带 IPv4 流量或 ARP 流量的每个帧：

```
tcpdump -c100 -eni (iface) not ether proto 0x0800 \
and not ether proto 0x0806 and not stp
```

（注意命令第 1 行末尾的 '\' 是反斜杠，允许我们将同一命令继续到新行）

## RX-DRP 罪魁祸首 2：意外或无效的 VLAN 标记

以下三种情况也会导致接口上的 RX-DRP 递增：

- 1. 防火墙接口未配置 802.1q VLAN 标记（它只是使用直接分配的 IP 地址，没有子接口），但正在从交换机接收 VLAN 标记的帧。任何标记的帧都会被丢弃，RX-DRP 递增。
- 2. 防火墙接口通过子接口为已知数量的 VLAN 标记配置了 802.1q VLAN 标记；但也正在引用未知 VLAN 标记的标记流量。这些帧会被丢弃，RX-DRP 递增。
- 3. 防火墙接口通过子接口为已知数量的 VLAN 标记配置了 802.1q VLAN 标记，但也正在接收未标记的流量（可能来自“原生”VLAN），并且主/未标记物理防火墙接口未设置 IP 地址配置。这些未标记的帧会被丢弃，RX-DRP 递增。

不用说，这些情况表明网络配置错误；连接到防火墙的交换机未正确修剪 VLAN 流量。使用各种 tcpdump 调用，我们可以确定存在的无效帧的 EtherType 及其来源。

如果您怀疑存在情况 #1，请运行：

```
tcpdump -c100 -eni (iface) vlan
```

这将显示所有 VLAN 标记的帧（本不应该到达），以及将它们发送到防火墙的设备的源 MAC 地址。

如果您怀疑存在情况 #2，tcpdump 语法会稍微复杂一些，因为 tcpdump 处理多个 vlan 表达式存在一个特性。首先，您需要确定防火墙在问题接口上正确配置为接收的 VLAN 标记列表。这可以通过 ifconfig -a 命令或从 Gaia Web 界面轻松完成。假设某个接口的有效 VLAN 标记确定为 4、8 和 96。要查看所有其他可能不当到达的 VLAN 标记，您可能会认为此命令可以解决问题：

```
tcpdump -c 100 -eni (iface) vlan and not vlan 4 \
and not vlan 8 and not vlan 96
```

（注意命令第 1 行末尾的 '\' 是反斜杠，允许我们将同一命令继续到新行）

由于 tcpdump 处理多个 vlan 表达式的上述特性，这将无法按预期工作。然而，以下命令将有效，并显示与所有 VLAN 标记相关的流量，但已知有效的标记除外（在我们的示例中为 4、8 和 96）：

```
tcpdump -c 100 -eni (iface) vlan and not \
"(ether[14:2]&0x0fff = 4 or ether[14:2]&0x0fff = 8 \
or ether[14:2]&0x0fff = 96)"
```



(注意命令第1行末尾的`\`是反斜杠，它允许我们将同一命令继续在新一行上)

这将显示所有携带意外VLAN标签（本不应首先到达）的帧，以及将其发送到防火墙的设备的源MAC地址。

如果怀疑存在情况#3，请运行以下命令，该命令将显示所有未标记的流量（本不应首先到达）：

```
tcpdump -c 100 -eni (iface) not vlan
```

再次强调，本节描述的情况实际上不应该对防火墙性能产生多大影响（除非此类流氓流量的数量极其过度），但为了完整性起见而包含在内，并进一步说明为什么在大多数真实环境中我们不一定期望RX-DRP始终为零。

## CoreXL 许可

如果您购买了带有X个核心的Check Point防火墙设备，它会自动附带一个允许您配置最多X个防火墙工作进程的许可证。您可以随意为防火墙工作进程实例和/或SND/IRQ核心分配这X个核心。如果您的防火墙是开放硬件（Dell服务器、HP服务器等），您应该购买与系统中物理核心数量匹配的Check Point核心许可证。

例如，如果您购买了带有8个物理核心的开放硬件防火墙系统，但只从Check Point购买了2核心许可证，则只有2个核心可用于分配给防火墙工作进程和SND/IRQ处理。默认情况下，将有2个SND/IRQ实例和2个防火墙工作进程实例在相同的2个物理核心上运行，这是仅有2个物理核心的系统上的默认配置。在这种情况下，核心0和1将承受100%的负载，而剩余的六个核心将相对空闲。不用说，由于CPU快速缓存抖动，这2个许可核心很容易被压垮，并严重影响防火墙的整体性能。我们如何查看防火墙许可了多少个核心？

运行命令 fw ctl get int fwlic_num_of_allowed_cores。

为完全许可的8核心系统提供了示例输出：

```
[Expert@fwr8010:0]# fw ctl get int fwlic_num_of_allowed_cores
fwlic_num_of_allowed_cores = 8
```

## 图6-69：检查CoreXL许可状态

您也可以运行 cplic print。对于开放防火墙硬件许可证，请在输出中查找“CPSG-C-XX-U”；XX表示您的防火墙许可的核心数量：

```
[Expert@firewall:0]# cplic print
Host Expiration Features
______ 2.251 16Apr2015 CPSG-C-3-U CPSB-FW CPSB-VPN
CPSB-IPSA CPSB-DLP CPSB-SSLVPN-U CPSB-IA CPSB-ADNC CPSBG-VSX-25S CPSB-SWB CPSB-IPS CPSB-AV CPSB-URLF CPSB-ASPM CPSB-APCL CPSB-ABOT-L CK-
```

## 图6-70：许可为8个核心的开放硬件防火墙示例

对于大多数Check Point设备，您将看到：CPAP-SGXXXX，其中XXXX表示型号编号，该型号具有已知的核心数量：

```
[Expert@firewall]# cplic print
Host Expiration Features
______ 48.10 never CPAP-SG460X CPSB-FW CPSB-M-C-2
CPSB-VPN CPSB-NPM CPSB-LOGS CPSB-IA CPSB-SSLVPN-5 CPSB-ADNC CPSB-ASPM CPSB-IPS-S1 CPSB-URLF CPSB-APCL-S1 CPSB-AV CK-
```

## 图6-71：许可为2个核心的Check Point 4600设备示例

在运行中的防火墙上，您可以执行 `grep -c ^processor /proc/cpuinfo` 命令以查看存在的总核心数。但是，如果您想购买新的Check Point防火墙设备呢？您如何了解它有多少个核心？Check Point不发布其设备的硬件规格，但知名Check Point专家Tobias Lachmann编制了一份所有Check Point防火墙设备型号的用户报告核心规格列表。虽然Tobias不再维护此列表，但Oliver Fink已通过以下网址接管了它：https://lwf.fink.sk/category/security。

## 试用许可“核心拥挤”

这个问题可以用一张命运多舛的截图非常简洁地总结：

```
[Expert@fw:0]# fw ctl affinity -l -r
CPU 0: fw3
CPU 1: eth0 eth1 fw_2
CPU 2: fw_1 fw_5
CPU 3: fw_0 fw_4
All: fw_0 fw_2 vpn_d cpsat_monitor fwn fgd50 mpdaemon rad ir
The current license permits the use of CPUs 0, 1, 2, 3 only.
```

图6-72：显示许可“核心拥挤”影响的示例

什么鬼？我们可以看到总共有4个处理核心，但却有六个防火墙工作进程散落各处。但是它是怎么变成这样的呢？利用我们之前介绍的命令进行进一步调查可以有所帮助：

```
[Expert@fw:0]# grep -c ^processor /proc/cpuinfo
```

```
[Expert@fw:0]# fw ctl get int fwlic_num_of_allowed_cores
fwlic_num_of_allowed_cores = 4
```

## 图6-73：诊断许可“核心拥挤”

哎呀。这种情况可能发生在开放硬件防火墙上，其物理核心数量多于永久许可的核心数量。首次配置此示例防火墙时，它使用的是内置的15天试用期许可证，该许可证允许CoreXL使用不限数量的核心。由于总共有8个核心，因此在试用许可证下最初设置了默认分配的2个SND/IRQ核心和6个防火墙工作进程实例。但是，一旦应用了仅4个核心的永久许可证并重新启动防火墙，仍然分配了2个SND/IRQ和6个防火墙工作进程实例，并且它们全部被“挤压”到了上述命令输出所示的4个允许核心上。SND/IRQ和防火墙工作进程功能互相抢占，在某些情况下，不同的防火墙工作进程还在为同一个核心而争夺！不用说，CPU快速缓存将被无情地抖动，防火墙的整体性能将极其糟糕。

如果使用开放硬件防火墙，可能可以通过BIOS更改呈现给Gaia硬件的每个CPU的核心数量。如果在服务器BIOS中可行，请配置每个CPU适当的核心数量，使底层硬件呈现的核心总数与许可的核心总数匹配。

要纠正上述示例中描述的特定情况：运行 cpconfig，分配3个防火墙工作进程实例，然后重新启动防火墙。但是，即使执行此步骤后，正如您所料，剩余的4个未许可核心将几乎不做任何工作，而4个许可核心被迫承担全部流量负载；核心许可限制由Check Point代码主动强制执行。除非应用了错误的许可证，否则这种情况绝不应该发生在Check Point防火墙设备上，因为设备捆绑的许可证始终允许与实际物理核心相同数量的核心。有关此主题的更多阅读，请参见：sk122757。CoreXL实例之间的错误FW实例分配。

## 动态分发器

动态分发器始终处于活动状态，在SND/IRQ核心上执行，并决定哪个防火墙工作进程实例应接收新连接。动态分发器在R80.10+防火墙上默认启用。使用命令 fw ctl multik dynamic_dispatching get_mode 检查动态分发器的状态，它应该处于启用状态，并且您几乎肯定希望它保持这样。

动态分发器不再仅使用源IP和目标IP地址的哈希来为新连接做出此决定（这是R77.30及更早版本的默认设置），而是不断测量所有防火墙工作进程实例的CPU负载，并将新连接分配给负载最轻的防火墙工作进程实例。请注意，动态分发器仅在防火墙工作进程实例之间平衡负载；此功能不在各种SND/IRQ核心之间平衡或分配负载。多队列使SND/IRQ核心之间的负载保持相对平衡。

动态分发器对SND/IRQ核心造成的性能开销非常小，因为SND/IRQ核心执行的负载测量和新连接动态分配比旧的哈希方法更复杂。动态分发器功能默认启用，始终处于活动状态，并试图在所有防火墙工作进程实例之间平衡负载，无论防火墙的总体利用率如何。有关动态分发器的最新信息，请参见：sk105261：R77.30 / R80.10及更高版本中的CoreXL动态分发器。

## 动态分发器限制

动态分发器在处理所谓的“大象流”（又称“重型”连接）方面能力有限，后者是指单个连接以高速发送大量数据。与任何单个连接（包括大象流）关联的所有数据包必须由同一个防火墙工作进程实例处理，以避免潜在的乱序数据包传输。第12章将探讨此情况及应对措施。





如前所述，在本章中，2核防火墙上应禁用动态分发器，因为动态分发器带来的额外开销实际上会使整体防火墙性能变差。

虽然罕见，但过去曾出现过动态分发器导致防火墙上某些功能或特性出现问题的情况，例如 HTTPS 检查。由于完全禁用动态分发器的后果非常严重，Check Point 引入了一种机制，可为特定端口和服务选择性地绕过动态分发器。有关此绕过机制的更多信息，请参见此处：sk108894: 当 HTTPS 检查和 CoreXL 动态分发器均启用时，连接不受信任网站的困难。

## CoreXL & 多队列：关键点

- 为实现最大性能，应同时启用 CoreXL 和 SecureXL。
- 所有防火墙接口的接口 RX-DRP 速率应目标设为 <0.1%（非零）。
- 仅在非常特定的情况下才应增加网络接口环形缓冲区大小，以避免缓冲区膨胀。
- 在 Gaia 内核 3.10 中，多队列默认在所有接口上启用，管理接口除外。
- 将核心功能分配给相邻核心对有助于最大化 CPU 快速缓存。
- 你选择分配的防火墙工作器实例数量（CoreXL“拆分”）是你将做出的最重要的防火墙调优决策之一。
- 在实际环境中，较大型防火墙上的默认核心分配拆分几乎总是需要更改，尤其是当存在大量 10Gbps+ 接口时。
- 用户空间防火墙 (USFW) 允许防火墙利用超过 40 个核心用于 CoreXL，并将防火墙工作器实现为进程而非内核模块。
- RX-DRP 计数器可能因周围网络配置错误而递增，通常是错误接收 802.1Q VLAN 标记流量或未知第 3 层协议。
- 在开放防火墙硬件上为 CoreXL 授权的核心数少于物理存在的核心数，可能导致防火墙工作器实例出现影响性能的“挤压”。
- 动态分发器默认启用，并将新连接定向到负载最轻的防火墙工作器实例。

# 第 7 章
SecureXL 吞吐量加速 & SMT

> 速度是一项巨大的资产；但当它与敏捷性结合时，价值更大——两者有很大区别。
>
> - 泰·科布

## 背景

SecureXL。向经验丰富的 Check Point 防火墙管理员提及这个术语，你可能会看到他们脸上露出痛苦的苦笑。进一步询问，你可能会听到几个关于 SecureXL 功能在防火墙切换或升级期间引起问题的故事。问题出在一种令人生畏的“旧版”企业应用程序上，这些应用程序至关重要，但已非常古旧，以至于你组织中没有人完全理解它，或者坦率地说，甚至不想碰它。SecureXL 确实名副其实地以引起晦涩问题而闻名，这些问题只能通过禁用 SecureXL 来解决。我本人多次经历过，并能清晰地记得在彻夜排查问题后沮丧地不得不禁用它的无数次。

然而，随着 SecureXL 多年来的发展，它在 R77.XX 代码分支中成熟到这样一个地步：出于应用程序兼容性而禁用 SecureXL 的需求开始变得罕见。哦，当然，仍然偶尔会出现 SecureXL 被证明与某些旧版应用程序或奇怪的流量流不兼容的情况。但是在大多数情况下，SecureXL 可以按 IP 地址或端口号选择性地禁用，如 sk104468：如何为特定 IP 地址禁用 SecureXL 中所述，而不需要使用 fwaccel off 完全禁用 SecureXL。

但是，即使 Check Point 管理员对 SecureXL 在 R80.10 及更早版本中的稳定性和可靠性感到欣喜，而这是 Check Point 多年辛勤工作的结果，SecureXL 原始实现中各种长期存在的限制开始变得越来越麻烦。这些限制包括：

- 当防火墙上配置多达六个 SND/IRQ 核心时，观察到整体 SND/IRQ 性能大约呈线性增加。但是，当添加超过六个 SND/IRQ 核心时，如此多 SND/IRQ 核心之间的锁定和协调开销开始造成影响，影响了防火墙性能。
- SecureXL 完全无法处理分片的 IP 数据包或头部携带 IP 选项的 IP 数据包，这些数据包始终走 F2F/慢路径。
- Linux 内核内存限制阻止超过 40 个核心用于防火墙上的流量检查，即使防火墙硬件上可用超过 40 个核心。
- 当今大多数防火墙上通常启用的典型“深度检查”模块（即应用程序控制、URLF、威胁防御），通常只有很少的流量可以被 SecureXL 完全加速，大多数流量最终至少进入中等路径 (PXL)。
- 使用 fw monitor 实用程序获取完整的数据包捕获是不可能的，除非通过运行 fwaccel off 然后 fwaccel on 完全禁用 SecureXL，或为要捕获的 IP 地址选择性地禁用 SecureXL。在启用 SecureXL 的情况下可以使用 tcpdump 成功捕获数据包，但在所有情况下并非万无一失。
- 每次向防火墙安装策略时，SecureXL 都会自动重启以重建其自身的连接状态表。此要求会导致延迟大幅激增，在防火墙已严重过载的情况下，还会导致丢包。

很明显，需要一种新的 SecureXL 实现来跟上防火墙规模扩大和流量流量变重的安全检查需求。R80.20 版本引入了一种新的 SecureXL 实现，解决了所有这些长期存在的限制以及许多其他限制。但是，对 Check Point 防火墙操作中如此基本的元素进行任何重大更改，都可能带来陡峭的学习曲线，并伴随新问题和行为变化的潜在可能性。

请记住本书中陈述的目标，即绝大多数站点的最佳解决方案：

启用 CoreXL，并分配足够数量的处理核心给 SND/IRQ，使得所有接口上的 RX-DRP 速率低于 0.1%。所有接口的 RX 环形缓冲区设置为默认值。启用 SecureXL，并结合多队列管理所有接口的接口亲和性。在防火墙最繁忙的期间，所有 CPU 都显示至少 50% 的空闲。

即使在 R80.20+ 中 SecureXL 发生翻天覆地的变化，这一目标也未改变。事实上，R80.20+ 中 SecureXL 更有趣的行为变化之一是，SecureXL 不能永久关闭。是的，你没看错；SecureXL 是防火墙检查过程固有的，在 R80.20+ 中无法永久关闭。运行 fwaccel off 将禁用任何新连接的加速，但任何已加速的现有连接（包括 VPN 隧道）将保持加速。

如上一章所述，在 Gaia 内核 3.10 上，多队列默认对所有防火墙接口（管理接口除外）启用。因此，配置手动接口亲和性不是一条可取的路径，因为它会在配置中引入额外的复杂性，其他防火墙管理员（或像我这样的顾问）可能会因此绊倒。

## 探索

问题：SecureXL 是否启用？启用了哪些类型的模板？

```
fwaccel stat
```

问题：各种处理路径中的流量分布如何？（忽略“加速/连接/总连接”，因为此计数器用于 SecureXL 接受模板）
fwaccel stats -s

问题：是否启用了 SMT/超线程？
/sbin/cpuinfo

问题：是否有任何 IP 地址被专门排除在 SecureXL 加速之外？
fw tab -t f2f_addresses

问题：是否有任何连接被 SecureXL 强制进行加速处理？
（注意：如果未加载所需的 Jumbo HFA 以支持此功能，可能会收到错误）
fw ctl fast_accel show_state
fw ctl fast_accel show_table

## 检查手动接口亲和性

在 R80.10 及更早版本中禁用 SecureXL 时你可能配置的任何手动接口亲和性设置都将被忽略，因为无论你是否愿意，SecureXL 在 R80.20 中都将启用，因此我们首先需要在此领域进行一些探索。

检查之前使用 sim affinity -s 设置的任何手动接口亲和性，方法是运行命令文件
$PPKDIR/boot/modules/sim_aff.conf。如果命令返回“没有此类文件或目录”，则未设置手动接口亲和性，接口亲和性由 SecureXL 直接管理。但是，如果命令返回“ASCII 文本”，则以前已通过 sim affinity -s 命令配置了手动接口亲和性。你将希望使用 sim affinity -a 命令（它会删除上述 sim_aff.conf 文件）将接口亲和性控制权交还给 SecureXL。在 R80.10 及更早版本中，接口亲和性的管理由一项称为“自动接口亲和性”的功能处理。这包括执行



command sim affinity -c every 60 seconds 来自 CPD 作业调度器（可通过 cpd_sched_config print 查看）。但是在 R80.20 及更高版本中，未启用 Multi-Queue 的接口亲和性的动态调整由 SecureXL 直接处理。

另一个需要检查的文件是 $FWDIR/conf/fwaffinity.conf。如果您看到的唯一非注释行是 i default auto 或 n temain 1 0，如下所示，则没有手动亲和性：

```
[Expert@fw0:0]# cat $FWDIR/conf/fwaffinity.conf
# Process / Interface Affinity Settings
# ---------------------------------------
#
# Each line should contain:
# 1. A type - 1 character. "i" for interface, "n" for
#    process name, "k" for kernel instance.
# 2. An ID - interface name, process name, or kernel instance number.
#
#  a. For interfaces, you can also write "default", and
#    the setting would apply to any interface not
#    mentioned in the file.
# 3. The desired affinity. Either:
#    a. One or more CPU numbers.
#    b. "all" - all CPUs are eligible.
#    c. "ignore" - do nothing for this entry.
#    d. "auto" - use any free CPU. A free CPU is one that
#    doesn't appear in any line in this file,
#    and doesn't run a worker thread.
#
n temain 1 0
OR
i default auto
[Expert@fw0:0]#
```

图 7-74: 在 fwaffinity.conf 文件中检查手动接口亲和性

如果您在此处看到任何其他非注释行，则需要确定最初为何在您的环境中定义了手动亲和性，并可能将其删除。

由于在 R80.20+ 中需要使用 SecureXL，我们将简要介绍 SecureXL。它有什么作用，以及如何提高防火墙性能？接下来，我们将讨论如何使用 SecureXL 优化防火墙性能，以便显著降低防火墙工作器实例上的处理器负载。在官方 Check Point 文档中，SecureXL 有时也被称为“性能包”或“快速路径”。

## SecureXL 简介

SecureXL 有两个相关但独立的功能：

- **吞吐量加速**（又称**数据包加速**）：通过高度优化的加速路径（SXL）执行某些安全处理，从而降低 CPU 占用，进而提高防火墙的整体吞吐能力。

- **会话速率加速**（又称**连接速率加速**）：在尝试为新连接查找匹配的网络策略层规则时，使用“接受模板”来降低防火墙工作器实例上的 CPU 占用。SecureXL 的这部分内容将在第 8 章中介绍。

在几乎所有 Check Point 防火墙设备型号中（包括整个 26000 系列），SecureXL 仅作为一种名为加速层（或加速路径）的高度优化软件内核驱动程序存在，该驱动程序运行在所有指定用于 SND/IRQ 处理的核心上。防火墙工作器实例在大多数其他路径中处理更密集的安全检查功能（即深度检查）。我们将在本章后面介绍所有处理路径。

SecureXL 吞吐量加速和 SecureXL 会话速率加速是两个独立的功能，但经常被混淆；运行 fwaccel stats -s 等命令时，很容易搞不清楚每个计数器指的是哪个功能：

```
[Expert@gw-34149f:0]# fwaccel stats -s
Accelerated conns/Total conns :
Accelerated pkts/Total pkts : 0/6403 (0%)
F2Fed pkts/Total pkts : 6403/6403 (100%)
F2V pkts/Total pkts : 0/6403 (0%)
CPASXL pkts/Total pkts : 0/6403 (0%)
PSLXL pkts/Total pkts : 0/6403 (0%)
QOS inbound pkts/Total pkts : 0/6403 (0%)
QOS outbound pkts/Total pkts : 0/6403 (0%)
Corrected pkts/Total pkts : 0/6403 (0%)
```

图 7-75: 使用 fwaccel stats -s 查看 SecureXL 加速统计信息

仅包含字符串 Total pkts 的行指的是由 SecureXL 吞吐量加速处理的数据包。唯一包含 Total conns 的行仅指由 SecureXL 会话速率加速处理的数据包，该内容将在第 8 章中介绍。我们用于查询 SecureXL 状态的大多数命令始终会报告 SecureXL 两个功能的信息；在进行 SecureXL 调优时，非常重要的一点是不要查看输出的错误部分。

在实际环境中，SecureXL 吞吐量加速往往能带来防火墙调优中可提取的大部分性能收益，因此将首先介绍。SecureXL 会话速率加速也肯定能带来一些收益，尤其是在安全或 NAT 策略极大的情况下。SecureXL 会话速率加速将在第 8 章中介绍。

## 吞吐量加速

本质上，吞吐量加速允许跨越防火墙的“快捷路径”（从而使用更少的 CPU 资源）来处理穿过防火墙的流量。这绝不会以任何方式降低防火墙检查的安全性，而只是处理某些流量的一种更高效方式。在 R80.20+ 中有八种不同的处理路径可用（在 R80.10 及更早版本中只有三种）。

### 处理路径

在实际环境中，正确调优数据包/吞吐量加速往往能在优化工作中带来最大的“投入产出比”。虽然会话速率加速可以帮助避免连接开始时（例如 TCP 三次握手开始时）计算开销昂贵的规则基查找，但吞吐量加速有助于加速实际承载数据的连接所关联的数据包。即使在这里的性能调优带来微小收益，当涉及数百万个数据包时，也会累积为真实且可衡量的改进。

让我们仔细查看 fwaccel stats -s 命令输出，并关注与数据包/吞吐量加速相关的字段。（暂时忽略 Accelerated conns/Total conns: 行；它与将在第 8 章中介绍的 SecureXL 会话加速相关）：

```
# fwaccel stats -s
Accelerated conns/Total conns : 
Accelerated pkts/Total pkts : 136554781/718363041 (18%)
F2Fed pkts/Total pkts : 444455209/718363041 (62%)
F2V pkts/Total pkts : 527321342/718363041 (73%)
CPASXL pkts/Total pkts : 9670809/718363041 (1%)
PSLXL pkts/Total pkts : 126683179/718363041 (17%)
QOS inbound pkts/Total pkts : 0/718363041 (0%)
QOS outbound pkts/Total pkts : 0/718363041 (0%)
Corrected pkts/Total pkts : 0/718363041 (0%)
```

图 7-76: 使用 fwaccel stats -s 查看 SecureXL 加速统计信息

### 加速数据包/总数据包 (SXL)

此值显示了通过上一节讨论的吞吐量加速，有多少数据包能够在加速路径（SXL 路径）中进行处理。这是可能的最高效处理路径，并在 SND/IRQ 核心上发生。百分比越高越好；数据包加速率达到 30% 或更高是可以接受的，50% 或更高是理想的。以这种方式处理的数据包能够以最少的处理“快捷”穿过防火墙，并且根本不直接涉及防火墙工作器实例或 Gaia IP 路由。

### F2Fed 数据包/总数据包

此值显示了有多少数据包必须转发到防火墙工作器实例上的防火墙路径，并且根本无法加速。F2F 是防火墙上效率最低的路径，并在防火墙工作器实例上处理。通常我们希望此百分比尽可能低，并为此进行调优调整是值得的。F2F 低于 20% 是一个合理的目标，低于 10% 是理想的。在 R80.20+ 中，倾向于在此路径中处理的唯一流量是防火墙自身接口的管理流量、非加速连接的规则基查找，以及出于某种原因无法在其他路径中处理的任何其他异常流量。

请注意，如果在 ClusterXL HA 集群的备用成员上运行 fwaccel stats -s 命令，您很可能会看到报告的 F2F 百分比为 100%！不要惊慌。这完全正常且是预期的，因为备用成员不转发任何流量，因此所有流量均来自防火墙自身的接口（即未进行路由/转发），这类流量永远不会被 SecureXL 加速，它始终走 F2F 路径。通过从活动成员同步连接学习的连接，在备用成员上永远不会卸载到 SecureXL。

### F2V 数据包/总数据包

F2V 代表“转发到虚拟机”，是 R80.20+ 中的新路径。在此路径中计数的数据包原本属于完全加速且在 SXL 路径中处理的现有连接。但是，加速连接中发生了需要重新进行规则基查找的事件；为此，SecureXL 将连接“上送”到 F2V 路径以获取规则基查找结果；完成后，连接会“重新注入”回 SecureXL，连接的完全加速处理在 SXL 路径中恢复。使用 F2V 路径的最常见情况是防火墙上发生策略安装，且 SecureXL 需要将其自身的连接表与新安装的策略进行“重新匹配”，以确保任何现有连接仍然被新安装的策略允许。

在 R80.20 之前的版本中，每次将策略重新安装到防火墙时，SecureXL 都必须停止并重新启动，以便 SecureXL 可以使用所有仍然获得授权并由新安装的策略重新匹配的连接来重新填充其连接表。R80.20+ 中的 F2V 路径允许 SecureXL 更新其连接表，而无需完全重新启动 SecureXL，这在 R80.10 及更早版本的策略安装期间会造成大量数据包延迟（有时甚至会导致数据包丢失）。F2V 路径有助于在防火墙上尽可能保持流量加速，通常不是需要通过调优调整来避免的路径。





### CPASXL pkts/Total pkts

CPASXL 代表“Check Point Active Streaming”；CPAS 是 R80.10 及更早版本中 F2F 路径的一部分。此计数器显示有多少个数据包必须转发到防火墙工作线程以实现需要主动流式传输数据包的功能；主动流式传输能够在检查过程中分解和重构数据包流，类似于透明代理的过程。一些需要 CPAS 的功能包括向最终用户发送任何类型的“错误页面”、HTTPS 检查、VoIP 检查、DLP 以及性能影响为“关键”的 IPS 防护。在 CPASXL 路径中处理的流量会带来仅次于 F2F 路径的高处理开销，应通过调整优化尽可能降低。CPASXL 低于 30% 是合理的目标，低于 10% 是理想的。本路径的优化策略在第 11 章中介绍。

### PSLXL pkts/Total pkts

PSLXL 代表“Packet Streaming Layer”并实现 Check Point 被动流式检查。与 CPASXL 不同，在 PSLXL 路径中处理的流量无法被防火墙分解和重构；数据包检查完全是“被动”的，可采取的唯一操作是允许或拒绝检查流中的完整数据包。此计数器显示有多少个数据包无法由加速路径完全处理，但不需要使用 F2F 或 CPASXL 路径。PSLXL 也称为中等路径，通常用于检查 IPS 签名的流量，但也涉及防火墙功能应用程序控制/URL 过滤以及各种威胁防护模块。PSLXL 处理在防火墙工作线程实例上进行。

在启用典型模块的大多数现代防火墙上，绝大多数流量倾向于聚集在 PSLXL 路径中。在大多数情况下，此路径无法在很大程度上避免，但可以通过第 8 章和第 10 章介绍的各种调优技术优化此路径中的 CPU 消耗。

### QOS inbound & outbound pkts/Total pkts

这两条路径实现了服务质量 (QoS) 模块，在 R80.10 及更早版本中称为 QXL 路径。除非在防火墙上启用了 QoS 模块，否则这些计数器始终显示零值。请注意，与 R80.10 及更早版本不同，在 R80.20+ 中启用 QoS 模块不会强制将所有穿过防火墙的流量都导入 F2F 路径；SecureXL 现在可以在检查在 SXL 路径中完全加速的流量时直接强制执行 QoS。因此，QoS 可以在 R80.20+ 中作为一种有效工具使用，而不会像在 R80.10 及更早版本中那样对防火墙造成显著增加的开销。

### Corrected pkts/Total pkts

这是 R80.20+ 中的新路径，除非存在基于硬件的加速卡，否则始终为零。

## R80.10 与 R80.20+ 中 SecureXL 的重大变化

让我们先从这个表格开始，该表格显示了 R80.20+ 中可用的八条处理路径、它们的性能排名（1=最高性能，6=最低性能）、处理所在的核心类型，以及与 R80.10 及更早版本中三条处理路径的比较：

### 表 5：处理路径比较：R80.10 vs. R80.20+

| R80.10 路径名称 | R80.20+ 路径名称 | 性能排名 | 核心类型 |
|---|---|---|---|
| 加速数据包 (SXL) | 加速数据包 (SXL) | 1 | SND/IRQ |
| 中等路径 (PXL) | 被动流式 (PSLXL) | 3 | 防火墙工作线程 |
| 防火墙路径/“慢路径” (F2F) | 防火墙路径 (F2F) | 6 | 防火墙工作线程 |
| | 转发到 VM (F2V) | 2 | |
| | 主动流式 (CPASXL) | 5 | |
| QoS (QXL) | QoS 入站 | 4 | 防火墙工作线程 & SND/IRQ** |
| | QoS 出站 | | |
| 不适用 | 更正*** | 不适用 | SND/IRQ |

** 在 R80.20+ 中，QoS 模块强制执行可以由 SecureXL 在 SXL 路径中处理，并且不再妨碍受 QoS 约束的流量被完全加速  
*** 除非存在硬件加速卡，否则始终为零

## R80.20+ 核心类型职责

在检查防火墙的 CPU 使用率时，我们可能会注意到指定为 SND/IRQ 的核心与处理防火墙工作线程实例的核心之间 CPU 利用率存在严重不平衡。如上一章所讨论，这通常会决定 CoreXL 分割的调整，这通常意味着增加更多 SND/IRQ 核心的同时减少防火墙工作线程实例的数量。但在根据不平衡的 CPU 负载进行该分割调整之前，您可能有一个挥之不去的问题：饱和的核心类型上发生了什么？仅仅了解两种核心类型（SND/IRQ 与防火墙工作线程）之间执行的不同任务，就能在很大程度上帮助确定发生了什么。

随着 R80.20+ 中 SecureXL 的重大改版，SND/IRQ 核心与防火墙工作线程实例之间的职责发生了重大转变。那些对 R80.10 及更早版本中核心职责的实现非常熟悉的读者，会发现他们过时的知识在 R80.20+ 中起到了反作用。为了协助过渡，准备了这些表格，显示了 R80.20+ 中任务在 SND/IRQ 核心和防火墙工作线程实例之间是如何转移的：

### 表 6：SND/IRQ 核心任务：R80.10 vs. R80.20+

| R80.10 及更早版本 | R80.20+ |
|---|---|
| SoftIRQ 处理 | SoftIRQ 处理 |
| 多队列 | 多队列 |
| 吞吐量加速路径确定 (SXL/PXL/F2F) | (已移至防火墙工作线程) |
| 新连接接受模板匹配 | (已移至防火墙工作线程) |
| 新连接 NAT 模板匹配 | (已移至防火墙工作线程) |
| 现有连接 SXL/加速路径数据包处理 | 现有连接 SXL/加速路径数据包处理 |
| 动态分发器 | 动态分发器 |
| IP 碎片始终发送 F2F | 重组连接的 IP 碎片虚拟重组 |
| 受 QoS 约束的流量始终发送 F2F | 加速流量的 QoS 处理 |
| 不适用 | 更正路径处理 |
| 所有 IP 碎片的虚拟重组 | 仅针对非加速连接的 IP 碎片虚拟重组 |
| (由 SND/IRQ 执行) | 所有新连接的接受模板匹配并卸载到 SecureXL |
| (由 SND/IRQ 执行) | 所有新连接的 NAT 模板匹配并卸载到 SecureXL |
| 规则基匹配 – 所有新连接和现有连接 | 规则基匹配 – 新连接和现有非加速连接 |
| 不适用 | 规则基匹配 – 现有加速连接 (F2V 路径) |
| (由 SND/IRQ 执行) | 吞吐量加速路径确定 (SXL/PSLXL/CPASXL/F2F) |
| PXL 路径数据包处理 | PSLXL 路径数据包处理 |
| F2F 路径 (包括 CPAS) | CPASXL 路径数据包处理 |
| | F2F 路径 – 所有其他处理 |
| 所有流量的 QoS 处理 (QXL 路径) | 非加速流量的 QoS 处理 (QoS 入站/出站路径) |
| 优先队列 (如果启用) | 优先队列 (如果启用) |

## SecureXL 数据包流

在 R80.20+ 中，当数据包到达防火墙时，它始终首先到达 SecureXL 加速层（实现在 SND/IRQ 核心上），该层会查看其自身的连接表（可使用命令 `fwaccel conns` 查看），以确定数据包是否与现有连接相关联。如果数据包是完全加速的现有连接的延续，SecureXL 将直接处理数据包的检查和转发。SecureXL 通常不会直接与防火墙工作线程核心交互来处理 SecureXL 可以完全加速的已建立连接的数据包；此规则的一个例外是前面介绍的 F2V 路径查找。

但是，在 R80.20 引入的 SecureXL 重大行为变更中，如果数据包是新连接的开始，或者否则不匹配 SecureXL 连接表中的现有连接，则数据包 *始终* 通过动态分发器转发到防火墙工作线程实例。此变更对 R80.20+ 中防火墙的运行方式有重大影响，因此让我们详细了解一下：

- 1. 一个携带设置了 SYN 标志的 TCP 段的 IP 数据包到达防火墙。新连接正在尝试启动。

- 2. 数据包始终首先由 SND/IRQ 核心上的 SecureXL 加速层接收。SecureXL 在其自身的连接表（可使用命令 `fwaccel conns` 查看）中执行查找，以确定数据包是否与现有完全加速连接相关联。这是一个全新的连接，因此它将始终通过动态分发器转发到防火墙工作线程实例。

- 3. 防火墙工作线程接收启动新连接的数据包。它首先确定连接是否匹配现有的 SecureXL 接受和 NAT 模板。如果匹配，则不需要防火墙规则基查找（并节省了大量开销）；连接被允许继续，处理进入步骤 #5。





4. 如果未找到匹配的模板，则在 F2F 路径中启动规则库查找，以在网络策略层（又称防火墙策略）中查找匹配的规则。如果存在与数据包匹配且动作为 Accept 的规则，还会针对 NAT 策略进行评估，以确定需要对数据包应用什么 NAT。

5. 防火墙工作器随后计算连接将使用哪个处理路径；所选路径主要取决于哪些功能/模块需要检查主体连接中的流量。

6. 如果连接可以由 SecureXL 完全加速，则将其卸载回 SecureXL 以进行后续处理（并更新 SecureXL 连接表）。否则，与该连接关联的后续数据包将在防火墙工作器实例上的计算处理路径中处理，并在防火墙工作器的连接状态表中跟踪（可使用命令 `fw tab -u -f -t connections` 查看）。

7. 防火墙工作器/INSPECT 驱动程序将数据包转发给 Gaia IP 路由驱动程序以做出转发决策。

8. Gaia IP 驱动程序执行路由表查找并确定数据包的出接口。IP 驱动程序将数据包路由到该接口，数据包再次由出站方的防火墙工作器/INSPECT 驱动程序持有。

9. 防火墙工作器/INSPECT 驱动程序执行所需的任何最终处理，并将数据包释放给与出接口关联的加速层。

10. 与出接口关联的 SecureXL 加速层仅将数据包转发到出站网络接口以进行传输。

让我们来看看实时系统中的示例 fwaccel stats -s 数字：

```
Accelerated conns/Total conns :
Accelerated pkts/Total pkts : 48722743673/50752857993 (96%)
F2Fed pkts/Total pkts : 1522585739/50752857993 (3%)
F2V pkts/Total pkts : 777807714/50752857993 (1%)
CPASXL pkts/Total pkts : 0/50752857993 (0%)
PSLXL pkts/Total pkts : 0/50752857993 (0%)
QOS inbound pkts/Total pkts : 0/50752857993 (0%)
QOS outbound pkts/Total pkts : 0/50752857993 (0%)
Corrected pkts/Total pkts : 0/50752857993 (0%)
```

图 7-77：使用 fwaccel stats -s 查看加速路径 (SXL) 的大量使用

此输出显示，从数据包加速角度来看，处理的 96% 数据包完全由加速层处理，而只有 3% 遍历了防火墙路径。如前所述，如果超过 75% 的数据包遍历加速路径，那么在 SecureXL 吞吐量加速方面进行进一步调优所能获得的收益很少。这通常不是未优化系统上会出现的情况，除非防火墙上仅启用了防火墙和 IPSec VPN 模块，而其他功能很少。再次暂时忽略包含“Total conns”的行；这指的是会话速率加速。让我们来看另一个 fwaccel stats -s 输出示例：

```
Accelerated conns/Total conns :
Accelerated pkts/Total pkts : 4567757219/50752857993 (9%)
F2Fed pkts/Total pkts : 74153684670/50752857993 (14%)
F2V pkts/Total pkts : 777807714/50752857993 (1%)
CPASXL pkts/Total pkts : 3519180973/50752857993 (6%)
PSLXL pkts/Total pkts : 35710046760/50752857993 (70%)
QOS inbound pkts/Total pkts : 0/50752857993 (0%)
QOS outbound pkts/Total pkts : 0/50752857993 (0%)
Corrected pkts/Total pkts : 0/50752857993 (0%)
```

图 7-78：使用 fwaccel stats -s 查看 PSLXL 路径的大量使用

这在现实世界中要典型得多。请注意，虽然 9% 的数据包走了加速路径，14% 遍历了防火墙路径，但高达 70% 的数据包走了 PSLXL 路径。PSLXL 路径中的数据包并未完全由加速层处理，但也未完全走防火墙路径，不过所有 PSLXL 处理都在防火墙工作器实例上进行。倾向于阻止流量走加速路径并将其拉入 PSLXL 路径的功能包括：IPS、应用程序控制/URL 过滤以及各种威胁防御模块。

请注意，在 R80.20+ 中，fwaccel stats -s 报告的不同路径百分比不再像 R80.10 及更早版本那样预计加起来等于 100%。在 R80.10 及更早版本中，fwaccel stats -s 报告的 SXL、PXL 和 F2F 路径百分比始终加起来约为 100%。然而，在 R80.20 中路径处理方法发生了重大变化，现有连接可能会根据检查要求在不同路径之间动态转移，并且不会始终在连接生命周期内保持在同一路径中。这的一个很好示例是 F2V 路径，它用于在防火墙工作器实例上对现有完全加速连接执行规则库查找；查找完成后，连接会返回到 SND/IRQ 核心上的 SXL 路径。查看此屏幕截图以获取示例：

```
# fwaccel stats -s
Accelerated conns/Total conns : 0/6762 (0%)
Accelerated pkts/Total pkts : 136554781/718363041 (18%)
F2Fed pkts/Total pkts : 444455209/718363041 (62%)
F2V pkts/Total pkts : 527321342/718363041 (73%)
CPASXL pkts/Total pkts : 9670809/718363041 (1%)
PSLXL pkts/Total pkts : 126683179/718363041 (17%)
QOS inbound pkts/Total pkts : 0/718363041 (0%)
QOS outbound pkts/Total pkts : 0/718363041 (0%)
Corrected pkts/Total pkts : 0/718363041 (0%)
```

图 7-79：fwaccel stats -s 输出中路径百分比未加起来等于 100%

我们在即将到来的第 8-11 章中的优化工作将集中在五个主要目标上：

- 1. 加速路径 (SXL) 优化 - 尝试在加速路径中处理尽可能多的流量。如果做得当，这里将带来最显著的性能提升，因此我们将首先介绍它。
- 2. PSLXL 路径 CPU 使用率优化 - 对于由于启用了需要“深度检查”的模块而必须走此路径的流量，尝试处理数据包所需的最少 CPU 时间。在此处调优肯定有益，但性能提升远不如将流量移入加速路径那么显著。
- 3. CPASXL 路径 CPU 使用率优化 - 主要目标：尽可能最大限度地减少需要 Check Point 主动流式处理的流量。次要目标：减少必须在此路径中处理的流量所耗费的 CPU 开销。
- 4. 防火墙路径优化 - 讨论哪些流量最终会进入防火墙路径，以及我们能对此做什么（如果有的话）。在防火墙路径中处理的流量消耗的开销最大，因此我们希望尽可能避免它。
- 5. 安全服务器进程空间“跳转”意识。防火墙进入进程空间的跳转如何进一步影响性能，通常与 CPASXL 路径中发生的主动流式处理相结合。本主题在第 11 章中讨论。

还有一点澄清：在接下来的四章中，您可能会觉得 PSLXL 路径是“坏的”，因为我们尽量避免流量进入它。事实恰恰相反。如果有我们想要避免的路径，那就是 CPASXL 和 F2F 路径，它们在防火墙工作器实例上消耗最多的 CPU 处理资源。PSLXL 路径是 F2F & CPASXL 路径与加速路径之间的一种折中方案，高级防火墙功能将利用它对数据包进行所谓的“深度检查”，而无需承担 CPASXL 或防火墙路径的全部开销。

## 加速路径优化

首先，PSLXL 路径中的流量已被指定为需要加速层无法完全提供的额外检查。哪些功能会导致流量被转移到 PSLXL 路径？让我们快速预览一下接下来的四章，看看哪些功能会导致这种情况：

- IPS (远远是最常见的原因)
- 应用程序控制/URL 过滤
- 反机器人
- 反病毒
- 威胁模拟
- 威胁提取
- 大量 Microsoft-DS (端口 445) 流量

如果您的网关上未启用这些高级功能（或者不存在大量 Microsoft-DS 流量），您可能会发现轻松有 75% 的流量已经走加速路径！如果您的网关上仅启用了 IPS，而未启用其他威胁防御 (TP) 功能，那么很明显是哪个功能导致大多数流量走 PSLXL 路径。

但是如果您同时使用 IPS 和应用程序控制/URL 过滤呢？我可以现在告诉您，IPS 是流量被迫至少进入 PSLXL 路径的最常见原因。即使您启用了有争议的 IPS 功能“负载下绕过”，并且防火墙负载高激活了绕过，所有受 IPS 检查约束的流量也不会突然变成加速流量。当绕过生效时，受 IPS 检查约束的流量也不会突然有资格走加速路径。

### 注意：高加速率与 SMT/超线程

在 Max Power 的前两版中，由于 SMT/超线程是相对较新的引入且测试有限，因此受到了相当冷淡的欢迎。然而对于



所有当前由 Check Point 销售且支持该功能的防火墙设备，默认均启用 SMT/Hyperthreading。在大多数环境中，SMT/Hyperthreading 非常合适，无需特定调优操作即可带来不错的性能提升。由防火墙工作器实例处理的 PSLXL、CPASXL 和 F2F 路径中的流量，从启用 SMT 中获益最大。其原因是，这些路径中的安全检查操作经常会阻塞，等待某些事件发生，例如流中下一个数据包的到达，或安全服务器进程空间“trip”如从 Check Point ThreatCloud 接收分类结果。当发生阻塞时，SMT 允许另一个刚刚解除阻塞的防火墙工作器实例中的检查操作，跳转到同一物理核心上完成其工作。在大多数启用了典型 blade 的现代防火墙上，绝大多数流量倾向于集中在 PSLXL 和 CPASXL 路径中，因此 SMT 在这方面绝对有帮助，并且在硬件支持的防火墙设备上默认启用。

但如果您没有启用“典型”深度检查 blade 的“典型”防火墙，会发生什么情况呢？示例：您的防火墙上仅启用了“防火墙”blade 和“IPSec VPN”blade。结果可能是，SND/IRQ 核心上的 SXL 路径中将处理非常高比例的完全加速流量，在这种情况下启用 SMT/Hyperthreading 反而可能降低性能。因此，在超过 70% 的流量通过防火墙的 SXL 路径完全加速的情况下，关闭 SMT/Hyperthreading 可能会有所帮助！

不过，这并非一条绝对的建议，每当我们决定更改防火墙上的默认设置时，在这样做之前，务必确保对其影响有完整而深入的理解，这总是明智之举。接下来的几个部分将解释 SMT 的工作原理，并帮助您做出明智的决定，判断是否应在防火墙上禁用它。

## 探索：SMT/Hyperthreading

问题：是否启用了 SMT（同时多线程）？
答案：运行 `/bin/cpuinfo`

SMT/Hyperthreading 支持在 R77 版本中引入，允许 Check Point 防火墙设备在特定处理器架构上利用 Intel 的 CPU 超线程功能（技术上称为同时多线程或 SMT）。虽然 Intel 声称启用超线程可获得高达 50% 的性能提升，但 Check Point 表示，防火墙上获得的收益更现实的预期范围是 20-30%。从 SMT 中获益最大的软件功能是所谓的“深度检查”功能，它们执行大量的被动流式处理（PSLXL 路径），例如应用程序控制、URL 过滤和威胁防御。执行主动流式处理（CPASXL 路径）的功能也能从 SMT 中获得显著收益。

只有某些高端 Check Point 设备型号支持 SMT。一般来说，型号编号为 5800 及以上的设备支持 SMT/Hyperthreading，但旧的 12200 型号和已淘汰的 Power-1 9000/11000 系列除外。必须启用 CoreXL；可配置的防火墙工作器实例最大数量（无论是否启用 SMT）限制为 40，除非启用了用户空间防火墙（USFW）。SMT 在任何开放防火墙硬件上从未得到官方支持，此限制延续至 R80.30 代码版本。

## 分析：SMT/Hyperthreading

在所有支持 SMT 的新 Check Point 防火墙设备上，默认均启用 SMT，因此可用于配置为 SND/IRQ 核心或防火墙工作器实例的总核心数基本上是物理核心数的两倍。还记得 CoreXL 章节中的建议吗，即按功能分配相邻核心对，以最大化 CPU 快速内存缓存访问？当启用 SMT 时，该建议更加重要。启用 SMT 时，您绝不应将两个相邻核心设置为执行不同功能。启用 SMT 时，这些相邻核心并非真正的两个独立核心；它们只是同一物理核心上的两个逻辑线程。

不幸的是，当启用 SMT 时，确定哪些核心彼此“相邻”可能有些棘手。如果一个具有 4 个物理核心的系统启用了 SMT，则操作系统可用 8 个核心。您可能会假设相邻核心是 0-1、2-3、4-5 和 6-7。对吗？错了。要确定相邻核心，请使用以下公式：

相邻核心：(总可用核心数)/2 + (较低的核心编号)

因此，在启用 SMT 的 8 核系统上，核心 #0 的相邻核心是 (8/2) + 0 = 核心 #4。对于 8 核系统，核心相邻关系如下；非常重要的一点是，请记住核心编号从 0 开始，而不是 1：

- 0/4
- 1/5
- 2/6
- 3/7

以下是在运行 `fw ctl affinity -l -r` 时，具有默认 2/6 CoreXL 分割的 4 核 SMT 系统上的示例：

```
# fw ctl affinity -l -r
CPU 0: eth8
CPU 1: fw_5
mpdaemon_fwd wsdnsd in.asessiond pdpd vpnd f
CPU 2: fw_3
mpdaemon_fwd wsdnsd in.asessiond pdpd vpnd f
CPU 3: fw_1
mpdaemon_fwd wsdnsd in.asessiond pdpd vpnd f
CPU 4: eth9 eth4
CPU 5: fw_4
mpdaemon_fwd wsdnsd in.asessiond pdpd vpnd f
CPU 6: fw_2
mpdaemon_fwd wsdnsd in.asessiond pdpd vpnd f
CPU 7: fw_0
mpdaemon_fwd wsdnsd in.asessiond pdpd vpnd f
All:
```

图 7-80：启用 SMT 时的处理器亲和性

## 最终分析：启用还是禁用 SMT

经过上述所有分析，结论归结为：通常不建议在仅启用防火墙和 IPSec VPN blade 的防火墙上使用 SMT（即未使用“深度检查”blade，如 APCL/URLF 或威胁防御）。SND/IRQ 代码经过高度优化，可以以极快的速度执行相对简单的检查操作，几乎没有阻塞或“等待”。这就是为什么 SND/IRQ 核心上的完全加速 SXL 路径无法执行被动或主动导向的原因。

因此，如果您的防火墙上 `fwaccel stats -s` 显示的 SXL 路径（加速数据包/秒）正在处理超过 70% 的总流量，那么在高负载下，试图执行快速检查操作的两个 SND/IRQ 实例往往会争夺同一个底层物理核心（该核心表现为两个逻辑核心），导致整体防火墙性能下降。在这种情况下，禁用 SMT 实际上可以提高防火墙性能。要禁用 SMT，只需运行 `cpconfig` 并选择相应的菜单选项，需要重新启动防火墙。重新启动后，再次运行 `cpconfig` 并检查定义的防火墙工作器实例数量，因为您可能需要将其调整为反映可用核心数减半的情况。同样，需要再次重新启动才能使此更改生效。

## 选择性禁用 SecureXL

在 R80.20+ 版本中发生重大行为变更，运行命令 **fwaccel off** 仍会禁用 SecureXL，*但仅适用于该时间点之后发起的新连接*。如果现有连接（包括 VPN 隧道）在执行 **fwaccel off** 时已经存在，它们将继续由 SecureXL 加速。但是，假设出于测试目的，您希望强制所有当前加速的连接退出 SecureXL，但又不想中断它们。如果您有一个 ClusterXL HA 集群，可以通过在**两个**集群成员上运行 **fwaccel off**，然后发起优雅故障转移来实现这一点。新激活的成员将在 SecureXL 之外处理所有当前和新连接；如前所述，从同步连接学习到的连接在处于备用状态的成员上永远不会卸载到 SecureXL。

禁用 SecureXL 的两个最常见原因是遗留应用程序兼容性问题，或使用 **fw monitor** 工具确保完整的数据包捕获。由于 SecureXL 的最近架构更改，在 R80.30+ 版本上不再需要禁用它来确保完整的 **fw monitor** 捕获。至于遗留应用程序兼容性，那就来听个故事吧……

在您先进计算机房的一个偏僻角落，矗立着一台蔑视周围闪亮新服务器和网络设备的、傲然挺立的庞然大物计算机系统。这台庞然大物存在的时间比任何人都记得的都要久，而您的组织为维护它支付了天文数字的支持费用。这台庞然大物至少十年未再生产，但无法更换，因为它运行着对组织运作至关重要的遗留软件。遗留软件及其庞然大物主机不在乎那些愚蠢的事情，比如



网络标准和RFC，并迫使你在防火墙上完全禁用SecureXL，以便旧版软件能够通过防火墙正确工作。

不过，有一种技术允许针对特定IP地址选择性禁用SecureXL：sk104468：如何为特定IP地址禁用SecureXL。这涉及在安全管理服务器上更改`table.def`文件，并使用`f2f_addresses`指令，该指令可通过简单的防火墙策略推送生效。与此指令中指定的主机IP地址匹配的所有流量将始终发送到F2F路径进行处理，永远不会尝试由SecureXL加速。使用此技术还可以按端口号禁用SecureXL加速，但此选项很少使用。

假设Behemoth的IP地址是192.168.6.66，我们希望禁用与该系统所有来往流量的SecureXL加速。首先，我们需要确定在安全管理服务器上要编辑的正确`table.def`文件。此信息可从sk98339：安全管理服务器上`table.def`文件的位置获得，通常将是`$FWDIR/lib/table.def`文件。

始终查阅上述引用的SK，以确保自本书出版以来正确的文件名未更改。对`table.def`文件所做的更改可能无法在安全管理服务器（SMS）升级后保留，因此不要忘记记录这些手动更改并在升级后检查它们！

然后我们按如下方式在正确的`table.def`文件中添加`f2f_addresses`指令，不要忘记在多个IP地址之间包含逗号：

```
/*
 * The following tables force TCP and UDP connections to be
 * forwarded to the firewall according to their tuples.
 *
 * src      Source IP address
 * dst      Destination IP address
 * dport    Destination port
 */
/* tcp_f2f_ports = { <dport> }; */
/* udp_f2f_ports = { <dport> }; */
/* tcp_f2f_conns = { <src, dest, dport> }; */
/* udp_f2f_conns = { <src, dest, dport> }; */
```

```
f2f_addresses =
{
    192.168.6.66
};
```

```
voip_codecs_length_tab = { <0;420> , /* G.711 (PCMU) */
```

图7-81：配置f2f_addresses以选择性禁用SecureXL

保存并退出文件，然后将策略重新安装到防火墙。完成后，在防火墙上运行命令fw tab -t f2f_addresses以验证配置的IP地址的SecureXL排除是否处于活动状态。被排除的IP地址将以十六进制显示：

```
[Expert@fw:0]# fw tab -t f2f_addresses
localhost:
----- f2f_addresses -----
static, id 245
c0a80642
```

图7-82：验证防火墙上的SecureXL排除

Behemoth少了一件可以以你为代价暗自得意的事情...

## 使用fast_accel强制SecureXL加速

如即将在后续章节中详细介绍，通过各种调整，我们将努力使尽可能多的流量有资格在SXL路径中由SecureXL进行完全加速处理。如果不可能，我们将尝试将该流量放入尽可能高效的非加速路径中。但有一种方法可以跳过所有这些步骤，无论在策略中执行何种调整，都将流量强制进入SXL路径。此功能称为“SecureXL快速加速器”，长期以来一直是可扩展“平台设备（型号41000-64000）”的组成部分。此功能仅最近才添加到本书所涵盖的“非可扩展”系列设备中。

### 使用fast_accel的先决条件及警告

SecureXL快速加速器功能在R80.20+中由fw ctl fast_accel命令实现（R80.10及更早版本中的等效命令是sim fastaccel）。但是，当您尝试调用该命令时，可能会收到“未知选项”错误。事实证明，此功能是在各个版本的Jumbo HFA中添加的，并未包含在您可能仍在防火墙上使用的“原生”或未打补丁版本中。以下是使用SecureXL快速加速器功能所需的Jumbo HFA补丁级别，适用于出版时官方支持的所有防火墙版本：

| 软件版本 | 所需的Jumbo HFA级别 |
|---|---|
| R80.10 | 177及以上 |
| R80.20 | 103及以上 |
| R80.30 | 107及以上 |

![](img/5214c9d373b0b50ce0e82c177e1d30e2_248_0.png)

虽然使用fast_accel功能可确保在SXL路径中对匹配流量进行高效处理，但这样做会忽略安全策略的部分内容，并可能禁用该流量的几乎所有防火墙检查。因此，在基本被此功能放行的流量流中可能会发生各种不好的事情，在使用前需要进行仔细的风险分析。如果涉及的一个或两个系统不受信任和/或不在您组织的直接管理控制之下，则不建议使用fast_accel。

我们将在第12章中在大象流的背景下重新讨论fast_accel功能，并讨论用例和示例。有关此功能的更多信息，请参见sk156672：适用于R80.20及更高版本的SecureXL快速加速器（fw fast_accel）和sk139772：适用于非可扩展平台R77.30/R80.10的SecureXL快速加速器（sim fastaccel）。

## IP分片：SecureXL的克星不再

在当今高速互联网接入的世界里，随着各种以太网标准的大规模普及，你可能会认为世界上几乎每个网络的最大传输单元（MTU）至少都有以太网默认值1500。不幸的是，你错了。由于拨号连接和SLIP/PPP协议（大多数情况下默认MTU为576），在互联网早期，低于1500的MTU值非常常见。不同网络上不同MTU值的问题通过一种称为IP分片的过程来处理。比目标网络较小MTU值大的数据包会被中间路由器分片成2个或多个片段，这些片段成功穿过网络路径的其余部分到达最终接收方。最终接收方有责任将片段重新组装回原始数据包并进行处理。如第9章所述，数字签名流量（如IPsec）在传输过程中不能分片，因为这将违反ESP数据包的数字签名。

然而，当分片数据包到达运行R80.10或更早版本的防火墙时，会对防火墙性能产生真正隐蔽的影响：所有已分片的接收数据包都不符合SecureXL吞吐加速条件，并且将始终走防火墙路径。Check Point防火墙执行一种称为“虚拟重组”的过程，以确保单个攻击未被拆分为多个数据包以规避检测，而此虚拟重组过程在R80.10及更早版本中只能在防火墙路径中发生。

我很高兴地报告，在R80.20及更高版本中，随着SecureXL的重大更改，这一明显限制终于消失了；虚拟重组现在可以由SecureXL在SXL路径中执行，连接数据包的分片状态将不再影响该连接是否可以加速。但是，即使有这一重大且非常受欢迎的更改，如果可能，仍然希望避免IP数据包分片。

虽然在R80.20+中，分片流量现在有资格由SecureXL加速，但与虚拟重组相关的额外开销仍然最好尽可能避免。

如果怀疑正在发生分片，我们可以使用各种工具从防火墙确认这一点。对于从互联网到达的分片数据包，你能做的事情很少（除非你组织自己的互联网边缘路由器正在进行分片），但你应该尽量避免在你管理控制下的任何网络上出现这种情况。要了解SecureXL和防火墙工作进程正在接收多少片段，请运行命令fwaccel stats和fw ctl pstat：



```
# [Expert@gw-34149f:0]# fwaccel stats
```

| 名称 | 值 | 名称 | 值 |
| :--- | :--- | :--- | :--- |
| 加速数据包 | 0 | 加速字节 | 0 |
| 出站数据包 | 0 | 出站字节 | 0 |
| 创建的连接 | 0 | 删除的连接 | 0 |
| C 总连接数 | 0 | C TCP 连接 | 0 |
| C 非 TCP 连接 | 0 | NAT 连接 | 0 |
| 丢弃的数据包 | 0 | 丢弃的字节 | 0 |
| 接收的片段 | 0 | 传输的片段 | 0 |
| 丢弃的片段 | 0 | 过期的片段 | 0 |
| 已剥离的 IP 选项 | 0 | 已恢复的 IP 选项 | 0 |
| 丢弃的 IP 选项 | 0 | 创建的关联 | 0 |
| 删除的关联 | 0 | C 更正 | 0 |
| 更正的数据包 | 0 | 更正的字节 | 0 |

## 加速 VPN 路径

图 7-83：fwaccel stats 显示的 SecureXL 片段统计信息

```
Fragments:
0 fragments, 0 packets, 0 expired, 0 short,
0 large, 0 duplicates, 0 failures
```

图 7-84：fw ctl pstat 显示的防火墙工作进程片段统计信息

如果片段数量似乎较高，请运行此 tcpdump 命令以查看所有分片数据包并找出它们的来源：

```
tcpdump -eni any '((ip[6:2] > 0) and (not ip[6] = 64))'
```

或

```
tcpdump -eni any "ip[6:2] & 0x1fff!=0"
```

此输出中出现的任何流量都是分片的；请注意，tcpdump 的 –e 选项还会显示将分片数据包发送到防火墙的实体的源 MAC 地址，以帮助您将分片数据包追溯到其源。要故意创建片段并验证您的 tcpdump 命令是否正常工作，请在 tcpdump 执行时从专家模式运行此命令：

```
ping -M want -s 3100 <IP>.
```

纠正此情况的唯一方法是确保内部网络和 DMZ 网络中始终使用一致的 MTU 值。在现实世界中，当大量内部流量被不正确地分片时，通常是由于某个路由器上的 MTU 配置错误引起的。我见过纠正此类内部 MTU 问题对防火墙性能产生明显改善。当然，也存在由于与合作伙伴或供应商的旧式私有网络连接（例如 56Kbps 线路、拨号线路和 ISDN）而合理存在低 MTU 的情况。

如果您担心片段会影响防火墙性能，可以完全禁止 IP 片段穿越防火墙。由于在 R80.20+ 中，分片数据包不再直接影响连接的加速状态，因此执行以下调整不太可能在防火墙性能方面带来任何明显收益，但为了完整起见，此处予以介绍。

![](img/5214c9d373b0b50ce0e82c177e1d30e2_251_0.png)

> > 如果您网络中合法生产流量的大部分都是分片的，则在防火墙上禁止片段会导致大规模中断。在决定尝试禁止 IP 片段之前，请运行前面提到的 `tcpdump` 命令，并务必确认您的网络中没有分片的合法生产流量！

可以在 SmartConsole 中通过选择“检查设置”来禁用片段：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_252_0.png)

图 7-85：检查设置 IP 片段复选框

> > 再说一次：对此要小心！取消选中该框可能会导致大规模中断。由于 R80.20+ 中的 SecureXL 更改，这样做不太可能有任何帮助！

## SecureXL 表格与调试

假设穿越防火墙的某个连接正在经历延迟或功能问题。这很可能是那些令人望而生畏的“旧式应用程序”之一，没人愿意去想或干涉，类似于书中前面讨论过的“Behemoth”系统。在随后通常出现的相互指责中，防火墙自然会首先被指责，并且必须被证明没有过错。您检查防火墙日志，一切看起来都正常，相关连接只有 Accept/Allow 动作；没有来自 APCL/URLF、IPS、威胁防御或任何其他模块的丢弃/阻止。您已经运行了 `tcpdump` 或 `fw monitor`，并验证了相关连接的基本网络连通性和双向数据包流。作为防火墙管理员，您现在可能会想：这个有问题的连接正在哪个处理路径中被处理？在旧版本中，SecureXL 以在使用加速路径时以不明显的方式中断旧式应用程序连接而闻名；禁用 SecureXL（从而完全消除加速路径）是让旧式应用程序重新工作的唯一方法。

## fwaccel conns 命令

首先，确保有问题的连接实际上是活动的并且正在传输流量。日志中看到连接的“Accept”动作仅表示连接已启动并被防火墙接受，并不意味着它此刻仍然活跃。接下来，确定有问题连接的源 IP 地址和目标 IP 地址（假设源为 192.168.1.100，目标为 129.82.102.32，仅作示例）。运行以下命令以查看 SecureXL 连接表：

```
fwaccel conns | grep 192.168.1.100 | grep 129.82.102.32
```

查看我们相关连接的 Flags 列。如果连接旁边句点行中显示的唯一标志是 F，则该连接正在 F2F 或 CPASXL 路径中处理。如果存在 S，则该连接正在 PSLXL 路径中处理。受 QoS 约束的流量会有 Q 标志。完全加速的流量通常没有设置任何标志（仅一整行句点），但 A（会计）、N（NAT）和 C（加密）可能会根据连接属性出现，但该连接仍可在 XSL 路径中完全加速。此外，您可能会短暂地看到连接上存在 V 标志，这表示当前正在通过防火墙工作进程实例上的 F2V 路径对此加速连接进行规则库查找。一旦规则库查找完成，流量将被返回（“重新注入”）回加速路径，V 标志消失。您在 fwaccel conns 输出中可能会看到的另一个值得解释的标志是 P 标志。此标志表示连接是“部分”的，这意味着它存在于防火墙工作进程连接状态表中，但不存在于 SecureXL 连接表中，因此未被加速。如果在 SecureXL 发生状态更改时连接已存在（禁用后再启用，或其他 SecureXL 功能（如 NAT 模板或丢弃模板）的配置发生了更改），就可能发生这种情况。这是一种正常情况，只是防止 SecureXL 意外丢弃这些数据包，以确保它们到达防火墙工作进程进行正确处理；因此，标记为 P 的连接不会被 SecureXL 加速。

然而，假设您只想查看正在 PSLXL 路径（标志 S）中处理的连接。有一个鲜为人知但非常实用的参数可以与 fwaccel conns 一起用于此目的：-f。命令将是 fwaccel conns -f S，它将仅显示设置了 S 标志的连接。

## 处理路径确定调试

如果连接的标志中存在 F 和/或 S，我们可以使用 fwaccel dbg 命令，准确查看与此连接关联的数据包为何无法被 SecureXL 完全加速。

![](img/5214c9d373b0b50ce0e82c177e1d30e2_254_0.png)

警告：如果操作不当，在实时生产防火墙上启用调试可能会对性能产生严重影响。虽然在本书中，我们通常希望在防火墙最繁忙的时期运行命令，但对于此过程，您可能希望等到非工作时间。

可以使用以下技术来确定为什么此连接（或大量流量）似乎一直卡在 PSLXL/CPASXL/F2F 路径中。首先，我们需要为调试设置过滤器。这一点非常重要，可以防止调试输出让我们应接不暇，并可能影响防火墙性能。同一时间只能有一个过滤器处于活动状态。以下是为我们的示例设置过滤器的方法：



fwaccel dbg -f 192.168.1.100,*,129.82.102.32,*,6

此命令中的过滤器将匹配源自 192.168.1.100 至 129.82.102.32 的所有 TCP 流量，涵盖任何源端口和任何目标端口。请根据您的环境使此过滤器尽可能具体！如果可以用目标端口号替换第二个星号，请务必这样做！请注意，此示例过滤器不会显示来自 129.82.102.32 回传至 192.168.1.100 的应答流量。运行 fwaccel dbg list 命令并验证过滤器是否正确显示。

再次检查过滤器。三次检查！确保目标连接正在传输流量，并按如下方式启动调试：

```
fwaccel dbg -m pkt + pxl f2f; sleep 15; fwaccel dbg resetall
```

请注意，我们仅运行 15 秒的调试，然后会自动将其关闭。这种“死人开关”式的调试方法可确保防火墙在无需您干预的情况下自行恢复，以防因过滤不当的调试而突然导致系统过载。现在查看 /var/log/messages：

```
[fw4_0]:get_conn_flags: ISP redundancy is set on for the connection -> F2F;
```

在此示例中，流量受 ISP 冗余功能影响，该功能设置为负载共享模式，这将强制流量进入防火墙路径（F2F）。还有什么会导致大量流量被定向到防火墙路径？请参阅 sk32578：SecureXL 机制，以获取权威且最新的列表。阅读此 SK 时，请记住，标题为“Traffic Acceleration”的部分指的是本章中涵盖的吞吐量加速，而“Connection establishment acceleration”部分指的是“会话速率加速”，该内容将在第 8 章中介绍。

## SecureXL 限制

- SecureXL 不支持防火墙上使用的任何点对点接口（PPPoE、PPP 等），也无法加速从或到此类接口的流量。
- 在使用 ClusterXL 负载共享时启用粘性决策功能（SDF）将阻止 SecureXL 加速任何流量。
- 仅使用 TCP 和 UDP 协议的连接才能由 SecureXL 加速。所有其他协议（包括 ICMP/ping、CIFS 和 GRE）均无法由 SecureXL 加速。
- 在负载共享模式下使用 ISP 冗余功能的互联网流量无法由 SecureXL 加速。使用主备模式的 ISP 冗余流量*可能*会被 SecureXL 潜在加速。
- 从 R80.20 开始，默认情况下，SecureXL 会尝试重新排序排队的 UDP 数据包（“simi_reorder”）。这在策略安装过程中导致了问题，可能会导致 UDP 流量中断；该问题已在 R80.20 Jumbo HFA Take 74+ 中解决。有关最新更新，请参阅以下 SK：sk148432：安装策略期间出现的偶发性 UDP 断开连接。

## SecureXL 吞吐量加速与 SMT：关键点

- SecureXL 应保持启用状态以实现最大性能；如果出于旧版应用程序兼容性的需要，可以针对特定 IP 地址选择性禁用 SecureXL。
- SecureXL 吞吐量加速允许在许多不同的处理路径中对数据包进行优化处理。
- 按开销增加（性能降低）的顺序列出的可能处理路径为：SXL、F2V、PSLXL、QOS 入站/出站、CPASXL、F2F。
- 在 Check Point 防火墙设备上可用时，超线程默认启用，它利用 Intel 处理器架构的 SMT 功能将可用内核总数翻倍。
- 传统防火墙处理性能（即仅防火墙和 IPSec VPN 模块）不会因 SMT/超线程而增强。
- 严重依赖 PSXL/CPASXL 处理的所谓“下一代防火墙”功能从 SMT/超线程中获益最大。
- 可以使用 `f2f_addresses` 指令将流量排除在 SecureXL 加速处理之外；也可以使用 `fast_accel` 功能强制 SecureXL 加速流量。
- 在 R80.20+ 中，分片 IP 流量或包含 IP 选项的流量可以由 SecureXL 直接处理，而不再像过去那样发送至 F2F。
- 可以使用 `fwaccel conns` 命令确定性地判断哪个处理路径正在处理某个连接。
- 可以（谨慎地）使用 `fwaccel dbg` 命令来确定为何大量流量或某些连接未被 SecureXL 完全加速。

# 第 8 章

# 访问控制策略调优

> 如果您在咖啡上的花费超过 IT 安全，那么您会被黑客攻击。更何况，您活该被黑客攻击。
> - Richard Clarke

## 背景

现在已探索 CoreXL 和 SecureXL 的基础知识，本章将讨论访问控制策略层的优化策略。本章中的建议将改善防火墙性能，无论您的防火墙上 CoreXL/SecureXL 的状态和/或配置如何。本章将跳过常规的 CLI 发现阶段，因为策略层配置是通过 SmartConsole GUI 执行的。在我们继续进行的过程中，假设您正在跟随自己的策略配置并随我们进行调整。

首先，让我们准确定义 R80.30 管理中将在本章中涵盖的访问控制策略层包含哪些特定规则集：

- 网络访问层：（防火墙规则）按 IP 地址和端口号进行过滤
- NAT 策略：网络地址转换规则
- APCL/URLF 层：应用程序控制和 URL 过滤
- 内容感知：数据丢失防护（DLP）“精简版”及文件类型识别

虽然下面的策略层也被视为访问控制策略的一部分，但本章不会涵盖它们；其中一些将在后面章节中介绍：

- 移动访问模块（未涵盖）
- 服务质量（在第 12 章中讨论）
- 桌面安全（未涵盖）
- 数据丢失防护（未涵盖）

由于对流量能否（或不能）被 SecureXL 潜在加速有重大影响，威胁防护策略的优化在第 10 章中介绍。威胁防护包括 IPS、反机器人、反病毒、威胁模拟和威胁提取功能。

HTTPS 检查及其策略的优化在第 11 章中介绍。

## 防火墙拓扑

在开始查看特定策略之前，必须确保您的防火墙拓扑在防火墙/集群对象上已完全且正确定义。

未能确保此配置正确会在以后造成重大问题，并使实现合理的防火墙性能几乎不可能。具体来说，您的防火墙拓扑配置将严重影响使用内置对象“Internet”的策略以及引用 DMZ 网络的策略。拓扑配置不正确或不完整会导致大量流量被许多不同的防火墙功能不当处理，从而使通过防火墙的局域网到局域网通信变得极其缓慢。

在 SmartConsole 中打开您的防火墙/集群对象进行编辑，并选择网络管理：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_261_0.png)

### 图 8-86：防火墙网络管理拓扑屏幕

您应该会看到防火墙接口列表。仔细检查它们。面向 Internet 的接口的“网络类型”是否为“外部”？应该是的。通常只有面向外部的接口应定义为“外部”，而所有其他接口应定义为“内部”。在某些环境中，完全可能有多个接口定义为“外部”，例如使用多个 Internet 服务提供商时。

在 R80.30 管理中，拓扑下显示的除“外部”以外的任何内容都意味着该接口定义为内部。在我们的示例屏幕截图中，第一个接口定义为外部，而其他三个接口定义为内部。在下一节中，我们将检查当前如何定义接口拓扑，但请暂时不要更改您的配置！

现在我们需要查看每个定义为内部的单独接口并转到其拓扑屏幕，首先我们将检查 eth1：



![](img/5214c9d373b0b50ce0e82c177e1d30e2_262_0.png)

## 图 8-87：防火墙接口拓扑设置 – eth1

此接口定义为 Internal，可能通向我们组织的主内部网络。接下来让我们查看 eth2：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_263_0.png)

| 名称 | 拓扑 | IP | 注释 |
| :--- | :--- | :--- | :--- |
| eth0 | External | 198.51.100.5/24 | |
| eth1 | Corporate LANs | 192.0.2.1/24 | |
| eth2 | 此网络, DMZ | 192.168.1.1/24 | |

## 图 8-88：防火墙接口拓扑设置 – eth2

eth2 同样定义为 Internal，但请注意，“Interface leads to DMZ”复选框已被选中，这表明该接口通向托管从安全角度来看敏感的服务器的 DMZ 网络。但这个复选框实际起什么作用？

它对特殊对象“Internet”的计算方式有巨大影响，还可能直接影响 DLP 模块和威胁防护模块（防病毒 & 威胁模拟）将检查哪些流量。有关此复选框影响的模块完整列表，请参见 sk108057：界面拓扑中的“Interface leads to DMZ”框控制什么？

WARNING：更改网络接口从 External 到 Internal（或反之）以及切换“Interface leads to DMZ”复选框时，请务必格外小心。更改此设置或其他接口拓扑值可能会对反欺骗和模块强制执行产生重大影响，进而可能丢弃或阻塞大量网络流量，导致中断。如果需要更正防火墙接口上的 Internal/External/DMZ 定义，请安排维护窗口进行更改。

防火墙拓扑定义中还需要注意另一件大事：缺少的接口。假设对于我们的示例防火墙，您在 Gaia Web 界面中配置了一个新接口 eth4：您为新接口分配了 IP 地址，并在 Gaia 中设置了所需的路由。然后在 SmartConsole 中，您为 eth4 IP 子网创建了一个新网络对象，分配了 NAT，并添加了一条安全策略规则，允许新网络通行流量。一切运行良好，但您忘了一件重要的事情：将 eth4 接口添加到防火墙对象的拓扑中。这个新网络未被明确定义为“Internal”（实际上它在防火墙拓扑中根本未定义），因此它必须是 External！在这种情况下，所有从 eth4 接口进出的流量都将被视为 External。这将对对象“Internet”在我们策略中的计算和应用方式产生严重的性能影响。

## 注意：反欺骗强制执行

反欺骗可确保流量以“正确”的方式通过防火墙，依据是数据包进入防火墙时的源 IP 地址，以及数据包离开防火墙时的目标 IP 地址。反欺骗是一种独立的强制执行机制，在任何策略层之前就被查询。根据本章中的建议，您可能需要对防火墙拓扑进行调整，以确保防火墙能高效检查流量。反欺骗在很大程度上依赖防火墙的拓扑定义才能正确强制执行。如果您不熟悉反欺骗功能或其影响，我强烈建议查看此处的 CheckMates 帖子：反欺骗入门。

请注意，在 R80.20 或更高版本的防火墙中，引入了一种用于计算接口反欺骗拓扑的新动态选项，名为“Network defined by routes”：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_265_0.png)

图 8-89：R80.20+ 防火墙上的新“Network defined by routes”设置

选中此选项后，将根据引用该接口的所有直连路由、静态路由和动态路由，自动为该接口定义拓扑。因此，如果遇到任何反欺骗问题，实际问题很可能是缺少路由，这更容易排查。

如果您继承了现有的防火墙部署，或者以其他方式不熟悉其网络拓扑配置，那么从 SmartConsole GUI 中理解防火墙定义的拓扑可能会很困难。嵌套的网络组、每个接口单独的屏幕，以及每个单独接口的大量反欺骗相关设置，都会让构建网络及其拓扑的心理图景变得真正艰巨。更难的是，防火墙拓扑也无法从管理 CLI/API 接口轻松查看。

不过，CheckMates 用户 Danny Jung 创建了一个名为“One-liner for Address Spoofing Troubleshooting”的特殊 CLI 工具（该工具荣获 2019 年 CheckMates Code Hub 年度贡献奖），它可从 CLI 提供防火墙拓扑及相关反欺骗设置的简洁文本转储。此工具不仅可用于排查反欺骗问题，而且对于弄清楚防火墙的实际工作拓扑也非常有用。该工具位于 CheckMates 此处：One-liner for Address Spoofing Troubleshooting。

WARNING：如果您确定防火墙拓扑定义中存在缺少的接口，您可能会想在 SmartConsole 的防火墙对象网络管理屏幕上点击“Get Interfaces”按钮。但在这样做之前，点击后请仔细查看 Get Interfaces 按钮。请注意，左键单击时它会提供两个选项（“Get Interfaces With Topology”和“Get Interfaces Without Topology”）。在这种情况下，点击“Get Interfaces Without Topology”菜单选项是用于添加任何缺失接口的适当选项。点击“Get Interfaces With Topology”还将尝试修改所有现有接口的接口拓扑定义，这可能会影响反欺骗强制执行，从而导致重大中断，甚至干扰您管理防火墙的能力！即使您选择了正确的“Get Interfaces Without Topology”选项，在安装策略之前，也应始终手动验证所有接口的拓扑！

如果由于反欺骗强制执行配置错误而导致无法管理或向防火墙安装策略，请在 R80.30 Jumbo HFA Take 71+ 防火墙上运行以下专家模式命令，以“实时”禁用反欺骗，并恢复安装更正策略的能力（第二行假设防火墙当前已启用 SecureXL）：

```
fw ctl set int fw_antispoofing_enabled 0
```

```
fw ctl set int sim_anti_spoofing_enabled 0 -a
```

## 特殊对象“Internet”

在 APCL/URLF 策略层中正确使用对象“Internet”是策略优化武器库中最重要的武器之一，但前提是防火墙拓扑已如上一节所述完整且正确地定义。通常，对象“Internet”应用于 APCL/URLF 规则的 Destination 中，如下所示：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_267_0.png)

图 8-90：R80+ 管理中的对象“Internet”

对象“Internet”将匹配的流量类型如下，请注意，以下列表中只需有一个元素为真（即，与此列表关联的匹配条件是“OR”而非“AND”）：

- 路由目标通过防火墙拓扑中明确定义为“External”的接口的流量

## 访问控制策略调优

- 路由目标通过设置了“Interface leads to DMZ”复选框的接口的流量

- 路由目标通过根本未在防火墙对象拓扑定义中明确出现的接口的流量。（是的，这意味着所有分配用于 802.1q VLAN 标记的单个子接口都必须列在防火墙拓扑中，并且其拓扑设置正确，否则它们将被视为 External！）

本章后面将广泛使用对象“Internet”来优化强制执行 APCL/URLF 的策略层的应用。

## 安全区域

R80.10+ 策略的另一个有趣选项是使用安全区域对象。安全区域对象长期以来一直是其他厂商防火墙产品的常用功能，在策略层中使用安全区域对象要求防火墙运行 R80.10+ 代码。虽然安全区域在构建更简化的策略方面非常有用，但它们有一个明显的局限性：不能在手动 NAT 规则中使用。

从防火墙性能角度来看，在各种策略规则的源和目标列中使用安全区域，与使用主机/网络/组对象似乎并没有太大区别。无论防火墙的各种策略层是否使用安全区域对象，遍历防火墙的流量始终会计算其源和目标安全区域。不过，将安全区域对象分配给接口，然后在规则的源/目标中使用该安全区域对象来代替一大组网络对象，确实非常方便。

结论：如果您希望获得便利和策略简化，请使用安全区域；就防火墙规则库查找性能而言，它们似乎不是一个因素。进一步阅读：sk128572：什么是安全区域？




## Geo Policy & GEO Updatable Objects：你的秘密武器

Geo Policy & GEO Updatable Objects 是防火墙性能优化中极其被低估的功能，几乎可以肯定在你的环境中未被充分利用。在 R77.30 及更早版本中，Geo Policy（原名 Geo Protection）是入侵防御系统（IPS）模块不可分割的一部分，因此要求防火墙上必须存在有效的 IPS 许可证/合同。

然而，在 R80.10+ 版本中发生了一次重大转变，Geo Policy 已从 IPS 模块中剥离，现在只是主访问控制策略的一部分。因此，对 Geo Policy 的更改将在安装访问策略后生效；无需安装威胁防御策略。此外，在 R80.10+ 网关上，IPS 模块甚至根本不需要启用（或授权）即可利用 Geo Policy。GEO Updatable Objects 在 R80.20 版本中添加，与 Geo Policy 相比提供了更大的灵活性，并且是未来首选的 Geo 阻断解决方案。

GEO Updatable Objects 的使用可以在 SmartConsole 的常规策略层中轻松查看。但是，如果你继承了一个配置了大量 Geo Policy 的现有防火墙，它当然可以在 SmartConsole 的单独屏幕上查看，但就像反欺骗拓扑一样，要对复杂的 Geo Policy 配置有直观的认识可能很困难。不幸的是，Geo Policy 配置也无法通过管理 CLI/API 访问。CheckMates 用户 Danny Jung 再次来救场，这次提供了他的 "One-liner to show Geo Policy on gateways" 工具，可在 CheckMates 上获取：[One-liner to show Geo Policy on gateways](https://community.checkpoint.com/t5/CheckPoint-Scripts/One-liner-to-show-Geo-Policy-on-gateways/td-p/45616)。该工具将呈现你整个 Geo Policy 配置的易读文本输出。

广泛使用 Geo Policy 和/或 GEO Updatable Objects 的客户报告称，防火墙 CPU 利用率下降了 _至少_ 10%，有时甚至更多，具体取决于其可路由互联网地址空间的大小。互联网“背景噪声”的很大一部分来自受感染系统的自动化探测和扫描，这些系统正在寻找其他系统来感染。分配给组织的可路由互联网地址块越大，到达其防火墙的这种“背景噪声”就越多。这种持续的入侵尝试流必须由防火墙检查并最终丢弃；当可路由互联网子网超过 /24（255+ 台主机）时，这种性能消耗和日志杂乱的效果会变得更加明显。

讽刺的是，绝大多数此类尝试都是泛泛之辈，并非特别针对你的组织。难道不应该将宝贵的防火墙资源留给针对你组织的实际集中攻击，而不浪费时间处理来自互联网遥远角落的所有这些“不关心的垃圾流量”吗？Geo Policy 及其新兄弟 GEO Updatable Objects 登场了。

Geo Policy/Objects 允许针对特定国家的流量进行高效的批量丢弃。如果你确实知道你的组织在世界上大多数国家没有运营或客户/合作伙伴，为什么还要检查与这些国家的流量呢？仅根据其 IP 地址全部丢弃！通过地理阻断与组织无需通信的互联网大部分区域，可以大幅减少由互联网不断的背景噪声消耗的处理开销。

那么，如果你确实知道你的组织需要与哪些国家通信，难道不应该阻断所有其他国家吗？哪些国家最以托管攻击而闻名？

一个很好的起点是，如果可能，阻断世界上人口最多的 20 个国家。不必深入地缘政治的复杂性，如果某个国家的一定比例人口从事各种形式和动机的网络犯罪，那么首先阻断人口最多的国家往往能为你的 Geo Policy 带来最大的“投入产出比”。以下是按人口排序的前 20 个国家，供你考虑阻断，如果列表中的某个国家是你组织所在国家的政治对手或公开的敌人，那么它们可能是很好的阻断候选：

中国、印度、美国、印度尼西亚、巴西、巴基斯坦、尼日利亚、孟加拉国、俄罗斯、日本、墨西哥、菲律宾、埃塞俄比亚、越南、埃及、土耳其、德国、伊朗、刚果（民主共和国）、泰国

## Geo Policy 与 GEO Updatable Objects

如前所述，Geo Policy（在 R77.30 中原名 Geo Protection）在 Check Point 防火墙产品中已提供很长时间，至少自 R70 版本起即可用。丢弃大量互联网“垃圾流量”的能力及其对防火墙性能的积极影响已有详细文档记录。Geo Policy 执行的丢弃操作在防火墙处理过程中非常早期就执行，远早于任何其他策略层被查询，可以节省惊人的 CPU 开销。但是，Geo Policy 与主策略层分开配置，灵活性非常有限。

![](img/5214c9d373b0b50ce0e82c177e1d30e2_271_0.png)

### 图 8-91：SmartConsole Geo Policy 配置

Geo Policy 的主要限制如下：

- Geo Policy 强制执行发生在查询主策略层之前很久，排查问题可能会令人困惑（即：“我的策略层中有一条明确允许此流量的规则，为什么它永远不匹配我的规则并被丢弃？”）。
- 无法直接从管理 CLI/API 查看或操作 Geo Policy 配置 – 必须使用 SmartConsole GUI。
- 虽然可以定义 Geo Policy 异常，但可用于定义这些异常的唯一属性是源 IP 地址和目标 IP 地址以及端口号。仅此而已。Geo Policy 异常不能利用任何其他内容，包括访问角色、URL 类别、动态对象等。
- 支持尝试将 Geo Policy 作为白名单实现（允许某些国家并拒绝所有其他国家），而不是更典型的黑名单（拒绝某些国家然后允许所有其他国家），但可能会导致一些奇怪的效果，包括本章后面讨论的看似随机的 DNS 问题。
- Geo Policy 使用与主策略层分开的 Geo Policy 配置文件应用于防火墙，一次只能向防火墙应用一个 Geo Policy 配置文件。

从 R80.20 开始，一种名为“可更新对象”的新对象类型可用于主策略层，并包含内置的“GEO 位置”对象和类别：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_273_0.png)

### 图 8-92：SmartConsole 可更新 GEO 位置对象

这些 GEO 位置可更新对象会动态更新，可以像任何其他对象一样在主策略层中使用。借助这一新功能，可以避免原始 Geo Policy 的限制，但仍可获得阻断来自特定国家流量的性能增强效果。Geo Policy 在 R80.30 中仍受支持，但依我看来，未来某个时间点可能会被弃用。

## 性能比较：Geo Policy 与 GEO Updatable Objects

与较新的 GEO Updatable Objects 相比，Geo Policy 具有非常微小的性能优势。Geo Policy 丢弃操作在防火墙处理过程中非常早期发生，就在针对数据包的反欺骗检查之后。GEO 对象在主策略层评估开始时稍晚一些进行匹配。但是，随着基于列的匹配（本章后面将介绍）的出现，依我看来，微小的性能差异与 GEO Updatable Objects 大幅改进的灵活性相比微不足道。未来，我强烈建议使用 GEO Updatable Objects 而非 Geo Policy。

## 配置 GEO Updatable Objects

配置 GEO Updatable Objects 非常简单；它们或多或少像策略层中的任何其他对象一样处理。在我们的示例中，我们将添加一条阻断来自朝鲜流量的策略规则。在新规则的源中，单击“+”图标，然后单击“导入...可更新对象”，如所示：


![](img/5214c9d373b0b50ce0e82c177e1d30e2_275_0.png)

### 图 8-93：添加 GEO 可更新对象

展开“GEO 位置...亚洲”部分，并选择朝鲜旁边的复选框：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_276_0.png)

### 图 8-94：为朝鲜选择 GEO 可更新对象

单击“确定”，朝鲜国家将被添加到我们规则的源中：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_276_1.png)

### 图 8-95：策略中的 GEO 可更新对象

这就完成了。除了访问并将 GEO 可更新对象放入我们规则的过程稍长之外，它们在我们的策略中与任何其他对象一样对待。下一节中旧版 Geo 策略的示例配置要复杂得多；请改用 GEO 可更新对象！有关最新更新，请参见 sk126172：R80.20 中作为网络对象的 Geo 位置对象。

## 配置 Geo 策略

注意：本节仅为完整性而介绍 Geo 策略的配置；如果您在防火墙上使用 R80.20+，我建议在主策略层中使用 GEO 可更新对象来阻止与特定国家/地区的通信。

在首次启用 Geo 策略之前，强烈建议确保已按此处所述下载并安装最新的 Geo 策略数据库更新：sk92823：Geo 保护无法更新。

第一步是确定网关分配了哪个 Geo 保护配置文件；Geo 策略配置文件分配是共享策略的一部分：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_277_0.png)

### 图 8-96：Geo 策略防火墙配置文件设置

在此示例中，当前分配给我们网关 Corporate-GW 的 Geo 策略名为“默认 Geo 策略”。接下来，我们转到策略配置屏幕并选择合适的 Geo 策略（如果有多个）：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_278_0.png)

### 图 8-97：特定国家/地区的 Geo 策略

首次设置 Geo 策略时，强烈建议将“激活模式”设置为“仅监控”，如图所示。日志分析确认新 Geo 策略不会干扰生产流量后，可稍后将激活模式设置为“活动”。另请注意，“其他国家/地区的策略”设置为“接受”，这表明我们计划使用 Geo 策略明确阻止来自不想要的国家/地区的流量，同时允许来自所有其他国家/地区的流量继续由各种策略层进行进一步检查（此时流量可能最终仍会被丢弃）。这种“黑名单”方法是最常见的，但如果需要，也可以采用“白名单”方法。

接下来，我们配置要阻止的国家/地区；在大多数情况下，我们会希望为方向选择“源和目标国家/地区”，以阻止来自该国家/地区的攻击，同时也阻止网络内可能存在的恶意软件向该国家/地区“回传信息”。另外，请务必将跟踪字段设置为“日志”，以便于故障排除：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_279_0.png)

### 图 8-98：使用 Geo 策略阻止特定国家/地区

添加完所有要阻止的国家/地区后，只需将访问策略重新安装到防火墙即可生效。请注意，如果您有客户或业务合作伙伴位于您原本想要阻止的国家/地区，可以为 Geo 策略添加例外。Geo 策略首次配置并应用后，防火墙 CPU 利用率应立即下降，尤其是如果您的组织在互联网上拥有大量可路由地址块。请不要忘记在合理的时间段内检查 Geo 策略日志，并最终将其设置为活动模式！

## 案例研究：Geo 策略与 GEO 对象“间接” DNS 阻止

无论您是否使用 Geo 策略和/或 GEO 对象，都要注意可能遇到的这个相当令人困惑的 DNS 问题。又到了故事时间...

部署 Geo 策略后，一位客户抱怨某些用户工作站访问 LinkedIn 等关键网站时出现间歇性问题。两台相同的工作站成功复现了问题——一台可以正常访问 LinkedIn（可见正常防火墙日志），而另一台出现浏览器挂起，且完全没有相关防火墙日志。两台工作站默认都将 DNS 查询指向内部 Windows Active Directory 服务器，该服务器随后联系根 DNS 互联网服务器。

对问题工作站的进一步检查显示，浏览器挂起实际上是由等待 DNS 查询结果引起的，而不是端口 80/443 连接失败。进一步调查发现，正常工作站通过 DNS 负载均衡被指向美国的一台 LinkedIn 服务器，其 IP 地址通过美国 DNS 服务器解析。问题工作站通过 DNS 负载均衡被指向解析位于瑞典的一台 LinkedIn 服务器，该服务器被 Geo 策略阻止。来自 Windows AD 服务器到位于瑞典的 DNS 服务器的 DNS 查询被阻止并记录，从而导致问题工作站上的浏览器 DNS 失败。但是，没有直接指向问题工作站 IP 地址的防火墙日志！

警告：如果您的内部 DNS 服务器直接查询根互联网 DNS 服务器，并且未将所有 DNS 请求指向 ISP 的 DNS 转发器，则强烈建议将 DNS 流量（UDP 和 TCP 端口 53）从 Geo 策略/对象强制执行中豁免，以避免上述令人困惑的情况。对于 Geo 策略，请为所有 Geo 策略配置文件定义匹配 UDP 和 TCP 端口 53 的例外。如果使用 GEO 对象阻止来自和/或发往某些国家/地区的流量，请在使用 GEO 对象阻止来自不想要国家/地区的流量的规则之前，放置一条允许 DNS 服务器对互联网上的任何位置执行 DNS 查询的规则。如果您已将 Geo 策略/对象实现为白名单而非更典型的黑名单，则执行此操作尤其重要。

## 随心所欲：动态阻止列表

想要更多主动阻止互联网上已知的恶意网络，以提高安全性和防火墙性能吗？Check Point 的 Daniel Husand 创建了动态阻止列表，可用于阻止由以下馈送识别的流量：

- OpenDBL
- Emerging Threats: 已知受攻击主机
- TOR 出口节点
- BruteforceBlocker
- Blocklist.de
- Talos
- Dshield

有关最新详细信息，请参阅这些 CheckMates 文章及关联 SK：

- Check Point 防火墙的动态阻止列表
- 白皮书 - 集成自定义 IOC 馈送
- sk103154：如何阻止来自已知恶意 IP 地址的流量

## 网关性能：有序层与内联/统一层

本书不旨在介绍使用有序策略层（在将现有 R77.30 安全管理服务器升级到 R80+ 管理后最初会使用的层）与使用统一/内联层（需要 R80.10+ 防火墙）的优缺点。从防火墙角度来看，假设遵循本章中的建议，使用有序层与统一/内联层对策略评估开销和一般防火墙性能的影响非常小。

使用新统一/内联层的主要好处是提高了管理控制的粒度，并能够在一个整合视图中查看整个访问控制安全策略。虽然这在制定和跟踪策略配置更改时肯定可以优化管理员的时间使用，但有序层与内联/统一层对防火墙性能方面的影响很小，而本书关注的正是防火墙性能。

## 访问控制策略最佳性能实践

本节介绍的最佳实践适用于以下访问控制策略层：

- 网络访问：按 IP 地址和端口号过滤（即防火墙规则库）
- NAT 策略：网络地址转换规则
- APCL/URLF：应用程序控制和 URL 过滤
- 内容感知：数据丢失防护 (DLP) “精简版” 和文件类型识别





威胁防护策略层的优化在第 10 章中介绍，而 HTTPS 检查策略在第 11 章中介绍。

## 基于列的匹配与早期丢弃

从传统的“自上而下、首个匹配”查找规则库匹配的方法中改进的一项主要功能，已在 R80.10+ 防火墙代码中扩展到几乎所有策略层类型。与其逐条顺序遍历规则试图找到匹配项（并采用找到的第一个匹配项），基于列的匹配首先根据各规则库列中的值排除所有不可能匹配候选流量的规则，然后在“幸存者”规则中查找具有 Accept/Allow 动作的匹配项。

与其深入探讨这一相对较新的基于列的匹配算法的工作细节，我们将直接利用它来制定策略建议。这一新的规则库匹配技术与 Ordered 和 Unified/Inline 层均配合良好。关于基于列的匹配的详细文档在付印时仍然相当匮乏；有关最新信息，请参阅此 CheckMates 帖子：Unified Policy Column-based Rule Matching。

## “任何”是敌人

现在就来直截了当地说说优化基于列的匹配：尽可能在尽可能多的策略层规则中避免在 Source、Destination 和 Service 字段中使用“Any”，尤其是在 Destination 列中。在前一节中，我们简要讨论了规则的“基于列的匹配”，它本质上在定位匹配规则之前排除策略中某些规则的考虑。随着策略变得越来越大，防火墙仅使用传统的“自上而下、首个匹配”策略规则匹配方法来查找匹配项所产生的开销会增加。SecureXL 会话速率加速（本章后面将介绍）试图通过形成 Accept Templates 来尽可能避免规则库查找，从而应对这种不断增加的影响。然而，通过精心优化策略以充分利用基于列的匹配，在防火墙上查找策略规则匹配项时可以节省惊人的处理时间。

但“Any”究竟为何是敌人？假设规则库顶部有以下六条规则：

| 编号 | 源 | 目的 | VPN | 服务 & | 动作 | 跟踪 |
|---|---|---|---|---|---|---|
| 1 | NetAdmin | R8030 | * 任何 | ssh https | 接受 | 日志 |
| 2 | * 任何 | R8030 | * 任何 | | 丢弃 | 日志 |
| 3 | Remote Access... | Internal_Net Branch_Office | RemoteAccess | * 任何 | 接受 | 日志 |
| 4 | Internal_Net Branch_Office | Internal_Net Branch_Office | MyIntranet | * 任何 | 接受 | 日志 |
| 5 | Internal_Net | Internet | * 任何 | * 任何 | 接受 | 日志 |
| 6 | North Korea | * 任何 | * 任何 | * 任何 | 丢弃 | 日志 |

图 8-99：展示“任何”为何是敌人的示例策略

对于此示例规则库，假设新连接请求的目标 IP 是 DMZ 地址。防火墙首先执行基于列的匹配。它确定，由于此连接基于目标 IP 地址不可能匹配规则 1-5，因此根本不需要尝试将连接与这些规则进行匹配。但为什么不能排除规则 6？因为规则 6 在其 Destination 字段中使用了“Any”！

当防火墙执行基于列的匹配以尝试排除规则不再进行进一步评估时，它首先查看哪些列，顺序如何？如下：

- 1. 目的
- 2. 源
- 3. 服务

正如你所料，在尽可能多的规则中避免 Destination 为“Any”，将最大化在基于列的匹配过程开始时即被排除的规则数量。如果绝大多数规则首先基于 Destination 字段被排除，那么随后在 Source & Service 字段中需要通过基于列的匹配检查的规则将少得多。虽然在 Source 和 Service 字段中避免使用“Any”当然也有帮助，但在整个规则库中尽可能保持 Destination 的具体性，往往能带来调整工作的最大“投入产出比”。

使用对象“Internet”甚至对象否定的规则呢？基于列的匹配仍然可以排除这些规则吗？可以！只有对象“Any”（它与“Internet”不同）才是你在策略调整角度来看基于列的匹配中的敌人。

这种新的基于列的策略评估技术的一个有趣副作用是可能发生所谓的“早期丢弃”。假设候选流量正在与规则库进行列匹配，且所有具有 Accept/Allow 动作的规则都被排除了。换句话说，基于列的评估后唯一幸存的规则的动作为 Drop/Block。在这种情况下，流量当然会被丢弃并记录日志，但 _日志条目中将不存在匹配的规则编号_。

虽然由于数据包无论如何都被丢弃了，我们通常不关心这种情况，但在尝试排除故障时，缺少导致丢弃动作的记录规则编号可能会有点令人困惑。如果需要，可以通过切换 **up_early_drop_optimization** 内核变量来禁用这种“早期丢弃”行为，如这里所述：sk111643: Early Drop - dropping connection before final rule match。

## SecureXL 会话速率加速（Accept Templates）

在我们不断致力于减少防火墙工作实例在 F2F 路径中为网络流量查找匹配规则所消耗的 CPU 量的过程中，我们来到了 SecureXL Accept Templates（有时也称为“会话速率加速”）。为流量形成 Accept Templates 在第 7 章中仅被简要提及，它是 SecureXL 的第二大主要组件。在该章中，通过各种处理路径的 SecureXL 吞吐量加速进行了详细讨论。为尽可能避免规则库查找而形成 Accept Templates，与在第 7 章中广泛介绍的 SecureXL 吞吐量加速是完全不同的功能。请注意，SecureXL Accept Templates 仅适用于网络策略（即防火墙策略）层中的规则匹配。

虽然前面介绍的基于列的匹配功能已大幅降低规则库查找所带来的开销，但尽可能避免甚至那一点开销仍然是可取的。Accept Templates 本质上会“缓存”先前的规则库查找，这些查找随后可以匹配并重复用于与先前连接实质相似的后续连接。

## 探索：SecureXL Accept Templates

让我们直接深入。在防火墙上运行命令 fwaccel stat：

```
[Expert@FW:0]# fwaccel stat
+---------------------------------------+
|Id|Name |Status |Interfaces |Features   |
+---------------------------------------+
|0 |SND  |enabled |eth0,eth1   |Acceleration,Cryptography
|   |     |        |            |Crypto: Tunnel,UDPEncap,MD5,
|   |     |        |            |SHA1,NULL,3DES,DES,CAST,
|   |     |        |            |CAST-40,AES-128,AES-256,ESP,
|   |     |        |            |LinkSelection,DynamicVPN,
|   |     |        |            |NatTraversal,AES-XCBC,SHA256
+---------------------------------------+
```

```
Accept Templates : enabled
Drop Templates : disabled
NAT Templates : enabled
```

图 8-100：使用 fwaccel stat 检查规则库模板

如果如图所示，“Accept Templates”一行仅显示“enabled”，那太好了！你的 SecureXL 模板机制已完全优化以缓存规则库查找，你无需再做任何操作！

拥有丰富 Check Point 经验的你可能正在想：“等等，这也太简单了，我是不是漏掉了什么？”你没有漏掉任何东西。通常会影响 Accept Templates 正确形成的限制，从防火墙版本 R80.10 开始已大幅放宽。因此，Accept Templating 在某处停止并需要进行调整调整的可能性已大幅降低。

但如果你看到的是这样的情况呢：

```
[Expert@FW:0]# fwaccel stat
+---------------------------------+-------+-------------+-----------------------------+
|Id|Name |Status |Interfaces |Features |
+---------------------------------+-------+-------------+-----------------------------+
|0 |SND |enabled |eth0,eth1 |Acceleration,Cryptography |
| | | | |Crypto: Tunnel,UDP,UDPencap,MD5, |
| | | | |SHA1,NULL,3DES,DES,CAST, |
| | | | |CAST-40,AES-128,AES-256,ESP, |
| | | | |LinkSelection,DynamicVPN, |
| | | | |NatTraversal,AES-XCBC,SHA256 |
+---------------------------------+-------+-------------+-----------------------------+
Accept Templates : disabled by Firewall
Layer Network disables template offloads from rule #7
Throughput acceleration still enabled.
Drop Templates : disabled
NAT Templates : disabled by Firewall
Layer Network disables template offloads from rule #7
Throughput acceleration still enabled.
```

图 8-101：检查规则库模板 – 模板已禁用

这意味着，你的安全策略中具有 Accept 动作的规则 1-6 有资格进行会话速率加速/模板化。在这种情况下，输出中会出现一条额外消息 **Throughput acceleration still enabled**，以澄清 SecureXL 吞吐量加速（第 7 章中介绍）不受此条件影响。规则 7 的配置方式使其不符合模板化条件。_结果，规则 7 之后的所有规则也不符合模板化条件。_ 在后面的章节中，我们将



查看导致规则（#7 在我们的示例中）禁用模板化的原因，以及如何修改或绕过此类规则。

**问题：** 我的防火墙当前连接中有多少个是由 Accept Templates 允许的？

**答案：** 运行 `fwaccel stats -s`:

```
Accelerated conns/Total conns : 6085/6762 (90%)
Accelerated pkts/Total pkts :
F2Fed pkts/Total pkts :
F2V pkts/Total pkts :
CPASXL pkts/Total pkts :
PSLXL pkts/Total pkts :
QoS inbound pkts/Total pkts :
QoS outbound pkts/Total pkts :
Corrected pkts/Total pkts :
```

图 8-102：使用 `fwaccel stats -s` 查看较高比例的模板化优化

本章我们要检查的输出部分只有 **加速连接/总连接** 行；输出的所有其他部分都涉及第 7 章中介绍过的吞吐量加速。**加速连接/总连接：** 显示防火墙状态表中当前连接有多少个匹配了接受模板，并在防火墙工作器上避免了完整的规则库查找；百分比越高越好。

通常，希望连接加速率达到 50% 或更高；75% 或更高是理想的。以这种方式加速的连接避免了在网络访问策略层中进行非常耗费计算资源的安全策略规则库查找。在我们的示例输出中，防火墙状态表中当前正在跟踪的 90% 连接均由接受模板允许。这非常出色，如果您防火墙上的加速连接百分比达到 75% 或更高，则无需再进行任何进一步的会话速率加速调优。

但是，您更有可能看到类似这样的内容：

```
Accelerated conns/Total conns : 2231/6762 (33%)
Accelerated pkts/Total pkts :
F2Fed pkts/Total pkts :
F2V pkts/Total pkts :
CPASXL pkts/Total pkts :
PSLXL pkts/Total pkts :
QoS inbound pkts/Total pkts :
QoS outbound pkts/Total pkts :
Corrected pkts/Total pkts :
```

图 8-103：使用 `fwaccel stats -s` 查看较低比例的模板化优化

这几乎可以肯定是一台在 fwaccel stat 输出中未显示“接受模板：已启用”的防火墙，可能通过一些策略调优来帮助最大限度地减少规则库查找开销，从而受益。

## SecureXL 接受模板背景

在第 7 章中我们指出，与新连接关联的第一个数据包始终会发送到防火墙工作器实例进行处理。防火墙工作器会验证该连接是否没有现有匹配模板，如果没有，则使用列匹配进行规则库查找。假设连接被接受（无论是由匹配的接受模板还是规则匹配），防火墙工作器会计算连接所需的检查级别，并确定满足这些要求所需的处理路径。这可能包括将连接的所有未来数据包卸载到 SecureXL（如果连接可以完全加速），或将连接分配给 PSLXL 或 CPASXL 路径，以便在防火墙工作器中进行未来处理。如果连接是由规则库匹配允许的，防火墙工作器还会尝试形成接受模板，以高效匹配未来与该连接大体相似的连接。

## 最大化 SecureXL 接受模板化的策略调优

在上一节中，运行 fwaccel stat 时我们看到类似这样的内容：

```
[Expert@FW:0]# fwaccel stat
+--------------------------------------+
|Id|Name |Status |Interfaces |Features    |
+--------------------------------------+
|0 |SND  |enabled|eth0,eth1  |            |
|  |     |       |           |Acceleration,Cryptography |
|  |     |       |           |Crypto: Tunnel,UDPEPcap,MD5, |
|  |     |       |           |SHA1,NULL,3DES,DES,CAST, |
|  |     |       |           |CAST-40,AES-128,AES-256,ESP, |
|  |     |       |           |LinkSelection,DynamicVPN, |
|  |     |       |           |NatTraversal,AES-XCBC,SHA256 |
+--------------------------------------+
Accept Templates : disabled by Firewall
Layer Network disables template offloads from rule #7
Throughput acceleration still enabled.
Drop Templates : disabled
NAT Templates : disabled by Firewall
Layer Network disables template offloads from rule #7
Throughput acceleration still enabled.
```

图 8-104：SecureXL 接受模板部分禁用

显然，安全策略规则 7 中有某些内容从该点开始禁用了策略中的接受模板。但那是什么？

| 编号 | 名称 | 源 | 目标 | VPN | 服务 | 操作 | 跟踪 |
|------|------|-----|------|-----|------|------|------|
| 7 | Other Access | DMZNets2 | Internal_Net | Any | ALL_DCE_RPC | 接受 | 日志 |

图 8-105：使用禁用模板化的服务的安全策略规则

在 R80.10 及更高版本的防火墙上，可能阻止模板形成的列表非常短：

- 具有 RPC/DCOM/DCE-RPC 服务的规则
- 某些很少使用的复杂服务（例如 http_mapped、ftp_mapped）以及带有自定义匹配条件的 Other 类型服务
- 具有用户或客户端身份验证操作的规则。（这些是旧版功能，已被身份感知取代）

在 SecureXL 中禁用接受模板形成的规则正在使用上述列出的对象类型之一。首先，您是否仍需要该规则？它的命中数是多少？如果为零，请尝试禁用该规则，重新安装策略，然后再次运行 `fwaccel stat`。现在查看是哪条规则（如果有）在禁用模板化。如果您能够重复此过程足够多次，直到 `fwaccel stat` 报告：

**接受模板：已启用**

您可以继续，网络策略层中所有操作为“接受”的规则都可以完全模板化。但是，如果您无法简单删除或禁用阻止模板形成的规则，因为它发挥着关键功能，那么您基本上有两个选择：

1. 将有问题的规则尽可能下移到规则库底部，以便其上方的更多规则有资格进行模板化；特别是，如果可能，请尝试将有问题的规则下移到命中数较高的规则下方。如果在防火墙上使用 R80.10+，最需要担心的情况是策略中存在 RPC/DCOM/DCE-RPC 服务；请将使用这些服务的规则尽可能下移到策略底部。移动规则在策略验证期间始终有可能导致规则隐藏冲突，因此您可能需要进行一些实验。
2. 将命中数最高的规则向规则库顶部移动。这样做会使这些规则有资格进行模板化，但由于列匹配算法，否则不会真正减少规则库查找开销。虽然从性能角度来看，第二种技术往往能带来最大的性价比，但不幸的是，命中数最高的规则往往是非常通用的规则，它们在源、目标和/或服务字段中使用大型网络或“任何”。尝试按当前配置将这些规则向上移动到规则库中，在策略验证期间很可能会引发大量规则隐藏错误。

绕过此问题的一种方法是确定高度利用的通用规则的源、目标和/或服务字段中的哪些特定元素导致了最多命中。例如，在大多数规则库的末尾往往有一条允许所有内部用户访问 Internet 的规则，它看起来类似于这样：

| 编号 | 名称 | 源 | 目标 | VPN | 服务 | 操作 | 跟踪 |
|------|------|-----|------|-----|------|------|------|
| 5 | 20M | Internal_Nets | Internet | Any | Approved_Ports2 | 接受 | 日志 |

图 8-106：典型的出站 Internet 访问策略规则

尝试将此规则移动到策略顶部附近（可能就在防火墙隐身规则之后）几乎肯定会引发大量规则隐藏错误，从而阻止您安装策略。这通常是由于服务字段设置为“任何”，或包含大量已批准端口所致。但是，假设您确定该规则中用户访问 Internet 时使用最多的服务是 http、https 和 ssh。如果您拥有监控模块许可证，可以通过运行“顶级服务”实时报表，或过去一周的 SmartView Monitor“顶级服务”历史报表来轻松确定这一点。

现在，在防火墙隐身规则下方创建一个新的“拆分”规则，如下所示：

| 编号 | 名称 | 源 | 目标 | VPN | 服务 | 操作 | 跟踪 |
|------|------|-----|------|-----|------|------|------|
| 2 | 0 | Any | R8030 | Any | Any | 丢弃 | 日志 |
| 3 | 0 | Internal_Nets | Internet | Any | http https ssh | 接受 | 日志 |

图 8-107：从较低规则中拆分服务的新模板化规则

原始通用规则保留在规则库底部，除了从 Approved_Ports2 组中删除 http、https 和 ssh 服务外，其他均未更改。现在



绝大多数出站Internet流量可以通过Session Rate Acceleration进行模板化。您的新规则与较低规则之间可能存在少量服务冲突，但与将此新上层规则的Service字段保留为“Approved_Ports”相比，这些冲突可能相当容易处理！根据您以这种方式尝试拆分的规则，您可能还需要在Source和/或Destination列中替换比“Any”更具体的内容。

我们在策略中创建了一个“SecureXL Templating Optimized Rules”部分，用于放置策略顶部命中次数较高的规则。理想情况下，任何命中次数较高的规则（在“Hits”字段中会以红色或橙色条的形式直观显示）都应移动到策略的这一部分。规则库中过于笼统而不适合移动到那么高位置的规则，应将其部分拆分为规则库中更高位置的规则，如前所示。

现在查看策略底部原始通用规则发生了多少次命中。它应该会显著减少；从SmartConsole的Logs & Monitor选项卡中，设置过滤器仅查看与较低通用规则匹配的流量。如果您看到大量针对较低规则的匹配，而该服务恰好仍在匹配此规则的“Approved_Ports”Service字段，请考虑将该服务“拆分”到您先前创建的上层规则中！根据需要处理任何规则隐藏错误。反复操作，直到绝大多数命中都发生在规则库“SecureXL Templating Optimized Rules”部分的上层优化规则上。

如果您的规则库中似乎仍有某些内容在禁用Session Rate Acceleration模板化，请查阅sk32578: SecureXL Mechanism，以获取导致这种情况的当前和权威列表。请务必查看SK中的Acceleration of connections (templates)部分，而不是涵盖“Acceleration of packets”的部分！

## 其他可能禁用Accept模板化的情况

匹配安全策略规则的某些单个连接无法进行模板化，但它们的存在不会干扰后续规则的模板化过程。在调整SecureXL Session Rate Acceleration时，这是混淆的主要来源。例如，服务FTP通常被引用为“禁用加速”。这*不*意味着在规则中使用FTP服务会禁用其下所有后续规则的模板化；它只是意味着单个FTP连接本身可以被模板化，并且在防火墙路径中始终会产生完整的安全策略规则库查找。引用FTP服务的规则下方的后续规则仍然可以被模板化。还有哪些其他类型的连接无法单独进行模板化？

- VPN流量无法单独进行模板化。正在加密到出站VPN隧道或从入站VPN隧道解密的连接，不符合通过Accept Templates进行Session Rate Acceleration的资格。
- 复杂连接（FTP、H323、SQL、FTP等）无法单独进行模板化。“复杂连接”通常定义为会动态打开数据端口的协议。
- 非TCP和非UDP流量（包括ICMP和GRE流量）无法单独进行模板化。只有TCP连接和UDP流量有资格进行模板化。

再次强调，这些情况在您的安全策略规则库中的存在不会阻止后续规则的模板化；它只是排除了对这些单个连接使用模板化。

## 网络策略层建议

本章迄今提供的策略调优建议具有通用性，适用于所有访问控制策略层。在本节中，我们将主要关注网络策略层的具体建议，该层主要通过IP地址和端口号来匹配连接。

- 1. 如果在R80+管理中使用Ordered layers，请尝试在始终首先评估的Network策略层中，根据安全区域、IP地址和端口号尽可能丢弃流量。如果使用Unified/Inline layers，仅在顶层使用安全区域、IP地址和/或服务来匹配规则，然后仅在子规则中调用应用程序/类别（APCL/URLF）和内容类型（Content Awareness）。如果使用Unified/Inline layers，请勿在顶层网络层中指定“Facebook”或“Twitter”等应用程序类型；仅指定http和https等服务（端口号）。遵循这些建议将确保在调用任何更耗性能的 blade 进行额外检查之前，尽可能早地丢弃最大量的流量。

- 2. 尝试将命中次数最高的规则放在规则库顶部，同时注意不要影响安全性。由于之前讨论过的新列匹配（Column-based Matching）功能，此建议提供的“性价比”不再像以前那么高。如果显示的命中计数数据似乎不准确或不完整，强烈建议查看sk79240: Hit Count debugging。在SmartConsole中，命中计数列通常默认隐藏，右键单击任何列标题并勾选“Hits”框以使其再次可见。如果您的策略非常大，尝试滚动查找命中次数最高的规则可能会有点挑战性，因为无法按命中次数对规则进行排序。但是，您可以使用一个捷径：直接在防火墙上运行命令 cpsat stat blades。该命令将以非常简洁的显示方式展示当前已安装策略中命中次数最多的规则。

- 3. 创建一条规则来匹配并丢弃所有广播流量，且不记录日志。

![](img/5214c9d373b0b50ce0e82c177e1d30e2_295_0.png)

警告：如果在防火墙的Gaia OS中设置了DHCP或DHCP中继，此规则将阻止各种形式的DHCP正常工作。您需要在此新规则之前添加一条显式规则，允许服务 dhcp-request & dhcp-reply。

```
For example suppose the firewall has 4 interfaces:
eth0: 129.82.102.32/24
eth1: 10.1.1.1/24
eth2: 192.168.1.1/24
eth3: 172.16.16.1/16
```

创建五个如下所示的主机对象：
OutsideBC: 129.82.102.255
DMZBC: 10.1.1.255
DMZ2BC: 192.168.1.255
InternalBC: 172.16.255.255
AllOnesBC: 255.255.255.255

将所有五个主机对象放入名为“Broadcast_Nets”的组中。现在在防火墙的隐身规则之前创建一条类似这样的早期规则：

| 编号 | 命中 | 源 | 目的地 | VPN | 服务和操作 | 跟踪 |
|---|---|---|---|---|---|---|
| 1 | | * Any | Broadcast_Nets | * Any | * Any Drop | None |

图8-108：广播日志抑制策略规则

现在，所有原本就不会被允许穿过防火墙的广播IP流量都将被静默丢弃。发往 ff:ff:ff:ff:ff:ff 的第2层MAC地址广播和组播MAC地址仍将正常工作，因此ARP和VRRP等协议不会受此规则影响。

- 4. 清理垃圾内部流量。在检查日志时，创建一个仅匹配来自内部网络和DMZ的数据包的源过滤器。在操作列中添加另一个过滤器，仅显示Drop和Reject操作。您是否看到内部系统不断尝试使用被禁止的协议（如NTP、DNS、NNTP、SNMP和POP3/IMAP）连接到某个位置，而这些连接正被您的安全策略阻止？联系这些系统的管理员，告诉他们要么关闭这些功能，要么对其进行修改，以便停止不断尝试通过防火墙访问这些被禁止的服务。通常，在这方面会有少数几个非常糟糕的违规者，一旦他们整改，防火墙上就能节省惊人的策略评估和日志开销。如果他们拒绝整改，或强制他们整改会引发OSI第8层问题（公司政策风暴），请查看速率限制


第12章中讨论的功能，可以在对防火墙性能影响最小的情况下高效限制其流量。

- 5. 删除未使用的对象。在 SmartConsole 中打开对象资源管理器窗口，选择“未使用的对象”，而不是默认的“所有”。将出现未在任何策略中引用的所有对象列表。打开列出的每个对象进行编辑并检查其 NAT 选项卡。如果对象上的“自动 NAT”复选框未使用，则可以安全删除。在不检查其 NAT 选项卡的情况下删除对象可能会破坏部分配置，因此请小心！

- 6. 避免使用 Reject 操作。由于生成负确认（NACKs）会带来额外开销，安全策略规则中的“Reject”操作几乎不应使用；请改用 Drop 操作。

- 7. 如果可能，请确保 Accept 模板已完全启用。如前所述，将禁用 SecureXL Accept 模板的规则尽可能移到规则基底部。使用 `fwaccel stat` 检查 Accept 模板状态。

## NAT 策略优化

通常，NAT 策略本身不需要大量优化。在 Check Point 防火墙策略中配置 NAT 有两种可用技术，从防火墙性能角度来看，两者大致等效：

- 自动 NAT：选择网络对象的 NAT 选项卡，配置静态 NAT 或隐藏 NAT，并指定要使用的 NAT 地址。此技术将在 NAT 策略中自动创建所需的 NAT 规则。
- 手动 NAT：通过添加自己的手动规则直接操作 NAT 策略。此技术在指定防火墙如何执行 NAT 时提供了更精细的粒度。

通常建议使用自动 NAT 设置技术。它能很好地处理大多数 NAT 场景，并有助于掩盖 NAT 工作原理的一些内部细节（例如需要处理代理 ARP）。如果自动设置技术正在处理防火墙上的所有 NAT，那么在 NAT 策略优化方面几乎无需做什么。快速查看 NAT 策略会发现，自动生成的 NAT 规则顺序无法更改（所有自动静态 NAT 之后始终是所有自动隐藏 NAT），甚至没有“命中计数”列可供查看。

如果在防火墙上使用手动 NAT 规则，根据本章中的其他一些建议，你的第一反应可能是将你怀疑（但无法确认）是最常被命中的手动 NAT 规则移到 NAT 策略顶部。然而，由于防火墙使用了 NAT 模板和 NAT 查找缓存，这样做从性能改进的角度来看几乎没有任何效果。

### SecureXL NAT 模板

NAT 模板是相对较新的功能，从 R80.20 版本开始默认启用。NAT 模板是针对已匹配 SecureXL Accept 模板的新连接所查询的第一层 NAT 缓存，随后是下一节中讨论的更古老的 NAT 缓存。这两项功能的目标都是在新连接开始时避免在 NAT 规则基中进行完整的匹配 NAT 规则查找。与所有其他策略层不同，NAT 策略无法利用基于列的匹配（或安全区域对象），因此在包含数千条规则的 NAT 策略中查找匹配项所产生的 CPU 开销可能非常大。

要检查 NAT 模板功能的状态，请运行 `fwaccel stat`:

| ID | 名称 | 状态 | 接口 | 功能 |
|:---|:---|:---|:---|:---|
| 0 | SND | 已启用 | eth0,eth1 | Acceleration,Cryptography<br>Crypto: Tunnel,UDPIEncap,MD5,<br>SHA1,NULL,3DES,DES,CAST,<br>CAST-40,AES-128,AES-256,ESP,<br>LinkSelection,DynamicVPN,<br>NatTraversal,AES-XCBC,SHA256 |

Accept 模板 : 已启用  
Drop 模板   : 已禁用  
NAT 模板    : 已启用  

图 8-109: 使用 fwaccel stat 检查 NAT 模板状态

只要“NAT 模板”行仅显示“已启用”，即可正常使用；实际上无法进行进一步调整。请注意，如果本章前面讨论的“Accept”模板的形成因规则基配置条件而停止，NAT 模板的形成也将停止：

| ID | 名称 | 状态 | 接口 | 功能 |
|:---|:---|:---|:---|:---|
| 0 | SND | 已启用 | eth1,eth2,eth3,eth4 | Acceleration,Cryptography<br>Crypto: Tunnel,UDPIEncap,MD5,<br>SHA1,NULL,3DES,DES,AES-128,<br>AES-256,ESP,LinkSelection,<br>DynamicVPN,NatTraversal,<br>AES-XCBC,SHA256 |

Accept 模板 : 由防火墙禁用  
Layer Network 从规则 #42 禁用模板卸载  
吞吐量加速仍处于启用状态。  
Drop 模板   : 已禁用  
NAT 模板    : 由防火墙禁用  
Layer Network 从规则 #42 禁用模板卸载  
吞吐量加速仍处于启用状态。  

图 8-110: 策略条件禁用的 NAT 模板

## 访问控制策略调优

如果 NAT 模板已禁用且您的网关使用的版本至少为 R80.20 并带有最新的 GA Jumbo HFA，建议启用它们以获取其提供的性能优势：sk12100: SecureXL NAT 模板。

### NAT 缓存

由网络访问层接受的涉及 NAT 的新连接的第一个数据包会导致完整的 NAT 规则基查找，除非首先找到匹配的 NAT 模板或 NAT 缓存中的匹配项。本质上，最常见的 NAT 规则基命中被缓存在特殊状态表（**fwx_cache**）中，该表可以在未来的 NAT 查找期间相当高效地确定所需的 NAT 操作。一旦已接受连接的第一个数据包经过 NAT 处理，NAT 规则基及其 **fwx_cache** 表就不会再针对该特定连接被查询，因此现有连接的数据包所应用的 NAT 在连接的第一个数据包之后永远不会更改。

默认情况下，此 NAT 缓存每个防火墙工作进程实例最多可包含 10,000 个缓存的 NAT 条目，缓存条目默认在 30 分钟后从表中过期。每当 NAT 规则基中出现“原始数据包”NAT 规则匹配时，与匹配的 NAT 规则关联的属性将缓存在 **fwx_cache** 表中，以及在“转换数据包”下要执行的必要 NAT 操作。如果出现具有匹配属性的已接受连接，则不会再查询 NAT 规则集本身，而是匹配缓存的 NAT 操作，从而节省了完整 NAT 规则基查找的开销。

您的防火墙上实际使用了多少潜在的 NAT 缓存条目？运行命令 `fw tab -t fwx_cache -s:`:

```
[Expert@firewall:0]# fw tab -t fwx_cache -s
HOST       NAME         ID   #VALS #PEAK #SLINKS
localhost  fwx_cache     8116 455   4518  0
[Expert@firewall:0]#
```

图 8-111: 显示 NAT 缓存统计信息

#VALS 指示所有防火墙工作进程实例上当前缓存的 NAT 条目数，#PEAK 指示自防火墙上次启动以来表中使用的条目峰值。如果 #VALS 和 #PEAK 都远小于 10,000，则要么您的防火墙上没有进行大量 NAT，要么防火墙路径中已经发生了最大级别的 NAT 缓存，无需采取任何操作。请注意，安装策略会自动清除 fw_cache 的内容，因此在检查缓存统计信息（如上所示）之前，请确保防火墙已安装策略一段时间。如果 NAT 策略中使用了动态对象，并且它们接收到更新，此事件也会导致 NAT 缓存被清除。

但是，如果 #PEAK 显示 10,000 或更多呢？首先，请不要担心。在 NAT 缓存表中使用那么多或更多条目不会导致中断或以其他方式阻碍流量；它只会导致比原本更多的 NAT 规则基查找，这确实会轻微影响性能。那么，我们如何评估是否应该增加 NAT 缓存大小呢？

目前无法获取 NAT 规则的命中计数，因此没有直接方法确定哪些 NAT 规则匹配最多。但是，您可以直接在实时网关的 fw_cache 表中查找，以了解哪些 NAT 规则使用最多。fw_cache 表确实会跟踪缓存条目的 NAT 规则编号；这个冗长的命令将显示前 20 个最常缓存/命中的 NAT 规则:

```
fw tab -u -t fw_cache | awk '{ print $3 }' | cut -c5-8 | \
sort -n | uniq -c | sort -nr | head -20
```

（注意此命令第 1 行末尾的 '\' 是反斜杠，允许我们将同一命令继续到新行）




希望你现在对 NAT 策略中最常命中的规则有了很好的了解。但接下来的大问题是：如果 fwx_cache 表的 #PEAK 值为 10,000 或更多，那么潜在地增加 NAT 缓存大小能起多大作用？这个问题没有直接的回答方法，但有一种方法可以查看 NAT 缓存在当前大小下目前节省了多少 CPU 开销：我们可以简单地将其关闭，看看防火墙上的 CPU 利用率会发生什么变化!!

要做到这一点，在单独的窗口中运行命令 mpstat 1。该命令将每秒显示一次 CPU 利用率（user/sys/sys/hi，与 top 命令中显示的相同）。让命令运行一段时间，以便很好地了解防火墙当前的 CPU 负载。现在在单独的窗口中使用以下命令动态禁用 NAT 缓存：fw ctl set int fwx_do_nat_cache 0。更改后密切观察 CPU 利用率。它是上升、下降还是保持不变？根据你迄今观察到的情况，你可能可以得出自己的结论，但一般来说，如果 CPU 负载保持不变或下降（且之前的 #PEAK 显示至少为 10,000 或设置的任何限制），增加 fwx_cache 将无济于事。但是，如果总体 CPU 负载上升了，尤其是上升很多，增加 fwx_cache 大小可能会有帮助，尤其是当你拥有大型 NAT 规则库（1500+ 条规则）时。

在考虑增加 NAT 缓存大小之前，请确保防火墙有足够的空闲内存（运行 free -m）。fwx_alloc 表默认每个防火墙工作进程实例最多可有 10,000 个条目，每个条目似乎消耗约 50 字节内存，因此 fwx_alloc 默认每个防火墙工作进程实例最多可消耗 500,000 字节 RAM（约 500KB）。要增加 NAT 缓存大小，请参阅 sk21834：如何修改与 NAT 缓存表相关的属性值。

如果你确定需要增加它，我建议先将 fwx_cache 大小加倍 – 请抵制将其提高到极高值的冲动，因为这可能会引起其自身的问题。增加值后，再次运行前面显示的命令以评估更改的影响，如果仍然需要增加，请尝试再次加倍。只是在完成时，不要忘记通过将 fwx_do_nat_cache 设置回 1 来重新打开 NAT 缓存！

## 每个目标 50K Hide NAT 连接限制

使用自动 NAT 设置技术为网络对象设置 Hide NAT 时，只能指定一个 IP 地址来隐藏在其后，无论隐藏 IP 地址是你自己输入的还是防火墙本身的地址。所有形式的多对一 Hide NAT 操作（无论防火墙供应商如何）都会重新映射转换数据包中的源端口号。执行此重新映射是为了确保响应流量可以定向到最初发起连接的正确内部主机。不幸的是，可用的总端口号数量有限：65,535。

Check Point 防火墙默认使用端口 10,000-60,000 对 Hide NAT 流量进行源端口重新映射。因此，通过单个隐藏地址发往同一目标 IP 地址的 Hide NAT 并发连接不得超过 50,000 个。单个 Hide NAT 地址背后可以同时隐藏远多于 50,000 个连接，但前提是目标 IP 地址全部唯一。（请注意，IP 协议号，例如 TCP (6) 和 UDP (17)，也可以与目标 IP 地址一起用作区分符，但受 Hide NAT 问题影响的流量大多数情况下仍然使用 TCP）。因此，如果各种网络隐藏在单个 Hide NAT 地址后面，并且它们都使用 TCP 发往同一目标 IP 地址，则并发连接的硬限制为 50,000 个。

那么，当第 50,001 个使用相同外部隐藏地址发往同一目标 IP 的连接尝试启动时会发生什么？它会被防火墙丢弃（即使安全策略已接受它），并且日志中会出现令人畏惧的“NAT Hide failure - there are currently no available ports for hide operation”错误消息。使用相同 Hide NAT 发往同一目标 IP 的新连接将继续被防火墙丢弃，直到某些源端口“释放”出来用于重新映射。请注意，Hide NAT 地址耗尽的日志机制在 R80.30 Jumbo HFA Take 107+ 中已得到显著增强，通过添加“NAT Exhausted Pool”实现。有关此新功能的最新更新，请参阅 sk156852：SmartLog / SmartView Tracker 中的“NAT Hide Failure”错误。

NAT 耗尽的感知效果是防火墙性能表现极差，因为发往同一目标 IP 地址的某些连接似乎正常工作，而其他连接似乎挂起。这种效果在基于 HTTP 的连接中非常明显，因为网页的某些部分似乎加载正常，而网页的其他元素则保持空白或在渲染中途停滞。

应对这一限制的典型方法是简单地使用更多外部隐藏地址，让一些内部网络隐藏在一个外部地址后面，而其他内部网络隐藏在另一个单独的外部地址后面。使用 2 个外部地址的此配置理论上会将发往同一目标 IP 地址的总并发连接数增加到 100k。但是，如果第一组网络在其发往同一目标 IP 地址的隐藏地址上达到了 50k 限制，它们能否将新连接“滚动”到另一个隐藏地址？不能！

那么，你现在可能会想知道：我的防火墙上当前有多少个并发连接正在使用特定的 Hide NAT 地址？假设问题中的 Hide NAT 地址是 203.0.113.1，将其转换为十六进制（cb007101）并运行此命令：

```
fw tab -u -t connections | grep -ci cb007101
```

将报告的数字除以 2，即可得到答案。结果必须除以 2，因为每个 NAT 后的连接由 2 个流表示，一个出站（c2s）和一个入站（s2c）。请记住，只要目标 IP 地址是唯一的，报告值可以大于 50,000。

## 避免限制：“多对少”NAT 配置

如果存在许多用户使用相同 Hide NAT 地址访问特定目标 IP 地址的情况（如果连接是到 Internet 上的多样化系统，这并不典型），则可以设置我所称的“多对少”Hide NAT。顾名思义，它涉及将内部网络隐藏在多个外部 IP 地址后面。添加到等式“少”的一侧的每个外部 IP 地址都允许另外 50,000 个并发连接到同一目标 IP 地址成功进行 Hide NAT。

自 R75 版本左右起，通过手动 NAT 规则即可实现“多对少”Hide NAT。以下是配置它的快速概述；本节末尾提供了关键元素的截图：

- 1. 创建手动 NAT 规则
- 2. 在“原始源”列中，放入要隐藏的内部网络对象（或内部网络对象组）
- 3. 此手动 NAT 规则的“转换源”必须是 IP 地址范围对象（网络对象无效），并配置为要隐藏在其后的“少”数地址的可路由范围
- 4. 在“转换源”列中添加 IP 地址范围对象后，默认会设置为静态，右键单击它并强制设置为隐藏模式
- 5. 如果你要从 Internet 可路由地址范围中插入这些“少”的外部地址，该范围位于防火墙外部接口与 Internet 边界路由器之间的脏子网上，则必须为“少”范围中的所有地址添加手动静态代理 ARP。有关如何执行此操作的详细信息包含在 sk30197：为手动 NAT 配置代理 ARP。但是，如果你使用的是 R80.10+ 防火墙代码，可以将防火墙配置为自动为手动 NAT 创建代理 ARP 条目。此功能在 R80.10+ 中默认未启用，但可以按此处指定的方式启用：sk114395：安全网关 R80.10 上手动 NAT 规则的自动代理 ARP 创建。

![](img/5214c9d373b0b50ce0e82c177e1d30e2_305_0.png)

> 警告：如果如上所述“摘选”了可路由地址，则在防火墙上为“少”范围中的每个地址添加静态代理 ARP 失败，会导致某些内部主机出现看似随机的连接失败，而其他主机则不会。这些故障将非常难以诊断；使用命令 `fw ctl arp` 验证防火墙认为需要为其提供代理 ARP 响应的 IP 地址。

一旦设置了多对少 NAT，内部隐藏系统将始终从“少”范围中分配到相同的外部 IP 隐藏地址。选择



决定将特定内部主机隐藏在哪个 "IP" IP 地址后面取决于该主机的 IP 地址。例如，如果我们内部使用 192.168.1.0/24 并隐藏在 203.0.113.17-203.0.113.120 后面，内部主机 192.168.1.3 可能会为其所有连接分配 203.0.113.18，而 192.168.1.134 可能会为其所有连接分配 203.0.113.20。与内部 IP 关联的 "IP" 隐藏地址永远不会改变（除非 "IP" IP 范围本身发生变化）。此地址分配行为在此简要提及：sk105302: Traffic NATed behind an Address Range object is always NATed behind the same IP address.

以下是显示 "many-to-fewer" Hide NAT 配置主要元素的屏幕截图：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_306_0.png)

## 图 8-112: 多对少 Hide NAT 设置示例

## APCL/URLF 策略层 – 清理规则

在 R80+ 管理之前，当遇到“清理规则”这一短语时，大多数 Check Point 管理员都会认为该术语指的是典型防火墙规则库中最后一条显式创建的规则。该规则会匹配任何未匹配上位于其之上的规则的其他流量，将其丢弃，并且通常也会记录日志。大多数 Check Point 管理员也知道防火墙主规则库末尾处不可见的所谓“隐式清理规则”。被此最终隐式规则丢弃的流量有时也被称为“从规则库末尾掉出”的流量。但是，如果规则库末尾已经存在一条显式创建的清理规则，则此情况永远不会发生，因为隐式清理规则永远无法到达。“除非流量被明确允许，否则拒绝”的整个概念是包括 Check Point 在内的每个供应商防火墙的基本组成部分。

但是，如果您有任何针对所有内部用户允许所有应用程序/类别的显式创建的 APCL/URLF“清理”规则，则需要小心所使用的 Track 设置，以避免不必要地将大量匹配流量拉入 PSLXL 路径。请记住，有序的 APCL/URLF 策略层末尾没有像网络策略层末尾那样的“隐式丢弃”；如果未匹配任何 APCL/URLF 规则，连接将简单地继续，而不会执行任何应用程序识别或 URL 分类。下一张屏幕截图中的示例策略中，APCL/URLF 策略“从末尾掉出”的流量可能有资格由 SecureXL 加速。

但是，在 R80+ 管理下，围绕隐式清理规则动作的歧义已得到显著澄清，如以下两张屏幕截图所示：

| 序号 | 源 | 目标 | 服务和应用程序 | 动作 |
| :--- | :--- | :--- | :--- | :--- |
| 1 | DNS 服... | 外部... | domain-udp-Pro..., domain-tcp-Prot... | 接受 |
| 2 | 企业..., 分支... | 互联网 | Inappropriate Si... | 丢弃, Blo... |
| 3 | HR | 互联网 | Facebook, Twitter, LinkedIn | 通知, Acc..., On, Per... |
| 4 | 企业..., 分支... | 互联网 | YouTube, Vimeo | 询问, Cor..., On, Per... |
| 5 | 任何 | 互联网 | Blocked URLs | 丢弃 |
| 6 | 企业..., 分支... | 互联网 | 社交网络, 流媒体..., P2P 文件共享 | 丢弃, Blo... |

图 8-113: SmartConsole 标记的缺失显式清理规则

![](img/5214c9d373b0b50ce0e82c177e1d30e2_309_0.png)

![](img/5214c9d373b0b50ce0e82c177e1d30e2_309_1.png)

图 8-114: 更改隐式清理规则的默认动作

如第一张屏幕截图所示，如果策略层中不存在显式清理规则，将出现一条通知，说明如果流量“从该策略层末尾掉出”，默认动作将是什么。第二张屏幕截图显示，管理员可以切换策略层的隐式清理动作。

因此，在我们之前的示例中，APCL/URLF 层中缺少显式清理规则导致流量通过“从末尾掉出”而有资格由 SecureXL 加速，但该流量未被记录。假设您想要记录该流量，但又希望保持流量有资格由 SecureXL 进行完全加速。

以下屏幕截图中显示了我们 APCL/URLF 层的两条显式清理规则，一条会提供日志记录但保持流量有资格由 SecureXL 进行完全加速，另一条会提供日志记录但也会将所有匹配流量拉入 PSLXL 路径。您能猜出是哪一条吗？

| 序号 | 源 | 目标 | 服务和应用... | 动作 | 跟踪 |
| --- | --- | --- | --- | --- | --- |
| 3 | Int_Nets | 互联网 | * 任何 | 接受 | 日志 |
| 3 | Int_Nets | 互联网 | * 任何 | 接受 | 详细日志 |

图 8-115: APCL/URLF 显式清理规则比较

流量不必“从 APCL/URLF 策略层末尾掉出”才能保持有资格由 SecureXL 加速，只要它匹配的规则的 Track 为“None”（如隐式清理规则的情况）或“Log”即可。指定“详细日志”或“扩展日志”将把匹配流量拉入 PSLXL 路径，以提供所请求的增强日志记录。如果您不需要这种详细级别的日志记录，请将显式清理规则的 Track 列保留为“None”或“Log”。这对于以 LAN 速度穿过防火墙的流量尤其重要，例如内部网络与 DMZ 之间的流量。请注意，如果在 APCL/URLF 规则的 Track 列上设置了“会计”选项，则不会影响加速资格，因为 SecureXL 内置了会计功能。“会计”Track 选项将在本章后面介绍。

对于仅基于 IP 地址和/或端口号做出过滤决策的网络策略层，使用带有丢弃动作的显式清理规则仍然合适，且不会对流量的潜在加速产生任何影响。

## APCL/URLF 最佳实践摘要

在本节中，我们将重点介绍 APCL/URLF 策略层的特定建议，这些策略层匹配应用程序类型和/或 URL 类别。许多这些建议的总体目标是确保流量不会在不应该的情况下意外在 PSLXL 路径中被 APCL/URLF 检查。有关配置应用程序控制的最新 Check Point 最佳实践，请参见：sk112249: 应用程序控制最佳实践。

- 1. 确保在执行 APCL/URLF 的策略层的目标列中从不指定对象“任何”；在几乎所有情况下，您都应该使用对象“互联网”代替。请记住，如果防火墙拓扑中任何接口的“接口通往 DMZ”复选框已设置，则 APCL/URLF 将应用于从内部网络发起到这些 DMZ 的连接，而不仅仅是到互联网的连接！

- 2. 同样避免在源列中直接使用“任何”（或通过放置在源列中的访问角色对象的“网络”选项卡）；请始终尝试指定显式内部网络对象和/或组。

- 3. 可以在匹配应用程序和/或 URL 类别的规则中指定限制动作，以限制不需要的或占用带宽的应用程序，如下所示：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_312_0.png)

## 图 8-116: 设置 APCL/URLF 带宽限制

但是请记住，以这种方式定义的限制是按规则共享的，而不是按用户甚至按连接共享。在我们的示例中，所有属于“审计员”组且匹配此规则的用户，每当尝试访问 Facebook 或 Twitter 时，都将共享高达 3Kbps 的带宽。实现更细粒度限制的唯一方法是将其拆分为单独的规则，或启用 QoS 模块，该模块可以执行按连接或按 IP 连接限制（但不能按用户连接限制）。

- 4. 请注意，对应用程序/URL 类别施加的带宽限制在高可用性情况下的防火墙故障转移中不会保留。现有的带有限制的连接将在故障转移中存活并继续，但接管的集群成员将不再对这些现有连接强制执行带宽限制。另请注意，如果“连接持久性”设置



防火墙对象已从默认的“重新匹配连接”更改为“保留所有连接”，在策略安装后，应用于活动连接的 APCL/URLF 限制将不再强制执行。新发起且受限制动作约束的连接仍将正确强制执行限制。有关更多信息，请参见：sk97775: 应用程序控制中的带宽限制。应用程序控制在 ClusterXL 高可用性模式下的集群故障转移中不会保留。

- 5. 通常在 APCL/URLF 策略层的末尾不需要显式清理规则，任何“从策略末尾掉出”的流量都将被接受、不记录，并有资格由 SecureXL 进行全速加速。

- 6. 如果为 APCL/URLF 层创建显式清理规则以记录匹配该规则的流量，请尽可能将跟踪选项设置为“记录”，因为这可能提供所需的日志记录，但仍允许匹配该规则的流量可能由 SecureXL 加速。将跟踪设置为“详细”或“扩展”日志记录会导致匹配该规则的所有流量被拉入 SecureXL 以提供额外的日志记录详细信息，请特别注意与 APCL/URLF 规则匹配且跟踪设置为“详细日志”或“扩展日志”的高速 LAN-to-LAN 流量。

## APCL/URLF 策略：网站分类模式

关于 Check Point URL 过滤解决方案（不包括应用程序控制）的一个鲜为人知的事实是，URL 分类完全基于云。自 R75.40 以来的防火墙版本中，不再每晚下载包含数百万个站点及其类别的大型 URL 数据库；URL 分类由防火墙与 Check Point ThreatCloud“实时”完成。网站分类结果在从 Check Point ThreatCloud 接收后会缓存在防火墙的内存中。在 R80+ 管理的以下屏幕中，有一个名为“网站分类模式”的有争议的设置：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_314_0.png)

图 8-117：APCL/URLF 分类模式：后台还是保持？

默认情况下，它设置为“后台”，从性能角度来看是最佳的，但从安全（以及巨大尴尬）角度来看则不是。请考虑以下情况：

您的合规官员指出，默认情况下，当他们访问公司中无人会访问的新且极其冷门的 URL 时，有时该网站在第一次尝试时就会打开，尽管它应该被阻止。但是，如果在几秒钟后刷新页面，则会正确阻止，并且对所有人都保持阻止状态。您的合规官员表示这是不可接受的，并希望确保 URL 过滤始终在第一次绝对强制执行，即使会造成额外的浏览延迟。您如何确保这一点？

由于 URL 分类的云端查询具有固有特性，当用户首次尝试访问其分类结果尚未包含在防火墙本地缓存中的网站时，通常会出现延迟。但是，默认情况下，“网站分类模式”设置为“后台 – 请求在分类完成前均被允许”。此设置允许用户始终快速打开尚未分类的网站，无需延迟，即使它最初不应该被允许。一旦从 Check Point ThreatCloud 接收到网站分类结果，如果不允许访问该网站，它将立即开始被阻止，所有用户（包括原始请求者）将不再能够访问它。但是，它确实在第一次尝试时打开了，初始用户仍然可以看到它（至少是短暂地）。

这是一个我认为安全需要优先于性能的案例，所有组织都应将“网站分类模式”设置为“保持 – 请求在分类完成前均被阻止”。用户在首次尝试连接未缓存站点时会看到短暂延迟；但只要您的防火墙配置了良好且响应迅速的 DNS 服务器以及快速的 Internet 连接，延迟通常小于 1 秒。一旦站点被分类并填充到防火墙的分类缓存中，访问该站点将不再有用户延迟。请注意，当设置为“保持”时，URL 过滤功能高度依赖 Resource Advisor Daemon 的正常运行；确保此守护进程正常运行的内容在第 11 章中介绍。

## 内容感知提示

在 R80.10+ 防火墙上调用内容感知模块时，以下是建议，它可以匹配特定文件类型和敏感/机密数据类型：

- 1. 如果尝试在同一策略层中同时匹配文件类型和特定内容类型，请先放置匹配文件类型的规则，然后再放置匹配特定内容类型的规则。此规则位置反映了防火墙本身评估内容的顺序，且更高效。

- 2. 使用内容感知功能可能会对防火墙调用进程空间“切换”（如第 11 章所述），以检查某些数据。在策略层中调用内容感知时，请确保将其仅限于来自和前往带宽有限连接（例如 Internet）的流量。具体来说，在调用内容感知时，避免对源或目标使用“任何”，以防止在两个高速内部 LAN 网络之间传输的流量被内容感知检查。

- 3. 如果在访问控制策略中使用内联/统一层，请避免在顶层策略中调用内容感知匹配；如果可能，请将内容感知匹配仅限于子层。

## 杂项策略优化与可见性

本节涵盖了多种主题，可以更深入地了解防火墙如何处理连接，并帮助防火墙与某些特别棘手的应用程序相关网络流量良好协作。

## 连接过期时发送 TCP RST

某些应用程序（例如通过 SQL 连接连接到数据库服务器的 Web 服务器）会创建大量 TCP 连接，但从不在其中发送任何可观的数据。所有有状态检测防火墙（包括 Check Point）都会对所有打开的连接强制执行空闲计时器。Check Point 的 TCP 连接空闲计时器默认设置为 60 分钟。不幸的是，当 Check Point TCP 空闲计时器使 TCP 连接过期时，默认情况下该连接会被静默地从防火墙的状态表中删除，且不会向建立 TCP 连接的两个系统发送任何类型的通知。当其中一个系统尝试在现在已失效的连接中发送一些数据时，防火墙会随即以“TCP 状态不正确”消息将其丢弃。遗憾的是，有些应用程序实在太愚蠢，无法快速意识到连接已失效；它们继续尝试使用该连接，而其流量继续被丢弃。

最终，涉及的一台或两台端系统会发现它们的连接确实且不可挽回地已失效，启动一个立即被防火墙允许的新 TCP 连接，一切又开始正常工作。取决于一台或两台系统花多长时间弄清楚发生了什么，应用程序可能会看起来挂起一段时间，用户对整体应用程序性能的感知会更好。毫无疑问，防火墙将被归咎于应用程序的行为，防火墙管理员必须再次为自己洗清嫌疑。解决此问题有四种方案：

- 1. 在参与不断被空闲超时的 TCP 连接的一台或两台系统上启用 TCP 保持活动。保持活动需要至少每 60 分钟发送一次。这通常不是一个可接受的选择，因为它涉及应用程序系统更改来修复被认为是“防火墙问题”的问题。

- 2. 将服务对象（我们示例中的 sqlnet2-1521）在服务对象的“高级”选项卡上的空闲超时从默认的 60 分钟增加到最多 86400 秒（24 小时）。这可能会有所帮助，但并非万无一失：



![](img/5214c9d373b0b50ce0e82c177e1d30e2_318_0.png)

图 8-118: TCP 服务的会话超时

- 3. 配置防火墙向已空闲超时连接的双方发送 TCP RST 数据包。收到 TCP RST 后，双方会立即意识到连接已中断，并立即发起新连接以恢复情况。要“即时”启用此功能，命令是 `fw ctl set int fw_rst_expired_conn 1`。此设置在重启后不会保留，因此要使其永久生效，请参阅以下内容了解更多详情：sk19746: 如何在 TCP 连接过期时强制安全网关发送 TCP RST 数据包。

- 4. 但在某些情况下，#3 无法完全解决问题，你将不得不进一步采取以下措施：`fw ctl set int fw_reject_non_syn 1`。需要此防火墙设置的经典应用示例是 SAP HANA 流量。当服务器到客户端的 RST 数据包丢失时（例如，由于策略安装或数据包丢失），此设置还会处理客户端端口重用的非状态错误。请注意，此设置很可能会让你友好的审计员/渗透测试员感到不悦，因为防火墙现在会对所有接收到的非状态且 ACK 标志已设置的数据包发出 TCP RST。运行 TCP ACK `nmap` 扫描的审计员会发现它像圣诞树一样亮起，成千上万个端口显示为过滤而非关闭。出于此原因，通常不建议在互联网边界防火墙上使用此设置，但在某些内部防火墙上可能是可以接受的。

## 追踪连接超时

如果你继续遇到连接被防火墙状态表空闲移除的问题（并怀疑防火墙这样做不当），可以配置防火墙开始创建额外的日志详细信息，指明连接因不活动何时从状态表中移除，甚至是否最初成功建立过：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_320_0.png)

图 8-119: 增强型 TCP 状态日志示例

查看 sk101221: TCP 状态日志。可以直接从 SmartConsole 的防火墙对象上配置 TCP 状态日志，如下所示：

- 常规属性
- 集群成员
- ClusterXL 和 VRRP
- 网络管理
- NAT
- HTTPS 检查
- HTTP/HTTPS 代理
- 平台门户
- IPSec VPN
- VPN 客户端
- 日志
  - 本地存储
  - 其他日志记录
- 策略
- 优化
- 命中计数
- 其他

日志转发设置
将日志文件转发到日志服务器：
日志转发计划：
日志文件
当当前文件大小超过：1000 时创建新日志文件
在计划时间创建新日志文件：
高级设置
当磁盘空间低于：100 MBytes 时，停止记录日志。
当日志未保存时重置所有连接。
每 3600 秒更新账户日志
启用 QoS 日志记录
检测新的 Linux LXC 应用程序名称
包含 TCP 状态信息：从不
从不
当连接非正常关闭时
当连接关闭时
当连接状态更改时

图 8-120: 从 SmartConsole 启用 TCP 状态日志

此功能对于排查间歇性挂起或超时、导致应用程序性能下降的连接非常有用。如果你想以人类可读的格式获取防火墙连接表的实时内容（包括连接空闲计时器的当前值），请尝试 `fw ctl conntab` 命令：

```
[Expert@fw:0]# fw ctl conntab
<(outbound, src=[172.31.128.251,40870], dest=[8.8.8.8,53], UDP);
18/40 rule=0, service=domain-udp(333), Ifnsin=2, Ifnsout=2, conn modules: RTM2>
<(inbound, src=[192.0.2.222,1247], dest=[146.20.132.177,80], TCP);
3587/3600 rule=7, tcp state=TCP_ESTABLISHED, service=http(366), Ifnsin=1, Ifnsout=2, conn modules: NAT, RTM2, SeqVerifier>
<(inbound, src=[192.0.2.222,1059], dest=[23.35.204.171,80], TCP);
3554/3600 rule=7, tcp state=TCP_ESTABLISHED, service=http(366), Ifnsin=1, Ifnsout=2, conn modules: NAT, RTM2, SeqVerifier>
<(inbound, src=[192.0.2.222,1162], dest=[74.125.124.113,80], TCP);
3559/3600 rule=7, tcp state=TCP_ESTABLISHED, service=http(366), Ifnsin=1, Ifnsout=2, conn modules: NAT, RTM2, SeqVerifier>
<(inbound, src=[192.0.2.222,1474], dest=[172.217.1.70,443], TCP);
3572/3600 rule=7, tcp state=TCP_ESTABLISHED, service=https(368), Ifnsin=1, Ifnsout=2, conn modules: NAT, RTM2, SeqVerifier>
```

图 8-121: 使用 fw ctl conntab 查看连接空闲计时器

## 日志：账务

TCP 状态日志功能的替代方案是在与问题流量匹配的规则的“跟踪”列中使用“账务”选项。为规则设置此选项时，连接开始时会创建一个 Accept 条目，就像跟踪列设置为日志时一样。但是，一旦连接结束（FIN、RST、空闲超时等），或者如果连接存在足够长的时间（每 10 分钟），原始日志条目就会从“日志”类型转换为“账务”类型。将添加其他信息，例如防火墙路由出口接口、连接时间以及发送和接收的字节数：

### 接受

来自 192.0.2.1 到 192.0.2.80 的 SSH 流量已接受

| 属性 | 值 |
| :--- | :--- |
| 来源 | R8030 |
| 时间 | 今天, 上午 9:20:38 |
| 模块 | 防火墙 |
| 产品系列 | 访问控制 |
| 类型 | 连接 |
| 源 | 192.0.2.1 |
| 源端口 | 51448 |
| 源区域 | 内部 |
| 目标 | R8030 (192.0.2.80) |
| 目标区域 | 本地 |
| 服务 | ssh (TCP/22) |
| 接口 | eth0 |
| 连接方向 | 内部 |

| 属性 | 值 |
| :--- | :--- |
| 数据包 | 1327 |
| 开始时间 | 今天, 上午 9:20:37 |
| 持续时间 | 00:00:19 |
| 字节（发送/接收） | 209.1 KB (0 B \ 192 KB) |
| 客户端入站数据包 | 283 |
| 客户端出站数据包 | 1044 |
| 服务器入站数据包 | 0 |
| 服务器出站数据包 | 0 |
| 客户端入站字节 | 17.1 KB |
| 客户端出站字节 | 192 KB |
| 服务器入站字节 | 0 B |
| 服务器出站字节 | 0 B |
| 客户端入站接口 | eth0 |
| 客户端出站接口 | eth0 |

图 8-122: “账务”日志选项提供的其他统计信息

虽然账务选项可用于推断连接和会话行为，但 R80.10+ 管理中新增的一项名为“会话日志”的功能。启用后，此功能会将多个单独的连接关联到一个单一的“会话”中，并提供额外的日志信息。有关此出色功能的更多信息，请参阅 CheckMates 上名为 "Infinity R80.10 'Cool Feature of the Day' - Session logging" 的主题：Infinity R80.10 "Cool Feature of the Day" - Session logging。

## 你的最终连接跟踪选项：conn_life_cycle.sh

如果你仍然无法弄清楚为什么某些通过防火墙的连接似乎会莫名其妙地失败，请查看文档较为简略的“连接生命周期”调试工具 conn_life_cycle.sh。该工具在 R80.20 中引入，用于与内核调试配合，以连接为中心的视角组织内核调试输出，从而轻松观察连接的生命周期。关于此出色工具的少量文档位于 R80.30 性能调优管理指南第 266 页。

## 测试策略：数据包模式搜索 & fw up_execute

你花了大量时间优化策略层，效果看起来不错。但有个用户打电话给你，问了一个看似无害的问题：“如果我尝试从系统 129.82.102.32 访问系统 2.3.2.2 的 FTP 服务，防火墙会允许吗？”你的策略中有数千条规则，你将如何找出是否有针对这种流量的匹配规则？当然，用户可以直接尝试，但假设他们暂时无法这样做，因为他们正在等待网络团队安装所需的网络端口。这些新系统的上线时间是周日早上 3:00，所以如果不行，用户那时会打电话让你添加一条新的防火墙规则。呃，不用了！让我们现在就查明，并在必要时提前做出更改，这样我们就不会被吵醒了！实现此目的有两种主要方式：从 SmartConsole 进行数据包模式搜索，或使用命令 fw up_execute。

有关如何从 SmartConsole 进行数据包模式搜索的示例，请参阅此处的 CheckMates 文章：数据包模式，一种在 R80.10 中搜索安全策略的新方式。请注意，数据包模式搜索的等效操作也可以在活动防火墙上使用 fw up_execute 命令执行，该命令在 R80.30 命令行界面（CLI）参考指南中有记载，我们的语法为



```
example would be: fw up_execute src=129.82.102.32 dst=2.3.2.2
dport=21 ipp=6
```

虽然 Packet Mode 搜索和 fw up_execute 可以告诉您策略将如何应用，但它们无法告诉您 Gaia 将如何路由与该连接关联的流量。即使您的策略允许某个连接，如果 Gaia 中配置的路由不正确，连接也会失败。要测试路由，请在防火墙的专家模式下使用 ip route get 命令，如下所示：

```
[Expert@fw:0]# ip route get 129.82.102.32
129.82.102.32 via 172.31.128.1 dev eth1 src 172.31.128.251
cache mtu 1500 advmss 1460 hoplimit 64
[Expert@fw:0]#
```

### 图 8-123: 使用 ip route get 测试 Gaia 路由表

测试策略的另一种早期技术是使用数据包注入工具 pinj 来构建您想要测试的精确流量（包含 IP 地址和端口号），然后将其注入防火墙并观察结果。一旦成功注入，数据包将被视为到达防火墙的任何其他数据包，并将针对策略进行评估，创建常规日志条目，如果被接受，将经过所有四个防火墙处理点（i/oO）。当您无法访问相关系统来发送测试流量，但仍想查看防火墙是否会按预期处理某些流量时，这非常方便。使用 pinj 工具，您不仅可以查看数据包是否被防火墙允许，还可以查看 Gaia 如何准确地路由它。不幸的是，在印刷时，pinj 工具仅支持 R80.10 及更早版本的防火墙，并且完全不适用于 R80.20+。有关最新更新，请参见此处：sk110865: Check Point Packet Injector。

如果 pinj 不可用，可以使用的另一个工具是 tcptraceroute；在我们的示例中，我们将按以下方式调用它：tcptraceroute -4 -T -p 21 2.3.2.2：

```
[Expert@fw:0]# tcptraceroute -4 -T -p 21 2.3.2.2
traceroute to 2.3.2.2 (2.3.2.2), 30 hops max, 40 byte packets
1 172.31.128.1 (172.31.128.1) 1.329 ms 1.453 ms 1.286 ms
2 172.31.128.1 (172.31.128.1) 2.017 ms 0.989 ms 1.556 ms
3 96.120.12.57 (96.120.12.57) 22.844 ms 24.485 ms 21.832
4 ae-27-ar01.denver.co.denver.comcast.net (68.86.128.5) 24
```

### 图 8-124: tcptraceroute 示例用法

请注意，使用 tcptraceroute 工具在防火墙本身上注入的流量仅会通过出站 INSPECT 驱动程序处理点（oO），并跳过入站处理点（iI）。另请注意，无法使用 -s 选项指定任意源 IP 地址（例如 192.82.102.32）。

## 访问控制策略调优：关键点

- 正确定义防火墙的接口拓扑对于正确应用“Internet”网络对象以及正在使用的任何安全区域对象至关重要，并可避免违反反欺骗强制执行。
- Geo Policy & GEO 可更新对象可用于基于源或目标地理国家丢弃大量不需要的网络流量，且处理开销极小。
- 从防火墙性能调优角度来看，在安全策略中使用 Ordered 与 Unified/Inline 层之间的差异很小。
- 尽可能在策略层的尽可能多的列中避免使用对象“Any”，尤其是目标列，以帮助最大化 Column-based Matching 和 Early Drop 所提供的性能提升。
- 在 APCL/URLF 策略的目标列中使用对象“Internet”，并尽量避免使用“Any”。
- 会话速率加速使用 Accept 模板来加速新连接的启动，并避免在网络策略层中进行计算开销大的安全策略规则库查找。
- 确保在防火墙工作器实例上完全启用 SecureXL Accept 模板，以节省 F2X 路径中的规则库查找开销。
- NAT 模板默认启用，允许对 NAT 连接进行 SecureXL 模板处理，并且在 NAT 查找缓存之前应用。
- 一条“多对少”手动隐藏 NAT 规则可以允许超过 50,000 个并发连接到同一目标。
- 可通过 TCP 状态日志对从防火墙状态表中空闲超时的 TCP 连接进行增强日志记录；在规则的跟踪列中指定“Accounting”可提供有关匹配连接的其他路由统计信息。
- 策略更改可以使用 Packet Mode 搜索和 fw up_execute 命令进行测试。

# 第 9 章

# 站点到站点 VPN 优化

> 世界上有两种密码学：一种能阻止你的小妹妹读取你的文件，另一种能阻止主要政府读取你的文件。
> 
> - Bruce Schneier

## 简介与发现

在 CoreXL 和 SecureXL 的上下文中，虚拟专用网络（VPN）性能有一组特殊的注意事项。但是，如果您在 Check Point 防火墙上进行大量站点到站点 IPSec VPN 工作，我强烈建议您花时间完整阅读以下 SK：sk104760: ATRG: VPN Core。诚然，它有点冗长，并且只散布着少数与性能相关的小知识点，但对于深入了解 IPSec VPN 在 Check Point 防火墙上的实际工作原理，它绝对非常宝贵。此外，要查看 Check Point 的最新 VPN 相关性能提示，请务必查看 sk105119: Best Practices - VPN Performance。

## 做出决定：本章关注重点（或不关注）

如果您的防火墙未使用站点到站点 VPN，则本章介绍的调优概念不适用，您的时间可能最好花在其他地方。首先，运行 enabled_blades 命令。如果在输出中看不到短语“vpn”，则 IPsec VPN 在您的防火墙上甚至未启用，本章与您无关。

但是，即使输出中出现了“vpn”，也不意味着您的防火墙实际上正在参与任何站点到站点 VPN。要检查此问题，请运行 cpstat -f default vpn。如果加密和解密数据包的值为零，则防火墙未积极参与任何站点到站点 VPN；这假设防火墙已合理运行一段时间，因为这些计数器会被重启清除，因此请使用 uptime 命令验证防火墙已运行至少一周左右。

## 多核 IPsec VPN 与基于路由的 VPN

从 R80.10 开始，R80.10+ 网关上的 IPsec VPN 流量默认现在会在所有防火墙工作器实例之间进行负载平衡，这解决了 R77.30 及更早版本中长期存在的单核限制。可以使用命令 vpn tu tlist 和 vpn tu mstats 来监控跨各种防火墙工作器实例进行负载平衡的 IPsec 连接状态。虽然在 R80.10+ 上通过将内核变量 enable_ipsec_multi_core 设置为零在技术上可以关闭此多核 IPsec 功能，但明确不支持这样做，如 sk118097: MultiCore Support for IPsec VPN in R80.10 and above 中所述。

R80.10+ 防火墙现在还支持同时使用基于路由的 VPN 和 CoreXL。由于长期存在的 CoreXL 限制，基于路由的 VPN 在现实世界中很少使用，它们利用 VPN 隧道接口 (VTI) 和 IP 路由来确定哪些候选流量与 VPN 隧道“相关”并需要加密。目前绝大多数 Check Point IPsec VPN 都是“基于域的”，这意味着 VPN 端点拓扑上的 VPN 域（以前称为“加密域”）设置确定哪些候选流量“相关”并需要加密。

CheckMates 用户 Danny Jung 创建了一个令人印象深刻的“单行”工具，以便从 CLI 轻松显示网关的 VPN 域；此工具可在此处访问：用于在网关上显示 VPN 拓扑的单行工具。

基于路由的 VPN 在利用 VPN 隧道使用 OSPF 等动态路由协议、与远程 VPN 站点交换路由信息，甚至能够通过更改防火墙路由以避免拥塞或不可用的网络链接来动态适应 VPN 故障方面，提供了极大的灵活性。但是需要注意的一个注意事项是；如果防火墙上使用了 VTI，则仍不支持 QoS blade，请参见：sk34086: QoS support on Virtual Tunnel Interfaces (VTI)。请注意，此限制仅适用于 QoS blade，而不适用于 APCL/URLF 策略层中指定的 Limit 动作。

## 3DES 与 AES 及 AES 新指令 (AES-NI)

无论您在防火墙上使用什么代码版本，高级加密标准 (AES) 算法的计算效率都远高于三重 DES (3DES)。将现有隧道从使用 3DES 转换为某种形式的 AES 可以显著降低 CPU 负载，并优化可能在 SecureXL 加速路径的 SND/IRQ 核心上发生的任何 VPN 处理。

当人们意识到 56 位 DES 算法不再提供合理的安全级别时，3DES 算法被仓促引入。3DES 最初设计为直接在硬件上运行，在 Intel/AMD 等通用处理器上通过软件虚拟化时性能较差。然而，AES 算法从一开始就设计为在通用处理器上高效运行，在现实世界中通常比 3DES 快 2-3 倍。

另一个值得验证的功能是防火墙上的 Intel AES 新指令 (NI) 处理器扩展，它可以将 AES 操作从主 CPU 卸载到最近 Intel 服务器级处理器架构的一部分专用硬件中。当今销售的大多数 Check Point 防火墙设备都支持 AES-NI 加速；一般来说，型号编号 5600 及更高的设备支持 AES-NI，但 12200 型号和已淘汰的 Power-1 9000/11000 系列除外。3100 和 3200 防火墙设备型号也支持 AES-NI。





支持 AES-NI 的开放硬件防火墙处理器也可以利用 AES 加速；2011 年以后制造的大多数服务器级处理架构都包含对 AES-NI 的支持。但是，一些供应商默认在服务器的 BIOS 中禁用了 AES-NI 支持（如果是这种情况，请咨询您的开放硬件供应商文档）。将所有隧道从 3DES 转换为 AES，并结合 AES-NI 硬件支持，可以带来真正惊人的 VPN 性能提升。

虽然没有直接的方法来确定防火墙当前是否正在使用 AES-NI，但可以查看防火墙启动时是否检测到了 AES-NI。运行命令 `dmesg | grep AES`。

如果存在 AES-NI 支持，您将看到以下内容：

```
VPN-1: AES-NI is allowed on this machine. Testing hardware support.
VPN-1: AES-NI is supported on this hardware
```

如果 AES-NI 支持不可用，您将看到以下内容：

```
VPN-1: AES-NI is not supported on this hardware.
```

要执行 AES-NI 功能测试并生成上述消息，防火墙上必须已启用 IPsec VPN 模块。验证 AES-NI 是否处于活动状态（如果支持）至少可以使 AES 加密/解密速度提高四倍，因此如果支持且处于活动状态，将现有 VPN 隧道从 3DES 转换为 AES 绝对值得一试。Check Point 有关于不同加密和哈希算法相对性能水平的精彩文章：参见 sk73980: Relative speeds of algorithms for IPsec and SSL。此外，该 SK 还大力赞扬了使用 AES 而非 3DES 以提高性能的优点：sk89850: Slow traffic speed (high latency) when transferring files over VPN tunnel with 3DES encryption。

## IPsec VPN 算法与 SecureXL

虽然将合格的 IPsec VPN 流量卸载到加速路径可以提高整体 VPN 性能，但 SHA-384 哈希算法尚未在 SecureXL 中实现，并将阻止 SecureXL 对使用它的所有 IPsec VPN 流量进行加速。

如上一节所述，防火墙处理器架构中存在 AES-NI 在使用 AES 算法时可以带来巨大收益。通过为第 2 阶段使用 AES 算法的 Galois/Counter Mode (GCM) 版本，可以进一步增加这些收益。在 SmartConsole 中，AES 的 GCM 版本名为 AES-GCM-256 和 AES-GCM-128，它们将数据完整性和加密合并为单个操作，所需 CPU 更少，并且比标准 AES 算法能被 AES-NI 更高效地处理。如果您的防火墙硬件不支持 AES-NI，则使用 AES 的 GCM 版本总体上会比标准 AES 版本稍慢。

在 R80.10 及更早版本中，受这两个基于 GCM 的算法影响的流量在 SecureXL 加速路径中的处理微乎其微，并被强制进入防火墙路径 (F2F)；我很高兴地报告，此限制已在 R80.20+ 中解除，基于 GCM 的 AES 算法现在有资格由 SecureXL 完全加速。

## NAT 穿越 (NAT-T)

另一个可能的性能问题是对 IPsec VPN 流量使用 NAT 穿越 (NAT-T)。当它自动激活时，NAT-T 为 IPsec 流量在 UDP 端口 4500 上提供额外的封装层，以避免中间 NAT 设备违反 IPsec ESP 数据包的数字签名。VPN 流量双重封装带来的额外开销是众所周知的；如果可能，请从两个 VPN 对等体之间移除中间 NAT 设备，但当然这在每种网络架构中并不总是可行。

站点到站点 VPN 中不常用 NAT-T，但在使用 IPsec 而非 SSL/TLS 作为传输的远程访问 VPN 中则非常普遍。没有简单的方法可以查看现有 IPsec VPN 隧道是否正在使用 NAT-T；运行 `tcpdump` 或 `fw monitor` 查找 UDP 4500 流量是查看特定 VPN 是否正在使用 NAT-T 的唯一方法。NAT-T 在防火墙版本 R77.30 中仅部分支持 IPsec 站点到站点 VPN，但现在在版本 R80.10 中已完全支持（但默认未启用；如果需要启用它，请参见以下 SK：sk32664: Check Point Security Gateway initiating an IKE negotiation over NAT-T。

## Diffie-Hellman、PFS 与 VPN 隧道共享

Diffie-Hellman (DH) 是 VPN 使用的一种非常重要的算法，有助于解决一个棘手的问题：两方如何通过像互联网这样完全不安全的介质就一段秘密信息（例如加密密钥）达成一致？DH 正是在每次互联网密钥交换 (IKE) 第 1 阶段协商完成时所做的事情。相对而言，DH 是一项计算开销较大的例程，我们希望尽可能避免使用它，但又不想牺牲 VPN 的安全性。可以选择不同的 DH 组编号，它们决定要使用的 DH 算法的具体变体以及计算中使用的位数。

使用椭圆曲线加密的 Diffie-Hellman (DH) 组 19 和 20 比较低的 DH 组编号产生的 CPU 开销更小，从防火墙性能角度来看更受青睐。较旧的 DH 组 1-14 使用模幂运算 (MODP) 加密，其计算效率较低，而且可以说也不如椭圆曲线加密安全。防火墙上的所有 DH 计算都通过 **vpnd** 进程在进程空间中进行。有关更多信息，请参阅：sk27054: Defining Advanced Diffie-Hellman Groups for IKE in Site-to-Site VPN。

启用后，完美前向保密 (PFS) 指定为每个启动的 IPsec/第 2 阶段隧道执行一次“新鲜”的 DH 密钥计算；该新密钥将用于该单个 IPsec/第 2 阶段隧道，直到其生存期结束（默认 3600 秒或 1 小时）。当未启用 PFS 时，IKE 第 1 阶段中初始 DH 计算派生的原始密钥将被重复用于向同一 VPN 对等体的所有后续 IPsec 第 2 阶段隧道。该同一密钥将在 IKE 第 1 阶段隧道的生存期内重复使用（默认值 1440 分钟/24 小时）。虽然使用 PFS 绝对会提高安全性，但代价是：需要进行更多计算开销大的 DH 计算。虽然启用 PFS 时每 24 小时多出 23 次第 2 阶段 DH 计算听起来不多，但使用名为“每对主机一个隧道”的特定 VPN Community 设置并结合 PFS，会由于 DH 计算数量过多而对防火墙产生明显的性能影响。下面这种看似无害的设置组合...

![](img/5214c9d373b0b50ce0e82c177e1d30e2_335_0.png)

图 9-125：非常糟糕的 VPN 设置

虽然上述 VPN Community 对象配置当然不典型，但已故意夸大以产生戏剧效果。只要使用此 VPN 的流量量相当大且单独通信的 IP 地址数量较多，防火墙上的 CPU 负载将非常惊人，整个防火墙的性能将严重下降。

请注意第 1 阶段和第 2 阶段异常低（但完全合法）的安全关联 (SA) 生存期，PFS 已启用，并且 VPN 隧道共享设置为“每对主机一个 VPN 隧道”。假设在此配置下，VPN 隧道一侧的 100 个唯一主机尝试与隧道另一侧的 100 个唯一主机通信。嗯，作为防火墙管理员，你即将度过一个非常糟糕的一天，因为每两分钟（第 2 阶段 SA 生存期）即将运行一万次非常昂贵的 DH 计算。这是怎么回事？

因为选择了“每对主机一个 VPN 隧道”，所以为每对唯一主机（/32）创建一个唯一的 IPsec/第 2 阶段隧道。每对唯一主机恰好有一个 IPsec/第 2 阶段隧道仅用于彼此通信；如果其中同一主机想要与不同主机通信，则必须启动另一个 IPsec/第 2 阶段隧道。因为启用了 PFS，每次启动新的 IPsec/第 2 阶段隧道时都会执行一次新鲜的 DH 计算。所以基本上，10,000 个 IPsec/第 2 阶段隧道试图启动，并且由于启用了 PFS，每个隧道都需要一次新鲜但计算开销大的 DH 计算。很有趣，是吧？

本节的要点如下：

- 除临时测试目的外，请勿为 VPN 隧道共享设置“每对主机一个 VPN 隧道”。设置“每对子网一个 VPN 隧道”要合适得多，它将创建一个使用子网掩码的单一隧道，可由数百个通信主机高效共享。
- 如果使用基于路由的 VPN，请选择“每对网关一个 VPN 隧道”来协商一个“通用隧道”（0.0.0.0/0），所有使用该 VPN 的流量都可以共享。
- 如果需要使用 PFS，请勿使用“每对主机一个 VPN 隧道”，并确保您的第 1 阶段和第 2 阶段 SA 生存期不是任意短的。

## 永久隧道与死对等体检测 (DPD)

不幸的是，IKE 没有内置任何形式的保持活动功能，因此，隧道故障不会立即被两个对等体检测到，它们可能会长时间继续浪费 CPU 和带宽，将 VPN 流量加密到虚无中。如果 VPN 隧道的两端都是 Check Point 防火墙，则强烈建议在相关 VPN Community 对象的 VPN 对等体设置中启用“永久隧道”功能。启用此功能有三个主要的理想效果：



- IKE/Phase 1 和 IPsec/Phase 2 隧道将始终保持连接，即使没有实际需要保持的“有趣流量”；VPN 隧道将不再“按需”建立。SA 生命周期仍将被遵守，但当它们过期时，隧道将立即重新建立。

- 两台防火墙将每 10 秒交换一次保活报文（称为“隧道测试”或“生命迹象”报文），不仅测试 VPN 对端的整体可达性，还测试隧道的正常工作。如果 40 秒内未收到响应，相关隧道将被宣布失效并立即关闭。将不断尝试重新建立隧道。

- 当隧道被宣布失效时，隧道故障时可以自动发送电子邮件或 SNMP 陷阱；请参阅 sk25941：使用 'internal_sendmail' 命令配置“邮件警报”以及以下截图：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_338_0.png)

图 9-126：VPN 隧道故障的通知警报选项

使用永久隧道的一个缺点是，即使隧道未被主动使用，隧道也始终保持连接并交换保活报文。这会在防火墙上造成少量的 CPU、内存和带宽开销。然而，在当今世界，这三种资源相对便宜，我认为在这种情况下，收益远大于成本。

永久隧道的一个严重限制是，它们只能在 Check Point 防火墙之间的 VPN 对端中使用。但是，Check Point 确实支持与可互操作的第三方 VPN 对端使用死对等体检测 (DPD)，这可以提供许多与永久隧道相同的优点。强烈建议在第三方 VPN 对端支持 DPD 时启用 DPD。不幸的是，Check Point 端的 DPD 设置有点复杂，涉及使用 GUIDEdit 工具编辑隐藏属性。有关 DPD 设置说明，请参阅此 SK：sk108600：与第三方的 VPN 站点到站点。

## IPSec：低 MTU 和 PMTUD

在两台尝试建立 IPsec VPN 隧道的防火墙之间的中间网络路径上，某处出现小于 1500 的最大传输单元 (MTU) 会对 VPN 性能造成严重破坏，因为无法对数字签名的 IPsec/ESP 流量进行 IP 分片。典型症状：频繁使用最大数据包大小的应用程序（如文件传输和驱动器共享）的 VPN 性能严重下降；但小数据包（如 ping 和 SSH 会话）通过 VPN 运行良好。相同的大数据包协议在通过完全相同的网络路径以明文发送时表现非常好。

如果您怀疑防火墙与 VPN 对端之间存在低 MTU，Gaia 有一个名为 tracepath 的出色内置工具来帮助确认这一点：

```
[Expert@FW:0]# tracepath 4.2.2.2
1: 172.31.128.225 (172.31.128.225) 0.074ms pmtu 1500
1: 172.31.128.1 (172.31.128.1) 1.355ms
2: 172.31.128.1 (172.31.128.1) 1.355ms 12.295ms
3: 172.31.128.1 (172.31.128.1) 1.355ms 30.859ms
4: 172.31.128.1 (172.31.128.1) 1.355ms 13.752ms
5: lag-16.ear2.Denver1.Level3.net (4.68.63.165) asymm 6 14.853ms
6: ae-4-3612.edge2.Dallas1.level3.net (4.69.209.9) asymm 8 29.627ms
7: b.resolvers.Level3.net (4.2.2.2) 27.761ms reached
Resume: pmtu 1500 hops 7 back 7
[Expert@FW:0]#
```

图 9-127：使用 tracepath 测量网络路径中的 MTU

由于数字签名的 IPsec ESP 数据包不能被中间路由器分片（因为 IP 头中设置了不分片 (DF) 位），因此带有低 MTU 的中间路由器会简单地丢弃它们。这种丢包会一再发生，直到由于大量丢包，隧道 TCP 协议“退让”足够多，并且整体 IPsec ESP 数据包大小开始缩小，因为隧道 TCP 段大小也已缩小到足够小的值。此时，较小的 ESP 数据包开始流动，此时 TCP 尝试使用较大的 TCP 段增加其发送速率，这会增加 ESP 数据包大小，从而导致丢包恢复。结果是糟糕透顶：任何试图穿越 VPN 隧道的大数据包流量的丢包率约为 50%。

但是，当带有低 MTU 的中间路由器丢弃过大的 ESP 数据包时，它应该向发送方发送一个特殊的 ICMP 类型 3（目标不可达）数据包。该 ICMP 数据包还设置了一个特殊的代码类型，指示发生了什么情况：“代码 4–需要分片且设置了不分片”。但是，来自中间路由器的该 ICMP 数据包中还包含一件非常重要的内容：*低 MTU 的大小*。假设已发送 ICMP 数据包且防火墙策略接受了它，防火墙将自动降低其发送的 ESP 数据包大小，以低于报告的低 MTU 值，VPN 性能不会因低 MTU 而受到任何影响。此过程称为路径 MTU 发现 (PMTUD)。

请注意上一段中使用了诸如“假设”和“应该”这样听起来不祥的术语。PMTUD 正常工作需要同时满足两个条件：

- 中间路由器必须实际发送 ICMP 类型 3、代码 4 数据包。这并不总是会发生，因为中间路由器可能根本未配置为发送 ICMP，ICMP 发送受到速率限制，或者数据包只是简单地丢失了。

- 防火墙必须有一个网络策略层规则，明确接受来自 Internet 上任何位置的 ICMP 类型 3、代码 4 数据包。在大多数站点中，这几乎肯定不是这种情况，该 ICMP 流量将被丢弃。

虽然我们无法直接控制第一个要求是否发生，但我们当然可以控制第二个要求。虽然针对所有 ICMP 目标不可达数据包都有预定义服务（对象名称 dest-unreach），但它匹配所有类型 3 的 ICMP 数据包，无论代码值如何。遵循“最小权限原则”，我建议改为创建一个具有这些属性的 ICMP 对象类型并使用它：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_341_0.png)

图 9-128：允许 PMTUD 运行的服务

创建此 ICMP 对象后，在防火墙隐匿规则之前添加一条新规则，源：任何，目标：防火墙/集群对象，VPN：任何，服务：ICMP_Allow_DF，操作：接受，跟踪：日志。该规则确保 PMTUD 正常运行，假设中间路由器正在协作。

然而，假设您已使用 **tracepath** 确认存在低 MTU，并确保防火墙正在接受 ICMP 类型 3、代码 4 数据包。但 PMTUD 似乎仍然无法正常工作，隧道大数据包 VPN 性能仍然很糟糕。您还有几个选择：

- 在两端启用并强制使用 IKEv2；IKEv2 包含其自身内置的 MTU 发现机制。请注意，虽然 IKEv1 在不同防火墙供应商之间相对标准化，但 IKEv2 更有可能出现第三方互操作性问题；请谨慎使用。

- 降低防火墙面向 Internet 接口上的 MTU 值。这不是一个好选项，因为它会任意限制所有发送数据包的大小，而不仅仅是涉及 VPN 隧道的数据包。它还无法解决 VPN 对端发送到您的防火墙并在传输过程中被丢弃的过大数据包问题。

- 最后手段：启用 TCP MSS 限制，它会限制隧道 TCP 段大小，从而导致 IPsec ESP 数据包在中间 MTU 限制下缩小。这是一个相当复杂的主题，有许多相关 SK：

- sk98074：IPSec VPN 中的 MTU 和分片问题

- sk98070：通过 VPN 隧道发送的流量无法到达其目标，因为 SecureXL 未开始分片数据包

- sk61221：需要调整安全网关上 TCP SYN 和 TCP SYN-ACK 数据包的最大段大小 (MSS) 的问题

- sk98070：通过 VPN 隧道发送的流量无法到达其目标，因为 SecureXL 未开始分片数据包

## 禁用 IPSec VPN 隧道的 SecureXL 加速

取决于您的网络流量中有多少符合 SecureXL 加速路径（在第 7 章中讨论）的条件，一些 IPSec VPN 处理可以卸载到 SND/IRQ 核心上的 SXL 路径中。如果您的防火墙上启用了 SecureXL 并想检查是否正在发生此 VPN 加速，请运行 fwaccel stats。输出中加速 VPN 路径部分的非零或快速递增值表明正在发生 IPSec 流量的 SecureXL 加速：



[Expert@fw:0]# fwaccel stats

## 加速路径

| 名称 | 值 | 名称 | 值 |
|---|---|---|---|
| 加速数据包 | 0 | 加速字节 | 0 |
| 创建的连接 | 389 | 删除的连接 | 243 |
| C 总连接数 | 15 | C 模板 | 0 |
| C TCP 连接 | 13 | C 延迟 TCP 连接 | 0 |
| C 非 TCP 连接 | 2 | C 延迟非 TCP 连接 | 0 |
| 来自模板的连接 | 0 | 临时连接 | 131 |
| NAT 连接 | 0 | 丢弃的数据包 | 0 |
| 丢弃的字节 | 0 | NAT 模板 | 0 |
| 端口分配模板 | 0 | 来自 NAT 模板的连接 | 0 |
| 端口分配连接 | 0 | 自动过期的连接 | 0 |

## 加速 VPN 路径

| 名称 | 值 | 名称 | 值 |
|---|---|---|---|
| C 加密连接 | 0 | 加密字节 | 0 |
| 解密字节 | 0 | ESP 加密数据包 | 0 |
| ESP 加密错误 | 0 | ESP 解密数据包 | 0 |
| ESP 解密错误 | 0 | ESP 其他错误 | 0 |
| AH 加密数据包 | 0 | AH 加密错误 | 0 |
| AH 解密数据包 | 0 | AH 解密错误 | 0 |
| AH 其他错误 | 0 | espudp 加密数据包 | 0 |
| espudp 加密错误 | 0 | espudp 解密数据包 | 0 |
| espudp 解密错误 | 0 | espudp 其他错误 | 0 |

图 9-129：查看 IPsec VPN 加速统计信息

如果此卸载导致某些复杂 VPN 流量出现问题，可以使用 vpn accel 命令完全或部分禁用 IPsec VPN 流量的 SecureXL 加速。

警告：如果怀疑 SecureXL 干扰 IPsec VPN 流量，并且希望在不加速的情况下测试 VPN，请不要只运行 fwaccel off。如前所述，使用此命令禁用 SecureXL 将仅禁用命令执行后新建连接的加速；现有连接（和 VPN 隧道）将继续加速。请改用 vpn accel 命令；但是请注意，使用此命令将终止所有加速状态已切换的现有 IPsec VPN 隧道并使其重新初始化。与非 Check Point VPN 对等体的互操作隧道从该操作中恢复所需的时间可能比预期长得多。

vpn accel 命令在 R80.20 Jumbo HFA Take 47 中添加，并包含在 R80.30 中：

```
[Expert@FW0:0]# vpn accel
```

- 用法：
- vpn accel off
- vpn accel off -y
- vpn accel off <peer_1_main_ip>
- vpn accel off <peer_1_main_ip> <peer_2_main_ip>
- vpn accel off -y <peer_1_main_ip>
- vpn accel off -y <peer_1_main_ip> <peer_2_main_ip>
- vpn accel on
- vpn accel on -y
- vpn accel stat
- vpn accel -h

图 9-130：vpn accel 命令的选项

运行 `vpn accel off` 将首先要求确认，然后中断所有现有加速隧道并在防火墙工作器实例上使其重新初始化。`vpn accel on` 将再次终止所有现有隧道并使其重新协商，这可能会导致 VPN 服务出现明显中断。强烈建议将“peer-ip”参数包含在 `vpn accel on|off` 中，这将仅针对特定 VPN 对等体切换隧道加速。有关 `vpn accel` 命令的更多信息，请参见 sk115114：“fwaccel off”不影响 R80.20 及更高版本中禁用 VPN 隧道加速。

请注意，如果流量正在从一个 VPN 隧道（Peer1）解密，然后立即重新加密到另一个 VPN 隧道（Peer2），则两个隧道的加速状态必须相同，否则流量无法在两个隧道之间正确转发。换句话说，如果 Peer1 禁用了 SecureXL 加速但 Peer2 启用了，则各个隧道本身工作正常，但流量无法在它们之间正确转发。要解决此问题，请为两个对等体都禁用 SecureXL 加速，或为两个对等体都启用 SecureXL 加速。

如前所述，在第 7 章中，SecureXL 不支持点对点接口（PPPoE、PPP 等）。如果 IPsec VPN 流量必须通过点对点接口发送，则必须禁用整个防火墙的所有 VPN 流量的所有 SecureXL 加速。请参见 sk148872：VPN 流量因解密错误“隧道已加速但数据包未由 SecureXL 解密”而丢弃。

## 推荐的 IPsec VPN 设置

以下部分详细说明了应使用哪些 VPN 算法设置，以在不牺牲安全性的前提下提供合理的 IPsec VPN 性能。请注意，这些建议主要是为了提高性能，并为大多数组织提供我认为合理的 VPN 安全级别。

请不要盲目遵循这些建议；请进行彻底的风险分析，包括与贵组织使命相关的任何法规、法律、生命安全和隐私考虑因素，并根据具体情况对这些建议进行必要调整。

- IKE 协议：V2（Check Point 防火墙），第三方 VPN 使用 IKE 协议 V1
- IKE 第 1 阶段加密：AES-256
- IKE 第 1 阶段数据完整性：SHA-256
- IKE 第 1 阶段 DH 组：20（384 位 ECP）
- IKE 第 1 阶段 SA 生存期（分钟）：720
- IKE 第 2 阶段加密：AES-GCM-128（存在 AES-NI 时，否则为 AES-128）
- IKE 第 2 阶段数据完整性：SHA-256
- IKE 第 2 阶段 SA 生存期（秒）：3600
- PFS：禁用（如果需要 PFS，请使用 DH 组 19）
- 使用激进模式：禁用
- 支持 IP 压缩：禁用
- VPN 隧道共享（基于域的 VPN）：每个子网对一个 VPN 隧道
- VPN 隧道共享（基于路由的 VPN）：每个网关对一个 VPN 隧道
- 永久隧道：（仅限 Check Point 防火墙）社区中的所有隧道
- DPD 模式下的永久隧道：为第三方对等体启用，请参见 sk108600：与第三方的站点到站点 VPN

## VPN 限制

“传统”VPN 设置模式不支持 CoreXL。设置 Check Point VPN 的默认模式是“简化”VPN 模式，与 CoreXL 完全兼容。简化模式使用名为 VPN 社区的对象，“VPN”列将出现在安全策略规则基中。传统模式在安全策略规则基中使用“加密”和“客户端加密”操作来构建隧道，访问控制策略中将没有 VPN 列。

## 站点到站点 VPN 优化：关键点

- R80.10+ 防火墙默认支持多核 IPsec 和基于路由的 VPN，即使与 CoreXL 结合使用也是如此。
- 由于性能原因，应避免使用 3DES 加密算法；请改用支持 GCM 的高级加密标准（AES）算法，特别是如果您的防火墙硬件支持 AES-NI。
- 为获得最佳性能，请使用 Diffie-Hellman 组 19 和 20，并避免为 VPN 隧道共享设置“每对主机一个隧道”。
- 强烈建议使用永久隧道或死对等体检测（DPD）。
- 防火墙之间存在低于 1500 的中间 MTU 将严重影响尝试传递 IPsec 流量的 VPN 性能，可以使用 tracepath 命令进行验证。
- 可以通过 vpn accel 命令为单个或所有 VPN 对等体禁用 VPN 隧道的 SecureXL 加速。

# 第 10 章

# 威胁预防策略调优

> 预防胜于治疗。
> - 伊拉斯谟

## 简介

威胁预防（TP）由以下五个功能/模块组成：

- 入侵防御系统（IPS）
- 反病毒
- 反僵尸网络
- 威胁仿真
- 威胁提取

在第 8 章中，我们专注于减少在访问控制策略层中执行各种规则基查找所产生的 CPU 开销。我们还介绍了优化 APCL/URLF 检查如何应用于网络流量的建议，力求尽可能多的流量能够由 SecureXL 完全加速，特别是高速内部 LAN 到 LAN 流量。在本章中，我们将采用类似的方法，从调优威胁预防策略和配置文件开始，力求尽可能多的流量能够由 SecureXL 加速。当这不可能时，我们将努力确保流量采用最高效的路径，并尽可能减少所需处理路径中产生的 CPU 开销，同时不降低安全性！

## 快速评估 IPS/威胁预防性能影响

![](img/5214c9d373b0b50ce0e82c177e1d30e2_350_0.png)

警告：本节列出的命令将禁用部分或全部威胁预防（TP）功能，可能会使您的组织暴露于攻击之下。完成后，请不要忘记重新启用这些 IPS/威胁预防功能，并验证确保它们已正确重新启用！

这是那些罕见的性能调优情况之一，我们可以通过适当的 TP 调优预览可能实现的潜在性能提升。根据结果，我们很可能会得出结论，我们的时间最好花在本章以外的章节！所有 TP 强制执行都可以在活动防火墙上动态“即时”关闭，用于测试或性能分析目的，而无需重新安装安全策略。不幸的是，此技术不适用于访问控制策略层功能，这就是为什么我们在前几章中没有执行此过程的原因。

尝试这个小实验：在防火墙最繁忙的期间，在一个终端窗口中运行 cpview 并选择“CPU...概览”以对防火墙的 CPU 利用率进行实时监控。观察一段时间，了解防火墙的总体 CPU 负载。在同一防火墙的另一个终端窗口中运行 ips off 命令，观察 CPU 利用率开始变化！如果 IPS 是最初启用的唯一列出的 TP 功能，您应该看到防火墙工作器实例上的 CPU 利用率下降。如果启用了一个或多个其他 TP 功能或 APCL/URLF，下降可能仍然会发生，但不会那么显著。这个实验应该能让您很好地了解额外的 CPU



加载IPS模块所导致的！完成后，别忘了使用`ips on`命令重新开启IPS！

如果您正在使用其他四种威胁防御模块（Anti-Virus、Anti-Bot、Threat Emulation和/或Threat Extraction）的某种组合，我们可以执行类似于上一段中的测试，以查看这四种模块如何影响防火墙CPU性能。再次运行`cpview`并选择"CPU...Overview"，仔细查看报告的统计信息和整体CPU负载，然后在防火墙上运行命令`fw amw unload`。此命令将禁用除IPS以外的所有威胁防御模块，因此您可以立即观察这些威胁防御模块对防火墙CPU利用率的影响程度，类似于观察IPS时的情况。您可以使用命令`fw stat -b AMW`来验证各种威胁防御模块的禁用状态。别忘了使用`fw amw fetch local`命令重新开启威胁防御！

## 做出决定：本章关注重点（或不关注）

如果`enabled_blades`的输出未显示任何活动的威胁防御模块，您可以跳到下一章。如果有些正在使用，您需要根据禁用IPS和其他四个TP模块时观察到的CPU利用率下降幅度来做出决定。禁用IPS时CPU负载大幅下降了40%，但禁用其余威胁防御时仅下降了5%？请将注意力集中在本章的IPS调优技术上，如果没事做，也许可以看看TP部分。

禁用IPS时CPU负载下降了30%，禁用其余TP时又下降了40%？请详细通读本章全文！禁用功能时CPU负载差异可忽略不计（或者您根本就没在使用它们）？完全跳过本章，将宝贵时间用于其他章节！

## 入侵防御系统（IPS）调优

注意：在R80+管理下，R77.30及更早网关的IPS功能配置和调优与此处介绍的技术有显著不同，此处技术假设使用的是R80.10或更高版本防火墙。有关R77.30及更早防火墙IPS调优程序，请参阅《Max Power》第二版。

当涉及到防火墙为何无法加速大量流量这一谜团时，最重要的因素几乎总是IPS功能的配置。IPS自R70版本起就已存在，初次使用时由于可用的数千种IPS Protections，确实可能让人感到有些棘手。此外，R77.30中原本都属于IPS功能的保护组件，在SmartConsole中被拆分为四个独立且截然不同的配置区域。在进行任何有意义的IPS调优程序之前，有必要先快速了解一下R80+管理下的IPS基础知识。

### IPS基础：IPS Protections的四个“类别”

在R80.10+管理下，实际上有四种不同的“类别”可能被视为IPS Protections。（请注意，Geo Policy/Protection是第四种，已在第8章中介绍）您处理这四个“类别”中的每一个时的细微差别是大量混淆的根源。它们是：

- 1. ThreatCloud Protections（约9,300+，盾牌图标）

![](img/5214c9d373b0b50ce0e82c177e1d30e2_353_0.png)

- 2. Core Activations（约39，带防火墙图标的盾牌）

![](img/5214c9d373b0b50ce0e82c177e1d30e2_353_1.png)

- 3. Inspection Settings（约150，扳手图标）

![](img/5214c9d373b0b50ce0e82c177e1d30e2_353_2.png)

- 4. Geo Policy（指南针图标，已在第8章中介绍）

![](img/5214c9d373b0b50ce0e82c177e1d30e2_353_3.png)

**IPS ThreatCloud Protections**是IPS通常实现的预期“签名”或Protections。通过防火墙上的IPS Profile分配IPS ThreatCloud Protections是通过威胁防御策略（或可能是旧版“IPS”策略层）执行的。它们具有以下属性：

- 这些Protections通常强制执行签名或执行某种类型的模式匹配。
- 这些Protections中的一定数量随新版本默认提供，这些默认Protections可以通过Check Point ThreatCloud的更新进一步增强。
- 可以通过IPS Update流程从Check Point ThreatCloud获取此类额外的新Protections。
- 可以在单个操作或规则中为一种、一些或所有这些类型的Protections添加例外。
- 在R80+管理下，如果对现有ThreatCloud Signatures进行了更改或添加了新签名，可以通过以下方式在网关上使其生效：
  - R77.XX防火墙：安装访问控制策略
  - R80.10+防火墙：安装威胁防御策略

Core Activations（共39个）出于技术原因，存在于ThreatCloud Protections和Inspection Settings之间的一种“无人区”中。它们通常通过协议解析器强制执行协议标准。Core Activations使用单独的Profile分配给防火墙，该Profile不应用于TP/IPS策略层中的防火墙。它们具有以下属性：

- 每个Core Activation的典型Inactive/Prevent/Detect选项，将改为显示“查看详细信息...”
- 例外只能一次针对单个Core Activation签名添加，主威胁防御全局和自定义例外不适用
- Core Activations随产品提供，不通过Check Point ThreatCloud的更新进行修改或增强
- 在R80+管理下，如果对现有Core Activations进行了配置更改，可以通过以下方式在网关上使其生效：
  - R77.XX网关：安装访问控制策略
  - R80.10+网关：安装访问控制策略（不是威胁防御）
- Core Activations带有“带防火墙的盾牌”图标以指定其特殊状态，通常会有一个可用的“高级”屏幕，可在其中进一步调整或调配Activation。

Inspection Settings现在是访问控制策略层的一部分，在R80+管理中不再属于IPS/威胁防御。它们执行网关有状态检测过程中固有的协议检查。Inspection Settings拥有与TP Profile和Core Activations Profile分离的自己的一组Profile。它们具有以下属性：

- Inspection Settings是访问控制策略层的一部分，因此对它们进行任何更改后，需要将访问策略安装到防火墙。
- 类似于Core Activations，所有Inspection Settings都包含在新软件版本中，不会通过Check Point ThreatCloud的IPS更新进行更新。
- Inspection Settings例外与威胁防御例外分别指定，因此主威胁防御全局例外不适用。
- 对于R80.10+网关，可以在单个Inspection Setting例外规则中指定一种、一些或所有Inspection Settings签名。例外必须添加到访问控制策略的Inspection Settings屏幕中，而不是威胁防御。
- 每个网关都恰好分配了一个Inspection Settings Profile。

Geo Policy曾是R77.30及更早版本中IPS功能的一部分，但现在是R80+管理中访问控制策略的一部分，并已在第8章中与新的GEO可更新对象一起介绍过。

### IPS基础：保护性能影响排名与Profile

无论您正在使用的保护是IPS ThreatCloud Protection、Core Activation还是Inspection Setting，它们都有一个共同点：Check Point提供一个排名，指示激活该保护将对防火墙造成的相对性能影响。在实施有效调优时，没有比这个“性能影响”排名更重要的属性。诸如“优化”（也称为“默认检查”）和“严格”（也称为



“推荐检查”）决定启用哪些防护。Check Point 评级标准和其他因素可用于控制配置文件是默认启用还是禁用防护；当然，管理员始终可以根据需要覆盖单个防护的设置。

无论应用哪个配置文件，每个防护都有其自身的性能影响等级，分为 Very Low、Low、Medium、High 或 Critical。如你所料，除非绝对必要，否则我们希望避免使用评级为 High 或 Critical 的防护。但这些等级在第 7 章讨论的处理路径上下文中意味着什么？基于我的实验室观察和实际经验，我确定了以下几点：

- 性能影响为 "Very Low" 或 "Low" 的防护在加速路径 (SXL) 中 100% 处理
- 性能影响为 "Medium" 的防护在 PSLXL 路径中至少 90% 处理
- 性能影响为 "High" 的防护似乎在 PSLXL 路径中约 50% 处理，在 CPASXL 路径中约 50% 处理（注意，所有导入的 SNORT IPS 签名都会自动分配此等级，因此不符合在加速路径中处理的条件）
- 性能影响为 "Critical" 的防护在 CPASXL 和防火墙路径 (F2F) 中 100% 处理

不用说，性能影响为 High 或 Critical 的活动防护会显著影响加速路径中可处理的流量量。开箱即用分配给 IPS ThreatCloud 防护的默认 IPS 配置文件是一个名为 "Optimized" 的内置配置文件。Optimized 配置文件中默认未启用任何性能影响评级为 High 或 Critical 的 IPS 防护，因此所有 IPS 检查都可以在加速路径或相对高效的 PSLXL 路径中进行。NSS Labs 的独立测试发现，Optimized IPS 配置文件在阻止攻击方面的有效性约为 86%，而另一个名为 "Strict" 的包含 IPS 配置文件阻止了 99% 的攻击。但是，Strict IPS 配置文件确实启用了大量性能影响评级为 "High" 的防护。性能影响为 "Critical" 的防护必须由管理员显式启用，且永远不会默认启用。

让我们确定您的防火墙正在使用哪个 IPS 配置文件，以便评估每种类型的 IPS 防护的数量。如下所示，检查 SmartConsole 中的威胁防护策略，您看到哪些启用了 IPS（盾牌图标）且适用于您的防火墙的配置文件正在使用？请将此作为未来参考；在以下截图中，请注意 IPS 是通过与 "Behemoth" 关联的 "Null_Profile" 禁用的。另外，如果存在特殊 IPS 层，请检查它；如果在此处显示您的防火墙，则它仅使用一个 IPS ThreatCloud 配置文件；如果您的防火墙运行的是 R80.10+，您最终会希望将其 IPS 配置从旧版 IPS 层移至主威胁防护策略。稍后将详细介绍。

| 编号 | 名称 | 受保护范围 | 防护... | 操作 | 跟踪 | 安装在 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 无 Behemoth 的 TP | Behemoth | N/A | Null_Profile | 日志 数据包捕获 取证 | 策略目标 |
| 2 | DMZ 的严格防护： | DMZ_Nets | N/A | Strict | 日志 数据包捕获 取证 | 策略目标 |
| 3 | 所有其他网络 | * Any | N/A | Optimized | 日志 数据包捕获 取证 | 策略目标 |

### 图 10-131：识别活动的 IPS 配置文件

对于核心激活，在威胁防护策略的 IPS 防护窗口部分中，搜索防护 "Sweep Scan"，双击 Sweep Scan 防护，然后选择网关：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_358_0.png)

### 图 10-132：识别核心激活中使用的 IPS 配置文件

此处为 39 个核心防护分配了一个（且只有一个）配置文件，请记下它；请注意，此配置文件名称可能与您的 TP 策略层中的配置文件名称不同！

对于检查设置，请进入访问控制策略，选择“检查设置”，然后选择网关：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_359_0.png)

### 图 10-133：识别检查设置中使用的配置文件

此处为检查设置分配了一个（且只有一个）配置文件，请记下它；请注意，此配置文件名称肯定与您的 TP 策略层中的配置文件名称不同！

## IPS 配置文件优化：IPS ThreatCloud 和核心激活

现在您已经确定了防火墙用于 IPS ThreatCloud 防护、核心激活和检查设置的配置文件，请转到威胁防护策略的 IPS 防护屏幕，单击“性能影响”列顶部以按此列排序视图，直到看到大量性能影响为 "Critical" 的签名。现在查看标题为您的防火墙正在使用的配置文件名称的列，您将看到网关正在使用的配置文件的单个 IPS 防护设置。所有性能影响为 "Critical" 的 IPS 签名应首先显示：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_360_0.png)

### 图 10-134：按性能影响对 IPS 签名进行排序

对于防火墙配置文件中操作设置为 Detect 或 Prevent 的任何签名，请快速评估该签名与您环境的相关性；置信度仅为 "Low" 或 "Medium" 的签名表明其产生误报的可能性要大得多，这可能是禁用该特定签名的充分理由。对设置为 "Detect" 而非 "Prevent" 的签名应持更加谨慎的态度。出人意料的是，将 IPS 签名设置为 Detect 实际上比设置为 Prevent 消耗 *更多* CPU。"Prevent" 操作会立即终止违规数据包，如果是基于 TCP 的连接，则会丢弃/暂停连接的其余部分。（某些 IPS 签名实际上会通过向连接的两个端点发送 TCP RST 来执行“拒绝”操作——IPS 防护是调用此拒绝操作而非仅丢弃操作，用户无法调整）Detect 设置仅记录发现并允许连接继续，因此会消耗远更多的 CPU，因为它会继续监控活动连接以查找相同或其他威胁。

请注意，您可以双击任何 IPS 防护并转到其“描述”选项卡以了解有关签名的更多信息。它正在查找针对 Oracle 数据库的攻击，但您整个组织使用的唯一数据库产品是 Microsoft 的 SQL Server？还要考虑相关 IPS 防护的严重性评级：性能影响是否为 Critical，但攻击的严重性仅为 Low 或 Medium？这应纳入您的决策中，即启用该签名是否值得承担所产生的开销。您可以直接在配置文件列中右键单击 Prevent/Detect 操作并选择“Inactive”以禁用该签名。继续向下列表，直到到达标记为 Critical 性能影响的签名列表的末尾。截至撰写本文时，此类签名约有 230 个，所以请耐心等待。

休息一下后，继续处理所有性能影响评级为 High 的签名。此类签名约有 500-600 个，因此再次请耐心等待。根据我的经验，仅评估 Critical 和 High 影响签名并停用不需要的签名，才能获得最佳“投入产出比”，从而将发送到 PSLXL 和 CPASXL/防火墙路径的流量量降至最低，尤其是当签名的置信度仅为 "Low" 或 "Medium" 时。请记住，将签名操作从 Prevent 更改为 Detect 不会节省任何 CPU，反而会给防火墙 CPU 带来略高的负载。将 IPS 签名设置为 "Inactive" 当然会最大限度地降低防火墙 CPU 负载。





## 配置文件优化：核心激活

核心激活位于威胁防护策略中，我们将执行与 IPS 威胁云防护相同的操作；按性能影响对其进行排序，并禁用不需要的任何项。在威胁防护策略中，在“筛选器”选项卡下选择 IPS 防护，选择“核心”筛选复选框（如下所示），然后按性能影响对核心激活进行排序，使影响最高的防护排在前面。执行与上一节相同的操作，将重点放在性能影响为“高”或“严重”的核心激活上，如果可能，请单击“查看详细信息...”将其设置为防火墙核心激活配置文件的“停用”：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_362_0.png)

图 10-135：按性能影响筛选和排序核心激活

## 配置文件优化：检查设置

检查设置位于访问控制策略中，我们将执行与 IPS 威胁云防护和核心激活相同的操作；按性能影响对其进行排序，并禁用不需要的任何项。在访问控制策略中选择检查设置，常规，然后按性能影响排序，使影响最高的防护排在前面。执行与上一节相同的操作，将重点放在性能影响为“高”或“严重”的防护上。

![](img/5214c9d373b0b50ce0e82c177e1d30e2_363_0.png)

图 10-136：按性能影响排序检查设置

## IPS 配置文件优化：其他激活/停用

从优化角度来看，针对防火墙上应用 IPS 威胁云防护的配置文件，一个有用的 IPS 配置文件屏幕是“其他激活...要停用的防护”：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_364_0.png)

图 10-137：IPS 产品/供应商停用类别

这是一个非常长的列表，但最有用的排序类别是“产品”和“供应商”。通过停用大量涵盖贵组织中明知未使用的供应商和产品的 IPS 签名，防火墙需要搜索的 IPS 签名总数可以大幅减少。这将节省防火墙上大量的 CPU 处理资源。

## 性能影响：停用 vs. 阻止 vs. 检测

如前几节所示，访问 IPS 威胁云防护，但这次不要按性能影响评级排序，而是通过左键单击配置文件名称列标题，按操作（阻止/检测/停用）排序：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_365_0.png)

你是否看到大量处于检测模式的防护？将防护设置为检测比将其设置为阻止消耗更多 CPU，尤其是当防护的性能影响评级为“高”或“严重”时。“阻止”操作会立即终止违规数据包，如果连接是基于 TCP 的，则会丢弃/挂断其余连接。检测设置仅记录发现并允许连接继续，因此会消耗远多于的 CPU，因为它继续监控活动连接以查找相同或其他威胁，可能会反复记录（但不阻止）同一类型的违规事件。“停用”设置意味着根本不强制执行该防护，防火墙甚至不会查找它，因此该特定防护完全不会产生任何开销。在浏览按操作排序的防护列表时，理想情况下应查找任何设置为检测的防护，并将其设置为阻止或停用；但至少要确保任何性能影响评级为“严重”或“高”的防护都设置为阻止或停用！

## IPS 检查覆盖范围：TP 主层 vs. 旧版“IPS”层

本章前面，您通过查看主威胁防护策略层，识别了 IPS 威胁云防护正在使用的配置文件。理想情况下，您没有在名为“IPS”的单独威胁防护层中看到防火墙的引用（除非它运行的是 R77.30 或更早版本），或者也许“IPS”层根本不存在！如果是这种情况，您的防火墙 IPS 配置已与其他四项威胁防护功能一起完全集成到主威胁防护策略层中，这是一件好事。

但如果您在该“IPS”层中看到了防火墙的引用，并且确切知道它运行的版本至少为 R80.10，那么您有工作要做。

这个特殊的“IPS”层及其限制反映了 R77.30 网关代码在 IPS 功能方面固有的局限性。除了 IPS 之外的威胁防护功能不能在此特殊 IPS 层中应用到网关。只有当配置中至少有一个启用了 IPS 的 R77.XX 网关时，它才会最初存在；在仅存在 R80.10+ 网关的新 R80.10+ SMS 上，它根本不会存在。

将 R77.30 网关升级到 R80.10+ 后，IPS 配置文件仍将在旧版 IPS 层中应用到升级后的网关。虽说可以无限期地将其留在那里，但强烈建议在网关升级后，从特殊 IPS 层中删除该规则，并在主威胁防护策略层中配置 IPS。这样做将允许为所有五个威胁防护模块使用统一的 TP 配置文件，提供受保护范围列的额外粒度，并允许在同一网关上对不同类型的流量应用不同的 IPS 防护集。一旦所有现有的 R77.30 网关都已升级到 R80.10+ 并将其 IPS 配置文件规则移至主 TP 策略层，特殊 IPS 层将从 SmartConsole 中消失。

您为什么要花时间将 R80.10+ 网关从 IPS 层移出并移入主威胁防护策略？请查看此配置，它说明了 IPS 层无法执行的所有操作：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_367_0.png)

![](img/5214c9d373b0b50ce0e82c177e1d30e2_367_1.png)

图 10-139：IPS 层 vs. 威胁防护策略层

威胁防护层中的第一条规则指定使用“null”配置文件，该配置文件使主机 Behemoth 完全免受所有 IPS 检查，并且作为副作用，使来自和发往 Behemoth 的流量有资格由 SecureXL 进行全速加速！（请注意，此 null 配置文件与 TP 异常不同，这两者将在后面介绍）。如果我们的防火墙在 IPS 层中，则无法做到这一点。

第二条规则指定使用“严格”配置文件扫描来自和发往我们敏感 DMZ 网络段的流量，这将导致某些流量在更昂贵的 CPASXL 路径中处理。

第三条规则指定对所有其他流量使用“优化”配置文件，该配置文件不启用性能影响为“高”或“严重”的防护；此类高速流量可能有资格在加速（SXL）和 PSLXL 路径中处理。

在上面显示的 IPS 层中，源、目标和服务字段不可编辑，并且必须始终保持设置为“任何”！IPS 层只是一种花哨的方式，用于为所有流量向网关分配单个 IPS 配置文件。

这一张截图总结了为什么您应该将防火墙（如果使用 R80.10+）从 IPS 层移出并移入主威胁防护策略层。有许多优化策略可供选择！只需从 IPS 层中删除防火墙的规则，并在主 TP 策略中为其他四个威胁防护模块使用的任何配置文件启用 IPS 即可！

## IPS：杂项主题

您已到达本章的这一部分并执行了所有 IPS 优化技术，但穿过防火墙的流量加速率（由 `fwaccel stats -s` 显示）仍然顽固地偏低。如本章开头所述，当您禁用 IPS 时，整体 CPU 负载仍会大幅下降，迄今为止的调整工作似乎全都白费了！

可以使用本章后面详细介绍的“null”配置文件技术完全绕过 IPS 检查并使流量有资格进行全速加速，但让我们暂时不要走那条路。我们手里还有几招。

## 别想了：负载下的 IPS 绕过

当某些防火墙内存和 CPU 消耗阈值被超过时，此有争议的功能将自动完全禁用所有 IPS 检查（本质上是运行 `ips off` 命令），并在消耗恢复到合理水平时重新启用 IPS 检查。请注意，只需一个防火墙工作实例达到阈值，就会在整个防火墙的所有防火墙工作实例上禁用 IPS 强制执行。

不幸的是，在当今大象流/重连接的世界中（第 12 章将介绍），至少有一个防火墙工作实例始终超过定义阈值的可能性相当高。现实世界的结果：IPS 完全


几乎始终处于禁用/旁路状态！有关此潜在意外效果的更多信息，请参见以下 SK：sk107334：即使 CPU 利用率未超过定义阈值，也会触发 IPS 旁路。切勿启用负载下的 IPS 旁路功能！

## 避免已知会禁用 SecureXL 的 IPS 签名

特别是有几个签名已知会在某些情况下将大量流量强制导入 SecureXL，甚至导入防火墙路径。请确保在您的 IPS ThreatCloud、Core Activations 和 Inspection Settings 配置文件中未启用这些保护/功能：

- IP ID 掩码/指纹混淆
- 生存时间 (TTL) 掩码/指纹混淆
- 仅 ASCII 响应头
- 小 PMTU
- 网络配额（有关强制执行配额的更高效方式，请查看第 12 章中的“速率限制”功能）
- ClusterXL 负载共享粘性决策功能 (SDF)，仅适用于负载共享多播 ClusterXL 部署；请注意，启用移动访问模块会强制在负载共享多播集群上使用 SDF。

检查这些签名和 SDF（如果适用）的配置；您几乎肯定希望将这些设置为非活动，因为它们往往会以不同程度禁用受其影响的所有流量的 SecureXL。

## IPS 分析：查找占用 CPU 的 IPS 防护

您已走投无路；SecureXL 和防火墙路径中的防火墙工作器实例似乎仍在消耗大量 CPU。运行章节开头提到的“快速评估”测试显示，IPS 肯定是消耗大量 CPU 的功能，但您似乎无法确定是哪个 IPS 防护导致了这一问题。

请查看这些 SK：sk110737：IPS 分析器工具 - 如何高效分析 IPS 性能，以及 sk43733 - 如何测量 IPS 防护消耗的 CPU 时间。以下 CheckMates 文章也很有帮助：IPS 分析器工具 – 您在运行它吗？。这些 SK 中记录的过程演示了如何收集单个 IPS 防护的 CPU 使用率统计信息并识别“占用者”。说明会因所使用的代码版本以及您的环境是独立还是分布式而有很大差异，因此超出了本书的范围。

## 威胁防护策略规则优化

威胁防护策略（无论网关版本如何，均指定防病毒、反机器人、威胁模拟和威胁提取操作）的优化过程与第 8 章中介绍的 APCL/URLF 策略优化非常相似。对于 R80.10+ 防火墙，IPS 也直接从同一威胁防护策略中控制，与所有其他威胁防护模块一样，并为 IPS 优化提供了更多有用途径。

以下是构建威胁防护策略的一些一般性技巧，但威胁防护策略优化的真正强大工具是正确使用所谓的“空”配置文件，这将在后面的章节中介绍。威胁防护策略规则优化的一般目标是仅在需要的地方应用特定的威胁防护功能，这通常针对跨越网络边界进入更高或更低安全区域的流量。威胁防护（TP）功能通常会给防火墙带来显著开销，因此在多千兆速度下意外将完整的威胁防护功能应用于两个内部网络之间的网络流量是不希望的，原因显而易见。此外，正确的威胁防护策略规则构建可以确保尽可能多的流量有资格由 SecureXL 在加速路径中处理。几条技巧：

- 确保防火墙接口的拓扑已正确且完整定义，以便正确计算对象“Internet”和 DMZ 网络。此主题已在第 8 章中介绍，在继续之前，您必须确保拓扑完整且正确！

- 在威胁防护策略规则中尽可能使用最具体的“受保护范围”。您在“受保护范围”列中配置的任何对象，其流量都将根据该威胁防护策略规则进行检查，无论受保护对象是否发起了连接。“受保护范围”的用法与访问控制策略层不同，在访问控制策略层中，源对象定义了谁最初打开了连接。

- 如果您希望基于连接发起方向限制威胁防护的强制执行，以减少受扫描影响的流量并提高防火墙性能，则可以取消隐藏威胁防护策略的源和目标列并相应配置。还可以取消隐藏“服务”列并显式配置它，以仅匹配某些端口号，如图所示：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_371_0.png)

图 10-139：在威胁防护策略中取消隐藏列

## 威胁防护策略调优

不过，为求简单并确保对网络流量的全面覆盖，通常建议尽可能仅使用受保护范围。在访问控制策略中，连接发起方向始终重要且必须考虑，但在威胁防护策略中，我们通常不关心谁最初发起了连接，如果连接中存在威胁，请立即将其终止！

与其将受保护范围设置为“任何”，不如尽可能使用组、网络和/或主机对象（也可以使用否定）。这样做有助于确保尽可能多的流量有资格由 SecureXL 进行完全加速。请回想第 8 章中的口号：“任何”都是敌人！尽量避免在威胁防护规则列中将受保护范围设置为“任何”，除非：

- 源和目标字段正在用于更细粒度的控制，而非仅为规则使用受保护范围定义（随后将其保留为“任何”）；在这种情况下，请确保*既不*源字段*也不*目标字段设置为 Any。

- 防病毒和威胁模拟模块的配置文件设置中包含用于受保护范围匹配的其他可选条件。*但是请注意，在使用启用了 IPS、反机器人或威胁提取的配置文件的威胁防护规则中，不要将受保护范围列设置为“任何”。* 防病毒和威胁模拟在配置文件属性中具有其自身的其他受保护范围设置（将在下一节中介绍），而其他三个模块则没有，如果规则的受保护范围保留为 Any，则它们将应用于非常大的潜在高速 LAN 流量。

- 规则的操作字段中指定了所谓的“空”配置文件，用于禁用大多数或所有威胁防护模块对匹配规则的流量进行检查，如本章后面所述。

最后一个非常重要的 TP 策略提示：与 APCL/URLF 策略层一样，TP 策略末尾没有“隐式丢弃”，因此 TP 策略底部不需要显式清理规则即可正常运行；不匹配任何显式威胁防护规则的流量不存在威胁，因此默认会被允许。在威胁防护策略末尾放置不必要的“清理”规则将保证几乎没有网络流量会由 SecureXL 在加速路径中处理。

## 威胁防护配置文件优化

虽然威胁防护策略规则指定了威胁防护的各个组件应匹配和检查哪些流量，但匹配规则的操作列中指定的至关重要的配置文件控制着单个威胁防护功能的行为。与防火墙性能最直接相关的配置文件选项将在本章即将到来的章节中重点介绍和讨论。屏幕截图中显示的设置通常是“开箱即用”的默认设置，我们将使用名为“优化”的内置 R80+ 配置文件。请留意本地配置中已从默认设置更改的与防火墙性能相关的设置。

请记住：在单个 TP 策略层中，一次只能匹配一条调用 TP 配置文件的规则！您可能在各种 Check Point 文档中看到关于匹配多个 TP 策略规则以及如何应用最严格操作的参考。这一格言仅在存在多个 TP 策略层（如下所示）时才适用：


![](img/5214c9d373b0b50ce0e82c177e1d30e2_374_0.png)

图 10-140: 多个威胁防护策略层

R80.10+ 防火墙允许同时激活多个威胁防护策略层。如果是这种情况（根据我所见并不常见），所有独立的威胁防护策略层将同时进行评估，每个策略层中选择第一条匹配流量的规则，然后根据匹配结果执行最严格的动作。为了明确，从最严格到最不严格的动作顺序为：Prevent、Ask、Detect，最后是 Inactive。每个独立的威胁防护策略层中只能匹配一条规则（即找到的第一条）。

在我所见的大多数环境中，只有一个威胁防护策略层存在。主要例外是旧版“IPS”层，它可能仍存在于 R77.30 及更早版本的网关中；这种特殊的 IPS 层以及为什么你应该尽可能让防火墙摆脱它，在本章前面已经介绍过。请记住：如果你只有一个 TP 策略层，那么只会应用第一条匹配规则（及其在动作字段中关联的配置文件）！

## 通用策略配置文件优化

编辑威胁防护配置文件时，“通用策略”屏幕可能是性能优化方面最重要的屏幕之一。对于匹配调用配置文件（如“优化”）的威胁防护规则的流量，我们可以控制哪些单独的 TP 功能会检查流量。但请记住，除非在防火墙对象本身的“常规属性”...“网络安全”下实际启用了引用的刀片/功能，否则该功能不会应用于穿过该特定防火墙的流量。在防火墙的专家模式提示符下运行命令 `enabled_blades` 是另一种快速确定哪些 TP 功能处于活动状态的方法。

![](img/5214c9d373b0b50ce0e82c177e1d30e2_375_0.png)

图 10-141: 威胁防护刀片性能影响设置

如果威胁防护规则匹配候选流量，并且上述显示的一个或多个功能在 TP 配置文件的设置中未被勾选，则该功能的防护根本不会应用于流量。在上面的示例中，所有五个 TP 刀片/功能都将被应用。这假设只存在一个威胁防护策略层，但如果存在多个威胁防护策略层，则会选择多个威胁防护策略层中匹配规则的最严格动作。如果候选流量未匹配任何威胁防护策略层中的任何威胁防护规则，则默认动作是 Accept（不会单独记录日志），并且 SecureXL 对该流量的加速是可能的。

通用策略屏幕上的下一个重要字段“性能影响”，大致指定了基于启用的威胁防护刀片的潜在性能影响，应该应用哪些防护。你可能会假设此设置仅控制 IPS 功能，但实际上它控制所有不同威胁防护功能的哪些防护将处于活动状态。

下表显示了威胁防护配置文件中“性能影响”不同设置所启用的防护类型；该列表的最新版本可以轻松在 SmartConsole 中通过 安全策略...威胁防护...威胁工具...防护 访问。本表旨在让你了解哪些防护因低性能影响评级而属于“不言而喻”应启用的类别，哪些具有中等影响评级且可能适用于大多数组织但影响较高，以及哪些防护具有“高”影响，应根据你组织的安全要求和当前防火墙硬件处理能力单独考虑。

| 防护 | 所需刀片 | 引擎 | 性能影响 |
| :--- | :--- | :--- | :--- |
| IPS | IPS | 签名 | 因情况而异 |
| Reputation IPs | Anti-Bot | 声誉 | 低 |
| Reputation URLs | Anti-Bot | 声誉 | 低 |
| Reputation Domains | Anti-Bot | 声誉 | 低 |
| Mail Activity | Anti-Bot | 邮件爆发 | 低 ~ 50% 高 ~ 50% |
| Unusual Activity | Anti-Bot | 行为模式 | 低~39% 中等~22% 高~39% |
| Malicious Activity | Anti-Virus & Anti-Bot | 签名 | 低~73% 中等~21% 高~6% |
| Viruses | Anti-Virus | 签名 | 低 |
| URLs w/ Malware | Anti-Virus | 声誉 | 低 |
| File Types | Anti-Virus | 文件类型 | 低 |
| Exploit Detection | Threat Emulation | 漏洞利用检测 | 低 ~33% 中等~33% 高~33% |
| Links Inside Mail | Anti-Virus & Anti-Bot | 声誉 | 中等 |
| Unusual Activity | Anti-Virus | 行为模式 | 高 |

一般来说，性能影响评级对威胁防护刀片（不包括前面已介绍的 IPS）的含义如下：

- 低 – 防护可以在 SecureXL（SXL & F2V 路径）中强制执行
- 中等 – 防护可以在 PSLXL 路径中强制执行
- 高 – 防护必须在 CAPASXL/F2F 中强制执行，并可能涉及安全服务器进程空间“跳转”（将在第 11 章中介绍）

要确定哪些防护类型应用于你的各种威胁防护配置文件及其动作（Prevent、Detect、Inactive 或 Ask），如下所示突出显示防护类别（“邮件活动”在我们的示例中），然后选择“激活”选项卡：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_378_0.png)

图 10-142: 每个 TP 配置文件的防护激活

“Ask”很少使用，因为它允许用户可能覆盖适当的“Prevent”动作。同样，与 IPS 类似，如果可能，请尽量避免在此处使用“Detect”动作，因为它是效率最低的动作类型；尝试改用 Inactive 或 Prevent。

接下来，我们进入单个 TP 配置文件配置屏幕，并突出显示与性能优化特别相关的字段。

## Anti-Bot/Anti-Virus 配置文件优化

![](img/5214c9d373b0b50ce0e82c177e1d30e2_380_0.png)

图 10-143: 反病毒性能相关设置

TP 配置文件的 Anti-Bot 屏幕上没有性能相关设置。请注意，在 Anti-Virus 配置文件设置中，我们有机会对受 Anti-Virus 扫描的流量的受保护范围指定更进一步的限制。显然，必须先在调用此配置文件的规则的受保护范围列中匹配，才能施加这些额外的范围限制。但是请记住，你的防火墙拓扑必须已按第 8 章中介绍的方式正确定义，这样“外部”和“DMZ”术语在此处才有任何有意义的含义。

截图中显示的“文件类型”设置是默认设置，出于性能原因应保持不变。如果启用深度检查扫描，受其影响的文件将由防火墙上的单独进程处理，该进程称为“安全服务器进程空间跳转”，并在第 11 章中介绍。

启用“存档扫描”可能会对防火墙性能产生显著影响，因为此功能由防火墙上的 dlpu 安全服务器进程处理。如果扫描存档文件时遇到不可接受的性能，或 dlpu 和/或 rad 进程在防火墙上消耗过多 CPU，请参阅以下内容以获取更多信息：sk94056: 启用反病毒和反机器人刀片时，RAD 进程和 DLPU 进程高耗用 CPU。这里的显而易见的安全权衡是，如果存档文件被简单地允许而不扫描，它们可能包含防火墙不会阻止的威胁。如果需要，内容感知可以简单地阻止所有存档文件类型。

## 威胁模拟/威胁提取配置文件优化

- 通用策略
- 邮件
- IPS
- Anti-Bot
- Anti-Virus
- 威胁模拟
- 常规
- 模拟环境...
- 高级
- 威胁提取
- 指标
- 恶意软件 DNS 陷阱

### UserCheck 设置

- Prevent: 威胁模拟已阻止
- Ask: 公司策略威胁 E...
- Show: 每天一次

### 受保护范围

- 检查来自以下接口的传入文件：外部和 DMZ
- 检查传入和传出文件

### 协议

- [x] Web (HTTP/HTTPS)
- [ ] FTP
- Mail (SMTP) - 根据配置文件 Mail 设置

### 文件类型

- 处理所有启用的文件类型 (7 out of 81...)
- 处理特定文件类型系列 配置...

### 存档

- 阻止包含这些禁止文件类型的存档 配置...

图 10-144: 威胁模拟性能设置

与反病毒刀片类似，对于上述威胁模拟功能，我们有能力进一步明确受保护范围，超出威胁防护策略的受保护范围列中匹配的内容。与之前一样，防火墙拓扑必须已按第 8 章中介绍的方式正确定义，这样“外部”和“DMZ”术语在此处才有任何有意义的含义。





![](img/5214c9d373b0b50ce0e82c177e1d30e2_383_0.png)

### 图 10-145：威胁仿真分析位置

虽然可疑可执行文件的仿真理论上可以在 Check Point ThreatCloud 之外的其他位置执行，但如果没有仔细调优，可能会导致仿真性能高度不稳定。如果选择在本地执行仿真，需要注意一些限制：

- 1. 默认情况下，如果分配给仿真的所有 CPU 核心繁忙程度超过 90%，则不会再启动新的仿真虚拟机，直到平均 CPU 负载低于该值，从而可能导致大量仿真请求积压。
- 2. 不要勾选下一页截图中显示的“禁用静态分析”复选框。这样做会导致遇到的每个文件都被发送进行仿真（即使之前已仿真过），且应仅在实验室环境中或在 Check Point TAC 指导下启用。
- 3. 默认情况下，仿真虚拟机进程不得占用系统总内存超过 70%。如果可用内存不足，新仿真会话的启动将被延迟。仿真系统中不相关进程的内存泄漏可能会延迟仿真，甚至导致仿真完全停止。

Check Point ThreatCloud 最常用于仿真服务；Check Point 还提供专用的威胁仿真设备供购买。

![](img/5214c9d373b0b50ce0e82c177e1d30e2_384_0.png)

### 图 10-146：威胁仿真处理模式

仿真文件可能会导致用户感知到的长时间延迟。上述显示的“仿真连接处理模式”的默认值通常为“后台”，这适用于大多数环境，尤其是与威胁提取功能结合使用时，该功能在文件仿真仍在处理期间，能够快速将文档的清洁副本交付给最终用户。

![](img/5214c9d373b0b50ce0e82c177e1d30e2_385_0.png)

### 图 10-132：从威胁提取和仿真中排除批量电子邮件用户

确保威胁仿真和威胁提取不会检查由自动化流程（如日历邀请和其他批量电子邮件）批量发送的电子邮件。定义此类异常可以大幅降低防火墙在配置为扫描电子邮件时的威胁仿真和威胁提取开销。

## 测试威胁防护策略和配置文件优化：CheckMe

测试威胁防护策略始终是一个经典问题，尤其是在进行重大更改后。测试病毒 EICAR 和测试恶意软件 WICAR 常用于此目的，但 Check Point 提供了一种更简单的方法，称为“CheckMe”。只需从 Web 浏览器访问 http://www.cpcheckme.com 并开始评估：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_386_0.png)

### 图 10-147：CheckMe 评估结果

此工具可快速验证您的威胁防护策略/配置文件优化是否未以任何意外方式影响防火墙对威胁防护保护的执行。更多信息：sk115236：CheckMe - 即时安全检查。

## PSLXL 路径 CPU 使用率优化

到目前为止，我们已优化威胁防护策略，使尽可能多的流量符合加速路径条件，并检查了影响性能的威胁防护配置文件设置。希望您现在已看到更多流量采用加速路径，并注意到防火墙工作器实例利用率相应下降。通过尝试减少在 PSLXL 路径中消耗的 CPU 量，可以进一步改善防火墙工作器实例利用率，并且还有机会让更多流量进入加速路径。CPASXL 路径（其效率低于 PSLXL 路径）将在下一章中与安全服务器进程空间“跳转”一起介绍。实现 PSLXL 路径 CPU 优化有两种主要方式，各有利弊：

- 1. 在威胁防护策略规则中匹配流量，该规则调用禁用一个或多个威胁防护功能执行检查的配置文件
- 2. 创建威胁防护和/或 IPS 异常

## 威胁防护：“Null”配置文件与异常

在深入探讨之前，让我们直观地查看每种技术的实际效果。在我们接下来的示例中，本书前一节“选择性禁用 SecureXL”中提到的令人生畏的“巨兽”系统，（出乎意料地）正在违反各种威胁防护功能。误报正在阻止来自和发往巨兽的关键流量，原因是它对全世界所遵循的网络和应用程序标准极不尊重。在因允许防火墙阻止关键生产流量而被高管严厉斥责后，您决定禁用所有来自和发往巨兽的流量的所有威胁防护功能。请查看以下两张截图：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_388_0.png)

### 图 10-148：“Null”威胁防护配置文件示例

![](img/5214c9d373b0b50ce0e82c177e1d30e2_388_1.png)

### 图 10-149：威胁防护异常示例

虽然所示的用于禁用巨兽所有威胁防护保护的两种方法都能实现既定目标，但只有其中一种会使来自和发往巨兽的流量可能有资格在加速路径中处理，而另一种对防火墙的路径选择没有影响，但会在 PSLXL 路径中节省少量 CPU 开销。您能猜出从性能调优角度来看哪一种更可取吗？

如后一张截图所示定义威胁防护异常时，它仅影响各种威胁防护模块做出的决策：此流量是否包含威胁？如我们示例中所示使用异常，仍会导致巨兽的流量至少经过 PSLXL 路径，并且根本不会使流量有资格在加速路径中处理。这种所述行为并非所有 TP 模块在每种情况和每个防火墙代码版本下的绝对规则，但应假设它适用于大多数现实世界流量场景。

在第一张截图中，威胁防护规则将巨兽的流量匹配为受保护范围，并调用了名为“Null_Profile”的配置文件（所有五个威胁防护模块均未勾选，即“空”TP 配置文件）。在 R80.10+ 防火墙上，此技术向 SecureXL 发出信号，表明威胁防护完全不需要处理，SecureXL 可能能够在加速路径中处理来自和发往巨兽的流量。即使示例中来自和发往巨兽的流量仍需要在 PSLXL 路径中处理（因为正在由 APCL/URLF 等需要被动流式处理的其他功能检查），由于完全跳过了所有威胁防护检查，PSLXL 路径中仍节省了大量 CPU 开销。

即使在 PSLXL 路径中处理的通常高比例流量实现了 CPU 利用率降低，但大量受被动流式处理影响的小数据包流量的环境可能会溢出 PSL 缓冲区，导致丢包和性能显著降低。有关此状况的更多信息以及如何在需要时增加缓冲区大小，请参阅此 SK：sk102455：通过安全网关上传 HTTP 或 FTP 文件缓慢或失败。

## 特殊情况：空配置文件与多个 TP 策略层

不过还有一个需要注意的细节：多个威胁防护层怎么办？如前所述，通常策略包中只有一个威胁防护策略层，或者至少会有一个典型的威胁防护策略层，也许还有一个针对 R77.30 及更早版本防火墙的独立旧版 IPS 策略层。前一个示例假设只存在一个威胁防护策略层，但如果存在多个会怎样？请参见第 374 页，查看 SmartConsole 中多个威胁防护策略层的截图。

如果存在多个威胁防护策略层，它们会同时评估，每个 TP 策略层最多匹配一条规则。不同 TP 策略层中的多个匹配将始终选择最严格的操作。在我们的示例中，如果来自和发往巨兽的流量匹配多个 TP 策略层中的规则，则可能不会应用 Null_Profile 配置文件，因为它几乎肯定比其他 TP 策略层中的匹配更不严格。另一方面，全局异常就是如此：在所有 TP 策略层中全局应用。因此，只要只有一个 TP 策略层（不包括 R77.30 网关的“特殊” IPS 层），Null_Profile 配置文件将按预期应用于巨兽的流量。不过，在首次添加第二个 TP 策略层时要小心，因为它可能会开始覆盖在原始 TP 策略层中定义的空 TP 配置文件！

## 威胁防护异常与空配置文件的用例

如前所述，从性能优化角度来看，使用所谓的“空”TP 配置文件是首选。当您希望以广泛、全面的方式使某些流量免受 TP 检查时，空 TP 配置文件是首选方案。但是，如果您需要针对 TP 应用于某些流量的方式进行精确、非常具体的异常，那么在主 TP 策略中这样做是一种非常笨拙的方法。一个很好的例子：您网络中的某些系统正在从特定 TP 保护中经历大量误报。虽然您可以简单地为这些有问题的系统完全禁用所有 TP 保护，但很有可能您的



审计员和/或合规官员对此会深感头痛。这种情况非常适合使用全局例外，如果你希望，全局例外可以允许你豁免某些流量不受单个防护的检查，同时保持所有其他防护及其余威胁防护（TP）提供的检查。

如果在添加例外时，你仍需要在匹配例外时记录防护的活动（尽管不再强制执行），请将操作设置为“Detect”。但说实话，在大多数情况下，你都厌倦了该防护生成的所有误报，只想让它安静下来，不再打扰你。在这种情况下，出于性能考虑，建议将例外的操作设置为“Inactive”而不是“Detect”。例外中的“Inactive”操作将节省防火墙上的某些CPU开销，因为检查不再查找该防护。

显然，如果防火墙不查找它，也就无法记录它。但是，例外中的“Inactive”操作不会使匹配该例外的流量有资格由SecureXL进行完全加速；它只会在当前处理路径中节省一些开销。使用例外时，请牢记以下建议：

- 1. 有四种独立的例外类型：用于IPS ThreatCloud防护的TP策略例外、核心激活例外、检查设置例外和地理策略例外。*添加例外时，请确保你确切了解需要哪种类型的例外！* 如果可能，请查找丢弃/阻止你希望为其定义例外的流量的日志条目，然后单击日志卡片上的“添加例外”超链接。这将在SmartConsole中为你在正确位置启动例外创建对话框。

- 2. 将所有操作为“Inactive”的例外放在例外列表的顶部，并且始终置于任何其他操作类型的例外之前。此技术有助于最大限度地提高防火墙在当前处理路径中可节省的CPU开销。如果你忘记这样做，在策略安装期间甚至可能收到一条有用的警告：sk122208：“威胁防护策略 – 第X行：为获得更好的性能，操作‘inactive’的刀片例外规则应位于其他例外规则之上”（在R80.10中安装威胁防护策略时的警告）。

- 3. 如果你有任何操作为“Detect”但跟踪为“None”的例外，你只是在防火墙上无端浪费CPU；请改为将例外的操作设置为“Inactive”，并将其移至例外列表顶部。

- 4. 对于所有操作为“Detect”且跟踪为“Log”的例外，评估是否真的需要记录该例外；如果可能，请将操作设置为“Inactive”并将其移至例外列表顶部。

尽管与例外的精确性相比，空TP配置文件是一种有些粗糙的工具，但从性能优化的角度来看，空TP配置文件始终是首选，但请从风险分析的角度考虑使用它们的利弊。空TP配置文件本质上是为了性能而让防火墙对某些威胁的可能性视而不见；这是典型的权衡。在介绍fast_accel功能时，第12章将再次讨论这种两难困境。

## 特殊情况：DMZ网络和威胁防护

查看访问控制策略中允许各DMZ网络之间交互的网络访问策略层，以及允许从DMZ发起到内部网络的连接。允许哪种流量？是否消耗大量带宽？

有人可能会为至少一些从DMZ系统发往另一个DMZ，甚至从DMZ系统发往内部网络的连接创建空配置文件。一个经典且非常诱人的示例是网络备份。每晚，来自DMZ系统并指向备份服务器的海量数据会穿过防火墙，备份服务器可能位于另一个DMZ或内部网络上的某个位置。使用空配置文件将此流量从TP处理中豁免很诱人，并且可能节省大量CPU开销。

在此要小心！请记住，位于DMZ网络中的系统仅半受信；它们可能被放置在DMZ中，是因为它们正在进行某种涉及与互联网上潜在敌对系统交互的风险处理。如果你为此流量创建空TP配置文件，而攻击者（或恶意软件）攻破了该DMZ系统，他们/它就可以随意攻击备份服务器，而防火墙TP刀片对此一无所知。这里的风险在于，攻击者可以反复向备份服务器发起连接并进行实验，直到攻破为止——而各种威胁防护刀片会因为空配置文件而对此浑然不觉。无法保证尝试的连接是由DMZ服务器上的合法备份程序发起的，而不是某种已安装的攻击工具。

一个不错的选择：如果DMZ系统当前正在向内部备份服务器发起连接，看看是否可以反过来。备份服务器能否向DMZ服务器发起连接并以这种方式进行备份？将从内部网络发往DMZ的连接从TP处理中豁免会安全得多。虽然在DMZ服务器上立足点的攻击者仍可能尝试通过已从内部网络发往DMZ服务器的连接攻击备份服务器，但攻击者将不再能够随意从DMZ针对位于内部网络中的备份服务器发起新攻击。

在使用空配置文件之前，请仔细考虑风险，空配置文件会使TP对来自位于DMZ的半受信系统发起的连接完全视而不见，尤其是在连接到内部受信网络时！当内部受信网络向DMZ发起连接时，不需要如此谨慎。特别是，如果网络备份连接、Microsoft Active Directory复制和/或VMWare vSphere复制是从受信网络发往DMZ系统的，那么针对这些特定流量类型的空配置文件可以显著提升防火墙性能。

## 威胁防护策略调优：关键点

- IPS和TP强制执行可以“实时”禁用以进行性能测试。
- 使用IPS和威胁防护功能是流量无法完全由SecureXL在加速路径中处理的最常见原因。
- IPS性能影响排名直接指示流量可以被SecureXL加速的程度。
- 为进行调优，存在四种与IPS相关的防护类型：IPS ThreatCloud防护、核心激活、检查设置和地理策略。
- 避免在TP策略中使用“Detect”操作，改用Prevent或Inactive。
- 不要启用IPS负载下旁路功能。
- 如果可能，避免在威胁防护策略的受保护范围列中使用“Any”。
- 威胁防护配置文件包含各种威胁防护刀片的大量性能相关设置。
- “空”威胁防护配置文件可以显著降低防火墙工作进程CPU负载；例外更精确，但节省的CPU开销很少。

# 第11章

# 主动流、进程空间“跳转”& HTTPS检查

> > 重要的是旅程，而非目的地...
> > 
> > - T.S. Eliot

## 背景与发现

到目前为止，本书的重点一直是优化在加速和PSLXL路径中处理的流量；当今Check Point防火墙上的绝大多数流量通常倾向于汇聚在PSLXL路径中。将你的配置中这部分内容正确调优，在大多数环境中都能带来显著的性能提升。

在本章中，我们将重点介绍CPASXL和F2F路径，以及通常与这两个路径同时发生的相关安全服务器进程空间“跳转”。HTTPS检查是导致流量在CPASXL路径中处理的最常见功能，并且通常会对防火墙产生显著的性能影响，因此我们将在本章中广泛介绍该功能。

在深入本章之前，它是否甚至适用于你当前的防火墙配置？你是否应该通读本章并进行调优调整，还是把宝贵的时间花在其他地方？让我们来找出答案。





## 做出抉择：本章应关注何处（或不关注何处）

运行命令 `fwaccel stats -s` 和 `enabled_blades`。如果 CPASXL 路径和 F2F 路径中的流量百分比均低于 10%，且在 `enabled_blades` 的输出中未看到短语“SSL_INSPECT”，则本章涵盖的调整对您的防火墙收益甚微；您的时间可能更适合花在其他地方。

## Check Point 主动流式处理 (CPAS)

在 CPASXL 路径中处理的 Check Point 防火墙上的主动流式处理，与在 PSLXL 路径中实现的被动流式处理截然不同。在此语境下，“被动”意味着数据包流会针对检查目的对负载内容进行部分虚拟重组并进行检查，但客户端与服务器之间的连接是直接且未被触碰的，除非在数据包流中发现被禁止的实体。然而，当防火墙为某个连接启用主动流式处理时，防火墙本质上会充当该连接的透明代理服务器。连接的客户端或发起方认为自己已连接到目标服务器，但实际上他们只是连接到了防火墙本身。防火墙会从自身到目标服务器维护第二个连接，并在两个连接之间传输数据，前提是数据通过检查。

虽然连接的主动流式处理对客户端和服务器来说仍然或多或少是透明的，但它比被动流式处理更具侵入性，并且需要远比被动流式处理更多的内存和处理资源。请记住，防火墙会在可能的情况下自动使用更高效的被动流式处理，并且除非绝对必要，否则会避免启用主动流式处理。

在 R80.10 及更早版本中，主动流式处理是在 F2F 路径内执行的；在 R80.20+ 中，主动流式处理已从 F2F 分离并分配给其自己的独立 CPASXL 路径。以下防火墙功能会在 CPASXL 路径中启用主动流式处理：

- HTTPS 检查
- 启用防火墙充当 HTTP/HTTPS 代理
- 某些 VoIP 协议处理（SIP、H.323、SCCP、Windows Messenger 等）
- 防火墙上受多端口（mpdaemon）仲裁影响的端口 443 访问连接：
- 移动访问模块 (MAB) 远程访问 VPN 连接
- 使用访客模式的远程访问 VPN 流量（使用命令 vpn show_tcpct 查看当前使用访客模式的远程访问 VPN 用户列表）
- User Check 门户
- DLP 门户
- 身份感知受限门户
- 性能影响评级为“关键”的某些 IPS 和检查设置
- 在某些场景中，性能影响评级为“高”的某些威胁防护的百分比：
  - 异常活动 – 防病毒 (100%)
  - 邮件活动 – 反机器人 (50%)
  - 异常活动 – 反机器人 (39%)
  - 漏洞利用检测 – 威胁仿真 (33%)
  - 恶意活动 – 反机器人 (6%)

## 安全服务器进程空间“跳转” & USFW

虽然绝大多数 Check Point 主动流式处理检查都在 CPASXL 路径中的防火墙工作进程实例内进行，但在主动流式处理期间，某些操作必须外包给运行在防火墙上的其他“辅助”进程。传统上，Check Point 将这些进程称为“安全服务器”进程。如果防火墙上启用了用户空间防火墙 (USFW)，则防火墙工作进程实现为 fwk* 进程，因此当发生外包（我称之为“跳转”）时，这只是简单的进程间通信，额外开销最小。

但是，如果未启用 USFW，则防火墙工作进程实例作为驱动程序实现在 Gaia 内核中，前往进程空间中安全服务器的“跳转”性能开销要高得多（通常至少 20%）。无论“跳转”带来的额外开销有多大，都应尽可能通过调整来避免这些跳转。不过，主动流式处理和进程空间跳转在某种程度上往往是相伴而生的，因此尽可能避免主动流式处理是避免与“跳转”相关开销的最简单方法。

对于拥有 32 个或更少内核的防火墙（无论是 32 个物理内核，还是启用了 SMT/超线程的 16 个内核），应禁用 USFW。如果防火墙上存在 32 个或更少内核且已启用 USFW，我建议在尝试禁用之前先与 Check Point TAC 联系，以确定启用 USFW 的原因。

![](img/5214c9d373b0b50ce0e82c177e1d30e2_398_0.png)

> 警告：未咨询 Check Point TAC 之前，请勿更改用户空间防火墙 (USFW) 的激活状态。如前本书所述，USFW 是否默认启用高度取决于您的防火墙硬件能力、Check Point 代码版本和 Gaia 内核版本。

我要从一开始就非常明确地说：安全服务器进程执行某些防火墙检查操作并不一定是一件坏事，即使它会造成性能影响。在尺寸和调整得当的防火墙上，进入进程空间的跳转并非大事，只会造成几乎不可察觉的性能下降。然而，在未根据本章建议进行适当调整的防火墙上，或在严重过载的防火墙上，性能问题最初倾向于出现在涉及主动流式处理和/或进入进程空间跳转的防火墙操作中。

阅读本节，您可能会觉得 Check Point 防火墙上的跳转是一种特定于 Check Point 的可怕设计缺陷，永远无法纠正。事实恰恰相反。Check Point 防火墙最好的一点（也是本书无法为任何其他供应商的防火墙编写的原因）是，其管理员可以通过专家模式完全访问底层 Gaia/Linux 操作系统。因此，Check Point 管理员可以按所需的任何深度观察防火墙的内部工作原理，并利用过去 40 多年开发的所有出色的 Unix/Linux 工具。

其他防火墙供应商故意将其管理员锁在防火墙底层操作系统之外，并将他们限制在相当于 `clish` 的命令行 shell 中，该 shell 只允许防火墙管理员看到那些供应商希望他们看到的内容。其他供应商的防火墙上是否也会发生这种进程空间跳转？几乎可以肯定，但那些供应商只是不允许您看到它们（以及可能发生在引擎盖下的许多其他“不方便”的事情）。

Check Point 防火墙绝大多数处理都在 SecureXL 或使用 Check Point 开发的自定义代码的防火墙工作进程实例中进行。当不需要进入进程空间的跳转时，完全在 SXL/F2F/QOS/PSLXL/CPASXL 路径内处理流量可以达到惊人的速度。那么，为什么 Check Point 防火墙要在进程中而不是在内核中执行某些检查操作呢？

许多新的 Check Point 防火墙功能在首次推出时最初实现为进程。随着时间的推移，其中一些或全部功能会被移动到防火墙工作进程实例中以实现更高效的处理。这样做的主要原因是确保防火墙的稳定性：如果作为进程实现的新代码发生崩溃，内核只需清理混乱局面，进程就会自动重启。但是，如果该新代码在内核中的防火墙工作进程里崩溃（这假设 USFW 已禁用），整个 Gaia 操作系统可能会崩溃，防火墙必须重新启动。

但是，有些功能永远不会被迁移到防火墙工作进程实例中，而是无限期地保持为进程实现。一个经典示例是与 VPN 对端网关进行 IKE 第 1 阶段和第 2 阶段协商的处理。虽然当未启用 USFW 时，主线 IPsec 加密和解密完全在内核中处理，但 IKE 协商仍然由防火墙上的名为 `vpnd` 的守护进程处理，尽管 IPsec VPN 功能自 20 世纪 90 年代以来就已存在。为什么？

IKE 协商协议的一个特点是，大量处理（包括计算开销非常大的 Diffie-Hellman 密钥计算）发生在 IKE 第 1 阶段，*在 VPN 对端甚至未经过身份验证之前*。这就是我所称的防火墙正在执行的“潜在不安全”操作。我们正在协商的未经身份验证的对端是否可能怀有敌意，并正在向我们发送



恶意构造的 IKE 数据包，意图造成 DoS，甚至直接让我们崩溃？是的！如果崩溃发生在进程中，内核会简单清理一片狼藉，进程会自动重启。但是，如果这种“潜在不安全”的操作在内核中导致 DoS 或意外故障，整个防火墙可能会变慢，甚至完全崩溃。

在安全服务器进程中执行防火墙功能而不是 Firewall Worker 实例的最后一个用例：防火墙与外部服务器（包括 Check Point ThreatCloud）的交互。进程非常适于“等待”外部服务器的响应，而让 Firewall Worker 实例这样做通常是适得其反的。例如，如果需要对 URL 进行分类且所需信息尚未缓存，Firewall Worker 实例可以将相关连接挂起，并将站点分类请求传递给一个进程（rad），然后 Firewall Worker 可以继续处理其他网络流量。当分类结果最终返回时，Firewall Worker 实例会收到结果通知，并对挂起的连接采取相应操作。这比让 Firewall Worker 实例等待此分类响应要高效得多，因为我们希望它立即回到本该做的事情上：以迅速的方式检查并通过防火墙移动数据包。

因此，总结一下，在进入下一节之前，请注意有关防火墙上发生的进程空间“跳转”的以下事项：

- 在已正确调整大小并优化的防火墙上，跳转并非大事，且仅造成几乎不可察觉的性能下降
- 内核在进程与底层硬件之间提供了一个抽象层，可以轻松清理崩溃进程留下的混乱
- 检查流量时，跳转到进程空间会产生额外的处理开销，且在较小的防火墙（<8 核）上影响可能更明显
- 较新的 Check Point 功能通常实现为进程，这些功能最终可能会移至 Firewall Worker 实例以提高效率
- 防火墙安全服务器进程还处理“潜在不安全”的情况，其中敌对对等方可能试图崩溃防火墙或以其他方式导致 DoS
- 防火墙进程还用于向外部服务器（如 Check Point ThreatCloud）发送请求，并“等待”响应，这使得 Firewall Worker 实例可以继续处理其他流量；当响应到达时，会将其发回请求它的 Firewall Worker 实例

## CPASXL 路径避免与优化

既然我们已经讨论了 CPASXL 路径中的 Check Point Active Streaming 及其密切相关的安全服务器进程空间跳转，我们如何调整防火墙配置以尽可能避免 CPASXL 路径，如果无法做到，至少尝试减少无法避免 CPASXL 的流量的 CPU 开销？显然 HTTPS 检查往往是这里的大罪魁祸首，但将在本章后面的专门章节中介绍。以下是一些提示：

**不要将防火墙启用为 HTTP/HTTPS 代理服务器。** 防火墙对象上有一个名为“HTTP/HTTPS 代理服务器”的界面，它将允许防火墙用作 Web 浏览器的 Web 代理服务器。此功能默认处于禁用状态，*请勿启用它！* 查看此功能是否启用的简便方法是运行命令 `ps -efw | grep wsdnsd`。如果 wsdnsd 守护进程正在运行，则 HTTP/HTTPS 代理已启用，并可能导致各种性能影响问题，例如 sk93929：当 HTTP/HTTPS 流量通过 VPN 隧道时，HTTP 和 HTTPS 流量会被丢弃和/或出现延迟。

以这种方式由防火墙代理的任何流量都将在 CPASXL 路径中由主动流处理。如果您启用了此选项，可能是误开，或者是出于这样一种借口：以这种方式配置的防火墙将充当“缓存”代理服务器，并通过向热门网站提供缓存响应来减少过载 Internet 连接的利用率。错误。此功能根本不执行任何 Web 内容缓存，并会将大量流量吸入 CPASXL 路径。有关更多信息，请参见：sk92482：启用 HTTP/HTTPS 代理功能的性能影响。

VoIP 流量通常需要主动流处理，但尝试为匹配的 VoIP 服务“清空”协议设置。在防火墙规则库中匹配 VoIP 流量时，通常使用内置服务，其协议类型设置如下：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_402_0.png)

图 11-150：典型的 SIP 协议类型设置

设置协议类型会通知防火墙此端口上正在使用哪种协议，以便它可以处理任何特殊情况，并通过威胁防御模块等为关联协议提供适当的强制执行。VoIP 协议的这种检查级别通常需要主动流处理。但是，我们可以尝试“清空”协议类型以避免主动流处理，如下所示：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_403_0.png)

图 11-151：“已清空”的 SIP 协议类型设置

> 警告：如上所示“清空”协议设置，如果需要对 VoIP 流量进行特殊检查处理（例如负载 NAT 的情况），可能会导致中断。此外，在某种程度上，这样做会“使防火墙盲目”，无法知道此端口号上存在哪种协议，因此威胁可能会通过匹配“已清空”服务的连接被允许通过！自担风险！

**注意 IPS 和检查设置防护中性能影响评级为“严重”的项目。这在第 10 章中已介绍过，但以下是一些最糟糕的罪魁祸首的示例：**

- HTTP 头部伪造
- IMAP
- 目录列表
- 错误隐藏
- 仅 ASCII 响应头部

**对于非 IPS 威胁防御防护，请警惕性能影响为“高”的防护。这在第 10 章中已介绍过；以下是可能调用主动流处理的相关威胁防御防护：**

- 异常活动 – 防病毒 (100%)
- 邮件活动 – 反僵尸网络 (50%)
- 异常活动 – 反僵尸网络 (39%)
- 漏洞利用检测 – 威胁仿真 (33%)
- 恶意活动 – 反僵尸网络 (6%)

## 安全服务器进程空间跳转：列表

如前所述，避免安全服务器进程空间“跳转”的最佳方法是首先避免主动流处理。以下表格主要供参考，以防您发现某个进程消耗了过多 CPU，并需要知道它与哪个模块/功能相关联。下面列出的进程涉及进程空间跳转，这些跳转可能会开始以明显方式延迟实时用户流量流。这里特别关注的是在 Firewall Worker 实例中表现良好的流量，但随后可能因跳转到安全服务器进程而降级。

以下情况特别排除在此表之外：

- 从进程空间“向下”跳转到 Firewall Worker 实例的情况。示例包括显示移动访问模块的登录门户、显示身份感知受限门户以及显示 UserChecks。虽然这些门户页面确实由防火墙安全服务器进程处理，用户等待这些门户页面出现时的延迟当然可能令人烦恼，但这些是相对不频繁的事件，不会直接影响防火墙流量吞吐量。

- 可能延迟 SMTP 发送/接收电子邮件的跳转未包含在内，因为这些延迟通常不会被用户注意到，除非延迟极其过度，在这种情况下通常会存在其他问题。

最后说明：下表中所述跳转的“可能原因”是我个人的观点，不一定反映 Check Point 的观点。有关这些进程在防火墙上的角色和职责的更多信息，请参见 sk97638：Check Point 进程和守护进程。此表中未列出的任何模块都不会导致进程空间跳转：



| Blade | Process(es) | Purpose | Likely Reason |
| :--- | :--- | :--- | :--- |
| 防火墙 | fwd | 为域对象处理 DNS 查找 | 不安全, 等待 |
| IPSec VPN | vpnd | IKE P1/P2 协商, 未加速的 NAT-T 流量, 访客模式流量 | 不安全, 等待 |
| APCL** | rad | 未缓存的被分类为应用程序和小部件的网站 | 等待 |
| URLF** | rad | 未缓存的被分类为 URL 类别的网站 | 等待 |
| DLP | (多个) | 几乎所有基于进程的 | 不安全, 等待 |
| 反僵尸网络 | rad | 未缓存 IP 地址条目的信誉检查 | 等待 |
| 反病毒 | dlpu, rad | 存档/MD5 文件检查 | 不安全 |
| 威胁模拟*** | dlpu, ted | 未知可执行文件爆破 – 如果禁用“静态分析”，则会大幅增加 | 不安全, 新功能, 等待 |
| 威胁提取 | scrubd, scrub_cp_file_convertd | 从文档中删除任何活动内容 | 不安全, 新功能 |
| 身份感知**** | pdpd | 为访问角色对象形成用户到 IP 的映射 | 不安全, 等待 |
| 内容感知 | dlpda, cp_file_convertd | “DLP-lite” 和文件类型识别 | 新功能 |
| HTTPS 检查 | wstlsd, pkxld | 初始 HTTPS 协商, 非对称密钥计算 | 不安全, 等待 |

** 对于 APCL/URLF：仅当此屏幕上的“网站分类模式”设置为“Hold”时：

- 权限与管理员
- 蓄片
- 会话
- 修订版
- 标记
- 首选项
- 与 UserCenter 同步
- 常规
- 全局属性...
- 检查设置...
- 应用程序控制与 URL 过滤
- 高级设置...
- 应用程序控制 / URL 过滤设置
- 常规
- Check Point 在线
- 当 Web 服务不可用时阻止请求
- 网站分类模式：
- Hold - 在分类完成前阻止请求
- 后台 - 在分类完成前允许请求
- 自定义 - 根据服务配置不同设置
- URL 过滤：后台
- 社交网络小部件：后台
- 对社交网络小部件进行分类
- 确定 取消

图 11-152：APCL/URLF 网站分类模式

*** 对于威胁模拟，仅当在相关威胁防护配置文件的“威胁模拟...高级”下将“模拟连接处理模式”设置为“Hold”时，如下所示：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_408_0.png)

图 11-153：威胁模拟处理模式配置文件设置

**** 虽然防火墙身份感知进程 pdpd 可用的 CPU 周期不足不会直接影响用户的流量性能，但通过 AD 查询及时形成用户到 IP 地址的映射可能会滞后，并且由于缺乏身份，用户最初可能会被拒绝访问特权资源。在 R80.10+ 中，可以通过使用单独的 Identity Collector 软件将用户到 IP 映射的形成从防火墙上的 pdpd 安全服务器进程“外包”来避免这种情况。请参阅 sk108235：Identity Collector - 技术概述。

## 特例：DNS 和 rad 守护进程

资源顾问守护进程 (rad) 是前表中列出的许多常用蓄片的关键进程。rad 进程处理防火墙与 Check Point ThreatCloud 之间的交互，用于动态查找 URL 等内容；它需要可靠的 Internet 访问和及时的 DNS 响应，以避免用户流量出现潜在延迟。为确保 Gaia 中定义的所有 DNS 服务器均可访问并提供及时响应（rad 积极依赖此响应），请运行此快速测试：

- 在防火墙的专家模式下，运行 cat /etc/resolv.conf 并记录列出的 DNS 服务器。在我们的示例中，列出的 DNS 服务器将是 8.8.8.8 和 4.2.3.2。
- 现在，请确保列出的所有 DNS 服务器均可访问并使用 nslookup 命令及时响应，如下所示：

```
[Expert@fw:0]# nslookup
> server 8.8.8.8
Default server: 8.8.8.8
Address: 8.8.8.8#53
> www.shadowpeak.com
Server: 8.8.8.8
Address: 8.8.8.8#53
Non-authoritative answer:
www.shadowpeak.com canonical name = shadowpeak.com.
Name: shadowpeak.com
Address: 97.74.144.158
> server 4.2.3.2
Default server: 4.2.3.2
Address: 4.2.3.2#53
> www.shadowpeak.com
;; connection timed out; trying next origin
;; connection timed out; no servers could be reached
```

图 11-154：验证 rad 守护进程的 DNS 响应性

看到了吗？第二个 DNS 服务器的 IP 地址似乎有拼写错误（应为 4.2.2.2），请修复它！确保防火墙列表中的所有 DNS 服务器均正确且响应及时，否则 rad 守护进程经历的 DNS 解析延迟可能会传递到用户会话。防火墙本身 DNS 配置问题的另一个迹象是，在发起到防火墙的新 SSH 会话时，输入登录名与被提示输入密码之间出现长时间延迟。

如果“网站分类模式”已设置为 Hold，并且依赖 rad 守护进程的功能的用户遇到了不可接受的延迟（并且您已按上述详细说明成功测试了防火墙的 DNS 连接），则可以从 rad 进程收集更多统计信息以进行进一步故障排除。

命令是 rad_admin stats on (urlf|appi|malware|av)。启用后，运行 cpview 并选择 Advanced...RAD 以查看 ThreatCloud 交互统计信息：

```
CPVIEW.Advanced.RAD
----------------------------------------
Overview SysInfo Network CPU Software-blades Advanced
----------------------------------------
CPU-Profiler Memory CoreXL PrioQ Streaming RAD
- More info available by scrolling up ----------------------------------------
RAD Statistics Up Time 3 days, 05:53:51
----------------------------------------
Name                                         APPI   AB   AV   URLF
Found in LDB                                 N/A    N/A  N/A  0
Sent to Site                                 N/A    N/A  N/A  0
Round Trip (ms)                              N/A    N/A  N/A  0
Hit Count                                    N/A    N/A  N/A  0
Miss Count                                   N/A    N/A  N/A  0
Error Count                                  N/A    N/A  N/A  0
Cache Size (bytes)                           N/A    N/A  N/A  0
Max Cache Size (bytes)                       N/A    N/A  N/A  0
Cache Total Host Records                     N/A    N/A  N/A  0
Max Cache Total Host Records                 N/A    N/A  N/A  0
Avg Family Size                              N/A    N/A  N/A  0
Max Family Size                              N/A    N/A  N/A  0
- More info available by scrolling down ----------------------------------------
```

图 11-155：rad 守护进程统计信息

## 其他 rad 守护进程大用户群可扩展性问题

需要注意的另一个涉及 rad 守护进程的情况是：如果启用了 URL 过滤且 rad 守护进程似乎始终消耗大量 CPU 时间，则可能是 URL 过滤缓存不断溢出。此缓存默认最大容量为 20,000 个条目（通常足以支持多达 1,000 名用户），如果溢出，整个缓存将被清除，从而导致 rad 守护进程在重新填充缓存时向 Check Point ThreatCloud 发起大量 URL 过滤查询。如果缓存不断溢出，可能会导致 `rad` 守护进程持续高 CPU 使用率，并且如果“网站分类模式”设置为“Hold”，会导致用户 Web 流量出现明显延迟。可以使用以下命令检查当前的 URL 过滤缓存利用率：`fw tab -t urlf_cache_tbl -s`

```
[Expert@fw:0]# fw tab -t urlf_cache_tbl -s
HOST       NAME             ID #VALS #PEAK #SLINKS
localhost  urlf_cache_tbl   89   934    0      0
[Expert@fw:0]#
```

图 11-156：检查 URL 过滤缓存利用率

除非您确定防火墙中正在发生这种溢出情况，否则不应将 URL 过滤缓存大小从默认的 20,000 增加。要修改 URL 过滤缓存大小，请参阅：sk90422：如何修改 URL 过滤缓存大小？

就其本质而言，`rad` 进程是单线程的。在拥有极大量上网用户的环境中，原始单线程 `rad` 实现可能无法跟上用户请求的洪流，即使是在功能最强大的防火墙上也是如此。很高兴地报告，在 R80.30 Jumbo Take 107+ 中，`rad` 守护进程实现现在是多线程的，可以同时利用多个核心，而不仅仅是一个。此外，`rad` 守护进程遇到的任何问题的简洁日志将记录在文件 `$FWDIR/log/rad_events` 中。有关更多信息，请参阅 sk163793：如何扩展请求/响应 RAD 处理速率。

## HTTPS 检查

如果您已读到本章的此部分，并且仍看到至少 10% 的流量在 CPASXL 路径中由活动流处理，那么您几乎可以肯定已启用 HTTPS 检查（有时称为“TLS 检查”）。HTTPS 检查是一项功能，允许防火墙对您内部用户出站的 HTTPS 保护连接执行成功的“中间人”攻击，以



互联网。它还可以配置为检查进入 DMZ 服务器的入站 HTTPS 流量。成功配置后，此功能允许防火墙检查 HTTPS 加密流量，并使用通常可用于明文流量（APCL/URLF、威胁防御等）的所有功能，这些流量正在通过防火墙。受 HTTPS 检查约束的流量必须在 CPASXL 路径中通过主动流式处理来处理。

此外，当用户向受此功能约束的网站发起新连接时，会发生一次进程空间切换，并调用进程空间守护进程 wstlsd/pkxld 来代表用户处理初始 HTTPS 协商和非对称密钥计算。用户必须等待这些操作在进程中完成，HTTPS 网站才会开始在其浏览器中出现；协商完成后，HTTPS 大批量加密/解密随后从 CPASXL 路径中的该点开始发生。如果 wstlsd/pkxld 进程试图使用负载很高的 CPU，它们将被迫等待 CPU，然后才能完成用户正在等待的 HTTPS 协商。根据这些进程需要等待的时间长短，用户在首次尝试通过 HTTPS 连接到安全网站时，可能会看到空白屏幕和明显的延迟，但随后首页会快速渲染，同一 HTTPS 网站的后续导航表现非常好。如果用户访问完全不同的 HTTPS 站点且高 CPU 情况仍然存在，用户可能会再次看到初始站点加载延迟。

由于其日益增长的普及程度，并且往往处于用户可能遇到的主动流式处理和进程空间切换延迟的最前线，本节将详细探讨 HTTPS 检查优化。本讨论并非旨在介绍 HTTPS 检查功能、其基本操作或在防火墙上部署它所带来的整体组织和法律影响。如果您尚未设置 HTTPS 检查或使用经验很少，强烈建议在继续之前先阅读以下两个官方 SK：sk65123：HTTPS 检查常见问题解答 和 sk108202：最佳实践 - HTTPS 检查。

此外，在首次设置 HTTPS 检查之前，还应将 Federico Meiners 撰写的以下“非官方”CheckMates 文章列为必读内容：Outbound SSL Inspection: A war story。

## HTTPS 检查提示：在开始之前

由于其固有的侵入性，HTTPS 检查众所周知有时会导致某些网站出现性能和功能问题。这里有一个提示，可能会为您节省数小时的工作：如果使用（或计划使用）HTTPS 检查，请升级到至少 R80.30 并安装最新的 GA Jumbo HFA。

CheckMates 用户曾遇到大量 HTTPS 检查问题，他们报告称升级到 R80.30 并安装最新 Jumbo HFA 已解决了其大部分（如果不是全部）HTTPS 检查功能问题。

性能也得到了显著提升，原因是 R80.30 中采用了全新的 TLS 解析器实现，使 TLS 检查性能提升了 50-60%。还引入了防火墙考虑服务器名称指示（SNI）字段以对网站进行分类的功能，这极大地提高了网站过滤的准确性。

为了再次强调在使用 HTTPS 检查的防火墙上保持 Jumbo HFA 更新的重要性，请查看这个令人困惑的问题（在 R80.30 Jumbo HFA Take 76+ 中修复），该问题在启用 HTTPS 检查时会导致托管在 Azure 上的网站出现巨大但看似随机的浏览延迟：sk150175：某些 HTTPS 网站上的资源会卡住数分钟。

在尝试弄清楚为什么启用 HTTPS 检查时某个网站无法正常工作而苦苦挣扎之前，请注意 Check Point 在此 SK 中维护了一个已知无法与 HTTPS 检查正常配合使用的网站官方列表：sk112214：在安全网关上启用 HTTPS 检查时，多个 HTTPS 网站和应用程序可能无法正常工作。

## 影响：启用 HTTPS 检查

就防火墙性能而言，在防火墙上启用 HTTPS 检查会带来“双重打击”。

首先，对于来自用户且匹配动作为“检查”的每个 HTTPS 连接请求，防火墙基本上需要通过主动流式处理代理该 HTTPS 连接，并且现在必须通过安全服务器进程空间切换来处理两个独立安全连接的初始 HTTPS 协商和密钥计算，以及两个连接的数据对称加密和解密带来的额外开销。

其次，以前由于使用 HTTPS 加密而不受威胁防御和 APCL/URLF 等各种防火墙模块检查的流量，现在会被解密，然后由潜在的更多模块进行全面检查，从而给防火墙带来更多开销。

在此处使用“双重打击”一词尤为贴切，因为在为打算使用 HTTPS 检查功能的新防火墙进行采购规模确定时，一般建议基本上将防火墙规模加倍。在实际中，我发现此建议非常准确。因此，如果根据客户要求，Check Point 设备规模工具推荐的防火墙硬件性能为 200 个 SecurityPower Units (SPU)，如果将大量使用 HTTPS 检查，则应将其加倍至 400 SPU。SPU 是 Check Point 专有基准系统的一部分，用于对不同防火墙设备硬件的速度进行评级。

## HTTPS 检查策略调优

HTTPS 检查策略指定了防火墙应通过主动流式处理（及相关进程空间切换）检查哪些类型的 TLS 流量。正确配置此策略对于确保启用 HTTPS 检查时的合理防火墙性能至关重要。一些建议：

确保您的 HTTPS 检查策略包含一个显式清理规则，其源和目标均为“Any”，动作为“Bypass”，如下所示：

| No. | Name | Source | Destination | Services | Site Category | Action | Track |
|---|---|---|---|---|---|---|---|
| 1 | 隐私例外 | Corp_LANs | Internet | https, HTTP_and_HTTPS_proxy | 金融服务, 健康, 购物 | Bypass | Log |
| 2 | | Corp_LANs | Internet | https, HTTP_and_HTTPS_proxy | Any | Inspect | Log |
| 3 | 清理 | Any | Any | https, HTTP_and_HTTPS_proxy | Any | Bypass | - 无 |

图 11-157：HTTPS 检查策略显式清理规则

使用此显式清理规则将确保只有需要主动流式处理的流量才会被拉入 CPASXL 路径。未能配置此类显式清理规则会导致防火墙上发生不必要的大量主动流式处理，据报告这会对执行 HTTPS 检查的防火墙造成至少 40% 的性能损失。

避免在 HTTPS 检查策略的源和目标列中使用“Any”（上述显式清理规则除外）。与本书前面介绍的访问控制和威胁防御策略类似，未能遵循此建议可能导致大量 LAN 速度流量意外突然受到主动流式处理约束，这可能会严重影响即使是最大型防火墙的性能。在 HTTPS 检查策略的源和目标字段中正确使用对象“Internet”以及对主机/网络对象和组进行否定，有助于避免出现这种极其不愉快的情况。

永远不要将 HTTPS 检查策略的服务列设置为“Any”。要特别小心，不要意外将动作为“检查”的 HTTPS 检查策略规则的服务字段设置为“Any”，原因如下所述：sk101486：非 HTTPS 流量（FTP/S、SMTP/S 等）匹配到 HTTPS 检查策略并执行 CPAS。

## 其他 HTTPS 检查性能建议

以下是其他一般建议，旨在尽量减少启用 HTTPS 检查时用户体验到的性能影响和延迟：

- 1. 确保防火墙已正确检测并利用 AES-NI，如第 9 章节“3DES 与 AES 及 AES 新指令 (AES-NI)”中所述。pkxld 进程可以利用 AES-NI 功能，使基于 AES 的操作提升 4-10 倍。在考虑将实施 HTTPS 检查的新防火墙时，请选择包含支持 AES-NI 的处理器架构的防火墙硬件。一般来说，设备型号 5600 及以上支持 AES-NI，但 12200 型号和已淘汰的 Power-1 9000/11000 系列除外。3100 和 3200 设备型号也支持 AES-NI。

- 2. 如果您的防火墙支持 AES-NI，请使用新的 cipher_util 工具配置其所谓的“SSL 检查”（HTTPS 检查），以启用支持加密计数器模式 (GCM) 的算法，并确保基于 GCM 的算法列在“已启用”列表的最前面。在列表顶部的 GCM 套件之后，将任何其他可接受的基于 AES 的套件紧随 GCM 套件之后。GCM 密码套件比标准基于 AES 的密码套件能更有效地利用 AES-NI。使用 RC4 或 3DES 的密码套件要慢得多，应始终放在最后（假设它们已启用）。在启用或设置各种密码套件的优先级时，请注意所启用或优先级设置的各种算法的位长度，以确保它们符合您组织的数据安全标准。这些密码更改可以“实时”进行，无需重新启动防火墙。有关更多信息



cipher_util 工具参见 sk126613：适用于 R80.x 网关的密码配置工具。

- 3. 如果您的防火墙不支持 AES-NI，请使用 cipher_util 工具首先优先使用标准 AES 密码套件，然后是支持 GCM 的 AES 密码套件，然后是 RC4 和 3DES 密码套件（如果已启用）。这些密码更改可以“即时”进行，无需重新启动防火墙。

- 4. 请确保在防火墙最繁忙期间，Firewall Worker 实例上有足够的空闲时间。每配置一个 Firewall Worker 实例，就会生成一个 wstlsd 进程，该进程处理与该特定 Firewall Worker 实例位于同一核心上的所有检查 HTTPS 连接的初始 HTTPS 协商。如果分配给 Firewall Worker 实例的所有核心持续以超过 85% 的利用率运行，wstlsd 进程可能会 CPU 资源不足。因此，受 HTTPS 检查影响的网站将出现初始页面加载缓慢的问题。

- 5. 如果要在 Check Point 防火墙上尝试进行 HTTPS 检查的基准测试，请务必按此处详细说明启用“测试模式”下的 HTTPS 检查：sk104717：R77.30 及更高版本中的 HTTPS 检查增强功能。HTTPS 检查测试模式可补偿 HTTPS 负载测试流量中的非唯一性特性，并有助于确保准确的性能结果。

- 6. 如果因性能问题尝试对受 HTTPS 检查影响的流量进行内核调试，实际解密数据将不会显示在调试结果中，这可能会阻碍故障排除工作。要使解密数据出现在内核调试本身中，请执行以下命令：

```
fw ctl set int https_inspection_show_decrypted_data_in_debug 1
fw ctl set int ssl_inspection_extra_debug 1
```

如果您将这些设置用于非法和/或不道德的目的，那么您是个非常坏的人，应该为自己感到羞耻。

## Active Streaming、进程空间“跳转”& HTTPS 检查：关键点

- Active Streaming 充当 CPASXL 路径中连接的透明代理，与 PSLXL 或 SXL 路径相比，会产生显著更高的 CPU 开销。
- 在已经过载的防火墙上，需要主动流式传输和/或进程空间跳转的情况可能会导致明显的延迟。
- 某些防火墙功能是出于以下一个或多个原因在进程中实现的：确保防火墙稳定性、处理需要等待外部服务器响应的情况，以及/或因为它们是新实现的功能。
- *rad* 进程对众多安全模块的正常运行至关重要；防火墙上配置的缓慢或不可访问的 DNS 服务器可能会导致用户流量出现明显延迟。
- 受 HTTPS 检查影响的流量始终在 Active Streaming 路径 (CPASXL) 中处理。
- 出于性能原因，在 HTTPS 检查策略底部配置一条显式清理规则以匹配所有剩余流量并采用 Bypass 动作非常重要。
- 在 HTTPS 检查策略中永远不要使用服务“Any”。
- 请确保支持 AES-NI 处理器扩展，并使用 `cipher_util` 首先优先使用最高效的密码套件。
- 理想情况下，防火墙上不应超过 10% 的流量在 F2F 或 CPASXL 路径中处理。

# 第 12 章

# 大型猎物狩猎：大象流与 DoS 攻击

> Elliot: 这是一次 RUDY (R-U-Dead-Yet) 攻击。太棒了。
> Gideon: 太棒了？你觉得这太棒了？这正在要我们的命，Elliot。
>
> 《机器人先生》，剧集 "Eps1.0_hellofriend.mov"

## 背景

到本书此时，主要的防火墙调优调整已完成，希望防火墙性能已提升，CPU 利用率已下降。一切看起来都很好，您的利益相关者也很满意。

大多数情况下。

不时会收到零星报告，称防火墙性能下降似乎是随机发生的。该问题可能表现为某种交互式、对延迟敏感的协议（例如语音通话或视频流，甚至是 SSH 连接等交互式终端会话）运行缓慢。重新启动突然变差的延迟敏感连接总能立即解决性能问题。另一种投诉可能是大文件传输或复制在防火墙上的速度远低于预期，尽管防火墙已使用本书中的技术进行了专家级调优。

虽然此类间歇性问题可能源于您的内部网络，但也可能由外部因素引起。不幸的是，结果往往看起来一样：防火墙性能不一致或严重下降，且偶尔或突然出现，没有明显原因。一些管理员最初可能会怀疑组织遭受某种外部拒绝服务 (DoS) 攻击，但沮丧地发现，这种“DoS 攻击”实际上是由授权用户引起的大流量流！当然，症状包括用户投诉，以及您的 Firewall Worker 实例之间 CPU 使用率严重不平衡，尽管已启用 Dynamic Dispatcher（在第 6 章中介绍）。

所谓的“大象流”（Check Point 称其为“重连”）是任何防火墙（而不仅仅是 Check Point 生产的防火墙）面临的棘手问题。大象流是指少量连接（甚至只有一个连接）中包含巨量网络流量，且运行速度达到 LAN 速度 (1Gbps+)。起初看起来像大象流的情况，实际上可能会被发现是真正的 DoS 攻击，这将在本章后面介绍。

## 大象流：设置优先级与 USFW 局限性

在处理大象流时，至少会有三种竞争的流量类型争夺防火墙的处理资源：

- 1. 大象流 – 希望以尽可能高的速度传输数据
- 2. 交互式会话 – 对高延迟和抖动敏感的语音、视频、交互式终端/SSH 会话
- 3. 防火墙管理流量 – 策略安装、日志、SSH 管理、Gaia Web 管理

在某种程度上，您需要决定在牺牲其他类型的情况下，哪一种应在您的网络中获得最高优先级。此决定将由您组织的业务优先级和防火墙上的可用资源驱动。

在开始我们的大型猎物狩猎之前，我们需要使用 `lsmod` 命令确定您的防火墙上是否启用了 USFW：

```
[Expert@FW:0]# lsmod
Module        Size
vrrp_lkmod    299136
8021q         56592
vmmemctl      44456
button        40480
bfd_lkmod     187648
adpmod        14107144
wrpmod        43648
fwmod         48409412
simmod_0      18540592
bridge        103528
llc           42160
```

```
[Expert@FW:0]# lsmod
Module        Size
vrrp_lkmod    299136
vmmemctl      44456
button        40480
bfd_lkmod     187648
adpmod        14107144
wrpmod        43648
fw_5          48409412
fw_4          48409412
fw_3          48409412
fw_2          48409412
fw_1          48409412
fw_0          48409412
simmod_0      18540592
bridge        103528
llc           42160
```

### 已启用 USFW

### 已禁用 USFW

## 图 12-158：使用 lsmod 命令检查 USFW 状态

如果 USFW 已禁用，狩猎将容易得多，以下部分将适用于您的防火墙。如果 USFW 已启用，狩猎将更长且困难得多；请参见下一部分之后的“狩猎大象流（已启用 USFW）”部分。

## 狩猎大象流（已禁用 USFW）

在 R80.20 版本之前，狩猎大象流往往是一种相当随机的事情。幸运的是，在 R80.20 中，Check Point 添加了多种实时和历史工具来帮助追踪大象流，因此让我们确保在需要时它们都已启用并准备就绪。作为优先级队列功能的一个子集，存在一种名为“Evilutor”的评估方法，它默认会对重连进行分类，即使优先级队列功能本身未在模式 9 中完全启用也是如此。要验证 Evilutor 是否已启用，请运行命令 `fw ctl multik prioq`，它将在“Current mode is”之后返回三个值之一：

- Off – 已禁用 Evilutor 和优先级队列（模式 0）
- Evilutor-only – 已启用 Evilutor，已禁用优先级队列（模式 1 - 默认(**))
- On – 已启用 Evilutor，已启用优先级队列（模式 9）

** 如果启用了 USFW，则不支持 Evilutor-only 模式。

请确保模式不是“Off”，且至少为“Evilutor-only”。接下来，请通过运行命令 `cpview -s stat` 确保已启用 cpview 历史记录，它应报告服务正在运行。

## 诊断大象流（已禁用 USFW）

要查看已禁用 USFW 的防火墙上 Evilutor 检测到的当前和过去的大象流，请运行命令 `fw ctl multik print_heavy_conn`。如果该命令没有输出，则表示过去 24 小时内未检测到重连。





```
[Expert@FW:0]# fw ctl multik print_heavy_conn

Source: 192.168.0.2; SPort: 17234; Dest: 192.168.4.54; DPort: 80;
IPP: 6; Instance 1; Instance Load 71%; Connection instance load
100%

Source: 192.168.0.2; SPort: 19875; Dest: 192.168.4.54; DPort: 80;
IPP: 6; Instance 4; Instance Load 71%; Connection instance load
100%

Source: 192.168.0.2; SPort: 19871; Dest: 192.168.4.54; DPort: 80;
IPP: 6; Instance 2; Instance Load 71%; Connection instance load
100%
```

图 12-159: fw ctl multik print_heavy_conn 的输出

请注意，连接要被此命令报告为“重负载”，必须同时满足以下所有条件：

- 可疑连接必须持续至少 10 秒
- 在可疑连接的整个持续期间，防火墙工作器实例的总 CPU 负载必须大于 60%
- 可疑连接必须占用防火墙工作器实例总 CPU 负载的至少 50%。因此，如果防火墙工作器实例的总 CPU 利用率为 90%，则可疑连接本身必须至少占用其中的一半，即 45%。
- 可疑连接必须当前正在运行，或在过去 24 小时内发生过

fw ctl multik print_heavy_conn 命令和接下来介绍的其他技术始终会报告防火墙工作器实例编号，该编号通常与 CPU 或内核编号不同。假设通过 top 或其他命令，您看到 8 核防火墙上内核 #7 的 CPU 利用率为 100%。要将内核编号映射到防火墙实例编号，请运行命令 fw ctl affinity -l -r。在我们的示例中，内核 #7 映射到防火墙工作器实例 #0，如本截图所示：

```
[Expert@gw-34149f:0]# fw ctl affinity -l -r
CPU 0: eth0 eth1
CPU 1: fw_5
mpdaemon fwd cprid cpd
CPU 2: fw_3
mpdaemon fwd cprid cpd
CPU 3: fw_1
mpdaemon fwd cprid cpd
CPU 4:
CPU 5: fw_4
mpdaemon fwd cprid cpd
CPU 6: fw_2
mpdaemon fwd cprid cpd
CPU 7: fw_0
mpdaemon fwd cprid cpd
All:
```

图 12-160: 将内核编号映射到防火墙实例编号

在 cpview 的 Advanced...CoreXL...Instances...Instance# 下，“Top FW-Lock consumers”屏幕是识别饱和防火墙工作器实例上可疑大象流的另一种技术。请注意，系统会要求您为正在查看的特定防火墙工作器实例启用统计信息收集，并在完成后禁用它：

```
CPVIEW.Advanced.CoreXL.Instances_FW-Instance0-5.FW-Instance0 23Dec2019 5:17
Overview SysInfo Network CPU I/O Software-blades Hardware-Health Advanced
CPU-Profiler Memory Network SecureXL ClusterXL CoreXL PrioQ Streaming >>
Overview Global Instances
FW-Instance0-5
FW-Instance0 FW-Instance1 FW-Instance2 FW-Instance3 FW-Instance4 >>
ATTENTION: Statistics are active (may affect performance). Press 'a' to deac
More info available By scrolling up
Top FW-Lock consumers:
Type Time (CYC) Time ago (sec) Data
F2P: 492811 0 <0, 192.0.2.2, 23212, 129.82.102.32, 22, 6>
```

图 12-161: 在 cpview 中查看大象流 - Top FW-Lock

虽然这些宝贵的信息只能通过 cpview 实时查看，但假设 USFW 已禁用，防火墙工作器实例的 Top Lock 信息也可以直接从命令行在脚本中随时间收集。假设饱和的防火墙工作器实例为 #0：

```
echo 1 > /proc/cpkstats/fw_worker_0_stats
cat /proc/cpkstats/fw_worker_0_stats
echo 0 > /proc/cpkstats/fw_worker_0_stats
```

![](img/5214c9d373b0b50ce0e82c177e1d30e2_427_0.png)

警告：完成后，请务必使用上面显示的最后一个命令关闭防火墙工作器实例上的统计信息！长期保持开启状态会导致性能随时间下降。

实时查找占用大量 CPU 的连接的更好方法是 cpview 的 CPU...Top Connections 屏幕：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_428_0.png)

图 12-162: 在 cpview 中查看大象流 - Top Connections

如果您之前已识别已知大象流的属性，并想查看它们当前由哪些防火墙工作器实例处理，命令 fw ctl multik gconn 将显示 CoreXL 全局跟踪的所有连接以及它们当前正在执行的防火墙实例。此命令也是获取当前在饱和防火墙工作器实例上处理的所有连接列表的绝佳方式：

| Segm | Src IP | S.port | Dst IP | D.port | Proto | Flags | PP | Ref | Cnt | Instl |
|------|--------|--------|--------|--------|-------|-------|----|-----|-----|-------|
| 1 | 4.2.2.2 | 53 | 192.0.2.222 | 47690 | 17 | FP | ... | No | 0/0 | 2 |
| 1 | 192.0.2.222 | 53784 | 4.2.2.2 | 53 | 17 | FP | ... | No | 0/0 | 3 |
| 1 | 8.8.8.8 | 53 | 172.31.128.236 | 47366 | 17 | FP | ... | No | 0/0 | 2 |
| 1 | 4.2.2.2 | 53 | 192.0.2.222 | 53784 | 17 | FP | ... | No | 0/0 | 3 |
| 0 | 192.0.2.1 | 61695 | 192.0.2.222 | 22 | 6 | FP | ... | No | 0/0 | 4 |
| 1 | 172.31.128.236 | 57925 | 8.8.8.8 | 53 | 17 | FP | ... | No | 0/0 | 0 |
| 0 | 172.31.128.236 | 47698 | 4.2.2.2 | 0 | 1 | FP | ... | No | 0/0 | 0 |
| 1 | 192.0.2.222 | 47690 | 4.2.2.2 | 53 | 17 | FP | ... | No | 0/0 | 2 |

图 12-163: 查看 CoreXL 全局连接表 - fw ctl multik gconn

## 追踪大象流（USFW 已启用）

很遗憾地通知您，启用 USFW 后追踪大象流会困难得多。再次强调，在未先咨询 Check Point TAC 的情况下，我绝不建议更改 USFW 的状态（无论其默认值为何）。具体而言，仅为了获取上一节中演示的追踪工具而禁用 USFW 可能不是个好主意，并且可能会引起其他问题。如将显而易见，启用 USFW 时可供我们使用的大象流追踪工具相当有限。

## 诊断大象流（USFW 已启用）

再次假设过载的防火墙工作器实例为 #0，我们想查看当前在该实例上执行的最占用资源的连接。基本上，我们需要获取该实例当前正在处理的所有连接的捕获，然后将其输入到名为 connstat 的特殊工具中。我们可以使用的另一种并行技术是在饱和的防火墙工作器实例上使用 fw monitor 进行数据包捕获，然后将结果输入到名为 CPMonitor 的特殊工具中。因此，我们的追踪过程如下所示：

```
fw -i 0 tab -t connections -u > connections_0.txt
fw -i 0 monitor -v -e "accept;" -o capture_0.pcap
```

第一个命令将几乎立即完成，请让第二个命令的捕获执行大约 30 秒左右。connections_0.txt 文件的内容需要输入到 `connstat` 实用程序中，有关说明请参见：sk855780: 如何使用 'connstat' 实用程序。30 秒数据包捕获的结果需要由 **CPMonitor** 工具分析，有关说明请参见此 SK：sk103212: 使用 'CPMonitor' 工具进行流量分析。这两个工具的结果将使您能够识别任何存在的大象流。

## 修复大象流

在本节中，我们将介绍可用于大象流的修复策略。可用的不同技术以及您为特定环境选择哪一种，将主要取决于以下主要因素：

- 您的防火墙是否启用了 USFW
- 您是否希望大象流运行得更快，即使以牺牲对延迟敏感的连接为代价，或者反之
- 您是希望对大象流的处理方式进行更细粒度的静态控制，还是更倾向于更动态、无需干预的方法

### 优先级队列

对于未启用 USFW 的防火墙，启用完整的优先级队列功能，是大象流修复中最接近“无需干预的‘设置并遗忘’”解决方案的方法。优先级队列确保已识别的大象流被分配尽可能低的排队优先级，而关键防火墙控制流量被分配最高优先级。除非防火墙工作器实例以 100% 利用率运行，否则优先级排队根本不会处于活动状态，除了 Evaluator 会记录大象流之外。





符合前面讨论过的条件。但是，一旦防火墙工作器实例在完全启用优先队列（模式 9）的情况下达到 100% 利用率，默认的先进先出（FIFO）排队策略将被暂停，该防火墙工作器上的所有重型连接都将获得最低排队优先级。一旦防火墙工作器实例的利用率降至 100% 以下，所有数据包（包括与大象流相关的数据包）的正常 FIFO 处理将恢复。

检查防火墙是否因负载高而实际启用了优先队列的最简单方法，是通过 cpview 工具的 Advanced...PrioQ 屏幕：

```
CPVIEW.Advanced.PrioQ
-------------------------------------------
Overview SysInfo Network CPU Software-blades Advanced
-------------------------------------------
CPU-Profiler Memory Network SecureXL ClusterXL CoreXL PrioQ S
-------------------------------------------
Overview Instances
-------------------------------------------
PrioQ General Information
-------------------------------------------
PrioQ enabled 0
Number of active queues 8
Queue length limit 512
packet limit/conn 128
```

图 12-164：使用 cpview 检查优先队列状态

在未启用 USFW 的防火墙上，优先队列功能默认设置为仅评估器（模式 1），我建议保持此设置，除非你已确凿识别出大象流/重型连接的存在，并且它们正在为对延迟敏感的连接造成明显的性能问题。虽然在 R80.30 中优先队列仍未默认完全启用（模式 9），但这是一个成熟的功能，并且很可能在未来版本中默认完全启用。要启用完整的优先队列处理，请运行命令 fw ctl multik prioq，并从出现的菜单中选择“On”选项。将需要重新启动。有关优先队列功能的最新信息，请参阅：sk105762: 防火墙优先队列（R77.30 / R80.10 及更高版本）。

如果启用了 USFW，则支持优先队列，但仅限静态优先级模式；实时负载不能用于优先级分类。这意味着，虽然可以创建静态排队规则，将大象流/重型连接排在防火墙工作器实例处理队列的最后，但你必须事先知道大象流的属性才能进行设置。如果启用了 USFW，则无法使用实时连接和 CPU 负载信息来进行动态优先队列调整。有关如何通过 $FWDIR/conf/prioq.conf 配置文件为具有已知属性的大象流设置静态优先队列处理的说明，请参见 sk105762: 防火墙优先队列（R77.30 / R80.10 及更高版本）的第 4 部分。

如果优先队列已启用，并且由于防火墙工作器实例中的 CPU 饱和而变为活动状态，则可能会增加由于饱和工作器上的 CoreXL 输入队列溢出而导致丢包的几率，如这里所述：sk61143: CoreXL 因 "fwmultik inbound packet_from_dispatcher Reason: Instance is currently fully utilized" 而丢弃流量。如果遇到这种特定情况，我建议首先使用本章中描述的其他大象流缓解策略来缓解此问题。就像接口环形缓冲区一样，增加 CoreXL 输入队列缓冲区应被视为最后的手段，因为它只是掩盖了问题的症状，而不是解决实际问题本身。

最后注意一点：优先队列功能在 2 核防火墙上可能无法按预期运行，应保持禁用状态。

## 使用 fast_accel 强制加速大象流

![](img/5214c9d373b0b50ce0e82c177e1d30e2_432_0.png)

虽然使用 fast_accel 功能可确保在 SXL 路径中高效处理大象流量，但这样做会禁用该流量的几乎所有防火墙检测，无论你的访问控制和威胁防护策略如何规定。因此，经过此功能基本列入白名单的流量流中可能会发生各种不好的事情，在使用前需要进行仔细的风险分析。如果涉及的系统之一或两者不受信任和/或不在你组织的直接管理控制之下，则不建议使用 fast_accel。

如果事先知道大象流的属性，则可以基本上强制在 SecureXL 内处理该大象流的数据包。这样做将消除此功能匹配的大象流与在防火墙工作器实例中处理的对延迟敏感的连接之间的竞争，因为大象流的数据包现在是在 SND/IRQ 核上处理的。

无论防火墙是否启用了 USFW，fast_accel 功能均可用，但你可能需要在防火墙上加载最新的 Jumbo HFA 才能获得此功能。fast_accel 功能在任何初始防火墙代码版本（包括 R80.30）中均不存在，后来通过 Jumbo HFA 添加。假设我们有一个具有以下已知属性的大象流：

- 源 IP：192.168.4.96
- 目标 IP：192.168.99.0/24
- 目标端口：22
- IP 协议：6 (TCP)

将此流量强制进入 SND/IRQ 核上的完全加速 SXL 路径的语法如下：

```
fw ctl fast_accel add 192.168.4.96 192.168.99.0/24 22 6
fw ctl fast_accel enable
fw ctl fast_accel show_table
```

```
[Expert@FW]# fw ctl fast_accel show_table
```

| # | 源 IP | 目标 IP | D-端口 | 协议 | 命中次数 |
|---|---|---|---|---|---|
| 1) | 192.168.4.96/32 | 192.168.99.0/24 | 22 | 6 | 0 |

图 12-165：带有命中次数的 fw ctl fast_accel show_table 输出

如果出错，现有的 fast_accel 条目无法编辑；你必须使用 fw ctl fast_accel delete 命令将其删除，然后重新添加。请注意，fw ctl fast_accel show_table 命令将显示已添加的各种 fast_accel 指令的命中次数统计信息，要重置这些统计信息，请执行 fw ctl fast_accel reset_stats 命令。

由于此功能可能具有敏感性，对 fast_accel 功能所做的所有配置更改的审核日志都存储在文件 $FWDIR/log/fw_fast_accel.log 中。有关此功能的更多信息，请参见 sk156672: 适用于 R80.20 及更高版本的 SecureXL 快速加速器 (fw fast_accel) 和 sk139772: 适用于非可扩展平台 R77.30/R80.10 的 SecureXL 快速加速器 (sim fastaccel)。

## SecureXL 速率限制与网络配额

该功能引入于 R76，并在 R77.10 中进一步增强，这是一个非常有用但被低估的功能，由运行在 SND/IRQ 核上的 SecureXL 的可疑活动监控 (SAM) 命令 fw sam_policy add quota 组成。它允许创建灵活、快速响应的 SAM 规则，以限制源（或目标）IP 地址、网络或地理国家/地区可消耗的新连接请求数、并发连接数、总数据包数和/或总有效载荷数据字节数。配额强制执行直接由 SecureXL 执行，对于限制大象流的带宽（甚至新连接）消耗非常有用。请注意，Check Point 不断增强此速率限制功能，因此请务必查看 sk112454: 如何为 DoS 缓解配置速率限制规则，以获取最新更新。

这里我们看到 fw sam_policy add quota 命令的用法：

```
[Expert@gw-34149f:0]# fw sam_policy add quota
add quota: bad number of arguments
NAME: fw sam add quota - add a rule with quota limits
USAGE:
fw sam_policy add ... quota [flush true]
[source-negated true] source SOURCE
[destination-negated true] destination DESTINATION
[service-negated true] service SERVICE
[LIMIT-NAME LIMIT-VALUE] [LIMIT-NAME LIMIT-VALUE] ...
[track TRACK]
OPTIONS:
flush: load quota rules
SOURCE: range, cidr, cc or asn,...
SERVICE: IPPROTO/[PORT-(PORT)]...
LIMIT-NAME: concurrent-conns, new-conn-rate, pkt-rate,
byte-rate, concurrent-conns-ratio, new-conn-rate-ratio,
pkt-rate-ratio, byte-rate-ratio
TRACK: source or service
```

图 12-166：fw sam_policy add quota 的速率限制选项

请注意，不仅可以为数据包和字节计数速率建立限制，以强制减慢大象流及其关联数据包的速度，从而为对延迟敏感的连接让路，还可以限制新连接速率。

![](img/5214c9d373b0b50ce0e82c177e1d30e2_435_0.png)

不要将 fw sam_policy add quota 命令与更早的 fw sam 命令和较新的 fw sam_policy add ip 命令混淆。虽然后两个命令当然可以用于阻止流量，但强制执行将在防火墙工作器实例的 F2F 路径中进行。这可行，但比使用 fw sam_policy add quota 命令效率低得多，该命令强制执行



在 SND/IRQ 核心上直接在 SecureXL 中配置 quotas。在 SecureXL 中手动阻止单个 IP 地址时，请勿使用 pkt-rate 为零的 quota；完成此操作的最高效方式是通过本章后面介绍的 SecureXL “Blacklist” 功能。

不过请记住，如果使用 quota 将大象流（elephant flow）的数据包速率（pkt-rate）或字节速率（byte-rate）任意限制为静态值，可能会导致处理能力“闲置”。换句话说，一旦大象流达到这些选项定义的静态限制，就不允许再提高速度，即使有大量空闲处理能力可用。因此，虽然此功能可用于防止延迟敏感型连接因大象流而受影响，但使用 pkt-rate 和 byte-rate 等静态值可能导致可用防火墙处理资源的利用率低于最佳水平。

不过，此命令还有两个值得提及的选项：pkt-rate-ratio 和 byte-rate-ratio。这些非常有趣的选项在为匹配大象流建立限制时会考虑防火墙上的动态负载比率；它们使用的度量标准是 1-65535。例如，如果在匹配已知大象流属性的 fw sam_policy add quota 语句中指定了 32766（占 65535）的 byte-rate-ratio，则该大象流永远不允许消耗当前通过防火墙的总带宽的 50% 以上。因此，如果当前有总共 100Mbps 的流量通过防火墙，则匹配的大象流永远不允许消耗其中超过 50Mbps。如果当前有 1Gbit 的流量通过防火墙，则大象流不允许消耗其中超过 500Mbps。fw sam_policy add quota 命令确实有点令人生畏，因为有 20 多个不同的参数和匹配条件可用，所以让我们继续使用连接速率作为示例快速演示一下。

你的新内部审计员 Jim Proft 发现了 nmap 和 Nessus 攻击工具的妙用，并且正在尽情地用大量端口扫描流量轰炸你性能不足的防火墙，这些流量针对你组织的各个 DMZ 网络。Jim 的内部工作站拥有静态 IP 地址 192.168.48.96，正在针对可汇总为 172.17.8.0/22 的各个目标 DMZ 网络。你希望让 Jim 正常工作（因为没有人愿意让审计员不高兴），但你需要确保其他人都能获得可接受的防火墙性能。你决定将 Jim 的工作站限制为每秒 100 个新连接请求。执行此操作的命令如下：

```
fw sam_policy add -a d -l r -n Limit_Jim_Proft_PortScanning quota \
source cidr:192.168.48.96/32 destination cidr:172.17.8.0/22 service any \
new-conn-rate 100 flush true
```

（注意：命令第 1 行和第 2 行末尾的 '\' 字符是反斜杠，允许我们将同一命令继续到下一行）

示例 fw sam_policy add quota 命令的关键参数：

- -a d（动作：丢弃）
- -l r（常规日志记录）
- -n Limit_Jim_Proft_PortScanning（规则名称）
- new-conn-rate 100（将新连接速率限制为 100/秒）
- flush true（使此新速率限制规则立即生效）

我们可以使用 fw sam_policy get 命令检查规则的状态：

```
[Expert@FW:0]# fw sam_policy get
operation=add uid=<5dfe3e23,00000000,0102a8c0,00003e74> target=all timeout=indefinite action=drop log=log name=Limit_Jim_Proft_PortScanning source=cidr:192.168.48.96/32 destination=cidr:172.17.8.0/22 service=any new-conn-rate=100 flush=true req_type=quota
```

图 12-167：使用 fw sam_policy get 检查速率限制规则

我们可以使用 fwaccel dos stats get 命令检查执行状态，该命令提供大量统计信息：

```
[Expert@FW:0]# fwaccel dos stats get
Firewall:
Number of Elements in Tables:
Penalty Box Violating IPs: 0 (size
Blacklist Notification Handlers: 0 (size
SXL Device 0:
Total Active Connections: 0
Total New Connections/Second: 0
Total Packets/Second: 0
Total Bytes/Second: 0
Reasons Packets Dropped:
IP Fragment: 0
IP Option: 0
Penalty Box: 0
Blacklist: 0
Rate Limit: 0
Number of Elements in Tables:
Penalty Box: 0
Non-Empty Blacklists: 0
Blacklisted IPs: 0
Rate Limit Matches: 0
Rate Limit Source Only Tracks: 0
Rate Limit Source and Service Tracks: 0
```

图 12-168：使用 fwaccel dos stats get 检查速率限制统计信息

但我们做了所有这些，Jim 仍然开心地大笑着，每秒向我们的防火墙发送超过 100 个连接请求！我们的新 quota 为什么不起作用？请记住，这些 quota 最初旨在减轻 DoS 攻击的影响，而 DoS 攻击最常出现在防火墙的外部接口上。默认情况下，这些 quota 仅在防火墙的外部接口上强制执行。要在所有防火墙接口上强制执行我们的 quota（并立即终止 Jim 刺耳的笑声），请运行 fwaccel dos config set --enable-internal 命令。如果在配置这些速率限制功能时因配置错误而突然出现严重问题，以下命令可以救你一命，它会立即将这些功能的所有执行置于仅监控模式：`fwaccel dos config set --enable-monitor`。纠正问题后，运行 `fwaccel dos config set --disable-monitor` 以禁用仅监控模式并恢复速率限制执行。

如我们的示例所示，此功能可用于限制内部系统（例如运行端口扫描的内部审计员）或网络，这些系统或网络在防火墙状态表中占用了过多连接，或者是通过防火墙发送极大数据包突发流量的大象流，这会对整体防火墙性能产生不利影响。这些特殊规则并不真正属于防火墙的主安全策略，但可以在加速层中高效地丢弃流量，而无需等到流量到达防火墙工作器实例。

此功能与 IPS “Network Quota” 保护有些相似，但使用 IPS “Network Quota” 功能的一个严重缺点是，受此 IPS 保护约束的所有流量都无法获得任何 SecureXL 加速，并且将始终走防火墙路径。本节讨论的速率限制功能不受此性能限制，并且完全在加速路径中实现。有关最新信息，请参阅 [sk112454: 如何为 DoS 缓解配置速率限制规则](sk112454: How to configure Rate Limiting rules for DoS Mitigation)。

## SecureXL 和服务质量（QoS）模块

R80.20+ 中 SecureXL 的一项重大增强是能够直接在 SXL 路径中强制执行服务质量（QoS）模块；换句话说，从 R80.20 开始，受 QoS 模块强制执行约束的流量不再被排除在 SecureXL 完全加速之外。使用 QoS 模块提供了非常广泛的选项，以防止大象流占用延迟敏感型连接。虽然上一节介绍的 `fw sam_policy add quota` 实用程序主要关注各种形式的限制，但功能齐全的 QoS 模块可以为延迟敏感型连接建立每规则或每连接的带宽保证。QoS 模块的其他功能包括加权公平排队（WFQ），当然还有每连接或每规则的带宽限制。不要在 ACL/URLF 策略层中使用 Limit 动作来限制大象连接的带宽；这样做会将大象流的流量强制进入 PSLXL 路径并进一步降低性能。

鉴于 R80.20+ 中 QoS 直接在 SecureXL 中实现，QoS 及其所有功能值得重新审视，以减轻大象流/重连接的影响。如果防火墙上启用了 QoS 并怀疑其是性能问题的根源，可以“实时”禁用 QoS 以便轻松测试。运行命令 `fgate ctl etmreg off`，重新测试性能，然后使用 `fgate ctl etmreg on` 命令再次启用 QoS；可以使用 `fgate stat` 命令检查 QoS 强制执行的状态。

在某些配置中，当 USFW 禁用时，不支持将 QoS 与 SMT 结合使用，有关最新更新，请参阅：sk93000: SMT（超线程）功能指南 和 sk149973: 如何在 23900 设备上启用 USFW（用户空间防火墙）。

## 猎手变成了猎物：DoS 攻击

此时，你对间歇性防火墙性能问题的调查得出了一个令人担忧的发现：这些问题是由真正的 DoS 攻击引起的，而不是大象流。现在，大象流猎手变成了猎物！

在 R80.20 之前，多年来引入了多种不同的方法来在 SecureXL 中阻止或限制流量，最终变得有些混乱。示例命令包括 `sim hlqos`、`sim dropcfg`、`fw samp`、`sim erdos` 和 `sim_dos ctl`。在特定情况下不一定总是清楚应该使用哪一个，而且其中一些命令之间存在功能重叠，这增加了混乱程度。

幸运的是，在 R80.20+ 中，所有这些各种 SecureXL 功能都通过 `fwaccel dos` 和 `fw sam_policy` 命令简化并更新为一组更清晰的功能。前者命令主要负责以各种形式进行阻止和黑名单处理，而后者命令大致相当于旧的 `fw samp` 命令，并允许各种由 SecureXL 高效强制执行的速率限制和 quota 选项。对于速率限制功能，使用



**fw sam_policy** 比 IPS 签名 "Network Quota" 更甚，启用后将几乎终止防火墙中的所有加速。

我们在防火墙最繁忙期间，所有 CPU 核心保持 50% 空闲，且 RX-DRP 速率低于 0.1% 的既定目标，在很大程度上增强了防火墙抵御拒绝服务（DoS）攻击的能力，方法是确保有大量处理“余量”可用。本章列出的功能可进一步显著提升防火墙抵御 DoS 攻击的能力。

有关最新 Check Point 防火墙 DoS 缓解策略，请参阅 sk112241：最佳实践 - 针对 Check Point 安全网关的 DDoS 攻击。

## 激进老化

在实际环境中，一个不错的起点是确保防火墙始终启用“激进老化”。在 R80.10+ 防火墙上，激进老化已从 IPS 模块中分离，并成为访问控制策略层中检查设置组件的一部分，如下所示：

- 访问控制
- 策略
- NAT
- 威胁防护
- 策略
- IPS
- 标准威胁防护
- 异常
- 共享策略
- 地理策略
- HTTPS 检查
- 检查设置

| 设置 | 性能影响 | 默认检查 |
|---|---|---|
| 激进老化 | | 丢弃 |
| ASQL 仅请求 | | 非活动 |
| ASQL 仅良性 | | 非活动 |

### 激进老化

| 配置文件 | 操作 | 跟踪 | 捕获数据包 |
|---|---|---|---|
| 默认检查 | 丢弃 | 日志 | 否 |
| 推荐检查 | 丢弃 | 日志 | 否 |

- 连接表接近其限制的百分比（%）：80
- 内存消耗接近网关容量的百分比（%）
- 连接表和内存消耗均超过特定阈值

图 12-169：激进老化设置选项

启用激进老化后，默认情况下，如果防火墙上的 RAM 消耗量和连接表容量达到 80%，防火墙连接表中最旧的空闲连接将被提前过期，以尝试防止防火墙耗尽可用 RAM 内存或连接表容量。如果防火墙耗尽这两种资源中的任何一种，尝试通过防火墙启动的新连接将被丢弃，整体防火墙性能将受到影响。默认情况下会记录激进老化。每当超过阈值且激进老化变为活动状态时，诸如 **FW-1: 检测到容量问题：连接表/内存消耗已超过 XX%** 之类的消息将写入防火墙的 syslog，并在 SmartConsole GUI 中可查看的防火墙流量日志中出现。

此功能可作为一项极佳的“煤矿中的金丝雀”通知，表明您的防火墙因合法连接数量意外激增，或因 DoS 攻击开始而突然接近其容量限制，具体取决于攻击的性质和范围，可能需要启用下文列出的某些其他功能。在第 13 章中，这将是我们设置的主动警报之一，用于通知您防火墙出现问题，您应停止当前操作并查看发生了什么。

## SecureXL 与 SYN 洪水攻击/加速 SYN 防御

尽管用于防御所谓“SYN 洪水”的 IPS 防护/检查设置自 R70 版本起就已存在，但由于一个简单事实，在 R80.10 及更早版本中很少启用：受 Syn Attack 签名约束的所有流量均无法加速，且始终会走 F2F 路径；因此，该防护被分配了“关键”性能影响。虽然 Syn Attack 检查设置目前仍被分配“关键”性能影响，但我很高兴地报告，在 R80.20 及更高版本防火墙上，Syn Attack 防护现已完全在 SecureXL 内实现，并称为“加速 SYN 防御”，如果在防火墙上启用，将不再自动强制所有流量走 F2F 路径。命令 **fwaccel synatk** 用于查看和配置此新的基于 SecureXL 的功能。

如果您正面临确认的 SYN 洪水攻击，启用 Syn Attack 检查设置签名以保护您的服务器现在是一个现实的选择。有关此受欢迎变更的更多信息，请参见：**sk120476: R80.20 及更高版本中 IPS "SYN 攻击"（SYN 防御）防护的重要更改。**

## SecureXL 黑名单

在某些情况下，您可能希望将 IP 地址“列入黑名单”，并让 SecureXL 高效地丢弃其所有流量，直到您手动将其移除。使用 SecureXL 黑名单是丢弃来自单个 IP 地址的所有流量的最有效方法。在 R80.20 中引入的 fwaccel dos blacklist 命令或多或少是手动添加的丢弃模板的替代方案：

```
[Expert@FW:0]# fwaccel dos blacklist
Missing arguments
Usage: fwaccel dos blacklist CMD [CMD...]
```

SecureXL 中 IP 黑名单的接口。

命令：
- -a addr - 将 IP 添加到黑名单
- -d addr - 从黑名单删除 IP
- -s - 显示黑名单
- -F - 从黑名单刷新所有 IP

图 12-170：SecureXL DoS 黑名单选项

对黑名单的添加会立即生效，但重启后不会保留。可以使用 fwaccel dos config set --disable-blacklists 和 fwaccel dos config set --enable-blacklists 命令实时切换现有黑名单的强制执行。

## 丢弃模板与丢弃优化

丢弃模板于 R70 中引入，作为一种将“快速丢弃”规则直接插入加速路径的技术，以更快速、更高效地丢弃违规流量；这些“快速丢弃”规则与 SmartConsole 中可见的主安全策略规则完全无关。除非使用丢弃模板，否则只有被接受的流量才能通过 SecureXL 会话速率加速模板进行加速并避免规则库查找。不匹配接受模板的流量将不得不经过完整的安全策略评估，才能最终发生丢弃。这当然会比直接在加速路径中立即丢弃流量产生远大得多的 CPU 开销。虽然丢弃模板仍然是 SecureXL 的一部分，但现在当满足某些阈值时，它们可以自动传播到 SecureXL 中。

在 SmartConsole 的防火墙对象上启用时，丢弃优化利用各种默认阈值来决定何时开始形成动态创建的丢弃模板，以及何时应自动将其移除。在防火墙对象上执行启用丢弃优化的操作，位置如下：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_446_0.png)

图 12-171：在防火墙对象上启用丢弃优化的复选框

启用丢弃优化后，默认阈值规定，如果单个防火墙工作器实例上每秒发生的丢弃数超过 101 次，则该功能将激活。违规流量的丢弃模板将自动形成并插入 SecureXL 加速层；丢弃将立即在加速路径中开始发生，无需访问防火墙路径进行规则库查找，从而节省防火墙工作器实例上的宝贵 CPU 资源。

一旦总的丢弃数量下降到每秒少于 20 次（基于默认阈值），丢弃优化功能将停用，并且在此事件期间动态创建的所有丢弃模板都将从加速路径中移除。丢弃现在将再次在防火墙路径中发生，如果在匹配并丢弃流量的安全策略规则的跟踪列中指定了完整日志，则会进行完整日志记录。

那么不可避免的问题是：您应该在防火墙上启用丢弃优化吗？它默认未启用（包括在 R80.30 中），并且即使您的组织已确认正在遭受 DoS 攻击，在大多数环境中也可能不应打开丢弃优化；下一节中描述的较新“惩罚框”功能



远为灵活且更易于排查故障。在启用 Drop Optimization 之前，请考虑以下事项：

- Drop Optimization 的动态特性起初可能会带来虚假的安全感，随后导致间歇性问题。示例：在 SmartConsole 中启用了 Drop Optimization 并推送了策略到防火墙。当前丢弃率不足以形成动态 Drop 模板；你执行测试计划，一切看起来都正常。但随后丢弃率上升到开始动态形成 drop templates 的程度。那时你会开始注意到之前不存在的各种网络问题；Drop Templates 丢弃的流量默认*不会*被记录。

- SecureXL 可根据流量状况在未经你干预或知晓的情况下开始动态丢弃流量。幸运的是，默认情况下，当 Drop Optimization 达到其激活阈值以及再次低于其停用阈值时，防火墙日志中都会出现一条日志条目。在持续激活期间，Drop Optimization 默认还会每 5 分钟发出另一条日志条目，提供丢弃数据包数量的统计信息。如果在启用 Drop Optimization 后的某个时间点开始遇到无法解释的问题，请留意防火墙流量日志中的这些日志条目。再次强调，当 Drop Optimization 处于活动状态时，该功能*不会*提供显示 drop template 确切匹配内容（源 IP、目标 IP、服务等）的单个日志。

- 如果你怀疑流量当前正被 Drop Templates 丢弃，可以运行命令 `fw ctl zdebug -T drop`，该命令将实时显示防火墙丢弃的所有数据包（包括 Drop Templates）；在这种情况下，zdebug 输出中的丢弃原因将显示为 **攻击缓解**。命令 `fwaccel templates -d` 也会显示防火墙上由 Drop Optimization 创建的任何活动 drop templates（如果当前处于活动状态）。

撰写本文时存在一个已知问题，即由于 drop templates 未被正确卸载到 SecureXL，导致防火墙 Worker 实例 CPU 利用率过高，有关可用修复程序和最新更新，请参阅此 SK：sk150812: 当流量被 fw_workers 丢弃时 CPU 过高。

## SecureXL “惩罚框”机制

该功能由 **fwaccel dos config set** 命令启用，并通过 **fwaccel dos config get** 命令查看，如果启用，它将默认开始自动丢弃来自每秒导致超过 500 次访问控制和/或威胁防御丢弃操作的源 IP 地址的所有流量。违规 IP 地址将被放入“惩罚框”中，默认时长为 180 秒，其所有流量将由 **SecureXL** 高效丢弃。针对惩罚框 IP 地址的日志记录有多种选项，并且建议使用此功能而非上一节中描述的 Drop Optimization。惩罚框默认未启用，可以使用 **fwaccel dos config set** 命令启用：

```
[Expert@FW:0]# fwaccel dos config set
ERROR: Please provide at least one option
Usage: fwaccel dos config set
[--disable-rate-limit | --enable-rate-limit ]
[--disable-pbox | --enable-pbox ]
[--disable-blacklists | --enable-blacklists ]
[--disable-drop-frags | --enable-drop-frags ]
[--disable-drop-opts | --enable-drop-opts ]
[--disable-internal | --enable-internal ]
[--disable-monitor | --enable-monitor ]
[--disable-log-drops | --enable-log-drops ]
[--disable-log-pbox | --enable-log-pbox ]
[-n NOTIFY_RATE | --notify-rate NOTIFY_RATE ]
[-p PBOX_RATE | --pbox-rate PBOX_RATE ]
[-t PBOX_TMO | --pbox-tmo PBOX_TMO ]
```

图 12-172：SecureXL 惩罚框选项

在惩罚框期间，来自源 IP 地址的所有流量均由 SecureXL 加速层丢弃，根本不会到达防火墙路径。有关更多信息，请参见：sk74520: 针对违规 IP 地址的 SecureXL 惩罚框机制是什么？。惩罚框的强制执行可以使用 fwaccel dos config set --enable-pbox 和 fwaccel dos config set --disable-pbox 命令实时切换。

## 管理数据平面分离

如果你的防火墙不断受到大象流和 DoS 攻击的困扰，即使采用本章中描述的补救措施，它们有时也会影响你成功管理防火墙的能力。管理功能包括策略安装、及时接收流量日志，以及通过 SSH 会话或 Gaia Web 界面执行其他防火墙管理功能。比在危机中却无法成功管理防火墙（因为它负载过重）更令人沮丧的事莫过于此！管理数据平面分离（MDPS）功能在 R80.30 版本中引入，并在 sk138672: 管理数据平面分离 中有所描述。此功能有两个主要组件，可以根据需要一起启用或单独启用：

- 路由分离 – 创建一个单独的路由表和专用的仅管理网络接口，该接口专用于管理流量，绝不用于穿过防火墙的生产流量。因此，即使“主”生产流量路由表配置错误，或在动态路由环境中遇到收敛问题，防火墙管理流量的路由也会单独处理且不受影响。

- 资源分离 – 分配一个专用核心/CPU，专用于管理功能，不分配为 SND/IRQ 或防火墙 Worker 实例。因此，即使大规模 DoS 攻击完全压垮所有 SND/IRQ 和防火墙 Worker 实例，管理功能仍保留处理资源且不受影响。

MDPS 默认未启用。在资源分离的情况下，为管理功能分配专用处理核心意味着可用于 CoreXL 处理生产流量的核心会减少一个（以及一个网络接口）。在任何情况下，专用处理核心都不会用于处理生产流量，即使它完全空闲，因此如果启用 MDPS，部分防火墙处理能力可能会被“闲置”。例如，在默认 2/6 CoreXL 拆分的 8 核心防火墙上，拆分需要调整为 2/5。

应该在你的防火墙上启用 MDPS 吗？这将高度取决于你的网络架构和防火墙位置；以下是应考虑的因素：

- 防火墙必须至少拥有 8 个物理核心才能使用 MDPS
- 物理核心数量必须与 CoreXL 许可的核心总数匹配；不支持将专用管理核心分配给“未许可”核心
- 防火墙位于远程站点，且不可用“带外”基于控制台的管理

- 你的防火墙或组织是频繁 DoS 攻击的目标，并且过去已影响你管理防火墙的能力

- 如果防火墙正在参与动态路由协议（BGP、OSPF），则必须快速发送和接收路由更新，以确保收敛且稳定的生产路由表。路由进程可以手动绑定到管理核心，从而确保即使所有其他核心都饱和，路由协议仍保持稳定。请注意，当防火墙 Worker 实例完全饱和时，优先队列功能也可用于动态优先处理动态路由流量，但前提是 USFW 已禁用。如果 USFW 已启用，prioq.conf 文件中的静态优先队列语句可以在高负载下优先处理动态路由更新的发送和接收。

如果 DoS 攻击对你的组织来说正在变得常规且越来越令人烦恼，请注意 Check Point 确实销售专用 DDoS Protector 设备。





## 大型猎捕：大象流与DoS攻击要点

- 大象流是指在局域网速率下（可达1Gbps以上）传输非常大数据量的单个连接。
- Check Point在其文档中将大象流称为“重连接”。
- 防火墙上USFW的状态将显著影响可用的大象流检测和修复工具。
- 优先级队列可用于确保同一防火墙工作器实例上的“小鼠”连接不会被大象流挤垮。
- 可使用fast_accel功能强制对具有已知属性的大象流进行SecureXL加速。
- 通过fw sam_policy add quota配置网络配额以及QoS模块，也可以是大象流的有效修复策略。
- fw sam_policy add quota命令的基于SecureXL的速率限制功能非常广泛，应始终使用它而代替IPS签名“网络配额”。
- SecureXL黑名单功能是丢弃来自攻击源IP地址的所有流量的最有效方式。
- 当达到特定阈值时，激进老化、SYN Defender、丢弃优化以及SecureXL“惩罚框”将被激活，可用于帮助缓解DoS攻击的影响。
- 可以启用管理数据平面分离，以确保即使在毁灭性的DoS攻击期间也能可靠地管理防火墙。

# 第13章

# 间歇性性能问题与设置主动告警

> 人类有一句格言：“过去即序幕。”米巴里人也有一句格言：“过去有时也预示着未来。”

《巴比伦5号》，剧集“Z'ha'dum”

## 引言

啊……那令人胆寒的“间歇性网络性能问题”，让各地防火墙和网络管理员闻风丧胆。用户抱怨网络在看似随机的时段变慢，你似乎找不到变慢的规律，也找不到与网络和/或防火墙负载增加的任何关联。在其他情况下，过去曾有过性能变慢的报告，但似乎“自行”恢复了。如果你在信息技术领域工作过相当长一段时间，你会痛苦地意识到：当问题出现后又无缘无故消失时，它们必然会在最极不方便、最令人恼火的时刻卷土重来。在前一章中，我们探讨了大象流和DoS攻击有时如何导致这些看似随机的性能问题。但在许多情况下，问题比嘈杂的大象流或DoS攻击要微妙得多，也难以检测得多。

无论问题是过去的一次性事件，还是看似随机的重复性问题，防火墙当然会被归咎，可怜的防火墙管理员将被要求证明自己清白。典型的网络管理系统（NMS）使用诸如简单网络管理协议（SNMP）之类的协议轮询网络设备并接收来自它们的事件陷阱，在追踪此类问题及其原因方面可能非常有价值。但要当心：有些NMS对DMZ系统的SNMP和ICMP轮询可能过于激进，反而会在防火墙上造成性能问题！如有需要，请查看第12章中描述的速率限制功能，以帮助防止NMS过度给防火墙施压。

在本章中，我们将探讨在尝试诊断过去和/或间歇性性能问题时可用的资源，而且要“现场抓获”问题非常困难（或不可行）。虽然我们倾向于遵循本书章节推进所倡导的理念，从OSI协议栈底部开始逐步向上排查，但在快速找到问题根源方面，有某些检查项目具有很高的“性价比”。在这些情况下，我们将采用一些捷径来节省故障排除时间。

虽然本章介绍的工具和技术在诊断间歇性（或永久）损坏且完全无法工作的问题时当然有用，但我们的重点将放在一切仍在运行但速度远比平时慢的情况上。根源最有可能位于防火墙本身之外；然而，我们的主要精力将放在证明防火墙与性能问题无关，或进一步将其牵扯其中。

## 什么时候发生了变化？

性能问题是在防火墙或周围网络发生变更后立即开始的（还是开始随机发生的）？首先，要确保清楚问题开始的时间以及它倾向于发生的频率（如果适用）。它似乎影响了组织中的所有人，还是仅影响某些部分？它倾向于在白天每个人都在办公桌前时发生，还是在夜间通常只有备份等自动化进程在运行时发生？请务必对这些问题给出明确答案：在哪里？何时？谁？如何？这样做将帮助我们找到我们所寻求的“为什么”的答案。然后当然还有个大问题：问题似乎是否影响根本不经过防火墙的流量？如果对最后一个问题的回答是肯定的，那么问题几乎可以肯定与防火墙没有直接关系。

如果你能清楚地确定性能问题最初何时开始（以及如果适用，何时再次发生），你的初步步骤是查看防火墙上是否有某些变更可能导致这种行为开始出现。检查防火墙上所做配置变更的两个主要区域是：Gaia操作系统和Check Point策略/对象配置。

对于Gaia操作系统，请查看防火墙上/var/log/messages*中的syslog文件。通过clish或Gaia Web界面对Gaia操作系统配置所做的所有更改都会记录在那里。如果存在防火墙集群，请确保查看问题发生时处于活动状态的防火墙的syslog。根据其中的时间戳，查看问题开始前的日志条目。以下是一个为简洁而编辑过的示例：

```
Nov 19 09:57:49 2017 fw xpand[5899]: log info: objectName: Static Routes,administrator: admin, operation: Set Object, facility: Cli1 message: Gateway 192.168.66.0/24 is set to 1.2.3.4
Nov 19 09:58:01 2017 fw xpand[5899]: log info: objectName: DNS,administrator: admin, operation: Set Object, facility: Cli1 message: Tertiary DNS server is set to 8.8.8.8.
Nov 19 09:59:00 2017 fw xpand[5899]: log info: objectName: Static Routes,administrator: admin, operation: Delete Object, facility: Web-UI, message: Deleted gateway 1.2.3.4 for 192.168.66.0/24
Nov 19 09:59:00 2017 fw xpand[5899]: Configuration changed from local host by user admin
Nov 19 09:59:04 2017 fw clish[12216]: cmd by admin: Processing: expert (cmd md5: b9b83bad6db2d4f7c40109304cf580e1)
```

图13-173：在Syslog中查找Gaia配置更改

在上面的截图中，我们可以看到所有Gaia操作系统更改都已记录，facility字段指定是使用clish还是Gaia Web界面进行了更改。要极其警惕管理员进入专家模式shell（如最后一行所示），因为在专家模式下对系统所做的任何更改都不会在此处记录。但是，专家模式下所做的大多数更改在防火墙启动时会被覆盖，因此如果在问题开始时看到另一位管理员（或你自己）有可疑的专家模式使用，尝试重启防火墙是值得的。这当然假设自专家模式会话被记录以来防火墙未被重启，并且问题仍在发生。

要查看问题开始时Check Point配置是否有任何更改，审计日志可能非常有帮助。以下截图显示如何访问审计日志：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_456_0.png)

图13-174：配置审计日志





| 时间 | | | 管理员 | 操作 | 对象类型 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 昨天, 6:14:30 AM | | | admin | 删除规则 | 访问控制规则 |
| 昨天, 6:12:30 AM | | | admin | 创建层 | 访问控制规则库 |
| 昨天, 6:12:30 AM | | | admin | 创建层 | 访问控制规则库 |
| 昨天, 6:12:30 AM | | | admin | 创建层 | 访问控制规则库 |
| 16 Nov 17, 7:05:09 PM | | | kelly | 设置对象 | |
| 16 Nov 17, 7:05:09 PM | | | lauren | 安装策略 | AMW |
| 16 Nov 17, 7:05:09 PM | | | kelly | 设置对象 | |
| 16 Nov 17, 7:05:08 PM | | | justin | 创建对象 | GatewayStaticProfilesCon |
| 16 Nov 17, 7:05:08 PM | | | justin | 创建对象 | GatewayStaticProfilesCon |
| 16 Nov 17, 7:05:08 PM | | | justin | 创建对象 | GatewayStaticProfilesCon |
| 16 Nov 17, 7:05:08 PM | | | brandon | 安装策略 | AMW |

### 图 13-175: 审计日志条目示例

请特别注意策略上次重新安装到出现问题的防火墙的时间，以及其之前发布的更改，因为策略安装操作可能安装了多个不同的发布会话及其关联更改！有关如何追查在 SmartConsole 中做出不明智更改的责任人以及他们究竟做了什么（你很可能会“抓到”自己——哎呀！）的更多信息，请参见本人撰写的以下 CheckMates 文章：R80+ 变更控制：可视化指南。

## Syslog – 一个常见的有效捷径

如上一节所示，防火墙上的 syslog 日志文件在尝试快速确定 Gaia OS 配置是否进行了有问题的更改时非常有用。然而，许多其他消息也通过 syslog 记录下来，适用于 Gaia OS 和 Check Point 检测代码，这些消息可能非常有信息量。因此，我们将在此采取一点捷径，在工作早期调查 syslog 消息，这些消息可以指示防火墙上几乎任何位置的问题。

不幸的是，重定向到这些 syslog 文件的消息太多，可能导致它们溢出，最旧的消息文件将被滚动并自动删除。这种效果可能导致你正在寻找的旧 syslog 日志文件不可用，这令人沮丧。但是，有一个解决方案可以确保这些日志始终可用于后续检查：配置防火墙通过 Check Point 日志机制自动将其所有 syslog 日志转发到安全管理服务器进行存储。现在，即使在防火墙上已滚动的 syslog 文件仍然可用，你甚至可以使用 R80+ SmartConsole 的“日志与监视”选项卡的强大搜索功能！强烈建议为所有防火墙设置 syslog 日志自动转发到安全管理服务器，除非你已经拥有某种外部 syslog 监控产品（例如 Splunk）；设置此功能的详细过程如下：sk102995：如何将 Security Gateway on Gaia OS 的 syslog 消息导出到日志服务器并在 SmartView Tracker 中查看。

查看 syslog 条目时，问题开始或重复发生时附近出现的任何可疑日志条目都绝对值得你花时间调查。以下是你可能会看到的最典型消息及其含义的部分列表：sk33219：关键错误消息和日志。然而，你在此处可能遇到的日志消息几乎无穷无尽，因此你几乎肯定会进行 SecureKnowledge 和 Internet 搜索，以尝试确定消息的含义以及应该采取什么措施。Check Point TAC 在此方面也非常有帮助，CheckMates (community.checkpoint.com) 和 CPUG (cpug.org) 也是如此。

## 历史统计粒度 – cpview 与 sar

sar 和 cpview 是出色的工具，可以实时运行以以非常高的粒度检查实时统计信息。在实时模式下运行这些工具时，sar 命令的最小粒度为 1 秒，而 cpview 的刷新率可设置为低至 0.1 秒。这种粒度级别对于你希望观察的几乎所有情况都应绰绰有余，无论情况多么短暂。

但是，在历史模式下使用这些工具时，可用粒度会显著降低。默认情况下，sar 仅每 10 分钟报告一次历史统计信息，并且针对 CPU 使用率等可变项目报告的数字会在该 10 分钟期间内取平均值。记录 cpview 历史数据的守护进程每 30 秒对可变统计信息进行一次采样，然后每分钟记录这两次采样的平均值。虽然 cpview 在历史模式下提供的粒度看起来可能绰绰有余，但有一些限制需要牢记。持续 20 秒的 CPU 利用率巨大尖峰，如果在 cpview 每 30 秒进行的历史采样捕获期间未实际发生，则根本不会显示出来，而从 cpview 实时模式中却可以轻松检测到。

显然，对于仅递增的累积数据值（例如跟踪发送和接收的数据包总数的网络计数器），粒度限制不那么重要。虽然 sar 会在 10 分钟间隔内对其数据点取平均值，但这里也存在诸多限制。例如，在 sar 的 10 分钟测量间隔内，如果防火墙的所有核心在 9 分钟内处于 99.9% 空闲状态，然后在 1 分钟内所有核心均 100% 利用，sar 将报告该期间的总体平均 CPU 利用率仅为 10%，这在技术上是准确的，但具有误导性。

迄今为止我们可以看出，与 sar 相比，cpview 通常提供更出色的历史粒度，因此我们将在可能的情况下优先使用 cpview。但是，有些统计信息在 cpview 中不可用，只有 sar 可以提供，我们将在这些情况下使用 sar。两种工具默认都会自动记录其历史数据，cpview 数据在防火墙上保留 30 天。Sar 保留其历史数据 28 天，但可以通过编辑 `/etc/sysconfig/sysstat` 文件来增加。

cpview 的历史数据以数据库格式存储在目录 `/var/log/CPView_history` 中，只能通过使用 cpview 实用程序本身直接从 CLI 查看。最近引入了一款名为 CPViewer 的出色工具，可以轻松浏览 cpview 历史文件和 cpinfo 文件，有关更多详细信息，请参阅此 CheckMates 文章：CPViewer - 在 5 分钟内可视化你的 cpview/cpinfo 文件。

sar 存储的历史数据只能使用 sar 命令本身进行查询，但特定日期的所有 sar 历史值的可读文本副本也存储在文件 `/var/log/sa/sarXX` 中，其中 XX 是月份中的日期数。（注意，外观非常相似的文件名 `/var/log/sa/saXX` 是 sar 命令在历史模式下执行时查询的内容，不直接可供人类阅读）。sarXX 文件非常适合使用 grep 进行搜索，或者只是查看性能问题周围的日期和时间，本质上相当于为该日期运行 `sar -A`（显示所有统计信息）。

## 运行 sar 和 cpview 历史报告

说明如何运行历史报告的最佳方法是通过示例：假设日期是 2017 年 11 月 20 日。你收到报告称，在 11 月 19 日下午 2:00 左右，当你不在现场参加一场非常有信息量的 CheckMates 用户社区活动时，网络出现了性能下降。通常情况下，你会希望首先检查问题开始前大约 30 分钟采集的历史数据，快速了解问题开始前一切运行情况，然后进入问题期间查看情况如何变化。我们示例中要运行的 cpview 命令是 `cpview -t`，然后按“t”键并输入时间戳 "Nov 19 2017 13:30:00" 以到达该时间点。





CPVIEW.Overview                                 17Dec20
[17Dec2019 8:37:19] HISTORY. Use [-],[+] to change timestamp
概览 系统信息 网络 CPU I/O 软件模块 硬件健康状态：

CPU:
CPU 数量：   N/A

| CPU | 使用 |
|:---:|:---:|
| - | - |

| | 总计 MB | 已用 MB | 空闲 MB |
|:---:|:---:|:---:|:---:|
| 物理 | N/A | N/A | N/A |
| FW 内核 | N/A | N/A | N/A |
| 交换 | N/A | N/A | N/A |

图 13-176：在历史模式下使用 cpview

(注：从 R80.30 开始，在命令行中使用 -t 选项后不再可以输入时间戳，请参阅 sk163804：CPView 历史记录在 R80.30 中无法工作)

cpview 中带圈的状态栏将显示为绿色（未显示），从而表明 cpview 处于历史模式，当前未显示实时统计信息。现在按 "+" 键开始逐分钟向前步进。这种方法的妙处在于，您可以在当前查看的任何时间点访问 cpview 中的几乎任何页面。

对于 sar 命令，我们可以从 11 月 19 日下午 1:30 开始检查核心利用率，使用以下命令：

```
[Expert@FW0:]# sar -f /var/log/sa/sa19 -s 13:30:00 -P ALL
Linux 3.10.0-693.x86_64 (fw) 12/19/19 _x86_64_ (72 CPU)
13:30:01 CPU %user %nice %system %iowait %steal %idle
13:30:01 all 0.05 0.00 0.07 0.00 0.00 99.87
13:40:01 0 0.00 0.00 0.07 0.00 0.00 99.93
13:40:01 1 0.00 0.00 0.00 0.00 0.00 100.00
13:40:01 2 0.00 0.00 0.00 0.00 0.00 100.00
13:40:01 3 0.00 0.00 0.00 0.00 0.00 100.00
13:40:01 4 0.00 0.00 0.00 0.00 0.00 100.00
13:40:01 5 0.11 0.00 0.18 0.00 0.00 99.71
13:40:01 6 0.07 0.00 0.08 0.00 0.00 99.84
13:40:01 7 0.08 0.00 0.26 0.00 0.00 99.66
13:40:01 8 0.08 0.00 0.12 0.00 0.00 99.79
13:40:01 9 0.12 0.00 0.16 0.03 0.00 99.70
13:40:01 10 0.06 0.00 0.07 0.00 0.00 99.87
13:40:01 11 0.09 0.00 0.12 0.00 0.00 99.79
13:40:01 12 0.10 0.00 0.08 0.00 0.00 99.81
13:40:01 13 0.06 0.00 0.07 0.00 0.00 99.87
13:40:01 14 0.07 0.00 0.09 0.00 0.00 99.85
13:40:01 15 0.07 0.00 0.08 0.00 0.00 99.86
```

图 13-177：在历史模式下使用 sar

我们可以看到问题期间之前和期间的总体及各个核心利用率。本章稍后我们将使用这两种工具来帮助确定性能下降的原因。有关 sar 的更多信息，请参见 sk112734：如何使用 "sar" 命令收集系统活动报告。

## 绘制 sar 数据图 – ksar 和 sadf

虽然 sar 命令报告的历史数据可能很有用，但除非您清楚自己在寻找什么，否则它肯定会让人不知所措。一图胜千言，所以如果您发现自己花了数小时数小时地翻阅 sar 数据试图找到性能问题，请考虑使用 ksar 工具。ksar 可以用于像这样浏览和绘制 sar 数据：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_463_0.png)

图 13-178：使用 ksar 绘制 sar 数据图

虽然 Gaia 操作系统未包含 **ksar**，但可以从 https://sourceforge.net/projects/ksar 免费下载。

如果您的组织已经在使用第三方网络监控和绘图实用程序，可以使用内置于 Gaia 中的 Linux **sadf** 工具导出 sar 数据。

**sadf** 可以获取 **sar** 数据并将其输出为 XML 格式（**-x** 选项）或关系数据库格式（**-d** 选项），从而允许将 **sar** 数据轻松导入第三方实用程序以进行进一步分析和绘图。

## SmartView 历史报告图表

为完整起见，介绍了 SmartView Monitor GUI 为鲜为人知的功能，可提供历史网络和 CPU 活动报告。虽然这些报告的可用粒度在 24 小时后会大幅下降，但它们可用于在较长时间内建立可视趋势，例如防火墙 CPU 利用率和网络活动。要使这些 SmartView Monitor 报告可用，必须满足一些先决条件：

- 安全管理服务器上必须存在监控模块 (CPSB-MNTR) 许可证。
- 必须在要运行报告的防火墙对象上设置“监控”复选框（并且策略必须随后已安装到防火墙），以便它可以开始收集所需的统计信息。
- 在防火墙对象的“监控软件模块”屏幕上，确保选择所有复选框以最大限度地增加可用的历史数据量。（注意，除非在防火墙对象上设置了“监控”复选框，否则根本不会显示此屏幕）

如图所示，在 SmartView Monitor 中右键单击“自定义”以开始：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_465_0.png)

图 13-179：SmartView Monitor 历史报告

这些 SmartView Monitor 流量/计数器报告的许多元素（受前面提到的先决条件限制）也可以从 R80+ SmartConsole 访问：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_466_0.png)

## 图 13-180：SmartConsole 历史报告

对于 R80+ 管理，假设安全管理服务器上已授权并启用了 SmartEvent，SmartConsole 中还提供了一个额外的历史网络活动报告：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_467_0.png)

图 13-181：SmartView 历史网络活动报告

## Gaia 系统和网络检查

我们用于检查 Gaia 系统/网络统计信息的两种主要工具是 **cpview** 和 **sar**。这些工具呈现的历史统计信息彼此不同，并且收集方式也非常不同，如前面所述。

在调查的这一阶段，我们将重点关注防火墙的历史 CPU、内存和网络利用率，以查找性能问题。性能问题发生时间附近的任何这些统计信息中的激增绝对都应该进一步调查。下表总结了可以传递给 **sar** 的有用选项、**cpview** 中的等效屏幕（如果适用）以及首选工具：

## 表 11：用于查看历史数据的 sar 与 cpview 对比

| sar 选项 | cpview 屏幕 | 首选工具和注释 |
| :--- | :--- | :--- |
| -n DEV | 网络...接口...流量 | cpview - 两种工具都显示类似的网络流量统计信息，但 cpview 具有更好的时间粒度 |
| -n EDEV | 网络...接口...流量..."错误和丢弃" | sar - 显示每 10 分钟间隔递增的网络错误计数器，cpview 仅显示运行中的错误总数 |
| -P ALL -u | CPU | cpview - 两种工具都显示类似的 CPU 利用率数据，但 cpview 具有更好的时间粒度 |
| -r | 概览..."内存" | sar - 显示更详细的内存统计信息，包括分配给缓冲/缓存的内存 |
| N/A | 概览..."网络" | cpview - 检查新 "连接/秒"、"并发连接" 和 "数据包/秒" 是否有突然增加 |
| -d | I/O..."概览" | cpview - 磁盘 I/O 激增的时间粒度更好 |
| -A | N/A | 一次性转储所有可能的数据/屏幕 |

## Check Point 防火墙软件检查

如果在上一节检查了历史 Gaia 系统和网络统计信息后，仍未确定性能不佳的原因，那么是时候检查 Check Point 防火墙软件方面的问题了。通常，性能问题不会由防火墙日志中的显式丢弃/阻止/拒绝日志条目指示，但是，请尝试在性能问题发生时间附近的“日志和监控”SmartConsole 选项卡（R80+）中调用这些日志过滤器，看看是否有任何有趣的内容出现：

- type:Control
- type:"系统警报"
- "激进老化"（显示是否因负载高而调用了激进老化）
- "配额"（用于检查是否超过了网络带宽/连接配额）

以下屏幕截图显示了 type:Control 过滤器的实际效果：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_469_0.png)

## 图 13-182：使用“type:Control”日志过滤器

如前一节所述，还请务必在问题发生时间附近的历史模式下访问 cpview 屏幕“概览...网络”，以确保并发连接或新连接没有突然激增。





如果防火墙上正在使用 ClusterXL，在问题发生时是否发生过故障切换（或一系列故障切换）？虽然不一定是性能问题的根本原因，但应调查该时间点的无法解释的故障切换，即使最终确定它们只是真实问题的症状。第 6 章中提到的未记录的 clish 命令 `show routed cluster-state detailed` 可以提供最近故障切换的便捷时间线，之前提到的 type:Control 日志过滤器可以提供更多关于故障切换原因的信息。在 R80.10+ 防火墙上，`cphaprob state` 命令还会报告上次故障切换的时间和日期；`cpview` 的“高级...ClusterXL”屏幕也可以提供此信息。

第 4 章中介绍的 `cpwd_admin list` 命令也应运行，以确定在问题发生时是否有任何关键防火墙进程崩溃并重新启动。对于某些进程，有可用的日志文件，如果这些进程之一在异常终止前记录了任何错误，这些日志文件可能会很有帮助：

- `fwd: $FWDIR/log/fwd.elg`
- `vpnd: $FWDIR/log/vpnd.elg`
- `cpd: $CPDIR/log/cpd.elg`

防火墙的 `$CPDIR/log` 和 `$FWDIR/log` 目录中还有其他 `*.elg` 日志文件也可能很有用。

## 设置防火墙阈值和主动警报

到目前为止，本章我们一直关注查看“事后”的历史数据，试图确定为什么防火墙性能在某个时期下降。但最初是什么提醒您注意到问题的？希望是某种网络监控系统（NMS）主动通知了您网络中发生的延迟或丢包，因此您启动了调查。但说实话，往往是用户投诉。“互联网很慢”。“合作伙伴 VPN 停止工作了”。等等，等等，等等。

由于并非所有组织都能承担得起良好 NMS 的费用，更重要的是保持其正确配置和更新所需的时间，让我们来看看在现有 Check Point 部署中可用的哪些主动通知类型。立即。只需几分钟的工作即可配置。这会让您看起来像是一位无所不知的专家，在利益相关者甚至发现问题并提出投诉之前，就已经在努力解决（或已经解决）问题。听起来不错？

## 首先要做的事：警报类型及其发送位置

我们即将配置的警报实际发送的位置与警报本身是分别配置的，如稍后所示。但首先，有哪些可用的警报类型？

- **弹出式警报：** 相当无用，因为您必须正在运行 SmartView Monitor GUI（并启用了系统警报守护进程），仅仅为了在警报触发时在屏幕上收到一个烦人的弹出窗口。
- **邮件警报：** 当警报触发时，立即向单个电子邮件地址（通常是扩展到整个网络/防火墙团队的电子邮件别名）发送一封即时电子邮件，详细说明发生了什么。请记住，所有警报都从 SMS 发送，一旦收到与警报匹配的防火墙日志，因此您的电子邮件服务器必须配置为允许中继来自 SMS 的电子邮件。
- **SNMP 陷阱警报：** 向网络中现有的陷阱接收器发送 SNMP 陷阱，该接收器希望已导入适当的 MIB 以理解陷阱中指定的 OID。请参阅 sk90470: Check Point SNMP MIB 文件。
- **用户定义的警报 1、2、3：** 从 SMS 的操作系统执行用户定义的脚本；Gaia OS 支持的任何脚本语言均可用，包括 bash shell 或内置的 Linux 二进制文件。我绝不会建议使用此功能针对攻击 IP 地址进行实时反击。

这些警报的电子邮件设置参数在 SmartConsole 的“全局属性...日志和警报...警报”下配置。有关正确设置电子邮件警报的更多信息，请参见：sk25941: 使用 'internal_sendmail' 命令配置“邮件警报”。对于 SNMP 陷阱，只需将单词 "localhost" 替换为指定陷阱接收器的 IP 地址。请记住，您可以配置的所有警报始终是标准“日志”操作的超集。因此，当警报触发时，始终会创建一个可供日后查看的相应日志条目，即使警报本身丢失或从未被任何人实际查看。

## SmartView Monitor 警报

如果您怀疑防火墙的整体 CPU 使用率在间歇性性能缓慢期间飙升（或者您在 SmartView Monitor 的防火墙历史记录报告中看到可疑的 CPU 利用率峰值），则必须抓住防火墙“当场作案”，以便运行 top 或 cpview 等工具来确定事件期间究竟发生了什么。在 SmartView Monitor GUI 中，右键单击防火墙对象并选择“配置阈值”，您可以启用当整体 CPU 使用率超过设定阈值（默认值为 90%）时自动发送 SNMP 陷阱或电子邮件：

| 已启用 | 阈值 | 操作符 | 值 | 操作 |
|---|---|---|---|---|
| [ ] CPU 使用率 | 超过 | 90% | 警报 | |
| [ ] 可用磁盘空间 | 少于 | 15% | 警报 | |
| [x] 状态连接 | 不是 | 已连接 | 警报 | |
| [x] 防火墙策略 | 等于 | 未安装 | 警报 | |
| [x] 防火墙策略安装时间 | 已更改 | | 警报 | |
| [x] 防火墙策略名称 | 已更改 | | 警报 | |
| [x] 同步状态 | 等于 | 未同步 | 警报 | |
| [x] QoS 策略 | 等于 | 未安装 | 警报 | |
| [x] QoS 策略安装时间 | 已更改 | | 警报 | |
| [x] QoS 策略名称 | 已更改 | | 警报 | |

## 图 13-183：SmartView Monitor 阈值设置

这些警报可以针对所有防火墙或单个防火墙进行全局配置。此设置可以在性能相关事件期间为您提供所需的“预警”，以便快速登录防火墙并开始故障排除。

虽然与性能没有直接关系，但我强烈建议配置“防火墙策略安装时间...已更改”阈值并使用电子邮件警报。每当重新安装防火墙策略时，此功能都会发送电子邮件警报。示例：一位同事对安全策略进行了一些重大更改，将策略安装到防火墙，然后（真正的墨菲定律风格）去吃午饭并忘记带手机。10 分钟后，您接到帮助台的电话，反映现在正在发生各种问题，因为当然任何网络问题总是防火墙的错。在那个电话之前收到一封电子邮件，让您知道防火墙策略中的某些内容刚刚被更改并安装，那不是很好吗？

## 主动老化激活警报

主动老化在上一章中已介绍，当防火墙接近其内存和连接表限制时激活。如前所述，这可以是一个很好的“煤矿中的金丝雀”警报，让您知道不好的事情可能即将发生。如果您的环境中启用了此功能，我强烈建议为其设置警报，如下所示：

- 访问控制
  - 策略
  - 网络
  - apkiss
  - NAT
- 威胁防护
  - 策略
  - 异常
- 共享策略
  - 地理策略
  - 策略
  - 网关
  - 异常
  - 检查设置

## 检查设置

## 主动老化

主操作
- 默认操作：丢弃
- 使用操作覆盖：丢弃

日志记录设置
- 跟踪：邮件

## 图 13-184：设置主动老化警报

## VPN 故障通知

站点到站点 VPN 隧道在当今世界越来越关键。当它们中断时，用户开始疯狂拨打快速拨号按钮，试图联系帮助台或


防火墙管理员。如第9章所述，强烈建议在Check Point防火墙之间使用永久隧道功能，因为它会尝试随时保持VPN隧道处于活动状态，并每10秒发送一次保活消息，以确保隧道仍在正常工作。即使与非Check Point VPN对端，也可以在对端存活检测（DPD）模式下配置永久隧道。但永久隧道的最佳功能之一已在此截图中圈出：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_476_0.png)

图13-185：VPN隧道故障的通知警报选项

如果VPN隧道失败，且因某种原因在30-40秒内无法立即恢复，则“隧道故障跟踪”警报将触发并发送通知。请想一想：在隧道断开且无法恢复后的30-40秒内，即使当时没有用户实际使用该已失效的隧道，您也会收到通知！因此，很有可能在其他人注意到VPN出现问题之前，您已经在着手修复它！

如果您无法或不想使用永久隧道功能，在全局属性下还有一个其他选项：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_477_0.png)

图13-186：VPN隧道故障的全局属性警报选项

“VPN配置和密钥交换错误”警报不应触发，除非VPN隧道已断开且无法重新启动。请注意，这是一个全局设置，适用于所有VPN社区，而永久隧道警报可以针对单个VPN社区进行控制。因此，如果您有大量VPN隧道，使用如图所示的此全局属性设置可能会导致发送过多警报。

## 集群故障转移警报

在某些情况下，每当集群发生故障转移时设置实时通知发送，可以提醒您立即开始故障排除。这可以在集群对象本身上轻松设置：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_478_0.png)

图13-187：ClusterXL状态跟踪警报

虽然ClusterXL故障转移不一定是世界末端（假设您的集群设置正确且稳定，这在第5章中已介绍），但故障转移事件意味着发生了某些事情。可能是防火墙故障、网络故障、部分电源故障或其他原因。无论原因是什么，故障转移都是一个您通常希望及时调查的事件，至少要确保您不是只有一个工作集群成员就在无保护状态下运行。

## 防火墙磁盘空间不足警报

可以在防火墙对象的“日志...本地存储”下设置警报，当可用磁盘空间低于某个阈值时发送任何类型的警报。通常，如果防火墙磁盘空间开始不足，这表明流量日志未被正确发送到为防火墙配置的日志服务器（通常是安全管理服务器），而流量日志反而被写入防火墙的本地硬盘。

![](img/5214c9d373b0b50ce0e82c177e1d30e2_479_0.png)

图13-188：设置防火墙磁盘空间不足警报

## ISP冗余 – ISP故障警报

如果使用ISP冗余功能，当发生ISP故障时可以发送警报：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_480_0.png)

图13-189：ISP冗余ISP故障转移警报

## 基于Gaia的SNMP陷阱

Gaia Web界面有一些其他有用的警报，当防火墙上发生某些问题情况时可以发送，但仅作为SNMP陷阱：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_481_0.png)

图13-190：基于Gaia的SNMP陷阱警报

## DiagnosticsView – 仅使用cpinfo文件进行故障排除

我们最后的历史故障排除情况相当不寻常，除非您为Check Point TAC工作。但即使这种情况在大多数客户环境中不常见，它也突出了一个相对较新且非常强大的工具，称为DiagnosticsView，可在此处查看：sk125092：如何在DiagnosticsView中查看和分析CPInfo输出文件。Danny Jung关于此工具的一篇出色的Check Mates文章（带有截图）可在此处查看：DiagnosticsView – CPInfo Viewer。

当系统（无论是防火墙还是SMS/MDS）出现问题时，Check Point TAC会请求一个“cpinfo”文件，该文件包含问题系统的配置和各种系统计数器的转储。Check Point TAC收到文件后，会对其进行分析以尝试找到问题。但该分析是如何进行的？

曾有一个名为“InfoView”的旧工具（sk52780：在InfoView中查看和分析CPInfo输出文件），它提供了文本式cpinfo文件中所有数据的可浏览GUI界面表示。InfoView已被一个名为DiagnosticsView的新工具取代，Check Point TAC在内部使用该工具来更轻松地浏览cpinfo文件，Check Point已慷慨地将DiagnosticsView提供给普通Check Point用户社区。

然而，新的DiagnosticsView工具不仅可以通过允许轻松浏览cpinfo的文本元素来执行旧InfoView工具的功能，还可以允许浏览cpview历史文件、配置数据库，甚至对系统性能数据进行图表/绘图！因此，如果由于物理访问困难或其他业务问题，对活动防火墙的性能故障排除时间受限，请尝试获取cpinfo文件，并使用DiagnosticsView完全离线进行一些故障排除。一旦您尝试了这个工具，我想您会对无需直接访问防火墙即可执行的大量故障排除工作感到非常满意！！

## 间歇性性能问题及设置主动警报：要点

- 作为第一步，请确保在问题开始时左右，Gaia或Check Point防火墙配置没有被更改。
- 检查防火墙上的syslog条目在各种故障排除情况下可以是一个有效的捷径。
- 使用cpview和sar的历史模式是诊断过去或间歇性防火墙性能问题的两种主要工具。
- SmartView Monitor GUI和SmartConsole的SmartEvent组件可用于绘制一些网络和系统利用率数据。
- cpview和sar工具各有利弊，具体取决于呈现的数据量和可用的时间粒度级别。
- 可以在Check Point日志中使用类似type:Control的日志过滤器，以搜索有关间歇性问题的更多详细信息，例如ClusterXL故障转移的原因。
- 可以配置主动电子邮件和SNMP警报，以便在防火墙上发生重大事件时立即通知您。
- 可以配置发出警报的事件包括激进老化激活、VPN隧道故障和ClusterXL故障转移。
- DiagnosticsView工具可用于仅根据cpinfo文件分析防火墙性能。

# 第14章

# 最后的思考——无尽之星

> 我像你一样四处走动，调查无尽之星，在夜晚我的网中我醒来。唯一捕获的：一条鱼……被困在风中。这让你想起什么吗？“四处走动调查无尽之星？”这不就是你所做的吗？你不是拿着你的网把它抛到量子物理和系统理论的这些遥远地方吗？难道你发现你唯一捕获的东西就是你自己吗？就像一条被困在风中的鱼……
>
> - 托马斯·哈里曼（引用巴勃罗·聂鲁达的诗《谜》），《心灵漫步》

在撰写本书时，我深有所感：网络安全和性能优化是同一枚硬币的两面。就在您以为已经见识过所有可能的漏洞利用、攻击向量或颠覆系统和/或网络安全控制的巧妙方法时，新的事物就会突然出现。在某些情况下，它是一个彻底的游戏规则改变者，会让您痛苦地质疑您知识和经验的基本原则。

经过许多小时和不眠之夜，您以为终于在网络中隔离了性能瓶颈，对防火墙进行了您认为是精妙的调整，性能提升了！但仅提升了一点点，远未达到您的预期。回到绘图板，开始寻找下一个瓶颈。回到绘图板，开始分析最新的漏洞利用或最新的攻击向量。回到四处走动，调查“无尽之星”。




希望你现在应该能看到防火墙带来的预期性能，或者至少理解为什么无法实现。但如果你仍然得不到想要的性能怎么办？你已经能够实现所有核心 50% 空闲以及所有防火墙网络接口小于 0.1% RX-DRP 的目标。但也许你仍然似乎得不到防火墙及周围网络带来的预期性能！

在第 1 章中，我们讨论了性能调优的“艺术与科学”。在执行本书中的调优建议之前，防火墙很可能是你网络中的瓶颈。希望现在不是了。

在我的许多“防火墙性能调优”咨询项目中，我被迫在优化整体性能时远远超出防火墙本身。为什么？因为现在防火墙已经优化，主要瓶颈已转移到环境中的其他地方！这是网络安全和性能调优的“无尽之星”：它永远不会真正结束。还记得在第 1 章中，你花了大量时间发现通往防火墙及其之后的网络路径吗？当你在铜缆与光纤的乱麻中追踪电缆时，可能某个时刻在咒骂我的名字，并且可能发现了各种内联设备，如 IPS、Web 过滤器和 DDoS 防护设备，以及网络的核心组件，如交换机和路由器。

好了，这里就是所有工作得到回报的地方：即使你现在获得了预期的网络性能（尤其是如果没有），你也需要回去重新检查在第 1 章“网络设备健康检查”部分中发现的所有网络设备的健康状况。有过载的网络吗？缓冲区丢失？CPU 占用满载？大约有三分之一的时间，在为客户完成防火墙性能优化后，我会发现客户网络中的另一台设备现在正在承受新的更高负载而不堪重负。

常见的嫌疑人是谁？那台带有 90 年代末固件的旧 Cisco DMZ 交换机，导致延迟出现随机尖峰。一台内联负载均衡设备，现在无法跟上网络缓冲要求并正在丢弃数据包。一台 IPS 设备，其 CPU 在防火墙优化前已接近饱和，但现在稳稳地满载运行在 100%。一些无法识别、颜色鲜艳、带有漂亮深蓝色 LED 的设备，其网卡突然开始在随机间隔内挂起并自行重置。所有这些都是由确保通过防火墙进行干净、高效的流量处理所导致的!!

诚然这是个糟糕的陈词滥调，但它碰巧是真的：唯一不变的就是变化。我建议你永远不要对自己的知识水平感到满足，并自以为在自己的专业领域见识过每一种可能的情况或环境。宇宙会默默记下你的过度自信与傲慢，并在你看似最准备不足应对时，乐于施以冷酷的报复。我们都只是困在变化之风中的鱼；保持对知识的渴望吧，我的朋友们...

# 附录 A - 其他资源与索引 CLI 快速参考

以下是本书性能相关 CLI 命令的快速参考格式摘要。这绝非旨在取代 Check Point 与防火墙性能相关的优秀参考文档和 SK 文章合集，其中最突出的是：

- R80.30 命令行界面 (CLI) 参考指南。
- R80.30 性能调优管理指南
- sk98348: 安全网关性能最佳实践
- sk33781: 安全网关 NGX R65 / R7x 性能分析
- sk98737: ATRG: CoreXL
- sk153832: ATRG: 适用于 R80.20 及更高版本的 SecureXL
- sk93000: SMT (超线程) 功能指南
- sk153373: Check Point R80.30 与 Gaia 3.10 的多队列管理
- sk153152: R80.30 (R80_30_jumbo_hf) 的 Jumbo 热修复累积包。
- Check Point 高级技术参考指南
- CheckMates 文章: R80.x 架构与性能调优 - Heiko Ankenbrand 的链接集合

如果阅读本书的电子 PDF 版本，以下索引中列出的页码可点击，并将立即带你前往该页面。

除非另有说明，本附录中的所有防火墙命令均在 Gaia 3.10 OS 的专家模式下执行。

## 按字母顺序排列的网络/系统命令 – Gaia OS & 防火墙

- **arp -an | wc -l**
  显示当前 IP 到 MAC 地址映射的数量
  Pages: 108, 109

- **cat /etc/resolv.conf**
  显示当前配置的 DNS 服务器
  Page: 409

- **cat $FWDIR/conf/fwaffinity.conf | grep -v "^#"**
  检查手动接口亲和性
  Page: 175

- **cat /proc/net/softnet_stat | cut -c1-27**
  显示 SoftIRQ 处理统计信息
  Page: 189

- **ccc**
  Common Check Point 命令实用程序
  Page: 38

- **ccp_analyzer**
  查看 ClusterXL CCP 流量的数据包捕获和统计信息
  Page: 171

- **cipher_util**
  手动为 HTTPS 检查配置启用和首选的加密套件
  Page: 417

- **clusterXL_admin down**
  将 ClusterXL 成员设置为下线以引起故障转移
  Pages: 151, 152, 153, 165

- **clusterXL_admin down -p**
  将 ClusterXL 成员设置为下线以引起故障转移（持久 – 重启后保留）
  Page: 153

- **clusterXL_admin up**
  将 ClusterXL 成员设置为上线
  Page: 151

- **clusterXL_admin up -p**
  将 ClusterXL 成员设置为上线（持久 – 清除之前的 down -p）
  Page: 153

- **connstat**
  连接表分析工具
  Pages: 429, 430

- **cpconfig**
  常规 Check Point 配置工具
  Pages: 178, 178, 198, 203, 204, 207, 207, 215, 244

- **cpd_sched_config print**
  显示由 cpd 执行的计划作业
  Page: 223

- **cphaconf cluster_id get**
  获取 Magic MAC/全局集群 ID
  Page: 156

- **cphaprob ccp_encrypt**
  检查/设置集群控制协议 (CCP) 的加密
  Pages: 169, 171

- **cphaprob mmagic**
  Magic MAC/全局集群 ID 设置
  Page: 157

- **cphaconf set_ccp broadcast**
  将 ClusterXL CCP 模式更改为广播
  Page: 159

- **cphaconf set_ccp unicast**
  将 ClusterXL CCP 模式更改为单播
  Page: 158

- **cphaprob show_bond**
  显示 ClusterXL 中绑定接口的状态
  Page: 155

- **cphaprob state**
  查看 ClusterXL 集群状态
  Pages: 146, 153, 156, 158, 159, 470

- **cphaprob syncstat**
  查看详细的 ClusterXL 状态同步计数器
  Page: 160

- **cphaprob -a if**
  查看 ClusterXL 接口
  Pages: 155, 157, 158

- **cphaprob -reset syncstat**
  重置 ClusterXL 状态同步计数器
  Page: 162

- **cplic print**
  检查当前防火墙附加的许可证
  Page: 213

- **CPMonitor**
  fw monitor 捕获的流量分析工具
  Pages: 429, 430

- **cppcap**
  Check Point 专用版本的 tcpdump
  Page: 42

- **cpsizeme**
  测量当前防火墙的大小调整要求
  Pages: 41, 199, 200

- **cpstat blades**
  查看命中次数最高的前 10 条规则
  Page: 295

- **cpstat -f default vpn**
  显示防火墙是否配置了任何站点到站点 IPSec VPN
  Page: 330

- **cpstat -f power_supply os**
  检查防火墙电源状态
  Page: 82

- **cpstat -f sensors os**
  检查防火墙电压/温度传感器
  Page: 81

- **cpview**
  查看实时防火墙性能统计信息
  Pages: 41, 52, 82, 119, 121, 133, 141, 157, 162, 350, 351, 410, 424, 426, 427, 428, 431, 459, 459, 467, 469, 470, 472, 482

- **cpview -t**
  查看历史防火墙性能统计信息
  Pages: 53, 424, 459, 460, 461, 469, 482

- **cpwd_admin list**
  查看 cpwd 监控的防火墙进程的启动时间
  Pages: 118, 470

- **df -h**
  检查可用磁盘空间
  Page: 124

- **DiagnosticsView**
  查看并绘制 cplnfo 文件中的数据
  Pages: 481, 482

- **dmesg | grep -i "table overflow"**
  搜索 ARP 邻居溢出消息
  Page: 107

- **dmesg | grep AES**
  验证 AES-NI 支持
  Page: 332





- **enabled_blades**
  检查当前启用的 Check Point 功能
  页码: 115, 330, 351, 375, 396

- **ethtool -a (interface)**
  检查暂停/流量控制接口状态
  页: 73

- **ethtool -S (interface)**
  查看接口的扩展流量和错误统计信息
  页码: 73, 75, 77, 180, 207

- **file $PPKDIR/boot/modules/sim_aff.conf**
  检查通过 sim affinity 命令设置的手动接口亲和性是否存在
  页码: 175, 222

- **find /var/log -mount -type f -size +1000000 -ls**
  查找大文件
  页: 124

- **fgate ctl etmreg off**
  禁用 QoS 策略强制执行“实时”用于测试目的
  页: 440

- **fgate ctl etmreg on**
  启用 QoS 策略强制执行“实时”
  页: 440

- **fgate stat**
  检查 QoS 模块策略强制执行状态
  页: 440

- **free -m**
  检查防火墙空闲内存
  页码: 48, 123, 124, 302

- **fwaccel dbg**
  SecureXL 调试，用于确定路径选择原因
  页码: 254, 255

- **fwaccel conns**
  查看 SecureXL 连接加速表
  页码: 234, 234, 253, 254

- **fwaccel dos stats get**
  显示 SecureXL 惩罚框和其他 DoS 缓解工具的统计信息
  页码: 437, 448

- **fwaccel dos config set**
  设置 SecureXL 惩罚框和其他 DoS 缓解工具的选项
  页码: 438, 439, 444, 448, 449

- **fwaccel off**
  为新连接禁用 SecureXL
  页码: 220, 221, 244, 344

- **fwaccel on**
  为新连接启用 SecureXL
  页: 220

- **fwaccel stat**
  检查 SecureXL 状态和模板
  页码: 175, 177, 221, 286, 289, 290, 291, 297, 298

- **fwaccel stats**
  查看扩展 SecureXL 加速统计信息
  页码: 249, 342

- **fwaccel stats -s**
  SecureXL 加速统计信息摘要
  页码: 225, 226, 228, 236, 236, 243, 249, 288, 368, 396

- **fwaccel synatk**
  基于 SecureXL 的 SYN 洪水攻击防护
  页: 443

- **fw amw fetch local**
  在使用 fw amw unload 禁用后重新安装威胁防护策略
  页: 351

- **fw amw unload**
  禁用除 IPS 外的所有威胁防护模块
  页: 351

- **fw ctl affinity**
  显示当前内核、进程和接口亲和性
  页码: 175, 177, 178, 193, 242, 425

- **fw ctl arp**
  显示活动防火墙 Proxy ARP 地址
  页: 305

- **fw ctl conntab**
  查看带空闲计时器的防火墙连接状态表
  页码: 131, 132, 321

- **fw ctl fast_accel add**
  将与提供属性匹配的流量添加到 SXL 路径
  页: 433

- **fw ctl fast_accel delete**
  删除 fast_accel 的流量匹配属性
  页: 434

- **fw ctl fast_accel enable**
  启用 SecureXL 对匹配流量的强制加速
  页: 433

- **fw ctl fast_accel reset_stats**
  重置 fast_accel 表项的命中计数器
  页: 434

- **fw ctl fast_accel show_state**
  显示 fast_accel 功能是否已启用
  页: 222

- **fw ctl fast_accel show_table**
  显示强制进入 SecureXL 加速路径 (SXL) 的流量
  页码: 222, 433, 434

- **fw ctl get int fwlic_num_of_allowed_cores**
  显示许可内核数量
  页: 213

- **fw ctl multik dynamic_dispatching get_mode**
  检查 Dynamic Dispatcher 状态
  页码: 175, 216

- **fw ctl multik print_heavy_conn**
  显示重连接 (大象流)
  页码: 424, 425

- **fw ctl multik gconn**
  显示连接到防火墙工作进程实例号的映射
  页: 428

- **fw ctl multik prioq**
  查看/更改优先级队列功能状态
  页码: 424, 431

- **fw ctl pstat**
  查看内核和内存分配统计信息
  页码: 126, 249

- **fw ctl set int fwx_do_nat_cache 0**
  禁用 NAT 策略缓存，用于测试目的
  页: 302

- **fw ctl set int**
  设置 Check Point 内核变量（重启后不保留）
  页: 34

- **fw ctl set int fw_antispoofing_enabled 0** / **fw ctl set int sim_anti_spoofing_enabled 0 -a**
  禁用反欺骗强制执行“实时”
  页: 266

- **fw ctl set int fw_rst_expired_conn 1**
  当连接被防火墙过期时发送 TCP RST
  页: 318

- **fw ctl set int fw_reject_non_syn 1**
  对已过期的连接发送 TCP RST
  页: 319

- **fw ctl set int https_inspection_show_decrypted_data_in_debug 1**
  在内核调试中显示解密的 HTTPS 数据
  页: 418

- **fw ctl set int ssl_inspection_extra_debug 1**
  在内核调试中显示解密的 HTTPS 数据
  页: 418

- **fw ctl zdebug -T drop**
  实时显示所有防火墙丢弃，带时间戳
  页: 447

- **fw monitor**
  捕获数据包
  页码: 41, 42, 220, 244, 252, 333

- **fw sam**
  阻止 F2F 路径中的流量（效率较低）
  页: 435

- **fw sam_policy add quota**
  添加速率限制配额
  页码: 434, 437

- **fwaccel dos stats get**
  查看速率限制配额统计信息
  页: 437

- **fw stat -b AMW**
  检查威胁防护模块的强制执行状态
  页: 351

- **fw tab -u -f -t connections**
  显示连接状态表的完整内容
  页: 235

- **fw tab -t connections -s**
  状态表中当前连接总数和峰值
  页: 130

- **fw tab -t f2f_addresses**
  查看从 SecureXL 加速中排除的 IP 地址
  页: 246

- **fw tab -t fwx_cache -s**
  查看 NAT 缓存中的当前条目数
  页码: 300, 301

- **fw tab -t urlf_cache_tbl -s**
  查看 URLF 缓存表中的条目数
  页: 412

- **fw unloadlocal**
  卸载防火墙安全策略（会导致中断）
  页: 165

- **fw up_execute**
  测试安全策略匹配条件
  页码: 324, 325

- **grep -c ^processor /proc/cpuinfo**
  查看 CPU 总数
  页码: 175, 214

- **grep cul_load_freeze /var/log/messages***
  搜索 ClusterXL 集群负载事件
  页: 166

- **healthcheck.sh**
  Check Point 提供的 Gaia/防火墙健康检查脚本
  页码: 38, 39, 40

- **hping/hping2**
  发送精心构造的 ping 流量和 ping 洪水攻击
  页: 37

- **ifconfig**
  查看接口信息
  页码: 48, 58, 60, 69, 158, 211

- **ifconfig -a | grep MTU | grep -v LOOPBACK | grep -v "MTU:1500"**
  显示未设置为“标准”值 1500 的 MTU
  页: 60

- **ip route get**
  测试 Gaia 路由
  页: 325

- **iperf**
  流量生成负载测试工具
  页: 44

- **ips off**
  禁用 IPS
  页码: 350, 368

- **ips on**
  启用 IPS
  页: 351

- **ksar**
  绘制 sar 数据图表（Gaia OS 未包含）
  页码: 462, 463

- **ls -1 /sys/class/net | grep -v ^lo|xargs -i ethtool -g {} |less**
  查看所有防火墙接口的环缓冲区大小
  页: 175

- **ls -1 /sys/class/net | xargs -i -t ethtool {} | grep -i speed**
  显示所有 NIC 的线路速度
  页: 59

- **lsmod**
  查看内核模块以确定 USFW 是否已启用
  页码: 114, 176, 194, 423

- **lsof -p**
  查看运行进程的打开文件和网络连接
  页: 121

- **lvm_manager**
  调整 Gaia 磁盘分区大小
  页: 124

- **mpstat 1**
  查看所有处理器的 CPU 利用率
  页: 302

- **mq_mng --show**
  查看所有接口的多队列状态
  页码: 175, 190

- **netstat -ni**
  查看包括错误在内的网络接口计数器
  页码: 48, 60, 67, 69, 69, 71, 74, 75, 161, 176, 179, 182, 189, 209

- **netstat -c -ni 5**
  每 5 秒查看一次网络计数器
  页: 140

- **netstat -rn**
  查看 Gaia 路由表
  页码: 45, 107

- **netstat -s**
  查看 Gaia 网络协议错误统计信息
  页码: 101, 106, 106

- **nslookup**
  执行手动 DNS 查询
  页: 409

- **pathping**
  显示带性能统计信息的网络路径 (Windows OS)
  页码: 44, 45

- **peekfd**
  查看运行进程的打开文件描述符
  页: 121

- **ping -M want -s 3100 <IP>**
  创建用于测试目的的分片数据包
  页: 251

- **ping -s 1400 129.82.102.32**
  发送大型 ping 数据包 (Gaia OS)
  页: 37

- **ping -l 1400 129.82.102.32**
  发送大型 ping 数据包 (Windows OS)
  页: 37

- **pinj**
  Check Point 数据包注入工具
  页: 325

- **ps -efw | grep wsdnsd**
  检查 wsdnsd 守护进程是否存在，表明防火墙是 HTTP/HTTPS 代理
  页: 401

- **pstree**
  查看 Gaia 进程树以确定父子进程关系
  页码: 120, 121





**rad_admin stats on (urlf|appi|malware|av)**
启用 rad 守护进程 ThreatCloud 交互统计信息
页: 410

**sadf**
将 sar 数据导出为 XML 或数据库格式
页: 463

**sar**
系统活动报告器 – 查看 Gaia OS 统计信息
页: 139, 141, 459, 459, 461, 467

**sar -A**
查看所有 sar 统计信息
页: 460, 468

**sar -f /var/log/sa/sa19 -s 13:30:00 -P ALL**
查看历史 sar 数据
页: 461, 468

**sar -n EDEV**
查看包括错误/丢包/溢出在内的历史扩展网络接口统计信息
页: 139, 179, 468

**sar -P ALL**
查看各个核心利用率
页: 140, 461, 468

**sar -u**
显示汇总 CPU 利用率
页: 52

/sbin/cpuinfo
显示 SMT/超线程状态
页: 175, 222, 240

set interface ethX rx-ringsize X
设置接口 RX 环大小 (clish)
页: 199, 200

show route
显示 Gaia 路由表 (clish)
页: 92

show routed cluster-state detailed
显示 ClusterXL 故障切换时间线 (clish)
页: 156, 470

show route summary
显示路由表中路由的来源 (clish)
页: 91

sim affinity -a
设置 SecureXL 以管理接口亲和性
页: 222

sim affinity -s
通过 SecureXL 设置手动接口亲和性
页: 222

strace
跟踪进程系统调用执行 (未包含在 Gaia OS 中)
页: 121

**tc -s qdisc show**
验证所有接口的当前 FIFO 排队策略
页: 182

**tcptraceroute**
发送基于 TCP 的 traceroute 以测试路由和策略，代替 **ping**
页: 325, 326

**top**
实时监控 Gaia 进程、内存和 CPU 利用率
页: 117, 120, 121, 124, 141, 143, 174

**top -b -d 5 -n 720 > outputfile**
以批处理模式运行 top 命令
页: 143

**tracepath**
确定网络路径中的最小 MTU
页: 339

**traceroute**
跟踪网络路径
页: 44

**uptime**
检查 Gaia 系统运行时间
页: 48, 118, 180, 330

**vpn 加速**
启用/禁用 SecureXL IPSec VPN 加速
页: 343, 344, 345

## vpn show_tcpt

显示使用性能影响的“访客模式”增强功能的 VPN 用户
页: 397

## vpn tu mstats

监控多核 IPSec VPN (R80.10+) 的隧道统计信息
页: 330

## vpn tu tlist

监控多核 IPSec VPN (R80.10+) 的隧道统计信息
页: 330

## watch -d netstat -ni

监控网络计数器状态
页: 209

## 有用的 tcpdump 过滤器

tcpdump -vn -s 1500 -i (interface) 'ether[20:2] == 0x200'
使用解码捕获 Cisco Discovery Protocol (CDP) 数据包
页: 45

tcpdump -vn -s 1500 -i (interface) ether proto 0x88cc
使用解码捕获链路层发现协议 (LLDP) 数据包
页: 47

tcpdump -eni (interface) icmp and not icmp[0]=0 \
and not icmp[0]=8
捕获所有与 ping 测试流量无关的 ICMP 数据包
页: 106

tcpdump -eni any '((ip[6:2] > 0) and (not ip[6] = 64))'
OR
tcpdump -eni any "ip[6:2] & 0x1fff!=0"
仅捕获 IP 片段，显示 MAC 地址
页: 250

tcpdump -c100 -eni (interface) not ether proto 0x0800 \
and not ether proto 0x0806
仅捕获非 IPv4 数据包
页: 210

tcpdump -c 100 -eni (interface) not vlan
仅捕获未标记/本机流量
页: 212

tcpdump -vvv -ni (interface) stp
捕获交换机 BPDU 帧
页: 86

tcpdump -c100 -eni (interface) vlan
仅捕获 802.1q 标记流量
页: 211

tcpdump -c 100 -eni (interface) vlan and not \
" (ether[14:2] & 0x0fff = 4 or ether[14:2] & 0x0fff = 8 \
or ether[14:2] & 0x0fff = 96 )"
捕获未标记为已知 VLAN 4、8 或 96 的流量
页: 211

## 网络命令 – Cisco IOS

- **no lldp transmit**
  禁用在 Cisco 上发送 LLDP 流量
  页: 63

- **no lldp receive**
  禁用在 Cisco 上接收 LLDP 流量
  页: 63

- **service unsupported-transceiver**
  允许与某些基于 Mellanox 的网卡协同工作
  页: 63

- **set spantree portfast**
  将 Cisco 交换机端口设置为 portfast 模式
  页: 88

- **show buffers**
  显示包括丢包在内的 Cisco 缓冲区统计信息
  页: 48, 180

- **show cdp neighbors**
  通过 Cisco Discovery Protocol 显示相邻 Cisco 设备
  页: 47

- **show interface**
  显示 Cisco 接口计数器
  页: 48

- **show lldp neighbors**
  通过链路层发现协议显示相邻设备
  页: 47

- **show proc cpu**
  显示 Cisco CPU 利用率
  页: 48

- **show proc mem**
  显示 Cisco 内存利用率
  页: 48

- **show run interface (interface)**
  显示包括 portfast 状态在内的接口信息 (Cisco)
  页: 88

- **show spanning-tree detail**
  显示 Cisco STP 状态 – 详细
  页: 87

- **show spanning-tree summary**
  显示 Cisco STP 状态 – 摘要
  页: 87

- **show version**
  显示包括运行时间在内的 Cisco 常规信息
  页: 48, 69

- **spanning-tree portfast**
  在交换机端口上启用 STP portfast 模式 (Cisco)
  页: 88

![](img/5214c9d373b0b50ce0e82c177e1d30e2_514_0.png)

## Timothy C. Hall, CISSP

Hall 先生从事网络安全工作已有 20 多年，并自 1997 年起使用 Check Point 产品。作为 CheckMates 用户社区的长期顶级贡献者（发帖超过 1,400 篇），Hall 先生经常将其专业知识用于解决全球 Check Point 用户发布的问题。

本书通过发现、分析和修复的过程，探讨了 Check Point (R) 防火墙上性能相关问题的典型原因。本第三版已针对版本 R80.30 和 Gaia 内核 3.10 进行了全面更新，您将了解：

- ~ 常见 OSI 第 1-3 层性能问题
- ~ Gaia OS 优化
- ~ ClusterXL 运行状况评估
- ~ CoreXL & SecureXL 调优
- ~ 访问控制策略优化
- ~ IPsec VPN 性能增强
- ~ 威胁预防策略优化
- ~ 主动流式传输和 HTTPS 检查
- ~ 大象流/高负载连接
- ~ 诊断间歇性性能问题
- ~ 设置主动性能相关警报

