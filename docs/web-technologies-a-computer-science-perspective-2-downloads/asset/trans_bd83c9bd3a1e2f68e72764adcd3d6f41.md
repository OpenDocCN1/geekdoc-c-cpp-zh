
在 WEB-INF/classes/myCurConClient 目录中，打开命令提示符，并在切换到 classes 目录后使用命令编译了文件

```
javac myCurConClient/CurConBean.java
```

图 9.14 显示了 JSP 文档 convert.jsp 的部分内容，该文档调用 CurConBean JavaBeans 类来执行货币转换并将结果显示在 HTML 表中。该文档识别两个查询字符串参数，cur 和 val。如果指定了这些参数，则分别用于为 currency 和 value bean 属性赋值。如果是这样，那么关于由 <client 变量引用的 JavaBeans 对象。然后，通过获取 client 的 exValues 属性的值来执行货币转换，得到的对象（回顾一下，是一个具有三个 bean 属性的 JavaBeans 实例）被存储在名为 exVals 的页面作用域 EL 变量中。然后，exVals 的三个 bean 属性的每个值在经过 JSTL formatNumber 操作（JSTL 国际化功能区域的一部分）适当格式化后，输出到 HTML 表的一个元素中。图中显示了输出欧元值的标记；另外两个值的标记类似。将 convert.jsp 放置在 ConverterClient 目录中并浏览到 http://localhost:8080/ConverterClient/convert.jsp?val=59034.34 后，生成了图 9.15 所示的表格。

```
<html> ...
...
<jsp:useBean id="client" class="myCurConClient.CurConBean" />
...
<c:if test="${!empty param.cur}">
<c:set target="${client}" property="currency" value="${param.cur}" />
</c:if>
<c:if test="${!empty param.val}">
<c:set target="${client}" property="value" value="${param.val}" />
</c:if>
<c:set var="exvals" value="${client.exValues}" />
...
<tr>
<td>Euros</td>
<td style="text-align:right">
<fmt:formatNumber type="currency" currencySymbol="&#8364;">
${exvals.euros}
</fmt:formatNumber>
</td>
</tr>
...
</html>
```

图 9.14 通过 CurConBean JavaBeans 类访问货币转换器 Web 服务的 JSP 文档 convert.jsp 的部分内容。

![](img/c6d57da9075e1512a2e36abf96b9b0f2_518_0.png)

图 9.15 通过访问 convert.jspx 生成的表格。

最后说明一点，假设你要编写一个基于文本的 Java 应用程序来执行 `CurConBean` 类，那么在编译应用程序之前，需要将若干个 Java 存档（JAR）文件添加到 Java 类路径中（使用 JSP 生成的 servlet 会自动将这些文件添加到类路径）。这些 JAR 文件作为 JWSDP 1.3 的一部分包含在内，位于 JWSDP 安装目录的各个子目录中。你可以从 JWSDP 安装目录中位于 `jaxrp/samples/HelloWorld/build.properties` 的 XML 文档确定这些 JAR 文件的位置。更好的是，如果你熟悉 Apache 基金会的 Ant 构建工具（其细节超出了我们的讨论范围），那么与 `build.properties` 位于同一目录中的 `build.xml` 文件提供了一个 Apache Ant 构建文档示例，可用于在编译 Web 服务客户端应用程序之前自动将 JWSDP JAR 文件添加到类路径中。

如你现在所见，可以编写 Web 服务客户端和服务器，而完全不需要处理 SOAP。事实上，我们也不需要查看 WSDL 文档，除非在编写客户端时需要了解 Web 服务的名称。但是，出于多种原因，了解使 Web 服务成为可能的底层技术仍然是有益的：你可能需要在没有 `wscompile` 等高级工具的环境中进行开发；即使有高级工具可用，你有时也可能需要调整其底层输出以实现特定结果；并且了解底层技术可以帮助你更好地理解如何有效地使用高级工具。此外，XML Schema 用于各种应用，而不仅仅是支持 Web 服务。因此，我们将在接下来的几个部分中介绍支持 Web 服务的底层技术。

## 9.4 描述 Web 服务：WSDL

虽然我在本章中频繁使用了“Web 服务”这一术语，但尚未尝试对其进行正式定义。现在让我们来定义：_Web 服务_ 是一种使用 HTTP 接受和返回 SOAP 文档的服务器应用程序，文档的内容由使用嵌入式 XML Schema 标记来定义数据类型的 WSDL 文档指定。因此，虽然我们可能无需深入了解 WSDL 词汇就能开发 Web 服务客户端和服务，但要了解 Web 服务的实现细节，有必要对 WSDL 有一定的了解。

在撰写本文时，WSDL 1.1 版是事实上的 WSDL 标准，尽管从技术上讲，它根本不是标准，而只是一份 W3C 注释（为讨论目的而发布但未获 W3C 认可的技术报告）。在撰写本文时，W3C 建议（2.0 版）正在开发中，但由于尚未广泛支持，我将在此介绍 WSDL 1.1 版。我还将重点介绍 wscompile 生成的 WSDL 文档所使用的 WSDL 词汇的特性，并忽略一些其他特性。有关完整详情，请参阅 WSDL 1.1 技术报告 [W3C-WSDL-1.1]。

我们在图 9.3 中已经见过 WSDL 文档的部分内容。现在我们将详细查看示例货币转换器 Web 服务的 WSDL（如果按照第 9.2 节概述的步骤构建货币转换器 Web 服务，则可在文件 webapps/CurrencyConverter/WEB-INF/HistoricCurrencyConverter.wsdl 中找到）。图 9.16 显示了该文档的开始标记，包括所有命名空间声明。默认命名空间是 WSDL 1.1 词汇本身的命名空间，http://schemas.xmlsoap.org/wsdl/。在 WSDL 元素中定义的任何名称（例如在 operation 元素中定义的操作名称）都被假定属于 targetNamespace 属性值指定的命名空间。你可能会注意到，图 9.16 中为此属性指定的 URI 是我们在 config.xml 文件中提供给 wscompile 以生成此 WSDL 文档的命名空间名称之一。还要注意，命名空间前缀 tns（在此上下文中代表“目标命名空间”）与相同的命名空间 URI 相关联。我们将稍后讨论带有前缀 ns2 的命名空间。最后，前缀 xsd 和 soap 分别与 XML Schema 命名空间和用于处理 SOAP 的 WSDL 命名空间相关联。

从技术上讲，definitions 内容中的所有元素都是可选的。但是，大多数 WSDL 文档将包含一个 types 元素，后面跟着以下每个元素至少一个，这些元素必须按此顺序出现，并且每个都可以重复任意次：message、portType、binding 和 service。我们将按示例货币转换器 WSDL 文档中出现的顺序依次讨论这些元素。

types 元素定义了稍后在 WSDL 文档中可用作输入参数类型或返回值类型的数据类型。我们示例 WSDL 文档的 types 元素如图 9.17 所示。types 的内容通常是 XML Schema

```
<?xml version="1.0" encoding="UTF-8"?>
<definitions name="HistoricCurrencyConverter"
targetNamespace="http://tempuri.org/wsdl"
xmlns:tns="http://tempuri.org/wsdl"
xmlns="http://schemas.xmlsoap.org/wsdl/"
xmlns:ns2="http://tempuri.org/types"
xmlns:xs="http://www.w3.org/2001/XMLSchema"
xmlns:soap="http://schemas.xmlsoap.org/wsdl/soap/">
```

图 9.16 wscompile 为货币转换器 Web 服务生成的 WSDL 文档的前几行。

```
<types>
<schema
	targetNamespace="http://tempuri.org/types"
	xmlns:tns="http://tempuri.org/types"
	xmlns:soap11-enc="http://schemas.xmlsoap.org/soap/encoding/"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns:wsdl="http://schemas.xmlsoap.org/wsdl/"
	xmlns="http://www.w3.org/2001/XMLSchema">

<complexType name="ExchangeValues">
	<sequence>
		<element name="dollars" type="double"/>
		<element name="euros" type="double"/>
		<element name="yen" type="double"/>
	</sequence>
</complexType>

</schema>
</types>
```

**图 9.17** wscompile 为货币转换器 Web 服务生成的 WSDL 文档的第二组行。

标记，我们的示例也不例外。因此，我将把对 WSDL 文档这一部分大部分内容的讨论推迟到下一节。现在，我只想告诉你，文档的这一部分在名为 http://tempuri.org/types 的命名空间中定义了符号 ExchangeValues，该命名空间在图 9.16 中与命名空间前缀 ns2 相关联（也是我们在 config.xml 中提供的命名空间名称之一）。因此，文档中后来对 ns2:ExchangeValues 的引用是对这里定义的符号的引用。

接下来我们来看 message 元素（图 9.18）。虽然从每个 message 元素本身并不明显，但一般来说，在编写 WSDL 文档时，每个 message 旨在为操作定义输入参数列表，或定义操作返回值的数据类型。在本示例中，正如名称所暗示的，第一个 message 旨在表示 fromDollars 操作的输入参数，第二个表示该操作的返回值，第三个表示 fromEuros 的输入参数，依此类推。本示例还说明了一种常见的约定，即为每个操作定义一对单独的 message，即使某些 message 元素除了名称外是相同的（请注意，在本示例中，除了名称外，所有输入参数列表 message 都是相同的，所有输出值 message 也是相同的）。遵循此约定可确保对某个操作的参数列表或返回值的后续更改不会无意中影响其他操作。

在定义参数列表的输入 message 中，每个参数都会有一个 part 元素。该元素将一个名称（用于 SOAP 目的）和一个数据类型与每个参数相关联。同样，在用于输出的 message 中通常有一个 part 元素；该 part 将名称和数据类型与 message 表示的输出值相关联。如你所见，名称在不同 message 之间不需要唯一。但是，名称在 message 内部必须唯一。例如，如果有两个 part
