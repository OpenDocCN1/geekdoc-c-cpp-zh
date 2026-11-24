

```asp
<%@ Master Language="C#"
AutoEventWireup="true"
MasterPageFile="~/Site.Master"
CodeBehind="MainContent.Master.cs"
Inherits="Masters.MainContentMaster" %>
```

```asp
<asp:Content ID="Content1" ContentPlaceHolderID="HeadContent" runat="server">
<!-- Won't be accessible from the final content page, anyway -->
</asp:Content>
```

```asp
<asp:Content ID="Content2" ContentPlaceHolderID="MainContent" runat="server">
<fieldset>
<legend>How <b>MainContent.Master</b> replaces MainContent</legend>
<h2>
<asp:Label runat="server" ID="MainContentTitle_Label">
What is this page for?</asp:Label>
</h2>
</fieldset>
</asp:Content>
<asp:ContentPlaceHolder ID="PageBody" runat="server" />
<asp:ContentPlaceHolder ID="ScriptContentBottom" runat="server" />
</asp:Content>
```

如你所见，母版页包含一组 <asp:Content> 和 <asp:ContentPlaceHolder> 标记。顶部指令是母版页的指令，但它包含 MasterPageFile 属性，该属性通常用于标识内容页。

中间母版页本质上是一个内容页，必须遵守内容页的规则，例如不得在 <asp:Content> 控件之外包含标记。同时，它可以指定 @Master 指令，并托管一些额外的（嗯，嵌套的）内容占位符。

请注意，最终内容页只能访问其直接母版页的占位符。根母版页上定义的 HeadContent 占位符可以由中间母版页填充，但不能由最终演示页填充。

以下代码演示了 nesteddemo.aspx——一个基于两个母版页构建的内容页：

```asp
<%@ Page Title="Nested master pages"
Language="C#"
AutoEventWireup="true"
CodeBehind="NestedDemo.aspx.cs"
MasterPageFile="~/MainContent.Master"
Inherits="Masters.NestedDemo" %>
```

```asp
<asp:Content ID="Content1" ContentPlaceHolderID="PageBody" runat="server">
<fieldset>
<legend>How <b>NestedDemo.aspx</b> replaces PageBody</legend>
<h2>[Your custom markup here]</h2>
</fieldset>
</asp:Content>
```

图 8-6 显示了结果。

![](img/d5885b58b7e505fdf2c39c12f41dce6f_354_0.png)

图 8-6 两个母版页组合生成的页面结果。

![](img/d5885b58b7e505fdf2c39c12f41dce6f_354_1.png)

图 8-7 Visual Studio 2010 中的嵌套母版页。

此时，如果你从 MainContent.Master 创建新页面，只能在显示“此页用途是什么？”的标签下方添加自定义内容。其他所有内容均固定，无法从内容页更改。Visual Studio 2010 完全支持嵌套母版页，并提供可视化体验，如图 8-7 所示。

嵌套母版页的用途是什么？

虽然母版页有助于在多个页面之间共享通用布局，但嵌套母版页只是让你对最终页面的结构有更多控制权。尤其是在拥有数百个页面的网站中，单一布局并不现实。更可能的是，你需要一个超级模板，其中不同区域对一组页面以一种方式填充，对另一组页面以另一种方式填充。每组页面可能都源自一个中间母版页。

在母版页中创建内容占位符时，你将完全的自由权留给内容页作者，让她可以随意放置占位符。不过，有时你希望页面能够自定义某些区域的内容，但又不改变布局。在图 8-6 中，根母版页上定义的 MainContent 占位符已按如下方式填充。（为清晰起见，我省略了图 8-6 中的 fieldset。）

```asp
<asp:Content ID="Content2" ContentPlaceHolderID="MainContent" runat="server">
<h2>
<asp:Label runat="server" ID="MainContentTitle_Label">
What is this page for?
</asp:Label>
</h2>
<asp:ContentPlaceHolder ID="PageBody" runat="server" />
<asp:ContentPlaceHolder ID="ScriptContentBottom" runat="server" />
</asp:Content>
```

标记由一个 H2 元素和几个占位符组成。这意味着，作为母版页的作者，你始终希望先有一个标题字符串，然后是实际内容。然而，标题字符串（代码中的 Label 控件）是静态的。如何才能从内容页动态设置它呢？这时就需要用到母版页属性了。

## 编程母版页

你可以在内容页中使用代码来引用母版页中的属性、方法和控件，但有一些限制。属性和方法的规则是：如果它们被声明为母版页的公共成员，则可以引用它们。这包括公共页面范围变量、公共属性和公共方法。

## 公开母版属性

要为母版页中的控件赋予标识，只需设置 runat 属性并为控件指定 ID。那么，你能否从内容页内部访问该控件？不能直接访问。访问母版页对象模型的唯一方式是通过 Master 属性。不过请注意，Page 类的 Master 属性引用的是内容页的母版页对象。这意味着，只有母版页类上定义的公共属性和方法才可访问。

以下代码增强了前面的母版页，使其将标签的文本作为公共属性公开：

```csharp
public partial class MainContentMaster : MasterPage
{
    protected void Page_Load(object sender, EventArgs e)
{
    public String MainContentTitle
    {
        get { return MainContentTitle_Label.Text; }
        set { MainContentTitle_Label.Text = value; }
    }
}
```

控件的保护级别使其对外部世界不可访问，但前面代码中定义的公共属性 MainContentTitle 代表了 Label Text 属性的一个公共包装器。最终，母版页拥有一个额外的公共属性，程序员可以通过它来设置页面描述。

## 调用母版上的属性

Master 属性是内容页与其母版页之间唯一的联系点。坏消息是，Master 属性被定义为 MasterPage 类型；因此，它不知道你实际使用的母版页特有的任何属性或方法定义。换句话说，以下代码无法编译，因为 MasterPage 类上未定义 MainContentTitle 属性：

```csharp
public partial class NestedDemo : System.Web.UI.Page
{
    protected void Page_Load(object sender, EventArgs e)
    {
        Master.MainContentTitle = "Nested demo";
    }
}
```

Master 属性背后的实际类型是什么？

Master 属性表示由 ASP.NET 运行时引擎编译的母版页对象。该类遵循与常规页面相同的命名约定——ASP.XXX_master，其中 XXX 是母版文件的名称。开发者可以通过在 @Master 指令上设置 ClassName 属性来替代默认类名。该属性允许你为母版页类分配用户定义的名称：

```asp
<%@ Master ... ClassName="ContentMaster" %>
```

鉴于此，你需要如下所示的代码：

```csharp
((ASP.ContentMaster)Master).MainContentTitle = "Nested demo";
```

不过，有几种更简单的替代方案——一种适用于 .NET 4 应用程序，另一种适用于你使用的任何 .NET Framework 版本。如果你针对 .NET Framework 4 编译代码，可以利用 C# 中的 dynamic 关键字。

```csharp
public partial class NestedDemo : Page
{
    protected void Page_Load(Object sender, EventArgs e)
    {
        dynamic master = this.Master;
        master.MainContentTitle = "Nested demo";
    }
}
```

**dynamic** 关键字告诉编译器暂停对表达式的任何进一步处理，并假设语法正确。编译器理解变量 master 的类型为 *dynamic*，这就足够了。对于这种类型，编译器实际上会发出一些代码，在运行时通过 .NET Framework 4 的动态语言运行时（DLR）组件的服务来尝试解析该表达式。净效果是，如果在运行时 **master** 变量背后的实际对象可以成功解析对指定属性的调用，则代码按预期工作；否则，将引发异常。

不过，如果你不使用 .NET 4，还有另一种选择。

## @MasterType 指令

通过在内容页中添加 **@MasterType** 指令，可以避免刚才所示的所有强制转换。**@MasterType** 告诉编译器 **Master** 属性的实际类型。**Master** 属性在动态创建的页面类中被声明为正确的类型，这样你就可以编写强类型代码，如下所示：

```asp
<%@ Page Title="Nested master pages"
    MasterPageFile="~/MainContent.Master"
    AutoEventWireup="true"
    CodeBehind="NestedDemo.aspx.cs"
    Inherits="Masters.NestedDemo" %>
<%@ MasterType VirtualPath="~/MainContent.Master" %>
```

在代码文件中，你可以使用以下语句：

```csharp
protected void Page_Load(object sender, EventArgs e)
{
    Master.MainContentTitle = "Nested demo";
}
```

**@MasterType** 指令支持两个互斥的属性：**VirtualPath** 和 **TypeName**。两者都用于标识要使用的母版类。前者通过 URL 进行标识；后者通过类型名称进行标识。图 8-8 显示了该指令对正在生成的代码的影响，以及 Visual Studio IntelliSense 围绕它所做的出色工作。

