

图 20-1。Debug 文件夹还包含此程序集的 Debug 生成版本。

可以通过将控件添加到工具箱，轻松将工具包与 Visual Studio 集成。在 Visual Studio 2010 中打开 ASP.NET Web 应用程序项目，或创建 ASP.NET 空 Web 应用程序项目。向其中添加一个新 Web 窗体，并为其命名，例如 Default.aspx。

![](img/82380937858cf194794c233587bd3c1e_936_0.png)

图 20-1：ASP.NET AJAX 库文件夹结构中的 Ajax 控件工具包

打开一个 .aspx 文件（例如 Default.aspx），以便显示 Visual Studio 的工具箱。右键单击任何工具栏选项卡（例如 AJAX 扩展选项卡），并运行“添加选项卡”命令。将出现一个新的空选项卡。将其命名为“Ajax 控件工具包”。这个选项卡只是控件的占位符，因为它目前还不包含任何控件。右键单击此选项卡并运行“选择项”命令。

当“选择工具箱项”对话框出现时，选择“.NET Framework 组件”选项卡。单击“浏览”按钮，并从图 20-1 所示的 Release 文件夹中选择 AjaxControlToolkit.dll。Visual Studio 将提醒您，您正在添加从网络位置下载的文件，这可能会对您的计算机造成潜在危害。确认您确实要加载它。AjaxControlToolkit.dll 中找到的新控件将在对话框中被选中，并标记为要添加到选项卡。单击“确定”按钮关闭对话框，Visual Studio 将程序集中找到的所有控件添加到选项卡，如图 20-2 所示。

![](img/82380937858cf194794c233587bd3c1e_936_1.png)

图 20-2：带有新添加控件的 Ajax 控件工具包选项卡

当然，在图 20-2 中您只能看到添加的控件的一部分。Ajax 控件工具包提供了 40 多个您可以添加到网页的控件。

## 工具包安装的控件

查看控件名称时，您会发现有两种类型：

- 标准控件 — 它们具有简单的名称，例如 Rating、Accordion、Editor、TabContainer 等。这些是简单控件，其工作方式与任何其他标准 ASP.NET 控件相同。您可以从工具箱将它们拖动到 ASP.NET 页面的设计视图或源视图中。

- 控件扩展器 — 它们很容易识别，因为按照惯例，它们的名称以“Extender”结尾（只有少数例外）。正如名称所示，控件扩展器扩展现有控件的功能。例如，ConfirmButtonExtender 扩展标准 ASP.NET Button 控件。它更改 Button 控件的行为，以便在单击 Button 时显示确认对话框。

## 升级到新版本

如果您已经安装了旧版本的工具包，或者已下载新版本并希望将项目更改为使用后者，可以按照以下几个推荐步骤来避免烦人的版本控制问题：

- 1. 打算升级的 ASP.NET Web 项目（或解决方案），并删除对 AjaxControlToolkit.dll 程序集的所有引用。
- 2. 在解决方案资源管理器中右键单击项目，并从 Windows 资源管理器运行“打开文件夹”命令。资源管理器打开后，进入 bin 文件夹并删除 AjaxControlToolkit.dll。
- 3. 向项目中添加一个新的 Dummy.aspx 文件。转到工具箱，右键单击 Ajax 控件工具包选项卡。运行“删除选项卡”命令以移除先前添加的所有工具包控件。
- 4. 按照前面描述的步骤，将新版本工具包的控件再次添加到工具箱。
- 5. 从 Ajax 控件工具包选项卡暂时拖动一个简单控件（例如 ComboBox）到 Dummy.aspx。Visual Studio 将添加对 AjaxControlToolkit 程序集的引用（当然，是您刚刚安装的新版本）。
- 6. 删除 Dummy.aspx。

如果解决方案中有多个 ASP.NET Web 应用程序项目，请对每个项目重复这些步骤。当然，您只需从工具箱中删除一次 Ajax 控件工具包选项卡，然后添加新控件一次即可。

## 使用工具包创建简单 Web 应用程序

开始使用工具包的最佳方法是创建一个简单的应用程序。在本节中，您将修改 FindAnExpertDemo 示例项目，该项目可从此书的配套网站 (www.wrox.com) 下载。

## FindAnExpertDemo 项目

FindAnExpertDemo 是一个非常简单的 ASP.NET 应用程序，用于显示所选专家的信息。页面上有两个下拉列表。第一个允许您选择专业领域。第二个下拉列表中填充了具有所选专业领域的人员姓名。当您选择其中一人时，将显示该专家的照片和简短描述。图 20-3 展示了该应用程序的运行情况。

![](img/82380937858cf194794c233587bd3c1e_937_0.png)

每次从第一个下拉列表中选择新的专业领域时，都会发起回发以填充具有所选专业领域的专家列表。

启动 Visual Studio 2010 并打开 FindAnExpertDemo 项目。该应用程序的用户界面 (UI) 非常简单。它仅使用少数几个标准 ASP.NET 控件，如清单 20-1 所示。

### 清单 20-1：FindAnExpertDemo 项目的 Default.aspx

```
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Default.aspx.cs"
    Inherits="FindAnExpertDemo.Default" %>

<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
    "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title>Find an Expert Demo</title>
</head>
<body>
    <form id="form1" runat="server">
    <div>
    <table>
        <tr>
        <td>
            Select an expertise:
        </td>
        </tr>
        <tr>
        <td>
            <asp:DropDownList ID="ExpertiseList" runat="server" AutoPostBack="true"
                OnSelectedIndexChanged="ExpertiseList_SelectedIndexChanged">
            </asp:DropDownList>
        </td>
        </tr>
        <tr>
        <td>
            Select the expert:
        </td>
        </tr>
        <tr>
        <td>
            <asp:DropDownList ID="ExpertList" runat="server" AutoPostBack="true"
                OnSelectedIndexChanged="ExpertList_SelectedIndexChanged">
            </asp:DropDownList>
        </td>
        </tr>
    </table>
    </div>
    </form>
    <table>
    <tr>
    <td>
        <asp:Label ID="Description" runat="server" Text=""/></asp:Label>
    </td>
    </tr>
    <td>
        <asp:Image ID="Photo" runat="server" />
    </td>
</tr>
</table>
</div>
</form>
</body>
</html>
```

代码文件 [Default.aspx] 可在 Wrox.com 上下载

下拉列表的内容通过 `DataAccess` 类从数据库读取，该类的蓝图如清单 20-2 所示。您可以通过打开 `DataAccess.cs` 文件来查看清单中省略的方法体。

### 清单 20-2：DataAccess.cs（代码摘录）

```
using System.Collections.Generic;
using System.Data;
using System.Data.OleDb;
using System.Web;

namespace FindAnExpertDemo
{
    public class Expertise
    {
        public int Id { get; set; }
        public string Name { get; set; }
    }

    public class Expert
    {
        public int Id { get; set; }
        public string Name { get; set; }
        public int ExpertiseId { get; set; }
        public string Description { get; set; }
        public string Photo { get; set; }
    }

    public class DataAccess
    {
        private HttpServerUtility _Server;

        public DataAccess(HttpServerUtility server)
        {
            _Server = server;
        }

    public IEnumerable<Expertise> GetExpertiseList()
    {
        // ...
    }
}

public IEnumerable<Expert> GetExpertList(string expertise)
{
    // ...
}

private OleDbConnection GetDataConnection()
{
    // ...
}
}
}
```

代码文件 [DataAccess.cs] 可在 Wrox.com 上下载

UI 逻辑位于 Default.aspx.cs 文件中。此逻辑非常简单。仅定义了三个事件处理程序方法，如清单 20-3 所示。

### 清单 20-3：Default.aspx.cs

```
using System;
using System.Collections.Generic;
using System.Web.UI.WebControls;

namespace FindAnExpertDemo
{
    public partial class Default : System.Web.UI.Page
    {
        protected void Page_Load(object sender, EventArgs e)
        {
            if (!IsPostBack)
            {
                var da = new DataAccess(Server);
                foreach (var item in da.GetExpertiseList())
                {
                    ExpertiseList.Items.Add(new ListItem(item.Name, item.Id.ToString()));
                }
                Photo.Visible = false;
                if (ExpertiseList.Items.Count > 0)
                {
                    ExpertiseList.SelectedIndex = 0;
                    ExpertiseList_SelectedIndexChanged(ExpertiseList, EventArgs.Empty);
                }
            }
        }
    }
}
```

