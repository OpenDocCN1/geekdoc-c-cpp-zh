

供客户端使用。该控件允许您指定要处理的文档，并可选地指定要应用的转换。XML文档可以以多种格式指定——XML文档对象模型、字符串或文件名。XSLT转换可以通过已配置的.NET Framework XslTransform类实例或文件名来定义。

```
<asp:xml runat="server"
documentsource="document.xml"
transformsource="transform.xsl" />
```

如果要对XML数据应用某些转换，也可以将其内联嵌入控件的开始标记和结束标记之间。该控件还使完成一项常见任务更加容易：对以XML元语言表示的页面部分应用依赖于浏览器的转换。在这种情况下，您可以按以下方式利用控件的编程接口：

```
<asp:xml runat="server" id="theXml" documentsource="document.xml" />
```

在Page_Load事件中，您只需检查浏览器功能并决定应用哪个转换：

```
void Page_Load(object sender, EventArgs e)
{
 if (IsInternetExplorer(Request.Browser))
 theXml.TransformSource = "ie5.xsl";
 else
 theXml.TransformSource = "downlevel.xsl";
}
```

## PlaceHolder控件

PlaceHolder控件是WebControls命名空间中少数几个不派生自WebControl类的控件之一。它继承自Control，仅用作页面中其他控件的容器。PlaceHolder控件本身不生成可见输出，仅限于包含通过Controls集合动态添加的子控件。以下代码演示了如何在Web页面中嵌入占位符控件：

```
<asp:placeholder runat="server" id="theToolbar" />
```

有了占位符后，您可以向其中添加控件。如前所述，占位符不添加额外功能，但它提供了对一组相关控件进行分组和轻松直接标识的功能。以下代码演示了如何创建新按钮并将其添加到现有占位符：

```
Button btn = new Button();
btn.Text = "Click me";
theToolbar.Controls.Add(btn);
```

PlaceHolder控件在控件树中保留一个位置，在通过以编程方式添加控件来自定义和扩展页面特定区域时非常有用。

> 重要提示：请注意，动态添加到父控件Controls集合中的每个控件在回发时不会被还原。如果控件在客户端生成一些输入元素，客户端数据会定期回发，但将没有服务器端控件来处理该数据。为避免这种情况，您必须“记住”已动态创建了某个控件，并在回发时页面加载时重新创建它。为记住某个控件已添加到父控件，您可以在视图状态中创建自定义条目或使用隐藏字段。

## 视图控件

ASP.NET提供两个相关控件来创建可互换的子控件面板组。MultiView控件定义一组视图，每个视图由View类的实例表示。同一时间只有一个视图处于活动状态并呈现到客户端。View控件不能作为独立组件使用，只能放置在MultiView控件内部。以下是示例：

```
<asp:MultiView runat="server" id="Tables">
<asp:View runat="server" id="Employees">
</asp:View>
<asp:View runat="server" id="Products">
...</asp:View>
<asp:View runat="server" id="Customers">
...</asp:View>
</asp:MultiView>
```

当用户单击当前视图中嵌入的按钮或链接时，您可以通过回发事件更改活动视图。要指示新视图，可以设置ActiveViewIndex属性，或将视图对象传递给SetActiveView方法。

图6-6展示了一个示例页面的运行情况。您从下拉列表中选择页面并刷新视图：

```
void Page_Load(object sender, EventArgs e)
{
// Views is an auto-postback drop-down list
Tables.ActiveViewIndex = AvailableViews.SelectedIndex;
}
```

View和MultiView控件的组合非常适合实现向导。事实上，新的ASP.NET Wizard控件在内部使用MultiView控件。我们将在第8章中介绍Wizard控件。

![](img/d5885b58b7e505fdf2c39c12f41dce6f_289_0.png)

图6-6 多视图控件运行情况。

## ASP.NET杂项控件与AJAX革命

本书旨在作为ASP.NET开发人员的参考。本书设计为大部分时间放在书桌上闲置，当您遇到麻烦且在没有清晰深入理解给定ASP.NET功能的情况下无法继续前进时使用。因此，本书更多地致力于解释ASP.NET组件的基础和架构，而不是通过展示相对常见的技术来解决常见问题。另一方面，通过Google，您可以浏览无数博客，并在相对较短的时间内有效地解决技术紧急问题。通过StackOverflow（http://www.stackoverflow.com）等专业网站，您很可能只需输入问题就能找到正在寻找的准确答案。

这与杂项ASP.NET控件有什么关系？

在规划这本ASP.NET 4编程书时，我长期争论是否要包含本章。为什么？因为我本应讨论大多数Web和HTML控件的相关内容。但这些控件中的大多数在现代Web应用程序中正在失去重要性。

在ASP.NET中找到的Calendar控件在Web开发的这个阶段几乎没什么用。如果需要让用户选择日期，可以使用文本框的基于脚本的日期选择器扩展。如果需要真正的日历来锁定日期，要么求助于更丰富的基于脚本的解决方案，要么从基础日历派生出自己的日历。View和MultiView控件也大致可以说同样的话。它们所代表的基本理念比以往任何时候都更有效，但基于回发的实现却不然。您希望使用AJAX脚本在视图和选项卡之间切换。将MultiView控件包装在可更新的面板中可以实现以有限影响用户的方式刷新视图。但方向似乎是另一个——使用jQuery UI等脚本库。而此类库与MultiView之类的控件无关。

最后，让我们讨论AdRotator控件。此类组件的重要性不言而喻。每个人都希望在自己的网站上展示广告。但在AJAX密集型网站中，广告不应绑定到回发。AdRotator控件可以通过部分呈现和可更新面板进行改造，但更多时候，您可以求助于基于Silverlight或Flash的更丰富的显示形式。

总结而言，在AJAX范式被“正式发现”五年多后，我们意识到Web编程正在发生变化，ASP.NET也是如此。ASP.NET Web Forms仍然有效，仍然可以帮助编写大量成功的代码。但其某些核心组件和理念正在每天过时。当您拿起一本书，或者更重要的是，当您编写代码时，请意识到这一点。ASP.NET MVC是一个新范式，似乎更贴近开发者的当前需求。有关更多信息，请查看我的书Programming ASP.NET MVC（Microsoft Press，2010）。

## 摘要

在ASP.NET页面中，服务器控件是至关重要的组件，它们将ASP.NET的编程模型从单纯的HTML字符串工厂转变为更现代、更有效的基于组件的模型。ASP.NET拥有一长串控件类。查看涉及的命名空间，您应该得出结论：仅存在两类控件：HTML控件和Web控件。前一组中的控件只是镜像HTML语法中的元素集合。每个组件控件拥有的属性数量与相应HTML标记中的属性数量相同。名称和行为已尽可能保持与原始版本一致。HTML控件设计者的最终目标是使从ASP到ASP.NET的过渡尽可能无缝——只需添加runat="server"并刷新页面。

Web控件的总体设计更加抽象，与HTML的关联也少得多。通常，Web控件不提倡控件与HTML标记之间严格的一对一对应关系。然而，Web控件和HTML控件的功能有重叠。所有ASP.NET服务器控件都呈现为HTML，但Web控件呈现的HTML表示比HTML控件更复杂。

在下一章中，我们将涉及与编写ASP.NET页面相关的编程问题——错误处理、本地化和个性化。

