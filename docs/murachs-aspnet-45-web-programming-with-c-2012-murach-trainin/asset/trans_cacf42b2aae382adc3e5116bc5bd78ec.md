

## 如何使用布局模板

图 16-3 显示了为你在图 16-1 中看到的 ListView 控件生成的布局模板。该控件是使用图 16-2 中显示的选项配置的，只是未应用任何格式。这样，你可以专注于布局而非样式。

首先，你应该注意到该模板包含一个有两行的表格。第一行定义了将在列中显示的数据的布局。我稍后会详细说明这一行。第二行定义了分页区域的布局。如果启用了分页，这一行将包含一个 DataPager 控件。但是，在此示例中，未启用分页，因此第二行是空的。

布局模板中的表格的第一行包含一个单列，该列包含另一个表格。请注意，此表格的 ID 属性设置为 itemPlaceholderContainer。这表明该表格将包含一个占位符，用于显示来自数据源的项。虽然此属性不是必需的，但使用“配置 ListView”对话框配置 ListView 控件时，默认会包含它。

内部表格的第一行定义了显示在 ListView 控件顶部的表格标题（th 元素）。然后，第二行标识了应显示来自数据源的数据的位置。为此，此行的 ID 属性设置为 itemPlaceholder。要指定数据的显示方式，请使用 ListView 控件的其他模板。例如，在下一张图中，你将看到基本 Item 模板的代码。

在继续之前，你应该注意到布局模板中的每个元素都有一个设置为 "server" 的 Runat 属性。对于指定 id 属性的 table 和 tr 元素，这是必需的，因为只有服务器控件才能包含此属性。虽然其他元素不需要 Runat 属性，但在配置控件时，默认会添加它。

如果使用前一张图中所示的“配置 ListView”对话框，生成的 ListView 控件始终包含布局模板。但是，如果你要创建简单的布局，应该知道可以省略此模板。例如，假设你想创建一个按以下格式显示的姓名和地址列表：

```
FirstName LastName
Address
City, State ZipCode
```

由于此列表的布局模板将仅包含项占位符，因此可以省略它。此功能是在 ASP.NET 4 中添加的。

你还应该意识到，无法从设计视图修改 ListView 控件的布局模板。相反，你需要在源视图中处理它。但是，如本章后面所述，你可能能够从设计视图处理其他模板，具体取决于你使用的布局。

## 图 16-1 中 ListView 控件的布局模板

```xml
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
                    <tr id="itemPlaceholder" runat="server"></tr>
                </table>
            </td>
        </tr>
    </table>
</LayoutTemplate>
```

### 描述

- 为使用网格布局的 ListView 控件生成的布局模板由一个包含两行一列的表格组成。第一行定义了控件中显示的数据的布局，第二行定义了启用分页时 DataPager 控件的布局。
- 布局模板表格第一行中的列包含另一个有两行的表格。第一行定义了为数据源的列以及控件显示的任何按钮显示的标题。第二行定义了一个占位符，其他模板定义的数据将显示在该位置。
- 默认情况下，用作占位符的控件的 ID 设置为 ItemPlaceholder。如果要使用不同的名称，可以将 ListView 控件的 ItemPlaceholderID 属性设置为要使用的名称。
- 你可以随意修改布局模板。唯一的要求是它必须包含一个在服务器上运行的占位符元素。
- 设计视图不支持显示布局模板。因此，你必须在源视图中处理此模板。

## 如何使用项模板

你使用项模板来定义数据源中的项在 ListView 控件内的显示方式。例如，图 16-4 显示了为图 16-1 中的 ListView 控件生成的项模板。这里首先要注意的是，该模板包含一个单独的 tr 元素。这是必需的，因为布局模板中定义项占位符的元素是一个 tr 元素。然后，在运行时，项模板中的 tr 元素将替换布局模板中的 tr 元素。

默认情况下，具有网格布局的 ListView 控件的项模板包含数据源中每个列的一列。如你所见，每个列的数据都显示在使用 Eval 方法绑定到数据源的标签中。此外，如果为 ListView 控件启用了编辑或删除，则项模板中将包含一个额外的列。该列包含可用于执行编辑和删除操作的“编辑”和“删除”按钮。

除了项模板外，配置 ListView 控件时还会为你生成一个交替项模板。但是，除非你为控件应用样式，否则该模板与项模板相同，因此控件中的每行都具有相同的外观。如果你想让每隔一行具有不同的外观，可以根据需要修改项模板和交替项模板。例如，你可能希望为交替项模板设置背景颜色，使其与项模板的背景颜色不同。

## 图 16-1 中 ListView 控件的项模板

```xml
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

### 描述

- 项模板定义了在 ListView 控件中显示的数据的布局。在运行时，此模板将替换布局模板中的占位符。
- 为具有网格布局的 ListView 控件生成的项模板由一个单行组成，包含数据源中每个列的一列。每个列的数据都显示在使用 Eval 方法绑定到数据源的标签中。
- 如果为 ListView 控件启用了编辑或删除，则项模板中将包含一个包含用于实现这些操作的按钮的额外列。有关详细信息，请参见图 16-11。
- 你可以随意修改项模板以自定义用于显示数据的布局。为此，你需要在源视图中工作，因为项模板无法在设计视图中显示。
- 项模板是唯一必需的模板。但是，如果启用了编辑和插入，则还必须包含 EditItem 和 InsertItem 模板。有关这些模板的详细信息，请参见图 16-12。

