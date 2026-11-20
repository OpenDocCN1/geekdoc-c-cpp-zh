

## 从压缩文件导入项目

要导入示例材料中包含的项目压缩文件中的项目：

1. 通过选择“开始” → “程序” → “IBM WebSphere Studio” → “Application Developer Integration Edition 5.1.1”启动 WebSphere Studio Application Developer Integration Edition V5.1.1。
2. 选择“文件” → “导入”。
3. 选择 Project Interchange 作为导入源，然后单击“下一步”（图 A-1）。

![](img/5b2c9dea5bc3d31d7583d88aca94b088_315_0.png)

图 A-1 导入源

4. 单击“浏览”并选择正确的项目压缩文件。
5. 单击“全选”以选择压缩文件中的所有项目，然后单击“完成”（第 301 页的图 A-2）。

![](img/5b2c9dea5bc3d31d7583d88aca94b088_316_0.png)

图 A-2 项目导入。

## 使用第 2 章示例文件

ch02projects.zip 包含可导入到 WebSphere Studio Application Developer Integration Edition V5.1.1 中的项目，ch02workspace.zip 可以解压到包含相同项目的 WebSphere Studio Application Developer Integration Edition 工作区中。项目如下：

- cicsciConnector
- imsConnector
- ITSOJ2EEClientProject
- ITSOSampleEAR
- ITSOSampleEJBProject
- ITSOSampleJavaProject
- J2C Tool Plug-in Import Service

要使用这些示例，您需要能够访问已安装并配置了 WebSphere for z/OS V5 Connectivity Handbook（SG24-7064）中所述 Trader 应用程序示例的 CICS 和 IMS 测试系统。您还需要在 WebSphere Studio Application Developer Integration Edition 中配置测试服务器，并设置其 J2C 资源以访问您的 CICS 和 IMS 系统。

## 使用第 5 章示例文件

ch05projects.zip 包含可导入到 WebSphere Studio Application Developer Integration Edition V5.1.1 中的项目，ch05workspace.zip 可以解压到包含相同项目的 WebSphere Studio Application Developer Integration Edition 工作区中。项目如下：

- cicsciConnector
- CICSJCA
- CICSJCAEAR
- CICSJCAEJB
- CICSJCAWeb
- J2C Tool Plugin Import Service

要使用这些示例，您需要能够访问已安装并配置了 WebSphere for z/OS V5 Connectivity Handbook（SG24-7064）中所述 Trader 应用程序示例的 CICS 测试系统。您还需要在 WebSphere Studio Application Developer Integration Edition 中配置测试服务器，并设置其 J2C 资源以访问您的 CICS 系统。

## 使用第 7 章示例文件

ch07projects.zip 包含可导入到 WebSphere Studio Application Developer Integration Edition V5.1.1 中的项目，ch07workspace.zip 可以解压到包含相同项目的 WebSphere Studio Application Developer Integration Edition 工作区中。项目如下：

- StockAnalysisBP
- StockAnalysisBPEAR
- StockAnalysisBPEJB
- StockAnalysisBPWeb
- StockAnalysisSP
- StockAnalysisSPEAR
- StockAnalysisSPEJB
- StockAnalysisSPWeb
- ValidatorEAR
- ValidatorWeb
- Servers

这些项目包含两个服务项目，用于开发红皮书 Stock Analysis 示例的业务流程和系统流程，其要求在第 82 页的“股票分析服务”中描述。还有一个 Web 服务项目（Validator），可用于测试股票分析服务。

## 使用第 8 章示例文件

ch08projects.zip 包含可导入到 WebSphere Studio Application Developer Integration Edition V5.1.1 中的项目，ch08workspace.zip 可以解压到包含相同项目的 WebSphere Studio Application Developer Integration Edition 工作区中。项目如下：

- cicsecConnector
- JDBCAdapter
- JDBCAdapterEAR
- JDBCAdapterEJB
- JDBCAdapterWeb
- J2C Tool Plugin Import Service

samples.zip 文件应解压到临时文件夹。它包含：

- 一个 readme.txt 文件
- Configure MQ 文件夹
  - configure_mq.txt 文件可用于定义 JDBC 适配器使用的 WebSphere MQ 队列
- Database 文件夹
  - CreateStockInfoTable.txt 文件可用于定义并加载示例代码使用的 STOCKINFO 数据库表
  - stockdbdata.txt 文件包含 STOCKINFO 表的示例数据
- WAS Adapter Export 文件夹包含从系统管理器导出的 WebSphere Application Server 项目文件，如第 8.5.4 节“构建并导出适配器项目”（第 217 页）中所述

## 使用第 6 和第 9 章示例文件

ch06and09projects.zip 包含可导入到 WebSphere Studio Application Developer Integration Edition V5.1.1 中的项目，ch06and09workspace.zip 可以解压到包含相同项目的 WebSphere Studio Application Developer Integration Edition 工作区中。项目如下：

- IMSCconnector
- IMSServiceEAR
- IMSServiceEJB
- Servers
- TraderEISCompEAR
- TraderEISCompEJB
- TraderLogEJB
- TraderSP
- TraderSPEAR
- TraderSPEJB
- TraderSPWeb
- J2C Tool Plugin Import Service

请注意，samples.zip 文件包含 ch06and09projects.zip 中的许多相同项目，但它还包含建模和设计文件。您应将 samples.zip 文件解压到临时文件夹。它包含：

- 一个 readme.doc 文件
- ITSO Residency.zip

此文件包含用于描述股票交易场景开发的业务流程模型。它是 WebSphere Business Integration Modeler 导出文件。它包含业务项 Analysis Details、Order Details 和 Trade Details。它包括流程模型 Stock Analysis、Stock、Brokerage 和 Stock Trade。

- JMSJCADesign.zip

该文件包含使用 XDE 开发人员开发的 Trader EIS 组件的 EJB 代码模型。代码模型包括 StockOrderBO、StockOrderRequest 和 StockOrderConfirmation Java 类。它还包含 TraderMFeature EJB 和 TraderMISIntegration EJB。已从此模型创建了如第 6.4 节“使用 JMS 开发 EIS 集成”（第 137 页）中所示的 UML 图。

## IMSService.jar

该文件包含使用 WebSphere Studio Application Developer Integration Edition 生成的 IMS 访问代码。它包括：

- 包含 IMS 绑定的 WSDL 文件：Trader.wsdl、TraderIMS*.wsdl
- 实用程序类：INPUT、OUTPUT、WSIF Format Handlers
- 用于调用 IMS 事务的代理类：TraderProxy.java
- 用于测试代理的 JUnit 测试类：TraderProxyTest.java

## TraderEISCompEAR.ear

此 EAR 文件包含 TraderEISCompEJB 模块及编译该模块所需的实用程序 JAR（IMSService.jar、IMSServiceEJB.jar）。TraderEISCompEJB 模块包含以下 EJB：

- IMS 功能会话 Bean：TraderMSFeature
- EIS 组件会话 Bean：TraderIntegration
- 处理传入消息并调用 TraderIntegration 的 MDB：TraderIntegrationMDB
- 用于将回复发送回客户端的会话 Bean：TraderReply

## IMSServiceEAR.ear

此 EAR 文件包含 EIS 组件的客户端代码。这些 EJB 已用于测试 Trader EIS 组件。后来，它们也被包含在 Trader 系统流程（BPEL）中以调用 EIS 组件。该 EAR 包括编译该模块所需的实用程序 JAR（IMSService.jar、TraderEISCompEJB.jar）以及具有以下 EJB 的 IMSServiceEJB 模块：

- 用于创建并向 Trader EIS 组件发送 JMS 请求的会话 Bean：TraderIntegrationTest
- 用于接收并记录来自 EIS 组件回复的 MDB：TraderReplyTest

## TraderLogEJB.jar

此 EJB 模块包含用于记录发送到 EIS 组件的请求消息的两个 EJB（参见第 9.4.1 节“事务支持”，第 289 页）。该模块包含：

- 用于在数据库中记录请求的实体 Bean：LogCMP
- 用于在请求时创建 LogCMP 对象的会话：LogSB

