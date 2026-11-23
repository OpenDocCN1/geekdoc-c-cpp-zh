

![](img/855329d412afe94041d9d66af91073f1_284_0.png)

## 图 4-13

下一步是可选的，但，具体取决于你是想在顶层还是子级创建类，你可以将 Namespace 命令添加到代码中。有一个技巧可以在构成程序集的模块中创建顶层命名空间或多个命名空间。与其用另一个名称替换默认命名空间，不如删除默认命名空间，仅在模块中使用 Namespace 命令定义命名空间。

Namespace 命令伴随 End Namespace 命令。此 End Namespace 命令必须放置于将成为命名空间一部分的任何类的 End Class 标记之后。以下代码演示了用于创建包含单个类的 MyMetaNamespace 命名空间的结构：

```vb
Namespace MyMetaNamespace
    Class MyClass1
    ' Code
    End Class
End Namespace
```

然后，你可以通过引用其命名空间 MyMetaNamespace.MyClass1 来简单地使用 MyClass1 对象。在单个文件中拥有多个命名空间也是可能的，如下所示：

```vb
Namespace MyMetaNamespace1
    Class MyClass1
        ' Code
    End Class
End Namespace
Namespace MyMetaNamespace2
    Class MyClass2
        ' Code
    End Class
End Namespace
```

使用这种结构，如果你想使用 MyClass1，则通过命名空间 MyMetaNamespace.MyClass1 访问它。这不会让你访问 MyMetaNamespace2 及其提供的对象；相反，你需要单独引用 MyMetaNamespace2.MyClass2。

Namespace 命令也可以嵌套。使用嵌套的 Namespace 命令即可定义子命名空间。相同的规则适用——每个 Namespace 必须与 End Namespace 配对，并且必须完全包含属于该命名空间的所有类。在以下示例中，MyMetaNamespace 具有一个名为 MyMetaNamespace.MyChildNamespace 的子命名空间：

```vb
Namespace MyMetaNamespace
    Class MyClass1
        ' Code
    End Class
    Namespace MyChildNamespace
        Class MyClass2
            ' Code
        End Class
    End Namespace
End Namespace
```

在自定义命名空间内引用其他命名空间时，这是另一个需要注意的点。请考虑以下示例：

```vb
Imports System
Imports System.Data
Imports System.Data.SqlClient
Imports System.IO
Namespace MyMetaNamespace1
    Class MyClass1
        ' Code
    End Class
End Namespace
Namespace MyMetaNamespace2
    Class MyClass2
        ' Code
    End Class
End Namespace
```

在此示例中，文件中引用了多个不同的命名空间。代码列表顶部引用的四个命名空间——System、System.Data 和 System.Data.SqlClient 命名空间引用——可用于文件中开发的每个命名空间。这是因为这三个引用位于任何特定命名空间声明之外。然而，System.IO 命名空间引用并非如此。因为此引用是在 MyMetaNamespace2 命名空间内进行的，因此它对文件中的任何其他命名空间均不可用。

> 当你创建自己的命名空间时，Microsoft 建议使用 CompanyName.TechnologyName 这样的约定——例如，Wrox.Books。这有助于确保所有库都以一致的方式组织。

有时在使用自定义命名空间时，你可能会发现自己纯粹由于命名冲突而无法访问命名空间的某个分支。Visual Basic 包含 Global 关键字，它可以用作 .NET Framework 类库中可用的最外层根类。图 4-14 显示了使用 Global 关键字时类结构的图示。

```vb
Global.System.String
or
Global.Wrox.System.Titles
```

![](img/855329d412afe94041d9d66af91073f1_285_0.png)

## MY 关键字

My 关键字是 .NET Framework 2.0 引入的一个新概念，用于快速访问你的应用程序、用户、资源、运行应用程序的计算机或网络。`My` 关键字被称为一种快速拨号方式，用于访问常见但复杂的资源。使用 `My` 关键字，你可以快速访问各种项目，例如用户详细信息或请求者浏览器的特定设置。

虽然不被视为真正的命名空间，但你所做的 `My` 对象声明的工作方式与你习惯使用的 .NET 命名空间结构相同。为了举例，让我们先看看如何使用传统的命名空间结构获取用户的计算机名：

`Environment.MachineName.ToString()`

对于此示例，你只需使用 `Environment` 类并使用此命名空间来访问 `MachineName` 属性。以下展示了如何使用 `My` 关键字完成相同的任务：

`My.Computer.Info.MachineName.ToString()`

看这个示例，你可能会疑惑，如果使用 `My` 的示例比仅使用 `Environment` 命名空间的第一个示例更长，那有什么意义？请记住，重点不在于你输入多少内容来访问特定类，而在于一种查找常用资源的逻辑方式，而无需花费大量时间去搜索它们。你是否知道要在 `Environment` 类中查找以获取用户计算机的机器名？也许知道，也许不知道。使用 `My`，`Computer.Info.MachineName.ToString()` 是一种逻辑上更合理的方法，并且编译后，此命名空间声明将与先前显示的同一类一起工作，而不会造成性能损失。

如果在 Windows Forms 应用程序中键入 `My` 关键字，IntelliSense 将为你提供七个可用项目：Application、Computer、Forms、Resources、Settings、User 和 WebServices。虽然此关键字在 Windows Forms 环境中效果最佳，但在 Web Forms 世界中仍有一些可用内容。如果你正在使用 Web 应用程序，那么 `My` 关键字将有三个项目：Application、Computer 和 User。这些内容将在以下各节中进一步描述。

### My.Application

`My.Application` 命名空间让你快速访问与整体应用程序相关的特定设置和点。表 4-2 详细说明了 `My.Application` 命名空间的属性和方法。

## 表 4-2：My.Application 属性和方法

| 属性/方法 | 说明 |
|---|---|
| ApplicationContext | 返回有关 Windows Forms 应用程序线程的上下文信息 |
| ChangeCulture | 一种方法，使你能够更改当前应用程序线程的区域性 |
| ChangeUICulture | 一种方法，使你能够更改资源管理器正在使用的区域性 |
| Culture | 返回当前线程正在使用的当前区域性 |
| Deployment | 返回 ApplicationDeployment 对象的实例，该实例允许以编程方式访问应用程序的 ClickOnce 功能 |
| GetEnvironmentVariable | 一种方法，使你能够访问环境变量的值 |
| Info | 提供对 Windows Forms 程序集的快速访问。你可以检索程序集信息，例如版本号、名称、标题、版权信息等 |
| IsNetworkDeployed | 返回一个布尔值，指示应用程序是否通过网络使用 ClickOnce 功能进行分发。如果为 true，则应用程序是使用 ClickOnce 部署的；否则为 False。 |

## 表 4-2（续）

| 属性/方法 | 说明 |
|---|---|
| Log | 使你能够写入应用程序的事件日志侦听器 |
| MinimumSplashScreenDisplayTime | 使你能够设置启动屏幕的显示时间 |
| OpenForms | 返回一个 FormCollection 对象，该对象允许访问当前打开的窗体的属性 |
| SaveMySettingsOnExit | 提供在退出应用程序时保存用户设置的功能。此方法仅适用于 Windows Forms 和控制台应用程序。 |
| SplashScreen | 使你能够以编程方式为应用程序分配启动屏幕 |
| UICulture | 返回资源管理器正在使用的当前区域性 |

使用 My.Application 命名空间可以完成很多操作。为了举例说明其用法，让我们关注 Info 属性。此属性提供对存储在应用程序的 AssemblyInfo.vb 文件中的信息以及有关类文件的其他详细信息的访问。在你的应用程序中，你可以使用以下代码创建一个显示的消息框：

```vb
MessageBox.Show("Company Name: " & My.Application.Info.CompanyName &
vbCrLf &
"Description: " & My.Application.Info.Description & vbCrLf &
"Directory Path: " & My.Application.Info.DirectoryPath & vbCrLf &
"Company Name: " & My.Application.Info.Copyright & vbCrLf &
"Trademark: " & My.Application.Info.Trademark & vbCrLf &
"Name: " & My.Application.Info.AssemblyName & vbCrLf &
"Product Name: " & My.Application.Info.ProductName & vbCrLf &
"Title: " & My.Application.Info.Title & vbCrLf &
"Version: " & My.Application.Info.Version.ToString())
```

来自 Message Box - Assembly.txt 的代码片段

从这个示例中可以清楚地看出，你可以获取有关运行应用程序的程序集的大量信息。运行此代码会生成一个类似于图 4-15 所示的消息框。

![](img/855329d412afe94041d9d66af91073f1_287_0.png)

## 图 4-15

My.Application 命名空间中另一个值得关注的有趣属性是 Log 属性。此属性使你能够处理应用程序的日志文件。例如，你可以先更改应用程序的 app.config 文件以包含以下内容，从而轻松地将内容写入系统的应用程序事件日志：

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
    <system.diagnostics>
        <source name="DefaultSource" switchName="DefaultSwitch">
            <listeners>
                <add name="EventLog"/>
            </listeners>
        </source>
    </system.diagnostics>
    <switches>
        <add name="DefaultSwitch" value="Information" />
