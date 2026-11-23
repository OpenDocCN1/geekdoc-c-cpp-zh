

```
C> NETCFScUtil.exe http://10.0.0.10:8731/SmartMeter/Usage
```

如果收到错误消息，请检查地址是否正确。还要确保服务正在运行（在 WCF 服务主机中运行，即 wcf-SvcHost.exe 即可）。如果目标服务未运行，则无法使用此方法生成客户端代理代码。

生成客户端代理代码还有另一种方法。将 WCF 服务库（例如 SmartMeter.dll）复制到与 NETCFScUtil.exe 示例元数据实用程序相同的目录中。使用服务库名称作为参数运行服务元数据实用程序，如下所示：

```
C> NETCFScUtil.exe SmartMeter.dll
```

此操作将输出一组文件。一个文件的扩展名为 .wsdl，其他文件的扩展名为 .xsd。您可以使用通配符在单次调用此实用程序时指定这两组文件：

```
C> NETCFScUtil.exe *.wsdl *.xsd
```

无论采用哪种方法，结果都是两个或多个 C# 源文件。使用第一种方法，将生成以下三个文件：

- CFClientBase.cs
- Provider.cs
- Usage.cs

而第二种方法生成以下两个源文件：

- CFClientBase.cs
- schemas.microsoft.com.2003.10.Serialization.Arrays.cs

将这些文件移动到包含 Windows Mobile 源代码的目录中。将所有生成的源文件添加到 Visual Studio 项目中（使用“项目 | 添加现有项”菜单项）。

在这两种方法中，我们更偏好第一种。也就是说，我们更偏好调用正在运行的服务。我们偏好第一种方法的一个原因是，生成的源文件名称更友好。第二个原因是，当您调用正在运行的服务时，生成的代码具有一个构造函数，可简化创建 WCF 客户端的过程。

## 10.3.3 实例化 WCF 客户端

如前面在本章中所讨论的，访问 WCF 终结点需要三样东西：地址、绑定和协议。如果需要，您可以在 WCF 客户端中自行创建这些项目中的每一个。换句话说，您可以控制各个元素并根据需要对其进行修改。例如，WCF 客户端可能知道服务的几个不同地址，并可能根据一天中的时间或地理位置决定使用哪一个（一个用于亚洲，另一个用于欧洲，第三个用于美国）。或者可能存在不同的安全配置——例如不同的证书——您需要动态更改。

除了在配置中实现更大灵活性之外，还有一种情况需要使用更详细的方法。即针对从本地服务 DLL 生成的客户端代理代码（前一节中描述的第二种方法）。以下是连接到 WCF 服务时创建 WCF 终结点所需每个元素（地址、绑定和协议）的代码：

```
var address = new EndpointAddress(
    "http://10.0.0.10:8731/SmartMeter/Provider");
var binding = new BasicHttpBinding();
var Provider = new ProviderClient(binding, address);
var addrUsage = new EndpointAddress(
    "http://10.0.10.0:8731/SmartMeter/Usage");
var bindUsage = new BasicHttpBinding();
var clientUsage = new UsageClient(bindUsage, addrUsage);
```

自动生成的代理代码支持您这样做。它还支持使用一行代码创建连接。该代码涉及创建一个以服务名称开头并以单词 Client 结尾的类的实例。Provider 代理提供名为 ProviderClient 的类；Usage 代理提供名为 UsageClient 的类。在这两行代码中，我们分别创建每个类的一个实例：

```
var pc = new ProviderClient();
var uc = new UsageClient();
```

在开发桌面 WCF 客户端时，代理类包含 Close 方法。但为 Windows Mobile 客户端创建的代理类则不是这种情况。（当您在浏览器中输入服务 URI 时，会收到关于需要调用 Close 方法的提示。）由于您的代理没有 Close 方法，因此您不会（也不能）在 Windows Mobile WCF 客户端中调用此方法。

## 10.3.4 访问 WCF 服务

实例化 WCF 客户端连接后，您可以通过客户端实例中的方法访问 WCF 服务。Visual Studio 2008 内置的 IntelliSense 支持使此过程非常简单。当您键入客户端实例的名称（上一示例中的 pc 或 uc）时，将显示可用方法列表。要调用获取由提供程序代码 SCL001 表示的电力公司名称，我们可以进行如下调用：

```
string strMyProvider = pc.GetProviderName("SCL001");
```

要查询 2010 年 6 月 2 日客户编号 12-34-56-78 的电力使用情况，我们可以进行如下调用：

```
DailyUsage du = uc.GetDailyUsage("12-34-56-78", new DateTime(2010, 06, 22));
```

WCF 的真正优雅之处体现在客户端代码中。我们委托给 WCF 服务的“真正工作”通过物理网络和 WCF 管道代码的组合，为我们的客户端提供使用。结果是，对于 WCF 客户端来说，该服务看起来和感觉上就像本地过程调用。对于开发人员来说，这是一件容易的事。

尽管调用 WCF 服务可能和调用本地方法一样容易，但实际上这些调用代价更高。跨网络发送函数调用需要时间，这可能会使您的应用程序显得迟缓。与进行多个每次返回单个值的调用相比，最好进行较少的调用，每次返回一个数据数组。当您加载并运行我们的 WCF 客户端示例 ReadSmartMeter 时，您可以体会到这一点。

## 10.3.5 WCF 客户端示例：ReadSmartMeter

我们的示例 WCF 客户端 ReadSmartMeter 调用了我们的 WCF 服务提供的 IProvider 接口和 IUsage 接口。图 10.3 显示了我们的客户端正在运行，并显示了电力用户一天中的电力成本。我们客户端中的 WCF 管道代码总量非常短：一行用于实例化客户端接口对象的代码。至少，表面上是这样。然而，当您探索我们不得不添加到客户端的三个源文件时，情况就不同了。

![](img/2f1aa64dd495785f02701c4a6de4cd61_581_0.png)

图 10.3：ReadSmartMeter 显示客户成本和使用情况详细信息

我们项目中的一个源文件是 CFClientBase.cs。该文件包含大约六百行源代码。该文件中定义了四个类：CFClientBase、CFContractSerializer、CFInvokeInfo 和 CFFaultException。此文件由元数据实用程序 NETCFScUtil.exe 生成。这四个类对每个 .NET Compact Framework WCF 客户端都是相同的。

您可能想知道这些类的用途。我们当然没有创建任何这四种类型的对象集，至少不是显式创建的。并且在这些类中设置的断点永远不会被命中。您可能想知道它们是否真的被使用。事实上，它们被使用了。调试器忽略这些类，因为源文件中的大多数类都标记了以下属性：

```
[System.Diagnostics.DebuggerStepThroughAttribute()]
```

如果您删除（或更好地，注释掉）这一行代码，就可以开始了解这些类如何为我们的 WCF 客户端启用管道功能。

要全面了解正在发生的情况，请务必注释掉所有其他自动生成的源文件中的调试器禁用代码行（在我们的示例中，这意味着这两个文件：Usage.cs 和 Provider.cs）。您可以跟踪 WCF 客户端实例的创建，以及方法调用。您可以免费获得所有这些漂亮的管道代码，并享受其带来的好处。清单 10.9 和 10.10 显示了我们 WCF 客户端的两个主要源文件。

## 清单 10.9：ReadSmartMeter 中的主窗体

```
public partial class ReadSmartMeter : Form
{
    ProviderClient g_PC;
    UsageClient g_usage;
    Cost g_CurrentCost = null;

    private string p_ProviderCode;
    public string g_CurrentProvider
    {
        get { return p_ProviderCode; }
        set
        {
            p_ProviderCode = value;
            string strProvider = g_PC.GetProviderName(value);
            labelProvider.Text = "Provider = " + strProvider;
        }
    }

    public ReadSmartMeter()
    {
        InitializeComponent();

        // Create connections to WCF services.
        g_PC = new ProviderClient();
        g_usage = new UsageClient();

        // Fetch list of provider codes.
        string[] astrPCodes = g_PC.GetAllProviderCodes();

        // Populate provider menu with provider codes.
        foreach (string str in astrPCodes)
        {
            MenuItem mi = new MenuItem();
            mi.Text = str;
            mi.Click += new
            System.EventHandler(this.menuProvider_Click);
            menuProvider.MenuItems.Add(mi);
            if (g_CurrentProvider == null)
                g_CurrentProvider = str;
        }
    }

    private void Recalc()
    {
        string str = (string)comboDate.SelectedItem;
        DateTime dt = DateTime.Parse(str);
        g_CurrentCost = new Cost(dt, g_CurrentProvider, "Customer");
    }
```

