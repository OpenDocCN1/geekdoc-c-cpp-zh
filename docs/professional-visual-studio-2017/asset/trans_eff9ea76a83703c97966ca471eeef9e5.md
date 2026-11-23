

![](img/4b094f2fedf2a850ca45ab75a3c83389_266_0.png)

## 图 7-13

## 参数信息

在创建对函数的调用时，IntelliSense 会在你输入时显示参数信息。问题在于，只有在实际修改函数调用时才会显示参数信息。因此，在创建或更改函数调用时可以看到这个有用的工具提示，但如果只是查看代码，则看不到。结果是，程序员有时会无意中在代码中引入更改，因为他们故意修改函数调用，以便查看与调用关联的参数信息。而这些更改虽然在功能上无意义，但可能导致源代码控制检测到冲突。
Visual Studio 2017 通过提供一个易于访问的命令来消除这个潜在问题，该命令可在不修改代码的情况下显示信息。键盘快捷键 Ctrl+Shift+Space 显示有关函数调用的信息，如图 7-14 所示。你也可以通过“编辑 > IntelliSense > 参数信息”菜单命令访问此信息。

```
c.PrintGreeting("Mike");
void Customer.PrintGreeting(string customerName, [string format = "Hello {0}"])
```

## 图 7-14

在图 7-14 中，PrintGreeting 方法采用两个参数。第二个参数是可选的，并显示在方括号中，带有显示其默认值的赋值（如果你未提供一个）。VB 程序员会熟悉此语法，并且自版本 4.0 起已包含在 C# 中。

## 快速信息

同样，有时你想在不修改代码的情况下查看有关对象或接口的信息。键盘快捷键 Ctrl+K, Ctrl+I 或将鼠标悬停在对象名称上会显示一个简短的工具提示，解释对象是什么以及它是如何声明的（请参见图 7-15）。

![](img/4b094f2fedf2a850ca45ab75a3c83389_267_0.png)

## 图 7-15

你也可以通过“编辑 > IntelliSense > 快速信息”菜单命令显示此工具提示。

## JavaScript IntelliSense

如果你构建 Web 应用程序，可以使用 JavaScript 为用户提供更丰富的客户端体验。与 C# 和 Visual Basic 不同，后者是编译语言，JavaScript 是一种解释型语言，这意味着传统上 JavaScript 程序的语法直到加载到浏览器中才会得到验证。虽然这在运行时可以给你带来很大的灵活性，但它需要纪律、技能，并高度重视测试，以避免大量常见错误。

除此之外，在为浏览器开发 JavaScript 组件时，你必须跟踪许多不同的元素。这可能包括 JavaScript 语言功能、HTML DOM 元素以及手写和第三方库。幸运的是，Visual Studio 2017 为 JavaScript 提供了完整的 IntelliSense 体验，可以帮助你跟踪所有这些元素并警告你语法错误。

当你在代码编辑器窗口中键入 JavaScript 时，Visual Studio 会列出关键字、函数、参数、变量、对象和属性，就像你使用 C# 或 Visual Basic 一样。这适用于内置的 JavaScript 函数和对象，以及你在自定义脚本中定义的和在第三方库中找到的函数和对象。Visual Studio 还可以检测并突出显示 JavaScript 代码中的语法错误。

> 注意
> 每个 Visual Studio 2017 安装的键盘快捷键取决于所选的设置（即 Visual Basic 开发人员、Visual C# 开发人员等）。本章中的所有快捷键均基于使用常规开发人员配置文件设置。

> 注意
> 自 Internet Explorer 3.0 以来，Microsoft 一直维护着自己的 JavaScript 方言，称为 JScript。从技术上讲，Visual Studio 2017 中的 JavaScript 工具旨在与 JScript 配合使用，因此你有时会看到包含此名称的菜单选项和窗口标题。在实践中，两种语言之间的差异非常小，以至于工具对两者都同样有效。

### JavaScript IntelliSense 上下文

为防止你意外引用不可用的 JavaScript 元素，Visual Studio 2017 根据你编辑的 JavaScript 块的位置构建 IntelliSense 上下文。上下文由以下项目组成：

- 当前脚本块：这包括 .aspx、.ascx、.master、.html 和 .htm 文件的内联脚本块。
- 通过 <script /> 元素或 ScriptManager 控件导入到当前页面的任何脚本文件。在这种情况下，导入的脚本文件必须具有 .js 扩展名。
- 使用 references 指令引用的任何脚本文件（请参阅“引用另一个 JavaScript 文件”部分）。
- 对 XML Web 服务的任何引用。
- Microsoft AJAX 库中的项目（如果你在启用 AJAX 的 ASP.NET Web 应用程序中工作）。

### 引用另一个 JavaScript 文件

有时一个 JavaScript 文件建立在另一个文件的基础功能之上。发生这种情况时，通常由使用它们的任何页面共同引用，但没有明确定义的直接引用。由于没有明确引用，Visual Studio 2017 无法将具有基础功能的文件添加到 JavaScript IntelliSense 上下文中，你将无法获得完整的 IntelliSense 支持。例外情况是当你创建基于 JavaScript 的 Windows 应用商店应用程序时，所有引用都会被遍历以提供完整的 IntelliSense 上下文。

> 注意
> Visual Studio 会跟踪上下文中的文件，并在其中任何一个更改时更新 JavaScript IntelliSense。有时此更新可能处于挂起状态，JavaScript IntelliSense 数据将过时。你可以通过选择“编辑 > IntelliSense > 更新 JScript IntelliSense”来强制 Visual Studio 更新 JavaScript IntelliSense 数据。

为允许 Visual Studio 发现基础文件并将其添加到上下文中，你可以使用 references 指令对其提供引用。references 指令是一种特殊的注释，提供有关另一文件位置的信息。你可以使用 references 指令对以下任何内容提供引用：

- 其他 JavaScript 文件：这包括 .js 文件和嵌入在程序集中的 JavaScript。它不包括绝对路径，因此你引用的文件必须是当前项目的一部分。
- Web 服务 (.asmx) 文件：这些文件也必须是当前项目的一部分，并且 Web 应用程序项目中的 Web 服务文件不受支持。
- 包含 JavaScript 的页面：可以以这种方式引用一个页面。如果引用了任何页面，则无法进行其他引用。

以下是 references 指令的一些示例。这些必须出现在 JavaScript 文件中的任何其他代码之前。

## JavaScript

```
// JavaScript file in current folder
/// <reference path="Toolbox.js"/>

// JavaScript file in parent folder
/// <reference path="../Toolbox.js"/>

// JavaScript file in a path relative to the root folder of the site
/// <reference path="~/Scripts/Toolbox.js"/>

// JavaScript file embedded in Assembly
/// <reference name="Ajax.js" path="System.Web.Extensions,..." />

// Web Service file
/// <reference path="MyService.asmx"/>

// Standard Page
/// <reference path="Default.aspx" />
```

> 注意
> references 指令的工作范围存在一些限制。

首先，引用当前项目外部路径的 references 指令将被忽略。其次，references 指令不会被递归计算，因此只有当前正在编辑的文件中的指令才会用于帮助构建上下文。上下文中其他文件内的 references 指令不会被使用。

## XAML IntelliSense

自引入 XAML 以来，编辑器窗口中就支持 IntelliSense。从结构上讲，XAML 是格式良好的 XML，因此，对于 Visual Studio 识别其架构的任何 XML 文件，XAML 文件也具有相同的功能。因此，开发人员手动输入 XAML 相当容易。不同的元素随处可用，与每个元素关联的属性也是如此。

XAML IntelliSense 出现问题的地方在于数据绑定。XAML 提供的数据绑定语法非常丰富，但 IntelliSense 从未能够提供开发人员期望的提示。原因并不难理解——数据绑定所依赖的数据上下文是一个运行时值。由于编辑不是运行时值，因此很难确定数据上下文上公开的属性。

在 Visual Studio 2017 中，数据绑定的 IntelliSense 可用，但有一些注意事项。要求是 XAML 文档的数据上下文必须在文档内定义。如果你在 XAML 文档外部设置数据上下文（如果你使用模型-视图-视图模型 (MVVM) 模式，这是一种常见做法），则需要在文档内设置设计时数据上下文。这不会影响 XAML 页面的运行时功能，但仍允许 IntelliSense 获取必要的信息。

另一个问题是 IntelliSense 如何处理资源（例如数据模板）中的数据绑定。这些数据模板可以定义在外部资源字典中，这使得 IntelliSense 无法确定活动数据上下文是什么。为解决此问题，你可以直接在外部资源字典中为模板设置设计时数据上下文。或者，在设计时-

