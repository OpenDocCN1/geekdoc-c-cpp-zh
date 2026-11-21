

[Microsoft.VisualStudio.Tools.Applications.Runtime.Cached
public DataSet poDataSet;

这行代码以声明方式指示Office运行时序列化对象，并将其添加到当前文档的数据缓存中。DataSet本身可以按任何你认为合适的方式填充。

在文档中以命令方式缓存对象也有方法。每个宿主项都公开IsCached方法和StartCaching方法。通过结合使用这两个方法，你可以检查对象是否已在缓存中，如果不在，则将其添加。使用这两个方法，我们可能会得到以下代码，以将poDataSet对象存储在文档中。

单击此处查看代码图片

```
if (!this.IsCached("poDataSet"))
{
    this.StartCaching("poDataSet");
}
```

如果你使用StartCaching()方法，则无需为类装饰Cached特性，但对象仍需遵循Office数据岛序列化的其他要求。你也可以在宿主项上使用StopCaching方法，指示Office运行时从文档的数据缓存中删除对象。

### 提示

将对象放入数据缓存还有第三种方法：属性窗口。如果你使用数据源窗口向项目添加数据集，可以创建数据集的实例，然后在设计器中选择它。在数据集实例的属性窗口中，将“缓存到文档”属性设置为True。你还需要将数据集实例的访问类型更改为Public。

## 访问数据缓存

很多时候，Office业务应用程序依赖服务器作为文档的中央存储库。这引入了一个两难困境：Word和Excel等Office应用程序并非设计为在服务器环境中运行，在该环境中可能需要启动许多实例来处理针对文档级扩展的多个请求。迄今为止，我们一直在使用Office对象模型中的对象来扩展Office。这意味着运行你的程序集的机器上已安装Office（对于典型的服务器安装来说，这当然不是事实）。幸运的是，文档级Office架构的主要目标之一是实现数据与数据视图的清晰分离。换句话说，Office架构定义了一种在不实际使用Office客户端应用程序的情况下访问文档的方法。相反，使用Office运行时本身。

访问服务器端文档的关键是ServerDocument类。该类是Office开发人员工具的一部分，位于Microsoft.VisualStudio.Tools.Applications命名空间中，允许在未安装Office的机器上以编程方式访问文档的数据缓存。服务器上运行的进程将所需文档的路径传递给ServerDocument的构造函数，然后使用CachedDataHostItem类和CachedDataItem类从文档的数据岛中获取架构、XML或两者兼有。

只要目标计算机上安装了VSTO运行时，就可以使用以下代码从服务器端采购订单电子表格中访问采购订单数据。

单击此处查看代码图片

```
string poFile = @"C:\ServerData\po39233202.xls";
ServerDocument poDoc = null;
poDoc = new ServerDocument(poFile);
CachedDataHostItem dataHostItem =
poDoc.CachedData.HostItems["ExcelWorkbook1.DataSheet1"];
CachedDataItem dataCache =
dataHostItem.CachedData["CachedPO"];
//The dataCache.Xml property will contain the XML
//from the specified data island
```

使用dataCache.Xml属性，你现在可以将其反序列化回源数据类型，查看数据，等等。

## 使用网页扩展Office

迄今为止，我们一直专注于通过传统的“加载项”概念编写Office客户端应用程序的扩展：你使用用户控件/Office项目项方法来设计用户界面和代码逻辑，这些界面和逻辑将托管在目标Office客户端应用中。在本最后一节中，我们将介绍一种最终项目类型——“Office应用”——它遵循相同的解决方案模式，但不使用客户端技术，而是允许你编写网页，然后在Office中托管这些网页。

## 从Office应用项目模板开始

开始使用Office应用项目的第一步是创建新项目并选择Office应用项目模板（参见图22.17）。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1100_0.png)

图22.17 Office应用项目模板。

与按特定应用程序（如Excel或Word）拆分的加载项项目不同，只有一个Office应用项目模板。选择项目模板并创建新项目后，将启动一个两页向导。第一页将捕获扩展类型（参见图22.18）。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1100_1.png)

图22.18 Office应用向导的起始页。

提供了三种不同的扩展类型。它们都应该看起来很熟悉，因为它们代表了本章前面介绍的相同类型的扩展功能：

- 任务窗格—应用将托管在Office应用程序的任务窗格中。
- 内容—应用将附加到并托管在Office文档中（Word文档文件、Excel工作表等）。
- 邮件—应用将托管在电子邮件消息（或约会）的正文中。

根据你在此处的选择，第二页将捕获你要创建的应用类型的第二级详细信息。例如，对于邮件应用，向导将允许你微调要定位的精确电子邮件或约会场景，并允许你选择是希望应用作为读取窗体还是撰写窗体的一部分提供。对于内容应用，你可以自定义要定位的Office客户端应用类型，以及是否希望向导为你生成一些“入门代码”。

让我们逐步介绍在向导第一页上创建任务窗格的过程（请参见图22.18）。在第二屏幕上，我们将解决方案限定为Excel（参见图22.19）。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1101_0.png)

图22.19 为任务窗格应用选择目标应用程序。

单击向导上的“完成”后，项目将加载。你首先会注意到创建了两个项目：一个“清单”项目和一个Web项目（参见图22.20）。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1102_0.png)

图22.20 Office应用解决方案。

清单项目包含一个XML文件，即我们项目的清单。这只不过是一组指令，允许正确预配应用，并包括应用显示名称、发布者和网页URL等信息。如果双击清单文件，清单编辑器将加载，允许你检查和更改各种属性。

Web项目实现我们要在任务窗格中使用的代码；从这个角度来看，开发“Office应用”与我们之前讨论的其他加载项项目没有不同。这里唯一改变的是技术：我们将使用HTML、JavaScript和层叠样式表(CSS)编写代码，而不是使用C#。任何可以在网页中实现的内容——调用Web服务以检索值、调用JScript函数以计算值，等等——都可以在我们的任务窗格中实现。

为了延续我们的采购订单主题，在Excel打开时提供一种快速货币转换的方法可能很有用。在图22.21所示的示例中，我们在项目的Home.html页面中嵌入了一个简单的iframe元素。这将嵌入由themoneyconverter.com托管的货币转换计算器。

单击此处查看代码图片

```
<body>
    <div id="content-header">
        <div class="padding">
            <h1>Currency Converter</h1>
        </div>
    </div>
    <div id="content-main">
        <div class="padding">
            <iframe id="tmcmini"
```

