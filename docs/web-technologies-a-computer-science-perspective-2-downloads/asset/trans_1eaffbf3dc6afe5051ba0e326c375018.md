

为 JavaScript 制定标准。ECMA-262 标准的第三版 [ECMA-262] 于 1999 年发布，对使 JavaScript 和 JScript 更加接近起到了很大帮助。JavaScript 1.5（即 Mozilla 1.4 中实现的版本）符合 ECMAScript 第 3 版（除 bug 外），JScript 5.5 版（即 IE5.5 中实现的版本）及更高版本似乎也符合标准。Opera 和 Safari 等其他浏览器也支持 ECMAScript 标准。

因此，本章将重点介绍 ECMAScript 第 3 版，并将其简称为“JavaScript”。除另行说明外，此处介绍的所有示例均可在 Mozilla 1.4 和 IE6 中运行。

## 4.2 JavaScript 简介

我想以一个“Hello World！”JavaScript 程序作为开头。只有一个问题：JavaScript 本身没有用于执行输出的语句。相反，JavaScript 语言规范将提供输出（和输入）方法的任务留给了浏览器。幸运的是，某些方法几乎所有现代浏览器都支持，尽管从技术上讲它们并非任何标准的一部分。因此，我们将使用其中一种方法 alert() 来编写一个 JavaScript“Hello World！”程序（window 对象将在 4.3.1 节中讨论）：

```
window.alert("Hello World!");
```

我们可以通过在 HTML 文档的 script 元素中引用包含该程序的文件来执行此程序。例如，如果给定的 JavaScript 代码放置在与图 4.1 中的 HTML 文档同一目录下的名为 JSHelloWorld.js 的文件中，那么将此文档加载到浏览器中将导致代码执行。如果将此文档加载到 Mozilla 1.4 中，则将出现图 4.2 所示的弹出窗口。浏览器窗口将无响应，直到此警告框被关闭（通过单击 OK 按钮或关闭窗口；在 Windows 中，如图所示，通过单击警告框窗口右上角的 × 图标）。警告框关闭后，浏览器窗口本身的客户区将完全为空。

```
<!DOCTYPE html
PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>
JSHelloWorld.html
</title>
<script type="text/javascript" src="JSHelloWorld.js">
</script>
</head>
<body>
</body>
</html>
```

图 4.1 加载并执行文件 JSHelloWorld.js 中 JavaScript 程序的 HTML 文档。

![](img/c6d57da9075e1512a2e36abf96b9b0f2_210_0.png)

图 4.2 由 JavaScript 语句生成的警告框。

与输出一样，JavaScript 本身也没有输入语句。同样，大多数浏览器都实现了 prompt() 方法，可以像下面的代码所示那样调用：

```
var inString = window.prompt("Enter JavaScript code to be tested:", "");
```

这将弹出一个窗口，显示其第一个字符串参数的值，并提供一个文本框，用户可以在其中输入信息，该文本框最初包含第二个参数给定的字符串（图 4.3）。prompt() 方法返回的值是用户输入的字符串，前提是用户在输入字符串后单击 OK（有关 prompt() 的更多详细信息将在第 5 章中介绍）。

在对 JavaScript 有了初步了解后，让我们在深入探讨语言细节之前，简要考虑一下开发 JavaScript 程序与更传统（Java/C++）程序开发之间的一些不同之处。

## 4.3 JavaScript 概述

本节概述了 JavaScript 与各类编程语言的关系，以及这种关系如何影响 JavaScript 程序的开发。我们还将简要介绍一些 JavaScript 软件开发工具，以便您在阅读本章其余部分时可以尝试自己的代码。

![](img/c6d57da9075e1512a2e36abf96b9b0f2_210_1.png)

图 4.3 带有用户输入的提示弹出窗口。

### 4.3.1 脚本语言

您可能已经注意到，我们不需要在执行“Hello World！”JavaScript 程序之前对其进行编译。无需在执行前编译的编程语言称为解释型语言。读取并执行用解释型语言编写的程序的软件称为解释器。大多数现代浏览器都包含 JavaScript 解释器。

用解释型语言编写的程序通常比用 Java 等编译型语言编写的程序更易于维护。例如，修改解释型程序后无需记住重新编译，而且由于没有源文件的编译版本，需要管理的文件也更少。用解释型语言编写的程序也通常比用传统编译型语言编写的等效程序更简单。单行“Hello World！”程序就是一个例子。另一个例子是，虽然 Java 有多种数值数据类型（int、float、double 等），但 JavaScript 只有一种 Number 数据类型。因此，Java 中选择合适的数值数据类型以及在类型之间进行强制转换的一些复杂性在 JavaScript 中不存在。

当然，编译型语言也有一些优势。首先，解释型程序的执行时间通常比用编译型语言编写的类似程序更长。原因之一是，在解释型语言的执行过程中必须发生类似编译的过程，而在编译型语言中，这种过程发生在执行之前。同样，像 JavaScript 这样的解释型语言的简单性是以代码效率较低为代价的。例如，Java 提供多种不同的数值数据类型，是为了让编译器可以为当前问题选择针对算术运算进行优化的实现。而 JavaScript 则相反，它对每个算术运算都使用一种通用的——因此通常不是最优的——实现。

许多解释型语言（如 JavaScript）也是脚本语言。脚本语言是一种专门的编程语言，旨在用于在特定软件环境中自动化任务。例如，如果您使用过 Linux，可能听说过 shell 脚本。这些通常是小型程序，用于发出 Linux shell 命令（即您在 shell 提示符窗口中输入的那种命令），以使操作系统执行某些功能。例如，shell 脚本是更改目录中所有文件扩展名的一种便捷方式。这可以手动完成，但脚本可以用来自动化原本可能是一项繁琐的过程。

JavaScript 也旨在在某个软件环境中运行，或者更准确地说，在许多软件环境中运行。最初的 LiveScript 语言旨在作为 Netscape 的 LiveWire™ Web 服务器软件的一部分以及在 Netscape 浏览器中使用。JScript 同样可以在 Microsoft 的 IIS Web 服务器以及 Internet Explorer 浏览器中运行。此外，许多 Microsoft 操作系统还提供一个脚本主机应用程序，基本上允许使用 JScript 执行 Windows 等效的 Linux shell 脚本。某些其他软件应用程序也包含 JavaScript 解释器，例如 Dreamweaver Web 开发工具。

为了适应这种多样的脚本环境，每个 JavaScript 实现实际上都由两个软件组件组成。主要组件是脚本引擎，它包括 JavaScript 解释器以及无论脚本环境如何都必须存在的核心 ECMAScript 功能。JavaScript 脚本引擎是本章的重点。完整 JavaScript 实现的第二个组件是 *托管环境*，它为在环境中运行的 JavaScript 程序提供特定于环境的功能。`alert()` 和 `prompt()` 方法是 Mozilla 和 IE6 托管环境的一部分。这些以及大多数现代浏览器中发现的许多其他托管环境功能将在第 5 章中介绍。

所有托管环境功能以及许多脚本引擎功能都是通过对象提供的。ECMAScript 定义要求并且因此由脚本引擎提供的对象称为 *原生对象*，而由托管环境提供的对象称为 *宿主对象*。在 JavaScript“Hello World！”示例中，`window` 是原生对象的名称（尽管其中一些方法由托管环境提供）。*内置对象* 是在脚本引擎初始化期间自动构建的原生对象，而不是作为程序执行期间对构造函数的调用结果而构建的。`window` 对象是内置对象的一个示例，因为它可以立即使用，而无需显式构建。

### 4.3.2 编写和测试 JavaScript 程序

可以使用各种工具编写 JavaScript 代码。许多 JavaScript 程序都很小；对于这种情况，像 Windows 记事本这样的简单文本编辑器可能就足够了。如果您使用 GNU® Emacs 编辑器（可在多个平台上运行），则在 `.emacs` 初始化文件中包含以下语句时，它将对您的 JavaScript 代码进行着色：

```
;; Turn on C++/other highlighting
(global-font-lock-mode)

;; Turn on a JavaScript mode for .js files
(require 'generic-x)
(add-to-list 'generic-extras-enable-list 'javascript-generic-mode)
```

对于较大的项目，有针对 JavaScript 开发定制的商业工具可用。例如，Microsoft 的 Visual InterDev® Web 开发系统包含各种 JavaScript 生产力功能，例如自动提供对象属性和方法列表。

输入 JavaScript 代码后，下一步是执行程序，因为 JavaScript 不会编译，因此执行前不需要编译步骤。虽然缺乏编译简化了开发过程，但也意味着在执行 JavaScript 程序之前没有编译器错误消息来提醒您潜在的问题。相反，任何错误消息都会在执行程序时生成。此外，为了保持语言的简单和灵活，JavaScript 放弃了许多安全功能——这些功能通常存在于编译型语言中，可帮助程序员避免难以调试的错误。例如，在 JavaScript 中有必要声明变量，这乍看之下似乎是一个对程序员友好的功能。但为了说明这可能引起的问题，请注意，如果您在 JavaScript 赋值语句的左侧拼写错误变量名，则脚本引擎会悄悄创建一个带有拼写错误名称的新变量。显然，在调试 JavaScript 代码时，您会希望牢记这类问题。

