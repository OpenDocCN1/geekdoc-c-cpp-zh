

现在让我们看看如何使用托管客户端对象模型构建相同的应用程序。

## 客户端对象模型

客户端对象模型是 SharePoint 2010 的新增功能。它们可以用于以前使用 SharePoint Web 服务的大多数（但不是全部）位置。如前所述，有三种客户端对象模型：一种用于 .NET 托管代码，一种用于 JavaScript，一种用于 Silverlight。这三者非常相似（不考虑它们运行所在的主机的差异）。一旦学会了如何使用其中一种，掌握另外两种并不困难。本节重点介绍托管客户端对象模型。

服务器对象模型与客户端对象模型之间最大的区别在于客户端对象模型中用于访问资源的批处理。请回顾，使用客户端对象模型编写的应用程序在 SharePoint 上下文之外运行。这意味着访问资源跨越了进程或机器边界，这也意味着服务调用。虽然从代码中可能不明显，但当你从客户端对象模型请求资源时，底层会调用 WCF 服务，以尽可能提高效率，客户端对象模型允许你批量处理资源检索请求。

对于此示例应用程序，打开 Visual Studio 2010，从主菜单中选择“文件” > “新建项目”。选择“控制台应用程序”项目模板，将名称设置为 ClientObjectModel，然后单击“确定”。针对 .NET Framework 目标版本和 CPU 的限制不适用于使用托管客户端对象模型构建的应用程序。

与服务器对象模型一样，托管客户端对象模型包含映射到 SharePoint 中常见架构概念的类型，但类型名称不带 SP 前缀。托管客户端对象模型在 Microsoft.SharePoint.Client.dll 和 Microsoft.SharePoint.Client.Runtime.dll 中实现。添加对这些程序集的引用，你可以在“添加引用”对话框的“.NET”选项卡中找到它们。

同样与服务器对象模型类似，客户端对象模型有一个对许多操作至关重要的上下文对象。这些上下文对象在概念上类似于 ASP.NET 中的 HttpContext 对象。在服务器端，这是 SPContext；在客户端，它是 ClientContext。

进入代码部分，你需要做的第一件事是获取要检查的站点的访问权限。这将通过 ClientContext 完成，它具有允许访问站点集合以及与传递给 ClientContext 构造函数的 URL 关联的站点的属性。

访问属性并不会实际获取它们的值。如前所述，检索值是分批进行的。因此，构建好 ClientContext 后，你将创建变量来保存对站点及其列表集合的引用。要填充这些变量，你通过 Load 方法将它们的引用传递给上下文，然后通过 ExecuteQuery 方法检索它们的值。正是 ExecuteQuery 方法调用了前面提到的 WCF 服务。将此代码添加到 Module1 的 Main 方法中：

```
Imports Microsoft.SharePoint.Client

Module1
    Sub Main()
        Dim siteUrl1 = "http://localhost/sites/demo/"
        Using context As New ClientContext(siteUrl1)
            Dim web = context.Web
            Dim lists = web.Lists
            context.Load(web)
            context.Load(lists)
            context.ExecuteQuery()
        End Using
    End Sub
End Module
```

调用 ExecuteQuery 之后，遍历刚刚检索到的列表，并将列表名称写入控制台。应跳过隐藏列表和文档库：

```
For Each list As List In lists
    If Not list.Hidden AndAlso _
        list.BaseType <> BaseType.DocumentLibrary Then
        Console.WriteLine(list.Title)
    End If
Next
```

Module1.vb 中的代码片段

将列表标题显示到控制台后，显示列表中每个项目的标题。这需要与上一个示例略有不同。列表类型没有 Items 属性，客户端对象模型鼓励你通过公开执行 CAML 查询的 GetItems 方法来限制通过网络传输的信息。你只需要每个项目的 Title 属性值，因此只会检索这些值：

```
Dim xml = <View>
                      <ViewFields>
                          <FieldRef Name="Title" />
                      </ViewFields>
                  </View>

Dim query As New CamlQuery()
query.ViewXml = xml.ToString()
Dim items = list.GetItems(query)
context.Load(items)
context.ExecuteQuery()

For Each item In items
    Console.WriteLine(vbTab + item("Title"))
Next
```

Module1.vb 中的代码片段

完成的代码应如下所示：

```
Imports Microsoft.SharePoint.Client

Module Module1
    Sub Main()
        Dim siteUrl = "http://localhost/sites/demo/"
        Using context As New ClientContext(siteUrl)
            Dim web = context.Web
            Dim lists = web.Lists
            context.Load(lists)
            context.ExecuteQuery()
            For Each list As List In lists
                If Not list.Hidden AndAlso _
                    list.BaseType <> BaseType.DocumentLibrary Then
                    Console.WriteLine(list.Title)
                    Dim xml = <View>
                                <ViewFields>
                                    <FieldRef Name="Title" />
                                </ViewFields>
                            </View>
                    Dim query As New CamlQuery()
                    query.ViewXml = xml.ToString()
                    Dim items = list.GetItems(query)
                    context.Load(items)
                    context.ExecuteQuery()

                    For Each item In items
                        Console.WriteLine(vbTab + item("Title"))
                    Next
                End If
            Next
        End Using
    End Sub
End Module
```

Module1.vb 中的代码片段

按 Ctrl+F5 运行应用程序。除非自上次运行示例以来你添加、编辑或删除了项目，否则你应该得到与图 24-24 相同的输出。

## 构建 Web 部件

Web 部件是用于在 SharePoint 中构建用户界面的核心元素之一。它们是一种支持可自定义属性和个性化的特殊服务器控件。

从开发角度来看，Web 部件分为两种类型：SharePoint 和 ASP.NET。也就是说，你可以使用 SharePoint 服务器对象模型中找到的类型专门为 SharePoint 构建 Web 部件，也可以使用 ASP.NET 3.5 中找到的类型构建既适用于 ASP.NET 又适用于 SharePoint 的 Web 部件。SharePoint 特定的 Web 部件框架主要用于向后兼容性；任何新工作都应使用 ASP.NET Web 部件框架。

与 ASP.NET 中的任何服务器控件一样，Web 部件仅通过代码构建。也就是说，开发过程中没有设计时体验。用户界面以 Visual Basic 代码表示，只有在承载控件的页面执行时才能看到结果。

为解决此问题，Web 部件开发人员开始使用用户控件（具有设计时体验）来构建 Web 部件的用户界面，然后由 Web 部件承载用户控件。这种类型的 Web 部件通常称为可视 Web 部件。

要了解如何使用 Visual Studio 2010 构建可视 Web 部件，请打开 Visual Studio 2010，选择“文件” > “新建项目”，选择“可视 Web 部件”项目模板，将名称设置为 ContactsEditorWebPart，然后单击“添加”按钮。

一个名为 VisualWebPart1 的文件夹将添加到项目中。此文件夹将包含四个文件（见图 24-25）：

- Elements.xml — 用于将 Web 部件定义预配到目标站点集合的 Web 部件库的元素清单
- VisualWebPart.vb — Web 部件的代码文件
- VisualWebPart1.webpart — Web 部件定义文件
- VisualWebPart1UserControl.ascx — 表示 Web 部件用户界面的用户控件

将以下标记添加到 VisualWebPart1UserControl.ascx，以实现允许用户选择和编辑现有联系人的窗体的用户界面。完成的窗体的设计视图应类似于图 24-26 中所示的内容。

![](img/855329d412afe94041d9d66af91073f1_876_0.png)

图 24-25

