

## FormView 控件

FormView 可以被视为 DetailsView 的模板化版本。它一次呈现一条记录，从关联的数据源中选取，并可选地提供分页按钮以在记录之间导航。与 DetailsView 控件不同，FormView 不使用任何内部标记生成，并要求程序员通过使用模板来定义每个项目的呈现。FormView 可以支持其数据源提供的任何基本操作。

请注意，FormView 要求您通过模板定义一切，而不仅仅是您想要更改的内容。FormView 没有内置的呈现引擎，仅限于打印出用户定义的模板。

在 ASP.NET 4 中，FormView 控件提供了一个新属性——RenderOuterTable 布尔属性——通过该属性，您可以跳过通常围绕生成标记的 <table> 标签。这为更轻松的 CSS 样式设置打开了机会，但代价是失去自动格式化功能。

## GridView 控件

GridView 是 DataGrid 控件的继任者，提供了相同的基本功能集，外加一长串扩展和改进。如前所述，DataGrid（在 ASP.NET 中仍然完全受支持）是一个功能极其强大且多用途的控件。然而，它有一个重大缺点：它要求您编写大量自定义代码，即使是处理相对简单和常见的操作，例如分页、排序、编辑或删除数据。GridView 控件的设计旨在绕过这一限制，并尽可能以最少的代码实现双向数据绑定。该控件与新数据源控件家族紧密耦合，只要底层数据源对象支持这些功能，它就可以处理直接的数据源更新。

这种几乎无需代码的双向数据绑定是新 GridView 控件迄今最显著的特性，但其他增强功能也数不胜数。GridView 控件优于 DataGrid 控件，还因为它能够定义多个主键字段、新列类型以及样式和模板选项。GridView 还具有扩展的事件模型，允许您处理或取消诸如插入、删除、更新、分页等事件。

## ListView 控件

ListView 控件完全基于模板，允许您通过模板和属性控制用户界面的所有方面。ListView 的运行方式与现有数据绑定控件（如 FormView 或 DataList）的行为非常相似。然而，与这些控件不同，ListView 控件永远不会自行创建任何用户界面布局。控件发出的每个标记标签均完全由开发者控制，包括标题、页脚、正文、项目、选定项目等等。

ListView 控件绑定到任何数据源控件并执行其数据操作集。只要数据源支持这些操作，它就可以对底层数据源中的数据项进行分页、更新、插入和删除。在大多数情况下，设置这些操作不需要任何代码。如果需要代码，您也可以使用更传统的 DataSource 属性和相关的 DataBind 方法显式地将数据绑定到控件。

ListView 控件的呈现功能使其适用于需要只读但引人注目的用户界面的发布场景。该控件在编辑场景中也表现出色，尽管它缺少一些高级功能，例如输入验证或针对特定数据类型或外键的定制编辑模板。

我将在第 11 章中详细介绍 ListView 控件。

## 数据绑定表达式

如您可能已经发现，各种数据绑定控件之间的大部分差异在于它们如何使用自定义模板。模板是控件在页面中非常特定的点注入的一段标记。更有趣的是，模板包含可绑定元素，这些元素是占位符标记元素，其内容由绑定数据决定。

您如何定义此类可绑定元素的内容？在 ASP.NET 中，需要一种特殊语法，我们将立即进行考察。之后，我们将回到两种最广泛使用的视图控件，并考察它们的一些高级功能。

## 简单数据绑定

数据绑定表达式是任何用 <% ... %> 包裹并以符号 # 开头的可执行代码。通常，您使用数据绑定表达式来设置服务器控件开始标记中属性的值。数据绑定表达式通过 DataBoundLiteralControl 类的实例以编程方式管理。

> 注意 绑定表达式实际上是任何可在运行时求值的可执行代码。其目的是生成控件可用于绑定以进行显示或编辑的数据。通常，代码从数据源检索数据，但并无要求必须如此。任何可执行代码都是可接受的，只要它返回用于绑定的数据。数据绑定表达式仅在触发控件 DataBinding 事件的事情发生时才会求值。

以下代码片段展示了如何使用当前时间设置 Label 的文本：

```
<asp:Label runat="server" Text="<%# DateTime.Now %>" />
```

在分隔符内，您可以调用用户定义的页面方法、静态方法以及任何其他页面组件的属性和方法。以下代码演示了一个绑定到下拉列表控件中当前选定元素名称的标签：

```
<asp:Label runat="server" Text="<%# dropdown.SelectedItem.Text %>" />
```

请注意，如果您打算在表达式中使用引号，则应使用单引号将表达式本身包裹起来。数据绑定表达式可以接受一组最小的运算符，主要用于连接子表达式。如果您需要更高级的处理并使用外部参数，请求助于用户定义的方法。唯一的要求是该方法声明为 public 或 protected。

> **重要** 您在页面中定义的任何数据绑定表达式仅在调用 `DataBind` 后才会求值。您可以在页面对象或特定控件上调用 `DataBind`。如果在页面对象上调用 `DataBind`，它将递归调用页面中定义的所有控件上的 `DataBind`。如果未调用 `DataBind`，则不会对任何 `<%# ...%>` 表达式求值。

## 数据绑定实战

数据绑定表达式特别适用于以纯声明方式更新依赖于同一页面中其他控件的控件属性。例如，假设您有一个颜色下拉列表和一个标签，并且希望标签的文本反映所选颜色：

```
<asp:DropDownList ID="SelColors" runat="server" AutoPostBack="True">
    <asp:ListItem Oranges</asp:ListItem>
    <asp:ListItem Green</asp:ListItem>
    <asp:ListItem Red</asp:ListItem>
    <asp:ListItem Blue</asp:ListItem>
</asp:DropDownList>
<asp:Label runat="server" ID="lblColor"
    Text="<%# "You selected: <br/>" + SelColors.SelectedValue %>" />
```

请注意，在 <%# ... %> 表达式中，您可以使用任何方法、常量和属性的组合，只要最终结果与绑定属性的类型匹配。另请注意，表达式的求值需要回发并在回发事件处理程序中调用 `DataBind`。您将 AutoPostBack 属性设置为 `true` 只是为了在下拉列表中的选择更改时强制回发。同时，对页面或标签的 `DataBind` 方法的调用是刷新所必需的。

```
protected void Page_Load(object sender, EventArgs e)
{
    ...
    DataBind();
}
```

您可以将几乎任何控件属性绑定到表达式，无论其类型如何。

> 注意 您可以使用数据绑定表达式以声明方式设置控件属性；您不能使用纯代码块——即不带 # 符号的 <% ... %> 表达式——来实现相同目的。

## 数据绑定表达式的实现

当在 Web 页面中发现数据绑定表达式时，究竟发生了什么？ASP.NET 运行时如何处理它？让我们考虑以下代码：

```
<asp:Label runat="server" id="today" text='<%# DateTime.Now %>' />
```

当页面解析器处理 ASPX 源文件时，它会生成一个类，其中每个服务器控件都有一个工厂方法。工厂方法仅将标签名称映射到服务器端控件类，并将标签上的属性转换为属性赋值。此外，如果发现数据绑定表达式，解析器会为控件的 DataBinding 事件添加一个处理程序——在此例中为 Label。以下是一些伪代码以说明这一点：

```
private Control _BuildControlToday() {
    Label _ctrl = new Label();
    this.today = _ctrl;
    _ctrl.ID = "today";
    _ctrl.DataBinding += new EventHandler(this._DataBindToday);
    return _ctrl;
}
```

处理程序将数据绑定表达式原样分配给属性：

```
public void _DataBindToday(object sender, EventArgs e) {
    Label target;
    target = (Label) sender;
    target.Text = Convert.ToString(DateTime.Now);
}
```

如果数据绑定表达式返回的值与预期类型不匹配，通常会得到编译错误。但是，如果预期类型是 string，解析器会尝试通过 Convert.ToString 方法进行标准转换。（所有 .NET Framework 类型都可转换为字符串，因为它们从根对象类型继承了 ToString 方法。）

## DataBinder 类

在本章前面，您在模板的上下文中遇到了 <%# ... %> 表达式，以及 Eval 方法。Eval 方法是一种量身定制的运算符，您在数据绑定表达式中使用它来访问绑定数据项上的公共属性。我们在过去代码片段中使用的 Eval 方法是定义在 Page 类上的快捷方法，它封装了另一个 Eval 方法的服务，但该方法定义在另一个类——DataBinder 上。

