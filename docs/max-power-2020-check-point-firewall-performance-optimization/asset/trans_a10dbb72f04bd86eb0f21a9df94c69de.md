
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
