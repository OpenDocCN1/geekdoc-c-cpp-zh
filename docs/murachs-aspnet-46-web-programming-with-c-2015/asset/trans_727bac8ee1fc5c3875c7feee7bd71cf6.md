

## master 页面的 aspx 代码

```
<%@ Master Language="C#" AutoEventWireup="true" CodeBehind="Site.master.cs" Inherits="Ch09Cart.Site" ClientIDMode="Static" %>
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
<title>Ch09: Shopping Cart</title>
<%-- link and script tags go here --%>
<asp:ContentPlaceHolder ID="headPlaceholder" runat="server">
</asp:ContentPlaceHolder>
</head>
<body>
<div class="container">
<form id="form1" runat="server" class="form-horizontal">
<header class="jumbotron"><%-- image set in site.css --%></header>
<div class="row">
<aside class="col-sm-2"><nav>
<asp:BulletedList ID="blNav" DisplayMode="HyperLink" runat="server" CssClass="nav nav-pills nav-stacked">
<asp:ListItem Value="~/Order.aspx">Home</asp:ListItem>
<asp:ListItem Value="~/Cart.aspx">Cart</asp:ListItem>
<asp:ListItem Value="~/Products.aspx">Products</asp:ListItem>
<asp:ListItem Value="~/ContactUs.aspx">Contact</asp:ListItem>
</asp:BulletedList>
</nav></aside>
<main class="col-sm-9">
<h1><asp:Label ID="lblPageHeader" runat="server"></asp:Label></h1>
<asp:ContentPlaceHolder ID="mainPlaceholder" runat="server">
</asp:ContentPlaceHolder>
</main>
</div><%-- end of row --%>
<footer class="text-center text-info">
<asp:ContentPlaceHolder ID="footerPlaceholder" runat="server">
<asp:Label ID="lblDaysUntilHalloween" runat="server"></asp:Label>
</asp:ContentPlaceHolder>
</footer>
</form>
</div><%-- end of container --%>
</body>
</html>
```

## 描述

- 此 master 页面使用 BulletedList 服务器控件进行导航，以便可以在每个列表项的 Value 属性中使用波浪号运算符。因此，这些控件在 form 元素中编码。这通常比使用 <a> 元素作为链接更容易。
- main 元素中 Label 控件的文本作为公共只写属性公开，以便内容页可以设置其值。
- footer 元素中的 Label 控件是页脚的默认内容，但此内容可以被内容页覆盖。

## master 页面的代码隐藏文件

master 页面与常规 ASP.NET 页面一样具有事件。因此，重要的是要意识到，这些事件中的大多数是在内容页的相应事件引发之后引发的。例如，master 页面的 Page Load 事件将在内容页的 Page Load 事件处理后进行处理。

同样，master 页面的任何控件事件都在内容页的任何控件事件之后处理。但是请注意，内容页和 master 页面的 Load 事件都在任何控件事件处理之前进行处理。

内容页还有一个 Page Load Completed 事件，该事件在内容页和 master 页面的 Page Load 事件触发后引发。这可以是放置内容页代码的好位置，这些代码需要在 master 页面的 Page Load 事件中的某些代码运行后运行。

考虑到这一点，图 9-10 展示了购物车应用程序 master 页面的代码隐藏文件。此文件包含在 master 页面加载时执行的 Page_Load 方法。如您所见，此方法调用名为 DaysUntilHalloween 的方法，该方法计算并返回距离 10 月 31 日剩余的天数。然后，将适当的消息分配给 lblDaysUntilHalloween 标签的 Text 属性。但是请记住，此文本是可以被内容页覆盖的默认内容。因此，代码必须先检查标签是否存在，然后再尝试设置其内容。

此代码隐藏文件还包含一个只写公共属性，允许内容页更改 master 页面 h1 元素中的文本。如果内容页未向此属性添加任何文本，则页面将没有页面标题。这是因为 aspx 页面未为此 h1 标题指定任何内容。

## master 页面的代码隐藏文件

```csharp
public partial class Site : System.Web.UI.MasterPage
{
    public string HeaderText
    {
        set { lblPageHeader.Text = value; }
    }

    protected void Page_Load(object sender, EventArgs e)
    {
        if (lblDaysUntilHalloween != null)
        {
            int daysUntil = DaysUntilHalloween();
            switch (daysUntil) {
            case 0:
                lblDaysUntilHalloween.Text = "Happy Halloween!";
                break;
            case 1:
                lblDaysUntilHalloween.Text = "Tomorrow is Halloween!";
                break;
            default:
                lblDaysUntilHalloween.Text =
                $"There are only {daysUntil} days until Halloween!";
                break;
            }
        }
    }

    private int DaysUntilHalloween()
    {
        DateTime today = DateTime.Today;
        DateTime halloween = new DateTime(today.Year, 10, 31);
        if (today > halloween) halloween = halloween.AddYears(1);
        TimeSpan span = halloween - today;
        return span.Days;
    }
}
```

## 描述

- 内容页的大多数事件在 master 页面的相应事件之前引发。同样，内容页控件的事件在 master 页面控件的事件之前引发。
- 内容页还有一个 Page Load Completed 事件，该事件在内容页和 master 页面的 Page Load 事件触发后引发。
- 此 master 页面公开一个公共属性，允许内容页设置 h1 元素内标签的文本。
- 此 master 页面的 Load 事件用于在页脚的标签中显示距离万圣节的天数。但是，由于该标签是可以被覆盖的默认内容，代码首先检查以确保标签存在。

## Order 页面的 aspx 代码

创建内容页时，ASP.NET 会为 master 页面中的每个占位符生成一个 Content 控件。因此，默认情况下，购物车应用程序的每个内容页都包含三个 Content 控件：一个用于 head 元素中的占位符，一个用于 main 元素中的占位符，一个用于 footer 元素中的占位符。但是，请注意在图 9-11 中，head 元素占位符的 Content 控件已被删除。这是因为此页不需要添加其他链接或脚本标记，因此删除此控件简化了此页。

第一个 Content 控件包含页面的主要内容。这是通常包含在页面 form 元素中的相同内容。由于您已经见过此内容，此处仅显示其 Bootstrap div 标记，以便您可以查看内容的结构。

第二个 Content 控件覆盖页脚的默认内容。请注意，此控件不包含任何内容。因此，默认内容被替换为空。但是，请记住，您可以用任何想要的内容替换默认内容。

Order 页面还将 Page 指令中的 Title 属性留空，这是创建内容页时的默认情况。因为它是空的，Order 页面将在浏览器中显示 master 页面的标题。

最后，请注意，此页不包含 MasterType 指令。因为此页的代码隐藏文件不使用 master 页面公开的公共属性，所以不需要包含此指令。

## Order 内容页的 Page 指令和 Content 控件

```
<%@ Page Title="" MasterPageFile="~/Site.Master" AutoEventWireup="true"
    Language="C#" CodeBehind="Order.aspx.cs" Inherits="Ch09Cart.Order" %>
<asp:Content ID="mainContent" ContentPlaceHolderID="mainPlaceholder"
    runat="server">
    <div class="row"><%-- row 1 --%>
        <div class="col-sm-8">
            <%-- product drop-down list and info column --%>
        </div>
        <div class="col-sm-4">
            <%-- product image column --%>
        </div>
    </div><%-- end of row 1 --%>

    <div class="row"><%-- row 2 --%>
        <div class="col-sm-12"><%-- quantity text box --%></div>
        <div class="col-sm-12"><%-- Add and Go to Cart buttons --%></div>
    </div><%-- end of row 2 --%>
</asp:Content>
<asp:Content ID="footerContent" ContentPlaceHolderID="footerPlaceHolder"
    runat="server"></asp:Content>
```

## 描述

- Order 页面包含名为 mainContent 的 Content 控件，该控件与 master 页面中名为 mainPlaceholder 的占位符关联。Order 页面的所有 HTML 和服务器控件都在此 Content 控件中。
- Order 页面还包含名为 footerContent 的 Content 控件，该控件与 master 页面中名为 footerPlaceHolder 的占位符关联。这将覆盖 master 页面页脚中的默认内容。但是，由于未为页脚包含任何内容，因此标签将为空白。
- Order 页面不需要任何特定的 CSS 或 JavaScript 文件，因此它没有针对 master 页面 head 元素中占位符的 Content 控件。
- Order 页面将 Page 指令的 Title 属性留空，因此 Order 页面使用 master 页面的标题值。
- 因为 Order 页面的代码隐藏文件不使用 master 页面的公共属性，所以它不需要 MasterType 指令。

