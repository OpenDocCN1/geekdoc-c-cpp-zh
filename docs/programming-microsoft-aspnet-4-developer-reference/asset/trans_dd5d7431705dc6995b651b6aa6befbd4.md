

```
}
public string Title
{
    get { return _parent.Title; }
}
public string SubTitle
{
    get { return _parent.SubTitle; }
}
public BarChart BarChart
{
    get { return _parent; }
}
}
```

再次请注意，类的成员集没有任何限制或特殊指南。该类需要引用父控件——在此例中为 BarChart。通常，您为特定控件（或一组控件）创建此类，并且不会在其之外重复使用。由您决定是通过直接属性（前面代码中的 BarChart）公开父控件，还是使用属性子集（例如 Title 和 SubTitle）筛选控件的编程接口。您也可以同时做这两件事。

模板容器类的编程接口很重要，因为它定义了页面作者在为属性创建模板时可以访问的信息。模板容器通过 Container 属性公开。

## 设置模板属性

您可以使用控件和文本的任意组合来填充模板。不过，要访问外部信息，需要使用数据绑定表达式。示例如下：

```
<TitleTemplate>
    <img src="title.gif" />
    <%# Container.Title %>
</TitleTemplate>
```

该代码片段演示了 BarChart 标题，它除了显示通过 Title 属性设置的文本外，还显示一张图像。另一个示例如下：

```
<TitleTemplate>
    <%# Container.Title %>
    <small><%# DateTime.Now.ToString() %></small>
</TitleTemplate>
```

图 12-6 显示了一个带模板的标题项，其中原先设置的 Title 属性与当前时间并排显示。当前时间使用较小的字体并在括号内呈现。

![](img/d5885b58b7e505fdf2c39c12f41dce6f_582_0.png)

图 12-6 带有模板标题的 BarChart 控件。

请注意，通过 TitleStyle 属性设置的任何样式属性在模板中均会保留。

Container 关键字引用模板容器类型的实例。您使用 Container 关键字来访问通过模板容器类公开的任何控件属性。非静态信息需要 <%# ... %> 数据绑定表达式，就像 ASP.NET 内置控件的模板中一样。

## 呈现模板

迄今为止，您已了解如何在服务器控件中定义模板属性。但要托管模板，还需要对代码做哪些其他更改？总之，要定义模板属性，需要执行以下操作：

- 定义类型为 `ITemplate` 的属性，并使用私有变量作为其存储介质。
- 使用 `PersistenceMode` 特性装饰该属性。
- 定义模板容器类。
- 使用 `TemplateContainer` 特性装饰该属性。

这些步骤仅定义了模板的公共接口；要将模板嵌入控件层次结构，还需要更多工作。特别是，您需要修改创建要显示模板的控件树部分的代码。例如，TitleTemplate 属性引用标题项；因此，要修改的内部方法是 CreateTitle。更新后的版本如下：

```
private void CreateTitle(Table t)
{
    // Create the table row
    var item = new BarChartItem(BarChartItemType.Title);
    t.Rows.Add(item);

    // Add the title cell
    var cell = new TableCell();
    cell.ColumnSpan = BarChart.ColumnsCount;
    item.Cells.Add(cell);

    // Decide between plain string and template
    if (TitleTemplate != null)
    {
        _titleTemplateContainer = new TitleTemplateContainer(this);
        TitleTemplate.InstantiateIn(_titleTemplateContainer);
        cell.Controls.Add(_titleTemplateContainer);
    }
    else
        cell.Text = Title;

    // Must call DataBind to enable #-expression on templates
    item.DataBind();
}
```

您检查是否为标题项定义了模板；如果没有，则只需使用 Title 属性的内容设置标题单元格的 Text 属性。否则，获取模板容器类型的实例，并将其用作 InstantiateIn 方法的输入参数——该方法是 ITemplate 接口上的唯一方法。完成后，将模板容器添加到控件层次结构中——在此例中，添加到标题单元格的 Controls 集合。

要使模板能够成功处理数据绑定表达式，还需要一个基本的进一步步骤。您必须在标题项上调用 DataBind。事实上，数据绑定表达式仅在涉及承载表达式的父控件的 DataBind 调用之后才会求值。如果没有 DataBind 调用，模板将正确工作，但不会显示任何 <%# ... %> 表达式。

## 摘要

ASP.NET 提供了大量服务器控件，您很可能从中选择到正在寻找的控件。如果并非如此，且该控件根本不存在，您可以从头开始创建自己的控件，或通过扩展现有控件来创建，并获得功能强大的结果。编写控件关键在于定义合适的对象模型并提供有效的呈现算法。除这两点之外，控件开发中其他同样重要的方面包括包含、命名以及与提供状态管理的引擎进行集成。

在本章中，我们构建了几个功能各异的 ASP.NET 控件，从能够呈现 HTML 树的简单组件到支持数据绑定和模板的功能丰富的控件。

## 第三部分

## 应用程序设计

- 在本部分中：
- 第 13 章：软件设计原则 ............ 565
- 第 14 章：应用程序层 ............ 593
- 第 15 章：模型-视图-演示器模式 ............ 615

## 第 13 章

### 软件设计原则

> 没有什么比回到一个一成不变的地方，更能发现你自己已经发生了怎样的改变。
> ——纳尔逊·曼德拉

维护软件应用程序可能比从头开始编写它更困难，而且肯定更麻烦。开发人员职业生涯的很大一部分时间都花在对现有代码进行维护任务上，而不是规划和编写新软件。基于这一认识，我通常建议我合作的开发人员和架构师，始终将软件系统众多可能属性中的某一特定属性列为最高优先级——该属性就是可维护性。

当今许多软件架构师面临的最大挑战是，如何设计和实现一个既能满足 1.0 版本的所有要求，又能满足后来出现的其他要求的应用程序。自 1991 年 ISO/IEC 9126 文件的第一份草案以来，可维护性一直是软件设计的基本属性之一。（该文件对软件质量进行了正式描述，并将其分解为一组特性和子特性，其中之一就是可维护性。该文件的 PDF 版本可从 http://www.iso.org 获得。）

当今软件架构师面临的所有挑战之母，是在专注于当前请求的功能的同时，以一种方式设计系统，使其保持足够的灵活性以支持未来的更改和添加。在这方面，可维护性为王，您应该将其置于一切之上。可维护性代表了您能获得的最佳折衷方案；在代码中具有高度可维护性，您就可以实现任何其他目标——包括可扩展性、性能和安全性。

这听起来很不错，但如何编写易于维护的软件呢？

有一些基本的软件设计原则，如果正确且广泛地应用，将把一段代码转变为可管理且灵活的代码。这可能不足以让您的团队在应用程序部署到生产环境后免于修复一些错误，但至少可以将回归问题控制在合理水平。更重要的是，这些原则使您不太可能通过权宜之计而不是确定性更新来修复错误。

让我们先回顾一下一些最令人担忧的症状，这些症状通常预示着与代码相关的痛苦即将来临。

