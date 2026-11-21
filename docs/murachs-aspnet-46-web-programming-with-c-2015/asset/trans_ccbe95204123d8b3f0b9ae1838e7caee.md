

## 用于复选框和单选按钮的常见 CSS 类

| 类 | 描述 |
|---|---|
| checkbox | 为复选框元素提供默认样式和填充。 |
| checkbox-inline | 使一系列复选框元素显示在同一行上。 |
| radio | 为单选按钮元素提供默认样式和填充。 |
| radio-inline | 使一系列单选按钮元素显示在同一行上。 |
| disabled | 为关联标签提供“不允许”光标。 |

## 带有默认样式和“不允许”光标的 CheckBox 控件

![](img/5cb033197cf93d63092d2de16fc45438_362_0.png)

```html
<div class="checkbox">
    <label><asp:CheckBox ID="chkOvernight" runat="server" Checked="True" />
    Overnight</label>
</div>
<div class="checkbox disabled">
    <label><asp:CheckBox ID="chkWrap" runat="server" Enabled="False" />
    Gift wrap</label>
</div>
```

## 样式设置为内联显示的 RadioButton 控件

![](img/5cb033197cf93d63092d2de16fc45438_362_1.png)

```html
<label class="radio-inline">
    <asp:RadioButton ID="rdoGround" runat="server" GroupName="Shipping" />
    Ground</label>
<label class="radio-inline">
    <asp:RadioButton ID="rdo2Day" runat="server" GroupName="Shipping" />
    2nd Day</label>
<label class="radio-inline disabled">
    <asp:RadioButton ID="rdoOvernight" runat="server" GroupName="Shipping"
    Enabled="False" />Overnight</label>
```

## 带有默认样式的 CheckBoxList 控件

![](img/5cb033197cf93d63092d2de16fc45438_362_2.png)

```html
<asp:CheckBoxList ID="cblOptions" runat="server" CssClass="checkbox"
    RepeatLayout="UnorderedList">
    <asp:ListItem Selected="True">Overnight</asp:ListItem>
    <asp:ListItem Enabled="False">Gift wrap</asp:ListItem>
</asp:CheckBoxList>
```

## 说明

- Bootstrap 的复选框和单选按钮类可让你控制这些项目以及复选框或单选按钮列表中项目的外观。
- 使用 Bootstrap 为 CheckBoxList 和 RadioButtonList 控件设置样式可能更困难。

## 如何使用图像的 CSS 类

图 10-3 中的第一个表显示了一些用于处理图像的 Bootstrap CSS 类。然后，该表下方的示例显示了应用了不同类的三个 img 元素。请注意，尽管每个 img 元素使用相同的图像，但图像的外观会因应用的类而异。还请注意，你可以将此处显示的类与 Image 控件和 img 元素一起使用。

## 如何使用列表的 CSS 类

图 10-3 中的第二个表显示了一些用于处理列表的 Bootstrap CSS 类。你可以将这些类用于 HTML ul 和 ol 元素，也可以用于 BulletedList 控件（因为它呈现为 ul 或 ol 元素）。此表下方的第一个示例显示了将 list-unstyled 类应用于无序列表的结果。该类会删除列表的默认样式及其列表项的左边距。因此，它显示为一个简单的左对齐项目列表，没有项目符号或数字。

用于处理有序列表和无序列表的第二个示例使用 BulletedList 控件。在此示例中，list-inline 类已应用于该控件。由于带项目符号的列表默认呈现为没有项目符号的无序列表，因此列表项显示在一行上，没有项目符号。

## 用于处理图像的常见 CSS 类

| 类 | 描述 |
| :--- | :--- |
| img-rounded | 为图像添加圆角。 |
| img-circle | 使图像显示为圆形。 |
| img-thumbnail | 在图像周围添加一个小边框。 |
| img-responsive | 使图像相对于包含它的元素进行缩放。 |

## 样式设置为各种形状的 Img 元素

![](img/5cb033197cf93d63092d2de16fc45438_364_0.png)

```html
<img src="Images/MurachLogo.jpg" class="img-rounded" />
<img src="Images/MurachLogo.jpg" class="img-circle" />
<img src="Images/MurachLogo.jpg" class="img-thumbnail" />
```

## 用于处理有序列表和无序列表的常见 CSS 类

| 类 | 描述 |
| :--- | :--- |
| list-unstyled | 删除列表的默认样式以及列表中项目的左边距。 |
| list-inline | 使列表中的项目在水平线上显示。 |

## 移除了默认样式的无序列表元素

![](img/5cb033197cf93d63092d2de16fc45438_364_1.png)

```html
<ul class="list-unstyled">
    <li>C#</li>
    <li>Visual Basic</li>
</ul>
```

## 样式设置为内联显示的 BulletedList 控件

![](img/5cb033197cf93d63092d2de16fc45438_364_2.png)

```html
<asp:BulletedList runat="server" CssClass="list-inline">
    <asp:ListItem>HTML</asp:ListItem>
    <asp:ListItem>JavaScript</asp:ListItem>
    <asp:ListItem>jQuery</asp:ListItem>
    <asp:ListItem>ASP.NET</asp:ListItem>
</asp:BulletedList>
```

## 说明

- Bootstrap 图像类可让你控制图像的外观和大小。
- Bootstrap 列表类使更改有序列表、无序列表和带项目符号列表中项目的显示方式变得容易。

## 如何使用 HTML 表格的 CSS 类

图 10-4 中的表显示了一些用于处理 HTML 表格的 Bootstrap CSS 类。然后，第一个示例显示了一个使用默认 Bootstrap 样式的 HTML 表。请注意，为了使 Bootstrap 表格类正确工作，HTML 表必须包含如这里所示的 thead 和 tbody 元素。

第二个示例显示了应用了其他样式的另一个表。在此示例中，table-striped 类用于为表格的行应用交替颜色。（虽然这里很难分辨，但表格主体中的第一行和第三行具有浅灰色背景。）table-bordered 类用于在表格周围和单元格之间添加边框。table-condensed 类用于使表格更紧凑。

顺便说一句，如果你使用 table-striped 类，你应该知道它在 Internet Explorer 8 中不起作用。此外，此类可能不会像其他表格类那样出现在 IntelliSense 提供的完成列表中。

重要的是要注意，table-responsive 类的工作方式与其他用于处理表格的 CSS 类不同。你不是将此类直接应用于 HTML 表，而是将其应用于包含 HTML 表的 div 元素，该 HTML 表上应用了一个或多个 Bootstrap 表格类。然后，如果视口变窄，导致表格中每个单元格的数据无法在一行上显示，则会向表格添加水平滚动。

你也可以将此处显示的 CSS 类与 Table 服务器控件一起使用。但是请注意，Table 控件默认不会呈现 thead 和 tbody 元素。要解决此问题，你可以将 TableHeaderRow 元素的 TableSection 属性设置为“TableHeader”。这会将 thead 和 tbody 元素都添加到呈现的 HTML 中。

## 用于处理 HTML 表格的常见 CSS 类

| 类 | 描述 |
| :--- | :--- |
| table | 为 HTML 表格元素提供默认样式。 |
| table-bordered | 在表格周围和单元格之间添加边框。 |
| table-striped | 为表格行添加交替颜色。 |
| table-hover | 当你将鼠标悬停在行上时，会更改行的颜色。 |
| table-condensed | 减少单元格填充量，使表格更紧凑。 |
| table-responsive | 当视口变窄时，向表格添加水平滚动，以便列中的数据不会换行。应用于包含使用 Bootstrap 表格类的表格元素的 div 元素。 |

## 带有默认样式的表格

| 部门 | 电话号码 |
| :--- | :--- |
| 一般 | 555-555-5555 |
| 客户服务 | 555-555-5556 |
| 账单和账户 | 555-555-5557 |

```html
<table class="table">
<thead>
<tr><th>Department</th><th>Phone Number</th></tr>
</thead>
<tbody>
<tr><td>General</td><td>555-555-5555</td></tr>
<tr><td>Customer Service</td><td>555-555-5556</td></tr>
<tr><td>Billing and Accounts</td><td>555-555-5557</td></tr>
</tbody>
</table>
```

## 带有边框和交替条纹的紧凑表格

| 部门 | 电话号码 | 分机号 |
| :--- | :--- | :--- |
| 一般 | 555-555-5555 | 1 |
| 客户服务 | 555-555-5555 | 2 |
| 账单和账户 | 555-555-5557 | 3 |

```html
<table class="table table-striped table-bordered table-condensed">...
```

## 说明

- 你必须在表格中包含 thead 和 tbody 元素，以便 Bootstrap 表格类正常工作。
- 要将这些元素与 Table 服务器控件一起使用，请将 TableHeaderRow 元素的 TableSection 属性值设置为“TableHeader”。

