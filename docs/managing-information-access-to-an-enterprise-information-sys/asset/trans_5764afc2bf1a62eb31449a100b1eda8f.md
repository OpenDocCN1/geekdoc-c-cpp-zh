

## 7.6.1 来自 IBM 的 Redbooks

Web services 主题在 IBM 国际技术支持组织的许多出版物中广泛介绍。以下是本章中提到的那些 redbooks 的摘要：

- Using Web Services for Business Integration, SG24-6583
  - Web services 技术和标准
  - 事务

- Patterns: Service-Oriented Architecture and Web Services, SG24-6303 和 Patterns: 使用企业服务总线实现 SOA, SG24-6346
  - SOA 现象：动机、演进和最佳实践

- z/OS WebSphere Application Server V5 和 J2EE 1.3 安全手册, SG24-6086
  - 与 EIS 集成相关的安全问题
  - Web Services 安全的简要说明

- IBM WebSphere V5.1 性能、可扩展性和高可用性 WebSphere 手册系列, SG24-6198
  - WebSphere 平台作为 Web services 宿主环境的可扩展性和高可用性
  - 关于如何为 Web services 启用缓存的详细性能注意事项

- WebSphere Version 5.1 Application Developer 5.1.1 Web Services 手册, SG24-6891
  - WSDL 简介
  - 实现企业 Web Services (JSR 109)
  - Web services 调用框架
  - Web Services 网关

- WebSphere Version 5 应用开发手册, SG24-6993 描述：
  - Web services 演进
  - 面向服务架构
  - 用于 SOA 的 Web services 方法

- WebSphere Business Integration Server Foundation V5.1, SG24-6318
  - 描述此产品及其 BPEL 引擎的实现

- **模式：用于流程编排和工作流的串行和并行进程, SG24-6306**
  - 描述 BPEL 语言和实现的灵活性

- **在 WebSphere Business Integration Server Foundation 业务流程集成和供应链解决方案中使用 BPEL 进程, SG24-6324**
  - 包含对 WebSphere Studio Application Developer Integration Edition V5.1 的一些清晰说明

- **探索 WebSphere Studio Application Developer Integration Edition V5, SG24-6200**
  - 一本关于该产品如何以面向服务的方式帮助开发的详尽指南

- **IBM WebSphere V5.0 安全, WebSphere 手册系列, SG24-6573**
  - 详细描述安全问题

## 7.6.2 Web 上的资源

您可以在 Web 上找到以下资源：

- 关于 Web services 架构基本特征及其方法优势的讨论
  http://www-106.ibm.com/developerworks/webservices/library/w-ovr/

- 关于 Web services 和 SOA 的白皮书集合
  http://www-306.ibm.com/software/solutions/webservices/resources.html

- 关于 Web services 性能最佳实践的讨论
  http://www-106.ibm.com/developerworks/library/ws-best9/

- 关于 Web services 和 SOA 优势的讨论，请参阅：ROI - Web Services 和面向服务架构的成本与效益，网址为：
  http://roadmap.cbdforum.com/reports/roi/

- 关于 SOAP 缓存的信息，请参阅：WebSphere Dynamic Cache：改进 J2EE 应用程序性能，网址为：
  http://www.research.ibm.com/journal/sj/432/bakalova.html

## 使用 WebSphere Business Integration Adapters 进行集成

本章描述了如何使用 WebSphere Business Integration Adapters 集成 EIS 系统。特别是，它侧重于如何使用 JDBC 适配器与运行在 WebSphere Business Integration Server Foundation 上的 EIS 进行交互。

## 8.1 WebSphere Business Integration Adapters 概述

IBM WebSphere Business Integration Adapters 提供与企业信息系统 (EIS) 的集成。在当今企业拥有需要集成的异构系统的世界中，WebSphere Business Integration Adapter 套件提供了在异构环境中访问信息的途径。

适配器框架提供用于开发和运行适配器的通用运行时和 API。适配器在设计时可配置，在运行时由元数据驱动，使组织能够通过极少量的开发来纳入新的集成流程，从而做到响应迅速和灵活。

WebSphere Business Integration Adapters 允许通过使用集成代理或集成流程进行数据交换和业务流程集成。集成代理，例如 IBM WebSphere InterChange Server 和 IBM WebSphere Business Integration Message Broker，为适配器提供基于中心辐射模式的集成，并提供可用于管理数据集成场景的协作和消息流。集成流程可通过在 WebSphere Business Integration Server Foundation 中使用 Business Process Choreographer 和 Business Process Container 来实现。集成流程在 Business Process Choreographer 中创建，然后使用适配器将不同的业务流程与企业进行集成。

WebSphere Business Integration Adapters 具有一组功能，使它们能够提供按需电子商务，具有适应、扩展流程和快速部署解决方案的能力。适配器包括：

- 可配置

适配器在设计时可配置，以连接到不同的 EIS。适配器可以快速轻松地针对不同的集成代理和服务质量进行配置。

- 由元数据驱动

适配器由元数据驱动，允许在不更改代码或无需任何开发工作的情况下实现多种不同的集成模式。应用程序特定元数据的存在使适配器能够与 EIS 内的不同组件和服务集成，而无需重新编码或进行新开发。使用元数据，适配器可以通过优先处理请求并提供可选的服务质量（例如，与 EIS 配合支持长时间运行的进程）来执行基于上下文的处理。

- 双向

适配器既能向 EIS 发送信息，也能从 EIS 检索事件。向 EIS 发送信息的过程称为 _请求处理_。处理来自集成代理或客户端服务以在 EIS 中执行操作的请求。_事件通知_ 是检索 EIS 组件中的更改和更新，并将这些更改传播到集成代理或客户端服务。

- 多线程请求处理

通常，适配器在请求处理期间是多线程的。因此，适配器可以处理多个同时请求，以在 EIS 上执行不同的操作，从而实现可扩展性和更好的性能。

存在两种不同类型的适配器：

- 应用程序适配器

- 技术适配器

这两种类型的适配器允许与旧版应用程序、大型机系统和不同技术进行集成。应用程序适配器通过使用 EIS 特定 API 提供集成。这些 EIS 包括 SAP；PeopleSoft、i2、JD Edwards、Siebel 和 Oracle Applications。技术适配器使用 JDBC、JMS 和 Web services 等标准技术提供集成。技术适配器包括用于关系数据库的 JDBC、用于文本文件的 JText，以及用于与 WebSphere Business Integration 进行服务集成的 Web services。

有关可用适配器的完整列表，请参阅：

http://www.ibm.com/software/integration/wbiadapters

适配器通常包含一个对象发现组件，允许进行元数据内省和业务对象创建。元数据内省是检索有关 EIS 中的数据、程序对象或进程的信息的过程。

## 8.2 基于适配器的集成

使用 WebSphere Business Integration Adapters 进行集成可以通过使用集成代理或客户端服务来发起请求或接受来自适配器的事件来完成。通过使用适配器框架，代理或客户端可以使用多个 WebSphere Business Integration Adapters 与不同的企业应用程序进行集成。

