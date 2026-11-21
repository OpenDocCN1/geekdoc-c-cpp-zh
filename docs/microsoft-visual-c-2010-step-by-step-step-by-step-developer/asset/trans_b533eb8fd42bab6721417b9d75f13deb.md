

```
<endpoint address="http://localhost:4500/ProductInformationService/Service.svc"
binding="wsHttpBinding" bindingConfiguration="WsHttpBinding_IProductInformation"
contract="ProductInformationService.IProductInformation"
name="WsHttpBinding_IProductInformation">
<identity>
<usePrincipalName value="YourComputer\\YourName" />
</identity>
</endpoint>
</client>
```

- 15. 在闭合 `</client>` 标记后，添加此处以粗体显示的 `<behaviors>` 部分：

```
<client>
...
</client>
<behaviors>
<endpointBehaviors>
<behavior name="WebBehavior">
<webHttp />
</behavior>
</endpointBehaviors>
</behaviors>
</client>
```

此代码定义了客户端终结点引用的 WebBehavior 行为。它指定客户端应使用 REST Web 服务所期望的 webHttp 行为连接到 Web 服务。

- 16. 在“调试”菜单上，单击“启动但不调试”。

- 17. 当“产品详细信息”窗体出现时，在“产品 ID”文本框中键入 10；在“数量”文本框中键入 5；然后单击“计算成本”。应显示总成本（155 货币单位）。这验证 SOAP Web 服务仍在正常工作。

- 18. 单击“获取产品”。Ikura 的详细信息应显示在窗体上的标签中，如下图所示：

![](img/d9ef2aad03011fc9c19e1bfdac39751d_744_0.png)

- 19. 尝试其他产品 ID。请注意，如果指定不存在的产品 ID，Web 服务将返回“错误请求”异常。

- 20. 完成后关闭“产品详细信息”窗体。

在本章中，你了解了如何使用 Visual Studio 构建两种不同风格的 Web 服务：SOAP 和 REST。你还了解了如何构建可使用这些不同风格 Web 服务的客户端应用程序。

你现在已完成本书中的所有练习。希望你已精通 C# 语言，并了解如何使用 Visual Studio 2010 构建专业应用程序。然而，这并非故事的结束。你已跨过第一道门槛，但最优秀的 C# 程序员通过持续的经验来学习，而你只有通过构建 C# 应用程序才能获得这种经验。在此过程中，你将发现使用 C# 语言的新方法，以及 Visual Studio 2010 中许多本书未曾介绍的功能。另外，请记住 C# 是一门不断发展的语言。早在 2001 年，当我们编写本书第一版时，C# 引入了构建使用 .NET Framework 1.0 的应用程序所需的语法和语义。2003 年，Visual Studio 和 .NET Framework 1.1 添加了一些增强功能，随后在 2005 年，C# 2.0 问世，支持泛型和 .NET Framework 2.0。C# 3.0 添加了许多功能，例如匿名类型、lambda 表达式，最重要的是 LINQ。而现在，C# 4.0 通过支持命名参数、可选参数、协变和逆变接口以及与动态语言的集成，进一步扩展了该语言。下一版 C# 将带来什么？拭目以待！

## 第 29 章 快速参考

| 要执行的操作 | 操作方法 |
| :--- | :--- |
| 创建 SOAP Web 服务 | 使用 WCF 服务模板。通过创建带有 `ServiceContract` 特性的接口来定义服务协议，该协议指定 Web 服务公开的 Web 方法。为每个方法添加 `OperationContract` 特性。创建实现此接口的类。配置服务以使用 `wsHttpBinding` 绑定。 |
| 创建 REST Web 服务 | 使用 WCF 服务模板。通过创建带有 `ServiceContract` 特性的接口来定义服务协议，该协议指定 Web 服务公开的 Web 方法。为每个方法添加 `OperationContract` 特性和 `WebGet` 特性（后者指定调用方法的 URI 模板）。创建实现此接口的类。配置服务以使用 `webHttpBinding`，并为服务终结点指定 `webHttp` 行为。 |
| 显示 SOAP Web 服务的说明 | 在“解决方案资源管理器”中右键单击 .svc 文件，然后单击“在浏览器中查看”。Internet Explorer 将运行，转到 Web 服务 URL，并显示描述如何创建可访问 Web 服务的客户端应用程序的页面。单击 WSDL 链接以显示 Web 服务的 WSDL 说明。 |
| 将复杂数据作为 Web 方法参数和返回值传递 | 定义一个用于保存数据的类，并为其添加 DataContract 特性。确保每个数据项可作为公共字段访问，或通过提供 get 和 set 访问器的公共属性访问。确保该类具有默认构造函数（可能为空）。 |
| 在客户端应用程序中为 SOAP Web 服务创建代理类 | 在“项目”菜单上，单击“添加服务引用”。在对话框顶部的“地址”文本框中键入 Web 服务的 URL，然后单击“转到”。指定代理类的命名空间，然后单击“确定”。 |
| 在客户端应用程序中为 REST Web 服务创建代理类 | 创建继承自 ClientBase 泛型类的类，并将定义服务协议的接口指定为类型参数。实现此接口，并使用从 ClientBase 类继承的 Channel 属性向 Web 服务发送请求。 |
| 调用 Web 方法 | 创建代理类的实例。使用代理类调用 Web 方法。 |

## 附录 与动态语言互操作

完成本章后，你将能够：

- - 说明动态语言运行库的用途。
- - 使用 dynamic 关键字引用由动态语言实现的对象，并在这些对象上调用方法。

使用托管语言编写的代码之间的互操作性，自 Microsoft .NET Framework 诞生以来一直是其关键特性。其理念是，你可以使用所选语言构建组件，将其编译为程序集，从应用程序引用该程序集，然后从应用程序中的代码访问该组件。你的应用程序可能使用与组件不同的语言构建，但这并不重要。每种托管语言（Visual C#、Visual Basic、Visual C++、Visual F# 等等）的编译器都会将使用这些语言编写的代码转换为另一种称为 MSIL（即 Microsoft 中间语言）的语言。运行应用程序时，.NET Framework 运行时将 MSIL 代码转换为机器指令并运行它们。结果是，.NET Framework 实际上并不知道，甚至也不关心你最初使用了什么语言。如果你真的愿意，可以使用 MSIL 而非 C# 编写应用程序，但这实在太可惜了！

然而，并非所有现代计算机语言都是编译型的。目前使用的解释型脚本语言数量众多。在 Microsoft 领域之外出现的两个最常见示例是 Ruby 和 Python。在早期版本的 .NET Framework 中，将使用此类语言编写的代码纳入托管应用程序从来都不是一件简单的事，结果往往是难以理解和维护的应用程序。.NET Framework 4.0 通过动态语言运行库解决了此问题，而动态语言运行库正是本简短附录的主题。

> **注意** 本附录假设你熟悉 Ruby 或 Python 之一。它不试图教你这些语言。此外，本附录不包含任何练习。如果你想运行本章中显示的代码，必须从 CodePlex 网站 http://www.codeplex.com 下载并安装 IronRuby 或 IronPython 的最新版本。IronPython 和 IronRuby 是 Python 和 Ruby 语言的完整实现，包含使其能够实例化在 .NET Framework 中定义的对象的扩展。它们与这些语言的最新开源版本完全兼容，你可以使用它们不做任何更改地运行现有的 Python 和 Ruby 脚本。

