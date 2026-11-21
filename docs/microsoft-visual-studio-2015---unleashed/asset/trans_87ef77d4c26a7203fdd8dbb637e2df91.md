

| Method | Description |
|---|---|
| 方法 | 描述 |
| getDate(), setDate() | 用于获取/设置月份中的天数。 |
| getDay() | 以数字形式返回给定日期/时间的星期几（0 表示星期日至 6 表示星期六）。 |
| getFullYear(), setFullYear() | 用于获取/设置年份。 |
| getHours(), setHours() | 用于获取/设置给定日期/时间的小时（0–23）。 |
| getMilliseconds(), setMilliseconds() | 用于获取/设置给定日期和时间的毫秒部分。 |
| getMinutes(), setMinutes() | 用于获取/设置给定日期和时间的分钟。 |
| getMonth(), setMonth() | 用于返回给定日期和时间的月份（0–11）。 |
| getSeconds(), setSeconds() | 用于返回给定日期和时间的秒（0–59）。 |
| getTime(), setTime() | 用于获取/设置时间。 |
| getTimezoneOffset() | 返回区域设置的时区偏移量。 |
| toDateString() | 以可读格式返回给定日期。 |
| toTimeString() | 以可读格式返回给定时间。 |
| toString() | 返回给定 Date 的字符串。 |

表 18.4 JavaScript Date 对象

RegExp 对象用于使用 JavaScript 创建和执行正则表达式。这些表达式有助于文本的模式匹配以及查找和替换操作。例如，您可以编写一个正则表达式来确定给定字符串是否匹配有效的电子邮件地址。RegExp 使用其自身的记法来描述模式。这是一种专用的记法。因此，我们在此不予介绍。但是，Web 上有许多优秀的正则表达式参考资料可供使用。

## 使用浏览器对象模型 (BOM)

JavaScript 的关键目的之一是使用 BOM 和 DOM。您使用这些对象来更改用户浏览器中的应用程序。这包括操作外观和感觉、导航到其他页面、修改页面上的内容等。让我们先来看看可以使用 BOM 做什么。

浏览器对象模型是您的页面正在运行的当前浏览器或选项卡的模型。您使用对象 window 来访问此模型。此对象使您可以访问实际浏览器的许多功能。例如，JavaScript 代码 window.print(); 将从您的页面启动浏览器的打印对话框。window 有许多此类方法和属性——此处无法一一列举。但是，以下内容将引导您了解在各种场景中使用 window 的几个示例。

## 提醒用户

您可能已经注意到，在本章中我们已经几次使用了 alert 方法。该方法允许您向屏幕显示文本。在调试 JavaScript 时，这通常很有帮助。alert 方法属于 window 对象。发送警告对话框的方法如下。

点击此处查看代码图像

```
window.alert('Hello World');
```

## 确认用户操作

您可以使用 confirm 方法来确认用户是否要执行给定操作。这将显示一个带有“确定”和“取消”按钮的对话框。如果用户按下“确定”，则结果将返回 true。以下显示了一个示例。

点击此处查看代码图像

```
var isConfirmed = window.confirm('Are you sure?');
if (isConfirmed) {
    //Do something on true.
}
```

## 打开（和关闭）新窗口

window.open 方法允许您创建一个新的浏览器窗口。这样做时，您可以在窗口中加载一个页面。您还可以设置窗口本身的属性，例如高度和宽度。以下显示了打开新窗口并加载“关于”页面的示例。

点击此处查看代码图像

```
var newWin = window.open("home/about", "newWin",
    "width=400, height=500", false);
newWin.focus();
```

然后，您可以使用 window.close 方法关闭窗口。例如，您可能会向“关于”页面（如上一示例中加载的那样）添加一个锚标记。可以将此锚标记设置为调用 window.close 方法，如下所示。

点击此处查看代码图像

```
<a href="javascript:this.window.close();">Close</a>
```

## 相对于另一个窗口打开窗口

window 对象提供定位信息。这包括确定活动窗口相对于当前屏幕的左侧和顶部坐标。以下代码显示了使用此信息在父窗口内稍微偏移地打开新窗口的示例。

点击此处查看代码图像

```
var winWidth = 400;
var winHeight = 500;
var left = (window.screenLeft + 50);
var top = (window.screenTop + 50);
window.open('home/about', 'newWin', 'resizable=no,' +
    'width=' + winWidth + ', height=' + winHeight +
    ', top=' + top + ', left=' + left, false);
```

这些只是您可以使用 window 对象做的几件事。window 对象还提供对多个子对象的访问。这些对象为操作浏览器提供了更多核心功能。例如，screen 对象允许您获取屏幕的高度和宽度（不包括用户的任务栏，即 availHeight 和 availWidth）。图 18.2 显示了 window 的子对象及其简要描述。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_843_0.png)

让我们再看几个示例。以下每个示例都使用 window 对象及其在图 18.2 中显示的子对象。

## 使用 history 进行导航

此 history 对象允许您处理当前浏览器、当前会话中用户导航的 URL。这包括 back 和 forward 方法，用于转到历史记录中的前一个 URL 和下一个 URL。它还包括 go 方法，用于移动到历史记录中的特定项。

以下示例在您的页面上创建后退和前进链接。这相当于使用浏览器的“后退”和“前进”按钮。如果没有页面可供后退或前进，则不会发生任何情况。

点击此处查看代码图像

```
<a href="javascript:this.window.history.back();">Back</a>
<a
href="javascript:this.window.history.forward();">Forward</a>
```

## 使用 location 控制 URL

window.location 对象允许您获取当前 URL 的信息以及导航到新 URL。例如，您可以使用 href 属性返回完整 URL。您还可以使用它将用户发送到新 URL。以下显示了在用户单击链接时使用 reload 方法刷新页面。（当然，您也可以对按钮执行相同操作。）

点击此处查看代码图像

```
<a
href="javascript:window.location.reload();">Refresh</a>
```

## 使用 screen 对象

screen 对象提供有关高度（height 和 availHeight）、宽度（width 和 availWidth）、颜色分辨率（pixelDepth）和颜色调色板深度（colorDepth）的详细信息。您可以使用这些属性来做出关于颜色和窗口大小的决策。例如，以下内容显示了使用 colorDepth 属性来加载针对用户屏幕优化的徽标。

点击此处查看代码图像

```
if (screen.colorDepth <= 8) {
//Load a logo optimized for 8-bit screens.
} else {
//Load a logo optimized for modern screens.
}
```

## 使用 navigator 检查浏览器详细信息

`navigator` 对象提供有关运行页面的当前浏览器的详细信息。这包括用户是否启用了 Cookie（`cookieEnabled`）、浏览器名称（`appName`）、浏览器版本（`appVersion`）、运行浏览器的计算机平台（`platform`）等。

`navigator` 的常见用途是浏览器检测。所有浏览器都不同；它们以不同的方式支持 HTML、CSS、JavaScript 标准。有时，您需要根据给定浏览器的版本来编写 JavaScript 和 HTML。您还可能希望启用 Cookie 才能运行您的应用程序。使用 `navigator`，您可以提前检查，并在使用您的应用程序存在未满足的约束时通知用户。

前面的 BOM 示例说明了使用 `window` 的子对象。也就是说，有一个显著的例外：`document`。`document` 对象使您可以访问页面的实际文档对象模型。这是一个更大（且广泛使用）的对象。让我们接下来看看它。

## 文档对象模型 (DOM)

DOM 由浏览器创建，以表示当前网页的 HTML。然后，您可以在 JavaScript 代码中使用此模型来更新元素。这包括更改值、更新样式、向页面的各个部分添加内容等。

每个浏览器实现 DOM 的方式都不同。这种不一致的实现催生了 jQuery。事实上，大多数 Web 开发人员现在依赖 jQuery，而在以前他们会使用 DOM 方法。jQuery 框架考虑了这些不同的 DOM 实现，并将其从开发人员那里抽象出来。话虽如此，了解 DOM 并能够直接或使用 jQuery 与其协作仍然很重要。本节在深入 jQuery 之前，介绍了使用 DOM 的概述。

DOM 由一个对象（`window.document`）表示，该对象具有一组标准方法，用于访问模型中的节点。该模型是网页的标记，被分解为称为 DOM 树的节点层次结构。这些节点包含四种主要类型：

- 文档节点——表示整个页面标记的最顶层节点。页面的所有其他节点都位于文档节点下。
- 元素节点——表示 HTML 中元素的节点，例如 `<h1>`、`<div>`、`<a>` 和 `<p>`。元素节点包含其他元素节点。它们还可以包含属性和文本节点。
- 属性节点——属性节点提供包含该属性的元素的描述性信息。例如，在标记 `<div id="header">` 中，DOM 为 `<div>` 创建一个节点，该节点

