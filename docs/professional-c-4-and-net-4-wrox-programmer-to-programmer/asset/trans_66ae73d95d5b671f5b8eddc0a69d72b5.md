

你可以以非常类似的方式创建应被解释为其他控件子项的控件。这是本书中不会涉及的更高级技术之一。

## 自定义控件示例

现在是时候将部分理论付诸实践了。你将使用名为 PCSCustomWebSite1 的单个网站，位于 C:\ProgSharp\Chapter41 目录中（使用空网站模板创建），并在其 App_Code 目录中放置一个自定义控件，以示例一个简单的自定义控件。此处的控件将是现有 Label 控件的多色版本，能够为其文本中的每个字母循环显示一组颜色。

控件 RainbowLabel 的代码位于文件 App_Code\RainbowLabel.cs 中，以以下 using 语句开头：

```
using System.Drawing;
using System.Web.UI;
using System.Web.UI.WebControls;
```

System.Drawing 命名空间用于 Color 枚举，Web 命名空间用于 ASP.NET 控件引用。该类在名为 colors 的私有 Color 数组中维护用于文本字母的颜色数组：

```
namespace PCSCustomWebControls
{
    public class RainbowLabel : Label
    {
        private Color[] colors = new Color[] {Color.Red,
            Color.Orange,
            Color.Yellow,
            Color.GreenYellow,
            Color.Blue,
            Color.Indigo,
            Color.Violet};
    }
}
```

还要注意，使用命名空间 PCSCustomWebControls 来包含该控件。如前所述，这是必要的，以便网页可以正确引用该控件。

要启用颜色循环，你还需要在名为 offset 的私有属性中存储一个整数偏移值：

```
private int offset
{
    get
    {
        object rawOffset = ViewState["_offset"];
        if (rawOffset != null)
        {
            return (int)rawOffset;
        }
        else
        {
            ViewState["_offset"] = 0;
            return 0;
        }
    }
    set
    {
        ViewState["_offset"] = value;
    }
}
```

请注意，此属性并不像将值存储在成员字段中那么简单。这是因为 ASP.NET 维护状态的方式，如前一章所述。控件在每次回发操作时都会被实例化，因此要存储值，必须使用视图状态。访问视图状态很简单——只需使用 ViewState 集合，它可以存储任何可序列化的对象。否则，offset 在每次回发之间都会恢复到其初始值。

要修改 offset，你使用名为 Cycle() 的方法：

```
public void Cycle()
{
    offset = offset + 1;
}
```

这只是简单地递增视图状态中存储的 offset 值。

最后，你来到了任何自定义控件中可能最重要的方法重写 — Render()。这是你输出 HTML 的地方，因此它可能是一个非常复杂的方法来实现。如果你要考虑可能查看你的控件的所有浏览器，以及可能影响呈现的所有变量，这个方法可能会变得非常大。幸运的是，对于这个示例，它相当简单：

```
protected override void Render(HtmlTextWriter output)
{
    string text = Text;
    for (int pos = 0; pos < text.Length; pos++)
    {
        int rgb = colors[(pos + offset) % colors.Length] & 0xFFFFFF;
        output.Write(string.Format(
            "<font color=\"#{0:X6}\">{1}</font>", rgb, text[pos]));
    }
}
```

此方法让你可以访问输出流以显示控件内容。只有两种情况下不需要实现此方法：

- 当你设计一个没有可视化表示的控件时（通常称为组件）
- 当你从现有控件派生且不需要更改其显示特征时

自定义控件还可以公开自定义方法、引发自定义事件，并响应子控件（如果有）。对于 RainbowLabel，你不需要担心其中的任何内容。

接下来，你需要添加一个名为 Default.aspx 的网页，并添加代码来查看控件并提供对 Cycle() 的访问，如下所示：

```
<%@ Register TagPrefix="pcs" Namespace="PCSCustomWebControls" %>
...
```

```
<form id="form1" runat="server">
    <div>
        <asp:Label runat="server" ID="rainbowLabel1"
            Text="Multicolored label" />
        <asp:Button Runat="server" ID="cycleButton" Text="Cycle colors"
            OnClick="cycleButton_Click" />
    </div>
</form>
```

Default.aspx.cs 中所需的代码只是这个：

```
protected void cycleButton_Click(object sender, EventArgs e)
{
    rainbowLabel1.Cycle();
}
```

代码片段 PCSCustomWebSite1/Default.aspx.cs

现在你可以查看示例并在示例文本中循环颜色，如图 41-4 所示。

![](img/70ec1e507fa16a933b9a183760a019c9_1256_0.png)

图 41-4

使用自定义控件可以做更多事情；事实上，可能性几乎是无限的，但你需要自己尝试这些可能性。

## 主页

主页提供了一种出色的方式，使你的网站更易于设计。将所有（或至少大部分）页面布局放在单个文件中，可以让你专注于网站各个网页中更重要的事情。

主页是在扩展名为 .master 的文件中创建的，可以通过“网站 → 添加新项目...”菜单项添加，如同任何其他网站内容一样。乍一看，为主页生成的代码与标准 .aspx 页面的代码非常相似：

```
<%@ Master Language="C#" AutoEventWireup="true"
    CodeFile="MyMasterPage.master.cs" Inherits="MyMasterPage" %>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
    "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title>Title</title>
    <asp:ContentPlaceHolder id="head" runat="server">
    </asp:ContentPlaceHolder>
</head>
<body>
    <form id="form1" runat="server">
    <div>
        <asp:ContentPlaceHolder ID="ContentPlaceHolder1" runat="server">
        </asp:ContentPlaceHolder>
    </div>
    </form>
</body>
</html>
```

区别在于：

- 使用 <%@ Master %> 指令而不是 <%@ Page %> 指令，尽管属性相同。
- 在页面标题中放置一个 ID 为 head 的 ContentPlaceHolder 控件。
- 在页面正文中放置一个 ID 为 ContentPlaceHolder1 的 ContentPlaceHolder 控件。

ContentPlaceHolder 控件正是使主页如此有用的原因。你可以在页面上拥有任意数量的此类控件，它们由使用主页的 .aspx 页面用于“插入”内容。你可以在 ContentPlaceHolder 控件内放置默认内容，但 .aspx 页面可以覆盖此内容。

要让 .aspx 页面使用主页，需要按如下方式修改 <%@ Page %> 指令：

```
<%@ Page Language="C#" AutoEventWireup="true" CodeFile="Default.aspx.cs"
    Inherits="_Default" MasterPageFile="~/MyMasterPage.Master"
    Title="Page Title" %>
```

这里添加了两个新属性：MasterPageFile 属性指定要使用的主页，Title 属性设置主页中 <title> 元素的内容。

或者，当你将 .aspx 页面添加到包含主页的网站时，可以选择选择一个主页。添加新项目向导包含一个“选择主页”复选框，如果你选择此选项，向导的下一页将为你提供一个可在 Web 应用程序中选择的主页列表。然后，为页面生成的代码将包含前面所述的 MasterPageFile 属性。

如果你想使用主页的默认内容，.aspx 页面不需要包含任何其他代码。此外，你不得包含 Form 控件，因为一个页面只能有一个此类控件，而主页中已经有一个了。

使用主页的 .aspx 页面在根级别不能包含指令、脚本元素和 Content 控件以外的任何内容。你可以拥有任意数量的 Content 控件，每个控件将内容插入到主页中的一个 ContentPlaceHolder 控件。唯一需要注意的是，确保 Content 控件的 ContentPlaceHolderID 属性与你要插入内容的 ContentPlaceHolder 控件的 ID 匹配。因此，要将内容添加到前面所示的主页中，你只需在 .aspx 文件中包含以下内容：

```
<%@ Page Language="C#" MasterPageFile="~/MyMasterPage.master"
    AutoEventWireup="true" CodeFile="Default.aspx.cs" Inherits="_Default"
    Title="Untitled Page" %>
```

```
<asp:Content ID="Content1" ContentPlaceHolderID="head" Runat="Server">
</asp:Content>
<asp:Content ID="Content2" ContentPlaceHolderID="ContentPlaceHolder1"
    runat="Server">
自定义内容！
</asp:Content>
```

主页的真正威力在于，当你在主页中将 ContentPlaceHolder 控件与其他内容（例如导航控件、网站徽标和 HTML）包围在一起时。你可以为主内容、侧边栏内容、页脚文本等提供多个 ContentPlaceHolder 控件。

如果你不希望为特定的 ContentPlaceHolder 提供内容，可以在页面上省略 Content 控件。例如，你可以从前面的代码中删除 Content1 控件，而不会影响最终显示。

### 从网页访问主页内容

当你将主页添加到网页时，有时需要从网页的代码中访问主页。为此，你可以使用 Page.Master 属性，它将以 MasterPage 对象的形式返回对主页的引用。你可以将其强制转换为主页文件定义的主页类型（对于前一节中的示例，此类将称为 MyMasterPage）。获得此引用后，你可以访问主页类的任何公共成员。

此外，你可以使用 MasterPage.FindControl() 方法通过标识符查找主页上的控件。这使你能够操作主页上内容占位符之外的内容。

一个典型的用例可能是，如果你定义了一个用于标准表单的主页，其中包含一个提交按钮。你可以在子页面中找到提交按钮，并在主页中为提交按钮添加事件处理程序。这样，你可以例如在响应表单提交时提供自定义验证逻辑。

