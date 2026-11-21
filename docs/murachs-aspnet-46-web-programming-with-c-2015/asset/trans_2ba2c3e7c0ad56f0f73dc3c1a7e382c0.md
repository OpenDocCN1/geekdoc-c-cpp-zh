

## 如何配置 SELECT 语句

图 13-5 显示了在逐步完成向导步骤时如何为数据源配置 SELECT 语句。最简单的方法是从单个表或视图中选择查询的列。您还可以指定自定义 SQL 语句或存储过程，如本章后面所示。

要从表中选择列，请使用 Name 下拉列表选择表。然后，在 Columns 列表框中选中要检索的每个列。在此图中，我选择了 Products 表并选中了四个列：ProductID、Name、UnitPrice 和 OnHand。

当您在列表框中选中列时，向导会在对话框底部的文本框中创建并显示 SELECT 语句。在此示例中，SELECT 语句指示数据源将从 Products 表检索 ProductID、Name、UnitPrice 和 OnHand 列。

Columns 列表框右侧的按钮可让您指定选择数据的其他选项。例如，如果要对检索的数据进行排序，可以单击 ORDER BY 按钮以显示一个对话框，该对话框允许您选择最多三个排序列。如果要选择满足特定条件的行，可以单击 WHERE 按钮以显示下一图中描述的对话框。如果要使用高级功能，可以单击 Advanced 按钮以显示图 13-18 中描述的对话框。

当您完成指定要让数据源检索的数据后，单击 Next。这将带您进入包含 Test Query 按钮的对话框。如果单击此按钮，向导将立即检索您指定的数据。然后，您可以查看这些数据，以确保查询检索的是您预期的数据。如果不是，您可以单击 Back 按钮并根据需要调整查询。

## 用于定义 SELECT 语句的对话框

![](img/5cb033197cf93d63092d2de16fc45438_472_0.png)

## 描述

- 配置 SELECT 语句时，您可以选择使用自定义 SQL 语句，或指定数据库中表或视图的列。
- 如果选择从表或视图中选择列，则可以选择要检索的表或视图及其列。您可以单击 ORDER BY 按钮来指定记录的排序方式。还可以单击 WHERE 按钮来指定选择条件，如图 13-6 所示。
- 如果选择使用自定义 SQL 语句，下一个对话框允许您输入 SQL 语句（如图 13-8 所示），或单击 Query Builder 按钮来生成查询（如图 13-9 所示）。

## 如何创建 WHERE 子句

如果单击图 13-5 中第一个对话框所示的 WHERE 按钮，将显示图 13-6 中的 Add WHERE Clause 对话框。它允许您为 SELECT 语句创建 WHERE 子句和参数。

WHERE 子句由一个或多个条件组成，用于限制 SELECT 语句检索的行。要创建这些条件，Add WHERE Clause 对话框允许您将数据库表中列的值与几种不同类型的数据进行比较，包括文本值、页面上另一个控件的值、通过页面 URL 传递的查询字符串的值，或 Cookie。

例如，图 13-5 中所示的 SELECT 语句将使用一个 WHERE 子句，该子句将 Products 表中的 CategoryID 列与名为 ddlCategory 的下拉列表中选择的类别进行比较。要创建此 WHERE 子句，请在 Column 下拉列表中选择 CategoryID，在 Operator 下拉列表中选择等号运算符，在 Source 下拉列表中选择 Control。接下来，在 Control ID 下拉列表中选择 ddlCategory。执行此操作后，控件的 SelectedValue 属性会自动被选中。然后，单击 Add 按钮时，该条件将显示在对话框的 WHERE 子句部分中。

Add WHERE Clause 对话框还允许您为参数指定默认值。如果参数的源不包含值，这很有用。您将在下一部分了解有关参数不同源的更多信息。

## Add WHERE Clause 对话框

![](img/5cb033197cf93d63092d2de16fc45438_474_0.png)

## 添加条件后的 WHERE 子句部分

![](img/5cb033197cf93d63092d2de16fc45438_474_1.png)

## 描述

- Add WHERE Clause 对话框允许您为 SELECT 语句指定 WHERE 子句。
- WHERE 子句由一个或多个条件组成，您可以使用此对话框中的控件构建这些条件。要创建条件，请选择要比较的列、要用于比较的运算符以及用于比较的数据源。然后，必须单击 Add 将条件添加到 WHERE 子句条件列表中。
- 用于比较的数据源可以是文本值、窗体上另一个控件的值、Cookie、HTML 窗体字段、配置文件属性、页面 URL 中的查询字符串、存储在会话状态中的值或路由。
- 您还可以为参数指定默认值。如果源不包含值，则使用该值。

## 请记住

- 构建条件后，请务必单击 Add 按钮，将条件添加到生成的 WHERE 子句中。

## 选择参数的工作原理

如前图所示，创建 WHERE 子句时，向导会创建一个或多个选择参数，用于提供 WHERE 子句所用的值。图 13-7 显示了这些选择参数的工作原理。如您所见，每个包含选择参数的 SqlDataSource 控件均由包含名为 SelectParameters 的子元素的 SqlDataSource 元素定义。然后，该元素为 SELECT 语句使用的每个参数包含一个子元素。

选择参数本身由第一个表中列出的元素之一定义。这些元素中的每一个都指定一个参数，其值从不同类型的源中获取。例如，如果参数的值从窗体控件中获取，则此控件参数由 ControlParameter 元素定义。同样，QueryStringParameter 元素定义一个参数，其值来自用于页面的 URL 中的查询字符串。

本图中的第二个表列出了 ControlParameter 元素用于定义参数的属性，该参数的值来自窗体控件。如您所见，这些属性提供了参数名称、参数使用的 SQL 数据类型、提供值的窗体控件的 ID、用于获取值的属性名称，以及（可选）参数的默认值。

本图中的代码示例显示了为 SqlDataSource 控件生成的 aspx 代码，该控件的 SELECT 语句包含前一图中所示的 WHERE 子句。在此示例中，SELECT 语句使用一个名为 CategoryID 的参数。此参数由 Name 属性设置为 CategoryID 的 ControlParameter 元素定义。此参数的 SQL 数据类型为 String，参数值从 ID 为 ddlCategory 的窗体控件的 SelectedValue 属性中获取。

请注意，使用 Configure Data Source 向导配置数据源时，本示例中的代码由 Web 窗体设计器生成。因此，您无需自己编写此代码。

## 用于定义选择参数的元素

| 元素 | 说明 |
|---|---|
| SelectParameters | 为数据源的 SELECT 语句使用的每个参数包含一个子元素。 |
| Parameter | 定义具有常量值的参数。 |
| ControlParameter | 定义从页面上的控件获取其值的参数。 |
| QueryStringParameter | 定义从用于请求页面的 URL 中的查询字符串获取其值的参数。 |
| FormParameter | 定义从 HTML 窗体字段获取其值的参数。 |
| SessionParameter | 定义从会话状态中的项获取其值的参数。 |
| ProfileParameter | 定义从配置文件属性获取其值的参数。 |
| CookieParameter | 定义从 Cookie 获取其值的参数。 |
| RouteParameter | 定义从路由获取其值的参数。 |

## ControlParameter 元素的属性

| 属性 | 说明 |
|---|---|
| Name | 参数名称。 |
| Type | 参数的 SQL 数据类型。 |
| ControlID | 为参数提供值的 Web 窗体控件的 ID。 |
| PropertyName | 为参数提供值的 Web 窗体控件的属性名称。 |
| DefaultValue | 如果 Web 窗体控件的指定属性未提供值，则使用的值。 |

## 包含选择参数的 SqlDataSource 控件的 aspx 代码

```xml
<asp:SqlDataSource ID="SqlDataSource2" runat="server"
    ConnectionString="<%$ ConnectionStrings:HalloweenConnectionString %>"
    SelectCommand="SELECT [ProductID], [Name], [UnitPrice], [OnHand]
    FROM [Products] WHERE ([CategoryID] = @CategoryID)
    ORDER BY [ProductID]">
    <SelectParameters>
        <asp:ControlParameter Name="CategoryID" Type="String"
            ControlID="ddlCategory" PropertyName="SelectedValue" />
    </SelectParameters>
</asp:SqlDataSource>
```

## 描述

- SelectParameters 元素定义数据源的 SELECT 语句所用的选择参数。使用 Add WHERE Clause 对话框创建参数时，定义这些参数的 aspx 代码会自动生成。
- 控件参数是从 Web 窗体上的另一个控件（例如下拉列表中选择的值）获取其值的参数。控件参数由 ControlParameter 元素定义。
- 一旦您了解如何使用控件参数，就应该能够轻松自行学习如何使用其他类型的参数。

