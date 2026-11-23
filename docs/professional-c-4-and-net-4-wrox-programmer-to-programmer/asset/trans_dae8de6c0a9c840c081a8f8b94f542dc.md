

这次，视图状态的值包含更多信息，因为 HTML 结果依赖于 ASP.NET 页面默认输出之外的内容。在复杂表单中，这确实可能是一个非常长的字符串，但你不应该抱怨，因为幕后已经为你完成了大量工作。你几乎可以忘记状态管理、在帖子之间保留字段值等等。当视图状态字符串的长度成为问题时，你可以为不需要保留状态信息的控件禁用视图状态。如果需要，也可以对整个页面这样做，如果页面在回发之间不需要保留状态，这有助于提高性能。

> 有关视图状态的更多信息，请参见第 41 章。

为了让自己相信不需要手动为网站执行任何编译，请尝试将 Default.aspx.cs 中的文本“按钮已单击！”更改为其他内容，保存文件，然后再次单击按钮。网页上的文本应该相应更改。

## 控件调色板

本节在将更多控件组合成完整且更有趣的应用程序之前，快速介绍一些可用控件。图 40-6 显示了编辑 ASP.NET 页面时看到的工具箱。

![](img/70ec1e507fa16a933b9a183760a019c9_1220_0.png)

图 40-6

请注意，以下控件描述讨论的是属性；在所有情况下，ASP.NET 代码中使用的相应属性名均相同。本节并非试图提供完整参考，因此我们只关注最常用的控件和属性。本章中看到的控件属于标准、数据和验证类别。导航、登录、Web 部件和 AJAX 扩展类别将在第 41 章中介绍。用于在网页上显示报告（包括 Crystal Reports）的报告控件不在本书介绍范围内。

## 标准 Web 服务器控件

几乎所有 Web 服务器控件（本类及其他类别中的控件）都继承自 System.Web.UI.WebControls.WebControl，而后者又继承自 System.Web.UI.Control。那些不使用此继承关系的控件，则直接继承自 Control，或继承自最终派生自 Control 的更专业基类。因此，Web 服务器控件具有许多可按需使用的公共属性和事件。这些属性和事件数量相当多，因此我们不会尝试全部介绍，就像不会介绍 Web 服务器控件本身的所有属性和事件一样。

许多常用的继承属性涉及显示样式。可以使用 ForeColor、BackColor、Font 等属性简单地控制样式，也可以使用 CSS 样式进行控制。使用 CSS 样式时，将样式属性 CssClass 设置为单独样式表中 CSS 类的名称。可以使用 CSS 属性窗口连同样式管理窗口来处理 CSS 样式。其他值得注意的属性包括用于设置控件大小的 Width 和 Height、用于简化用户交互的 AccessKey 和 TabIndex，以及用于设置控件功能在 Web 窗体中是否激活的 Enabled。

某些控件可以包含其他控件，从而在页面上构建控件层次结构。可以使用给定控件的 Controls 属性访问其包含的控件，或使用 Parent 属性访问控件的容器。

你最可能使用继承的 Load 事件来对控件进行初始化，并使用 PreRender 事件在控件输出 HTML 之前进行最后时刻的修改。

还有更多事件和属性，你将在下一章中详细了解其中的许多内容。特别是，第 41 章介绍了更高级的样式和主题技术。下表更详细地描述了标准 Web 服务器控件。

| CONTROL | DESCRIPTION |
| :--- | :--- |
| Label | 简单文本显示；使用 Text 属性设置并以编程方式修改显示的文本。 |
| TextBox | 提供用户可编辑的文本框。使用 Text 属性访问输入的数据，并使用 TextChanged 事件在回发时响应选择更改。如果需要自动回发（而非使用按钮），则将 AutoPostBack 属性设置为 true。 |
| Button | 添加用户可单击的标准按钮。使用 Text 属性设置按钮上的文本，并使用 Click 事件响应单击（服务器回发是自动的）。也可以使用 Command 事件响应单击，在接收时可访问其他 CommandName 和 CommandArgument 属性。 |
| LinkButton | 与 Button 相同，但将按钮显示为超链接。 |
| ImageButton | 显示同时可用作可单击按钮的图像。属性和事件继承自 Button 和 Image。 |
| HyperLink | 添加 HTML 超链接。使用 NavigateUrl 设置目标，使用 Text 设置显示文本。也可以使用 ImageUrl 为链接指定图像，使用 Target 指定要使用的浏览器窗口。此控件没有非标准事件，因此如果在单击链接时需要额外处理，请改用 LinkButton。 |
| DynamicHyperlink | 用于呈现指向动态数据网站中预定义位置的 HTML 超链接。动态数据网站在第 42 章“ASP.NET MVC”中介绍。 |
| DropDownList | 允许用户从选项列表中选择一项，可以直接从列表中选择，也可以键入首选一个或两个字母。使用 Items 属性设置项列表（这是包含 ListItem 对象的 ListItemCollection 类），并使用 SelectedItem 和 SelectedIndex 属性确定选定的内容。可以使用 SelectedIndexChanged 事件确定选择是否更改，此控件还具有 AutoPostBack 属性，因此选择更改会导致自动回发。 |
| ListBox | 允许用户从列表中选择一项或多项。将 SelectionMode 设置为 Multiple 或 Single 以指定是一次只能选择一项还是多项，并使用 Rows 确定要显示多少项。其他属性和事件与 DropDownList 相同。 |
| CheckBox | 显示可选中或取消选中的框。状态存储在布尔属性 Checked 中，复选框关联的文本存储在 Text 中。可以使用 AutoPostBack 属性发起自动回发，并使用 CheckedChanged 事件响应更改。 |
| CheckBoxList | 创建一组复选框。属性和事件与其他列表控件（例如 DropDownList）相同。 |
| RadioButton | 显示可打开或关闭的按钮。通常，这些按钮被分组，以便同一时间组内只有一个处于活动状态。使用 GroupName 属性将 RadioButton 控件链接到一个组中。其他属性和事件与 CheckBox 相同。 |
| RadioButtonList | 创建一组单选按钮，同一时间组内只能选择一个按钮。属性和事件与其他列表控件（例如 DropDownList）相同。 |
| Image | 显示图像。使用 ImageUrl 指定图像引用，使用 AlternateText 在图像加载失败时提供文本。 |
| ImageMap | 类似于 Image，但允许你指定当用户单击图像中一个或多个热点时触发的特定操作。要执行的操作可以是回发，也可以是重定向到另一个 URL。热点由继承自 HotSpot 的嵌入式控件提供，例如 RectangleHotSpot 和 CircleHotSpot。 |
| Table | 指定表格。在设计时与 TableRow 和 TableCell 结合使用，或使用 TableRowCollection 类型的 Rows 属性以编程方式分配行。也可以使用此属性进行运行时修改。此控件具有表格特有的多个样式属性，TableRow 和 TableCell 也是如此。 |
| BulletedList | 将项列表格式化为项目符号列表。与其他列表控件不同，此控件具有一个 Click 事件，可用于确定用户在回发期间单击了哪个项。其他属性和事件与 DropDownList 相同。 |
| HiddenField | 用于提供隐藏字段，以便出于任何原因存储未显示的值。这些字段非常适合存储否则需要替代存储机制才能工作的设置。使用 Value 属性访问存储的值。 |
| Literal | 执行与 Label 相同的功能，但没有样式属性，因为它继承自 Control 而非 WebControl。使用 Text 属性设置此控件要显示的文本。 |
| Calendar | 允许用户从图形日历显示中选择日期。此控件具有许多与样式相关的属性，但基本功能可以通过 SelectionMode 和 VisibleDate 属性（类型为 System.DateTime）实现，以获取用户选择的日期和要显示的月份（该月份始终包含 VisibleDate）。要挂钩的关键事件是 SelectionChanged。来自此控件的回发是自动的。 |
| AdRotator | 依次显示多个图像，每次服务器往返后显示不同的图像。使用 AdvertisementFile 属性指定描述可能图像的 XML 文件，并使用 AdCreated 事件在每个图像发送前执行处理。也可以使用 Target 属性命名在单击图像时要打开的窗口。 |
| FileUpload | 此控件向用户呈现一个文本框和一个“浏览”按钮，以便选择要上传的文件。用户完成此操作后，可以查看 HasFile 属性以确定是否已选择文件，然后使用代码隐藏中的 SaveAs() 方法执行文件上传。 |
| Wizard | 用于简化一次性获取多页用户输入这一常见任务的高级控件。可以向向导添加多个步骤，这些步骤可以按顺序或非顺序方式呈现给用户，并依靠此控件维护状态等等。 |
| Xml | 一个更复杂的文本显示控件，用于显示 XML 内容，该内容可以使用 XSLT 样式表进行转换。XML 内容使用 Document、DocumentContent 或 DocumentSource 属性之一设置（取决于原始 XML 的格式），XSLT 样式表（可选）使用 Transform 或 TransformSource 属性设置。 |
| MultiView | 包含一个或多个 View 控件的容器，每次只呈现一个 View。当前显示的视图使用 ActiveViewIndex 指定，可以使用 ActiveViewChanged 事件检测视图是否更改（可能是因为当前显示视图上的“下一步”链接被单击）。 |
| Panel | 添加其他控件的容器。可以使用 HorizontalAlign 和 Wrap 指定内容的排列方式。 |
| PlaceHolder | 此控件不呈现任何输出，但可用于将其他控件分组在一起，或以编程方式将控件添加到给定位置。包含的控件可以使用 Controls 属性访问。 |
| View | 控件的容器，类似于 PlaceHolder，但设计为 MultiView 的子项。可以使用 Visible 判断给定 View 是否正在显示，或使用 Activate 和 Deactivate 事件检测激活状态的变化。 |

