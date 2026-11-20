

## 29.5 JSF 应用的模型-视图-控制器架构

JSF 应用遵循模型-视图-控制器（MVC）架构，该架构将应用的数据（包含在模型中）与图形呈现（视图）和处理逻辑（控制器）分开。图 29.12 显示了 MVC 中组件之间的关系。

![](img/7bdfb16b216e105fe58410de9f72b932_1287_0.png)

图 29.12 | 模型-视图-控制器架构。

在 JSF 中，控制器是 JSF 框架，负责协调视图和模型之间的交互。模型包含应用的数据（通常存储在数据库中），视图展示模型中存储的数据（通常以网页形式）。当用户与 JSF Web 应用的视图交互时，框架与模型交互以存储和/或检索数据。当模型发生变化时，视图会使用更改后的数据进行更新。

## 29.6 常用 JSF 组件

如前所述，在第 29.4 节中，JSF 支持多个标签库。在本节中，我们介绍 JSF HTML 标签库中的几个元素以及 JSF Core 标签库中的一个元素。图 29.13 总结了本节讨论的元素。

| JSF 组件 | 描述 |
| :--- | :--- |
| h:form | 将 XHTML 表单元素插入页面中。 |
| h:commandButton | 显示一个按钮，单击时触发事件。通常，此类按钮用于将表单的用户输入提交到服务器进行处理。 |
| h:graphicImage | 显示图像（例如，GIF 和 JPG）。 |
| h:inputText | 显示一个文本框，用户可在其中输入内容。 |
| h:outputLink | 显示超链接。 |
| h:panelGrid | 显示 XHTML 表格元素。 |
| h:selectOneMenu | 显示一个下拉选项列表，用户可从中进行选择。 |
| h:selectOneRadio | 显示一组单选按钮。 |
| h:selectItem | 指定 h:selectOneMenu 或 h:selectOneRadio（以及其他类似组件）中的一个选项。 |

图 29.13 | 常用 JSF 组件。

JSF 框架将所有这些元素映射为 XHTML 元素和 JavaScript 代码的组合，以使浏览器能够呈现页面。JavaScript 是一种脚本语言，在当今所有流行的 Web 浏览器中均可解释执行。它可用于在 Web 浏览器中操作网页元素并与用户交互的任务。您可以在我们的 JavaScript 资源中心 www.deitel.com/JavaScript/ 中了解有关 JavaScript 的更多信息。

图 29.14 显示了一个用于收集用户输入的表单。[注：要从头创建此应用程序，请查看第 29.4.3 节中的步骤，并将应用程序命名为 WebComponents。] h:form 元素（第 14–55 行）包含用户与之交互以向 JSF 应用提供数据（例如注册或登录信息）的组件。本示例使用图 29.13 中总结的组件。当用户单击“注册”按钮时，本示例不执行任何任务。稍后，我们将演示如何为其中许多组件添加功能。

```
<?xml version="1.0" encoding="UTF-8" ?>
<!-- index.xhtml -->
<!-- Registration form that demonstrates various JSF components -->
<!DOCTYPE HTML PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml"
xmlns:h="http://java.sun.com/jsf/html"
xmlns:f="http://java.sun.com/jsf/core">
<h:head>
<title>Sample Registration Form</title>
</h:head>
<h:body>
<h:form>
<h3>Registration Form</h3>
<p>Please fill in all fields and click Register</p>
<h:panelGrid columns="4" style="height: 96px; width:456px;">
<h:graphicImage name="fname.png" library="images"/>
<h:inputText id="firstNameInputText"/>
<h:graphicImage name="lname.png" library="images"/>
<h:inputText id="lastNameInputText"/>
<h:graphicImage name="email.png" library="images"/>
<h:inputText id="emailInputText"/>
<h:graphicImage name="phone.png" library="images"/>
<h:inputText id="phoneInputText"/>
</h:panelGrid>
<h:graphicImage name="publications.png" library="images"/>
<br/>Which book would you like information about?</p>
<h:selectOneMenu id="booksSelectOneMenu">
<f:selectItem itemValue="CHTP"
itemLabel="C How to Program" />
<f:selectItem itemValue="JavaHTP"
itemLabel="Java How to Program" />
<f:selectItem itemValue="IW3HTP"
itemLabel="Internet &amp; World Wide Web How to Program" />
36 <f:selectItem itemValue="HTTP"
37 itemLabel="Java How to Program" />
38 <f:selectItem itemValue="VB.NET"
39 itemLabel="Visual Basic How to Program" />
40 <f:selectItem itemValue="VC#.NET"
41 itemLabel="Visual C# How to Program" />
42
43 <h:selectOneMenu
44 value="#{user.book}">
45 Click here to learn more about our books
46 </h:outputLink>
47 <h:graphicImage name="os.png" library="images"/>
48 <h:selectOneRadio id="osSelectOneRadio">
49 <f:selectItem itemValue="WindowsVista"
50 itemLabel="Windows Vista"/>
51 <f:selectItem itemValue="Win7"
52 itemLabel="Windows 7"/>
53 <f:selectItem itemValue="MacOS X"
54 itemLabel="Mac OS X"/>
55 <f:selectItem itemValue="Linux"
56 itemLabel="Linux"/>
57 <f:selectItem itemValue="Other"
58 itemLabel="Other"/>
59 </h:selectOneMenu>
60 <h:commandButton value="Register"/>
61 </h:form>
62 </h:body>
63 </html>
```

![](img/7bdfb16b216e105fe58410de9f72b932_1289_0.png)

图 29.14 演示各种 JSF 组件的注册表单。（第 2 部分，共 2 部分。）

### h:panelGrid 元素

第 17–26 行定义了一个 h:panelGrid 元素，用于组织页面中的元素。此元素在页面中插入一个 XHTML 表格。h: 前缀表示 panelGrid 来自 JSF HTML 标签库。**列数** 属性指定表格中的列数。**h:panelGrid** 的开始标签（第 17 行）和结束标签（第 26 行）之间的元素会按照它们在 JSF 页面中出现的顺序，自动从左到右放置在表格的列中。当某行中的元素数量超过列数时，**h:panelGrid** 会创建新行。我们使用 **h:panelGrid** 来控制页面用户信息部分中 **h:graphicImage** 和 **h:inputText** 元素的位置。在此例中，**h:panelGrid** 中有八个元素，因此前四个（第 18–21 行）被放置在表格的第一行，最后四个被放置在第二行。**h:panelGrid** 的 **样式** 属性指定表格的 CSS 格式。我们使用 CSS 属性 **宽度** 和 **高度** 以像素（px）为单位指定表格的宽度和高度。**h:panelGrid** 包含 **h:graphicImage** 和 **h:inputText** 元素的成对组合。

### h:graphicImage 元素和资源库

每个 **h:graphicImage** 在页面中显示一张图像。例如，第 18 行插入图像 **fname.png**——由 **名称** 属性指定。从 JSF 2.0 开始，您可以通过将资源（例如图像、CSS 文件、JavaScript 文件）放置在项目 **Web 页面** 节点下的应用 **资源** 文件夹中，将其添加到 Web 应用中。资源的每个子文件夹都代表一个资源库。通常，图像放置在 **图像** 库中，CSS 文件放置在 **CSS** 库中。在第 18 行，我们使用 **库** 属性指定图像位于 **图像** 库中。JSF 知道该属性的值代表资源文件夹中的一个文件夹。

您可以在资源文件夹中创建任何喜欢的库。要创建此文件夹：

- 1. 在 NetBeans 项目选项卡中展开应用的节点。
- 2. 右键单击 **Web 页面** 节点并选择 **新建 > 文件夹...** 以显示 **新建文件夹** 对话框。**[注：** 如果弹出菜单中没有 **文件夹...** 选项，请选择 **其他...**，然后在 **类别** 窗格中选择 **其他**，在 **文件类型** 窗格中选择 **文件夹** 并单击 **下一步 >**。**]
- 3. 将 **资源** 指定为 **文件夹名称** 并按 **完成**。

接下来，右键单击您刚刚创建的资源文件夹并创建一个 **图像** 子文件夹。然后，您可以将文件系统中的图像拖动到 **图像** 文件夹以将其添加为资源。本示例中的图像位于本章示例的 **图像** 目录中。

第 18 行中的 **h:graphicImage** 是所谓的 **空元素**——即开始标签和结束标签之间没有内容的元素。在这样的元素中，数据通常作为开始标签中的属性指定，例如第 18 行中的 **名称** 和 **库** 属性。您可以通过在开始标签的右尖括号前紧跟一个斜杠来关闭空元素（如第 18 行所示），也可以显式编写结束标签。

### h:inputText 元素

第 19 行定义了一个 **h:inputText** 元素，用户可在其中输入文本，或应用可在其中显示文本。对于页面中其他元素可能访问或可能在服务器端代码中使用的任何元素，您都应指定 **id** 属性。在本示例中，我们指定了这些属性，尽管该应用不提供任何功能。我们将从下一个示例开始使用 **id** 属性。

