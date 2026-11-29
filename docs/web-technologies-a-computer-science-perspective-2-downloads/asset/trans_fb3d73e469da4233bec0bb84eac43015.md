

<script type="text/javascript" src="addentry.js"></script>
<meta http-equiv="Content-Script-Type"
content="text/javascript" />

你可能会对错误处理感到好奇。confirmClear() 函数假设，如果浏览器不符合 DOM 事件模型，那么它就是 IE6，因此 window.event 是一个对象。然而，这个假设很可能是错误的，在这种情况下，执行语句

```
window.event.returnValue = false;
```

将抛出异常。由于代码在捕获异常后也无能为力，而且异常通常不会被浏览器显示给最终用户，因此这可能是可以接受的行为。或者，可以将每个函数的主体包装在 try-catch 中，以防止任何异常被抛给浏览器。

这种 try-catch 方法由我们的最后一个函数演示，该函数也名为 init()，并存储在文件 viewblog.js 中（图 5.33）。如你所料，这个函数

```
// viewblog.js
```

/* Make local times show as tool tips when mouse is over
the date/time of an entry in the view-blog page. */
function init() {
try {
// For each div that has class attribute value
// datetime
var alldivs = document.getElementsByTagName("div");
for (var i=0; i<alldivs.length; i++) {
if (alldivs[i].className == "datetime") {
// Normalize this div's text and get the content
// of its first child element (assumed to be a Text node).
// Use this text to construct a Date object representing
// the given date and time, then use the toLocaleString()
// method to get a string representing the time local
// to the browser. Assign this string to the title
// attribute of the div, which produces the tool tip
// effect.
alldivs[i].normalize();
alldivs[i].setAttribute("title",
new Date(alldivs[i].childNodes[0].data).toLocaleString());
}
}
}
catch (e) {
}
return;
}

图 5.33 用于在视图博客页面上将本地时间作为工具提示添加的 JavaScript 函数。

当显示博客条目的文档（index.html）加载时，将调用此函数。由于 viewblog.js 和 addentry.js 文件由单独的 HTML 文档使用，为两个不同的函数使用单个名称不会导致冲突。

此函数利用了大多数浏览器支持的工具提示功能。如果 HTML 文档中某个元素的 title 属性被赋予一个值，文档在浏览器中显示，且光标停留在该元素上时，浏览器将短暂弹出一个包含标题文本的小窗口。例如，图 5.34 显示了带有工具提示（覆盖第一个条目的部分标题）的视图博客页面。图 5.33 的 JavaScript 代码将此类工具提示与属于样式类 datetime 的 div 关联，这些 div（回顾图 3.40）是包含每个博客条目开头日期和时间的 div。目标是让工具提示显示条目的时间，该时间已转换为用户的本地时间和首选的日期格式。在图 5.34 中，用户位于美国东部时区，而页面上显示的时间是美国太平洋时间，比东部时间早三个小时。因此，工具提示显示的时间比页面上的时间晚三个小时。

代码本身中唯一尚未涉及的特性是所使用的 Date() 构造函数。当以字符串参数调用时，该构造函数创建一个表示给定时间的 Date 实例。基于之前的材料和注释，代码的其余部分应该相对容易理解。

![](img/c6d57da9075e1512a2e36abf96b9b0f2_315_0.png)

## 5.10 参考文献

如前所述，W3C 已为 DOM Level 2 发布了六项单独的建议，其中四项（[W3C-DOM-2-CORE]、[W3C-DOM-2-EVENTS]、[W3C-DOM-2-HTML] 和 [W3C-DOM-2-STYLE]）在本章中已部分涵盖。其余两项规范可在 http://www.w3.org 的 DOM 部分找到。这些文档中的每一份都采用两层方法来指定其部分的 DOM API。首先，每份文档的大部分内容使用 OMG 接口定义语言（IDL）™ 符号来描述其部分的 API，这是一种由对象管理组创建的语言，用于以与语言无关的方式描述软件接口。你应该能够不费太多困难地阅读用这种语言编写的定义，但如需完整详情，请参阅 http://www.omg.org 上提供的文档。其次，每份 DOM2 建议都包含一个附录，给出了 API 中每个功能的 JavaScript 语法（但不包含语义信息）。此外，每份文档还包含另一个描述 API Java 语法的附录，这在后面的章节中对我们也有用。

目前，了解 Mozilla 中 DOM 支持的一个良好起点可以在 [MOZ-DOM] 上找到，IE6 则在 [MS-DHTML] 上。这些浏览器 window 对象提供的其他宿主对象在 [MS-DHTML-WINDOW]（针对 IE6）和 [MOZ-DOM-WINDOW]（针对 Mozilla）中有所介绍。

## 练习

- 5.1. 仔细解释为什么 if 语句的条件
  if (element && element.style && element.style.setProperty) {
  不会抛出异常，假设 element 已在 var 语句中声明。提示：与 Java 类似，&& 的第二个操作数仅在第一个操作数的值为 true 时才会被求值。

- 5.2. 编写 JavaScript 代码，将值 5 赋给名为 anEl 的 Element 实例的 z-index 值。请用两种方式实现：使用 setProperty() 和使用 style 对象上定义的相应属性。

- 5.3. 描述一种情况，其中 style 对象的 setProperty() 方法的第三个（权重）参数的值会影响浏览器显示的内容。

- 5.4. 重写第 5.4 节中的 changeLight() 函数，使指定元素的 backgroundColor 样式属性在当前值为 gray 或未为该属性指定任何值时设置为 silver。

- 5.5. 假设你正在向包含带提交按钮的表单的 HTML 文档添加 JavaScript 代码。你没有修改任何 HTML，也没有为此按钮的 click 事件添加事件监听器，但按钮在你将代码添加到文档后停止工作。请给出至少两种可能的解释。

- 5.6. 考虑以下 HTML 标记：
  <body id="body1">
   <div id="div1">
    <button type="button" id="button1">
     Click Me
    </button>
   </div>
  </body>

并假设已执行以下 JavaScript 代码：

```javascript
function h1(event) {
}
function h2(event) {
    event.stopPropagation();
}

var body1 = document.getElementById("body1");
var div1 = document.getElementById("div1");
var button1 = document.getElementById("button1");
body1.addEventListener("click", h1, true);
body1.addEventListener("click", h2, true);
div1.addEventListener("click", "h1", true);
div1.addEventListener("click", "h2", false);
button1.addEventListener("click", "h2", true);
button1.addEventListener("click", "h1", false);
```

给出当按钮被单击时，DOM2 兼容浏览器将调用事件监听器的顺序，并指定每次调用中 Event 实例参数的 currentTarget 和 eventPhase 的值。然后按照指导教师的指示，确定一个或多个浏览器中的结果。

- 5.7. 假设 HTML 文档包含一个文本字段（类型为 text 的 input 元素），其 id 属性值为 msg。编写符合 DOM2 标准的 JavaScript 代码，在该文本字段中显示字符串 1 < 2。特别要注意是否应该为小于号（<）符号使用引用的问题。

- 5.8. 对比 IE6 和 DOM 修改内在事件属性的方法，并给出每种方法相对于另一种方法的至少一个优势。

## 研究与探索

- 5.9. 按照第 5.3 节末尾的建议，在指导教师分配的至少两种不同的浏览器中进行内在事件处理实验。执行至少五个不同的实验（包括第 5.3 节末尾提到的两个），并报告你的结果。设计至少一个需要修改图 5.4 代码的实验，并适当修改代码。

- 5.10. 第 5.3 节讨论的 meta 元素用于多种目的。研究此元素，并讨论它通常用于的至少两项其他任务。只有一项任务应与搜索引擎相关。

- 5.11. 学习 DOM2 样式建议 [W3C-DOM-2-STYLE] 和 JavaScript 语言绑定（[W3C-DOM-2-STYLE] 的附录 C），并回答以下问题：

  - 1. 表示与文档关联的样式表集合的 document 对象属性的 JavaScript 名称是什么？

  - 2. 给定表示样式表的对象 ssheet，ssheet 的哪个属性表示样式表的样式规则集合？（注意：在 IE6 中，此属性名为 rules。）

  - 3. 至少说出样式表对象（如 ssheet）的另一个属性。

  - 4. 给定样式对象规则 srule，srule 的哪个属性表示规则的选择器字符串？

