
通过使用 GetLocalResourceObject 访问文件。使用 GetLocalResourceObject 时，只需将键名作为参数传入，如下所示：
GetLocalResourceObject("Label2Answer")
在将 Default.aspx 页面的代码就位并完成资源文件后，您可以运行该页面，在文本框中输入姓名，然后单击“提交姓名”按钮以获取响应，如图 27-13 所示。

幕后发生了什么，导致页面以这种方式构建？首先，仅提供两个资源文件——Default.aspx.resx 和 Default.aspx.fi-FI.resx。Default.aspx.resx 资源文件是不变区域性资源文件，而 Default.aspx.fi-FI.resx 资源文件则针对特定区域性 (fi-FI)。由于请求 Default.aspx 页面的浏览器将首选区域性设置为 en-US，ASP.NET 找到了 Default.aspx 页面的本地资源。随后，ASP.NET 检查是否存在针对 en-US 区域性的 Default.aspx 页面特定版本。由于不存在针对 en-US 区域性的特定页面，ASP.NET 检查是否存在 EN 中性（中性区域性）特定页面。未找到针对 EN 中性区域性的页面后，ASP.NET 被迫使用 Default.aspx.resx 的不变区域性资源文件，从而生成了图 27-13 所示的页面。

如果您现在将 IE 语言首选项设置为 fi-FI 并重新运行 Default.aspx 页面，您将看到页面的芬兰语版本，如图 27-14 所示。

![](img/855329d412afe94041d9d66af91073f1_963_0.png)

FIGURE 27-13

![](img/855329d412afe94041d9d66af91073f1_963_1.png)

FIGURE 27-14

在此情况下，由于已将 IE 语言首选项设置为 fi-FI，您将看到此区域性的页面，而非先前显示的不变区域性页面。ASP.NET 通过使用 Default.aspx.fi-FI.resx 资源文件找到了此特定区域性。

您可以看到，所有已翻译并放置在资源文件中的控件属性都会由 ASP.NET 自动使用，包括 IE 标题栏中显示的页面标题。

## 通常首选中性区域性

使用本示例的资源文件时，请注意其中一个资源针对特定区域性。Default.aspx.fi-FI.resx 文件针对特定区域性——即在芬兰使用的芬兰语。另一种选择是使此文件不针对特定区域性，而是针对中性区域性。为此，只需将文件命名为 Default.aspx.FI.resx。在此情况下，这没有任何区别，因为没有其他国家使用芬兰语，但对于德语、西班牙语或法语等在多个国家使用的语言，这样做是有意义的。

例如，如果您打算为 Default.aspx 页面提供西班牙语版本，可以将其构建为特定区域性，例如 Default.aspx.es-MX.resx。此构建针对在墨西哥使用的西班牙语。在此配置下，如果有人使用 es-MX 语言设置请求 Default.aspx 页面，该用户将获得此资源文件的内容。如果请求者的设置为 es-ES，他或她将不会获得 Default.aspx.es-MX.resx 资源文件，而是获得 Default.aspx.resx 的不变区域性资源文件。如果您打算为网站或任何页面仅进行单一翻译，请将资源文件构建为中性区域性，而非特定区域性。

如果您拥有资源文件 Default.aspx.es.resx，那么无论最终用户的首选设置是 es-MX、es-ES 甚至 es-AR，都无关紧要——该用户将获得相应的 ES 中性区域性页面版本。

## 全局资源

除了仅使用专门处理 ASP.NET 应用程序中特定页面的本地资源外，您还可以创建可跨多个页面使用的全局资源。要创建可在整个应用程序中使用的资源文件，请在 Visual Studio 的解决方案资源管理器中右键单击解决方案，然后选择“添加新项”。在“添加新项”对话框中，选择“资源文件”。Visual Studio 会提示您将此文件放置在名为 App_GlobalResources 的新文件夹中。您会发现示例代码下载中已存在此文件。同样，您的第一个资源文件是不变区域性资源文件。添加一个键为 LabelText 的单个字符串资源，并为该键赋予一个长字符串值。代码下载中使用了字符串“Non-Variant Format Label Text”。接下来，在现有页面底部添加第三个 Label 控件 Label3。

完成不变区域性资源文件后，下一步是添加另一个资源文件，但这次是 Resource.es.resx。同样，对于此资源文件，使用字符串键 LabelText，并粘贴前文的西班牙语翻译。

全局资源文件的目的是在整个应用程序中访问这些资源。您可以通过多种方式访问放置在这些文件中的值。一种方法是将值直接用于任何服务器控件声明中。例如，您可以将以下隐私声明放置在 Label 服务器控件中，如下所示：

```
<asp:Label ID="Label3" runat="server" Text="<% Resources: Resource, LabelText %>"></asp:Label>
```

配置此结构后，您现在可以根据请求页面的最终用户的语言首选项，获取 LabelText 全局资源的适当值。要使其工作，请使用关键字 Resources，后跟冒号。接下来，指定资源文件的名称。在此示例中，资源文件的名称为 Resource，因为此语句会访问 Resource.resx 和 Resource.es.resx 文件以查找所需内容。在指定要使用的特定资源文件后，语句中的下一项是键——在此示例中为 LabelText。

实现相同结果的另一种方法是使用 Visual Studio 中的一些内置对话框。在设计视图中突出显示您想要的服务器控件，使该控件出现在“属性”窗口中。在我的示例中，我突出显示了一个 Label 服务器控件。从“属性”窗口中，单击“表达式”属性中的“属性”按钮。这将启动“表达式”对话框，您可以在其中将 LabelText 值绑定到控件的 Text 属性，如图 27-15 所示。

![](img/855329d412afe94041d9d66af91073f1_965_0.png)

FIGURE 27-15

要使其工作，请在可绑定属性列表中突出显示 Text 属性。然后从对话框右侧的下拉列表中选择表达式类型。您的选项包括 AppSettings、ConnectionStrings 和 Resources。选择 Resources。随后，系统会要求您提供 ClassKey 和 ResourceKey 属性值。ClassKey 是应使用的文件名。在此示例中，文件名为 Resource.resx，因此请使用 Resources 关键字作为值。在 ResourceKey 属性部分，您会看到一个下拉列表，其中包含此文件中所有可用的键。由于此时只存在一个键，列表中仅显示 LabelText 键。选择该项并单击“确定”。Label 服务器控件将发生更改，并呈现先前在两行代码块中所示的外观。

请注意，通过全局资源提供的资源以强类型方式可用。例如，您可以使用以下示例中所示的结构以编程方式获取全局资源值：

```
Label3.Text = Resources.Resource.LabelText.ToString();
```

图 27-16 显示，您对这些资源值拥有完整的 IntelliSense 支持。

但是，如果保留了针对 .aspx 文件所示的示例下载更改（尽管已注释掉）。在示例应用程序中启用此行，并结合指定西班牙语区域性的请求，将生成包含 Label3 西班牙语文本的页面。

![](img/855329d412afe94041d9d66af91073f1_966_0.png)

FIGURE 27-16

## Windows 窗体中的资源文件

与 ASP.NET 类似，您也可以使用 Visual Studio 处理 Windows 应用程序的资源文件 (.resx)。要了解如何本地化 Windows 窗体应用程序，您需要重新打开本章前面介绍的 ProVB_2010Localization 项目。在此情况下，您将向本地化项目添加一个名为 usingResx.vb 的新窗体。

与本章前面描述的 ASP.NET 窗体（标识为“ASP.NET 页面代码块”）类似，此 Windows 窗体对话框应包含几个 Label 控件、一个 Button 控件和一个 TextBox 控件。最初，您的窗体（及其控件）应如图 27-17 所示。

![](img/855329d412afe94041d9d66af91073f1_966_1.png)

FIGURE 27-17
