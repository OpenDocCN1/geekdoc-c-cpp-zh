

```java
public class JCACICSBean implements javax.ejb.SessionBean {
...
...
...

public Object process(Object request, String featureClassName) throws EISIntegrationException
{
Object response = null;
Connection connection = null;
Interaction interaction = null;

try {
ConnectionFactory factory =
ServiceLocator.getInstance().getConnectionFactory("java:comp/env/eis/Cics");

// create instance of feature class
EISCICSFeatureI feature =
(EISCICSFeatureI) Class.forName(featureClassName).newInstance();

// set the request domain - generic data object to feature
feature.setRequest(request);

// get request- and response byte buffers for back-end transaction
Record requestRecord = (Record) feature.createEISRequestRecord();
Record responseRecord = (Record) feature.createEISResponseRecord();

// get connection to CTG server
connection = factory.getConnection();
interaction = connection.createInteraction();

// execute CICS transaction
interaction.execute(feature.getInteractionSpec(), requestRecord, responseRecord);

// map CICS byte[] response to response data object
response = feature.handleEISResponseRecord(responseRecord);

} catch (ServiceLocatorException e) {
throw new EISIntegrationException(e.toString(),
ITSUtils.getStackTraceFromException(e));

} catch (ResourceException e) {
throw new EISIntegrationException(e.toString(),
ITSUtils.getStackTraceFromException(e));
}
} catch (Exception e) {
   throw new EISIntegrationException(e.toString(),
   ITSUtils.getStackTraceFromException(e));
} finally {
   if (interaction != null) {
      try {
         interaction.close();
      } catch (Exception e) {
      }
      interaction = null;
   }
   if (connection != null) {
      try {
         connection.close();
      } catch (Exception e) {
      }
      connection = null;
   }
}
return response;
}
```

## EIS feature classes

参见第 40 页“EIS 集成功能类”以获取关于功能类功能和目的的详细描述。功能类必须创建后端事务请求对象。这可以是字节缓冲区或对数据库的 SQL 调用等。

功能类使用请求数据对象来创建后端事务请求。此数据对象可以是域对象，也可以是通用数据对象。（有关域对象和通用数据对象的讨论，请参见第 28 页“域对象”。）使用处理后的请求对象，功能类可以创建后端事务请求。

EIS 集成组件将后端事务的响应传递给功能类。功能类必须创建返回给调用业务流程的响应数据对象。后端事务响应是一个字节缓冲区，必须由功能类解析以创建返回给调用业务流程的响应对象。

> 提示：使用 WebSphere Studio Application Developer Integration Edition 工具从 C 结构体或副本本中创建格式 Bean 和格式处理程序。然后，您的功能类可以使用这些辅助类为后端事务请求创建字节缓冲区，并将后端事务响应中的字节缓冲区解析为 Bean。

- **J2C 连接器**
- EIS 集成组件使用它来连接到后端系统，例如 CICS / COBOL 或 IMS。有关 J2C 和 CICS / IMS 连接器的详细信息，请参阅 IBM Redbook《Patterns: Self-Service Application Solutions Using WebSphere for z/OS V5, SG24-7092》或《WebSphere for z/OS V5 Connectivity Handbook, SG24-7064》。

- **JDBC 数据源**
- 此 EIS 集成组件使用 javax.sql.DataSource 进行到数据库的连接池。java.sql.Connection 用于到数据库的连接。

- JDBC 集成组件通过将 java.sql.Connection 对象传递给功能类，将处理委托给功能类。使用 java.sql.Connection 对象，功能可以使用 java.sql.Statement、java.sql.PreparedStatement 和 java.sql.CallableStatement（用于存储过程）对象与数据库集成以执行 SQL 事务。

## Behavioral view

图 2-11 说明了逻辑架构的行为视图。

![](img/5b2c9dea5bc3d31d7583d88aca94b088_69_0.png)

图 2-11 EIS 集成逻辑架构行为视图

图 2-11 说明了带有其主要活动的逻辑 EIS 系统流程。实际的 EIS 系统流程将有更多活动。以下各节将讨论 EIS 系统流程的一些主要活动。

## Configuration

配置活动（或活动）必须使用提供的业务流程上下文（上下文名称、上下文 ID 等）来获取 EIS 组件的输入参数值，并确定 EIS 组件是相对于 EIS 系统流程是本地还是远程。

第 55 页的示例 2-5 是示例 EIS 系统流程配置。此示例显示了您可以为业务流程定义的一些元素和属性。有关后端系统集成架构上下文中的版本控制讨论，请参见第 23 页“版本控制”。

## Example 2-5 Sample EIS system process configuration

```
<eis-integration>
<context businessprocess="StockTrading/debit-account">
<eis Location="local">
<integration style="JCA-IMS"
feature="com.itso.trader.feature.ims.DebitAccount"/>
</eis>
</context>
<context>
<context businessprocess="StockTrading/reserve-stock">
<eis Location="remote">
<integration style="JCA-CICS"
feature="com.itso.trader.feature.cics.ReserveStock"/>
<proxy class-name="com.itso.trader.RemoteEISProxy" method="process"/>
</eis>
</context>
<context businessprocess="account-enquiry">
<eis location="local">
<integration style="JCA-CICS"
version="1"
feature="com.itso.trader.feature.cics.BuyStock"/>
<integration style="JCA-CICS"
version="2"
feature="com.itso.trader.feature.cics.version2.BuyStock"/>
</eis>
</context>
<context>
<context businessprocess="RecordAudit">
<eis location="local">
<integration style="JDBC"
version="1"
feature="com.itso.trader.feature.jdbc.AuditEntry"/>
<integration style="JCA-IMS"
version="2"
feature="com.itso.trader.feature.ims.AuditEntry"/>
</eis>
</context>
</eis-integration>
```

## Mapping

EIS 系统流程必须将其流程变量映射到 EIS 组件变量。EIS 系统流程必须将请求映射到 EIS 组件，并将来自 EIS 组件的响应映射到其自身的流程变量。它必须映射：

- EIS 组件请求的请求域对象或通用数据对象

EIS 功能使用请求对象来创建 EIS 请求字节缓冲区或 JDBC SQL 语句。

- 配置值

EIS 组件使用配置值来处理后端系统集成。有关 EIS 组件的讨论，请参见第 49 页“EIS 组件”。

- EIS 响应数据对象映射到其流程变量

## Invoke EIS component

调用本地或远程 EIS 组件，使用本地 EIS 组件合作伙伴链接或远程 EIS 组件代理。有关本地与远程 EIS 组件的讨论，请参见第 39 页的表 2-9。

## Exception handler

EIS 系统流程必须处理任何系统或应用程序类型错误。必须处理的可能系统和应用程序错误包括：

- EIS 系统流程异常
  - 系统流程中的错误
  - 可能在 Java 代码片段中导致 NullPointerException 的开发人员错误
  - 映射请求或响应
- 配置活动错误
  - 错误或无效的业务流程上下文值
  - 无配置源
  - 配置源上的解析错误
- EIS 组件错误
  - 任何本地组件异常
  - 任何远程组件异常，包括系统错误或 J2C 连接器错误
- 一般 / 捕获所有

图 2-12 显示了带有其关系的 EIS 组件的详细视图。

![](img/5b2c9dea5bc3d31d7583d88aca94b088_72_0.png)

图 2-12 EIS 组件模型

## EIS component adapter(s)

第 54 页的图 2-11 指示，调用远程活动通过适配器调用远程 EIS 组件。使用 JMS 适配器公开您的远程 EIS 组件可让您在系统中断的情况下也能确保消息传递。有关在 EIS 集成架构中使用 JMS 和面向消息中间件 (MOM) 的详细讨论，请参见第 121 页的第 6 章“使用 Java Message Service 进行 EIS 集成”。

使用 JMS 时，您可能需要考虑的另一个好处是，您可以控制向远程 EIS 组件发送和接收响应之间的超时值。当您从 JMS 响应队列接收数据时，可以指定超时。在与远程或外部 EIS 集成且网络中存在潜在延迟时，您可能需要考虑这一点。考虑到您的用例上下文以及与业务的 SLA，在 EIS 组件前使用 JMS 适配器可让您探索 EIS 集成解决方案的架构、设计甚至不同模式。

