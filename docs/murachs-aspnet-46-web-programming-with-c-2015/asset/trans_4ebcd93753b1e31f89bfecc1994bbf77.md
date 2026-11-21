

## 显示所选产品数据的 DetailsView 控件

![](img/5cb033197cf93d63092d2de16fc45438_550_0.png)

## 上面所示 DetailsView 控件的 aspx 代码

```xml
<asp:DetailsView ID="DetailsView1" runat="server" AutoGenerateRows="False"
 DataKeyNames="ProductID" DataSourceID="SqlDataSource2" Width="450px">
 <Fields>
  <asp:BoundField DataField="ProductID" HeaderText="ProductID"
   ReadOnly="True">
   <HeaderStyle Width="125px" />
   </asp:BoundField>
  <asp:BoundField DataField="Name" HeaderText="Name" />
  <asp:BoundField DataField="ShortDescription"
   HeaderText="ShortDescription" />
  <asp:BoundField DataField="LongDescription"
   HeaderText="LongDescription" />
  <asp:BoundField DataField="CategoryID" HeaderText="CategoryID" />
  <asp:BoundField DataField="ImageFile" HeaderText="ImageFile" />
  <asp:BoundField DataField="UnitPrice" HeaderText="UnitPrice" />
  <asp:BoundField DataField="OnHand" HeaderText="OnHand" />
 </Fields>
</asp:DetailsView>
```

## DetailsView 控件的三种模式

| 模式 | 说明 |
|---|---|
| ReadOnly | 用于显示数据源中的一个项。 |
| Edit | 用于编辑数据源中的一个项。 |
| Insert | 用于向数据源中插入新项。 |

## 说明

- DetailsView 控件显示数据源中单行的数据。它通常与用于选择要显示项的下拉列表或 GridView 控件配合使用。
- DetailsView 元素包含一个 Fields 元素，该元素为从数据源检索的每个字段包含一个 BoundField 元素。
- 可以通过 DetailsView 控件的智能标记菜单中选择“编辑字段”来编辑字段集合。

## DetailsView 控件的属性和子元素

图 15-2 中的表格列出了可用于声明 DetailsView 控件的属性和子元素。第一个表列出了您最可能用于此控件的属性。可以使用 DataKeyNames 属性列出数据源的主键字段名称。如果希望 DetailsView 控件自动生成数据字段，可以将 AutoGenerateRows 属性设置为 True。然后，您需要删除创建 DetailsView 控件时添加的 Fields 元素。

顺便说一句，可以在 DetailsView 元素上使用许多其他属性来指定控件的布局和格式。例如，可以包含 Height、Width、BackColor 和 ForeColor 等属性。要查看所有可用属性，可以使用 HTML 编辑器的 IntelliSense 功能。

本图中的第二个表列出了可在 DetailsView 元素的开始标记和结束标记之间使用的子元素。这些元素中的大多数提供样式和模板，用于控制 DetailsView 控件不同部分的格式和内容。与 DataList 和 GridView 控件一样，DetailsView 控件呈现为表格。但是，由于生成的代码可能很复杂，因此最好使用 Style 元素来格式化控件，而不是使用 CSS 来格式化呈现的表格。例外情况是如果您使用 Bootstrap。那么，可以使用 Bootstrap 表格类为呈现的表格提供基本格式。还可以将一些其他 Bootstrap 类与 Style 元素一起使用。

Fields 元素可以包含本图第三个表中列出的任何子元素。这些元素描述了 DetailsView 控件显示的各个字段。虽然本图未显示，但这些子元素本身可以包含子元素来指定格式。例如，可以将 HeaderStyle 和 ItemStyle 作为 BoundField 元素的子元素，以控制绑定字段的标题和项部分的格式。同样，可以使用 HTML 编辑器的 IntelliSense 功能来查看可用的子元素及其支持的属性。

请注意，当 Visual Studio 为 DetailsView 控件生成 BoundField 元素时，它会像为 GridView 控件一样包含 SortExpression 属性。但是，由于 DetailsView 控件不支持排序，如果希望简化 aspx 代码，可以删除此属性。

## 如何定义 DetailsView 控件中的字段

与创建 GridView 控件一样，创建 DetailsView 控件时，数据源中的每个列都会创建一个 BoundField 元素。然后，可以使用在第 14 章图 14-2 中看到的 Fields 对话框处理这些字段或创建其他字段。要显示此对话框，请从控件的智能标记菜单中选择“编辑字段”命令。也可以使用 HTML 编辑器手动创建这些字段。或者，可以使用本章后面描述的“添加字段”对话框。

## DetailsView 控件属性

| 属性 | 说明 |
| :--- | :--- |
| DataSourceID | 要绑定到 DetailsView 控件的数据源的 ID。 |
| DataKeyNames | 构成数据源主键的字段名称列表。 |
| AutoGenerateRows | 如果为 True，则为数据源中的每个字段自动生成一行。如果为 False，则必须在 Fields 元素中定义行。 |
| DefaultMode | 设置 DetailsView 控件的初始模式。有效选项为 Edit、Insert 或 ReadOnly。 |
| AllowPaging | 设置为 True 以允许分页。 |

## DetailsView 子元素

| 元素 | 说明 |
| :--- | :--- |
| Fields | DetailsView 控件显示的字段。 |
| RowStyle | ReadOnly 模式下用于数据行的样式。 |
| AlternatingRowStyle | 用于交替行的样式。 |
| EditRowStyle | Edit 模式下用于数据行的样式。 |
| InsertRowStyle | Insert 模式下用于数据行的样式。 |
| CommandRowStyle | 用于命令行的样式。 |
| EmptyDataRowStyle | 数据源为空时用于数据行的样式。 |
| EmptyDataTemplate | 数据源为空时使用的模板。 |
| HeaderStyle | 用于标题行的样式。 |
| HeaderTemplate | 用于标题行的模板。 |
| FooterStyle | 用于页脚行的样式。 |
| FooterTemplate | 用于页脚行的模板。 |
| PagerSettings | 用于控制分页行的设置。 |
| PagerStyle | 用于分页行的样式。 |
| PagerTemplate | 用于分页行的模板。 |

## Fields 子元素

| 元素 | 说明 |
| :--- | :--- |
| asp:BoundField | 绑定到数据源列的字段。 |
| asp:ButtonField | 显示按钮的字段。 |
| asp:CheckBoxField | 显示复选框的字段。 |
| asp:CommandField | 包含命令按钮的字段。 |
| asp:HyperlinkField | 显示超链接的字段。 |
| asp:ImageField | 显示图像的字段。 |
| asp:TemplateField | 带有自定义内容的列。 |

## 如何启用分页

与 GridView 控件一样，DetailsView 控件支持分页。如图 15-3 所示，当将 AllowPaging 属性设置为 True 时，DetailsView 控件底部会显示一行分页控件。然后，可以通过包含 PagerSettings 元素来指定分页模式，并可以包含 PagerStyle 和 PagerTemplate 元素来指定分页控件的格式和内容。

请注意，本图中的代码示例使用 Bootstrap 表格类来格式化 ASP.NET 为 DetailsView 控件呈现的表格。此外，还使用 Bootstrap 列类来指定标题部分的宽度。不幸的是，使用此类列类时，必须为每个绑定字段编写 HeaderStyle 元素。但是，除非不希望项部分占据行宽的其余部分，否则无需编写 ItemStyle 元素。

如果与 DetailsView 控件关联的数据源包含几十个以上的项，则分页不是提供导航的实用方法。在大多数情况下，DetailsView 控件会与用于选择要显示项的列表控件相关联。您将在下一个图中学习如何创建以这种方式工作的页面。

