# Dummies 的 NoSQL

















## 引言

我既将NoSQL视为一场运动，也将其视为一种技术而深感喜爱。这是一个节奏快速、不断变化的领域。几乎每周都会有新的NoSQL数据库诞生，用于解决特定的现实问题。

作为一场运动，NoSQL有趣之处在于它完全独立于任何商业组织而起步。事实上，它是一群志同道合的个人聚集在一起、分享想法的产物。某些核心理念确实源自大型商业组织，包括来自Google的Bigtable论文和来自Amazon的键值存储论文，但NoSQL作为开源软件而普及开来。

软件开发的常规过程是：几家商业公司成立并相互竞争，领域逐渐缩小。然后，一旦剩下的公司证明了自身价值，它们就会被Oracle、IBM和Microsoft等大公司吞并。开源替代方案只在这个周期的后期阶段出现。

NoSQL的情况并非如此。诚然，早期有一些商业参与者（MarkLogic的情况非常早——早在2001年）。然而，大多数公开可用的NoSQL产品是在公司将其纳入商业产品之前，在公开环境中创建的。

本书鼓励采用实用的方法来评估NoSQL作为一组技术和产品。本书告诉你如何确定哪些可能满足你的需求，以及如何选择最合适的产品。这些信息使你能够发现NoSQL数据库可以解决的业务和技术问题。

阅读本书后，你不仅能够识别应该使用哪种类型的NoSQL数据库，更重要的是，你将知道在购买之前向供应商询问有关其软件和服务的哪些问题。

本书从现实生活中复杂的任务关键型应用程序角度讨论NoSQL。理解复杂的企业应用程序，能让你在类似于工作中所见的环境中，看到每种NoSQL数据库的缺陷和优势。

本书将引导你探索这个令人兴奋的技术领域，并强调你和你的组织如何实现与书中描述类似的益处。希望你享受这段旅程！





## 愚蠢的假设

我编写本书的主要目的是揭示许多 NoSQL 数据库，并指出它们的共同特性和特定用例。

我的另一个目的是指出 NoSQL 数据库已准备好迎接大舞台！我费尽心思指出哪些地方可以配置以支持这一点，或者产品中仍然存在哪些差距。

我希望尚未广泛采用 NoSQL 的大型企业能从本书中得到安心。我也希望它能成为对 NoSQL 数据库供应商的行动号召，促使他们加强产品，以支持每个业务领域和此类系统中的用例的关键需求。

由于本书考虑的是企业级问题，我必须注意长期发展计划、弹性系统、支持以及服务可用性等事项。

我选择介绍以下 NoSQL 数据库（外加一个搜索引擎）：

- Riak: 键值存储
- MongoDB: 主要存储 JSON 的聚合（文档）数据库
- Apache Cassandra: 列存储（Bigtable 克隆）
- Neo4j: 三元组和图存储
- MarkLogic Server: 主要存储 XML 文档，也支持 JSON、二进制、文本。还提供内存列索引、三元组存储和搜索引擎
- Redis: 仅内存的键值存储
- Elasticsearch: 与许多 NoSQL 数据库配合使用的开源搜索引擎

我热衷于在本书中介绍广泛的数据库背景。我也需要确保不会多次重复讲解同一主题。我决定介绍一种主要管理每种数据类型（文档、键/值、列/表、三元组/图）的数据库。

我热衷于确保不会让你觉得每个数据类型领域中的每个数据库都旗鼓相当。虽然我只专注于每种类型的一个数据库，但我也会在适当的地方提及其他类似数据库更强或更弱的领域。

我还加入了几个特例。我想介绍 Redis 作为内存数据库。虽然内存数据库已经存在多年，但 Redis 提供了这种数据库的 NoSQL 版本，适用于不同的一组问题。

我也介绍了一个商业 NoSQL 解决方案：MarkLogic Server。我将此数据库列入书中有两个原因。首先，也是最重要的是，MarkLogic Server 可以处理多种数据类型，而我列表中的其他数据库只专注于某个特定领域。

其次，我热爱 MarkLogic Server——热爱到加入 MarkLogic 担任高级销售工程师。MarkLogic 按软件销售额也是 NoSQL 数据库市场的领导者。（大多数开源 NoSQL 数据库背后的公司只销售开源软件的扩展和服务，所以这也许是意料之中的！）

虽然 Elasticsearch 并非严格意义上的数据库，但它确实在搜索引擎设计中采用了 NoSQL 方法。NoSQL 数据库常用于存储半结构化和非结构化数据。这意味着搜索引擎是一个合适的介绍领域。确实，Elasticsearch（以及 Solr/Lucene）通常与开源 NoSQL 数据库集成，以提供更高级的信息检索和索引服务。

## 本书使用的图标

在整本书中，你会看到这些小图标，用于标识有用的段落。

![](img/2afea990c282e97644b1fafcb6223852_20_0.png)

提示图标标记了可以帮助你更轻松完成特定任务的技巧和快捷方式。

![](img/2afea990c282e97644b1fafcb6223852_20_1.png)

记住图标标记了尤其重要的信息。

![](img/2afea990c282e97644b1fafcb6223852_20_2.png)

技术细节图标标记了高度技术性的信息，你可以安全地跳过，不会有任何问题。

![](img/2afea990c282e97644b1fafcb6223852_20_3.png)

警告图标提示你小心！它标记了可能让你免于麻烦的重要信息。警告：不要跳过这些图标！

## 超越本书

《NoSQL For Dummies》在线提供以下好物，方便下载：

- 速查表：你可以在此处找到本书的速查表：www.dummies.com/cheatsheet/nosql
- 额外内容：我在此处提供几篇额外文章：www.dummies.com/extras/nosql

## 接下来去哪里

有了这本书，你就拥有开始旅程所需的所有信息。你可以从第 1 章开始，也可以查看目录，从最感兴趣的话题开始。

# 第一部分

## NoSQL 入门

![](img/2afea990c282e97644b1fafcb6223852_22_0.png)

### 本部分内容 . . .

- 了解 NoSQL 究竟是什么。
- 识别术语。
- 对技术进行分类。
- 访问 www.dummies.com 获取精彩的 Dummies 在线内容。

## 第 1 章

## 介绍 NoSQL：全景图

### 本章内容

- 考察过去
- 识别变化
- 应用功能

数据格局已经发生了变化。在过去 15 年里，万维网、社交媒体、你必须填写的网页表单以及更强大的互联网连接的爆炸式增长，意味着前所未有的大量数据正在使用。

每小时都会产生新的且常常至关重要的信息，从关于人们晚餐吃什么的简单推文，到医疗保健提供者的关键医疗记录。因此，系统设计师不再有奢侈地把自己关在房间里几年设计系统来处理新数据。相反，他们必须快速创建存储数据并使信息易于搜索、整合和分析的系统。所有这一切都意味着需要一种特定的系统技术。

好消息是，这种系统已经以 NoSQL 数据库的形式大量存在。不太好的消息是，许多人不了解 NoSQL 数据库的作用，也不明白为什么以及如何使用它们。不过，不用担心。这就是我写这本书的原因。在本章中，我将向你介绍 NoSQL，并帮助你理解为什么现在需要进一步考虑这项技术。

### NoSQL 简史

自 1998 年推出以来，NoSQL 这一术语的含义不断演变。因此，在本节中，我想解释 NoSQL 当前是如何定义的，然后为其提出一个更合适的定义。我甚至在侧边栏中介绍了 NoSQL 的历史背景。

### Amazon 和 Google 论文

NoSQL 并非由车库里的几个人或一位关于数据结构理论的数学家发明的单一技术。NoSQL 背后的概念在数年内缓慢发展。随后，独立团队采纳这些想法并将其应用于自身的数据问题，从而创造出今天存在的各种 NoSQL 数据库。

### Google Bigtable 论文

2006 年，Google 发布了一篇描述其 Bigtable 分布式结构化数据库的论文。Google 对 Bigtable 的描述如下：“Bigtable 是一个用于管理结构化数据的分布式存储系统，旨在扩展到非常大的规模：成千上万台普通服务器上的 PB 级数据。”

乍一看，这与关系型数据库管理系统（RDBMS）模型相似，Bigtable 使用单个键存储行，并在相关列族中的行内存储数据。因此，访问所有相关数据就像使用 ID 检索记录一样简单，而不是像关系型数据库 SQL 中那样进行复杂的连接。

这种模式也意味着与关系型数据库相比，数据分布更加简单。通过使用简单的键，相关数据（例如同一网站上的所有页面，Google 论文中给出的示例）可以被分组在一起，从而提高分析速度。你可以将 Bigtable 视为许多带有关系的表格的替代方案。也就是说，使用 Bigtable 时，列族允许将相关数据存储在单个记录中。

Bigtable 设计为部署在普通服务器上，这是万维网普及引发信息爆炸后创建的所有 NoSQL 数据库的共同主题。普通服务器是指没有复杂花哨功能的服务器——例如，配备 2 个 CPU、8 到 16 个核心以及 32 到 96GB 内存的 Dell 或 HP 服务器。没有花哨功能，数量众多，且比购买一台大型服务器更便宜（后者就像把所有鸡蛋放在一个昂贵的篮子里）。





## 第一次 NoSQL “聚会”

该术语 NoSQL 的首次有记录使用是由 卡洛·斯特罗齐 在 1998 年提出的。他当时正在访问旧金山，想召集一些人讨论他的轻量级关系型数据库。

关系型数据库管理系统（RDBMS）是当今的主导数据库。如果你询问过去 20 年内毕业的计算机科学家什么是数据库，他们很可能会描述一个关系型数据库。

卡洛·斯特罗齐 使用 NoSQL 这个术语是因为他的数据库是通过 shell 脚本访问的，而不是使用标准结构化查询语言（SQL）。其原意是“No SQL”。也就是说，它没有使用 SQL，而是使用一种更贴近开发者源代码环境的查询机制——在 卡洛·斯特罗齐 的例子中，即 UNIX 脚本世界。

使用这个术语显示了开发者社区对使用 SQL 的沮丧。尽管 SQL 是一个开放标准，并在当时流行的关系型数据库中获得了大量通用支持，但 NoSQL 这个术语显示出人们渴望找到一种更好的方式。或者至少，是一种更适合那些阅读复杂冗长 SQL 查询的可怜老开发者的方式。

卡洛·斯特罗齐 在旧金山的聚会已经举办并结束。开发者们继续尝试替代查询机制。技术似乎将复杂查询从开发者面前抽象化了。一个典型例子是 Java 中的 Hibernate 库，它由配置驱动，能够自动生成直接映射到数据库表的值对象，这意味着开发者不必过多担心底层数据库的结构——开发者只需在对象上调用函数即可。

使用 SQL 是有代价的。复杂查询难以调试，而要让它们运行良好则更难，这增加了开发、管理和测试的成本。寻找一种替代机制，或者至少一个隐藏复杂性的库，看起来是降低成本并更容易采用最佳实践的好方法。

不过，抽象化只能起到一定作用。最终，会出现需要完全不同思维方式的数据问题。现有的关系型技术无法很好地处理此类问题，而互联网和万维网的爆炸式增长将催生这些问题。

此外，还有其他关键事件正在发生。1991 年，第一个公共网页被创建，距离 NoSQL“聚会”仅七年。Yahoo 和 Amazon 成立于 1994 年。相比之下，我们倾向于认为一直存在的 Google 直到 1998 年才成立。是的，Google 之前就有网络了——在 Google 之前，还要记住 AltaVista（最终被 Yahoo! 收购并关闭）和 Ask Jeeves（现称为 Ask.com）？

用于系统间通信的语言——XML——的规范于 1997 年作为推荐标准发布。用于在格式之间转换 XML 的 XSLT 规范则于 1999 年出台。当时的网络还年轻、狂野，人们仍在努力弄清楚如何通过它赚钱。它尚未改变世界。

## Amazon Dynamo 论文

Amazon 于 2007 年发布了一篇描述其 Dynamo 数据存储应用的论文。用 Amazon 的话说：“Dynamo 用于管理具有非常高可靠性要求的服务的状态，并需要对可用性、一致性、成本效益和性能之间的权衡进行严格控制。”

该论文接着描述了 Amazon 大量数据如何使用主键存储，如何使用一致性哈希对数据进行分区和分发，以及如何使用对象版本控制来保持数据中心之间的一致性。

Dynamo 论文基本上描述了 Amazon 使用的第一个全球分布式键值存储。在这里，键是逻辑 ID，值可以是开发者感兴趣的任何二进制值。确实是一个非常简单的模型。

## 第二次 NoSQL “聚会”

到 2009 年，许多开源 NoSQL 数据库已经涌现。Riak、MongoDB、HBase、Accumulo、Hypertable、Redis、Cassandra 和 Neo4j 都是在 2007 年至 2009 年之间创建的。这些只是在此期间创建的几个 NoSQL 数据库，因此可以看出，大量系统在短时间内产生。然而，即使在现在，创新的速度也依然惊人。

你是否遇到过传统关系型数据库的局限性？是否不介意为了可扩展性而放弃查询语言？或者你只是喜欢尝试闪亮的新事物？无论如何，这个聚会都是为你而设的。

这个快速变化的环境促使 Rackspace 的 埃里克·埃文斯 和 Last.fm 的 约翰·奥斯卡松 组织了第一次现代 NoSQL 聚会。为了给会议起一个易于在社交媒体上传播的标题，他们选择了 #NoSQL 标签。

加入我们，一起探究为什么这些新潮的 Dynamo 克隆版和 BigTable 最近变得如此流行。我们邀请了周围最有趣项目的演讲者，为大家介绍这个领域。

#NoSQL 标签是我们今天所有人都视为 NoSQL 术语的首次现代用法。会议的描述值得完整阅读——因为其观点在今天依然准确。

这次聚会邀请了来自 LinkedIn、Facebook、Powerset、Stumbleupon、Zvents 和 couch.io 的演讲者，分别讨论了 Voldemort、Cassandra、Dynamo、HBase、Hypertable 和 CouchDB。

这次会议代表了人们第一次聚在一起讨论这些不同的非关系型数据库方法，并将它们定名为 NoSQL。

> "这次聚会是关于'开源、分布式、非关系型数据库'的。"

这两篇论文激励许多不同的组织创建自己的 NoSQL 数据库。变体如此之多，以至于有些人认为有必要聚会讨论正在采用的各种方法（请参阅“第二次 NoSQL 聚会”侧边栏）。

## 今天 NoSQL 的含义

今天，NoSQL 运动包括数百种 NoSQL 数据库产品，这导致了该术语的各种定义——有些有非常共同的原则，有些则不那么常见。我将在第 2 章中详细介绍这些原则。

这种数据库的爆炸式增长是因为非关系型方法已被应用于 RDBMS 传统上较为薄弱的广泛问题（本书将详细介绍）。NoSQL 数据库也是为那些在 RDBMS 中需要大量管理，或需要在复杂管道代码中进行数据拆分和重组的数据结构和模型而创建的。

每个问题都产生了自己的解决方案——以及自己的 NoSQL 数据库，这就是为什么涌现出这么多新数据库。同样，现有提供 NoSQL 功能的产品也发现并采用了 NoSQL 标签，这使得架构师、CIO 和 IT 采购人员的工作变得困难，因为不太可能有一个 NoSQL 数据库能解决特定业务领域的所有问题。

那么，你如何知道 NoSQL 是否能帮助你，或者应该选择哪个 NoSQL 数据库呢？这些问题的答案贯穿了本书第一部分的其余部分，通过讨论各种 NoSQL 数据库及其可解决的业务问题，从介绍 NoSQL 功能的下一节开始。

## NoSQL 的功能

NoSQL 书籍和博客对什么是 NoSQL 数据库有不同的看法。本节突出了常见的观点、误解以及炒作和边缘观点。

## 常见功能

如下列表所示的四个 NoSQL 核心功能适用于大多数 NoSQL 数据库。该列表将 NoSQL 与传统关系型 DBMS 进行了比较：

- **架构不可知**：数据库架构是关系型数据库中所有可能数据和数据结构的描述。使用 NoSQL 数据库时，不需要架构，这使你无需进行前期架构设计即可自由存储信息。
- **非关系型**：数据库中的关系建立数据表之间的连接。例如，交易详情列表可以连接到单独的交付详情列表。使用 NoSQL 数据库时，此信息作为聚合体存储——一条包含交易所有信息的单条记录，包括交付地址。
- **通用硬件**：某些数据库设计为仅在专用存储和处理硬件上运行效果最好（或只能在此类硬件上运行）。使用 NoSQL 数据库时，可以使用廉价的现成服务器。添加更多此类廉价服务器使 NoSQL 数据库能够扩展以处理更多数据。
- **高度可分布**：分布式数据库可以在多个设备上存储和处理一组信息。使用 NoSQL 数据库时，可以使用服务器集群来保存单个大型数据库。

接下来，我将带你了解上述术语，并描述 NoSQL 数据库为何具有每一项功能，以及它们在何时有用、何时无用。

### 架构不可知

NoSQL 数据库是架构不可知的。在将数据存储到 NoSQL 数据库之前，你不需要进行大量的前期设计工作。你可以开始编码，并在不了解数据库内部存储和工作方式的情况下存储和检索数据。（如果和当你需要高级功能时，则可以手动添加更多索引或调整数据存储结构。）架构不可知性可能是 NoSQL 与关系型数据库之间最显著的区别。

![](img/2afea990c282e97644b1fafcb6223852_29_0.png)

架构不可知的另一种解释是读时架构。只有在构建查询（从数据库检索信息的编码问题）时，你才需要知道数据是如何存储的，因此从实际目的来看，这个功能正是字面意思：你需要在读时了解架构。

架构不可知数据库的巨大好处是缩短了开发时间。随着你经历多个开发版本并需要更改数据库中的内部数据结构，这一好处会越来越明显。





例如，在传统的 RDBMS 中，你需要经历架构重新设计的过程。架构指示数据库预期什么数据。更改存储的数据或结构后，你必须使用修改后的架构重新指示数据库。如果你要进行更改，就需要花费大量时间来决定如何重新架构现有数据。在 NoSQL 数据库中，你只需存储不同的数据结构即可。无需事先告诉数据库。

你可能需要相应地修改查询，也许偶尔添加特定索引（例如整数范围索引，以允许小于和大于数据类型特定的查询），但整个过程比 RDBMS 中要轻松得多。

![](img/2afea990c282e97644b1fafcb6223852_30_0.png)

允许开发人员随意操作数据库！这让 CIO 和 DBA 感到脊背发凉。缺乏控制被视为固有风险。但只有当你允许开发人员在未经过开发、功能测试和用户验收测试流程的情况下更改生产系统时，才算缺乏控制。据我所知，这个过程从未被绕过，因此请将其视为理论风险。

RDBMS 之所以流行，是因为其灵活性，并且通过使用 SQL，它加快了更改查询的速度。NoSQL 数据库为更改架构和查询提供了这种灵活性，这是它们将随着时间的推移而越来越多地被采用的关键原因之一。

![](img/2afea990c282e97644b1fafcb6223852_30_1.png)

即使在查询时，你可能也不需要太担心了解架构更改——考虑一个针对字段 account number 的索引，account number 可以位于存储在 NoSQL 数据库中的文档的任何位置。你可以更改结构并重新定位 account number 的存储位置，如果该元素在文档的其他地方具有相同的名称，则无需更改查询机制即可仍然用于查询。

![](img/2afea990c282e97644b1fafcb6223852_30_2.png)

有时，你也会遇到“schema-less”这个术语，这有点牵强，因为很少有情况可以在不知道特定字段存在的情况下执行一般查询——例如，纯全文搜索查询并不局限于特定字段。

请注意，并非所有 NoSQL 数据库都完全架构无关。例如，HBase 要求你停止数据库以更改列定义。它们仍被视为 NoSQL 数据库，因为并非所有定义的字段（在此情况下为列）都需要在每条记录中预先知道——只需列族即可。

RDBMS 允许将记录中的单个字段标识为 null 值（无定义值）。RDBMS 的问题是，当为 null 值预留存储空间以防记录将来可能在该列中有值时，存储数据大小和性能会受到负面影响。在 Cassandra 中，你只需不提供该列的数据，即可解决该问题。

## 非关系型

关系型数据库管理系统在过去 20 多年里一直是存储应用程序数据的主导方式。大量数学工作旨在证明支撑它们的理论。

这种基础描述了表之间如何相互关联。单个 Order 行可能与许多 Delivery Address 行相关，但每个 Delivery Address 行也与多个 Order 行相关。这是一种多对多关系。

NoSQL 数据库没有记录之间关系的概念。相反，它们反规范化数据。这意味着在 NoSQL 数据库中，会有一个包含嵌入式 Delivery Address 的 Order 结构。这意味着使用该地址的每个 Order 行中都会复制一份送货地址。这种方法的优势在于，不需要在多个数据结构（表）之间进行复杂的查询时连接。

NoSQL 数据库不存储关于单个记录如何与数据库中其他记录相关的信息，这听起来可能像是一种限制。然而，NoSQL 数据库在可存储的数据结构方面更加灵活。

考虑来自在线零售商的订单。订单可能包括产品代码、数量、商品价格和商品描述，以及关于下单人员的信息，例如送货地址和支付信息。

## 关系型数据库基础

关系型数据库的设计基于这样一种理解：一个表中的一行可以与另一个表中的一行或多行相关。因此，可以构建复杂的相互关联结构。

另一方面，查询以单行集的形式返回。这意味着查询必须使用一种机制在运行时按需连接表，以便将它们装入单个结果结构中。

这种连接机制已被充分理解，并且从性能角度来看通常是可预测的。

与其在关系型数据库的各种表中插入十行，不如将所有订单信息存储为单个结构——例如，作为 JSON 或 XML 文档。

这就引出了一个问题：“如果所有数据都存储在单个记录中，你真的需要关系吗？”对于许多应用程序，尤其是需要存储某一时间点精确状态的应用程序（例如金融交易），答案通常是“不”。然而，如果你熟悉关系型数据库，可能会多次存储相同的信息，因此以这种方式存储信息有一个明显的缺点。

在关系型数据库理论中，目标是规范化你的数据（即，组织字段和表以删除重复数据）。在 NoSQL 数据库中——尤其是文档或聚合数据库——你通常会故意反规范化数据，多次存储某些数据。

例如，你可以在客户随时间推移的许多订单中多次存储“客户送货地址”，而不是只存储一次并在多个订单中引用它。这样做需要额外的存储空间，并在应用程序中进行一些预先规划。那么，为什么要这样做呢？

多次存储数据有两个优势：

- 存储和检索方便：只需保存和获取单个记录。
- 查询速度：在关系型数据库中，你在查询时连接信息并在表之间添加约束。这可能要求数据库引擎评估许多表。跨不同表的查询约束越多，查询速度就越慢。（这就是 RDBMS 具有预计算视图的原因。）在 NoSQL 数据库中，评估查询所需的所有信息都在单个文档中。因此，你可以快速确定匹配文档的列表。

关系型视图和 NoSQL 反规范化是解决数据分布在记录中问题的不同方法。在 NoSQL 中，你可能需要维护多个反规范化，代表相同数据的不同视图。这种方法增加了存储成本，但能提供更好的查询时间。

![](img/2afea990c282e97644b1fafcb6223852_32_0.png)

鉴于存储成本不断降低以及开发和查询速度的提高，反规范化数据（又称物化视图）并不是否定 NoSQL 解决方案的决定性理由。它只是解决同一问题的一种不同方式，有其自身的优点和缺点。

同样，这条规则也有例外！三元存储和图数据库具有关系的基本概念。区别在于，每个记录（一个由三个元素组成的三元组——主语、谓语和宾语，例如“Adam likes Cheese”）都包含一个关系。

NoSQL 是处理相关数据的一种根本不同的方法，与 RDBMS 大相径庭。因此，非关系型一词是非关系数学理论的简称。

## 高度可分布且使用通用硬件

在许多 NoSQL 数据库中，一个关键的设计决策是使用多台计算机来存储单个数据库的数据，而不是将整个数据库放在单个服务器上。

在多台机器上存储数据并允许其被查询是困难的。你必须将查询发送到所有服务器并等待回复。希望你设置机器，使它们足够快地相互通信以处理分布式查询！

这种方法的主要优势在于处理非常大的数据集，因为对于某些存储需求，即使是最大的可用单服务器也无法存储或处理你需要的所有数据。考虑 Twitter 和 Facebook 上的所有消息。你需要一种分布式机制来有效管理所有这些数据，即使这些数据大多是关于人们早餐吃了什么和可爱猫咪视频的内容。

分布式数据库的一个优势是，你可以使用更便宜的服务器，称为通用服务器，它们比单个非常强大的服务器更便宜。（但是，一个像样的服务器仍然要花费你 $10,000！）即使对于较小的数据集，购买三台通用服务器也可能比购买一台更高性能的服务器更便宜。

另一个关键优势是，添加高可用性更容易；通过分布式数据，你已经成功了一半。如果你在集群中的其他服务器上复制一次或两次数据，即使其中一台服务器崩溃、烧毁并死亡，你的数据仍然可以访问。

并非所有开源数据库都支持高可用性，除非你从开发数据库的公司购买受支持的付费版本。

高度可分布规则的一个例外是图数据库。为了及时有效地回答某些图查询，数据需要存储在单个服务器上。目前还没有人解决这个特定问题。

仔细考虑你是否需要三元存储或图存储。三元存储通常是可分布的，而图存储则不是。你需要哪一个取决于你必须支持的查询。有关三元存储和图存储的更多信息，请参见第 2 章。





## 不太常见的功能

Although some features are fairly common to NoSQL databases (for example, schema agnosticism and non-relational structure), it's not uncommon for a database to lack one or more of the following features and still qualify as a modern NoSQL database.
虽然某些功能在NoSQL数据库中相当常见（例如，模式无关性和非关系结构），但数据库缺少以下一个或多个功能，仍然可以被视为现代NoSQL数据库，这并不罕见。

### Open-source

NoSQL software is unique because the open-source movement has driven development rather than follow a set of commercial companies. You therefore can find a host of open-source NoSQL products to suit every need. When developers couldn't find a NoSQL database for their needs, they created one, and published it initially as open-source.
NoSQL软件之所以独特，是因为开源运动推动了发展，而不是遵循一系列商业公司。因此，您可以找到大量开源NoSQL产品来满足各种需求。当开发人员找不到满足其需求的NoSQL数据库时，他们会创建一个，并最初将其作为开源发布。

I didn't include this in the earlier “Common features” section because the majority of popular NoSQL solutions are driven by commercial companies, with the open source variant lacking the key features required for mission critical use in large enterprises.
我之前没有将此包含在“常见功能”部分中，因为大多数流行的NoSQL解决方案由商业公司驱动，而开源变体缺乏大型企业关键任务使用所需的关键功能。

The difference between open-source NoSQL vendors and these wholly commercial companies is that open-source vendors have a business model similar to the Red Hat model. Basically, they release an open-source product and also sell enterprise add-on features, support, and implementation services.
开源NoSQL供应商与这些纯商业公司之间的区别在于，开源供应商的商业模式类似于Red Hat模式。基本上，他们发布开源产品，同时还销售企业附加功能、支持和实施服务。

This isn't a bad thing! It's worth noting, though, that people at NoSQL aren't driven purely, or even mainly, by open-source developers working in their spare time — instead, they work for the commercial companies behind the products.
这并非坏事！不过值得注意的是，NoSQL领域的人员并非纯粹或主要由业余时间工作的开源开发人员驱动——相反，他们为产品背后的商业公司工作。

![](img/2afea990c282e97644b1fafcb6223852_34_0.png)

Buyer beware! When it comes to selecting a NoSQL database, remember “total cost of ownership.” Many organizations acquired open-source products only to find that they need a high-priced subscription in order to get the features they want.
买家需谨慎！在选择NoSQL数据库时，请记住“总拥有成本”。许多组织购买了开源产品，结果发现他们需要高价订阅才能获得所需的功能。

### BASE versus ACID

Prior to 2014, the majority of NoSQL definitions didn't include ACID transaction support as a defining feature of NoSQL databases. This is no longer true.
2014年之前，大多数NoSQL定义都不将ACID事务支持作为NoSQL数据库的定义特征。这已不再正确。

![](img/2afea990c282e97644b1fafcb6223852_35_0.png)

ACID-compliant transaction means the database is designed so it absolutely will not lose data:
ACID合规事务意味着数据库的设计绝对不会丢失数据：

- Each operation moves the database from one valid state to another (Atomic).
- 每个操作将数据库从一个有效状态移动到另一个有效状态（原子性）。
- Everyone has the same view of the data at any point in time (Consistent).
- 任何人在任何时间点对数据都有相同的视图（一致性）。
- Operations on the database don't interfere with each other (Isolation).
- 对数据库的操作互不干扰（隔离性）。
- When a database says it has saved data, you know the data is safe (Durable).
- 当数据库表示已保存数据时，您就知道数据是安全的（持久性）。

Not many NoSQL databases have ACID transactions. Exceptions to that norm are FoundationDB, Neo4j, and MarkLogic Server, which do provide fully serializable ACID transactions.
并非许多NoSQL数据库都有ACID事务。这一常态的例外是FoundationDB、Neo4j和MarkLogic Server，它们确实提供完全可串行化的ACID事务。

So why do I include ACID compliance as a not-so-common feature? When the Oracle RDBMS was released, it didn't provide ACID compliance either. It took seven versions before ACID compliance was supported across multiple database updates and tables.
那么，我为什么将ACID合规性作为不太常见的功能包括在内呢？当Oracle RDBMS发布时，它也没有提供ACID合规性。花了七个版本才在多个数据库更新和表中支持ACID合规性。

Similarly, if you look at the roadmaps of all the NoSQL databases, you'll see that all of them refer to work on transactional consistency. MongoDB, for example, raised $150 million in the fall of 2013 specifically to address this and other enterprise issues. MongoDB has announced a new ACID compliant storage engine. The ACID versus BASE debate is an interesting one, and I cover it in detail in Chapter 3.
同样，如果您查看所有NoSQL数据库的路线图，您会发现它们都提到了关于事务一致性的工作。例如，MongoDB在2013年秋季专门筹集了1.5亿美元，以解决这一及其他企业问题。MongoDB已宣布推出新的ACID合规存储引擎。ACID与BASE的辩论是一个有趣的话题，我将在第3章中详细介绍。

### Enterprise NoSQL

Let me say up front that I've sold enterprise software for nine years and have implemented it even longer, so as you might guess, I'm passionate on the subject. Over time, I've witnessed its strong focus on development and support, both of which are reassuring to major companies looking to make huge investments in mission-critical software.
首先让我说明，我销售企业软件已有九年，实施时间更长，所以您可能猜到，我对这个主题充满热情。多年来，我目睹了其对开发和支持的高度关注，这两点都让希望在关键任务软件上进行大量投资的大公司感到放心。

How to tell enterprise grade software from popular software — that's the hard bit! It's like those TV shows where they take an old car or motorbike and refit it completely for its owners. Maybe install a plasma TV, some lightning decals down the side, and a bopping stereo system. The result looks awesome, and the smiling owners jump in ready to drive away. The problem is that the shiny exterior may be masking some real internal engine problems.
如何区分企业级软件和流行软件——这才是难点！这就像那些电视节目，他们拿一辆旧车或摩托车，为车主彻底改装。也许安装一台等离子电视、车侧的一些闪电贴纸和一个劲爆的音响系统。结果看起来很棒，微笑的车主跳上车准备开走。问题是，光鲜的外表可能掩盖着一些真实的内部发动机问题。

![](img/2afea990c282e97644b1fafcb6223852_36_0.png)

### This book's definition of NoSQL

I apply the highly scientific duck test to my definition of NoSQL! If it looks like a duck, quacks like a duck, ... then it's probably a duck! This approach will likely be very familiar to duck-type language developers, but my apologies to strictly scientific-minded types.
我在NoSQL的定义中应用了高度科学的“鸭子测试”！如果它看起来像鸭子，叫起来像鸭子，……那么它很可能就是一只鸭子！这种方法对鸭子类型语言开发人员可能非常熟悉，但我向严格科学思维的人致歉。

A piece of software is a NoSQL database if it adheres to the following:
如果软件遵循以下条件，则它是NoSQL数据库：

- Doesn't require a stringent schema for every record created.
- 不要求为每条创建的记录使用严格的模式。
- Is distributable on commodity hardware.
- 可在普通硬件上分布。
- Doesn't use relational database mathematical theory.
- 不使用关系数据库数学理论。

I can just see a few jaws dropping because of this wide-ranging definition! However, many different approaches to database design and theory are prevalent in today's NoSQL ecosystem, and as author of this book, I feel duty-bound to cover them.
我可以想象，由于这个广泛的定义，有几个人下巴都要掉下来了！然而，当今NoSQL生态系统中存在许多不同的数据库设计和理论方法，作为本书的作者，我有责任对它们进行介绍。

This book introduces you to both the mainstream and the edge cases so that you understand the boundaries of NoSQL use cases. Consequently, I cover many databases, some of which you may decide to use and others you may decide simply aren't for you. In my humble opinion, that's what makes this book stand out from others (no names and titles, of course, or their lawyers might chew me up — and none of us deserves the indigestion that might cause).
本书将向您介绍主流和边缘案例，以便您了解NoSQL用例的边界。因此，我介绍了许多数据库，其中一些您可能决定使用，而另一些您可能决定根本不适合您。依我谦卑之见，这正是本书与其他书籍的不同之处（当然，不点名道姓，否则他们的律师可能会把我撕碎——我们谁也不配承受由此引起的消化不良）。

The same is true of software. Some software is easy to start using, but will be unreliable in large-scale installations. This is just one example of something to look out for that I include in this book.
软件也是如此。有些软件易于上手，但在大规模安装中可能不可靠。这只是本书中包含的需要注意的一件事的一个例子。

The following list identifies the requisite features that large enterprises look for (or should look for) when investing in software products that run the core of their system.
以下列表列出了大型企业在投资运行其系统核心的软件产品时所寻找（或应该寻找）的必要功能。

- High availability: Fault tolerance when a single server goes down
- 高可用性：单台服务器宕机时的容错能力
- Disaster recovery: For when a datacenter goes down, or more likely someone digs up a network cable just outside the datacenter
- 灾难恢复：用于数据中心宕机时，或者更可能是有人在数据中心外挖断网线时
- Support: Someone to stand behind a product when it goes wrong (or it's used incorrectly!)
- 支持：当产品出错（或被错误使用！）时，有人为其提供支持
- Services: Product experts who can advise on best practices and help determine how to use a product to address new or unusual business needs
- 服务：产品专家，可以就最佳实践提供建议，并帮助确定如何使用产品来满足新的或不寻常的业务需求
- Ecosystem: Availability of partners, experienced developers, and product information — to avoid being locked into a single vendor's expensive support and services contract
- 生态系统：合作伙伴、经验丰富的开发人员和产品信息的可用性——以避免被锁定在单个供应商昂贵的支持和服务合同中

![](img/2afea990c282e97644b1fafcb6223852_37_0.png)

Many NoSQL databases are used by enterprises. Just visit the website of any of the NoSQL companies, and you'll see a list of them. But there is a difference between being used by an enterprise, and being a piece of mission-critical enterprise software.
许多NoSQL数据库被企业使用。只需访问任何NoSQL公司的网站，您就会看到它们的列表。但是，被企业使用与成为关键任务企业软件之间是有区别的。

NoSQL databases are often used as high-speed caches for web-accessible data on mission-critical systems. If one of these NoSQL systems goes down, though, you lose only a copy of the data — the mission-critical store is often an RDBMS! Seriously question enterprise case studies and references to be sure the features mentioned in the preceding list of enterprise features exist in a particular NoSQL product.
NoSQL数据库通常用作关键任务系统中Web可访问数据的高速缓存。但是，如果这些NoSQL系统之一宕机，您只会丢失一份数据副本——关键任务存储通常是RDBMS！请认真质疑企业案例研究和参考，以确保前面列出的企业功能中提到的功能存在于特定的NoSQL产品中。

NoSQL databases have come of age and are being used in major systems by some of the largest companies. As always, though, the bar needs to be constantly raised. This book is for the many people who are looking for a new way to deliver mission-critical systems, such as CIOs, software developers, and software purchasers in large enterprises.
NoSQL数据库已经成熟，并被一些最大的公司用于主要系统。然而，与往常一样，标杆需要不断提高。本书面向许多寻找交付关键任务系统新方法的人，例如大型企业中的CIO、软件开发人员和软件采购人员。

In this book, you find the downsides of particular NoSQL approaches and databases that aren't developed sufficiently to produce products of truly enterprise grade. The information in this book helps to separate propaganda from fact, which will enable you to make key architecture decisions about information technology.
在本书中，您将了解特定NoSQL方法和数据库的缺点，这些数据库开发得不够充分，无法生产出真正的企业级产品。本书中的信息有助于将宣传与事实区分开来，这将使您能够就信息技术做出关键架构决策。

Beginning with the following section (and, in fact, in the rest of this book), I talk about NoSQL in terms of the problems related to mission-critical enterprise systems and the solutions to those problems.
从下一节开始（实际上，在本书的其余部分），我将从与关键任务企业系统相关的问题及其解决方案的角度来谈论NoSQL。

## Why You Should Care about NoSQL

If you're wondering whether NoSQL is just a niche solution or an increasingly mainstream one, the answer lies in the following discussion. So, it's time to talk about recent trends and how you can use NoSQL databases over and above the traditional RDBMS approach.
如果您在想NoSQL只是一个利基解决方案还是越来越主流的解决方案，答案在于以下讨论。因此，是时候谈论最近的趋势，以及您如何超越传统的RDBMS方法使用NoSQL数据库了。

### Recent trends in IT

Since the advent of the World Wide Web and the explosion of Internet-connected devices, information sharing has dramatically increased. Details of our everyday lives are shared with friends and family, whether they're close or continents away. Much of this data is unstructured text; moreover the structures of data are constantly evolving, making it hard to quantify.
自万维网出现和联网设备激增以来，信息共享大幅增加。我们日常生活的细节与朋友和家人共享，无论他们身在何处，近在咫尺还是远在异国他乡。其中大部分数据是非结构化文本；此外，数据结构不断演变，使其难以量化。





需要跟踪的事情简直无穷无尽（例如，你无法预测网站或新闻源何时会更新，或者以什么格式更新）。

诚然，搜索引擎能帮助你找到潜在有用的信息；然而，搜索引擎是有局限的，因为它们无法分辨你搜索方式或目标的细微差别。

此外，仅仅存储、管理和利用这些信息就是一项艰巨的任务。需要的是一套能够处理当前和新兴数据问题的数据库解决方案，这又把我们带回了NoSQL、其问题和可能性。

尽管开发者社区对NoSQL数据库充满热情，但创建并推向市场的杀手级应用并不多。这些应用需要时间才能涌现——目前，NoSQL数据库正被用于解决常规方法中出现的问题。

## 常规方法的问题

在新项目的初始阶段，人们常常想：“我需要存储数据，而且我有RDBMS的企业许可协议，所以我就用它吧。”诚然，关系型数据库在过去25年中提供了巨大价值，并将继续如此。关系型数据库非常适合那些容易放入行和列的数据。我喜欢把这种数据称为*Excel数据*，任何你可以放入Microsoft Excel电子表格的东西，都可以轻松存储在RDBMS中。

然而，有些问题需要不同的方法。并非所有东西都适合放入行和列——例如，一本书具有封面、部分、章节、主标题和子标题的树形结构。同样，如果某个记录有一个字段可能包含两个或多个值怎么办？将其拆分到另一个工作表或表格中有点大材小用，并且使将数据作为单个单元进行处理变得更加困难。

还有一些场景，关系本身可以持有自己的元数据。RDBMS根本无法处理这些情况；RDBMS只是使用设计时已知的关于关系的结构来关联表中的记录。

前述每种场景都有一种NoSQL数据库类型，能够克服RDBMS针对这些数据类型的局限性：分别是键值型、列式和三元存储。有关这些NoSQL数据库类型的更多信息，请参见第2章。

许多问题的原因在于，当今主要管理的数据类型——非结构化数据——与传统应用中的数据根本不同，如下文各节所示。

## 架构重构开销

考虑一个零售网站。原始设计有一个订单和一组交付信息。如果零售商现在需要将产品打包成潜在的多个交付呢？

在关系型系统中，你现在需要花费大量时间来决定如何最好地处理这种重构。你是创建一个订单组概念，每个组与不同的交付计划相关联？还是创建一个包含交付信息的交付计划，并将其与订单项相关联？

你还必须决定如何处理历史结构。你是保持原样，也许添加一个“订单结构版本号”标志，以便你可以决定如何处理它们？

开发人员还必须重构他们所有的查询。数据库管理员必须重新制作所有视图。简而言之，这是一项庞大且昂贵的工作。

如果你改用文档NoSQL数据库，可以立即开始存储新结构。索引上的查询仍然有效，因为相同的数据存储在单个文档中，只是位于其中的其他位置。你有两套用于查看历史订单的显示逻辑，但将新视图插入应用程序比重新设计整个应用程序堆栈的数据模型要容易得多。（堆栈由数据库、业务应用层和用户界面组成。）

管理你无法控制的外部数据集的信息流也是类似的问题。考虑Twitter应用程序创建推文的多种多样的方式。信不信由你，一条简单的推文涉及大量数据，其中一些是应用程序特定的，另一些则适用于所有推文。

或者，你可能必须在同一XML架构的不同版本之间存储和管理XML文档。这仍然是一个多样性问题。你可能需要同时支持两种结构。这是金融服务、保险和公共部门（包括图书馆的联邦政府元数据目录）以及信息共享存储库中的常见情况。

在金融服务领域，FpML是一种广泛用于管理交易的XML文档格式。一些交易，尤其是衍生品市场的交易，持续数周或数月，并涉及许多机构。每家银行都使用其自己的特定版本的FpML，带有其自定义标签。

零售保险也是如此。每家保险公司都有自己的字段和条款，或其子集，即使它遵循相同的标准，例如ACORD保险标准组织的标准。

NoSQL数据库的架构无关（或读时架构）功能正是在此处大显身手——能够处理任何形式的数据。如果上述句子让你感到耳熟，我强烈建议你评估NoSQL解决方案来管理你的数据。

## 非结构化数据爆炸

我最初在FileNet（一家现已成为IBM一部分的企业内容管理公司）从事销售工程工作。当时，一项调查让我印象深刻，该调查得出结论：80%的组织数据本质上是非结构化的，并且这一比例还在增加。九年后的今天，这一统计数据仍在使用，尽管比例现在肯定更高。从那以后我遇到的许多组织仍然没有以整体连贯的方式安排他们的数据，以回答跨越整个组织的复杂问题。

组织越来越关注使用公开可用的数据以及自己的数据来获得更大的业务洞察——例如，使用政府发布的开放数据来发现疾病模式、研究疾病爆发，或挖掘Twitter以了解特定产品的接受程度。

无论动机如何，都需要汇集各种数据（其中大部分是非结构化的），并使用它来回答业务问题。这些数据中的大部分存储在纯文本字段中。从推文到医疗记录，让计算机评估文本中什么是重要的，这真的非常非常困难。

存储这些数据并发现相关信息也存在问题。数据库通过索引评估查询。搜索引擎也是如此。在NoSQL中，数据库在哪里结束、搜索引擎在哪里开始之间的界限越来越模糊。这使得非结构化信息能够以与更常规（尽管变化迅速）的信息相同的方式进行管理。甚至可以构建存储的搜索，用于在非结构化数据中触发实体提取和实体丰富活动。

考虑一个人在推特上发推讨论产品。你可能有一份产品列表、一份医疗问题列表和一份正面及负面短语列表。能够编写“如果新推文提到布洛芬，则将其标记为药物”，这使你可以看到特定药物的使用频率，或者指定你只想查看提到药物布洛芬的记录。这个过程称为实体提取。

同样，如果提到“非常酷”这一观点，你会将其标记为带有正面或负面属性的观点。标记数据然后添加额外信息称为实体丰富。

实体丰富是在NoSQL数据库和搜索警报技术结合使用时的常见模式（有关此主题的更多信息，请参见第3章和第16章）。

## 稀疏数据问题

如我所述，关系型数据库可能会遭受稀疏数据问题——即列可能有特定值，但通常列是空白的。

考虑一个联系人管理系统，它可能有家庭电话、手机、Twitter ID、电子邮件和其他联系字段。如果你的手机和我的一样，你可能只有一两个字段存在。

使用RDBMS要求将空值放入未使用的列中。潜在地，可能有200个不同的字段，99%都是空白空值。

然而，RDBMS仍会为这些列分配磁盘空间，因为它们在未来编辑联系人数据后可能会有值。这是巨大的资源浪费。在结果集中通过SQL检索198个空值也是低效的。

NoSQL数据库旨在绕过此问题。它们仅存储和索引客户端应用程序提供的内容。不存储空值，也没有先前分配但未使用的存储空间。你只需存储你需要使用的内容。

## 动态变化的关系

你可能会随时间发现事实和关系。考虑LinkedIn，某人可能是二级联系人（朋友的朋友）。你意识到你认识此人，因此通过在应用程序中插入单个事实或关系，将她添加为一级关系。

你可以进一步定义这些关系的子类，例如共事过、朋友或已婚。你甚至可以为这些关系添加元数据，例如“认识以来”日期。





关系型数据库在动态管理这些事物方面并不擅长。当然，你可以对上述关系进行建模，但如果你在原始系统设计时未曾考虑过，却发现或推断出实体或主体之间存在一种新的关系类别，该怎么办？

使用RDBMS来处理这个问题，将需要不断增加的多对多关系和关联表的风暴，每种关系类别一张表模式。这种方法很难跟上和维护。

复杂关系的另一个方面在于查询端。如果你想了解某人三度分隔内的所有人，该怎么办？这是LinkedIn上的常见统计数据。

光是写SQL就让人头疼。“返回所有与Person1相关的人，或者与与Person1相关的Person2有关系的人，或者与与与Person1相关的Person4相关的Person3有关系的人。哦，而且请确保没有重复，好吗？”哎呀！

这些同一张表引用自身的自关联查询，在RDBMS中构建查询非常困难，且通常运行效率低下。

三元组和图存储NoSQL数据库在设计时就考虑了动态变化的关系。它们专门使用更简单的数据模型，但在大规模下能确保这些问题能快速得到回答。

## 全球分发与访问

我们生活在一个互联的世界，但这些互联并不拥有无限带宽，甚至无法保证连接性。要在跨洲提供全球高性能服务，需要一定量的数据复制。例如，来自威斯康星州某人的一条推文可能会导致在爱尔兰或新西兰写入缓存副本。这是为了让全球读取性能更好。

许多NoSQL数据库提供智能地将信息复制到分布式服务器的功能，以提供此服务。这通常在数据库级别内置，包括管理设置和API，可根据您的特定需求进行调整。不过，很多时候，这种复制要求全球副本对整体数据可能有稍微过时的视图。这种方法称为*最终一致性模型*，这意味着如果某人刚在威斯康星州发了一条推文，你无法保证新加坡的人能看到该人的所有推文。

对于推文来说，这种延迟时间没问题。对于数十亿美元的金融交易，则不然。需要小心管理这一点（有关关键任务问题的更多信息，请参见第3章）。

## NoSQL的优势与注意事项

NoSQL不仅仅是敏捷Web开发者眼中的宠儿。使用NoSQL数据库解决方案可以实现真正的商业价值。

NoSQL供应商高度关注开发的易用性。只有当开发团队将其视为一种更低成本的替代方案时，技术才能被快速采用。这种观点导致开发流程更加精简，或者更快地解决传统棘手的问题，如本章中提到的传统方法中的那些问题。

较低的总拥有成本（TCO）始终是首席信息官的最爱。能够使用通用硬件并快速推出新服务和功能是NoSQL实现的核心特征。与关系型DBMS相比，NoSQL更能快速轻松地进行迭代改进，这要归功于模式不可知性。

不过，这不仅仅关乎降低成本或让开发者的生活更轻松。应用NoSQL方法可以解决一整套新的数据类型和信息管理问题。

希望本章已经引起了您的兴趣，不仅想了解NoSQL适合做什么，还想了解这些功能在不同NoSQL数据库中是如何提供的。

## 第2章

## NoSQL数据库设计与术语

### 本章内容

- 识别和处理不同类型的数据
- 描述NoSQL及其术语
- 封装可用的一致性选项范围
- 集成相关技术

新的数据管理挑战催生了一种新的数据库技术——NoSQL。NoSQL针对特定查询以及数据如何添加到其中进行了调优。

这种速度在其他方面带来了权衡，包括确保数据一致性——即，刚刚添加或更新的数据可能不会立即对所有用户可用。在决定部署NoSQL解决方案时，了解在哪里应该和不应该应用一致性非常重要。

现代计算机系统并非孤立存在；它们总是在与某人或某物通信。NoSQL数据库通常与特定的互补计算机软件配对，从搜索引擎到语义Web技术和Hadoop。利用这些技术可以使NoSQL的部署更加高效和有用。

## 管理不同数据类型

我喜欢用列表思考。在描述某事物时，我会列出其属性及其属性值。在描述一组对象时，我会使用一个表格，每行对应一个对象，每列对应一个属性。您可能也做类似的事情，例如，使用Microsoft Excel或类似程序来存储一组对象的重要信息。

有时，这些属性中的一些与其他对象相关。也许您在个人理财表中有一组下拉列表，例如“费用类型”。这个“费用类型”下拉列表在名为“参考”的另一个工作表中定义。因此，这种链接代表了两个工作表或表格之间的关系。

关系型数据库管理系统（RDBMS）在20世纪70年代引入，用于处理这种特定类型的数据。如今，RDBMS支撑着大多数组织的应用程序。此类系统的示例包括客户关系管理（CRM）系统，用于存储潜在客户、客户、产品和销售的详细信息；以及银行系统，其中包含银行账户上的交易列表。

NoSQL数据库不局限于行和列的方法。它们旨在处理大量多样的数据，包括随时间变化结构且其相互关系尚未知晓的数据。

NoSQL数据库有四种核心类型——每种类型对应数据库预期要管理的一种数据类型：

- **列式**：对传统表结构的扩展。支持可变的列集（列族），并针对列范围操作（如计数、求和和平均值）进行了优化。
- **键值**：一种非常简单的结构。一组命名的键及其值，通常是一段未经解释的数据。有时，这个简单的值实际上可能是JSON或二进制文档。
- **三元组**：由三个元素表示的单个事实：
  - 您正在描述的主体
  - 其属性或与另一个主体关系的名称
  - 值——要么是内在值（如整数），要么是另一个主体的唯一ID（如果是关系）

例如，Adam喜欢奶酪。Adam是主体，likes是谓语，Cheese是宾语。

- **文档**：XML、JSON、文本或二进制blob。任何树状结构都可以表示为XML或JSON文档，包括包含送货地址、账单详情以及产品和数量列表的订单等内容。

一些文档NoSQL数据库还支持存储关于文档的单独属性列表（或文档）。

大多数数据问题都可以用上述数据结构来描述。事实上，几乎所有曾经编写的计算机程序都属于这些类别。因此，了解如何最佳地存储、检索和查询这些数据非常重要。

好消息是，现在有一组数据库可以正确管理每种不同类型的数据，因此您不必将数据碎片化到固定的关系模式中（这里的碎片化是指将复杂的数据结构转换为带有关系的简单类Excel表格结构，这似乎一直是错误的做法）。我不喜欢仅为了存储和检索数据而编写管道代码——尽管我父亲是个水管工！

除了上述NoSQL数据类型之外，还有两项值得提及的发展：

- 搜索引擎：如果您存储的信息具有可变结构或大量文本，您需要一种跨结构的通用方法来查找相关信息，搜索引擎提供了这种方法。
- 混合NoSQL数据库：这些数据库在同一产品中混合了多种NoSQL数据库类型的核心功能——例如键值、文档和三元组存储。

几种搜索引擎和混合数据库应用了NoSQL产品中存在的一般主题——即，允许可变数据类型，并在通用硬件上水平可扩展。由于搜索引擎和混合NoSQL数据库的内部设计相似且互补，我将它们纳入本书中。（有关我不涵盖的内容的信息，请参见即将推出的侧边栏，名字您猜到了，“我不涵盖的内容”。）





## 我未涵盖的内容

Because the NoSQL world is awash with a range of products, I had to carefully select which products to include and which to exclude. Conversely, I wanted to provide more content than you might find in other NoSQL books. I mention several products in each type of NoSQL database and complementary technologies. I had to draw the line somewhere, though, so here’s what I’m not covering, and why:

由于NoSQL世界中产品众多，我不得不仔细甄选哪些产品应纳入本书，哪些应排除。相反，我希望提供的内容比其他NoSQL图书更丰富。我在每种NoSQL数据库类型及互补技术中都提及了多种产品。不过，我必须在某处划清界限，因此以下是我未涵盖的内容及原因：

- **In-memory and flash databases:** Some great advances have been made in real-time online transaction processing (OLTP) and analytics using in-memory databases. In-memory databases are very specialized and are targeted to particular problem domains. I have, though, mentioned NoSQL databases that take advantage of flash or memory caching to aid real-time analytics.

- **内存和闪存数据库：** 使用内存数据库在实时在线事务处理（OLTP）和分析方面取得了一些重大进展。内存数据库非常专业，针对特定问题领域。不过，我提及了利用闪存或内存缓存来辅助实时分析的NoSQL数据库。

- **Complex proprietary stacks:** Large multinational vendors may be inclined to think they have a solution that fits in this book. Typically, this solution involves integrating multiple products. I want to cover NoSQL databases that provide a platform, not technical jigsaw pieces that you have to cobble together to provide similar functionality, which is why these guys aren’t included. I do mention single-product commercial NoSQL software such as Oracle NoSQL, MarkLogic, Microsoft’s Document DB, and IBM Cloudant, though.

- **复杂的专有技术栈：** 大型跨国供应商可能倾向于认为他们有适合本书的解决方案。通常，这种解决方案涉及集成多种产品。我想涵盖的是提供平台的NoSQL数据库，而不是你必须拼凑在一起以提供类似功能的技术拼图碎片，这就是为什么这些产品未被纳入的原因。不过，我确实提及了单产品商业NoSQL软件，例如Oracle NoSQL、MarkLogic、Microsoft的Document DB和IBM Cloudant。

- **NewSQL:** This is a new database access paradigm. It applies the software design lessons of NoSQL to RDBMSs, creating a new breed of products, which is a great idea, but fundamentally these products still use traditional relational math and structures, which is why they aren’t included. Hopefully, someone will write a For Dummies book about these new databases!

- **NewSQL：** 这是一种新的数据库访问范式。它将NoSQL的软件设计经验应用于RDBMS，创造出一种新型产品，这是个好主意，但从根本上说，这些产品仍然使用传统的关系数学和结构，这就是为什么它们未被纳入的原因。希望有人能为这些新数据库写一本《傻瓜书》！

- **Every possible NoSQL database out there:** Finally, there are just too many. I picked the ones you’re most likely to come across or that I believe provide the most promise for solving mission-critical enterprise problems. I do mention the key differences among many products in each NoSQL category, but I concentrate on one or two real-world examples for each to show their business value.

- **市面上所有可能的NoSQL数据库：** 最后，这类数据库实在太多了。我挑选了你最可能接触到的，或者我认为最有希望解决关键企业问题的数据库。我确实提及了每个NoSQL类别中许多产品的关键差异，但我专注于每个类别的一两个真实案例，以展示其商业价值。

## Columnar
## 列式存储

Column stores are similar at first appearance to traditional relational DBMS. The concepts of rows and columns are still there. You also define column families before loading data into the database, meaning that the structure of data must be known in advance.

列式数据库在初看时与传统关系型DBMS相似。行和列的概念仍然存在。你还需要在将数据加载到数据库之前定义列族，这意味着数据结构必须事先已知。

However, column stores organize data differently than relational databases do. Instead of storing data in a row for fast access, data is organized for fast column operations. This column-centric view makes column stores ideal for running aggregate functions or for looking up records that match multiple columns.

然而，列式数据库组织数据的方式与关系型数据库不同。它不是为了快速访问而将数据存储在行中，而是为了快速列操作而组织数据。这种以列为中心的视角使列式数据库非常适合运行聚合函数或查找匹配多个列的记录。

Aggregate functions are data combinations or analysis functions. They can be as simple as counting the number of results, summing them, or calculating their mean average. They could be more complex, though — for example, returning a complex value describing an overarching range of time.

聚合函数是数据组合或分析函数。它们可以简单到计算结果数量、求和或计算平均值。不过，它们也可能更复杂——例如，返回描述一个总体时间范围的复杂值。

Column stores are also sometimes referred to as Big Tables or Big Table clones, reflecting their common ancestor, Google's Bigtable.

列式数据库有时也被称为Big Tables或Big Table克隆体，反映了它们共同的祖先——Google的Bigtable。

Perhaps the key difference between column stores and a traditional RDBMS is that, in a column store, each record (think row in an RDBMS) doesn't require a single value per column. Instead, it's possible to model column families. A single record may consist of an ID field, a column family for "customer" information, and another column family for "order item" information.

也许列式数据库与传统RDBMS之间的关键区别在于，在列式数据库中，每条记录（可以把它看作RDBMS中的行）不需要每个列都有一个单一值。相反，可以对列族进行建模。单条记录可能由一个ID字段、一个用于“客户”信息的列族以及另一个用于“订单项”信息的列族组成。

Each one of these column families consists of several fields. One of these column families may have multiple "rows" in its own right. Order item information, for example, has multiple rows — one for each line item. These rows will contain data such as item ID, quantity, and unit price.

这些列族中的每一个都包含多个字段。其中某个列族本身可能有多个“行”。例如，订单项信息有多个行——每个行项对应一行。这些行将包含物品ID、数量和单价等数据。

A key benefit of a column store over an RDBMS is that column stores don't require fields to always be present and don't require a blank padding null value like an RDBMS does. This feature prevents the sparse data problem I mentioned in Chapter 1, preserving disk space. An example of a variable and sparse data set is shown in Figure 2-1.

列式数据库相对于RDBMS的一个关键优势是，列式数据库不要求字段始终存在，也不需要像RDBMS那样填充空白null值。这一特性防止了我在第1章中提到的稀疏数据问题，从而节省磁盘空间。图2-1展示了一个可变且稀疏的数据集示例。

![](img/2afea990c282e97644b1fafcb6223852_48_0.png)

![](img/2afea990c282e97644b1fafcb6223852_48_1.png)

Figure 2-1: Column families at work.

图2-1：列族的工作原理。

The great thing about column stores is that you can retrieve all related information using a single record ID, rather than using the complex Structured Query Language (SQL) join as in an RDBMS. Doing so does require a little upfront modeling and data analysis, though.

列式数据库的妙处在于，你可以使用单个记录ID检索所有相关信息，而不是像在RDBMS中那样使用复杂的结构化查询语言（SQL）连接。不过，这样做需要一些前期建模和数据分析。

In the example in Figure 2-1, I can retrieve all order information by selecting a single column store row, which means the developer doesn't need to be aware of the exact complex join syntax of a query in a column store, unlike they would have to be using complex SQL joins in an RDBMS.

在图2-1的示例中，我可以通过选择单个列式数据库行来检索所有订单信息，这意味着开发人员不需要知道列式数据库中查询的确切复杂连接语法，而这在使用RDBMS中的复杂SQL连接时却是必须的。

So, for complex and variable relational data structures, a column store may be more efficient in storage and less error prone in development than its RDBMS ancestors.

因此，对于复杂且可变的关系型数据结构，列式数据库在存储上可能比其RDBMS前身更高效，在开发上也更不容易出错。

Note that, in my item column family, each item's ID is represented within the key, and the value is the quantity ordered. This setup allows for fast lookup of all orders containing this item ID. You can find more on structuring your data for fast lookup in Chapters 9 and 10.

请注意，在我的物品列族中，每个物品的ID都包含在键中，值是订购的数量。这种设置允许快速查找包含此物品ID的所有订单。有关如何为快速查找构建数据的更多信息，请参阅第9章和第10章。

![](img/2afea990c282e97644b1fafcb6223852_49_0.png)

If you know the data fields involved up front and need to quickly retrieve related data together as a single record, then consider a column store.

如果你事先知道涉及的数据字段，并且需要快速将相关数据作为单个记录一起检索，那么请考虑使用列式数据库。

## Key-value stores
## 键值存储

Key-value stores also have a record with an ID field — the key in key-value stores — and a set of data. This data can be one of the following:

键值存储也有一个带有ID字段的记录——即键值存储中的键——以及一组数据。这些数据可以是以下之一：

- An arbitrary piece of data that the application developer interprets (as opposed to the database)
- Any set of name-value pairs (called bins)

- 应用程序开发人员自行解释的任意数据（与数据库相反）
- 任意一组名称-值对（称为bins）

![](img/2afea990c282e97644b1fafcb6223852_49_1.png)

Think of it as a shared mailbox in an apartment building. All you see from the outside is a set of numbered holes. Using a key, you access whatever is in the mailbox. After looking at the mail, you decide what to do with it (probably just throw it away, if it's junk like most of my mail).

可以把它想象成公寓楼里的共享邮箱。从外面看，你只看到一组带编号的孔洞。使用键，你可以访问邮箱里的任何东西。查看邮件后，你决定如何处理它（如果是垃圾邮件，就像我的大多数邮件一样，可能直接扔掉）。

In this way, key-value stores are similar to column stores in that it's possible to store varying data structures in the same logical record set. Key-value stores are the simplest type of storage in the NoSQL world — you're just storing keys for the data you provide.

从这个意义上说，键值存储与列式存储相似，因为可以在同一逻辑记录集中存储不同的数据结构。键值存储是NoSQL世界中最简单的存储类型——你只是为所提供的数据存储键。

Some key-value stores support typing (such as integers, strings, and Booleans) and more complex structures for values (such as maps and lists). This setup aids developers because they don't have to hand-code or decode string data held in a key-value store.

一些键值存储支持类型（例如整数、字符串和布尔值）以及更复杂的值结构（例如映射和列表）。这种设置有助于开发人员，因为他们不必手动编码或解码存储在键值存储中的字符串数据。

In computer science, a “list” is zero or more data values. These values may or may not be stored in a sorted representation that allows for fast match processing.

在计算机科学中，“列表”是零个或多个数据值。这些值可能以允许快速匹配处理的排序表示形式存储，也可能不是。

Maps are a simple type of key-value storage. A unique key in a map has a single arbitrary value associated with it. The value could be a list of another map. So, it’s possible to store tree structures within key-value stores, if you’re willing to do the data processing yourself.

映射是一种简单的键值存储类型。映射中的唯一键与一个任意值相关联。该值可以是另一个映射的列表。因此，如果你愿意自行进行数据处理，就可以在键值存储中存储树结构。

If you have numerous maps in your key-value store, consider a document store instead, which will likely minimize the amount of code required to operate on your data and make search and retrieval easier.

如果你的键值存储中有大量映射，请考虑改用文档存储，这可能会最大限度地减少操作数据所需的代码量，并使搜索和检索更加容易。

Key-value stores are optimized for speed of ingestion and retrieval. If you need very high ingest speed on a limited numbers of nodes and can afford to sacrifice complex ad hoc query support, then a key-value store may be for you.

键值存储针对摄入和检索速度进行了优化。如果你需要在有限数量的节点上实现非常高的摄入速度，并且可以牺牲复杂的临时查询支持，那么键值存储可能适合你。

## Triple and graph stores
## 三元组和图存储

Although it’s just now becoming prominent, the concept of triples has been around since 1998, thanks to the World Wide Web Consortium (W3C) and Sir Tim Berners-Lee (one of my British heroes).

尽管三元组概念直到最近才变得突出，但它自1998年以来就已存在，要归功于万维网联盟（W3C）和蒂姆·伯纳斯-李爵士（我的英国英雄之一）。

Before reading this book you may not have heard of triple (or graph) stores, but if you’re experienced with LinkedIn or Facebook, you’re probably familiar with the term social graph.

在阅读本书之前，你可能没有听说过三元组（或图）存储，但如果你熟悉LinkedIn或Facebook，那么你可能对“社交图”这一术语很熟悉。

Under the hood of these approaches is a simple concept: every fact (or more correctly, assertion) is described as a triple of subject, predicate, and object:

这些方法背后的简单概念是：每个事实（或者更准确地说，断言）都被描述为主语、谓语和宾语的三元组：

- A subject is the thing you’re describing. It has a unique ID called an IRI. It may also have a type, which could be a physical object (like a person) or a concept (like a meeting).
- A predicate is the property or relationship belonging to the subject. This again is a unique IRI that is used for all subjects with this property.
- An object is the intrinsic value of a property (such as integer or Boolean, text) or another subject IRI for the target of a relationship.

- 主语是你描述的事物。它有一个称为IRI的唯一ID。它还可能有一个类型，可以是物理对象（如人）或概念（如会议）。
- 谓语是属于主语的属性或关系。这同样是一个唯一的IRI，用于所有具有此属性的主语。
- 宾语是属性的固有值（例如整数或布尔值、文本）或关系目标的另一个主语IRI。

Figure 2-2 illustrates a single subject, predicate, object triple.

图2-2说明了单个主语、谓语、宾语三元组。

Therefore, Adam likes Cheese is a triple. You can model this data more descriptively, as shown here:

因此，Adam likes Cheese是一个三元组。你可以更具描述性地对该数据进行建模，如下所示：



![](img/2afea990c282e97644b1fafcb6223852_51_0.png)

```
AdamFowler is_a Person
AdamFowler likes Cheese
Cheese is a Foodstuff
```

不过，更准确地说，此类三元组信息是以 Turtle 等格式传递完整 IRI 信息的，如下所示：

```
<http://www.mydomain.org/people#AdamFowler> a <http://www.mydomain.org/rdf/types#Person>.
<http://www.mydomain.org/people#AdamFowler> <http://www.mydomain.org/predicates#likes> <http://www.mydomain.org/foodstuffs#Cheese>.
<http://www.mydomain.org/foodstuffs#Cheese> a <http://www.mydomain.org/rdf/types#Foodstuff>.
```

完整的 Turtle 示例展示了在单一信息域中针对 RDF 类型、人物、关系和食品的 URL 的一组模式。单一信息域被称为本体。多个本体可以在同一个三元组存储中共存。

甚至有可能同一主体拥有多个 IRI，通过 sameAs 三元组断言两个主体是等价的。

你可以快速将这个简单的数据结构构建成一个事实网络，在计算机科学中这被称为有向图。我可能是 Jon Williams 的 friend_of 或 Wendy Fowler 的 married_to。Wendy Fowler 与 Jon Williams 之间可能存在 knows 关系，也可能不存在。

这些有向图可以包含复杂且不断变化的关系网络，即三元组。能够高效地存储和查询它们，无论是独立使用还是作为更大型多结构应用程序的一部分，对于解决特定的数据存储和分析问题都非常有用。

图 2-3 展示了一个复杂的相互关联事实网络示例。

在这本书中，我关注三元组存储而非图存储。我认为图存储是三元组存储的一个子集，针对关系查询进行了优化，而不仅仅是针对单个断言（即事实）本身。

图 2-3：
跨不同本体的相互关联事实网络。

![](img/2afea990c282e97644b1fafcb6223852_52_0.png)

图数学复杂且专业，在所有需要存储三元组的场景中可能都不需要。贯穿全书，我会指出差异重要的地方。支持的查询类型也会影响图存储的设计，我将在第 19 章中讨论。

![](img/2afea990c282e97644b1fafcb6223852_53_0.png)

如果需要存储事实、动态变化的关系或来源信息，则应考虑三元组存储。如果需要了解图的统计信息（例如两个主体之间有多少个分离度，或一个人有多少个三级社交连接），则应考虑图存储。

## Document

文档数据库有时被称为聚合数据库，因为它们倾向于存储将信息组合在单个逻辑单元（即聚合）中的文档。你可能有一个文档，其中包含 TV 剧集、系列、频道、品牌以及排期和可用性信息，这是你在搜索在线电视追赶服务时期望看到的全部结果数据。

使用数据库从单个文档中检索所有信息更加容易（无需像 RDBMS 那样进行复杂的连接），对应用程序来说也更合乎逻辑（代码更少复杂）。

世界上充斥着大量文档。文档很重要，因为它们通常是为高价值目的而创建的。不幸的是，其中许多是税务文件和账单，但这完全不受我的控制。我只是帮助组织管理这些东西！

广义上讲，文档是任何非结构化或树状结构的信息片段。它可以是食谱（显然是芝士蛋糕）、金融服务交易、PowerPoint 文件、PDF、纯文本，或 JSON 或 XML 文档。

![](img/2afea990c282e97644b1fafcb6223852_53_1.png)

尽管在线商店的订单及相关配送和付款地址和订单项可以被视为树状结构，但你可能反而希望为这些数据使用列存储。这是因为数据结构是预先已知的，且不太可能发生变化，而且你可能希望对其执行列操作。大多数情况下，列存储更适合此类数据。

某些 NoSQL 数据库兼得两者之长——提供多结构文档存储和快速字段（列）操作（有关异构数据管理的详细信息，请参见本章中的“混合 NoSQL 数据库”部分）。

这使得文档数据库有点像“全能选手”。有趣的是，由于其树状特性，高效的文档存储也能够存储更简单的数据结构。

例如，表可以建模为非常扁平的 XML 文档——即只有一组元素且没有子元素层次结构的文档。一组三元组（又称子图）也可以存储在单个文档中，或跨文档存储。这样做的实用性当然取决于支持的索引和查询机制。如果无法查询，在文档中存储三元组就没有意义。

## Search engines

将搜索引擎列入本章可能看起来很奇怪，但当今许多搜索引擎使用的架构与 NoSQL 数据库非常相似。它们的索引和查询处理高度分布式。许多搜索引擎甚至能够自行充当键值存储或文档存储。

NoSQL 数据库常用于存储非结构化数据、文档，或可能以多种结构存储的数据，例如社交媒体帖子或网页。此类索引数据的结构差异很大。

此外，当系统管理员或开发人员经常无法控制数据结构时，文档数据库非常合适。这种情况在出版行业很常见，一个商店会从许多出版商那里接收新书及其元数据的数据流。

尽管出版商对文档使用类似的标准（如 PDF 和 ePub），对元数据使用 ONIX XML 文件，但他们生成文档的方式略有不同。因此，数据的一致处理很困难，出版是文档数据库的一个绝佳用例。

国防和情报领域也存在类似问题。一个机构可能会从盟友或恐怖分子的硬盘中接收各种格式的数据。等待六个月来开发修订后的关系数据库架构以处理新类型的目标是不可行的！这就是文档 NoSQL 数据库可以发挥作用的地方。

在单个数据库中存储多种结构需要一种方式来对所有内容提供标准查询机制。搜索引擎非常适合此目的。请将搜索视为 NoSQL 文档数据库非结构化数据管理的关键需求。

![](img/2afea990c282e97644b1fafcb6223852_54_0.png)

搜索技术与传统的查询数据库接口技术不同。SQL 不是搜索技术；它是一种查询语言。搜索处理不完全匹配和相关性评分，而查询处理布尔精确匹配逻辑（即，查询的所有结果都同样相关）。

## Hybrid NoSQL databases

考虑到 NoSQL 数据库管理的数据类型范围，如果你认为需要三个不同的数据库来管理所有数据，那是可以理解的。但是，尽管每个 NoSQL 数据库都有其核心受众，但有几个可以用于管理前面提到的两种或多种数据结构。有些甚至在此核心全数据平台之上提供搜索功能。

![](img/2afea990c282e97644b1fafcb6223852_55_0.png)

关系圈中最近的一个说法是，NoSQL 数据库无法管理一系列 NoSQL 数据类型。贯穿全书，我解释了每种 NoSQL 数据库的核心功能。利用这些信息来区分供应商的声明与事实。

混合数据库可以轻松处理文档和键值存储需求，同时还允许快速聚合操作，其工作方式类似于列存储。通常，这是通过使用搜索引擎术语索引来实现的，而不是在数据库架构设计本身的表列中使用表格字段索引。

不过，所提供的功能通常与列存储相同。因此，这些产品涵盖了前面提到的三种或四种类型：键值存储、文档存储、列存储，以及搜索引擎。

许多数据库正朝着这个方向发展。在第 7 部分，我将重点介绍走在前列的数据库。

## Available NoSQL products

据我最后一次统计，NoSQL 领域有分析师描述的 250 多个数据库。由于数量太多（加上本书的页数限制，以及重复性劳损的风险），我只能选取其中少数几个。以下是提供 NoSQL 数据库的领先产品的精简列表：

- 列式：DataStax, Apache Cassandra, HBase, Apache Accumulo, Hypertable
- 键值：Basho Riak, Redis, Voldemort, Aerospike, Oracle NoSQL
- 三元组/图：Neo4j, Ontotext’s GraphDB (formerly OWLIM), MarkLogic, OrientDB, AllegroGraph, YarcData
- 文档：MongoDB, MarkLogic, CouchDB, FoundationDB, IBM Cloudant, Couchbase





- 搜索引擎：Apache Solr, Elasticsearch, MarkLogic

- 混合：OrientDB, MarkLogic, ArangoDB

在第二部分至第七部分中，我将逐一介绍每种 NoSQL 数据库类型，描述每种选项的关键独特功能，并详细评测每种类型的一个产品。

## 描述 NoSQL

如果你在学校学习过数据库，可能已经被灌输了关系式思维。对大多数人说 *数据库*，他们会想到 *关系数据库管理系统*。这是很自然的，因为在过去 30 年里，RDBMS 一直占据主导地位。

理解 NoSQL 可能有点困难，但本书的编写旨在使其尽可能容易。

![](img/2afea990c282e97644b1fafcb6223852_56_0.png)

为了帮助你在这段旅程中前进，我想介绍一些在后续章节中常见的关键术语，以及它们在应用于 NoSQL 数据库时的含义。

### 数据库构建

- 数据库：一个单一的逻辑单元，可能分布在多台机器上，数据可以添加到其中，并可以查询其包含的数据。

关系术语 *表空间* 也可应用于 NoSQL 数据库或集合。

- 数据农场：RDBMS 术语，指存储在托管机器集群中的一组只读副本集。

在 RDBMS 中，这些通常不能在不停机的情况下添加机器。在 NoSQL 集群中，希望能够快速扩展。

- 分区：一组数据，为了处理效率而存储在单个节点上，或者为了进行复制。

也可用于查询，在这种情况下，它可以被视为一个集合。

### 数据库结构

- 集合：一组记录（通常是文档）的集合，被归类在一起。这不是基于记录集内的某个属性，而是基于其元数据。将记录分配给集合通常在创建或更新时完成。

- 模式：在 RDBMS 以及一定程度上在列存储中。数据结构必须在加载任何数据之前在数据库中配置。

在文档数据库中，虽然可以存储任何结构，但有时通过强制执行模式（例如 XML Schema Definition）来限制结构会更好。不过，NoSQL 通常被视为无模式，或支持可变模式。

### 记录

- 记录：所描述的特定数据库中数据表示的单个原子单元。

在 RDBMS 中，这将是一行，在列存储中也是如此。这也可以是键值存储中的一个值、文档存储中的一个文档，或三元存储中的一个主语（而非三元组）。

- 行：RDBMS 或列存储中记录的原子单元。

可以建模为文档存储中的一个元素，或作为键值存储中的一个映射。

- 字段：记录中的单个字段。RDBMS 中的一个列。

可能不存在于所有记录中，但当存在时应为相同的类型或结构。

- 表：单一记录类。在 Bigtable 中，它们也称为表。在三元存储中，它们可能被称为主语 RDF 类型或命名图，具体取决于上下文。在文档存储中，它们可能是集合。我使用“记录类型”来泛指这一概念。

### 记录关联

- 主键：特定表中保证唯一的值，可用于始终引用记录。键值存储中的键、文档存储中的 URI，或三元或图存储中的 IRI。

- 外键：一个数据值，指示记录与不同表或记录集中的记录相关。与相关表中的主键具有相同的值。

- 关系：一个链接，或图论中的边，指示两个记录具有语义链接。关系可以在同一表或不同表中的两个记录之间。

在 RDBMS 中，通常是其他表，而在三元存储中，通常关联相同类型的主语（例如社交图中的人物）。一些数据库（主要是图存储）支持向关系添加元数据。

### 存储组织

- 服务器：集群中的单个计算机节点。通常运行数据库服务器代码的单个实例。

- 集群：在同一数据中心内一起管理的服务器物理分组，以提供单一服务。可能将其数据库复制到其他数据中心的集群。

- 范式：RDBMS 中数据规范化或最小化重复的方法。

NoSQL 数据库通常会导致非规范化的数据结构，以提供更快的查询或数据访问。

### 复制技术

- 磁盘复制：单个集群中节点之间数据的透明复制，以在单个节点故障时提供高可用性弹性。

- 数据库复制：不同集群中数据库之间的复制。按更新顺序从一个集群复制所有数据到另一个集群。始终是单向的。

- 灵活复制：提供应用程序控制的不同集群中数据库之间的数据复制。更新可能不会以应用到第一个数据库时的相同顺序到达。通常涉及一些自定义处理，例如对要发送的下一批数据更新进行优先级排序。在具有适当的更新冲突解决代码的情况下，可以是双向的。

### 搜索工具

- 索引：特定记录中存在的值的有序列表。

- 反向索引：值（术语）的有序列表，以及使用这些术语的记录的主键列表。

在内存中缓存时，可提供高效的非结构化文本搜索以及快速的聚合函数和排序。

- 查询：一组条件，结果是与查询完全匹配的记录列表，按特定字段值的顺序返回。

- 搜索：一组条件，结果是与查询匹配的按相关性排序的列表。

搜索条件可能不要求完全匹配，而是返回一个按匹配与条件的接近程度加权的相关性计算。当你执行搜索时，Google 所做的就是如此。

## 应用一致性方法

数据库的一致性属性意味着，一旦数据成功写入数据库，随后的查询就能访问数据并获得数据的一致视图。在实践中，这意味着如果你将记录写入数据库，然后立即请求该记录，你保证能看到它。这对于 Amazon 订单和银行转账等事务特别有用。

不过，一致性是一个滑动尺度，也是一个过于深奥、无法在此详述的主题。然而，在 NoSQL 世界中，一致性通常分为两大阵营：

- ACID 一致性（ACID 代表原子性、一致性、隔离性、持久性）：ACID 意味着一旦数据写入，读取即具有完全一致性。

- 最终一致性（BASE）：BASE 意味着一旦数据写入，最终将出现以供读取。

那些认为数据库不需要强一致性的人与那些认为绝对需要强一致性的人之间一直在进行一场战斗（将 people 翻译为 NoSQL 公司的市场部！）。

现实介于两者之间。某人的 Facebook 帖子五分钟内不被所有朋友看到，这重要吗？不，可能不重要。不过，如果将“Facebook 帖子”改为“数十亿美元的金融交易”，你的态度就会迅速改变！你选择哪种一致性方法取决于具体情况。不过，根据我的经验，在关键任务型企业系统场景中，强一致性始终是首选。

当你读完本书，我希望你带走的一点是最终一致性（BASE）与强一致性（ACID）之间的区别，我将在下一部分介绍。

![](img/2afea990c282e97644b1fafcb6223852_59_0.png)

### ACID

ACID 是事务系统的一组通用原则，不仅仅与关系系统相关，甚至不仅限于数据库，因此非常值得了解。ACID 基本上意味着，“此数据库具有防止数据损坏或丢失的设施”，而并非所有数据库都提供此功能。事实上，绝大多数 NoSQL 数据库不提供 ACID 保证。





FoundationDB、MarkLogic 和 Neo4j 是显著的例外。一些 NoSQL 数据库提供一种称为“检查并设置”的较低级别保证，用于验证是否有其他人在允许事务完成之前修改了文档。这种行为通常受到限制，因为它倾向于在单条记录基础上实现。

MongoDB 是一个提供“检查并设置”功能的显著数据库。使用 MongoDB 时，在更新期间可以锁定整个节点的数据，从而阻止所有读取和所有写入操作，直到操作完成。不过，该公司正在努力消除这一限制。

## ACID 的工作原理

ACID 是一个四字母缩写词，如下所述：

- **原子性：** 每个操作只影响指定的数据，而不影响数据库中的其他数据。
- **一致性：** 每个操作将数据库从一个一致状态移动到另一个一致状态。
- **隔离：** 正在进行的一个操作不会影响其他操作。
- **持久性：** 一旦事务报告成功，数据库就不会丢失您的数据。

可以通过多种方式提供 ACID 事务一致性：

- 在锁定模型中，您会停止对正在访问的信息子集的数据进行读取或写入，直到事务完成，这意味着在运行时间较长的事务期间，数据在所有更新提交之前都不可用。
- 一种替代机制是多版本并发控制（MVCC），它与文档版本控制毫无相似之处；相反，它是一种在不进行读取锁定的情况下添加新数据的方式。

在 MVCC 中，每条记录都会获得创建时间戳和删除时间戳。创建记录时，会为其分配一个创建时间戳。当启动一个修改该记录的新事务时，会创建一条带有不同信息的新记录——原始数据既不会被修改也不会被锁定。

这种行为意味着即使在运行时间较长的事务期间，原始记录仍然可以使用所有原始值进行读取。只有在事务完成时，旧记录才会被赋予删除时间戳。

数据库在您开始查询时只显示最新的未删除记录。因此，事务之间不会相互干扰。MVCC 提供完全可串行化的事务，这是一个难以实现的难题！

缺点是您的数据库需要定期执行合并操作以删除已删除的记录，尽管这通常是自动管理的，因此通常只需为快速摄入或更新支付少量存储成本。然而，这种方法确实要求数据库管理员在为特定 NoSQL 数据库应用程序调整硬件规模时，计划这种偶尔的额外读取和写入负载。

## BASE

BASE 的意思是，数据库不提供 ACID 保证，而是具有一种可调节的一致性和数据可用性平衡。当给定数据库集群中的节点充当数据库一部分的主管理器，而其他节点保存只读副本时，通常就是这种情况。

为了确保每个客户端都能看到所有更新（即，他们对数据具有一致的视图），向持有数据的主节点的写入需要锁定，直到所有只读副本都保持最新。这称为 _两阶段提交_ —— 更改在本地进行，但只有在所有其他节点都更新后才会应用并向客户端确认。

BASE 放宽了这一要求，只要求持有相同数据的节点子集被更新，事务才能成功。事务提交后的一段时间，只读副本会被更新。

这种方法的优点是事务提交速度更快。拥有可读的实时副本也意味着您可以分散数据读取负载，从而加快读取速度。

缺点是连接到某些只读副本的客户端可能会在一段不确定的时间内看到过时的信息。在某些场景中，这种状态是可以接受的。如果您在 Facebook 上发布一条新消息，而一些朋友在几分钟内看不到，那也不是什么大损失。但是，如果您向银行发送付款指令，您可能希望立即完成事务。

![](img/2afea990c282e97644b1fafcb6223852_61_0.png)

只读副本的一种替代方法是拥有一个 _共享无共享_ 集群，其中集群上的一个节点始终提供数据库特定部分的服务。

不过，共享无共享并不意味着您会失去复制。采用这种方法的数据库通常会将其数据复制到另一个主节点或多个主节点上的二级区域——但任何时候只有一个节点是读写的主节点。

共享无共享集群具有更简单的一致性模型的优点，但需要对副本进行两阶段提交。这意味着在更新所有副本期间，事务会被锁定。（内部锁加上对其他节点的锁定为您提供了两个阶段。）

不过，这通常比带有可读副本的共享数据集群影响更小，因为共享无共享副本数据区域不会接收针对该数据库部分的读取请求。因此，在共享无共享集群上，两阶段提交比在带有可读副本的集群上更快。

## 选择 ACID 还是 BASE？

正如您所料，很多争论是因为 NoSQL 厂商可以通过声称采用不同的独特方法来与竞争对手区分开来。不过，值得注意的是，许多 NoSQL 厂商的路线图中都包含 ACID 合规性。

一些 NoSQL 数据库的路线图中包含 ACID 合规性，尽管它们是 BASE 的拥护者，这表明 ACID 保证对企业关键任务系统有多么重要。

![](img/2afea990c282e97644b1fafcb6223852_62_0.png)

许多公司在测试想法时使用 BASE 一致性产品，因为它们是免费的，但当他们想要在关键任务系统上上线时，就会迁移到付费的 ACID 合规数据库。

决定是否需要 ACID 的最简单方法是考虑人员和其他系统与您的数据的交互方式。例如，如果您添加或更新数据，下一次查询能够看到更改是否很重要？换句话说，重要决策是否取决于数据库的当前状态？看到稍微过时的数据是否会导致这些决策可能存在致命缺陷？

在金融服务领域，对一致性的需求显而易见。想想购买股票的交易员。他们需要在交易前检查现金余额，以确保有足够的资金来覆盖交易。如果他们看不到正确的余额，他们会决定将资金用于另一笔交易。如果他们查询的数据库只是最终一致的，他们可能看不到资金不足的情况，从而使其组织面临财务风险。

在医疗保健、国防、情报和其他领域，也可以构建类似的案例来支持 ACID 优于 BASE。不过，这一切都归结为数据本身，以及及时性和数据安全性的重要性。

## 可用性方法

一致性是一个滑动尺度，而非绝对值。许多 NoSQL 数据库允许在一致性和可用性级别之间进行调整，这与 CAP 定理相关。

CAP 定理是计算机科学中的一个猜想，现已被证明，它展示了在 BASE 数据库系统中如何维护一致性、可用性和分区之间平衡的选项列表。埃里克·布鲁尔（Eric Brewer）有很多要负责的！他于 2000 年提出了 CAP 猜想。后来在 2002 年得到证明，因此现在成为定理。CAP 定理在计算机科学中是许多 NoSQL 数据库管理数据的基础。

CAP 代表一致性、可用性和分区，它们是数据库中数据管理的方面。在考虑 BASE 因此 CAP 方法时，以下是一些需要考虑的问题：

- **一致性：** 数据库是完全（ACID）一致的，还是最终一致的，或者没有任何一致性保证？
- **可用性：** 在分区期间，所有数据是否仍然可用（即，分区节点是否仍能成功响应请求）？
- **分区：** 如果同一数据库集群的某些部分之间不相互通信，数据库是否仍能独立运行并在通信恢复时自行纠正？

CAP 定理指出，您不能同时拥有三者的所有功能。大多数时候，这被声称意味着您只能拥有三者中的两个。现实是，每个都是一个滑动尺度。您可能能够用少量的一个换取更多的另一个。

传统的 RDBMS 通常提供强一致性。一些集群 RDBMS 也提供良好的可用性，但它们不提供分区。

CAP 定理中的可用性与用于描述服务的高可用性是不同的概念。在 CAP 中，我指的是数据可用性。

另外，请记住，ACID 中的一致性定义与 CAP 中的定义不同：

- 在 ACID 中，它意味着数据库始终处于一致状态。
- 在 CAP 中，它意味着数据的单个副本已被更新。

因此，在 CAP 中，支持 BASE 的系统可以是一致的。

另一方面，一些 NoSQL 产品，例如 Cassandra，具有分区容错性。如果某个部分与其余节点不通信，数据库的每个部分仍会继续运行。这通常是由于网络中断而非彻底的系统故障造成的。

当您允许数据库的一部分在分区时被更新时，您是在说数据库的另一部分无法看到此更新。因此，允许分区意味着您总会失去一些一致性。





通常，当谈到跨数据中心数据库复制时，权衡在于一致性和分区之间。特定的NoSQL数据库通常提供以下之一

- CA（一致性和可用性）
- AP（可用性和分区容忍性）

![](img/2afea990c282e97644b1fafcb6223852_64_0.png)

解决此问题的务实方法是允许一个数据中心以完全一致性运行，但使其他数据中心的副本滞后于其主存储，从而实现最终一致性。在现实世界中，这是你所能期望的最佳设置——即使是永久光缆也会被人类挖掘！

在单个数据中心内，你可以在一致性和可用性之间进行权衡。某些NoSQL数据库允许你调整一致性，通常是通过在额外节点上添加数据的只读副本来实现。副本在事务边界之外更新，因此是最终一致的。这种方法的好处是读取性能提高和可用性更大（至少对于读取操作而言，写入操作除外）。

某些NoSQL数据库在执行节点间的本地磁盘复制时不会放宽一致性模型。例如，MarkLogic NoSQL数据库使用两阶段提交在事务边界内更新本地数据中心中的副本。这意味着副本始终保持一致，因此如果发生影响数据主节点的故障，次要节点将接管并为写入和读取操作提供ACID一致性和可用性。

在MarkLogic中，这些副本存储在管理其自身主数据的节点上。其他NoSQL数据库的同一数据中心副本存储在仅处于故障转移状态的节点上——它们只是只读副本。因此，这些产品需要更多硬件，以防万一发生故障。

值得考虑NoSQL数据库如何提供本地数据副本，以及它们是否（或如何）拥有数据管理或目录节点，特别是在高可用性支持和成本方面。在这种情况下，你可以拥有三个主节点和每个主节点的两个副本，总共九个系统。这样一来，你基本上将计算成本翻了三倍！在将看似低成本的选项与其他数据库进行比较时，这些都是重要的考量点。不过，不用担心，在第二部分至第七部分中，你将了解这些以及其他需要注意的企业问题。

## 在NoSQL上开发应用程序

关于NoSQL数据库出现的最常见结论之一是多语言持久化。多语言持久化意味着，为了编写一个完整的应用程序，应用程序开发人员必须使用多种类型的数据库，每种用于其最合适的数据类型。

我是多语言持久化的怀疑论者，因为我认为只需要多个数据库是因为混合NoSQL数据库尚处于起步阶段，而我不确定这种状况会持续；然而，人们现在正在实践实现多语言持久化，没有包含此主题的NoSQL相关性讨论是不完整的。此外，此讨论可能会影响你在未来5到25年内关于购买哪种软件的决策。

马丁·福勒（与我无关，真的！）在与普拉莫德·萨达拉格合著的书*NoSQL精粹*中，撰文论述了多语言持久化时代。在这本书中，他描述了他认为多语言持久化将是企业系统的长期需求。无论真相如何，你都需要了解NoSQL数据库在数据类型处理方面的当前局限性。

![](img/2afea990c282e97644b1fafcb6223852_65_0.png)

## 多语言持久化

数据库世界在过去40年中经历了稳步演变。当关系型数据库最初流行时，开发人员想知道它们是否会取代大型机系统，并要求他们使用两种系统的数据编写应用程序，或者完全取代它们。

当然，大型机处理的金融交易仍远多于关系型数据库。这些大型机通常隐藏在企业系统之下，远离应用程序开发人员的窥视。RDBMS和大型机系统都用于网上银行等现代系统。大型机系统管理银行账户余额，而RDBMS管理网上银行用户偏好和申请表填写数据。

在同一应用程序中同时使用大型机和RDBMS数据库，这就是我们所说的多语言持久化。

另一方面，你很少看到同一应用程序使用四五种不同的关系型数据库。即使一起使用，它们也通常隐藏在数据访问层之下，因此应用程序开发人员学习如何设置与例如两个SOAP（简单对象访问协议）Web服务的通信，而不是两种不同的数据库系统。

## 多语言持久化详解

如果你需要存储一个事实网络、一组文档和购物车数据集，你无法在一个NoSQL数据库中完成。或者即使可以存储它们，也很难用单个查询检索所有数据。相反，你必须使用单个数据访问层来处理各种数据存储需求，多语言持久化正是为此而来。

多语言持久化的理念是，使用不同类型数据的单个应用程序需要在该应用程序背后使用多个数据库。没有人坐下来决定多语言持久化是未来的方向。目前的情况是，没有单个数据库提供列式、键值、文档或三元存储的所有功能。

与多年来结构支持变化不大的关系型数据库世界不同（XML字段支持除外），NoSQL数据库正在逐渐跨界并覆盖多种数据类型。例如，Elasticsearch搜索引擎正在将其定位为JSON文档存储。MongoDB、CouchDB和MarkLogic具有主键或URL的概念。这样一来，它们充当键值存储——值只是一个文档。

如果你仔细查看文档NoSQL数据库，你会发现它们提供了你从列式或键值存储中期望的部分或大部分功能。

- 如果你正在考虑键值存储，但缺少处理数据特定方面的某些功能，那么请考虑列式存储。
- 如果列式存储无法处理应用程序中非常复杂的结构，那么请考虑文档存储。
- 如果你需要管理数据中的关系或事实，那么你也需要三元存储的功能。

MarkLogic和OrientDB很有趣，因为它们既充当文档存储，也充当三元和键值存储。传统关系型数据库行和现代NoSQL列族可以轻松表示为文档（JSON或XML）。

列式存储非常适合跨所有记录实例保存字段的数据词典。然后可以使用这些词典快速计算聚合值——例如，统计操作，如平均值、标准差，甚至只是列出唯一值及其计数。

一些文档数据库公开其内部字段索引以用于类似操作。例如，MarkLogic允许执行搜索并返回分面结果。这些分面通常只是搜索结果中值提及频率的计数，用于驱动搜索应用程序。不过，自定义用户定义函数（UDF）和统计聚合操作也受支持，与列式存储一样。

文档数据库通过允许你索引文档中的结构（XML元素或JSON属性名称和位置）以及数据值来实现快速聚合操作，这扩展了数据库的功能，不仅仅是执行搜索。

![](img/2afea990c282e97644b1fafcb6223852_67_0.png)

这些索引可能保存在内存中或缓存在内存中，使统计操作的速度与列式存储中的速度相当。如果你有可以存储在文档存储中但想要进行计算的数据结构，请不要在不查看其词典和索引功能的情况下就否定文档数据库。你可能会发现一个单一数据库可以解决多个业务问题。

你可以将此场景进一步推进。如果你在索引之上应用搜索引擎技术并提供设计良好的查询规划器，那么你可以使用查询术语高效地限制聚合函数。

如果这些索引和查询在集群中处理，那么你将拥有非常快速的数据库内MapReduce功能，它对于高速操作数据库工作负载以及分析工作负载都很高效。

NoSQL数据库正在逐步改进其内部搜索支持。在这方面，文档数据库和搜索引擎特别是强相关的技术。

NoSQL供应商正在尝试将所有上述功能添加到其产品中。例如，MarkLogic已经在单一产品中提供这些功能。

我完全预期所有NoSQL数据库都会效仿。一旦这种情况发生，对于非关系型工作负载，使用多个数据库的理由将很少。我预测到2017年，NoSQL中的多语言持久化将在很大程度上成为过去式。

## RDBMS的终结？

一旦NoSQL数据库发展到能够处理更多数据和查询类型，就不再需要RDBMS了，这种想法很诱人。但事实远非如此，因为NoSQL数据库无法提供关系型数据库的所有功能。





当我还只是父亲眼中一抹光芒时，世界上大量数据都存储在层级式大型机系统上。如今，如果你认为所有主要系统都使用关系型数据库来存储数据，那也情有可原。但实际上并非如此。金融服务行业今天依然由大型机系统驱动。它们是当今所有银行交易的核心。它们之所以没有被关系型数据库取代，是因为大型机更适合这些特定的工作负载。

关系型数据库也将经历同样的情况。那些更适合使用NoSQL的应用将迁移到这些数据库。RDBMS仍将运行结构化、已知的数据负载。Siebel、Salesforce和Sugar CRM等销售力管理平台就是很好的例子。每个销售周期都有机会、账户、交易团队和产品行项目。这些系统不需要采用与模式无关的方法。那么，为什么人们要从关系型数据库迁移到NoSQL数据库呢？

答案是，他们不会。当今大多数应用将继续留在关系型数据库上。另一方面，NoSQL数据库可用于以下场景：

- 新的业务问题
- 模式预先未知或变化巨大的数据负载
- 现有关系型数据库无法提供所需性能的场景（针对正在管理的数据）

因此，多语言持久化的前景与当今传统应用的状况类似。你可能在大型机、关系型和NoSQL系统上采用多语言持久化，但不会为每种数据存储类型拥有多种类型的每个数据库。

不过，一些组织确实拥有旧系统。因此，它们可能有企业方针使用Oracle的关系型数据库，但仍在运行IBM的DB2。因此，有些应用确实在同一类型的数据库上运行多语言持久化，这反映了数据迁移的缓慢步伐，而非每个数据库都是为不同数据类型设计的事实。

## 集成相关技术

正如我所提到的，NoSQL数据库正在适应以支持更多数据类型。随着这一进程的发生，它们围绕这些数据的能力也将扩展。

这些趋势将使组织能够简化其整体架构。通过早期分析需求，组织可以找到一种产品来满足所有需求，而不是使用必须粘合在一起的三种产品。例如，一些当前产品可能提供基本的文本搜索功能，但不提供全功能搜索引擎所提供的所有功能，例如词干提取。首先了解自己的需求，使你能够为解决业务需求选择正确的产品或产品集。

没有什么是孤立存在的。披萨需要奶酪。硬件需要软件。NoSQL数据库也不例外。因此，在本节中，我介绍了一些可在NoSQL项目中考虑使用的互补技术。我在此提及它们，是因为它们是本书后面讨论的一些NoSQL数据库的基础。

### 搜索引擎技术

NoSQL数据库用于管理大量非结构化内容。无论是长字符串字段、推文内容（全部140个字符）、XML医疗笔记，还是纯文本和PDF文件。因此，搜索功能很重要。该功能是内置的（例如，通过嵌入Lucene），通过优化的搜索引擎开发，还是通过链接到外部搜索平台（如Solr或Elasticsearch）提供，因各NoSQL供应商的策略而异。

人们通常只将搜索引擎与全文搜索联系起来。然而，搜索引擎有许多其他用途。

例如，MarkLogic自带一个专为其设计存储的数据（即文档）开发的内置搜索引擎。数据库索引与全文搜索所用的索引相同。MarkLogic包含一个通用索引。除了索引文本内容外，它还索引精确字段值、XML和JSON元素以及属性和属性名，并维护文档ID（在MarkLogic术语中为URI）和集合词典。

在数据加载和探索后，可以向此组合中添加范围索引。范围索引使你能够利用针对整数和时间的小于和大于风格查询，以及更复杂的数学运算，例如地理空间搜索。

范围索引支持使MarkLogic能够拥有一组索引，以满足简单的文档元数据查询、全文内容查询或复杂搜索查询，包括地理空间或双时态查询。

不过，其他NoSQL数据库通常与搜索引擎关联。这样做最常见的原因是全文搜索，因此搜索引擎常被集成到文档NoSQL数据库中，这并不令人意外。

一些NoSQL数据库嵌入常见的Apache Lucene引擎，为字符串字段添加全文索引。在某些情况下，这已经足够；但在其他情况下，需要一个功能齐全的分布式搜索引擎与你的分布式NoSQL数据库并行运行。

Solr是一个分布式搜索平台，内部使用Lucene来构建索引。Solr开发人员应用了许多NoSQL数据库以之闻名的水平扩展技巧。

Solr还可以用作简单的文档存储，原生保存和索引JSON文档，类似于MarkLogic的数据库。

文档NoSQL数据库与分布式搜索平台之间的界限将继续模糊，这就是我将搜索引擎与NoSQL搜索的核心类型一并介绍的原因。

### 商业智能、仪表板和报告

存储数据固然很好，但如果能将其用于战略工作以及运营工作负载，那就更好了。在RDBMS世界中，会使用整个第二层数据库来实现这种历史分析和报告。

我当然是在说数据仓库。这些仓库保存与运营系统相同的信息，但采用对报告工具查询更有用的结构。

这种方法的问题是，源系统和仓库永远无法保持最新。通常，此报告需要隔夜批量更新，但有时更新每周只进行一次。你可能觉得这不是什么大问题。然而，在当今快节奏的环境下，机构发现即使24小时的延迟也太慢了。特别是金融服务行业，必须在当天回答监管机构的问题，有时在被提问后五分钟内！

因此，需要对运营数据存储中的数据执行商业智能风格的查询，显示数据库的当前实时状态（例如，“我对Dodgy Banking, Incorporated的当前风险敞口是多少？”）。

在NoSQL列存储中，数据仍以适合运营系统而非仓库系统的结构保存在表、行和列族中。不过，列数据库通常提供即时更新聚合的功能。

![](img/2afea990c282e97644b1fafcb6223852_71_0.png)

日志数据库就是一个很好的例子。Cassandra已被用于在事件发生时存储系统日志文件。这些实时事件会自动聚合，以提供每小时、每日、每周和每月的统计数据。

文档NoSQL数据库采用不同的方法。它们存储数据的主副本，但允许在查询时进行数据转换，并允许即时计算反规范化（有关在文档NoSQL数据库中提供替代数据结构的更多信息，请参见第14章）。

无论采用哪种方法，NoSQL数据库都可以同时用于运营数据存储和仓库工作负载。

当然，你不希望25名商业智能（BI）报告用户在运营系统上检索大量数据副本。可以通过使用了解内部NoSQL数据库结构的BI工具来实现此用例。例如，Tableau对多个NoSQL数据库具有原生连接器。

或者，你可以创建NoSQL数据库的只读副本。你可以允许报告用户查询该数据库，而不是实时数据库。

不过，在许多情况下，报告需求远没有人们想象的那么复杂。许多人只想要一个关于当前世界状态的稳健运营视图——换句话说，就是仪表板。

你可以通过对列存储或文档存储的索引使用聚合函数来创建仪表板。你可以使用搜索来限制要聚合的数据——例如，仅提供太平洋西北地区的销售聚合。

拥有一个带有丰富REST（REpresentational State Transfer——调用网络服务的一种简单方式）API的NoSQL数据库，可快速插入Web小部件，在构建仪表板应用时非常有利；如果内部数据结构（例如搜索结果）由NoSQL供应商的JavaScript API支持，那就更好了。使用这些API消除了为驱动仪表板而需要编写的大量样板代码。

### 使用Hadoop Map/Reduce进行批处理

Hadoop技术专为高度分布式数据管理和批量分析而设计。批量分析部分称为map/reduce。其理念是，任何操作或一系列操作都包含两个部分：



- 映射阶段获取与请求匹配的记录中存储的数据。

- 缩减阶段将数据浓缩为单一答案，方法是将查询分发到包含相关数据的所有节点。因此，工作被大规模并行化。

Map/reduce 是一种将工作负载分布到各个节点、同化它们，并在将其传递给客户端之前将其浓缩为唯一数据的方法。

在数据库上下文中，这意味着将查询分发到持有该数据库数据的所有节点，然后在数据到达时合并数据并删除重复项。

不过，大多数时候，这些查询只提取数据的一个子集作为返回给调用者的答案，或对数据执行聚合匹配。示例通常是每个记录中元素或值的计数、求和和平均值（无论是 Bigtable 列还是文档元素）。

许多 NoSQL 数据库供应商提供类似于数据库内 map/reduce 的功能，用于在集群内分发查询并执行类似分析。这样，他们可以利用分布式查询，而不必始终在服务器上处理所有数据；相反，会评估内存索引，使索引驱动的 NoSQL 数据库比 map/reduce 进程驱动的 HBase 更快。

## Hadoop HDFS

Hadoop 使用一种称为 Hadoop 分布式文件系统（HDFS）的存储技术。此功能特别适用于 NoSQL。

NoSQL 数据库是高度分布式的操作数据存储，通常带有索引。Hadoop 也是一种高度分布式存储，但目前最适合批处理。

HDFS 文件系统是使用分布式存储的绝佳方式，是 SAN 和 NAS 存储的更便宜替代方案。通过使用无需昂贵 RAID 磁盘阵列的通用服务器，可以实现成本降低。

RAID 代表廉价磁盘冗余阵列。它意味着数据分布在磁盘中，这样如果一个磁盘失败，系统可以继续运行。诚然，磁盘很便宜，但 RAID 控制器可能很昂贵！

![](img/2afea990c282e97644b1fafcb6223852_72_0.png)

尽管 HDFS 方法在查询处理方面较慢，但对于长尾历史数据，存储成本与检索时间之间的权衡可能是可以接受的。

支持基于值的自动数据分层的 NoSQL 数据库可以帮助组织管理信息在其生命周期中的移动，从添加、使用期间更新（例如同一季度的财务数据），移动到低成本存储用于历史低容量报告，再到删除。

NoSQL 供应商正在努力支持 HDFS，以提供可替代 HBase 的操作数据库。Accumulo、MongoDB 和 MarkLogic 只是这些产品的三个示例。

因此，趋势是 NoSQL 数据库支持 Hadoop HDFS 作为多种存储层类型之一，同时提供其自身优化的查询处理。只要查询返回您要求的数据，您就不需要关心它是使用 Hadoop map/reduce 还是数据库的内部查询引擎——只要足够快即可！

## 语义

语义技术是我钟爱的领域。奇怪的是，它比 NoSQL 早出现多年！蒂姆·伯纳斯-李爵士早在 1998 年就提出了语义 Web 的原则。

该概念以这种方式对分布式数据进行建模，使计算机可以像用户在网页之间遍历超链接一样，在 Web 上遍历数据集之间的链接。

RDF 和 SPARQL 等技术分别用于建模和查询共享数据。资源描述框架（RDF）是对断言（称为三元组）进行建模的常见机制。查询语言 SPARQL 的设计目的是使三元组对三元组存储的作用，就像结构化查询语言（SQL）对关系数据库的作用一样。这些三元组存储在三元组存储或图存储中。

这些技术对 NoSQL 特别相关。在 RDBMS 中，人们习惯于使用关系跨表查询。NoSQL 数据库不提供这种构造。

然而，三元组存储提供可以动态、子类化并自行描述的关系，并且记录之间可能的关系在设计数据库时可能尚未知晓。

因此，三元组存储在存储关系方面提供了其他 NoSQL 数据库为数据本身提供的灵活性——即，模式不可知性以及无需预先定义模式即可存储不同数据和关系的能力。

因此，图存储和三元组存储缺乏提供跨记录连接答案的承诺，而这是其他 NoSQL 数据库目前缺乏的。一个特别好的，尽管不广泛使用的示例是 OrientDB。

OrientDB 允许您定义文档属性，其值可能与另一个文档相关。这类似于关系数据库世界中的主键/外键关系。然而，OrientDB 做的是在识别文档中的数据时自动生成三元组来描述这种关系。

此外，OrientDB 允许您查询这些数据，并从其三元组存储中保存的一组关系结果动态生成合并文档。这是一种非常酷的方法，其他 NoSQL 供应商肯定会开始将其应用到自己的数据库中。

语义技术还承诺为搜索提供更多上下文。您可能不希望返回提到“Thatcher”的文档，而是说“职位：Thatcher”或“政治家（Person 的子类）：Thatcher”。这提供了搜索术语的消歧。

存在多种产品，包括 Ternis、Smartlogic 和 Open Calais，它们使用文本分析提取实体（人员、地点等）并生成语义断言，以便可以将其存储在三元组存储中，并链接到 NoSQL 数据库中它所描述的源文本。

## 公共云

与采用 NoSQL 技术一起值得考虑的是公共云。Amazon 和 Microsoft 等公司提供灵活的基础设施，可以按需快速配置和关闭。云方法与 NoSQL 非常契合，因为 NoSQL 能够在许多通用系统上扩展。

采用 NoSQL 意味着您将拥有一个自然适合云环境的数据库。许多 NoSQL 数据库产品可以动态地从集群中添加和删除节点，且无需停机，这意味着在使用高峰期，您可以例如使用 Amazon Web Services 动态部署硬件，并且还可以按需添加额外的数据库存储或查询容量。

![](img/2afea990c282e97644b1fafcb6223852_75_0.png)

尽管许多 NoSQL 数据库源于开源，但企业功能——包括云管理实用程序——这些数据库功能仅作为商业附加组件提供。

某些数据库可能能够扩展到任意数量的节点，但提供这种额外功能可能要求数据库关闭，或者至少会对短期性能产生负面影响。

这些问题及其他问题将与本书第二部分至第七部分中的产品一起详细介绍。

## 第 3 章

## 评估 NoSQL

### 本章内容

- 平衡技术要求
- 评估成本
- 维护数据库系统

所以您已经决定需要一个 NoSQL 解决方案，但外面有太多选择。如何决定？

嗯，您首先要编写一份信息请求书（RFI）并发送给潜在供应商。您不是 NoSQL 专家，但您知道自己喜欢什么！不幸的是，您也知道供应商对您所有问题的回答都会是“是的，我们可以做到！”

因此，您的工作是区分真伪，这也是本章的目的。我的意图是帮助您识别众多选项之间的差异，并使您在 RFI 后的分析更加容易。

### 技术评估

在对产品进行技术评估时，很诱人创建一个一揽子功能和特性矩阵，以此来评估所有产品。

然而，在评估 NoSQL 选项时，这种方法很快就会行不通。NoSQL 是一个过于宽泛的类别。对于传统的关系数据库管理系统，您可以请求诸如“SQL 支持”或“允许在不重启系统的情况下修改架构”等内容。





NoSQL 数据库的种类繁多，一款数据库可能在文档管理方面表现出色，而另一款则在查询性能方面占优。你可能会发现需要多种产品，而非进行简单的“一刀切”打勾式选美比赛。

本节在着手为你的评估创建合规性矩阵之前，先帮你聚焦重点。这样一来，你就能针对合适的产品提出正确的问题，并进行高价值的评估。

| 需要管理的数据 | NoSQL 数据库 |
| :--- | :--- |
| 贸易文档 (FpML)、零售保险单 (ACORD)、医疗消息、电子表单数据 | 支持 XML 的文档数据库 |
| 文本分隔 (CSV, TSV) 文件中的月度数据转储，或系统/网络日志文件 | 用于简单结构的 Bigtable 克隆 |
| Office 文档、电子邮件、PowerPoint | 用于非常复杂结构的文档数据库 |
| Web 应用程序持久数据 (JavaScript Object Notation — JSON) | 支持二进制文档文本和元数据提取的文档数据库 |
| 多个其他系统的元数据目录（例如，图书馆系统） | 支持 JSON 和 RESTful API 的文档数据库 |
| | 用于相关字段和值简单列表的 Bigtable |
| | 用于复杂数据结构或全文信息的文档数据库 |
| 上传的图片和文档，以便以后通过唯一 ID 检索 | 用于简单存储/检索的键值存储 |
| | 具有二进制文本提取和搜索功能的文档存储，用于更复杂的需求 |
| RDF、N-Triples、N3 或其他链接（开放）数据 | 用于存储和查询关于主题的事实（断言）的三元存储 |
| | 用于查询和分析这些主题之间关系的图存储 |
| 本表中的混合数据类型 | 混合 NoSQL 数据库 |

## 哪种 NoSQL 适合你？

首先要问的问题是：你的数据长什么样？与关系型数据库不同，关系型数据库的数据模型理所当然包括表、行、列和关系，而 NoSQL 数据库可以包含多种多样的数据类型。

表 3-1 将数据类型与你可能想要考虑的 NoSQL 数据库进行匹配。

## 搜索功能

如果你考虑数据是如何管理的，以及如何向用户和其他系统展示，就可以缩小数据库的选择范围。

## 查询与搜索

一整本书都可以用来讨论查询与搜索。然而，需求通常倾向于从简单到复杂的功能滑动尺度：

- 任何 NoSQL 数据库都应该能够处理基本查询。通过精确属性、值或 ID 匹配来检索记录是数据库所需的最低功能。键值存储提供的就是这些功能。这些基本查询匹配精确值，例如
  - 按数据库中记录的唯一 ID
  - 按与记录关联的元数据属性
  - 按记录中的字段

- 比较查询（也常称为范围查询）在所需值的范围内查找存储的值。这可以包括日期、数字，甚至 2D 地理空间坐标，例如搜索：
  - 按多个匹配字段，或值范围内的字段
  - 按记录是否包含特定字段（结构查询）

比较查询通常需要反向索引，其中目标值按顺序存储，记录 ID 与之对应列出。这称为术语列表。

- 处理自由文本，包括语言选择、词干提取和同义词库查询等更高级的处理，这些通常由搜索引擎完成。在 NoSQL 世界中（尤其是文档 NoSQL 数据库），处理非结构化或多结构化数据是常态，因此对于此类用例，此功能非常可取，包括支持搜索：
  - 按自由文本查询
  - 按词干化的自由文本查询（cat 和 cats 都词干化为单词 cat）或按同义词库
  - 按跨记录中多个字段的复杂查询（例如，地理空间查询）
  - 按计算查询值与记录数据中的值之间的比较（例如，基于记录中的一个点和城市中心计算出的五英里距离——在伦敦查找酒店。）

![](img/2afea990c282e97644b1fafcb6223852_78_0.png)

有些数据库内置了这些搜索功能，而其他数据库则集成了基于 Apache Lucene 的搜索索引或 Solr 等引擎。

在分析领域，你根据匹配记录中的数据计算摘要，并可能将其与搜索条件进行比较。通常根据与某点的距离计算相关性，而不仅仅是返回点和半径地理空间查询范围内的所有记录。同样，返回数据的热图而不是所有匹配数据也是常见做法。这些工具对于以下复杂搜索很有用：

- 在计算上述内容的同时返回所有结果的摘要（例如，热图、分面搜索导航、记录中字段的共现）
- 通过任意复杂的 AND / OR / NOT 查询集合，组合任何先前提到的查询术语
- 在巨大的 OR 查询中包含上述术语，根据匹配数量和查询术语的不同权重返回更高相关性计算

分面搜索导航也很有用，例如，显示 Department 字段值为 Sales 的记录总数。这可能在用户界面的链接中显示为“Department — Sales (17)”。当结果列表有 10,000 个项目且你需要提供一种可视化缩小结果的方法，而不是强制用户翻阅 10,000 条记录时，分面尤其有用。

## 及时性

搜索引擎最初是为随时间索引搜索引擎不控制的数据源的变化而开发的。像 Google 这样的引擎不会在每个网页更新时收到通知，因此它们会根据计划自动索引网站，例如：

- 像 BBC 新闻和 CNN 这样变化快且受欢迎的网站可能每隔几分钟就会被索引一次。
- 普通个人博客的索引可能每周更新一次。

索引更新的及时性对某些组织非常重要。例如，金融监管机构现在需要银行信用风险敞口的近实时视图——对这项重要信息进行隔夜更新已不再足够。

如果你的信息检索需求更接近搜索端而非基本查询端，那么你需要认真考虑及时性。如果这描述的是你，我建议考虑两种产品：

- 用于数据的 NoSQL 数据库
- 用于搜索需求的独立搜索引擎，如 Solr 或 Elasticsearch

单独安装这两种产品可能不足以保证及时访问新数据。即使你可以使用带有集成 Solr 的 NoSQL 数据库发行版，索引也可能不足以满足你的需求频率。与供应商交谈时，请务必检查此功能。

当需要及时更新搜索索引时，请考虑包含高级搜索功能且肯定具备单一产品中 ACID 合规性的混合 NoSQL 解决方案。有时，这可能是使用基于 Lucene 构建的 Solr 作为文档存储的情况，但许多组织需要像 MarkLogic 这样具有内置高级数据管理和搜索功能的全功能商业系统。

ACID 合规性意味着数据库对数据提供一致的视图——因此数据保存时间和可访问时间之间没有滞后。如果没有 ACID 合规的完全一致视图，搜索索引永远无法实时。

具有同时由数据库和搜索功能使用的索引的 NoSQL 数据库意味着，当文档保存时，搜索索引已经是最新的，实时更新。

## RFI 问题

以下示例问题识别了关于信息检索的关键所需功能，范围从简单到高级查询和搜索功能。

在本章中，我对供应商规范问题使用了一些常见约定：

![](img/2afea990c282e97644b1fafcb6223852_81_0.png)

- 我使用这些常见缩写：
  - TSSS = 系统应支持
  - TSSP = 系统应提供
  - TSSE = 系统应确保

我使用“记录”这一术语，但你可以在适当的时候将其更改为“文档”、“行”、“子图”或“主题”。

常规数据存储问题示例：

- TSSS 按唯一键存储和检索记录
- TSSS 在记录字段上建立索引，以便快速按单个键检索匹配记录
- TSSS 不需要额外的复合索引即可按多个键检索记录

![](img/2afea990c282e97644b1fafcb6223852_81_1.png)

强制创建额外的复合索引可能会对存储产生不利影响，并意味着你需要提前考虑每种可能的字段查询组合。

- TSSS 索引一系列内在字段类型（例如，布尔值、文本、整数和日期）
- TSSS 在记录中进行单词、词干和短语全文搜索
- TSSS 将单词、词干和短语全文搜索限制在记录的一组字段中
- TSSS 范围查询，例如特定范围内的日期或整数
- TSSS 将记录的一部分作为匹配项返回（作为返回完整长记录的替代方案）
- TSSS 包含多个查询术语的查询
- TSSS 将查询（或查询术语）限制在记录的特定子集中（通常用于复杂的文档 NoSQL 存储——例如，仅“患者摘要”部分）
- TSSS 返回可配置的文本摘要，以及查询的匹配项
- TSSS 自定义摘要以返回匹配的数据段，不仅限于文本匹配（例如，返回三分钟的部分



描述与查询匹配的五小时视频的元数据，而不是返回整个五小时视频并强迫用户手动查找片段)

- TSSS，一种可配置的类 Google 语法，用于超越简单单词查询的搜索（例如，NoSQL AND author:Adam Fowler AND [出版物 GT 2013]）
- TSSS 带复合术语（包含多个术语的术语）的查询，深度可达任意层级
- TSSS 地理空间查询，用于记录中的点，这些点匹配由边界框、点半径和任意复杂多边形定义的区域

为及时性，包含以下问题：

- TSSSE 确保搜索索引在记录更新后的保证 x 分钟时间窗口内保持最新
- TSSSE 确保搜索索引在记录更新事务报告完成的同时保持最新（即，实时索引）
- TSSS 在单个 ACID 事务边界内更新多条记录

![](img/2afea990c282e97644b1fafcb6223852_82_0.png)

请务必确保供应商保证所有引用的规模和性能数据均针对确保 ACID 事务和实时索引的系统。许多供应商在关闭这些功能的情况下得出其报价，这导致对 Web 上 NoSQL 数据库性能的不准确估计。

## 缩放 NoSQL

NoSQL 系统的一个常见特性是其能够跨多台通用服务器进行缩放。这些相对便宜的平台意味着，您可以通过添加新服务器来扩展数据库，而不是一次性用新的、更强大的硬件替换旧硬件。

存在大量使用场景，这些场景会迫使您快速进行横向扩展。这些包括

- 您从整个 IT 环境接收状态报告和日志消息。此场景需要快速的摄取时间，但可能不需要高级分析支持。
- 您希望为复杂查询提供高速缓存。也许您想在网站上获取最新新闻。在这里，读取缓存优先于查询或摄取速度。

所有 NoSQL 数据库性能的共同点是，您不能依赖已发布的数据——任何数据——来推断您的数据在您自己的使用场景下的性能可能是什么样。

您当然不能依赖特定数据库供应商关于性能的承诺！许多供应商针对非其数据库实际使用的人工使用场景报告高摄取速度，以此作为其数据库优越性的证明。

然而，问题是，这些相同的研究可能完全忽略查询速度。如果永远不使用数据，存储数据有什么意义？

这些研究也可能在关键功能被禁用的系统上进行。安全索引可能未启用，或者在研究期间可能关闭了 ACID 事务支持，以便快速存储数据，但无法保证数据是安全的。

这一切都意味着您必须自行测试，这并不困难，但请务必确保测试尽可能接近您的最终系统。例如，如果您计划扩展到 20 台服务器，测试单台服务器就没有意义。特别是，请务必确保摄取、修改和查询数据的准确组合。

考虑向您的 NoSQL 供应商提出以下问题：

- 您能否确保所有引用的规模和性能数据均针对在摄取期间确保 ACID 事务、支持实时索引，并包含摄取和读取/查询请求的现实组合的系统？
- 您的产品是否提供易于增加服务器容量的功能？
- 您的产品是否提供易于移除未使用服务器容量的功能？
- 您的产品的数据查询速度是否受限于必须在 RAM 中缓存的信息量？
- 您的产品是否使用内存映射策略，要求所有索引都保存在 RAM 中才能获得足够性能（内存映射意味着存储的最大数据量与安装的物理 RAM 容量相同）？
- 您的数据库能否在接收高频更新的同时保持亚秒级查询响应时间？
- 系统是否确保添加或移除服务器容量时无需停机？
- 系统是否确保信息在添加到数据库后即可立即查询？
- 系统是否确保在不影响查询速度的前提下维护数据安全性？
- 系统是否确保数据库的横向扩展和缩容功能可脚本化，并且能与您选择的服务器预配置软件集成（例如，VMWare 和 Amazon Cloud Formation）？

### 保障数据安全

作为一名对数据库感兴趣的人，我想您已经习惯于处理关系型数据库管理系统。因此，您信任数据库告诉您数据已保存后，数据就是安全的。您了解事务日志、冗余硬盘、灾难恢复日志传送以及备份和恢复功能。

然而，实际上，并非所有数据库在其基本版本中都具有此类功能，开箱即用也是如此。事实上，很少有 NoSQL 数据库在其基本版本中具备这些功能。这些功能通常仅保留给企业版或商业版。

因此，以下是一些可帮助您决定使用哪种 NoSQL 数据库的指南：

> > 如果您选择开源软件，您将购买企业版，其中包含前述功能，因此您不妨将其与仅商业版的 NoSQL 数据库进行比较。
> > 这些系统的总成本可能更多地与其日常可管理性相关（与传统关系型数据库管理系统形成对比）——例如，您需要多少数据库管理员？构建您的应用需要多少开发人员？
> > 您需要非常了解这些数据库中数据是如何保持安全的，并对所有供应商声明提出质疑，以确保在实施过程中不会出现意外。

网上充斥着那些假设 NoSQL 数据库内置了所有这些数据安全功能，却不得不以痛苦的方式发现并非如此的人们的故事。

有时，问题仅仅是不熟悉特定 NoSQL 数据库的人造成的误解或配置错误。但其他时候，数据库实际上不具备处理工作负载及其所在系统所需的功能。

一个常见的例子与 MongoDB 的高速数据缓存能力有关。其默认设置适用于此类负载。但是，如果您在 MongoDB 上运行任务关键型数据库，与任何数据库一样，您需要确保它已针对该工作正确配置，并经过彻底测试。

以下是一些可帮助您发现 NoSQL 数据库中数据安全功能的想法：

- 供应商应确保所有引用的规模和性能数据均针对在摄取期间确保强一致性（ACID）事务、实时索引以及摄取与读取/查询请求之间真实组合的系统。
- 供应商应提供有关数据库在任务关键型系统中用作主要信息存储的案例信息。这不应包括其他数据库持有被管理数据的主副本或备份副本的案例研究。
- TSSE 确保，一旦数据库确认数据已保存，如果在事务完成后的下一个 CPU 时钟周期内保存数据的数据库服务器发生故障，数据将可恢复（不从备份恢复）。
- 数据库是否确保数据安全（例如，使用事务日志或类似机制）？
- 系统是否支持将日志传送到备用灾难恢复站点？
- TSSE 确保灾难恢复站点的数据库保持最新。您的数据库如何确保这一点？例如，灾难恢复站点是同步还是异步保持最新？如果是异步，典型延迟是多少？
- TTSP 审计跟踪，以便未经授权的访问和系统问题都能轻松诊断和解决。
- 您的数据库默认提供哪种事务一致性级别（例如，最终一致性、检查并设置、可重复读、完全可串行化）？
- 您的数据库可以配置使用哪些其他事务一致性级别（例如，最终一致性、检查并设置、可重复读、完全可串行化）？它们是否仅包括供应商官方支持的配置？
- 任务关键型系统的实际成本是多少？
- 请供应商标明其产品的哪些版本完全支持高可用性、灾难恢复、强事务一致性以及备份和恢复工具。
- 请供应商包括每个满足前述要求的产品版本的完整列表价格，适用于五台物理 Intel 64 位服务器，每台拥有 16 个核心，并运行 Red Hat Enterprise Linux。这为比较总拥有成本提供了公平的竞争环境。





## 可视化 NoSQL

存储和检索大量数据并快速完成这项工作非常棒，一旦你将新管理的数据放入 NoSQL，就可以做出很多成就，如我接下来所解释的。

## 实体提取与丰富

你可以使用数据库触发器、告警操作和外部系统来分析源数据。也许它大部分是自由文本，但提及了已知主题。这些触发器和告警操作可以将文本突出显示为 Person 或 Organization，从而有效地对内容本身及其所在的文档进行标记。

一个很好的例子是新闻文章中的内容。你可以使用 Apache Stanbol 或 OpenCalais 之类的工具来识别关键词。这些工具可能会看到 "President Putin" 并判断这与名为 Vladimir Putin 的人有关，他是俄罗斯人，也是俄罗斯联邦的现任总统。

其他示例包括疾病和药物名称、组织、对话主题、提及的产品，以及评论是正面还是负面。

这些都是实体提取的示例（即从文本名称中自动提取对象类型的过程）。通过识别关键词，你可以对其进行标记或将其包装在 XML 元素中，这有助于你更有效地搜索内容。

实体丰富意味着在识别实体的基础上，根据原始文本添加信息。在 Putin 的示例中，你可以将纯文本单词 "Putin" 转换为 <Person uid="Vladimir-Putin">普京总统</Person>。或者，你可以将 "London" 转换为 <Place lon="-0.15" lat="52.5">伦敦</Place>。

你可以在用户界面中以带有每个主题更多信息链接的高亮文本形式显示这些数据。

你可以通过使用自由文本搜索、告警、数据库触发器以及与 TEMIS Luxid 和 SmartLogic 等外部软件的集成来提供丰富功能。

## 搜索与告警

一旦存储了信息，你可能希望对其进行搜索。自由文本搜索很简单，但在执行实体提取后，你有更多选择。你可以专门搜索名为 "Orange" 的人（如奥兰治的威廉），而不是搜索提及术语 "orange" 的记录——当然，"orange" 也是一种颜色和一种水果。

这样做可以实现更细粒度的搜索。它还允许分面导航。如果你去 Amazon 并搜索 Harry Potter，你会看到书籍、电影、游戏等类别。*产品类别* 是 *分面* 的一个示例，它向你展示搜索结果中数据的一个方面——即所有搜索结果中每个分面的最常见值，即使不在当前页面上。

用户界面可以支持对数据的丰富探索（以及基本的 Google 风格搜索）。用户还可以使用它们来保存和加载之前的搜索。

你可以设置保存的搜索条件，以便在新添加的记录匹配该条件时激活告警。因此，如果有新记录到达并匹配你的搜索条件，将触发一个操作。也许 "Putin" 变成了 <Person>普京</Person>，或者一封电子邮件会让你知道一篇新的科学文章已被发表。

![](img/2afea990c282e97644b1fafcb6223852_87_0.png)

并非所有搜索引擎都能将每个查询术语设为告警。有些仅限于文本字段；其他无法处理地理空间条件。请确保你的搜索引擎能够处理你需要配置的告警。

## 聚合函数

一旦找到相关信息，你可能希望深入挖掘。根据来源不同，你可能会问有多少个国家的 GDP 超过 4000 亿美元，或者你的家谱中所有成员的平均年龄是多少，或者澳大利亚哪里发生的蛇咬伤最多。这些示例说明了如何在一组搜索结果上执行分析。这些分别是计数、平均值和地理空间热图计算。

能够在数据旁进行此类计算具有多项优势。第一个优势是你可以使用索引来加速。其次，这些索引很可能被缓存在内存中，从而更快。第三，内存索引对于使用 Hadoop 文件系统 (HDFS) 存储的 NoSQL 数据库特别有用。HDFS 本身不执行原生索引或内存列存储以进行快速聚合计算——它需要在其上部署一个 NoSQL 数据库来完成此操作。

分面导航是显示在用户界面中的搜索结果上基于计数的聚合的一个示例。显示提及特定时间点的记录数量的时间轴也是如此。例如，你想显示今年、本月还是本小时的结果？

如果你需要此功能，请确保你的数据库具有在数据旁高效计算聚合的能力。大多数 NoSQL 数据库都可以，但有些不行。

## 图表与商业智能

下一个明显的用户界面扩展涉及图表和查看表格摘要，用于实时管理信息和历史商业智能分析。

大多数 NoSQL 数据库在其数据库中提供易于集成的 REST API。这意味着你可以插入一系列应用层，甚至直接将 JavaScript 应用程序连接到这些数据库。JavaScript 有多种出色的图表库可用。你甚至可以使用 R 生态系统基于这些数据库中存储的数据创建图表，前提是安装适当的数据库连接器。

有些 NoSQL 数据库甚至提供 ODBC 或 JDBC 关系数据库插件。在给定记录中创建索引并将其显示为关系视图，是将 NoSQL 文档数据库中的非结构化数据转换为可使用商业智能工具进行分析的数据的一种巧妙方法。

![](img/2afea990c282e97644b1fafcb6223852_88_0.png)

检查你的 NoSQL 数据库供应商是否提供可视化工具，或拥有具有可连接到这些数据库的工具的业务合作伙伴。流行的工具包括 Tableau Server，它是一个现代共享商业智能服务器，支持在各种数据库（包括 NoSQL 数据库）的数据上发布交互式报告。

## 扩展数据层

数据库擅长做一件事：存储数据。但是，因为所有应用程序都需要额外的软件才能完整，因此值得确保你选择的 NoSQL 数据库拥有提供你所需扩展功能的工具和合作伙伴软件。

如果不确保支持扩展功能，最终你将在组织中安装多个 NoSQL 数据库。这意味着在支持、培训和基础设施方面会产生额外成本。最好确保你选择一个能够满足目标范围的 NoSQL 数据库，无论是通过其自身功能，还是通过有限数量的合作伙伴软件产品。

扩展 NoSQL 数据库的能力差异很大。事实上，你可能会认为开源软件易于扩展；但是，仅仅因为其 API 是公开的，并不意味着它的文档写得足够好以供扩展。

无论你选择开源软件还是商业软件，都要确保开发者文档和培训一流。例如，你可能会发现，商业软件供应商拥有更清晰、更详细的已发布 API 文档，以及文档齐全的合作伙伴应用程序，你可以从中购买兼容的软件和支持。

这些软件扩展可以是对你的业务有用的任何东西，但通常它们位于数据管理的摄入端或信息分析端，而不仅仅是关于存储。例如，来自关系数据库世界的提取、转换和加载 (ETL) 工具正在缓慢（缓慢地）为 NoSQL 数据库更新。此外，带有原生连接器的合作伙伴最终用户应用程序也在涌现。例如，Tableau 商业智能 (BI) 工具包含用于 NoSQL 数据库的原生连接器。

用于从 Twitter、SharePoint、虚拟文件系统获取信息并合并这些数据的摄入连接器可能很有用。你自己组织的数据可以与开放数据系统（例如 data.gov、data.gov.uk、geonames 和 dbpedia 网站）中的参考数据合并。这些系统通常使用 XML、JSON 或 RDF 作为开放数据格式，从而促进更轻松的数据共享。

与旧版应用程序的集成始终是一个问题。你如何在 GIS 工具中显示地理空间丰富的文档？这很棘手。开放标准是这种集成的关键，并且已经得到广泛支持。示例包括 GeoJSON、OGC WFS 和 WMS 映射查询连接器。

基于文件的应用程序始终有点棘手。将文档数据库呈现为文件系统是合乎逻辑的下一步。许多 NoSQL 数据库支持古老而笨拙的 WebDAV 协议。遗憾的是，到目前为止，还没有文件系统驱动程序变得普遍。不过，有些 NoSQL 数据库注定会走这条路。

![](img/2afea990c282e97644b1fafcb6223852_89_0.png)

向你的 NoSQL 供应商询问他们支持的合作伙伴应用程序和扩展。这些可能比自己构建扩展解决方案或支付供应商的专业服务费用更便宜。

## 业务评估

技术技能对于构建成功的应用程序非常必要。同样重要，但往往优先级远低于此的是业务评估。

编写代码是一回事，但选择一个拥有追随者社区、经过验证的任务关键型成功，以及在你需要帮助时可以联系的人和组织的数据库同样重要。

在本节中，我将描述在评估 NoSQL 数据库时你应该考虑的一些非技术性或业务评估领域。





## Developing skills

NoSQL 是一个发展如此迅速的领域，以至于使用它所需的技能无法跟上步伐，而且由于有如此多不同的系统，不存在相当于关系型数据库世界中 SQL 的开放标准。

因此，明智的做法是以合适的价格寻找并雇佣或签约那些在您选择的数据库方面有专长的人。此外，请确保您可以找到线上或线下培训。在这样做时，不要轻信列出了 MongoDB 经验的人的 LinkedIn 个人资料——有时之所以列出，只是因为这是一个非常流行的数据库，而该人正在找工作，但实际上他们并没有该数据库的经过验证的交付经验。因此，您要确保他们实际上精通您正在使用的数据库。

## Getting value quickly

NoSQL 数据库使加载数据变得容易，并且可以立即增加价值。例如，如果您在早期解决了几个高价值的业务用例，您可能会为更大的项目获得财务和管理层的支持。有了这种背景，您将能够快速部署新应用程序——可能在竞争对手之前抢占先机，并在过程中享受使用很棒的新数据库的乐趣！

因此，首先要为几个困难且范围明确的业务问题确定高价值解决方案，并对其进行一些短期研究项目。在项目的初始阶段使用一系列 NoSQL 数据库，并检查特定于供应商的扩展是否可以帮助您实现目标。在 NoSQL 中，供应商锁定是必然的，因为每个产品都大不相同——您不妨拥抱最适合您需求的数据库。

话虽如此，情况正在改善。XML 和 JSON 现在是事实上的信息交换格式。在语义技术领域，RDF 和 SPARQL 等标准是主要标准。长期采用这些标准使您能够切换供应商，但目前，这些标准中一些标准的实现具有碎片化特点，这意味着您可能更适合采用特定于数据库的扩展。

## Finding help

使用任何软件产品时，都会遇到需要寻求帮助的时候。在 StackOverflow.com 上找到答案是一回事，但在实际项目中，您可能会遇到一个独特于您业务的棘手问题。在这种情况下，网络搜索可能无法帮助您。您需要您正在使用的数据库方面的专家。在选择数据库之前，请确保在需要时可以获得帮助。这可能来自自由职业顾问或 NoSQL 软件供应商本身。

![](img/2afea990c282e97644b1fafcb6223852_91_0.png)

不过，在选择数据库之前，请查看价格标签——一些供应商为现场顾问收取的日薪是其他供应商的两倍！他们免费或以极低价格提供软件，总得在某个地方赚钱！

对于关键任务解决方案，每天 24 小时、每周 7 天、全年 365 天的专用支持也是一个非常好的主意。“跟随太阳”问题解决模型也将帮助快速修复问题。一些供应商的支持人员是技术性较弱的 IT 支持人员，而其他供应商则使用真正的工程师，他们能够亲自处理您的问题直到解决。这比等待几个三级支持工程师在早上到正确的时区开始工作要快。

## Deciding on open-source versus commercial software

许多人因为价格标签和在线专家社区的可用性而被开源软件所吸引。我在工作中每天都使用开源软件——这对我至关重要，对您来说也可能至关重要。

好消息是，您可以找到许多开源 NoSQL 供应商和商业公司，它们销售支持、服务以及其软件的企业版。

以下是使用开源软件的几个原因：

- **免费可用的软件**：这种软件已被其他人下载和试用，因此一些开发者至少对它很熟悉；而且人们只会花时间为他们认为有价值或充满热情的软件做出贡献。
- **像 StackOverflow.com 这样的网站**：像 StackOverflow.com 这样的网站充满了修复方案，很可能有人已经在这些网站上提出了您可能会遇到的问题。
- **先试后买**：使用开源软件，您可以在将年度预算投入购买企业级、完全支持的版本之前，先熟悉软件的免费版本。

相反，购买和使用商业 NoSQL 数据库而不是开源软件也有几个充分的理由：

- **文档：** 产品文档通常比开源软件更完整、更深入。
- **支持：** 这些公司可能提供全球 24/7 支持，并拥有培训师、顾问和销售工程师，可以前往您的办公室向您展示他们的软件如何帮助您——这对于获得内部概念验证和业务用例的支持很有帮助。
- **理由：** 这些公司通过销售软件而非咨询服务来赚钱——他们的日薪可能低于那些为开源数据库销售附加组件和支持的公司，这可以降低实施成本。
- **产品：** 产品通常比开源产品具有更多内置的企业功能，这意味着您需要的附加模块和服务更少。
- **免费赠品：** 由于开源选项数量众多，商业公司现在提供免费或折扣培训以及可免费下载的产品版本，您可以使用和评估。

## Building versus buying

如前所述，许多开源 NoSQL 供应商通过提供商业支持和服务来赚钱，而不是通过销售软件。

许多开源 NoSQL 产品也非常新，因此您可能需要的所有功能在软件中并不都现成可用。结果，您可能需要花钱购买服务来添加这些功能。

许多组织都有内部技术团队，尤其是在金融服务公司以及一些国防和媒体组织中。因为金融服务公司会利用任何可以获取的优势来获利，所以他们雇佣非常有能力的员工。

您的组织也可能有熟练的员工。如果是这样，“恭喜您”，因为您是例外而非常态！如果您处于这种情况，您可能可以自己添加额外功能，而不是购买昂贵的服务。

然而，大多数组织并不处于这种地位，因此查看商业软件中的“附加”功能是值得的，即使它们不能提供您想要的每一个开箱即用功能，但允许您更快地构建这些功能。

很容易为构建软件来修复开源软件的缺陷而浪费钱。请考虑任何未来 NoSQL 数据库的总拥有成本。

## Evaluating vendor capabilities

信任谁？像福克斯·穆尔德（还记得《X档案》吗）那样不信任任何人，只能走得这么远。最终，您必须鼓起勇气，选择一家公司来帮助您实现目标。

小公司可能是本地独立咨询公司或较小的 NoSQL 供应商。它们提供几个优势：

- 小型供应商可能更了解您的行业或地理区域。在大型商业公司不常涉足的小国家或行业中，它们特别有用。
- 小型供应商往往灵活——因为您可能占其年度收入的很大比例，也是其项目组合中的有益补充。

小型供应商可能容易遇到财务困难和衰退。此外，他们可能没有足够的人员来为您的组织扩大 NoSQL 数据库的使用提供服务和支持。

大型（通常是商业）软件公司通常有自己的优势：

- 大型公司拥有更广泛的覆盖范围和更多的资源——包括人力和财务资源。

如果您有一个需要快速解决的问题，这些公司可能比小公司更有能力帮助您。

大型公司比小公司拥有更广泛的经验，这意味着大公司可能已经处理过独特的边缘情况。因此，如果您有独特的需求，这些公司可能有处理过类似问题的人员。

## Finding support worldwide

您想了解是否有本地支持可用，无论是服务顾问还是工程和产品支持人员。请确保您可以在您的时区联系到他们，并且他们能流利地说您的语言。





也许您可以在签订合同前请求与他们的本地支持负责人会面。

在政府组织中，安全至关重要。在一些国家，负责审查日志文件并处理公共部门系统支持呼叫的支持人员必须拥有适当的安全许可，即使是非机密的民用系统也是如此。通常，这些严格要求是由于政府组织过去曾遭受数据丢失或被盗。如果您在公共部门工作，请务必确保这些人员可用。

## 扩展到云端

许多组织将其IT服务的交付和支持外包给第三方。在配置新硬件或应用程序时，此过程通常是持续的。这也可能成本高昂。

NoSQL数据库常用于快速解决新出现的问题。敏捷开发是交付这些问题解决方案的常态。特别是在系统需要在大约六个月内投入生产时，情况尤其如此。

许多组织现在正在转向云端，以满足其配置和服务需求，从而使新IT系统的交付更加经济高效且更加敏捷。请确保您的NoSQL数据库可以在这些环境中使用。

几款NoSQL产品在云环境中具有特定的管理功能。其管理API可以编写脚本，并与现有的系统管理工具集成。请询问您的供应商，其对您选择的云环境提供什么支持。

## 获取支持

所有复杂的IT系统都有某些功能，如果用于业务或关键任务工作，这些功能将变得至关重要。本节详细介绍了许多企业级功能，如果您运行业务关键工作负载，可能需要考虑这些功能。

## 业务或关键任务功能

如果您的系统出现故障会导致组织声誉或财务状况受损，那么从定义上讲，您的系统就是一个企业级系统。

金融服务领域的一个很好的例子是交易管理系统。银行每天交易数十亿美元。在这种情况下，如果您的系统停机一整天，那么财务和声誉成本将是巨大的——并且可能对您的业务造成致命打击。

政府系统故障的后果可能会让高管和系统实施者在政治上感到尴尬！然而，一个可能且更严重的副作用是生命和肢体的风险。例如，考虑一个监控推进部队的军事系统。如果它停机一天，部队可能会陷入危险。

在民用领域，当然在英国和欧盟，初级医疗保健系统管理着关键信息。在英国，有所谓的摘要护理记录，其中保存患者信息并在需要时共享——例如，关于过敏和药物的信息。如果有人被紧急送往医院，会查阅此记录。如果没有这些信息，可能会提供不当护理。

## 供应商声明

通常，人们会将大型企业客户与大型企业系统混淆。例如，Amazon肯定是一个大型企业组织。每个人都熟悉这个组织，因此如果供应商向Amazon销售了软件，他们自然会在营销材料中提及Amazon。但是，如果该软件用于在HR文件夹上打印标签，那么它就不是关键任务企业系统。除非您确切知道这些组织如何使用您正在考虑的NoSQL数据库，否则请对供应商的声明保持怀疑。

值得阅读这些供应商客户成功案例中的细则：

- 如果数据库用于存储客户订单和交易，那么它是关键任务企业系统。
- 如果数据库用于内部员工拼车维基页面后台，那么它绝对不是关键任务应用程序。

有些系统介于上述企业和非企业系统的定义之间。例如，考虑一个缓存电子商务网站产品缩略图的数据库。从技术上讲，电子商务应用程序是关键任务的。如果图片无法使用一整天，该公司可能会遇到重大问题。在这种情况下，不难想象零售商的声誉可能会受损。

但回到Amazon。如果您从Amazon购买这本书（请务必购买），您可能不关心缩略图。如果仅存储缩略图的数据库发生故障，您仍然可以下订单；因此，系统的这一方面并不真正是关键任务，与前面电子商务零售商系统的情况不同。

同时提及次要系统和企业客户的供应商并非试图欺骗您。软件供应商想要大肆宣传大型企业客户是很自然的事……不过您未必会听！这更多是英语语言的问题。

因此，在选择NoSQL数据库时，请注意企业客户与企业系统之间的区别。询问供应商，他们的客户究竟如何使用其数据库软件，以及该部分系统对大型企业的底线有多么关键。

## 企业系统问题

当您试图判断数据库是否适用于关键任务系统时，某些问题很明显——例如，在运行大型集群且一台服务器故障时，整体服务仍然可用。

本节将介绍这类系统维护问题，以及灾难恢复和备份。

也许不太明显的企业问题是关于系统特定部分的工作方式。企业系统的两个主要因素是持久性和安全性：

- 持久性与数据库避免数据丢失的能力有关。（您可能认为，除非数据库保证不会丢失数据，否则不应被称为数据库，但在NoSQL世界中，持久性并非理所当然。）
- 安全性对许多客户至关重要。请考虑健康记录或军事情报系统，正如我在本章前面提到的那样。

本节将这些问题视为与高可用性和灾难恢复同等重要，因为对于需要它们的组织来说，它们同样重要，甚至至关重要。我在每个小节中都包含支持这些功能的数据库示例，以便您决定哪个可能满足您的要求。

## 安全性

虽然安全性对所有应用程序都是关注点，但对于某些类型的应用程序来说，它是特别关注的问题。我之前讨论过，系统故障可能会损害金融服务和政府实体；在数据库安全性方面也是如此。

在处理安全相关问题时，您可以从多种方法中选择。本节将介绍与NoSQL数据库安全性特别相关的问题和方法。

如果您认为可以在应用程序层而非数据库中实现安全性，您是对的。但是，如果您可以购买具有内置安全功能的数据库，为什么要花费时间、精力和金钱来这样做呢？

否则，您将冒着将安全性视为事后考虑的风险，程序员将把大部分时间花在最终用户功能上，而不是花在确保数据安全等基本系统架构上。

考虑到您将花费大量资金来编写安全功能，以及如果发生安全漏洞，对您声誉和财务的风险，我建议采用*纵深防御*方法。也就是说，购买具有您所需内置安全功能的产品，而不是尝试自己开发它们或依赖应用程序开发人员来完成。

## 基于角色的访问控制

保护数据最常见的方法之一是为每条记录（或文档或图形，取决于您的数据库类型）分配一组与角色关联的权限。这就是基于角色的访问控制，简称RBAC。

考虑存储在文档（聚合）NoSQL数据库中的网站新闻稿。编辑角色可能对文档具有更新权限，而更公开的角色可能只有读取权限。

此用例需要分配*角色*权限，而不是*用户*权限。用户可以分配给一个或多个角色。因此，用户根据其角色的总和继承权限。

为给用户执行特定功能的权限而创建角色可能看起来是额外的工作，但这种方法非常有用。考虑一个转到另一个部门或完全离开的用户。您不想手动查找每个权限中提及该用户的文档并更改或删除它们。相反，只需更改该



用户在单次操作中的角色分配。使用基于角色的访问控制（RBAC）对于长期维护安全权限要容易得多。

观察数据库如何处理权限和角色继承。考虑保险公司中的核保人，可能有实习核保人、初级核保人和高级核保人，每个人对不同类型信息的访问权限逐级增加。

你可以将分配给实习核保人的权限分配给初级核保人，再加上一些额外权限。然后你可以将所有初级核保人的权限分配给高级核保人，再加上一些额外权限。不过，如果你想给所有这些角色添加额外权限，就需要做三次相同的更改。

如果你有五个角色级别，那就是五个副本。此外，每个系统都会有大量这样的角色。就我个人而言，我实在太懒了，不愿一遍又一遍地执行同样的琐碎任务。此外，这浪费了员工的时间和组织的资金。

有一个更好的方法：角色继承。

有些系统包含角色继承。在这种情况下，JuniorUnderwriter 角色继承自 TraineeUnderwriter 角色，SeniorUnderwriter 角色继承自 JuniorUnderwriter 角色。现在，要给所有角色添加权限，你只需将其添加到 TraineeUnderwriter 角色（继承的最低级别），所有角色都将继承该权限。角色继承更易于理解和维护。

角色权限逻辑通常使用 OR 逻辑实现。也就是说，如果你将三个角色——RoleA、RoleB 和 RoleC——分配给具有读取权限的记录，则用户拥有 RoleA 或 RoleB 或 RoleC 时即拥有此权限。如果你没有向记录分配角色读取权限，那么没有用户对该记录具有读取权限（当然，继承除外）。

## 机密隔离安全

对于绝大多数系统，OR 逻辑足够了。但是，有些情况下你希望使用 AND 逻辑。换句话说，用户必须同时拥有 TopSecret、OperationBuyANoSQLDatabase 和 UKManagement 角色，才能读取特定文档。

此功能被称为机密隔离安全（MarkLogic Server）或单元级安全（Apache Accumulo）。

在政府系统中，你可能有多个隔离区。示例包括分类、国籍、操作和组织单元。

每个隔离区都有多个角色。例如，分类可能有 *非密*、*机密*、*秘密* 和 *绝密* 角色与此隔离区关联。

如果记录要求一个或多个属于某个隔离区的角色对记录拥有权限，则该记录是隔离的。一条记录可能将 TopSecret:Read 分配给其权限。另一条记录可能只有 British:Read 分配给它。不过，第三条记录可能同时要求 TopSecret:Read 和 British:Read。

机密隔离安全与普通 RBAC 权限不同之处在于，你必须同时拥有 TopSecret 和 British 角色才能获得读取权限（AND 逻辑）。普通 RBAC 只需要其中一个角色（OR 逻辑）。

虽然机密隔离安全听起来像是一个非常有用的功能，并且对于军事系统可能至关重要，但许多系统在实现时并不需要此功能。

## 基于属性的访问控制（ABAC）

一个有用的安全模式是根据记录中的数据应用权限，而不是单独为记录分配权限。这可以基于元数据、单个列（Bigtable 克隆）或元素（聚合 NoSQL 数据库）的值。

一个很好的例子是文档中提到了客户姓名。你可能希望限制访问所有提及该客户的文档，仅允许那些有权访问该客户信息的人。你可以通过处理文档中的数据，并根据该数据的值应用相关安全权限，来限制对这些文档的访问。

没有 NoSQL 数据库开箱即用提供此功能。这是因为权限必须在应用程序保存数据后、但在其他应用程序或用户可以检索数据之前分配给记录。因此，此权限分配必须在事务边界内进行。

此外，很少有 NoSQL 数据库支持符合 ACID 的事务（例如 MarkLogic、FoundationDB 和 Neo4j 就支持）。你可以在第 4 章和第 21 章中找到符合 ACID 的 NoSQL 数据库示例，我将在其中更广泛地讨论 ACID 合规性。

如果数据库不支持基于文档中数据开箱即用分配权限，但支持 ACID 事务和预提交触发器，那么可以采用简单的变通方法。

通常很容易编写一个触发器，用于检查记录中是否存在某个值，并根据其值修改权限。只要数据库支持在提交过程中（而非提交后）执行此操作，你就知道可以使用简单的预提交触发器来保障数据安全。

例如，MarkLogic Server 支持完全可串行化的 ACID 事务和预提交触发器。以下是我希望支持基于属性的访问控制的一个简单 XML 文档：

```
<MeetingReport>
  <SalesPerson>jbloggs</SalesPerson>
  <Customer>ACME Corp</Customer>
  <Notes>Lorem Ipsum Dolor Sit Amet ...</Notes>
</MeetingReport>
```

MarkLogic Server 的触发器使用 W3C XQuery 语言。以下 XQuery 示例是一个简单的触发器，安装在 MarkLogic 中后，它会分配读取和写入权限：

```
xquery version "1.0-ml";
import module namespace
  tgr = "http://marklogic.com/xdmp/triggers"
  at "/MarkLogic/triggers.xqy";
declare variable $tgr:uri as xs:string external;
declare variable $tgr:trigger as node() external;
if ("ACME" = fn:doc($tgr:uri)//MeetingReport/Customer)
then
  xdmp:document-set-permissions($tgr:uri,
    xdmp:permission("seniorsales","update"),
    xdmp:permission("sales","read")
  )
else ()
```

将触发器安装在 MarkLogic Server 模块数据库中的文件 setperms.xqy 后，在 MarkLogic 的 Web 编码应用程序 Query Console 中执行以下代码以启用触发器。在默认的 MarkLogic Server 安装中，你可以在 URL http://localhost:8000/qconsole 处找到 Query Console。

以下是使用 Query Console 安装触发器的代码示例：

```
xquery version "1.0-ml";
import module namespace
  tgr="http://marklogic.com/xdmp/triggers"
  at "/MarkLogic/triggers.xqy";
tgr:create-trigger("setperms",
  "Get Sales Doc Permissions",
    tgr:trigger-data-event(
    tgr:collection-scope("meetingreports"),
    tgr:document-content("modify"),
    tgr:pre-commit({
    , tgr:trigger-module(
    xdmp:database("Modules"), "/triggers/",
    "setperms.xqy"
    , fn:true()
    },
    xdmp.default-permissions(),
    fn:false()
    }
}
```

## 身份和访问管理（IdAM）

授权用户访问信息或数据库功能是一回事，但在这样做之前，你必须确保系统“知道”用户就是她所说的那个人。这就是身份验证的作用。身份验证可以在特定数据库中进行，也可以委托给外部服务——因此有了身份和访问管理（IdAM）这一术语。

当关系型数据库推出时，身份验证方面只有少数标准——这就是为什么大多数关系型数据库至今仍使用内部数据库用户名和密码的原因。大多数 NoSQL 数据库也采用这种方法，只有少数支持外部身份验证标准。

最常见的现代标准是轻量级目录访问协议（LDAP）。有趣的是，大多数 LDAP 系统都是构建在存储系统信息的关系型数据库之上的！

NoSQL 数据库是现代发明。它们出现在现有身份验证和授权机制及标准已经存在的时代，因此许多 NoSQL 数据库都有某种方式与它们集成。

不过，从哪里开始呢？你是将 NoSQL 数据库与单个 IdAM 产品集成，还是尝试编写大量（可能未使用的）安全集成，并冒着做得很差的风险？期望 NoSQL 数据库在这方面走在前面很诱人——但让我们现实一点。没有任何软件开发人员可能支持所有不同的安全系统。

相反，每个 NoSQL 数据库都有自己的内部身份验证方案，并且通常支持插入你自己的自定义提供程序。NoSQL 数据库提供插件机制作为第一步，然后再使用此机制来实现特定标准。

虽然从勾选框练习的角度来看，缺乏安全系统集成是一个弱点，但提供插件机制实际上允许


这些数据库足够灵活，可以与您需要的任何安全系统集成。

幸运的是，LDAP是NoSQL供应商集成的首选选项之一。在Java平台上，这可能表现为对Java身份验证和授权标准（JAAS）的支持。这是一种可插拔架构，其常用插件之一是LDAP目录服务器支持。

选择NoSQL数据库时，不要纠结于某些数据库不支持您确切的身份验证服务。只要软件可以使用数据库的安全插件机制相对快速地进行调整，那就没问题。产品的功能更重要，只要它们支持安全插件。

这时，拥有商业公司支持您的NoSQL数据库的资源就很有用了——自己编写这些安全集成可能需要您的软件工程师花更长时间，甚至可能引入安全漏洞。商业公司拥有向客户提供这些集成的资源和经验。

## 外部身份验证和单点登录

支持可插拔架构而非有限预构建身份验证和授权插件集的NoSQL数据库有时是有益的。

在单点登录（SSO）领域尤其如此。SSO允许您输入单个用户名和密码，以访问企业网络上使用的任何服务。这意味着您的计算机或应用程序会话会被识别，而无需再次输入另一个密码。可以将其视为“为密码记忆力有挑战的人提供的身份验证”。

您可能已经熟悉此类系统。例如，您是否曾经登录过Gmail，然后访问YouTube，却奇怪为什么那里也已登录？这是因为两项服务都使用单一的独立登录服务——您的Google帐户。没错，这就是SSO在起作用。

在企业网络上，SSO绝对是一种享受。我们大多数人需要访问许多系统——不幸的是，在我这里是几十个系统——才能完成日常工作。

详细解释其工作原理超出了本书的范围，但通常当您首次登录网站时，会收到一个令牌。与其让计算机将密码发送到每个网站（哎呀！），不如传递这个令牌。单独来看，令牌毫无意义，因此传递它并不是安全漏洞。令牌允许应用程序向创建令牌的安全系统提出一个问题，通常是这样的：“这个令牌有效吗，这个人有权使用此服务吗？如果有，他是谁，他有什么角色？”基本上，幕后服务完成繁重工作，而不是用户。

企业网络上最常见的SSO是Microsoft Windows机器和服务器端Microsoft Active Directory提供的开箱即用自动工作的SSO。Active Directory可以在您开始工作日登录时向您颁发Kerberos令牌。登录后，当您访问企业网络上支持Kerberos SSO的任何服务时，不会再次提示输入用户名和密码。

缺点是并非所有软件服务都支持每种类型的SSO软件，它们当然也不会开箱即用自动实现。如果您计划构建一组应用程序，单个用户可能需要使用NoSQL数据库访问这些应用程序，那么请考虑使用SSO产品（谁知道呢，您可能会阻止某人的崩溃）。

不过，通常SSO令牌验证由应用程序堆栈处理，而不是由底层数据库处理。如果您正在为NoSQL数据库中存储的记录分配角色和权限，可以让数据库也使用相同的令牌，从而减少开发过程中的麻烦。

需要SSO支持的情况尤其适用于涉及文档（聚合）NoSQL数据库的用例。这类记录（文档）通常具有多种权限。大多数关系型或基于表的系统（例如Bigtable）为表中的所有行提供相同的基于角色的访问权限。不过，文档往往更加流动，会因实例而异，甚至在次要修订之间也会变化。

在数据库中支持SSO，或者至少允许添加外部身份验证安全插件，对文档数据库来说是个好主意。

## 安全认证

评估任何产品（从数据库到快递公司）的最佳标准是：“你以前在哪里做过这个？”在某些情况下，这些信息具有商业或安全敏感性。次佳标准是：“有人对您的产品进行过尽职调查吗？”

谈到安全，尤其是政府系统，组织非常不愿意分享确切的技术知识。即使在同一政府内部也是如此！在这种情况下，独立评估是与以前实施过该产品的人交谈的次佳选择。

如果软件供应商在政府机构中占有重要地位，其产品最终将用于需要独立验证的系统，用于以下任一情况：

- 特定实现——例如，联邦高安全系统的信息保障（IA）测试
- 产品的参考实现、其文档、代码审查和安全测试

政府机构有自己的认证标准，以及可用于此的各种测试实验室。在美国，一个常见的标准是寻找通用准则（CC）认证。产品根据其用途针对特定级别进行测试。最新CC标准的一个良好标准是EAL2认证。这意味着软件已按照公认的商业最佳实践进行了测试。

您可以在CESG网站（英国信息保障IA技术机构）上找到关于通用准则保障级别及其等效标准的良好介绍，网址为www.cesg.gov.uk/servicecatalogue/Common-Criteria/Pages/Common-Criteria-Assurance-Levels.aspx。

通常，企业系统在上线前会自行进行安全测试。如今，即使在处理分类级别相对较低的材料时（例如存储许多机密文件的数据库，即使是民用政府部门），这样做也很普遍。

![](img/2afea990c282e97644b1fafcb6223852_104_0.png)

如果您系统持有的信息泄露可能会对声誉、财务稳定或生命和肢体造成重大风险，请在上线前对系统进行独立认证——无论您使用哪种数据库。

## 持久性

很容易假设数据库（即设计用于存储数据的系统）始终以维护数据完整性的方式存储数据。问题是，数据不是非黑即白的安全或不安全；其持久性处于一个滑动尺度上。

持久性对任何关键任务系统都至关重要。具体要求取决于多个因素：

- 在关键任务系统中使用符合ACID的数据库是必要的。
- 使用符合ACID的数据库可以降低短期开发成本和长期维护成本。

如果需要在单个批次中更新许多记录（只有全部或零更新成功），请使用支持跨多个更新的事务的数据库。（这类NoSQL数据库数量有限。）切勿使用在数据可能不安全或事务未应用时报告事务完成的数据库。多个数据库的默认一致性设置会允许您将数据发送到数据库，而数据仅保留在RAM中，不保证写入磁盘。这意味着如果服务器主板在接下来的几秒钟内发生故障，您将面临数据丢失的风险。

## 为失败做准备

关系数据库管理系统革命为我们提供了非常可靠的信息存储系统。在许多方面，我们现在都视这些管理功能为理所当然。

不过，对于NoSQL数据库，不要假设任何事情！绝大多数NoSQL数据库出现于2005年或之后。这些数据库的开发人员大多关注构建数据存储和查询功能，而不是系统维护功能。

![](img/2afea990c282e97644b1fafcb6223852_105_0.png)

弹性是商业NoSQL供应商，或提供开源NoSQL产品扩展企业版的商业公司大显身手的时候。这些付费版本通常包含系统管理员在大型数据库系统中习惯的更多管理便利功能。权衡这些企业版的成本与从备份恢复的便捷性，不要一概拒绝商业软件，因为长时间停机的成本可能远高于软件许可证的成本。

在选择需要能够抵御单个硬件故障的NoSQL数据库时，请注意以下功能。

## 高可用性（HA）

HA是指系统部分故障时服务保持在线的能力。在NoSQL数据库中，这通常意味着数据库集群在集群中单个（或有限数量）数据库服务器故障时仍能保持在线，继续处理所有用户请求。一些用户可能需要重复其操作，但整个服务不会中断。

通常，HA需要共享存储系统（如NAS或SAN）或数据的存储副本。例如，Hadoop集群存储所有数据


在本地运行，但通常会将数据复制两份（即产生三份副本），以便在主存储节点故障时，数据仍然可访问。MarkLogic Server 可以使用共享存储或本地复制存储运行。一些提供分片功能的 NoSQL 数据库不会复制其数据，或者仅为了只读目的进行复制。因此，丢失单个节点意味着某些数据无法更新，直到该节点被修复。

## 灾难恢复 (DR)

DR 往往被戏剧性地描述为从核弹击中你的主数据中心中恢复。不过，更可能的情况是，一名挖掘机驾驶员刚好把你数据中心的互联网电缆切断了。

无论原因是什么，如果你的系统是任务关键型的，拥有一个备用的热备数据中心，其中包含最新的数据副本并可在几分钟内投入使用，是必须的。通常，第二个集群是主数据中心集群的精确副本。

![](img/2afea990c282e97644b1fafcb6223852_106_0.png)

我见过有人为 DR 集群指定的服务器比主集群少。然而，这样做会增加双重故障的几率！毕竟，如果你的主服务中断 20 分钟，当集群重新上线时，你可能会面临正常的日常使用量加上一批准备访问你 DR 集群的用户积压。因此，为 DR 中心指定相同或更多的硬件——而不是更少。停机时间越短（理应在几分钟内），你就越有可能在主站点和 DR 站点使用完全相同的配置。

## 纵向扩展

NoSQL 数据库在设计时就充分考虑了可扩展性。因此，绝大多数 NoSQL 数据库都在多个系统上实现了集群。不过，并非所有 NoSQL 数据库都一样，因此你需要了解基础之外的可扩展性问题。

在接下来的小节中，我承诺避免过于技术化的解释（例如特定集群查询处理算法的细节），只讨论影响时间和金钱成本的可扩展性问题。

## 查询可扩展性

一些 NoSQL 数据库的设计更侧重于查询可扩展性而非数据可扩展性。也就是说，它们牺牲可存储的最大数据量，以换取更快的查询处理速度。图数据库就是很好的例子。

像“找出与这些主题最匹配的该图的子图”这样非常复杂的图查询，需要比较许多存储数据实体（或图数据库术语中的主题）之间的链接。由于查询需要关于项目之间链接的数据，将这些数据存储在多个节点上会产生大量网络流量。

因此，许多图数据库将整个图存储在单个节点上。这使得查询速度很快，但这也意味着你获得的唯一多服务器可扩展性就是数据的多个只读副本，以协助多个查询系统。

相反，像 MongoDB 或 MarkLogic 这样的文档数据库可能将文档存储在各种服务器（或数据库节点）上。由于查询返回一组文档，并且每个文档仅存在于单个节点上（当然不包括故障转移副本），因此将查询传递给每个 20 个数据库节点，然后以最少的网络通信关联结果是很容易的。

每个文档都是自包含的，并且仅由存储该文档的数据库节点针对查询进行评估。这与 Hadoop MapReduce 使用的相同的 MapReduce 分布式查询模式。

在正确的层级存储你的信息意味着查询可以快速评估。将关于处理其调度、类型、频道、系列和品牌的节目信息存储在单个文档中，比在查询时执行复杂的连接更容易查询。

![](img/2afea990c282e97644b1fafcb6223852_107_0.png)

这是关系数据库理论中“物化视图与连接”的旧争论，在 NoSQL 世界中被重新构思。

在文档数据库中，你可以围绕系列、节目、频道和类型对单个文档进行反规范化，将每个组合合并为一个文档。因此，你会有一个单一文档，例如，“Doctor Who 第 5 季第 1 集将于 2015 年 3 月 3 日 20:00 在 BBC 1 播出”，而不是一个复杂的关系记录网络，其中包含必须在查询时评估的链接。

对于互联网回看电视服务，查询反规范化的文档集就像说“返回所有提及 'Doctor Who' 和 'Series 5' 且当前时间在播出时间之后的文档”一样简单。没有连接的概念，也没有去跨多个记录（在此情况下为文档）边界查看的概念。

反规范化确实意味着数据冗余。这仅仅是存储和更新速度与查询速度之间的权衡。这与你在关系数据库中创建视图时习惯的权衡相同，应该以同样的方式理解——即作为提高查询性能的一种方式，而非数据库软件本身的局限性。

## 集群可扩展性

如果你的数据超出预期增长，该怎么办？如果你在特定日发布新产品，订单量暴增，该怎么办？你如何在不过度浪费资源的前提下，足够快地应对这种意外情况？

一些 NoSQL 数据库支持横向扩展和缩容。这对于在 Amazon 或 Microsoft Azure 等公共云上的软件即服务（SaaS）解决方案尤其有用。

横向扩展是指在达到某个系统指标时，自动启动新的数据库实例并将其加入集群的能力。例如，查询节点的 CPU 使用率持续十分钟以上超过 80%。

集群横向扩展支持应包括自动化功能（而不仅仅是针对系统管理员的警报）以及与 AWS 等云管理软件的集成。数据库还应能够在活动集群上进行扩展，而无需任何系统停机。

横向扩展中最困难的部分可能是在新节点启动后重新平衡数据。除非你将数据均匀地分布在所有节点上，否则启动新节点对查询处理问题帮助不大。如果不重新平衡数据，那么数据很少或没有数据的服务器会快得飞起，而其他服务器则会很慢。在系统使用过程中支持透明的自动数据重新平衡，可以快速解决此问题，且无需管理员干预。

自动重新平衡只能在符合 ACID 的 NoSQL 数据库上可靠地实现。如果在非 ACID 合规的数据库上实现它，你的查询在重新平衡过程中可能会检测到重复记录，或者完全遗漏记录，存在风险。

现在，你解决了高使用量问题，运行的硬件数量是之前的两倍。你的促销活动结束了，炒作也随之消退，系统使用量降低了——但你仍在为所有这些硬件付费！

支持自动缩容很有帮助。例如，当集群中节点的 CPU 使用率为 20% 时，它可以减少节点数量。这意味着需要重新平衡支持（将即将关闭的节点上的数据移动到仍将保持在线的节点上）。拥有此功能可以大大降低公共云上的成本。

缩容是一项复杂的功能，实现起来仍然非常罕见。在撰写本文时，只有 MarkLogic Server 可以在 Amazon 上执行自动缩容。MarkLogic Server 还有一个 API，你可以使用它将横向扩展/缩容功能与其他公共和私有云管理软件集成。

## 验收测试

新闻网站经常提到关于大型系统的故事，其中一次“更新”造成了重大混乱。这些情况发生在政府和银行系统中。当它们发生时，会非常公开地发生，并给责任组织的声誉带来巨大损失。

通过在上线前对测试进行大量投资，特别是用户验收测试（UAT），通常可以避免这些问题。即使你认为是次要更新的事情，也可能会惹恼并疏远客户。

![](img/2afea990c282e97644b1fafcb6223852_109_0.png)

不要为了赶进度而减少测试。相反，应该增加测试。错过开发截止日期意味着工作可能比你最初认为的更复杂。这意味着你应该测试得更多，而不是更少。

Y2K 错误的截止日期是绝对不能推迟的。然而，绝大多数系统，甚至重要的国家系统，都被赋予了人们希望系统运行的人为时间表，而不是 IT 专业人员确定系统能够工作的时间表。

![](img/2afea990c282e97644b1fafcb6223852_109_1.png)

信任你的 IT 专业人员或你聘请参与项目的顾问。延迟发生有很多原因（通常是因为 IT 专业人员正在努力让事情运行得更好）。

说到测试，那句老话是对的——你只有一次机会留下第一印象。

## 监控

你的系统已经构建并上线了。现在，我们都可以退休了，对吧？错了！这可能看起来反直觉，但就像一具衰老虚弱的身体一样，软件也会随时间而故障。

也许发生了升级，使得之前正常工作的子系统变得不可靠。也许你修复了一个错误，却后来发现了性能问题。





补丁上线。或者甚至有些系统停止支持，需要完全更换。

这一切都意味着额外的工作。你可以通过以下两种方式之一发现问题：

- 你会接到用户或客户的愤怒电话，因为对他们至关重要的某个东西出了故障。
- 你自己的系统监控软件在问题变得严重之前发现潜在问题。

监控分为两大形式：

- 系统监控监视数据库、存储和网络连接等组件。这是第一种形式，你可以在不进行任何数据库或应用程序特定工作的情况下启用它。
- 应用程序监控在问题导致系统崩溃之前发现潜在的性能问题。

例如，一个“简单的bug修复”在测试时可能没问题，但上线后可能会导致性能问题。

发现数据库部分性能问题原因的唯一方法是监控应用程序。也许bug修复改变了特定查询的执行方式。也许原本一个应用程序查询产生一个数据库查询，现在却为同一个操作生成五个数据库查询。

这个问题会导致性能下降，但如果你不知道应用程序中有故障的代码确切位置，就无法将性能问题与bug修复联系起来。如果没有某种形式的应用程序监控，诊断问题将是不可能的。

![](img/2afea990c282e97644b1fafcb6223852_110_0.png)

在高级应用程序监控方面，许多NoSQL数据库仍在赶上进度。开源NoSQL数据库通常没有针对这一问题的功能。要获得这些功能，你必须从开发该软件的商业供应商处购买昂贵的支持。

![](img/2afea990c282e97644b1fafcb6223852_110_1.png)

理想情况下，你至少需要一种方法来确定

- 哪些查询或内部进程完成所需时间最长
- 哪个应用程序或用户请求执行这些查询或进程

同样理想的是，一个允许你深入特定数据库节点上特定应用程序查询的监控仪表板很有帮助。这样，你可能能够列出高度分布式数据库中单个节点上的正在执行的查询。此时查看进程详细信息（例如，正在执行的完整查询或触发器模块）可以大大减少实时系统调试时间。

![](img/2afea990c282e97644b1fafcb6223852_111_0.png)

快速调试会使你的应用程序团队发现潜在问题并回滚错误的更新，例如，在用户给你打电话之前。在极端情况下，有效的监控可以防止运行良好的系统在高峰期彻底停摆。

一旦发现问题，为了防止问题重复发生，重要的是建议你的测试团队在下一个bug修复测试周期中加入针对该问题的测试。

随着时间的推移，详细的监控会带来多倍的回报，尽管给节省的资金定下确切数字很难，而且你肯定无法事先真正量化这个数字。

我曾为多家软件供应商工作，见过许多客户在发生重大（有时是公开的）故障之前都不愿为监控或支持付费。然而，从那时起，他们都确保自己会这样做。

# 第二部分

## 键值存储

### 在本部分中 . . .

- 细分你的客户以实现更精准的定位。
- 通过用户画像更好地了解你的客户细分群体。
- 找出不同客户为你的公司带来的价值。
- 访问 www.dummies.com/extras/nosql 获取精彩的Dummies在线内容。

## 第4章

## 键值存储的常见功能

### 本章内容

- 确保你的数据始终可用
- 决定如何为你的数据添加键
- 在键值存储中管理你的数据

键值存储是简单直接的存储，通常将所有值处理委托给应用程序代码本身。与其他类型的NoSQL数据库一样，它们在普通服务器集群上高度分布。

键值存储的一个特别好处是其简单性。例如，Redis只有20,000行代码！它可以轻松快速地嵌入到应用程序中。

吞吐量是关键。许多使用键值存储的人会牺牲数据库功能以换取更好的性能。键值存储缺乏二级索引，许多存储为了最大化吞吐量而放弃对数据副本的同步更新（因此也放弃了保证的事务一致性）。

在本章中，我将介绍如何配置键值存储，以确保无论集群中的数据库服务器发生什么情况，你的数据始终可用。

键值存储还对如何为存储建模数据施加一些限制。我将讨论这方面的最佳策略，包括为数据记录设置适当键的信息以及索引策略。

### 管理可用性

与其他NoSQL数据库类型一样，使用键值存储时，你可以用一致性换取一定的可用性。键值存储通常提供广泛的一致性和持久性模型——即在可用性与分区容忍性之间，以及一致性与分区容忍性之间进行权衡。

有些键值存储在一致性方面走得更远，放弃BASE而支持完全的ACID事务一致性。了解在哪里划清界限可以帮助你缩短为你的用例考虑的潜在数据库列表。

### 权衡一致性

键值存储通常会牺牲数据的一致性（即在更新后立即始终能够读取值的最新副本的能力），以改善写入时间。

Voldemort、Riak和Oracle NoSQL都是_最终一致的_键值存储。它们使用一种称为_读取修复_的方法。读取修复涉及以下两个步骤：

- 1. 读取记录时，确定键的几个可用值中哪一个是最新且最有效的。
- 2. 如果无法确定最新值，则数据库客户端会看到所有值选项，并自行决定。

![](img/2afea990c282e97644b1fafcb6223852_115_0.png)

使用最终一致性键值存储的良好示例包括发送社交媒体帖子和向目标用户投放广告。如果推文延迟到达或显示五分钟前的广告，也不会造成灾难性的数据丢失。

### 实现ACID支持

Aerospike和Redis是最终一致性的显著例外。两者都使用无共享集群，这意味着每个键都有以下内容：

- 主节点：只有主节点为单个键提供答案，这确保你拥有最新副本。
- 多个从节点副本：这些包含主节点上所有数据的副本。Aerospike通过允许在事务标记为对数据库客户端完成之前立即将修改刷新到磁盘，从而提供完全的ACID事务一致性。

Aerospike能够以非常高的速度做到这一点（这反驳了拥有ACID会降低写入速度的说法）。Aerospike本地处理用于数据写入的原始SSD，方法是绕过较慢操作系统的文件系统支持。

当然，更多SSD意味着更高的服务器成本。你可能会决定使用Redis（配置为数据到达时立即刷新到磁盘）已经足够快，并能为你的需求提供足够的持久性。Redis的默认设置是每隔几秒将数据刷新到磁盘，如果服务器失败，会留下一个很小的潜在数据丢失窗口。

以下是一些你可能需要ACID合规键值存储的示例：

- 在接收实验所需的传感器数据时。
- 在必须保证收据的消息系统中。
- 例如，Redis提供了一个发布/订阅机制，充当消息服务器后端。该功能结合ACID支持，允许持久消息传递。

### 管理键

键值存储的快速读取能力源于其使用明确定义的键。这些键通常经过哈希处理，这为键值存储提供了一种非常可预测的方法来确定数据驻留在哪个分区（因此是哪个服务器）上。特定服务器管理一个或多个分区。

一个好的键使你能够唯一标识回答查询的单个记录，而无需查看该记录中的任何值。一个坏键将要求你的应用程序代码解释你的记录，以确定它是否确实匹配查询。





如果你没有设计好你的键，可能会导致某台服务器的负载远高于其他服务器，从而导致性能不佳。例如，使用当前系统时间作为键，会将所有新数据推送到集群中的最后一个节点，这会导致再平衡的噩梦场景。（这类似于我吃汉堡时发生的情况。我往同一个大桶——我的嘴里——塞得越多，速度就越慢！）

### 分区

分区设计很重要，因为某些键值存储（例如 Oracle NoSQL）在集群创建后不允许修改分区数量。不过，它们在服务器之间的分布可以修改。因此，请从一开始就使用大量分区，以便将来可以分散。

分区的一个示例是 Voldemort 的一致性哈希方法，如图 4-1 所示。这里你可以看到相同的分区最初分布在三台服务器上，后来分布在四台服务器上。分区数量保持不变，但它们在服务器之间的分配不同。副本也是如此。

![](img/2afea990c282e97644b1fafcb6223852_117_0.png)

图 4-1：Voldemort 中的一致性哈希分区分配。

12 个分区，3 个节点

12 个分区，4 个节点

### 访问分区上的数据

键值存储高度分布式，没有单点故障。这意味着不需要主协调节点来跟踪集群中的服务器。集群管理由服务器中节点之间的聊天协议自动完成。

你可以在客户端驱动程序中使用一个技巧，以榨取检索和存储键值的最大性能——客户端驱动程序会跟踪哪些服务器持有哪个范围的键。因此，客户端驱动程序始终知道应该与哪台服务器通信。

大多数数据库（包括 NoSQL）会将请求转发给集群的所有成员。该集群要么在内部接受写入，要么在幕后将其转发给正确的节点。这种设置意味着节点之间可能会发生额外的网络往返，从而增加延迟。

为了避免发现延迟，大多数键值存储的客户端驱动程序会维护集群中当前节点的元数据列表，以及每个节点管理的分区键范围。这样，客户端驱动程序可以联系正确的服务器，从而使操作更快。

如果向集群添加新节点且元数据已过时，集群会通知客户端驱动程序，然后客户端驱动程序在重新发送请求到正确节点之前下载最新的集群元数据。这样，在开发期间可以以最小的开销维持最大吞吐量。另一个副作用是，不需要负载均衡器将查询传递给下一个可用或最不繁忙的服务器——只有一台服务器（或只读副本服务器）会收到客户端请求，因此不需要负载均衡。

### 管理数据

一旦你妥善管理了键，就可以开始设计如何存储数据，并确保数据安全且始终可访问，以便你完成所需的工作，本节将对此进行说明。

## 键值存储中的数据类型

键值存储通常充当二进制数据的“桶”。某些数据库确实提供强大的内部数据类型甚至架构支持。其他数据库只是在其客户端驱动程序中提供方便的辅助函数，用于将常见的应用程序数据结构序列化到键值存储中。示例包括映射、列表和有序集合。

Oracle NoSQL 可以在两种模式下运行：

- 简单的二进制存储
- 高度结构化的 Avro 架构支持

Avro 架构类似于关系数据库架构——对存储在数据库中的 JavaScript 对象表示法 (JSON) 数据强制执行一组非常严格的格式规则，如下所示：

```
{username: "afowler", sessionid: 13452673, since: 1408318745, theme: "bluesky"}
```

你使用 JSON 文档定义 Avro 架构。这是先前显示的存储数据的 Avro 架构示例：

```
{"type": "record", "name": "UserSession", "fields": [
{"name": "username", "type": ["string", "null"]},
{"name": "sessionid", "type": "int"},
{"name": "since", "type": "long"},
{"name": "theme", "type": ["string", "null"]}
]}
```

当架构很重要时，Avro 架构为数据库提供了非常强的类型。在前面的示例中，你可以看到字符串数据、数字会话 ID、日期（自 Unix 纪元以来的毫秒数，作为长整数）以及用于网站主题的个性化设置。

还要注意，username 和 theme 的类型有两个选项——字符串和 null，这就是你指示 Oracle NoSQL 允许 null 值的方式。我本可以将其保留为字符串，并提供一个额外的配置参数“default”: “bluesky”。

其他 NoSQL 数据库对具有 JSON 内容的值的任何任意属性提供二级索引。例如，Riak 基于 _文档分区_ 提供二级索引——基本上，JSON 文档中的已知属性会带有类型进行索引。这允许范围查询（小于或大于），此外还支持简单的等于和不等于比较。Riak 能够在没有严格架构的情况下提供范围查询——只需简单的索引定义。如果数据存在，它就会被添加到索引中。

## 复制数据

将相同数据的多个副本存储在其他服务器甚至服务器机架中，有助于确保在一台服务器故障时数据的可用性。服务器故障主要发生在同一集群中。

你可以以两种主要方式操作副本：

- **主从：** 所有读写操作都发生在主节点。只有在主节点故障时，从节点才会接管并接收请求。

主从复制通常用于符合 ACID 的键值存储。为了实现最大一致性，主存储会先写入，所有副本都会在事务完成前更新。这种机制称为 _两阶段提交_，会在副本上产生额外的网络和处理时间。

- **主主：** 读写操作可以在管理某个键的所有节点上进行。不存在“主”分区所有者的概念。

主主副本通常是最终一致的，集群会执行自动操作来确定键的最新值并删除较旧的过时值。

在大多数键值存储中，这种情况发生得很慢——在读取时发生。Riak 是这里的例外，因为它有一个反熵服务，在正常操作期间检查一致性。

## 版本化数据

为了启用自动冲突解决，你需要一种机制来指示数据的最新版本。最终一致的键值存储以不同的方式实现冲突解决。

Riak 使用向量时钟机制来预测哪个副本是最新的。其他键值存储使用简单的时间戳来指示过时性。当无法自动解决冲突时，两个数据副本都会发送到客户端。将冲突数据发送到客户端可能发生在以下情况：

1. 客户端 1 向副本 A 写入 'Adam: [likes: Cheese]'。
2. 副本 A 将数据复制到副本 B。
3. 客户端 1 将副本 A 上的数据更新为 'Adam: {likes: Cheese, hates: sunlight}'。

此时，副本 A 没有足够的时间将最新数据复制到副本 B。

4. 客户端 2 将副本 B 上的数据更新为 'Adam: {likes: Dogs, hates: kangaroos}'。

此时，副本 A 和副本 B 处于冲突状态，数据库集群无法自动解决差异。

另一种机制是使用时间戳并信任它们来指示最新数据。在这种情况下，应用程序在更新值之前检查时间戳是否读取了最新值，这是常识。它们正在检查检查并设置机制，基本上意味着“如果最新版本仍然是版本 2，则保存我的版本 3”。这种机制有时被称为读取匹配更新 (RMU) 或读取匹配写入 (RMW)。这种机制是 Oracle NoSQL、Redis、Riak 和 Voldemort 采用的默认机制。





## 企业中的键值存储

### 本章内容

- 确保你有足够的空间存储数据
- 在实现中更快实现价值

键值存储的核心在于快速存储和检索。如果你需要键值存储，那么从定义上讲，你需要大规模扩展，并确保数据库的最大性能。这种高速是以更高级的数据库功能为代价的——这些功能会增加每个请求的处理时间。

由于专为高速设计，键值存储具有简单的架构，可让你快速创建应用。了解一些简单的方法可以大大减少部署所花费的时间。对于大规模企业系统，这些功能是必不可少的。

在本章中，我将介绍如何确保你的键值存储不仅快速，还能更快实现生产力（和成本节约）。我还将提到如何在节省资源（如磁盘空间）的同时做到这一点。

## 扩展

扩展非常重要，以确保随着你的应用和业务增长，你能够处理新上线的用户和数据。扩展的某些方面很难同时实现——例如，在同时最大化读取速度的同时处理高速数据摄入的能力。

键值存储非常适合高速数据摄入。如果你有一个已知且可预测的主键，你可以轻松使用该键存储和检索数据。如果键的设计能确保集群中所有服务器上新数据均匀分布，那就更好了。

![](img/2afea990c282e97644b1fafcb6223852_123_0.png)

避免使用递增数字的传统方法。相反，使用通用唯一标识符（UUID）。UUID是一个长字母数字字符串，从统计学上讲不太可能已经被使用。

使用UUID意味着从统计学上讲，你在键上创建的每个分区都会接收到均匀的新数据量。这种方法可以均衡集群中的摄入负载。一个分区将包含以例如0000到1999开头的键。

不幸的是，记录越多，键冲突的可能性就越大，即使使用UUID也是如此。这时你可以使用时间戳——拼接在UUID之后——来帮助确保唯一性。

无需复杂的索引或查询功能，键值存储就能确保数据的最大摄入速度。实现快速存储所需的数据库相对简单，但你需要考虑以下硬件：

![](img/2afea990c282e97644b1fafcb6223852_123_1.png)

- 内存：许多数据库首先写入内存存储区，并仅定期将数据检查点到磁盘。

写入RAM很快，因此选择支持内存写入的数据库是个好主意，以提供更高的吞吐量。

- SSD：高速闪存存储非常适合存储大量同步写入——例如，将大块内存中的新数据卸载到磁盘，以便为新数据保留RAM。使用高质量的SSD可以利用这种写入速度优势。一些数据库，例如Aerospike，原生支持SSD存储以提供最大吞吐量。

- 磁盘阵列：与使用一块大磁盘相比，使用更多主轴（即更多磁盘）但容量较小始终更好。使用10K RPM旋转磁盘作为最终层，并考虑使用RAID 10的高性能RAID卡。RAID 10允许将新写入的数据分割到许多磁盘上，最大化吞吐量。它还有一个方便的好处，即在硬盘故障时保留数据的额外副本。

## 简单数据模型 – 快速检索

将操作所需的所有数据都存储在单个键上意味着，如果你需要数据，只需执行一次数据库读取。尽量减少执行特定任务所需的读取次数，可以减轻数据库集群的负载并加快应用程序速度。

如果你需要按内容检索数据，请使用索引桶。假设你想检索从13号仓库发出的所有订单。（当然，假设你不担心包裹的超自然内容）

键值存储不以其二级索引功能而闻名。有时，为这些查找创建自己的“术语列表”存储更好。使用仓库ID作为键，使用包含订单ID的列表作为值，可以让你快速查找给定仓库的所有订单。

## 内存缓存

如果你向所有网站访问者提供根据销售情况的当前前十名歌曲，那么你的许多查询都会看起来相同。此外，选择具有内存值缓存的数据库将改善对前十名歌曲信息的重复读取。

Aerospike的显著特点在于，它可以根据你是面临高摄入负载还是高查询负载，动态重新确定内存使用的优先级。如果你的负载在一天中有所变化，你可能需要考虑使用Aerospike。

你还可以将Redis或类似的键值存储用作仅用于缓存的二级层。Redis经常与不提供自身高速读取缓存的NoSQL数据库一起使用。

在主数据库前面设置缓存通常是一种良好的做法。如果你遭受分布式拒绝服务（DDoS）攻击，缓存将承受巨大压力，但底层数据库将照常运行。

## 减少实现价值的时间

实现价值的时间是指从启动IT项目到能够实现业务效益所需的时间。这可以是成本降低或开展新业务等有形效益，也可以是提供更好的客户服务或产品等无形效益。

就数据模型而言，键值存储是最简单的NoSQL数据库。因此，你可以快速构建应用程序，尤其是如果你应用几个关键原则，包括审查你如何管理数据结构，我将在下一部分介绍。

## 使用简单结构

就数据格式而言，键值存储比关系型数据库更灵活。利用这种灵活性来最大化应用程序的吞吐率。例如，如果你正在存储地图瓦片，请将它们以十六进制格式存储，以便可以在浏览器中立即呈现。

在你的应用程序中，存储易于使用且不需要大量处理时间的结构。这些结构可以是简单的内置类型，如整数、字符串和日期，也可以是更复杂的结构，如列表、有序集，甚至是作为字符串存储的JSON文档。

![](img/2afea990c282e97644b1fafcb6223852_125_0.png)

因为它可以被JavaScript Web应用程序直接解释，所以使用JSON来存储简单的Web应用状态或偏好设置。如果你正在存储日志数据，请以最适合检索和分析的格式存储。

为你的应用程序使用最合适的结构，而不是为你的数据库管理员。还要考虑时间对数据库的影响。你将来是否想要修改数据结构以支持新功能？

![](img/2afea990c282e97644b1fafcb6223852_125_1.png)

数据结构会随时间变化。灵活的JSON文档优于CSV数据文件或固定宽度数据文件，因为JSON结构可以轻松随时间变化，而无需考虑新增或删除的属性。更改存储在键值存储中的CSV文件中的一列，你必须更新应用程序的所有代码！JSON文档不是这样，旧代码会简单地忽略新属性。

## 复杂结构处理

如果你有复杂的相互关联的数据集，请仔细考虑键值存储中的数据结构。我最好的建议是以允许轻松检索的方式存储数据集。不要将八个项目分别存储（这将需要八次读取），而是反规范化数据——在摄入时将数据写入同一条记录——这样以后只需要一次读取。这确实意味着某些数据会被多次存储。一个示例是在订单文档中存储客户姓名。虽然这在许多订单中存储了客户姓名，但这意味着在显示订单摘要时你


不必发现 customer_number-12 的值表示 A. Fowler 先生——从而避免额外的读取请求。

反规范化消耗的磁盘空间比关系型数据库的范式更多，但大大提高了查询吞吐量。它是关系型数据库中物化视图的 NoSQL 等价物。你正在用存储空间换取速度——这是计算机科学中的经典权衡。

对于我这一代的计算机科学家来说，保留同一数据的多个副本被视为异端邪说。这简直是低效的。我们的关系型数据库讲师会把我们当早餐吃掉。

然而，鉴于当前存储成本低廉且现代应用需求不断增加，在读取数据时牺牲存储来换取速度要好得多。因此，请将反规范化视为朋友。

## 第 6 章

## 键值使用案例

### 本章内容

- 处理临时用户信息
- 管理数据的高速缓存

键值存储可以惊人地扩展，这种能力体现在它们的各种使用方式中。也许你需要每秒投放数十万条定向网络广告，可能面向不同国家、不同语言和不同类别网站的用户。速度至关重要。你希望广告随网页一起出现，以免广告拖慢用户体验。当人们访问博客寻找信息时，他们想看的是博客，而不是等待广告。

另一方面，也许你有一个全球分布的 Web 应用程序，需要存储会话信息或用户偏好，但不想用这些数据堵塞事务数据库系统。或者你的需求可能更简单。你只需要从另一个系统缓存数据，但以非常高的速度提供服务。

无论你的高速检索需求是什么，键值 NoSQL 存储都能提供帮助。

### 管理用户信息

存在任务关键数据，也存在支持数据。任务关键数据出现稍微慢一点没关系，因为你想确保它安全且得到妥善管理。但你不希望应用程序的支持数据阻碍整体事务和用户体验。虽然支持数据的价值可能较低，但其扩展需求很大——通常通过在不到十毫秒内提供查询响应来实现。大部分此类支持数据帮助用户访问系统、根据自身需求定制服务，或查找其他可用的服务或产品。

### 投放网络广告

虽然广告对在网上推广商品或服务的公司至关重要，但对许多用户的网页浏览体验来说并非必不可少。然而，网页加载时间对他们很重要，一旦缓慢投放的广告开始增加页面加载时间，用户就会开始转向替代的、更快的网站。

因此，快速投放广告是一个关键问题。不过，这并非易事。向哪个用户展示哪个广告取决于大量因素，这些因素通常由用户的在线跟踪活动、语言和位置等因素决定。

将广告投放给正确客户的公司会获得更多点击，从而获得更多利润。然而，定向广告业务正变得越来越科学。

键值存储主要由网络广告公司使用。（你可以在键值 NoSQL 厂商的网站上找到此类用例的案例研究。）利用其专有软件，这些公司使用一组因素来确定用户想要什么或感兴趣什么，以便能够有效地向该用户投放广告。你可以将这组因素视为一个键，正是这个复合键指向最具吸引力的广告。投放广告所需的一切都作为键值存储中的值保存。

如果你需要基于一组已知因素快速提供数据，那么键值存储是一个绝佳的选择。你只需要有效地设置键即可。

要设置键，请对哪些广告与每个综合人群画像相关进行一些离线分析。如果你掌握的访问用户信息是国家、语言以及在 Amazon 上喜爱的购买类别，那么一个合适的键可能是 UK-english-guitars。

这样可以避免在广告投放时执行任何复杂查询——只需将这些字段连接起来形成键，然后请求该键的值即可。

### 处理用户会话

你可以为事务数据花再多的钱建设一流的数据中心，但如果你的网站很慢，人们会说你的整个服务很慢。事实上，当公司和政府推出无法承受负载的新在线服务时，媒体会把它们当早餐吃掉。

通常，问题不在于主处理系统宕机，而在于用户身份或会话处理不当。也许用户名未被缓存，或者每个请求都需要从应用服务器打开一个新会话，而不是在请求之间缓存这些信息。

用户会话可以跟踪用户如何浏览应用程序，在每个页面上添加数据。然后可以在旅程结束时通过一次数据库操作保存这些数据，而不是在许多页面请求中发送一系列小请求。用户通常不介意点击保存按钮后等待几秒钟。在低延迟网站上提供有效的用户会话有几个好处：

- 用户（即将成为客户！）获得良好的服务。
- 部分完整的数据不会保存到你的主后端事务数据库中。

网站使用 Cookie 来跟踪用户与网站的交互。Cookie 是与唯一 ID 关联的小文件，就像键值存储中的一条记录。服务器使用这些 Cookie 来识别用户在第二次或后续请求时是否已知，因此服务器需要使用这些数据快速获取会话。这样一来，当用户登录时，网站就能识别他们是谁、访问了哪些页面，以及正在查找什么信息。

这个唯一 ID 通常是一个随机数，也许是我们的老朋友，通用唯一标识符（UUID）。网站可能需要存储各种类型的数据。通常，这些数据是短暂的——持续时间为一个用户会话，也许只有几分钟。

因此，键值存储非常适合以高速存储和检索会话数据。一旦超过时间戳，就能将数据墓碑化（即删除）的能力也很有用。这样一来，应用程序不需要在每个请求中检查会话的时间戳——如果会话不在数据库中，它就已被墓碑化。因此，会话不再有效，这减轻了应用程序员的一些管理负担。

### 支持个性化

与用户会话要求类似，但寿命更长的是用户服务个性化的概念。这是前端应用程序由用户为其特定需求进行配置的地方。

同样，这是前端的次要数据类型，而不是系统内的主要事务数据。例如，想象你有一个主数据库，显示所有团队的工作量、他们正在处理的当前案件文件以及所有相关数据。这是应用程序的主数据。也许它存储在 Oracle 关系型数据库或 MarkLogic NoSQL 文档数据库中。

数据的使用方式可能不同。例如，一个用户可能只想查看其团队工作量的摘要，而经理可能想跟踪团队中的所有员工。

这些用户正在接收同一数据的不同个性化视图。这些视图偏好需要保存在某个地方。你可能不希望用这些个性化数据过载你的案件数据库；它特定于前端应用程序，而不是核心案件管理系统。

使用包含用户 ID（不是会话 ID）和服务名称的复合键的键值存储，允许你将个性化设置作为值存储，从而使查找非常快速，并防止主系统的性能受到负面影响。

### 高速数据缓存

想象你是一名银行柜员，与另外三位同事一起工作。你们每人都有一排待服务的人。然而，有一位客户不断排队询问他的支票是否已兑现以及金额是否已入账。当你回答他时，他没有离开，而是又排到队尾。

这个小查询的重复增加了你的工作量，因此队列不断增长，直到所有客户都对等待查询的时间感到不满。

同样的类比也适用于 NoSQL 数据库。想象每个银行柜员实际上是 NoSQL 数据库集群中的一个数据分区。一遍又一遍地问同一个问题——无论数据是否存在——会像重新排队的客户一样给系统带来压力。最好是让他在手机上查看网上银行。应用程序缓存客户最近的银行余额和已处理的交易，从而减轻柜员和核心银行系统的负载。

高速内存缓存提供了这种缓存功能，而无需单独的应用程序级缓存层。这降低了总拥有成本，并使开发高性能应用程序更快、更容易。




## 降低金融服务的延迟

许多复杂的金融交易处理系统构建在大型机或关系型数据库之上。运营专有大型机的银行通常按其处理量付费，因此必须监控总处理量，尤其是在使用大型机系统时。通过缓存常见查询的所有通用响应，可最大限度地降低大型机使用的影响和成本。

考虑银行用于同业拆借的最新利率列表。为这些利率设置一分钟的过期超时（staleness timeout），即过期时将其删除。如果系统每分钟有数千笔交易，这种方法可将主系统的处理量削减 98%。这意味着处理的大型机指令大幅减少，或所需的昂贵 Oracle 服务器许可更少。

将结构化查询语言（SQL）“where”子句中使用的相同信息作为键，可实现快速访问。如果信息不存在，则查询后端数据库并将结果缓存一分钟。

所以在关系型数据库应用中，如果你有

```
select ExchangeRate from ExchangeRateTable where
FromCurrency='GBP' and ToCurrency='EUR';
```

你可以使用键值模型对其进行建模，如下所示：

```
Bucket: ExchangeRateTable
Key: GBP:EUR, Value: 1.8
```

在这种情况下，不需要二级索引和复杂的“where”子句；你只需从单个桶中获取单个唯一键值。

## 第 7 章

## 键值存储产品

### 本章内容

- 确保数据以最快速度检索
- 利用闪存存储速度
- 在键值存储下使用可插拔存储引擎
- 在集群中分离数据存储和分发
- 网络故障时处理分区

一些应用需要以高速存储信息以供日后分析或访问。另一些应用则专注于以最快速度响应数据请求。无论您的用例是什么，当速度至关重要时，键值存储占据主导地位。其简单的处理和数据模型可适应各种用例。

您可以找到许多 NoSQL 键值存储，各有其细分领域。了解这些细分领域及每种选项的独特优势，是为您特定业务问题选择最佳解决方案的途径。

在本章中，我通过描述各供应商各自独特适用的用例，介绍键值 NoSQL 数据库领域的主要供应商。这与前一章中所有键值存储都可处理的通用用例形成对比。

## Amazon Dynamo 论文

Amazon 在创建 Dynamo DB 时提出了 NoSQL 键值存储的现代概念。该数据库及其配套的发表论文，向世界介绍了高度可扩展的分布式键值存储。

Dynamo 采用了通过单个主键存储所有信息、使用一致性哈希将数据分布到整个集群以及使用对象版本控制来管理一致性的理念。

Dynamo 引入了键值服务器之间的流言八卦通信协议以及服务器之间的复制技术，所有这些都通过一个简单的数据访问 API 实现。Dynamo 的设计允许在数据存储的一致性、可用性和成本效益之间进行权衡。

这些功能如今已成为键值存储的标准功能。

## 高速键访问

键值存储的核心就是速度。您可以使用各种技术来最大化速度，从缓存数据到保留多个数据副本，或使用最合适的存储结构。

### 在内存中缓存数据

由于数据存储在随机存取存储器（RAM）中时易于访问，选择在 RAM 中缓存数据的键值存储可以显著加快数据访问速度，尽管代价是更高的服务器成本。

不过，这种权衡通常是值得的。您可以轻松计算存储数据中被频繁请求的百分比。如果您知道有 5% 的数据通常每隔几分钟被请求一次，那么取数据大小的 5%，并将该数字作为数据库服务器上的备用 RAM 空间添加进去。

请记住，操作系统、其他应用程序和数据库服务器也有内存需求。

### 将数据复制到从服务器

在键值存储中，特定键存储在集群中的某台服务器上。此过程称为键分区。这意味着，如果该键被持续请求，该节点将接收大部分请求。因此，该节点的速度将慢于平均请求速度，可能影响用户的服务质量。

为避免这种情况，一些键值存储支持添加只读副本，也称为从服务器。Redis、Riak 和 Aerospike 是很好的示例。复制允许键在多个服务器上存储多次，从而提高响应速度，但代价是更多硬件。

一些键值存储保证键的副本始终与主服务器具有相同的值。此保证称为完全一致性。如果持有键的主服务器上发生更新，则保证所有副本都是最新的。并非所有键值存储都保证此状态（例如 Riak），因此如果需要毫秒级的最新数据，则应选择副本完全一致的数据库（例如 Aerospike）。

### 键值存储中的数据建模

许多键值存储仅为其值类型支持基本结构，将解释数据的工作留给应用程序员。简单的数据类型支持通常包括字符串、整数、JSON 和二进制值。

对于许多用例，这工作良好，但有时对数据进行更细粒度的访问很有用。例如，Redis 支持以下数据值类型：

- 字符串
- 列表
- 集合
- 有序集合
- 哈希映射
- 位数组
- HyperLogLog

可以对有序集合进行值范围匹配查询——类似于查询按日期排序的值索引，这对于搜索类型数据的子集非常有用。

### 对数据进行操作

Redis 包括直接递增和递减键值的操作，无需执行读取-修改-更新（RMU）步骤。您可以在单个事务中执行此操作，以确保在更新期间没有其他应用程序更改该值。这些特定于数据类型的操作还包括向列表和集合添加和删除项目。

您甚至可以通过使用 Redis ZRANGEBYLEX 命令在应用程序的用户界面上提供自动完成功能。该命令检索与字符串部分匹配的一组键。因此，如果您在基于 Redis 构建的应用程序的搜索栏中输入“NoSQL”，您将看到建议“NoSQL For Dummies。”

### 评估 Redis

Redis 自称是一个非常轻量但极快的键值存储。它最初设计为内存键值存储，但现在拥有基于磁盘的数据存储。

您可以通过启用 AOF（仅追加文件）模式并指示 Redis 在每次查询时强制将数据写入磁盘（称为强制 fsync 刷新）来使用 Redis 保护数据。当然，AOF 会减慢写入速度，但它为数据提供了更高的持久性。不过，请注意，仍然可能丢失最多一秒钟的命令。

此外，Redis 仅最近才添加了对集群的支持。事实上，在撰写本文时，Redis 的集群支持正处于 beta 测试阶段。幸运的是，Redis 使用共享无集群模式，特定键有主服务器，从服务器永远不会被客户端直接写入；只有主服务器会执行写入。提供共享无集群模式应该使 Redis 比允许写入所有副本的数据库更容易实现可靠的集群。

![](img/2afea990c282e97644b1fafcb6223852_137_0.png)

如果您想在另一个数据库（MongoDB 或 Riak 常与 Redis 一起使用）前面构建一个非常高速的内存缓存层，那么可以将 Redis 作为一个选项进行评估。随着集群和数据持久性支持的发展，Redis 或许可以超越其他后端数据库。





## 利用闪存

当你需要极快的写入速度时，就需要用到闪存存储（这里说的不是Flash Gordon）。当然，这会以占用RAM空间为代价。写入RAM能让你，嗯，大致存储与RAM容量相当的数据量。所以在服务器RAM后面立即配备一个超高速存储选项是个好主意。这样一来，当执行将数据刷盘的检查点操作时，它能尽可能快地清空RAM空间。

### 为速度花钱

闪存很昂贵——比传统的旋转磁盘和RAM更贵。可以通过使用RAID 10旋转磁盘阵列来凑合不用闪存，但这只能起到有限的作用。

一个合理的方法是查看数据流入数据库的速度。也许可以为旋转磁盘配置存储数据大小的100%，为闪存配置10%，为RAM配置1%。这些数字会根据你的应用程序的数据访问特征以及同一数据被访问的频率而有所不同。

当然，如果你所在的行业数据老化很快，并且你绝对需要保证写入吞吐量，那么昂贵的全闪存基础设施可能适合你。

为了让你了解支持原生闪存的键值存储可能实现的规模，Aerospike声称，使用原生闪存存储数据、RAM存储索引时，99.9%的读写操作在一毫秒内完成。

### 上下文计算

Aerospike倡导一种称为上下文感知计算的概念。上下文感知计算是指你只有很短的时间来响应请求，而正确的响应由用户的一些属性决定，例如年龄或购买的产品。这些属性可能包括：

- **身份：** 会话ID、Cookie、IP地址
- **属性：** 人口统计或地理信息
- **行为：** 在场状态（滑动、搜索、分享）、渠道（Web、电话）、服务（频率、复杂度）
- 分段：态度、价值观、生活方式、历史
- 事务：支付、营销活动

其总体思路是从事务系统中挖掘数据，根据各种因素为客户确定最合适的广告或推荐。例如，你可以在事务型Oracle关系数据库上使用Hadoop map/reduce作业来实现这一点。

然后将输出存储在Aerospike中，这样当特定客户访问你的网站并且具备前面列出的因素组合（建模为复合键）时，相应的广告或推荐会立即提供给客户。

## 评估Aerospike

Aerospike是闪存支持方面的王者。与其他数据库不同，它不在闪存之上使用操作系统的文件系统支持（也就是说，它们基本上将闪存盘视为任何其他硬盘），而是原生访问闪存。

这种行为为Aerospike提供了最大吞吐量，因为它不需要等待操作系统函数调用完成；它只是直接访问原始闪存块。此外，Aerospike可以利用闪存存储的物理属性来榨取每一丝性能。

Aerospike是我最喜欢的NoSQL数据库之一。我曾非常接近在这本书中将其作为键值存储的主要示例，而不是Riak。然而，我没有这么做，因为Riak目前更普遍（而且我想卖书）。

不过，我完全预期Aerospike将在大型企业和关键任务用例中开始超越Riak。它具有其他数据库缺乏的企业级功能，包括以下功能：

- 完全ACID一致性：确保数据安全且一致。
- 无共享集群：具有同步复制以保持数据一致。
- 自动再平衡：自动将一些数据移动到新节点，平衡读取时间，并允许在集群中进行扩展和缩容。
- 支持UDF和Hadoop：用户定义的函数可以在数据旁运行以进行聚合查询，并支持Hadoop Map/Reduce以满足更复杂的要求。
- 二级索引：在数据值字段上添加索引以实现快速查询。
- 大数据类型：支持自定义和大数据类型；允许复杂的数据模型和用例。
- 写入时自动存储分级刷新：当更快层的空间即将耗尽时，将RAM刷新到闪存存储（SSD）和磁盘。

无论你是否需要极速闪存支持，这些其他功能都应该真正引起关注关键任务用例的人的兴趣。如果你正在为关键任务系统评估Riak，一定也要评估Aerospike。

## 使用可插拔存储

有时，你希望为存储在关系数据库中的数据提供键值风格的高速访问。这个数据库可以是，例如，Berkeley DB（Voldemort的Java版）或MySQL。

提供类似键值的数据访问需要将键值存储直接分层在这些其他数据库之一之上。基本上，你使用另一个数据库作为存储层，而不是使用文件系统存储和从关系数据库复制数据的摄取管道的组合。

这一过程简化了在使用传统关系数据库进行存储的同时提供高速键值存储。

## 更改存储引擎

不同的工作负载需要不同的存储引擎和性能特征。Aerospike非常适合高写入；Redis非常适合大量读取。每个都是围绕特定用例构建的。

Voldemort采用了不同的方法。它不将键值存储视为单独的数据管理层，而是将键值存储视为API并添加一个内存缓存层，这意味着你可以插入最适合你特定需求的后端。如果你想要一个简单的磁盘存储层，可以使用Berkeley DB Java Edition存储引擎。如果你想存储关系数据，可以使用MySQL作为Voldemort的后端。

这种功能结合自定义数据类型，允许你使用键值存储的简单存储/检索API，有效地从不同后端存储中拉取并直接缓存信息。

这种方法与通常的方法形成对比，即拥有单独的数据库——例如，一个在Oracle中用于事务数据，另一个在你的键值存储中（例如Riak）。使用这种两层方法，你必须开发代码将数据从一层移动到另一层以进行缓存。使用Voldemort，只有一个合并的层——你的数据层——因此额外的代码是多余的。

## 在内存中缓存数据

Voldemort具有内置的内存缓存，可减轻存储引擎的负载并提高查询性能。无需在顶部使用单独的缓存层，例如Redis或Oracle的Coherence Java应用程序数据缓存产品。

提供带缓存的高速存储分层的能力正是LinkedIn为某些高性能用例使用Voldemort的原因。

使用Voldemort，你可以获得两全其美的效果——一个满足你精确数据要求的存储引擎和一个高速内存缓存以减轻该引擎的负载。你还可以在存储引擎之上获得简单的键值存储存储/检索语义。

## 评估Voldemort

在《哈利·波特》系列书籍中，伏地魔体内蕴含着大量魔法，无论是好的还是坏的，尽管他用它来恐吓麻瓜。事实证明，Voldemort数据库也可以存储大量数据，但可以被各地的数据魔法师用于善举！

Voldemort仍然是一个正在开发的产品。许多部分仍然缺失，因此它不支持你可能期望的各种存储引擎。Voldemort开发社区的这种关注点很可能是因为Voldemort是用Java编程语言构建的，需要构建Java本地接口（JNI）连接器才能与大多数基于C或C++的数据库集成。

不过，Voldemort与序列化框架有良好的集成。支持的框架包括Java序列化、Avro、Thrift和Protocol Buffers。这意味着提供的API包装器与每种编程语言熟悉的序列化方法相匹配，使应用程序开发变得直观。

Voldemort处理一致性的能力不如其他系统。Voldemort使用读取修复方法，其中不一致的版本



numbers for the same record are fixed at read time, rather than being kept consistent at write time.

There is also no secondary indexing or query support: Voldemort expects you to use the facilities of the underlying storage engine to cope with that use case. Also, Voldemort doesn't have native database triggers or an alerting or event processing framework with which to build one.

If you do need a key-value store that is highly available, is partition-tolerant, runs in Java, and uses different storage back ends, then Voldemort may be for you.

## 分离数据存储与分发

Oracle Corporation is the dominant player in the relational database world. It's no surprise then that it's at least dabbling in the NoSQL space.

Oracle's approach is to plug the gaps in its current offerings. It has a highly trusted, *enterprise-level* relational database product, which is what it's famous for. However, this approach doesn't fit every single data problem. For certain classes of data problems, you need a different way of storing things — that's why I wrote this book!

Oracle has a data-caching approach in Coherence. It also inherited the Berkeley DB code. Oracle chose to use Berkeley DB to produce a distributed key-value NoSQL database.

## 使用 Berkeley DB 进行单节点存储

Berkeley DB, as the name suggests, is an open-source project that started at the University of California, Berkeley, between 1986 and 1994. It was maintained by Sleepycat Software, which was later acquired by Oracle.

The idea behind Berkeley DB was to create a hash table storage with the best performance possible. Berkeley DB stores a set of keys, where each key points to a value stored on disk that can be read and updated using a simple key-value API.

Berkeley DB was originally used by the Netscape browser but can now be found in a variety of embedded systems. Now you can use it for almost every coding platform and language. An SQL query layer is available for Berkeley DB, too, opening it up to yet another use case.

Berkeley DB comes in three versions:

- The Berkeley DB version written in C is the one that's usually embedded in UNIX systems.
- The Java Edition is also commonly embedded, including in the Voldemort key-value store.
- A C++ edition is available to handle the storage of XML data.

Berkeley DB typically acts as a single-node database.

## 分发数据

Oracle built a set of data distribution and high-availability code using NoSQL design ideas on top of Berkeley DB. This approach makes Oracle NoSQL a highly distributed key-value store that uses many copies of the tried-and-true Berkeley DB code as the primary storage system.

Oracle NoSQL is most commonly used alongside the Oracle relational database management systems (RDBMS) and Oracle Coherence.

Oracle Coherence is a mid-tier caching layer, which means it lives in the application server with application business code. Applications can offload the storage of data to Coherence, which in turn distributes the data across the applications' server clusters. Coherence works purely as a cache.

Oracle Coherence can use Oracle NoSQL as a cache storage engine, providing persistence beneath Oracle Coherence and allowing some of the data to be offloaded from RAM to disk when needed.

Oracle Coherence is commonly used to store data that may have been originally from an Oracle RDBMS, to decrease the operational load on the RDBMS. Using Oracle NoSQL with Coherence or directly in your application mid-tier, you can achieve a similar caching capability.

## 评估 Oracle NoSQL

Despite claims that Oracle NoSQL is an ACID database product, by default, it's an eventually consistent — non-ACID — database. This means data read from read replica nodes can potentially be stale.

The client driver can alleviate this situation by requesting only the absolute latest data, which not surprisingly is called absolute consistency mode. This setting reads only data from the master node for a particular key. Doing so for all requests effectively means that the read replicas are never actually read from — they're just there for high availability, taking over if the master should crash.

It's also worth noting that in the default mode (eventually consistent), because of the lack of a consistency guarantee, application developers must perform a check-and-set (CAS) or read-modify-update (RMU) set of steps to ensure that an update to data is applied properly.

In addition, unlike Oracle's RDBMS product, Oracle NoSQL doesn't have a write Journal. Most databases write data to RAM, but write the description of the change to a Journal file on disk. Journal writes are much smaller than writing the entire change to stored data, allowing higher throughput; and because the journal is written to disk, data isn't lost if the system crashes and loses the data stored in RAM.

If there's a system failure and data held in RAM is lost, this journal can be replayed on the data store. Oracle NoSQL doesn't have this feature, which means either that you run the risk of losing data or that you slow down your writes by always flushing to disk on every update. Although small, this write penalty is worth testing before going live or purchasing a license.

Oracle is plugging Oracle NoSQL into its other products. Oracle NoSQL provides a highly scalable layer for Oracle Coherence. Many financial services firms, though, are looking at other NoSQL options to replace Coherence.

Another product that may be useful in the future is RDF Graph for Oracle NoSQL. This product will provide an RDF (Resource Description Framework — triple data, as discussed in Chapter 19) persistence and query layer on top of Oracle NoSQL, and will use the open-source Apache Jena APIs for graph query and persistence operations.

![](img/2afea990c282e97644b1fafcb6223852_144_0.png)

The concept of major and minor keys is one of my favorite Oracle NoSQL features. These keys provide more of a two-layer tree model than a single layer key-value model. So, I could store adam-age=33 and adam=nationality=uk. I could pull back all the information on Adam using the "adam" major key, or just the age using the adam:age key. This is quite useful and avoids the need to use denormalization or migrating to a NoSQL document database if your application has simple requirements.

Oracle NoSQL is also the only key-value store in this book that allows you to actively enforce a schema. You can provide an Avro schema document, which is a JSON document with particular elements, to restrict what keys, values, and types are allowed in your Oracle NoSQL database.

If you want a key-value store that works with Oracle Coherence or want to fine-tune availability and consistency guarantees, then Oracle NoSQL may be for you. Oracle’s marketing messaging is a little hard to navigate — because so many products can be used in combination. So, it’s probably better to chat with an Oracle sales representative for details on whether Oracle NoSQL is for you. One commercial note of interest is that Oracle sells support for the Community (free) Edition — that is, you don’t have to buy the Enterprise Edition to get Oracle support. If cost is an issue, you may want to consider the Community Edition.

## 处理分区

The word partition is used for two different concepts in NoSQL land. A data partition is a mechanism for ensuring that data is evenly distributed across a cluster. On the other hand, a network partition occurs when two parts of the same database cluster cannot communicate. Here, I talk about network partitions.

On very large clustered systems, it’s increasingly likely that a failure of one piece of equipment will happen. If network switch between servers in a cluster fails, a phenomenon referred to as (in computer jargon) split brain occurs. In this case, individual servers are still receiving requests, but they can’t communicate with each other. This scenario can lead to inconsistency of data or simply to reduced capacity in data storage, as the network partition with the least servers is removed from the cluster (or “voted off” in true Big Brother fashion).

## 容忍分区

You have two choices when a network partition happens:

- Continue, at some level, to service read and write operations.
- “Vote off” one part of the partition and decide to fix the data later when both parts can communicate. This usually involves the cluster voting a read replica as the new master for each missing master partition node.

Riak allows you to determine how many times data is replicated (three copies, by default — that is, n=3) and how many servers must be queried in order for a read to succeed. This means that, if the primary master of a key is on the wrong side of a network partition, read operations can still succeed if the other two servers are available (that is, r=2 read availability).





## 二级索引

Riak 在主分区服务器宕机时处理写入操作，使用名为 *提示移交* 的系统。当数据最初被复制时，特定键分区的第一个节点会被写入，同时（默认情况下）还会写入随后的两个邻接节点。

如果主节点无法写入，则环中下一个节点会被写入。这些写入实际上被移交给下一个节点。当主服务器重新启动时，这些写入会在其重新接管主写入操作之前重放到该节点。

在这两种操作中，都可能发生版本不一致，因为不同的副本可能处于不同的版本状态，即使只有几毫秒。

Riak 还采用了名为 *主动反熵* 的另一种系统来缓解此问题。该系统会遍历更新后的值，并确保副本在某个时间点被更新，最好是越早越好。这有助于在保持高写入速度的同时避免读取冲突，从而避免了其他支持主从、无共享集群的 NoSQL 数据库所使用的两阶段提交。

如果确实发生读取冲突，Riak 使用 *读取修复* 尝试仅返回最新数据。不过最终，取决于您使用的一致性和可用性设置，客户端应用程序可能会看到多个版本，并被要求自行决定。

在某些情况下，这种权衡是可取的，许多应用程序可能会根据所呈现的数据直观地知道使用哪个版本以及丢弃哪个版本。

二级索引是值中特定数据的索引。大多数键值存储将此索引留给应用程序。然而，Riak 不同，它采用名为 *基于文档的分区* 的方案，允许进行二级索引。

基于文档的分区假设您正在将 JSON 结构写入 Riak 数据库。然后您可以在该 JSON 结构中的特定命名属性上设置索引，如清单 7-1 所示。

## 清单 7-1: JSON 订单结构

```
{
  "order-id": 5001,
  "customer-id": 1429857,
  "order-date": "2014-09-24",
  "total": 134.24
}
```

如果您有一个应用程序正在显示客户上个月的订单，那么您希望查询所有记录，如清单 7-1 所示，其中客户 ID 是固定值 (1429857)，且订单日期在特定范围内（月初和月末）。

在大多数键值存储中，您会创建另一个桶，其键是客户编号和月份的组合，值是订单 ID 列表。然而，在 Riak 中，您只需在客户 ID（整数）和订单日期（日期）上添加二级索引，这确实会占用额外存储空间，但对应用程序开发人员是透明的。

这些索引也会实时更新——这意味着在 Riak 中更新文档值与索引保持最新之间没有延迟。这种对数据的实时访问比看起来更难实现。毕竟，如果索引不一致，您将永远无法找到一致保存的数据！

## 评估 Riak

Riak 背后的商业实体 Basho 表示，其即将推出的 2.0 版 NoSQL 数据库始终具有强一致性，这是其他 NoSQL 厂商也提出的主张。NoSQL 厂商声称始终具有强一致性，这就像声称自己是严格素食者……除了星期天吃烤牛肉的时候。

Riak 不是 ACID 兼容的数据库。其配置无法更改为以 ACID 合规模式运行。客户端在正常操作或网络分区期间可能会获得不一致的数据。Riak 以绝对一致性换取更高的可用性和分区容忍度。

在强一致性模式下运行 Riak 意味着其读取副本与主节点同时更新。这涉及两阶段提交——基本上，主节点在确认写入完成之前先向其他节点写入。

在撰写本文时，Riak 的强一致性模式不支持二级索引或复杂数据类型（例如 JSON）。希望 Basho 将在即将发布的数据库版本中修复此问题。

Riak Search（一个重新品牌化并集成的 Apache Solr 搜索引擎，使用最终一致性更新模型）在使用强一致性时可能会产生假阳性。这种情况发生是因为数据可能被写入，然后事务被放弃，但数据仍被用于索引——留下一个“假阳性”搜索结果——该结果实际上不再对搜索查询有效。

Riak 还使用单独的哨兵进程来确定在故障转移条件下哪个节点成为主节点。然而，该进程并非高可用，这意味着在几秒钟内，当新的哨兵进程副本正在上线时，可能无法添加新节点或选举新主节点。在高压力故障转移条件下，您需要意识到这种可能性。

Riak 确实为应用程序开发人员提供了一些不错的功能，例如二级索引和内置 JSON 值支持。用于灾难恢复到其他数据中心的数据库复制仅在付费版本中提供，其价格可在其网站上找到（显示租赁价格，永久许可证价格仅在申请时提供）。

Riak Control 集群监控工具也不太受推崇，因为监控集群时存在滞后。Riak 充满希望，我希望 Basho 在未来版本中添加更多企业级集群管理功能。如果这样做，它将成为一流产品。

## 第 8 章 Riak 和 Basho

- 本章内容
- 为您的需求选择键值存储
- 寻找为 Riak 提供支持的商业公司

Riak 是备受赞誉且使用最广泛的 NoSQL 键值存储。其客户从欧洲的公共卫生服务到全球的网络广告机构不等。

Riak 的开发商 Basho Technologies 在全球设有办事处，是寻求支持的首选之地，提供 24/7 服务。

在本章中，我将讨论选择键值存储时需要考虑的问题。这些包括为基于键值存储的开发工作寻找支持。

## 选择键值存储

如我在第 2 章中提到的，键值存储是相对简单的数据库设计。它们提供的操作大多相同，只有少数为应用程序开发人员提供额外功能。

大多数选择取决于您是想要 ACID 兼容数据库、带有二级索引的数据库，还是支持非常特定的利基功能（例如原生闪存存储支持）的数据库。

能够构建构建良好的应用程序也意味着您需要找到训练有素的人员和支持服务。您还需要考虑将键值存储与现有的互补技术集成，以及如何处理应用程序所需的数据格式的存储。

## 确保技能可用性

技能可用性是使用键值存储的主要原因之一。能够有效地构建键并使用特殊桶来模拟索引是非常具体的技能。寻找在实际工作中证明了这些技能的人，而不仅仅是下载并学习了数据库教程的人，这是个好主意！

每个键值存储也有不同的客户端库，各在功能支持上有所不同。许多都很简单直接，使用常见的语义。例如，每个都为键提供 *存储*、 *获取* 和 *删除* 操作。确保您的开发人员不仅熟悉数据库，而且还精通为您的项目选择的编程语言 API。

键值存储的应用程序编程模型相当简单直接。应用程序开发人员仍然可能需要对键值存储返回的值进行索引和反序列化工作，尤其是在所选 NoSQL 数据库不原生支持二级索引时。

熟悉组织编程语言的人应该能够快速理解这些语义。学习键值语义比学习关系数据库系统的结构化查询语言（SQL）要容易得多。

## 与 Hadoop Map/Reduce 集成

通常在 Hadoop Map/Reduce 作业中，Hadoop 分布式文件系统 (HDFS) 是操作数据的输入源和输出目标。不过，可以将 Riak 用作输入、输出或两者兼用。

将 Riak 用作输入意味着您可以指定一组键、二级索引查询或 Riak Search 查询来执行，该查询返回 Hadoop 需要处理的记录的键列表。当 Hadoop 按键请求这些记录时，Riak 会获取每条记录，遍历所有匹配的记录。

当 Riak 用作 map/reduce 作业的输出目标时，Riak 的 Java 客户端库使用注解来确定如何最佳存储生成的输出。当然，您需要指定输出进入哪个桶。此 Hadoop 输出机制支持二级索引标签、链接和元数据。





将 Riak 用作输出在您实现上下文计算时可能特别有用，我在第 7 章中对此有所描述。例如，假设您将输出写为“如果您看到具有这些属性的客户，则展示此广告。”Web 应用程序随后使用快速的 Riak 键值存储来快速确定展示哪个广告。

同时，映射-规约可以在夜间批量处理客户信息，以确定展示哪些广告效果最佳，并每天使用最新分析更新 Riak 作为输出数据存储目标。

### 使用 JSON

JSON 是 JavaScript Object Notation 的缩写。JavaScript 程序员“发现”了这种格式。他们意识到 JavaScript 对象定义特性的子集可用于存储和传递数据。现在，它在 Web 应用程序后台被广泛用于数据序列化。

以下代码显示了一个建模为 JSON 文档的订单：

```
{
    "order-id": 5001,
    "customer": {
        "customer-id": 1429857,
        "name": "Adam Fowler",
        "address": {
            "line1": "some house",
            "line2": "some place",
            "city": "some city"
        }
    },
    "order-date": "2014-09-24",
    "total": 134.24,
    "items": [
        {"item-id": 567, "quantity": 5, "unit-price": 3.60},
        {"item-id": 643, "quantity": 1, "unit-price": 116.23}
    ]
}
```

键值存储通常不处理复杂值。毕竟，文档 NoSQL 数据库就是关于处理文档的。像前面那样的 JSON 订单文档是一种复杂的树状结构。您可以看到 JSON 对象包含一个客户对象，而客户对象又包含一个地址对象。

不过，Riak 可以原生处理 JSON 文档。例如，在前面的代码中，您可以为 customer-id、item-id 和 order-date 添加二级索引。这样做可以实现对各种订单记录的快速查询。一个很好的例子是提供客户特定月份的订单摘要。

Riak 支持其自身的内部映射-规约引擎，这与 Hadoop Map/Reduce 不同。区别在于 Riak 使用 JavaScript 作为处理语言，并允许在 Riak 节点之间处理数据，而无需完整的 Hadoop Map/Reduce 安装。

Riak Search 是一个基于 Solr（参见第 27 章）的插件，允许进行全文搜索。请注意，尽管它与 Riak 紧密集成，但与 Riak 的内置二级索引不同，Riak Search 的索引不是实时更新的。但是，如果您需要对 Riak 保存的数据进行全文搜索（尤其是在存储包含大量全文的 JSON 文档时非常有用），那么 Riak Search 可能是一个不错的选择。

Riak 还支持多数据中心复制，您可以从 Basho 购买此功能。此功能允许从主集群向一个或多个从集群（只读）进行异步更新。这些更新通常配置为尽快发生，但为异步，以免影响主数据中心操作的速度。

### 查找 Riak 支持 (Basho)

选择要为任务关键型应用押注的供应商时，一个关键方面是确保在需要时获得专家支持。也许您需要针对重大生产系统故障的支持，或者只是在开发应用程序或调整集群规模时获得最佳实践指导。

Basho 成立于 2008 年，如前所述，是 Riak 的制造商。这家全球公司是 Riak 的主要顾问，Riak 代码的贡献主要来自 Basho 员工。

### 启用云服务

Basho 为云服务提供名为 Riak CS 的租赁选项（Basho 在其网站上发布最新价格）。Basho 还以永久许可证基础出售 Riak 的企业版——即先支付前期费用，然后支付较低的年度维护和支持费用。此费用的价格仅在向 Basho 销售团队申请后提供。

此云服务支持 Amazon S3 存储，一种价格实惠的简单分布式存储 API。Riak CS 还支持 OpenStack 和 Keystone 认证服务。

如果您需要快速扩展或缩减集群，在 Amazon 上使用 Riak 尤其有帮助。这些服务通常具有季节性，一年中只有几周达到高峰，尤其是在圣诞节和报税季节。

### 处理灾难

为确保在整个数据中心宕机（通常是由工人机械挖掘网络电缆引起！）时数据仍然可用，您需要拥有一个信息尽可能最新的第二个数据中心。

您可以通过购买 Basho 的 Riak Enterprise 使用 Riak 实现此目的。此版本支持从主主站点向一个或多个从副本站点进行异步或定时数据复制。如果主站点宕机，您可以将客户和应用程序切换到其中一个副本站点。由于复制是异步的，仍有可能丢失一些数据，但这是所有类型数据库软件之间数据中心常用的复制方法。异步集群到集群复制在主集群性能与数据持久性和一致性之间提供了最佳权衡。

### 评估 Basho

Basho 还为 Riak 数据库提供专家咨询服务。在英国，Basho 在英国政府的 G-Cloud 商店上提供永久许可证、支持和咨询，您可以通过在 https://www.digitalmarketplace.service.gov.uk 上搜索 Riak 在线查找政府价格。

Basho 还声称拥有多位知名客户，包括 Best Buy、Braintree 支付服务、Comcast 和 Google（在其 Bump 服务中）。各种媒体和广告公司，包括《愤怒的小鸟》的创建者 Rovio Entertainment，也是客户。

撰写本文时，Basho 在华盛顿特区、伦敦和东京设有办事处。

# 第三部分

## Bigtable 克隆

### 在本部分中 . . .

- 管理数据。
- 构建可靠性。
- 以列方式存储数据。
- 考察 Bigtable 产品。
- 访问 www.dummies.com/extras/nosql 获取精彩的 Dummies 在线内容。

## 第 9 章

## Bigtables 的常见功能

### 本章内容

- 构建您的数据
- 操作数据
- 管理大型应用程序
- 确保最佳性能

在前几章中，我关注了 RDBMS 功能。现在，我想讨论 Bigtables 提供的有用功能以及如何提高 Bigtable 应用程序的性能。

Bigtable 克隆是一种源自 Google 开创性 Bigtable 论文的 NoSQL 数据库类型。Bigtables 是一种高度分布式的表格数据管理方式。这些数据表不像在传统关系型数据库管理系统 (RDBMS) 中那样相互关联。

Bigtables 鼓励使用反范式化——将汇总数据复制到多个记录中——以实现快速读取速度，而不是使用在查询时需要 CPU 密集型数据重构工作的关系。

在第 11 章中，我介绍了 Bigtables 的使用；然而，为了充分利用它们，您首先需要了解它们如何组织数据以及如何为最佳使用构建数据。这就是本章的目的。

在本章中，我描述了基于 Google 原始 Bigtable 的 Bigtable 克隆与 RDBMS 技术的不同之处。我还讨论了理解和最佳使用 Bigtable NoSQL 数据库所需的思维方式。

### 在 Bigtables 中存储数据

Bigtable 与 RDBMS 一样有表，但与 RDBMS 不同，Bigtable 表通常与其他表没有关系。相反，复杂数据被分组到单个表中。

Bigtable 中的表由称为列族的列组和行键组成。这些共同实现了对 Bigtable 中单个数据记录的快速查找。我将在以下部分讨论这些元素及其允许存储的数据。

### 使用行键

每个行都需要被唯一标识。行键就是为此而来。行键是用于引用 Bigtable 中单个记录的唯一字符串。您可以将其视为类似于主键或类似于 Bigtables 的社会安全号码。

许多 Bigtables 不提供良好的二级索引（针对列值本身的索引），因此设计能够实现记录快速查找的行键对于确保良好性能至关重要。

设计良好的行键允许定位记录，而无需让您的应用程序自行读取和检查每条记录的适用性。让数据库来做这更快。

大多数 Bigtables 还使用行键在服务器之间均匀分布记录。设计不良的行键会导致数据库集群中的一台服务器承受比其他服务器更多的负载（请求），从而减慢整个数据库服务的用户可见性能。

### 创建列族

列族是列的逻辑分组。尽管 Bigtables 允许您在运行时更改任何表定义中支持的列数量，但您必须预先指定允许的列族。这些通常在不使服务器离线的情况下无法修改。例如，这个地址簿应用程序可能会为家庭地址使用一个列族。这可能包含地址行 1、地址行 2、区域、城市、县、州、国家和邮政编码等列。





并非所有地址都会在所有字段中都有数据。例如，地址行 2、区域和县通常可能为空白。另一方面，您可能只有地址行 1 和邮政编码中有数据。这两个示例在同一家庭地址列族中都是可以的。

![](img/2afea990c282e97644b1fafcb6223852_160_0.png)

列数不一会带来弊端。例如，如果您希望 HBase 列出特定列族中的所有列，则必须遍历所有行才能获取完整的列列表！因此，您需要在应用程序中使用 Bigtable 克隆来跟踪数据模型，以避免此性能开销。

## 使用时间戳

列中的每个值通常可以存储不同的版本。这些版本通过时间戳值来引用。

值永远不会被修改——而是会使用不同的时间戳添加不同的值。要删除值，您需要向值添加一个墓碑标记，这基本上会标记该值在特定时间点已被删除。

相同行键和列族的所有值都存储在一起，这意味着所有查找或版本决策都在存储所有相关数据的单一位置进行。

## 处理二进制值

在 Bigtable 中，值只是字节数组。例如，它们可以是文本、数字，甚至是图像。您在其中存储什么由您决定。

只有少数几个 Bigtable 克隆支持值类型。例如，Hypertable 允许您设置类型并为值添加二级索引。Cassandra 也允许您为值定义类型，但其范围查询索引（每种数据类型的小于和大于操作）仅限于加速键查找操作，而不包括值比较操作。

## 使用数据

NoSQL 数据库旨在存储 TB 级和 PB 级的信息。您可以使用多种技术高效处理如此大量的信息。

如此大量的信息存储会给您的数据库服务器基础架构和应用程序带来独特的问题：

- 将数据有效地分割到多个服务器上，以确保数据摄入（添加数据）和查询负载均匀
- 处理集群中单个服务器的故障
- 确保应用程序中无需传统 RDBMS 查询连接即可快速检索数据

本节将详细探讨这些问题。

## 分区数据库

Bigtable 中的每个表都被分成有序的连续行集，由集群中的不同服务器处理。为了在所有服务器上有效分布数据，您需要选择一个行键策略，以确保查询负载分布良好。

这样做的一个好示例是使用随机数作为分区键的起始。由于每个片服务器（Bigtable 集群中的单个服务器）将保存特定范围的键，使用随机分区键起始可确保服务器间数据均匀分布。

这样做的一个不良示例可以见于金融事务数据库或日志文件管理数据库。将时间戳用作行键意味着新行会添加到集群中的最后一个片上——即单台机器上。这意味着一台服务器会成为新数据写入的瓶颈。

此外，您的大多数客户端应用程序可能查询最近数据的频率高于历史数据。如果是这种情况，则同一台服务器也会成为读取瓶颈，因为它保存了最新的数据。

![](img/2afea990c282e97644b1fafcb6223852_161_0.png)

请使用其他机制来确保读写时数据在服务器间均匀分布。一种良好的随机数机制是使用通用唯一标识符 (UUID)。许多编程语言都自带 UUID 类来协助此操作。例如，将 Java 应用程序与 HBase 一起使用意味着您可以访问 Java UUID 类，为行创建唯一 ID。

### 集群

NoSQL 数据库非常适合非常大的数据集。像 HBase 这样的 Bigtable 克隆也不例外。您可能希望在单个集群中使用多台廉价的通用服务器，而不是一台非常强大的机器。这是因为使用许多通用服务器可以获得每美元更好的整体性能，而不是一台成本高昂得多的单一强大服务器。

除了能够快速扩展之外，廉价的通用服务器还可以使您的数据库服务更具弹性，从而帮助避免硬件故障。这是因为如果单个服务器的主板故障，您还有其他服务器来接管服务。单台大型服务器则不具备此优势。

图 9-1 显示了高可用性 HBase 配置，其中数据在服务器间拆分。

图 9-1 中的图表显示了高可用性设置中的两个节点（HRegionServers，我将在即将到来的“使用片”部分中介绍），每个节点都充当另一个节点的备份。

![](img/2afea990c282e97644b1fafcb6223852_162_0.png)

图 9-1：高可用性 HBase 设置。

在许多生产环境中，您可能希望至少有三个节点来实现高可用性，以确保能够处理时间上相近的两个服务器故障。这并不像您想象的那么罕见！建议因 Bigtable 而异；例如，HBase 建议集群至少有五个节点：

- 每个区域服务器管理自己的键集。

设计行分配策略很重要，因为它决定了负载在集群中的分布方式。

- 每个区域维护自己的写日志和内存存储。

在 HBase 中，所有数据都写入内存存储，随后该存储会被刷新到磁盘。在磁盘上，这些存储称为 _存储文件_。

HBase 将存储文件视为单个文件，但实际上，它们分布在 Hadoop 分布式文件系统 (HDFS) 的多个块中。这提供了高摄入和检索速度，因为所有大型 I/O 操作都分布在多台机器上。

为最大化数据可用性，默认情况下，Hadoop 维护每个数据文件的三个副本。大型安装具有

- 主副本
- 同一机架中的副本
- 不同机架中的另一个副本

![](img/2afea990c282e97644b1fafcb6223852_163_0.png)

在 Hadoop 2.0 之前，名称节点无法实现高可用性。它们维护集群中所有活动服务器的列表。因此，它们是单点故障。自 Hadoop 2.0 以来，此限制不再存在。

### 反规范化

特定表中的行由多个列族组成。每个列族可以包含许多列。Bigtable 无法做到的是在同一行的同一列中将多个值存储为列表，这意味着您必须选择以下之一：

- 在值中存储列表（并在代码中自行序列化和加载）。
- 为列名使用复合值，例如 email`work` 和 email`home`。

与其通过拥有多个需要连接才能了解一个人情况的表来规范化数据，不如使用单个记录，将多个值复制（合并）到单个记录中。此功能称为反规范化。应用程序开发人员发现这种方法更易于处理，因为他们可以将整个对象存储为一行。

一个很好的示例是电子商务订单。您可能有一个用于账单信息的列族、一个用于交付信息的列族，以及一个用于订单中项目的列族。许多订单项目都在单个订单中。应用反规范化意味着您可以将订单的所有数据作为单个实体进行操作。

在 NoSQL 数据库中，这种方法有几个好处：

- 应用程序开发人员可以将整个订单作为单个实体或对象来处理。
- 读取操作不需要像在关系型数据库管理系统中的 SQL 那样执行复杂的连接。
- 写入操作不需要数据拆分（将聚合结构拆分并分布到多个表中），只需将单个聚合结构写入单个记录即可。

像 HBase 这样的 Bigtable 有反规范化的替代机制：

- 使用值的版本来存储每个实际值。
  保留的版本数在创建列族时设置，这意味着每个订单的项目数量受到限制。
- 将订单项目对象作为聚合存储，可能是 JSON 或 XML 格式。
- 扁平化一些模型键并使用复合行键。
  这类似于使用带连接的关系数据库存储数据的方式，但它能够快速扫描订单中的所有数据。

![](img/2afea990c282e97644b1fafcb6223852_164_0.png)

有关此建模场景的完整讨论，请参阅在线 HBase 文档，网址为 http://hbase.apache.org/book.html#schema_casestudies_custorder。

![](img/2afea990c282e97644b1fafcb6223852_164_1.png)

如果您发现自己将许多数据值作为 JSON 或 XML“哑”二进制列存储，请考虑使用支持二级索引的文档数据库。这些文档 NoSQL 数据库更适合树形数据模型。





## 管理数据

一旦数据写入数据库，您就需要能够高效地管理它，并确保其始终处于一致且已知的状态。您还需要能够随时间推移更改存储结构，以便在集群中重新平衡数据。

有多种技术可用于在 Bigtable 克隆中管理数据，我将在下一节讨论这些技术。

## 锁定数据

行锁定意味着在另一个进程访问记录时，不能访问该记录的任何字段。行锁定是针对可能被更新的记录的合适功能。考虑两个客户端同时尝试更新信息的情况。如果没有行锁，一个客户端可能成功写入信息，但该信息会在下一次读取之前立即被第二个进程覆盖。

在这种情况下，读取-修改-更新（RMU）序列很有帮助。此过程要求数据库锁定整行以进行编辑，直到第一个编辑过程完成。但是，如果您需要更新或创建一行，但应用程序尚不知道该行是否已存在，这样做尤其棘手。是应该创建还是更新一行？好消息是，像 HBase 这样的数据库允许对任何行键进行锁定，包括尚不存在的行键。

## 使用片段

片段服务器是 Bigtable 集群中可以管理一个或多个片段的服务器。HBase 将这些称为 HRegionServers。您使用这些服务器来存储属于表特定子集的数据行。这些子集是根据其行键值判断的连续行。

典型的片段服务器可以存储 10 到 1,000 个片段。这些片段反过来存储特定表中的若干行。因此，片段存储单个数据库中单个表的一组记录（在 Bigtable 中称为行）。

片段由特定的片段服务器管理。如果该服务器宕机，另一个片段服务器将被分配来管理该片段的数据。因此，片段是 Bigtable 中的持久化单元。

不同 Bigtable 克隆中这种机制存在替代名称。例如，HBase 每个区域服务器支持多个区域，每个区域支持多个存储。

## 配置复制

复制在 NoSQL 领域是一个过载术语。它可能有几种含义：

- 在多个服务器之间复制数据，以防磁盘故障。
- 确保只读副本拥有最新数据的副本。
- 使灾难恢复集群与实时主集群保持同步。

这是大多数人会将其识别为复制的定义。我将此称为灾难恢复（DR）复制，以避免混淆。

所有 DR 功能都基于这样一个前提：您不希望为了保持 DR 站点最新而阻止主站点上的数据写入。因此，DR 复制是异步的。但是，更改是按顺序应用的，以便数据库可以按正确的顺序重放编辑日志。因此，如果主站点在 DR 站点更新之前宕机，可能会丢失一些数据。

这种情况适用于所有传统关系型 DBMS 的 DR 复制。另一方面，其优势是主集群中的写入速度非常快。

![](img/2afea990c282e97644b1fafcb6223852_166_0.png)

在客户端被告知事务完成之前，等待另一台服务器确认其已更新，这称为两阶段提交。之所以称为两个阶段，是因为本地提交和所有配置的远程提交必须在客户端被告知事务成功之前发生。

复制意味着数据更改从主站点发送到次要站点。您还可以配置复制以将更改发送到多个次要站点。

![](img/2afea990c282e97644b1fafcb6223852_166_1.png)

复制发生在片段或区域之间，而不是在数据库级别。这意味着更新速度很快，并且负载分布在主集群和次要集群之间。

## 提高性能

根据其使用方式，您必须调整数据库配置以确保其按需运行。在本节中，我将讨论在调整 Bigtable 克隆时需要牢记的一些常见选项。

## 压缩数据

本书详细研究的所有 Bigtable 克隆——HBase、Hypertable、Accumulo 和 Cassandra——都支持块压缩，它将数据值保持在压缩状态以减少使用的磁盘空间。由于 Bigtable 通常不存储类型化值，因此这种压缩是简单的二进制压缩。

通常支持多种算法，通常至少包括 gzip 和 LZO 压缩。特别是 HBase 和 Cassandra 支持多种算法。

Cassandra 将其数据存储在 SSTable 格式中，这是 Google 原始 Bigtable 使用的相同格式。这种格式的优势在于使用仅追加模式。因此，与其原地更新数据（需要解压缩当前数据、修改它，然后重新压缩），不如将数据直接追加到 SSTable。这一单一压缩操作使更新速度很快。

## 缓存数据

NoSQL 数据库通常使用仅追加模式来提高写操作的性能。新数据添加到存储结构中，旧数据被标记为稍后删除。随着时间的推移，会发生合并以删除旧数据。这个过程也称为压缩。

对于写密集型系统，此模式可能导致大量合并，增加 CPU 负载并降低数据写入速度。某些 Bigtable 系统（如 Hypertable）提供内存写缓存，允许部分合并在 RAM 中发生，从而减少磁盘负载并确保写操作的更好性能。

对于读密集型系统，反复从磁盘读取相同数据在磁盘访问（寻道）时间方面代价高昂。Hypertable 提供读取缓存来缓解此问题。在高负载下，Hypertable 会自动扩展此缓存以使用更多系统 RAM。

## 过滤数据

检索值在特定范围内的所有记录会以数据读取带宽为代价。通常，使用行键上的哈希机制来避免仅为了过滤而读取大量数据，而是只搜索数据库的一小部分。随着数据增加到数十亿条记录，搜索这个值空间是 I/O 密集型的。

由于“数十亿条记录”在 NoSQL 中并非罕见情况，因此需要一种不同的方法。最常见的技术之一称为布隆过滤器，以首次在 1970 年提出该技术的 Burton Howard Bloom 命名。

布隆过滤器使用可预测且较小的索引空间，同时大大减少磁盘访问需求。之所以能实现这种状态，是因为布隆过滤器是概率性的；也就是说，它返回“值可能在集合中”或“值肯定不在集合中”，而不是传统的“值肯定在集合中”。

然后可以根据布隆过滤器的结果计算精确值匹配——一个大大缩小的待搜索键空间。与扫描整个表的传统简单哈希机制相比，磁盘 I/O 仍然大大减少。

HBase、Accumulo、Cassandra 和 Hypertable 都支持布隆过滤器。

## 第 10 章

## 企业中的 Bigtable

### 本章内容

- 服务器崩溃时保护您的数据
- 预测数据库服务组件的可靠性
- 随业务增长扩展您的数据库服务

企业是风险规避型运营，关键任务系统依赖一道又一道的防护措施，以及计划 B 和计划 C，以防灾难发生。

分布式 Bigtable 类数据库也不例外，这要求 Bigtable 爱好者证明这种新颖的数据管理方式适用于高速和关键任务工作负载。

幸运的是，致力于 Bigtable 克隆的人员也非常熟悉关系型数据库管理系统（RDBMS）如何提供关键任务数据存储。他们一直在忙着将这些经验应用到 Bigtable 中。

在本章中，我将讨论大型企业在安装、配置和维护关键任务 Bigtable 数据库服务时会遇到的问题。

### 管理多个数据中心

如果情况极其糟糕——或者有人不小心关闭了整个城市的所有灯光——您将需要一个完整的备份数据中心，这被称为灾难恢复站点。

在本节中，我将讨论 Bigtable 克隆中常见的功能，这些功能有助于在发生灾难时保证第二个数据中心的备份。





## 主动-主动集群

也许您的组织在世界上许多地点开展“实时”业务。如果是这样，您需要向最近的数据中心进行高速本地写入——因此所有数据中心都必须可写。在此场景中，所有数据中心都是其自身信息的主动主数据中心。

主动-主动集群写入可以在任何位置发生。所有数据中心始终处于活动状态。数据还会在活动站点之间复制，以提供传统的灾难恢复。

但是，如果同一条数据记录在多个位置被覆盖，您可能需要在两个选项之间做出选择：

- 等待站点将此数据写入所有数据中心，这会减慢您的事务时间。此选项显示在图 10-1 的部分 A 中。
- 异步复制此数据，如果在某个站点发生故障前未复制，则可能丢失一些最新数据。此选项显示在图 10-1 的部分 B 中。

根据我的经验，同一条记录需要从多个数据中心更新的情况很少见。通常，在本地写入新记录并异步推送到其他站点就足够了。在此模型中，每个站点确实接受写入，但仅限于固定数量的分区（主键）。这仍然允许在本地生成全局视图，仅与远程复制的数据存在小概率的不一致。此选项显示在图 10-1 的部分 C 中。

当您确实需要跨全球进行快速本地数据中心写入时，需要一个支持完全主动-主动集群的全球分布式数据库。Cassandra 是一种 Bigtable 数据库，支持全球主动-主动集群，同时在数据摄入时尽可能保持速度。

## 管理时间

许多 Bigtable 数据库依赖通过时间戳来识别最新记录。当然，世界各地的时间不同，要想制定一个可靠的全球同步时钟极其困难。大多数计算机系统单独精确到毫秒，同步滞后为几毫秒。对于大多数系统来说这没问题，但对于非常大的系统，需要更准确的时间戳机制。

![](img/2afea990c282e97644b1fafcb6223852_172_0.png)

时钟不同步意味着一个站点认为它拥有记录的最新版本，而事实上世界上另一个站点在本地写入后不久写入了更新。然而，只有极少数应用程序受到这种时间差的影响，以至于数据变得不一致。大多数记录最初是由编写它们的同一应用程序、进程或本地团队进行更新的。如果不是这种情况（例如在全球金融服务中，交易可以在任何地方处理），同步就是一个问题。

Google 最近提出了一种名为 Google TrueTime API 的可靠全球时间戳机制，它是 Spanner NewSQL 关系数据库的核心，该数据库将其数据存储在 Bigtable NoSQL 列式数据库中。

该 API 描述了当前时间方面的不确定性概念。它使用一个保证包含操作发生时间的时间间隔。这种方法更好地澄清了操作肯定或可能发生的时间。时间同步使用原子钟或 GPS 信号。

除 Google Bigtable 本身外，许多 Bigtable 数据库都支持记录时间戳的概念。这些时间戳并未完全达到 Google TrueTime API 那样的科学水平，但它们提供了在特定用例中可能足够的近似值。值得注意的是，Accumulo 在集群内拥有自己的分布式时间 API。

## 可靠性

可靠性是指服务可用并能响应您的请求。这意味着无论集群内部发生什么，您都能访问服务和数据。

相反，如果您无法与集群中的服务器通信且无法访问服务器中的数据，您的数据库需要处理通信缺失的问题。

数据库还需要处理故障。如果磁盘驱动器损坏会怎样？单个服务器的主板呢？覆盖数据库集群四分之一的网络交换机呢？这些正是让数据库管理员彻夜难眠（仔细想想，也是让他们有工作可做的事情）的问题。

在本节中，我将讨论 Bigtable 数据库如何提供功能来缓解数据库集群可靠性问题。

## 成为 Google

在我在第 1 章中介绍的 Google Bigtable 论文中，其作者讨论了运行大型分布式数据库的观察结果。Bigtable 支持 Google Analytics、Google Earth、Google Finance、Orkut 和个性化搜索。这些是大型系统，Google 关于此类系统的观察很有趣。特别是，他们发现了各种系统问题的原因，如下所示：

- 内存损坏：系统的内存状态变得无效
- 网络损坏：数据在传输过程中被修改
- 时钟偏差较大：服务器对“当前”时间不一致
- 机器挂起：某些机器不响应而其他机器响应
- 扩展且非对称的网络分区：发生长时间网络滞后，还会出现“脑裂”，即节点集群被不均匀地分成两个（或多个）集群，每个集群都在接收请求，仿佛整个集群仍在运行并可通信
- Google 使用的其他系统中的错误：例如，像分布式 Chubby 文件锁机制这样的依赖服务
- GFS 配额溢出：实际上磁盘空间耗尽
- 计划内和计划外的硬件维护：集群中的工作负载受到影响

这些问题影响各种分布式数据库，在评估特定数据库在企业应用中的可靠性时，您需要了解它们如何处理上述情况。

有了这些信息，您可以识别系统中更高风险的区域，包括是否需要解决单点故障（SPoF）。SPoF 是灾难性服务不可用的主要原因，因此我在本书中花了大量时间来识别它们。我建议您针对我讨论的每一个问题，为实时生产服务加以解决。

## 确保可用性

Bigtable 数据库中的表不是一个物理对象。相反，数据存储在片中。这些片都标记为与表名相关联。片分布在许多服务器上。

如果管理片的服务器失败，则需要进行处理。通常，在 Bigtable 克隆中，会选举另一台片服务器来接管失败服务器上的片的主控节点。这些片在剩余服务器之间共享，以防止单个服务器过载。

如何选择这些辅助服务器以及它们接管这些片操作所需的时间是重要问题，因为它们可能影响数据和服务可用性，如下所示：

- 一些 Bigtable 克隆有一个主进程来监控片服务器，如果片失败或无响应，则重新分配它们的片。这些主进程还负责添加或删除表等数据库更改，因此这些主进程也响应有限的客户端请求。
- 在某些数据库（例如 Hypertable）中，这些主进程不是高可用的，这意味着如果主进程也失败，您可能会遇到问题。通常，您可以在几秒钟内启动另一个主进程，但重要的是要明白，为了保证可用性，需要执行此操作。
- 其他 Bigtable 克隆（HBase、Accumulo）会运行备用主进程，故障转移立即发生且客户端不知情。Accumulo 甚至有一个名为 FATE 的功能（说来也好笑），如果主进程在修改过程中失败，它会保证并重播任何数据库结构更改请求。这防止了数据库架构损坏。
- 其他数据库（Cassandra）在集群所有成员之间使用闲聊协议，完全避免使用主进程。这使 Cassandra 具有最少数量的组件，并允许集群中的每个服务器看起来都相同，所有这些都使管理和设置更容易，同时也有助于保证可用性。

## 可扩展性

任何人都可以创建一个在单台机器上加载和查询少量记录时看起来很快的数据库。然而，扩展到 PB 级需要大量工作。因此，在本节中，我将突出显示可以帮助您扩展读写工作负载的功能。

本章介绍的功能特定于本书中提到的 Bigtable 克隆。实现可扩展性的许多其他策略是可能的，包括：

![](img/2afea990c282e97644b1fafcb6223852_175_0.png)

- 使用分布式文件系统。在物理磁盘/服务器之间共享负载，可以通过以下任一方式实现：
  - 本地 RAID（廉价磁盘冗余阵列）数组
  - 诸如 HDFS（Hadoop 文件系统）之类的共享存储系统
- 原生实现。在操作系统旁边使用像 C++ 这样的编译型编程语言，始终比像 Java 这样的字节码或解释型语言更快。

大多数 Bigtable 克隆是在 Java 之上实现的，Hypertable 是值得注意的 C++ 例外。

- 利用快速网络。对于高速操作，请使用至少 10-Gbps 的交换机，尤其是在使用共享网络存储时。
- 设置独立网络。有时，将客户端到数据库的网络负载与数据库到存储或数据库节点间通信分开是有用的。在较大的集群中，如果网络是共享的，节点间通信也可能开始淹没数据网络。在非常大的集群中，最好有一个用于服务器间通信的辅助网络以避免此问题。





- 使用日志写入内存。某些数据库可以在内存中接收写入，速度非常快，同时会将更改的小记录（称为日志，Journal）写入磁盘，以确保服务器故障时数据持久。这个日志更小，因此保存速度更快，比将更改本身应用到磁盘上的所有数据库结构要快。

## 并行摄取数据

向数据库写入大量数据时，分散负载。如果有99%的新数据都落在其中一台服务器上，那么拥有一个分布在100台服务器上的2PB数据库也没有意义，这样在数据摄取时很容易导致性能不佳。

Bigtable数据库通过根据行键（有时称为分区键）分布数据来解决这个问题。相邻的行键值保存在同一片 tablet 中，彼此靠近。

为确保新数据分布在各服务器上，请选择一个行键，保证新记录不会位于单个服务器上的同一片 tablet 中，而是存储在分布在所有服务器上的许多片 tablet 中。

- Accumulo 允许你插入自己的负载均衡器实现，从而使你可以根据需要指定行是保持在一起还是分布在集群中。

- Accumulo 和 HBase 还支持本地性组，用于将同一行的特定列保持在一起。这对于保证快速读取速度特别有用。Hypertable 也支持本地性组，其功能称为访问组（access groups）。

## 内存缓存

数据库系统可能会经历极端的输入和输出负载，如下所述：

- 在许多系统中，相同的数据经常被请求。考虑一个在各个板块显示最新新闻的新闻网站。在这种情况下，保持最新新闻缓存很重要，而不是每次请求时都返回磁盘访问它们。

- 当需要高速写入时，处理它们的最高效方式是将所有数据写入内存数据库文件，只将日志（更改的简短描述）写入磁盘，这在提高吞吐量的同时，在系统故障时保持持久性。

最好拥有一个能够原生且自动地管理高速写入和读取缓存的系统。Hypertable 就是这样一个数据库，它会主动缓存数据，监控系统使用情况并自动更改内存优先级。

## 索引

与键值存储一样，Bigtable 克隆在跟踪分布在许多（甚至数百）数据库服务器上的大量键方面非常出色。这些数据库的客户端驱动程序会缓存这些键范围分配，以最大限度地减少查找键存储位置与从 tablet 服务器请求其值之间的延迟。

Bigtable 不存储单个值，而是存储多个值，每个值在一个列中，列被分组为列族。这种安排使 Bigtable 克隆更像传统数据库，由数据库管理存储的字段。

然而，与键值存储一样，Bigtable 通常不会查看或使用其值的数据类型。本书中没有 Bigtable 数据库开箱即用支持值的数据类型，尽管 Cassandra 允许为值创建二级索引。然而，这些二级索引仅允许列值在“where”子句中用于比较，它们不会像传统索引那样加快查询时间。

你可以将键值存储中使用的索引变通方法应用于 Bigtable。图 10-2 显示了单列索引和复合索引。

然而，所示的索引方法是有限的，因为你需要预先知道所需的字段组合，才能为每个查询术语组合构建索引表。只有当 Bigtable 数据库支持事务，或在写入操作期间实时更新索引时，索引才是一致的。

如果数据库不支持在事务边界内自动更新索引表，那么在一瞬间，数据库将保存数据但没有其索引。支持事务的数据库可以在单个原子事务中同时更新数据表和索引表，确保数据库索引的一致性。如果你正在写入的服务器在写入值之后但在写入索引之前死亡，这一点尤其关键——行值可能永远无法被搜索！在这种情况下，你必须在服务器故障转移时手动检查数据不一致。

### A. 链接到所有订单的单产品索引

| Row Key | Column family:name | Column family:name | Column family:name |
|---|---|---|---|
| Product-1234 | "Order-34 value: -" | | |
| Product-435 | "Order-34 value: -" | | "Order-93 value: -" |
| Product-9342 | | "Order-78 value: -" | |

### B. 基于产品和购买者所在县的复合索引

| Row Key | Column family:name | Column family:name | Column family:name |
|---|---|---|---|
| Product-1234_County:Derbyshire | "Order-34 value: -" | | |
| Product-435_County:Derbyshire | "Order-34 value: -" | | |
| Product-435_County:Norfolk | | | "Order-93 value: -" |
| Product-9342_County:Suffolk | | "Order-78 value: -" | |

图 10-2 Bigtable 数据库中的二级索引表。

Hypertable 是一个显著的例外，因为它确实提供有限的键限定符索引（用于检查给定行是否存在某列）和值索引（用于等于、以...开头和正则表达式匹配）。然而，这些索引不支持范围小于或大于查询。

其他通用索引方案可用于 Bigtable 克隆。其中一个项目是 Culvert (https://github.com/booz-allen-hamilton/culvert)。该项目旨在为基于 HDFS 的多个 Bigtable 实现生成通用二级索引方法。支持 HBase 和 Accumulo。

该项目自 2012 年 1 月以来一直处于休眠状态，但代码仍然可用。将来它可能不再适用于最新的数据库，要求组织构建自己的版本。这意味着了解 Culvert 的方法可能有助于你设计自己的索引策略。

商业支持供应商，例如面向 Accumulo 的 Sqrrl Enterprise，提供他们自己的专有二级索引实现。如果你需要这种类型的索引，请考虑这些产品。同样，Solr 搜索引擎也已用于 Bigtable 克隆之上。

![](img/2afea990c282e97644b1fafcb6223852_179_0.png)

使用额外的搜索引擎层会占用更多存储空间（字段值存储两次），并且如果在数据库事务之外更新，可能无法保证事务一致性。Cassandra 确保一致的 Solr 索引更新，是 DataStax Enterprise 版本中的显著例外。

Solr 是作为 Bigtable 中值存储的 JSON 文档进行全文索引的有用选项。但如果你存储文档，最好考虑文档存储。

## 聚合数据

在事务数据库系统中，单个行被创建和更新，而在分析系统中，它们被批量查询并应用计算。

如果你需要为大量数据提供高速分析，那么你需要不同的方法。理想情况下，你希望能够在数据本身附近运行聚合计算，而不是通过网络将大量信息发送到客户端应用程序进行处理。

本书中所有 Bigtable 克隆都支持 HDFS 用于存储和 Hadoop Map/Reduce 用于批处理。Accumulo 很突出，因为它包含一个原生扩展机制，在实践中可能比 Hadoop Map/Reduce 更适合批处理。

Accumulo 迭代器是可插拔的 Java 扩展，你可以自己编写并用于实现各种低级查询功能。你可以使用它们来：

- 将数据分片到 tablet 服务器。
- 对数据排序（用于将最新数据优先存储）。
- 过滤数据（用于基于属性的访问控制）。
- 聚合数据（求和、平均值等）。

HBase 0.92 中最近引入的 HBase 协处理器也允许类似于 Accumulo 提供的功能。它们最终还将允许 HBase 具有类似于 Accumulo 的安全（可见性迭代器）功能。





## 配置动态集群

在尽可能并行化数据后，您可能会发现需要向集群添加更多服务器以处理负载。这需要在集群中重新平衡数据，以均衡查询和摄入负载。当您需要扩大集群规模以承载更大的应用负载时，这种重新平衡尤为重要。

您可以通过添加更多服务器，然后指示主节点（或对于无主节点的Bigtable克隆（如Cassandra）指示整个集群）将平板重新分布到所有实例，来在Bigtable克隆中支持集群弹性。此操作与大多数Bigtable实现中的服务器故障转移类似。

HDFS区域的控制权被移至新服务器，如果更改尚未刷新到HDFS，则该服务器可能需要重放日志（通常称为预写日志——WAL）。在某些数据库（如HBase）中，此过程可能需要十分钟才能完成。

扩容后，您可能决定要缩容，尤其是在数据摄入高峰期，您添加了更多服务器却只接收到更多并行信息的情况下。这在信息在特定已知截止日期提交的系统中很常见，例如政府纳税申报截止日期。同样，这需要重新分布平板，逆转前述的扩容过程。

在许多情况下，配置和启动此过程是一项手动操作。您无法将Bigtable加入集群并期望集群在不向集群发出命令的情况下神奇地重新分配平板。某些商业企业版本（如DataStax Enterprise）确实会自动化此过程。

![](img/2afea990c282e97644b1fafcb6223852_180_0.png)

## 第11章

## Bigtable用例

### 本章内容

- 重构数据以按列存储
- 存储数据以供日后分析

Bigtable用于跨多台服务器管理海量数据，数据量可达PB级，服务器数量可达数百甚至数千台。

如果您正在使用关系型数据库但遇到问题，可能会认为Bigtable克隆是寻求帮助的自然起点。毕竟，它们是表格，所以一定与关系型数据库相似，对吧？不幸的是，事实并非如此。

Bigtable克隆能够很好地处理关系型数据库无法解决的一些问题——例如稀疏数据问题，即数据集包含多种不同类型的值，但只有少数值被使用。Bigtable克隆还能够在数据流转过程中进行分析，而不是在单独的数据仓库中进行隔夜批处理。

本章展示了在关系型数据库中管理数据与在Bigtable中管理相同数据的区别。我还讨论了如何有效地存储数据以供日后分析，并为已分析的数据提供历史摘要。

### 处理稀疏数据

有时，关系型数据库管理系统（RDBMS）可能会有一种表设计（架构），其中列没有值。一个示例是社交媒体网站，某人尚未提供其照片。

### 使用RDBMS存储稀疏数据

关系型数据库中的空值（与空字符串相反）通常占用几个字节，这通常没问题，因为字段未填充——而填充后（例如存储上传的图片）则更像是一个20字节的字符串。两个字节比20个字节好。

不过，在某些情况下，每个空白字段的这两个字节可能会浪费大量空间。考虑一个联系人应用程序，它支持每种网络类型的用户名和电话号码——手机、家庭和办公电话——以及Twitter、Facebook和百度等社交网络，针对数百个选项和地址各设有一列。这意味着每条记录浪费数百个字节。

如果您和我一样，每个联系人至少占用三个字段（参见图11-1）。如果您提供联系人管理服务，您可能正在为支持的300个字段存储297个空字段。将其扩展到共享的全球应用程序，您将面临TB级的浪费空间。

作者：所以你无法从全球扩展到全世界，因为它们意思相同——所以规模是一样的。

在您考虑对单个联系人进行查询并拉回300列（其中许多为空）之前，情况已经如此。这些空列的2字节标记在结果集通过网络发送并在客户端处理时，在空间上代价高昂。

使用Bigtable而不是关系型数据库来管理稀疏数据，可以缓解此存储问题。

图11-1：RDBMS中的稀疏联系人表。

| 联系人 ID | 电子邮件 1 | 电子邮件 2 | 手机 | 家庭电话 | Twitter |
|---|---|---|---|---|---|
| 1234 | a@a.org | NULL | NULL | 555-4567 | NULL |
| 5428 | NULL | NULL | NULL | NULL | @somedude |
| 2353 | b@c.com | u@v.net | NULL | NULL | NULL |
| 9724 | NULL | NULL | NULL | NULL | NULL |

### 使用Bigtable

在Bigtable中，您可以为每种网络类型（电话、社交媒体、电子邮件、邮寄）建立一个列族，并为每个定义的类型（家庭电话、手机、办公电话）建立一列，来建模相同的联系人应用程序。

Bigtable仅存储您在每条记录实例中指示的列。如果您指示三列——电子邮件、家庭电话和手机——那么Bigtable将精确存储这三个列值。没有空值，也没有浪费空间，如图11-2所示。

如果您需要查找所有带有电话号码的联系人——例如，电话列族中至少有一列——那么您需要考虑此因素。如果您正在查看手机中的所有联系人以便拨打电话，就会出现这种情况；在这里显示没有电话号码的联系人毫无意义！

在这种情况下，数据库必须支持列族和列名的列存在查询。某些数据库（如Hypertable）允许您设置特殊的限定符索引，以确保此类存在性查询在大型数据集上能够快速运行。

另外，请记住，某些Bigtable克隆不为值提供高级匹配函数，而是将其存储为“哑”二进制数据，无法使用数据类型特定操作进行比较——例如，搜索所有以“Adam F”开头的联系人名称（字符串字段）。这是一个处理字符串值的前缀匹配查询。大多数Bigtable克隆提供精确匹配功能，但不原生支持部分匹配或数据类型特定范围查询（小于和大于）。

| 行键 | 列值 |
| :--- | :--- |
| 1234 | email:1 = a@a.org; phone:home = 555-4567 |
| 5428 | social:twitter = @somedude |
| 2353 | email:1 = b@b.com; email:2 = u@v.net |
| 9724 | |

图11-2 Bigtable克隆中的稀疏数据。

Hypertable的值索引确实支持精确匹配、前缀匹配和正则表达式匹配。如果您需要经常使用此功能，Hypertable可能适合您。

Bigtable克隆也不支持关系，而是倾向于存储多份数据副本以最大限度地减少读取时的处理。这一过程称为反规范化。虽然在某些情况下，这种方法会消耗更多磁盘空间，但它能够实现非常高效的读取，其吞吐量高于大多数关系型数据库可提供的吞吐量。

### 分析日志文件

日志文件在各种系统和应用程序中非常普遍。能够记录这些文件以供日后分析是一项宝贵的功能。

日志文件记录和分析是一项非常复杂的工作。在关键任务企业应用程序中，每个系统间调用都包含跟踪代码并不罕见。此代码使应用程序能够检查错误、无效值和安全漏洞，以及每个操作的持续时间。

这些海量信息从数百台服务器收集。随后，它会在近乎实时的情况下进行分析，以确保系统的跟踪功能和状态保持最新。这样一来，在用户服务中断之前就能发现问题。

### 分析流转中的数据

关系型数据库分析数据的传统方法是白天存储数据，然后在固定间隔（通常是过夜）在数据仓库中创建该数据的不同结构，以便次日进行分析。

对于贵公司当前的企业软件销售，每日数据摘要可能就足够了。另一方面，在金融服务高度监管的国家，此信息需要在五分钟以内。系统监控也是如此。拥有一个滞后24小时或更久的视图毫无意义；您需要在摘要可用时立即获得它们。

Bigtable克隆非常适合收集此信息。它们可以具有灵活的列，因此如果特定日志条目没有某个字段的数据，则根本无法存储。（日志条目示例请参见图11-3。）Bigtable克隆还允许您以多种结构存储数据。




### A. 典型日志文件数据

| 主机 | 进程 | 时间戳 | 类型 | 函数 | 持续时间 |
|---|---|---|---|---|---|
| server1 | jboss | 2014-09-05T09:04:32 | Java RPC | getCreditScore | 12.3 |

### B. 在 Bigtable 克隆中建模的日志文件数据

| 行键 | 列值 |
|---|---|
| 34BD7E44 | 主机名: server1<br>主机:进程: jboss<br>事件时间: 2014-09-05T09:04:32<br>事件类型: Java RPC<br>Java 函数: getCreditScore<br>事件持续时间: 12.3 |

图 11-3: 典型日志文件条目。

要快速了解一天中五分钟、一小时、一天时间段的情况，您可以同时以替代结构存储相同的数据。这是 NoSQL 系统中常用的反范式模式的应用，如图 11-4 所示。

### A. 5 分钟日志索引

| 行键 | 列族:名称 |
|---|---|
| 2014-09-05T09:05:00 | Event:34BD7E44:duration 12.3 |

图 11-4: 同一条日志条目按不同时间段索引。

### B. 按小时日志索引

| 行键 | 列族:名称 | 列族:名称 |
|---|---|---|
| 2014-09-05T10:00:00 | Event-34BD7E44:duration 12.3 | Event-728B5D43:duration 69.4 |

前面的反范式方法能够在不同系统中按不同时间间隔快速搜索数据，这对于临时查询以及构建数据摘要非常有用，我将在下一部分讨论。

### 构建数据摘要

拥有额外的索引表允许守护程序定期高效地重新计算最近五分钟、一小时和每日摘要。

无需范围索引或扫描所有数据行来查找最近五分钟的数据，您只需将当前时间向上取整到五分钟间隔，并在日志摘要表中查询该间隔的所有数据即可。

使用专用系统迭代器（如 Accumulo 所做）或存储过程，可以在数据库中非常高效地完成此计算。（参见图 11-5，该图显示正在更新的摘要表。）

图 11-5: 计算的摘要表。

| 行键 | 列族:名称 | 列族:名称 |
|---|---|---|
| 2014-09-05T11:00:00 | duration:mean<br>40.85 | duration:samples<br>2 |

## Bigtable 产品

### 本章内容

- 控制数据分布
- 最大化安全性
- 提高性能
- 在全球范围内分布数据

现在，我敢打赌你感觉就像糖果店里的孩子，知道自己只能买一种糖果——但*选哪一种*才是问题！你已经看到了未来，并且知道你想要一个 Bigtable NoSQL 数据库，因为，正如名称所暗示的那样，它们很大，而且是表格形式；无论你关注的是极大的数据集、政府级安全性、具有数据一致性的高性能，还是数据的全球分布——总有一个 Bigtable 适合你！

在本章中，我将讨论每种不同的用例，以帮助你确定哪个 Bigtable 符合你的需求。

## Google Bigtable 的历史

Google 于 2006 年发表了其 Bigtable 论文。该论文首次描述了一组相关技术，Google 一直在使用这些技术来存储和管理其服务下的数据。

特别值得注意的是，设计决定避免表之间的连接，而是采用反范式方法——即，为不同用途保留某些数据的副本，例如摘要记录和详细记录都带有“患者姓名”列。

Google 的 Bigtable 设计得足够灵活，可用于各种 Google 服务。因此，Bigtable 是一种通用数据库，可能适用于广泛的用例，很像其关系型数据库的前辈。

Bigtable 基于若干构建块构建。第一个是名为 GFS（Google 文件系统）的分布式文件系统。该文件系统由名为 *Chubby* 的分布式锁定机制补充，它确保对单个文件的写入和读取是原子的。

如今，这种设计应用于开源的 Hadoop 分布式文件系统（HDFS）。还使用了用于存储数据的 SSTable 文件格式。当今许多 Bigtable 克隆版共享此功能。

Bigtable 还应用了多种架构和数学技术：

- 数据压缩
- 在多个服务器之间共享表的一部分（片段）
- 布隆过滤器

布隆过滤器是特殊的“空间高效”索引，它会告诉你“此键肯定不存在”或“此键可能存在”于数据库中。当查找可能不存在的键时，它们的使用减少了磁盘 I/O 操作。

Bigtable 启发了（有时与键值世界中的 Dynamo 一起）许多开源软件开发人员实现高度可扩展的宽列存储。这些列存储对零散的稀疏数据具有高度容忍性，并在极端规模下运行。

## 管理表格化大数据

处理大数据和 Bigtable 时有许多最佳实践、技巧和窍门可用。我只强调了其中几个，但论坛中也充满了其他选项。

![](img/2afea990c282e97644b1fafcb6223852_189_0.png)

大数据这个词被过度炒作了。它指的是管理非常快速、大型、可变或复杂的数据集，通常涉及分布在许多机器上的数十亿条记录（数据），并更改该数据的结构，以便存储它。

## 设计行键

HBase 和 Cassandra 按行键分布数据。每个区域服务器管理不同的键空间。这意味着数据分布——因此，摄入和查询性能——取决于你选择的键。

考虑一个管理日志文件的应用程序。你可能会想使用消息的日期和时间作为行键的开头。但是，这样做意味着最新信息将驻留在管理最高行键值的单个服务器上。

所有新摄入的数据都将命中这个单个服务器，减慢摄入性能。如果一组监控仪表板都在查询最近五分钟的数据，情况会更糟，因为这个单个服务器也会承担最高的查询负载。性能会受到影响——而且有人可能会对你大喊大叫！

相反，请使行键成为在机器之间分布良好的内容。一个具有跨可能值范围的随机值的唯一键是一个很好的开端。Java 包含一个 Universally Unique Identifier (UUID) 类来生成此类 ID。某些 Bigtable 也具有此内置功能。

相反，请将用作列名称查找而非行键的键值建模（有关此主题的更多信息，请参阅以下部分）。

不过，你需要小心，因为不同的键策略在性能方面会产生不同的读写权衡。键越随机，相邻行存储在一起的可能性就越小。

使用非常随机的键意味着写入速度更快，但读取速度更慢——因为数据库会扫描许多分区来查找应用程序中的相关数据。这可能是问题，也可能不是问题，具体取决于你的行之间的相关程度。

![](img/2afea990c282e97644b1fafcb6223852_190_0.png)

通过使用二级索引，你可以缓解这个问题，因为索引字段存储在存储键之外，这让你两全其美。

## 键和值反转

在关系型数据库中，如果要快速查找表值，可以添加列索引。此索引保留了哪些记录具有哪些值的列表，按值本身排序。这种方法使范围查询（小于和大于）比扫描整个数据库快得多。

大多数 Bigtable（Hypertable 除外）都没有此类值索引。相反，所有索引都在键上执行——无论是行键还是列键（列名）。这意味着你必须习惯以不同的方式建模数据。你可能还需要创建自己的索引表以进行快速查找。请考虑图 12-1 中显示的传统关系型数据库架构。

| 员工 ID | 名 | 姓 | SSN | 税率 | 部门 |
|---|---|---|---|---|---|
| 1234 | Adam | Fowler | 123-444422 | 80 | 销售 |
| 5428 | Junior | Banker | 146-236563 | 20 | 投资 |
| 2353 | Kelly | Homeworker | 834-125323 | 0 | 工程 |



在此架构中，在部门列添加索引可让你执行快速查找。在 Bigtable 克隆中，这通常是不可能的。一些 Bigtable 克隆提供二级索引，但这些索引并不能加速查询。相反，它们只是将列标记为可查询。Apache Cassandra 拥有这类索引。其他 Bigtable（如 Hypertable）拥有真正的二级索引，能够加速查询，类似于其 RDBMS 关系。

相反，你需要一个员工部门索引表，其中将部门值存储为行键，并使用以下两种方法之一存储员工编号：

- 列名且值为空：此处是将列名用作记录上的“标志”。
- 列族，名称和 ID 中包含汇总详细信息：允许在无需进一步查找的情况下显示汇总。图 12-2 展示了反规范化的示例。

### A. 员工表

| 行键 | 列值 |
| :--- | :--- |
| 34BD7E44 | person:firstname Adam<br>person:surname Fowler<br>tax:SSN 123-444422<br>employee:department Sales<br>employee:id 1234<br>tax:percent 80 |
| 2745BB8C | person:firstname Junior<br>person:surname Banker<br>tax:SSN 146-236563<br>employee:department Investments<br>employee:id 5428<br>tax:percent 20 |
| 185CE732 | person:firstname Kelly<br>person:surname Homeworker<br>tax:SSN 834-125333<br>employee:department Engineering<br>employee:id 1253<br>tax:percent 0 |

图 12-2 Bigtable 员工部门和员工实现。

### B. 带有反规范化汇总信息的部门索引表

| 行键 | 列值 |
| :--- | :--- |
| Sales | 34BD7E44:name Adam Fowler<br>34BD7E44:id 1234 |
| Engineering | 185CE732:name Kelly Homeworker<br>185CE732:id 1253 |

这之所以有效，是因为键会自动编入索引，并且特定行键下某个列族的所有数据都彼此保持本地，从而使查找速度很快。

另一个好处是，如果员工属于多个部门，此模型仍然适用。默认关系模型（如图 12-1 所示）则不然。

## Bigtable 的反规范化

基本的键值反转示例会让你在数据库中得到两个不支持连接的表。因此，你需要执行两个数据库请求来获取部门中员工的所有员工信息。

如果你经常以这种方式执行查找，可能需要考虑另一种方法。例如，在通过部门查找时，你始终显示员工摘要。在这种情况下，将一些摘要数据从员工详细信息表复制到员工部门表中。这称为反规范化，如图 12-2 的 B 部分所示。

一些 Bigtable 克隆（例如 Cassandra）提供自动列名排序。在图 12-2 中，我将员工的全名用于列名中，这意味着我不需要对结果数据进行排序。（我保留了行键，以防公司中有多个名叫 John Smith 的人。）在应用程序中，我在显示用户界面中的名称时按分号拆分列名。

在我的应用程序中，我现在可以按部门提供非常快速的员工查找，并显示带有摘要信息的员工列表，而无需进行大量处理或应用程序端排序。唯一的代价是在同一条记录中以两种方式存储这些信息略有增加（这是用磁盘空间换取更高读取速度的示例）。

## 扫描大型键集——Bloom 过滤器

Bigtable 克隆（与其键值存储同类产品一样）通过管理一组键来存储数据。这些键通常经过哈希处理，以在集群中平衡数据。

当查询键为特定值的记录列表时，必须将查询分发到所有节点。如果每个节点管理数百万条记录，则可能需要一些时间。

Bloom 过滤器正是为此而生。你可以在所有 Bigtable 产品的列名上添加 Bloom 过滤器。与其扫描整个数据库来回答“哪些行的键等于此名称”这个问题，Bloom 过滤器会告诉你“这行可能在结果中”或“这行肯定不在结果中”。这将最大限度地减少需要彻底搜索的键空间，从而减少磁盘 I/O 操作和查询时间。

Bloom 过滤器占用内存存储空间，但它们是可调节的。你可以调节行匹配的概率。不正确的匹配称为假阳性匹配。将匹配权重从 0.01 更改为 0.1 可能会节省过滤器中一半的 RAM —— 因此值得考虑这样做。在 HBase 中，此设置为 `io.hfile.bloom.error.rate`，默认值为 0.1。你还可以通过使用 `bloom_filter_fp_chance` 参数将其设置为所需的小数值来调节 Cassandra。

## 使用 HDFS 分发数据

你有一个非常出色的 HBase 安装，正在将数据均匀分布到整个集群。干得好！

现在，将注意力转向数据持久性。如果磁盘失败会怎样？如何持续管理副本？如何对内部表结构执行快速追加？

HDFS 正是为此而生。HDFS（Hadoop 分布式文件系统）基于最初的 Google 文件系统。HDFS 非常适合摄取非常大的文件，并将数据分布到服务器集群中。

此外，默认情况下，HDFS 会保留数据的三个副本，在数据中心中提供跨机器甚至机架的冗余。

HDFS 不会做的是维护指向这些大文件中存储数据的索引或指针。HDFS 也不允许修改其上存储的文件的特定部分。为了提供索引并支持数据更新，你需要在 HDFS 之上运行一个 NoSQL 数据库。图 12-3 展示了 HBase 集群如何将信息存储在分布于 Hadoop 集群的多个 Hadoop HDFS 分区上。

HBase 不会存储许多小表文件，而是为每个行存储较少的、非常大的文件。新数据会追加到这些文件中。更改也会被追加，因此你不需要修改现有表文件的早期部分。此过程与 HDFS 存储机制非常契合。

HBase 为 HDFS 提供了一种在超大型数据集中索引和查找适当小记录的方法。Hadoop 通过 HDFS 为 HBase 提供了经过验证、高度并行的分布式文件系统，并通过 MapReduce 提供批处理功能。

![](img/2afea990c282e97644b1fafcb6223852_194_0.png)

## 批处理 Bigtable 数据

数据库查询分为两种类型：

- 结果需要尽快得出。
  这些是数据分析用例，例如用户在数据库中搜索或列出记录。

- 结果计算需要时间。
  这些是长时间运行的聚合或分析及报告作业。这些长时间运行的作业通常不涉及用户坐在屏幕前等待答案。

为了生成结果，结果集也可能需要进行处理，而此过程需要一种不同的作业调度和管理方式。幸运的是，Hadoop MapReduce 提供了此功能。

一个简单的 Map/Reduce 作业通常包含两个操作：

1. map 任务扫描数据集并按所需格式汇总匹配的数据。
2. reduce 任务获取这些数据并为查询生成答案。reduce 任务的输出也可以作为 map 任务的输入，从而允许链式分析。

一个简单的 MapReduce 作业示例是分析 HBase 数据库中的公民详细记录，按年龄分组生成公民的平均身高。

在此示例中，map 函数返回一组包含身高和年龄信息的记录。reduce 函数按年龄对这些记录进行汇总，并使用总和和计数计算平均值。

你可以运行更复杂的 MapReduce 作业，将一个操作的结果作为另一个操作的输入。这样，可以构建复杂的分析链。

HBase 提供了特殊的面向表的 map 和 reduce 操作。猜猜它们叫什么？没错，就是 TableMapper 和 TableReducer！TableMapper 提供一个行对象，使在 MapReduce 中操作表格数据变得容易。

MapReduce 对于 count、sum 和 average 等简单操作的缺点是，大量数据会被传输到查询的 MapReduce Java 代码中。理想情况下，你希望这些结果直接在数据旁边、在 HBase 运行时本身中计算。

## 协处理器

HBase 0.92 引入了协处理器功能，这将使 HBase 最终能够包含复杂过滤和访问控制等内置功能。

不过，目前你可以使用协处理器实现预计算例程。与其在查询时执行聚合操作，协处理器提供在读取或保存数据时执行的观察器实例。这实际上允许在查询之前预计算结果。可以将它们视为类似于关系数据库触发器的东西。提供了多种观察点，包括：

- preGet, postGet：在 Get 请求之前和之后调用。
- preExists, postExists：在通过 Get 请求进行存在性检查之前和之后调用。
- prePut, postPut：在保存客户端数据之前和之后调用。
- preDelete, postDelete：在客户端删除值之前和之后调用。

计算这些聚合后，HBase 需要一种方法来允许客户端请求其值。可以创建自定义端点来提供这些数据。端点可以与任何 Observer 实例通信，从而允许端点访问预计算的聚合。

端点可以被视为关系数据库世界中存储过程的等价物。它们类似于实际在服务器上运行并可由多种客户端调用的客户端代码。

端点和观察器可以在 HBase 中执行任何操作，因此在部署之前，请务必了解你的代码在做什么！协处理器将来应该提供一种扩展 HBase 内部工作原理的方法。




## 评估 HBase

HBase 是当今 NoSQL 领域中最初且最知名的 Bigtable 克隆版，且与 Hadoop 紧密关联，这使其成为任何拥有大规模 Hadoop 部署的组织的显而易见的 NoSQL 数据库候选者。

不过，如果您考虑使用 HBase，需要考虑几个要点。例如，HBase 是用 Java 编写的，因此其速度不如用 C++ 实现的数据库。

此外，HBase 不具备事务一致性，因此可能不适合作为某些关键任务工作负载的主数据主存储。同样，HBase 需要 HDFS 存储这一事实对不使用 Hadoop 的组织来说是一个障碍，因此 HBase 为应用程序架构增加了更多复杂性，并需要额外知识来部署它。

关系型数据库世界中的并非所有问题在 Bigtable 中都已解决。在 Bigtable 中，您的数据仍处于表结构中，为了快速操作，至少需要一些前期架构设计，设计此架构并使其正确需要时间；迫使数据适应表存储模型还会迫使您编写“管道”代码，以便在读取和写入数据库时转换数据。

例如，HBase 必须完全脱机才能创建新列族或新表。这是持续敏捷开发的一大障碍。

没有专门的商业实体支持 HBase。可以说，Cloudera 是唯一提供广泛 HBase 支持的商业公司，但它目前正在其 Hadoop 发行版之上销售三种 NoSQL 数据库的支持。这三种是 Accumulo、MongoDB 和 HBase。在其网站上，Cloudera 将 HBase 定位为 Hadoop 的入门级数据库。

请确保 HBase 具备您所需的所有功能，并且您能为部署找到合适的支持和开发专业知识。您可能希望在 HBase 上拥有更多内部支持，并且请务必在概念验证测试的各个阶段前期确认您的设计。

## 保护您的数据

一旦将数据导入和导出系统的兴奋感过去了——而且这种感觉会很快过去——您就会想将注意力转向保护数据。

保护数据的一种方法是基于特定用户角色或权限来保护对其的访问——例如医疗记录、员工地址和账单详情等数据。

某些行业标准要求您保护记录。例如，信用卡处理要求在输入完整卡号后，后续屏幕上仅显示最后四位数字（完整卡号在应用程序中被隐藏）。

### 单元格级安全

传统的安全方法要求应用程序代码处理安全，包括对用户进行身份验证、发现其角色，并确保他们只能访问应访问的记录。多年来，关系型数据库管理系统一直是这样。许多 Bigtable 克隆版也是如此。

该模式的问题在于数据库本身的认证（如国防部和监管机构），以及缺乏内置的权限模型。

针对国防和敏感政府机构等公共团体的认证和认可，为组织和公众提供保证，即已遵循编写安全代码的最佳实践。如果在应用程序级别实现安全，则应用程序和数据库将作为单一系统一起认证。这对某些人来说可能不是问题，但如果您试图证明在安全数据库之上构建新应用程序的合理性，拥有经过认证的数据库对于向企业提供信息安全保证很有用。

将安全模型构建到您自己的代码中并非易事。首先，您需要构建一组安全插件，以便对用户进行身份验证并在一个或多个现有企业系统中查找其角色。然后，您需要一种方法将特定记录的权限分配给用户。这些都不容易构建、维护或防止入侵。

请参考以下带有单个用户访问的摘要护理记录示例，我假设数据在记录级别受到保护。这是一种反模式——一种您不应该在实际系统中应用的模式。之所以是反模式，是因为它不完整，正如我将在下一部分构建健康数据完整安全模型时讨论的那样。

```
Patient: Name: Leo Fowler, Address: 12 Swansea, DoB: 06/March/2014
Permissions: Dr Dye: readwrite
```

摘要护理记录是为患者提供急诊室护理所需的最低个人医疗信息。在英国国家医疗服务体系（NHS）中，此摘要护理记录可通过姓氏、出生日期和地址第一行的组合来访问。任何急诊医务人员都可以访问它。

### 基于角色的访问控制

使用带有内置身份验证、授权和基于角色的访问控制（RBAC）支持的系统有明显的好处。RBAC 允许将权限分配给角色，而不是用户，以便对特定记录执行操作。

使用角色比单个用户访问更易于管理——例如，如果某人从一个部门转到另一个部门。您只需在企业安全系统中更新单个用户-角色列表，而不是更新附加到单个用户的所有权限。然后，您的基于 RBAC 的数据库会在用户下次访问时自动反映新角色。清单 12-1 显示了带有附加角色的摘要护理记录。

### 清单 12-1：摘要护理记录 (SCR) 信息和 RBAC 读/写权限

```
Patient: Name: Leo Powler, Address: 12 Swansea, DoB: 06/March/2014
Permissions: Doctor: read+write, Nurse: read

External Directory System
Role Nurse: Nurse Ratchett
Role Doctor: Dr Dye, Dr A Trainee
```

这表明，拥有医生或护士角色中至少一个的用户可以读取摘要护理记录。这是角色之间的 OR 布尔逻辑，也是大多数安全系统使用的默认 RBAC 机制。

这种方法的问题是任何医生都可以看到信息。角色过于宽泛。您可以进一步细化它们以使其更具体。如清单 12-2 所示，现在只有全科诊所医生可以看到信息。

### 清单 12-2：带有两名急诊医生 RBAC 权限的 SCR

```
Patient: Name: Leo Powler, Address: 12 Swansea, DoB: 06/March/2014
Permissions: BrimingtonSurgeryDoctor: read+write

External Directory System
Role BrimingtonSurgeryDoctor: Dr Dye, Dr A Trainee
```

现在您遇到了相反的问题——过于具体。现在只有本地医生有访问权限。您还希望急诊医生有访问权限。您需要一种方法来定义谁确切地有权访问记录。

### 隔间安全

理想情况下，您希望使用如清单 12-3 所示的布尔逻辑。

对角色使用 AND 逻辑通常通过命名隔间来管理。在清单 12-3 中，您有一个职务角色隔间和一个部门隔间。

### 清单 12-3：Doctor AND EmergencyRoom: read

```
Patient: Name: Leo Powler, Address: 12 Swansea, DoB: 06/March/2014
Permissions: EmergencyRoom AND Doctor: read
BrimingtonSurgery AND Doctor: read+write

External Directory System
Role EmergencyRoom: Dr Kerse, Dr Shelby, Dr Death
Role Doctor: Dr Dye, Dr A Trainee, Dr Kerse, Dr Shelby, Dr Death
Role BrimingtonSurgery: Dr Dye, Dr A Trainee
```

强制所有角色分配都使用 AND 逻辑非常限制，因此系统改用以下逻辑：如果任何分配的角色位于某个隔间中，则确保用户拥有该隔间的所有角色；否则，确保用户拥有任何非隔间分配的角色。

表 12-1 显示了在使用隔间安全时此场景所需的角色。这里，在儿科病房工作的初级医生简正在尝试访问（读取）文档。

| 记录 | 一般角色 | 部门隔间 | 职务角色隔间 | 结果 |
| :--- | :--- | :--- | :--- | :--- |
| HR 政策 | 员工 | - | - | 允许读取 |
| Charlie 儿科病房记录 | 员工 | - | 医生 | 允许读取 |
| 儿科病房程序 | 员工 | 儿科病房 | - | 允许读取 |
| John Doe 的 SCR | 员工 | 急诊室 | 医生 | 拒绝读取 |





此角色分配运行良好。当任何角色分配包含带隔离区的一个时，需要角色——限制谁可以读取记录。当提到多个隔离区时，强制使用 AND 逻辑——用户必须同时拥有两个角色才能访问摘要护理记录。

## Accumulo 中的单元级安全

可能存在没有摘要记录的情况——只有主患者记录。在这种情况下，您希望提供摘要护理记录过滤器。此过滤器可防止未经授权的用户查看某些字段——而不是整个记录。

Accumulo 将额外字段作为其键的一部分。除了行键、列族和列名之外，Accumulo 还包含可见性键。这是一个布尔表达式，可用于将可见性限制为系统中定义的某些角色。

此不可见键仅用于读取安全。除非安全设置配置正确，否则无法查看特定值的用户可能会覆盖它。因此，缺乏可见性并不能防止用户覆盖值。为确保这种情况不发生，请务必正确定义表可见性设置以及单元格值可见性。

## 评估 Accumulo

Accumulo 最初由美国国家安全局创建，因此其安全系统非常友好。当然，您需要管理这种灵活性，以确保没有明显的漏洞。

特别是，您可以使用各种插件将 Accumulo 与现有或自定义的身份验证和授权技术关联。将这些插件内置到数据库层简化了系统设计，并从安全角度使整体架构更容易获得认证。

除非有充分理由不这样做，否则美国国防部被要求为 Bigtable 工作负载使用 Accumulo——而不是用于所有 NoSQL 用例（例如文档、三元存储或键值），这与普遍看法相反——尽管 NSA 被要求将其安全性和其他增强功能贡献给其他开源项目，包括 HBase 和 Cassandra。

Accumulo 还可以使用 HDFS 存储，就像 HBase 可以一样，这在更注重安全的环境中需要类似 HBase 的功能时非常合适。

不过，与 HBase 类似，没有大型公司提供专门支持。Cloudera 再次为 Accumulo 提供支持，作为 HBase 的更高端替代方案。

Cloudera 为其 Hadoop 产品提供 HBase、Accumulo 和 MongoDB。请务必确保您当地的 Cloudera 团队了解 Accumulo，并在过去在类似组织中实施过 Accumulo，并了解其应用场景，而不是 MongoDB 和 HBase。每个数据库都有其优缺点。

## 高性能 Bigtable

在许多需要高性能的情况下，转向 Bigtable 解决方案可以获得所需结果。不过，总会有极端情况。有时您需要从潜在实现中榨取每一丝性能。

也许是为了减少所需硬件，也许您正在为宇宙中的星星编目，或者您只是想物超所值。无论出于何种原因，都有可供评估的选项。

## 使用原生 Bigtable

Java 是一种优秀的语言，但它根本不如 C++ 快。HBase、Accumulo 和 Cassandra 都是作为 Java 应用程序构建的。Java 是企业系统的事实标准语言，因此其地位并不令人惊讶。

直接使用 C++ 和操作系统提供的 API，可以访问比 Java 层更低级别、性能更高的服务。Hypertable 是一种从头开始用 C++ 编写的 Bigtable 数据库，并提供高性能的 Bigtable 实现。

## 索引数据

您已经看到，Bigtable 克隆版像键值存储一样索引键，并将值视为二进制数据。不过，在某些情况下，您确实需要对值本身进行索引。或者，您可能只是太熟悉关系型数据库，想要找回带类型的列！拥有能够对列值提供强类型的数据库，使您能够对值进行索引，并执行其他带类型的操作，例如求和和平均值。

Hypertable 为值和列名称限定符提供二级索引。这些索引允许精确匹配或“以...开头”匹配。Hypertable 在内部通过自动创建同名表（但前面带有插入符 ^ 符号）来实现这些索引。

与自行更新索引值相比，这种方法更方便，并确保索引更新与这些索引链接的数据在事务上保持一致，但这种方法确实有局限性。您仅限于以下三种操作：

- 检查列是否存在
- 检查精确值匹配
- 检查前缀（以...开头）匹配

您无法执行特定于数据的范围查询，例如查找包含数量大于五的商品的所有订单。如果您需要对数据进行大量分析，这种限制可能是一个重大限制。不过，有些索引总比没有索引好！

## 确保数据一致性

对于关键任务应用程序，至关重要的是要确保一旦写入，数据就能保持持久。如果您将 Bigtable 用作关键任务和高价值业务信息的主存储，那么您需要一个符合 ACID 的数据库。

确保数据持久、写入按正确顺序应用，以及信息按与源数据库集群中更新相同的顺序复制，只是此类系统中所需的几个功能。此外，此类系统需要确保您的数据库支持强一致性或符合 ACID 标准。因此，请务必询问供应商其数据库如何确保数据安全。具体来说，询问是否完全符合 ACID 标准。

![](img/2afea990c282e97644b1fafcb6223852_202_0.png)

一些供应商使用“强一致性”这一术语，因为其产品无法提供 ACID 合规性。然而，两者之间存在很大差异。Hypertable 是用于原子操作的符合 ACID 标准的数据库。它唯一缺少的是将多个原子操作分组到单个事务中的能力。在这种情况下，如果您需要修改多行（例如，一行在数据表中，另一行在索引表中），那么您的更新将不符合 ACID 标准——每个更新都在其自己的窗口中发生。

## 评估 Hypertable

开箱即用，Hypertable 提供的值索引比其他 Bigtable 克隆版更丰富。Hypertable 还支持 HDFS 以及其他文件系统，包括本地连接的存储。当您想要 Bigtable NoSQL 数据库但又不想管理大型 Hadoop 集群时，本地磁盘存储很有吸引力。

根据我的经验，许多 NoSQL 实现实际上由三到五台服务器组成。在这样的环境中，大型 HDFS 阵列是大材小用。并非所有人都使用 NoSQL 来管理海量字节的信息。通常，他们希望获得与使用商品硬件（而非 Oracle 和 Microsoft SQL Server 等传统关系型数据库管理系统）相关的架构灵活性、部署速度和成本节约。

Hypertable 允许定义访问组。访问组告诉数据库将同一行中的列族分组到同一服务器上。考虑一个需要从两个或三个列族获取信息的摘要页面。在这些家族上配置访问组，可以使它们能够从数据库中快速检索。

Hypertable 中的列族是可选的，因此您可以忽略族名称，就像在 Cassandra 中一样。或者，当需要时，您可以像在 HBase 中一样使用它们。更棒的是，您可以在同一表定义中混合使用这些方法！

我非常喜欢 Hypertable 采用的方法。它提供了一套应用程序开发人员在数据库中想要的实用功能，而不固守“值只是二进制对象”的教条。

我最喜欢的功能之一是自适应内存分配：

- 当 Hypertable 检测到重写入负载时，会使用更多 RAM 作为内存区域。这会加快写入速度，因为许多写入是写入 RAM 而不是磁盘。

- 当检测到大量读取时，Hypertable 会自动切换到使用 RAM，以便更多 RAM 用作读取缓存，从而再次最大限度地减少读取的磁盘访问。




不过，Hypertable 的使用并不像 HBase、Accumulo 或 Cassandra 那么广泛。如果你想要 Hypertable 的功能，请确保能找到本地专家支持以及有使用类似 Hypertable 的 Bigtable 克隆版经验的开发人员。

我对 Hypertable 有几点担忧：

- Hypertable 中的区域服务器具有高可用性，当某个服务器宕机时，Hypertable 主服务器会将区域重新分配到另一台服务器。但是，主服务本身并不具备高可用性；它只有一个备用服务器。

这类似于一种灾难恢复方法，这意味着主服务器可能会宕机，随后紧跟着一个区域服务器也宕机且几秒钟内未被替换。这个时间窗口很短，但你需要意识到这一点，并且在应用上线之前，你需要测试故障转移。如果主服务器和区域服务器都在数据中心的同一个机架上，并且该机架的网络出现故障，数据可能会变得不可访问。

- Hypertable 采用更严格的 GPL 版本 3 许可证发布。尽管是开源许可证，但 GPL 阻止将 Hypertable 嵌入商业产品中。如果你想要创建嵌入 Hypertable 并出售的“黑盒”软件，必须从 Hypertable, Inc. 获得商业许可证。

GPL 可能具有限制性。如果你是一家拥有 Hypertable 专家的软件开发公司，那么你可能不想或不需要为商业支持付费。

GPL 许可证问题可能只会影响少数用例，主要是 OEM 合作伙伴。这种许可并不会阻止组织构建和销售使用 Hypertable 进行存储的服务的访问权限。

## 全球分布数据

如果和我一样，你拥有分布在全球的大量数据，那么你会欣赏数据库能为你执行这种数据分布的功能，而不是不得不在应用程序中自己编写代码。为多个数据库集群编写这段代码会产生大量手动工作。

就我而言，我使用复制来管理我庞大的食谱集合，但复制的需求也可能出现在各种其他情况下：

- 在多个国家同时进行金融交易——例如伦敦、纽约和新加坡
- 国际商店订单在更本地的仓库下达
- 拥有本地服务器但联系人在全球共享的分布式社交网络或电子邮件服务

## 替换键值存储

Bigtable 克隆版可以被视为键值存储的一个特定子类。你也可以很高兴地在 Bigtable 克隆版上运行键值工作负载。如果你已经有 Bigtable，那么你很可能会考虑这样做。

如果你需要极快的写入速度——每秒 100,000 次或更多——那么键值存储的性能更快。不过，在大多数情况下，你可能负载较轻，如果这种情况且你只偶尔需要 Bigtable 功能，那么 Cassandra 可能适合你。Cassandra 引以为豪的是同时具备 Bigtable 和键值存储的功能，并从 Amazon 的 Dynamo 和 Google 的 Bigtable 论文中汲取灵感。图 12-4 显示了两种模型之间的差异。

在键值存储中，你需要仔细设计键，以确保集群中的数据均匀分布且查找速度快。Bigtable 通过其列族和列名的概念内置了这些键层次结构。

假设你正在使用键值存储来保存从网站抓取的数据以供以后进行搜索索引。你可能希望按网站域名、页面 URL 和存储数据的时间戳来存储和检索数据。

在键值存储中，你可以这样设计键：

```
`Key: AB28C4P2-com.wiley-www/index.html`
```

| 将 Bigtable 用作键值存储的传统键值存储。 |
| --- |
| 键 | 时间戳 | 值 |
| 行键 | 列族 | 列名 | 时间戳 | 值 |

这使用 GUID 或类似的随机字符串作为键的第一部分，以确保在数据摄入期间，数据分布在整个集群中。此键还使用时间戳限定符来表示页面被索引的时间。

而在 Bigtable 中，你也可以使用列族和名称字段：

```
Key: AB28C4F2 Column Family: com.wiley.www Name: /index.html
```

此键在查询时让你更具灵活性，因为你可以轻松检索某个域的所有网页或域中的特定页面，并且可以快速完成，因为查询仅基于键的精确值。这种方法消除了你需要遍历所有键以进行词典序（部分字符串）匹配的需要。

Cassandra 不支持列族名称。相反，你可以合并前述的列族和页面名称，或使用两个列（带空值的域）。不过，Cassandra 确实允许你跨值指定键的索引。因此，在前述示例中，你可以在键、域和页面名称上设置索引。

我可以确保整个域内容查找速度很快，因为第一个键是 Cassandra 中的分区键，它将同一域中所有页面的所有数据保持在一起。

## 快速插入数据

Cassandra 管理自己的存储，而不是像 HBase 那样将其卸载到 HDFS。因此，Cassandra 提供了一些优势，首先是它可以管理和限制 _合并_ 操作。合并，也称为 _合并_，会不定期发生，当 Cassandra 将数据追加到其数据库文件并将数据标记为删除时。这些已删除的数据会随时间累积，需要进行合并。其好处是更高的摄入速率。另一个优势是 Cassandra 不需要通过网络来访问数据存储。

使用 Cassandra 时，你还可以利用本地 SSD 的优势，例如将日志写入 SSD，将数据写入 RAM，然后稍后刷新到旋转磁盘。这也有助于提高摄入速度。

你还可以为同一数据库同时运行带有旋转磁盘 HDD 和 SSD 磁盘的 Cassandra。也许某些数据读取频率较高，而其他数据较低。这种访问方式不同的数据甚至可能是同一记录上的列。将这些经常读取的单独列存储在 SSD 上，其余部分存储在旋转磁盘上，可以提高速度，而无需将每个磁盘都更换为昂贵的 SSD。

## 全球复制数据

Cassandra 的独特之处在于允许跨地理边界定义集群，并提供对网络分区的容忍，以确保在需要时数据在全球范围内可用。

Cassandra 环是跨服务器机架和数据中心的服务器列表。你可以配置 Cassandra，使一个副本位于同一机架上，另一个位于不同机架上（以防该机架的网络宕机），甚至可能还有另外两个副本位于其他数据中心。

这实现了最大复制，并确保数据始终可访问。但是，请注意，所有这些复制副本——无论是在同一数据中心还是另一个数据中心——都是同步复制的。这意味着副本可能会对数据项的当前值产生分歧。

通过配置访问 Cassandra 的客户端驱动程序来保证一致性。使用 ONE 设置，表示你不关心一致性；你对任何副本都满意。

使用 LOCAL_QUORUM 设置，表示你希望例如本地集群中三台服务器中的两台同意并返回该值。指定 ALL 要求集群中包含该值副本的所有服务器都达成一致。

还有许多其他设置需要考虑。一致性设置及其含义的完整列表可以在 Apache Cassandra 网站上找到：http://cassandra.apache.org

## 评估 Cassandra

Cassandra 允许在主服务器不可用时进行分区和写入数据。因此，它不是 ACID 兼容的数据库，在某些情况下，数据可能不一致，或者副本会对正确值产生分歧。

在基于 Cassandra 构建应用程序时，你需要意识到这个问题。有一个读取修复功能可用于帮助解决这个问题，但使用它时，性能可能会下降约 10%。然而，这对你的目的来说可能是一个很好的权衡。

全球主-主复制是一个很棒的功能，但鉴于它可以异步使用，它不提供真正的“始终一致


你可能在关系型数据库领域熟悉的主主复制。确保客户端使用完全一致性会导致使用时间变慢。

Cassandra也不支持列族。这使得它的数据模型介于键值存储和Bigtable之间。这在你的应用中可能是个问题，也可能不是。

Cassandra的CQL查询语言对大多数熟悉关系型数据库和SQL世界的人来说都很熟悉，这有助于降低现有数据库开发者的入门门槛。

Cassandra确实能很好地管理本地存储。建议至少对部分托管数据使用SSD。与将文件系统管理委托给像HDFS这样的单独层相比，使用本地SSD存储始终能提供更快的存储和检索。

此外，由于架构中没有任何单点故障，Cassandra易于安装和维护，并且能够非常快速。

在第13章中，我讨论了Apache Cassandra以及为Cassandra提供支持的商业公司DataStax。

## 第13章

## Cassandra和DataStax

### 本章内容

- 创建高速键访问数据
- 支持Cassandra开发

Cassandra是领先的NoSQL Bigtable克隆版。其受欢迎程度基于其速度和类似SQL的查询语言（面向关系型数据库用户），以及它借鉴了Dynamo和Bigtable论文中的最佳技术进步。

DataStax是为Cassandra开源Bigtable克隆版提供支持和企业扩展的主要商业公司。DataStax是世界上最大的NoSQL公司之一，在2014年9月获得了超过1.06亿美元的投资者资金，以及2013年中期的8400万美元。

在本章中，我讨论了Cassandra Bigtable NoSQL数据库以及可以从其商业支持方DataStax获得的支持。

## 设计现代Bigtable

Cassandra设计团队从Amazon关于键值存储设计的Dynamo论文和Google关于宽列存储（也称为可扩展记录存储）设计的Bigtable论文中汲取了最佳部分。

因此，Cassandra提供高速键访问数据，同时提供灵活的列和无模式、无连接的宽列存储。在关系型数据库管理系统中使用过结构化查询语言（SQL）的开发者应该会发现Cassandra查询语言（CQL）很熟悉。

## 集群

单个环（一个Cassandra集群）的Cassandra服务器能够分布在服务器、服务器机架和地理上分散的数据中心之间，这是Cassandra的独特特征。Cassandra会自动在这些各类边界之间管理最终一致的、异步的数据副本。不同的数据中心甚至可以对每个数据集拥有不同数量的副本，这对于每个站点的不同规模很有用。

将持有相同数据的每个服务器视为单个分散集群，而不是独立但相连的集群组，这种处理方式需要一点时间来适应。这本书中的数据库是独一无二的。

将集群扩展以增加三分之一的容量可能需要一些考虑，因为你需要考虑它在环中的位置，以及增加容量可能如何影响自动管理的副本。

你通过使用Gossiping Property File Snitch来配置物理Cassandra架构，不幸的是，这与Harry Potter的魁地奇无关。这是一个定义哪些服务器位于哪些机架和数据中心的配置文件。推荐这种配置机制，因为它允许Cassandra充分利用可用的物理基础设施。

## 调整一致性

Cassandra中的数据一致性是可调整的；也就是说，它不需要始终在所有副本上最终一致。不过，使用的设置取决于客户端API，而不是服务器。

通过使用ALL设置写入数据，你可以确保所有副本都将拥有正在保存的数据的相同值。例如，对于关键任务财务系统，这就是应该采取的方法。

![](img/2afea990c282e97644b1fafcb6223852_211_0.png)

如果你对写一致性使用ALL设置，请注意，全球集群中任何位置的网络分区都会导致整个系统无法进行写入！

还有其他设置可用——实际上，写入有11种。这些设置范围从ALL到ANY。ANY意味着数据将尝试写入任何副本。如果该键没有副本在线，Cassandra将使用hinted-handoff，也就是说，它将把写入保存在当前不可用的副本节点相邻的节点上。这以最低的一致性保证提供了最高的服务可用性。

如果你需要一个单一的Bigtable实现来为不同的应用程序提供一系列一致性和可用性保证，这种灵活性非常好。你可以对所有这些应用程序使用相同的技术，而不必只为少数用例求助于不同的数据库。

同样，客户端API中提供了十种不同的读一致性设置。这些设置与写入级别相对应，缺少的设置是ANY，因为对于读操作，ONE与ANY的含义相同。

## 分析数据

Cassandra为基于近实时数据的高速分析提供了绝佳基础。DataStax正是以此作为Cassandra的扩展，打造了一个完整的集成分析平台。

DataStax的分析扩展在多种情况下实现快速分析，包括欺诈检测、社交媒体和通信服务监控以及广告活动分析，所有这些都在数据旁实时运行。

通过将Hadoop Map/Reduce与Cassandra集成，也支持批量分析。Cassandra使用其自己的本地文件系统。DataStax提供了HDFS的CFS替代方案，以绕过Hadoop生态系统中历史悠久的单点故障问题。该文件系统与Hadoop兼容，并可被其他Hadoop应用程序直接访问。

CFS是HadoopFileSystem类的Java子类，提供相同的低级接口，使其在Hadoop应用程序中可与HDFS互换。

## 搜索数据

使用Cassandra，你可以为值创建索引，这些索引在Cassandra中实现为内部表。这样，你就不必维护自己手动创建的索引表。

默认Cassandra索引在以下几种情况下无法帮助你：

- 类型化范围查询或部分匹配：索引仅用于精确匹配。
- 唯一值：每个唯一值不使用超过一次——会导致对索引进行非常大的读取扫描，影响查询性能
- 频繁更新的列：Cassandra对每条记录的带时间戳版本有100,000个的限制，因此超过此数量的更新会导致索引失效。
- 对整个分区的查询：这需要与持有记录数据的每个服务器通信。最好使用另一个字段（例如，记录所有者ID）来限制查询的数据。

对于更复杂的情况，DataStax提供了基于Apache Solr的增强搜索功能。不过，与其他NoSQL厂商的Solr实现不同，DataStax已经解决了几个通用问题：

- 搜索索引会实时更新，而不是像大多数Solr集成那样异步更新。
- 数据受到保护。Lucene索引（Solr的底层索引层）可能会损坏。DataStax在Solr下使用Cassandra来存储信息，确保不会发生这种情况。
- 内置可用性和扩展性。添加新的Cassandra节点，你就拥有了新的Solr节点。不需要具有不同存储要求的单独搜索引擎集群。

Solr提供命中高亮、分面搜索、范围查询和地理空间搜索支持。第VI部分介绍了这些功能。

![](img/2afea990c282e97644b1fafcb6223852_213_0.png)

## 安全Cassandra

DataStax Enterprise为Cassandra提供一系列安全功能。所有数据通信都通过SSL加密，无论是内部gossip数据还是服务器之间的国际复制。

还支持客户端到节点加密，以及Kerberos身份验证通信和内部存储的身份验证信息。

特别值得称赞的是内置的静态数据加密支持。不过，此功能有其局限性。例如，提交日志未加密；为此需要操作系统级加密。

更严重的是，用于SSTable结构中数据加密的证书存储在同一文件系统中，而不是安全设备。实际上，这意味着无论如何都需要保护对底层文件系统的访问。在极端场景下，操作系统级或磁盘级管理可能是静态加密的更好选择。





### 寻找 Cassandra 支持

DataStax 是提供 Cassandra 和大数据支持、服务及扩展的商业实体。这是一家在全球范围内运营的公司，拥有 350 名员工（较一年前增长 100%），分布于 50 个国家。

DataStax 的主要产品是 DataStax Enterprise (DSE)。DSE 将 Hadoop 发行版与 Cassandra 及其他工具相结合，以提供分析、搜索、监控和备份功能。

### 管理和监控 Cassandra

DataStax OpsCenter 是 Cassandra 的监控工具。它既有商业版，也有功能受限的免费版。这提供了一个可视化仪表板，用于查看不仅 Cassandra 本身，还有分析和搜索扩展的健康状态与运行情况。

如果你正在向集群添加新节点，DataStax OpsCenter 让你能够设置集群再平衡的自动化处理。这一功能大大减轻了数据库管理员的负担。

此外，还可以根据集群中的各种活动发送可配置的警报和通知。OpsCenter 允许基于特定条件触发警报，例如，当某个节点的 CPU 使用率或数据存储大小超过定义的性能目标时。这种警报有助于主动避免可能降低整体服务质量的集群问题。

OpsCenter 还支持通过历史分析进行容量规划。历史统计数据有助于预测何时需要添加新节点。此分析同样支持可视化配置，并在集群激活后提供处理状态的实时更新。

OpsCenter 还拥有自己的 API，允许将监控信息集成到其他工具中。一个很好的示例是私有（内部）云管理环境。

### 主-主集群

本书中大多数 NoSQL 数据库要么是完全商业的，要么仅在付费的企业版中提供企业功能。Cassandra 不同。使用 Cassandra 时，基础版本可以跨数据中心进行主-主集群。

实际上，这与其说是主-主集群，不如说是全局数据复制，它能够异步地将数据复制到遍布全球的数据中心。

单集群全球分布的另一面是，当网络中断时，可能会出现“脑裂综合征”（也称为 _网络分区_）。这种情况在网络恢复后需要修复副本服务器的数据。Cassandra 支持读取修复机制来缓解此问题，但如果脑裂综合征持续时间过长，数据可能会变得不一致。

# 第四部分

## 文档数据库

### 本部分内容 . . .

- 创建树形结构。
- 分发信息。
- 与世界共享信息。
- 考察文档数据库产品。
- 访问 www.dummies.com/extras/nosql 获取精彩的 Dummies 在线内容。

## 第 14 章

## 文档数据库的常见功能

### 本章内容

- 扩展树形结构
- 模拟键值存储
- 创建部分更新

在谈论文档数据库时，文档一词是指可以包含子结构的分层数据结构。这是一个比例如 Microsoft Word 文档或网页更通用的术语，尽管它们当然是可以在面向文档的 NoSQL 数据库中管理的两种文档类型。

文档可以仅由二进制数据或纯文本组成。当使用像 JavaScript Object Notation (JSON) 或 Extensible Markup Language (XML) 这样的自描述数据格式时，它们可以是半结构化的。它们甚至可以是结构良好的文档，并且始终符合特定的数据模型，例如 XML Schema Definition (XSD)。

文档 NoSQL 数据库灵活且与架构无关，这意味着你可以加载任何类型的文档，而无需数据库预先了解文档的结构。

文档数据库有许多用途并共享常见功能，我将在本章中解释。阅读本章时，你可能会惊讶地发现，文档 NoSQL 数据库将满足你的需求，胜过本书中提到的其他类型的 NoSQL 数据库。

### 使用基于树的数据模型

在第 9 章中，我解释了 Bigtable 数据库至少需要一些关于数据架构的信息——至少是表名和列族，尽管列可以是可变的。

在文档 NoSQL 数据库中，你可以加载任何类型的数据，而无需数据库预先了解数据的结构或值的含义。这种灵活性使这些数据库既适合在“敏捷”开发过程中对解决方案进行原型设计，也适合在系统上线后允许对存储的数据进行更改。对于每一点小变化，无需在数据库中进行复杂的架构重新设计。传统关系型数据库管理系统 (RDBMS) 并非如此。

Bigtable 克隆允许你管理一组数据集；也就是说，当给 Bigtable 克隆一个行键时，它会返回一组列族。当 Bigtable 接收到一个行键和一个列族限定符时，它会返回一组列，每个列都有一个单元格值（有些在不同时间戳有多个单元格值）。

Bigtable 克隆实际上为你提供了三层集合：行、家族和列，这些可以在树模型中表示。图 14-1 显示了第 7 章和第 8 章中提到的在线订购应用程序针对 Bigtable 克隆结构化的示例。

| 行键 | 列族: 客户 | 列族: 项目 | 列族: 交付 |
|---|---|---|---|
| 127698 | 名: Adam<br>姓: Fowler<br>会员 ID: 831642<br>状态: Premier | 项目-4: 2<br>项目-9: 1<br>项目-43: 6 | 备注<br>留给邻居<br>预计到达时间<br>2014-12-23<br>09:00 |
| 895482 | 名: Joe<br>姓: Blogs | 项目-72: 2<br>项目-32: 1 | 预计到达时间<br>2015-01-03<br>14:00 |

图 14-1: Bigtable 克隆中订单表的示例结构。

如果你想再下一层呢？或者再下一层呢？这时文档数据库就派上用场了，它提供了你需要的灵活性。清单 14-1 是一个带有增强信息和充足灵活性的订单文档示例。

### 清单 14-1: 订单 XML 文档

```
<order id="1234">
<customer id="52">Adam Fowler</customer>
<items>
<item qty="2" id="456" unit-price="2.00" price="4.00">Hammer</item>
<item qty="1" id="1111" unit-price="0.79" price="0.79">Hammer Time</item>
</items>
<delivery_address lon="-43.24" lat="-54.12">
<street>Some Place</street>
<town>My City</town>
</delivery_address>
</order>
```

当然，你可以自由使用层级较少、更扁平的结构。清单 14-2 显示了作为树结构的日志文件管理。

### 清单 14-2: JSON 树结构中的模拟日志文件

```
{
"source": {
"host": "192.168.1.3", "process": "tomcat", "format": "tomcat-error-log"
},
"entry": {
"timestamp": "2014-09-04T10:00:432", "level": "error",
"summary": "Null Pointer Exception at com.package.MyClass:110:2",
"trace": [
"com.package.MyClass:110:2",
"com.package.OtherClass:45:1",
"com.sun.util.HashtableImpl"
]
}
}
```

在这种情况下，堆栈跟踪错误报告可以是树结构。例如，你可以将每个正在执行的进程的信息转储到文件中，而不仅仅是报告错误的代码部分。这种方法对于并行调试特别有用。

在 Bigtable 克隆中，你的应用程序必须管理将前述分层文档结构与树结构之间进行转换，而文档数据库可以原生管理它。

如果不将数据“粉碎”到一组表中存储文档数据，如果你想查询错误报告的数量以查看哪些应用程序在特定代码模块中造成了最多错误，这可能很有用。在 Bigtable 中这样做需要一个批处理分析作业——但在启用元素索引的文档数据库中，只需一个简单的聚合查询。

### 处理文章文档

树结构差异很大。像 XHTML（网页使用的格式）这样的半结构化格式，顾名思义，具有一定的结构，但你可以以多种方式对单独的段落、标题和部分进行建模。

在文档数据库中，一种常见的做法是索引属性或元素，无论它在文档中的哪个位置出现。例如，你可以索引所有 h1（主标题）和 h2（子标题）元素，无论它们出现在哪里。MarkLogic Server 和 Microsoft DocumentDB 都允许这种索引方式。

文档数据库在对这些可变结构提供一致查询方面表现出色。查询文档结构有许多现实示例：

- 日志文件中的堆栈跟踪可能在树结构的不同深度处包含类名字段。
- 患者的医疗记录可能在文本备注字段的任何位置提及药物或病症。

### 管理金融服务中的交易

商业行业中最常见的文档格式之一是金融产品标记语言 (FpML)。FpML 文档是一种特定的 XML 架构结构。它们用于交易长期运行的金融衍生品。





## 发现文档结构

FpML需要面向XML的文档数据库而非面向JSON的数据库，或者需要存储在关系型数据库中，原因有几点：

- JSON不适合存储FpML文档，因为它不支持命名空间，而FpML文档始终包含使用标准FpML命名空间的元素以及银行自身内部信息在另一个元素命名空间中——两者都在同一文档中。

- XML架构定义（XSD）可以具有父子继承。例如，“place”可以是“town”或“bridge”的父类，文档中提到的元素是“town”或“bridge”，而不是“place”。JSON结构中没有这些信息，因此无法在JSON模型中推断继承。

不过，JSON文档是Web应用程序的通用语言。拥有一个原生支持JSON文档的文档NoSQL数据库，或许还支持XML或纯文本等其他格式，是很有用的。考虑到有许多企业系统将XML作为原生格式，不要忽视XML。

文档数据库倾向于以压缩的磁盘格式存储文档。为此，数据库需要了解其接收的文档格式。例如，当你提交JSON或XML文档时，数据库会使用该结构来更好地管理磁盘上的数据。

以下是表示在线订单的JSON文档示例：

```
{
 "id": 1234, customer: 52, customer_name: "Adam Foobar", items: [
 {qty: 2, item: {id: 456, title: "Hammer", unit_price: 2.00, price: 4.00},
 {qty: 1, item: {id: 111, title: "Hammer Time", unit_price: 0.79, price: 0.79}
 ], Delivery_address: {street: "some place", town: "My City", ... }
}
```

MongoDB以其自身的BSON二进制表示形式存储文档，这很有用，因为JSON（如上述JSON示例所示）在属性名称中包含大量文本。你可以通过压缩或将这些属性名称作为简单的数字标识符来管理，而不是作为长字符串，从而节省空间。

MarkLogic Server对XML文档采用类似的方法——即，它存储压缩表示形式。所有元素和属性都被视为术语。每个术语都分配了一个唯一ID。这使MarkLogic能够使用其自身的二叉树结构，与将XML文档作为长字符串存储相比，在存储XML文档时节省空间。

列表14-3显示了同一在线订单文档的XML表示形式。

### 列表14-3 XML文档

```
<order id="1234">
<customer id="52">Adam Fowler</customer>
<items>
<item qty="2" id="456" unit-price="2.00" price="4.00">Hammer</item>
<item qty="1" id="111" unit-price="0.79" price="0.79">Hammer Time</item>
</items>
<delivery_address>
<street>Some Place</street>
<town>My City</town>
...
</delivery_address>
</order>
```

节省空间对XML比对JSON更重要，因为XML有结束标签和开始标签，如上述XML文档中的delivery_address所示。

MarkLogic Server不仅仅是压缩磁盘上的数据，而是将这些术语ID用于其搜索索引中，这些索引在文档写入MarkLogic Server时自动构建。MarkLogic Server的通用索引索引所有结构：元素和属性、父子元素关系以及精确的元素值。

通用索引会索引其找到的所有内容。这加快了查询文档的速度，其中某个元素具有特定值，而无需事先添加特定索引或指示数据库文档结构。通用索引还索引文本（单词、短语和词干）。有关MarkLogic通用索引的更多信息，请参阅第VII部分。

Microsoft的DocumentDB是一个JSON文档NoSQL数据库，也包含通用索引，但仅适用于JSON文档。

## 支持非结构化文档

完全非结构化的信息实际上很少见。更典型的做法是使用JSON或XML等容器格式，并在特定属性和元素中存储大量纯文本。

不过，在接收大量文本或二进制数据（想想普通的“我的文档”文件夹）的情况下，会出现这种情况。以下是管理从这种分层存储设备收集的文档组的几种方法。

- 文件集合可能包含以下组合：
  - 结构化文件（例如CSV费用信息）
  - 半结构化文件（例如XML和保存的HTML网页）
  - 非结构化文件（例如JPEG图像、电影、MP3、Word文档、PDF和纯文本文件）

- 实际上，非结构化格式实际上是半结构化的；只是你通常不会指示数据库去理解它们。然而，你可能会错过一些可能想要提取和搜索的有用信息。例如，JPEG图像可能包含关于以下内容的元数据：
  - 拍摄图像的相机
  - 拍摄图像时的普遍条件
  - 拍摄图像的GPS坐标和海拔

- 有些数据库内置支持从二进制文件中提取此元数据和纯文本。这对于索引纯文本以进行搜索或提供对文件元数据的更结构化管理非常有用。

- 例如，MarkLogic Server通过使用二进制数据提取库，支持超过200种二进制格式。这些库提供XHTML输出，使用meta标签表示元数据，使用body标签表示文本内容。你可以将其他解决方案与其他文档数据库集成，以允许在摄入时自动提取信息。

- 许多文档数据库支持将URI路径作为主键或唯一文档ID的概念。将此路径视为具有固有层次结构的文件系统路径。有些文档数据库允许你列出存储在特定部分URI下的文档。这样，你可以在文档数据库中表示文件系统。有些NoSQL数据库将唯一ID视为文档之外的内容（MarkLogic），而其他数据库（MongoDB和Microsoft DocumentDB）则在文档内部使用特殊的id属性。

## 文档数据库作为键值存储

文档数据库是出色的键值存储。你可以使用文档URI路径来表示类似于键值存储中的复合键。你可以使用文档属性/元素或元数据字段来控制数据库如何分区数据。

文档数据库还提供更深层次的数据管理功能。这需要付出处理时间的代价，这就是为什么在某些JSON文档存储用例中使用键值存储——在这些用例中，快速存储和检索比高级管理功能更重要。

### 将值建模为文档

值可以是作为文档存储的二进制信息。不过，在许多键值存储的用例中，值是JSON或XML结构。如果你想对JSON或XML文档中的值进行高级处理或索引，那么文档数据库可能是更好的选择。

文档数据库提供内存读取缓存，有些（MongoDB）甚至提供只读副本，以允许对同一数据进行更大的并行读取。如果你有经常读取的数据，那么文档数据库可能提供与键值存储的访问速度相当的快速文档访问。

![](img/2afea990c282e97644b1fafcb6223852_225_0.png)

如果所有数据都无法放入键值存储（如Redis）的内存中，那么自动缓存数据库的部分内容特别有用。

### 使用值信息

一旦元素/属性（XML）或属性（JSON）——我从现在起称它们为元素，以区别于文档的元数据——被索引后，你就可以对它们执行数据查询和聚合过程。

像MarkLogic Server和Microsoft DocumentDB这样的文档数据库为其类型化索引提供范围查询。这意味着，你不再局限于“元素等于X”，而可以说“元素小于X”或“介于X和Y之间（包含X和Y）”。





MarkLogic Server 和 Microsoft DocumentDB 均提供用户定义函数（UDFs）。这些是服务器端函数，可获取与查询匹配的文档集合，并对其执行聚合计算。

这些聚合可以是平均值、标准差，或是你设计的任何其他标量输出。这些操作也非常快，通常是在索引上运行，而不是打开每个文档。这种操作与其他文档数据库和键值存储的 Hadoop 或内部 map/reduce 机制形成对比，后者必须将数据从磁盘加载到内存中才能执行这些计算。

你还可以使用这些范围索引对结果集执行快速排序和过滤操作。它们非常有用，并支持更高级的功能。例如，MarkLogic Server 使用范围索引作为 2D 地理空间搜索的基础。

## 修补文档

在某些应用程序中，与其更新并替换整个文档，你可能只想修改其中的一部分或某个单一值。对文档整个内容执行读取-修改-更新（RMU）操作在处理时间上成本很高，而且在许多 NoSQL 数据库中并非 ACID —— 这意味着在你的应用程序读取和更新步骤之间，另一个操作可能会更新该文档！

### 支持部分更新

部分更新是指在文档中仅更新两个值中的一个，而不是替换整个文档。也许有一个字段记录了文档被读取的次数，或者仓库中当前的产品数量。

部分更新的示例可能简单到只替换一个元素，这与关系型数据库管理系统（RDBMS）的工作方式类似。请考虑以下查询：

```
UPDATE Pages SET view_count = view_count + 1 WHERE id = "Page2"
```

如果记录被建模为文档，那么 MarkLogic Server 中类似的补丁操作可能如下所示：

```
<rapi:patch xmlns:rapi="http://marklogic.com/rest-api">
<rapi:replace select="/view_count" apply="ml:add" />
</rapi:patch>
```

或者 JSON 中的等效形式可能如下所示：

```
{
"patch": [
{
"replace": {
"$select": "$.view_count",
"apply": "ml.add",
"content": 1
}
}
] }
```

文档型 NoSQL 数据库可以在其 REST API 层而非数据库内部实现此功能。这种实现会在事务中执行内部读取-修改-更新操作，这可能会导致类似于插入完整文档的磁盘 I/O 惩罚。你需要确保每次更新的多个请求不会影响应用程序的性能，方法是在与未来生产环境高峰期相同的并发请求级别下进行应用程序负载测试。

补丁操作还可以包括在树结构中的父元素内追加元素。考虑一个购物车文档，网站上的用户将商品添加到购物车中。这可以是使用文档补丁在 `orderItems` 元素末尾执行的追加操作。

## 流式更改

追加操作使你能够高效地处理各种流式场景。该操作会识别文档中需要添加新数据的位置，并插入数据。这避免了替代的读取-修改-更新方法造成的性能影响。

对于需要应用程序或人类专家进行近乎实时分析的实时信息流应用程序，支持追加操作是一项可能改变游戏规则的功能。

考虑一个正在实时分析的视频录像。想象你正在接收来自遥控六旋翼飞行器的视频流。除了视频，你还在接收一个包含高度、位置、视角（多轴）和相机缩放级别的元数据流。你可以按时间对该元数据流进行索引，并将其追加到视频元数据文档的 metastring 元素中。对于非常长的视频，加载整个文档并将其暂时存储在系统内存中以进行更新可能会占用过多 RAM —— 你必须加载、修改，然后更新整个文档的内容。

与其进行非常耗费 RAM 的读取-修改-更新循环，不如使用追加操作将更改流式传输到文档中。此外，在文档实时流式传输期间，它对系统中的查询是可见的，而不必等到整个流活动完成后才可用于查询。

## 实时提供替代结构

NoSQL 数据库不像关系型数据库那样使用连接其他文档的操作，尽管某些数据库（如 MarkLogic Server、OrientDB）允许在读取文档时构建合并视图。

相反，采用了一种称为反规范化的方法。反规范化在摄入时复制一些信息，以便提供高速读取和查询访问。进行数据复制是为了让数据库在查询时不必处理连接操作。

当新数据到达数据库时，你可能希望快速生成替代或合并视图。这样做需要你使用数据库触发器来发现新文档，并生成所需的一个或多个结构。

关系型数据库管理系统提供了一种称为视图的类似概念。你可以即时构建这些视图，也可以预先构建它们。预先构建的视图称为物化视图。这些视图用额外的磁盘空间换取在查询时节省内存和处理能力的能力。在实际意义上，它们相当于在 NoSQL 文档数据库中添加额外的反规范化文档。

![](img/2afea990c282e97644b1fafcb6223852_228_0.png)

使用反规范化的示例包括

- 新项目到达时，更新显示最新五条新闻项目的摘要文档。
- 新调度文档到达时，更新追赶电视服务上的多个可搜索节目可用性文档。这将来自剧集、类型、品牌和调度文档集的数据合并到多个节目可用性文档中。
- 获取订单文档并将其拆分为多个订单项目文档，以便关系型商业智能工具可以在较低粒度上进行查询。

这些用例需要以下数据库功能：

- 如果它们易于更新，你可以在预提交触发器中生成这些替代结构。

这意味着反规范化结构会在新文档到达时生成。当添加文档的事务结束时，反规范化结构将在完全相同的时间变得可见。

- 如果出现以下任一情况，可以使用后提交触发器：
  - 不需要这些视图的即时一致性。
  - 摄入速度比一致性更重要。

- 后提交触发器允许事务完成，并保证从那时起生成反规范化结构。这以几秒钟的不一致性为代价提高了写入速度。

## 第 15 章

## 企业中的文档数据库

### 本章内容

- 将数据分布到多个服务器上
- 确保数据安全
- 使数据库集群中的记录版本保持一致

如果数据库告诉你数据已保存，那么你很可能会依赖这一保证。对于关键任务用例，这种依赖至关重要。此外，许多行业不仅希望数据更改在更新后立即可访问，还希望用于查找数据的索引也保持最新状态——反映数据库的当前状态。

另一个问题是数据在数据库集群中的分布。通过分布数据，可以提高写入速度。然而，分布数据也意味着你可能会牺牲读取操作和查询的速度。这是因为查询需要由多个服务器处理。了解每种情况的权衡非常重要。

文档型 NoSQL 数据库在提供上述功能方面各不相同。对于希望押注新技术以获得竞争优势的企业来说，它们至关重要。

在本章中，我将讨论面向文档的 NoSQL 数据库中数据一致性和分布的每种方法的优势和风险。

请记住，做事没有对错之分；“正确”的方式仅取决于具体情况。





## 分片

如果所有新数据都到达集群中的最后一台服务器，写操作将会受到影响，并且随着过载服务器努力跟上，读操作也会受到影响。分片正是用来解决这个问题的。

分片是确保数据均匀分布在整个服务器集群上的过程。分片可以在实现集群时设置（MongoDB），也可以固定为若干个稍后可移动的桶或分区（Couchbase、Microsoft DocumentDB），或者通过在服务器之间移动若干文档来自动管理，以保持平衡（MarkLogic Server）。

在本节中，我将描述不同的文档记录分片方法，以及如何应用它们。

### 基于键的分片

在基于键的分片中，文档的键——名称、URL 或 ID——决定了它被放置在哪台服务器上。类似于键值存储和 Bigtable 克隆版，某些文档 NoSQL 数据库会为集群中的每台服务器分配一组键值范围。根据记录的键和分配给每台服务器的范围，客户端连接器可以确定与哪台服务器通信以获取特定文档。MongoDB 和 Couchbase 数据库驱动程序采用这种分片方法。

某些文档 NoSQL 数据库（例如 MongoDB）允许查询其副本，而不仅仅作为主分片的备份。这允许更大的读取并行化。这将文档访问负载在主分片及其副本之间拆分，提高整个集群的查询性能。

另一方面，如果使用异步复制，副本可能会对文档的当前值产生“分歧”。您需要仔细选择客户端驱动程序和服务器复制设置以避免这种情况。

### 自动分片

在自动分片中，数据库随机将新文档分配给一台服务器，这意味着数据库开发人员不需要仔细选择键来确保良好的写入吞吐量。

自动分片适用于活动集群，但在高峰期需要扩容或缩容时，您需要重新平衡分区。例如，数据较少的新服务器响应速度会比数据量大的现有服务器更快。使用自动分片可以在新（空）服务器和现有（拥挤）服务器之间重新平衡文档，提高平均响应时间。

与基于每台服务器键范围相比，自动重新平衡是一项更简单的操作——您只需移动需要的单个文档以保持平衡，而无需在每台服务器上维护固定范围桶来移动它们。这意味着需要移动的文档更少，并且您只需将它们移动到负载较低的服务器上。

然而，没有一种文档分配方法是真正平衡的。有些服务器出于我们凡人无法了解的原因，性能会略差于其他服务器，导致分区随时间变得略有偏差。重新平衡可以解决这个问题。

在某些数据库中，这种重新平衡或固定范围重新分区必须手动启动（Couchbase）。这会对整个集群产生批量性能影响。某些文档数据库（如 MarkLogic Server）会在需要时实时执行此重新平衡。这样可以随着时间的推移平滑重新平衡负载，而不是在短时间内手动强制执行时影响集群性能。

## 防止数据丢失

持久性是指数据保存后保持完整。无论是符合 ACID 的完全一致系统，还是非 ACID 的最终一致系统，都能实现持久性。

持久性通常通过以下方式之一实现：

- 文档到达时立即写入磁盘，然后再返回成功响应。

这会影响写操作的性能。

- 写入内存，但将更改的日志写入磁盘。

日志条目是对更改的简短描述。它在确保持久性的同时提供良好的性能。

如果服务器在事务期间仅写入内存且没有日志，则服务器可能在数据保存到磁盘之前失败。这意味着内存中的数据将永久丢失——它不是持久的。

并非所有数据库都从设计上保证持久性。例如，Couchbase 在写操作期间仅写入 RAM。随后的异步进程会将数据写入磁盘。

您可以在 Couchbase 中使用 `PersistTo` 选项，确保数据在写操作范围内被强制写入磁盘。

在撰写本文时，Couchbase 3.0 正处于 beta 阶段并即将发布。此版本采用不同的持久性方法。它仍将数据写入 RAM，但采用一种新方法——Couchbase 数据库变更协议（DCP）——将这些更改从 RAM 流式传输到其他副本。这可能发生在原始服务器将数据保存到磁盘之前。

据 Couchbase 自身承认，如果发生服务器故障，仍存在数据可能丢失的短时间窗口。当这种情况发生时，无法预测或修复此问题，因为没有日志——数据已不可逆地丢失。

大多数数据库使用日志来权衡写操作性能与持久性。MarkLogic Server 和 MongoDB 均使用日志文件来确保数据持久。Microsoft DocumentDB 则在事务期间应用完整更改，因此不需要日志文件。

## 在本地复制数据

一旦数据被持久保存到单台服务器的磁盘上，如果该服务器发生故障会怎样？数据是安全的，但无法访问。在这种情况下，集群内的数据复制非常有用。

复制可以在以下情况中发生：

- 事务内部（称为两阶段提交）：如果在事务内部，则所有副本都具有更新文档的相同当前视图。

- 事务完成后：在这种情况下，副本将在将来的某个时间点更新。通常，这种不一致性持续秒而不是分钟。这称为最终一致性复制。

无论使用哪种方法，一旦完成，您就可以保证同一集群中的其他位置有另一份数据副本。如果原始服务器宕机，数据仍可通过查询返回。

## 使用多个数据中心

如果您真的运气很差，有人挖断了整个数据中心的网络或电源电缆，该怎么办？这时就需要数据库复制。

在数据库复制中，集群中整个数据库的更改会在发生时流式传输到远程数据中心的一个或多个备份集群。由于涉及网络延迟，此过程通常作为写操作速度与远程数据一致性之间的权衡，以异步方式执行。

![](img/2afea990c282e97644b1fafcb6223852_234_0.png)

由于此复制是异步的，如果第一个站点在数据复制之前变得不可用，第二个站点上可能无法使用某些数据。如果在备份站点接管服务时发生新的写入或更新，当切换回原站点时，这些更改需要与原站点上已保存但未复制的数据合并。有时，此过程可能会产生冲突（对同一数据有两个“当前”视图），您必须在集群间通信恢复后手动修复。

## 选择性复制数据

不过，有时您可能对其他数据中心集群有不同的需求。也许您只希望将部分信息复制到其他活动集群，例如供参考之用。

一个很好的示例是元数据目录，其中每个集群持有的数据描述会复制到其他站点，但数据本身不会。这种目录对于不需要复制到所有站点的非常大的文件非常有用。一个未复制的文件存储保存文件，而您的 NoSQL 文档数据库保存元数据目录。

![](img/2afea990c282e97644b1fafcb6223852_234_1.png)

如果您有一个小集群或一个单独节点（一个 _集群_）并非始终连接，数据库复制不是一个好选择，因为随着时间的推移，更新积压可能会堆积，并且必须在该 _集群_ 连接时一次性全部发送到集群。这种情况可能导致辅助集群难以赶上。示例是一艘船、石油钻井平台或特种部队士兵的笔记本电脑。





也有可能你希望复制所有数据，但必须优先确定先复制哪些数据。也许设备上所做的所有笔记列表会先被复制，而笔记本身随后再被复制。这种情况在某些场景中很常见：

- 移动电话同步：笔记保存在手机上以供离线使用，随后再进行同步。

你可以在手机上运行 Couchbase Mobile 来应对这种情况。

- 简陋场所：这包括石油钻井平台、卫星通信间断的军事基地，或在偏远地区使用笔记本电脑的神秘人士等地点。MarkLogic Server 支持这类安装。

这种复制有时被称为移动同步、灵活复制或基于查询的灵活复制（QBFR）。"基于查询"这一短语表明，搜索查询用于限定要复制的数据，从而允许以推送或拉取方式复制多个按优先级排序的数据集。

## 管理一致性

在某些应用中，数据可见性出现轻微延迟是完全可以接受的。Facebook 帖子不会立即对所有用户可见。你也可以在 Twitter 上看到，有人新关注你，但关注者总数尚未更新。这种延迟通常只有几秒钟，对于社交媒体来说不是问题。然而，在以下情况中并非如此：

- 用于数十亿美元交易的主交易系统

- 急诊室中的紧急医疗信息

- 战斗群总部中的目标跟踪信息

在为应用程序选择数据库时，了解不同方法之间的差异很重要。并非所有 NoSQL 数据库都支持完整的 ACID 保证，这与它们的关系型数据库管理系统对照物不同。

![](img/2afea990c282e97644b1fafcb6223852_235_0.png)

这并非非黑即白：要么一致，要么不一致。相反，存在一系列一致性级别。有些产品仅支持一个级别；其他产品允许你为每个数据库操作从一系列级别中进行选择。在此，我仅介绍两种最极端的一致性模型。有关支持的完整一致性保证列表，请参阅特定数据库产品。

### 使用最终一致性

使用最终一致性时，写入操作在接收它的服务器上成功，但该数据的所有副本不会同时更新。它们会根据系统复制设置在稍后更新。

有些数据库仅提供最终一致性（Couchbase），而其他数据库则允许根据源客户端请求的设置，按操作调整一致性（MongoDB、Microsoft DocumentDB）。

大多数社交网络对新帖子使用这种一致性模型。该模型可实现非常快速的写入操作，因为你不必等待所有副本都更新才能完成写入操作。不一致状态通常只持续几秒钟，直到副本追赶上来。

### 使用 ACID 一致性

ACID 一致性是一致性保证的金标准。有关 ACID 一致性的完整定义，请参阅第 2 章。ACID 合规数据库确保：

- 发生故障时，所有数据均安全。
- 数据库更新始终使数据库保持有效状态（无冲突）。
- 一组操作不会干扰另一组操作。
- 保存完成后，从任何副本读取数据始终会返回新的“当前”结果。

一些 ACID 数据库更进一步，允许在同一事务中执行多个更改。这些更改作为一个整体应用，确保所有受影响文档的一致性。

通过将事务启动服务器上要应用的所有更改发送到每个副本，然后应用这些更改，如果一切正常，事务即完成，从而实现一致性。如果任何操作失败，整个更改事务将在所有副本上回滚。事务回滚确保数据保持一致状态。

MarkLogic Server 在服务器端（以单个操作应用一组更改时）和应用程序中的多个客户端请求之间（逐个应用每个更改，然后让用户选择“应用”）均提供 ACID 事务。Microsoft 的 DocumentDB 仅在服务器端提供 ACID 事务，即在执行 JavaScript 存储过程时。

## 第 16 章

## 文档数据库用例

### 本章内容

- 分发电子文章
- 控制非结构化数据馈送
- 修改数据结构
- 连接数据流

文档无处不在。从购物订单到病历记录，再到像本书这样的书籍。文档蕴含着无限的可能性。

了解哪些用例可以由文档 NoSQL 数据库处理是一项日益严峻的挑战。与本书中其他一些类型的 NoSQL 数据库不同，文档数据库提供商不断添加新功能，使你能够将普通数据存储转化为更具功能性的信息。

本章中我描述的用例不受行业和解决方案限制，这是合理的，因为应用文档数据库的方式有很多种。将每个示例视为建议的“配方”，并将其应用于你特定的数据管理需求中。

## 发布内容

在线图书销售是一个庞大的行业。例如，人们下载整本书，以便在闲暇时离线阅读，或作为工作参考。

不过，其他类型的数字出版物则略有不同。例如，你可以通过订阅期刊本身、购买单期或下载单篇文章来访问科学期刊中的文章。

一些科学出版商提供不同程度的版权选项，允许你购买其出版物中使用的图片的访问权限。假设你想为 30 名学生制作一张幻灯片。在这种情况下，所需的授权要求不会像你编写并计划推广使用现有出版材料的书籍时那么高。

这种对内容的细粒度访问及其相关使用授权，标志着当今数字出版的现状。

## 管理内容生命周期

我曾在企业内容管理（ECM）和业务流程管理（BPM）软件行业工作。一个无法回避的认识是，流程和内容是相辅相成的。当内容经历其生命周期——从创建、修改、传播到销毁时，通常需要发生不同的业务操作。

当你在线填写银行开户表格时，会启动一个开户流程。该流程使用表格文档中的信息，并通过一系列已知操作，将文档和业务流程推进整个生命周期。

开户文档在其生命周期中可能包含以下步骤：

- 1. 验证：检查表格中是否存在任何语义或业务规则错误。例如，“我们不在英国特定地区（如海峡群岛）开展业务。”
- 2. 身份检查：根据其他系统检查用户身份（例如，检查官方身份证和信用报告）。
- 3. 风险评估：如果信用报告不佳或以其他方式不可接受，将由相应银行员工决定手动评估。
- 如果信用检查通过，流程将进入第 4 步。
- 4. 开户流程：这是一个保留期，在此期间，相关系统会创建银行账户。
- 5. 等待客户激活卡片和账户：开户期间会发送通信，然后账户激活暂停，直到客户激活其卡片。
- 6. 开户完成：流程成功。

同样的流程也适用于出版：

- 1. 将书籍概念提交给出版商审批。
- 2. 如果提案获批，作者将生成目录。
- 3. 如果作者是新作者，将接受初始培训。
- 4. 编写书籍，制作多种格式，并发布给数字和印刷供应商。

在这些流程进行期间，将文档生命周期状态用作查询字段非常有用。这意味着状态元数据要么位于文档本身中，要么由流程写入文档的元数据中。例如，MarkLogic Server 允许你在内容文档旁边存储单独的元数据文档，这意味着你不必将此状态信息存储在文档本身中。

当源文档格式并非设计用于保存内部流程信息时，这种方法很有用。许多出版商使用内部 XML 架构来描述其出版物内容，这不允许保存关于书籍和流程状态的信息。因此，文档数据库中需要外部元数据关联功能。

与许多 ECM 厂商不同，很少有文档 NoSQL 数据库厂商支持前面描述的以内容为中心的工作流。没有任何厂商在其产品上原生构建完整的端到端业务流程管理功能。

MarkLogic Server 确实有一个名为内容处理框架（CPF）的功能，可提供以内容为中心的工作流。你需要为此功能提供生命周期中状态的定义（称为 *pipeline*）以及应应用该 pipeline 的文档列表（文档集合或 URI 前缀）。

借助此功能，可以构建复杂的基于工作流的应用程序，而无需安装、集成和维护单独且复杂的业务流程管理系统。

## 向销售渠道分发内容

出版商是最早采用可扩展标记语言（XML）作为通用语言来描述文档的群体之一，这些文档可根据需要重新用于不同格式。





XML 样式表语言转换（XSLT）的可用性和广泛使用，可将 XML 转换为多种其他格式，包括用于网页的 HTML 和可移植文档格式（PDF）文档，这是使用 XML 而非 JSON 等其他格式的关键优势。使用 XML 架构定义（XSD）来描述交换信息的通用格式也很有用。

在发布过程中，您需要能够将源文档或文档集重新用于目标格式。出版商可能在校对阶段执行此操作，以确保输出看起来正确，这通常意味着这些文档与原始文档一起在文档集合（MarkLogic Server）或附件（Microsoft DocumentDB）中生成和存储。

对于其他行业，临时生成不同格式以供偶尔使用的能力，胜过为以防万一被请求而创建和存储它们的需求。这个概念称为读时架构（schema on read），因为您在请求文档时将数据转换为目标格式——即架构。

您可以在 MarkLogic Server 中通过为单个文档使用 XSLT、为合并文档使用 XInclude，或使用自定义 XQuery 存储过程来执行任何喜欢的转换，从而实现读时架构。XInclude 是在查询时合并其他文档的一种方式。它是关系型数据库世界中查询连接的一种类似但受限的方法。

Microsoft 通过结构化查询语言（SQL）语法为 JSON 文档提供了类似的机制，以在查询时投影或描述您想要接收的内容的结构。

这种特殊查询语法与关系型数据库管理系统（RDBMS）的 SQL 语法非常相似。它允许重新利用许多相关文档部分、限制返回的信息，甚至指定固定值和聚合函数的结果（平均值、计数、标准差等）。

尽管 Microsoft 将 DocumentDB 查询中汇集信息描述为连接，但应指出，与关系型数据库中的连接不同，DocumentDB 连接仅在同一 JSON 文档的部分内部可能。它们不允许连接多个文档。

## 管理非结构化数据馈送

管理非结构化数据非常具有挑战性。与设计良好的 JSON 和 XML 文档不同，非结构化数据不会为其描述的对象提供提示。结构也差异很大，因为人类语言不局限于单一的书写方式。

在本节中，我将讨论如何在面向文档的 NoSQL 数据库中管理文档内的大量非结构化文本。

### 实体提取与丰富

这些可变结构中的一些可能采用二进制格式。在这种情况下，您需要从这些格式中提取文本和/或元数据。完成后，您可以将此输出视为可处理的文档，它可以是文本、JSON 或 XML（包括 XHTML）文档。

提取数据后，它很可能是大量无结构的文本。您需要弄清楚提到的“事物”是什么。例如，这些可能是文本中按名称提到的人员、地点和组织。

这种方法对于信件、患者转诊、医疗记录、推文或新闻文章等自由文本形式非常常见。

然后您可能希望用标签（JSON 属性或 XML 元素）包装识别出的文本。例如，"Adam Fowler" 在 XML 中变为 `<person>Adam Fowler</person>`，在 JSON 中变为 `"person": "Adam Fowler"`。

如果您想查询所有提到人员 Adam Fowler 的文档，实体提取特别有用。元素查找始终比全文搜索更快速且更准确。

不过，如何达到这一点呢？这就是自然语言处理（NLP）发挥作用的地方。您可以通过对短语进行全文搜索，然后使用存储过程来标记文本，从而保持简单。例如，使用 MarkLogic Server 警报可以在添加文档后快速异步运行实体提取。

对于更复杂的情况，或者您想要实体之间的关系而不仅仅是提及，您需要更复杂的解决方案。请考虑文本 "Adam Fowler was observed entering Uncommon Ground on Main Street, Medford, WI."。

从这段文本中，您可以得到一个人员姓名、企业名称和地址。您还知道 Adam Fowler 访问了位于 Medford, WI Main Street 的商店 Uncommon Ground。

您可以使用 OpenCalais 等开源工具执行此类实体和语义提取。您可以将这些结果与文档分开存储，或使用它们来标记文档中指示的位置。

还有更复杂的商业产品可供选择。NoSQL 采用组织最常提到的两款是 Smartlogic 的 Semaphore 和 TEMIS 的 Luxid 产品。

这些工具更进一步，提供有关实体的信息。回到 Adam Fowler 示例，假设邮政编码和经纬度包含在地址中。

您可以在文档中存储此增强信息。不再存储

```
<place>Uncommon Ground, Main Street, Medford, WI</place>
```

而是存储

```
<place lon="-34.557" lat="-54.321" zipcode="54451" type="business" subtype="coffee">Uncommon Ground, Main Street, Medford, WI</place>
```

在这种情况下，如果您的文档数据库或与之集成的搜索引擎支持地理空间搜索，您可以使用经纬度数据。您还可以使用经纬度或邮政编码提供完整地址摘要或链接到 Google 地图。

向原始内容添加更多信息而不仅仅是标记它的过程称为实体增强。它对于增强普通文本数据以及允许搜索该数据非常有用。

## 管理变化的数据结构

每个组织都有许多系统，每个系统都有自己的数据。这些单独的信息孤岛通常按组织领域划分。示例包括人力资源、客户销售、可用产品数量和投诉。每个系统都是独立的，都有自己的应用程序来管理数据。

然而，某些应用程序会整合组织内多个系统以及第三方或公共数据的数据，以提供更灵活的应用程序。这为挖掘有用的商业答案提供了丰富的信息阵列。

组织无法控制外部数据馈送格式，并且这些格式可以随时在没有预警的情况下更改。更糟糕的是，当今许多使用的数据结构会根据创建它们的应用程序而非存储它们的系统而变化。

推文就是一个很好的例子。推文不仅仅是一条 140 字符的消息——背后有数百个字段，并且它们会根据创建推文的应用程序而有所不同。

![](img/2afea990c282e97644b1fafcb6223852_244_0.png)

在本节中，我将讨论如何在面向文档的 NoSQL 数据库中处理这种不断变化的大量多样数据。

## 处理多样性

存储和检索可变信息是所有 NoSQL 文档数据库的关键优势。然而，对其结构进行索引和搜索是困难的。

许多文档数据库不原生执行这些操作；相反，它们使用外部搜索引擎（例如 MongoDB 的 Solr 或 Couchbase 的 Elasticsearch）来执行这些操作。这些搜索引擎通常索引文档中的文本或文档中特定配置的元素。

Microsoft 的 DocumentDB 和 MarkLogic Server 都采用了不同的方法。它们拥有一个在文档摄入时检查文档的通用索引。两者都索引结构和值。这使您可以在文档存储后立即执行元素-值查询（精确匹配查询）。

Microsoft 的实现甚至允许您在此通用索引上执行范围查询（小于、大于等），而使用 MarkLogic Server 时，范围索引需要单独配置。

当然，这种额外的索引是有代价的。如果您希望索引与数据保持一致，摄入时需要额外的时间。它还会为索引占用存储空间。其中任何一项都可能增加服务器和存储租赁成本。

Microsoft 的 DocumentDB 和 MarkLogic Server 都允许您为每个数据库（MarkLogic）或集合（Microsoft DocumentDB，类似于管理一组文档的数据库中的“桶”）以细粒度级别配置索引。





## 随时间管理变更

如果更改文档格式，则需要重新处理搜索索引配置。在许多搜索引擎中，这会强制重新生成所有内容的索引！这确实是一个非常昂贵的过程。

MarkLogic Server 通过支持字段索引来避免重新执行完整的重新索引操作。这样，您可以通过单个索引进行查询，该索引配置为查看一个文档中的元素 A 和另一个文档中的元素 B——结构不同，但您使用单个查询来引用该字段。

例如，除了为产品文档中的“id”和订单文档中的“prod_id”设置单独的索引外，您还可以创建一个名为“product_id”的字段索引，它将包含这两个元素的结果。如果您正在搜索网站上的页面以及关于该页面的评论，这样做会很有用，您可以为“page_name”设置一个索引。

手动重新配置索引会延迟新内容类型的处理。在使用数据之前，您必须先执行索引更改。这就是像 Microsoft DocumentDB 和 MarkLogic Server 中的通用索引真正发挥作用的地方。

拥有通用结构索引可以让您搜索和探索已摄入的数据，然后决定对其执行不同的查询。您不需要在加载内容之前手动配置结构，即可立即搜索它。

Microsoft 实现的优势在于自动范围索引查询，因为您可以对数字和日期执行小于和大于的数据操作。

MarkLogic 实现的优势在于除了结构和值之外，还提供对所有内容的全文搜索。这支持词干提取（“cat”和“cats”都词干化为“cat”）以及单词和短语搜索，并为字母上带有有趣点和划线的语言提供可配置的变音符号支持。

MarkLogic Server 还包含对许多世界语言的专门支持，并可在运行时针对特定查询需求进行配置。一个示例是区分或不区分大小写或变音符号的搜索，或者忽略或包含特定字符作为单词边界的搜索。

## 整合数据

答案有时无法在单个文档中找到。也许您需要将多个信息流合并在一起才能描绘出完整图景。或者，不同系统持有自己的数据，需要将它们汇集起来以回答问题。

### 处理传入的数据流

在构建这些“答案”文档时，您的首要任务是将数据合并在一起。极少数文档 NoSQL 数据库（Microsoft DocumentDB、OrientDB，以及在一定程度上 MarkLogic Server）在查询时支持这些连接，这意味着您必须自己完成这项工作。

不过，首先您需要存储信息。使用构造来存储相关数据是一个好的开始。例如，如果您知道某些推文和新闻故事属于同一主题，那么在其元数据中将其标记为相同主题，或将其添加到同一集合中，是合理的。这样，您可以快速查找与同一主题相关的所有数据。

某些文档数据库（例如 MarkLogic Server）支持将文档添加到多个集合中。其他数据库仅支持一个文档一个集合。您可以通过使用元数据属性来绕过此问题，例如带有 internal_topic 属性的 JSON 文档：

```
{
  "_id": 1234, "someInternalProperty":"a value", "_topic": "business",
  "url": "http://bbc.co.uk/some/url", "title": "A Business Inc. bankrupt",
  "content": "Lorem ipsum dolor sit amet"
}
```

如果不支持元数据属性，请在文档中使用一个元素。一个好技巧是使用以下划线开头的名称，以避免与应用程序代码使用的字段冲突，如前面的示例所示。

过去，接收夜间信息转储并在凌晨处理是正常的。现在信息是 24/7 生成的，需要在到达后立即摄入。这意味着您的服务也必须 24/7 运行。不再为系统检查、备份或升级停机。

为了处理 24/7 操作，您的数据库集群需要支持

- 在线备份：在集群内备份节点且不丢失服务。
- 在线升级：将服务器脱机（另一台服务器接管其数据），升级脱机服务器；然后将其重新联机且不中断服务。
- 数据复制：如果副本服务器无法接管一台服务器的数据，则它无法支持在线升级。您可以通过共享网络磁盘或服务器之间的磁盘复制来实现复制。

这些可用性约束特有于 24/7 流式传入数据。许多数据库不需要这种程度的可用性。不过，越来越常见的是需要 24/7 服务，因此您需要了解这些问题。

### 合并相关数据

成功存储数据后——顺便说一句，做得好，因为这可不是一件轻松的事！——您必须将其合并在一起。

假设您使用 ID 追踪数据库用于银行拖欠账款催收系统。在这种情况下，您希望获得客户的最新内部信息。也许您会从信用报告机构、同意的电子邮件和手机记录、公共 Twitter 消息（包括地理编码的推文，因此您知道它们从哪里发送）以及可能的本地电话簿或人口普查信息接收数据馈送。同意的手机和电子邮件数据通常还包括姓名和地址。（想想您填写的所有带有隐私复选框的网页表单。）

您希望整合这些数据，以描绘一个人及其居住过的地方的图景。基本上，您合并其身份的公开片段。毕竟，如果他搬出房子并拖欠银行 110,000 美元的抵押贷款，那么尝试找到他就很有价值！

因此，您希望创建一个“Person”文档，将特定地址处特定人员的信息合并在一起。也许您会找到他的手机号码、电子邮件地址和抵押贷款记录。

然后，您可以挖掘他家附近的推文，看看是否有任何推文集中在这个地址。然后查看个人资料和推文，以确定他是否住在那里，或者可能是他的女儿。如果是他，则将这些数据附加到“Person”对象。

为了确保是正确的人，请存储您找到的内容的来源信息，以及它是如何被修改或生成的。您为什么将 Twitter ID 添加到记录中？您有什么证据（推文列表）？您有多确定（百分比匹配相关性）？

然后，您将能够查看过去几个月内的任何身份信息是否集中在新地址。也许是下一个城镇的租赁房产。这样，您可以找到债务人的新地址。

### 以文档形式提供答案

一旦将所有信息汇集在一起，您就需要以用户友好的方式向使用您的应用程序的人提供它。

例如，对于追赶电视服务，显示过去两周和未来六个月将要播出的所有频道和时间的集数摘要或列表没有意义。相反，最好显示一组用户现在可以观看的集数，无论其开始和结束日期何时发生。

将这些源信息并在不同粒度级别上创建不同的合并视图称为反规范化。这是面向文档的 NoSQL 数据库中非常常见的用例。与其在查询时执行连接（如您可以在关系数据库中所做的那样），不如预先计算连接并将结果存储为文档，可能在不同的集合中。

如果您需要合并在一起的每个源文档由不同的一组用户控制，那么这样做特别有用。电视节目的制作人可能负责描述集数，但网络总监负责其排期。

您需要从集数和可用性文档中提取信息，可能还包括系列、品牌和平台（例如 Wii、Web、机顶盒、Apple Store），以组合反规范化的集数-可用性文档。

思考这些反规范化文档的最佳方式是将其视为答案文档。根据用户可以提出的问题，他们期望答案是什么样子？基于这些信息，您可以创建一组对您的应用程序有意义的反规范化操作。

如果您创建的反规范化良好，答案文档将包含用户查询所需的所有信息，以便找到它们。这些



## 文档数据库产品

### 本章内容

- 替换 memcache
- 提供熟悉的开发者体验
- 提供端到端的文档平台
- 创建 Web 应用程序后端

如果您决定采用面向文档、无模式、树状结构的方法，那么您有多种选择，因为有许多优秀且多样的文档 NoSQL 数据库可用。当然，问题是应该使用哪一个？

也许您的组织需要支持高速写入的扩展能力。或者，您可能只有少数包含高价值数据的文档。也许您正在寻找开发者熟悉的关系型数据库。

由于数据库的基本设计各不相同，不存在放之四海而皆准的方法。这些设计既非对也非错；它们只是不同，因为每个数据库都是为不同的用途而设计的。只有当它们被应用到错误类型的问题上时，才会变成“错误”。

在本章中，我将解释如何做出最适合您需求的选择。

### 提供 Memcache 替代方案

Memcache 是一种内存缓存层，通常用于通过降低数据库查询负载来加速动态 Web 应用程序。

在某些 Web 应用程序中，您必须提供内存存储层——以卸载来自后端运营数据库服务器的重复读取，或者，存储仅在用户访问网站期间存在的临时用户会话数据。

Memcached 是为此目的设计的原始开源内存键值存储。它可以在单个 Web 应用程序的内存空间内提供内存存储，也可以作为中央服务为多个应用程序服务器提供内存缓存。

![](img/2afea990c282e97644b1fafcb6223852_251_0.png)

还有其他类似的开源和商业选项。Oracle Coherence 是一种复杂的产品，还有 Software AG 的 Terracotta。Hazelcast 是一种流行的开源内存 NoSQL 选项。Redis 也可用于内存缓存（有关键值存储的更多信息，请参阅第二部分）。

### 确保高速读取

Memcache 层的主要目的是实现高速读取。使用 Memcache 时，您无需通过网络与必须从磁盘读取数据的数据库层进行通信。

Memcache 提供了一种非常轻量的二进制协议，使应用程序能够发出命令并接收响应，以确保高速读写操作。

其他 NoSQL 数据库也支持此协议。例如，Couchbase 原生支持此协议，允许 Couchbase 作为 Memcache 的共享服务即插即用替代方案。

### 使用内存文档缓存

将 Couchbase 用作 Memcache 替代方案可确保缓存数据在多个数据中心之间快速复制，例如，当新闻文章引发大量浏览和推文时，这非常有用。使用 Couchbase，您可以通过在许多服务器上将此热门新闻缓存在内存中，防止服务器负载增加。

由于 Couchbase 是文档 NoSQL 数据库，它还支持在复杂 JSON 结构上设置索引。Memcache 不提供这种聚合存储结构；相反，它专注于集合、映射以及字符串、整数等内置类型等更简单的结构。

![](img/2afea990c282e97644b1fafcb6223852_251_1.png)

当 Web 应用程序通过页面 URL 或特定主题的最新五篇新闻检索缓存的新闻项目时，Couchbase 特别有用。由于 Couchbase 提供视图和二级索引，您可以针对内存中存储的数据执行精确匹配查询。

### 支持移动端同步

越来越多的服务（如 Evernote、SugarSync 和 Dropbox）要求数据存储在断开连接的设备（如手机）上，以便稍后同步到中央云服务。当手机和笔记本电脑等设备断开网络连接时，这些服务尤其关键，例如在石油钻井平台、环境调查甚至战场上。

此类服务的创建者通常不设计自己的通信和同步协议，可能是因为这样做成本高、速度慢且容易出错。好消息是，Couchbase 通过 Couchbase Mobile 为您提供了支持，它可在移动设备上运行。其内部的主主复制协议允许多种不同的设备相互同步，并与中央服务同步。

### 评估 Couchbase

Couchbase 对高速写入（如键值存储）提供良好支持，同时最终也会将数据存储到磁盘。其主要用途是为集群和设备提供始终在线的连接。

但是，Couchbase 不是 ACID 兼容的数据库。存在短暂的时间窗口，数据在一台机器的内存中，但尚未保存到磁盘或保存到其他机器上。这意味着，如果服务器故障，几秒钟以内的数据可能会丢失。

Couchbase 视图是其索引的基础。如果您需要二级索引，则必须创建设计文档和一个或多个视图。这些视图在数据最终写入磁盘后异步更新。

![](img/2afea990c282e97644b1fafcb6223852_252_0.png)

如果数据丢失窗口和不一致的索引在您的情况中是大问题，我建议等待即将推出的 3.0 版本，该版本将在不等待磁盘检查点的情况下提供内存之间的流式复制。它还将允许直接从内存更新查询视图。将这些功能与保存时一致使用 PersistTo 标志和读取时 stale=false 标志相结合，将减少此类问题，但会以一定的速度为代价。这些设置在 Couchbase 文档网站（http://www.couchbase.com/documentation）上不容易找到，因此您需要阅读 API 文档以了解详细信息。

在文档 NoSQL 数据库领域，Couchbase 在速度方面可能很难被超越。这种速度以一致性和持久性为代价，并且缺乏自动索引和数据查询功能。根本不支持范围查询（小于、大于）。

Couchbase 将您限制为仅三个数据副本。在实践中，这可能是您想要的副本数量，但无论如何，这是一个限制。

如果速度在您的情况中至关重要——如果您正在使用 JSON 文档，如果您想要 Memcache 替代方案，或者您可能需要为下一个价值数十亿美元的移动应用程序提供持久性层——那么 Couchbase 可能适合您。

### 提供熟悉的开发者体验

开发者是挑剔的人。我们固步自封，只想使用熟悉的技术，不想使用某些方面“肮脏”或“奇怪”的技术，尽管晦涩的代码对某些人来说可能正是所需，这可能就是为什么会有如此多不同的数据库的原因！

要让开发者上手，您需要提供符合开发者预期的工作方式的东西。数据库需要易于上手，并且需要提供不需要大量准备工作的强大工具——并且他们可以在大约五分钟内开始使用。

### 索引您的所有数据

拥有一个无模式数据库是一回事，但为了拥有查询功能，在大多数 NoSQL 数据库中，您必须在特定字段上设置索引。因此，您实际上是在“教”数据库了解您数据的模式。

然而，Microsoft 的 DocumentDB（用于 JSON）和 MarkLogic Server（用于 JSON 和 XML）都提供通用索引，该索引对文档的结构和文档元素的内容进行索引。

DocumentDB 提供 JSON 文档的结构索引，甚至在更基本的等于/不等于操作之外提供范围查询（小于、大于操作）。DocumentDB 全部自动完成这些操作，无需您“教”数据库了解文档结构的先前存在。





## 使用 SQL

过去30年里，几乎每个计算机科学毕业生都懂得如何查询和存储RDBMS中的信息，这意味着有许多人精通SQL，即用于查询这些系统的语言。

能够使用这种熟悉的语言进行查询、连接、排序、过滤和投影（生成与源文档结构不同的输出），显著降低了采用门槛。

Microsoft提供了一个RESTful（表述性状态转移）API，它接受SQL作为主要查询语言。这种SQL语言符合ANSI SQL标准，允许对DocumentDB处理复杂查询，使用的语法与针对关系型数据库时完全相同，如清单17-1所示。

### 清单17-1：将JSON文档投影到不同结构的SQL

```
SELECT
    family.id AS family,
    child.firstName AS childName,
    child.givenName AS petName
FROM Families family
JOIN child IN family.children
JOIN pet IN child.pets
```

例如，清单17-1中的SQL查询生成清单17-2所示的JSON输出。

### 清单17-2：生成的JSON投影

```
[
  {
    "familyName": "Fowler",
    "childName": "Reginald",
    "petName": "Leo"
  },
  {
    "familyName": "Atkinson",
    "childName": "Reece",
    "petName": "Deefer"
  }
]
```

熟悉RDBMS的程序员应该会发现这个查询非常直观。

## 与你的编程语言链接

当然，高级程序员不会被数据库内部机制（如SQL的查询结构）所吸引。他们更喜欢使用对象、列表以及save、get和delete等更高级的概念。他们是一群高雅的人，一边喝着马提尼，一边斜靠在超级昂贵的办公椅上编写代码。

应用程序对象可以是订单对象、订单中的项目列表或应用程序引用。这些对象必须映射到相关结构，才能存储在文档数据库中并从中查询。清单17-3显示了一个用于存储家庭信息的.NET对象类示例。

### 清单17-3：序列化JSON对象的.NET代码

```
public class Family
{
    [JsonProperty(PropertyName="id")]
    public string Id;
    public Parent[] parents;
    public Child[] children;
};
public struct Parent
{
    public string familyName;
    public string firstName;
};
public class Child
{
    public string familyName;
    public string firstName;
    public string gender;
    public List<Pet> pets;
};
public class Pet
{
    public string givenName;
};
// create a Family object
Parent mother = new Parent { familyName = "Fowler", firstName="Adam" };
Parent father = new Parent { familyName = "Fowler", firstName="Wendy" };
Child child = new Child { familyName="Fowler", firstName="Reginald",
    pets = new List<Pet>() };
Pet pet = new Pet { givenName = "Leo" };
Family family = new Family { id = "Fowler", parents = new Parent[] { mother,
    father}, children = new Child[]{ child } };
```

你可以直接使用和序列化普通.NET对象与DocumentDB进行交互。这些对象类可以有可选的注释，这有助于将JSON表示中的“id”字段迁移到.NET对象的“Id”字段（大写I），如清单17-3中的Family类所示。因此，使用DocumentDB时，程序员只需使用他们在.NET中习惯的标准编码实践即可。

## 评估Microsoft DocumentDB

Microsoft的DocumentDB是文档NoSQL数据库领域一个令人印象深刻的新进入者。凭借可调一致性、托管服务云产品、支持范围查询的JSON文档通用索引以及JavaScript服务器端脚本，DocumentDB足以应对许多公共云NoSQL场景。

目前，DocumentDB仅在Microsoft Azure上提供，且需付费。它没有开源产品，这将限制一些组织的采用，但它可能对希望利用无架构NoSQL设计和灵活一致性保证带来的好处的Windows和.NET程序员具有吸引力。这些程序员可能不想学习非Windows环境的复杂性，例如Red Hat Linux上的MongoDB。

熟悉SQL或Microsoft SQL Server的.NET开发人员会发现DocumentDB很容易理解。因此，DocumentDB将在公共云中挑战MongoDB——因为当使用JSON文档模型时，DocumentDB更灵活且具有更好的查询选项。

对于私有云提供商和能够培训人员维护免费开源替代方案的大型组织，MongoDB可能会保持其地位。如果Microsoft允许为私有云购买DocumentDB，这种情况可能会迅速改变。

MarkLogic Server可能会继续在需要地理空间和语义支持的高级查询；或需要处理具有始终ACID保证的二进制、文本和XML文档；或在高安全性和国防环境中占据主导地位。

尽管如此，Microsoft应该因这个设计周全且功能丰富的NoSQL文档数据库而受到赞扬。这个新进入者连同Oracle的NoSQL键值存储（有关Oracle NoSQL的更多信息请参阅第二部分）和Cloudant文档NoSQL数据库（IBM于2014年收购）证明，NoSQL正在让软件业的巨头们刮目相看。

## 提供端到端文档平台

存储JSON并允许以强一致性保证检索和查询它是一个很好的开端。但是，大多数企业数据存储在XML而不是JSON中。XML是 _通用语_（默认语言）的系统集成。它构成了Web服务的基础，并作为一种自描述文档格式。

- 除了XML之外，纯文本文档、像逗号分隔值（CSV）这样的分隔文件以及二进制文档仍然需要管理。如果你想存储这些格式，从中提取信息，并针对整个结果存储元数据，那么你需要一个更全面的端到端解决方案。

- 管理数据后，你可能还需要提供非常高级的全文、地理空间和语义搜索功能。也许你还希望返回带有匹配文本片段的分面和分页搜索结果，就像搜索引擎一样。

- 也许你想更进一步，获取所有文档的索引并进行共现分析。这是指你查看同一文档中的两个元素，并计算查询中所有文档里两个值同时出现的频率——例如，从某些推文中提取的产品和疾病字段。你可能会发现Tylenol和流感经常同时出现。也许这会促使你为这种组合发起广告活动。

- 这种分析能力不仅仅是对现有字段求和或计数。它需要更多数学分析，需要高速完成，最好是在内存中的有序范围索引上进行。

假设你随后想要描述如何提取信息、来自哪些来源、谁上传的以及使用了什么软件。你可以将这些信息编码为资源描述框架（RDF）三元组，我在本书第五部分中讨论了这一点。

随后你可能希望获取所有这些信息，重新利用它，并发布其摘要。用于管理文档及其中宝贵信息的这种端到端完整生命周期需要许多功能。在需要ACID事务一致性、备份、高可用性和灾难恢复支持的关键任务系统中这样做——可能是在相当不可靠的网络上——使任务更加困难。

MarkLogic Server在设计时就内置了对这些棘手问题的支持。

## 确保一致的快速读写

冒着重复——并让你烦透了——的风险，我再次强调，在保持耐久性和一致性ACID保证的同时提供非常快速的事务时间绝非易事。

本书这一部分（甚至整本书）中涵盖的许多NoSQL数据库不提供这些保证，以便实现更高的吞吐时间。然而，许多关键任务系统需要这些功能，因此值得提及一些在确保最大吞吐量的同时实现这些保证的方法。

MarkLogic Server将所有数据写入内存，并仅将更改的小型日志写入磁盘，这确保了数据不会丢失。如果服务器宕机，重新启动时会重放日志，恢复数据。将小型日志而不是所有内容写入磁盘，最大限度地减少了写入数据时的磁盘I/O要求，从而提高了整体吞吐量。

许多数据库在写入操作更新特定文档时，也会锁定读取和写入的信息。MongoDB目前会锁定给定MongoDB实例中的整个数据库（尽管这将随着即将推出的MongoDB版本而改变。）

为了避免这种情况，MarkLogic Server采用了一种名为多版本并发控制（MVCC）的成熟方法。如果你有一个内部时间戳版本为12的文档，会发生以下情况：

- 1. 当事务开始并修改数据时，而不是更改数据，会写入一个全新的文档。

  因此，数据库不必锁定读取者。所有在事务开始后但结束前发生的读取都会看到文档的版本12。

- 2. 一旦文档事务完成，新版本将被赋予时间戳版本13：

  - 此点之后的所有读取都保证只能看到版本13。
  - 副本也会在事务中更新，因此即使主服务器失败，所有副本也会对文档的当前状态达成一致。





- All changes are appended as new documents to the end of a database file, both in-memory and on disk.

所有更改都作为新文档追加到数据库文件末尾，无论是在内存中还是在磁盘上。

In MarkLogic, this is called a stand. There are many stands within a forest, which is the unit of partitioning in MarkLogic Server. A single server manages multiple forests. They can be merged or migrated as required while the service is live, maintaining a constant and consistent view of the data.

在 MarkLogic 中，这称为 stand。一个 forest 中包含许多 stand，forest 是 MarkLogic Server 中的分区单元。单个服务器管理多个 forest。它们可以在服务运行时根据需要合并或迁移，同时保持对数据的恒定且一致的视图。

Of course, with new records being added and with old records that are no longer visible being somewhere in the stand files, an occasional cleanup operation is needed to remove old data. This process is generally called compaction, but in MarkLogic, it's called a merge operation. This is because many stands are typically merged at the same time as old data is removed.

当然，随着新记录的添加以及不再可见的旧记录位于 stand 文件中的某个位置，需要偶尔进行清理操作来删除旧数据。此过程通常称为 compaction，但在 MarkLogic 中，它称为 merge 操作。这是因为在删除旧数据的同时，通常会同时合并许多 stand。

Always appending data means that reads don't have to block other requests, ensuring fast read speeds while still accepting writes. This mechanism is also the basis for providing ACID guarantees for the protection of data and consistency of query and retrieval.

始终追加数据意味着读取不必阻塞其他请求，在接受写入的同时确保快速读取速度。此机制也是为数据保护以及查询和检索的一致性提供 ACID 保证的基础。

MarkLogic Server also updates all indexes within the transaction boundary. Therefore, it's impossible to get false positives on document updates or deletions, and all documents are discoverable as soon as the transaction creating them completes. No need to wait for a traditional search engine's re-indexing run.

MarkLogic Server 还会在事务边界内更新所有索引。因此，不可能在文档更新或删除上出现假阳性，并且在创建文档的事务完成后，所有文档即可被发现。无需等待传统搜索引擎的重新索引运行。

## Supporting XML and JSON

MarkLogic Server is built on open standards like XML, XQuery, XPath, and XSLT. XQuery is the language used for stored procedures, reusable code modules, triggers, search alerts, and Content Processing Framework (CPF) actions.

MarkLogic Server 基于 XML、XQuery、XPath 和 XSLT 等开放标准构建。XQuery 是用于存储过程、可重用代码模块、触发器、搜索警报和内容处理框架（CPF）操作的语言。

MarkLogic can natively store and index XML and plain text documents, store small binary files within the stands, and manage larger binaries transparently directly on disk (but within the managed forest folder).

MarkLogic 可以原生存储和索引 XML 和纯文本文档，在 stand 内存储小型二进制文件，并透明地直接在磁盘上（但在托管的 forest 文件夹内）管理较大的二进制文件。

You handle JSON documents by transposing them to and from an XML representation with a special XML namespace, which in practice, is handled transparently by the REST API. You pass in JSON and retrieve JSON just as you do with MongoDB or Microsoft's DocumentDB, as shown here:

您通过将 JSON 文档与带有特殊 XML 命名空间的 XML 表示相互转置来处理 JSON 文档，在实践中，这由 REST API 透明处理。您传入 JSON 并检索 JSON，就像使用 MongoDB 或 Microsoft 的 DocumentDB 一样，如下所示：

```
<person id="1234">Adam Fowler</person>
```

The XML representation on disk is highly compressed. Each XML element name is very text-heavy, and there’s a start tag and an end tag, as shown in the preceding example. Rather than store this long string, MarkLogic Server uses its own proprietary binary format.

磁盘上的 XML 表示高度压缩。每个 XML 元素名称都非常文本密集，并且有开始标记和结束标记，如前面的示例所示。MarkLogic Server 不存储这个长字符串，而是使用其自己的专有二进制格式。

![](img/2afea990c282e97644b1fafcb6223852_260_0.png)

MarkLogic Server replaces the tag with a term id and inherently handles the parent-child relationships within XML documents, which saves a lot of disk space — enough so that, on an average installation, the search indexes plus the compressed document’s content equal the size of the original XML document.

MarkLogic Server 用术语 ID 替换标记，并固有地处理 XML 文档中的父子关系，这节省了大量磁盘空间——以至于在平均安装中，搜索索引加上压缩文档的内容等于原始 XML 文档的大小。

This trick can be applied to JSON, too, and MarkLogic is adding native JSON support in MarkLogic Server version 8. In addition, MarkLogic is also adding full server-side JavaScript support. You will be able to write triggers, user-defined functions, search alert actions, and CPF workflow actions in JavaScript.

此技巧也可应用于 JSON，MarkLogic 正在 MarkLogic Server 版本 8 中添加原生 JSON 支持。此外，MarkLogic 还在添加完整的服务器端 JavaScript 支持。您将能够使用 JavaScript 编写触发器、用户定义函数、搜索警报操作和 CPF 工作流操作。

In addition, the exact functions and parameters currently available in XQuery will be available to JavaScript developers. JavaScript modules will also be capable of being referenced and called from XQuery, without special handling. This will provide the best of both worlds — the most powerful, expressive, and efficient language for working with XML in XQuery; and the most natural language for working with JSON in JavaScript. Except you’ll be able to mix and match depending on your skills as a developer.

此外，当前在 XQuery 中可用的精确函数和参数也将可供 JavaScript 开发者使用。JavaScript 模块还可以从 XQuery 引用和调用，无需特殊处理。这将提供两全其美的方案——XQuery 中用于处理 XML 的最强大、最具表现力和最高效的语言；以及 JavaScript 中用于处理 JSON 的最自然语言。除此以外，您将能够根据作为开发者的技能混合搭配。

## Using advanced content search

There are document NoSQL databases, and then there are enterprise search engines. Often integrating the two means having search indexes inconsistent with your database documents, or duplicated information — some indexes in the database with the same information or additional indexes in the search engine.

存在文档 NoSQL 数据库，也存在企业搜索引擎。通常将两者集成意味着搜索索引与数据库文档不一致，或存在重复信息——数据库中带有相同信息的一些索引或搜索引擎中的其他索引。

MarkLogic Server was built to apply the lessons from search engines to schema-less document management. This means the same functionality you expect from Microsoft FAST, HP Autonomy, IBM OmniFind, or the Google Search Appliance can be found within MarkLogic Server.

MarkLogic Server 的构建旨在将搜索引擎的经验应用于无模式文档管理。这意味着您期望从 Microsoft FAST、HP Autonomy、IBM OmniFind 或 Google Search Appliance 获得的相同功能，都可以在 MarkLogic Server 中找到。

In addition to a universal document structure and value (exact-match) index, MarkLogic Server allows range index (less than, greater than) operations. This range query support has been extended to include bounding box, circle radius, and polygon geospatial search, with server-side heat map calculations and “distance from center of search” analytics returned with search results.

除了通用文档结构和值（精确匹配）索引外，MarkLogic Server 还允许范围索引（小于、大于）操作。此范围查询支持已扩展到包括边界框、圆半径和多边形地理空间搜索，并带有服务器端热图计算和“距离搜索中心的距离”分析，这些分析会随搜索结果一起返回。

MarkLogic Server's search features don't include a couple of features provided by dedicated search vendors (you can find more on search engines in Part VI):

MarkLogic Server 的搜索功能不包括专用搜索供应商提供的几个功能（有关搜索引擎的更多信息，请参阅第 VI 部分）：

- An out-of-the-box user interface application that you can configure without using code.
- 无需使用代码即可配置的开箱即用用户界面应用程序。
- Connectors to other systems. This is because MarkLogic Server aims to have data streamed into it, rather than going out at timed intervals via connectors to pull in content.
- 连接到其他系统的连接器。这是因为 MarkLogic Server 的目标是将数据流入其中，而不是通过连接器按定期间隔拉出内容。

Range index distance calculations allows for complex relevancy scoring. A good example is for searching for a hotel in London. Say that you want a hotel near the city center but also want a highly rated hotel. These two metrics can both contribute to the relevancy calculation of the hotel document in question, providing a balanced recommendation score for hotels.

范围索引距离计算允许复杂的相关性评分。一个很好的例子是搜索伦敦的酒店。假设您想要靠近市中心的酒店，但也想要评分很高的酒店。这两个指标都可以对相关酒店文档的相关性计算做出贡献，为酒店提供平衡的推荐评分。

This is just one example of the myriad search capabilities built into MarkLogic Server. Many of these capabilities, such as alerting, aren't as feature-rich in pure-play enterprise search engines, let alone in NoSQL databases.

这只是 MarkLogic Server 内置的众多搜索功能的一个示例。其中许多功能，例如警报，在纯企业搜索引擎中功能也不那么丰富，更不用说在 NoSQL 数据库中了。

## Securing documents

Many of MarkLogic's customers are public sector organizations in the United States Department of Defense. In these areas, securing access to information is key. MarkLogic Server has advanced security features built in. These features are available for commercial companies, too.

MarkLogic 的许多客户是美国国防部下属的公共部门组织。在这些领域，保护信息访问至关重要。MarkLogic Server 内置了高级安全功能。这些功能也可供商业公司使用。

MarkLogic Server's compartment security feature isn't available for commercial customers based in the United States because of government licensing agreements. Outside the United States though, this feature is available for commercial use.

由于政府许可协议，MarkLogic Server 的隔间安全功能不适用于位于美国的商业客户。但是，在美国境外，此功能可用于商业用途。

MarkLogic supports authentication of users via encrypted passwords held in the database itself, or in external systems. These external systems include generic LDAP (Lightweight Directory Access Protocol) authentication support and Kerberos Active Directory token support, which allows single sign-on functionality when accessing MarkLogic from a Windows or Internet Explorer client. Digital certificates are also supported for securing access.

MarkLogic 支持通过数据库本身中存储的加密密码或外部系统对用户进行身份验证。这些外部系统包括通用 LDAP（轻量级目录访问协议）身份验证支持和 Kerberos Active Directory 令牌支持，后者允许在从 Windows 或 Internet Explorer 客户端访问 MarkLogic 时使用单点登录功能。还支持数字证书来保护访问。

Authorization happens through roles and permissions. Users are assigned roles in the system. These roles may come from internal settings or, again, from an external directory through LDAP. Permissions are then set against documents for particular roles. This is called role based access control (RBAC).

授权通过角色和权限进行。用户在系统中被分配角色。这些角色可能来自内部设置，或再次通过 LDAP 从外部目录获取。然后针对特定角色为文档设置权限。这称为基于角色的访问控制（RBAC）。

If you add two roles to a system, both with read access to the same document, then a user with either one of those roles can access the document.

如果向系统添加两个角色，两者都对同一文档具有读取访问权限，那么拥有其中任何一个角色的用户都可以访问该文档。

In some situations, though, you want to ensure that only users with all of a set of roles can access a document. This is called compartment security and is used by defense organizations worldwide.

但是，在某些情况下，您希望确保只有拥有一组所有角色的用户才能访问文档。这称为隔间安全，并被全球国防组织使用。

Consider the following compartments:

请考虑以下隔间：

- Nationality: British, American, Russian
- 国籍：英国人、美国人、俄罗斯人
- Organization: CIA, NSA, DoD, UK SIS, UK NCA, FSB
- 组织：CIA、NSA、DoD、UK SIS、UK NCA、FSB
- Classification: Unclassified, Official, Secret, Top Secret
- 分类：未分类、官方、机密、绝密
- Compartment: Operation Squirrel, Operation Chastise, ULTRA
- 隔间：松鼠行动、查斯蒂斯行动、ULTRA

If a document has read permissions set for the roles American, Secret, and Operation Chastise, then only users with all three roles have access to that document.

如果文档为角色 American、Secret 和 Operation Chastise 设置了读取权限，那么只有同时拥有这三个角色的用户才能访问该文档。

Compartment security effectively enforces AND logic on roles instead of the normal OR logic. Roles must be in named compartments for compartment security to be enabled, though.

隔间安全实际上对角色强制执行 AND 逻辑，而不是通常的 OR 逻辑。但是，要启用隔间安全，角色必须位于命名隔间中。

These permissions are indexed by MarkLogic in a hidden index. Any search or document retrieval operation, therefore, is always masked by these permissions, which makes securing documents very fast as the indexes are cached in memory.

这些权限由 MarkLogic 在隐藏索引中编制索引。因此，任何搜索或文档检索操作始终由这些权限掩盖，这使得文档安全性非常快，因为索引缓存在内存中。

Users performing a search never see documents they don't have permission for, including things like paginated search summaries and total matching records counts.

执行搜索的用户永远看不到他们没有权限访问的文档，包括分页搜索摘要和总匹配记录计数等内容。

These security guarantees are in contrast to many other systems where a mismatch between the document database, application, and search engine security permissions can lead to “ghost” false positive results. You see that as a result there is, and maybe it’s a unique ID, but you don’t see data from the database describing the result, which indicates that content exists that you should never see.

这些安全保证与许多其他系统形成对比，在这些系统中，文档数据库、应用程序和搜索引擎安全权限之间的不匹配可能导致“幽灵”假阳性结果。您会看到结果存在，也许是一个唯一 ID，但您看不到来自数据库描述结果的数据，这表明存在您永远不应该看到的内容。

Security permissions in MarkLogic are also applied to every function in the system. A set of execute permissions is available to lock down functionality. Custom permissions can be added and checked for by code in these functions. Execute permissions can even be temporarily bypassed for specific application reasons using amps — amps are configuration settings of a

MarkLogic 中的安全权限也应用于系统中的每个函数。有一组执行权限可用于锁定功能。可以在代码中添加自定义权限并由这些函数检查。出于特定应用程序原因，甚至可以使用 amps 临时绕过执行权限——amps 是 a 的配置设置。





MarkLogic 应用服务器允许特权代码仅在非常特定的情况下执行。

MarkLogic 中的线路协议，例如 XML 数据库连接性（XDBC，Windows ODBC 的 XML 等价物）、HTTP REST 和管理 Web 应用程序，均使用 SSL/TLS 进行保护。

MarkLogic 服务器还持有美国国防部通用准则（Common Criteria）认证，标准为 EAL2（评估保障级别 2）。它是唯一获得通用准则认证的 NoSQL 数据库。这意味着其安全性已经过测试和验证，其开发和测试流程符合安全领域的行业最佳实践。

所有这些功能结合在一起，提供了 MarkLogic 所称的 _政府级安全性_。

## 评估 MarkLogic Server

MarkLogic 服务器拥有众多功能，包括 NoSQL 数据库、搜索引擎和应用程序服务（REST API）。其企业功能列表，包括完全 ACID 合规性、备份和恢复功能、跨数据中心复制以及安全性，在 NoSQL 领域无出其右。这使得 MarkLogic 服务器非常适合关键任务应用程序。

目前，由于 MarkLogic 服务器使用 XQuery，因此很难上手。虽然 XQuery 是一种非常强大的语言，也是处理 XML 的最佳语言，但并非每个人都熟悉它。MarkLogic 服务器 8 版本凭借其服务器端 JavaScript 支持，将缓解这一问题。

与 Microsoft 的 DocumentDB 类似，MarkLogic 服务器仅提供商业版。下载许可证提供六个月的免费开发用途使用期，届时您需要与 MarkLogic 销售代表联系以延长或购买许可证。这在一定程度上由较低端的 Essential Enterprise 许可证缓解。与许多开源 NoSQL 数据库不同，后者跨数据中心复制、备份和恢复功能、集成分析以及其他企业功能始终需要昂贵的商业版本，而 MarkLogic 的这个较低级别版本将这些功能作为标准提供。这一新的许可方案于 2013 年底推出，旨在应对 MarkLogic 服务器过于昂贵的普遍看法。

![](img/2afea990c282e97644b1fafcb6223852_263_0.png)

MarkLogic 服务器也可在美国和英国政府采购名单上找到，分别为 GSA 和 GCloud。

MarkLogic 服务器的官方编程语言驱动程序支持也有限。目前，XDBC Java 和 .NET API 以及基于 REST 的 Java API 可作为官方驱动程序使用。随 8 版本的发布，还将提供一个基本的 JavaScript Node.js 驱动程序。不过，这些基于 REST API 的驱动程序目前正在开源，这应该能改进开发版本。

非官方驱动程序也可作为开源项目提供，适用于 JavaScript（MLJS — 适用于 Node.js 和浏览器应用程序）、Ruby（ActiveDocument）、C# .NET（MLDotNet）和 C++（mlcplusplus）。

![](img/2afea990c282e97644b1fafcb6223852_264_0.png)

MLJS、MLdotNet 和 mlcplusplus 都是我在我的 GitHub 账户上管理的项目，网址为 https://github.com/adamfowleruk。

在将 MarkLogic 服务器的搜索功能与其他搜索供应商进行比较时，缺少开箱即用的可配置搜索 Web 界面也是一个问题。不过，这个问题有限，因为许多客户选择将封装的搜索功能作为其基于 NoSQL 的应用程序中的众多功能之一。

对于具有非结构化搜索、可能混合多种文档格式（XML、JSON、二进制、文本）以及复杂信息管理要求的端到端面向文档的应用程序，MarkLogic 服务器是一个不错的选择。

## 提供 Web 应用程序后端

这是一个非常激动人心的时代，Web 初创公司和新的网络化移动应用程序层出不穷。如果这描述了您的情况，那么您需要一个足够灵活的 NoSQL 数据库来处理文档架构的变化，以便您的应用程序的旧版和新版可以共享同一数据后端。

您还需要一个简单的数据模型。如果您支持多个平台，则需要该模型在各平台之间无缝工作，而无需任何复杂的文档解析器，这可能意味着 JSON 而非 XML 文档。

如果您构建的 Web 应用程序直接与数据库通信，或通过您创建的数据服务 API 通信，那么您也希望此功能简单。在这种情况下，任何设备可以通过任何层传递到数据库的 JSON 数据结构将使应用程序开发更加容易。

许多 Web 初创公司和应用程序开发人员最初不想在软件上花钱，但希望他们的数据库能随着应用程序的普及而扩展，他们使用 MongoDB。MongoDB（尤其是作为托管云服务运行时）为这类应用程序提供了所需的廉价且易于上手的 API。该软件不提供 Microsoft DocumentDB 或 MarkLogic 服务器的所有高级查询和分析功能，但这不是问题，因为其主要受众是初创公司中的 Web 应用程序开发人员。

## 用一致性换取速度

在许多移动和社交应用程序中，最新数据不会随每个查询一起返回；然而，例如，如果您在 Twitter 上获得一个新关注者，而关注者计数在六秒内没有更新，那也不是什么大损失。允许这种不一致意味着数据库在写入操作期间不必更新主节点和副本（通常为两个）。

在像 MongoDB 这样的文档数据库中用一致性换取速度，意味着数据库在写入操作期间不必更新主节点和副本。MongoDB 还支持写入 RAM 和将日志写入磁盘，因此如果您希望数据具有持久性且副本最终一致，则可以使用 MongoDB。这使 MongoDB 能够提供高写入速度。

![](img/2afea990c282e97644b1fafcb6223852_265_0.png)

MongoDB 当前在执行写入时会锁定每个 MongoDB 实例上的数据库文件。这意味着一次只能发生一个写入（尽管此问题将在 2.8 版本中解决）。更糟糕的是，所有读取操作在写入完成前都被锁定。为了解决这个问题，请在每个服务器上运行多个实例（也许每两个 CPU 核心运行一个）。这种方法称为微分片。

通常，您在每个服务器上运行一个 NoSQL 数据库实例，并在该服务器上管理多个分片（如第 15 章所述）——使用 MongoDB 微分片时，您必须在每个服务器上运行多个 MongoDB 副本，每个副本只有一个分片。这当然会增加服务器的 CPU 和 I/O 负载。

一致性级别不是由 MongoDB 服务器强制执行的；它们由客户端 API 驱动程序选择，这允许客户端为其写入和读取有选择地选择一致性。

为了确保在操作完成前所有副本都已更新且数据已完全刷新到磁盘，您可以为写入操作选择 ALL 副本选项。

同样，您可以设置读取一致性选项。例如，您可以要求大多数副本或所有副本在读取操作中就记录的“当前”状态达成一致，然后才将记录副本返回给客户端。

## 坚持使用 JavaScript 和 JSON

如果您正在编写 Web 应用程序，那么您可能雇佣了几名 Web 开发人员，他们可能熟悉巧妙的 JavaScript 技巧，并知道如何在 JSON 中有效地建模数据。

理想情况下，您希望这些开发人员在操作数据库时使用他们现有的技能集。您想要保存和检索 JSON。查询时，您希望查询定义是 JSON 格式的。您可能不是拥有多年结构化查询语言（SQL）经验的关系型数据库专家；但是，您希望以您的 JavaScript 和 JSON 精通的 Web 开发人员熟悉的方式暴露一些功能。

MongoDB 的查询机制使用 JSON 结构。您得到的响应是一个 JSON 结果集，包含一系列 JSON 文档；从 Web 开发人员的角度来看，这一切都非常易于理解和使用，这就是 MongoDB 如此受欢迎的原因。

## 寻找 Web 社区

MongoDB 的简单性和以 JavaScript 为中心的特性使其成为开发人员的自然起点。这一点从 MongoDB 在线社区的强大程度中可见一斑。

部分原因是 MongoDB, Inc.（前身为 10gen）拥有出色的以开发人员为中心的本地聚会策略和强大的营销支持。每周，在全球 MongoDB 办公室，人们都会出现并与他们的销售和咨询人员一起开发应用程序。

MongoDB 在 Web 论坛上也很普遍。如果您遇到问题，很可能可以在 StackOverflow.com 上找到解决方案。不过，这是一把双刃剑——因为可能是人们遇到了很多问题！

## 评估 MongoDB

MongoDB 作为 Web 应用程序的后端是一个可靠的数据库。其以 JavaScript 和 JSON 为中心的特性使其易于理解和立即使用。





能够选择一致性和持久性的级别也很有用。不过，作为开发人员，由你来理解这种权衡，以及每种选择带来的收益和成本。

目前，限制MongoDB在关键任务企业级部署中使用的主要因素——与将MongoDB用作缓存或用于非关键操作的大型企业不同——是其缺乏企业级功能。

最近的2.6版本确实引入了滚动备份、数据持久性设置和基本索引交集。基本RBAC（基于角色的访问控制，本章前面已提及）也已添加，但不在文档级别。你只能通过为集合和数据库使用角色来保护访问，而不是单个文档。

此外，需要对MongoDB的架构进行根本性更改，以实现更好的扩展。支持多核处理器且无需启动多个实例就是其中之一。

另一个是需要定义复合索引。假设你有一个包含三个查询条件和一个排序顺序的查询。为了便于此查询，与其为每个条件添加索引并在查询中定义排序顺序，不如为你使用的每个查询条件组合及其排序顺序定义一个复合索引。这种方法需要大量的索引和索引空间。MongoDB已开始解决此问题，但尚未完全消除对复合索引的需求。

数据库级写锁在需要大量并行写操作的系统中也是一个问题。这种根本性设计之所以存在，是因为MongoDB使用内存映射文件。要解决这个问题，需要一种全新的持久性机制，并且这将需要时间来测试、调试和验证。

MongoDB在2013年的融资轮次旨在帮助其在未来几年解决这些根本性设计挑战，而MongoDB正通过2.6和2.8版本中的新功能朝着实现这一目标迈进。

总而言之，MongoDB易于掌握，并且已经被许多公司用于构建非常有用的应用程序。如果你有Web应用程序，或者需要在带有内置查询的NoSQL数据库中使用JSON数据模型，请考虑采用MongoDB，尤其是如果你需要免费数据库或私有安装。目前，Microsoft的DocumentDB都不支持这两种场景。

## 第18章 MongoDB

### 本章内容

- 使用开源软件
- 支持MongoDB

MongoDB是NoSQL数据库运动的明星产品。如果让大多数人说出一个NoSQL数据库，他们都会说MongoDB，许多人在研究NoSQL技术时也会从MongoDB开始。这种受欢迎程度既是福也是祸。这显然对MongoDB, Inc.（前身为10gen）有好处。不过，另一方面，人们试图将MongoDB用于其未设计的目的，或者试图将关系型数据库方法应用于这种根本不同的数据库模型。

MongoDB是一个优秀的NoSQL文档数据库，拥有一系列在开源NoSQL世界中难以匹敌的功能。以MongoDB开始你的NoSQL职业生涯是一个不错的选择。

在本章中，我将描述如何使用MongoDB，以及在哪里可以为你自己的实现找到支持。

### 使用开源文档数据库

一些公司至少在开始阶段无法购买商业软件、支持或咨询服务。如果这描述的是你的公司，你可能希望从MongoDB的免费开源版本开始，你可以在 http://www.mongodb.org/downloads 找到它。

MongoDB使用GNU Affero通用公共许可证（AGPL）v3.0，这意味着任何人都可以下载软件源代码、编译它，并使用它来提供数据库服务，无论是用于其自己的应用程序还是作为共享的公共云计算服务。

这样做降低了采用MongoDB的成本和复杂性。Amazon和Azure上的多个云提供商提供托管的MongoDB数据库服务。

MongoDB的核心数据库代码在GNU AGPL v3.0许可证下提供。MongoDB在使用这种特定许可证方面是独特的。这与标准GNU GPL不同，它确保如果在公共服务（例如，在Amazon或Azure云上）上创建并运行MongoDB的修改版本，则该修改的源代码必须根据相同的GNU AGPL v3.0许可证发布回社区。一些商业公司可能会发现这一要求有问题，因为它可能阻止他们生成自己的增强版MongoDB，并将其作为公共云上的独特商业服务提供。

### 处理JSON文档

MongoDB原生处理JSON文档。与XML一样，JSON文档的属性名称可能是相当冗长的文本。MongoDB使用其自己的BSON（Binary JSON的缩写）存储格式来减少存储JSON文档所需的空间和处理量。这种二进制表示提供了高效的序列化，对存储和网络传输很有用。

客户端驱动程序和MongoDB会透明地处理此内部操作。开发人员永远不需要担心此实现细节。

### 查找语言绑定

MongoDB的主要优势之一是它支持的官方编程语言驱动程序范围。事实上，它官方支持十个驱动程序。这些驱动程序根据Apache License v2.0发布，允许你根据需要扩展或修复驱动程序，并重新分发代码。

此外，还有超过32个非官方驱动程序（代码未经MongoDB审查），适用于各种许可证，这无疑是我遇到的任何NoSQL数据库中语言驱动程序数量最多的。

无论你想要现代还是古老的冷门编程语言，MongoDB很可能都有适合你的语言绑定，如下所示：

- 官方：C, C++, C#, Java, Node.js, Perl, PHP, Python, Ruby, Scala
- 非官方：ActionScript 3, Clojure, ColdFusion, D, Dart, Delphi, Entity, Erlang, Factor, Fantom, F#, Go, Groovy, JavaScript, Lisp, Lua, MATLAB, Node.js, Objective C, OCaml, Opa, Perl, PHP, PowerShell, Prolog, Python, R, REST, Ruby, Scala, Racket, Smalltalk

如果你的语言绑定未在前面的列表中提及，那么你确实在为你的应用程序使用某种罕见而精妙的东西！

### 高效索引

存储数据是一回事，再次找到它则是另一回事！使用文档ID或（主）键检索文档是每个NoSQL文档数据库都支持的。

不过，在许多情况下，你可能希望获取网页上所有评论或所有布丁食谱（我个人最爱）的列表。这需要根据文档中的其他信息（而不是键）检索文档列表——例如，page_id JSON属性。这些索引字段通常称为二级索引。为这些字段添加索引可让你在针对MongoDB数据库的查询中使用它们。

在某些情况下，你可能希望同时按多个字段搜索，例如查找所有包含巧克力但不含麸质的布丁食谱。MongoDB通过允许你创建复合索引来解决这个问题，这基本上是针对所有三个字段（食谱类型、成分、是否不含麸质）的索引，可能会按食谱名称排序。

你可以为需要的每个查询字段和排序顺序组合创建一个复合索引。问题是，你需要为每个组合创建一个索引。如果你想添加仅针对五星级食谱的查询条件，那么你还需要另一个复合索引，可能还需要多个用于不同的排序顺序。

其他文档NoSQL数据库（MarkLogic Server和Microsoft DocumentDB）和搜索引擎通过允许各个索引结果的交集来解决这个问题。这样，就不需要复合索引，只需每个字段一个索引，并进行一些数学运算来对每个索引查找的文档ID列表执行交集。这种方法减少了数据库所需的管理量以及磁盘和内存中索引所需的空间。

你还需要考虑如何构建文档，以便为查询创建有效的索引。MongoDB，正如真正的NoSQL风格所做的那样，



不支持跨文档连接，这意味着您的文档结构必须包含解析查询所需的所有信息。本质上，您构建文档使其看起来像您正在寻找的“答案”。将信息合并以提供有效答案的过程称为反规范化，是使用NoSQL数据库所需的关键技能。

MongoDB不支持通用索引——您需要手动配置每个索引。在其2.6版本中，MongoDB通过采用GeoJSON标准引入了基本地理空间支持。

同样，MongoDB不支持高级全文搜索。一种常见的模式是将Solr搜索引擎与MongoDB集成（有关Solr的详细信息，请参见本书第VI部分）。这提供了对文档的最终一致性全文搜索。但是，在这种情况下，您必须根据MongoDB的编程API编写部分应用程序，并根据Solr的API编写另一部分。但是，如果您需要在MongoDB中进行全文索引，这就是要采取的方法。

## 寻找MongoDB支持

MongoDB, Inc.是MongoDB NoSQL数据库背后的大部分开发和创新的商业公司，也是按投资额计算的最大NoSQL公司之一，截至2013年10月已筹集1.5亿美元。

此轮融资纯粹是为了改进MongoDB，帮助其成为适合高端关键任务工作负载的企业级产品。到目前为止，MongoDB已添加地理空间搜索，并开始改进对索引交集和安全性的支持。MongoDB还添加了数据库写入日志，以确保在系统故障发生时数据的持久性。

在未来两到三年内，我们应该开始看到更好的数据库锁定、完全可组合的搜索索引以及文档级安全权限。目前，MongoDB中缺乏这些功能。

## 云端的MongoDB

MongoDB, Inc.提供关于在各种云平台上运行MongoDB的建议，这并不奇怪，因为MongoDB源于10gen公司的云应用程序需求。

MongoDB支持以下公共云平台：

- Amazon EC2
- dotCloud
- Google Compute Engine
- Joyent Cloud
- Rackspace Cloud
- Red Hat OpenShift
- VMWare Cloud Foundry
- Windows Azure

当然，没有什么能阻止您下载MongoDB并在私有云上安装它。这也受到支持。

## 高级功能许可

并非所有功能都在MongoDB的免费下载版本中提供。如果您需要以下任何功能，必须从MongoDB, Inc.购买MongoDB Enterprise。

- **MongoDB管理服务 (MMS):** 启用到第二个集群的灾难恢复复制，并且是系统监控工具。
- **安全集成:** 包括Kerberos、LDAP身份验证和审计。
- **企业软件集成:** 通过SNMP（简单网络管理协议）将MongoDB与您组织的监控工具集成。
- **认证操作系统支持:** 包括对操作系统的完整测试和错误修复。
- **按需培训:** 提供访问在线培训门户。
- **24/7支持:** 包括软件支持和错误修复。
- **商业许可:** 使您能够将MongoDB用作您出售的商业产品或服务中的嵌入式数据库。

![](img/2afea990c282e97644b1fafcb6223852_272_0.png)

在实践中，企业级应用软件需要将灾难恢复复制到第二个或后续站点。如果您是一家大型企业，正考虑将部分业务押注在NoSQL文档数据库上，那么您需要灾难恢复复制，这意味着要为企业许可协议支付费用。

## 确保可持续合作伙伴

MongoDB, Inc.现在拥有改进其产品并将其推向全球组织所需的资金。凭借遍布全球的办事处，您可以在当地找到官方支持，针对您使用MongoDB的特定需求，包括定期健康检查、售前架构和部署建议以及专家咨询服务，当然，所有这些都需要付出不小的代价。如果您正在进行第一个重大项目，这些建议可能非常宝贵。例如，它可以帮助您发现应用最佳实践和避免常见陷阱的方法。

![](img/2afea990c282e97644b1fafcb6223852_273_0.png)

作为首席销售工程师，我知道早期咨询建议有多宝贵。您一年可能只需要20天的咨询服务，但这有助于确保项目成功。上线几个月后进行健康检查也是个好主意，因为对系统大小需求的估计从来不会完全匹配实际预测使用的规模或使用量的增长。因此，最好在早期对一些部署后的设置进行微调，以便适当调整数据库。为此，专家建议是最好的——所以购买一些咨询天数。

文档NoSQL数据库领域现在已进入黄金时期。随着IBM收购Cloudant和Microsoft从零开始构建DocumentDB，很明显，这些类型的数据库是NoSQL技术最有价值的应用。

随着IBM和微软等大厂以及拥有NoSQL键值存储的Oracle的加入，竞争将开始变得激烈。市场不再是充满初创公司争夺前沿客户的不成熟市场。

有助于降低开发和管理成本的企业功能和丰富功能将变得越来越重要，安全性、数据持久性、一致性和系统监控也是如此。

MongoDB必须满足为其提供资金的投资集团的期望。看看MongoDB如何应对来自IBM Cloudant和尤其是微软DocumentDB的竞争将很有趣。DocumentDB似乎旨在提供比MongoDB多一点点的功能，但当然是以商业软件的价格。

不过，目前MongoDB作为领先的文档NoSQL数据库供应商的地位，连同本书这一部分讨论的其他供应商，是有保障的。凭借庞大的安装基础、在私有云中安装的能力以及市场上众多经验丰富的开发人员，MongoDB在一段时间内很难被微软超越。

# 第V部分

## 图数据库和三元存储

### 在本部分中 . . .

- 应用标准。
- 管理元数据。
- 访问非结构化信息。
- 考察三元存储和图数据库产品。
- 访问 www.dummies.com/extras/nosql 获取精彩的Dummies在线内容。

## 三元存储和图数据库的常见功能

### 本章内容

- 三元组和四元组的架构设计
- 应用标准
- 管理本体

我想在本章开始时提出一个问题：“您为什么需要三元存储或图数据库？”您真的需要一个互连数据的网络吗，还是可以简单地为数据打标签，并根据共享相同标签的记录推断关系？

如果您确实有一组复杂的互连数据，那么您需要决定需要什么查询功能来支持您的应用程序。您是在查询数据，还是试图在数学上分析图本身？

为了获得您所需的事实或断言，您是手动添加它们，从另一个系统导入它们，还是通过称为_推理_的逻辑规则来确定它们？这里所说的推理是指，如果Luke是Anakin的儿子，而Anakin的母亲名叫Shmi，那么您可以推断Luke的祖母是Shmi。

您为工作选择的工具——无论是带有元数据支持的简单文档存储、三元存储还是图数据库——都将取决于您对上述问题的回答。

在本章中，我将讨论图数据库和三元存储的基本模型、它们之间的区别，以及您可能考虑使用它们的原因。





## 关于图存储或三元存储的决策

我在本书中刻意区分了图存储和三元存储这两个术语。原因很简单。虽然底层结构相同，但对它们进行的分析截然不同。

这种差异意味着图存储和三元存储必然在架构上有所不同。未来，它们可能会共享共同的基础，但目前尚未解决跨多台机器分布图的所有架构问题。

### 三元查询

三元存储管理单个断言。在大多数用例中，你可以简单地将断言视为“事实”。这些断言描述主体的属性以及主体之间的关系。数据模型由许多简单的主语 – 谓语 – 宾语三元组组成，如图 19-1 所示。

![](img/2afea990c282e97644b1fafcb6223852_277_0.png)

这种主语 – 谓语 – 宾语三元组允许构建复杂的断言网络，称为图。一个三元组可以描述主体的类型，另一个描述其所属的整数属性，还有一个描述与另一个主体的关系。

图 19-2 显示了主体及其关系的简单图，但没有每个主体的属性。你可以看到，每个关系和类型都是使用特定词汇表描述的。每个词汇表称为本体。

每个本体描述一组类型，可能带有继承关系以及与其他本体中其他类型的“同等”关系。这些本体使用相同的三元数据模型在由资源描述框架（RDF）语句组成的文档中进行描述。

在图论中，这些主体称为顶点，每个关系称为边。在图中，顶点和边都可以具有描述它们的属性。

图 19-2：显示跨四个不同本体的断言的简单图。

![](img/2afea990c282e97644b1fafcb6223852_278_0.png)

每个图存储都是三元存储，因为两者共享相同的概念。然而，并非每个三元存储都是图存储，因为每种存储可以处理的查询不同。

三元存储通常用于回答关于事实的查询。清单 19-1 显示了一个简单的查询（基于图 19-2 中的图），用于返回类型为 person 的前十个主体的所有事实。

### 清单 19-1：简单的 SPARQL 查询

```
SELECT ?s ?p ?o WHERE {
  ?s rdf:type :person .
  ?s ?p ?o .
} LIMIT 10
```

在更复杂的示例中，你可能会查找通过图中多个关系与其他主体相关的主体，如清单 19-2 所示。

### 清单 19-2：复杂的 SPARQL 查询

```
SELECT ?a WHERE {
  ?a rdf:type :person .
  ?a :knows ?a2 .
  ?a2 rdf:type :person .
  ?a2 :likes :cheese .
} LIMIT 10
```

在清单 19-2 中，你查找的不是直接相关的主体，而是通过图中另一个顶点或关系隔离一个跳（即查询与另一个对象相关的对象）的主体。在清单 19-2 中，你要求列出前十个认识喜欢吃奶酪的人的人。

这些 SPARQL 查询示例有一个共同点：它们将三元组列表作为操作结果返回。它们是对数据本身的查询，而不是关于主体之间关系状态、图的大小或图中主体之间分离程度的查询。

## 图查询

图存储还提供发现关系信息的功能，并且也关注顶点之间的数学关系。

通常，你在三元存储中找不到这些图操作：

- **最短路径**：查找两个顶点之间的最小跳数以及所选路径。
- **所有路径**：查找两个顶点之间的所有路径。
- **亲近度**：给定一组顶点，返回它们在图中匹配的紧密程度。
- **中介度**：给定一组顶点，返回它们在图中相距多远。
- **子图**：要么查找满足给定约束的图的一部分，要么返回命名图是否包含指定的部分图。

这些算法在数学上比仅返回一组事实要难满足得多。这是因为这些算法可能从数据库中的第一个对象开始，以不可预测的深度遍历图。

另一方面，三元查询始终受其查询内深度的限制，并在查询本身指定的已知顶点集合上操作。

## 描述关系

图存储还允许使用属性来描述其关系（或边）。三元存储中的 RDF 不支持此约定。相反，你创建一个特殊主体来表示关系本身，并将属性添加到这个中间主体。

此过程确实会导致更复杂的查询，但可以使用清单 19-2 中所示的查询样式来处理。

## 做出决策

图和三元存储数据模型之间的差异导致架构上的巨大差异。由于图查询中可能存在的跳数，图存储通常要求将所有数据保存在单个服务器上，以便快速执行查询。

另一方面，三元存储可以像其他 NoSQL 数据库一样分布其数据，并使用专用的三元索引，使分布式查询可以在集群中的服务器之间分布。

![](img/2afea990c282e97644b1fafcb6223852_281_0.png)

未来，可能可以在保持速度的同时分布图存储——通过检测与其他图一起存储的完全独立的图，并将它们分离到不同的服务器上。或者，你可以使用图分析来查找最近相关的顶点，并将它们存储在同一服务器上彼此附近，从而最大限度地减少跨服务器关系的数量，进而减少所需的查询。

你选择三元存储还是图存储，不是你偏好哪种架构的问题，而是你偏好哪种类型的查询的问题。

大多数数据模型使用三元组来提供与模式无关的 NoSQL 文档模型中建模关系的相同灵活性。它们基本上是模式无关的关系：你可以自由添加、删除和编辑它们，而无需事先告知数据库你将添加的特定关系类型。

三元存储关注存储和检索数据，而不是返回关于主体本身互连性的复杂指标或统计信息。

三元存储还基于开放的 RDF 标准集和 SPARQL 查询语言构建。图存储各自拥有自己的术语、略有不同的数据模型和查询操作。

如果你需要查询关于图结构的信息，则选择图存储。如果你只需要查询图中主体的信息，则选择三元存储。

从这一点开始，除非另有说明，我使用三元存储一词来指代三元存储和图存储。

## 关于三元组或四元组的决策

主语 – 谓语 – 宾语数据模型非常灵活。它允许你描述单个断言。

然而，在某些情况下，主语 – 谓语 – 宾语模型过于简单，通常是因为你的断言只有在特定上下文中才有意义。例如，在描述一个医学试验中的特定患者与另一个试验中的患者时，或者你可能正在描述一个人在两个不同社交群体中的状态。

幸运的是，你可以轻松地在三元存储中建模上下文。三元存储具有命名图的概念。你不需要简单地将所有断言全局添加，而是将它们添加到图的命名部分。

你可以使用此图名称将查询限制为特定的信息子集。这样，你就不需要更改底层本体或使用的数据模型来支持上下文概念。

在前面的示例中，你可以为每个医学试验或每个社交群体使用不同的命名图。如果你在查询中指定命名图，则限制查询的上下文。如果你不指定命名图，则会对所有数据进行查询。

请注意，每个三元组只能存储在一个命名图中。这意味着你必须仔细选择用作上下文和图名称的内容。如果不这样做，你可能会发现自己处于需要为单个三元组集使用两个上下文的情况。

在某些 NoSQL 数据库中实现图名称的方式意味着三元组存储在文档中，并且文档可以链接到多个集合。在这些系统中，集合名称与图名称同义。这允许更多灵活性，即使与 W3C 规范相比这有点“调皮”。如果你需要，MarkLogic Server 提供此功能。

通过为特定应用程序中的所有三元组创建数据库，在跨它们查询时，你自动表示它们都有价值。因此，在大多数情况下，你不需要上下文。在这种情况下，你可以忽略数据的上下文，只需继续以三元组而非四元组的方式思考。

如果你需要上下文概念，并且可以向主体添加属性而不会使查询复杂化或更改本体，那么请这样做，因为这种方法更灵活。

如果你绝对需要在不在本体之外添加自己的属性的情况下使用上下文，那么使用图名称作为上下文将为你提供所需的四元组。

## 存储 RDF

处理三元组时需要熟悉的第一个标准是资源描述框架（RDF）。该标准描述了 RDF 数据模型的组件，包括主语、谓语、宾语以及它们的描述方式。

该标准非常庞大，过于复杂，无法在本书中详细介绍。我找到的最佳参考书是 *面向工作本体学家的语义网*，第二版，Dean Allemang 和 James Hendler 著，Morgan Kaufmann 出版。本书讨论了应用和建模 RDF 解决方案的实用方法。





## 应用标准

蒂姆·伯纳斯-李爵士在万维网联盟（W3C）身边有很多才华横溢的人与他合作。这些人喜欢根据学者和行业的反馈来制定标准。应用开放标准可以让像你们这样的组织找到更广泛的、拥有可迁移技能并能将其应用于项目的人才。这种人才比精通专有方法的人才更容易找到。

专有软件与开放软件、专有标准与开放标准之间存在差异：

- 专有（商业）软件可以支持开放标准。
- 开源软件可以发明自己的数据模型和查询语言，且不支持开放标准。

在决定软件的总拥有成本时，请务必不要混淆这两者。

以下是几个关键 RDF 概念，它们在本体论工作手册中有详细说明：

- **URI**：主语或谓语的唯一标识符。
- **命名空间**：命名空间允许对本体论中的对象进行打包。命名空间允许您混合内部 RDF 构造和第三方本体论。
- **RDF 类型**：用于断言主语是特定类型的实例。不等同于类。RDF 支持 RDF 类型之间的继承，包括跨本体论的继承。
- **主语**：您正在描述的实体——例如，物理实体（人、地点）或概念实体（会议、事件）。采用 URI 形式。
- **谓语**：主语和宾语之间的边或关系。采用 URI 形式。
- **宾语**：在描述主语之间的关系时，可以是另一个主语 URI；也可以是内在属性值，例如整数年龄或字符串名称。

RDF 与其他规范的一个关键区别在于，RDF 数据有多种表达格式，而不仅仅是单一语言。常见语言包括 N-Triples、Turtle 和 RDF/XML。

您选择哪种格式取决于您使用的工具。一个理解一种格式中 RDF 的人应该能够轻松掌握另一种格式，无需正式再培训。

除了 RDF，生态系统中还有其他相关标准。以下是您需要熟悉的标准：

- SPARQL：语义查询语言。三元存储中的 SQL 等价物。还能构造新的三元组并作为结果集返回。（投影的一个示例。）
- RDF Schema（即 RDFS）：RDFS 有助于定义特定架构允许的有效语句。
- OWL（Web 本体语言）：有时被称为 RDFS+。OWL 的一个子集通常用于补充 RDF Schema 定义。
- SKOS（简单知识组织系统）：W3C 标准建议，描述使用 RDF 来管理受控词汇表、同义词典、分类法和民间分类法。

这些规范允许您不仅定义数据库中的数据，还能定义数据中的结构及其组织方式。

您可以通过使用单一 RDF 序列化（如 N-Triples）并利用 SPARQL 查询数据库包含的信息来使用三元存储。不过，在设计与外部世界共享的本体论时，了解这些其他规范也是件好事。

## 使用 SPARQL 进行查询

SPARQL 是一个递归缩写，代表 SPARQL 协议和 RDF 查询语言。SPARQL 使用 Turtle 语言的一个变体，为存储 RDF 信息的数据库提供查询机制。

SPARQL 提供多种操作模式：

- Select：从三元存储返回一组匹配的三元组
- Ask：返回查询是否匹配一组三元组
- Construct：基于三元存储中的数据创建新的三元组（类似于投影）

这些操作可以使用 WHERE 子句限制在数据库的部分区域内。

如清单 19-1 所示，select 语句可以非常简单。清单 19-1 中的示例返回数据库中与给定表达式匹配的所有三元组。

您可以构建更复杂的查询，以查找跨图中关系匹配查询的特定主语，如清单 19-2 所示。

### 使用 SPARQL 1.1

对 SPARQL 标准的更新现在非常普遍，通常希望实现三元存储的人会请求 SPARQL 标准的 1.1 版本。

1.1 版本提供“按分组”结构机制，并允许对三元组执行聚合函数。

清单 19-3 同时展示了聚合函数（AVG 用于平均值）和 GROUP BY 子句。此查询返回从网站订购的每种产品的购买者平均年龄。

### 清单 19-3：产品购买者平均年龄查询和结果

```
SELECT (AVG(?age) As ?Averageage) WHERE {
?product :id ?id .
?product :title ?title .
?order rdf:type :order .
?order :has_item ?product .
?order :owner ?owner .
?owner :age ?age .
}
GROUP BY ?title
```

SPARQL 1.1 还提供 HAVING 关键字，它的作用类似于过滤子句，但它作用于 SELECT 子句中指定的聚合结果，而不是 WHERE 子句中的绑定变量。

### 修改命名图

一个常被忽视的规范是 W3C SPARQL 1.1 图存储协议。这是一个单一的 Web 地址（称为 HTTP 端点——HTTP 是超文本传输协议，即驱动 Web 的协议），允许客户端在三元存储中创建、修改、获取和删除命名图。

这是一个简单的规范，使用起来可能比更复杂的 SPARQL 1.1 更新机制更容易。图存储协议易于使用，因为您可以采用任何 Turtle RDF 文件，并使用简单的 Web 请求来创建图，或向现有图添加新数据。

SPARQL 1.1 更新是 SPARQL 的一种变体，允许在命名图中插入和删除三元组。它还通过 DROP 操作提供图删除，以及复制、加载、移动和添加操作。

## 管理三元存储结构

三元存储通过允许不同系统使用相同的数据模型来描述事物，提供了极大的灵活性。但这也付出了代价：允许人们以非常开放和灵活的方式描述事物！

RDF Schema（RDFS）、OWL 和 SKOS 允许开发人员使用熟悉的 RDF 机制来描述这些结构如何相互关联以及与现有关系和值的关系。

### 描述您的本体论

本体论是 RDF 存储中的语义模型。单个存储可以包含跨多个本体论的信息。事实上，您可以使用两个本体论来描述同一主题的不同方面。

描述 RDF 本体论中结构的主要工具是 RDF Schema 语言（RDFS）。清单 19-4 说明了一个简单的 RDF Schema 示例。

```
Listing 19-4: Some Assertions
:title rdfs:domain:product .
:service rdfs:subClassOf :product .
:period rdfs:domain :service .
:foodstuff rdfs:subClassOf :product .
:expiry rdfs:domain :foodstuff .
```

清单 19-5 展示了 RDF Schema 在实践中的使用方式。

```
Listing 19-5: Triples Within This RDF Schema
:SoftwareSupport rdf:type :service .
:SoftwareSupport :period "12 months" .
:SoftwareSupport :title "Software Support" .
:Camembert rdf:type :foodstuff .
:Camembert :title "Camembert Cheese" .
:Camembert :expiry "2014-12-24"^^xs:date .
```

前面的架构意味着以下内容：

- 软件支持是一种产品。
- 坎贝尔奶酪是一种产品。
- 两者都在产品域中拥有标题，而不是在服务或食品域中。

三元组内的关系是有方向的，因此语义 Web 行业经常提及有向图。关系是从一个主语到一个宾语。在许多情况下，存在相反的情况，例如：

- fatherOf（或 motherOf）和 sonOf
- purchased 和 owns
- ordered 和 customer

Web 本体语言 OWL 为 RDF Schema 提供了扩展，有助于建模更复杂的场景，包括清单 19-6 中的场景。

### 清单 19-6：OWL inverseOf 属性的简单用法

```
:person rdf:type owl:Class .
:fatherOf rdf:type owl:ObjectProperty ;
    rdfs:domain :person;
    rdfs:range :person .
owl:inverseOf :sonOf .
:sonOf rdf:type owl:ObjectProperty ;
    rdfs:domain :person;
    rdfs:range :person .
owl:inverseOf :fatherOf .
```

如您在清单 19-6 中所见，inverseOf 谓语可用于指定关系彼此相反。这使得存在一种关系可以推断另一种关系在相反方向上也存在。

当然，还有许多更复杂的示例可供参考。您可能立刻就能想到应用此概念的其他方式。

> 我个人最喜欢的推理用途是缩短查询中的路径。根据前面的三元组，您知道 Adam 有一个订单，该订单包含多个项目，而项目具有类型。因此，您可以推断出一个事实：Adam 对数据库感兴趣。能够推断出此事实可以大大简化未来的查询。它允许偏好引擎在不知道订购系统在数据库中如何结构化的情况下使用数据。





## 提升你的词汇表与 SKOS

使用三元存储时的一个常见需求是定义概念以及对象如何归入这些概念。示例包括

- 图书馆中的图书分类
- 英语中的等效术语
- 使用相关术语扩大或缩小概念的焦点

SKOS 用于定义词汇表，以描述上述场景的数据建模需求。

概念是 SKOS 的核心类型。概念可以有首选标签和备选标签。标签提供人类可读的描述。概念还可以有各种其他属性，包括关于概念范围的注释。这为本体论用户提供了关于如何使用概念的澄清。

概念还可以与更窄或更广的概念建立关系。概念还可以将关系描述为近似匹配或精确匹配。

### 清单 19-7：用于描述客户关系的 SKOS 词汇表

```
amazon:primecustomer a skos:concept ;
skos:prefLabel "Amazon Prime Customer"@en ;
skos:broader amazon:customer .
amazon:customer a skos:concept ;
skos:prefLabel "Amazon Customer"@en ;
skos:broader :customer ;
skos:narrower amazon:primecustomer .
```

SKOS 提供了一种可Web链接的机制来描述同义词库、分类法、民间分类法和受控词汇表。这可以提供一种非常有价值的数据建模技术。

特别是，SKOS 为驱动下拉列表和分层导航用户界面组件提供了一种绝佳的方式。因此，当你需要一种通用的、跨平台的方式来定义共享词汇表时，请考虑 SKOS，尤其是当生成的数据最终存储在三元存储中时。

## 描述数据来源

在日常使用数据库时，你可能会随意创建、更新和删除数据。在本书中，你将了解如何从不同来源收集信息并将所有信息存储在一起，使用文档或语义机制来创建新内容或推断事实。

在较大的系统或长期使用的系统中，你可能会得到非常复杂的相互关联的信息片段。你可能会收到一条无害的推文，显示某人可能引起警察的兴趣。然后六个月后，在检查了大量其他数据后，决定应该突袭此人的房子。

你如何证明你收到的信息和事件链、你所做的评估以及所做出的决定，对于采取此行动是合理且有道理的？

同样，记录，尤其是面向文档的 NoSQL 数据库中保存的文档，通常由同一组织中的人员更改。在处理 Wiki 等分布式系统时，这种情况更为普遍。你如何描述内容随时间经历的变更、是谁更改的以及原因？这种文档被称为数据来源。

你可以发明多种方式来描述这些活动。然而，一种基于 RDF 的绝佳标准已经出现，用于描述数据随时间的此类变化。

W3C（是的，又是那些人！）PROV 本体论（PROV-O）提供了一种方式来描述文档、文档的版本、变更、负责人员，甚至用于进行更改的软件或机制！

PROV-O 描述了一些核心类：

- prov:Entity：正在被创建、更改或用作输入的主体
- prov:Activity：修改实体的过程
- prov:Agent：在实体上执行活动的人员或进程

这三个核心类可用于描述一系列对内容的操作和变更。它们可以构成系统的基础，帮助证明在数据更新或操作链中正在遵循治理。

PROV-O 包含许多属性和关系。本书没有空间描述所有内容，我这双疲惫的老手也无法全部输入！但以下是我想简要提及的一些选择：

- wasGeneratedBy：指示哪个代理生成了特定实体
- wasDerivedFrom：显示版本链或数据被整合的位置
- startedAtTime, endedAtTime：提供活动执行方式的信息
- actedOnBehalfOf：允许进程代理指示，例如，它正在为哪个人类代理运行；还用于确定在另一人请求下执行操作的情况

无论你的需求是跟踪记录的修改还是描述操作，你都可以使用 PROV-O 作为符合标准的基础，来管理组织中数据变更记录。

PROV-O 是一组标准，包括可以使用 PROV-O 数据针对三元存储创建和运行的验证器服务。如果你需要存储关于 NoSQL 数据库中保存的信息变更的数据，这个标准非常值得熟悉。

## 企业中的三元存储

### 本章内容

- 照顾你的数据
- 管理关于数据的事实以及源数据本身

与任何其他类型的数据库系统一样，有组织和设置三元存储的最佳实践，以确保一致且可靠的服务。然而，三元存储和图存储之间存在差异。也就是说，三元存储和图存储的设计采用了两种不同的架构方法。这两种方法是由于不同类型的查询——图形范围分析函数和列出记录（主体）及其匹配某些标准的属性。这些差异导致了与确保数据持久性、支持关联服务的高可用性以及提供灾难恢复相关的权衡。

在本章中，我讨论了在三元存储和图存储之间保持数据一致视图的问题。我还谈到了一个常见的企业用例：使用三元存储来存储由其他系统管理的数据的事实及其之间的关系。

### 确保数据完整性

大多数企业期望数据库能够保存其数据，并在正常操作中保护其免受损坏。这可以通过服务器端功能或客户端驱动程序中的设置来实现。无论采用哪种方法，最终目标都是存储最新数据的多个副本，确保即使丢失一个副本，数据仍然安全且可访问。

### 启用 ACID 合规性

本书中介绍的许多三元和图数据库都是 ACID 合规的。我在第 2 章中讨论了这一点。作为提醒，ACID 合规性意味着数据库必须保证以下几点：

- **原子性：** 每个更改或一组更改作为一个单元发生。在事务中，要么应用所有更改，要么放弃所有更改（即发生 *回滚*，数据库恢复到其先前状态）。
- **一致性：** 数据库从一个一致状态移动到另一个一致状态。一旦添加数据，后续请求将收到数据的视图。
- **隔离性：** 每个事务与同时运行的其他事务独立，因此理想情况下，每个事务可以一个接一个地调用并获得相同的结果。这种安排称为 *完全可串行化*。
- **持久性：** 一旦数据确认已保存，就保证不会丢失。

这些属性对于任务关键型系统非常重要，因为你需要对数据安全性和一致性提供绝对保证。在某些情况下，放宽这些规则完全没问题。一个很好的例子是推文对某些人立即显示，但对其他人则有几秒钟的延迟。

对于高度互连的系统，其中数据依赖于其他数据，或形成复杂关系，ACID 合规性是必需的。这是因为三元存储中所有主体的不可预测的相互依赖性。

![](img/2afea990c282e97644b1fafcb6223852_293_0.png)

图存储通常仅在其主服务器上保证 ACID 属性。由于涉及复杂的数学，图存储通常不进行 *分片* —— 即，它们不将部分数据存储在不同的服务器上。我在第 15 章中讨论了分片对其他 NoSQL 数据库的优势，但在接下来的内容中，我将从一致性和跨记录查询吞吐量的角度讨论分片。

将所有数据放在一台服务器上，对于涉及的数学来说要快得多。实际上，这意味着你有两台或更多大型服务器，如下所述：

- **所有客户端仅与第一台服务器通信，我将称其为 *主服务器*。** 因此，该数据库可以轻松提供 ACID 保证。





不过，对于服务器的副本(s) 来说，复制可能会异步传输数据更改，而不是在同一事务边界内进行。这在其他 NoSQL 数据库和关系型数据库中是正常的，但通常仅发生在不同数据中心的两个独立集群之间，而不是同一集群中的两个服务器之间。

图存储会在同一数据中心内，异步传输主库和副本(s) 之间的更改。因此，尽管 Neo4j 和 AllegroGraph 等图存储在技术上符合 ACID 标准，但它们无法保证本书中涵盖的其他 NoSQL 数据库所具备的同站点一致性。这是因为构建三元存储或图存储有两种方法。

更好的选择是根据你需要的查询功能，选择图存储或三元存储方法。

- 整个数据库使用单台服务器：服务器成本高。其他服务器充当灾难恢复或延迟读取副本。不过，你可以获得非常快速的图分析算法。
- 多服务器、分片数据库：服务器成本较低。其他服务器是部分数据的主库，也是集群中其他服务器的高可用副本。此选项会产生较慢、复杂的图分析函数，但你仍然可以像在单台服务器上一样，对单个记录执行快速的 SPARQL 风格三元查询。

![](img/2afea990c282e97644b1fafcb6223852_294_0.png)

在异步、最终一致的副本中，故障发生后，部分保存的数据可能无法在副本上使用。

## 分片与复制以实现高可用性

提供高可用性的最简单方法是将一台服务器上保存的数据复制到另一台服务器。在事务边界内这样做意味着，如果主库在保存数据后的下一个 CPU 周期中故障，其副本上也能保证使用这些数据。

这是符合 ACID 标准的 NoSQL 数据库通常采用的方法。与其让这些副本服务器闲置，不如让每个服务器也成为整个三元存储中不同部分的主库。

因此，如果一台服务器宕机，另一台服务器可以接管第一台服务器的分片（分区），服务可以不间断地继续。这被称为高可用服务，也是 MarkLogic Server 和 OrientDB 采用的方法。

## 用于灾难恢复的复制

另一种更简单的实现方式是，使每个副本相对于其对主库数据的视图最终一致。如果主库宕机，你可能会失去对一小部分数据的访问，但整体服务仍然高度可用。

如果你能接受这种程度的不一致性，那么 ArangoDB（由 Franz, Inc. 开发）可能是 MarkLogic Server 和 OrientDB 的一个良好开源替代方案。ArangoDB 正在努力提供完全一致的副本，但尚未完全实现。

图存储在同一数据中心内提供的复制方法，以及前面提到的三元存储在数据中心之间提供的复制方法，都是数据的最终一致完整副本。

MarkLogic Server、OrientDB 和 ArangoDB 的辅助集群与其主集群最终一致。这种权衡在全球分布的所有类型数据库中都很常见。

Neo4j 和 AllegroGraph 的主集群也在同一站点的服务器之间采用此方法。它们的主服务器保存整个数据库，同一站点上的副本服务器会定期但异步地接收更改更新。

除了将主库复制到本地副本外，还应考虑将数据复制到远程副本，以防主数据中心因网络或电力中断而脱机。

## 使用三元存储文档

一种新兴模式是文档 NoSQL 数据库集成三元存储功能。这很合理。文档 NoSQL 数据库通常提供

- 在单个文档中存储多个元素/属性的能力
- 用于一组文档的集合概念
- 在其内容中的结构上创建专用索引的能力
- 将不同查询术语连接在一起以满足匹配文档请求的能力

你可以将这些属性映射到其等效的三元存储功能。专用索引用于确保三元存储特定的查询功能速度快。这些数据库随后只需采用 RDF 和 SPARQL 开放标准，即可对外部充当三元存储。

此外，文档 NoSQL 数据库不支持文档之间的关系。通过将三元存储技术应用于这些数据库，你可以将文档表示为主体（显式或隐式），并使用三元来描述它们、它们的元数据、关系和来源。

![](img/2afea990c282e97644b1fafcb6223852_296_0.png)

其中一些数据库，例如 OrientDB，还能够使用三元来描述文档内的包含关系。因此，你可以请求一个合并的文档（例如一本书），它在查询时由许多相关文档（章节、图像等）创建而成。

根据你对三元存储采用的方法，此功能以两种方式提供：

- 使用文档作为主体/顶点和关系/边的表示（ArangoDB）。
- 使用文档作为许多三元的容器（OrientDB、MarkLogic Server）。

Neo4j 和 AllegroGraph 不提供此功能，因为它们仅专注于处理图存储。

有关此混合方法（包括其他功能）的更多信息，请参阅本书的第 VII 部分。

### 描述文档

本部分（第 V 部分）中提到的一些数据库，例如 OrientDB 和 ArangoDB，不支持存储文档本身之外的文档元数据。

通过为文档创建主体类型，你可以将文档元数据功能移植到这些数据库中。此主体类型可以保存文档的 ID 字段，并为每个所需的元数据项设置谓语和对象。

![](img/2afea990c282e97644b1fafcb6223852_296_1.png)

你可以通过使用数据库自身 API 中的自定义 API 入口点，或者构建在文档保存和提取时执行的专用数据库触发器，来自动构建此额外元数据。或者，你可以通过应用程序中的额外 API 调用相应地添加此元数据。

## 合并查询

一旦你开始在文档世界和语义世界之间实现这种关联方法，你可能会遇到需要执行合并查询的情况。

使用合并查询时，你会同时查询文档和三元存储，以回答与数据库中所有信息相关的问题。

合并查询可能是文档来源查询，例如你想要返回特定集合中所有具有特定值的“genre”字段，并且也是由名为“Big Data Recordings, Inc.”的语义描述组织添加的所有文档。

另一种可能性是，你存储的文档是经过语义提取和丰富的文本。（有关此过程的更多信息，请参阅第 IV 部分。）这意味着文档中的文本已被分析，你从中提取了例如人名、地名、组织名称以及它们之间的关系。

如果此文档发生更改，语义数据也会随之更改。在这种情况下，你希望能够替换从文档中提取并存储在三元存储中的信息集。有两种机制可以做到这一点：

- 使用命名图。使用文档 ID 或其变体作为图的名称，并将所有提取的三元存储在该图中，这样可以轻松整体更新提取的元数据。此过程适用于所有三元存储。

命名图的优点是它适用于各种三元存储实现。缺点是你必须手动创建服务器端代码，分别针对三元存储和文档存储执行查询，以解决复杂的文档来源查询。

- 将三元存储在其提取来源的文档中。如果你的文档结构支持嵌入不同命名空间的信息（例如 MarkLogic Server），你可以将三元的 XML 表示形式存储在文档内的一个元素中。

此方法的优势在于将所有所需索引链接到同一文档 ID（MarkLogic Server 将其称为 URI）。MarkLogic Server 内置了搜索引擎，支持全文、范围（小于、大于）查询，以及语义（SPARQL）查询。





这意味着你可以构建一个 MarkLogic Server Search API 查询，在一次索引命中（称为搜索索引解析）中即可回答整个查询。无论需要什么本体论或文档搜索查询，此方法均适用。它只是同一文档中不同类型的索引。

AllegroGraph 图存储产品采用了一种不同的方法，将文档 NoSQL 数据库与图存储关联。它提供了一个 API 来集成到 MongoDB 文档存储。这允许你使用 SPARQL 查找与 SPARQL 查询匹配且与 MongoDB 查询匹配的文档相关的主题，这是通过使用标准 SPARQL 查询和 AllegroGraph 自己的自定义 MongoDB 链接函数实现的。

## 三元存储用例

- 本章内容
- 处理非结构化信息
- 重建流程
- 应用归纳逻辑
- 建立社会关系

语义学、三元组和图为许多具有数据库背景的人提供了一个全新的世界，这对他们来说很陌生。这使得它非常令人兴奋！

你首先需要获取构建图所需的数据，可以从发布链接开放数据（LOD）的网站上找到，也可以从自己的内容中提取。LOD 网站的两个示例是 dbpedia（http://dbpedia.org），它提供语义建模的 Wikipedia 数据集，以及 geonames（http://geonames.org），它提供地点、国家和地理空间坐标的目录。

随后，你可能需要跟踪发现此信息的位置、获取方式以及信息随时间的变化。这种来源信息在法律和国防行业中可能至关重要。

也许你需要将从自己组织数据中添加的所有新三元组与其他系统和来源的参考信息合并。有几种可用技术可以帮助你完成这项任务。例如，你可以从导入的 Geonames 数据中为地点添加额外属性，或者可以创建地点的自己的子类，例如主题公园，并描述该位置。

然后，你需要使用存储的信息来支持回答可能很难的问题。因为社交图是复杂图模型最广泛的示例，在本章中，我花了一些时间讨论三元存储中人与其他主题之间的链接，以及存储此类数据的三元存储可以处理的查询类型。

在本章中，我还从现有数据中提取事实，使用第三方来源的其他事实，并使用语义数据来存储记录随时间变化的审计跟踪。

## 提取语义事实

语义事实正式称为断言。对于大多数用例，使用“事实”这一术语是一个更容易想象的心智模型，因此我全文使用“事实”这一术语。断言是一个由主语 – 谓语 – 宾语组成的单个三元组。这可以是“Adam 是一个人”或“Adam 33 岁”。

所有数据库软件都可以轻松处理像这些事实这样的结构化信息。这些数据实际上是字段及其值的列表，如我在第 19 章中讨论的那样。但是，非结构化文本对计算机，甚至对人类来说，都非常难以处理。

全文本索引和近似搜索在一定程度上可以帮助你。例如，近似搜索会显示包含匹配术语的文档，你可以通过使用近似搜索限制（例如 NEAR 查询）来推断文档内文本之间的关系（例如，“Adam NEAR/3 age”表示搜索“Adam”在“Age”三个单词以内被提及的位置）。但是，要做任何有用的事情，你需要一种更全面的方法。

在本节中，我描述了如何分析非结构化内容中的文本以提取语义事实，以便你可以使用语义技术对从文本文档中提取的信息提供丰富的查询。

## 使用主语提取上下文

自然语言处理（NLP）是查看单词、短语和句子并识别不仅事物（人、地点、组织等等）而且它们关系的过程。

你可以将此信息存储为主语、属性和关系——就像在三元存储中所做的那样。有几种软件可用来帮助你做到这一点。以下是最流行的几种：

- OpenCalais：一个开源语义提取工具
- Smartlogic Semaphore Server：一种商业实体提取和丰富工具，也可以生成三元组
- TEMIS Luxid：另一种常见的商业实体提取和丰富工具

所有这些工具都提供带有实体丰富（添加关于这些事物的额外信息）的实体提取（识别事物）。它们还具有生成输出报告的功能。此报告可以是 RDF 或 XML 格式的语义断言列表（OpenCalais）。你还可以将这些事实放在单独的 RDF 文档中，或者可以在原始文档中内联标记文本。所有这些工具都生成 XML 和/或 RDF 输出。

然后，你可以将此输出存储在文档数据库或三元存储中，或者可以利用两者的混合体。这样做有助于进行准确的语义搜索。它还允许将非结构化文本中的信息与从其他地方摄入的其他语义事实相结合（例如，DBpedia，Wikipedia 的 RDF 版本；或 GeoNames，一个公共地理空间数据库，采用 RDF 格式）。

## 前向推理

*推理是获取一组断言并将其外推到其他断言的能力。你可以执行后向推理和前向推理。*

后向推理的一个示例是：如果 Leo 是 Adam 的儿子，而 Adam 是 Cliff 的儿子，那么你可以推断 Leo 是 Cliff 的孙子。你可以通过引用数据库中的其他内容来“证明”一个新事实。也就是说，为了推断新的三元组，你使用文本中先前可用的信息。

另一方面，前向推理是在分析所有现有信息后，推断所有可推断的事实，从而得出未来可能发生（或未来为真）的情况的过程。

前向推理通常在摄入时完成，这确实会导致性能变慢，但也意味着你不必在查询时完成这项工作。在这方面，前向推理的效果类似于其他 NoSQL 数据库的反规范化方法。

前向推理确实允许你构建相当复杂的存储和推断事实网络，用户可以将其用作有用的快捷方式。一个很好的示例是产品推荐——例如，“你可能喜欢产品 x，因为你喜欢产品 y，而其他喜欢产品 y 的人也喜欢产品 x。”

![](img/2afea990c282e97644b1fafcb6223852_302_0.png)

如果你不仔细创建推理规则，可能会陷入一种情况：推理失控，创建了数十亿个实际上可能不准确的三元组！这可能导致三元组摄入中止、性能不佳或存储的重大浪费。这种增殖可能是由推理规则冲突引起的。一个示例是，如果你推断所有带有名称的对象都是人，但实际上发现许多汽车和宠物都有名称。你将会生成大量错误的三元组，声称所有这些汽车和宠物都是人！

## 跟踪来源

能够证明某项决策是基于某组事实而做出的，或者某个流程是因为某组事实而被遵循的，这是一项艰巨的工作。通常需要花费数周或数月时间来翻阅内容，以发现谁在什么时候知道了什么，以及事情为何会如此发生。

但是，三元存储存储断言以便以后可以查询。图存储更进一步，允许你获取一个子图并询问存储的其他匹配图。

来源查询的一个示例是发现金融市场中的串通。如果你看到两家投资银行的交易员在公司市场事件之前相互沟通的模式，那么你可能会看到欺诈模式。

这些模式可以建模为相互关联的人、组织、活动以及其他语义关系（例如“Adam 给骗子 Freddie 打电话”）的图。

## 随时间审计数据更改

万维网联盟（W3C）在 PROV 本体论（PROV-O）旗下制定了一套标准，用于跟踪数据更改。

为反映报告所基于的数据，报告会随之增加。

本体论支持多种主题类型，包括人、组织、计算机程序、活动和实体（通常用作输入或输出的内容）。

随后，这些信息可用于制定行动计划。在突袭之前，警方风险评估和威胁分析以及逮捕计划可以基于这些信息。

例如，随着警方随时间接收报告，可以更新分析。每个变化都会被描述，来源列表

通过使用警方报告分析的输出以及对来源信息的语义查询，你可以证明遵循了适当的流程，以支持对“罪魁祸首”实体场所的突袭。





## 构建事实网络

你可以创建一个三元存储，利用他人的数据而非仅自己的数据来回答问题。资源描述框架（RDF）标准的制定正是为了允许构建这种互联数据网络。这种方法通常被称为语义网。

同时，开放数据发布运动也在兴起。这场运动促使政府、公共部门组织、研究机构和一些商业组织开放其信息，并授权其被重复使用。

结合开放数据发布、RDF 和 SPARQL 的概念，你可以创建链接开放数据（LOD），即在开放许可下发布的、引用其他网站上链接开放数据源的已发布数据。

BBC 的一篇新闻文章可能会提到一个与 GeoNames 地理数据集链接的地点。它还可能提到一个在 DBpedia 上有个人资料的人——DBpedia 是维基百科的 RDF 版本。

随着时间的推移，这些链接不断发展和变化，最终形成一个全球性的语义信息网络。这正是蒂姆·伯纳斯-李爵士关于互联数据网络的愿景的集大成之作，该网络可以由计算机导航，就像人类使用网络浏览器导航万维网一样。

### 利用开放数据

你可以找到许多优秀的数据集，范围从美国地质调查局（USGS）关于美国境内地点的数据，到每位患者的 Medicare 支出信息，甚至包括美国自 2007 年以来的新生儿姓名。

![](img/2afea990c282e97644b1fafcb6223852_304_0.png)

并非所有开放数据都按照 RDF 规范发布；因此，它们无法立即存储在三元存储中。例如：

- 在美国政府开放数据网站（https://www.data.gov）上的 108,606 个数据集中，只有 143 个提供 RDF 格式，而 13,087 个提供 XML 格式，6,149 个提供 JSON 格式，6,606 个提供 CSV 格式。
- 在 http://data.gov.uk（英国的 data.gov 对应网站）上，在 15,287 个已发布的数据集中，167 个提供 RDF 格式，265 个提供 XML 格式，3,186 个提供 CSV 格式，22 个提供 JSON 格式。

这些数据集中的许多都易于转换为 RDF 格式，但问题是你必须为每个遇到的数据集亲自想办法如何进行此转换。

目前，这些发布机制仅作为静态数据文件发布，而不是作为可以查询并在其他 RDF 数据存储中组合的 SPARQL 端点。你可以搜索数据集，但不能搜索数据集本身。希望随着开放数据发布的发展，未来这一情况会有所改变。

### 合并 GeoNames 数据

GeoNames 是一个涵盖广泛信息的地理信息数据库，包括

- 大洲、国家、县、城镇和行政边界
- 山脉、森林和溪流
- 公园
- 道路
- 农场
- 邮政编码
- 水下位置

所有这些信息均根据 Creative Commons Attribution 3.0 许可证授权。这意味着只要你明确注明创建者，就可以自由使用这些信息。

GeoNames 中的所有信息都链接到地球上的经纬度点，从而允许进行地理空间搜索和索引。

假设有一个提及某个城镇的文本文档。你可以将此文档链接到 GeoNames 中的该城镇，这样即使该文档没有明确包含国家名称，你也可以搜索某个国家中的所有文档！

GeoNames 中的地点还链接到其 DBpedia 条目（如果存在）。这是链接开放数据实际应用的一个实用示例。

### 合并 DBpedia 数据

DBpedia 包含维基百科中可用信息的语义提取。它是由志愿者创建的众包项目，并根据 Creative Commons Attribution-ShareAlike 3.0 许可证和自由文档许可证提供。

截至撰写本文时，DBpedia 提供了 458 万个实体的数据，包含 125 种语言中的 5.83 亿个事实！这是一个巨大的资源，使你能够提供上下文信息，帮助最终用户浏览信息。

这些信息可供下载，格式为 N-Triples 和 N-Quad。DBpedia 本体论的描述可在其网站（www.w3.org/2004/OWL）上以 Web Ontology Language（OWL）形式获取。

### 链接开放数据发布

一旦你将自己的数据与其他链接开放数据源链接起来，你可能希望发布自己的信息。你可以使用三元存储来实现这一点。如果你拥有受保护的内部信息，你可能希望将内部服务器上的特定命名图提取或复制到托管“已发布”信息的公共可访问服务器上。

你可以使用此发布服务器托管用于静态下载的平面文件 N-Triples。你也可以使用它为 Web 提供实时 SPARQL 查询端点，供其他人交互式查询并按需下载你的数据子集。

作为一种查询语言，SPARQL 允许你在查询时连接其他 SPARQL 端点中远程存储的信息。这是跨多个数据集执行临时查询的绝佳方式。以下是针对两个不同端点的 SPARQL 1.1 联合查询：

```
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
SELECT ?person ?interest ?known
WHERE
{
  SERVICE <http://people.example.org/sparql> {
    ?person foaf:name ?name .
    OPTIONAL {
      ?person foaf:interest ?interest .
      SERVICE <http://people2.example.org/sparql> {
        ?person foaf:knows ?known .
      }
    }
  }
}
```

你可以在 www.w3.org/TR/sparql11-federated-query/#optionalTwoServices 找到完整示例。SPARQL 1.1 联合查询文档是 W3C SPARQL 工作组的成果。

### 迁移 RDBMS 数据

在对 NoSQL 数据库执行实体丰富化时，通常会从关系数据库管理系统中提取参考信息。

同样，那些为 W3C 工作组做出贡献的聪明人已经为你考虑到了，他们通过一种名为 R2RML 的语言（即 RDB 到 RDF 映射语言）来实现。这使你能够定义转换，将关系模式转换为目标 RDF 本体论。R2RML 及相关标准可在此处找到：www.w3.org/2001/sw/rdb2rdf

不过，在某些情况下，你希望在执行数据重构或推理之前快速摄取信息。例如，你可能希望存储原始信息，以便在对数据进行重新加工之前对其断言 PROV-O 来源信息。

在这种情况下，你可以使用关系数据到 RDF 的直接映射。你可以在此处找有关此标准的详细信息：www.w3.org/TR/rdb-direct-mapping

在过去，我曾使用直接映射进行一个半开玩笑的演示，以说明将关系数据摄取到三元存储中以进行推理和查询。你可以在 YouTube 上找到此视频：https://www.youtube.com/watch?v=4cUGMzsu0P4

### 管理社交图谱

人与人之间的社会关系提供了关系图使用的经典示例。据说地球上所有人之间仅相隔六度——也就是说，我们都在六步之内认识某人，而那个人认识某人，而那个人又认识某人……

社交图谱在多种情况下都很重要，包括以下情况：

- 社交网络：包括 Facebook、Twitter 和 LinkedIn 等。
- 专业组织：用于识别大型组织中具有所需专业知识的个人或群体。也可用于组织架构图。
- 有组织犯罪检测：警察和安全部门对拥有众多接触点和关系的有组织犯罪网络进行多年、耗资数百万美元的调查。
- 家谱：包括许多父母、祖父母、叔伯等关系。此类研究中的一些断言可能准确，也可能不准确。一个来源可能列出一个 George Fowler，而他可能或不可能是另一个来源中的同一个 George Fowler。

管理这些信息面临挑战。根据你是描述人与人之间的关系，还是描述个人及其活动，可以采取不同的方法。

### 存储社交信息

你可以找到用于建模社交数据的本体论。最古老但仍然有用的模型之一是朋友的朋友（FOAF）。

FOAF RDF 模型使个人能够描述自己、他们的兴趣、联系方式，以及他们认识的人列表。当已知时，该模型包括指向其联系人 FOAF 描述的链接开放数据链接。

这些数据可以被发现和挖掘，以围绕特定主题领域产生影响力范围。缺点是，通常只有语义网计算机科学家使用 FOAF 在他们的网站上描述自己！

在描述家谱时，大多数人使用家谱数据通信（GEDCOM）文件格式。这种文件格式专门为此类信息设计，而不是用于与其他数据结合。使用基于 RDF 的通用表达式本可以使这些数据轻松集成到三元存储中。

然而，国防高级研究计划署（DARPA）资助了 DARPA 代理标记语言（DAML）来建模家庭关系。尽管名字听起来有点吓人，但该项目创建了 GEDCOM 的 RDF 表达式。你可以在 www.daml.org/2001/01/gedcom/gedcom 找到该标准的文档。

### 执行社交图谱查询

三元存储和图存储可以用于以多种方式对社交图谱执行查询。例如，要



- 根据其他人购买的相似商品，向用户推荐产品。
- 根据用户现有朋友的朋友关系，建议用户添加新朋友。
- 根据现有群组成员身份、拥有相似群组成员身份的朋友，或网络之外有相似喜好和厌恶的其他人，向用户推荐其可以加入的群组。

你可以通过构建 SPARQL 来实现上述功能，使用户能够执行以下操作：

- 1. 查找共享相同或相似产品购买记录的所有客户。
- 2. 按匹配数量的降序值对客户进行排序。
- 3. 查找这些人订购但用户未订购的所有产品。
- 4. 按所有相似客户中每个商品的总订单数的降序值对产品列表进行排序。

下面是在社交网络中使用 SPARQL 查找潜在新朋友的示例（列出我朋友的朋友，但不包括我自己）：

```
SELECT ?newfriend WHERE {
  ?me ex:username "adamfowler" .
  ?me ex:friend ?friend .
  ?friend ex:friend ?newfriend .
  FILTER NOT EXISTS (?me ex:friend ?newfriend) .
  FILTER NOT EXISTS (?me = ?newfriend) .
} limit 10
```

基于二级匹配选择朋友非常简单。要让用户找到前十个潜在朋友，可以像前面示例中一样使用 SPARQL。

前面的示例展示了使用 SPARQL 遍历关系图。群组成员建议使用类似的查询，不同之处在于，你不是遍历朋友的朋友，而是遍历群组成员身份。

## 第 22 章

## 三元存储产品

### 本章内容

- 记录关系
- 创建脚本
- 运行快速图遍历操作

管理语义事实有两种关键方法——带 RDF 的三元存储和图存储——你需要考虑的功能种类繁多。这种丰富性使得选择使用哪个数据库变得困难。

我的建议是遵循查询。图存储和三元存储在其数据模型中都能够描述事物——主体或顶点——及其属性和关系。因此，决定因素不是功能列表，而是你想用查询做什么。

也许你想要存储一组关于相关概念的事实，可能是为了驱动产品推荐引擎，或者链接不同的数据源或报告，或者只是为了提供一个非常灵活的用于查询的数据模型，与其他 NoSQL 数据库不同，它包含关系。在这种情况下，三元存储可能非常适合你。

在其他情况下，你可能需要图存储。你可能需要识别不同网络之间的相似性（或不相似性）。也许你正在寻找与已知欺诈模式匹配的数据部分。也许你正在为导航应用程序提供支持，需要两点之间的最短路径。

一旦你决定采取哪条路线——三元存储或图存储——你就需要选择使用哪个产品。关键区别在于它是开源还是商业许可证？也许你还需要结合混合功能，例如文档 NoSQL 数据库。或者你可能需要一种丰富且富有表现力的图查询语言。

但不要感到不知所措。使用本章了解哪个系统最有可能具备你需要的功能。鉴于本节的多样性，我也衷心建议你仔细阅读所选供应商的网站，以发现你需要的所有功能是否都受支持。

## 管理文档和三元组

文档 NoSQL 数据库提供了一种丰富的方式来存储和管理结构可变的数据。虽然文档 NoSQL 数据库可以通过集合或二级索引对数据进行分组，但它们不提供记录之间关系的概念。

文档 NoSQL 数据库也不允许你详细说明文档中提到的实体之间的复杂关系——例如，人、地点、组织或你找到信息的任何事物。

ArangoDB、MarkLogic Server 和 OrientDB 都允许你在同一数据库中管理文档和三元组。它们都是分布式三元存储的示例——而不是图存储。然而，它们在文档和三元组方面能做什么方面的功能差异很大。

## 存储文档和关系

理清需求的一个明显起点是映射文档之间的关系。这可以通过以下方法实现：

- 数据存储来源：这包括随时间应用的更改以及指向先前版本或源文档的链接，也许可以使用万维网联盟（W3C）的 PROV 本体论（PROV-O）。
- 实体提取：这涉及存储从自由文本中提取的关于人、地点和组织等事物的事实，以及它们在特定文档中被提及的事实。
- 复合文档管理：这包括包含其他独立存在的文档的复杂文档——例如，可以合并在工作簿、在线帮助或教科书中的模块化文档。

每种情况都需要管理记录（文档）之间的数据关系。每种情况还需要将描述的主题链接到数据库中的一个或多个源文档。例如，一份警方报告可能提到一个帮派名称和 10 月 23 日三个人的会面。这些事实可以提取为人、组织和事件 RDF 类型。

单独的文档可能包含该组织将从特定武器经销商处购买枪支的事实。这种链接提供了另一个人实例和另一个事件（可能与先前提到的事件相同，也可能不同）。

这些文档并不直接相关。相反，它们通过文本中提到的提取实体相关联。不过，你需要维护提取的主题与源文档之间的链接，因为你可能需要为后来的法庭案件或调查证明事实的来源。

例如，假设一个警察部门创建一份请求拦截预期犯罪活动的行动文档，并基于前面所述的那种研究提出该请求。在这种情况下，警察需要存储其数据的来源。生成的文档可能会有多个版本，但它基于警方报告源文档中的材料。

行动完成后，每位警官都需要写一份陈述。会创建一个最终文件作为证据提交给检察官办公室。该文件包含摘要信息、所有来源情报和警官的陈述。

在检查证据时，检察官需要知道谁在什么时候、如何更改了什么；使用了什么软件，为什么？逮捕的理由是什么（例如，是其他文档的内容吗）？

每个单独的文档本身作为一个记录存在，但最终提交之所以存在，仅仅是因为这些其他文档被合并。这是复合文档模式的一个示例。起诉文件可以包含描述文件内容的概述、证人做出的多份陈述、对被告的访谈记录以及犯罪现场的照片。

本书讨论的所有三个数据库都允许你存储与文档相关的三元组。毕竟，你所需要做的就是创建一个表示文档的 RDF 类，并带有一个指向你要发表声明的文档 ID 的属性。这些事实的使用留给你的应用程序。

OrientDB 还使你能够根据文档的数据创建相互关联的三元组。假设你有一个包含订单项目列表的 JSON 订单文档。这些订单项目可能有一个与产品文档中的“_id”字段相关的“product-id”字段。你可以配置 OrientDB 自动使用这些信息来推断它们关系的事实。更好的是，如果你想呈现一个包含所有相关数据的单个订单文档，你可以在文档获取时请求 OrientDB 这样做。

MarkLogic Server 提供不同的文档和三元组功能。你可以将语义事实嵌入 XML 文档本身中。这些事实在任何标准语义（SPARQL）查询中仍然可用。然后，如果文档被更新，事实也会被更新。不需要单独的仅限 RDF 的方式来更新事实。当你使用 TEMIS、SmartLogic 和 OpenCalais 等产品进行实体丰富化过程时，这种方法特别有用。你可以将这些过程的输出作为文档存储。在这里，你的语义工作就完成了——所有事实和原始源文本都被索引。

![](img/2afea990c282e97644b1fafcb6223852_313_0.png)

MarkLogic Server 的事实内部 XML 表示不使用 RDF/XML。这意味着你必须将这些文档内事实作为 sem:triple XML 元素存储。当你使用 W3C 图存储和 SPARQL 协议等标准接口时，此实现细节是隐藏的。

ArangoDB 允许你存储文档和三元组。它使用文档来存储三元组，很像 MarkLogic Server 所做的那样。不过，这些是 ArangoDB 中特定类的文档。ArangoDB 不支持像 MarkLogic Server 那样在文档中嵌入三元组，也不支持像 OrientDB 那样自动推断文档关系。

## 实时合并文档

OrientDB 能够根据文档数据中的属性值来保持文档之间的关系，这非常有用。它允许你更新单个文档，但按需请求完整的复合文档。

OrientDB 提供了一种延迟加载方法来获取这些复杂文档并用其数据填充 Java 对象。这使得处理主对象很快，同时为程序员提供整个对象关系图。

OrientDB 还允许指定获取计划。这允许你在遵循这些文档关系时自定义数据加载方式。例如，如果你知道相关内容列表只需要前十个链接文档，那么你可以指定这一点。你还可以将返回的数据限制为每个对象的字段级别。





## Combined search

MarkLogic Server 在本书中独具特色，因为它将功能非常丰富的搜索引擎和三元组存储内置到同一个数据库引擎中，作为单一产品提供。

这使得你可以在 MarkLogic 中进行一些有趣的内容搜索。考虑前面示例中的情况，即文档中嵌入了三元组。

你可以执行类似“查找所有提到 Dodgy Company, Inc. 成员、包含单词‘fraud’、报告地点在新英格兰地区、且报告时间在 2014 年 3 月至 7 月之间的所有警察报告”的查询。新英格兰不是一个定义明确的区域，因此它作为地理空间多边形提供（一个有序的点列表——类似于连线画）。

此搜索包含多种类型的查询：

- **地理空间：** 表示文档中位于新英格兰指定多边形内的经纬度位置。
- **范围：** 必须匹配日期范围。
- **单词/短语：** 必须提到单词“fraud”。这需要全文索引和词干支持。（因此“frauds”也会匹配。）
- **集合：** 我只想要警察报告集合中的文档。
- **语义：** 你正在查找提到 Dodgy Company, Inc. 成员的文档。

MarkLogic 使用术语索引来提供上述类型的查询。每个单独的查询返回一组文档 ID。然后对这些 ID 进行交集运算，以便只返回匹配所有术语的文档。

![](img/2afea990c282e97644b1fafcb6223852_314_0.png)

我假设术语之间使用 AND 逻辑，但没有什么能阻止你定义非常复杂的树状条件，包括查询嵌套查询，以及 NOT 和 OR 逻辑。

这种术语列表检查非常快，因为它们被缓存在内存中，并为每个索引值存储匹配的文档 ID 列表。支持多种可组合的索引查询，使语义（SPARQL）查询也能与所有前面的查询类型相结合。

## Evaluating ArangoDB

ArangoDB 是目前最流行的开源许可证 NoSQL 数据库，同时提供文档存储和三元组存储功能。这两个功能尚未深度关联，但如果需要，可以一起使用。

![](img/2afea990c282e97644b1fafcb6223852_315_0.png)

ArangoDB 声称自己是一个符合 ACID 的数据库。这仅对主节点成立。ArangoDB 向主节点写入数据，但副本以异步方式接收更改。因此，除非客户端代码始终访问主节点，否则它会获得一个最终一致的、非 ACID 的数据库视图。

ArangoDB 像本书中许多 NoSQL 数据库一样，也支持三元组存储的分片。这允许非常大的数据库分布在（相对！）廉价的商品服务器上。

与其他三元组存储不同，ArangoDB 确实支持图查询功能，例如最短路径和距离计算。需要仔细管理分片，以确保分布式图查询的高效性能，并避免为了完成单个图查询而进行许多（相对较慢的）前往其他服务器的网络往返。

ArangoDB 还提供其自己的注解查询语言（AQL），不支持 RDF 和 SPARQL 等 W3C 标准。

如果你想要一个单一的最终一致数据库集群，在同一产品中提供 JSON 文档存储和三元组存储功能，并且需要开源许可证，那么 ArangoDB 是一个合适的选择。

## Evaluating OrientDB

OrientDB 是一个非常有趣的 NoSQL 数据库。它完全符合 ACID，可以在完全可串行化或读已提交模式下运行。其高可用性副本也以 ACID 一致性进行更新，确保所有数据都被保存，并且所有副本都具有相同的当前数据视图。

![](img/2afea990c282e97644b1fafcb6223852_315_1.png)

更有趣的是，OrientDB 使用开源的 Hazelcast 内存 NoSQL 数据库来提供高可用性复制。我没有在本书中包含 Hazelcast，因为它仅在内存中运行——它不将数据存储到磁盘，因此不完全持久。然而，它是一种非常有前途的符合 ACID 的 NoSQL 技术，这一点从其在 OrientDB 中的使用中可见一斑。

OrientDB 拥有令人印象深刻的功能阵列。JSON、二进制和 RDF 存储均受支持。它还允许（可选）对其中的文档强制执行架构约束。

OrientDB 还为数据摄取和查询提供了一系列连接器。有多个提取、转换和加载（ETL）连接器可用于从其他位置导入数据（JDBC、行和 JSON）。此外，还提供 Java 数据库连接（JDBC）驱动程序用于查询；它允许像查询任何关系数据库一样查询 OrientDB，或通过 Java 编程语言中的 Java 持久化 API（JPA）进行查询。

你必须通过手动配置多个分区（在 OrientDB 中令人困惑地称为集群）并明确指定要将每条记录更新保存到哪个分区来管理分片。这迫使应用程序开发人员进行手动检查，以确保集群范围内的性能一致。

OrientDB 通过其交错语义和文档功能，对复合 JSON 文档提供了出色的支持。

社区许可证可根据 Apache 2 条款获得，尽管大部分功能仅在商业版中提供。初创公司或小型组织也可以获得有利的商业许可条款。

OrientDB 也不支持 RDF 数据导入/导出或 SPARQL 查询语言支持等开放标准集成。相反，它为这些功能提供了自己的基于 HTTP 和 JSON 的自定义 API。

如果你需要一个支持三元组和复合文档的 JSON 数据库，那么 OrientDB 很可能就是你要找的数据库。

## Evaluating MarkLogic Server

MarkLogic Server 是一家历史悠久的数据库供应商；它于 2001 年作为一家提供带有内置企业搜索技术的 XML 数据库的供应商出现。MarkLogic Server 早于"NoSQL"一词的现代用法，尽管其架构肯定与较新的 NoSQL 数据库相似。

MarkLogic Server 的三元组存储支持建立在文档 NoSQL 数据库基础之上。三元组作为 XML 存储在文档中。特殊的三元组索引（实际上是多个索引）确保跨这些文档中存储的事实或嵌入在 XML 文档中的查询，可以在语义（SPARQL）查询中快速使用。

此功能于 2013 年在版本 7 中引入，是 MarkLogic Server 语义支持改进多版本周期的一部分。版本 8 将包括对更广泛 SPARQL 功能的支持，包括 SPARQL 1.1 更新和 SPARQL 1.1 聚合（sum、count 等等）。版本 9 将完成提供完整语义能力的路线图。

目前，MarkLogic Server 的 SPARQL 1.1 支持不如某些竞争对手的产品那么广泛，尽管许多三元组和图存储根本没有实现 SPARQL。

仅商业模式不会吸引那些拥有自己专门开发团队并更愿意学习和增强开源软件的人。有一个免费的、功能齐全的企业开发者版本，固定时限为六个月，之后你必须联系 MarkLogic 购买许可证。

2013 年底版本 7 对许可条款的更改导致了一个新的“Essential Enterprise”版本，其购买价格远低于以前的版本。这个入门级版本限制为九个生产服务器实例，但除此之外功能齐全，包括安全性、高可用性、灾难恢复以及备份/还原等标准支持。

尽管 MarkLogic Server 提供了文档数据库和三元组存储，以及跨内容和语义查询的文档内复合搜索，但这两种查询类型的集成不如 OrientDB 强。不支持使用语义功能的复合文档，尽管通过使用 XInclude，你在文档数据库方面有一些支持。

如果你需要一个安全的、符合通用标准认证的 NoSQL 数据库，具备文档管理、三元组存储和高级搜索功能，那么 MarkLogic Server 是一个不错的选择。

## Scripting Graphs

存储和检索三元组很棒，但你可以通过以新颖有趣的方式应用开放标准来实现更多。

Franz 的 AllegroGraph 是一个支持开放标准的三元组存储，允许你使用它们来对数据库进行脚本编写。这提供了跨索引、推理、定义可重用函数以及与第三方产品集成的高级三元组和四元组功能。





## Automatic indexing

AllegroGraph 为数据库中的每个三元组存储七个索引。这些索引由主语、谓语、宾语、图和标识符组成——标识符是每个存储三元组的唯一 ID。七个索引如下：

- **SPOGE**：在已知主语时用于查找三元组列表。
- **POSGE**：用于查找包含已知谓语和宾语的未知主语。
- **OSPGE**：在仅知道宾语时使用。
- **GSPOLPOSLGOSPE**：在指定子图时使用，对应前三种场景各一个。
- **I**：按标识符对所有三元组的完整索引。适用于快速多三元组操作，例如删除。

AllegroGraph 中的所有三元组都有这七个索引，这有助于加快三元组（事实返回）查询以及需要图遍历的子图查询。

## Using the SPIN API

SPARQL 推理符号（SPIN）API 为三元存储中保存的对象提供行为。

SPIN 允许你定义一个命名的 SPARQL 片段，该片段可在未来的 SPARQL 查询中作为函数引用。例如，一个 SPARQL CONSTRUCT 查询，它返回一个绑定变量以计算矩形主语实例的面积。

你通过将类与 SPIN 规则关联来创建函数，而 SPIN 规则本身是 SPARQL 查询的 RDF 表示。SPIN API 由纽约 Rensselaer Polytechnic Institute、TopQuadrant 和 OpenLinkSW 的语义网研究人员提交。Franz 在其 AllegroGraph 三元存储产品中实现了 SPIN API。

SPIN 在 AllegroGraph 中用于

- 将 SPARQL 查询编码为 RDF 三元组。
- 定义规则和约束。
- 定义可在过滤器中使用或用于返回额外绑定变量的新 SPARQL 函数（在 AllegroGraph 中称为 *魔法属性*）。
- 将 SPARQL 函数存储为模板。

这些存储的 SPARQL 查询有自己的 URI，这使得引用它们变得容易。

AllegroGraph 使用 SPIN 提供全文、时间和地理空间搜索，以及社交网络分析（SNA）库。你可以使用 SNA 定义可重用函数，从而减轻查询开发人员的工作。

## JavaScript scripting

AllegroGraph 还允许你通过 HTTP 服务传入 Lisp（或 LISP）和 JavaScript 函数，这使你能够在三元存储中执行任意服务器端 JavaScript 代码。

提供的 JavaScript API 允许开发人员添加三元组、查询三元组、执行 SPARQL，并使用游标机制遍历结果集。这允许你一次一页地逐步查看结果。

使用此机制，你甚至可以定义新的 HTTP 端点服务。你向 API 提供服务名称、HTTP 方法（GET、PUT、POST、DELETE）和回调函数。每次收到请求时都会执行此函数。同一 API 可用于实现你的服务以执行你所需的任何功能。

## Triple-level security

AllegroGraph 提供三元级安全性。因此，管理员可以为角色设置特定主语、谓语、宾语或图 URL 的允许/拒绝规则。

多个过滤器组合在一起，因此无论定义顺序如何，它们始终产生相同的结果。有两种类型的过滤器：

- **Allow：** 仅允许与模式匹配的三元组；删除所有其他三元组。
- **Deny：** 允许三元组，但过滤器指定的除外。

![](img/2afea990c282e97644b1fafcb6223852_320_0.png)

在复杂情况下，如果你想拒绝子图，可能希望将过滤器应用于命名图而不是三元组。

安全过滤器仅适用于远程 HTTP 客户端。本地 Lisp 客户端对数据库中的所有三元组拥有完全访问权限，无论是否存在过滤器。

## Integrating with Solr and MongoDB

AllegroGraph 提供自己的全文搜索 API。如果你需要超出此基本功能，还可以集成 Solr 搜索引擎。使用 Solr 进行全文搜索将返回一组匹配的 AllegroGraph 三元组。

Solr 支持多种语言；具有可自定义的分词器和词干提取器来处理语言规则；并允许排名、词汇提升、分面搜索、文本聚类和命中高亮。

![](img/2afea990c282e97644b1fafcb6223852_320_1.png)

与原生全文索引器不同，Solr 搜索索引是在三元组添加到 AllegroGraph 后的某个时间点异步更新的。你必须管理此索引，以确保不会返回过时的三元组视图或完全遗漏三元组结果。

你还可以使用 AllegroGraph 存储与 MongoDB 文档链接的语义三元组。你通过使用以下形式的三元组创建指向 MongoDB 文档的链接：

```
ex:someSubject <http://www.franz.com/hasMongoId> 1234
```

使用魔法谓语来提供允许使用 SPARQL 查询 MongoDB 数据的函数。这使你可以将 JSON 属性查询作为字符串提交给 mongo:find 函数。此 JSON 用作查询示例。这意味着 JSON 将匹配限制为仅具有完全相同属性和值的文档。

以下是示例 SPARQL 查询：

```
prefix mongo: <http://franz.com/ns/allegrograph/4.7/mongo/>
prefix f: <http://www.franz.com/>
select ?good ?bad {
  ?good f:Alignment { Alignment: "Good" } .
  ?bad mongo:find { Alignment: "Bad" } .
  ?good f:likes ?bad .
}
```

在前面的代码中，请注意，mongo:find 函数返回的是与查询匹配的文档的主语 URL 列表，而不是返回文档。如果你已提取需要存储在三元存储中的语义数据，但需要将复杂数据文档存储在 MongoDB 中，则此功能特别有用。

提供链接意味着你可以避免在三元存储中尝试存储文档时常见的“将文档粉碎为许多主语和属性”的问题。（粉碎问题也适用于关系数据库，如本书第 2 章中所述。）

## Evaluating AllegroGraph

AllegroGraph 是一款提供非常丰富功能的商业图存储产品。AllegroGraph 背后的公司 Franz 遵循公认和新兴标准，并在存在空白处提供自己的 API。这为客户提供了开放标准支持的两全其美方法。你可以使用标准，而 Franz 提供附加 SPARQL 函数和其他脚本机制，允许你在应用程序中超出开箱即用的功能。

AllegroGraph 不支持分片或高可用操作。如果服务器失败，你必须使用网络路由规则或类似技术手动将服务切换到另一台服务器。

AllegroGraph 是商业软件。提供限制为 500 万个三元组的免费版本。还提供限制为 5000 万个三元组的开发者版本。企业版没有限制。

AllegroGraph 支持带有时点恢复的在线备份。它还提供有用的三元级安全性实现。其对 SPARQL 1.0 和 1.1、SPIN API、CLIF++ 和 RDFs++ 推理以及带有 JavaScript 脚本的 Lisp 存储过程等开放标准的广泛支持，将使其受到许多开发者的欢迎。

## Using a Distributed Graph Store

对于某些困难的网络数学问题，你需要专用的图存储方法。尽管图存储意味着将所有数据保存在单个节点上，或在高可用集群的每个节点上保存一份副本，但将所有数据保存在本地允许快速图遍历操作。

Neo4j 提供对节点和关系的支持。节点可以有一个或多个标签。标签类似于 RDF 类型。可以为特定标签添加属性索引。任何具有给定标签的节点都将为该标签定义的属性建立索引。

## Adding metadata to relationships

与 RDF 数据模型和 SPARQL 查询标准不同，Neo4j 允许你向关系添加属性，而不仅仅是节点。当你需要保存关于关系本身的信息时，这一点尤其重要。一个很好的示例是车内路线规划，你将每个城镇存储为节点。最近的城镇也存储为节点，它们之间具有“next to”关系。每个城镇之间的距离存储为关系的属性。

![](img/2afea990c282e97644b1fafcb6223852_322_0.png)

如果在 RDF 三元存储中建模汽车路线规划，你可以将城镇之间的“journey segment”存储为节点（主语），并带有距离的普通主语属性。每个城镇可以与 journey segment 具有“touches journey”关系。这样，查询会更冗长，并且虽然涉及更多节点遍历，但该用例可以使用 RDF 数据和 SPARQL 查询模型来解决。

## Optimizing for query speed

虽然你可以在不添加专用属性索引的情况下在 Neo4j 中执行属性查询，但通过添加索引可以实现显著更高的查询速度。

可以为任何属性配置索引。这些索引由标签和属性名称限定。如果属性被多个不同节点标签用于查找，则需要配置多个索引。

索引可以强制执行唯一性约束，这在需要生成、存储和强制执行唯一 ID 属性时提供了有用的保证。

你只需要索引查询中使用的属性。如果你在查询中不使用属性，那么为这些属性添加索引不会帮助你的查询性能；它们只会占用磁盘空间。

## Using custom graph languages

Neo4j 提供一种名为 Cypher 的丰富自定义查询语言，使你能够配置复杂的图查询，包括附加到节点和关系的属性和标签。





如果您熟悉关系数据库管理系统（RDBMS）的结构化查询语言（SQL），那么 Cypher 查询语言会很熟悉。清单 22-1 中展示了一个 Cypher 查询示例，用于查找所有在名为 Top Gun 的任何电影中出演的演员。

## 清单 22-1 示例 Cypher 查询

```
MATCH (a:Movie { title: 'Top Gun' })
OPTIONAL MATCH (a)-[r:ACTS_IN]->()
RETURN r
```

此查询展示了一个可选匹配查询。该查询返回 Top Gun 电影节点以及电影中的所有演员。

Cypher 支持非常复杂的编程，包括对每个循环、创建、合并和删除操作的编程。

![](img/2afea990c282e97644b1fafcb6223852_323_0.png)

Neo4j 有一个关于在图存储中对不同数据结构进行建模（分解）的有趣网页。您可以在此处找到它：http://neo4j.com/docs/2.1.5/tutorial-comparing-models.html

## 评估 Neo4j

Neo4j 是领先的开源图存储。它在主节点上提供符合 ACID 的事务。在高可用集群中的任何节点都可以安排写入，两阶段提交确保主节点始终拥有集群中数据的最新副本。

![](img/2afea990c282e97644b1fafcb6223852_323_1.png)

默认隔离级别是读已提交。这意味着长时间运行的事务将看到在与长时间运行的事务发生在同一时间段内的其他事务中提交的信息。对于执行两次相同查询的长时间运行事务——一次在事务开始时，一次在事务结束时——同一事务中的两个查询可能会看到相同查询的不同数据视图。

不过，并非在所有情况下所有副本都与主节点保持同步。副本更新提供“乐观事务一致性”。也就是说，如果副本无法更新，事务仍会在主节点上提交。副本将在稍后更新。因此，副本最终是一致的。

Neo4j 提供一系列图操作，包括最短路径、Dijkstra 和 A* 算法。Neo4j 还提供图遍历 API 来管理复杂的图操作。

许多企业功能仅在 Neo Technology, Inc. 的付费 Neo4j 企业版中可用。企业版也在 AGPL 许可证下提供。但是，该许可证要求您要么为企业版付费，要么在开源许可证下为基于 Neo4j 构建的应用程序授权。

Neo4j 还提供折扣的启动许可证。社区版可免费用于商业应用，但功能受到严格限制。社区版不提供备份、高可用集群或系统管理方面的支持。

还值得注意的是，由于 Neo4j 是为处理重型图遍历问题而设计的，因此图中的所有数据必须能够存储在集群中的每个节点上。这意味着您必须为大型图投资大量硬件。Neo4j 的文档建议生产环境使用高质量、快速的 SSD。

Neo4j 2.1 包含一个仅在企业版中可用的修复程序，用于在拥有六个或更多处理器内核的系统上获得良好性能。您现在购买的任何服务器都将拥有超过六个内核，因此这点值得注意。在将应用程序投入生产之前，还值得在现实规模下进行大量性能测试。

Neo4j 不支持 RDF 或 SPARQL 开放标准，因为它是为图问题而非三元组存储和查询而设计的，尽管它也可以用于这些任务。

如果您有一组复杂的困难图遍历问题，或者需要在基于 Java 的应用程序中嵌入图存储，那么 Neo4j 可能是一个非常好的选择，因为它专注于解决困难的图问题。

## Neo4j 与 Neo Technologies

### 本章内容

- 利用 Neo4j
- 获取 Neo4j 支持

Neo4j 是当今最流行的开源图存储。Neo4j 允许存储节点和关系，并使用属性来注释这些类型的对象。通过为节点打标签来提供类型系统。

功能丰富的 Cypher 查询语言支持复杂查询。如果您熟悉关系数据库管理系统的结构化查询语言（SQL），那么 Cypher 的语法很容易上手。此外，在 Cypher 语法高亮文本编辑器中使用正确的颜色编码，会让查询本身看起来相当漂亮！大量漂亮的括号、圆括号和箭头。

Neo4j 的商业产品——Neo Technologies 的 Neo4j 企业版——为关键任务应用程序提供功能，包括高可用性、完整和增量备份以及系统监控。Neo4j 专注于提供可嵌入且功能丰富的图存储，专为最复杂的图问题以及存储数十亿个节点和关系而设计。

在本章中，我将讨论开源软件、其商业对应产品，以及为两者提供支持的同名公司。

### 利用 Neo4j

Neo4j 超越了更简单的三元组存储数据和查询模型，为高级路径导向算法提供支持。路径是节点之间的任何路由，或与特定查询匹配的一组遍历。

在本节中，我将讨论 Neo4j 的主要优势，以及您为何可能希望为图存储需求采用它。

### 高级路径查找算法

可以执行返回一组路径的查询。这些路径可以由专用算法遍历，以回答复杂的图问题。

图存储的常见用途是查找两个节点之间的最短路径，例如：

- 用于汽车导航系统的路线规划应用程序
- 用于基于网络中人员之间交互权重的社交距离或影响力计算
- 用于确定通过数据网络路由流量的最有效路径

![](img/2afea990c282e97644b1fafcb6223852_327_0.png)

此分析中最常用的算法是 Dijkstra 算法，以 Edsger Dijkstra 命名。Dijkstra 算法通过分析从源到目标的每个单独链接，记住找到的最短路径并丢弃更长的路径，直到找到最短的可能路径。

从高层次来看，该算法通过从与节点 A 相关的所有节点开始遍历图来工作，每个节点都有一个特定的起始距离。从此节点到其关系的距离被添加到初始距离。随着指向未访问节点的链接扩展，距离过大的节点将被消除，直到最终发现最短路径。

有时可以通过在遍历过程中应用已知测试来简化此图遍历的复杂性。也许可以在遍历整个图之前确定预估成本——例如，假设高速公路比长途行驶的次要道路更快。这种用于选择下一个要分析路径的假设组合在 A* 算法中被形式化。

具体来说，A* 算法使用基于图中每个连接的某些属性的加权比较。

Neo4j 支持 A* 算法和 Dijkstra 算法。Neo4j 还允许您使用其 Traversal Framework Java API 插入自己的遍历算法。

### 纵向扩展与横向扩展

在分布式集群上遍历节点之间的大量路径（而不是在查询中拉取具有有限关系的节点的属性）时，很难表现良好。这就是 Neo4j 将所有数据存储在单个服务器上的原因。设置副本是可能的，但每个副本都包含数据的完整副本，而不是整个图数据的子集。这种方法与三元组存储不同，三元组存储在集群中的每个服务器之间共享数据，使用分片方法。

虽然为所有数据使用单个节点为复杂图操作提供了良好的查询速度，但这确实有代价——因为对于非常大的图，您可能需要使用高规格服务器硬件，而不是多个小型廉价的通用服务器。

例如，Neo4j 文档建议每个服务器使用快速固态硬盘（SSD）作为主要存储机制。鉴于 SSD 提供的容量小于传统的磁性旋转磁盘，您将需要在服务器中为 SSD 预留更多空间。您可能还希望创建虚拟磁盘阵列（RAID 阵列），以便将写入负载分散到所有磁盘上。

服务器的 I/O 子系统也必须能够充分利用连接到它的 SSD 数量。这通常需要服务器中配备专用的 I/O 控制器卡。

为了提供更大的数据存储和查询速度而需要高规格硬件，这是 _纵向扩展_ 的一个示例。您基本上购买一台越来越大（更高）的服务器来处理更多负载。

购买规格翻倍的机器可能要花费三倍的钱，而购买两台相同规格的服务器只需花费两倍的钱。因此，纵向扩展比其他 NoSQL 数据库的横向扩展更昂贵。

如果您绝对需要高性能图操作并且愿意为此付费，那么成本与速度之间的权衡可能是值得的。

### 遵守开放标准

三元组存储和链接（开放）数据世界中的主导标准是

- 资源描述框架 (RDF) 用于数据模型
- Web 本体语言 (OWL) 用于定义本体
- SPARQL 协议和 RDF 查询语言 (SPARQL) 用于查询



Neo4j 开箱即用并不支持这些标准中的任何一种；不过，你可以找到各种第三方插件和方法，使你能够将 Neo4j 用作符合标准的三元存储。

这些插件可能不会直接将 RDF 概念映射到 Neo4j 中的概念，因此在采用之前，请务必深入了解每一个插件。由于这些插件未得到 Neo4j 官方支持，它们功能并不完善，性能也不如其他三元存储中内置的基于开放标准的支持。在实施之前，你需要测试这些插件。不过，它们作为现有 Neo4j 图存储的附加组件很有用。

在 Neo4j 文档网站 www.neo4j.org/develop/linked_data 上有关于将 Neo4j 用于链接数据应用的文档。

## 寻找 Neo4j 支持

Neo Technologies 是 Neo4j 开发背后的主要商业公司。除了提供服务和支持外，它还提供企业版。

Neo4j 企业版提供以下增强功能：

- Windows 和 Linux 认证
- 紧急补丁
- 企业锁管理器，用于防止死锁
- 用于堆大小大于 8GB 的高性能缓存
- 高可用集群
- 热备份，包括完整备份和增量备份
- 高级系统监控
- 商业电子邮件和 24/7 电话支持
- 将企业版嵌入商业闭源应用程序的能力

如果你在任务关键型系统中将 Neo4j 用于生产环境，这些功能可能至关重要，因此评估企业版是值得的。

### 集群

Neo4j 企业版支持高可用集群。Neo4j 主服务器管理所有写操作的主数据存储。

你可以向集群添加其他服务器，以便在主服务器发生故障时实现故障转移，并分散查询负载。这些副本在写事务期间使用乐观提交进行更新。乐观提交是指假设写操作已成功，而无需专门检查的提交方式。这通常发生在次要副本上。

![](img/2afea990c282e97644b1fafcb6223852_330_0.png)

如果某个副本不可用，它将在稍后更新。因此，Neo4j 不保证整个集群的 ACID 一致性。不一致可能只持续很短的时间，但在主服务器在副本更新之前发生故障的情况下，时机很重要。

### 高性能缓存

以集群方式运行时，客户端 API 操作可能落在任何 Neo4j 实例上，在许多情况下这没问题。如果你收到大量针对相同数据的查询，你希望将它们缓存在内存中——这样做比始终从磁盘获取数据更快。

Neo4j 提供两种缓存：

- 文件缓冲区缓存：以相同的高效压缩格式缓存磁盘上的数据。
- 这也充当写穿透缓存，当你将新数据写入 Neo4j 并将其记录到磁盘时。
- 对象缓存：以高效的内存图遍历格式存储节点、关系及其属性。
- 这支持多种技术，默认使用高性能缓存 (hpc)。

通过提供这些缓存，Neo4j 有助于提高高摄入速率和常见读取查询的速度。

### 基于缓存的分片

如果你的数据集非常大，你需要仔细管理加载到 Neo4j 内存中的数据，以确保不会不断地向缓存中添加和删除数据。

一种好的方法是将特定的 API 调用发送到同一服务器。例如，你可能知道用户 A 在同一组节点上执行大量操作。通过始终将此用户定向到同一服务器，你可以确保用户的数据仅位于单个服务器的缓存中。在 Neo4j 中，这种方法称为基于缓存的分片。请记住，被分片的是缓存，而不是 Neo4j 数据库本身。

### 寻找本地支持

Neo Technologies 在美国、欧洲和远东设有办事处。在美国，其总部位于加利福尼亚州圣马特奥。该公司在欧洲的办事处位于瑞典马尔默；英国伦敦；德国慕尼黑和德累斯顿；以及法国。它还在马来西亚设有办事处。

Neo Technologies 为企业客户提供 24/7 高级支持。服务还可用于教育，以及在部署项目的设计、实施、推出和生产阶段提供帮助。

### 寻找技能

如前所述，Neo4j 是 NoSQL 数据库世界中占主导地位的图存储。它在开源社区版和大型企业的生产环境中都被广泛使用。

许多对图论感兴趣的计算机科学家在理论和实践上都熟悉 Neo4j。因此，你可以找到广泛的开发人员。

对于现有组织，学习 Cypher 的要求将是一个障碍，尽管它与关系型数据库的 SQL 相似，这将有助于满足此要求。有第三方扩展可用于将 Neo4j 与 RDF、SPARQL 和 OWL 等更常见的开放标准相关联。

# 第 VI 部分

## 搜索引擎

![](img/2afea990c282e97644b1fafcb6223852_332_0.png)

### 在本部分中 . . .

- 组织数据存储。
- 构建用户界面。
- 向外部客户交付。
- 考察搜索引擎产品。
- 访问 www.dummies.com/extras/nosql 获取精彩的 Dummies 在线内容。

## 第 24 章

## 搜索引擎的常见功能

### 本章内容

- 深入系统
- 引用文本
- 组织数据存储
- 创建警报

搜索引擎最显眼的部分是搜索框。Google 将简单的文本框推广为允许人们搜索大量数字内容的标准。

不过，词语并不精确。你指的是 John Smith 这个人，还是 John Smith 啤酒？你指的是豚鼠性行为，还是确定豚鼠的性别？一个错误可能会浪费时间，但也可能带来不愉快的惊喜！

真正理解搜索引擎的工作原理，可以让你列出实际需要的功能清单，而不仅仅是对功能最多的搜索引擎进行“选美比赛”。

你可能只需要完全实现少数几个功能，而不是为许多功能实现基本支持，识别正确的功能可以节省大量时间。

在本章中，我将讨论搜索引擎中常见的所有功能，以及如何将它们应用于娱乐和盈利。

### 剖析搜索引擎

虽然搜索引擎最显眼的部分是网页上的小文本框，但有许多幕后功能使文本框能够工作。

在本节中，我将讨论搜索引擎如何超越普通数据库的查询概念，以及为什么在选择 NoSQL 数据库时应该考虑搜索。

### 搜索与查询

搜索不同于查询。查询根据是否完全匹配查询来检索信息。查询包含特定项目的订单或特定价格范围内的项目是很好的例子。

另一方面，搜索是不精确的，不需要严格遵守通用数据模型。术语可以是必需的或可选的，可能涉及复杂的布尔逻辑。通常会计算相关性得分，而不是简单地声明查询中的“匹配”或“不匹配”。这些相关性计算是可调整的，并大大改善了典型用户的搜索体验。

搜索引擎还提供缩小搜索范围的提示。除了提供一页结果和每个结果的相关性得分外，你还可能会看到关于整个结果集的信息，这些信息称为方面。方面例如允许按产品类别、价格范围或产品添加日期缩小产品搜索范围。

方面通过允许用户在无需事先了解数据结构的情况下发现改进原始搜索条件的方法，来增强用户体验。

### 网络爬虫

网络爬虫是自动化程序，用于检查已知网站的更新，并跟随链接访问新网站和页面，索引途中找到的所有内容。它们还可能在索引时拍摄网页状态的副本。

当你尝试搜索时，首要任务是找到一些内容！该内容可以是高度结构化的关系型数据库记录，



例如电子商务网站上的内容。或者它可能是完全的自由文本，或者介于两者之间的东西，例如 Microsoft Word 文档或带有一些结构的网页。

你首先要抓取权威源系统。某些数据库具有内置索引，允许实时索引。然而，绝大多数搜索引擎索引远程内容并定期更新其索引。这些索引已过时，但大量内容保持不变，因此你不需要在内容发布后几分钟内找到它。

Web 搜索引擎从 URL（统一资源定位符）列表开始。在抓取这些 URL 时，它们读取网页上的文本并将其索引；它们还会将新发现的链接添加到待索引页面队列中。这种单一类型的爬虫可以发现 Web 上的所有链接网页。

你的组织可能需要抓取各种系统。如果是这样，请注意，许多搜索引擎，例如 IBM OmniFind、HP Autonomy 和 Microsoft FAST，都有连接到各种不同来源的连接器。

这些爬虫通常由独立搜索引擎提供。某些搜索引擎嵌入在数据库中，例如 MarkLogic 的 NoSQL 文档数据库。这些嵌入式搜索引擎索引其自身内容，因此不包含针对其他系统的爬虫，这意味着你必须将内容移动或复制到 NoSQL 数据库中，以便对其进行索引。

虽然这需要更多存储空间，但存储在 NoSQL 数据库中的内容的实时索引的优势可能超过独立搜索引擎的劣势。独立搜索引擎的主要劣势在于抓取按定期计划进行，导致数据结果不一致和假阳性——即文档不再存在或不匹配搜索查询。

## 索引

找到内容后，你需要决定要索引什么。你可以简单地存储文档标题、链接和内容最后更新的日期。或者，你可以从内容中提取文本，以便列出文档中提到的单词。

你可以更进一步，存储页面在索引时的副本。这是 Google 搜索结果中一个特别受欢迎的功能——尤其是如果页面最近被其作者删除了，而你仍然想访问索引时的页面。

## 搜索

拥有所有这些可爱的索引后，你需要一种查询它们的方式，不会让你的应用程序用户感到困惑。Google 之所以如此受欢迎，是因为一个简单的文本框既可用于简单的单词搜索，也可用于非常复杂的条件搜索，例如限制匹配网页的国家或返回网页的新旧程度。

### 使用搜索语法

使搜索变得容易的关键是使用易于理解的文本格式，这与所谓的 _搜索语法_ 相关。大多数搜索引擎提供类似 Google 的自由文本语法。

这里是搜索语法使用示例：

```
"grazing land" AND rent site:uk -arable -scotland 2013..2014
```

此 Google 搜索文本示例包含多个术语：

- **短语**：必须相邻的单词短语，例如 "grazing land"。
- **布尔 AND**：AND 将短语和后续单词搜索连接起来，并要求两者都匹配。
- **单词**：通常，单词包括词干，因此在此示例中，_rent_ 还包括 renting、rents 和 rented。
- **域**：此处，域是英国网站域名 (_site:uk_)。
- **否定**：此处，包含 _arable_（用于耕地）和 _scotland_ 单词的页面被排除。
- **范围**：此处包含 2013 年至 2014 年的日期范围。

这种语法非常容易掌握并用于未来的搜索记忆。这些规则结合括号，使你能够执行非常复杂的搜索。

专业出版商通常提供增强搜索服务，使用户能够在单次搜索中查询数百个术语。此功能对于利基数据集（例如金融服务新闻报道和备案数据）特别有用。

许多搜索引擎提供默认语法，有些允许你自定义语法及其解析方式，如果你考虑从一个搜索引擎迁移到另一个更具可扩展性的搜索引擎，这是一个优点，但这样做时，你不想让你的应用程序用户负担去学习如何使用新的搜索语法。

### 分页

之前的 Google 搜索查询产生超过 54,000 个结果！向用户显示如此大的列表没有意义！按相关性排序并显示十个最相关的匹配项通常就足够了。所有搜索引擎都提供此功能。

你可能希望你创建的用户界面提供快速“跳过”导航到下一页和上一页，也许还包括第一页。

### 排序

按相关性排序通常是最佳选择，但在某些情况下，用户可能希望覆盖结果顺序。这在发布场景中最常见，用户按“最近”优先排序，或者在电子商务网站上，用户选择先显示最便宜的产品。

### 分面

分面是搜索结果的一个方面，用户可能决定使用它来进一步缩小搜索范围。分面提供用户友好的方式来遍历搜索结果，以找到所需内容。分面有一个名称并显示许多值，每个值都带有匹配该值的返回记录数（例如，在 Amazon 上搜索 Harry Potter 会显示一个产品类型分面，其值为 book (35) 和 DVD (5)）。

### 摘录

对于文本查询，你通常可能希望显示一个或多个与给定文本术语匹配的文本段落，而不仅仅是说明大文档匹配查询。此过程称为摘录。

搜索引擎为每个结果包含三个摘录相当常见，尽管你可以配置这一点，以及每个摘录中返回的字符数或单词数。

在 Google 上，这些摘录用续行字符 (. . .) 分隔显示。匹配的单词在摘录中以粗体显示。





## 使用词典和同义词词典

作为词干提取的扩展，您可能希望支持词典和同义词词典。这些对于查找同义词特别有用。

特别是执法机构，充斥着大量同义词。毒贩可能将麻醉品称为“产品”，每种产品既有俚语名称，也有化学或科学名称。使用第三方同义词词典（例如 OpenOffice 格式）或您自己内部管理的词典，可以扩展搜索术语的范围。

## 索引数据存储

企业系统存储着大量有价值的组织数据。这些系统因部门而异，不同业务类别之间也有所不同。

如果您需要保留这些系统，但又希望在所有系统上提供单一的搜索功能，则需要一个可以连接到这些企业系统的搜索引擎。

或者，您可以将各种 IT 应用程序整合到一个共同的数据平台上。该平台可能在数据库中内置搜索功能。这样做可以让您即时更新索引，从而在新内容到达时产生主动警报。

## 使用常用连接器

您可能希望索引各种企业系统，每个系统都包含对贵组织员工有用的信息。

这些系统包括

- 关系型数据库：用于索引网站上销售的产品。
- 网络文件共享：共享网络驱动器，涵盖常见格式的文档文件，例如 Microsoft Word 和 Excel。这些存储的内容与任何办公室计算机上发现的内容非常相似。
- Microsoft SharePoint：此类及其他企业内容管理（ECM）系统（如 IBM FileNet 和 EMC Documentum）控制对受管理和版本化文档的访问。
- 电子邮件：对于电子邮件发现和记录管理，存储和搜索电子邮件及其附件的文本以及社交关系很有用（谁给谁发邮件，发送频率如何）。
- 表单和图像：客户寄送的纸质表单被扫描为图像；然后，使用光学字符识别（OCR）技术，从页面中提取单词。
- 元数据：关于数据的数据。通常是文档或文件的属性。包括创建日期、创建者、上次访问或更新时间、标题、关键字等。还可能包括从文件本身提取的信息，例如用于拍照的相机。

如果您需要索引这些外部内容源，那么独立搜索引擎可能很有用。

## 定期索引

这些连接器通常是基于拉取的。也就是说，它们按定时间隔为每个数据源运行。因此，它们始终是过时的。对于大量内容来说，这不是问题，例如很少更新的产品（除了其可用性方面）。但是，对于组织的内部流程数据，当然也包括金融服务或实时国防数据馈送，过时的内容可能导致财务损失，或者在后一种情况下，会对人员造成伤害的风险。

在这种情况下，您可能希望将数据推送到共同的数据平台上。NoSQL 数据库非常适合此目的，尤其是在存储大量多样化数据时。

如果 NoSQL 数据库具有内置搜索引擎，则可以在数据更新的同时更新其索引。

许多 NoSQL 数据库嵌入了第三方搜索引擎（例如 Solr），但不提供实时更新的索引。如果您需要绝对实时的索引集，则需要一个具有内置搜索引擎的 NoSQL 数据库。

![](img/2afea990c282e97644b1fafcb6223852_341_0.png)

## 警报

实时索引的一个优势是使警报触手可及。
*警报是指保存查询，当新文档到达并与保存的查询匹配时，用户会收到警报框。*

在以下情况下，这特别有用：

- 用户完成手动搜索，并希望在新的匹配内容到达时收到通知。
- 这对于人类专家信息分析用例（无论是商业性质还是其他）特别有用。或者想象一下，一笔业务交易正在等待某些匹配内容的到达以允许流程继续（例如，新客户的地址证明文件）。
- 如果内容与查询匹配，则需要对其进行处理。这在实体提取和丰富中很常见。
- 一个很好的示例是匹配地址，以便在地理空间坐标嵌入记录中。这使得地理空间搜索成为可能，而不仅仅是文本搜索。

![](img/2afea990c282e97644b1fafcb6223852_342_0.png)

在大多数搜索引擎中，保存搜索以用于警报时，只能使用搜索功能的一个子集。请确保您的搜索引擎支持您希望用户能够用于警报的所有常见查询类型。

![](img/2afea990c282e97644b1fafcb6223852_342_1.png)

### 使用反向查询

反向查询是指你说“给我所有与此文档匹配的保存搜索”，而不是“给我所有与此搜索匹配的文档”。支持成千上万（而非仅少数）搜索警报的搜索引擎会采用特殊的反向查询索引以确保可扩展性。反向索引是指将搜索保存为文档并对其搜索计划进行索引。这种方法在系统中有新记录到达时，可实现快速候选匹配。

### 撮合查询

您还可以将反向查询与正常的前向查询相结合。当记录既包含搜索条件又包含数据时，这样做很有用。这种行为在撮合查询中很常见。

以下是撮合查询的一些示例：

- 找工作的人对他们寻求的工作有标准；同样，雇主对所寻求的职位也有标准。
- 约会网站包含关于个人的信息，以及这些个人在撮合时的标准。

仅靠手动查询或警报无法满足这些查询；相反，它们需要前向查询和反向查询匹配的组合。

以下是搜索引擎可能处理此类匹配的示例：

- 1. 新工作通知被添加到网站。
- 2. 因为通知与用户的求职标准匹配，所以向用户发送警报。
- 3. 在发送警报之前，警报处理代码会检查以确保该人员也符合雇主的标准。
- 4. 如果匹配，则向用户发送警报。

单独的警报流程还可以向雇主发送有关相关新求职者的信息。

撮合查询可以通过夜间批处理完成，但这会导致匹配的前置时间较长，在某些情况下（例如网络上的短期拍卖列表）这是不可取的。

## 第 25 章

## 企业中的搜索引擎

### 本章内容

- 查找非结构化数据
- 提供用户友好的搜索体验

为本地计算机文件提供搜索引擎功能很容易，为网店前端添加基本文本搜索也是如此。

当您尝试在多个信息源之上提供单一搜索应用程序时，事情开始变得非常复杂。不仅数据格式不同，各个系统也不同。

某些数据在搜索结果中必须包含文本摘要；其他数据需要图像预览。每个数据源都会显示其自身数据的一组方面。这些方面（或搜索字段）中的一些在不同系统之间可能相似。每个系统中的安全访问规则也不同，需要一个中心化的身份和权限概念，才能在搜索应用程序中有效映射。

这就是为什么企业搜索——即在大型企业的信息存储中进行搜索——是一个难以解决的问题。但是，您可以通过多种方式来缓解这种复杂性。

在本章中，我将讨论在大型企业中应用搜索的独特问题，以及使如此复杂的系统对最终用户可访问的方法。

## 搜索企业

Web 搜索引擎长期以来不得不索引网页、图像、PDF 文件、Word 文档和其他格式。因此，企业搜索解决方案的主要问题源于源系统之间的差异。




架构（内容所在的系统）和可用数据的多样性。例如，从多种来源轻松汇总不同数据所需的功能以及以一致方式管理该数据索引的方法，存在很大差异。

在本节中，我将讨论通常包含需要搜索的有用数据的各种系统，以及如何识别由于这些系统之间实现差异而产生的挑战。

## 连接到系统

如我在第 24 章中详细讨论的那样，许多企业搜索引擎为源系统提供开箱即用的连接器；IBM OmniFind、HP Autonomy 和 Microsoft FAST 都为常见系统和数据库提供连接器。

这些连接器提供了一种从多个来源将数据拉取到单个存储库的简便方法——无需自行编写集成代码。缺点是这些连接器始终按定时运行；它们不会显示企业所有数据的确切实时状态，这与 Web 搜索引擎的工作方式非常相似。

在某些情况下，您最好将所有非结构化数据整合到一个通用数据库平台中。NoSQL 文档数据库非常适合这种情况，因为它们提供了一种无模式的方式来存储来自各种系统的数据。

这种数据整合还意味着，您可以用单一的企业数据平台取代为自定义应用程序提供支持的多个数据源，从而降低成本。另一个好处是，您不会重复存储数据，这与传统搜索引擎不同，传统搜索引擎中主数据存储的自身索引与搜索引擎是分开的。

最后，因为具有搜索功能的数据库知道新数据何时到达，所以数据与搜索索引之间存在实时性，或者至少是改进延迟的可能性。

## 确保数据安全

一个常被忽视的问题是，将不同存储的安全模型映射到用于锁定搜索应用程序中信息的通用模型上。

关系数据库的安全模型与企业内容管理系统截然不同，而企业内容管理系统又与网络文件共享不同。

能够将一个系统中的角色和用户与其他系统中的角色和用户进行协调，对于确保数据安全至关重要。如果操作不当，最好的情况是搜索结果中仅显示文档的存在（例如，其标题或源系统 ID）。这被称为 *误报*，因为当用户尝试访问源文档时，会被告知没有权限这样做。对于高安全性系统，您甚至不希望用户知道文档的存在！

现在来看最坏的情况。如果有人在查询中使用“合适的”搜索词，本应受到保护的文档的整段内容将在搜索结果的“摘要”中泄露！显示与查询匹配文本的“摘要”可能包含 30 个单词。用户可以不断在每个摘要中输入最后三个单词，以揭示接下来的 30 个单词——直到读完整个文档！

在 *企业搜索应用程序* 中，创建并强制执行标准安全模型和审计检查以防止数据泄漏至关重要。在一定程度上，整合的单一数据库比通过角色映射连接到单一搜索引擎的多个系统更容易保护（如果记录安全由数据库本身提供）。

## 创建搜索应用程序

搜索已成为我们在网站上查找信息的默认方式。您不再在网站上点击浏览部门和类别来查找所需内容；相反，您只需在搜索栏中输入所查找内容的描述即可。

因此，提供用户友好的搜索体验对于确保客户快速找到您的产品且产品适合他们至关重要，这在销售方面也对您有帮助。

在本节中，我将讨论用户如何访问系统，既包括从界面可用性角度，也包括用于帮助用户定位最相关结果的常见搜索引擎功能。

## 配置用户界面

许多 *企业搜索引擎* 提供自己的 Web 应用程序来搜索其目录。您可以配置应用程序以进行品牌化，并可以根据网站的用户界面样式和布局设计其导航系统。

一些搜索引擎提供 *小部件* —— 可嵌入到网站中的小型 JavaScript Web 应用程序代码片段。如果您希望对网站外观进行精细控制，但又不想完全从头开始编写搜索 Web 应用程序，那么这是一种不错的方法。

其他搜索引擎（尤其是嵌入在数据库中的搜索引擎）提供 API，这为您提供了一种轻松访问高级搜索功能的方法，而无需自己创建整个用户界面。

但是，对于复杂的自定义应用程序，您可能不得不采用 API 方法并编写自己的应用程序；否则，您的网站最终可能看起来像竞争对手的网站。

## 优秀搜索 API 提供的功能

用户不仅仅想要一个用于输入搜索文本的空文本字段。他们需要关于使用哪些术语或短语以及如何深入搜索结果的指导。优秀的搜索 API 提供以下一些或全部功能：

- **建议：** 用户输入时出现的短语或条件。建议可能来自搜索索引中的短语，也可能基于先前或常用的搜索术语。

- **方面：** 方面是从匹配的搜索结果中列出的字段及其最常见值的列表。它们显示整个搜索结果（而不仅仅是第一页显示的十个结果）中特定字段的值以及该值的普遍程度。方面非常适合缩小结果集范围。

- **语法：** 一种丰富的默认或可配置搜索语法，易于使用，并能在用户使用时表达对搜索体验的便捷控制。以下是一些示例：
  - 使用双引号指定短语
  - 带括号的 AND 和 OR 关键字以指示复杂的布尔逻辑
  - 否定字符 (-) 以排除搜索术语

- **摘要：** 用于文本搜索。摘要是匹配文本的一个或多个简短部分，其中突出显示了匹配的搜索术语。

![](img/2afea990c282e97644b1fafcb6223852_348_0.png)

- **相似结果：** 对于显示的每个搜索结果，还列出与此搜索结果最相似的三条记录。相似结果匹配对于识别结果中内容紧密相关的常见文档集很有用。

- **预览：** 用于图像或文档。这些是匹配图像、文档封面或 PDF 首页的预览，在搜索结果中显示为缩略图。

## 通过分析超越基本搜索

与仅提供十个最相关的搜索结果相比，有时向用户显示关于结果的统计信息更为合适。使用方面是返回有关搜索结果集信息的最典型示例。图 25-1 显示了 Amazon 如何使用摘要来辅助导航。

如图 25-1 所示，儿童图书类别方面具有许多值（显示十个，更多可用），每个值都有一个匹配结果的计数。例如，儿童图书科学幻想和奇幻值的计数为 419 个匹配搜索结果。这些可点击的方面值允许用户深入数据集。

但是，在某些搜索引擎中，您可以配置前述机制以提供文档值的其他汇总统计信息。以下是一些可以从方面或其他范围索引计算中得出的统计信息：

- 匹配特定方面值的结果计数。
- 儿童阅读年龄组的年龄分段（请参阅图 25-1 中的儿童图书年龄范围）。
- 按病症名称分组的医疗记录搜索中被诊断人群的平均年龄。
- 搜索结果在全国范围内的地理分布，通常显示为热图或颜色编码的县/州/国家。
- 搜索结果中不同字段的共现。例如，特定演员在搜索结果的每个类型中出现的频率。这是双向共现的一个示例。




图 25-41：显示事实的 Amazon 搜索结果。

amazon.co.uk ... 图书 ... 高级搜索 ... 搜索 ... harry potter ... 搜索

1-16 of 1,274 results for Books: Children's Books: 'harry potter'

- 显示以下结果
- 所有类别
- 儿童图书
- 儿童盲文与双视觉...
- 动作与冒险故事...
- 动物故事...
- 经典...
- 漫画与图像小说...
- 早期学习...
- 童话...
- 奇幻...
- 恐怖...
- 幽默...
- 神话与传说...
- 诗歌...
- 宗教与节日...
- 校园故事...
- 科幻...
- 青少年与青年成人...
- 儿童幽默...
- 儿童恐怖...
- 查看更多

《哈利·波特与魔法石》: 17 (哈利·波特 #1) 作者 J.K. Rowling (2014 年 9 月 1 日)

£3.65 平装 ... 超过 £20 的订单免费配送 ... 库存仅剩 1 件 ... 其他格式：精装, 有声 CD

![](img/2afea990c282e97644b1fafcb6223852_350_0.png)

某些搜索引擎支持 N 方式共现，这对于发现你未曾知晓存在的模式特别有用。示例包括在 Twitter 上与其他产品或医疗状况一起提及的产品。

所有这些计算都通过仅访问搜索索引以高速执行。这些计算可以作为以下之一进行：

- 搜索结果的一部分（例如用于分面或热图）
- 对相同索引的独立统计操作（例如共现）

在数据集上提供分析的典型方式是将责任委托给 Cognos、Business Objects 或 Tableau 等商业智能工具。这些工具的问题在于，它们通常从数据存储中提取信息，并对数据的存储副本执行分析。这称为数据仓库。问题是信息不是实时的；通常每 24 小时只更新一次。

如果 BI 工具不拉取数据副本，那么进行广泛分析会影响底层数据库或搜索引擎的性能，这对提供分析功能的硬件和软件许可成本有明显影响。商业智能 (BI) 工具通常按用户收费，使得最终用户应用程序的成本过高。

使用数据库或搜索引擎的内置分析功能可能是更好的解决方案。与其将大量数据转移到 BI 工具，不如在搜索索引的内存副本上执行快速计算。

这样做可以支持许多用户同时进行搜索和分析工作负载。金融服务和政府领域的许多组织正在研究具有搜索功能的 NoSQL 数据库，以便为其数据提供近实时分析，而无需复杂的独立 BI 或数据仓库基础架构。

## 搜索引擎用例

### 本章内容

- 使客户能够在线找到您的产品
- 充分利用企业的所有数据
- 支持主动的用户工作流程

搜索应用在所索引的信息类型以及用户与搜索引擎的交互方式上差异很大。例如，酒店预订网站与 eBay 网站大相径庭，而 eBay 网站又与 Amazon 网站不同。每个用例都有其特定的功能和方法。

在本章中，我将讨论在应用程序中提供用户友好搜索功能以及实现应用程序所需行为所涉及的某些方面。

### 搜索电子商务产品

销售界有一句老话——“客户不仅需要你的产品，他们还需要知道自己需要你的产品。”然而，诀窍在于不仅将客户引导至与其搜索词最相关的产品，更要引导至他们真正需要的产品。

最简单的搜索形式是单一产品目录搜索；例如，在 Amazon 上搜索打印机墨粉。

在本章中，我将讨论如何使用搜索引擎为电子商务网站提供产品搜索功能。

### Amazon 类型的目录编目

许多人（包括我自己）都将 Amazon.com 视为网上购物的首选之地。一些关键功能使其成为首选之地，而这些功能与可用产品的种类或 Amazon 的规模无关。

相反，这些功能更具个人化特点。例如，当我搜索某个特定主题的书籍时，Amazon 会让我知道其他人对这本书的看法，以及它与类似书籍相比如何。我也欣赏基于其他购物者购买记录的相关推荐。（我认为 Amazon 搜索技术的这一方面准确得令人毛骨悚然。）

推荐列表通常不是人们期望从搜索引擎界面中看到的内容，但从本质上讲，推荐完全由搜索索引驱动。这种搜索不是针对产品本身，而是针对购买记录、订单历史以及我查看但尚未购买的产品。

### 地理空间距离评分

每个知名酒店网站都提供基于搜索的界面，显示酒店摘要信息，并且通常还显示结果的地图视图。位置搜索功能称为 *地理空间搜索*，我将在第 25 章中介绍。

图 26-1 显示了 trivago 网站，这是我寻找酒店优惠的默认网站。它提供 *搜索联邦*，而不仅仅是其自身索引。通过搜索联邦，trivago 在广泛的酒店网站上执行搜索并显示汇总结果——它本身不存储酒店可用性信息，而是向各个酒店提供商的网站发起请求。

图 26-1 视图中有趣的地方在于，结果的顺序不是由酒店描述中的某个字段决定的，而是由字段信息与我的搜索条件之间差异计算出的值决定的。

我并非只要求所有位于特定区域内的酒店；我要求计算它们到中心点的距离，并用于排序。

有些搜索引擎更进一步，允许你获取此地理空间距离并用其影响相关性评分。我可能更喜欢更近的酒店，但希望此因素与评分良好的酒店进行权衡。因此，如果评价好得多，网站的搜索引擎会推荐距离更远但相关性更高的酒店。

![](img/2afea990c282e97644b1fafcb6223852_354_0.png)

图 26-1：按地图上的距离排序的 Trivago 酒店搜索结果。

## 企业数据搜索

能够将不同类型的数据整合在一起，同时提供单一搜索界面，是 *企业搜索* 中的主要挑战。

在本节中，我将讨论在现代企业中发现和提供一致搜索界面以覆盖各种信息存储所面临的挑战。

### 存储 Web 数据

Web 数据包括网页上的文本、页面上显示的图片以及页面上链接供下载的文件。能够从网页标记中提取文本，同时保留段落以及摘要或标题的概念，是 Web 搜索索引器的基本功能。

Web 数据还要求从二进制文件中提取元数据和文本。图片拍摄时间、使用的相机以及分辨率现在都是常见的搜索条件。

同样，能够从 PDF 和 Word 文档中提取文本以及作者和出版商等元数据，对搜索应用也很有用。

### 搜索企业数据

大多数企业数据仍然存储在人们的笔记本电脑、网络文件共享中，或者越来越多地存储在电子邮件和即时消息中。了解这些数据类型之间的相似性和差异性是创建用户友好搜索体验的关键。

一个很好的例子是按人员搜索。这可能是电子邮件中的电子邮件地址、文档作者字段中的人员全名，或即时消息中的员工 ID。能够将所有这些不同来源识别为同一个人，是 *企业搜索引擎* 中一项有用的功能。

如我在第 25 章中提到的，将不同数据源的安全模型调和为单一搜索安全模型并强制执行审计，对于防止未经授权访问搜索引擎中的企业数据至关重要。





## 搜索应用程序数据

许多应用程序包含自己的搜索功能。您可以通过以下两种方式之一为这些信息提供单一搜索界面。您可以

- 将信息或其摘要整合到中央搜索引擎中。
- 联合查询，实际上对一组来源中的每个来源执行一次查询，并整合和解释结果，向用户显示一个搜索结果集。

由于应用程序版本和功能会随时间变化，设置和维护联合搜索引擎很复杂。例如，每个应用程序都提供自己的搜索功能子集，这些子集可能与中央搜索语法匹配良好，也可能不匹配。在实现搜索联合时，您通常最终会得到功能的最小公约数。

整合索引在存储上确实成本更高，但它允许对索引的内容以及向最终用户暴露哪些搜索功能进行精细控制。此外，您可以将多个数据库整合到单个数据和搜索平台中，与搜索联合方法相比，这可以降低成本。

## 警报

用户不想浪费时间盯着搜索界面并按刷新按钮。同样，在等待新内容到达时暂停的冗长复杂业务流程可能难以管理。

使用搜索警报，可以保存搜索，并配置操作，以便在匹配搜索条件的新内容到达时执行有用功能。

在本节中，我将讨论警报可以用于支持更主动、更灵敏的工作方式的各种有趣方式。

### 实现主动工作

想象一名高级警察调查员，其工作需要监控城市某一区域的所有毒品相关活动。如果这名调查员每天都要浏览报告和逮捕记录，他就无法有效工作。对他更好的方法是在所有这些内容的搜索查询中包含特定的相关术语，例如，感兴趣的组织和个人的名称、他工作的地理空间区域、毒品名称等犯罪术语，或者人们的绰号。

通过将他精确的信息查询要求保存为警报，调查员会在新的相关信息到达时收到通知，从而缩短对新信息做出反应所需的时间。

### 找出坏人

使用前面的情报收集场景，长期调查官员可能会了解到可能预防犯罪的关键且可操作的情报。同样的机制可以用于公共数据源。从公共来源收集信息称为开源情报。这里的“开放”是指信息已发布到网络上，获取时不需要特殊描述设备或法律搜查令，包括从Twitter、Facebook、data.gov和其他公开可用来源中挖掘感兴趣数据。

当新数据到达时，NoSQL数据库可以在将数据添加到搜索引擎索引并使其可供情报官员使用之前，执行一些分析和丰富功能。这样，官员就不必手动进行丰富，浏览段落文本并高亮和标记关键术语和短语，最终他会得到一组丰富的搜索字段，以最少的人工工作保存用于搜索警报。

另一个例子是在军事背景下。假设，通过使用警报，一名特工发现一名感兴趣的人不在当前行动的目标区域，而是在完全不同的地点。这些信息可以防止任务失败，甚至可能避免平民伤亡。此外，数据可以带来更好的资源利用。

在国防和情报搜索用例中，结合一系列功能很重要，尤其是地理空间搜索。知道事情发生的地点和时间是规划行动的关键。同样重要的是物理对象（如人和地点）之间以及无形对象（如会议、组织层级和影响力社交网络）之间的链接（关系）。这种新兴方法称为基于对象的情报，包括全文、地理空间和语义（事实和关系网络）搜索的方面。

## 搜索引擎类型

### 本章内容

- 索引和搜索文本
- 创建二级索引
- 应用旧版产品
- 实现JSON搜索

搜索引擎与其索引的内容种类一样多样。五到十年前，大型软件公司收购了面向企业数据的企业级搜索引擎。这些搜索引擎大多已过时，或嵌入在其购买者使用的应用程序中。

在此期间，Google已成为网络爬虫和搜索领域的主导者。通过Google搜索设备（GSA），其专利算法和简单搜索界面在公共网络和企业网站上提供了充足的服务。

开源项目应运而生，吸取了网络搜索技术的经验教训，弥补了停滞不前的企业搜索引擎留下的空白。这些开源产品目前正在快速发展，并且为了实现规模化，正在整合许多NoSQL数据库的架构设计特性。事实上，许多搜索引擎通常集成到NoSQL数据库中，以提供非结构化搜索。

在本章中，我将讨论这些搜索引擎的用途，以及它们如何与NoSQL数据库一起使用或替代NoSQL数据库。

## 使用常见开源文本索引

Apache的Lucene是最流行的开源索引和搜索引擎技术，自1999年以来一直存在。它用Java编写，是一个轻量级库，旨在纯粹对字段中的文本进行索引并提供对这些索引的搜索功能。

在本节中，我将讨论文本索引方面的挑战，以及通常用于解决这些挑战的软件。

### 使用Lucene

Lucene执行文本索引和搜索；它不是一个端到端的搜索引擎。这意味着其开发者专注于构建一个非常灵活的索引机制，该机制支持索引文档中的多个字段。

Lucene不包括网络爬虫、二进制文本提取器或高级搜索功能（如分面）。它纯粹用于全文索引和搜索，并且做得很好。

Lucene的关键创新在于它是一个可嵌入的库，允许您为全文搜索索引广泛的源数据。它本身就为许多搜索引擎和网站提供支持，并被嵌入到这些产品中。

### 分布式Lucene

Lucene不是分布式搜索服务器环境。相反，您向Lucene提供要索引的文档字段中的文本，它允许搜索针对索引运行。这种灵活性使其适用于广泛的用途。

要为TB级数据提供索引，您需要选择一个使用类似Lucene的库进行全文索引的开源搜索引擎，幸运的是，有几个可供选择。最流行的是Apache Solr和Elasticsearch。

这些搜索引擎处理集群和分布式查询的方式与我在这本书其他地方讨论的NoSQL数据库相同。但是，Solr和Elasticsearch等产品不是数据库，而是持有文档摘要和索引并分发这些数据片段。

## 评估Lucene/SolrCloud

SolrCloud为Lucene提供高可用、容错的分布式索引和搜索层。您可以使用SolrCloud使Solr集群执行以下操作：

- 创建多个副本分片搜索，这些搜索可以分布在持有相同信息的不同服务器上，提供更快的查询响应时间。
- 创建多个主分片，以便数据可以分布在多台机器上，从而减少每台机器的索引数量并优化写操作。它还增加了可以放入内存的索引量，从而提高查询时间。

SolrCloud（Solr 4版本及以上）运行主从复制机制。这意味着写入在本地发生，并最终推送到所有副本。因此，Lucene/Solr集群最终是一致的——客户端可能一段时间内看不到新文档或更新的文档，但通常只有几毫秒。如果您绝对需要数据的最新视图，这种延迟可能是一个问题。一个很好的例子是当您查找刚刚完成的最新十亿美元交易时。

Solr还充当NoSQL数据库，允许写入和提交文档。它们还可以在不进行完全替换的情况下进行修补，类似于文档NoSQL数据库中的情况。

![](img/2afea990c282e97644b1fafcb6223852_360_0.png)

需要手动提交以确保文档写入事务日志，因此在发生服务器故障时得到保留。

SolrCloud使用Apache ZooKeeper来跟踪集群状态，并在发生服务器故障时选举新的主分片。这可以防止同一集群的两个部分独立运行的“脑裂”。

Apache还建议您以高可用方式设置ZooKeeper，分布在一组服务器上。这称为ZooKeeper集群。Apache还建议在专用硬件上这样做，因为如果不这样做，您将不得不重新启动ZooKeeper来修改和执行更新。如果它也位于Solr机器上，将发生强制故障转移。

所有新的数据库客户端应用程序都需要连接到ZooKeeper，以确定集群状态并执行查询。要确保您的SolrCloud实例高可用，您必须在多台机器上设置ZooKeeper集群。否则，您将拥有一个非常稳定但无人能查询的SolrCloud集群！





Solr不处理灾难恢复集群。当前建议是设置两个彼此毫不知情的SolrCloud集群。在添加文档（更新索引）时，必须将更改提交到两个集群。因此，应用程序开发人员承担建立一致性的负担。

不过，SolrCloud是一个稳健的分布式搜索平台。它超越了Lucene所提供的功能——它不仅仅是一组分布式索引。这些功能使Solr成为领先的开源搜索引擎，将吸引许多企业Java应用程序开发人员。SolrCloud提供：

- 分面导航和过滤
- 地理空间搜索，包括点和多边形
- 结构化搜索格式以及自由文本搜索语法
- 文本分析
- 动态字段，允许将新字段纳入现有索引而无需重新配置整个系统
- 同一字段的多个搜索索引配置
- 可配置缓存
- XML、JSON、CSV和二进制文档的存储
- 使用Apache Tika从二进制文档中提取文本，并使用Apache UIMA提取元数据

Solr可通过基于HTTP的API访问，允许任何编程语言使用搜索平台的服务。

## 结合文档存储和搜索引擎

保证数据库配合实时高级搜索引擎获得最高写入性能的方法是使用本身就是搜索引擎的数据库。MarkLogic服务器在NoSQL数据库领域独树一帜，因为它从一开始就采用搜索引擎索引技术构建，而不仅仅是用于存储和检索数据，然后再在后期添加搜索索引和查询执行。

MarkLogic服务器在设计上将数据完整性和一致性放在首位，同时也支持由数百台服务器组成的高可用集群。

在本节中，我将讨论MarkLogic服务器的搜索索引和查询方法。

## 通用索引

MarkLogic服务器中一个有用的功能是通用索引，它能够立即启用搜索。当文档添加到MarkLogic时，某些信息会自动被索引，无需特殊配置。此索引信息包括

- 文档中的所有元素和属性
- 元素内元素的父子关系
- 每个元素和属性的精确值
- 单词、词干和短语
- 文档上的安全权限
- 所有关联属性，包括集合以及创建和更新时间，这些存储在XML文档中

通用索引允许将任何（XML或JSON）内容添加到数据库并立即用于搜索。在加载未知内容集并需要在添加专用索引之前浏览它的情况下，这特别有用。

MarkLogic服务器还支持对200多种二进制文件类型进行文本和元数据提取，包括常见的办公文档格式、电子邮件以及图像和视频元数据。

## 使用范围索引

加载数据并通过通用索引浏览后，您可以开始添加数据感知索引，这些索引通常被称为NoSQL中的二级索引。

通常，范围索引设置在数值和数据类型上，以支持范围查询。范围查询包括一个或多个小于和大于操作。

您可以通过存储一组有序值及其关联的文档列表来设置范围索引——例如，通过获取两个日期值之间的一组文档ID来确定九月的所有新闻文章。

## 对内存数据进行操作

MarkLogic服务器中的索引缓存在服务器内存中，使用任何可用的备用内存容量。这使得对该数据的操作非常快速。除了范围查询，您还可以使用范围索引进行排序和分面导航。

您还可以使用范围索引对一组结果中的字段值执行数学函数。最常见的计算是统计提及特定值的文档数量，用于计算分面。

还支持其他操作，包括求和、平均值（均值、众数和中位数）、标准差和方差。您还可以用C++编写用户定义的函数并在运行时将其插入MarkLogic服务器，以提供自定义的复杂范围数学计算。这种方法类似于Hadoop的数据库内MapReduce操作，但速度快得多，且没有大型Hadoop安装的负担。

范围索引的其他操作包括计算搜索结果的热图密度，这些密度可以叠加在地图上。您还可以执行共现计算，这允许您取每个搜索结果中的两个或多个字段，并查看它们的值同时出现的频率。这对于发现模式很有用，例如Twitter上提到的医疗状况与产品之间的关联。

## 检索细粒度结果

大多数搜索引擎提供对整个文档的搜索查询。然而，MarkLogic服务器允许您指定文档的子集并对其进行搜索。当您希望将搜索限制在特定部分，而不是搜索整个文档或单个字段时，这特别有用。示例包括书籍摘要、文章评论，或者仅仅是推文的文本（推文实际上有几十个字段；它们不仅仅是一段简短的文本）。

## 评估MarkLogic

MarkLogic服务器是一个企业级NoSQL数据库，提供企业级关键任务应用程序所需的功能。MarkLogic服务器更看重数据的一致性和持久性，以及在数据上执行丰富功能，而非添加新数据和查询数据的吞吐速度。

如果您有复杂的搜索需求，包括全文、无模式、二进制内容、XML和JSON、实时警报，以及对数百TB关键任务数据的文本、语义和地理空间搜索支持，那么我建议您了解MarkLogic服务器。

同时兼具搜索功能的数据库的缺点是，与HP Autonomy、IBM OmniFind和Microsoft FAST等传统企业搜索平台相比，其前端用户界面功能不足。

MarkLogic确实提供基于HTTP的API，支持文档操作和结构以及自由文本语法搜索，但您必须自己开发用户界面。

MarkLogic包含一个应用程序构建器Web应用程序，您可以使用它来配置基本的搜索Web应用程序。在便捷的向导驱动界面中，该向导生成的应用程序非常简单，始终需要通过代码进行定制才能创建最终的生产就绪应用程序。

MarkLogic提供一系列开源语言绑定，包括Java、JavaScript、C# .NET、Ruby on Rails、C++和PHP。这意味着您可以将MarkLogic服务器插入到您选择的应用程序堆栈中。

MarkLogic服务器在不提供自然语言处理（NLP）功能方面确实落后于其他企业搜索平台——例如，将“Hotels in London”拆分为“hotel”的产品类型查询和匹配伦敦中心附近酒店的地理空间查询。

虽然它是一个闭源项目，但MarkLogic提供详细的文档和免费的在线培训课程。美国、欧洲和日本也有MarkLogic的聚会。

MarkLogic服务器是各种分析师报告中唯一提到的NoSQL数据库产品，这些报告涵盖数据管理和搜索，来自一系列分析公司。

## 评估企业搜索

当今企业中部署了许多传统搜索引擎。在决定采用它们，或用现代替代方案替换它们以配合NoSQL数据库使用时，了解可用的选项很有用。

以下是最常用的传统企业搜索引擎：

- HP Autonomy，包含Verity K2搜索引擎业务
- IBM OmniFind
- Oracle EndeCa
- Microsoft FAST

这些搜索引擎近年来作为独立产品没有进行重大开发，但已嵌入其赞助公司的其他产品中。

在本节中，我将描述这些搜索引擎在当今企业中的常见用途。

### 使用SharePoint搜索

挪威的FAST公司曾是企业搜索领域最新的参与者，直到被微软收购。FAST现在已集成到微软的SharePoint平台中，不再作为独立搜索平台提供或支持。

### 集成NoSQL和HP Autonomy

HP收购了独立的英国公司Autonomy，并将该软件集成到许多产品中。Autonomy现在是HP旗下的一个品牌。HP Autonomy IDOL搜索平台包含搜索引擎产品。

IDOL拥有超过400个用于搜索的系统连接器，支持超过1000种不同二进制文件类型的文本和元数据提取，以及图像、文档和视频处理功能。

高级功能包括去重，以及创建报告和仪表板。 IDOL还与Hadoop HBase和Hive配合良好。





作为唯一仍以综合搜索产品套件形式提供的企业搜索平台，HP Autonomy 是企业搜索平台领域的领先供应商。

## 使用 IBM OmniFind

IBM OmniFind 曾一度是 IBM 客户中非常流行的搜索引擎。许多人可能熟悉 Yahoo! 桌面搜索应用程序，它实际上是 IBM OmniFind 的一个受限版本，免费提供给桌面用户。

![](img/2afea990c282e97644b1fafcb6223852_366_0.png)

我于 2006 年至 2008 年在 IBM 工作，那时，我们经常在笔记本电脑上使用 OmniFind 来管理客户文档和电子邮件的搜索索引。这是向潜在客户演示软件的好方法——当然，前提是我们要小心搜索的内容。现在，OmniFind 的功能已包含在 IBM Watson Content Analytics 产品中。该产品提供强大的数据分析和仪表板创建功能，尽管从最终用户的角度来看，多年来搜索功能并没有太大进步。

## 评估 Google 搜索设备

Google 提供了一款名为 Google Search Appliance（通常简称为 GSA）的搜索引擎。该设备为企业数据源和内部网站提供了熟悉的 Google 搜索体验。

由于安装简便且许多用户熟悉其功能，GSA 非常受欢迎。它支持常见的 Google 功能，包括分面导航以及有限的一组企业系统搜索爬虫连接器。

其价格基于您为搜索编制索引的文档数量，GSA 需要相当大的初始投资。但是，如果员工需要搜索大量（但不过度庞大）的内部网站，或者外部用户访问某个应用程序，那么 Google Search Appliance 可能非常适合您。

## 存储和搜索 JSON

Solr 和 MarkLogic 支持 XML、JSON、文本、CSV 和二进制文档，并为其提供可搜索的索引。然而，JSON 存储和搜索领域的领导者是 Elasticsearch。Elasticsearch 提供了一个仅支持 JSON 的文档存储，并配备通用 JSON 索引。完整的套件由所谓的 ELK stack 提供，ELK 代表 Elasticsearch、Logstash 和 Kibana。它们都是 Elasticsearch 产品。

Logstash 产品处理日志文件并为其编制搜索索引。如图 27-1 所示，Kibana 提供了一组非常酷炫的仪表板小部件，允许您仅通过 Web 浏览器设计搜索界面。

在本节中，我将讨论 Elasticsearch 的关键功能，以及您可能选择将其部署为搜索平台的原因。

## JSON 通用索引

Elasticsearch 会将您存储在其通用索引中的任何 JSON 文档的每个属性和值都编制索引。除了将值仅作为文本存储之外，Elasticsearch 还会尝试猜测所存储属性的数据类型。

这使得存储和搜索 JSON 文档时能够快速上手。与 Solr 类似，Elasticsearch 构建在 Lucene 索引器和搜索引擎之上。Elasticsearch 提供了一种分布式架构，用于使用 Lucene 为大量数据编制索引。

与 Solr 相比，Elasticsearch 在提供已保存数据的完全一致的主从复制方面做得更好。这意味着所有副本在事务完成后立即与应用于主节点的更改保持一致。Elasticsearch 中的事务日志也会立即提交到磁盘，最大限度地降低了在文档保存后服务器立即故障时丢失数据的可能性。

## 可脚本查询

Elasticsearch 不提供免费的 Google 风格查询语法。相反，您使用 Elasticsearch 特定的 JSON 格式创建结构化查询。

此格式提供返回相关性排名结果的查询和返回与筛选条件精确匹配的筛选器。支持多种查询和筛选条件类型。筛选还允许在筛选器中使用查询。

脚本筛选器允许将简单的 JavaScript 布尔条件作为文本提交并执行，以筛选文档。这些条件还可以参数化和缓存，从而提供类似于关系数据库世界中存储过程的绑定变量的功能。

![](img/2afea990c282e97644b1fafcb6223852_367_0.png)

图 27-1：来自 Elasticsearch.com 的 Kibana 仪表板应用程序。

![](img/2afea990c282e97644b1fafcb6223852_368_0.png)

## 评估 Elasticsearch

如果您需要主要为了全文搜索或范围查询搜索而将数据存储为 JSON 文档，Elasticsearch 是一个不错的起点。ELK stack 允许在吸引人且高性能的前端中非常快速地使用 Elasticsearch 进行日志文件存储、搜索和分析。

不过，除了日志文件用途之外，您还必须将 Elasticsearch 的基于 HTTP 的 REST API 插入到您选择的编程语言和用户界面层中。提供对多种语言的支持。

Elasticsearch 不原生处理二进制文档或 XML，因此如果这些是您的需求之一，那么您需要寻找其他解决方案。Elasticsearch 没有提供用于从其他企业系统或应用程序拉取信息的连接器。

Elasticsearch 处理 JSON 文档的效果确实优于 Solr。这一点在文档中的复杂嵌套树结构和父子关系方面尤其明显。

Elasticsearch 还具有通用索引的无模式特性，不同于 Solr，在 Solr 中您需要专门指示搜索引擎有关索引文档的格式和字段。在 Solr 中，架构更改还需要重启集群——无法在线进行。在 Elasticsearch 中，只要更改不会破坏现有索引，您就可以在线更改它们。

如果您拥有各种不断变化的 JSON 文档并需要对其进行搜索，那么 Elasticsearch 是一个不错的选择。

微软通过其 Azure 上的 DocumentDB 服务进入 JSON 文档 NoSQL 市场，在未来两年内成熟后，这可能成为管理和搜索 JSON 文档更具吸引力的选择。目前，Microsoft DocumentDB 没有全文搜索功能，而是倾向于使用关系数据库世界中的结构化查询语言 (SQL) 查询。如果微软采用其 FAST 数据库技术并将其应用于带有现有通用索引的 DocumentDB 产品，然后允许本地安装，那么 DocumentDB 将成为大型企业部署中一个有吸引力的替代方案。

不过，目前 Elasticsearch 是主导的 JSON 搜索引擎，但它必须进行调整才能超越 Solr 或 MarkLogic，因为两者都支持更广泛的文档格式。

## 第 28 章

## Elasticsearch

### 本章内容

- 使用产品
- 查找支持

Elasticsearch 是 *企业搜索* 产品世界中较新的成员之一。Elasticsearch 内部使用 Apache Lucene 作为核心索引和搜索库，提供一个专为 NoSQL 数据库风格存储和高可用性设计的分布式搜索平台。

在本章中，我将专门讨论此产品，因为 Elasticsearch 相较于传统搜索引擎引入了许多创新。Elasticsearch 还使用几种与 NoSQL 数据库常见的核心架构概念——即其本身具有存储和管理 JSON 文档的能力。

## 使用 Elasticsearch 产品

Elasticsearch 是一款任何人都可以下载和使用的开源产品。Elasticsearch 公司为该产品提供支持，以及包括其产品 Marvel 中的系统管理软件在内的增值产品。这为系统管理员提供了有关 Elasticsearch 集群当前健康状况的信息——因此对于大型、复杂的 *企业* 级 Elasticsearch 安装将非常有用。

在本节中，我将讨论 Elasticsearch 产品及其互补产品生态系统。

## ELK stack

Elasticsearch ELK stack 套件由独立但互补的开源项目组成：Elasticsearch、Logstash 和 Kibana，它们分别承担以下功能：

- Elasticsearch 提供搜索平台。
- Logstash 提供处理功能，并从各种日志文件格式中提取数据。
- Kibana 提供了一种在 Elasticsearch 之上创建基于仪表板的搜索和分析应用程序的简便方法。

使用此产品套件，您可以快速创建 Elasticsearch 应用程序。

## 使用 Elasticsearch

Elasticsearch 是一个功能丰富的搜索平台，能够为 JSON 数据编制索引。源记录——无论是数据库表、CSV 或文本文件，还是从 Microsoft Word 文档中提取的文本——都存储为 JSON 文档并在 Elasticsearch 中编制索引。

Elasticsearch 提供高可用性服务，没有单点故障。即使服务器宕机，服务也不受影响，这要归功于 Elasticsearch 对一致副本和事务日志的支持。这确保了添加到 Elasticsearch 的数据不会丢失，不同于最终一致性系统（如 SolrCloud），在某些情况下可能会丢失数据。

Elasticsearch 提供文档创建、更新、补丁和删除功能，以及丰富的搜索和索引 API。由于这些操作基于常见的 RESTful HTTP 标准，您可以从各种编程语言客户端 API 访问这些 API。

Elasticsearch 使在运行时向集群添加或删除服务器变得非常容易。添加服务器时，分片可以自动重新分布。Elasticsearch 中的分片还会考虑服务器的物理位置——Elasticsearch 感知机器和机架配置以及区域/数据中心物理服务器的可用性；并且它会自动调整分片位置。

安装并运行 Elasticsearch 集群后，您需要长期管理其健康状况。Elasticsearch BV（该公司）提供的 Marvel 应用程序作为单独的商业附加产品，使您能够监控



和管理 Elasticsearch 集群。因此，组织可以在服务上线前发现潜在的性能问题。

Marvel 还让你能够查看历史数据，以便你可以跟踪使用量激增以及随时间间歇性出现的问题。Marvel 还包含一个开发者控制台，允许测试 Elasticsearch 处理的 REST 请求。

Marvel 可供所有从 Elasticsearch BV 购买开发或生产支持计划的人使用，而不是作为开源产品提供。

## 使用 Logstash

在 Logstash 中，自定义格式通过配置文件进行处理。这些文件指定 Logstash 如何处理每个日志文件行，以及如何转换和存储日志文件中的数据。

但是，你可以配置 Logstash 应用程序来处理广泛的常见日志文件格式，包括 Linux syslog 和 Apache 组合日志文件（CLF）格式。因此，你可以获取许多日志文件并在 Elasticsearch 中以一致的方式存储它们，准备好应用搜索和分析。

默认情况下，Logstash 每天在 Elasticsearch 中创建一个新的索引文件。这些日志在午夜重新启动（也称为轮转），这为你提供了一种方便的方式，将你搜索的日志条目限制在索引引用的特定时间段内。

## 使用 Kibana

在以一致的方式存储和索引所有日志信息后，你需要一种方法来切片和分析信息，然后将其展示给最终用户。Kibana 正是为此而生。

Kibana 是一个带有一组可配置小部件（或面板）的 Web 应用程序。你可以在 Kibana 中创建搜索或仪表板页面，而无需编写一行代码！你只需将小部件放置在页面上需要的位置即可。

如图 28-1 所示，你可以轻松在 Kibana 中创建一些引人注目的仪表板页面。你甚至可以创建和共享仪表板页面，并从其他系统导入仪表板配置。

图 28-1：Kibana 搜索仪表板页面。

![](img/2afea990c282e97644b1fafcb6223852_373_0.png)

## 寻找 Elasticsearch 支持

Elasticsearch 由商业实体 Elasticsearch BV 支持。该公司提供支持、服务和附加产品，如我前面在本章中所讨论的。

Elasticsearch 还提供各种云服务提供商，包括 Bonsai.io、Indexito、Qbox.io 和 IndexDepot。

Elasticsearch 拥有广泛且专注的社区基础，支持开发和扩展的创建。社区网站 — www.elasticsearch.org — 包含关于安装和使用 Elasticsearch 的大量信息。

像 StackOverflow.com 这样的在线社区包含数千条关于使用 Elasticsearch 的消息，这些消息对有兴趣使用 Elasticsearch 技术并将其用于特定需求的人很有用。

## 评估 Elasticsearch BV

Elasticsearch 是 Elasticsearch BV 的商标，该公司总部位于荷兰，在旧金山湾区设有主要枢纽，并在全球各地设有分支机构。

Elasticsearch BV 的许多成员还向 Apache Lucene 开源项目提交代码。因此，这些人擅长支持具有复杂搜索索引需求的客户。

Elasticsearch BV 提供开发和生产支持订阅。开发者订阅旨在帮助客户在其自身环境中实现 Elasticsearch，以使其应用程序更加强大。此支持包括 Web 和电子邮件支持渠道、对 Kibana 和 Logstash 的支持，以及访问 Marvel 管理应用程序。

生产支持提供 Silver、Gold 和 Platinum 套餐，每个套餐都有针对事件响应时间的自身服务级别协议（SLA）。例如，Platinum 支持包括 24/7 支持，并保证一小时内响应关键问题。它还包括用于紧急修复的紧急补丁访问权限。

Elasticsearch BV 是 Elasticsearch 部署可用的最全面的合作伙伴，也是 Elasticsearch 专家大多工作的地方。如果你正在考虑将 Elasticsearch 作为一种技术，那么你需要评估为大型企业部署设计的商业版本的成本，以及 Elasticsearch BV 提供的支持。此支持可能因公司所在位置的不同而有所差异 — 因此在承诺使用 Elasticsearch 之前，请务必检查这些问题。

# 第 VII 部分

## 混合 NoSQL 数据库

### *在本部分中 . . .*

- 合并多个类别的功能。
- 创建多功能应用程序。
- 考察混合 NoSQL 产品。
- 访问 www.dummies.com/extras/nosql 获取精彩的 Dummies 在线内容。

## 第 29 章

### 常见混合 NoSQL 功能

### 本章内容

- 在一个产品中合并功能
- 降低成本
- 节省空间
- 加速搜索

NoSQL 数据库正在不断发展。就像关系数据库随着时间的推移添加了数据类型一样 — 例如字符（文本）长对象（CLOB）、二进制长对象（BLOB）和 XML 数据 — NoSQL 数据库也在添加对新数据类型的支持。

如果你读过本书的其他部分，到现在你可能已经明白，本书涵盖的每个数据库（键值、Bigtable、图/三元存储和文档数据库）都可以以不同的方式解决给定的业务问题。例如，为唯一 ID 存储文档既是键值存储的功能，也是文档数据库的功能。

因此，从技术上讲，各种数据库都可以被称为混合数据库，因为它们支持多种数据管理范式。我将本章中的混合数据库列表限制为在多个领域提供重要功能的数据库 — 请注意，仅支持新数据类型并不足以将其归类为混合数据库，除非还提供与该类型数据相关的常见管理操作 — 例如 Bigtable 克隆中的列聚合函数。此外，文档数据库不会自动被归类为键值存储，尽管它们从技术上讲可以针对唯一键存储值。同样，并非所有提供属性值内存缓存的数据库都被归类为列存储。

说了这么多，我的目的是确保无论是我还是 NoSQL 厂商的营销部门都不会造成混淆，让你认为所有 NoSQL 数据库都能为各种问题提供所有功能。相反，如果你确实需要混合方法，我希望能帮助你正确识别并选择合适的 NoSQL 解决方案。

## 多语言持久化的终结

在某些情况下，单个应用程序需要与大型机系统、关系数据库管理系统（RDBMS）和 NoSQL 数据库管理系统（DBMS）进行通信。然而，正如我在第 2 章中提到的，单个应用程序需要多个 NoSQL 数据库管理系统的想法是暂时的，因为 NoSQL 数据库正在迅速发展。例如，OrientDB 有一个融合了三元存储和文档数据库的数据库。如果一个产品就能完成同样的工作，为什么要购买两个产品呢？

当关系数据库管理系统最初成为主流时，它们往往提供不同的优势。例如，有些支持触发器，而有些则具有级联删除功能。随着时间的推移，这些功能在所有关系数据库管理系统中都变成了标准。随着厂商添加新功能以鼓励客户从众多数据库中选择他们的数据库，NoSQL 数据库也将出现同样的情况。

## 一个产品，多种功能

客户可能会发现他们更喜欢单一产品方法，因为一个功能丰富的产品使培训开发人员和管理 IT 环境比使用多个数据库更容易。

单一产品也意味着你不必成为“代码水管工”。你不必想办法将两个不同的系统连接在一起。使用单一产品时，厂商通常会自己完成这些工作。

在 OrientDB 中（我将在本章后面讨论），添加一个带有指向产品的链接的订单文档（例如 product_id=29 文档值）会生成一个三元组，将订单与系统中的产品文档链接起来。此外，当应用程序请求订单文档时，OrientDB 会将此产品数据与订单文档融合。

OrientDB 的制作者通过配置其服务器提供此机制。我想你会同意，不必编写与两个系统通信的代码 — 一个管理关系（三元存储），另一个管理数据（文档存储） — 将为你节省大量时间。





## 最佳方案与单一产品

单一产品方法的主要风险在于，该产品可能在每个领域都提供功能薄弱的功能，而不是专注做好一件事。有时你确实需要高级功能，在这种情况下，你希望使用多个产品。

作为被客户视为“可信赖顾问”的IT专业人士，你的工作是确定在使用多个产品和单一产品之间如何划定界限。

不过，一个应用程序需要每种数据存储类型的十个最常见功能的情况非常罕见。（当然，这并不能阻止业务分析师编写需求，声称该应用程序需要所有可能的功能！）

## 混合方法的优势

混合数据库除了最大限度地减少应用程序IT基础架构中的组件数量之外，还可以提供许多其他好处。在本节中，我将讨论这些额外的好处。

混合方法提供重要优势，包括以下几点：

- **单一战略技术栈：** 实现单一数据层来为所有应用程序提供支持。作为IT专业人士，你可能已经在不知不觉中使用关系型数据库管理系统来做到这一点，但NoSQL意味着无需前期架构设计，这为你创建运营数据库和实现快速应用程序构建提供了灵活性。

- **通用索引 / 无重复：** 存储单个索引，而不是在多个产品中为相同数据建立索引，这很有优势。在企业内容管理（ECM）平台中存储文档意味着索引保存在RDBMS中。索引内容存储在仓库中的搜索引擎中也会存在单独的索引。支持搜索的混合NoSQL系统意味着一组索引，从而降低存储成本并加快重新索引速度。

- **堆栈中更多实时数据（更少的活动部件）：** 因为当信息添加到混合NoSQL文档数据库和搜索引擎时索引会被更新，所以会产生更少的索引以及近乎实时的索引，或者至少它们在事务上是一致的。这种实时索引支持警报和消息传递应用程序，例如`HealthCare.gov`的骨干。

- ✓ **管理简便（更少的活动部件）：** 数据库管理员需要成为其管理系统的绝对专家。所有产品的复杂性都很高，并且会随时间增加。因此，拥有多个产品通常意味着需要多个管理员，每个管理员拥有不同的技能。

### 单一产品意味着更低成本

单一产品提供许多优势。如果你将它们加起来，以下节省成本的措施非常巨大。它们很容易意味着实施新数据库层成本的一半：

- ✓ 应用程序与其持久层之间的集成代码更少
- ✓ 用于在产品之间转换数据格式的ETL代码更少
- ✓ 更低的软件许可、维护和咨询成本
- ✓ 开发人员和管理员的培训成本更低（以及一个用于访问所有数据的API）
- ✓ 更低的薪资成本，因为每个系统所需的专家更少
- ✓ 备份和维护（例如补丁和安全更新）的活动部件更少

采用任何一种NoSQL技术，你都可以获得其中一些好处。例如，能够将数据“原样”加载到无架构文档存储中，意味着更低的ETL（提取、转换和加载）成本。但是，一旦你引入两个NoSQL存储，在它们之间移动数据或合并来自每个存储的数据，仍然比采用单一NoSQL数据库产生更多的ETL成本。

ETL非常昂贵。已经发展出了整个ETL工具行业。还有相关的数据仓库问题。数据仓库之所以存在，是因为单一关系结构在运营和商业智能方面都很难使用。数据仓库以能够实现更快汇总报告和统计的结构存储完全相同的信息。但是，在某些情况下，为相同数据要求两个独立结构可能不是NoSQL数据库的情况。

## 搜索技术如何提供更好的列存储

将搜索技术应用于文档存储以进行分析操作，是混合方法相比单纯IT简化提供额外好处的一个例子。

列存储数据库执行快速汇总计算，并返回整行（记录）的原子数据集（列族）。使用列存储需要将数据转换为行和列结构，并支持某些列族中的多个数据实例（避免像RDBMS中的跨表连接）。

你实际上必须进行一些ETL（提取、转换和加载数据），以便以一种使数据更适合你对其进行的查询和分析类型的方式存储数据。

当Google处理索引Web的问题时，他们没有做的是让每个网站的管理员知道他们必须采用单一结构。相反，Google存储了现有内容，并为其建立索引以便通过搜索检索。

通过将相同的搜索技术应用于文档，混合NoSQL数据库可以提供一组内存中缓存的有序列值，这些值不仅适用于快速搜索、范围查询和排序，还适用于高速分析操作。

因为带有搜索功能的文档NoSQL数据库在更新文档的事务期间也会更新其索引，这些索引也会实时更新，这对于分析平台非常有利。

在考虑用于分析操作的列存储时，不要忽视混合文档和搜索NoSQL数据库，尤其是当源数据已经是XML、JSON或其他文档结构时。

同时具备全面搜索功能的文档存储往往提供一组分析功能。客户，作为客户，总是要求公司用相同的功能做更多事情！

所有常见的聚合算法都已提供：平均值、众数、中位数、标准差等——此外还支持用快速C++编写的用户定义聚合函数，这些函数与数据一起工作，在整个集群中处理数据。

## 语义技术如何协助内容发现

当大多数人想到访问大量文档数据时，他们立即想到搜索。我们已经习惯于使用搜索，以至于我们甚至会应用自己的技术变通方法。

当你在Google上搜索有关健康问题的信息时，你会输入一个你认为会返回正确结果的短语。

如果我担心家人的饮食可能使他们面临心脏病发作的风险，我会访问英国国家医疗服务体系网站www.nhs.uk。它提供一系列优秀的健康常见问题解答。

在搜索栏中，我输入"heart attack"。当我得到一页结果时，我看到第一个结果是描述心脏病发作的页面。点击进入该页面会显示子页面，包括一个关于风险因素的页面。

等等，不过。为什么我没有输入"heart attack risk factors"？这是因为我，和你一样，本能地知道搜索引擎不太擅长理解上下文。

出于同样的原因，人们搜索"NFL standings"而不是"Green Bay NFL record"——他们知道简单搜索会产生更少的噪音，并且我们作为人类可以从一般信息图景（所有NFL排名）导航并筛选到我们只需要的内容（Green Bay的排名）。

因此，理解上下文对于直接导航到最合适的数据非常重要。描述这些上下文的方法是使用本体论，它是一组应用程序用于描述独特信息领域的术语和定义。

这项技术与语义网和三元存储相关。这不是图存储问题，因为你不感兴趣分析链接或主题之间的最小距离；你只是在使用链接。

通常，在发布数据时，你了解其上下文的很多信息。将这些信息添加到数据库中，在以后查询数据时会有所帮助。了解人们之前搜索了什么，并将这些查询作为三元组链接到主题，也可能有好处。

那么，回到我之前的场景。如果我想搜索"heart attack"，最重要的关键词是"risk factors"和"How can I prevent being at risk of a Heart Attack？"通过在上下文中显示此语义信息，与the


内容搜索结果，我可以跳过阅读结果以手动筛选内容的步骤。

这正是谷歌现在所做的。搜索普通人物、地点或组织时，你会在搜索结果旁边看到一个信息框。这些是谷歌从网络信息中筛选出的语义建模事实。

其理念是向人们提供一组答案，而不是一组搜索结果。想象一下，丰富且即时的语义信息将如何让未来的研究人员或学生受益！

如果你有类似的快速发现内容或上下文感知搜索的需求，那么请调研具有搜索功能的混合文档或三元存储NoSQL数据库。

## 第30章

## 企业中的混合数据库

### 本章内容

- 选择合适的产品
- 保持数据完整且可用

在企业中，混合数据库的优势在于比在同一应用中使用多个数据库具有更少的活动部件。这是因为它们是一个单一系统，而不是需要手动集成的独立实体。

不过，仍有难题需要克服。在本章中，我将识别在企业中部署混合NoSQL数据库时需要考虑的关键问题。

## 按功能选择数据库

大多数人喜欢使用勾选列表。例如，勾选标记非常适合用于比较表格，其中多个产品与其价格和功能并列。你可以使用大的绿色勾选标记或红色叉号来帮助识别功能最少的选项；然后采购人员可以在价格和功能之间选择最佳折中方案。

不过，这种“选美比赛”可能会分散注意力。它会诱使采购人员优先考虑可用功能的数量，而非这些功能对组织的价值（或没有价值）。需要的是对组织整体数据管理需求的评估。这应包括对功能重要性的权重（关键、可选、锦上添花）。这种分析更加平衡，能更好地展示技术和业务与组织需求的匹配情况。

在选择混合NoSQL数据库时，这种比较机制尤其重要。这是因为单一产品可能涵盖更广泛的功能范围，但可能不如仅覆盖单一类型数据管理的产品在细节深度上那么深入。

## 确保功能的深度和广度

产品支持的功能数量能让你了解其功能广度，尽管这可能不是判断该功能有多有用的可靠方法。一个很好的例子是全文搜索支持，这是混合数据库比较中的典型条目。它不仅包括单词搜索，还包括多语言支持、词干提取、同义词库支持、复杂布尔逻辑以及一系列其他主题。

在选择混合NoSQL数据库时，广度与深度的论点很重要，因为顾名思义，这些数据库支持比其他NoSQL数据库更广泛的功能范围。因此，确保提供的功能真正具备你所需的功能，而不仅仅是为了避免对产品功能进行彻底分析而设计的勾选框功能，这一点很重要。

我建议将比较分为几个部分，并明确列出你想要的每个功能的重要功能点。这种方法迫使供应商回应你实际提出的问题，最终这个问题是：这个数据库适合我吗？

## 跟踪单一产品的路线图

产品路线图是指对数据库软件即将发布的版本中即将推出的功能或主题的长期展望。通常，产品会对未来2至5年内的2至3个版本提供粗略的大纲。

跟踪单一产品的生命周期很困难，但跟踪你可能用来替代混合数据库的多个产品则更加困难。我已经提到过，如果你有多个需要集成的产品，复杂性意味着更高的成本。当你考虑到每个集成产品都有其自身即将推出的功能路线图，以及当前版本支持到期日期时，情况会更糟。

你必须监控每个产品的路线图，了解你想要利用的新功能。你还需要考虑升级一个组件会如何影响另一个组件的集成。通常，集成代码更新会滞后于主产品更新，因此你不一定希望在新版本发布后立即升级。

不过，如果你不立即升级，几年后，你当前的版本可能不再受支持，这将使你无法为所拥有的版本获得供应商支持。（供应商总是建议升级到最新版本，或至少是受支持的版本，以修复问题。）

混合NoSQL数据库的一个优势是只需考虑单一产品的路线图，这也意味着产品的每个部分都经过彻底测试，以确保其与数据库的所有其他功能协同工作。这样，你就不必担心几个独立产品之间的集成代码在升级周期后是否仍能正常工作。

## 构建关键任务应用程序

将新解决方案投入生产涉及多个问题。企业不会为此押上全部家当，高管们也不会为实现可能丢失数据的技术而赌上自己的职业生涯。在当今世界，要让服务保持在线，停机一天就是毁灭性的。

在本节中，我将讨论混合NoSQL数据库如何通过最小化端到端解决方案的组件数量并简化数据管理任务，使整体系统架构更加健壮。

## 确保数据安全

首要任务是确保数据安全。当数据库指示数据已保存时，你需要得到保证确实如此。这种保证需要ACID合规的持久性保证。数据需要写入磁盘，或至少写入日志，以确保其确实安全。

磁盘需要某种形式的内置故障转移，你可以在单台机器上使用独立磁盘冗余阵列（RAID）来实现这一点。

- RAID 0 是没有数据复制的单个硬盘，或作为单个逻辑磁盘暴露的硬盘阵列，但仍然没有数据复制。这允许比单个硬盘更高的吞吐量，但不提供额外的持久性保证。
- RAID 1 是每个磁盘都有精确副本的配置。
- RAID 10 是两个RAID 0阵列的RAID 1阵列。这提供了更高的吞吐量，并为每个文件保留一个精确副本。
- RAID 5 和 6 是允许将多个磁盘连接并将数据存储两次或三次的技术，但不会将可用存储空间减少一半或三分之二。你通过使用校验位而不是存储数据的完整副本来实现这种节省空间的效果。这带来的缺点是故障后重建新磁盘的时间更长。
- RAID 50 和 60 是将多个RAID 0阵列配置为单个RAID 5 或 6 阵列。这在确保更高数据密度的同时提供了更高的吞吐量。

这些配置在存储空间、存储时间、访问时间和故障后磁盘重建时间之间进行权衡。对于高性能环境，通常使用RAID 10。RAID 50 通常用于高密度环境。RAID 60 重建时间更长且需要更多磁盘，因此使用频率低于RAID 50。

当单个硬盘发生故障时，其中的文件仍可从阵列中的其他磁盘访问。如果系统有热备用磁盘，系统可以在无需管理员干预的情况下管理故障转移。

## 确保数据可访问

有时整个系统会失败，或整个集群在网络中消失。工人和挖掘机是这类故障的最大元凶！他们要么挖断网络电缆，要么切断整个站点的电源。

为了解决这个问题，你可以将数据分发到同一集群中的其他节点（服务器）以及其他站点。通过在集群中使用多个节点并存储多个数据副本，你可以确保集群具有高可用性。




## 操作高安全环境

许多 NoSQL 系统不会立即确保其所有数据都保存在集群的第二个节点上。相反，许多系统是在数据保存后才分发数据。这种方法称为最终一致性，可能导致你仍然丢失数据。

每天都有越来越多的 NoSQL 数据库支持确保其副本在数据库更新范围内保持最新。这需要两阶段提交，基本上是先在本地提交更改，然后再提交到第二个节点（或更多），之后才向客户端确认更新事务已完成。MarkLogic Server 是支持集群内两阶段提交的混合 NoSQL 数据库示例。

不过，在地理上分散的集群之间，常规做法是提供最终一致的副本。集群之间的最终一致性是为了平滑集群间数据流动中的突发或延迟时间。如果不平滑这种延迟，通过互联网将数据复制到另一个集群也会减慢本地站点数据库操作。这就是为什么在多数据中心复制中，通常会在一致性与延迟时间之间做出权衡。

使用仅在第一个集群不可用时才可用的独立集群称为灾难恢复（DR）。可以将一个或多个 DR 站点进行复制，即使副本滞后几秒，也能确保最大服务可用性。

在集群内拥有本地 ACID 合规副本可在硬件故障时提供弹性。拥有跨站点 DR 数据库复制也意味着你不必担心单个站点不可用。确保你选择的混合 NoSQL 数据库同时支持这两种机制，即可确保最大服务可用性。

## 操作高安全环境

当使用独立的技术组件并将它们粘合在一起时，你会遇到的更微妙（但令人恼火）的问题之一是阻抗不匹配，即不同系统对同一数据或概念有不同的看法。

在安全方面，这种不匹配在文档数据库和搜索引擎之间最为明显。许多 NoSQL 数据库支持记录级（文档）安全性。某些数据库还可用于在文档内强制执行基于标签的访问控制（LBAC）。这意味着文档的某些部分可能比其他部分需要更高级别的安全权限或角色才能访问。

独立的搜索引擎通常在集合（文档集）或文档级别提供安全性。因此，这两种机制支持以不同粒度访问相同信息。大多数时候，搜索引擎索引更新会滞后于其链接的数据库更新，这意味着索引也已过时。

在这种情况下，你所能期望的最好结果是一个指向文档的误正指针。使用误正指针时，结果集中会返回文档 ID 或名称，显示你无权访问的文档，或尚未应用安全标签（因此对所有人可见）的文档。

最糟糕的情况是：文档被标记为“机密”，其中一节被标记为“绝密”，且绝密部分泄露。例如，输入碰巧出现在绝密部分的一个词，可能会向具有机密级访问权限的用户显示搜索摘要中该段落的完整内容。绝密部分会显示出来，因为用户对该文档具有适当的访问级别，但搜索引擎“不理解”文档中的章节可能需要更高的安全级别。

强制执行相同安全策略、角色和权限的混合 NoSQL 数据库意味着这种阻抗不匹配是不可能的。无论你是按 ID 获取文档（数据库操作示例），还是碰巧匹配文本短语（搜索操作示例），都无关紧要。混合 NoSQL 数据库将始终针对该文档强制执行相同的安全策略。

如果你需要在高安全环境中运行，那么使用混合 NoSQL 数据库将比集成多种技术更容易。某些混合 NoSQL 数据库（如 MarkLogic Server）用于高安全环境中经过独立认证用于机密信息的系统。这些数据库可能拥有适合各类商业和政府客户的正确安全控制。

## 第 31 章

## 混合 NoSQL 数据库用例

### 本章内容

- 引导读者阅读相关文章
- 编目所有可用信息

许多用例横跨文档 NoSQL 数据库、三元存储和搜索的世界。因此，这些功能的组合构成了最常见的混合 NoSQL 数据库的基础。

在本章中，我将解释这些用例以及它们如何结合每个世界的功能，以便你可以将它们应用于自己组织中的类似用例。

## 数字语义出版

发布和管理每天都在变化的新闻网站很难。决定每篇新闻究竟应该出现在网站的哪个位置更难。关于足球的新闻可能在某个区域相关，但关于足球明星时尚品牌的新闻呢？这类新闻可能属于网站上的多个区域。

传统上，记者及其高级编辑决定新闻故事的发布位置。然而，在节奏快速且不断变化的新闻世界中，编辑和记者很难及时对信息进行分类。

因此，需要一种更具反应性的新闻发布方式。编辑和记者需要对新闻故事中提到的各种实体做出反应，允许这些实体之间的关系驱动信息在出版物中的位置。

在本节中，我将讨论数字语义出版的挑战和可用解决方案。

### 记者与网络出版

在网络出版中，记者传统上被要求撰写故事并为其添加元数据标签，包括

- 该故事与什么相关
- 文中提到了谁
- 相关组织或主题的名称
- 新闻故事在网站上最相关的位置

显然，这些任务需要大量时间和精力。这不像输入人名那么简单；你必须找到在某些组织分类法中存在的精确名称。

网络上的数字语义出版消除了这个问题。数字语义出版是指实体（例如人、地点和组织）及其相互关系驱动提及一个或多个这些实体的文章的位置。这避免了强迫单个记者和编辑手动学习和应用复杂且不断变化的分类法（主题和子主题层次结构）。

因此，数字语义出版为新闻出版商提供了一种将一组相互关联的事实与故事本身分开存储的方式。这样一来，事实驱动导航。这些事实可能包括谁为哪些球队效力、人们属于哪些组织、他们被提及在哪些新闻故事中，以及他们与哪些时尚品牌相关联。

因此，用户只需使用识别故事主题的搜索词，故事就会出现在网站的所有相关部分中。这意味着，在准备故事时，记者不必考虑所有与之相关的项目，从而可以将更多时间用于新闻工作本身。

例如，BBC Sport 和 BBC Olympics 网站在一个复杂的网络出版应用程序中结合了文档存储和三元存储，使其成为数字语义出版的绝佳示例。（转到第 36 章了解有关此 NoSQL 应用程序的更多详细信息。）

## 随时间变化的立法

许多文档会随时间变化，涵盖整个国家的立法也不例外。法律由立法机构修订，由法院澄清。法律的一些元素由国务大臣为特定部门激活（在英国，它们被称为法定文书，类似于美国的行政命令）。激活发生在当天政府决定的时间。

确定在任何给定时间哪些法律和特定条款适用是一项非常复杂的任务。许多立法影响法律体系中的其他现有条款。当你的法律体系像英国那样追溯一千年时，这尤其困难。

www.legislation.gov.uk 网站使用文档 NoSQL 数据库和三元存储来保存立法，以及条款之间的关系和来自议会法案和法定文书的未来和过去修改。该网站甚至会让你了解正在议会审议的立法以及未来日期将激活的即将到来的条款。

这些复杂的相互关系可能出于任何原因在任何法案之间发生，这意味着关系的可能组合在设计时是未知的。因此，对法案内容及其之间关系采用无模式方法是有利的。

## 元数据目录

在许多系统中，用单个新系统替换多个系统既不可能也不理想。当需要对所有可用信息有一个统一视图时，你需要从每个源系统中提取相关数据指针并将它们连接在一起。

这在媒体和情报领域尤其重要。视频和音频文件在各自的专用系统中维护。但是，用户通常希望搜索特定公司的所有节目，以查看对他们有什么相关内容。

在本节中，我将描述元数据目录方法与将源系统数据整合（复制）到单个主数据库以统治它们之间的区别，以及为什么你会考虑在组织中应用元数据目录用例。





## 创建单一视图

也许有一部关于《哈利·波特》的电影，一次与 J.K. 罗琳的电视采访，以及一个采访《哈利·波特》电影演员的联播节目。搜索《哈利·波特》应该显示所有节目，无论来源仓库是什么。

这种单一视图方法旨在提供用户友好的界面。消费者不需要知道内容系统之间存在什么源系统或分离。这使得搜索内容成为一个无缝且一致的过程，并增加了内容被发现和播放的可能性，这对于增加公共和商业广播服务的使用至关重要。

情报机构也会严密保护其信息，但它们必须向其他机构提供其情报报告目录以供搜索。因此，必须将每份情报的高级元数据合并起来，以帮助其他机构发现特定主题上有哪些情报可用。一旦报告被发现，分析人员就可以请求访问他们执行任务所需的源材料。

## 替换旧系统

在创建现有数据的单一视图后，您可能会发现机会来查看较旧的旧系统，并将其关闭以支持新目录。事实上，元数据目录在源系统关闭之前扩展并包含旧系统的完整记录并不罕见。这对于昂贵的大型机系统尤其适用，这些系统以一种方式管理文档，使得从这些系统迁移到关系数据库管理系统（RDBMS）变得困难。这些迁移最好随着时间的推移进行，并以对服务用户透明的方式进行。一种常见模式是为同一数据配置多个 RDBMS 架构，每个架构的组织略有不同，具体取决于访问它们的应用程序。通常，这样做涉及在不同粒度级别上表示数据。

用单个混合 NoSQL 数据库替换这些多个 RDBMS 系统可能是可取的。这样做可以提供以下一个或多个好处：

- 通过一次性存储数据来降低成本
- 更简单的数据管理，通过自动反规范化或在查询时更改视图（称为 *读时架构*）
- 更全面的数据组织心智模型
- 当一个架构需要更改时，复杂性更低
- 下游系统和用户界面的集成点更少

我参与的一个最近的媒体公司元数据目录实现，用单个 NoSQL 混合数据库集群和一个 API 替换了三个 MySQL 数据库（及其庞大的硬件环境），以及构建在这三个数据库之上的大量 API。新系统提供了以下优势：

- 对所有元数据记录进行完全准确的搜索
- 在节目可用性级别对元数据记录进行反规范化，符合用户预期
- 缩短新节目信息上线的可用性时间
- 减少硬件支出
- 更易于维护 API 代码库

当用例正确时，与传统方法相比，混合 NoSQL 数据库方法在维护代码和硬件方面可以节省大量资金。

## 探索数据

在本书的许多用例中，我假设在设计应用程序以访问该信息之前，数据格式是已知的。在大多数情况下，这是一个合理的假设；但是，在某些情况下，在设计应用程序之前可能不知道结构，例如：

- 警察在执行搜查令搜查房屋时从计算机硬盘中获取的数字数据转储
- 被捕嫌疑人手机上的数据和联系信息（在这样做合法的国家！）
- 社交媒体上的消息，其底层数据格式会根据创建它的应用程序而变化
- 来自外部组织的数据馈送，其格式不受您控制且变化迅速（例如 http://data.gov.uk 上每月无预警更改的 CSV 格式文件）
- 大部分是自由文本信息，例如电子邮件和邮寄通信中发现的信息
- 允许非结构化信息的二进制文档（PDF、Word 和 XHTML 文档是典型示例）

上述内容类型范围广泛，但要被访问，必须具备以下两个特征：

- 必须理解文本和元数据结构，或将其转换为可以原生理解和索引的格式（例如 JSON、XML 或纯文本）。
- 至少理解自由文本内容的搜索引擎，但也能理解提取的元数据或文档内在结构（例如推文的 JSON 或 XHTML 网页中的 XML 节点）。

能够执行上述两个过程，使用户能够立即访问所有存储数据的价值，即使内在结构尚未知晓，因此无法构建到系统设计中。这是使用探索应用程序的一个示例。

在更好地理解数据格式后，可以将特定索引和用户界面组件添加到应用程序中，以利用新出现的结构，包括创建日期、作者或拍摄图像的 GPS 坐标等元数据字段。

从第一天起，探索应用程序就能让最终用户利用已捕获的数据。这些数据可以立即搜索，并稍后分析以确定存在哪些字段。这些字段以后可以在应用程序中配置，以便更轻松地对数据进行分类或搜索。这避免了复杂的测试和发布过程，确保系统在首次发布前能够处理所有数据。

支持文档存储和搜索以及二进制文件提取功能的混合 NoSQL 数据库（例如 MarkLogic Server）为构建探索应用程序提供了良好的基础。

## 混合 NoSQL 数据库产品

### 本章内容

- 与语义信息一起管理文档
- 管理文档、搜索、语义和分析

混合 NoSQL 数据库分为两类：

- 使用非关系数据类型和三元组来存储关系及其记录元数据的数据库
- 将搜索与文档结构集成的数据库（无论是键值存储还是文档数据库）

在关系中使用三元组存储方法来提供架构不可知性，反映了 NoSQL 数据库在其自身记录数据模型中提供架构不可知性的方式。记录之间关系的三元组存储方法在一定程度上提供了跨记录信息链接，避免了一些生成反规范化的需求。

OrientDB、ArangoDB 和 MarkLogic Server 都采用面向文档的方法，使用三元组来存储关系信息，无论是在其描述的文档记录内部还是独立于文档记录。

要成为真正的混合 NoSQL 数据库，需要在多个 NoSQL 领域（如文档、三元组和搜索）中具备一定的深度。

在本章中，我描述了混合 NoSQL 数据库用于的最常见的数据管理用例。

## 管理三元组和聚合

我很少对 NoSQL 数据表赞不绝口，但我非常喜欢 OrientDB 在文档数据库和三元组存储之间协同效应方面的简单性。许多 NoSQL 数据库因不必要的复杂或晦涩而受到批评，因此发现一个以紧凑且易于使用的方式解决复杂问题的数据库令人耳目一新。

例如，文档 NoSQL 数据库通常用于实现反规范化，这意味着您不遵循关系模型并将数据拆分为组成部分，而是将所有数据放在单个文档中。

产品订单是典型示例。订单可能包括产品 ID、名称、价格、订购数量、客户和交货详情以及支付信息。将信息建模在单个容器（文档）中是有意义的，以便可以同时访问所有信息。

但是，在某些情况下，将信息视为离散文档仍然有意义。那么你该怎么办？是管理许多反规范化（“可能”是诚实的答案），还是保留原子结构（如关系表），并在查询时将它们拼凑起来？

在查询时合并数据并不好玩，任何在关系数据库中编写过复杂系统的人都会告诉你！复杂的内连接和外连接在查询时很难做对，更难让它们快速运行。

## 从文档生成三元组

OrientDB 为管理这些复合文档用例的问题提供了一个很好的解决方案。OrientDB 不仅是一个功能齐全的文档 NoSQL 数据库，还允许您配置它，以便在添加文档时生成文档之间的三元组（关系），并根据这些关系在查询时自动物化视图。所有这些都无需编写复杂的类 SQL 查询或复杂的触发器来维护多个反规范化文档。

OrientDB 实际上通过子文档的懒加载实现这一点，对调用代码是透明的。这意味着 OrientDB 客户端 API 将接收复合文档的定义，并且仅在主机应用程序访问它们时才从服务器获取所需的部分。

懒加载避免在将完整文档返回给客户端之前物化每个关系。对于许多由用户驱动访问文档部分的应用程序，这种方法总体上可能性能更好。

在前面的示例中，您可以配置 OrientDB，以便任何正在添加且带有产品 ID 字段的 JSON 文档也会生成一个三元组



(relationship)，由此将文档与其引用的相关产品文档关联起来。

## 读取时强制架构

读取时架构意味着，作为应用开发者，你可以设计应用，使得在显示客户最新订单的详细信息时，应用程序请求订单文档，并指示产品详细信息应嵌入到订单文档中。此过程将数据合并活动放入其所属的数据库中，并使应用开发者免于处理所有复杂的代码以及客户端手动数据聚合的建模。

如果你有大量需要单独维护但在检索时合并的JSON文档，或者希望自动生成三元组，那么请考虑使用OrientDB。

## 评估OrientDB

OrientDB既可作为开源产品使用，也可作为商业支持产品使用。开发该产品的公司总部位于英国，规模相对较小，尽管它成功入选了2013年Gartner运营数据库管理系统魔力象限。

![](img/2afea990c282e97644b1fafcb6223852_400_0.png)

我对OrientDB只有一点批评：它仅提供其专有API来访问三元组。我希望看到更开放的标准方法，例如在核心平台中支持资源描述框架（RDF）和SPARQL语义查询标准。

如果你需要一个超越JSON文档存储并需要复杂关系建模的数据库，我绝对建议你了解一下OrientDB。

## 结合文档和三元组的企业级功能

MarkLogic Server是本书中包含的最古老的NoSQL数据库之一。事实上，MarkLogic的存在时间甚至比NoSQL这个术语还要长。

MarkLogic最初是一个符合ACID的XML数据库，带有内置搜索引擎。它是为美国政府的客户开发的，这些客户希望在其关系型DBMS系统中使用的XML文档中拥有企业级功能。

MarkLogic采用了许多你在独立搜索引擎中看到的索引和搜索方法。

完全披露：我担任MarkLogic的首席销售工程师，因此我显然有偏见；然而，作为本书的作者，我既涵盖了MarkLogic的优势，也涵盖了其劣势。（出版商不会允许我做其他事情！）这些优势和劣势中的一些在第17章中有提及，例如MarkLogic长期以来对XQuery语言的依赖，许多开发者不熟悉该语言。（MarkLogic Server 8版本支持JavaScript。）

## 组合数据库、搜索和应用程序服务

MarkLogic丰富的独特性是我将其列入本书的原因。首先，它是仅商业软件，在NoSQL世界中很罕见，在那里大多数NoSQL数据库被认为是开源的，这意味着它们有免费的开发者许可证。

MarkLogic Server是一个单一产品，它结合了面向文档的NoSQL数据库、功能强大的搜索引擎以及一组暴露服务器功能的应用程序服务。

MarkLogic目前支持XML、二进制和文本文档。在撰写本文时，MarkLogic 8早期访问版本还包括对原生JSON存储的支持——尽管JSON和XML之间的自动翻译已经可用两年了。

我将MarkLogic列入混合部分的主要原因是，它具有内置的三元组存储，支持W3C图存储和SPARQL协议，以及以多种格式摄取和生成RDF数据。这意味着MarkLogic Server既是面向文档的NoSQL数据库，也是三元组存储，还是搜索引擎——所有这些都在一个产品中。你可以自由地只使用文档操作或只使用语义操作。你可以同时使用两者，并将这种数据格式支持与全文本、范围查询操作（小于和大于）以及地理空间搜索相结合。

MarkLogic Server中有两个层：

- 数据库层在事务期间提供ACID合规性、压缩存储和索引。
- 评估层是一个支持多种查询语言的查询层。
- 存在一个高级的、Google风格的语法搜索API（搜索API）和一个较低级别的结构化查询（CTS）API——CTS是MarkLogic前名称Celoquent Text Search的缩写。该层还为语义查询提供对W3C SPARQL 1.0和1.1 API以及W3C图存储协议的支持。

就评估层中使用的编程语言而言，服务器是用C++编写的，并使用XQuery原生语言（因此也是XPath）和XSLT。MarkLogic Server 8将服务器端JavaScript支持添加到此组合中。你目前在XQuery中能做的任何事情，都可以在JavaScript中完成。

## 模式自由与模式不可知

大多数文档NoSQL数据库都是模式不可知的——也就是说，它们不强制执行架构。MarkLogic是一个模式自由的数据库。你通常不强制执行XML架构，但如果你愿意，可以这样做。

MarkLogic源自XML标准世界，因此正如你所料，有大量的XML标准支持。如果你需要将数据输入数据库，同时仍要将文档与架构进行验证（比较）并生成合规性报告，你可以使用schematron方法来实现。尽管这不是MarkLogic的标准功能之一，但它已作为可插拔扩展模块在评估层中为多个客户实现。

## 提供Bigtable功能

执行聚合函数、排序和搜索的最快方法是使用内存数据表示。列存储通过在RAM中存储有序列或列族来实现这一点。搜索引擎通过在RAM中存储一个或多个术语列表（包括正向、反向和文本索引）来实现这一点。

相比之下，内存数据库将所有数据存储在RAM中，因此你可以快速地处理它们。内存数据库的问题是，如果你的数据超出了集群中拥有的RAM容量，就会出现系统稳定性或数据一致性方面的问题。

MarkLogic的索引既用于普通数据库查询——例如`Give me document with ID 'MyDocument'`或`where owner=afowler`——也用于搜索引擎操作——例如“查找所有关于此地理空间多边形内地点、提及‘行人’以及与车牌上带有ABC*的车辆相关的可疑活动报告文档”。

相同的索引也用于范围查询、排序和聚合函数。将这些存储在内存中使访问它们变得快速，而ACID合规性确保它们也保存在磁盘上，以便在发生系统故障时保持安全。

考虑一个常见的列存储操作，例如统计特定系统在指定日期的日志文件中的内核恐慌数量。你执行一个精确值匹配查询来匹配系统名称，并执行一个范围查询来设置日志条目时间的上限和下限。然后你对结果执行一个聚合函数——在此例中，是一个简单的计数（求和）操作。

聚合函数可以复杂得多——例如，对一组匹配的范围索引值计算标准差，甚至是用C++编写并在集群中安装的用户定义函数。

一旦你定义并将范围索引（因此也是内存列）与文档关联，你就可以做另一件有趣的事情。将文档ID作为记录ID，将一组范围索引作为列。使用这种方法，你可以在特定文档集内对这些字段的共现建立关系视图。

MarkLogic Server使用这种方法提供开放数据库连接（ODBC）驱动程序访问。这使商业智能工具可以查询MarkLogic Server的文档，就像它们是关系数据库行一样。

MarkLogic Server以高速处理内存数据聚合，很像列存储。因此，你可以将MarkLogic Server既用作运营数据库管理系统（OpDBMS，Gartner用来指代用于实时运营工作负载的关系数据库和NoSQL数据库的术语），也用作分析/数据仓库数据库。

## 保护对信息的访问

最初的许多MarkLogic客户都在国防领域。该领域早期就意识到，他们需要在非结构化和半结构化文档中拥有与关系型数据库系统中相同的业务能力。





在国防领域，数据安全是一项关键要求。我在第17章中详细介绍了此功能，但为方便起见，在此附上摘要。

MarkLogic通过在文档级别支持以下功能，提供对信息的细粒度访问：

- **身份验证**：检查用户以确保他们是他们声称的那个人。这可以在数据库中完成，也可以通过LDAP或Kerberos等外部机制完成。
- **权限**：角色列表，指明它们是否具有对文档、URI（目录）和代码模块的读取或更新访问权限。
- **基于角色的访问控制授权**：用户被分配角色，这些角色与文档级别的权限相关联。用户角色可以在MarkLogic Server中设置，也可以通过LDAP从外部目录服务器读取。
- **隔间安全**：对角色强制执行AND逻辑，而不是OR逻辑。基本上，用户必须拥有附加到命名安全隔间的所有角色，才能对文档拥有权限，而不仅仅是拥有该权限的一个角色。这种角色逻辑模式对于结合公民身份、职能、组织和任务参与标准（这些标准是任何用户访问信息所必需的）非常有用。

这些权限与文档一起编入索引，就像MarkLogic Server搜索引擎内部工作中的任何其他术语列表一样。这使得权限检查与任何其他搜索查找一样快速，并且同样可扩展。

MarkLogic Server还用于国防领域非常高级别的安全认证系统中。它也是唯一通过NIAP通用准则在EAL 2级获得独立认证的NoSQL数据库。这是一项行业标准，在北约各国得到认可，表明产品及其开发流程已经过检查，符合为安全环境生产系统的行业最佳实践。

### 评估MarkLogic

MarkLogic的一项关键优势是，您可以使用同一数据库集群处理两种类型的操作。在关系型数据库世界中，您有两个独立的数据库，具有不同的结构（架构）——每个都需要定时推送到替代数据仓库结构，通常每24小时更新一次。

MarkLogic Server提供涵盖文档摄入、转换、警报、搜索、探索、反规范化、聚合和分析功能的广泛功能。它在一个商业产品中实现此功能，并对文档、搜索和语义功能领域的开放W3C标准提供强有力的支持。

作为一种混合NoSQL数据库，MarkLogic Server跨越多个NoSQL领域——文档管理、搜索和三元组存储。MarkLogic Server还支持快速内存中数据聚合操作，以及从传统关系型、SQL查询基础的商业智能（BI）工具访问其数据。

如果您需要涵盖文档、搜索和三元组存储功能中单个或组合领域的广泛功能，则应考虑MarkLogic Server。

## 第33章

## MarkLogic

### 本章内容

- 作为技术评估MarkLogic Server
- 获得MarkLogic公司的支持

MarkLogic Server的功能范围从简单的文档存储到搜索，再到语义三元组存储功能。文档生命周期通过创建、转换、实体提取、警报、搜索、内容处理、存储分层和处置来支持。

充分理解MarkLogic Server时常遇到的困难在于，哪些功能领域与哪些业务解决方案相关。很容易被科学和功能列表压垮。因此，您需要关注那些可能为您提供最大价值的领域，无论是短期还是长期，随着您的NoSQL安装（不可避免地）扩展。

在本章中，我讨论MarkLogic Server内部的关键技术领域，以及它如何提供全面的混合NoSQL数据库。

### 理解MarkLogic Server

MarkLogic Server是一款服务于三个主要领域的单一产品：

- 文档NoSQL数据库：持久化数据并提供数据的一致视图，该数据库存储并提供对您的JSON、XML、文本或二进制文档的访问。
- 搜索：提供内容和/或语义搜索，包括全文、范围（大于、小于）和地理空间搜索。
- 应用程序服务：通过REST API和编程语言包装器提供对功能的访问，并为最终用户提供高级API（例如，类似Google的文本字符串搜索语法）。

MarkLogic Server是企业搜索、运营数据库管理系统和数据仓库系统Gartner魔力象限中唯一被提及的产品。MarkLogic Server还在Forrester Wave for NoSQL中被提及为NoSQL数据库的领导者。

### 通用索引

MarkLogic Server包含所有内容的通用索引。所有文本、XML和JSON文档内容都按其结构、存在的元素和属性以及其值编入索引。通用索引还包括全文索引，并有许多选项可为特定情况包含索引，例如2（Ad*）和3（Ada*）字符通配符。

这个通用索引是MarkLogic的秘诀。它允许您将内容加载到数据库中，而无需在加载前告诉MarkLogic数据的结构。

您按原样加载数据，结构、值和文本查询可以立即用于搜索和探索您的数据。稍后，您可以为应用程序需求添加特定的范围索引。

MarkLogic Server可以高效地存储二进制文档，但通用索引不会自动处理它们以进行文本搜索。要做到这一点，您需要启用一个或多个内容处理框架（CPF）的内容过滤管道。

CPF将文档移动通过预定义的状态。它基本上是一个有限状态自动机。有各种管道可用，包括用于将Word文档转换为Docbook XML以及从PDF文件中提取文本。

支持超过200种二进制文件格式来提取文本，范围从办公格式到照片（例如提取关于相机的元数据），再到电子邮件和其他格式。

通用索引允许非常快速地解析文本查询术语。每个单词都存储在反向索引中。与其说，“浏览所有文档并列出它们的单词——现在，哪些包含‘Fred’？”不如说，“存储每个文档中的所有单词，并为每个单词保留文档ID列表。”

这个术语列表使搜索引擎查找非常快。假设您有一个包含200个术语的复杂“与”查询。与查询要求所有术语都必须匹配文档，才能将其包含在结果中。

与其在文档中翻来翻去（无聊！），不如获取术语列表并对列表执行简单（快速）的交集。生成的较短结果集包含与您的整个查询匹配的所有文档！很简单。

MarkLogic使用其索引进行文档检索、搜索和排序操作。与其拥有一个带有自身索引的文档数据库和一个带有其索引的单独搜索引擎——其中一些索引会重复——不如拥有一组索引。

### 范围索引和聚合查询

通常您不需要索引元素和属性的精确值，或单词和短语。相反，您需要执行类似这样的范围操作：

- 查找上周更新的所有文档。
- 列出2009年8月发表的所有文章。
- 列出身高在5英尺到6英尺之间的所有员工。
- 列出Wendy评分大于三星的所有类型的奶酪。

![](img/2afea990c282e97644b1fafcb6223852_408_0.png)

我的妻子Wendy喜欢奶酪！

这些都是介于单个值之前或之后，或介于两个值之间的查询——一个值范围。

MarkLogic以类似于通用索引的方式存储范围索引，只是值按顺序存储，这使得查找匹配文档列表更快。

与其扫描整个索引以查找所有值并检查它们是否介于范围查询的两个限制之间，不如MarkLogic先找到下限值，再找到上限值，然后聚合中间每个术语列表的文档ID，从而实现更快的搜索解析。

这些索引也缓存在内存中。它们可以与结构、值和术语查询结合在单个索引解析中——即，一次索引命中。

每个范围索引显然都有其自身的类型。支持所有基本XML类型——整数、正整数、W3C日期和日期时间、浮点数等等。





也有两种特殊的范围索引。第一种是地理空间索引。与其索引一组单值，不如说它索引两个值——一个用于经度，另一个用于纬度。实际上，你是在索引一个 2D 平面，这也使得地理空间搜索速度很快。

MarkLogic Server 为经度和纬度支持世界大地测量系统 1984（WGS84）标准，并考虑地球不均匀的曲率。支持各种操作，包括基本的点和半径边界框，以及复杂的多边形搜索。MarkLogic 还有一种可选许可证，用于多边形-多边形交叉和其他高级地理空间操作，尽管国防行业以外的大多数客户很少使用它。

不过，范围索引不仅用于搜索。它们是执行快速聚合函数的关键。MarkLogic Server 支持其中几种：

- 计数（文档或片段频率）
- 求和
- 最大值和最小值
- 相关性
- 平均值和中位数平均值
- 标准差、方差和协方差（包括总体函数）
- 通过在 C++ 中创建自己的用户定义函数 (UDFs) 来实现自定义聚合函数

## 结合内容和语义技术

结合内容和语义搜索的一个关键示例涉及文档来源。假设你是一家出版商，在一篇已发表的文章中发现了一个错误。这个错误涉及围绕特定科学术语的不正确实验结果，使得科学理论的证明变得可疑。

这个科学理论声称，如果你的作者的肚子再大一点，它就会开始拥有自己的微气候，称为 *Admosphere*。如你所料，这篇文章的结果令人怀疑。（我很苗条，说实话！）

你可以执行内容搜索以检索所有包含术语 Admosphere 的文档，但你会花很长时间检查错误是否在文章中被引用。同样，你可以找到所有引用该文章的文档，但然后你必须手动找出仅提及该特定术语的文档。

万维网联盟（W3C）的来源本体论可以在这里帮助你。假设，每发布一份新文档，你就创建一组三元组，以指示新文档是派生作品或引用其他文档列表。

你可以使用 SPARQL 查询语言搜索所有引用来节省大量时间；然后你可以使用生成的文档列表并执行内容搜索，以找到需要更正的精确文档。

还可以通过其 XQuery API 在对 MarkLogic 的单次调用中执行此组合搜索，从而执行包含 SPARQL 术语的搜索。不过，这假设三元组嵌入在文档中，因为此类查询在文档级别使用搜索索引解析。

## 添加 Hadoop 支持

MarkLogic 支持各种存储技术，包括本地磁盘（SSD 和机械硬盘）、共享磁盘（NAS、SAN）和云（HDFS、Amazon EBS 和 Amazon S3）。

MarkLogic 还支持在无需停机或事务不一致的情况下自动实时分层数据。你可以在规则中使用任何范围索引来定义数据在层之间移动的时间。

这样做使你可以，例如，使用快速本地磁盘存储最近 90 天的交易，使用共享且较慢的磁盘（例如 NAS）存储长达一年的交易，并将 HDFS 用作较旧信息的廉价但较慢的存储层。

将 MarkLogic 与 HDFS 一起使用相比将 HBase NoSQL 数据库与 HDFS 一起使用具有一些优势。首先，存储在 HDFS 上的索引也缓存在 RAM 中，因此在查询存储在 HDFS 上的数据时，可以避免远程 HDFS 读取惩罚。

MarkLogic Server 还有一个 map/reduce 连接器。这使得 map/reduce 作业可以调用 MarkLogic Server 中保存的数据（无论存储机制如何）。此选项将当前正在处理的数据暴露给你的 map/reduce 分析。

这些 map/reduce 作业也很快，因为你可以使用 MarkLogic Search 来减少 map/reduce 作业中处理的数据量，而不是仅以防万一而翻查所有存储的数据。

MarkLogic HDFS 森林（一个存储目录，类似于分片——许多森林构成一个数据库）也可以用作归档格式。你可以将这些森林脱机并将其移动到磁带层，或者它们可以保留在 HDFS 中但不由 MarkLogic 更新。这减少了其管理的 MarkLogic 层中的森林数量。

MarkLogic 为其专有存储格式提供一个 JAR 文件，以便 MarkLogic 外部的 map/reduce 作业可以访问这些脱机森林中保存的数据。在访问其中的数据（甚至索引值）之前，无需重新连接到 MarkLogic！

## 断断续续网络上的复制

并非所有系统都能依赖持续的网络连接。这在国防行业的工作环境中尤其如此——例如，卫星通信有限的前方作战基地、海军舰艇，甚至是身处偏远地区携带笔记本电脑的特种部队士兵。在这些操作人员分遣之前，他们希望将有用信息搜索并复制到他们的笔记本电脑或基地便携式服务器上。

此类复制配置不像传统复制那样是整个数据中心的完整副本。相反，它是由查询、集合或信息目录指定的数据子集。你可以为复制优先级排序这些数据集。如果你随时间添加了信息，这样做特别有用。

不过，回到军事场景，操作人员可能只有短暂的时间窗口来连接到更高一级的指挥部。在此期间，操作人员需要先复制高优先级项目，然后再复制低优先级项目。

基于查询的灵活复制正是为此而设，因为它允许用户指定并优先级排序多个复制数据集。

## 确保数据完整性

MarkLogic Server 构建为符合 ACID、完全一致且具有数据持久性保证的数据库。在 MarkLogic Server 中进行更改会在事务边界内更新所有可用副本，包括所有搜索索引，从而提供完全准确的搜索结果。

MarkLogic Server 将这种 ACID 合规性进一步提升，并保证完全可序列化事务。我在第 1 章中讨论了完全可序列化事务。完全可序列化意味着长时间运行的事务会看到查询开始时的数据库状态。即使短事务更新或删除了信息，这个长时间运行的事务仍然会看到事务开始时的数据库状态。这种方法允许在同一事务中进行可重复读取。

MarkLogic Server 支持多版本并发控制 (MVCC)。我在第 2 章中讨论了 MVCC。MVCC 是一种内部数据库版本控制机制，可提供非常高的写入和更新速率，同时保持对现有信息的读取访问（即，在写入完成之前不阻塞信息）。

MarkLogic Server 还使用内存分区。分区是 forest 中的一个存储区域，forest 是 MarkLogic 对分片的术语。一个 forest 中有许多分区，分区是 MarkLogic Server 中的分区单位。这意味着所有写入都在内存中发生，只有事务日志在系统故障时写入磁盘。这提供了 ACID 一致性保证，同时确保快速的数据摄入和查询速度。

## 隔离信息

MarkLogic Server 的通用索引有一个用于文档安全权限的隐藏索引。MarkLogic Server 在所有数据库读取和搜索操作中始终会查询此权限索引列表，确保数据不会泄露给无权访问的人。

MarkLogic Server 提供经典的基于角色的访问控制 (RBAC) 和隔离——即限制拥有非常特定角色集的一组人员的访问权限。

使用标准 RBAC 的典型文档列出有权读取文档的角色。拥有这些角色中任何一个的用户都可以访问文档。

但是，如果一个或多个文档权限角色属于命名隔区，则用户必须拥有所有这些角色才能读取文档——此角色检查使用 AND 逻辑。例如，如果你只想将信息访问权限授予用户



包含以下所有角色：Citizenship 隔间中的 UK 角色，Job Title 隔间中的 Senior Analyst 角色，以及 Operation 隔间中的 Chastise 角色。

## MarkLogic Corporation

MarkLogic Corporation 是 MarkLogic Server 背后的商业公司——也是我的雇主！总部位于加利福尼亚州旧金山以南的圣卡洛斯，MarkLogic 在全球设有现场办事处、支持、销售、咨询和工程人员。

按收入计算，根据 Wikibon 对 Hadoop 和 NoSQL 数据库市场的最新分析，MarkLogic Corporation 是最大的 NoSQL 公司。

## 寻找训练有素的开发人员

MarkLogic 的一个历史性讽刺是，尽管它可以说是最符合开放标准的 NoSQL 数据库——构建在包括 XML、XPath、XQuery 和 XSLT 在内的公开开放标准之上——但一直存在一个问题，即难以找到这些语言的训练有素的开发人员，尤其是 XQuery 专家。

但是，MarkLogic Server 版本 8 将在 MarkLogic Server 中嵌入一个 JavaScript 引擎。JavaScript 支持将为服务器端 JavaScript 开发人员提供核心服务器的所有现有功能。因此，JavaScript 开发人员将能够在数据库中创建数据库触发器、内容处理脚本、搜索警报处理程序和可重用库。

JavaScript 是当今最常用的脚本语言。尽管它在处理 XML 方面有局限性，但它非常擅长为通用脚本和 JSON 文档管理功能提供易于理解的语言。

对服务器端 JavaScript 的支持应在很大程度上缓解专家 MarkLogic Server 开发人员的短缺，并降低整个市场的采用障碍。

## 寻找 24/7 支持

MarkLogic Corporation 在客户现场提供 24/7 全球支持。关于所有 MarkLogic 支持工程师的一个有趣之处是，他们都是全职产品工程师，可以访问支持代码——只是碰巧在支持团队工作。这意味着他们通常可以在不必等待世界另一端的产品开发人员半夜醒来的情况下，找到并建议系统问题的临时解决方案和修复程序。

MarkLogic 还为其产品提供免费在线培训。可由其自身开发人员设计定制课程。所有售前人员都可以提供为期一天的 MarkLogic Foundation 课程，指导员工如何安装和使用 MarkLogic Server。MarkLogic 还推出了开发人员认证计划，包括培训路径和认证测试。

MarkLogic 的咨询服务团队为客户提供专家服务、项目管理和业务分析师。在新部署的早期阶段，许多客户特别重视这种专业知识，尤其是在关于规模和系统设计的决策方面进行“理智检查”时。

## 在云中使用 MarkLogic

MarkLogic Server 提供用于开发（非生产）的传统核心许可证包，以及用于集群生产系统的永久许可证。

MarkLogic Server 版本 7 还引入了基于年度的期限许可证，以及 Amazon Web Services 上每小时每 vCPU（虚拟 CPU，类似于半个 CPU 处理器核心）99 美分的订阅选项。

您还可以在公共和私有云安装上使用 MarkLogic 永久和期限许可证，这很有用，因为 99 美分的 Amazon 选项不包括支持或高级选项。

MarkLogic 的期限和永久许可证有两种模型：

- Essential Enterprise：此模型通常专为应用程序设计。它需要多达九台每台 8 个 CPU 核心的服务器，并为语义和语言包提供可选许可模型。
- Global Enterprise：此模型支持集群中任意数量的服务器；选项包括语义、语言包、分层存储和高级地理空间警报（包括多边形-多边形交叉，主要用于国防解决方案）。

尽管它们包含年度维护费，但随着时间的推移，永久许可证最终比年度期限许可证便宜，因为维护费比年度期限许可证便宜。

要比较可用的许可选项，请访问 www.marklogic.com/pricing。

# 第八部分

## 十条要点篇

![](img/2afea990c282e97644b1fafcb6223852_416_0.png)

### 在本部分中 . . .

- 超越 RDBMS。
- 纠正误解。
- 与世界连接。
- 访问 www.dummies.com 获取精彩的 Dummies 在线内容。

## 第 34 章

## NoSQL 相对于 RDBMS 的十大优势

- 节省开发时间
- 增加灵活性
- 降低成本

我在本书中一再表示，NoSQL 数据库并非关系数据库管理系统（RDBMS）的直接替代品。然而，对于许多数据问题，NoSQL 比 RDBMS 更合适。本章将介绍最有用的优势。

### 对 ETL 的需求减少

NoSQL 数据库支持“原样”存储数据。键值存储使您能够存储简单的数据结构，而文档 NoSQL 数据库则使您能够处理各种扁平或嵌套结构。

系统之间传输的大部分数据以消息形式存在。通常，数据采用以下格式之一：

- 要通过一组层传递的二进制对象
- XML 文档
- JSON 文档

能够在各种 NoSQL 数据库中原生处理这些格式，可以减少将源数据格式转换为需要存储的格式所需的代码量。这称为提取、转换和加载（ETL）。

采用这种方法，您可以大大减少开始使用 NoSQL 数据库所需的代码量。此外，由于不必为这段“管道”代码的更新付费，持续维护成本显著降低。

### 对非结构化文本的支持

企业系统中的绝大多数数据都是非结构化的。许多 NoSQL 数据库可以将非结构化文本的索引作为原生功能（MarkLogic Server）或包括 Solr 或 Elasticsearch 在内的集成服务集来处理。

能够管理非结构化文本可以大大增加信息量，并帮助组织做出更好的决策。例如，高级用途包括支持带有分面搜索、摘要功能和词干支持的多种语言。高级功能还包括对词典和同义词典的支持。

此外，在数据摄入过程中使用搜索警报操作，可以从列出人员、地点和组织等目录中提取命名实体，从而使文本数据能够更好地分类、标记和搜索。

SmartLogic、OpenCalais、NetOwl 和 TEMIS Luxid 等实体丰富服务将提取的信息与其他信息相结合，提供丰富的交错信息网络，并增强高效分析和使用。

### 随时间处理变化的能力

由于 NoSQL 数据库具有与架构无关的特性，它们非常擅长管理变化——如果系统之间的 XML 消息结构发生变化，您无需重写 ETL 例程。

一些 NoSQL 数据库更进一步，为信息中发现的结构、值和文本提供通用索引。Microsoft DocumentDB 和 MarkLogic Server 都提供此功能。





如果文档结构发生变化，这些索引使组织能够立即使用信息，而无需等待数月才能测试和重写系统。

### 不依赖 SQL 魔法

结构化查询语言（SQL）是用于查询关系型数据库管理系统的主要语言。多年来，能够构建执行良好的查询已成为一门棘手的艺术。复杂的多表连接很难凭记忆编写。

虽然多个 NoSQL 数据库支持 SQL 访问，但这样做是为了与现有应用程序（例如商业智能（BI）工具）兼容。NoSQL 数据库支持其自身的访问语言，这些语言可以解释正在存储的数据，而不是要求底层数据库中存在关系模型。

这种更侧重开发者的数据库及其访问应用程序编程接口（API）设计理念，是 NoSQL 数据库在应用程序开发者中变得非常流行的原因。

应用程序开发者在使用数据库之前不需要了解其内部工作原理和特性。NoSQL 数据库使开发者能够专注于应用程序所需的工作，而不是试图强迫关系型数据库完成所需任务。

### 在通用硬件上水平扩展的能力

NoSQL 数据库处理跨多个服务器的数据库分区（分片）。因此，如果您的数据存储需求增长过大，可以继续添加廉价服务器并将其连接到数据库集群（水平扩展），使其作为单一数据服务运行。

与关系型数据库世界形成对比，在那里您需要购买新的、更强大且因此更昂贵的硬件来纵向扩展（垂直扩展）。如果您要存储的数据量翻倍，所需硬件的成本很容易增加四倍。

使用廉价硬件和存储提供 NoSQL 数据库的持久性和高可用性是 NoSQL 的主要优势之一。同时还能为许多用途提供充足的可扩展性，这也绝非坏事！

### 功能广度

大多数关系型数据库支持相同的功能，只是方式略有不同，因此它们都很相似。

相比之下，NoSQL 数据库有四种核心类型：键值型、列式、文档型和三元存储。在这些类型中，您可以找到适合您特定（而且独特！）需求的数据库。有如此多的选择，您肯定能找到一个能解决应用程序问题的 NoSQL 数据库。

### 对多种数据结构的支持

许多应用程序需要简单的对象存储，而另一些则需要高度复杂且相互关联的结构存储。NoSQL 数据库支持一系列数据结构。

- 简单的二进制值、列表、映射和字符串可以在键值存储中以高速处理。
- 相关信息值可以在 Bigtable 克隆的列族中分组。
- 高度复杂的父子层次结构可以在文档数据库中管理。
- 相互关联的信息网络可以在三元存储和图存储中灵活描述和关联。

### 厂商选择

NoSQL 行业充斥着各种数据库，尽管其中许多出现不足十年。例如，IBM、Microsoft 和 Oracle 只是最近才涉足这个市场。因此，许多厂商正在用自己的创新方案瞄准特定受众。

大多数 NoSQL 数据库都有开源变体，这使公司能够以最小风险探索并开始使用 NoSQL 数据库。这些公司随后可以通过使用企业级产品将其新方法投入生产平台。

### 无遗留代码

由于它们非常新，NoSQL 数据库没有遗留代码，这意味着它们不需要为旧硬件平台提供支持，也不需要保持奇怪且不常用的功能更新。

NoSQL 数据库在开发和成熟方面进展迅速。新功能不断发布，新旧功能也经常更新（因此 NoSQL 厂商不需要维护非常庞大的代码库）。事实上，新的主要版本每年发布一次，而不是每三到五年一次。

### 在数据旁执行代码

NoSQL 数据库诞生于 Hadoop 时代。Hadoop 的高度分布式文件系统（HDFS）和批处理环境（Map/Reduce）预示着数据存储、查询和处理方式的变化。

查询和处理工作现在分发到多个服务器，为摄取和查询工作负载提供了高度并行化。能够在数据旁计算聚合也已成为常态。

您不再需要一个每晚更新的独立数据仓库系统。通过快速聚合和查询处理，分析被传递到数据库中在数据旁执行，这意味着您不需要在网络中传输大量数据来实现本地组合分析。

## 第 35 章

## 十大 NoSQL 误解

### 本章内容

- 消除错误信息
- 提供明确事实

如前几章所述，NoSQL 是一个快速发展的市场，产品不断变化。有如此多的 NoSQL 数据库可用是一把双刃剑。由于存在如此多的差异，常见的误解形成并成为传说。本章我将重点介绍最常见的误解。

### NoSQL 是一种数据库类型

NoSQL 是一个涵盖多种数据库类型的统称，这些数据库表现出共同的架构方法。这些数据库并非用于相关表、行和列数据。它们高度分布，这意味着数据分布在多个服务器上，并且对数据结构变化具有容忍度（即，它们与架构无关）。

在 NoSQL 旗帜下，您可以找到几种类型的数据库：

- 键值存储通过使用键提供简单数据的易于快速存储。
- 列式存储支持非常宽的表，但不支持表之间的关系。
- 文档存储支持 JSON 和/或 XML 层次结构。
- 三元（和图）存储为关系提供与文档 NoSQL 数据库为记录结构提供的相同灵活性。

### NoSQL 数据库不符合 ACID 标准

ACID 合规性是数据安全的金标准。通过确保操作是原子的、数据视图是一致的、操作之间不相互干扰、数据被持久保存到磁盘，您可以保护数据。人们常常认为 NoSQL 数据库不提供 ACID 合规性。

许多 NoSQL 数据库在集群中提供完全的 ACID 支持。MarkLogic Server、OrientDB、Aerospike 和 Hypertable 都完全符合 ACID 标准，提供完全可串行化或读已提交的 ACID 合规性。

许多其他 NoSQL 数据库可以通过在客户端代码中使用合理的设置来提供类似 ACID 的一致性。这通常涉及读写操作的 Quorum 或 All 设置。这些数据库包括 Riak、MongoDB 和 Microsoft DocumentDB。

### NoSQL 数据库会丢失数据

当 NoSQL 数据库使用不当或使用不够成熟的产品时，就会出现这种误解。一些 NoSQL 产品不够成熟，出现不足五年，因此尚未开发出数据丢失防护功能。

ACID 合规性中的持久性保证对企业系统至关重要，符合 ACID 标准的 NoSQL 数据库提供此保证。因此，一旦数据库确认数据已保存，您就可以确保不会丢失数据。

此外，最终一致性数据库也可以通过谨慎使用预写日志（WAL）来提供数据持久性。许多 NoSQL 数据库提供此功能。

### NoSQL 数据库未准备好用于关键任务企业应用程序

相反，许多组织正在将 NoSQL 数据库用于关键任务工作负载，包括：

- 国防和情报机构存储和共享信息
- 媒体公司将所有数字资产存储在 NoSQL 数据库中用于出版和购买
- 媒体公司为其视频和音频媒体提供可搜索的元数据目录
- 银行将 NoSQL 数据库用作主要交易存储或后台反欺诈和风险评估系统
- 政府机构将 NoSQL 数据库用作其医疗保健系统的主要后端

这些不是小型系统或关系型系统的简单缓存。它们是 NoSQL 非常适合的场景。当然，有些 NoSQL 数据库比其他数据库更适合企业系统，这就是我写这本书的原因！

### NoSQL 数据库不安全

并非如此！许多 NoSQL 数据库现在提供记录级甚至数据项级（单元格）安全性。Microsoft DocumentDB、MarkLogic Server、OrientDB、AllegroGraph 和 Accumulo 都提供细粒度的基于角色的访问控制（RBAC）来访问这些 NoSQL 数据库中存储的记录。

许多 NoSQL 数据库提供与现有轻量级目录访问协议（LDAP）、Kerberos 和基于证书的安全系统的集成。这些数据库还支持所有客户端到服务器通信以及集群内节点间通信的传输加密。

有些 NoSQL 数据库甚至已获得国防组织的认证并使用。Accumulo 源自国家安全局（NSA）项目。MarkLogic Server 在美国国防部（DoD）通用准则认证下独立获得认证。

并非所有 NoSQL 数据库都提供此功能，但我预计未来大多数数据库都会提供。目前，您有可以保护信息的选择。





## 所有 NoSQL 数据库都是开源的

NoSQL 世界中有大量开源数据库。许多商业公司试图通过在开源许可下免费提供其产品功能子集，来复制 Red Hat 的成功。

不过，这些公司的许多平台不支持开放标准。此外，大部分代码由这些公司贡献。这些“开源”公司在基础版本中提供的功能有限。

NoSQL 领域有许多完全商业化的公司。Microsoft、MarkLogic、Franz (AllegroGraph)、Hypertable 和 Aerospike 都是提供 NoSQL 数据库的优秀商业公司，并且在这方面非常成功。

## NoSQL 数据库仅适用于 Web 2.0 应用程序

它们在新 Web 和移动应用程序栈中的使用使 NoSQL 数据库流行起来。从一开始就易于使用，许多在免费许可协议下运行，这使其对初创公司很有吸引力。

社交媒体应用程序通常使用 NoSQL 数据库。社交媒体应用程序引入 Web 发布的数据并将其聚合在一起，以发现有价值的信息。

不过，绝大多数用例并非 Web 2.0 类型的应用程序。它们是存在已久的相同应用程序，只是关系数据库不再提供足够的解决方案。这包括存储的数据非常稀疏、包含许多空白（null）值的场景，或者存储信息的结构随时间频繁变化的场景。

## NoSQL 只是炒作

Microsoft、Oracle 和 IBM 目前都有自己的 NoSQL 数据库上市。尽管容易受到虚张声势的影响，但这些公司只有在看到利润时才会投资技术。

像 MarkLogic 这样在市场上拥有多年经验的老牌企业也证明，NoSQL 技术不仅仅是炒作，而且对跨行业关键任务系统中的各种现实客户具有价值。

## NoSQL 开发人员不了解如何使用 RDBMS

存在一种常见的误解（由邪恶的关系数据库应用程序开发人员持有；你们知道你们是谁！），即 NoSQL 被使用是因为开发人员不掌握配置关系数据库以使其性能良好所需的基础知识。

这完全不正确。NoSQL 包含一系列方法，旨在解决与关系数据库管理系统（RDBMS）所解决的问题根本不同的数据问题。

如果你将 RDBMS 与 NoSQL 数据库进行比较，那就是在把苹果和摩托车相比！NoSQL 数据库不会取代 RDBMS。它们用于结构根本不同的数据，以及不同的数据问题。

## 更新的 RDBMS 技术将消除对 NoSQL 的需求

NoSQL 的许多高度分布式方法正在与 RDBMS 技术融合，这导致许多 NewSQL 数据库的出现。

虽然 NewSQL 有助于解决 NoSQL 开发人员对 RDBMS 技术的批评，但 NewSQL 围绕与 RDBMS 相同的数据结构组织。

NoSQL 数据库用于不同的数据问题，具有不同的数据结构和用例。

## 开发人员喜欢 NoSQL 的十个原因

- 本章内容
- 节省时间
- 节省资金
- 免除烦恼

NoSQL 数据库的流行源于大量对使用它们感到兴奋的开发人员。开发人员将 NoSQL 视为一种赋能和解放的技术。与传统的关系方法不同，NoSQL 提供了一种比关系数据模型更贴近应用程序的数据处理方式。

开发人员采用 NoSQL 技术有很多原因，其中一些将在本章中重点介绍。

## 无需编写 SQL

编写结构化查询语言（SQL）并且写好它，是许多企业开发人员的噩梦。这种痛苦在于，编写跨相关表的多个连接的非常复杂的查询并不容易。此外，考虑到数据库随时间定期变化，维护复杂的查询代码本身就是一项工作。

企业开发人员发明了多种避免编写 SQL 的方法。最流行的方法之一是使用对象关系映射（ORM）库，Hibernate 获取一个配置文件和一个或多个对象，并抽象掉讨厌的 SQL，这样开发人员就不必使用它。当然，这会以性能为代价，并且不能解决所有查询用例。有时你必须回退到 SQL。

NoSQL 数据库提供自己的查询语言，这些语言针对数据库管理数据的方式以及开发人员最常执行的操作进行了调整。与嵌套 SQL 语句相比，这种方法提供了更简单的查询机制。

某些 NoSQL 数据库还提供 SQL 接口来查询 NoSQL 数据库，以防开发人员无法戒掉 SQL 的习惯！

## 无需花数月时间设计架构

NoSQL 数据库中的架构不可知性允许您快速加载数据，而无需花数月时间创建关系架构。您不必像使用 RDBMS 那样，预先分析需要在 NoSQL 中存储的每个数据项。

## 更少的数据转换代码（ETL）

关系数据库的一个常见问题是源于预先架构设计，即您必须将非关系数据强行放入行和列中。这种粉碎机制，以及用于存储预处理信息和检索后处理的其他代码方法，被称为提取、转换和加载（ETL）。

这段代码迫使开发人员拿出他们漂亮的对象和文档模型，并编写代码来存储每个元素。这样做既麻烦，也导致高技能开发人员编写性能差且乏味的样板代码。

NoSQL 数据库允许您将存储的数据结构保持得更接近其原始形式。系统之间流动的数据通常采用 XML 格式，而对于 Web 应用程序，数据格式为 JSON 文档。能够原生存储、管理和搜索 JSON 对应用程序开发人员来说是一个巨大的好处。

## 更易于维护代码

您编写的所有代码都必须进行维护。通过使数据库结构与应用程序代码的数据格式保持接近，您可以最大限度地减少代码量，从而最大限度地减少随时间推移所需的代码维护和回归测试。

当 RDBMS 上的数据结构发生变化时，您必须审查可能使用更改表的所有 SQL 代码。在 NoSQL 中，您只需为新元素添加支持，或者直接忽略它们！得益于 NoSQL 数据库的架构不可知性，维护要容易得多。

## 将代码靠近数据执行以获得最佳性能

RDBMS 提供存储过程来在数据库服务器上执行代码。该代码在一个位置执行。这种有用的方法是许多分析和复杂数据管理应用程序的基础。

许多 NoSQL 数据库允许将此类代码分布在存储相关数据的所有服务器上，从而允许更大程度的工作负载并行化。这种方法对于需要处理的大量数据摄入以及查询时的复杂聚合分析尤其重要。

各种 NoSQL 数据库中的用户定义函数（UDF）和服务器端脚本提供了这种分布式功能。UDF 类似于 Hadoop 的 MapReduce 功能，不同之处在于 UDF 可以实时发生而不是批处理模式，并且不需要 Hadoop 加上数据库所需的相同基础设施投入。

## 大量开源选项

在许多企业软件领域，缺乏可靠的开源解决方案选择。可能只有一两种广泛使用的选项。技能可用性和本地国内支持是更大的问题。

然而，有大量开源 NoSQL 数据库。其中许多都有提供支持并在全球设有办事处的成熟商业公司。因此，如果您确实需要支持或更多功能，最终可以转向这些版本。





这降低了采用 NoSQL 技术的成本，并允许你“先试用后购买。”开源替代品的这种可用性导致 NoSQL 领域的商业公司提供免费但功能齐全的软件版本，或为小型组织提供特殊的启动许可。

## 易于扩展

你不需要花高薪聘请 DBA 花费数天时间重构 SQL 并创建物化视图，以榨取 NoSQL 系统的每一分性能。

键值存储每台服务器可处理数十万次操作。所有类型的 NoSQL 都可以在相对廉价的通用服务器上水平扩展。因此，与传统关系型数据库相比，使用 NoSQL 扩展数据库集群要容易得多。

此外，由于具有扩展能力，NoSQL 数据库也非常适合公有云和私有云。NoSQL 数据库的设计旨在保持灵活性，并随着应用程序用途的变化而扩展和收缩。这种能力通常被称为弹性。

## 最终一致性数据模型

虽然我认为任务关键型案例需要 ACID 合规性，但并非每个应用程序都需要如此。能够在非常大的集群中放宽一致性要求，对某些应用程序来说很有用。

NoSQL 数据库允许你放宽这些约束，或在同一数据库中针对不同记录类型混合使用强一致性和弱一致性。

## 冷门语言支持

几乎所有数据库都支持 Java 和 C# .NET 等主要编程语言。许多数据库支持 PHP、Python 和 Ruby on Rails 等语言。

NoSQL 拥有一个蓬勃发展的语言驱动程序集，支持更广泛的编程语言。我数过，NoSQL 数据库支持 34 种以上不同的编程语言和平台。如果你的组织有领域特定语言，很可能在 NoSQL 数据库中找到对它的支持。

## 端到端 JavaScript

近年来，JavaScript 的使用量激增。它既是一种方便的 Web 脚本语言，也得益于 Node.js，成为服务器端的便捷脚本语言。

许多 NoSQL 数据库现在支持端到端的完整 JavaScript 开发。这意味着你的组织现在可以使用同一组编程语言技能来构建 Web 应用程序和中间层数据 API 及业务逻辑，以及处理数据旁的后端数据库触发器和基于 MapReduce 的分析处理。

因此，与其他数据库技术相比，NoSQL 的总拥有成本（TCO）更低。

## 索引

### • A •

- ABAC (基于属性的访问控制), 82–84
- 抽象, 9
- 验收测试, 92
- 访问控制
  - 基于属性的, 82–84
  - 分区安全, 81–82
  - 外部身份验证, 85–86
  - 身份和访问管理, 84–85
  - MarkLogic, 386–387
  - 基于角色的, 80–81, 181
  - 单点登录, 85–86
- 访问组, 159
- Accumulo
  - 聚合数据, 162
  - 块压缩支持, 150
  - Bloom 过滤器支持, 151
  - 单元格级安全, 182–183
  - NoSQL 的历史, 10
  - 本地性组, 159
  - 概述, 184–185
  - 可扩展性, 164
- ACID (原子性, 一致性, 隔离性, 持久性)
  - Aerospike 支持, 122
  - ArangoDB 支持, 298
  - 与 BASE 对比, 45
  - Bigtables, 185–186
  - 文档存储, 219
  - 用于键值存储, 99
  - Neo4j 支持, 306
  - NoSQL 支持, 17–18, 408
  - Oracle NoSQL 与, 126
  - OrientDB 支持, 298
  - 概述, 42–43
  - 索引更新的及时性, 63
  - 三元组存储, 276–277
- ACORD (保险单), 60
- 主动反熵, 129
- Active Directory, 86
- 主动-主动集群, 197–198
- 广告, 112
- Aerospike
  - ACID 支持, 99
  - 上下文感知计算, 121–122
  - 内存使用优先级, 107
  - 概述, 122–123
  - 松弛支持, 119
- Affero 通用公共许可证 (AGPL), 251
- 聚合数据库, 36
- 聚合函数, 31, 50, 70
- 聚合数据, 162
- AGPL (Affero 通用公共许可证), 251
- 警报功能, 70, 324–326, 339–340
- AllegroGraph
  - 自动索引, 301
  - 将图存储与文档存储集成, 281
  - 与 Solr 和 MongoDB 集成, 303–304
  - JavaScript 脚本, 302
  - 概述, 304
  - 安全, 302–303
  - SPIN API, 301–302
- Amazon
  - 与...类似的目录编目, 335–336
  - 来自...的云环境, 57–58
  - Dynamo 论文, 10
  - ...的成立, 9
  - 键值存储与, 118
  - 键值存储, 252, 255
  - NoSQL 支持, 1
  - Riak 的历史, 137
- amps, 245–246
- 分析
  - 聚合数据, 162
  - 与 Cassandra 一起, 195
  - 用于企业搜索, 331–333

### • B •

- AND 布尔逻辑, 320, 321
- 注解查询语言 (AQL), 298
- 反模式, 180
- AOF (仅追加文件), 120
- Apache Cassandra. 另请参阅 Cassandra
- Apache Lucene. 另请参阅 Lucene
- Apache Spark, 69
- Apache Zookeeper, 343
- 企业搜索 API, 330–331
- 仅追加文件 (AOF), 120
- AQL (注解查询语言), 298
- ArangoDB, 278, 296, 298
- 文章文档, 204
- 断言, 284
- 原子性, 一致性, 隔离性, 持久性. 另请参阅 ACID
- 基于属性的访问控制 (ABAC), 82–84
- 严格集群, 217
- 身份验证, 85–86, 387
- Autonomy (HP), 347, 348–349
- 可用性. 另请参见 HA
  - 一致性和, 45–47
  - Dynamo 论文, 10
  - 企业应用程序要求, 19
  - 键值存储, 98–99
- Avro 架构
  - Oracle NoSQL 支持, 127
  - 使用...的强类型, 102
  - Voldemort 支持, 124
- 向后推理, 285–286
- BASE (基本可用, 软状态, 最终一致性)
  - 与 ACID 对比, 45
  - 定义, 42
- BaseX Technologies, 136–137
- 批处理
  - BigTable, 177–178
  - map/reduce, 54–55
- Berkeley DB, 125–126
- BI (商业智能)
  - 评估 NoSQL 选项, 71
  - 集成技术以..., 53–54
- 大数据, 172
- Bigtable. 另请参见 Bigtable 性能; Bigtable 可扩展性; 特定 Bigtable 克隆的名称
  - Accumulo, 183–184
  - 主动-主动集群, 154
  - 在混合 NoSQL 数据库中添加功能, 385–386
  - 批处理, 177–178
  - 中的二进制值, 143
  - Bloom 过滤器, 175–176
  - Cassandra, 190–191
  - 单元格级安全, 182–183
  - 集群, 145–146
  - 列族, 142–143
  - 列式数据类型和, 31
  - 分区安全, 181–182
  - 一致性, 185–186
  - 反规范化数据, 146–147, 175
  - 与文档存储对比, 202–204
  - 快速插入数据, 189
  - 一般讨论, 141
  - Google 关于...的论文, 1, 8, 156–157
  - HBase, 179
  - 与...的 HDFS, 176–177
  - 高可用性, 157–158
  - ...的历史, 171–172
  - Hypertable, 186–187
  - 锁定数据, 148
  - 用于...的 map/reduce, 177–178
  - 分区和, 144
  - 复制, 156–158
  - 可靠性, 149, 190
  - 基于角色的访问控制, 181
  - 行键, 142, 172–175
  - 安全, 180–181
  - 中的稀疏数据, 167–168
  - 用...替代键值存储, 188–189
  - 同步时钟, 154–155
  - 平板服务器, 148–149
  - 中的时间戳, 143
  - 用例, 167–170
- Bigtable 性能
  - C++ 与 Java 对比, 184
  - 缓存数据, 150
  - 压缩, 150
  - 过滤数据, 151
  - 索引, 184–185
- Bigtables 可扩展性
  - 聚合数据, 162
  - 动态集群, 163
  - 索引, 160–162
  - 并行摄取数据, 159
  - 内存缓存, 159–160
- 二进制数据, 143
- 二进制 JSON (BSON), 252
- 桶, 32
- 块压缩, 150
- Bloom 过滤器, 151, 172, 175–176
- 布尔逻辑, 318, 320, 321
- BPM (业务流程管理), 222
- Brewer, Eric, 46
- BSON (二进制 JSON), 252
- NoSQL 的业务评估
  - 添加所需功能, 75–76
  - 云计算, 77
  - 国际注意事项, 76–77
  - 获得价值, 73
  - 开源与商业对比, 74–75
  - 技能要求, 73
  - 支持, 73–74
  - 供应商能力, 76
- 商业智能. 另请参见 BI
- 业务流程管理
- (BPM), 222

### C

- C++, 158, 184, 253
- 基于缓存的分片, 314
- 缓存
  - Bigtables 性能, 150
  - 历史, 107, 118
  - 用于...的键值存储, 114
  - NoSQL, 313
  - Oracle Coherence, 126
  - 扩展 Bigtables, 159–160
- CAP (一致性, 可用性, 分区容忍性) 定理, 45–47
- CAS (比较并交换), 43, 127
- Cassandra
  - 主动-主动集群, 197–198
  - ...的优势, 188
  - 与...的分析, 195
  - 块压缩支持, 150
  - Bloom 过滤器支持, 151
  - 集群, 194
  - 集群名称, 175
  - 中的集群顺序, 175
  - 列名, 194–195
  - 定义, 2
  - 快速插入数据, 189
  - 全局复制, 190
  - NoSQL 的历史, 10
  - 索引, 195–196
  - 作为日志数据库, 54
  - 监控, 197
  - 空值和, 14
  - 概述, 190–191
  - 分区和, 46
  - 安全, 196
- Cassandra 查询语言 (CQL), 193
- CC (通用准则), 87
- 单元格级安全, 182–183
- 比较并交换 (CAS), 43, 127
- Chubby, 171
- CLF (组合日志文件), 355
- 时钟, 同步, 154–155
- 云环境
  - 集群可扩展性, 91
  - Cassandra NoSQL 选项, 77
  - 中的 MapReduce, 397–398
  - 中的 MongoDB, 254–255
  - 对...的 NoSQL 支持, 57–58
  - 中的 Riak, 136–137
- Cloudera, 179, 184
- 集群
  - 主动-主动集群, 154, 197–198
  - 避免发现延迟, 101
  - Bigtables, 145–146
  - Cassandra, 194
  - 定义, 41
  - 灾难恢复, 89
  - 动态, 163
  - HDFS, 176–177
  - Neo4j, 313


- 集群（续）
  - 在 OrientDB 中，299
  - 分区和，100
  - Redis 支持，120
  - 可扩展性，91-92
  - 共享无，44
- 代码维护，415
- Coherence，126, 234
- 集合，39
- 列族，142-143
- 列名排序，175
- 列式数据类型。另请参见 Bigtables
  - 定义，28
  - 概述，30-32
  - 产品列表，38
- 组合日志文件 (CLF)，355
- 组合查询，280-281
- 逗号分隔值 (CSV)，240
- 商品硬件
  - 优势，145
  - 定义，8
  - NoSQL 优势，403-404
  - NoSQL 支持，12, 16
  - 跨...扩展，65-67
- 公共标准 (CC)，87
- 合并，150, 242
- 隔离安全
  - 针对 Bigtables，181-182
  - 针对文档存储，244-245
  - 针对混合 NoSQL 数据库，387
  - 针对 MarkLogic，395-396
  - 概述，81-82
- 商品编程语言，158, 184
- 复合文档模式，295
- 复合索引，250, 253
- 压缩，150
- 冲突解决
  - 在键值存储中，103-104
  - 读修复方法，129
- 连接器，328
- 一致性
  - ACID 概述，42-43
  - 可用性和，45-47
  - BASE 概述，44
  - Bigtables，185-186
  - Cassandra，194-195
  - 选择方法，45
  - 文档存储，218-219, 241-242
  - Dynamo 论文，10
  - 最终一致性模型，25, 416
  - 键值存储，98
  - Oracle NoSQL，127
  - 概述，42
  - 分区和，129
  - 性能权衡，26
  - Riak，130-131
  - 速度与，248
  - 脑裂现象和，128
  - Voldemort，124-125
- 一致性、可用性、分区容忍性 (CAP) 定理，45-47
- 内容处理框架 (CPF)，223, 242, 390
- 上下文感知计算，121-122
- 共现，331, 333
- Cookie，113
- 协处理器，178
- 混合 NoSQL 产品的成本，364
- Couchbase
  - 更改数据结构，227
  - 持久性，216
  - 作为 memcached 替代品，234
  - 移动同步，255
  - 概述，235-236
- CouchDB，10
- 计数 (内容处理框架)，223, 242, 390
- CPF (Cassandra 查询语言)，193
- CRM (客户关系管理)，28
- CSV (逗号分隔值)，240
- Culvert，161
- Cypher 语言，305
- DAML (DARPA 代理标记语言)，291
- DARPA (国防高级研究计划局)，291
- 仪表盘，54
- 数据中心
  - 主动-主动集群，154
  - 灾难恢复站点，153
  - 高可用性，157–158
  - 可靠性，156–158
  - 之间的复制，217
  - 时钟同步，154–155
- 数据爆炸，7, 8
- 数据农场，39
- 数据隐私，272–273
- 数据安全，67–68
- 数据存储类型。另请参见特定数据存储类型的名称
  - 列式，30–32
  - 文档存储，36–37
  - 图存储，33–36
  - 键值存储，32–33
  - 概述，28–29
  - 搜索引擎和，37
  - 三元存储，33–36
- 数据类型
  - 在 Aerospike 中，123
  - Bigtable 列和，184–185
  - HBase 支持，143
  - JSON，135–136
  - 在键值存储中，102, 119
- 数据仓库，53, 333
- 数据库更改协议 (DCP)，216
- 数据库管理系统 (DBMS)，362
- 数据库，定义，39
- DataStax，163, 197
- DBMS (数据库管理系统)，362
- DBpedia，283, 289
- DCP (数据库更改协议)，216
- DDoS (分布式拒绝服务) 攻击，107
- 调试，93–94
- 国防高级研究计划局 (DARPA)，291
- 分隔文件，60
- 针对 Bigtable 的反规范化数据，146–147, 175
  - 定义，15, 141
  - 针对文档存储，211–212, 231–232
  - 查询可扩展性和，90
- 国防部 (DoD)，409
- 字典，323
- Dijkstra 算法，310
- 有向图，34, 270
- 灾难恢复。另请参见 DR
- 灾难恢复站点，153
- 磁盘复制，41
- 分发层，176–177
  - HDFS，342
  - Lucene，342
  - NoSQL，12, 16
  - RDBMS 的，25
- 分布式拒绝服务 (DDoS) 攻击，107
- 文档分区，102
- 文档存储。另请参见特定文档存储的名称
  - 针对...的聚合函数，50
  - 文章文档，204
  - Bigtable 与...对比，202–204
  - 将搜索引擎与...结合，344–347
  - 磁盘上的压缩表示，205–206
  - 一致性，218–219, 241–242
  - 一致性与速度，248
  - Couchbase，235–236
  - 定义，29
  - 反规范化数据，211–212, 231–232
  - DocumentDB，239
  - 持久性，215–216
  - FpML 格式，204
  - 从文档生成三元组，382–383
  - 传入三元组，229–230
  - 索引，236, 253–254
  - 内存缓存，234
  - 作为键值存储，208–209
  - 管理变化的数据结构，226–228
  - MarkLogic，246–247, 347, 389
  - memcached 层，234
  - 移动同步，235
  - MongoDB，249–250
  - 概述，36–37, 240
  - 文档的部分更新，209–210
  - 产品列表，38
  - 发布内容，221–224
  - 相关数据，230–231
  - 针对...的复制，216–218
  - 搜索引擎和，37
  - 搜索，243–244
  - 安全，244–246
  - 分片，214–215
  - 流式更改，210–211
  - 支持 XML 和 JSON，242–243
  - 树结构，202–204
  - 非结构化文档，206–207, 225–226
  - 将 SQL 与 REST API 结合使用，237
  - 针对...的 Web 应用程序，247–248
- 文档，75
- 基于文档的分区，129
- DocumentDB
  - 附件，224
  - 概述，239
  - 使用...序列化 .NET 对象，238–239
  - 通用索引，227, 236
  - 将 SQL 与...结合使用，237
- DoD (国防部)，409
- dotCloud，255
- DR (灾难恢复)
  - 企业应用程序要求，19, 373
  - 评估 NoSQL 选项，89
  - 针对 MongoDB，255
  - 针对...的复制，149
  - 针对 Riak，137
  - 针对三元存储，278
- Dropbox，235
- 持久性
  - 针对文档存储，215–216
  - 企业应用程序要求，79
  - MarkLogic，394–395
  - NoSQL 的，408
  - 概述，87–88
- 动态集群，163
- Dynamite，10
- Dynamo 论文
  - 键值存储和，118
  - 概述，10

## E

- EAL2 (评估保障级别 2)，246
- ECM (企业内容管理)，222, 323, 363
- 电子商务产品搜索，335–337
- 边，260
- 弹性，416
- Elasticsearch
  - 定义，2
  - JSON 通用索引，350
  - 概述，352, 354–355
  - 脚本查询，350
  - 支持，357–358
- Elasticsearch (Elasticsearch、Logstash 和 Kibana)
  - 堆栈，350, 354
- 端点，HBase，178
- 企业应用程序。另请参见使用 Bigtables 的企业应用程序；使用键值存储的企业应用程序
  - 主动-主动集群，154
  - Aerospike，122–123
  - 聚合数据，162
  - 数据安全，371–372
  - 持久性，79, 87–88
  - 动态集群，163
  - 高可用性，157–158, 372–373
  - 高安全环境，373–374
  - 关键任务功能，78
  - MongoDB 支持，256
  - 针对...的 NoSQL 支持，18–20, 409
  - 可靠性，156–158
  - 安全，79
  - 时钟同步，154–155
  - 使用混合 NoSQL 数据库，369–371
  - 使用三元存储，276–277
  - 厂商声明和，78–79
- 使用 Bigtables 的企业应用程序
  - 并行摄取数据，159
  - 内存缓存，159–160
  - 日志文件分析，168–170
- 使用键值存储的企业应用程序
  - 复杂结构，108–109
  - 扩展，105–107
  - 简单结构，108
- 企业内容管理 (ECM)，222, 323, 363
- 企业数据平台，328
- 企业搜索
  - 针对...的分析，331–333
  - 针对...的 API，330–331
  - 数据搜索，338–339
  - 电子商务产品，335–337
  - Elasticsearch，352, 354–355
  - GSA，349
  - HP Autonomy，348–349
  - IBM OmniFind，349
  - Kibana，355–356
  - Logstash，355
  - 概述，327–328
  - 安全，328–329
  - SharePoint，348
  - 用户界面，329–330
- 实体丰富/提取
  - 定义，24
  - 评估 NoSQL 选项，69
  - 在三元存储中存储文档，294
  - 针对非结构化文档，225–226
- ETL (提取、转换和加载)，72, 299, 364, 401–402, 414
- 评估保障级别 2 (EAL2)，246
- Evans, Eric，10
- 最终一致性模型
  - 定义，25
  - 针对文档存储，219
  - NoSQL 优势，416
  - Oracle NoSQL，127
  - 读修复方法，98
  - 针对复制，216
- Evernote，235
- 精确匹配支持，167–168
- Excel 数据，21
- Explorer 应用程序，380
- 扩展数据库，71–72
- 可扩展超文本标记语言 (XHTML)，204
- 可扩展标记语言。另请参见 XML
- 可扩展样式表语言 (XSLT)，9, 224
- 外部身份验证，85–86
- 提取、转换和加载 (ETL)，72, 299, 364, 401–402, 414

## F

- Facebook，10
- 分面搜索导航
  - 聚合函数和，70
  - Amazon 示例，69–70
  - 定义，62, 318, 322, 330
  - SolrCloud 支持，344
- 故障处理，156–158
- 误正指针，374
- 误正，329
- FAST (Microsoft)，347, 348
- 提取，296
- 字段
  - 填充符，40
- 过滤数据，151
- 金融产品标记语言。
  - 另请参见 FPML
- 金融服务，115
- 闪存数据库，30
- 闪存存储，121–123
- 灵活性，14
- 灵活复制，41, 218
- FOAF (朋友的朋友)，291
- 强制 fsync 刷新，120
- 外键，40
- 森林 (MarkLogic)，242
- 前向推理，285–286
- FpML (金融产品标记语言)
  - 定义，22–23
  - 在文档存储中，204–205
  - 用例，60
- Franz，304
- 朋友的朋友 (FOAF)，291
- fsync 刷新，120
- 完全可串行化，395, 408

## G

- GEDCOM (家谱数据通信)，291
- GeoNames，283, 288
- 地理空间搜索，336–337, 344
- GFS (Google 文件系统)，171, 176
- 全球复制，190
- Google
  - Bigtable 论文，8, 156–157
  - Bigtables 历史，171–172
  - ETL 和，365
  - 成立，9
  - MongoDB 支持，255
  - NoSQL 历史，1

- Google（续）
- 搜索引擎概述，321–322
- 语义技术，367
- TrueTime API，155
- Google 文件系统 (GFS)，171, 176
- Google 搜索设备 (GSA)，341, 349
- 语法，搜索，321, 330
- 图数据库。另请参见特定图数据库名称
- 图数据库名称
- 向关系中添加数据，305
- 客户图语言，305–306
- 可分布性，16
- 动态变化的关系，25
- 命名图，268–269, 280
- Neo4j，306–307
- 针对查询速度优化，305
- 概述，33–36
- 产品列表，38
- 查询，262–263
- 关系，15, 263
- 纵向扩展与横向扩展，310–311
- 服务器设置方法，277
- 分片与，276
- 三元存储与，263–264
- GSA (Google 搜索设备)，341, 349
- gzip 压缩，150

### H

- HA (高可用性)
- Bigtables，146, 157–158
- Elasticsearch，354
- 企业应用要求，19, 372–373
- 评估 NoSQL 选项，88–89
- 支持，16
- 三元存储，277–278
- Hadoop
- Aerospike 支持，122
- 使用 map/reduce 进行批处理，54–55, 177–178
- HDFS，55–56
- 将键值存储与 Hadoop 集成，134–135
- MarkLogic 支持，393–394
- Hadoop 分布式文件系统。另请参见 HDFS
- Hazelcast，234, 298
- HBase
- 数据聚合，162
- 修改列定义，13
- 块压缩支持，150
- Bloom 过滤器支持，151
- 使用集群示例，145
- 协处理器，178
- 数据，147
- NoSQL 历史，10
- 局部性组，159
- 概述，179
- 表服务器，148
- HDFS (Hadoop 分布式文件系统)
- Bigtables 历史，172
- MarkLogic 支持，393–394
- 概述，55–56
- 扩展要求，158
- 在其中存储文件，146
- 与 Bigtables 一起使用，176–177
- Hibernate 库，9
- 高可用性。另请参见 HA
- 高性能缓存 (hpc)，313
- 高安全性环境，373–374
- 提示交接，129, 194
- 历史
- Amazon Dynamo 论文，10
- Bigtables，171–172
- 商业组织影响，1
- 第一次 NoSQL 会议，9
- Google Bigtable 论文，8
- NoSQL 的最新发展
- 第二次 NoSQL 会议，10
- 跳数，262, 263
- 水平扩展，91, 403–404
- HP Autonomy，347, 348–349
- hpc (高性能缓存)，313
- 混合 NoSQL 数据库
- 优势，363–367
- 中的 Bigtables 功能，385–386
- 中的组合服务，384–385
- 数据安全性，371–372
- 定义，29
- 企业应用，369–371
- 一般讨论，361
- 从文档生成三元组，382–383
- MarkLogic，387–388, 389–390
- OrientDB，362, 381–382, 383
- 概述，38
- 多语言持久化与，362–363
- 产品列表，39
- 安全性，读取，383
- 安全性，386–387
- 用例，375–380
- Hypertable
- ACID 支持，186
- 块压缩支持，150
- Bloom 过滤器支持，151
- 数据类型与，143
- 精确匹配支持，168
- NoSQL 历史，10
- 概述，186–187

### /

- IA (信息保障)，87
- IBM OmniFind，347, 349
- IdAM (身份和访问管理)，84–85
- 图像存储作为用例，60
- 阻抗失配，373
- IndexDepot，357
- 索引
- Aerospike 二级索引，123
- AllegroGraph 自动索引，301
- Bigtables 性能，184–185
- Cassandra，195–196
- 复合，250, 253
- 用于数据存储，323–324
- 文档存储，236
- 键上的索引，173
- Lucene，342
- MongoDB，253–254
- 限定符，167
- 范围，52, 391–392
- 扩展 Bigtables，160–162
- 搜索引擎，319–320
- 二级索引，129–130, 253
- 术语，41
- 更新的及时性，62–63
- 通用，52, 345, 350, 390–391
- Indexisto，357
- 推理，285–286
- 信息保障 (IA)，87
- 信息爆炸，8
- 摄取操作符，72
- 继承，81
- 内存缓存
- 用于文档存储，234
- 对数据操作，346
- 概述，107
- 扩展 Bigtables，159–160
- 在 Voldemort 中，124
- 内存数据库，30, 106
- 集成技术
- 使用 map/reduce 进行批处理，54–55
- 用于商业智能，53–54
- 云环境，57–58
- 扩展数据库功能，71–72
- HDFS，55–56
- map/reduce 和键值存储，134–135
- 搜索引擎，52–53
- 语义技术，56–57
- 国际注意事项，76–77
- 解释型编程语言，158
- 逆文档频率，320
- 倒排索引，320

### J

- JAAS (Java 身份验证和授权标准)，85
- Java，184, 253
- Java 数据库连接 (JDBC)，71, 299
- Java 本机接口 (JNI)，124
- Java 持久化 API (JPA)，299
- Java Servlet API，302, 417
- JavaScript 对象表示法。另请参见 JSON
- JDBC (Java 数据库连接)，71, 299
- JNI (Java 本机接口)，124
- 日志，159
- Joyent Cloud，255
- JPA (Java 持久化 API)，299
- JSON (JavaScript 对象表示法)
- Avro 架构，102
- 文档存储概述，29, 201
- FpML 格式与，205
- MongoDB 支持，252
- 作为简单结构，108
- SQL 语法，224
- 在文档存储中支持，242–243
- 非结构化数据，350
- 用例，60
- 在 Riak 中使用，135–136
- Web 应用程序与，249

### K

- Kerberos 身份验证，196, 244, 255
- 基于键的分片，214
- 键值存储。另请参见特定键值存储的名称
- ACID 支持，99
- Aerospike，122–123
- 可用性，98–99
- Berkeley DB，125–126
- 复杂结构，108–109
- 一致性，98
- 上下文感知计算，121–122
- 数据建模，119
- 数据类型，102
- 定义，28
- 作为文档存储，208–209
- Dynamo 论文与，10, 118
- 一般讨论，97
- 处理分区，128–129
- 内存缓存，118
- JSON 数据，135–136
- 密钥管理，99–100
- 在关系数据库之上分层，123–125
- map/reduce 与，134–135
- 流行度，10
- Oracle NoSQL，126–128
- 概述，32–33
- 分区，100–101
- 产品列表，38
- Redis，120
- 复制，103, 118–119
- Riak，130–131
- 扩展，105–107
- 二级索引，129–130
- 选择，133
- 简单结构，108
- 技能要求，134
- 使用 Bigtables 替代，188–189
- 用例，112–114
- 版本控制，103–104
- Voldemort，124–125
- Kibana，354, 355–356

### L

- 基于标签的访问控制 (LBAC)，373
- Last.fm，10
- 延迟，101, 115
- 延迟加载，382
- LBAC (基于标签的访问控制)，373
- LDAP (轻量目录访问协议)，84, 244, 255, 409
- 旧版应用程序，72
- 链接开放数据 (LOD)，60, 283, 287, 289–290
- LinkedIn
- NoSQL 历史，10
- 关系，24–25
- 使用 Voldemort，124
- 局部性组，159
- 锁定数据，148
- LOD (链接开放数据)，60, 283, 287, 289–290
- 日志文件分析，168–170
- 日志数据库，54, 60
- Logstash，354, 355
- Lucene
- 可分布性，342
- 集成技术，53
- 概述，342
- LZO 压缩，150

### M

- 魔术谓词，303
- 魔术属性，302
- 主键，127
- 多对多关系，14
- map/reduce
- Aerospike 支持，122
- 使用 map/reduce 进行批处理，54–55
- 用于 Bigtables，177–178
- 将键值存储与 map/reduce 集成，134–135
- 在 Riak 中，136
- 映射，定义，33
- MarkLogic
- ACID 支持，219
- 云环境，397–398
- 组合搜索，297
- 中的组合服务，384–385
- 分区安全性，395–396
- 磁盘上的压缩表示，205–206
- 一致性，241–242
- 数据类型，49
- 定义，2
- 文档和三元组，296
- 持久性，394–395
- 细粒度结果，346
- Hadoop 支持，393–394
- 对内存数据操作，346
- 概述，246–247, 299–300, 347, 389–390
- 查询可扩展性，90
- 范围索引，391–392
- 复制，47, 394
- 基于角色的访问控制，395–396
- 架构与，385
- 搜索，52, 243–244
- 安全性，244–246, 386–387
- 支持，396–398
- 更新，244, 246, 345, 390–391
- 版本，354–355
- 主进程，157–158
- Merl
- 主-主复制，103
- 主-从复制，103
- memcached 查询，325–326
- 物化视图，15, 211, 232
- memcached，232–234
- 内存
- 在其中缓存数据，118
- 使用键值存储缓存，114
- 在 Voldemort 中缓存，124
- 内存写入，106
- RAM，118
- 使用日志写入，159
- 合并
- Cassandra，189
- MarkLogic，242
- 元数据
- 添加关系，305
- 目录，377–380
- 用例，60
- 微分片，248
- Microsoft
- DocumentDB，224, 227, 239
- FAST，347, 348
- REST API，237
- 次要键，127
- mlplusplus，247
- MLDotNet，247
- MLJS，247
- MMS (MongoDB 管理服务)，255
- 移动同步，218, 235
- MongoDB
- 与 AllegroGraph 一起，281, 303–304
- 更改数据结构，227
- 检查和设置功能，43
- 云支持，254–255
- 磁盘上的压缩表示，205
- 一致性与速度，248
- 数据安全性与，67–68
- 定义，2
- 企业支持，256
- NoSQL 历史，10
- 历史，253–254
- 索引，245–254
- JSON 文档，249, 252
- 许可其他功能，255
- 单实例，249
- 开源许可证，251–252
- 概述，249–250
- 支持的编程语言，252–253
- 查询可扩展性，90
- 支持，254–256
- 与 Redis 一起使用，120
- MongoDB 管理服务 (MMS)，255
- 监控
- Cassandra，197
- 评估 NoSQL 选项，92–94
- Riak Control 工具，131
- MVCC (多版本并发控制)，43, 241, 395




## N

命名图，264, 268-269, 280

国家安全局 (NSA), 409

自然语言处理 (NLP), 225, 284, 347

Neo4j
- 向关系添加元数据, 305
- 缓存, 313
- 集群, 313
- 自定义图语言, 305-306
- 定义, 2
- 企业版概述, 312
- NoSQL 的历史, 10
- 开放标准, 311-312
- 针对查询速度进行优化, 305
- 概述, 306-307
- 路径查找算法, 310
- 纵向扩展与横向扩展, 310-311
- 分片, 314
- 支持, 314
- 网站, 158

Neo4j Spatial, 158

NoSQL, 30, 155

NLP (自然语言处理), 225, 284, 347

非关系型数据库, 14-16

范式, 41, 109

数据规范化, 15

NoSQL
- 验收测试, 92
- ACID 支持, 17-18, 42-43, 408
- 添加所需功能, 75-76
- 优势, 26
- 聚合函数, 70
- 警报功能, 70
- 基于属性的访问控制, 82-84
- 商业智能, 71
- 商业价值, 73
- 云环境, 77
- 云环境支持, 57-58
- 集群可扩展性, 91-92
- 代码维护与, 415
- 普通硬件, 16
- 隔离安全性, 81-82
- 数据安全性, 67-68
- 数据类型, 28-29, 404, 407
- 定义, 19
- 灾难恢复, 89
- 可分布性, 16
- 持久性, 87-88
- 持久性, 408
- 企业应用程序要求, 79
- 企业应用程序, 18-20, 409
- 实体提取与丰富, 69
- ETL, 401-402, 414
- 最终一致性模型, 416
- 扩展功能, 71-72
- 外部身份验证, 85-86
- 分面搜索导航, 69-70
- 功能概述, 12
- 术语首次使用, 9
- 高可用性, 88-89
- 混合数据库, 29, 38, 39
- 身份和访问管理, 84-85
- 国际化注意事项, 76-77
- IT 趋势, 20-21
- JavaScript 与, 417
- 语言支持, 416-417
- 主要产品, 38-39
- 关键任务功能, 78
- 监控功能, 92-94
- 作为一场运动, 1
- 作为非关系型数据库, 14-16
- 开源软件, 17, 410, 415-416
- 开源与商业, 74-75
- 多语言持久化与, 48-50
- 注意事项, 26
- 查询可扩展性, 89-90
- 查询与搜索, 61-62
- RDBMS 与, 50-51, 411
- 运动的最新进展, 11
- RFI 问题, 64-65
- 基于角色的访问控制, 80-81
- 缩放, 65-67, 403-404, 416
- 作为与架构无关, 12-14, 402-403, 414
- 搜索引擎与, 37
- 第二次会议, 10
- 安全性, 409
- 安全认证, 86-87
- 单点登录, 85-86
- 技能要求, 73
- SQL 与, 413-414
- 支持, 73-74
- 及时性, 62-63
- 非结构化文本支持, 402
- 用例, 60
- 供应商功能, 76
- 供应商声明, 78-79
- 可视化工具, 71

N-Quad 格式, 289

NSA (国家安全局), 409

N-Triples 格式, 266, 289

空值
- 与列式数据类型, 31
- 在 Bigtable 中处理, 167-168
- 在 RDBMS 中处理, 13-14, 166
- 稀疏数据问题, 24

## O

对象缓存, 313

三元组的对象, 33

基于对象的智能, 340

对象关系映射 (ORM), 413

观察者, HBase, 178

OCR (光学字符识别), 324

ODBC (开放数据库互连), 71, 386

Office 文档, 60

OLTP (联机事务处理), 30

OmniFind (IBM), 347, 349

本体论
- 定义, 34, 260
- 描述, 269-270
- PROV-O, 393

OpDBMS (操作型数据库管理系统), 386

开放数据库互连 (ODBC), 71, 386

开放标准, 266

OpenCalias, 69, 226, 284

开源情报, 340

开源软件
- 商业支持, 74-75
- NoSQL 与, 251-252
- NoSQL 优势, 415-416
- NoSQL 误解, 410
- 概述, 17
- 操作型数据库管理系统 (OpDBMS), 386

OpsCenter, 197

光学字符识别 (OCR), 324

OR 布尔逻辑, 320

Oracle
- Oracle DB, 125-126
- Berkeley 层, 126
- 类别讨论, 125
- Oracle NoSQL, 126-128

Ontotext
- 实时合并文档, 296
- 灾难恢复复制, 278
- 文档和三元组, 296
- 从文档生成三元组, 382-383
- 概述, 298-299, 362, 381-382, 383
- 查询中的关系, 57
- 读时架构, 383

ORM (对象关系映射), 413

Oskarsson, Johan, 10

OWL (Web 本体语言), 267, 269, 270, 289, 311

## P

分页, 搜索, 322

部分更新, 文档存储, 209-210

分区
- Bigtable, 144
- Cassandra 和, 46
- 数据与网络, 128
- 定义, 39
- 处理, 128-129
- 键值存储, 100-101, 118-119

路径查找算法, 310

PDF (可移植文档格式), 224

性能
- Bigtable 论文, 8
- Bigtable, 150, 151, 184-185
- 反规范化数据, 109
- Dynamo 论文, 10
- 最终一致性模型与, 25
- 密钥管理与, 99-100
- 键值存储, 97, 106
- NoSQL 优势, 415
- 行键与, 172-173
- 权衡, 26

## Q

PB, 8

管道, 223

多语言持久化
- 未来, 51
- 一般讨论, 48-50
- 混合 NoSQL 数据库与, 362-363

可移植文档格式 (PDF), 224

幂集, 40

三元组的精度, 33

谓词键, 40

处理器, 服务器, 157-158

编程语言
- 编译型语言, 158, 184
- MongoDB 支持, 252-253
- 专有标准, 266

Protocol Buffers, 124

来源查询, 286

PROV-O (PROV 本体论), 272-273, 286, 294, 393

发布内容
- 内容生命周期, 222-223
- 分发到销售渠道, 223-224

QBFR (基于查询的灵活复制), 218

Qbox.io, 357

限定符索引, 167

查询
- 组合, 280-281
- 定义, 12, 41
- 在图存储中, 262-263
- 匹配, 325-326
- 优化 Neo4j 以提高查询速度, 305
- 来源, 286
- 范围, 6, 325
- 反向, 89-90
- 查询可扩展性, 350
- 描述性与查询, 61-62, 318
- 社交图的查询, 291-292
- 在三元组存储中, 260-262

基于查询的灵活复制 (QBFR), 218

## R

R2RML (RDB 到 RDF 映射语言), 290

Rackspace, 10, 255

RAID (廉价磁盘冗余阵列)
- 数据安全性, 371-372
- HDFS 与, 55
- 性能, 106
- 可扩展性, 158

RAM (随机存取存储器), 118, 121, 123, 385

范围索引, 52, 244, 391-392

范围查询, 61

RBAC (基于角色的访问控制)
- 用于 Bigtable, 181
- 用于文档存储, 244-245
- 用于混合 NoSQL 数据库, 387
- 用于 MarkLogic, 395-396
- NoSQL 与, 408-409
- 概述, 80-81

RDB 到 RDF 映射语言 (R2RML), 290

RDBMS (关系型数据库管理系统)
- 采用, 13
- Bigtable 与, 8
- 列式数据类型与, 30-31
- 数据类型与, 28
- 数据库术语与, 39
- 可分布性, 25
- 主导地位, 9
- 动态变化的关系, 24-25
- ETL 与, 401-402
- 关于其局限性的初次会议, 10
- 在其上构建键值存储, 123-125
- 局限性, 21-22
- 将数据迁移到 NoSQL, 290
- NoSQL 与, 411
- 空值, 13-14
- 概述, 14
- 架构重新设计问题, 13, 22-23
- 稀疏数据问题, 24, 166
- 与 NoSQL 一起仍然需要, 50-51
- 非结构化数据爆炸, 23-24
- 视图, 211

RDF (资源描述框架)
- 定义, 56
- 描述本体论, 260
- Oracle NoSQL 的 RDF 图, 127
- 标准概述, 265-267
- 存储与图存储, 264

RDFS (RDF 架构), 267, 269

读取匹配更新 (RMU), 104, 120, 127, 148

读取匹配写入 (RMW), 104

读取并行化, 214

读取修复方法, 98, 124, 129

记录, 40

Red Hat, 17, 255

Redis
- 优势, 97
- 定义, 2
- NoSQL 的历史, 10
- 数据操作, 120
- 概述, 120
- 从节点支持, 119

减少阶段, 55. 另请参阅 map/reduce

廉价磁盘冗余阵列。另请参阅 RAID

关系型数据库管理系统。另请参阅 RDBMS

关系
- 向关系添加元数据, 305
- Bigtable 与, 142
- 定义, 40
- 动态变化, 24-25
- 在图存储中, 260, 263
- 在 OrientDB 中, 57
- 概述, 14
- 社交图, 290-292
- 在三元组存储中存储文档, 294-296
- 在三元组存储中, 263

可靠性
- Dynamo 论文, 10
- 概述, 156

复制
- 主-主集群, 154
- 调整一致性和可用性, 47
- Bigtable, 149
- 定义, 41
- 文档存储, 216-218
- 全局, 190
- Hadoop, 146
- 键值存储, 103, 118-119
- MarkLogic, 394
- MongoDB, 255
- 并行性与, 128
- Riak, 136
- 选择性, 217-218
- 术语, 41
- 三元组存储, 277-278

报告, 53-54

信息请求 (RFI), 59, 64-65

资源描述框架。另请参阅 RDF

REST (表述性状态转移)
- 定义, 54
- NoSQL 对 REST 的支持, 71
- 将 SQL 与 REST 一起使用, 237

反向索引, 41

反向查询, 325

RFI (信息请求), 59, 64-65

Riak
- 冲突解决, 103
- 一致性, 103
- CS 服务, 136-137
- 定义, 2
- 灾难恢复, 137
- 文档分区, 102
- 处理分区, 128-129
- NoSQL 的历史, 10
- 使用 map/reduce 编制索引, 134-135
- 概述, 130-131
- 复制支持, 136
- 搜索, 131, 136
- 二级索引, 129-130
- 从节点支持, 119
- 支持, 136-137
- 在 Riak 中使用 JSON, 135-136
- 将 Redis 与 Riak 一起使用, 120

环 (Cassandra), 190

RMU (读取匹配更新), 104, 120, 127, 148

RMW (读取匹配写入), 104

基于角色的访问控制。另请参阅 RBAC

回滚, 276





### S

- row keys (Bigtables)
  - 设计，172–173
  - 处理非常大的集合，175–176
  - 与值反转，173–175
  - 概述，142
- rows
  - 定义，40
  - 锁定，148

- SaaS (软件即服务)，91
- scale-back，91–92
- scale-out，91
- scaling。另请参阅 scaling Bigtables
  - Aerospike，122
  - 云，91–92
  - 动态集群，163
  - 评估 NoSQL 选项，65–67
  - 键值存储，105–107
  - NoSQL 优势，403–404, 416
  - 概述，158–159
  - 查询，89–90
  - 纵向与横向，310–311
  - 纵向，311
- scaling Bigtables
  - 聚合数据，162
  - 索引，160–162
  - 并行摄取数据，159
  - 内存缓存，159–160
- schemas
  - NoSQL 的无架构结构，12–14, 402–403, 414
  - Avro，102
  - 定义，40
  - Oracle NoSQL 支持，127
  - RDBMS 的重新设计开销，22–23
  - 读时架构，224, 383
- search engine use cases
  - 警报，338–340
  - 电子商务产品，335–337
  - 搜索引擎，338–339
- search pages
  - 警报功能，70, 324–326
  - 与文档存储结合，344–347
  - 定义，29
  - 词典，323
  - Elasticsearch，352, 354–355
  - 分面搜索导航，69–70, 322
  - 语法，321
  - GSA，349
  - HP Autonomy，348–349
  - hybrid NoSQL databases combined
    - 服务，384–385
  - IBM
    - OmniFind，349
  - 索引，319–320
  - 索引数据存储，323–324
  - 集成技术，52–53
  - Kibana，355–356
  - Logstash，355
  - Lucene，342–344
  - MarkLogic，347, 389
  - 匹配查询，325–326
  - 概述，37
  - 分页，322
  - 产品列表，39
  - 查询与搜索，61–62, 318
  - 反向查询，325
  - SharePoint，348
  - 摘要，322
  - SolrCloud，343–344
  - 排序，322
  - 同义词库，323
  - 及时性，62–63
  - 网络爬虫，318–319
- search federation，336
- search index resolution，281
- search results
  - 显示，321
  - 定义，253
  - 在 Riak 中，129–130
  - 行键与，173
- security
  - 认证，86–87
  - 基于属性的访问控制，82–84
  - Bigtables，180–181
  - Cassandra，196
  - 单元格级别，81
  - 隔离区，81–82
  - 数据，67–68
  - 文档存储，244–246
  - 持久性，87–88
  - 企业应用程序要求，79
  - 企业搜索，328–329
  - 外部身份验证，85–86
  - 高安全环境，373–374
  - 混合 NoSQL 数据库，386–387
  - 身份和访问管理，84–85
  - 概述，409
  - 基于角色的访问控制，80–81
  - 深度防御方法，80
  - 单点登录方法，80
- triple stores，302–303
- triple stores，284–286
- semantic technologies，56–57, 366–367
- semantic web，287–290
- semi-structured documents，207
- sentinel process，131
- serialization，124
- servers
  - Cassandra，194
  - 定义，41
  - HDFS，176–177
  - 高可用性，157–158
  - 可靠性，156–158
  - 时钟同步，154–155
  - 平板，148–149
  - 三元存储设置方法，277
- Service Level Agreements (SLAs)，357
- session storage，112–113
- sharding
  - 自动，214–215
  - 定义，214
  - 图存储与，276
  - 基于键，214
  - NoSQL，314
  - NoSQL 数据库，403
  - 三元存储，277–278
- shared-nothing clusters，44, 99, 120, 122
- SharePoint，348
- shredding data，147
- similar results，331
- Simple Knowledge Organization System (SKOS)，267, 269, 271
- Simple Network Management Protocol (SNMP)，255
- Simple Object Access Protocol (SOAP)，48
- single point of failure (SPoF)，157
- Single Sign-On (SSO)，85–86
- skillset requirements，73, 75–76, 134
- SKOS (Simple Knowledge Organization System)，267, 269, 271
- SLAs (Service Level Agreements)，357
- slaves，replication to，118–119
- Smartlogic Semaphore Server，284
- SNA (Social Networking Analysis)，302
- snippeting，323, 330
- SNMP (Simple Network Management Protocol)，255
- SOAP (Simple Object Access Protocol)，48
- social graphs，290–292
- Social Networking Analysis (SNA)，302
- software as a service (SaaS)，91
- solid-state drives。参见 SSDs
- Solr
  - 与 AllegroGraph，303–304
  - 在 Cassandra 中，196
  - 集成技术，53
  - SolrCloud，343–344
- sorted sets，119
- SPARQL (SPARQL 协议和 RDF 查询语言)
  - 定义，56, 267
  - 使用查询，267–268
  - 与 LOD 结合使用，289
  - 版本 1.1，268
- sparse data problem
  - 定义，24, 165
  - 在 Bigtables 中处理，167–168
  - 在 RDBMS 中处理，166
- SPIN (SPARQL Inferencing Notation) API，302–303
- split brain phenomenon，128, 198
- SPoF (single point of failure)，157
- SQL (结构化查询语言)
  - 列式数据类型与，32
  - 用于 JSON 文档，224
  - NoSQL 优势，403, 413–414
  - NoSQL 术语与，9
  - 搜索引擎与，37
- SqoRl Enterprise，161
- SSDs (固态硬盘)
  - Aerospike 支持，121–123
  - 成本，99
  - 企业应用程序要求，106
  - 与 Neo4j，311
  - 性能，189
- SSO (Single Sign-On)，85–86
- SSTable format，150, 172

### T

- StackOverflow.com，74, 249, 357
- stacks，22
- Stanol，69
- stands (MarkLogic)，242
- stemmed text queries，62
- store files，146
- stretching changes to document stores，210–211
- strong typing，102, 184–185
- StrongLoop，9
- Structured Query Language。参见 SQL
- Stumbleupon，10
- subgraphs，37
- subject of triple，33
- SugarSync，235
- support
  - Accumulo，161
  - Elasticsearch，357–358
  - 企业应用程序要求，19
  - MarkLogic，396–398
  - MongoDB，254–256
  - Neo4j，314
  - 商业 NoSQL 与，73–74
  - 开源与商业，75
  - Riak，136–137
  - 厂商声明，78–79
- synchronizing clocks，154–155

- Tableau，54
- tables，40
- tablespaces，39
- table servers，148–149
- TCO (总拥有成本)，26, 417
- TEMIS Luxid，284
- term frequency，320
- Term Frequency-Inverse Document Frequency (TF-IDF)，320
- term lists，101, 320
- term queries，41
- clusters
  - collections，39
  - data farms，39
  - database replication，41
  - databases，39
  - disk replication，41
  - fields，40
  - flexible replication，41
  - foreign key，40
  - indexes，41
  - normal form，41
  - partitions，39
  - primary key，40
  - queries，40
  - records
  - relationships，database，40
  - replication，41
  - reverse index，41
  - rows，40
  - schemas，40
  - servers，41
  - tables，40
  - tablespaces，39
- Terracotta，234
- testing，acceptance，92
- TF-IDF (Term Frequency-Inverse Document Frequency)，320
- thesaurus queries，61, 323
- Thrift，124
- timeline
  - 概述，62–63
  - 关于的 RFI 问题，65
- timestamps
  - 在 Bigtables 中，143
  - 使用冲突解决，103–104
  - 时钟同步，154–155
- transactional data，113
- total cost of ownership (TCO)，26, 417
- transactions。另请参阅 ACID
  - ACID 保证，42–43
  - NoSQL 支持，17–18
  - 期间复制，216
  - 二阶段提交，149
- trends，20–21
- triggers，83
- triple stores。另请参阅特定三元存储的名称
  - ACID 支持，276–277
  - AllegroGraph，304
  - ArangoDB，298
  - 自动索引，301
  - 组合查询，280-281
  - 组合搜索，297
  - 数据来源，272-273
  - 定义，28-29
  - 描述本体，269-270
  - 有向图，270
  - 灾难恢复，278
  - 可分布性，16
  - 文档，与，278-279
  - 动态变化的关系，25
  - 提取语义事实，284-286
  - 前向推理，285-286
  - 与图存储相比，263-264
  - 高可用性，277-278
  - 与 Solr 和 MongoDB 集成，303-304
  - JavaScript 脚本，302
  - MarkLogic，299-300
  - 迁移 RDBMS，290
  - 命名图，268-269, 280
  - OrientDB，298-299
  - 概述，33-36, 264-265
  - 产品列表，38
  - 查询，260-262
  - RDF 标准，265-267
  - 关系，15, 263
  - 安全，302-303
  - 语义技术，56-57
  - 服务器设置方法，277
  - SKOS，271
  - sparql 查询，290-292
  - SPARQL 查询，267-268
  - SPIN API，301-302
  - 存储文档和关系，294-296
  - 跟踪来源，286
  - Turtle，266
  - 二阶段提交，44, 103, 149, 216, 373
  - 双向共现，331

### U

- UAT (用户验收测试)，92
- UDFs (用户定义函数)，50, 122, 209, 392, 415
- Uniform Resource Locators (URLs)，319
- United States Geological Survey
  - (USGS)，287
- universal indexes，52, 345, 350, 390-391
- Universal Unique Identifier (UUID)，106, 113, 144
- unstructured data explosion，23-24
- unstructured documents，206-207, 225-226, 402
- URLs (Uniform Resource Locators)，319
- use cases for Bigtable
  - log file analysis，168-170
  - sparse data，167-168
- use cases for document stores，221-224
- use cases for hybrid NoSQL databases
  - digital semantic publishing，375-377
  - metadata catalogs，377-380
- use cases for key-value stores
  - caching，114
  - session storage，112-113
  - user service personalization，113-114
  - web advertisements，112
- use cases for search engines
  - alerting，339-340
  - e-commerce products，335-337
  - enterprise data searching，338-339
- use cases for triple stores
  - building semantic web，287-290
  - extracting semantic facts，284-286
  - forward inferencing，285-286
  - social graphs，290-292
  - tracking provenance，286
- User Acceptance Testing (UAT)，92
- user-defined functions (UDFs)，50, 122, 209, 392, 415
- USGS (United States Geological Survey)，287
- UUID (Universal Unique Identifier)，106, 113, 144

### V

- versioning，103-104
- vertical scaling，311, 403-404
- vertices，260, 263
- visualization tools，71
- VMware Cloud Foundry，255




- Voldemort
  - NoSQL 的历史, 10
  - 内存缓存, 124
  - 作为 API 的键值存储, 123–124
  - 概述, 124–125
  - 分区, 100

### W

- W3C（万维网联盟）, 33, 266, 286, 393
- WAL（预写日志）, 408
- Web 应用程序
  - 广告, 112
  - 后端, 247–248
  - 一致性与速度, 248
  - NoSQL 变体, 410
  - 会话存储, 112–113
  - 将 JSON 用作数据结构, 108, 249
- 网络爬虫, 318–319
- Web 本体语言（OWL）, 267, 269, 270, 289, 311
- WGS84（1984 年大地测量系统）, 392
- 小部件, 330
- Windows Azure, 255
- 万维网联盟（W3C）, 33, 266, 286, 393
- 预写日志（WAL）, 408

### x

- XDBC（XML 数据库连接）, 246
- XHTML（可扩展超文本标记语言）, 204
- XML（可扩展标记语言）
  - 文档存储概述, 29, 201
  - FpML 格式, 22–23
  - 历史, 9
  - 文档存储中的支持, 242–243
- XML 数据库连接（XDBC）, 246
- XQuery 语言, 83, 243, 246
- XSD（XML 模式定义）, 201, 205, 224
- XSLT（可扩展样式表语言）, 9, 224

### Y

- 雅虎, 9

### Z

- ZooKeeper, 343
- ZRANGEBYLEX 命令, 120
- ZVents, 10

## 关于作者

**亚当·福勒** 是 MarkLogic Corporation 的首席销售工程师，MarkLogic Corporation 是一家位于英国的企业级 NoSQL 数据库公司。他之前曾在英国小型电子表单公司 edge IPK（现属 Temenos 集团）工作，也曾在企业内容管理（ECM）和业务流程管理（BPM）领域的大型供应商（如 IBM FileNet）任职。

在 IBM FileNet 工作期间，他合著了一本关于 IBM FileNet P8 平台和架构的 IBM Redbook，并撰写了书中大部分平台、内容、用例和安全信息。

他受过企业级 Java 软件工程师的培训，曾为英国多家公司和大学开发内容管理和学生管理系统。

他热衷于为客户解决棘手问题的企业级软件解决方案。他主要在公共部门（包括民用和国防领域）工作，但也有媒体、零售银行、零售保险和再保险等多个领域的过往经验。

业余时间，他是特伦特翼航空训练团（ATC）的学员部队教官，在英国和国外指导青少年进行操练、着装、纪律以及冒险训练活动。

亚当住在切斯特菲尔德，这是英国德比郡的一个自治市，他在整个英国工作。他尽可能多地与妻子温迪和他们的年轻 labradinger（拉布拉多寻回犬与英国春季西班牙犬的杂交犬）莱奥共度时光。

## 献词

致所有热衷于利用新技术解决棘手问题的人。

## 作者致谢

首先，我想感谢我的妻子温迪，在过去一年里，我闭门写书，她一直包容我（并且，是的，忍受我为此绞尽脑汁）。温迪，没有你的支持，我无法完成这本书。

同时，我要感谢 MarkLogic 的许多优秀人士在写书过程中给予我的支持，以及其他为 NoSQL 公司工作的热情人士，他们通过 Twitter 和电子邮件与我沟通，为本书提供了及时的意见。

## 出版社致谢

| 角色 | 姓名 |
|------|------|
| 项目编辑 | Pat O'Brien |
| 文稿编辑 | Melba Hopper |
| 技术编辑 | Allen G. Taylor |
| 编辑助理 | Claire Brock |
| 高级编辑助理 | Cherie Case |
| 项目协调员 | Patrick Redmond |
| 封面图片 | ©iStock.com/cosmin4000 |

## WILEY 最终用户许可协议

访问 www.wiley.com/go/eula 获取 Wiley 的电子书 EULA。
