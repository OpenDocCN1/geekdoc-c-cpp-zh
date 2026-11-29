

- 创建一个 HttpWebRequest，并设置了多个属性。关键是 Method 和 ContentType。Method 被设置为 POST，ContentType 被设置为 JSON 数据包。

- 最后，调用 BeginGetResponse()。这会导致 Web 请求以异步方式发出。

- 当响应返回时，会调用方法 ProcessHttpResponseAndForget()。该方法处理回调事件。

- 如下代码块所示的 ProcessHttpResponseAndForget() 方法，在 Web 请求完成时仅关闭该请求。

```
private void ProcessHttpResponseAndForget(IAsyncResult iar)
{
    HttpWebRequest request = (HttpWebRequest)iar.AsyncState;
    HttpWebResponse response;
    response = (HttpWebResponse)request.EndGetResponse(iar);
    Console.Error.WriteLine("get response.");
    System.IO.StreamReader strm = new System.IO.StreamReader(
        response.GetResponseStream());
    string responseString = strm.ReadToEnd();
    response.Close();
}
```

图 5-7 显示，针对提供的用户 ID，一条记录已成功写入 TwtMstr。

![](img/8f0825854326e68f873b72966000c7ec_134_0.png)

## 负责任地使用 Web 服务

现在你已经学习了如何在 MonoTouch 中以各种形式使用 Web 服务，让我们来看看一些问题。Web 服务是极好的工具，可用于：

- 构建在 Internet 上运行的应用。因为它们通过端口 80 运行，通信被阻塞的可能性非常小。
- 保持信息集中。
- 轻松允许不同系统进行通信。

与此同时，Web 服务也有其缺点。通过无线使用 Web 服务的一些缺点包括：

- Web 服务往往较慢。以文本格式（如 JSON 或 XML）发送信息，可能比通过二进制/压缩协议发送相同信息更慢。
- 无线通信往往不可靠。
- 在众多网络（即 Internet）上发送数据往往不可靠。

因此，请记住以负责任的方式使用 Web 服务非常重要：

- 发送到 Web 服务以及返回到 iPhone 的数据量应保持高效。没有理由给 iPhone 或与 Web 服务的连接造成过重负担。
- iPhone 等待用户代码执行完成的时限为 20 秒。20 秒后，正在执行的代码将终止。因此，调用 Web 服务时，以异步方式或在另一个线程中调用 Web 服务是合理的。

## 摘要

本章探讨了 iPhone 上的数据策略。通过使用这些技术，开发者可以构建在没有网络连接时也能运行的原生应用程序。你已学习如何：

- 在 iPhone 上设置 SQLite 本地数据库
- 在 iPhone 上针对 SQLite 数据库运行命令
- 在 iPhone 上使用基于 SOAP 的 Web 服务
- 在 iPhone 上使用基于 REST 的 Web 服务

当他们增加调用 Web 服务的能力时，iPhone 开发者及其应用程序可以与中央数据存储集成。这允许应用程序的用户与其他用户进行交互。例如，iPhone 上的 Twitter 用户可以与其他 Twitter 用户交互，而无需访问 Twitter.com 网站。通过利用 iPhone 的功能，开发者可以创建为用户提供更多功能，并且在连接 Internet 及其数据源时更能抵御问题的应用程序。

## 使用表格显示数据

### 本章内容？

- 在表格中显示信息
- 使用表格进行导航
- 利用 UITableView 的内置编辑功能
- 向表格添加搜索栏

大多数程序员将“表格”可视化为网格：一组用于显示类似电子表格的结构化信息的行和列。C#/.NET 开发者可能会想到其专业领域（WinForms、ASP.NET 或 WPF）中的 DataGrid 或 GridView 控件。

iPhone 上的表格更像 ASP.NET 中的 Repeater 控件，拥有几乎无限灵活的 ItemTemplate。两个关键类是 UITableView 和 UITableViewCell。两者都提供了有用的默认功能，并可以通过 Interface Builder 或代码进行高度自定义，以生成你所能想象的几乎任何结构化内容显示。配合 UINavigationController 来帮助管理多级导航，UITableView 构成了你所熟悉的大部分 iPhone OS UI 的基础。表格以及你在 iPhone OS 中如何使用和管理它们，正是本章所要讨论的内容。

表格在 iPhone OS 中随处可见，从 iPod Album/Artist/Track 和联系人列表等明显位置，到 Messages 应用程序以及设置中的值的显示/编辑。图 6-1 展示了各种不同的示例，突出了 UITableView 控件可以多么灵活和可定制。

![](img/8f0825854326e68f873b72966000c7ec_137_0.png)

图 6-1

创建这些用户界面所需的主要类是 UITableView 及其关联的 UITableViewSource 委托。在超出内置选项自定义显示时，也会使用 UITableViewCell，而 UISearchBar 和搜索显示控制器提供了一种在表格中显示结果的搜索功能的简便方法。UITableView 还可以与 NavigationController 结合使用，以便在带有内置“后退”功能的选项层次结构中进行导航。

### 在表格中显示数据

最简单的表格形式使用内置单元格样式在屏幕上呈现数据列表。在 MonoDevelop 中创建一个名为 Tables01 的新解决方案，使用 Interface Builder 将 UITableView 拖动到主窗口，并为其创建名为 Table 的 outlet。将清单 6-1 中的代码添加到 Main.cs 以创建基本表格。代码的关键方面如下：

- 创建一些要显示的数据，在此示例中为一个名为 colors 的简单字符串数组。表格的数据可以来自任何地方——硬编码列表、数据库查询或 Web 服务调用。
- 将 UITableView.Source 属性分配给自定义 UITableViewSource 子类的实例，传递正在显示的数据的引用。这是委托模式的关键——UITableView 实例“询问” UITableViewSource 其渲染所需的信息，包括行数以及每个单元格中要显示的视图对象。
- 在 UITableViewSource 子类中实现两个必需方法：
  - RowsInSection：告知表格显示整个数据集所需的行数。
  - GetCell：表格在渲染用户界面时调用。此处你只需每次创建一个新的 UITableViewCell 并将数据分配给 TextLabel。请注意，你将复用标识符 "mycell" 传递给构造函数——它在此代码中未在其他地方使用，但在本章后面的较大表格中变得非常重要。

```
LISTING 6-1: Basic table display (Tables01\Main.cs)
using System;
using System.Collections.Generic;
using System.Linq;
using MonoTouch.Foundation;
using MonoTouch.UIKit;
namespace Tables01
{
    public class Application
    {
        static void Main (string[] args)
        {
            UIApplication.Main (args);
        }
    }
    public partial class AppDelegate : UIApplicationDelegate
    {
        // This method is required in iPhone OS 3.0
        public override void OnActivated (UIApplication application)
        {
        }
        private List<string> colors;
        public override bool FinishedLaunching
        (UIApplication app, NSDictionary options)
        {
            colors = new List<string>
            {"Red","Orange","Yellow","Green","Blue","Indigo","Violet"};
            Table.Source = new MyTableViewSource (colors);
            window.MakeKeyAndVisible ();
            return true;
        }
        // Replaces/combines UITableViewDataSource and UITableViewDelegate
        private class MyTableViewSource : UITableViewSource
        {
            private List<string> rows;
            public MyTableViewSource (List<string> list)
            { // store the data in this class
                rows = list;
            }
            public override int RowsInSection (UITableView tableview, int section)
            { // tell the table how many rows will be needed
                return rows.Count;
            }
            public override UITableViewCell GetCell
            (UITableView tableView, NSIndexPath indexPath)
            { // we will learn what "mycell" is for later...
                UITableViewCell cell = new
                UITableViewCell(UITableViewCellStyle.Default, "mycell");
                cell.TextLabel.Text = rows[indexPath.Row];
                return cell;
            }
        }
    }
}
```

你的数据的“格式”（例如，你使用的基础类或集合类型）并不重要，因为你负责确定行数，并通过 GetCell 方法指示表格如何显示每一行。此非常简单的代码的结果如图 6-2 所示。

![](img/8f0825854326e68f873b72966000c7ec_139_0.png)

