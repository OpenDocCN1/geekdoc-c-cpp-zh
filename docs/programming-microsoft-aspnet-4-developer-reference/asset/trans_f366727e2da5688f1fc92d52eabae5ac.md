

通过 GroupItemCount 属性以声明式或编程方式设置。让我们考虑以下布局和组模板：

```
<LayoutTemplate>
    <table border="1">
        <tr ID="groupPlaceholder" runat="server">
        </tr>
    </table>
</LayoutTemplate>
<GroupTemplate>
    <tr>
        <td ID="itemPlaceholder" runat="server">
        </td>
    </tr>
</GroupTemplate>
```

这表明最终输出将是一个 HTML 表格，每组项创建一行。每个表格行包含的单元格数量等于 GroupItemCount 设置的值。默认值为 1。请注意，在前面的代码片段中，我们使用组和项容器的默认名称，即 groupPlaceholder 和 itemPlaceholder。使用这些名称时，无需在 ListView 标记上设置相应的 GroupPlaceholderID 和 ItemPlaceholderID 属性。以下是平铺布局的顶级标记：

```
<asp:ListView ID="ListView1" runat="server"
    DataSourceID="ObjectDataSource1" GroupItemCount="4">
    ...
</asp:ListView>
```

例如，如果将 GroupItemCount 设置为 4，则每行将有 4 个单元格，直到剩余记录少于 4 条。之后呢？如果绑定记录的数量不是组项计数的完美倍数怎么办？这时就用到了 EmptyItemTemplate 属性：

```
<EmptyItemTemplate>
    <td />
</EmptyItemTemplate>
```

当没有更多数据项可用时，此模板用于完成组。图 11-6 显示了使用 ListView 控件获得的典型平铺输出。

![](img/d5885b58b7e505fdf2c39c12f41dce6f_511_0.png)

图 11-6 使用 ListView 控件构建的四单元格平铺布局。

## 使用组分隔符模板

每组项可以通过 GroupSeparatorTemplate 属性定义的自定义标记块进行分隔。以下是示例：

```
<GroupSeparatorTemplate>
    <tr>
        <td colspan="4">&nbsp;</td>
    </tr>
</GroupSeparatorTemplate>
```

如果将此标记添加到前面的示例中，您将在带有数据绑定单元格的行之间显示一个空行。这是一种垂直间距。

同样可以水平分隔同一表格行中的数据绑定单元格。为此，请改用 ItemSeparatorTemplate 属性。在这两种情况下，您放入的标记必须与为整个 ListView 控件创建的整体标记保持一致。

## 动态修改组项计数

GroupItemCount 属性是可读写的，这意味着您可以根据某些用户操作以编程方式更改每组的大小。以下代码片段显示了与两个 Button 控件的 Click 事件关联的一对事件处理程序：

```
protected void Button1_Click(object sender, EventArgs e)
{
    // There's no upper limit to the value of the property
    ListView1.GroupItemCount += 1;
}
```

```
protected void Button2_Click(object sender, EventArgs e)
{
    // The property can't be 2 or less
    if (ListView1.GroupItemCount < 2)
        ListView1.GroupItemCount = 1;
}
```

GroupItemCount 属性本身不能取小于 1 的任何值，但没有上限。但是，它不应接受大于当前绑定的数据项实际数量的任何值。

当您分配新值时，属性的 set 修饰符会重置内部数据绑定标志并发起新的绑定操作。如果在回发期间更改 GroupItemCount 的值，ListView 控件会自动将更新后的标记呈现回客户端。（参见图 11-7。）

![](img/d5885b58b7e505fdf2c39c12f41dce6f_512_0.png)

![](img/d5885b58b7e505fdf2c39c12f41dce6f_512_1.png)

图 11-7 动态更改 ListView 组的大小。

ListView 控件本机不支持更高级的功能——例如，不均匀的项组，其中项与组的关联基于逻辑条件，而不仅仅由索引决定。在这种情况下，您可能有一个列表，第一组包含名字以 A 开头的客户，第二组包含以 B 开头的客户，依此类推。您需要自己提供此逻辑。让我们接下来看看。

## 数据驱动的组模板

ListView 控件内置的组支持不是数据驱动的。换句话说，布局（组和项）首先被创建，然后绑定到数据。当发生绑定步骤时，组模板不会直接参与，您也不会收到任何事件来告知组已创建或已绑定到其数据。

然而，这并不意味着您的组模板必须具有固定布局，并且无法使用其包含项中的数据动态填充。ListView 的 ItemDataBound 事件是获得如图 11-8 所示输出的关键。

![](img/d5885b58b7e505fdf2c39c12f41dce6f_513_0.png)

图 11-8 每组的标题通过查看绑定内容动态确定。

首先，让我们看看 ListView 控件的整体布局模板：

```
<asp:ListView ID="ListView1" runat="server"
    DataSourceID="ObjectDataSource1"
    GroupItemCount="5"
    OnItemDataBound="ListView1_ItemDataBound">
    <ItemTemplate>
        <li><%# Eval("CompanyName") %></li>
    </ItemTemplate>
```

```
<ItemSeparatorTemplate>
<br />
</ItemSeparatorTemplate>
<LayoutTemplate>
<div id="groupPlaceholder" runat="server">
</div>
</LayoutTemplate>
<GroupTemplate>
<div id="groupHeader">
<asp:Label runat="server" ID="groupHeader" Text="Group" />
<hr />
<div id="itemPlaceholder" runat="server">
</div>
</div>
</GroupTemplate>
</asp:ListView>
```

组模板由一个 Label 控件、随后的 `<hr>` 标记和数据项列表组成。每个绑定项通过 `<li>` 标记表示。让我们看看如何更改每个正在创建的组的 `groupHeader` 控件的 `Text` 属性。以下是 `ItemDataBound` 事件处理程序的结构：

```
private int lastGroup = -1;
protected void ListView1_ItemDataBound(object sender, ListViewItemEventArgs e)
{
    // To assign the group a data-bound title, retrieve the data item first
    if (e.Item.ItemType == ListViewItemType.DataItem)
    {
        var currentItem = (ListViewDataItem) e.Item;
        CustomizeGroupHeader(ListView1, currentItem);
    }
}
```

`ListViewItemEventArgs` 参数包含一个 `Item` 属性，该属性引用正在绑定到数据的项。此项可以是几种类型之一——`InsertItem`、`EmptyItem` 或 `DataItem`。可行值的列表在 `ListViewItemType` 枚举类型中。在此示例中，我们只关心数据项，即显示某些绑定数据的常规项。

要获取绑定到项的实际数据，需要将 `ListView` 项强制转换为 `ListViewDataItem` 类型，从中可以访问许多与数据相关的属性：

```
private void CustomizeGroupHeader(ListView root, ListViewDataItem currentItem)
{
    // The type of the data item depends on the data you bound--in this case,
    // a collection of Customer objects
    var cust = (DAL.Customer) currentItem.DataItem;

    // Get a ListViewContainer object--the container of the group template
    Control container = currentItem.NamingContainer;
    if (container == null)
    return;
}
```

```
// Look up for a particular control in the group template--the Label
Label groupHeader = (Label)container.FindControl("groupHeader");
if (groupHeader == null)
    return;

// Figure out the 0-based index of current group. Note that the display index
// refers to the index of the item being bound, not the group
int groupIndex = currentItem.DisplayIndex / root.GroupItemCount;
if (groupIndex != lastGroup)
{
    // This is a new group
    lastGroup = groupIndex;

    // Update the UI
    groupHeader.Text = String.Format("Group {0} starting with <b>{1}</b>",
        groupIndex + 1,
        cust.CompanyName.Substring(0, 1).ToUpper());
}
}
```

首先，获取项的命名容器的引用。此容器是组模板的包装器控件。通过使用 FindControl 方法，您可以访问组模板中的 Label 控件。最后一步涉及确定 Label 控件 Text 属性的值。

如前所述，ListView 控件不提供任何关于组的现成信息。因此，您不知道当前组的索引。DisplayIndex 属性仅告诉您正在处理的项的索引。因为每组的大小是固定的——并且基于 GroupItemCount 属性——您可以轻松获取当前组的基于 0 的索引。您在全局变量中跟踪当前组的索引，并且每当找到新组时，都会更新标题。

## 设置列表样式

与其他视图控件不同，ListView 控件不具备通常的长长的样式属性列表，例如 HeaderStyle、ItemStyle、SelectedItemStyle 等等。经过几年的行业使用，Microsoft 降低了样式属性及其作用的重要性。今天，正如 ListView 控件所证明的那样，在 ASP.NET 中，CSS 样式正在成为修改标记外观最有效、最高效的方式。

## 样式属性

ASP.NET 控件允许您以两种非排他性的方式设置样式属性——使用 CssClass 属性和使用样式属性。CssClass 属性获取 CSS 类的名称，并将其传递给为控件生成的根 HTML 标记的 class 属性。不过，ASP.NET 控件通常会生成复杂的标记，其中多个 HTML 标记一起呈现，但仍需要以不同的方式进行样式设置。尽管这远非

