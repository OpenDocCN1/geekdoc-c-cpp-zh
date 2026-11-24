

其中包含的单个数据成员。与大多数编程关键字一样，适用于WCF合约的关键字最好在实际代码的上下文中理解（参见清单10.1）。

## 清单10.1：标记了WCF特性的接口

```
[ServiceContract]
public interface IProvider
{
    [OperationContract]
    string[] GetAllProviderCodes();

    [OperationContract]
    string GetProviderName(string strProviderCode);

    [OperationContract]
    Rate GetProviderRate(string strProviderCode, DateTime dtwhen);
}
```

清单10.1显示了本章后面将出现的WCF服务示例中提取的代码。在示例中，IProvider接口已使用适当的服务合约特性进行装饰，以便标记的方法可供客户端使用。WCF服务是围绕服务合约的概念来定义的，这些概念描述了服务合约的基本语法，而不包含特定实现。如示例所示，接口使用ServiceContract特性进行标记。在这样的接口中，方法使用OperationContract特性进行标记——并且至少有一个方法必须如此标记。这种选择加入的方法意味着你可以隐藏在接口中定义但决定在特定WCF服务中不公开的方法。

数据合约的定义方式与服务合约的定义方式类似，如清单10.2所示。DataContract特性标识包含一个或多个数据元素的类（或结构）。与服务合约一样，数据合约也采用选择加入的方法，因为没有DataMember特性的数据元素将从线路格式中排除。另一方面，具有该特性的数据元素在结构实例作为输入参数或返回值包含时将被包含。

## 清单10.2：标记了WCF特性的数据结构

```
[DataContract]
public class Rate
{
    [DataMember] public Single BaseRate;
    [DataMember] public Int32 OveruseThreshold;
    [DataMember] public Single OveruseRate;
}
```

描述WCF服务的服务合约和数据合约非常简单。服务合约涉及定义一个接口；即包含服务要提供的特定方法的接口。然后必须编写代码来实现接口定义，使各种合约所做的承诺具有实质内容。

创建WCF服务的内容不仅限于定义合约。在总结你需要了解的关于.NET Compact Framework中WCF支持的一些限制后，我们将回到该主题。如我们之前所述，.NET Compact Framework中WCF支持的主要限制之一是你无法实现WCF服务。换句话说，此客户端平台仅支持类似客户端的操作。你必须在桌面和服务器系统上部署WCF服务，并从Windows Mobile设备调用这些服务。让我们来看看其他一些限制的详细信息。

## 10.1.2 .NET Compact Framework中的WCF

如我们在本书其他地方所述，Microsoft在Windows Mobile（和Windows Embedded CE）方面的战略优势之一，在于如何在移动和嵌入式平台的上下文中利用桌面技术。鉴于系统资源的限制，移动和嵌入式系统通常提供桌面中所包含内容的子集。WCF也是如此。

在资源受限的环境中，一个通用规则是：如果有两种或多种方法来做某事，则除一种外全部消除。在.NET Compact Framework中WCF支持的情况下，这种“除一种外全部消除”的规则可以在现有的预定义系统绑定集合中看到。虽然完整的.NET Framework支持十几种，但.NET Compact Framework仅支持一种：basicHttpBinding。

对WCF服务的调用直接映射到常规方法调用的方式：调用是同步的，参数传入，返回值传出。.NET Framework中的WCF对这种基本调用/返回模型进行了增强，包括支持异步调用和单向调用。但是.NET Compact Framework不支持这两种增强调用模式中的任何一种。

最后，.NET Compact Framework不支持故障合约。故障合约使异常处理能够通过WCF线路从服务传递到客户端。这意味着可能拥有Windows Mobile客户端的WCF服务不能允许未处理的异常。

至此，我们对WCF基本概念的简要介绍就结束了。带着这些概念，我们现在将注意力转向为Windows Mobile应用程序添加WCF支持。在接下来的章节中，我们将展示实现WCF服务的步骤，以及从在Windows Mobile设备上运行的.NET Compact Framework程序访问此类服务的步骤。

## 10.2 创建WCF服务

大多数WCF代码可能会部署在客户端/服务器拓扑中，尽管WCF本身并不妨碍其他拓扑，包括令牌传递环、对等或N层。等式的服务器端称为WCF服务。与服务器端软件常见的情况一样，服务器组件的启动必须在客户端启动之前按时间顺序发生；一旦启动，服务器就会等待客户端连接。

.NET Compact Framework不支持创建WCF服务。缺失的元素之一是ServiceHost类，它使进程能够托管WCF服务。出于这个原因，我们使用.NET Framework 3.5构建WCF服务。构建后，我们的WCF服务可以在Microsoft Windows的桌面（或服务器）版本上运行。任何适合托管Windows Mobile开发系统的计算机也适合托管WCF服务。

## 10.2.1 生成代码

在Visual Studio 2008中，只需单击几下鼠标即可创建WCF服务。该服务同时具有服务合约和数据合约。生成的代码提供了一个简单直接的示例，帮助你学习如何定义自己的WCF合约。要在Visual Studio 2008中创建WCF服务，请执行以下步骤。

- 1. 调用新建项目向导 (文件 | 新建 | 项目)。
- 2. 在“项目类型”窗口中，展开你喜欢的语言（例如 C#），然后单击 WCF。
- 3. 在“已安装的模板”窗口中，选择 WCF 服务库。
- 4. 为库提供名称，然后单击 OK。

此示例提供了服务合约和数据合约的易于理解的示例。自动生成的WCF服务库包含两个C#源文件，文件名根据你提供的库名称命名（<ProjectName>1.cs 和 <ProjectName>1.cs）。还会生成一个应用程序配置文件 (App.config)，以便现场IT人员进行服务配置。

构建服务时，你会创建一个动态链接库 (DLL)。如你可能所知，Windows DLL无法独立运行。相反，DLL必须加载到由可执行程序文件创建的进程中。Visual Studio提供了这样的可执行程序，使你能够加载和测试新创建的WCF服务：WCF 服务主机实用程序 wcfSvcHost.exe。该程序可以加载和测试任何WCF服务 DLL，因为服务库具有内置机制来枚举服务详细信息。创建并生成WCF服务库后，在Visual Studio中通过选择“调试 | 不启动调试”菜单命令运行WCF服务主机程序。

WCF 服务主机实用程序会调用一个配套帮助程序：WCF 测试客户端程序 (wcfTestClient.exe)。此测试客户端的好处是，你不必编写任何自己的客户端代码。只要公开了元数据交换 (MEX) 终结点，此实用程序就可以查询服务合约和数据合约，并为测试新服务提供一个平台。图 10.1 显示了WCF 测试客户端调用我们的WCF服务示例。

WCF 服务主机程序是一个非常有用的实用程序。它让你无需创建自定义客户端即可测试新服务，从而解决了客户端/服务器技术的一个标准问题。当某个东西出问题，而你试图弄清楚问题是在客户端、服务器还是两者之间时，这类问题尤其令人恼火。你可能会浪费大量时间寻找此类错误，这些错误在你打开灯时似乎会消失。WCF 服务主机提供了一个稳定且可用的客户端，以便WCF服务开发人员在处理客户端代码之前先让服务正常运行。

WCF 服务主机在WCF服务开发的早期阶段尤其有用。在设置基本服务配置时，很容易创建无效且无法加载的配置。我们建议你计划使用此工具来验证对接口和服务配置的每一次更改。主要问题是，很少有配置

