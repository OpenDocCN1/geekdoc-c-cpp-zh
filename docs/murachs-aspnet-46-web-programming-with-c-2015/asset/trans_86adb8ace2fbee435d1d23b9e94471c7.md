

## 使用 ASP.NET Ajax 的应用程序

为了说明使用 Ajax 的应用程序的工作原理，以下主题将介绍购物车应用程序中的一个页面，该页面显示万圣节商店产品的信息，并跟踪每个产品被查看的次数。

### 查看产品页面

图 23-11 展示了购物车应用程序的查看产品页面。首先，此页面在 GridView 控件中显示所选类别的产品。网页的这部分就像你在第 13 章中看到的产品列表应用程序一样，但它已启用 Ajax。这意味着当用户在下拉列表中选择一个类别时，该类别的产品将在 GridView 控件中显示，而无需重新加载整个页面。

在 GridView 控件下方是一个 DetailsView 控件，当用户单击产品的“查看”链接时，它会显示产品详细信息。在这两个控件的右侧是另一个 GridView 控件，它显示每个产品被查看的次数，而在这个 GridView 控件下方是一个更新进度控件。

这些控件放置在两个 UpdatePanel 控件内。第一个包含产品的 GridView 控件和所选产品的 DetailsView 控件。第二个面板包含最常查看产品的 GridView 控件和更新进度控件。这个更新进度控件包含一个动画“加载中”图像和一个“加载中...”消息。

虽然类别下拉列表和“清除详细信息”按钮不在更新面板内，但下拉列表被设置为第一个面板的触发器。这意味着下拉列表会引发异步回发。相比之下，按钮会引发常规回发。

如你所见，最常查看产品的数据存储在应用程序状态中。如果你想要此数据的永久记录，则需要将其保存在持久数据存储（如数据库）中。

### 查看产品页面

![](img/5cb033197cf93d63092d2de16fc45438_846_0.png)

### 描述

- 查看产品页面是你在第 13 章中看到的产品列表应用程序的一个变体。它让用户查看产品的更多详细信息，并跟踪每个产品被查看的次数。产品查看信息存储在应用程序状态中。
- 此页面使用两个 UpdatePanel 控件。第一个包含显示产品的 GridView 控件和显示所选产品的 DetailsView 控件。
- 第二个 UpdatePanel 控件包含显示产品查看次数的 GridView 控件和一个 UpdateProgress 控件，该控件在检索所选产品时显示动画加载图像和一条消息。
- 类别下拉列表和“清除详细信息”按钮未编码在 UpdatePanel 内。但是，下拉列表被设置为第一个面板的触发器，这会引发异步回发。相比之下，“清除详细信息”按钮会引发常规回发。
- 第二个更新面板由第一个面板中的 GridView 控件的索引更改触发。

图 23-11 查看产品页面

### ProductView 类

图 23-12 展示了此应用程序使用的两个类。ProductView 类表示最常查看产品的 GridView 控件中一行的数据。这个类仅由四个属性组成：ProductID、ProductName、CategoryID 和 ViewCount。

### ProductViewList 类

ProductViewList 类表示 ProductView 对象的列表。这个类首先声明一个名为 list 的私有字段来存储此列表。然后，它包含两个用于处理列表的方法。

公共 Add 方法使用传递给它的 ProductView 对象的 ProductID 属性来查看该对象是否已在列表中。它通过尝试从列表中检索具有相同 ProductID 的对象来实现这一点。如果它尝试检索的对象为 null，则 ProductView 对象尚未在列表中，因此该方法将其添加到列表。如果该对象不为 null，则该方法将其 ViewCount 属性加 1。

但是请注意，此方法首先执行当前线程的 Sleep 方法。此方法仅用于测试目的。它将 Add 方法延迟两秒，以确保显示更新进度控件。否则，页面更新可能会太快，以至于进度控件永远不会显示。测试后，你当然会删除此方法。

另一个公共方法是 Display 方法，它按 ViewCount 属性的降序对列表中的项目进行排序，以便在显示列表时，最常查看的项目将出现在网格顶部。然后，它按 ProductName 属性对项目进行排序，以便查看次数相同的产品将按字母顺序显示。

### ProductView.cs 文件

```
public class ProductView
{
    public string ProductID { get; set; }
    public string ProductName { get; set; }
    public string CategoryID { get; set; }
    public int ViewCount { get; set; }
}
```

### ProductViewList.cs 文件

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;

public class ProductViewList
{
    private List<ProductView> list = new List<ProductView>();

    public void Add(ProductView newView) {
        System.Threading.Thread.Sleep(2000);
        string id = newView.ProductID;
        ProductView view = (from p in list
                            where p.ProductID == id
                            select p).SingleOrDefault();
        if (view == null) {
            list.Add(newView);
        }
        else {
            view.ViewCount += 1;
        }
    }

    public List<ProductView> Display() {
        return (from p in list
                orderby p.ViewCount descending, p.ProductName
                select p).ToList();
    }
}
```

### 描述

- ProductView 类是一个数据传输对象，用于保存有关产品及其被查看次数的信息。
- ProductViewList 类包含 ProductView 对象的私有集合，并公开两个方法。
- Add 方法使用 LINQ 查询检查传递给它的 ProductView 对象是否已在集合中。如果不在，则添加该对象。如果在，则将该对象的 ViewCount 属性加 1。此方法还调用当前 Thread 对象的 Sleep 方法来模拟两秒的处理延迟。
- Display 方法使用 LINQ 查询返回 ProductView 对象的集合，按查看次数降序排序，然后按产品名称排序。

### aspx 文件和第一个 UpdatePanel 控件

图 23-13 展示了此应用程序 aspx 文件中的 form 元素。该元素以 ScriptManager 控件开头。该控件后面是产品类别的下拉列表和“清除详细信息”按钮。这两个控件都不在更新面板内，并且在其默认事件发生时都会调用 Reset 方法。如你将在代码隐藏文件中看到的那样，Reset 方法会清除产品 GridView 控件中的选择。你将在片刻后回到这些控件。

下拉列表和按钮后面是一个更新面板，它包含显示产品的 GridView 控件和显示所选产品数据的 DetailsView 控件。这个更新面板有一个 Trigger 元素，它将类别下拉列表的 SelectedIndexChanged 事件标识为异步回发的触发器。这意味着当用户在下拉列表中选择一个项目时，即使下拉列表不在更新面板内，也会启动更新面板的异步回发。相比之下，当单击“清除详细信息”按钮时，会发生常规回发。

### Default.aspx 文件中的 form 元素

```
<form id="form1" runat="server" class="form-horizontal">
<asp:ScriptManager ID="ScriptManager1" runat="server"></asp:ScriptManager>
<div class="row">
<div class="col-xs-12 table-responsive">
<label id="lblCategory" for="ddlCategory"
class="col-xs-3 control-label">Choose a category:</label>
<div class="col-xs-3">
<asp:DropDownList ID="ddlCategory" runat="server" AutoPostBack="True"
CssClass="form-control" DataSourceID="SqlDataSource1"
DataTextField="LongName" DataValueField="CategoryID"
OnSelectedIndexChanged="Reset"></asp:DropDownList>
<asp:SqlDataSource ID="SqlDataSource1" runat="server"
ConnectionString="<%$ ConnectionStrings:HalloweenConnection %>"
SelectCommand="SELECT [CategoryID], [LongName] FROM [Categories]
ORDER BY [LongName]">
</asp:SqlDataSource>
</div>
<asp:Button ID="btnClear" runat="server" Text="Clear Details"
OnClick="Reset" CssClass="btn" />
</div>
<div class="col-xs-7">
<asp:UpdatePanel ID="pnlProducts" runat="server">
<Triggers>
<asp:AsyncPostBackTrigger ControlID="ddlCategory"
EventName="SelectedIndexChanged" />
</Triggers>
<ContentTemplate>
<asp:GridView ID="grdProducts" runat="server"
DataSourceID="SqlDataSource2" DataKeyNames="ProductID"
CssClass="table table-bordered table-striped table-condensed"
AutoGenerateColumns="false" OnPreRender="GridView_PreRender">
OnSelectedIndexChanged="grdProducts_SelectedIndexChanged"
<Columns>
<asp:CommandField ShowSelectButton="true" SelectText="View">
<ItemStyle CssClass="col-xs-1" /></asp:CommandField>
<asp:BoundField DataField="ProductID" HeaderText="ID"
ReadOnly="True">
<ItemStyle CssClass="col-xs-2" /></asp:BoundField>
...
<asp:BoundField DataField="OnHand" HeaderText="On Hand">
<ItemStyle CssClass="col-xs-2 text-right" />
<HeaderStyle CssClass="text-right" /></asp:BoundField>
</Columns>
<HeaderStyle CssClass="bg-halloween" />
</asp:GridView>
<asp:SqlDataSource ID="SqlDataSource2" runat="server"
ConnectionString="<%$ ConnectionStrings:HalloweenConnection %>"
SelectCommand="SELECT [ProductID], [Name], [UnitPrice], [OnHand]
FROM [Products]
WHERE ([CategoryID] = @CategoryID)
ORDER BY [ProductID]">
<SelectParameters>
<asp:ControlParameter Name="CategoryID" Type="String"
ControlID="ddlCategory" PropertyName="SelectedValue" />
</SelectParameters>
</asp:SqlDataSource>
```

