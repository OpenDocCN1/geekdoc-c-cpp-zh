

{
    var url = "{0}?page={1}";
    url = String.Format(url, RedirectPage, value);
    base.NavigateUrl = url;
}
}

由此可见，新控件有一个全新的属性——RedirectPage，并重写了一个现有属性——NavigateUrl。RedirectPage 指示中间页面的 URL，用户会被临时重定向到该页面，以便完成任何自定义任务，例如点击跟踪。以下是此类页面的代码文件示例：

```
public partial class Redirect : System.Web.UI.Page
{
    protected void Page_Load(object sender, EventArgs e)
    {
        // Capture the originally requested page
        var url = String.Empty;
        var o = Request["Page"];
        if (o != null)
        {
            url = Server.UrlEncode((String) o);
            if (String.IsNullOrEmpty(url))
                return;
        }

        // Do something here, such as updating a counter
        ...

        // Redirect the user to the originally requested page
        Response.Redirect(url);
    }
}
```

您假设自定义 HyperLink 控件会调用重定向器页面，并在查询字符串中传递设置为原始 URL 的 Page 参数。当然，这个技巧是任意的，如果您愿意，可以找到任何更好的变通方法。

超链接的导航 URL 通过 NavigateUrl 属性设置。您需要确保，每当向 NavigateUrl 属性分配新值（例如 http://www.asp.net）时，它都会被类似以下的内容重写：

```
redir.aspx?page=http://www.asp.net
```

这样一来，用户首先到达 redir.aspx，在那里会跟踪他的操作，然后他被引导至最终目的地。

要重写控件属性的设置器（或获取器），需要在控件的继承链中某个位置将该属性标记为 virtual。HyperLink 控件有一个 virtual 属性——`Target`，以及几个 public 但不是 virtual 的属性，例如 `Target` 和 `NavigateUrl`。如果属性未标记为 virtual（即不可重写），则无法重写它；但是，您可以完全替换其实现。您可以通过 C# 中的 `new` 修饰符和 Microsoft Visual Basic .NET 中的 `Shadows` 修饰符来实现这一点：

```
public new string NavigateUrl
{
    get { return base.NavigateUrl; }
    set
    {
        var url = "{0}?page={1}";
        String.Format(url,
            RedirectPage, value);
        base.NavigateUrl = url;
    }
}
```

应用于属性的 `new` 修饰符指示编译器，该成员的当前实现替换基类中可用的任何其他实现。如果不使用 `new` 关键字重新定义 `NavigateUrl` 属性，则只会收到编译器的警告。该警告会告知您正在隐藏现有成员，并且仅在隐藏成员是有意为之时才建议使用 `new` 修饰符。

## 从头构建控件

ASP.NET 开发者感到需要创建自定义控件的情况主要有两种。有时，开发者需要一个 ASP.NET 内置工具箱中根本不存在的控件。偶尔，开发者需要一个与某个原生控件相似但又不足以证明使用它合理的控件。在这种情况下，开发者通常从现有控件派生出一个新控件，并根据需要添加或重写成员。让我们讨论设计和编码全新 ASP.NET 控件的技术和技巧，以解决 ASP.NET 未开箱即用提供的功能。

## 基类和接口

多个编程方面支持在 ASP.NET 中开发自定义控件。首先，有 `Control` 和 `WebControl` 等基类。每个类都提供一组通用的基础属性，用于满足特定用例。除了基类之外，接口有助于更好地描述控件的行为和编程模型。有几个接口值得一提。它们是 `INamingContainer`、`IPostBackDataHandler` 和 `IPostBackEventHandler`。

在表 12-1 中，列出了控件和数据绑定控件的所有基类。目前，让我们专注于 `Control` 和 `WebControl`。

## Control 与 WebControl

Control 类定义了所有 ASP.NET 服务器控件共有的属性、方法和事件。这些包括确定和控制控件生命周期的方法和事件，以及 ID、UniqueID、Parent 和 ViewState 等少数属性，还有名为 Controls 的子控件集合。

WebControl 类继承自 Control 并添加了额外的属性和方法，大多涉及影响呈现的控件样式。这些属性包括 ForeColor、BackColor、Font、Height 和 Width。特别是，WebControl 是 ASP.NET 中 Web 服务器控件家族的基类。

开发新 ASP.NET 控件时，只需遵循一条准则。如果您的控件呈现用户界面，则应从 WebControl 派生。如果您编写的组件不提供特定的用户界面功能，则最好使用 Control 作为基类。虽然这些规则在大多数情况下都有效，但可能存在您合理地采取不同做法的例外情况。例如，如果您想提供一部分用户界面功能，可以从 Control 派生。

构建复合控件（即通过聚合多个控件设计的控件）时，您可能希望使用 CompositeControl 作为基类。另一方面，您绝不应将 UserControl 用作自定义控件的基类。

## 相关接口

根据控件的功能，您可能需要实现其他接口。通常，服务器控件会实现以下一些接口：

- **INamingContainer** 此接口也称为 *标记接口*，不包含方法——它只是通知 ASP.NET 运行时，公开该接口的控件应被视为命名容器。包含在命名容器控件中的子控件，其 `UniqueID` 属性会以容器的 ID 作为前缀。因此，命名容器充当命名空间，并保证控件在指定命名范围内的客户端 ID 唯一。（请注意，如果 `ClientIDMode` 属性设置为 `Static`，此保证即不再适用。）如果您正在编写复合控件或包含模板的控件，则使用 `INamingContainer` 接口至关重要。

- **IPostBackDataHandler** 当控件需要检查回发数据时，需要此接口。如果用户可以执行影响控件状态的操作，则需要查看回发数据。例如，`TextBox` 控件将其配置存储在视图状态中，但也需要读取用户通过浏览器输入的内容。这就是 `IPostBackDataHandler` 接口派上用场的场景。`LoadPostData` 方法允许控件检查发布的值。如果您需要根据数据更改在服务器上引发事件（方法 RaisePostDataChanged），此接口也很有帮助。同样，TextBox 是完美的示例控件；如果两次回发之间数据发生了变化，也会引发 TextChanged 事件。

- **IPostBackEventHandler** 此接口用于捕获客户端回发事件（例如单击）。回发时，在引发数据更改事件后，ASP.NET 运行时会查找其 UniqueID 属性与发布值名称匹配的服务器控件（例如单击按钮的名称）。如果找到匹配项且控件实现了 IPostBackEventHandler，则 ASP.NET 会在控件上调用 RaisePostBackEvent 方法。RaisePostBackEvent 是 IPostBackEventHandler 接口上定义的唯一方法。特定控件在 RaisePostBackEvent 方法中执行的操作可能差异很大。Button 控件——一个实现此接口的简单控件——在 ASP.NET 调用 RaisePostBackEvent 方法时会触发其 Click 事件。

## 选择呈现样式

对于 ASP.NET 服务器控件，其唯一的生命目标就是输出标记文本。控件的对象模型及其利用的系统基础设施用于确定要输出的内容，但控件（及其宿主页面）的整个生命周期不可避免地以呈现步骤结束。服务器控件有多种呈现方式。

## Render 方法

通常，ASP.NET 控件通过 Render 方法进行呈现。因此，要完全控制控件的呈现，您需要重写 Render 方法并将标记代码写入指定的 HTML 文本写入器对象：

```
protected override void Render(HtmlTextWriter writer)
```

HTML 文本写入器对象是一种缓冲区，您可以在其中累积所有要输出的文本——几乎与字符串生成器相同。您可以使用 HtmlTextWriter 对象的方法或构建普通字符串来编写标记。向文本写入器写入确实是控件生成标记的最快方式，但不幸的是，它不会产生易于读取的代码。如果您为一个相当复杂的控件采用这种方法，最终代码将看起来像是嵌套 if-then-else 语句的复杂混乱。您的代码将难以阅读和维护。

关于直接标记输出，还需要考虑另一个方面。请考虑以下代码片段：

```
protected override void Render(HtmlTextWriter writer)
{
    writer.Write("<input type="text" id="TextBox1" />");
}
```

