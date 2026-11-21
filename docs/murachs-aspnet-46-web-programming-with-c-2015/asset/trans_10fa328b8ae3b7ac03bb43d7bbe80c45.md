

## 内容页占位符的智能标签菜单

![](img/5cb033197cf93d63092d2de16fc45438_342_0.png)

## 如何在母版页中设置默认标题

若要在母版页中设置默认标题，请输入标题元素的内容

```
<title>Ch09: Shopping Cart</title>
```

若要在内容页中对其进行重写，请使用 Page 指令的 Title 属性

```
<%@ Page Title="Your Shopping Cart" Language="C#" ... %>
```

## 如何在母版页中设置默认内容

```
<asp:ContentPlaceHolder id="footerPlaceHolder" runat="server">
<asp:Label ID="lblDaysUntilHalloween" runat="server"></asp:Label>
</asp:ContentPlaceHolder>
```

## 如何在内容页中显示占位符的默认内容

- 删除与带有默认内容的占位符关联的 Content 控件。你可以手动执行此操作，也可以从占位符的智能标签菜单中选择“默认为母版页内容”。

## 如何在内容页中重写占位符的默认内容

- 向创建内容页时添加的相关占位符的 Content 控件添加内容。如果你已删除 Content 控件，可以从占位符的智能标签菜单中选择“创建自定义内容”来添加一个新控件。

## 说明

- 若要提供可由内容页重写的默认内容，请在母版页的占位符中添加内容。创建新内容页时，为占位符生成的 Content 控件会重写此内容，但你可以通过删除此 Content 控件来显示默认内容。

## 如何在母版页中公开公共属性

在母版页中提供可由内容页重写的内容的另一种方法是使用公共属性。例如，你可以为每个页面顶部显示的 h1 元素使用公共属性。然后，内容页可以重写此 h1 元素中的值。这有助于确保每个页面顶部都有一个 h1 标题，这是搜索引擎优化的原则之一。

若要在母版页中公开公共属性，可以使用图 9-7 中的技术。此图中的示例仅提供了一种设置 h1 元素文本的方法，但你也可以提供一个 get 访问器来获取公开属性的值。在此示例中，内容页只需设置标题的文本，因此母版页上的属性是一个只写属性。

使用公共属性时，你可以公开母版页本身的属性，例如其宽度。你可以公开整个服务器控件，例如消息标签。你还可以公开服务器控件的单个属性，例如消息标签的 Text 属性。通常，你应该只公开你将要使用的内容。因此，如果你只需要更改标签的文本，则应仅公开 Text 属性，而不是整个标签控件。

## 如何从内容页访问公共属性

从内容页访问母版页公共属性的最简单方法是向内容页添加 MasterType 指令，如图 9-7 所示。然后，使用 TypeName 或 VirtualPath 属性来指定内容页的 Master 属性返回的对象类型。在此示例中，母版页是 Site.master，因此其类型是 Site。结果是，你可以在 TypeName 属性中添加 Site，或在 VirtualPath 属性中添加母版页的路径。两种选项都可行，但 Visual Studio 为 VirtualPath 属性提供 IntelliSense。

添加 MasterType 指令后，你可以使用内容页的 Master 属性来访问母版页上的任何公共属性，如本图所示。在此处，HeaderText 属性正在更新为将在页面顶部显示的标题，“Your Shopping Cart”。

你还应该知道，即使不添加 MasterType 指令，也可以使用内容页的 Master 属性。但是，在这种情况下，Master 属性将返回 Master 类型的对象，你需要将其强制转换为要使用的特定类型，如下所示：

```
MasterPage mp = (Site)Master;
```

为了避免这种笨拙的强制转换，你通常会想要使用 MasterType 指令。

## MasterType 指令的属性

| 属性 | 说明 |
|---|---|
| TypeName | 指定母版页的类型名称。例如，对于名为 Site.Master 的母版页，TypeName 为 Site。 |
| VirtualPath | 指定生成该类型的母版页文件的路径。使用此属性时，IntelliSense 可帮助你选择母版页。 |

## 如何在母版页中公开公共属性

母版页中元素的 aspx 代码

```
<main class="col-sm-9">
    <h1><asp:Label ID="lblPageHeader" runat="server"></asp:Label></h1>
    <asp:ContentPlaceHolder ID="mainPlaceholder" runat="server">
    </asp:ContentPlaceHolder>
</main>
```

公开该属性的代码隐藏文件中的 C# 代码

```
public string HeaderText
{
    set { lblPageHeader.Text = value; }
}
```

## 如何从内容页访问母版页的公共属性

内容页的 MasterType 指令

```
<%@ MasterType VirtualPath="~/Site.Master" %>
```

访问公共属性的代码隐藏文件中的 C# 代码

```
Master.HeaderText = "Your Shopping Cart";
```

## 说明

- 你可以在母版页中创建公共属性，以将母版页的元素公开给内容页。公共属性可以同时具有 get 和 set 访问器，仅具有 get 访问器，或仅具有 set 访问器。
- 你可以使用公共属性来公开母版页本身的属性（例如宽度）、母版页上的服务器控件（例如文本框）或服务器控件的单个属性（例如标签的 Text 属性）。
- 若要访问母版页的公共属性，内容页必须包含带有 TypeName 或 VirtualPath 属性的 MasterType 指令。MasterType 指令应放在 Page 指令下方。

## 购物车应用程序

为了让你更好地了解母版页的工作原理，本章末尾将展示购物车应用程序中使用同一母版页的两个页面。

## 购物车应用程序的两个页面

图 9-8 展示了购物车应用程序的订单页和购物车页。在此处，标题、带有四个链接的侧边栏和页脚都是母版页的一部分。标题“Ch09: Shopping Cart”也是母版页的一部分，但购物车页已将“Your Shopping Cart”的值添加到其 Page 指令的 Title 属性中。因此，此值会重写购物车页的默认标题。

此母版页还有另外两种默认内容类型。首先，它为每个页面的内容顶部提供一个默认但为空的 h1 元素。由于母版页为此元素公开了 Text 属性，因此内容页可以对其进行更改。在此示例中，购物车页已执行此操作，但订单页未执行。

其次，母版页为其页脚提供内容。这是一个显示距离万圣节还剩多少天的标签。请注意，此标签在购物车页中显示，但在订单页中被重写。

## 订单页

![](img/5cb033197cf93d63092d2de16fc45438_346_0.png)

## 购物车页

![](img/5cb033197cf93d63092d2de16fc45438_346_1.png)

## 母版页的 aspx 代码

图 9-9 展示了购物车应用程序母版页的 aspx 代码。首先，你应该注意到文档 head 中标题元素的内容是“Ch09: Shopping Cart”。因此，除非被重写，否则此标题将显示在所有页面的浏览器标题栏或选项卡中。

head 元素包含应用程序中所有页面所需的 link 和 script 标签，但为了节省空间，此处未显示它们。此外，文档 head 包含默认添加的内容占位符。内容页可以使用此占位符向文档 head 添加其他元素。

接下来，请注意，该页面使用 HTML5 语义元素来构建其内容。header 元素使用 Bootstrap Jumbotron 类来显示页面顶部的图像。aside 元素在页面左侧创建侧边栏，aside 元素内的项目符号列表在侧边栏中创建导航菜单。请注意，由于此列表的 DisplayMode 属性设置为“Hyperlink”，因此每个列表项的值将显示为超链接。main 元素包含带有标签的 h1 元素，以及 main 元素的内容占位符。footer 元素包含页脚的内容占位符，以及占位符的默认内容。

除了这些 HTML5 元素之外，母版页还使用 Bootstrap 类来格式化页面，并使用外部样式表来扩展或重写 Bootstrap 样式，或为页面提供其他格式。由于外部样式表包含对单个控件 ID 的引用，因此母版页的 ClientIDMode 属性在 Master 指令中设置为 Static。这样，ID 将按样式表所期望的方式呈现。但是，你也可以设置内容占位符的 ClientIDMode，而不是在 Master 指令中设置模式。

与本书中你见过的其他使用 Bootstrap 的页面不同，此页面的 form 元素直接编码在 container div 内，而不是在 main 元素内。这是因为页面用于提供导航菜单的 BulletedList 控件是一个服务器控件，而服务器控件必须在 form 元素内编码才能工作。虽然你可以在此处使用常规 <a> 标签来代替 BulletedList 控件，但在母版页上使用服务器控件进行导航通常更好。这样，你可以使用波浪号运算符来解析每个 URL 的文件路径。在母版页中，这一点很重要，因为内容页可能位于不同的目录中。

