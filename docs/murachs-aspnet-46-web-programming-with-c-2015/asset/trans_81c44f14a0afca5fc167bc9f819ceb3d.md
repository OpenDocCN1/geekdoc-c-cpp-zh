

## NuGet 包管理器页面

![](img/5cb033197cf93d63092d2de16fc45438_404_0.png)

## 如何安装 FriendlyUrls 的 NuGet 包

- 右键单击项目，然后选择“管理 NuGet 包”。
- 单击“浏览”，并在搜索框中键入“microsoft.aspnet.friendlyurls”。
- 在左侧窗格中，单击 Microsoft.AspNet.FriendlyUrls 包。然后，在右侧窗格中，单击“安装”按钮。对于此包，系统会要求您接受 Microsoft 的许可条款。

## 添加到 App_Start 文件夹中的 RouteConfig 类

```
using System.Web.Routing;
using Microsoft.AspNet.FriendlyUrls;

public static class RouteConfig
{
    public static void RegisterRoutes(RouteCollection routes)
    {
        var settings = new FriendlyUrlSettings();
        settings.AutoRedirectMode = RedirectMode.Permanent;
        routes.EnableFriendlyUrls(settings);
    }
}
```

## 必须添加到 Global.asax 文件中的代码，以使 FriendlyUrls 工作

```
using System.Web.Routing;

protected void Application_Start(object sender, EventArgs e)
{
    RouteConfig.RegisterRoutes(RouteTable.Routes);
}
```

## 说明

- FriendlyUrls 的 NuGet 包会安装一个包含 RouteConfig.cs 文件的 App_Start 文件夹。该文件包含带有静态 RegisterRoutes 方法的静态 RouteConfig 类。
- 还必须在 Global.asax 文件中添加代码，在应用程序启动时调用 RegisterRoutes 方法，并传递 RouteTable 类的静态 Routes 属性，该属性包含应用程序的路由集合。
- 路由是友好 URL 中使用的 URL 模式。

## 如何使用 FriendlyUrls

安装并设置 FriendlyUrls 后，无需再做其他操作即可使其工作。相反，它会自动将传统 URL（如 /Order.aspx）转换为友好 URL（如 /Order）。

图 11-3 中的表格显示了启用了 FriendlyUrls 的 Web 应用程序如何处理几个不同的 URL。例如，前三个 URL 将被定向到 Order.aspx 页面。无论 URL 是传统的（如第一个）还是友好的（如第二个和第三个），情况都是如此。

表格中的第三个 URL 包含参数 cat01。要确定 URL 的哪些部分是参数，FriendlyUrls 会分析 URL 的每个段。然后，如果找不到与该段对应的文件夹或 aspx 文件，它会将该段添加到字符串列表中。

要检索此字符串列表，请使用 GetFriendlyUrlSegments 方法，如本图中的第二个示例所示。这是 Request 对象的扩展方法，需要使用第一个示例中所示的 using 指令。请注意，要从 Web 页面外部访问此方法，请使用当前请求的 HttpContext 对象的 Request 属性。

获取友好 URL 参数列表后，可以使用 Count 属性查看它包含多少个字符串。然后，可以按索引检索所需的参数。

本图中的第三个代码示例演示了如何使用 FriendlyUrl 对象的 Href 方法在代码中创建友好 URL。在此方法中，您将 URL 的每个段和每个参数作为单独的参数进行编码。虽然也可以使用字符串连接来创建友好 URL，但使用 Href 方法更简单，尤其是在创建具有多个参数的 URL 时。

## 如何使用文件路径

使用 FriendlyUrls（或稍后将学习的 ASP.NET 路由）时，有时会对 ASP.NET 为静态资源呈现的文件路径产生意外影响。这些资源包括图像、CSS 文件和 JavaScript 文件。图 11-3 显示了处理静态资源文件路径的三种方法，以免引起问题。

所有三种技术都使文件路径相对于站点的根目录，而不是相对于当前文件。首先，可以使用正斜杠（“/”）开头文件路径。其次，对于服务器控件，可以在文件路径中使用波浪号运算符，这会使 URL 基于站点的根目录。

第三，对于 HTML 元素，可以使用页面的 ResolveUrl 方法连同波浪号运算符，使路径相对于根目录。这可以解决呈现页面时可能出现的任何冲突。

尽管此处未显示，但您还可以使用另一种技术来绕过图像的此问题。您可以不在 HTML 中使用 img 元素，而是使用 CSS 将图像视为其他 HTML 元素的背景图像。

## FriendlyUrls 功能的默认功能

| 在浏览器中键入的 URL | 由以下内容处理 | 浏览器中显示的 URL |
|---|---|---|
| /Order.aspx | Order.aspx 页面 | /Order |
| /Order | Order.aspx 页面 | /Order |
| /Order/cat01 | Order.aspx 页面 | /Order/cat01 |
| /Products.aspx | Products.aspx 页面 | /Products |
| /Products | Products.aspx 页面 | /Products |

## FriendlyUrls 命名空间的 using 指令

```
using Microsoft.AspNet.FriendlyUrls;
```

## 如何检索 FriendlyUrls 参数

### 在代码隐藏文件中

```
// URL being processed: /Order/cat01
var segments = Request.GetFriendlyUrlSegments();
int count = segments.Count; // 1
string productID = segments[0]; // cat01
```

### 在非页面类中

```
var segments = HttpContext.Current.Request.GetFriendlyUrlSegments();
```

## 创建友好 URL 的语句

```
var url = FriendlyUrl.Href("~/Order", productID); // ~/Order/cat01
```

## 编写相对于根目录的文件路径的三种方法

### 以正斜杠开头路径

```
<link href="/Styles/Order.css" rel="stylesheet" />
```

### 使用服务器控件的波浪号运算符

```
<asp:Image ID="Image1" runat="server" ImageUrl="~/Images/banner.jpg" />
```

### 将波浪号运算符和 ResolveUrl 方法与 HTML 元素一起使用

```
<img src='<%=ResolveUrl("~/Images/banner.jpg")%>' alt="Halloween Store" />
```

## 说明

- FriendlyUrls 功能会自动将传统 URL（如 /Order.aspx）转换为友好 URL（如 /Order）。您无需映射任何路由，只需按照上一图中的说明进行设置即可。
- FriendlyUrls 功能分析友好 URL 的段以确定哪些是参数，并将参数存储在字符串列表中。可以使用 Request 对象的 GetFriendlyUrlSegments 方法检索此字符串列表。
- 可以使用 FriendlyUrl 对象的 Href 方法在代码中创建友好 URL，以便重定向到该 URL。
- 使用 FriendlyUrls 时，应将图像、CSS 和 JavaScript 文件等静态资源的路径编码为相对于根目录。

## 如何更改 FriendlyUrls 的默认行为

虽然 FriendlyUrls 功能会自动将传统 URL 转换为友好 URL，但有时您可能想要更改其某些默认行为。图 11-4 显示了如何执行此操作。

首先，您应该知道 FriendlyUrls 使用解析器对象来确定如何处理 URL。该对象由 WebFormsFriendlyUrlResolver 类定义。要更改此对象的行为，请创建继承 WebFormsFriendlyUrlResolver 类并重写一个或多个方法的自定义解析器对象。然后，将自定义解析器对象作为 EnableFriendlyUrls 方法的第二个参数传递（您在图 11-2 中了解过该方法）。

图 11-4 中的表格显示了最常重写的方法。第一个是 TrySetMobileMasterPage 方法，它尝试将页面的 MasterPageFile 属性值更改为移动设备专用的母版页。此移动母版页是随 FriendlyUrls 的 NuGet 包安装的名为 Site.Mobile.Master 的页面。它包含名为 ViewSwitcher.ascx 的用户控件，该控件也随 NuGet 包一起安装。当 FriendlyUrls 确定浏览器是移动浏览器时，它会调用 TrySetMobileMasterPage 方法，以便应用程序使用移动母版页。然后，用户可以使用此页面上的 ViewSwitcher 控件（如果选择）切换回桌面母版页。

此默认行为允许您为移动设备创建不同的用户体验。然后，您只需按需设置移动母版页和内容页即可。但是，在某些情况下，您可能不想为移动设备使用不同的母版页和内容页。例如，如果使用 Bootstrap，它会自动处理页面以适应移动设备。在这种情况下，您将想要重写 TrySetMobileMasterPage 方法。本图中的示例向您展示了如何执行此操作。

第一个示例显示了使用 WebFormsFriendlyUrlResolver 类所需的 using 指令。第二个示例创建一个名为 MyUrlResolver 的新类，该类继承 WebFormsFriendlyUrlResolver 类。然后，它重写 TrySetMobileMasterPage 方法。该方法仅返回 false 值，以防止应用程序切换到移动母版页。第三个示例演示了如何将自定义 MyUrlResolver 类的新实例作为 EnableFriendlyUrls 方法的第二个参数传递。

本章稍后将向您展示如何重写本图中显示的其他两个方法。ConvertToFriendlyUrl 方法是实际将传统 URL 转换为友好 URL 的方法，您可以重写它以提供与默认值不同的 URL。PreprocessRequest 方法在确定将处理友好 URL 的处理程序后但调用该处理程序之前被调用。您可以重写此方法，以确保页面的所有请求都按您想要的方式处理。

