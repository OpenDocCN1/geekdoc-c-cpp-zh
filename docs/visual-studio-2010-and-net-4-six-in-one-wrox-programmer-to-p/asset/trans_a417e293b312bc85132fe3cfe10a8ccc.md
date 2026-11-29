

## TabContainer 控件

您可以使用 TabContainer 控件将页面组织为多个面板。TabContainer 是多个 TabPanel 控件的宿主。ActnControlSamples 项目包含一个 TabContainerSample 页面，该页面提供了与您在 FindAnExpertDemo 项目中构建的类似的专家视图。图 20-9 和图 20-10 显示了页面使用的 TabContainer 的两个选项卡。

![](img/82380937858cf194794c233587bd3c1e_962_0.png)

图 20-9: TabContainerSample.aspx 的 Data 选项卡

![](img/82380937858cf194794c233587bd3c1e_962_1.png)

图 20-10: TabContainerSample.aspx 的 Photo 选项卡

打开 TabContainerSample.aspx 页面以查看其详细信息。该页面使用 UpdatePanel 控件刷新 TabContainer 内容，触发方式是图 20-9 顶部可见的下拉列表中的选择更改。清单 20-10 显示了 TabContainer 控件的结构。

### 清单 20-10: TabContainerSample.aspx (代码摘录)

```
<asp:TabContainer ID="TabContainer1" runat="server"
    AutoPostBack="true"
    OnActiveTabChanged="TabContainer1_ActiveTabChanged">
    <asp:TabPanel ID="DataPanel" HeaderText="Data" runat="server">
        <ContentTemplate>
            <table>
                <tr valign="top">
                    <td>Expertise:</td>
                    <td>
                        <asp:Label ID="ExpertiseLabel" runat="server" Text="" />
                    </td>
                </tr>
                <tr valign="top">
                    <td>Description:</td>
                    <td>
                        <asp:Label ID="DescriptionLabel" runat="server" Text="" />
                    </td>
                </tr>
            </table>
        </ContentTemplate>
    </asp:TabPanel>
    <asp:TabPanel ID="PhotoPanel" HeaderText="Photo" runat="server">
        <ContentTemplate>
            <asp:Image ID="Photo" runat="server"
                Height="128px" Width="128px" />
            <br />
        </ContentTemplate>
    </asp:TabPanel>
</asp:TabContainer>
```

代码文件 [TabContainerSample.aspx] 可在 Wrox.com 上下载

您可以将零个、一个或多个 TabPanel 控件实例嵌入到 TabContainer 中。每个 TabPanel 可以在其 <ContentTemplate> 元素中定义多个子控件。您还可以捕获活动选项卡更改时的事件。清单 20-11 显示了属于 TabContainerSample.aspx 的代码。

### 清单 20-11: TabContainerSample.aspx.cs

```
using System;
using System.Web.UI;
using System.Web.UI.WebControls;

namespace ActnControlSamples
{
    public partial class TabContainerSample : System.Web.UI.Page
    {
        protected void Page_Load(object sender, EventArgs e)
        {
        }

        protected void ExpertList_SelectedIndexChanged(object sender, EventArgs e)
        {
            var fields = ExpertList.SelectedValue.Split('$');
            var explabel =
                Page.FindControl("TabContainer1$DataPanel$ExpertiseLabel") as Label;
            explabel.Text = fields[0];
            var photo =
                Page.FindControl("TabContainer1$DataPanel$DescriptionLabel") as Label;
            descrLabel.Text = fields[1];
            var photo =
                Page.FindControl("TabContainer1$PhotoPanel$Photo") as Image;
            photo.ImageUrl = "/Photos/" + fields[2] + ".png";
        }

        protected void TabContainer1_ActiveTabChanged(object sender, EventArgs e)
        {
            ActiveTabLabel.Text = TabContainer1.ActiveTab.ID;
        }

        protected void ExpertList_DataBound(object sender, EventArgs e)
        {
            ExpertList_SelectedIndexChanged(ExpertList, EventArgs.Empty);
            TabContainer1_ActiveTabChanged(ExpertList, EventArgs.Empty);
        }
    }
}
```

代码文件 [TabContainerSample.aspx.cs] 可在 Wrox.com 上下载

ExpertList_SelectedIndexChanged 事件处理程序方法拆分包含专家数据（例如 Expertise、Description 和 Photo）的 SelectedValue 字符串，这些数据由美元符号分隔，并使用这些值设置相应的标签和图像控件属性。请注意，TabPanel 内的控件无法直接访问，因为它们不在表示页面的类中具有成员字段。您可以使用 Page.FindControl 方法来寻址它们。例如，PhotoPanel 选项卡中标识符为 Photo 的控件可以通过地址 TabContainer1$PhotoPanel$Photo 来访问。

TabContainer1_ActiveTabChanged 事件处理程序显示所选选项卡的标识符。ExpertList 控件是一个数据绑定控件。一旦其内容被读取和设置，就会调用 ExpertList_DataBound 方法，并刷新 TabContainer 中的信息。

虽然清单 20-10 未显示此内容，但 TabContainer 和显示活动选项卡的标签被包装在 UpdatePanel 中，因此所有事件处理都异步发生。

TabContainer 控件包含几个有趣的属性，如表 20-3 所总结。

### 表 20-3: TabContainer 属性

| 属性 | 描述 |
|---|---|
| ActiveTabChanged | 回发后选项卡更改时，在服务器端触发此事件。 |
| OnClientActiveTabChanged | 要附加到客户端 tabChanged 事件的 JavaScript 函数的名称。 |
| CssClass | 用于为选项卡定义自定义外观和感觉的 CSS 类重写。 |
| ActiveTabIndex | 要显示的 TabPanel 的索引。 |
| Height | 设置选项卡主体的高度（不包括 TabPanel 标题）。 |
| Width | 设置选项卡主体的宽度。 |
| ScrollBars | 设置在 TabContainer 主体中显示滚动条的模式。值取自 ScrollBars 枚举类型（None、Horizontal、Vertical、Both、Auto）。 |
| TabStripPlacement | 指示是在容器上方还是下方呈现选项卡（Top、Bottom）。 |

可以通过表 20-4 中描述的属性来自定义 TabPanel 控件。

### 表 20-4: TabPanel 属性

| 属性 | 描述 |
|---|---|
| Enabled | 此标志指示是否默认显示 TabPanel 的选项卡。这可以在客户端更改。 |
| OnClientClick | 要附加到选项卡客户端单击事件的 JavaScript 函数的名称。 |
| HeaderText | 要在选项卡中显示的文本。 |
| HeaderTemplate | 用于呈现标题的单实例模板。 |
| ContentTemplate | 用于呈现主体的单实例模板。 |

## Accordion 控件

Accordion 控件允许您定义多个窗格并一次显示一个。它类似于拥有多个 CollapsiblePanelExtender 控件，但一次只能展开一个。Accordion 控件包含一个或多个 AccordionPane 控件。每个 AccordionPane 控件都有用于其标题和内容的模板。该控件也可以进行数据绑定。

创建 Accordion 控件非常简单。ActnControlSamples 项目的 Accordion.aspx 页面是带有三个 AccordionPane 的 Accordion 控件的一个很好的演示。清单 20-12 显示了控件的定义。

![](img/82380937858cf194794c233587bd3c1e_965_0.png)

### 清单 20-12: AccordionSample.aspx (代码摘录)

```
<asp:Accordion ID="Accordion1" runat="server"
    Width="300px"
    HeaderCssClass="header"
    HeaderSelectedCssClass="selectedheader"
    ContentCssClass="content"
    AutoSize="None">
    <Panes>
        <asp:AccordionPane ID="AccordionPane1" runat="server">
            <Header>Expert #1</Header>
            <Content>
This expert has been chief programmer at several enterprise
projects building business applications with Visual Basic.
He's especially strong in developing middleware components.
            </Content>
        </asp:AccordionPane>
        <asp:AccordionPane ID="AccordionPane2" runat="server">
            <Header>Expert #2</Header>
            <Content>
He works as a solution architect at GigaSystems Co. He
published a number of books in the last five years treating
C# architecture patterns.
            </Content>
        </asp:AccordionPane>
        <asp:AccordionPane ID="AccordionPane3" runat="server">
            <Header>Expert #3</Header>
            <Content>
She started her own company named VBToTheTop in 2003 and now
she's a well-known mentor for Visual Basic developers
working in Europe.
            </Content>
        </asp:AccordionPane>
    </Panes>
</asp:Accordion>
```

代码文件 [AccordionSample.aspx] 可在 Wrox.com 上下载

默认情况下，Accordion 控件不会为控件的元素分配任何特定样式。而且，没有样式，控件可以工作，但当您在网页中看到它时，您不会认为它具有任何交互性。图 20-11 显示了控件使用默认样式时的外观。

![](img/82380937858cf194794c233587bd3c1e_966_0.png)

您可以设置 HeaderCssClass、HeaderSelectedCssClass 和 ContentCssClass 属性，为控件提供更具吸引力（且直观）的外观，如图 20-12 所示。

当您单击其中一个标题时，控件会提供平滑动画来显示单击标题后面的内容。TransitionDuration 属性允许设置在 Accordion 窗格之间过渡所用的时间长度（以毫秒为单位）；默认值为 250。您可以设置 FramesPerSecond 属性以定义过渡动画中每秒的步骤数；默认值为 30。使用 FadeTransitions 标志，您可以影响在过渡时是否淡入淡出 Accordion 窗格。

![](img/82380937858cf194794c233587bd3c1e_966_1.png)

