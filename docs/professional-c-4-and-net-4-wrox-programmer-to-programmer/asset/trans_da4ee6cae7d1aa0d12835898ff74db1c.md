
首先，在 Visual Studio .NET 的 C:\ProCSharp\Chapter40\ 目录中创建一个新的空网站，并将其命名为 PCSWebSite2。接下来，使用默认设置添加一个新 Web 窗体，并按如下方式修改生成的 Default.aspx 文件中的代码：

```
<%@ Page Language="C#" AutoEventWireup="true" CodeFile="Default.aspx.cs" Inherits="Default" %>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title>Meeting Room Booker :: title</title>
</head>
<body>
    <form id="form1" runat="server">
    <div>
    <h1 style="text-align: center;">
    Booker details and set a day to initiate an event.
    </h1>
    </div>
```

code snippet PCSWebSite2/Default.aspx

页面标题（由 HTML <h1> 标签包围，以获得大号标题样式文本）之后，表单的主体部分由 HTML <table> 包围。你可以使用 Web 服务器控件表格，但这会引入不必要的复杂性，因为你只是使用表格来格式化显示，而不是创建动态 UI 元素。设计 Web 窗体时要牢记这一点——不要不必要地添加 Web 服务器控件。表格分为三列：第一列包含简单的文本标签，第二列包含与文本标签对应的 UI 字段（输入框、下拉列表等），第三列包含用于日期选择的日历控件，跨越四行。第五行包含跨所有列的提交按钮，第六行包含 Validation Summary 控件，用于在需要时显示错误消息（所有其他验证控件都设置了 Display="None"，因为它们将使用此摘要进行显示）。表格下方是一个简单的标签，你可以暂时使用它来显示结果，然后再稍后添加数据库访问：

```
<div style="text-align: center;">
    <table style="text-align: left; border-color: #000000;
    border-width: 2px; background-color: #ff999e;"
    cellspacing="0"
    cellpadding="8" rules="none" width="540">
    <tr>
    <td valign="top">
    Your Name:</td>
    <td valign="top">
    <asp:TextBox ID="NameBox" Runat="server" Width="160px" />
    <asp:RequiredFieldValidator ID="validateName" Runat="server"
    ErrorMessage="You must enter a name."
    ControlToValidate="NameBox" Display="None" />
    </td>
    <td valign="middle" rowspan="4">
    <asp:Calendar ID="calendar" Runat="server" BackColor="White" />
    </td>
    </tr>
    <tr>
    <td valign="top">
    Event Name:</td>
    <td valign="top">
    <asp:TextBox ID="eventBox" Runat="server" Width="160px" />
    <asp:RequiredFieldValidator ID="validateEvent" Runat="server"
    ErrorMessage="You must enter an event name."
    ControlToValidate="eventBox" Display="None" />
    </td>
</tr>
```

该文件中的大部分 ASP.NET 代码非常简单，通读即可学到很多。代码中特别值得注意的是，列表项是如何附加到用于选择会议室和多个与会者的控件上的：

```
<tr>
<td valign='top'>
Meeting Room:</td>
<td valign='top'>
<td valign='top'>
<asp:DropDownList ID='roomList' runat='server' Width='160px'>
<asp:ListItem Value='1'>The Happy Room</asp:ListItem>
<asp:ListItem Value='2'>The Angry Room</asp:ListItem>
<asp:ListItem Value='3'>The Depressing Room</asp:ListItem>
<asp:ListItem Value='4'>The Funked Out</asp:ListItem>
</asp:DropDownList>
<asp:RequiredFieldValidator ID='validateRoom' runat='server'
ErrorMessage='You must select a room.'
ControlToValidate='roomList' Display='None' />
</td>
</tr>
<tr>
<td valign='top'>
Attendees:</td>
<td valign='top'>
<asp:ListBox ID='attendeeList' runat='server' Width='160px'
SelectionMode='Multiple' Rows='6'>
<asp:ListItem Value='1'>Bill Gates</asp:ListItem>
<asp:ListItem Value='2'>Steve Ballmer</asp:ListItem>
<asp:ListItem Value='3'>Vincent Price</asp:ListItem>
<asp:ListItem Value='4'>Vlad the Impaler</asp:ListItem>
<asp:ListItem Value='5'>Iggy Pop</asp:ListItem>
<asp:ListItem Value='6'>William</asp:ListItem>
</asp:ListBox>
</td>
</tr>
```

在这里，你将 ListItem 对象与两个 Web 服务器控件关联。这些对象本身并不是 Web 服务器控件（它们只是继承自 System.Object），这就是为什么不需要在它们上使用 Runat="server" 的原因。处理页面时，<asp:ListItem> 条目用于创建 ListItem 对象，并将其添加到父列表控件的 Items 集合中。这比你自己编写代码来初始化列表更容易（你需要创建 ListItemCollection 对象，添加 ListItem 对象，然后将集合传递给列表控件）。当然，如果你愿意，仍然可以以编程方式完成所有这些操作。

```
<asp:RequiredFieldValidator ID='validateAttendees' runat='server'
ErrorMessage='You must have at least one attendee.'
ControlToValidate='attendeeList' Display='None' />
</td>
</tr>
<tr>
<td align='center' colspan='3'>
<asp:Button ID='submitButton' runat='server' Width='100%'
Text='Submit meeting room request' />
</td>
</tr>
<tr>
<td align="center" colspan="3">
    <asp:ValidationSummary ID="validationSummary" Runat="server"
        HeaderText="Before submitting your request:" />
    </td>
    </tr>
    </table>
    <div>
    <p>
    Results:
    <asp:Label Runat="server" ID="resultlabel" Text="None." />
    </p>
    </div>
    </form>
    </body>
    </html>
```

在设计视图中，你创建的表单如图 40-7 所示。这是一个功能完整的 UI，在服务器请求之间维护自身状态，并验证用户输入。考虑到前面代码的简洁性，这已经相当不错了。事实上，在这个示例中，你几乎没什么可做的；你只需为提交按钮指定按钮单击事件即可。

![](img/70ec1e507fa16a933b9a183760a019c9_1228_0.png)

### FIGURE 40-7

其实，这并不完全正确。到目前为止，你尚未为日历控件添加验证。你只需为其提供一个初始值。你可以在代码隐藏文件中页面的 Page_Load() 事件处理程序中完成此操作：

```
protected void Page_Load(object sender, EventArgs e)
{
    if (!this.IsPostBack)
    {
        calendar.SelectedDate = DateTime.Now;
    }
}
```

code snippet PCSWebSite2/Default.aspx.cs

这里你只是将当前日期作为起点。请注意，你首先检查 Page_Load() 是否是由于回发操作而被调用，方法是检查页面的 IsPostBack 属性。如果正在进行回发，该属性将为 true，你将保持所选日期不变（毕竟，你不想丢失用户的选择）。

要添加按钮单击处理程序，只需双击按钮并添加以下代码：

```
protected void submitButton_Click(object sender, EventArgs e)
{
    if (this.IsValid)
    {
        resultLabel.Text = roomList.SelectedItem.Text +
            " has been booked on " +
            calendar.SelectedDate.ToLongDateString() +
            " by " + NameBox.Text + " for " +
            eventBox.Text + " event. ";
        foreach (ListItem attendee in attendeeList.Items)
        {
            if (attendee.Selected)
            {
                resultLabel.Text += attendee.Text + ", ";
            }
        }
        resultLabel.Text += " and " + NameBox.Text +
            " will be attending.";
    }
}
```

这里你只是将 resultLabel 控件的 Text 属性设置为结果字符串，该字符串将出现在主表格下方。在 IE 中，此类提交的结果可能如图 40-8 所示，除非有错误，在这种情况下 ValidationSummary 将代替激活，如图 40-9 所示。

![](img/70ec1e507fa16a933b9a183760a019c9_1229_0.png)

### FIGURE 40-8

![](img/70ec1e507fa16a933b9a183760a019c9_1230_0.png)

### FIGURE 40-9

## ADO.NET 和数据绑定

你在上一节中创建的网站功能完善，但仅包含静态数据。此外，事件预订过程不包括持久化事件数据。要解决这两个问题，你可以使用 ADO.NET 访问存储在数据库中的数据，从而存储和检索事件数据以及房间和与会者列表。

数据绑定使检索数据的过程更加容易。列表框等控件（以及你稍后将看到的一些更专业的控件）默认支持此技术。它们可以绑定到任何公开 IEnumerable、ICollection 或 IListSource 接口的对象，以及任何数据源 Web 服务器控件。

在本节中，你将首先更新事件预订应用程序使其支持数据感知，然后继续了解使用数据绑定可以实现的其他结果，并使用一些其他支持数据感知的 Web 控件。

### 更新事件预订应用程序

为了与上一个示例保持分离，请在 C:\ProCSharp\Chapter40 目录中创建一个名为 PCSWebSite3 的新空网站，并将之前创建的 PCSWebSite2 应用程序中的代码复制到新应用程序中。在开始编写新代码之前，先查看一下你将要访问的数据库。

### 数据库

为了本示例的目的，你将使用名为 MeetingRoomBooker.mdf 的 Microsoft SQL Server Express 数据库，它是本书可下载代码的一部分。对于企业级应用程序，使用完整的 SQL Server 数据库更合理，但涉及的技术几乎相同，SQL Server Express 使测试更加容易。代码也将相同。
