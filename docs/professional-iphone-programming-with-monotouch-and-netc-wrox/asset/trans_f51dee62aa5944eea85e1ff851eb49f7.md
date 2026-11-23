

允许开发人员生成和使用这些 Web 服务，就像它们是计算机上的本地库一样。不幸的是，iPhone 不允许在运行时动态生成代码。这给应用程序带来了一个问题，因为通常，我们现在必须手动生成代理。生成代理并使其运行的步骤如下：

- 1. 手动生成运行时代理。Silverlight 版本 3 随附一个用于生成代理的实用程序。该实用程序可在安装了 Silverlight 版本 3 的 Windows 系统上使用，并通过 C:\Program Files\Microsoft SDKs\Silverlight\v3.0\Tools\SLsvcUtil.exe /noConfig http://example.com/service.svc?wsdl 调用。结果是一个可在 MonoTouch 应用程序中使用的代理。生成的文件可以导入到 MonoDevelop 项目中。

- 2. 将生成的代理添加到您的项目中。

- 3. 向项目添加对 System.Runtime.Serialization、System.ServiceModel 和 System.ServiceModel.Web 的引用。

- 4. 针对该服务发出请求。方法的构造函数应使用 BasicHttpBinding 类型和终结点地址。

- 5. 在 Main.cs 文件（或任何调用代理类中代码的文件）中添加 System.ServiceModel 命名空间。

Listing 5-6 显示了用于调用在 WCF 中托管的远程方法的 MonoTouch 代码。

![](img/8b5a616556444d23bb432b7d662a9d57_126_0.png)

> 在下载的 WCFTestService/Main.cs 文件中找到。下载中的 WebServices 目录包含被调用的 WCF Web 服务。

请注意 Listing 5-6 中的以下内容：

- 在简单的按钮触摸释放事件上，会调用代码。

- 创建 AddNumberServiceClient 类。实例化该类时，BasicHttpBinding 作为绑定传递，并创建 EndPointAddress 并连同指向 WCF 服务的 URI 一起传递。

- 由于 WCF 服务是异步的，因此设置了完成事件。在此示例中，它正在调用一个定义的方法；不过，同样可以轻松地调用一个委托。

- 在回调中，通过传入的事件参数接收结果。

- 最后一步是对结果执行某些操作。在此示例中，代码将仅向用户显示数据。结果是调用 InvokeOnMainThread 以将数据放回 UI 中。

图 5-5 显示了对测试 WCF 服务的调用输出。

![](img/8b5a616556444d23bb432b7d662a9d57_127_0.png)

图 5-5

## 使用基于 REST 的 Web 服务

REST 代表表述性状态转移，是分布式系统（例如万维网）的通用架构。REST 架构由客户端和服务器组成。服务器处理来自客户端的请求。

基于 REST 的 Web 服务是运行在 HTTP 上并实现比 SOAP 更易读（且更简单）接口的 Web 服务。使用 REST 时，不需要代理或其他使 SOAP 有些复杂的东西。

基于 REST 的 Web 服务通常具有以下三个特性：

- 1. 资源的可寻址性。部分数据可通过 URL 获得。

- 2. 数据通过各种 HTTP 动词发送，例如 POST、GET、PUT 和 DELETE。这些动词通常用作：

  > GET：GET 操作会通过 URL 发送输入数据。这被视为数据请求。

  > POST：POST 操作会在请求正文中发送输入数据。POST 用于添加/插入数据。

  > PUT：PUT 操作会在请求正文中发送输入数据。PUT 用于更新数据。

  > DELETE：DELETE 操作会在请求正文中发送所有数据。DELETE 用于删除数据。

- 3. 数据可以以各种格式编码发送，例如文本、XML 和任何其他有效数据类型。官方上，这称为 MIME 类型。

> 虽然有些纯粹主义者会对此提出异议，但使用不同的 HTTP 动词执行 REST 风格操作可能有正当理由。此外，某些操作系统和设备不支持所有 HTTP 动词。此处的示例对操作使用 GET 和 POST 动词。

## 使用 JavaScript 对象表示法 (JSON)

大多数开发人员都熟悉用于数据交换的可扩展标记语言 (XML)。JSON 是一种类似技术；它是一种基于 JavaScript 脚本语言的数据交换格式。JSON 格式使用一系列大多数使用 C 系列语言的程序员都熟悉的约定。JSON 建立在两个概念之上：

- 数据作为一系列名称-值对传输。值可以是单个值或一系列值，例如数组。

- 数据存储在可以视为序列的结构中。

由于这些概念被广泛接受，因此几乎所有现代编程语言都可用这些概念。因此，几乎所有编程语言都对 JSON 有一定的支持。在 .NET 中，Microsoft 通过随 2007 年发布的 ASP.NET 2 AJAX 库一起提供的支持引入了对 JSON 的支持。现在，得益于 WCF、流行的 JSON.NET 库以及各种其他库，程序员在 .NET 中有多种 JSON 选项。

以下是 JSON 数据包的示例：

```
{
    "id": {
        "UserName": "tiger",
        "PassWord": "scott",
        "AppKey": "blah"
    },
    "TwitterId": "wbm",
    "PageIndex": "1"
}
```

在此示例中，显示了三个参数：

- id：此对象内部有三个属性：
  - UserName：UserName 属性的值为 tiger。
  - PassWord：PassWord 属性的值为 scott。
  - AppKey：AppKey 属性的值为 blah。
- TwitterId：TwitterId 属性的值为 wbm。
- PageIndex：PageIndex 属性的值为 1。

## 检索数据

本节介绍如何使用 Twitter 搜索 API 从 Twitter 获取数据。

## 使用 LINQ to XML

语言集成查询 (LINQ) 是一组方法、操作、规则和类型，允许在 Visual Basic 或 C# 等 .NET 语言中查询数据。LINQ 随 .NET 3.5 Framework 一起发布，Mono 项目中存在对多个数据提供程序的 LINQ 支持。

LINQ to XML 是一种技术，允许将 XML 文档转换为 XElement 对象，根据某些条件进行查询，并转换为对象集合。查询在本地执行引擎中执行。

Listing 5-7 显示了从 Twitter 查询数据的简单示例：

```
LISTING 5-7: Retrieving data from Twitter

private Dictionary<int, TCController> controllers;
private String[] str;
public void SearchByTerm(string SearchTerm)
{
    string strUrl = "http://search.twitter.com/search.atom?q=";
    SearchTwitterResult sr = new SearchTwitterResult();
    if ( controllers == null )
    {
        controllers = new Dictionary<int, TCController>();
    }
    List<SearchTwitterResult> strl = new List<SearchTwitterResult>();
    if ( (!String.IsNullOrEmpty(SearchTerm)) )
    {
        strUrl += SearchTerm;
        XDocument xdoc = XDocument.Load(strUrl);
        Console.WriteLine("Document Loaded.");
        XNamespace atomNS = "http://www.w3.org/2005/Atom";
        XNamespace google = "http://base.google.com/ns/1.0";
        var query = from tweet in xdoc.Descendants(atomNS + "entry")
        where tweet != null
        select new SearchTwitterResult
        {
            TwitterUri = tweet.Element(atomNS + "author").Element(atomNS + "uri").Value,
            TwitterName = tweet.Element(atomNS + "author").Element(atomNS + "name").Value,
            StatusDate = Convert.ToDateTime(tweet.Element(atomNS + "published").Value),
            Status = tweet.Element(atomNS + "title").Value,
        });
        Console.WriteLine("Query formed.");
        strl = query.ToList();
        Console.WriteLine("Query Completed.");
        Console.WriteLine("Records stored: " + strl.Count);
        str = strl.ToArray();
    }
}
public class SearchTwitterResult
{
    public string TwitterName { get; set; }
    public string TwitterUri { get; set; }
    public string Location { get; set; }
    public string Status { get; set; }
    public DateTime StatusDate { get; set; }
    public string Source { get; set; }
    public double? Latitude { get; set; }
    public double? Longitude { get; set; }
}
```

在下载的 RemoteData/Main.cs 和 RemoteData/UserStatusSrc.cs 文件中找到。

在此示例中，根据特定术语对 Twitter 搜索 API 进行查询。该术语通过用户界面输入，数据传递到 Twitter 搜索 API。以编程方式的步骤如下：

- 1. 通过调用 XDocument.Load(...) 加载数据。XDocument.Load() 方法是同步方法。

- 2. 针对 XDocument 形成查询。执行查询时，数据从 XML 格式转换为对象集合。

- 3. 在枚举结果时执行 LINQ 查询。调用 .ToList() 方法以导致检索数据。

此列表中的几段代码可能看起来奇怪或不合时宜，但它们存在是有原因的。这些对象和代码行如下：

- > if (controllers == null) 部分：对于 UITableView，应缓存 UITableCells 的控制器。controllers 对象是一个包含 UITableCells 控制器的 Dictionary。

- > 执行检查以验证是否传入了字符串。在示例代码中，这其实并非必要。

- > 结果如图 5-6 所示。

您可能已经注意到，上述代码以同步方式发出请求。执行同步操作有一个缺点。在无线网络上执行同步操作可能不是一种可靠的机制。如果连接不可靠，应用程序可能会冻结超过 iPhone 自行设定的 20 秒限制。结果将是 iPhone 检测到超时并关闭应用程序。绕过此问题的最简单方法是异步执行操作。以下是 MonoTouch 中异步操作的一些示例。

![](img/8b5a616556444d23bb432b7d662a9d57_130_0.png)

图 5-6

