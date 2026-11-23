

在此代码中，pageWidth 和 pageHeight 分别被赋予 window.innerWidth 和 window.innerHeight 的初始值。然后会检查 pageWidth 的值是否为数字；如果不是，则代码通过使用 document.compatMode 来确定页面是否处于标准模式。（此属性在第 11 章中有详细讨论。）如果是，则使用 document.documentElement.clientWidth 和 document.documentElement.clientHeight；否则，使用 document.body.clientWidth 和 document.body.clientHeight。

对于移动设备，window.innerWidth 和 window.innerHeight 是视觉视口的尺寸，即屏幕上页面的可见区域。移动版 Internet Explorer 不支持这些属性，但在 document.documentElement.clientWidth 和 document.documentElement.clientHeight 上提供相同的信息。当你在页面上缩放时，这些值会发生变化。

在其他移动浏览器中，document.documentElement 的测量值提供布局视口的尺寸，即渲染页面的实际尺寸（与仅为整个页面一小部分的视觉视口相对）。移动版 Internet Explorer 将此信息存储在 document.body.clientWidth 和 document.body.clientHeight 中。当你缩放时，这些值不会发生变化。

由于与桌面浏览器存在这些差异，你可能需要先确定用户是否在移动设备上，再决定使用和遵循哪些测量值。

> 移动视口是一个复杂的话题，包含各种例外和注意事项。移动开发顾问 Peter-Paul Koch 在 http://quirksmode.org/mobile/viewports2.html 上概述了他所有的研究。如果你正在为移动设备开发，建议阅读此内容。

可以使用 resizeTo() 和 resizeBy() 方法调整浏览器窗口大小。每个方法接受两个参数：resizeTo() 期望一个新的宽度和高度，而 resizeBy() 期望每个维度的差值。以下是示例：

```
//resize to 100 x 100
window.resizeTo(100, 100);

//resize to 200 x 150
window.resizeBy(100, 50);

//resize to 300 x 300
window.resizeTo(300, 300);
```

与窗口移动方法类似，调整大小的方法可能被浏览器禁用，并且在 Internet Explorer 7+、Chrome 和 Opera 中默认处于禁用状态。同样，与移动方法一样，这些方法仅适用于最顶层的窗口对象。

## 导航和打开窗口

window.open() 方法既可用于导航到特定 URL，也可用于打开新的浏览器窗口。此方法接受四个参数：要加载的 URL、窗口目标、功能字符串，以及一个布尔值，指示新页面是否应在浏览器历史记录中取代当前加载的页面。通常只使用前三个参数；最后一个参数仅在不打开新窗口时适用。

如果传递给 window.open() 的第二个参数是已存在的窗口或框架的名称，则 URL 将加载到该名称的窗口或框架中。以下是示例：

```
//same as <a href="http://www.wrox.com" target="topFrame"></a>
window.open("http://www.wrox.com/", "topFrame");
```

此行代码的作用就像用户单击了一个链接，该链接的 href 属性设置为 "http://www.wrox.com"，target 属性设置为 "topFrame"。如果存在名为 "topFrame" 的窗口或框架，则 URL 将在那里加载；否则，将创建一个新窗口并赋予名称 "topFrame"。第二个参数也可以是任何特殊窗口名称：_self、_parent、_top 或 _blank。

## 弹出窗口

当第二个参数不标识现有窗口或框架时，将根据作为第三个参数传递的字符串创建新窗口或选项卡。如果缺少第三个参数，则将使用所有默认浏览器窗口设置打开新浏览器窗口（或选项卡，取决于浏览器设置）。（工具栏、位置栏和状态栏均根据浏览器的默认设置进行设置。）在不打开新窗口时，第三个参数会被忽略。

第三个参数是一个逗号分隔的设置字符串，用于指示新窗口的显示信息。下表描述了各种选项。

| 设置 | 值 | 描述 |
| :--- | :--- | :--- |
| fullscreen | "yes" 或 "no" | 指示创建时浏览器窗口应最大化。仅限 Internet Explorer。 |
| height | Number | 新窗口的初始高度。这不能小于 100。 |
| left | Number | 新窗口的初始左坐标。这不能是负数。 |
| location | "yes" 或 "no" | 指示是否应显示位置栏。默认值因浏览器而异。当设置为 "no" 时，位置栏可能被隐藏或禁用（取决于浏览器）。 |
| menubar | "yes" 或 "no" | 指示是否应显示菜单栏。默认值为 "no"。 |
| resizable | "yes" 或 "no" | 指示新窗口是否可以通过拖动其边框来调整大小。默认值为 "no"。 |
| scrollbars | "yes" 或 "no" | 指示如果内容无法适应视口，新窗口是否允许滚动。默认值为 "no"。 |
| status | "yes" 或 "no" | 指示是否应显示状态栏。默认值因浏览器而异。 |
| toolbar | "yes" 或 "no" | 指示是否应显示工具栏。默认值为 "no"。 |
| top | Number | 新窗口的初始顶坐标。这不能是负数。 |
| width | Number | 新窗口的初始宽度。这不能小于 100。 |

这些设置中的任何或全部都可以作为逗号分隔的名称-值对集合来指定。名称-值对由等号表示。（功能字符串中不允许有空白。）请考虑以下示例：

```
window.open('http://www.wrox.com/', 'wroxWindow',
 'height=400,width=400,top=10,left=10,resizable=yes');
```

此代码打开一个大小为 400 × 400、距屏幕顶部和左侧各 10 像素的新可调整大小窗口。

window.open() 方法返回对新创建窗口的引用。该对象与任何其他窗口对象相同，只不过你通常对它拥有更多控制权。例如，某些默认不允许你调整大小或移动主浏览器窗口的浏览器，可能允许你调整大小或移动使用 window.open() 创建的窗口。可以像操作任何其他窗口一样使用此对象来操作新打开的窗口，如以下示例所示：

```
var wroxWin = window.open("http://www.wrox.com/", "wroxWindow",
 "height=400,width=400,top=10,left=10,resizable=yes");
//resize it
wroxWin.resizeTo(500, 500);
//move it
wroxWin.moveTo(100, 100);
```

可以通过调用 close() 方法来关闭新打开的窗口，如下所示：

```
wroxWin.close();
```

此方法仅适用于由 window.open() 创建的弹出窗口。在未获得用户确认的情况下，无法关闭主浏览器窗口。但是，弹出窗口可以通过调用 top.close() 在未获得用户确认的情况下自行关闭。一旦窗口被关闭，窗口引用仍然存在，但除了检查 closed 属性外，无法用于其他用途，如下所示：

```
wroxWin.close();
alert(wroxWin.closed); //true
```

新创建的窗口对象通过 opener 属性持有指向打开它的窗口的引用。此属性仅在弹出窗口的最顶层窗口对象 (top) 上定义，是指向调用 window.open() 的窗口或框架的指针。例如：

```
var wroxWin = window.open("http://www.wrox.com/", "wroxWindow",
"height=400,width=400,top=10,left=10,resizable=yes");
alert(wroxWin.opener == window); //true
```

尽管弹出窗口有一个指向打开它的窗口的指针，但没有反向关系。窗口不会跟踪它们生成的弹出窗口，因此如果需要，由你来跟踪。

某些浏览器，例如 Internet Explorer 8+ 和 Google Chrome，尝试将浏览器中的每个选项卡作为单独进程运行。当一个选项卡打开另一个选项卡时，窗口对象需要能够相互通信，因此选项卡无法在单独进程中运行。Chrome 允许你通过将 opener 属性设置为 null 来指示新创建的选项卡应在单独进程中运行，如以下示例所示：

```
var wroxWin = window.open("http://www.wrox.com/", "wroxWindow",
"height=400,width=400,top=10,left=10,resizable=yes");
wroxWin.opener = null;
```

将 opener 设置为 null 向浏览器指示新创建的选项卡不需要与打开它的选项卡通信，因此它可以在单独进程中运行。一旦此连接被断开，就无法恢复。

## 安全限制

弹出窗口曾经历过在线广告商过度使用的时期。弹出窗口常被伪装成系统对话框，以诱使用户点击广告。由于这些弹出网页的样式设计得像系统对话框，用户无法确定对话框是否合法。为了帮助做出此判断，浏览器开始对弹出窗口的配置施加限制。

Windows XP Service Pack 2 上的 Internet Explorer 6 在弹出窗口上实现了多种安全功能，包括不允许创建或移动弹出窗口到屏幕外，并确保状态栏无法关闭。从 Internet Explorer 7 开始，位置栏无法关闭，并且弹出窗口默认无法移动或调整大小。Firefox 1 关闭了隐藏状态栏的功能，因此所有弹出窗口都必须显示状态栏，无论传递给 window.open() 的功能字符串如何。Firefox 3 强制位置栏始终

