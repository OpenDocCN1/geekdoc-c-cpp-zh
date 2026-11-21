

## 如何使用列表项集合的成员

图 6-12 介绍了用于处理列表项对象集合的一些常用成员。例如，要获取特定索引处的项，可以使用索引器。要获取集合中项的数量，可以使用 Count 属性。

本摘要中你最可能使用的方法是 Add 方法。它将一项添加到集合的末尾。本图中的示例展示了使用此方法的两种不同方式。

第一个示例展示了第 2 章 Future Value 应用程序中使用的 for 循环，用于将 50 到 500 的值加载到下拉列表中。在此处，Add 方法用于添加带有指定字符串值的项。以这种方式编写 Add 方法时，你指定的值会同时分配给项的 Text 和 Value 属性。

但是，如果要为项的 Text 和 Value 属性分配不同的值，则使用第二个示例中的技术。在此处，使用两个字符串值创建一个新的列表项对象。第一个字符串存储在 Text 属性中，第二个字符串存储在 Value 属性中。然后，使用 Add 方法将新项添加到下拉列表的列表项集合中。

请注意，在这两个示例中，Items 属性用于引用控件的列表项对象集合。你也可以使用控件的 SelectedIndex 属性来引用特定索引处的项。例如，可以使用类似下面的语句从下拉列表中删除选定的项：

```
ddlDay.Items.RemoveAt(ddlDay.SelectedIndex);
```

## 列表控件的常用属性

| 属性 | 说明 |
|---|---|
| Items | 表示控件中项的 ListItem 对象的集合。此属性返回一个 ListItemCollection 对象。 |

## ListItemCollection 对象的常用成员

| 属性 | 说明 |
|---|---|
| Count | 集合中的项数。 |

| 索引器 | 说明 |
|---|---|
| [integer] | 表示指定索引处的项的 ListItem 对象。 |

| 方法 | 说明 |
|---|---|
| Add(string) | 将新项添加到集合的末尾，并将字符串值分配给项的 Text 和 Value 属性。 |
| Add(ListItem) | 将指定的列表项添加到集合的末尾。 |
| Insert(integer, string) | 在集合的指定索引位置插入一项，并将指定的字符串值分配给项的 Text 属性。 |
| Insert(integer, ListItem) | 在集合的指定索引处插入指定的列表项。 |
| Remove(string) | 删除 Value 属性等于指定字符串的项。 |
| Remove(ListItem) | 从集合中删除指定的列表项。 |
| RemoveAt(integer) | 从集合中删除指定索引处的项。 |
| Clear() | 从集合中删除所有项。 |

## 使用字符串将项加载到下拉列表中的 C# 代码

```
for (int i = 50; i <= 500; i += 50)
{
    ddlMonthlyInvestment.Items.Add(i.ToString());
}
```

## 使用 ListItem 对象将项加载到下拉列表中的 C# 代码

```
ddlDay.Items.Add(new ListItem("Sunday", "1"));
ddlDay.Items.Add(new ListItem("Monday", "2"));
ddlDay.Items.Add(new ListItem("Tuesday", "3"));
```

## 说明

- ListItemCollection 对象是 ListItem 对象的集合。每个 ListItem 对象表示列表中的一项。
- ListItemCollection 对象中的项从 0 开始编号。
- 使用字符串将项加载到列表框时，列表项的 Text 和 Value 属性都设置为你指定的字符串值。
- 要将列表项的 Text 和 Value 属性设置为不同的值，必须创建一个列表项对象，然后将该项添加到集合中。

## 如何使用复选框列表和单选按钮列表

本章前面，你学习了如何使用单选按钮和复选框。但 ASP.NET 还提供了复选框列表和单选按钮列表，你可以使用它们来创建复选框和单选按钮的列表。如图 6-13 所示，这些控件的工作方式与其他列表控件相同。

在本图中复选框列表和单选按钮列表的 aspx 代码中，你可以看到 ListItem 对象。在向窗体添加复选框列表或单选按钮列表后，可以使用集合编辑器添加这些对象。与复选框和单选按钮一样，复选框列表中可以选中多个项，但单选按钮列表中只能选中一个项。你也可以使用 SelectedValue 属性来获取或设置单选按钮列表中选定项的值，但请注意，在第二个示例中，此代码对于单选按钮列表来说比使用一组单选按钮时更简单。

与列表框一样，你可以在复选框列表中选中多个项。因此，你通常会使用项的 Selected 属性来确定列表中的某项是否被选中。本图中的第一个示例对此进行了说明。在此处，使用复选框列表的 Items 属性来获取索引 0 处的项。然后，使用该项的 Selected 属性来确定该项是否被选中。请注意，使用复选框列表时，不能按名称引用单个复选框。

要设置单选按钮或复选框列表中项的布局，请使用本图中显示的属性。RepeatLayout 属性决定 ASP.NET 如何对齐列表中的按钮或复选框。默认情况下，ASP.NET 使用表格，并在表格的行和列中为框或按钮生成 input 和 label 元素。

同样，RepeatDirection 属性决定控件是水平列出还是垂直列出。RepeatColumns 属性指定单选按钮或复选框列表中的列数。如果你尝试这些属性，应该能让框和按钮按你想要的方式对齐。而且，这比使用 CSS 对齐不在列表中的复选框和单选按钮要容易得多。

## 如何使用项目符号列表

BulletedList 控件允许你创建项目符号列表或编号列表。它的工作方式与其他列表控件相同，但具有不同的属性。例如，BulletStyle 属性决定列表是项目符号列表还是编号列表，而 BulletImageUrl、FirstBulletNumber 和 DisplayMode 属性提供其他格式详细信息。如果你尝试这些属性，应该能得到想要的结果。但是，除非你打算在代码中处理列表中的项，否则应使用 HTML ul 或 ol 标签，而不是此服务器控件。

## 用于格式化单选按钮和复选框列表的属性

| 属性 | 说明 |
|---|---|
| RepeatLayout | 指定 ASP.NET 在呈现控件时是否应使用表格（Table）、无序列表（UnorderedList）、有序列表（OrderedList）或正常 HTML 流（Flow）来格式化列表。默认值为 Table。 |
| RepeatDirection | 指定应重复控件的方向。可用值为 Horizontal 和 Vertical。默认值为 Vertical。 |
| RepeatColumns | 指定控件的列数。默认值为 0。 |

## 浏览器中的复选框列表和单选按钮列表

![](img/5cb033197cf93d63092d2de16fc45438_250_0.png)

## 复选框列表的 aspx 代码

```
Please let me know about:
<asp:CheckBoxList ID="cblAbout" runat="server" RepeatDirection="Horizontal">
    <asp:ListItem Value="New" Selected="True">New products</asp:ListItem>
    <asp:ListItem Value="Special">Special offers</asp:ListItem>
    <asp:ListItem Value="Revisions">New editions</asp:ListItem>
</asp:CheckBoxList>
```

## 检查复选框列表中第一项是否被选中的语句

```
if (cblAbout.Items[0].Selected) { /* do something */ }
```

## 单选按钮列表的 aspx 代码

```
Please contact me via:
<asp:RadioButtonList ID="rblContactVia" runat="server">
    <asp:ListItem Selected="True">Twitter</asp:ListItem>
    <asp:ListItem>Facebook</asp:ListItem>
</asp:RadioButtonList>
```

## 获取单选按钮列表中选定项值的语句

```
customer.ContactVia = rblContactVia.SelectedValue;
```

## 说明

- 单选按钮列表呈现一组互斥选项。
- 复选框列表呈现一组独立选项。
- 这些控件包含一个 ListItem 对象集合，你通过控件的 Items 属性引用该集合。它们还具有 SelectedItem、SelectedIndex 和 SelectedValue 属性。

