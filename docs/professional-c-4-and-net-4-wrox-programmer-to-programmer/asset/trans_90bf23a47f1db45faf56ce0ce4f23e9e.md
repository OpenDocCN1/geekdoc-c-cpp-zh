

![](img/70ec1e507fa16a933b9a183760a019c9_1276_0.png)

图 41-11

![](img/70ec1e507fa16a933b9a183760a019c9_1276_1.png)

图 41-12

可以使用此界面编辑并应用 Web 部件的属性值。

更改后，请通过注销并以不同用户身份登录，然后切换回第一个用户，确认更改已为用户存储。

## Web 部件宿主页面代码

现在，您可能认为此功能需要大量代码。事实上，本示例中的代码非常简单。查看 Web 部件页面的代码。<form> 元素以 WebPartManager 控件开始：

```
<form id="form1" runat="server">
    <asp:WebPartManager ID="WebPartManager1" runat="server">
        <OnDisplayModeChanged="WebPartManager1_DisplayModeChanged">
        <StaticConnections>
            <asp:WebPartConnection ID="dateConnection"
                ConsumerConnectionPointID="DateConsumer"
                ConsumerID="EventListControl1"
                ProviderConnectionPointID="DateProvider"
                ProviderID="DateSelectorControl1" />
        </StaticConnections>
    </asp:WebPartManager>
</form>
```

此控件的 DisplayModeChanged 事件有一个事件处理程序，用于显示或隐藏页面底部的编辑器 <div>。此外，还规定了 Date 和 Events Web 部件之间的静态连接。这是通过在这两个 Web 部件的用户控件中为连接定义命名端点，并在此处引用这些端点来实现的。您很快将看到这方面的代码。

接下来，定义了标题、显示模式更改器和重置链接：

```
<div class="mainDiv">
    <div class="pageDivs">
        <h1>
            Display Mode
        </h1>
        <asp:DropDownList ID="displayMode" runat="server" AutoPostBack="True"
            OnSelectedIndexChanged="displayMode_SelectedIndexChanged" />
        <br />
        <asp:LinkButton runat="server" ID="resetButton" Text="Reset Layout"
            OnClick="resetButton_Click" />
        <br />
        <br />
    </div>
</div>
```

显示模式下拉列表在 Page_Load() 事件处理程序中使用 WebPartManager1.SupportedDisplayModes 属性填充。重置按钮使用 WebPartManager1.Personalization.ResetPersonalizationState() 方法重置当前用户的个性化状态。

接下来是三个 WebPartZone 控件，每个控件都包含作为 Web 部件加载的用户控件：

```
<div class="innerDiv">
    <div class="zoneDiv">
        <asp:WebPartZone ID="LeftZone" runat="server">
            <ZoneTemplate>
                <uc1:DateSelectorControl ID="DateSelectorControl1" runat="server"
                    title="Date" />
            </ZoneTemplate>
        </asp:WebPartZone>
    </div>
    <div class="zoneDiv">
        <asp:WebPartZone ID="CenterZone" runat="server">
            <ZoneTemplate>
                <uc2:EventListControl ID="EventListControl1" runat="server"
                    title="Events" />
            </ZoneTemplate>
        </asp:WebPartZone>
    </div>
    <div class="zoneDiv">
        <asp:WebPartZone ID="RightZone" runat="server">
            <ZoneTemplate>
                <uc4:UserInfo ID="UserInfo1" runat="server" title="User Info" />
            </ZoneTemplate>
        </asp:WebPartZone>
    </div>
</div>
```

最后，您有 EditorZone 和 CatalogZone 控件，分别包含 AppearanceEditor 控件以及 PageCatalogPart 和 DeclarativeCatalogPart 控件：

```
<asp:PlaceHolder runat="server" ID="editPit" Visible="false">
    <div class="footerDiv">
        <asp:EditorZone ID="EditorZone1" runat="server">
            <ZoneTemplate>
                <asp:AppearanceEditorPart ID="AppearanceEditorPart1"
                    runat="server" />
            </ZoneTemplate>
        </asp:EditorZone>
    </div>
    <div class="footerDiv">
        <asp:CatalogZone ID="CatalogZone1" runat="server">
            <ZoneTemplate>
                <asp:PageCatalogPart ID="PageCatalogPart1" runat="server" />
                <asp:DeclarativeCatalogPart ID="DeclarativeCatalogPart1"
                    runat="server">
                    <WebPartsTemplate>
                        <uc3:LinksControl ID="LinksControl1" runat="server"
                            title="Links" />
                    </WebPartsTemplate>
                </asp:DeclarativeCatalogPart>
            </ZoneTemplate>
        </asp:CatalogZone>
    </div>
</asp:PlaceHolder>
</div>
</div>
```

DeclarativeCatalogPart 控件包含第四个用户控件，即用户可以添加到页面的 Links 控件。

## Web 部件代码

Web 部件的代码同样简单。例如，Links Web 部件仅包含以下代码：

```
<%@ Control Language="C#" AutoEventWireup="true" CodeFile="LinksControl.ascx.cs" Inherits="LinksControl" %>
<asp:label id="msg" runat="server" />
<a href="http://www.msn.com/" >MSN</a>
<br />
<a href="http://www.microsoft.com/" >Microsoft</a>
<br />
<a href="http://www.wrox.com/" >Wrox Press</a>
```

代码片段 PCSWebParts/LinksControl.ascx

无需额外标记即可使此用户控件作为 Web 部件工作。此处唯一需要注意的是，用于用户控件的 <uc3:LinksControl> 元素（如在 Default.aspx 中使用）具有一个 title 属性——尽管用户控件没有 Title 属性。此属性由 DeclarativeCatalogPart 控件用于推断要为 Web 部件显示的标题（您可以在运行时使用 AppearanceEditorPart 对其进行编辑）。

## 连接控件

Date 和 Events 控件之间的连接是通过从 DateSelectorControl 向 EventListControl 传递接口引用来实现的（这些 Web 部件使用的两个用户控件类）：

```
```csharp
public interface IDateProvider
{
    SelectedDatesCollection SelectedDates
    {
        get;
    }
}
```
```

代码片段 PCSWebParts/App/Code/IDateProvider.cs

DateSelectorControl 支持此接口，因此可以通过 this 传递 IDateProvider 的实例。引用由 DateSelectorControl 中的端点方法传递，该方法使用 ConnectionProvider 特性进行装饰：

```
```csharp
[ConnectionProvider("Date Provider", "DateProvider")]
public IDateProvider ProvideDate()
{
    return this;
}
```
```

代码片段 PCSWebParts/DateSelectorControl.aspx.cs

仅需此即可将 Web 部件标记为提供程序控件。然后可以通过其端点 ID 引用提供程序，在此例中为 DateProvider。

要使用提供程序，请使用 ConnectionConsumer 特性装饰 EventListControl 中的使用者方法：

```
```csharp
[ConnectionConsumer("Date Consumer", "DateConsumer")]
public void GetDate(IDateProvider provider)
{
    this.provider = provider;
    IsConnected = true;
    SetDateLabel();
}
```
```

代码片段 PCSWebParts/EventListControl.aspx.cs

此方法存储传递的 IDateProvider 接口引用，设置一个标志，并更改控件中的标签文本。

本示例中没有太多内容可供查看。有一些次要的代码格式化部分，以及 Page_Load() 中事件处理程序的详细信息，但这里您真正不需要查看这些内容。您可以通过查看本章的可下载代码进一步研究。

然而，Web 部件远不止这些。Web 部件框架功能极其强大且丰富。整本书都专门介绍此主题。不过，希望本节能让您了解 Web 部件，并揭开其部分功能的神秘面纱。

## ASP.NET AJAX

Web 应用程序编程不断变化和改进。如果您在互联网上花费大量时间，可能已经注意到，较新的网站在可用性方面比旧网站好得多。当今许多最佳网站提供丰富的用户界面，感觉几乎与 Windows 应用程序一样响应迅速。他们通过使用客户端处理来实现这一点，主要通过 JavaScript 代码，并越来越多地通过一种称为 Ajax 的技术。

