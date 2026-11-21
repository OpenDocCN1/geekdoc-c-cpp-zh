

Jetty的方方面面。例如，假设我们想要将Jetty监听HTTP请求的端口从8080（默认值）更改为8180。那么我们需要按照如下方式更改Jetty的通道连接器设置：

```
Download jetty/jetty-config/src/main/resources/etc/jetty.xml

<Call name="addConnector">
  <New class="org.mortbay.jetty.nio.SelectChannelConnector">
    <Set name="host"><SystemProperty name="jetty.host" /></Set>
    <Set name="port"><SystemProperty name="jetty.port" default="8180"/></Set>
    <Set name="maxIdleTime">30000</Set>
    <Set name="Acceptors">2</Set>
    <Set name="statsOn">false</Set>
    <Set name="confidentialPort">8143</Set>
    <Set name="lowResourcesConnections">5000</Set>
    <Set name="lowResourcesMaxIdleTime">5000</Set>
  </New>
</Call>
```

或者，假设我们想要调整Jetty的线程池设置。在这种情况下，我们将调整jetty.xml的以下部分：

```
Download jetty/jetty-config/src/main/resources/etc/jetty.xml

<Set name="ThreadPool">
  <!-- Default bounded blocking threadpool
  -->
  <New class="org.mortbay.thread.BoundedThreadPool">
    <Set name="minThreads">10</Set>
    <Set name="maxThreads">250</Set>
    <Set name="lowThreads">25</Set>
  </New>
</Set>
```

HTTP端口和线程池只是配置Jetty的两个示例，这些示例只是较大jetty.xml配置中的摘录。有关可以放入jetty.xml的内容的更多信息，请参阅Jetty的文档3。

3. http://docs.codehaus.org/display/JETTY/Jetty+Documentation

Jetty配置片段即将完成。剩下要做的唯一事情就是构建它。

```
jetty-config% mvn clean install
[INFO] Scanning for projects...
[INFO] ------------------------------------------------------------------------
[INFO] Building jetty-config [jetty]
[INFO]    task-segment: [clean, install]
[INFO] ------------------------------------------------------------------------
...
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 9 seconds
[INFO] Finished at: Tue Jan 06 13:21:59 CST 2009
[INFO] Final Memory: 15M/27M
[INFO] ------------------------------------------------------------------------
jetty-config%
```

片段（以及我们在jetty.xml中的设置）就位后，下次启动应用程序时（无论是使用pax-provision还是运行发行版中的start-Dude.sh脚本），Jetty将在端口8180上为其提供服务，并应用我们可能做的任何其他调整。

在本章中，我们利用OSGi配置管理服务来配置应用程序的各个方面。这包括使用Spring-DM的配置支持，用配置管理服务中的配置详细信息替换Spring应用程序上下文中的值。

现在我们的应用程序已完成。此外，它由多个模块组成，每个模块都有内聚的目的，并与其他模块松散耦合。回顾模块化的优点，我们现在可以独立地开发和测试应用程序的每个模块。我们甚至可以用新版本或不同的实现替换任何模块，而不会对应用程序的其余部分产生影响。

我们的应用程序不仅已完成，我们使用OSGi和Spring创建模块化应用程序的冒险也已结束。这过程非常有趣，我想我们一路学到了一些东西。随着模块化在Java平台上越来越受到重视，您将准备好开发下一代利用OSGi的Web应用程序。

## Tomcat怎么样？

如果您选择Tomcat作为Web服务器而不是Jetty，则配置方式大致相同。您仍然需要创建一个片段。但是，Tomcat配置片段不应由名为org.springframework.osgi.jetty.start.osgi的bundle托管，而应由符号名为org.springframework.osgi.catalina.start.osgi的bundle托管。并且，Tomcat的配置不应在etc/jetty.xml中，而应在片段内的conf/server.xml中。conf/server.xml文件应是一个标准的Tomcat配置文件。

## 清单头

### A.1 OSGi R4头

- **Bundle-激活策略**
  指定框架在bundle启动后应如何激活它。

- **Bundle-激活器**
  标识用于启动和停止bundle的类的完全限定名。

- **Bundle-类别**
  类别名称的逗号分隔列表。

- **Bundle-类路径**
  包含在bundle中的一个或多个路径规范（JAR文件或目录）的逗号分隔列表。默认值为"."，表示bundle JAR文件的根目录。

- **Bundle-联系地址**
  提供bundle供应商的联系地址。

- **Bundle-版权**
  详细说明bundle的版权规范。

- **Bundle-描述**
  提供bundle的简要描述。

- **Bundle-文档URL**
  指定指向bundle文档的URL。

- **Bundle-本地化**
  标识bundle中可以找到本地化文件的位置。默认值为OSGI-INF/l10n/bundle。

- **Bundle-清单版本**
  声明此bundle遵循的OSGi规范版本。值为1（默认值）表示OSGi R3，而2表示OSGi R4。

- **Bundle-名称**
  为bundle定义简短、人类可读的名称。

- **Bundle-本机代码**
  指定包含在bundle中的本机代码库。

- **Bundle-必需执行环境**
  标识必须可用的一个或多个执行环境。

- **Bundle-符号名称**
  bundle的唯一、不可本地化的名称。按惯例，名称应基于反向域名。

- **Bundle-更新位置**
  指定可以从此处找到此bundle更新的URL。

- **Bundle-供应商**
  标识bundle的供应商。

- **Bundle-版本**
  指定bundle的版本。

- **动态导入-包**
  需要时动态导入的包的逗号分隔列表。

- **导出-包**
  指定由bundle导出的一个或多个包。

- **片段-主机**
  用于标识将作为bundle片段主机的bundle（通过其符号名称）。

- **导入-包**
  指定bundle用于导入的一个或多个包。

- **要求-包**
  指定此bundle所需的bundle。除非所需的bundle可用，否则无法解析此bundle。

## Spring-DM配置

Spring动态模块（Spring-DM）在消除发布和消费OSGi服务的麻烦方面效果显著，等等。它通过提供一些配置命名空间来实现大部分魔力，这些命名空间允许以声明方式将Spring bean发布为OSGi服务，并将消费的服务注入到Spring bean的属性中。

本附录列出了Spring-DM（截至1.2版）提供的配置命名空间。

### B.1 Spring-DM核心配置元素

Spring-DM的核心命名空间提供了一些用于在Spring中发布和消费OSGi服务的元素。要使用Spring-DM命名空间，请按如下方式将其包含在根元素中：

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:beans="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.springframework.org/schema/osgi http://www.springframework.org/schema/osgi/spring-osgi.xsd
    http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-2.5.xsd">
...
</beans>
```

在这种情况下，它使用osgi前缀。或者，如果给定Spring上下文定义文件中的所有（或大部分）配置都是面向OSGi的，则应考虑将Spring-DM命名空间设为默认命名空间。这样，您就不需要为任何元素添加前缀，除非那些不属于Spring-DM命名空间的元素。

