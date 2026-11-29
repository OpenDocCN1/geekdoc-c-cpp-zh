

## R445 设置验证时的输入焦点

在包含大量字段的表单中，虽然会显示错误消息，但输入光标仍位于完全不同的文本框中，这肯定不是很舒适。

通过相关验证控件的 SetFocusOnError 属性，可以在输入错误后将焦点设置到被检查的控件上。

## R446 实现客户端验证

与可以使用惯用编程语言进行的相对简单的服务器端验证相比，客户端验证需要具备一定的 JavaScript 知识。

一个简单的示例（我们测试一个值是否小于 10）展示了操作方法。

### 界面

在 Web 窗体中添加两个文本框、一个按钮和一个 CustomValidator 控件：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1308_0.png)

### 源代码

> 注意：客户端验证函数需要满足一些基本要求。函数必须提供两个参数（source 和 args）。此外，必须实现一个布尔返回值。

HTML 源代码中 CustomValidator 控件的配置：

```
...
<asp:CustomValidator ID="CustomValidator1" runat="server"
    ClientValidationFunction="Ales10Ok"
    ErrorMessage="Zahl kleiner 10 eingeben!"
    ControlToValidate="TextBox1"></asp:CustomValidator>
```

ASPX 页面末尾的 JavaScript 函数：

```
...
</body>
<script language="javascript">
<!-
function Alle0k(source, args)
{
    args.IsValid = (parseInt(args.Value) < 10);
}
// -->
</script>
</html>
```

注意：顺便说一句，你当然也可以通过客户端脚本显示对话框。

### 测试

输入一个错误值以验证功能。

## R447 格式化 GridView 中的单元格

虽然 GridView 控件的属性已提供丰富的可视化配置选项，但动态效果和不同列格式仍有很大改进空间。使用 RowDataBound 事件可以帮助你随心所欲地修改单元格格式。

### 界面

创建一个 Web 窗体并添加一个数据绑定的 GridView。不要使用提供的格式选项。

### 源代码

所有格式都将通过 RowDataBound 事件在单元格中进行：

```
...
using System.Drawing;
public partial class Beispiel_GridView : System.Web.UI.Page
{
Für die Unterscheidung zwischen geraden und ungeraden Zeilen eine Zählvariable:
    int zeile = 0;
...
```

```
protected void GridView1_RowDataBound(object sender, GridViewRowEventArgs e)
{

```

仅当是数据行时（你也可以编辑页眉和页脚区域）：

```
if (e.Row.RowType == DataControlRowType.DataRow)
{

```

对每隔一行设置不同颜色：

```
if ((zeile % 2) == 0)
e.Row.BackColor = Color.Azure;

```

如果第 7 列（从零开始）中的物品数量低于 20，则单元格会被标记颜色，文本设置为粗体，并显示一个可显示详细表单的额外按钮：

```
if (Convert.ToInt32(e.Row.Cells[6].Text) < 20)
{
e.Row.Cells[6].ForeColor = Color.Red;
e.Row.Cells[6].Font.Bold = true;
e.Row.Cells[6].BackColor = Color.Yellow;

```

将标签文本保存在 Label 中：

```
Label l = new Label();
l.Text = e.Row.Cells[6].Text + " ";

```

创建、配置按钮并将其插入单元格：

```
Button b = new Button();
b.Text = " + ";
b.PostBackUrl = "~/bestellen.aspx?id=" + e.Row.Cells[0].Text;
e.Row.Cells[6].Controls.Add(b);
e.Row.Cells[6].Controls.Add(b);
}

```

递增行计数器：

```
zeile++;
}
}

```

### 测试

启动后，GridView 应如下所示。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1311_0.png)

## R448 实现带滚动条的 GridView

你的 Web 应用程序中肯定也缺少显示所有数据所需的空间。除了浏览器窗口大小等不确定因素外，任意长度的网格通常会彻底破坏页面布局。

在 Windows Forms 世界中，为此有一个滚动条可用，但 GridView 控件迄今尚未提供这种便利。不过，借助 Panel 控件，你也可以在几分钟内解决这个问题。只需将 GridView 复制到 Panel 中并设置其高度和宽度。只需将 ScrollBars 属性设置为 Vertical，你就拥有了一个带滚动条的 GridView。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1311_1.png)

注意：不幸的是，表头也会随之移动，这是无法避免的副作用。

## R449 在 GridView 中实现鼠标悬停效果

对于相当大的表格，通常希望通过颜色突出显示当前行来帮助用户获得概览。这可以通过单个表格行的 MouseOver 和 Mouse 事件实现。但是，你现在在 Visual Studio 中找不到此类事件，它们是纯客户端事件，必须由浏览器而非服务器处理。

我们的示例程序展示了如何将所需的 JavaScript 语句添加到单个表格行中。

### 界面

只需将任意数据库表拖到 Web 窗体的设计视图中，即可创建一个数据绑定的 GridView 控件。

### 源代码

将以下事件处理程序添加到程序中：

```
public partial class Beispiel_GridView : System.Web.UI.Page
{
    protected void GridView1_RowDataBound(object sender, GridViewRowEventArgs e)
    {
        if (e.Row.RowType == DataControlRowType.DataRow)
        {
            e.Row.Attributes.Add("OnMouseOut", "this.style.backgroundColor='#9FBF00'");
            e.Row.Attributes.Add("OnMouseOver", "this.style.backgroundColor='#7FFF00'");
        }
    }
}
```

在呈现 GridView 控件时，RowDataBound 事件会为每一行调用。在这里，你有机会对单个表格行进行格式设置等操作。在我们的例子中，我们添加了客户端事件 OnMouseOver 和 OnMouseOut 的代码。

如何在 GridView 中实现更多格式，请参见配方

- R447 格式化 GridView 中的单元格

### 测试

启动 Web 窗体后，你肯定会立即注意到移动鼠标经过表格时显示的绿色条：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1313_0.png)

## R450 响应 GridView 中缺少的数据

并非每个查询都能返回所需结果，没有数据的大型表格或详细视图看起来比什么都更令人沮丧。最好是显示相应的替代消息。

### 界面

通过 EmptyDataText 和 EmptyDataRowStyle 属性可以确保更清晰、更美观：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1313_1.png)

运行时，将显示输入的消息，而不是 GridView。

## R451 将数据简单导出为 MS Excel 格式

我们无需再详细解释如何使用 GridView 将数据库中的信息显示在屏幕上。但只需几条指令就能将显示的信息直接保存为 MS Excel 格式，这对于许多应用场景来说可能颇具兴趣。

### 界面

首先，只需将任意数据库表拖到 Web 窗体的设计视图中，即可创建一个数据绑定的 GridView。

也要充分利用 GridView 控件的便捷格式选项，所有重要选项稍后都会在 Excel 表格中显示。还要将 GridView 的 Visible 属性设置为 False，并向 Web 窗体添加一个按钮，用于触发导出。

> 注意：此示例仅在 AllowSorting 未设置为 true 时才有效。

### 源代码

导出例程：

```
public partial class Beispiel_GridView : System.Web.UI.Page
{
    protected void Button_Click(object sender, EventArgs e)
    {
        Response.Clear();

        Statt der standardmäßigen HTML-Ausgabe kommen jetzt die Excel-Daten:
        Response.AddHeader("Content-disposition", "attachment;filename=Kunden.xls");
        Response.Charset = "";
        Response.ContentType = "application/vnd.ms-excel";

        Einen StringWriter und einen HtmlTextWriter instanziieren:
        System.IO.StringWriter sw = new System.IO.StringWriter();
        System.Web.UI.HtmlTextWriter htw = new System.Web.UI.HtmlTextWriter(sw);

        Und schon können wir Exceldaten schreiben:
        sw.GetStringBuilder().Append("<H2>Artikelliste vom " +
            System.DateTime.Now.ToString() + "</H2>");
        sw.GetStringBuilder().Append("</br>");
        Hier wird mancher sicher stutzig werden, handelt es sich doch um HTML-Fragmente und nicht um XLS-Daten. Doch Excel ist so tolerant und kann auch damit etwas Sinnvolles anfangen, wie der spätere Test zeigen wird.
}
```

