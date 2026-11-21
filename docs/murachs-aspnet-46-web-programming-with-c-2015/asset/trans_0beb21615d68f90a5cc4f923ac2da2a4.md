

## 未来值窗体的 aspx 代码

图 2-14 展示了未来值窗体的 aspx 代码。为了帮助你了解代码与浏览器中窗体的关系，该图先展示了在 Internet Explorer 中显示的窗体。在这里，你可以看到浏览器选项卡中的标题与 HTML head 部分中 title 元素里的标题相同。

在 title 元素之后，你可以看到一个包含两个 CSS 规则集的 style 元素。你还可以在 table 和 td 元素中看到引用这些规则集的 class 属性。在下一章中，你将学习这是如何工作的，但目前请意识到，当你使用设计器来格式化页面上的元素时，ASP.NET 会自动完成此操作，尽管这不是处理此格式的最佳方式。

在 body 元素中，前两个元素分别用于图像和 h1 标题。你可以看到它们在浏览器中是如何呈现的。接下来是一个包含 div 元素的 form 元素。当你向 Web 应用程序添加新窗体时，ASP.NET 会生成这些 form 和 div 元素。

div 元素中包含一个表格，该表格包含六个 tr 元素，每个行对应一个。在每个 tr 元素中包含两个 td 元素，每个列对应一个。这就是 HTML 表格的工作方式。在前四行的第一个 td 元素中，你可以看到已输入的文本。在这些行的第二个 td 元素中，已添加了一个服务器控件。例如，第一行中的控件是下拉列表，第二行中的控件是文本框。你可以看到这个表格在浏览器中是如何呈现的。

对于每个控件，ID 属性用于为控件赋予易于引用的标识符。在这里，ddl 用作下拉列表的前缀，txt 用作文本框的前缀。这样可以轻松判断标识符指的是哪种类型的控件。这些标识符后面跟着清晰标识控件的名称。在这些名称中，每个单词的首字母大写，这使名称更易读。这是本书中使用的命名约定，也是我们推荐你在自己的项目中使用的约定。

## 未来值窗体的设计

![](img/5cb033197cf93d63092d2de16fc45438_80_0.png)

## 未来值窗体的 aspx 代码

```
<%@ Page Language="C#" AutoEventWireup="true" CodeFile="Default.aspx.cs" Inherits="Ch02FutureValue.Default" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title>Chapter 2: Future Value</title>
    <style type="text/css">
        .auto-style1 {
            width: 100%;
        }
        .auto-style2 {
            width: 172px;
        }
    </style>
</head>
<body>
    <img src="Images/MurachLogo.jpg" alt="Murach Logo" />
    <h1>401K Future Value Calculator</h1>
    <form id="form1" runat="server">
    <div>
        <table class="auto-style1">
            <tr>
                <td class="auto-style2">Monthly investment</td>
                <td><asp:DropDownList ID="ddlMonthlyInvestment" runat="server" Height="22px" Width="147px">
                </asp:DropDownList></td>
            </tr>
```

在第一个文本框控件的代码中，你可以看到 Text 属性已设置为 3.0。这是窗体首次在浏览器中显示时将显示的利率。相比之下，第二个文本框控件的值是编写在控件的开始标记和结束标记之间的。这是设置控件起始值的两种不同方式。

在表格第五行的代码中，你可以看到 ASP.NET 在每个列的单元格中放置了一个非断行空格 (&nbsp;) 。它会对表格中的所有空单元格这样做。

在第六行中，你可以看到 Calculate 和 Clear 按钮的 aspx 代码。在这里，每个按钮都有一个 OnClick 属性，它指向代码隐藏文件中在单击按钮时将运行的 C# 代码。Clear 按钮还包含一个 CausesValidation 属性，该属性设置为 False。此属性告诉页面在单击按钮时不要执行验证。由于按钮的 CausesValidation 属性默认值为 True，因此不需要为 Calculate 按钮设置此属性。

此表格之后是验证控件的代码。由于这些控件位于表格之外，它们的位置将由流式布局确定。为了对该布局有一定控制，在两个利率验证器之后编写了一个换行元素 (<br />) 。这意味着利率的错误消息将显示在一行上，而年份的消息将显示在另一行上。但是，这些验证器的 Display 属性已设置为 Dynamic，这意味着只有在需要时才会为它们分配空间。

## 未来值窗体的 aspx 代码（续）

```
<tr>
<td class="auto-style2">Annual interest rate</td>
<td><asp:TextBox ID="txtInterestRate" runat="server"
Text="3.0"></asp:TextBox></td>
</tr>
<tr>
<td class="auto-style2">Number of years</td>
<td>
<asp:TextBox ID="txtYears" runat="server">10
</asp:TextBox></td>
</tr>
<tr>
<td>Future value</td>
<td><asp:Label ID="lblFutureValue" runat="server"
Font-Bold="True"></asp:Label></td>
</tr>
<tr>
<td class="auto-style2">&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td class="auto-style2">
<asp:Button ID="btnCalculate" runat="server"
Text="Calculate" Width="122px"
OnClick="btnCalculate_Click" /></td>
<td>
<asp:Button ID="btnClear" runat="server" Text="Clear"
Width="122px" CausesValidation="False"
OnClick="btnClear_Click" /></td>
</tr>
</table>
<asp:RequiredFieldValidator ID="RequiredFieldValidator1"
runat="server" ErrorMessage="Interest rate is required."
ControlToValidate="txtInterestRate" Display="Dynamic"
ForeColor="Red"></asp:RequiredFieldValidator>
<asp:RangeValidator ID="RangeValidator1" runat="server"
ErrorMessage="Interest rate must range from 1 to 20."
ControlToValidate="txtInterestRate"
Display="Dynamic" ForeColor="Red" Type="Double"
MaximumValue="20" MinimumValue="1"></asp:RangeValidator><br />
<asp:RequiredFieldValidator ID="RequiredFieldValidator2"
runat="server" ErrorMessage="Number of years is required."
ControlToValidate="txtYears" Display="Dynamic" ForeColor="Red">
</asp:RequiredFieldValidator>
<asp:RangeValidator ID="RangeValidator2" runat="server"
ErrorMessage="Years must range from 1 to 45."
ControlToValidate="txtYears" Type="Integer" Display="Dynamic"
ForeColor="Red" MaximumValue="45" MinimumValue="1"></asp:RangeValidator>
</div>
</form>
</body>
</html>
```

图 2-14 未来值窗体的 aspx 代码（第 2 部分，共 2 部分）

## 如何向窗体添加 C# 代码

要添加 Web 窗体所需的功能，你需要在其代码隐藏文件中添加 C# 代码。此代码响应用户在窗体上发起的事件。此代码还响应窗体处理过程中发生的事件。

## 如何使用代码编辑器

图 2-15 展示了如何使用代码编辑器来输入和编辑 C# 代码，从启动事件处理程序的两种方式开始。例如，如果你双击一个控件，将启动该控件默认事件的事件处理程序。例如，如果你双击一个按钮控件，将为该控件的 Click 事件创建一个事件处理程序。然后，你可以在事件处理程序的大括号内输入要执行的代码。

要为其他控件事件创建事件处理程序，可以使用“属性”窗口顶部的“事件”按钮。单击此按钮后，将显示当前选定控件的所有事件列表。然后，你可以双击任何事件为该事件生成事件处理程序。

当 Visual Studio 为控件生成事件处理程序时，它还会将相应的事件属性添加到该控件的 aspx 代码中。例如，在 aspx 代码中，你看到了为未来值窗体上的 Calculate 和 Clear 按钮生成的 OnClick 事件属性。这就是 ASP.NET 中将事件连接到事件处理程序的方式。

当你向应用程序添加 Web 窗体时，Visual Studio 会自动启动 Page_Load 事件处理程序。然后，你可以向该处理程序添加所需的代码。显示此处理程序的简单方法是在设计视图中双击窗体主体外部。

你还可以通过将方法的代码直接输入到代码编辑器窗口来编写事件处理程序以外的方法。然后，你可以从窗体的事件处理程序中调用这些方法。

在输入 C# 代码时，请务必充分利用代码编辑器提供的代码片段。例如，如果你插入 for 循环的代码片段，该结构所需的所有代码都将插入到代码隐藏文件中。然后，你可以修改该代码以满足你的要求。在工作过程中，代码编辑器还提供 IntelliSense，使输入代码更加容易。

代码编辑器的另一个有用功能是“快速操作”灯泡图标。当代码中出现错误时，它们会用波浪线下划线标出。如果 Visual Studio 有修复错误的建议，当你将鼠标悬停在波浪线上时，此灯泡图标会出现。然后，你可以使用本图中描述的技术来查看并应用建议的修复。

有时你会注意到代码行开头有灯泡图标，即使没有错误。这意味着代码编辑器已识别出该代码行中可以改进的内容。然后，如果你选择，可以使用与修复错误相同的技术来获取并应用建议的改进。

当你测试 Web 窗体时，可能希望通过将代码部分放在 C# 注释中来注释掉这些代码部分。然后，因为注释

