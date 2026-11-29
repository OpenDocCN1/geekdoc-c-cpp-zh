

ASP.NET Ajax Extensions 包含一组服务器端控件，这些控件不仅包含服务器代码，还包含在客户端运行的脚本代码。不过，你可能甚至不会注意到这一点，因为脚本由运行时和控件“自动”管理——你在设计器和代码隐藏文件中使用这些控件，就像使用任何其他 Web 控件一样。

旗舰控件是 ScriptManager 控件，它负责管理客户端组件、部分页面呈现、本地化、Web 服务的脚本资源，甚至可以管理你的自定义脚本。你必须将 ScriptManager 控件拖放到页面上，才能在页面上使用 Ajax 功能。

该组中最值得注意的控件是 UpdatePanel，它使你能够刷新页面的选定部分。你可以将几乎任何现有的 ASP.NET 控件嵌入到 UpdatePanel 中，它将以异步方式工作。作为服务器端开发人员，你不必担心客户端脚本；在大多数场景下，它都能正常工作。

如果你想通知用户后台当前正在运行异步请求，可以使用 UpdateProgress 控件。UpdateProgress 包含一个占位符，你可以用静态消息或进度图像填充它，当关联的 UpdatePanel 控件在后台执行请求时，它将自动显示。

有时你希望在定义的间隔将整页或 UpdatePanel 的内容发送到服务器。你可以使用 Timer 控件，它在客户端触发一个你可以在服务器上处理的事件。

要查看使用这些控件的简单场景，请创建一个带有 GridView 和 SqlDataSource 控件的 ASPX 页面，用于从 Northwind 数据库的 Customer 表中检索记录。为 GridView 启用排序和分页，并将 PageSize 设置为 30，以在页面上显示足够多的项目，使用户必须向下滚动才能访问分页控件并转到下一页。

![](img/82380937858cf194794c233587bd3c1e_883_0.png)

```xml
<asp:GridView runat="server"
    DataSourceID="NorthwindDS"
    AllowPaging="True" PageSize="30"
    AllowSorting="True" />
<asp:SqlDataSource ID="NorthwindDS" runat="server"
    ConnectionString="<%$ ConnectionStrings:Northwind %>"
    SelectCommand="SELECT [CompanyName], [ContactName] FROM [Customers]" />
```

代码文件 [2-ServerControls/Default.aspx] 可在 Wrox.com 上下载

如果你在浏览器中编译并尝试此示例，你会发现它按预期工作——记录按页显示，你可以滚动它们。但是，每次单击列标题或页码时，整页都会刷新。你会注意到快速闪烁，并且会丢失滚动上下文。

让我们使用 UpdatePanel 为该页面启用 Ajax！

你的第一步始终应该是从工具箱的 Ajax Extensions 组中拖动 ScriptManager，并将其放置在页面顶部。没有 ScriptManager，奇迹就不会发生，所以不要忘记它！接下来，从同一工具箱组中拖动 UpdatePanel 并将其放置在页面上。然后，选择 GridView 和 SqlDataSource 控件，并将其移动到 UpdatePanel 的灰色内容占位符中。如果你更喜欢在标记中操作，以下是设计器生成的代码：

```xml
<asp:ScriptManager runat="server" />
<asp:UpdatePanel runat="server" id="up">
    <ContentTemplate>
        <asp:GridView runat="server"
            DataSourceID="NorthwindDS"
            AllowPaging="True" PageSize="30"
            AllowSorting="True" />
        <asp:SqlDataSource ID="NorthwindDS" runat="server"
            ConnectionString="<%$ ConnectionStrings:Northwind %>"
            SelectCommand="SELECT [CompanyName], [ContactName] FROM [Customers]" />
    </ContentTemplate>
</asp:UpdatePanel>
```

如你所见，其中没有什么特别之处。UpdatePanel 是一个标准的服务器端控件，带有 ContentTemplate 子元素，可以包含任何其他控件，这些控件会被 UpdatePanel 自动启用 Ajax。你可以在浏览器中构建并尝试它，你会看到页面具有更加用户友好的行为。

为了进一步提升用户体验，你可以将 UpdateProgress 控件拖放到页面上，并输入任何文本作为其内容。然后，不要忘记转到“属性”窗口，将 AssociatedUpdatePanelID 属性设置为指向先前使用的 UpdatePanel，或在标记中执行相同操作，如下所示：

```xml
<asp:UpdateProgress runat="server" AssociatedUpdatePanelID="up">
    <ProgressTemplate>
        Refreshing...
    </ProgressTemplate>
</asp:UpdateProgress>
```

但是，如果你现在尝试，UpdateProgress 不会显示，因为服务器的响应返回得很快。你可以通过在服务器上的 Page_Load 事件处理程序中添加以下睡眠来模拟网络延迟或缓慢的响应呈现：

```csharp
protected void Page_Load(object sender, EventArgs e)
{
    System.Threading.Thread.Sleep( 3000 );
}
```

你甚至可以将 UpdateProgress 的 DisplayAfter 属性设置为 0，以强制在异步请求开始时立即显示其内容。

这是 ScriptManager、UpdatePanel 和 UpdateProgress 控件的基本用法。但是，所有这些控件都有其他属性（此处未介绍），使你能够使用它们来处理更复杂的场景（例如调用 Web 服务或将多个 UpdatePanel 相互连接）。因为它们是标准的 ASP.NET Web 控件，你可以从代码隐藏文件中修改其属性、订阅其事件并调用其方法。此外，这些控件高度依赖客户端脚本，客户端框架在设计时就考虑了可扩展性，因此你也可以在客户端处理事件或修改属性。

## 重构框架库

让我们暂时转换一下焦点，查看前一个示例中发送到客户端的呈现 HTML 代码。如果你在浏览器的“查看源代码”对话框中比较原始页面的标记与 Ajax 启用版本，你会清楚地看到一堆 <script> 标签被添加到了页面中。这些脚本引用由 ScriptManager 控件自动添加。

在早期版本的框架中，ScriptManager 的默认行为是自动添加对 Microsoft Ajax 库的引用，即使你不使用客户端库，ScriptManager 也非常方便，但你无法退出此功能。因为该库是以单体（且相对较大）的 JavaScript 文件实现的，副作用是页面大小显著增大，即使应用程序未使用客户端库。

在新的 4.0 版本中，这两个痛点都得到了解决。Microsoft Ajax 库现在以拆分的脚本文件形式实现，你可以选择代码依赖的框架子集。你可以通过其新的 MicrosoftAjaxMode 属性来微调 ScriptManager。该属性可以具有以下值之一：

- Enabled — 包含 Microsoft Ajax 库的所有脚本。出于兼容性原因，这是默认行为。

- Disabled — 如果你不使用 Microsoft Ajax 库，可以将 MicrosoftAjaxMode 属性设置为 Disabled，ScriptManager 将不会向页面呈现任何脚本引用。

- Explicit – 如果将 MicrosoftAjaxMode 属性设置为 Explicit，则必须手动添加所有引用。因为依赖项不会自动解析，你必须确保按它们相互引用的顺序包含所有具有相互依赖关系的脚本。

在 Explicit 模式下，可用的脚本名称如下：

- MicrosoftAjaxCore.js
- MicrosoftAjaxComponentModel.js
- MicrosoftAjaxSerialization.js
- MicrosoftAjaxGlobalization.js
- MicrosoftAjaxHistory.js
- MicrosoftAjaxNetwork.js
- MicrosoftAjaxWebForms.js
- MicrosoftAjaxWebServices.js
- MicrosoftAjaxApplicationServices.js
- MicrosoftAjaxTemplates.js (new for ASP.NET Ajax 4)
- MicrosoftAjaxAdoNet.js (new for ASP.NET Ajax 4)

图 19-3 显示了拆分脚本文件之间的依赖关系。

![](img/82380937858cf194794c233587bd3c1e_886_0.png)

图 19-3: Microsoft Ajax 库脚本及其依赖关系

例如，如果你想调用 TimeService.asmx Web 服务，但不使用模板、全球化、历史记录等，则可以这样配置 ScriptManager：

```xml
<asp:ScriptManager ID="ScriptManager1" runat="server"
    EnablePartialRendering="False"
    MicrosoftAjaxMode="Explicit">
    <CompositeScript>
        <Scripts>
            <asp:ScriptReference Name="MicrosoftAjaxCore.js" />
            <asp:ScriptReference Name="MicrosoftAjaxSerialization.js" />
            <asp:ScriptReference Name="MicrosoftAjaxNetwork.js" />
            <asp:ScriptReference Name="MicrosoftAjaxWebServices.js" />
        </Scripts>
```

