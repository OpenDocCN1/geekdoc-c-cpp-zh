

## 业务服务

集成版编程模型的核心是业务服务，用于以一致的方式对不同类型的服务提供商进行建模。服务是您企业或业务合作伙伴的业务功能。您可以使用集成工具开发各种类型的服务，包括 Web 服务、流程、EIS（J2EE 连接器）服务、JMS 服务等等。WSDL 用于描述任何类型服务的模型。

## 业务流程

业务流程是代表业务操作一部分的服务实现。它可以完全自动化，也可能在某些点需要人工交互。WebSphere Studio Application Developer Integration Edition 提供了一个模型，允许您以非常高效的图形方式实现这些流程。

以下各节讨论如何将开发的流程作为 Web 服务公开，如何在流程中调用 Web 服务，以及主要相关问题是什么。

有关 WebSphere Studio Application Developer Integration Edition 及如何开发 Web 服务的参考信息，请参见第 195 页的 7.6，“进一步信息”。

## 7.4.2 将流程作为 Web 服务公开

将流程作为 Web 服务公开是一项简单的活动。WebSphere Business Integration Server Foundation 的业务流程引擎基于使用 Web 服务概念的 BPEL4WS 语言。

BPEL 规定，流程与外部世界之间的任何接口都是 Web 服务，并由 WSDL 文件在物理上描述。因此，您只需建立通信的详细信息，即在 Web 服务术语中称为定义绑定。

流程的绑定定义在最后一个开发阶段完成，即 Generate Deploy Code。WebSphere Studio Application Developer Integration Edition 的部署向导显示流程的所有接口。合作伙伴接口部分包含流程向其客户端公开的所有接口。对于每个接口（PortType），可以选择要提供的哪个绑定。示例请参见第 176 页的图 7-4。

![](img/5b2c9dea5bc3d31d7583d88aca94b088_191_0.png)

图 7-4 生成部署代码向导：选择绑定

对于 SOAP/HTTP 绑定，可以指定两个选项：

- IBM Web Services
- Apache

IBM Web Services 引擎是这些选项中最新的一个，它实现了最新标准，包括 JSR 109 和 JSR 101。它还实现了一个优化的 SOAP 解析器，使其性能优于许多竞争对手。Apache 选项仅出于向后兼容性原因提供。

如第 177 页的图 7-5 所示，向导在左侧窗格中显示一个树，对于每个接口，可以定义绑定详细信息。对于 SOAP/HTTP，您可以选择：

- Document Style: RPC or DOCUMENT
- Document Use: ENCODED or LITERAL
- Router Address: the URL where the SOAP listener is available

![](img/5b2c9dea5bc3d31d7583d88aca94b088_192_0.png)

图 7-5 定义流程绑定的 SOAP 样式

样式和编码有四种可能的组合，但只应使用前两种：

- Document/literal

在 Java 和非 Java 实现之间提供最佳互操作性。

- RPC/literal

这是 Java 实现之间的一个不错选择。

- RPC/encoded

早期的 Java 实现（WebSphere 版本 4 和 5.0）支持这种组合，但它不提供互操作性。WS-I 基本配置文件不再支持它，您应避免使用此选项。

- Document/encoded

在实践中不常用。

> **重要**：如果流程接口使用带有复杂类型的消息，向导不允许选择文档样式。在这种情况下，您必须使用文本编码才能与 Business Process Choreographer 实现互操作。事实上，Business Process Container 只能调用文档/文本和 RPC/文本样式的 Web 服务。

要通过 SOAP/HTTP 成功公开流程，流程开发人员应牢记一些产品行为：

- SOAP 引擎不支持以大写字母作为操作名称首字母。
- SOAP 引擎不支持将相同消息用作输入和输出的操作。
- 如果 WSDL 从与其所在不同的目录导入文件（例如 XSD 文件），Web 服务生成器（WSDL2Java）无法运行。

此信息会影响您如何实现 WSDL 文件中定义的业务流程接口。

> 重要：默认情况下，WebSphere Studio Application Developer Integration Edition 生成的 BPEL 文件具有违反前两条规则的接口。当您从 WebSphere Business Integration Modeler 导出 BPEL 文件时，它们违反最后一条规则。

## 7.4.3 调用 Web 服务

在 BPEL 流程中，*合作伙伴链接*是流程与外部合作伙伴之间的双向关系。在用于 Generate Deploy Code 的向导中，在 Referenced Partner 分支下，列出了流程内定义的所有出站合作伙伴链接。对于每个合作伙伴链接，您还可以指定实现该接口的服务，如第 179 页的图 7-6 所示。

![](img/5b2c9dea5bc3d31d7583d88aca94b088_194_0.png)

图 7-6 为合作伙伴链接定义服务和端口

您可以指定的唯一选项是如果有多个，则使用哪个服务和哪个端口。这意味着有关绑定和服务的所有详细信息都在提供的 WSDL 文件中。特别是，要调用的 Web 服务的 URL 在 WSDL 中被硬编码。

为避免混淆，在测试期间，外部 Web 服务应从开发人员的工作站以与目标环境中调用时相同的方式访问，这一点很重要。

正常的生产环境中，服务器受到两个或多个防火墙的保护。在使用 Web 服务进行企业间集成时，应用程序或流程需要通过 HTTP 协议访问互联网。有几种方法可以实现这一目标，我们建议使用 Web 服务网关以获得灵活性。

Web 服务网关是 WebSphere Application Server Version 5 Network Deployment 中实现的产品功能。Web 服务网关的主要功能是将现有的 WSDL 定义的 Web 服务映射到网关向其他方提供的新服务。因此，网关充当代理。外部服务被导入网关，并作为代理服务在企业内部提供。同样，内部服务被导入网关，并作为代理服务在外部提供。这些服务还在需要时发布到相关的 UDDI 目录中。

## 7.5 Web 服务的服务质量

服务质量（QOS）是指平台为选定应用程序提供更好服务的能力。

构建提供极高服务级别的系统是一项挑战，因为需要考虑许多变量。应用程序的成功取决于可扩展性、性能、可用性、安全性和可管理性等因素，所有这些都是避免失败的关键考虑因素。

就 Web 服务而言，QOS 涵盖了一系列技术，用于根据可用网络资源匹配服务请求者与服务提供者的需求。

本节描述了 Web 服务上下文中关于 QOS 的一些注意事项。它不讨论可扩展性和可用性主题，因为这些问题固有于托管 Web 服务的底层中间件平台。有关这些主题与 WebSphere 平台相关的详细信息，请参见第 195 页的 7.6，“进一步信息”中的参考资料。

### 7.5.1 性能

常常会忽略非功能性需求。项目经理可能只有在生产环境中才会面临性能问题，而性能挑战应从项目的设计阶段就开始考虑。

Web 服务技术的主要缺点之一是性能问题。Web 服务的出色互操作性往往以消息处理时间增加为代价。XML 解析始终是一项繁重的工作，即使解析器变得更加智能。

服务设计者应考虑服务粒度对 Web 服务响应时间有显著影响，并决定要作为 Web 服务公开的函数的粒度级别，以避免在 Internet 上进行不必要的消息交换。

