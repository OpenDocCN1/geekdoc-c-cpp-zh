

## 如何提供排序功能

图 16-5 显示了如何为 ListView 控件提供排序功能。为此，您要在要按其排序的每个列的布局模板中添加一个按钮。例如，此图中的 ListView 控件通过在前三个列的列标题中使用链接按钮来提供排序功能。

要指示按钮应用于排序，请将按钮的 CommandName 属性设置为 Sort。然后，将按钮的 CommandArgument 属性设置为要按其排序的数据源中的列名。例如，如果用户单击此处显示的 ListView 控件中的 Product ID 按钮，则产品将按 ProductID 列排序。同样，如果用户单击 Name 按钮，则产品将按 Name 列排序。

您还可以按数据源中的两个或多个列排序。为此，请用逗号分隔列名。您可以在此图中查看 Category 列的链接按钮的工作原理。如果单击此按钮，产品将在 CategoryID 列内按 Name 列排序。

顺便说一句，ListView 控件使用的排序序列与 GridView 控件使用的序列相同。也就是说，第一次单击排序按钮时，列按升序排序。第二次单击按钮时，列按降序排序。如果排序按钮按两个或多个列排序，则只有最后一个列在升序和降序序列之间切换。其他列始终按升序排序。

与 GridView 控件一样，ListView 控件实际上并不执行排序。相反，它依赖于底层数据源来对数据进行排序。因此，只有当数据源的 DataSourceMode 属性设置为 DataSet 时，排序才会起作用。

## 提供排序功能的 ListView 控件

| 产品 ID | 名称 | 类别 | 单价 | 库存 |
| :--- | :--- | :--- | :--- | :--- |
| pow01 | Austin Powers | costumes | $79.99 | 25 |
| frank01 | Frankenstein | costumes | $39.99 | 100 |
| hippie01 | Hippie | costumes | $79.99 | 40 |
| jar01 | JarJar | costumes | $59.99 | 25 |
| martian01 | Martian | costumes | $69.99 | 100 |
| super01 | Superman | costumes | $39.99 | 100 |
| bl01 | Black Light | fx | $19.99 | 200 |
| fog01 | Fog Juice (1qt) | fx | $9.99 | 500 |
| fog01 | Fog Machine | fx | $34.99 | 100 |
| stro01 | Mini-strobe | fx | $13.99 | 200 |
| skullfog01 | Skull Fogger | fx | $39.95 | 50 |
| tlm01 | T&L Machine | fx | $99.99 | 10 |

## ListView 控件的布局模板

```
<LayoutTemplate>
    <table id="itemPlaceholderContainer" runat="server"
        border="1" cellSpacing="0" cellPadding="7">
        <tr id="th" runat="server">
            <th runat="server" class="left">
                <asp:LinkButton ID="LinkButton1" runat="server"
                    CommandName="Sort" CommandArgument="ProductID">
                    Product ID</asp:LinkButton></th>
            <th runat="server" class="left">
                <asp:LinkButton ID="LinkButton2" runat="server"
                    CommandName="Sort" CommandArgument="Name">
                    Name</asp:LinkButton></th>
            <th runat="server" class="left">
                <asp:LinkButton ID="LinkButton3" runat="server"
                    CommandName="Sort" CommandArgument="CategoryID, Name">
                    Category</asp:LinkButton></th>
            <th runat="server" class="right">Unit Price</th>
            <th runat="server" class="right">On Hand</th>
        </tr>
        <tr id="itemPlaceholder" runat="server">
        </tr>
    </table>
</LayoutTemplate>
```

## 说明

- 要对 ListView 控件中的数据进行排序，请在布局模板中添加一个按钮，将按钮的 CommandName 属性设置为 Sort，并将其 CommandArgument 属性设置为要排序的列名。要按两个或多个列排序，请用逗号分隔列名。
- 要使排序起作用，数据源的 DataSourceMode 属性必须设置为 DataSet。

## 如何提供分页功能

要为 ListView 控件提供分页功能，请使用 DataPager 控件。图 16-6 介绍了使用此控件的基本技能。创建此控件的最简单方法是从“配置 ListView”对话框中选择“启用分页”选项。这样做后，将出现一个下拉列表，让您选择是要添加上一页/下一页分页器还是数字分页器。

此图顶部的 ListView 控件显示默认的上一页/下一页分页器，第一个代码示例显示了此分页器的 aspx 代码。请注意，DataPager 控件包含一个 Fields 元素。该元素可以包含一个或多个 NextPreviousPagerField 或 NumericPagerField 控件。在此示例中，Fields 元素包含一个 NextPreviousPagerField 控件。您将在下一个图中了解可以对此控件编码的更多属性。

此图中的第二个分页器是一个简单的数字分页器。在此分页器的 aspx 代码中，您可以看到 PageSize 属性设置为 4，因此每页仅显示四个项目。然后，分页器包含一个不带任何属性的 NumericPagerField 控件。因此，将使用此控件的默认设置。这意味着最多显示五个页码按钮，如果还有其他页面，则会显示一个省略号按钮 (...)。

## 使用上一页/下一页分页器的 ListView 控件

| 产品 ID | 名称 | 类别 | 单价 | 库存 |
| :--- | :--- | :--- | :--- | :--- |
| Hippoie1 | Hippoie | costumes | $79.99 | 40 |
| jar01 | JarJar | costumes | $59.99 | 25 |
| martian01 | Martian | costumes | $69.99 | 100 |
| mummy01 | Mummy | masks | $39.99 | 30 |
| pow01 | Austin Powers | costumes | $79.99 | 25 |
| rat01 | Ugly Rat | props | $14.99 | 75 |
| rat02 | Uglier Rat | props | $19.99 | 50 |
| skel01 | Life-size Skeleton | props | $14.95 | 10 |
| skullfog01 | Skull Fogger | fx | $39.95 | 50 |
| stro01 | Mini-strobe | fx | $13.99 | 200 |
| | | | | |
| | 首页 | 上一页 | 下一页 | 末页 |

## 上一页/下一页分页器的 aspx 代码

```
<asp:DataPager ID="DataPager1" runat="server">
    <Fields>
        <asp:NextPreviousPagerField ButtonType="Button"
            ShowFirstPageButton="True"
            ShowLastPageButton="True" />
    </Fields>
</asp:DataPager>
```

## 数字分页器

![](img/5851b0288f4f8850a77a096ee3768af3_554_0.png)

## 数字分页器的 aspx 代码

```
<asp:DataPager ID="DataPager1" runat="server" PageSize="4">
    <Fields>
        <asp:NumericPagerField />
    </Fields>
</asp:DataPager>
```

## 说明

- 要为 ListView 控件提供分页功能，请使用 DataPager 控件。要将 DataPager 控件添加到 ListView 控件，可以在“配置 ListView”对话框中选择“启用分页”选项，然后从显示的下拉列表中选择“上一页/下一页分页器”或“数字分页器”。
- DataPager 控件包含一个 Fields 元素，该元素可以包含两种类型的分页控件。NextPreviousPagerField 控件可以显示首页、上一页、下一页和末页按钮。NumericPagerField 控件可以显示页码，如果还有其他页面，还可以显示省略号按钮。
- 您可以通过向 DataPager 控件添加两个或多个分页控件来自定义其外观。有关更多信息，请参见图 16-7。
- 您还可以通过从工具箱拖动 DataPager 控件来创建它。但是，这样做时，您需要手动添加 Fields 元素和分页控件。

## 如何自定义分页

图 16-7 显示了如何自定义 DataPager 控件。为此，请使用此图中显示的 DataPager 控件以及 NextPreviousPagerField 和 NumericPagerField 控件的属性。例如，要更改每页显示的项目数，请设置 DataPager 控件的 PageSize 属性。

由于 DataPager 是一个独立控件，您不必将其放在 ListView 控件内部。相反，您可以将其放置在页面上的任何位置。但是，如果这样做，则需要设置该控件的 PagedControlID 属性。此属性标识其提供分页功能的 ListView 控件。

顺便说一句，DataPager 控件只能与实现 IPageableItemContainer 接口的控件一起使用。目前，ListView 控件是唯一满足该条件的控件。但是，未来我预计其他数据绑定控件将实现此接口，以便其分页可以从控件外部进行。

此图中显示的 NextPreviousPagerField 控件的属性确定分页器中使用的按钮类型以及显示哪些按钮。默认设置是显示上一页和下一页链接按钮。同样，NumericPagerField 控件的属性确定使用的按钮类型以及显示的按钮数量。默认设置是显示最多五个链接按钮。

此图中的代码示例显示了一个自定义 DataPager 控件，它使用两个上一页/下一页分页器和一个数字分页器。此代码下方显示了生成的控件。这应该能帮助您开始了解 DataPager 控件提供的灵活性。

