
![](img/8b2f777e78c0b5f77130ace12a52e3b1_56_0.png)

**图 4.6** 对象、函数和数组原型

让我们看看这个新类型在实际中的表现：

```javascript
var p = new Point(40.185486, 44.515069);
alert(p.is_in_arctic_circle()); // Alerts false.
```

使用花括号（{...}）创建的对象，内部会调用 new Object()，因此这些对象的原型是 Object.prototype。创建数组对象（使用 [...]）会调用 new Array()，因此数组的原型是 Array.prototype。类似地，所有函数对象都会获得 Function.prototype。这些“内置”原型分别用于存储所有对象、数组和函数共有的属性。此外，由于原型本身也是对象，它们也有原型属性。Object.prototype 除外——它被设计为最终原型。见图 4.6。

因为 Object.prototype 位于每条原型链的末端，所以它的函数可供每个对象使用。¹ hasOwnProperty 和 toString 属性是最常用的。前者返回一个布尔值，指示对象本身（而非原型）中是否存在具有给定名称的属性；后者返回对象的字符串表示。

1. 除非某个聪明（或恶意）的程序员篡改了原型链。

```javascript
var p = new Point(40.185486, 44.515069);
alert(p.hasOwnProperty("latitude"));    // Alerts true.
alert(p.hasOwnProperty("antipode"));    // Alerts false.
alert(p.toString());                    // Alerts [object Object].
```

哎呀！最后一个警告框确实很难看。但我们可以通过给 Point.prototype 赋予它自己的 toString 属性来修复这个问题。这将使点能够漂亮地显示，而不会影响其他对象的显示方式（见本章末尾的练习 9）：

```javascript
Point.prototype.toString = function() {
  return "(" + Math.abs(this.latitude) +
         (this.latitude > 0 ? "N" : "S") + ", " +
         Math.abs(this.longitude) +
         (this.longitude > 0 ? "E" : "W") + ")";
};
var p = new Point(40.185486, 44.515069);
alert(p.toString());                    // Alerts (40.185486N,44.515069E)
```

toString 属性实际上相当特殊。试试这个函数调用：

```javascript
alert(p);
```

这里 p 是一个点，而 alert 期望一个字符串。在 JavaScript 中，当期望字符串但提供了对象时，会调用该对象的 toString 属性。

hasOwnProperty 函数通常与 for 语句的变体（有时称为 for-in 语句）结合使用，该变体遍历对象的所有属性，通常还包括对象原型中的属性。

```javascript
var point = new Point(0, 0);
// Alerts latitude, longitude, antipode, is_in_arctic_circle, etc.
for (var p in point) {
  alert(p);
}
```

许多脚本会希望排除原型中的属性，因此以下惯用法是最常见的选择：

```javascript
var point = new Point(0, 0);
// Alerts latitude and longitude only.
for (var p in point) {
  if (point.hasOwnProperty(p)) {
    alert(p);
  }
}
```

## 4.5 原生对象、内置对象和宿主对象

JavaScript 程序被设计为在某个*宿主环境*中运行，例如手机、Web 浏览器、Adobe Acrobat 或 Adobe Photoshop。你在 JavaScript 程序中创建的对象，以及少数*内置*对象，称为*原生对象*。由宿主环境提供的对象称为*宿主对象*。例如，Web 浏览器提供窗口、文档、按钮、cookie、框架、浏览历史、菜单、文本字段等宿主对象，还有更多。你将在下一章中看到其中一些。

在几十个内置 JavaScript 对象中，有 Object、Function、Math、Number、Boolean、String、Date、Array、RegExp 和 Error。² 这些对象中比较有用的是构造函数 Date。表达式 new Date() 会为当前时间创建一个日期对象。如有必要，你随后可以通过调用 setMonth 和 setYear 等函数来修改日期的属性（例如月份或年份）。

```javascript
var d = new Date();
d.setFullYear("2286");
d.setMonth(5);
d.setDate(20);
d.setHours(18);
d.setMinutes(29);
alert(d);
```

对于这段代码，我们得到了以下警告（你的输出可能不同）：

Sat Jun 20 2286 18:29:54 GMT-0700 (PDT)

注意月份值。JavaScript 使用 0 到 11——当心！

## 4.6 正则表达式*

*正则表达式*，或*正则*，是表示一组字符串的模式。JavaScript 正则表达式通常用斜杠（/ ... /）界定。我们通常说正则表达式*匹配字符串*。例如：

- /dog|rat|cat/ 匹配任何包含“dog”或“rat”或“cat”的字符串，因为“|”字符表示*或*。
- /colou?r/ 匹配任何包含“color”或“colour”的字符串，因为问号表示*可选*。

2. *内置*对象的完整列表及其属性和行为，可参见 [ECM99]。

- /go*gle/ 匹配任何包含“ggle”、“gogle”、“google”、“gooogle”、“goooogle”等等的字符串，因为星号表示零个或多个。加号与之相关；它表示一个或多个：例如 /go+gle/ 不会匹配“ggle”。
- /b[aieou]b/ 匹配任何包含“bab”、“beb”、“bib”、“bob”或“bub”的字符串，因为方括号表示其中之一。
- /^once/ 匹配任何以“once”开头的字符串（由插入符号指示）。
- /ss$/ 匹配任何以“ss”结尾的字符串（由美元符号指示）。
- /^dog$/ 匹配任何以“dog”开头并以“dog”结尾的字符串——换句话说，它只匹配字符串“dog”。
- /^[A-PR-Y0-9]{10}$/ 只匹配一个由 10 个字符组成的字符串，其中每个字符都是大写字母 A 到 P 或 R 到 Y，或者十进制数字。
- /z{3,5}$/ 匹配“zzz”、“zzzz”和“zzzzz”。
- /\s\d+\s/ 匹配一个包含空白字符、后跟一个或多个十进制数字 0–9、再后跟一个空白字符的字符串。

正则表达式上的 test 函数会告诉你正则表达式是否匹配某个字符串，而字符串上的 search 函数会返回字符串中第一次匹配的位置。你也可以在拆分字符串或替换字符串片段时使用正则表达式。

```
/ab\s+cd?/.test("tab  characters") ⇒ true
/[0-9]+/.test("U2 - War") ⇒ false
"JavaScript".search(/[N-Z]/) ⇒ 4
"Brendan".search(/x+/) ⇒ -1
"ladedada".split(/ad/) ⇒ ["l","ed","a"]
"Hello".replace(/[ei]/, "u") ⇒ "Hullo"
```

当模式依赖于脚本运行时才知道的数据时，就需要使用 Regex 构造函数：

```
var name = prompt("What's your name?");
var pattern = new RegExp("^" + name + "$");
```

你能看出为什么写 /^name$/ 是错的吗？

完整讲解正则表达式所需的空间远远超过这本简短指南所能提供的。例如，你可以使用 match 和 exec 函数捕获正则表达式匹配的字符串片段。特殊模式字符如 ?= 和 ?! 允许当且仅当匹配的字符串后面（或后面不是）某个给定模式时进行匹配。花时间掌握正则表达式会带来许多回报。精心选择的正则表达式可以把 100 行代码变成不到 10 行。

## 4.7 全局对象

每个 JavaScript 环境都有一个单一的、唯一的全局对象。对于对语言技术细节感兴趣的人：

- 1. 顶层变量实际上是全局对象的属性。
- 2. 全局对象出现在每个作用域链的末端，这意味着在查找变量时它最后被搜索。

事实上，图 3.3 到图 3.5 中的作用域链现在可以理解为本身就是对象，全局对象位于链的末端。函数的变量和参数是函数激活对象的属性。

全局对象在 JavaScript 启动时实际上包含相当多的属性。其中包括 NaN、Infinity、isNaN、isFinite、undefined、escape、unescape、parseInt、parseFloat、Object、Array、Function、Date、Boolean，以及我们一直称为内置构造函数的其余所有内容。

那么，内置对象只是内置全局对象的属性。你通常不会想到这个事实，因为在引用其属性时你从不提及全局对象。然而——这里是真正有趣的地方——JavaScript 环境允许用它们喜欢的任何东西来增强全局对象。在大多数 Web 环境中，全局对象包含几十个属性。例如，document 是对包含它的网页内部内容的引用；screen 是对描述屏幕尺寸和可用颜色的屏幕对象的引用；alert 是一个弹出消息框的函数；等等。全局对象甚至有一个名为 window 的属性，其值是——你猜怎么着——对全局对象本身的引用！这意味着你可以写

```javascript
window.window.window.window.window.window.alert("Hi");
```

……但这并不意味着你应该这样做。

关于 window 对象和宿主对象还有更多内容将在第 5 章中介绍，在那里我们将编写在 Web 浏览器中生存和运行的脚本。
