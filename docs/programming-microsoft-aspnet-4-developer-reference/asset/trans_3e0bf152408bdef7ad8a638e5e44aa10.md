

随后，它不具备与 ASP.NET 面板相同的功能集，例如滚动、样式设置、换行和内容管理。

UpdatePanel 控件直接派生自 Control，这意味着它仅仅是一个 Ajax 感知的子控件容器。它不提供任何与用户界面相关的设施。所需的任何样式和格式都应通过子控件提供。相比之下，该控件拥有多个属性来控制页面更新，并且还公开了客户端对象模型。请参阅以下经典 ASP.NET 代码：

```
<asp:GridView ID="GridView1" runat="server"
DataSourceID="ObjectDataSource1"
AllowPaging="True"
AutoGenerateColumns="False">
<Columns>
<asp:BoundField DataField="ID" HeaderText="ID" />
<asp:BoundField DataField="CompanyName" HeaderText="Company" />
<asp:BoundField DataField="Country" HeaderText="Country" />
</Columns>
</asp:GridView>
<asp:ObjectDataSource ID="ObjectDataSource1" runat="server"
TypeName="YourApp.DAL.Customers"
SelectMethod="LoadAll" />
```

每当您单击查看新页面、编辑记录或按列排序时，此代码都会导致回发。因此，即使网格仅占页面的一小部分，整个页面也会被重新绘制。使用部分呈现，您只需将前面的标记用 UpdatePanel 控件包装起来，如下所示：

```
<asp:UpdatePanel ID="UpdatePanel1" runat="server">
<ContentTemplate>
...
</ContentTemplate>
</asp:UpdatePanel>
```

此外，您需要向页面添加一个 ScriptManager 控件。这就是部分呈现的精髓。它神奇地就能工作。嗯，不只是神奇，但它能工作。

> 注意 从这个简单而有效的示例中，您可能会认为只需用 UpdatePanel 控件包围整个页面主体即可完成。如果您这样做，它当然能工作。不过，它可能并不特别高效。在最坏的情况下，您需要的带宽与经典 ASP.NET 相同；然而，您仍然为用户提供了无限更好的体验，因为页面的只有部分实际上会刷新。正如我们在本章余下部分将学到的，部分呈现提供了多个属性来优化整体行为和性能。然而，大多数用户仅对部分页面呈现的效果就非常满意了。

## 控件的编程接口

表 20-5 详细介绍了在 UpdatePanel 控件上定义的属性，这些属性构成了开发者可以控制的控件行为的各个方面。

### 表 20-5 UpdatePanel 控件的属性

| Property | Description |
| :--- | :--- |
| ChildrenAsTriggers | 指示来自子控件的回发是否会导致 UpdatePanel 刷新。此属性默认设置为 true。当此属性为 false 时，将忽略来自子控件的回发。当 UpdateMode 属性设置为 Always 时，不能将此属性设置为 false。 |
| ContentTemplate | 一个模板属性，定义在呈现 UpdatePanel 时显示的内容。 |
| ContentTemplateContainer | 检索动态创建的模板容器对象。您可以使用此对象以编程方式向 UpdatePanel 添加子控件。 |
| IsInPartialRendering | 指示面板是否正在作为异步回发的一部分进行更新。请注意，此属性专为控件开发者设计。页面作者应忽略它。 |
| RenderMode | 指示面板的内容将呈现为块级 `<div>` 标签还是内联 `<span>` 标签。该属性的可行值——Block 和 Inline——定义在 UpdatePanelRenderMode 枚举中。默认值为 Block。 |
| UpdateMode | 获取或设置控件的呈现模式，通过确定在什么条件下面板会更新。可行值——Always 和 Conditional——来自 UpdatePanelUpdateMode 枚举。默认值为 Always。 |
| Triggers | 定义触发器对象的集合，每个触发器代表导致面板自动刷新的事件。 |

对于 IsInPartialRendering 只读布尔属性，还需要多加说明。它指示 UpdatePanel 控件的内容是否正在更新。从这个描述来看，这似乎是一个相当有用的属性。尽管如此，如果您在代码隐藏类中定义的任何处理程序内读取其值，您会发现该值始终为 false。

如前所述，IsInPartialRendering 是专为控件开发者设计的属性。因此，它仅在呈现时才会被赋予正确的值——也就是说，远在您可以从代码隐藏类中捕获的 PreRender 事件之后。创建 UpdatePanel 控件自定义版本的开发者可能会重写 Render 方法。在此上下文中，他们可以利用该属性来确定控件是在完整页面刷新中呈现，还是在部分呈现操作中呈现。

作为页面作者，如果您只需要知道页面的一部分是否因 AJAX 回发而正在更新，请使用 ScriptManager 控件上的 IsAsyncPostBack 布尔属性。

> 注意 与任何其他 ASP.NET AJAX 功能一样，部分呈现需要页面中有一个 ScriptManager 控件。但是，必须将管理器上的 EnablePartialRendering 属性设置为 true——这是默认情况。如果此属性设置为 false，UpdatePanel 控件将像普通面板一样工作。

## 以编程方式填充面板

可更新面板的内容是通过模板属性——ContentTemplate 属性来定义的。就像 ASP.NET 控件中的任何其他模板属性一样，ContentTemplate 可以以编程方式设置。请参阅以下页面片段：

```
<asp:ScriptManager ID="ScriptManager1" runat="server" />
<asp:UpdatePanel ID="UpdatePanel1" runat="server">
    <%-- Left empty deliberately. Will be filled out programmatically --%>
</asp:UpdatePanel>
```

在代码隐藏页面的 PreInit 事件中，您可以以编程方式设置 ContentTemplate，如下所示：

```
protected void Page_PreInit(object sender, EventArgs e)
{
    // You could also read the URL of the user control from a configuration file
    string ascx = "customerview.ascx";
    UpdatePanel1.ContentTemplate = this.LoadTemplate(ascx);
}
```

不允许在 PreInit 事件之后设置内容模板。但是，在呈现阶段之前的任何时间，您都可以以编程方式添加子控件。在 ASP.NET 中，要添加或删除子控件，通常使用父控件的 Controls 属性，如下所示：

```
UpdatePanel1.Controls.Add(new LiteralControl("Test"));
```

如果您尝试以编程方式向 UpdatePanel 的 Controls 集合添加子控件——如上述代码片段所示——您得到的只是一个运行时异常。您应该改用 ContentTemplateContainer 属性。原因是您真正想要做的是向内容模板添加或删除控件，而不是直接向 UpdatePanel 添加。这就是 Controls 不起作用，而您必须选择模板的实际容器的原因。以下代码展示了如何以编程方式填充内容模板：

```
public partial class _Default : System.Web.UI.Page
{
    private Label Label1;

    protected void Page_Load(object sender, EventArgs e)
    {
        var updatePanel = new UpdatePanel();
        updatePanel.ID = "UpdatePanel1";

        // Define the button
        var button1 = new Button();
        button1.ID = "Button1";
        button1.Text = "What time is it?";
        button1.Click += new EventHandler(Button1_Click);

        // Define the literals
        var lit = new LiteralControl("<br>");

        // Define the Label
        var label1 = new Label();
        label1.ID = "Label1";
        label1.Text = "{time}";

        // Link controls to the UpdatePanel
        updatePanel.ContentTemplateContainer.Controls.Add(button1);
        updatePanel.ContentTemplateContainer.Controls.Add(lit);
        updatePanel.ContentTemplateContainer.Controls.Add(label1);

        // Add the UpdatePanel to the list of form controls
        this.Form.Controls.Add(updatePanel1);
    }

    protected void Button1_Click(object sender, EventArgs e)
    {
        Label1.Text = DateTime.Now.ToShortTimeString();
    }
}
```

您可以在生命周期的任何时间向页面添加 UpdatePanel 控件。同样，您可以在任何时间向现有面板添加控件。但是，您不能在页面的 PreInit 事件之后以编程方式设置内容模板。

## 主页和可更新区域

您可以安全地在主页中使用 UpdatePanel 控件。大多数时候，使用可更新面板既简单又无缝。不过，有一些情况值得进一步说明。

