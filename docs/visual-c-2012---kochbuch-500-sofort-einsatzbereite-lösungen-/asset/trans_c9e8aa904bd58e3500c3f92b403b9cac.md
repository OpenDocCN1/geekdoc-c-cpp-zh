

这里是 LINQ 查询：

```
DataServiceQuery<ServiceReference1.Products> query =
(DataServiceQuery<ServiceReference1.Products>) svcContext.Products.Take(5);
```

注意：对查询结果进行类型化是绝对必要的！

或者，您也可以例如查询所有以 "A" 开头的文章：

```
DataServiceQuery<ServiceReference1.Products> query =
(DataServiceQuery<ServiceReference1.Products>) svcContext.Products.Where(p =>
p.ProductName.StartsWith("A"));
```

为避免误解：上面定义的查询是最终 SQL 查询的模板，也就是说，在第一种情况下，也仅向客户端发送 5 个元素来自 Web 服务器。

通过简单的程序扩展，您还可以确定发送到服务器的 URI 命令：

示例：显示查询字符串

```
DataServiceQuery<ServiceReference1.Products> query =
(DataServiceQuery<ServiceReference1.Products>) svcContext.Products.Where(p =>
p.ProductName.StartsWith("A"));
MessageBox.Show(query.RequestUri.ToString());
...
```

结果：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_421_0.png)

这样 WCF 数据服务的性能也应该很快变得清晰。但请注意：

注意：一旦您检索了数据并对这些结果应用 LINQ 查询，这些查询将仅在客户端上执行。

在此，我们当然可以更深入地探讨“数据服务”或“RIA 服务”主题，但这里缺乏空间。有关这些主题的更多信息，请参阅我们的数据库书。

## R139 创建桌面应用程序

您想与 ClickOnce-WPF 应用程序竞争吗？如果是，Silverlight 也为您提供了将 Silverlight 应用程序作为 Out-of-Browser 应用程序直接安装到最终用户的“开始”菜单和桌面上的可能性。只有当您例如想要访问 Web 服务等时，应用程序才需要在线连接。

基于一个简单的 Silverlight 应用程序（例如日历控件和一个额外的按钮），我们将向您展示如何配置您的应用程序，使其也能以 Out-of-Browser 模式工作。

## 步骤

创建项目后，请转到项目属性，并标记“启用在浏览器外运行应用程序”选项：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_422_0.png)

随后，应用程序已配置为允许外部运行（AppManifest.xml 文件已调整）。但是，建议您也熟悉 Out-Of-Browser 运行的单个选项。通过上述对话框中的相应按钮调用这些选项。

注意：此处所做的所有设置都会直接影响最终的 AppManifest.xml 文件。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_423_0.png)

上述配置对话框中的选项应该不言自明。

由此生成的 AppManifest 文件：

```xml
<Deployment xmlns="http://schemas.microsoft.com/client/2007/deployment"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml" EntryPointAssembly="OOB"
EntryPointType="OOB.App" RuntimeVersion="3.0.40818.0">
<Deployment.OutOfBrowserSettings>
<OutOfBrowserSettings ShortName="OOB-Anwendung" EnableGPUAcceleration="True"
ShowInstallMenuItem="True">
<OutOfBrowserSettings.Blurb>Eine OOB-Anwendung auf Ihrem Desktop; zu Hause, im Büro
oder unterwegs.</OutOfBrowserSettings.Blurb>
<OutOfBrowserSettings.WindowSettings>
<WindowSettings Title="Meine erste OOB-Anwendung" />
</OutOfBrowserSettings.WindowSettings>
<OutOfBrowserSettings.Icons>
<Icon Size="128,128">Iconorganizer.png</Icon>
</OutOfBrowserSettings.Icons>
<OutOfBrowserSettings>
</Deployment.OutOfBrowserSettings>
...
</Deployment>
```

## 安装

通过浏览器启动应用程序后，您将获得以下上下文菜单：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_424_0.png)

但有多少用户会这么聪明，用右键单击调用菜单项呢？最好是从您的应用程序中提供相应的功能。如果您现在想到不美观的编程狂欢，那就完全错了。只需一个方法调用，您的 Silverlight 应用程序的用户就会“受益”：

```
private void button2_Click(object sender, RoutedEventArgs e)
{
    Application.Current.Install();
}
```

您可以省略询问对话框，Silverlight 插件会强制显示该对话框以确保客户端 PC 的安全性（参见下图）。

图标、可能的选项以及标签之前已在项目属性中设置，这些值仅从 AppManifest 文件中读取。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_425_0.png)

如果用户确认上述对话框，桌面上也会出现相应的快捷方式，下载的 XAP 数据将通过 sllauncher.exe 启动。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_425_1.png)

这看起来几乎就像一个真正的 Windows 应用程序了——对吧？

## 备注

如果您的应用程序已脱离浏览器且不再在浏览器中运行，那么您自然也需要处理一个在纯浏览器应用程序中不会遇到的问题：我是否仍在使用当前版本，以及如何获取新更新？

通过将您的 Silverlight 程序转换为 Out-of-Browser 应用程序，您确实让最终用户高兴了，因为可以省略 Internet 连接，但现在您必须自己确保本地应用程序保持最新状态，在这种情况下，自动更新已不再可能。

## 源代码

有两种选择：要么将更新检查留给最终用户，要么在每次程序启动时自动检查新版本（在这种情况下，您也可以直接将应用程序留在 Web 上）。

让我们来看看版本 1：

```
public partial class MainPage : UserControl
{

```

在主窗体的构造函数中，我们分配一个事件处理程序，因为实际的更新过程（如 Silverlight 中许多其他功能一样）是异步执行的：

```
public MainPage()
{
	InitializeComponent();
	Application.Current.CheckAndDownloadUpdateCompleted +=
		myCheckAndDownloadUpdateCompleted;
}
```

更新是通过简单调用 CheckAndDownloadUpdateAsync 方法来触发的：

```
private void button3_Click(object sender, RoutedEventArgs e)
{
	Application.Current.CheckAndDownloadUpdateAsync();
}
```

在多或少成功执行该方法后，在最终事件 CheckAndDownloadUpdateCompleted 中，我们的任务是将通过参数传递的状态告知最终用户：

```
void myCheckAndDownloadUpdateCompleted(object sender,
	CheckAndDownloadUpdateCompletedEventArgs e)
{

```

有新更新可用：

```
if (e.UpdateAvailable)
{
	MessageBox.Show("Update erfolgreich, bitte neu starten ...");
}
```

在加载新版本之前，需要一个新的 Silverlight 更新：

```
else if (e.Error != null && e.Error is PlatformNotSupportedException)
{
	MessageBox.Show("Ein Update ist verfügbar, aber es ist eine " +
		" neuere Version von Silverlight nötig.");
}
```

```
Auch das soll es geben:
else
{
 MessageBox.Show("Kein Update verfügbar!");
}
```

> 注意：应用程序的重启必须由最终用户自行处理，我们无法替他完成。

## R140 后载程序集

带宽是互联网上的一个非常重要的因素，因此对于更大型的应用程序，您应该考虑是否将应用程序的部分作为独立的程序集外部化，并且仅在确实需要页面时才后载它们。

在此，System.Net.WebClient 类很合适，它通过事件驱动模型允许加载不同的内容。通过调用 OpenReadAsync 方法开始下载，当数据完全位于客户端上时，会触发 OpenReadCompleted 事件，您可以按需继续处理数据。

以一个提供另一个页面的简单程序集为例，我们将向您展示如何在运行时从服务器加载它并将其显示出来。

## 创建类库

首先创建一个新的 Silverlight 项目，并向解决方案中添加另一个 Silverlight 类库类型的项目。在此库中，按您的意愿创建一个我们稍后想要后载的窗体：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_427_0.png)

> 注意：生成程序集，并将生成的文件 TestLibrary1.dll 复制到测试 Web 的 \ClientBin 目录中（与 .xap 文件相同的目录）。

