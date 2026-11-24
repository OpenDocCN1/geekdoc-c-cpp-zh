

```
<pages controlRenderingCompatibilityVersion="3.5" ...>
...
</pages>
```

如果将其设置为 "3.5"，则呈现将与旧版 ASP.NET 中的一样。如果将其设置为 "4.0"，许多控件（Menu、GridView、Image）将自动呈现出更干净且更符合 CSS 的 HTML。它仍然不完美，但绝对是一个更好的选择，尤其是考虑到你只需在配置文件中添加一行即可。

在 ASP.NET 4 中，Control 类（随后是 Page 类）具有一个名为 RenderingCompatibility 的新属性，用于告知你所选的呈现机制。关键是要注意，尽管 RenderingCompatibility 属性有一个 setter 方法，但该方法保留给 ASP.NET 使用，以编程方式使用它不一定会产生可见效果。换句话说，以下代码可以编译但不会产生任何结果：

```
// Default is 4.0
this.RenderingCompatibility = new Version(3, 5);
```

因此，出于你自己的目的，应将 RenderingCompatibility 视为只读属性，并通过 <pages> 节来更改所有应用程序页面中所有控件的呈现算法。如果你选择创建 ASP.NET 4 应用程序，默认呈现版本为 4.0。

让我们来看看 ASP.NET 4 中强制执行的 CSS 友好性的最相关示例。以下是示例 ASP.NET 项目模板中使用的 Menu 控件：

```
<asp:Menu ID="NavigationMenu" runat="server"
CssClass="menu"
EnableViewState="false"
IncludeStyleBlock="false"
Orientation="Horizontal">
<Items>
<asp:MenuItem NavigateUrl="~/Default.aspx" Text="Home" />
<asp:MenuItem NavigateUrl="~/About.aspx" Text="About" />
</Items>
</asp:Menu>
```

此代码在 3.5 版本中将生成以下标记：

```
<table id="NavigationMenu" class="menu NavigationMenu_2">
<tr>
<td onmouseover="Menu_HoverStatic(this)" onmouseout="Menu_Unhover(this)"
onkeyup="Menu_Key(this)" id="NavigationMenuu0">
<table>
<tr>
<td style="white-space:nowrap;">
<a class="NavigationMenu_1" href="Default.aspx">Home</a></td>
</tr>
</table>
</td>
</tr>
<td style="width:3px;"></td>
<td onmouseover="Menu_HoverStatic(this)" onmouseout="Menu_Unhover(this)"
onkeyup="Menu_Key(this)" id="NavigationMenuUl">
<table>
<tr>
<td style="white-space:nowrap;">
<a class="NavigationMenu_1" href="About.aspx">About</a></td>
</tr>
</table>
</td>
</table>
```

如你所见，这是基于表格的输出，大部分内联样式信息已因 IncludeStyleBlock 属性设置为 false 而被剔除。以下是根据 4.0 呈现过程获得的标记：

```
<ul class="level1">
<li><a class="level1" href="Default.aspx">Home</a></li>
<li><a class="level1" href="About.aspx">About</a></li>
</ul>
```

视觉输出与图 6-1 所示不相同。若要使用 3.5 呈现方法实现给定的视觉效果，必须将样式信息添加到控件声明中；而在 4.0 中，你只需在 CSS 级别进行编辑即可。

![](img/d5885b58b7e505fdf2c39c12f41dce6f_256_0.png)

图 6-1 按 3.5 版本（左）和 4.0 版本（右）呈现的 Menu。

在 ASP.NET 4 中，许多其他控件具有其他属性，可让开发人员更好地控制返回标记的结构。例如，某些视图控件（例如 FormView 和 Login）在将 RenderOuterTable 属性设置为 false 时将不再在表格内呈现。同样，验证控件和 Image 控件不再呈现内联样式块。最后，像 CheckBoxList 这样的列表控件为重复布局提供了其他选项，以输出纯有序或无序 HTML 列表。

## 浏览器敏感呈现

在 ASP.NET 4 以及旧版本中，你可以声明性地将特定于浏览器的值分配给给定控件属性。以下是一个快速示例：

```
<asp:Button ID="Button1" runat="server" Text="I'm a Button"
ie:Text="IE Button"
mozilla:Text="Firefox Button" />
```

如果通过 Internet Explorer 查看页面，按钮的 Text 属性将包含 "IE button"；如果通过 Firefox 查看页面，则包含 "Firefox button"。如果使用其他浏览器，则使用未加前缀的 Text 属性的值。你可以在标记声明中插入的所有属性都可以用浏览器 ID 标记。每个受支持的浏览器都有一个唯一 ID。如上述代码所示，ie 代表 Internet Explorer，mozilla 代表 Firefox。各种版本的 Netscape 浏览器和移动设备都有唯一 ID。浏览器 ID 分布在 .browser 文件中，你可以在以下路径找到它们：

```
%windows%\Microsoft.NET\Framework[version]\CONFIG\Browsers
```

## 可主题化控件

在 ASP.NET 术语中，主题是一组命名的属性设置，可应用于控件以使其在页面间保持一致的外观。你可以将主题设置应用于整个 Web 站点、某个页面及其控件，或单个控件。主题按名称标识，由 CSS 文件、图像和控件外观组成。控件外观是一个文本文件，包含某些控件属性的预定义值。这些设置共同应用，有助于改变控件的外观和感觉，并为整个站点提供一致（且希望是有吸引力的）用户界面。此外，由于主题是一种单体属性，你可以轻松地将该外观从一个应用程序导出到下一个应用程序。启用主题后，如果开发人员向页面添加（例如）DataGrid 控件，则该控件将使用当前选定主题中定义的默认外观呈现。

服务器控件可以通过名为 EnableTheming 的布尔属性动态接受或拒绝主题化，该属性默认设置为 true。作为一般规则，主题仅影响与控件外观相关的属性。明确指定行为或暗示动作的属性不应设为可主题化。每个控件都有权声明哪些属性可主题化、哪些不可。这在编译时通过属性实现——特别是 Themeable 属性。我将在第 8 章“页面组成与可用性”中再次讨论主题。

> **重要** 虽然主题完全受支持且功能正常，但在当今的 ASP.NET 开发中，主题在某种程度上已被弃用，被普通 CSS 类和 CSS 友好型开发所取代。

## HTML 控件

HTML 服务器控件看起来就像普通 HTML 标签，只是多了一个 runat=server 属性。然而，这个额外的 runat 属性却大不相同。在 ASP.NET 中，只需添加 runat 属性，就能让原本静态的 HTML 文本“活”过来，并将其转换为服务器端组件的一个实例。转换为服务器对象后，原始 HTML 标签可以使用面向对象的方法以编程方式进行配置。

从设计上讲，HTML 控件公开一组仔细反映 HTML 语法的方法和属性。例如，要设置输入表单字段的默认文本，你使用名为 Value 的属性，而不是更具表现力的 Text。服务器控件的名称由 ID 属性的值确定。以下代码片段演示了如何定义名为 lastName 的服务器端 input 标签：

```
<input runat="server" id="lastName" type="text" />
```

在示例中，标记声明未包含 Value 属性的显式值。你也可以按如下方式以编程方式设置它：

```
void Page_Load(object sender, EventArgs e)
{
    lastName.Value = "Esposito";
}
```

经过 ASP.NET 运行时处理后，上述声明将生成以下 HTML 代码，并将其转发到浏览器：

```
<input name="myName" id="myName" type="text" value="Esposito" />
```

请注意，服务器端 ID 属性会扩展为一对 HTML 属性：Name 和 ID。W3C HTML 规范规定，name 属性用于将表单发布到服务器；而 id 属性则用于客户端用途。这绝不意味着在服务器上可以互换使用 Name 和 ID 来命名控件的服务器实例。服务器控件实例的名称由 ID 给出。如果在服务器端标记上同时指定 Name 和 ID，则分配给 Name 的值将被静默覆盖。

## HTML 控件概述

.NET Framework 为常用 HTML 元素（如 <form>、<input> 和 <select>）以及表格、图像和超链接提供了预定义的服务器控件。所有预定义的 HTML 服务器控件都继承自同一个基类——HtmlControl 类。此外，每个控件还提供自己的一组特定属性和事件。

控件通常提供属性，允许你从服务器代码中以编程方式操作 HTML 属性。HTML 控件与数据绑定和 ASP.NET 状态维护集成良好，并且还完全支持回发事件和客户端脚本。例如，对于被单击的按钮，你可以让客户端上运行的某些 JavaScript 代码响应 onclick 事件，以及在页面因该事件而回发时在服务器上处理该事件的某些代码。

