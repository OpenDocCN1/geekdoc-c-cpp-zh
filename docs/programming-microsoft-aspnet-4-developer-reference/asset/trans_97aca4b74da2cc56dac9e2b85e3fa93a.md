

图 10-3 显示了一个示例页面，允许你选择一些国家/地区名称，并组合一个临时查询来列出来自这些国家/地区的所有客户。

![](img/d5885b58b7e505fdf2c39c12f41dce6f_446_0.png)

## 图 10-3 水平布局的 CheckBoxList 控件示例。

请注意，SelectedXXX 属性对 CheckBoxList 控件的工作方式略有不同。SelectedIndex 属性指示所选项目的最低索引。通过将 SelectedIndex 设置为给定值，你声明不再应选择索引较低的任何项目。因此，控件会自动取消选择所有索引低于 SelectedIndex 新值的项目。同样，SelectedItem 返回第一个所选项目，SelectedValue 返回第一个所选项目的值。

## RadioButtonList 控件

RadioButtonList 控件充当一组单选按钮的父控件。每个子项通过 RadioButton 控件呈现。按设计，RadioButtonList 可以有零个或一个项目被选中。SelectedItem 属性将所选元素作为 ListItem 对象返回。不过，请注意，没有任何东西能保证任何时候只有一个项目被选中。出于此原因，在访问 RadioButtonList 控件的 SelectedItem 时要格外小心——它可能为 null。

```
if (radioButtons.SelectedValue != null)
{
    // Process the selection here
    ...
}
```

该控件支持与 CheckBoxList 控件相同的属性集，并且和它一样，接受一些布局指令。特别是，你可以使用 RepeatLayout 和 RepeatDirection 属性来控制列表的呈现过程。默认情况下，列表项在表格中呈现，这确保了伴随文本的垂直对齐。控制布局的属性是 RepeatLayout。另一种方案是将项目显示为自由 HTML 文本，使用空格和换行来保证某种最小结构。RepeatDirection 是控制项目流动方向的属性（无论是否有表格结构）。可行的值为 Vertical（默认值）和 Horizontal。RepeatColumns 是决定列表应有多少列的属性。默认情况下，值为 0，这意味着所有项目都将显示在单行中，垂直或水平，具体取决于 RepeatDirection 的值。

## ListBox 控件

ListBox 控件表示在可滚动窗口中显示的垂直项目序列。ListBox 控件允许单项或多项选择，并通过常规 Items 集合公开其内容，如下面的代码所示：

```
<asp:ListBox runat="server" id="theListBox"
rows="5" selectionmode="Multiple" />
```

你可以通过 Rows 属性决定控件的高度。高度按行数而非像素或百分比来衡量。在数据绑定方面，ListBox 控件的行为与本章前面讨论的控件类似。

两个属性使该控件与其他列表控件略有不同——Rows 属性表示控件中可见行的数量，SelectionMode 属性决定是可以选择一个还是多个项目。列表框的编程接口还包含我们前面考虑过的一组 SelectedXXX 属性。在这种情况下，它们的工作方式与 CheckBoxList 控件相同——即，它们返回索引最低的所选项目。

> 注意 迄今为止检查的所有列表控件都支持 SelectedIndexChanged 事件，当列表中的选择发生变化且页面回发到服务器时会引发该事件。你可以使用此事件，在每次选择或取消选择控件时执行服务器端代码。

## BulletedList 控件

BulletedList 控件是围绕 <ul> 和 </ul> HTML 标签构建的编程接口，具有项目符号样式、数据绑定和自定义图像支持等额外功能。下面的示例使用自定义项目符号对象：

```
<asp:BulletedList runat="server" BulletStyle="Square">
    <asp:ListItem>asp:ListItem1</asp:ListItem>
    <asp:ListItem>asp:ListItem2</asp:ListItem>
    <asp:ListItem>asp:ListItem3</asp:ListItem>
</asp:BulletedList>
```

项目符号样式让你选择项前元素的样式。你可以使用数字、正方形、圆形以及大写和小写字母。子项可以呈现为纯文本、超链接或按钮。表 10-3 详细介绍了 BulletedList 控件的主要属性。

| 属性 | 说明 |
|---|---|
| AppendDataBoundItems | 指示在添加数据绑定项时，是应保留还是清除静态定义的项 |
| BulletImageUrl | 获取或设置用作项目符号的图像路径 |
| BulletStyle | 确定项目符号的样式 |
| DataMember | 要绑定的 DataSource 中表的名称 |
| DataSource | 填充列表项的数据源 |
| DataSourceID | 提供数据的数据源组件 ID |
| DataTextField | 用于提供列表项文本的数据源字段名称 |
| DataTextFormatString | 用于以视觉方式格式化要显示的列表项的格式字符串 |
| DataValueField | 用于提供列表项值的数据源字段名称 |
| DisplayMode | 确定如何显示项：作为纯文本、链接按钮或超链接 |
| FirstBulletNumber | 获取或设置开始编号的值 |
| Items | 获取列表控件中的项集合 |
| Target | 指示超链接模式下的目标框架 |

BulletedList 控件的项支持多种图形样式——实心圆、空心圆、自定义图像，以及几种编号类型，包括罗马数字编号。初始编号可以通过 FirstBulletNumber 属性以编程方式设置。DisplayMode 属性确定如何显示每个项目符号的内容——纯文本（默认值）、链接按钮或超链接。对于链接按钮，Click 事件在服务器上触发，以便在页面回发时让你处理该事件。对于超链接，浏览器在指定框架中显示目标页面——即 Target 属性。目标 URL 与 DataValueField 指定的字段内容一致。

图 10-4 显示了一个包含 RadioButtonList 和 BulletedList 控件的示例页面。单选按钮列表绑定到系统枚举类型 BulletStyle 的内容，并以可选择的单选按钮形式显示各种项目符号样式。要将枚举类型的内容绑定到数据绑定控件，请执行以下操作：

```
BulletedOptions.DataSource = Enum.GetValues(typeof(BulletStyle));
BulletedOptions.SelectedIndex = 0;
BulletedOptions.DataBind();
```

要检索和设置所选值，请使用以下代码：

```
var style = (BulletStyle) Enum.Parse(typeof(BulletStyle),
    BulletedOptions.SelectedValue);
BulletedList1.BulletStyle = style;
```

![](img/d5885b58b7e505fdf2c39c12f41dce6f_449_0.png)

## 图 10-4 预览 BulletedList 控件样式的示例页面。

## 迭代控件

迭代控件提供一种基于模板的机制来创建自由形式的用户界面。迭代控件获取数据源，循环遍历各项，并将用户定义的 HTML 模板迭代应用于每一行。这种基本行为对所有三个 ASP.NET 迭代器都通用：Repeater、DataList 和 DataGrid。除此之外，迭代控件在布局功能和特性方面彼此不同。

迭代控件与列表控件不同，因为它们具有更大的呈现灵活性。迭代控件允许你将 ASP.NET 模板应用于绑定数据源中的每一行。

另一方面，列表控件为每个数据项提供固定且内置的模板。列表控件在某种程度上可自定义，但除了显示的文本之外，你无法更改任何内容。不支持布局更改。另一方面，使用列表控件比设置迭代控件要容易得多，你稍后就会看到。定义模板需要大量声明性代码，如果以编程方式完成，则需要编写一个实现 ITemplate 接口的类。列表控件只需处理几个数据绑定属性即可。

同时，让我们简要了解每个控件。当它们被正确自定义和配置时，Repeater 和 DataList 控件可以生成任何图形结构——无论是扁平的还是层次结构的。

## Repeater 控件

Repeater 使用用户提供的布局显示数据。它通过为列表中显示的每个项目重复指定的 ASP.NET 模板来工作。Repeater 是一个相当基本的模板化数据绑定控件。它没有内置的布局或样式功能。所有格式和布局信息都必须使用 HTML 文本、CSS 类和 ASP.NET 控件显式声明和编码。

表 10-4 列出了控件公开的主要属性，不包括从基类 WebControl 继承的属性。

## 表 10-4 Repeater 控件的属性

| 属性 | 说明 |
|---|---|
| AlternatingItemTemplate | 用于定义每隔一项如何呈现的模板。 |
| DataMember | 要绑定的 DataSource 中表的名称。 |
| DataSource | 填充列表项的数据源。 |
| DataSourceID | 提供数据的数据源组件 ID。 |
| FooterTemplate | 用于定义页脚如何呈现的模板。 |
| HeaderTemplate | 用于定义页眉如何呈现的模板。 |
| Items | 获取 RepeaterItemCollection 对象——即 RepeaterItem 对象的集合。集合中的每个元素都表示 Repeater 中显示的数据行。 |
| ItemTemplate | 用于定义项如何呈现的模板。 |
| SeparatorTemplate | 用于定义项之间分隔符如何呈现的模板。 |

在大多数情况下，属性是构成控件用户界面的模板元素。Repeater 通过枚举绑定数据源中的所有数据项来填充 Items 集合。对于每个数据绑定项（例如表记录），它会创建一个

