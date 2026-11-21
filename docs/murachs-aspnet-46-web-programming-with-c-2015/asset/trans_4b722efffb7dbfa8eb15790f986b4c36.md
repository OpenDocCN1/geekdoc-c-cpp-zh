

## 如何使用 ASP.NET Ajax 服务器控件

ASP.NET Ajax 服务器控件可以添加到几乎任何页面来管理异步回发。在接下来的主题中，你将学习使用每个控件的详细信息。

### 如何使用 ScriptManager 控件

如前所述，你必须向网页添加 ScriptManager 控件以启用异步回发。图 23-6 介绍了该控件的一些常用属性以及一些代码示例。请注意，此代码必须添加到 Form 元素内部，且位于任何其他 ASP.NET Ajax 控件之前。

默认情况下，页面的所有 JavaScript 代码都会在显示用户界面之前加载。这样可确保显示用户界面时其功能完备。不过，在某些情况下，先加载脚本会导致用户界面显示时间过长。此时，你应考虑将 LoadScriptsBeforeUI 属性设置为 False，以便在加载 JavaScript 之前显示用户界面。如果这样做，请记住，首次显示时用户界面可能功能不完备。

AsyncPostBackTimeout 属性决定 ASP.NET Ajax 客户端框架在触发异步回发后等待响应的时间。如果在指定时间内未收到响应，将引发异常并取消回发。如果将此属性值设置为过短的时间间隔，用户将看到大量错误。如果设置为过长的时间间隔，用户将等待太久才发现请求存在问题。

IsInAsyncPostBack 属性是一个只读布尔值，在异步回发进行期间设置为 True。客户端代码或服务器端代码均可检查此属性。在大多数情况下，你将在网页的 Load 事件处理程序中使用它。由于此事件处理程序既在完整回发时也在异步回发时执行，你可以使用 IsInAsyncPostBack 属性根据正在执行的回发类型来执行代码。例如，用于初始化控件的代码不会在异步回发期间运行。

除了设置 ScriptManager 控件的属性外，你还可以添加 Scripts 和 Services 子元素。使用 Scripts 元素来加载其他 JavaScript 代码。在此元素内，你可以编写 ScriptReference 元素来标识包含代码的文件。

使用 Services 元素来创建服务代理，以便在客户端 JavaScript 代码中使用 Web 服务。在此元素内，你可以编写 ServiceReference 元素来指定每个 WCF 服务的 svc 文件位置或每个 ASMX Web 服务的 asmx 文件位置。

### ScriptManager 控件的常用属性

| 属性 | 说明 |
| :--- | :--- |
| AsyncPostBackTimeout | 设置在没有响应时异步回发超时前的秒数。默认值为 90。 |
| EnablePageMethods | 确定 ASP.NET 页面上标记为 Web 方法的静态方法是否可以从客户端脚本中像服务的一部分一样调用。默认值为 False。 |
| EnableScriptLocalization | 确定服务器是否查找脚本文件的本地化版本，并在存在时使用它们。默认值为 True。 |
| IsInAsyncPostBack | 只读布尔值，如果页面当前正在处理异步回发，则为 True。 |
| LoadScriptsBeforeUI | 确定是在用户界面元素之前还是之后加载脚本。如果为 False，用户界面可能加载更快，但起初可能无法使用。默认值为 True。 |

### ScriptManager 控件的 aspx 代码

```
<asp:ScriptManager ID="ScriptManager1" runat="server">
</asp:ScriptManager>
```

### 注册脚本的 ScriptManager 控件的 aspx 代码

```
<asp:ScriptManager ID="ScriptManager1" runat="server">
<Scripts>
<asp:ScriptReference Path="~/Scripts/SampleScript.js" />
<asp:ScriptReference Assembly="SampleAssembly"
Name="SampleAssembly.SampleScript.js" />
</Scripts>
</asp:ScriptManager>
```

### 注册两个 Web 服务的 ScriptManager 控件的 aspx 代码

```
<asp:ScriptManager ID="ScriptManager1" runat="server">
<Services>
<asp:ServiceReference
Path="http://www.example.com/Services/SampleService.svc" />
<asp:ServiceReference
Path="~/Services/SampleService.asmx" />
</Services>
</asp:ScriptManager>
```

### 说明

- ScriptManager 控件的 Scripts 元素可以包含 ScriptReference 元素，这些元素会导致 ScriptManager 控件加载和管理其他脚本。ScriptReference 元素可以使用 Path 属性从文件加载 JavaScript 代码，或使用 Assembly 和 Name 属性从程序集加载。
- ScriptManager 控件的 Services 元素可以包含 ServiceReference 元素，这些元素会导致 ScriptManager 创建服务代理。要创建 WCF 服务代理，请编写指向服务 svc 文件的 Path 属性。要创建 ASMX Web 服务代理，请编写指向 Web 服务 asmx 文件的 Path 属性。

### 如何使用 ScriptManagerProxy 控件

ScriptManagerProxy 控件用于扩展 ScriptManager 控件的功能。使用 ScriptManagerProxy 控件最常见的场景是：在母版页上使用 ScriptManager 控件，并希望向使用该母版页的内容页添加 JavaScript 代码或服务代理。图 23-7 对此进行了说明，该图显示了一个使用包含 ScriptManager 控件的母版页的内容页。

与 ScriptManager 控件不同，页面上可以有多个 ScriptManagerProxy 控件。但是，这些控件不能用于修改 ScriptManager 控件的属性。它们只能向页面添加其他 ScriptReference 和 ServiceReference 元素。如本图中第二个和第三个示例所示，编写这些元素的方式与编写 ScriptManager 控件相同。

### 带有 ScriptManagerProxy 控件的内容页

![](img/5cb033197cf93d63092d2de16fc45438_838_0.png)

### ScriptManagerProxy 控件的 aspx 代码

```xml
<asp:ScriptManagerProxy ID="ScriptManagerProxy1" runat="server">
</asp:ScriptManagerProxy>
```

### 注册脚本的 ScriptManagerProxy 控件的 aspx 代码

```xml
<asp:ScriptManagerProxy ID="ScriptManager1" runat="server">
    <Scripts>
        <asp:ScriptReference Path="~/Scripts/SampleScript.js" />
        <asp:ScriptReference Assembly="SampleAssembly"
            Name="SampleAssembly.SampleScript.js" />
    </Scripts>
</asp:ScriptManagerProxy>
```

### 注册服务的 ScriptManagerProxy 控件的 aspx 代码

```xml
<asp:ScriptManagerProxy ID="ScriptManager1" runat="server">
    <Services>
        <asp:ServiceReference
            Path="http://www.example.com/Services/SampleService.svc" />
    </Services>
</asp:ScriptManagerProxy>
```

### 说明

- ScriptManagerProxy 控件允许你扩展 ScriptManager 控件提供的脚本服务。它最常用于母版页包含 ScriptManager 控件的内容页上。
- 页面上可以有多个 ScriptManagerProxy 控件。但是，ScriptManagerProxy 控件不能替代 ScriptManager 控件的属性。

### 如何使用 UpdatePanel 控件

UpdatePanel 控件包含在异步回发期间更新的其他服务器控件。这些控件放置在 UpdatePanel 控件的 ContentTemplate 元素内部。然后，该元素内的控件将作为一个组进行更新。图 23-8 显示了如何使用 UpdatePanel 控件。

将控件添加到更新面板时，它们会自动成为面板的触发器。这意味着，如果任何控件导致异步回发，则会更新面板。在大多数情况下，这正是你想要的。不过，如果你不希望更新面板中的控件触发更新，可以将面板的 ChildrenAsTriggers 属性设置为 False。然后，你需要在 UpdatePanel 控件的 Triggers 元素中标识触发更新的控件。你将在片刻后了解此元素。

如前所述，页面上可以根据需要添加任意数量的 UpdatePanel 控件。此外，UpdatePanel 控件可以相互嵌套。如果嵌套 UpdatePanel 控件，你应该知道，子更新面板中的服务器控件不会触发父面板的更新。即使面板的 ChildrenAsTriggers 属性设置为 True，情况也是如此。

默认情况下，页面上每次发生异步回发时都会更新面板。此行为由 UpdatePanel 控件的 UpdateMode 属性控制，默认设置为 Always。如果你希望仅当面板的某个触发器导致异步回发时才更新面板，可以将 UpdateMode 属性设置为 Conditional。请注意，如果一个 UpdatePanel 控件嵌套在另一个 UpdatePanel 控件内部，则在父 UpdatePanel 控件更新时，它始终会更新。还要注意，如果将 ChildrenAsTriggers 属性设置为 False，则必须将 UpdateMode 属性设置为 Conditional，否则将发生异常。

你可以在控件的 Triggers 元素中指定导致面板更新的控件，如本图中第二个示例所示。在此示例中，Triggers 元素包含两个 asp 元素。AsyncPostBackTrigger 元素标识导致异步回发的控件。在此示例中，该控件定义在更新面板之外。不过，你也可以将此元素用于定义在更新面板内部的控件。如果需要，可以使用 EventName 属性来命名导致回发的事件。如果省略此属性，则回发将针对控件的默认事件发生。

第二个元素 PostBackTrigger，命名更新面板内部导致完整回发（而非异步回发）的控件。换句话说，它不是仅导致面板更新，而是导致整个页面重新加载。

本图还列出了在 UpdatePanel 控件内使用某些控件时可能遇到的两个兼容性问题。在使用 UpdatePanel 控件之前，你需要了解这些问题，以便在使用这些控件时避免潜在问题。

