

## 默认窗体的 aspx 文件 (Default.aspx)

```aspx
<%@ Page Language="C#" AutoEventWireup="true" CodeFile="Default.aspx.cs" Inherits="_Default" %>
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head id="Head1" runat="server">
<title>Chapter 1: Future Value</title>
<style><!-- CSS code for the generated styles --></style>
</head>
<body>
<form id="form1" runat="server">
<div>
<img alt="Murach" class="style1" src="Images/MurachLogo.jpg" /><br />
<h1 style="color: #0000FF;">401K Future Value Calculator</h1>
<table class="style2">
<tr>
<td class="style3">Monthly investment:</td>
<td><asp:DropDownList ID="ddlMonthlyInvestment" runat="server" Width="106px"></asp:DropDownList></td>
</tr>
<tr>
<td class="style3">Annual interest rate:</td>
<td><asp:TextBox ID="txtInterestRate" runat="server" Width="100px">6.0</asp:TextBox></td>
</tr>
<tr>
<td class="style3">Number of years:</td>
<td><asp:TextBox ID="txtYears" runat="server" Width="100px">10</asp:TextBox></td>
</tr>
<tr>
<td class="style3">Future value:</td>
<td><asp:Label ID="lblFutureValue" runat="server"></asp:Label></td>
</tr>
<tr>
<td class="style3">&nbsp;</td>
</tr>
<tr>
<td class="style3"><asp:Button ID="btnCalculate" runat="server" Text="Calculate" Width="100px" OnClick="btnCalculate_Click" /></td>
<td><asp:Button ID="btnClear" runat="server" Text="Clear" Width="100px" OnClick="btnClear_Click" CausesValidation="False" /></td>
</tr>
</table>
<br />
<!-- aspx code for the field validators -->
</div>
</form>
</body>
</html>
```

## 默认窗体的 C# 代码

为了让你了解窗体 C# 代码的工作原理，图 1-12 展示了默认窗体的代码隐藏文件。在此，我已突出显示特定于 ASP.NET 的代码。其余代码是标准 C# 代码。

第一个突出显示的行是类声明。通常，窗体类的名称与窗体相同，但 ASP.NET 将 _Default（带前导下划线）用作默认窗体的类名。

因为类声明使用了 partial 关键字，这是一个分部类，在编译时必须与另一个分部类合并。实际上，此分部 C# 类中的代码将与其 .aspx 文件中的编译代码合并。此类声明的其余部分表明，该类继承 System.Web.UI.Page 类，这是提供 ASP.NET 网页基本功能的 .NET 类。

每次请求此 Web 窗体时，ASP.NET 都会对其进行初始化并引发 Load 事件，该事件由 Page_Load 方法处理。你经常会在 Page_Load 方法中看到名为 IsPostBack 的页面属性，用于确定页面是否正在回发。如果值为 false，则页面是第一次加载。

在此图中，Page_Load 方法检查 IsPostBack 属性以查看这是否是第一次页面加载。如果是，代码将执行一个循环，将一系列美元金额放入每月投资的下拉列表中。否则，此方法不执行任何操作。

你经常会使用的另一个页面属性称为 IsValid。当单击 Calculate 按钮时，此属性指示页面的验证控件是否在服务器控件中检测到无效数据。当用户单击 Calculate 按钮（这会启动回发）时执行的 btnCalculate_Click 方法中使用了此属性。

btnCalculate_Click 方法首先检查 IsValid 属性以查看数据是否有效。如果有效，此方法将从服务器控件中检索值，将其转换为适当的数据类型，并将其发送到 CalculateFutureValue 方法进行处理。当该方法返回未来值时，btnCalculate_Click 方法将结果格式化为货币并将其放入未来值标签中。然后，窗体将返回到浏览器。

当用户单击 Clear 按钮时，将执行 btnClear_Click 方法。这也会启动回发。然后，在执行 Page_Load 方法后，btnClear_Click 方法通过将下拉列表的索引设置为 0 并将文本框和标签属性设置为空字符串来清除服务器控件。

由于本书假设你已经知道如何使用 C#，你应该能够跟上此图中的 C# 代码。需要注意的新点是：(1) 每次请求页面时都会执行 Page_Load 方法，(2) IsPostBack 属性指示页面是否是第一次被请求，(3) IsValid 属性指示验证控件是否已检测到无效数据。

## 默认窗体的代码隐藏文件 (Default.aspx.cs)

```csharp
using System;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;

public partial class _Default : System.Web.UI.Page
{
    protected void Page_Load(object sender, EventArgs e)
    {
        if (!IsPostBack)
        {
            for (int i = 50; i <= 500; i += 50)
                ddlMonthlyInvestment.Items.Add(i.ToString());
        }
    }

    protected void btnCalculate_Click(object sender, EventArgs e)
    {
        if (IsValid)
        {
            int monthlyInvestment = Convert.ToInt32(
                ddlMonthlyInvestment.SelectedValue);
            decimal yearlyInterestRate = Convert.ToDecimal(
                txtInterestRate.Text);
            int years = Convert.ToInt32(
                txtYears.Text);

            decimal futureValue = this.CalculateFutureValue(
                monthlyInvestment, yearlyInterestRate, years);

            lblFutureValue.Text = futureValue.ToString("c");
        }
    }

    protected decimal CalculateFutureValue(int monthlyInvestment,
        decimal yearlyInterestRate, int years)
    {
        int months = years * 12;
        decimal monthlyInterestRate = yearlyInterestRate / 12 / 100;
        decimal futureValue = 0;
        for (int i = 0; i < months; i++)
        {
            futureValue = (futureValue + monthlyInvestment)
                * (1 + monthlyInterestRate);
        }
        return futureValue;
    }

    protected void btnClear_Click(object sender, EventArgs e)
    {
        ddlMonthlyInvestment.SelectedIndex = 0;
        txtInterestRate.Text = "";
        txtYears.Text = "";
        lblFutureValue.Text = "";
    }
}
```

## 展望

现在你已经读完本章，应该对 ASP.NET 应用程序的工作原理以及开发这些应用程序所需的软件有了总体了解。以此为背景，你已准备好学习如何开发自己的 ASP.NET 应用程序。你将在下一章开始该过程。

## 术语

| web application | Web 窗体 |
| :--- | :--- |
| web page | ASP (Active Server Pages) |
| client | 经典 ASP |
| web browser | 快速应用开发 (RAD) |
| web server | 模型-视图-控制器 (MVC) |
| network | 关注点分离 |
| intranet | 单元测试 |
| LAN (local area network) | FrontPage 服务器扩展 (FPSE) |
| Internet | 基于 Web 的分布式创作和版本控制 (WebDAV) |
| WAN (wide area network) | FTP 服务器 |
| ISP (Internet service provider) | 文件传输协议 (FTP) |
| URL (Uniform Resource Locator) | .NET Framework |
| protocol | .NET Framework 类库 |
| domain name | 公共语言运行库 (CLR) |
| path | 中间语言 (IL) |
| static web page | 编译 |
| HTML (Hypertext Markup Language) | 程序集 |
| HTTP request | 状态 |
| HTTP (HyperText Transfer Protocol) | 无状态协议 |
| HTTP response | 视图状态 |
| render HTML in the browser | 会话状态 |
| dynamic web page | Web 窗体 |
| application server | 服务器控件 |
| database server | aspx 代码 |
| DBMS (database management system) | 代码隐藏文件 |
| round trip | 页面指令 |
| IIS (Internet Information Services) | |

## 摘要

- Web 应用程序由客户端运行的一组网页、Web 服务器和网络组成。客户端使用 Web 浏览器从 Web 服务器请求网页。Web 服务器返回请求的页面。

