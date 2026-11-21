

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1155_0.png)

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1155_1.png)

图 24.3 纵向与横向方向模式。

## 编程模型

与其他 Visual Studio 开发场景一样，Windows Phone 平台的应用程序架构由三个主要组件组成：

- 操作系统公开的事件、应用程序用户界面 (API)、UI 元素和代码模型
- 用于实现功能的运行时库
- 你编写的逻辑、自定义代码和 UI 元素（换句话说，你的应用）

所有这些组件都运行在操作系统内核本身之上（参见图 24.4）。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1155_2.png)

图 24.4 Windows Phone 架构。

对于电话应用，如果你想专注于托管代码、XAML 应用程序，可以选择两种不同的运行时：Silverlight 框架或 Windows 运行时库 (WinRT)。对于任一运行时，你都有传统的 C# 和 Visual Basic 语言选项。

本章重点介绍使用 WinRT 构建的 C#/XAML 应用程序。Silverlight 是面向 .NET 开发者在 Windows Phone 7 到 Windows Phone 7.5 期间可用的唯一框架选项，对于之前接触过这些平台的开发者来说会很熟悉。然而，鉴于其跨平台特性（Windows 8 和 Windows Phone 8），WinRT 是未来设备开发的路线图重点。如果你想编写通用应用（能够在 Windows 或 Windows Phone 上运行的应用程序），这也是一个关键的变更点。

> **注意**
> 
> Silverlight 最初诞生是 Windows Presentation Framework 的现代化版本，专门为丰富 Internet 应用程序开发而设计。作为一种 WPF“轻量版”，它是 Windows Phone 的理想开发框架，Windows Phone 需要广泛的功能（包括沉浸式 UI 元素），同时在资源受限的设备环境中运行。WinRT 则来自相反的方向：它最初作为 Windows 8 的核心组件交付，现在正在向下游移植到 Windows Phone 和 HoloLens 等其他设备。

针对 Windows Phone 运行时的应用程序具有独特的属性和独特的结构。

## 应用程序结构

Windows Phone 应用程序就像网站一样，由一个或多个页面组成。这些页面中的每一个（在物理上都是 `System.Windows.Controls.Page` 的实例）都会有一个 XAML 文件和一个代码隐藏文件。它们都在“帧”（`System.Windows.Controls.Frame` 的实例）的上下文中运行。这类似于 Web 浏览器：它提供系统托盘和应用程序栏区域，并显示应用程序页面和页面内容（参见图 24.5）。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1157_0.png)

图 24.5 应用程序的帧、页面和页面内容区域。

## 页面导航

用户（或应用内的逻辑）可以在应用的页面之间向前和向后导航。在导航过程中，会构建一个页面堆栈（称为后退堆栈），方式与 Web 浏览器在浏览 Web 时维护历史记录完全相同。单击“后退”按钮（所有 Windows Phone 设备都需要“后退”按钮）将导致 Windows Phone 运行时回退该页面堆栈。

如第 23 章所述，你也可以通过使用 Frame 类上的 Navigate 方法以编程方式在页面之间导航。例如，考虑一个帮助你提交费用报告的应用程序。该应用程序可能允许你从费用报告的主列表直接导航到允许你输入备注的页面。在这种情况下，我们可能希望将按钮的单击事件连接到加载下一个页面，如下所示：

单击此处查看代码图像

```
private void ButtonEditNotes_Click(object sender,
    RoutedEventArgs e)
{
    this.Frame.Navigate(typeof(ReportDetailPage));
}
```

你也可以使用 Navigate 方法的另一种形式在页面之间传递数据。通过将对象作为第二个参数提供给 Navigate，目标页面可以检索该对象并对其采取行动。我们在上一章的示例 Windows 应用商店应用程序中见过此操作：在主页面上选择图像会导致该图像加载到详细信息页面上。图像本身作为对象使用以下代码传递。

单击此处查看代码图像

```
this.Frame.Navigate(typeof(ImagePage), image);
```

如果我们需要传递对象集合，只需将这些对象添加到容器集合对象中即可。（任意均可：List、Collection、Array 等等。）

在目标页面中，传递的对象可在 OnNavigatedTo 中使用。检索它就像从 NavigationEventArgs 对象中提取它一样简单。

单击此处查看代码图像

```
protected override void
OnNavigatedTo(NavigationEventArgs e)
{
    base.OnNavigatedTo(e);

    //Retrieve the passed-in object, and cast as
    //necessary.
    var myObject = e.Parameter as MyObject;
}
```

## 应用程序生命周期

手机上的 WinRT 应用程序参与 WinRT Windows 应用程序相同的通用生命周期（第 23 章）；在任何给定时间，Windows Phone 应用程序都将处于三种不同状态之一：已激活（Activated）、挂起（Suspended）或未运行（Not Running）：

- 已激活（Activated）——应用程序当前正在执行，尽管可能处于空闲状态。
- 挂起（Suspended）——当应用程序被停用时会进入此状态。这可能由许多不同的操作引起。例如，用户可能导航出应用程序。挂起的应用程序不执行代码，但仍加载在内存中，因此可以快速重新激活。
- 未运行（Not Running）——已完全终止的应用程序当然不在运行。

这些状态变更对应的事件定义在 Windows.UI.Xaml.Application 类上（换句话说，即 App.xaml 和 App.xaml.cs 代码文件）。有关各种状态及其对应状态转换事件的可视化映射，请参见图 24.6。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1159_0.png)

图 24.6 应用程序生命周期和应用程序事件。

**注意**

如果你查看 [图 24.6]()，你会发现没有与应用程序移动到未运行状态相关联的事件。操作系统不会通知你的应用程序它正在被终止。这意味着你必须在应用程序挂起时处理所有状态持久性。换句话说，每次应用程序挂起时，你都必须像它实际上正在被终止一样做出反应，因为你无法控制该状态转换。

理解生命周期很重要，因为你需要在代码中响应状态之间的变化。同样重要的是要认识到，作为开发者，你无法控制应用程序在这些状态之间切换的时间。Windows Phone 操作系统本身可能会根据内存状况或其他应用程序活动选择挂起或终止应用程序。一个简单的例子是，当来电时，操作系统接管并挂起当前运行的应用程序。

## 响应状态变更事件

此处需要采用防御性编程。你需要知道这些状态转换何时发生；这一点，我们在 [第 23 章]() 中已经讨论过。Windows Phone 环境在 `App.xaml.cs` 中公开同一组状态变更事件。挂起事件处理程序默认在 App 构造函数中为你连接，你需要手动添加 `Resuming` 的处理程序。

单击此处查看代码图像

```
public App ()
{
    this.InitializeComponent();
    this.Suspending += OnSuspending;
    this.Resuming += OnResuming;
}
```

请注意，Resuming 事件处理程序被一个异常占位，你必须用自己的实现替换它。

单击此处查看代码图像

```
void OnResuming(object sender, object e)
{
    throw new NotImplementedException();
}
```

```
/// <summary>
/// Invoked when the application is launched normally
/// by the end user.
/// </summary>
/// <param name="args">Details about the launch
/// request and process.</param>
protected override void
OnLaunched(LaunchActivatedEventArgs args)
{
}
```

```
/// <summary>
/// Invoked when application execution is being
/// suspended. Application state is
/// saved without knowing whether the application will
/// be terminated or resumed
/// // with the contents of memory still intact.
/// </summary>
/// <param name="sender">The source of the suspend
/// request.</param>
/// <param name="e">Details about the suspend request.
/// </param>
private void OnSuspending(object sender,
SuspendingEventArgs e)
{
    var deferral =
    e.SuspendingOperation.GetDeferral();
    //TODO: Save application state and stop any
    background activity
    deferral.Complete();
}
```

### 注意

提醒一下：请记住，两种不同的框架 Silverlight 和 WinRT 将具有不同的生命周期、API、事件等。本章明确介绍 WinRT。

