

## 图 16-1 中 ListView 控件的布局模板

```
<LayoutTemplate>
    <table runat="server">
        <tr runat="server">
            <td runat="server">
                <table id="itemPlaceholderContainer" runat="server"
                    border="0" style="">
                    <tr runat="server" style="">
                        <th runat="server"></th>
                        <th runat="server">CategoryID</th>
                        <th runat="server">ShortName</th>
                        <th runat="server">LongName</th>
                    </tr>
                    <tr id="itemPlaceholder" runat="server">
                    </tr>
                </table>
            </td>
        </tr>
        <tr runat="server">
            <td runat="server" style="">
            </td>
        </tr>
    </table>
</LayoutTemplate>
```

## 描述

- 为使用网格布局的 ListView 控件生成的布局模板包含一个具有两行一列的表。第一行定义控件中显示的数据的布局，第二行定义启用分页时 DataPager 控件的布局。
- 布局模板表格第一行中的列包含另一个具有两行的表。第一行定义数据源列的标题以及控件显示的任何按钮的标题。第二行定义一个占位符，其他模板定义的数据将在其中显示。
- 默认情况下，用作占位符的控件的 ID 设置为 itemPlaceholder。如果要使用不同的名称，可以将 ListView 控件的 ItemPlaceholderID 属性设置为要使用的名称。
- 可以随意修改布局模板。唯一的要求是它必须包含一个在服务器上运行的占位符元素。
- 设计视图不支持显示布局模板。因此，必须在源视图中处理此模板。

## 如何使用项模板

使用项模板来定义数据源中的项目在 ListView 控件内的显示方式。例如，图 16-4 显示了为图 16-1 中的 ListView 控件生成的项模板。这里首先要注意的是，此模板包含一个单独的 tr 元素。这是必要的，因为布局模板中定义项占位符的元素是一个 tr 元素。然后，在运行时，项模板中的 tr 元素将替换布局模板中的 tr 元素。

默认情况下，具有网格布局的 ListView 控件的项模板为数据源中的每个列包含一个列。如您所见，每个列的数据都显示在使用 Eval 方法绑定到数据源的标签中。此外，如果为 ListView 控件启用了编辑或删除，则项模板中包含一个额外的列。此列包含可用于执行编辑和删除操作的编辑和删除按钮。

除了项模板外，配置 ListView 控件时还会为您生成交替项模板。但是，除非您为控件应用样式，否则此模板与项模板相同，因此控件中的每一行都具有相同的外观。如果希望每隔一行具有不同的外观，可以根据需要修改项模板和交替项模板。例如，您可能希望为交替项模板设置背景颜色，使其与项模板的背景颜色不同。但是请注意，在某些情况下，也可以使用 Bootstrap table-striped 类来实现此目的。您将在本章末尾的练习中看到示例。

## 图 16-1 中 ListView 控件的项模板

```
<ItemTemplate>
    <tr style="">
        <td>
            <asp:Button ID="DeleteButton" runat="server"
                CommandName="Delete" Text="Delete" />
            <asp:Button ID="EditButton" runat="server"
                CommandName="Edit" Text="Edit" />
        </td>
        <td>
            <asp:Label ID="CategoryIDLabel" runat="server"
                Text='<%# Eval("CategoryID") %>' />
        </td>
        <td>
            <asp:Label ID="ShortNameLabel" runat="server"
                Text='<%# Eval("ShortName") %>' />
        </td>
        <td>
            <asp:Label ID="LongNameLabel" runat="server"
                Text='<%# Eval("LongName") %>' />
        </td>
    </tr>
</ItemTemplate>
```

## 描述

- 项模板定义 ListView 控件中显示的数据的布局。在运行时，此模板将替换布局模板中的占位符。
- 为具有网格布局的 ListView 控件生成的项模板由一个单行组成，数据源中的每个列包含一个列。每个列的数据都显示在使用 Eval 方法绑定到数据源的标签中。
- 如果为 ListView 控件启用了编辑或删除，则项模板中包含一个额外的列，该列包含用于实现这些操作的按钮。有关详细信息，请参见图 16-11。
- 可以随意修改项模板以自定义用于显示数据的布局。为此，请在源视图中工作，因为项模板无法在设计视图中显示。
- 项模板是唯一必需的模板。但是，如果启用了编辑和插入，还必须包含编辑项模板和插入项模板。有关这些模板的详细信息，请参见图 16-12。

## 如何提供排序

图 16-5 显示如何为 ListView 控件提供排序。为此，您要为要排序的每个列在布局模板中添加一个按钮。例如，此图中的 ListView 控件通过在前三个列的列标题中使用链接按钮来提供排序。

要指示按钮应用于排序，请将按钮的 CommandName 属性设置为 Sort。然后，将按钮的 CommandArgument 属性设置为要排序的数据源中的列名。例如，如果用户单击此处显示的 ListView 控件中的“产品 ID”按钮，则产品将按 ProductID 列排序。同样，如果用户单击“名称”按钮，则产品将按 Name 列排序。

还可以按数据源中的两个或多个列排序。为此，请用逗号分隔列名。您可以在此图的类别列链接按钮中看到此工作原理。如果单击此按钮，产品将在 CategoryID 列内按 Name 列排序。

顺便说一句，ListView 控件使用的排序顺序与 GridView 控件使用的顺序相同。也就是说，第一次单击排序按钮时，列按升序排序。第二次单击按钮时，列按降序排序。如果排序按钮按两个或多个列排序，则只有最后一个列在升序和降序之间切换。其他列始终按升序排序。

同样，与 GridView 控件一样，ListView 控件并不实际执行排序。相反，它依赖于基础数据源来对数据进行排序。因此，只有当数据源的 DataSourceMode 属性设置为 DataSet 时，排序才会起作用。

## 提供排序的 ListView 控件

| 产品 ID | 名称 | 类别 | 单价 | 库存 |
|---|---|---|---|---|
| pow01 | Austin Powers | 服装 | $79.99 | 25 |
| frank01 | Frankenstein | 服装 | $39.99 | 100 |
| hippie01 | Hippie | 服装 | $79.99 | 40 |
| jar01 | JarJar | 服装 | $59.99 | 25 |
| martian01 | Martian | 服装 | $69.99 | 100 |
| super01 | Superman | 服装 | $39.99 | 100 |
| bl01 | Black Light | 特效 | $19.99 | 200 |
| fogj01 | Fog Juice (1qt) | 特效 | $9.99 | 500 |
| fog01 | Fog Machine | 特效 | $34.99 | 100 |
| str01 | Mini-strobe | 特效 | $13.99 | 200 |

## ListView 控件的布局模板

```
<LayoutTemplate>
    <table class="col-xs-12 table-responsive">
        <tr><td><table id="itemPlaceholderContainer"
            class="table table-bordered table-condensed">
            <thead>
                <tr style="">
                    <th><asp:LinkButton ID="LinkButton1" runat="server"
                        CommandName="Sort" CommandArgument="ProductID">
                        Product ID</asp:LinkButton></th>
                    <th><asp:LinkButton ID="LinkButton2" runat="server"
                        CommandName="Sort" CommandArgument="Name">
                        Name</asp:LinkButton></th>
                    <th><asp:LinkButton ID="LinkButton3" runat="server"
                        CommandName="Sort"
                        CommandArgument="CategoryID, Name">
                        Category</asp:LinkButton></th>
                    <th class="text-right">Unit Price</th>
                    <th class="text-right">On Hand</th>
                </tr>
            </thead>
            <tbody>
                <tr runat="server" id="itemPlaceholder"></tr>
            </tbody>
        </table></td></tr>
    </table>
</LayoutTemplate>
```

## 描述

- 要对 ListView 控件中的数据进行排序，请在布局模板中添加一个按钮，将按钮的 CommandName 属性设置为 Sort，并将其 CommandArgument 属性设置为要排序的列名。要按两个或多个列排序，请用逗号分隔列名。
- 要使排序起作用，数据源的 DataSourceMode 属性必须设置为 DataSet，默认情况下即为如此。

