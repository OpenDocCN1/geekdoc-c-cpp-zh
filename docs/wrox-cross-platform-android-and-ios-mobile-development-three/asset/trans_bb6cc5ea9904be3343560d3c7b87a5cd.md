

## UIView

虽然并非完全对等，但 UIView 类与 ASP.NET、WinForms 和 WPF 中的用户控件（User Control）概念有一些相似之处。

UIView 是 UIKit 框架中所有其他控件的基类——它既负责将内容呈现到屏幕上，也负责响应其边界内的触摸事件。UIView 还可以包含其他 UIView 实例（称为子视图），层级可以根据需要嵌套得很深。父视图（或超级视图）管理其子视图的大小和位置，也可能会响应子视图未处理的事件。

在 *非常简单* 的应用程序中（例如本书中许多控件特定的示例），可以将 UIView（或其子类）直接添加到窗口中进行显示和用户交互。大多数应用程序需要更复杂的视图处理，这由 UIViewController 完成，例如本章中介绍的 UINavigationController 和第 6 章中介绍的 UITableViewController。UIViewController 协调应用程序中的所有不同视图：根据需要显示和隐藏它们，并在设备方向改变时调整它们的大小。

如前所述，一个应用程序应该只有一个 UIWindow；你添加到项目中的其余视图将是 UIView、UIViewController 或它们的子类之一。需要了解的 UIView 关键成员如下：

- Bounds：视图在其框架矩形内的视图坐标系统中的位置和大小；也就是说，默认原点是屏幕左上角的 (0, 0)。
- Frame：视图在其包含超级视图的坐标系统中的位置和大小。
- `UIView(frame)`：`UIView` 的构造函数，需要一个 `RectangleF` 来设置其大小。
- `AddSubview`：将提供的 `UIView` 实例作为子视图添加到当前视图中。新视图显示在任何现有子视图之上，并根据其 `Frame` 或 `Bounds` 属性定位。

> 在 MonoTouch 中，`Bounds` 和 `Frame` 属性的类型是 `System.Drawing.RectangleF`，而不是 CoreGraphics 框架中的 `CGRect`（这是底层 Objective-C 方法所接受的）。这是 MonoTouch 尽可能使用熟悉的类来让 iPhone 开发对 .NET 开发者更加熟悉的众多示例之一。

## 数据视图控件

Interface Builder 数据视图库类别包含多种不同类型的视图，包括一些值得单独成章的重要类：`UITableView`（第 6 章）、`UIMapView`（第 8 章）和 `UIImageView`（在第 10 章中介绍）。其余视图将在本节中讨论。

## UIWebView

`UIWebView` 控件允许你在应用程序中嵌入 Web 内容：基于 Internet 的网站、应用程序中分发的 HTML 文件或动态生成的 HTML 字符串。它与 Windows Forms 和 WPF 中的 .NET WebBrowser 控件概念非常相似，就所有实际目的而言，就像在应用程序中拥有一个 Safari 实例一样。

## 基于 Web 的内容

UIWebView 最明显的用途是在应用程序中显示网页。控件上的成员不多；主要成员如下：

- LoadRequest()：此方法将 URL（在 NSUrlRequest 对象中）传递以从 Internet 加载该地址。在以下示例中，此方法由 Go 按钮调用。
- ScalesPageToFit：此属性控制内容是否自动缩放以适应（允许缩放），或者是否强制始终以“实际大小”显示。默认值为 false，这意味着网页不会为你缩小。熟悉 Mobile Safari 的用户期望能够对网页进行缩放，因此对于 Web 内容，你通常应该将其设置为 true，或在 Interface Builder 中检查“Scales Page To Fit”选项。
- LoadStarted：每当 Web 浏览器加载新内容时，就会触发此事件。以下示例显示网络活动动画，以提供正在发生某些事情的可视反馈。
- LoadFinished：当内容加载完成时（整个页面及其所有内容，包括图像和脚本），就会触发此事件。用于隐藏网络活动动画很有用。
- LoadError：当无法加载页面时，就会触发此事件。以下示例停止网络活动动画并向用户显示错误消息。在实际应用程序中，你可能会过滤掉其中一些错误或显示更用户友好的消息。

To demonstrate loading a web page, one sample in this chapter’s download — WebView01 — has three controls placed on a window in Interface Builder: UIWebView, UITextField, and a UIButton. This code added to FinishedLaunching() makes it work:

![](img/8f0825854326e68f873b72966000c7ec_82_0.png)

```
GoButton.TouchUpInside += delegate
{
    WebBrowser.LoadRequest(new NSUrlRequest(new NSUrl(UrlInput.Text)));
};
WebBrowser.LoadStarted += delegate
{
    UIApplication.SharedApplication.NetworkActivityIndicatorVisible = true;
};
WebBrowser.LoadFinished += delegate
{
    UIApplication.SharedApplication.NetworkActivityIndicatorVisible = false;
};
WebBrowser.LoadError += delegate(object sender, UIWebErrorArgs e)
{
    UIApplication.SharedApplication.NetworkActivityIndicatorVisible = false;
    using (var alert = new UIAlertView("WebView Error", e.Error.LocalizedDescription, null, "OK", null))
    { alert.Show(); }
};
```

结果如图 4-2 所示。尝试导航到无效 URL（例如 http://wrox.co）或在没有网络连接的情况下进行测试，以触发 LoadError 委托。

> 如果你阅读 Apple 关于 UIWebView 的文档，你会注意到 LoadStarted、LoadFinished 和 LoadError 等事件实际上是另一个类——UIWebViewDelegate 中的方法。这是 MonoTouch 通过将委托方法作为对象本身（在此例中为 UIWebView）上的事件来公开，从而让 Objective-C API 对 .NET 开发者更加熟悉的一个示例。
>
> 虽然可以子类化并使用 iPhone OS 提供的 Delegate 类，但贯穿本书，我们在提供 MonoTouch 事件/委托的地方都会使用它们。

To make this example work more like a real web browser you can use more UIWebView members to implement Back and Forward behavior and keep the address bar in-sync with the displayed web page. Using Interface Builder, add two UIButtons (labeled Back and Forward) that use these members:

- CanGoBack: Whether there is a previous address in the navigation history to show.
- CanGoForward: Whether there is a previously visited address to return to.
- GoBack(): Show the previous address in the navigation history.
- GoForward(): Return to an address that has previously been visited and “gone back” from.

清单 4-2 显示了 FinishedLaunching 中所需的代码，并包含在本章下载的 WebView02 中。带有 Back/Forward 按钮的更新示例如图 4-3 所示。

![](img/8f0825854326e68f873b72966000c7ec_83_0.png)

### 图 4-2

![](img/8f0825854326e68f873b72966000c7ec_83_1.png)

### 图 4-3

### 清单 4-2：微型 Web 浏览器 (WebView02\Main.cs)

```
GoButton.TouchUpInside += delegate
{
    WebBrowser.LoadRequest(new NSUrlRequest(new NSUrl(UrlInput.Text)));
};
WebBrowser.LoadStarted += delegate
{
    UIApplication.SharedApplication.NetworkActivityIndicatorVisible = true;
    if (!String.IsNullOrEmpty(WebBrowser.Request.Url.AbsoluteString))
        UrlInput.Text = WebBrowser.Request.Url.AbsoluteString;
};
WebBrowser.LoadFinished += delegate
{
    UIApplication.SharedApplication.NetworkActivityIndicatorVisible = false;
    UrlInput.Text = WebBrowser.Request.Url.AbsoluteString;
    BackButton.Enabled = WebBrowser.CanGoBack;
    ForwardButton.Enabled = WebBrowser.CanGoForward;
};
WebBrowser.LoadError += delegate(object sender, UIWebErrorArgs e)
{
    UIApplication.SharedApplication.NetworkActivityIndicatorVisible = false;
    BackButton.Enabled = WebBrowser.CanGoBack;
    ForwardButton.Enabled = WebBrowser.CanGoForward;
    using (var alert = new UIAlertView("WebView Error", e.Error.LocalizedDescription, null, "OK", null))
    { alert.Show(); }
};
BackButton.TouchUpInside += delegate
{
    WebBrowser.GoBack();
    UrlInput.Text = WebBrowser.Request.Url.AbsoluteString;
};
ForwardButton.TouchUpInside += delegate
{
    WebBrowser.GoForward();
    UrlInput.Text = WebBrowser.Request.Url.AbsoluteString;
};
```

## 本地 HTML 内容

UIWebView 控件的另一个绝佳用途是显示 HTML 格式的文本和图像。做到这一点的最简单方法是将 HTML 文件添加到项目中（不要忘记设置生成操作：内容），并将其加载到 UIWebView 控件中。当你专门为在 iPhone OS 设备上显示而编写 HTML 时，最好针对显示器的确切宽度进行设计，并将 ScalesPageToFit 设置为 false。

```
NSURL localFile = NSUrl.FromFilename("MyContent.html");
NSURLRequest request = new NSUrlRequest(localFile);
WebBrowser.LoadRequest(request);
WebBrowser.ScalesPageToFit = false;
```

