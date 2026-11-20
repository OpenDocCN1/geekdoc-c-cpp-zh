

作为性能规则，服务设计师应努力发布粗粒度服务，这些服务接受所有必要的参数和信息，从而允许服务提供方代表消费应用程序完成尽可能多的工作。目标是最大限度地减少消费者为完成一组业务任务所发出的请求数量。最少数量的请求可确保网络延迟、系统 I/O 以及线程或进程等待状态的影响最小，当多个请求汇总时，这些影响可能导致显著延迟。

例如，对于采购订单服务，最好允许消费者在单个请求中指定产品 SKU 编号、数量、信用卡或借记卡信息、账单和送货地址信息以及折扣优惠券。请求本身可能在服务提供方启动多个原子事务（信用卡授权、费用提交、库存查询和更新、订单履行），如有需要，每个事务都可以撤销或逆转，同时支持整体业务流程。

WebSphere Application Server V5.1 为 Web 服务引入了许多性能方面的增强功能，因此迁移到最新版本可使性能提高两到四倍不等。它还为 Web 服务添加了一种名为 WebSphere 动态缓存服务的缓存功能。在适用的情况下，使用动态缓存的 Web 服务性能将大幅提升。

缓存机制需要一个唯一标识符来识别哪些服务请求可以由相同的响应提供服务。工具允许用户从 Web 服务特定组件中指定此标识符，包括：

- SOAP Action
- SOAP Envelope
- Servlet 路径（在 JSR 109 情况下，这指的是 port-component）
- SOAP 操作（需要解析 SOAP 消息）
- SOAP 操作参数（需要解析 SOAP 消息）

一个重要工具是随 WebSphere Application Server 一起提供的 Tivoli® 性能监视器。该工具从应用服务器检索性能数据并在运行时绘制性能图形（参见第 182 页的图 7-7）。

![](img/5b2c9dea5bc3d31d7583d88aca94b088_197_0.png)

图 7-7 Tivoli 性能监视器显示 Web 服务报告

您可以从已部署的 Web 服务中选择并筛选特定 Web 服务的性能数据。性能顾问是一种新的自动计算功能，可用于根据收集的数据提供一些调优建议。

## 缓存工作原理

使用动态缓存服务可能有点棘手。因此，本节描述了一些简单步骤，帮助您使用此功能。

第一步是为运行服务的应用服务器实例启用动态缓存服务。为此，在 WebSphere 管理控制台中，选择 Servers → Application Servers → server → Dynamic Cache Service（其中 server 是服务器实例的名称）。

Web 服务缓存与 servlet 缓存相关，因此您还需要按照以下步骤启用 servlet 缓存：

- 1. 打开 WebSphere 管理控制台。
- 2. 在控制台导航树中选择 Servers → Application Servers。
- 3. 选择部署 Web 服务的服务器。
- 4. 单击 Web Container。
- 5. 在 Configuration 选项卡中选择 Enable servlet caching。
- 6. 单击 Apply 或 OK。
- 7. 重新启动 WebSphere Application Server。

动态缓存服务在启动时解析 cachespec.xml 文件，并从每个 <cache-entry> 元素中提取一组配置参数。

您需要在部署 Web 服务的 Web 项目的 WEB-INF 目录中添加 cachefile.xml。如果使用 WebSphere Studio Application Developer（或集成版），将架构文件 cachespec.dtd 复制到 WEB-INF 目录非常有帮助，以便获得自动 XML 验证和内容辅助。您可以在 WebSphere 安装目录下的 properties 目录中找到该文件。

每次初始化新的 servlet 或其他可缓存对象时，缓存都会尝试匹配每个不同的 cache-entry 元素，以查找该对象的配置信息。不同的可缓存对象具有不同的 <class> 元素。您可以使用 <name> 元素定义缓存策略，以唯一标识要缓存的对象。

查看服务的 WSDL 可能很有用，以找到编译 cachespec.xml 文件所需的信息。对于 Web 服务，必须为 class 元素指定 webservice，为 name 元素指定 port。cache-id 部分收集唯一标识服务请求的信息。因此，具有相同 cache-id 的两个服务请求可以由相同的响应提供服务。

## 示例 7-1 我们概念验证中使用的 Cachefile.xml

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE cache SYSTEM "cachespec.dtd" >
<cache>
<cache-entry>
<class>webservice/class</class>
<name>services/StockAnalysisBPStockAnalysisHTTPServicePort</name>
<cache-id>
<component id="" type="serviceOperation">
<value>http://processes.itso.ibm.com/StockAnalysis:getAnalysis</value>
<required>true</required>
</component>
<component id="stockName" type="serviceOperationParameter" />
<timeout>60</timeout>
</cache-id>
</cache-entry>
</cache>
```

请求由操作名称和参数值唯一标识。cachespec.xml 文件允许您添加逻辑来使缓存失效。

提示：cachefile.xml 文件使用命名空间前缀引用操作名称。

## 7.5.2 安全

安全是一个具有挑战性的主题，因为需要考虑许多影响。本节讨论与我们的 EIS 集成和简单合作伙伴通信场景相关的安全方面。

与 Web 服务安全相关的大部分方面均在 Web 服务世界中的安全：拟议架构和路线图中定义，这是 IBM 和 Microsoft 联合发布的白皮书。您可以在以下网址找到此白皮书：

http://msdn.microsoft.com/library/default.asp?url=/library/en-us/dnwssecur/html/securitywhitepaper.asp

在我们的场景中，我们希望实现以下目标：

- 在内部公开 EIS 并避免未经授权的使用。
- 在两个知名且受信任的合作伙伴之间建立遵循传统协议的点对点私有通信。

### 安全要求

要向组织内部公开 EIS，我们需要以下服务功能，我们将其称为 *通信级别*：

- 识别：访问资源的各方能够向系统标识自身。
- 身份验证：验证访问各方身份的过程。
- 授权：经过身份验证的各方被允许执行的一组事务。
- 完整性：信息在传输过程中未被更改。
- 机密性：没有人能够读取传输过程中的信息。

合作伙伴通信可能更敏感，因此我们需要实现更深层次的安全性，我们将其称为 *绝对证明级别*：

- 审计：记录所有事务，以便事后分析问题。
- 不可否认性：双方均能向第三方提供法律证明，证明发送方确实发送了信息，且接收方收到了相同的信息。

### 安全解决方案

Web 服务可采用两种可能的解决方案来获得通信级别安全性：

- 安全传输层，如 HTTPS
- WS-Security，一项用于解决 Web 服务第一级安全性的标准规范，该规范于 2004 年 3 月最终定稿。

WS-Security 技术的一项有趣优势是能够在消息级别工作，提供更大的灵活性。尽管 WS-Security 本质上优于 HTTPS 解决方案，但该规范最近才最终定稿，使得难以找到成熟的实现。由于该技术仍然非常新，并且交互中的所有合作伙伴不一定都支持它，因此可能会影响互操作性（这是 Web 服务技术最重要的特性）。我们建议，目前最好使用 HTTPS。但是，您可能希望了解更多有关 WS-Security 的信息，因为它很快将成为广泛采用的标准。

已确定绝对证明级别，并且有一些克服标准将对其进行处理。目前，只能寻找自定义解决方案。

