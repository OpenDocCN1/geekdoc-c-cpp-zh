

## 默认窗体的代码隐藏文件 (Default.aspx.cs)

```
using System;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;
// the rest of the default using directives

namespace Ch01FutureValue
{
    public partial class Default : System.Web.UI.Page
    {
        protected void Page_Load(object sender, EventArgs e)
        {
            if (!IsPostBack)
                for (int i = 50; i <= 500; i += 50)
                    ddlMonthlyInvestment.Items.Add(i.ToString());
        }

        protected void btnCalculate_Click(object sender, EventArgs e)
        {
            if (IsValid) {
                int monthlyInvestment =
                    Convert.ToInt32(ddlMonthlyInvestment.SelectedValue);
                decimal yearlyInterestRate =
                    Convert.ToDecimal(txtInterestRate.Text);
                int years = Convert.ToInt32(txtYears.Text);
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
    } // end class
} // end namespace
```

## 透视

读完本章后，您应该对 ASP.NET 应用程序的工作原理以及开发这些应用程序所需的软件有总体了解。在此基础上，您已准备好学习如何开发自己的 ASP.NET 应用程序。您将在下一章开始该过程。

## 术语

- Web 应用程序
- 网页
- 客户端
- Web 浏览器
- Web 服务器
- 网络
- 内网
- LAN (局域网)
- 互联网
- WAN (广域网)
- ISP (互联网服务提供商)
- URL (统一资源定位符)
- 协议
- 域名
- 路径
- 静态网页
- HTML (超文本标记语言)
- HTTP 请求
- HTTP (超文本传输协议)
- HTTP 响应
- 在浏览器中呈现 HTML
- 动态网页
- 应用程序服务器
- 数据库服务器
- DBMS (数据库管理系统)
- 往返
- IIS (互联网信息服务)
- Web 窗体
- ASP (活动服务器页面)
- 经典 ASP
- RAD (快速应用程序开发)
- MVC (模型-视图-控制器)
- 关注点分离
- 单元测试
- Web 应用程序项目
- Web 站点项目
- WebDAV (基于 Web 的分布式创作和查看)
- FTP 服务器
- FTP (文件传输协议)
- .NET Framework
- .NET Framework 类库
- CLR (公共语言运行库)
- IL (中间语言)
- 编译
- 程序集
- 状态
- 无状态协议
- 视图状态
- 会话状态
- Web 窗体
- 服务器控件
- aspx 代码
- 代码隐藏文件
- 设计器文件
- 页面指令

## 摘要

- Web 应用程序由客户端运行的一组网页、Web 服务器和网络组成。客户端使用 Web 浏览器从 Web 服务器请求网页。Web 服务器返回所请求的页面。
- 局域网 (LAN) 或内网连接彼此相近的计算机。相比之下，互联网由许多广域网 (WAN) 组成。
- 访问网页的一种方法是将 URL (统一资源定位符) 键入浏览器的地址栏并按 Enter。URL 由协议 (通常是 HTTP)、域名、路径和文件名组成。
- 要请求网页，Web 浏览器向 Web 服务器发送 HTTP 请求。然后，Web 服务器获取所请求页面的 HTML，并在 HTTP 响应中将其发送回浏览器。最后，浏览器将 HTML 呈现为网页。
- 静态网页是每次检索时都相同的页面。相比之下，动态网页的 HTML 由服务器端程序生成，因此其 HTML 可以从一个请求变到另一个请求。无论哪种情况，HTML 都会返回到浏览器。
- 对于 ASP.NET 应用程序，Web 服务器通常是 Internet Information Services (IIS)，ASP.NET 是应用程序服务器。Web 服务器还可以使用 SQL Server 等数据库管理系统 (DBMS)。
- 开发 ASP.NET 应用程序的一种方法是使用 Web 窗体。这与使用 Windows 窗体类似，并鼓励快速应用程序开发 (RAD)。
- 开发 ASP.NET 应用程序的另一种方法是使用 ASP.NET MVC (模型-视图-控制器)。它提供更好的关注点分离和单元测试。
- 在自己的计算机上开发 ASP.NET 应用程序，需要 Windows 7 或更高版本、Microsoft .NET Framework 4.5.2 或 4.6、Visual Studio 2015、IIS Express、SQL Server Express LocalDB 等 DBMS 以及一个或多个浏览器。
- .NET Framework 提供 ASP.NET 应用程序用于访问操作系统和计算机硬件的服务。其主要组件是类库和公共语言运行库 (CLR)。
- HTTP 被称为无状态协议，因为它不会跟踪往返之间的数据 (状态)。但是，ASP.NET 提供了五种跟踪状态的方法，包括视图状态和会话状态。
- ASP.NET 应用程序中的页面称为 Web 窗体。它们包含下拉列表、文本框、标签和按钮等服务器控件。
- ASP.NET 应用程序中的每个页面都包含用于 HTML 和服务器控件的 aspx 文件、用于代码隐藏文件中 C# 的 aspx.cs 文件，以及用于设计器文件中生成的 C# 代码的 aspx.designer.cs 文件。
- 在运行 Web 窗体之前，其 aspx 和 C# 文件会被编译成一个由公共语言运行库 (CLR) 运行的中间语言 (IL) 组成的程序集。

## 在做本书练习之前...

在做本书练习之前，您应该安装本书所需的软件以及本书的可下载应用程序。附录 A 显示了如何执行此操作。

## 练习 1-1 使用 Visual Studio 运行未来值应用程序

在本练习中，您将运行未来值应用程序。这将测试您是否已成功安装本书所需的软件和应用程序。

## 启动 Visual Studio 并打开未来值应用程序

1. 启动 Visual Studio。
2. 使用 File->Open->Project/Solution 命令。在显示的对话框中，导航到以下文件夹：
  C:\aspnet46_cs\Ex01FutureValue
  然后，选择 Ch01FutureValue.sln 文件并单击“打开”按钮。

## 运行未来值应用程序

3. 按 F5 运行应用程序。这将在 Visual Studio 的默认 Web 浏览器中显示未来值窗体。
4. 在不更改显示的值的情况下，单击“计算”按钮。这将启动一个回发，返回带有计算结果的页面。
5. 单击“清除”按钮以清除文本框控件中的值。
6. 再次单击“计算”按钮。然后，注意显示的错误消息。这些消息由验证控件生成。
7. 再次单击“清除”按钮。注意错误消息消失了。这是因为“清除”按钮的 CausesValidation 属性设置为 False。
8. 从下拉列表中选择投资金额，输入大于 20 的年利率和大于 45 的年数。然后，单击“计算”按钮以查看显示的错误消息。
9. 将利率更改为 5，将年数更改为 30。然后，单击“计算”按钮以查看未来值是否显示，这意味着输入有效。
10. 如果愿意，可以自行实验。完成后，关闭浏览器，然后使用 File->Close Solution 命令关闭 Web 应用程序。然后，关闭 Visual Studio。

