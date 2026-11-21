

## Perspective

完成本章后，您知道在 Web Forms 应用程序中使用 HTML、CSS 和 Bootstrap 的正确方法。这意味着使用 HTML 来定义页面的内容和结构，使用外部样式表中的 CSS 来完成所有格式设置，并使用 Bootstrap 进行响应式网页设计。这样将每个页面的内容和结构与其格式分离开来。这使得创建和维护适合移动设备的网页变得更加容易。

由于本书是关于 ASP.NET 编程，而不是 HTML 和 CSS，本章仅介绍了本书所需的 HTML 和 CSS 知识。正如您将看到的，本书中的所有应用程序都使用简单的 HTML 和 CSS，无论格式是简单还是复杂，编程都是相同的。

当然，HTML 和 CSS 远比本章介绍的内容要多得多。因此，如果您想了解更多，我们推荐 Murach's HTML5 and CSS3。其前八章是每个 Web 开发人员都应掌握的 HTML5 和 CSS3 技能的速成课程。阅读这些章节后，我们的 HTML5 和 CSS3 书将成为您最佳的在职参考书。

Bootstrap 远比本章介绍的内容要多得多。因此，第 10 章将教您更多关于如何在 ASP.NET 中使用 Bootstrap 的内容。

## Terms

- CSS (Cascading Style Sheets)
- HTML document
- HTML element
- tag
- opening tag
- attribute
- content (HTML)
- closing tag
- self-closing tag
- comment
- comment out
- character entity
- block element
- inline element
- HTML5 semantic elements
- HTML5 semantics
- SEO (search engine optimization)
- style sheet
- external style sheet
- attach a style sheet
- embedded styles
- inline style
- CSS selector
- element (or type) selector
- class selector
- id selector
- rule set
- rule
- property
- em
- cross-browser compatibility
- JavaScript shiv
- snippet
- accessibility
- hierarchical indentation
- responsive web design
- mobile friendly
- media query
- framework
- Bootstrap
- viewport
- viewport meta tag
- grid system
- boxed layout
- full width layout

## Summary

- 最佳实践是使用 HTML 来定义网页的内容和结构，使用 CSS 进行格式设置。为此，您使用外部样式表来提供 CSS。
- 要将外部样式表附加到网页，请在 HTML 文档的 head 部分为页面编写 link 元素。该元素指向样式表的位置。
- 默认情况下，HTML 中的块级元素在浏览器中各自占一行。相比之下，内联元素不会另起新行。
- HTML5 语义元素包括 header、main、section、nav、aside 和 footer 元素。使用它们可以更轻松地应用 CSS，并且在某些搜索引擎中还能改善 SEO（搜索引擎优化）。
- ASP.NET 为验证器和标签控件生成 span 元素。这些是内联元素，通常紧跟在前面的内联元素右侧。
- 嵌入式样式编码在 HTML 文档 head 部分的 style 元素中，这在 HTML 元素及其样式之间提供了一定的分离。但内联样式是作为属性编码在 HTML 元素本身中的。
- 基本的 CSS 选择器包括类型（或元素）选择器、类选择器和 ID 选择器。本书中的应用程序使用的就是这些选择器。
- 使用 CSS 时，您需要了解样式覆盖其他样式的顺序。例如，更具体的样式会覆盖不够具体的样式，最后应用的样式会覆盖之前的样式。
- CSS 规则集由一条或多条规则组成，每条规则由属性名和值组成。
- 为确保跨浏览器兼容性，您需要在可能访问您应用程序的所有浏览器中测试 Web 应用程序。您还可以使用 JavaScript shiv 使 HTML5 与旧版浏览器兼容。
- Visual Studio 提供用于处理 HTML 和 CSS 的功能，包括 IntelliSense 和 代码片段。此外，它还为 WAI-ARIA 无障碍规范提供 HTML 支持。
- 响应式网页设计可帮助您创建适合移动设备的 Web 应用程序，这些应用程序在所有屏幕尺寸下都看起来很好且易于使用。
- 创建响应式网页设计的一种方法是使用媒体查询，它允许您根据屏幕宽度等条件调整网页布局。另一种方法是使用类似 Bootstrap 的框架，它使用 CSS 和 JavaScript 使网页自动适应不同的屏幕尺寸。
- Bootstrap 使用基于容器、行和列的栅格系统，并为表单、元素和其他组件提供预定义的 CSS 类，以创建响应式 Web 应用程序。

## Exercise 3-1 Work with external style sheets in the Future Value application

在本练习中，您将使用用于所有格式设置的外部样式表来开发 Future Value 应用程序。这将让您使用 HTML 和 CSS。

### Open the Future Value application and review its external style sheet

- 1. 在 C:\aspnet46_cs 文件夹中打开 Ex03FutureValue Web 应用程序。它已包含名为 Default.aspx 的 Web 窗体、与第 2 章中类似的窗体代码隐藏文件、名为 Images 的文件夹（其中包含名为 MurachLogo.jpg 的图像文件）以及名为 site.css 的起始样式表。
- 2. 在源视图中打开 Default.aspx 文件，并注意该窗体已包含 Future Value 应用程序所需的标签、控件和验证控件，但不包含用于布局的 HTML 表。但是，在下拉列表、每个文本框和标签服务器控件之后已添加了 br 元素，因此下一个元素将从新行开始。
- 3. 现在，查看 head 元素，确认其不包含任何样式信息。然后，在设计视图中查看窗体以了解其外观，并注意标签和控件聚集在一起。
- 4. 运行应用程序并单击按钮，查看应用程序是否正常工作，尽管格式需要改进。

### Attach the existing style sheet and add the required styles

- 5. 打开 site.css 文件，并注意其包含 body 和 h1 元素的样式。然后，使用图 3-7 作为指南，将样式表从解决方案资源管理器拖动并放置到窗体 HTML 的 head 部分中。这应该会生成一个 link 元素，将样式表附加到窗体。
- 6. 运行窗体以确保样式表已正确附加。如果是，窗体应在浏览器中居中并带有黑色边框，且 h1 元素应更小且下方空间更少。
- 7. 向 site.css 文件添加另一个针对 label 元素的规则集。然后，将图 3-3 中显示的两个样式添加到此规则集。
- 8. 将下拉列表和文本框的 CssClass 属性设置为“entry”。然后，添加图 3-3 中显示的此类规则集。注意设计视图中的变化，因为格式开始成形。
- 9. 添加 button 类的规则集。然后，使用设计器为按钮设置 CssClass 属性，并注意“button”可从下拉列表中选择，因为此类已在样式表中。现在，在设计视图中检查这些更改。
- 10. 使用相同的过程为 validator 类创建规则集，并将该类分配给验证器。
- 11. 在一个或多个浏览器中测试窗体。它应该与图 3-1 中所示的外观一致。如果不是，请修复问题。然后，关闭应用程序。

## Exercise 3-2 Work with the Bootstrap classes in the Future Value application

在本练习中，您将查看响应式版本的 Future Value 应用程序所使用的 Bootstrap 文件和类。然后，您将修改一些类以查看这些更改如何影响应用程序。

### Open the Future Value application and review the Bootstrap files

- 1. 在 C:\aspnet46_cs 文件夹中打开 Ex03FutureValueBootstrap Web 应用程序。
- 2. 打开 Content、fonts 和 Scripts 文件夹以查看 Bootstrap 添加的文件。
- 3. 使用图 3-15 中的过程显示 Bootstrap 的 NuGet 包管理器页面。查看完此页面后，关闭它。

### Review and modify the Bootstrap classes

- 4. 在源视图中显示 Default.aspx 文件，并查看此页面使用的 Bootstrap 类。
- 5. 运行应用程序。单击 Clear 按钮以清除下拉列表、文本框和标签服务器控件。然后，单击 Calculate 按钮以显示验证消息。
- 6. 缩小和放大浏览器窗口以查看布局如何响应。注意标签和控件何时从并排显示变为堆叠显示。完成后，关闭浏览器。
- 7. 找到 Bootstrap 列类，并将大小从 md 更改为 sm。然后，重复步骤 5 和 6 以查看所做更改对页面的影响。
- 8. 重复步骤 7，这次将列类使用的大小从 sm 更改为 xs。将浏览器窗口缩小到最窄，查看页面布局。
- 9. 重复步骤 7，将列类更改回 sm。完成后，关闭 Web 应用程序，或者...
- 10. 如果您想冒险尝试，请试验为 xs 视口添加列类。看看是否可以使元素不垂直堆叠，但在最窄视口尺寸下仍然看起来很好。完成后，关闭 Web 应用程序。

