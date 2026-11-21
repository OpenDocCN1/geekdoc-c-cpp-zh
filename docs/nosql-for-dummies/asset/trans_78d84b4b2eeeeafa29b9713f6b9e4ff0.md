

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

## 本章内容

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

