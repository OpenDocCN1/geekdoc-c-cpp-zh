

## jQuery登场

jQuery的首个实现于2006年推出，已从一种简便的跨浏览器DOM操作方式发展成为一个稳定、功能强大的库。该库不仅包含DOM操作工具，还包含许多额外功能，使跨浏览器JavaScript编码变得更加简单高效。事实上，你将在本章后面了解到的许多JavaScript框架，都依赖jQuery库来实现自身功能。

撰写时的当前版本为3.2.1，jQuery还有一个额外的高级用户界面扩展库，可以与现有库一起使用，以快速构建和部署丰富的用户界面，或为现有组件添加各种吸引人的效果。

### 注意

jQuery的主页位于http://jquery.com/，你不仅可以下载最新版本，还可以获取丰富的文档和示例代码。配套的UI库可在http://jqueryui.com/找到。

### 提示

如果你不想在自己的本地开发机器或生产服务器上下载和存储jQuery库，可以使用内容分发网络（如Google托管的网络）上的远程托管版本。不要在HTML文件中引用本地托管的.js文件，而是使用以下代码链接到代码的稳定压缩版本：

```
<script src="http://ajax.googleapis.com/ajax/libs/jquery/3.2.1/jquery.min.js" type="text/javascript"></script>
```

在许多情况下，这比自行托管版本性能更好，因为Google的服务器针对低延迟、大规模并行内容分发进行了优化。此外，任何访问过你页面且也访问过引用同一文件的其他页面的人，都会在浏览器中缓存该文件，无需再次下载。

jQuery的核心是一种复杂的跨浏览器页面元素选择方法。用于获取元素的选择器基于简单的CSS类似选择器样式的组合，因此，凭借你在本书前面章节学到的CSS技术，你应该能轻松上手jQuery。以下是几个简短的jQuery代码示例，以说明我的观点。

例如，如果你想获取ID为someElement的元素，只需使用：

```
$("#someElement")
```

或者，要返回具有someClass类名的元素集合，可以简单地使用：

```
$(".someClass")
```

我们可以非常简单地获取或设置所选元素关联的值。例如，假设我们想隐藏所有类名为hideMe的元素。我们可以用一行代码，以完全跨浏览器的方式完成：

```
$(".hideMe").hide();
```

操作HTML和CSS属性同样简单。例如，要将“powered by jQuery”短语追加到所有段落元素，我们只需编写以下内容：

```
$("p").append(" powered by jQuery");
```

然后，要更改这些相同元素的背景颜色，我们可以直接操作其CSS属性：

```
$("p").css("background-color", "yellow");
```

此外，jQuery还包含简单的跨浏览器方法，用于确定元素是否具有某个类、添加和删除类、获取和设置CSS属性，以及轻松处理跨浏览器事件。关联的jQuery UI库添加了大量UI小部件（如日期选择器、滑块、对话框和进度条）、动画工具、拖放功能等。

### 准备使用jQuery

如前几章所学，在代码中包含任何JavaScript库都只需通过`<script>`元素链接到它即可。

你有两种存储库的选择：可以下载并将其存储在自己的服务器上，也可以使用内容分发网络（如Google或甚至jQuery官方托管的网络）上的远程托管版本。

如果下载jQuery并将其保存在自己的服务器上，我建议将其放在名为js（即“javascript”）的目录中，或者专门用于资产的另一个目录中（事实上，你甚至可以将其命名为assets），以免它在你维护的所有其他文件中丢失。然后，像这样引用它：

```
<script src="js/jquery-3.2.1.min.js" type="text/javascript"></script>
```

### 注意

文件名中的“min”是指库的压缩版本，即完全可运行但从源代码中删除了所有空格、换行符和其他不必要字符的版本。压缩版本还会将内部变量和函数名重命名为更短的版本（因为人类不会阅读压缩版本）。因此，此压缩版本体积更小，最终用户下载所需的时间和带宽更少，同时保留所有原始功能。压缩代码不易被人类阅读，但计算机没有问题，因为对它们来说不必要的空格无关紧要。

我通常使用Google内容分发网络，这意味着一个如下所示的`<script>`标签：

```
<script
  src="http://ajax.googleapis.com/ajax/libs/jquery/3.2.1/jquery.min.js"
  type="text/javascript">
</script>
```

不过，你应该使用自己更习惯的方式，只要你知道两者的区别即可。

### 熟悉$().ready处理程序

如前几章所述，你使用了`window.onload`事件处理程序在页面加载时打开一个新窗口。jQuery有自己的处理程序，用途相同，但名称可能更明确；此处理程序确保在检测到DOM就绪状态之前，页面内的任何内容都无法被操作。

### 提示

就绪意味着完整的DOM已准备好进行操作，但不一定意味着所有资产（如图像和其他多媒体）都已完全下载并可用。

`$().ready`处理程序的语法很简单：

```
$().ready(function() {
  // jQuery code goes here
});
```

你编写的几乎所有jQuery代码都将从此类语句中执行。与你之前看到的JavaScript `onload`事件处理程序一样，`$().ready`处理程序完成两件事：

- 它确保代码在DOM可用之前不会运行；也就是说，它确保你的代码可能尝试访问的任何元素都已存在，因此你的代码不会返回任何错误。
- 它通过将代码与语义（HTML）和表现（CSS）层分离，帮助使你的代码不干扰页面。

清单10.1使你能够通过加载文档并观察jQuery在DOM可用（即已实现就绪状态）时向控制台写入消息，来观察就绪状态的发生。

### 清单10.1 确保就绪状态

```
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Hello World!</title>
    <script
        src="http://ajax.googleapis.com/ajax/libs/jquery/3.2.1/jquery.min.js"
        type="text/javascript"></script>
    <script type="text/javascript">
        $(document).ready(function() {
            console.log("Yes, I am ready!");
        });
    </script>
</head>
<body>
    <h1 style="text-align: center">Hello World!<br>Are you ready?</h1>
</body>
</html>
```

如果你打开网络浏览器，打开开发者工具，然后切换到控制台，加载这个特定网页时，你应该会看到“Yes, I am ready!”消息打印到控制台，如图10.1所示。当文档达到就绪状态时，jQuery会打印此消息。

![](img/fd1a045802321d7c8ab685a617971216_282_0.png)

图10.1 jQuery已向控制台写入消息，声明就绪状态。

在文档达到就绪状态后（这应该只需几毫秒，除非你在寻找控制台日志语句，否则对人类眼睛来说几乎无法察觉），你的页面可以继续按计划进行交互。

### 选择DOM和CSS内容

当文档处于就绪状态后，你应该准备好用代码做更多事情。在深入探讨使用jQuery操作内容的具体操作之前，让我们先看看一些使你能够选择HTML元素的jQuery语句。操作内容的第一步是弄清楚你想要操作的内容，而以下语句可以帮助你做到这一点。

这些jQuery语句各自返回一个对象，其中包含由你看到的表达式指定的DOM元素数组。这些语句都基于jQuery包装器语法：$("")。

```
$("span"); // all HTML span elements
$("#theElement"); // the HTML element having an ID of "theElement"
$(".theClassname"); // HTML elements having a class of "theClassname"
$("div#theElement"); // the <div> element with an ID of "theElement"
$("ul li a.theClassname"); // anchors with class "theClassname"
// that are within list items
$("p > span"); // spans that are direct children of paragraphs
$("input[type=password]"); // inputs that have the specified type
$("p:first"); // the first paragraph on the page
$("p:even"); // all even numbered paragraphs
```

这些示例都是DOM和CSS选择器，但jQuery还有自己的自定义选择器，例如：

```
$(":header"); // all header elements (h1 to h6)
$(":button"); // all button elements (inputs or buttons)
$(":radio"); // all radio buttons
$(":checkbox"); // all check boxes
$(":checked"); // all selected check boxes or radio buttons
```

如果你注意到，前面的jQuery行都没有关联任何操作。这些选择器仅从DOM中获取所需元素。在接下来的几个部分中，你将学习如何处理所选内容。

### 操作HTML内容

jQuery的html()和text()方法使你能够获取和设置所选元素（使用前一部分中的语句）的内容，而attr()方法帮助你获取和设置单个元素属性的值。让我们看看以下代码片段中的一些示例。

