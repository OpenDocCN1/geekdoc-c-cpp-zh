

> 下一节列出了许多常用的 Web 服务器控件，并附有使用说明。一些其他控件将在下一章中介绍。HTML 控件不在本书的讨论范围内。这些控件的功能并不比 Web 服务器控件更多，而 Web 服务器控件为更熟悉编程而非 HTML 设计的开发人员提供了更丰富的环境。如果你学会了如何使用 Web 服务器控件，那么你将拥有使用 HTML 服务器控件所需的所有信息。有关更多信息，请参阅 Professional ASP.NET 4 (Wiley Publishing, Inc., 2010, ISBN 978-0470-50220-4)。

## 添加 Web 服务器控件

你可以向在上一节中创建的 PCSWebSite1 网站添加几个 Web 服务器控件。所有 Web 服务器控件都采用以下 XML 元素形式：

```
<asp:controlName runat="server" attribute="value">Contents</asp:controlName>
```

在上述代码中，controlName 是 ASP.NET 服务器控件的名称，attribute="value" 是一个或多个属性规范，contents 指定控件内容（如果有）。某些控件允许使用属性和控件元素内容来设置属性，例如 Label（用于简单文本显示），Text 可以通过任一方式指定。其他控件可能使用元素包含方案来定义其层次结构——例如 Table（定义表格），它可以包含 TableRow 元素以声明性地指定表格行。

由于控件的语法基于 XML（尽管控件可能嵌入在非 XML 代码（如 HTML）中），因此省略空元素的闭合标签和 />，或重叠控件，都是错误的。

最后，你再次在 Web 服务器控件上看到 runat="server" 属性。它在这里和其他地方一样重要，跳过此属性是一个常见错误。如果你跳过，你的 Web 窗体将无法工作。

## 在源视图中添加 Web 服务器控件

第一个示例很简单。按以下方式更改 Default.aspx 的 HTML 源视图：

```
<%@ Page Language="C#" AutoEventWireup="true" CodeFile="Default.aspx.cs"
Inherits="_Default" %>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
<title>Untitled Page</title>
</head>
<body>
<form id="form1" runat="server">
<div>
<asp:Label runat="server" ID="resultLabel" /><br />
<asp:Button runat="server" ID="triggerButton" Text="Click Me" />
</div>
</form>
</body>
</html>
```

在这里，你添加了两个 Web 窗体控件：一个标签和一个按钮。

> 请注意，在执行此操作时，Visual Studio .NET IntelliSense 会预测你的代码输入，就像在 C# 代码编辑器中一样。另外，如果你在拆分视图中编辑代码并同步视图，你在源代码窗格中编辑的元素将在设计窗格中高亮显示。

返回设计屏幕，你可以看到你的控件已使用其 ID 属性添加并命名（ID 属性通常称为控件的标识符）。与 Windows 窗体一样，你可以通过“属性”窗口完全访问属性、事件等，并且在代码或设计中进行更改时会立即获得反馈。

> 你也可以使用“CSS 属性”窗口和其他样式窗口来设置控件的样式。但是，除非你熟悉 CSS，否则你可能现在不想使用此技术，而应专注于控件的功能。

你添加的任何服务器控件都将自动成为你正在构建的窗体对象模型的一部分。这对 Windows 窗体开发人员来说是一个即时的好处——相似之处开始显现！

## 添加事件处理程序

要使此应用程序执行某些操作，你可以为按钮单击添加事件处理程序。在这里，你可以在按钮的“属性”窗口中输入方法名称，或者直接双击按钮以获取默认事件处理程序。如果你双击按钮，将自动添加一个事件处理方法，如下所示：

```
protected void triggerButton_Click(object sender, EventArgs e)
{
}
```

代码片段 PCSWebSite1/Default.aspx.cs

这是通过添加到 Default.aspx 源代码中的一些代码与按钮关联的：

```
<div>
    <asp:Label runat="server" ID="resultLabel" /><br />
    <asp:Button runat="server" ID="triggerButton" Text="Click Me"
        onclick="triggerButton_Click" />
</div>
```

在这里，onclick 属性让 ASP.NET 运行时知道在为窗体生成代码模型时，将按钮的单击事件与 triggerButton_Click() 方法关联起来。

按以下方式修改 triggerButton_Click() 中的代码（请注意，标签控件类型是从 ASP.NET 代码推断的，因此你可以直接从代码隐藏文件中使用它）：

```
protected void triggerButton_Click(object sender, EventArgs e)
{
    resultLabel.Text = "Button clicked!";
}
```

## 运行项目

现在你已准备好运行它。无需生成项目；你只需确保一切已保存，然后将 Web 浏览器指向网站的位置即可。如果你使用过 IIS，这会很简单，因为你知道要指向的 URL。但是，由于本示例使用的是内置 Web 服务器，你需要启动服务器。最快的方法是按 Ctrl+F5，这将启动服务器并打开一个指向所需 URL 的浏览器。

当内置 Web 服务器运行时，系统托盘中将出现一个图标。双击此图标，你可以查看 Web 服务器正在执行的操作，并在需要时停止它（参见图 40-5）。

在图 40-5 中，你可以看到 Web 服务器运行的端口以及查看你创建的网站所需的 URL。

打开的浏览器应在网页上显示“Click Me”按钮。在按下按钮之前，请通过选择“页面”▸“查看源代码”（在 IE7 中）快速查看浏览器接收到的代码。<form> 部分应如下所示：

![](img/70ec1e507fa16a933b9a183760a019c9_1219_0.png)

## 图 40-5

```
<form method="post" action="Default.aspx" id="form1">
<div>
<input type="hidden" name="__VIEWSTATE" id="__VIEWSTATE" value="/wEPDwUKLTk2MzY5MTYxNWRkZgiKt0skCKSx3e8JpYTrvM=" />
</div>
<div>
<input type="hidden" name="__EVENTVALIDATION" id="__EVENTVALIDATION" value="/wEdAAr39yFBmLhPqYc4rCL12/0GMAFwD01/nokyFZ8Q" />
</div>
<div>
<span id="resultlabel"><span><br />
<input type="submit" name="triggerButton" value="Click Me" id="triggerButton" />
</span>
</div>
</form>
```

Web 服务器控件已生成纯 HTML：分别用于 <asp:Label> 和 <asp:Button> 的 <span> 和 <input>。还有一个名为 __VIEWSTATE 的 <input type="hidden"> 字段。如前所述，它封装了窗体的状态。当窗体回发到服务器以重新创建用户界面时，将使用此信息，以便服务器可以跟踪更改等等。请注意，<form> 元素已为此进行配置；它将通过 HTTP POST 操作（在 method 中指定）将数据回发到 Default.aspx（在 action 中指定）。它还被赋予了名称 form1。

## 单击按钮时源 HTML 的更改

单击按钮并看到文本出现后，请再次查看源 HTML（为清晰起见已添加间距）：

```
<form method="post" action="Default.aspx" id="form1">
<div>
<input type="hidden" name="__VIEWSTATE" id="__VIEWSTATE" value="/wEPDwUKLTk2MzY5MTYxNWRkFgaN4iCqA8Fg9teRleFhQ0fDJ0jHrVhl9bjojz4KVNRkZb0WwMcaUfTZmNGf4wm98Vn7" />
</div>
<div>
<input type="hidden" name="__EVENTVALIDATION" id="__EVENTVALIDATION" value="/wOzxKqryTu8bAALpDpYcYmeQ5sg6c2fWNt5qLqnKb0uY" />
</div>
<div>
<span id="resultlabel">Button clicked</span><br />
<input type="submit" name="triggerButton" value="Click Me" id="triggerButton" />
</div>
</form>
```

