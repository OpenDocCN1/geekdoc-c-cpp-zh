

现在让我们编写 JavaScript 代码。页面加载时，我们将一个函数作为 onclick 处理程序附加到“搜索”按钮：

```
window.onload = function() {
document.getElementById("searchbutton").onclick = searchClick;
};
```

在 searchClick 函数中，我们需要检查页面主部分中的每个段落，看它是否与用户输入的搜索短语匹配。为此，首先我们获取主部分的 DOM 对象，然后请求它按标签名 "p" 返回所有元素：

```
function searchClick() {
var main = document.getElementById("main");
var mainParas = main.getElementsByTagName("p");
for (var i = 0; i < mainParas.length; i++) {
...
}
}
```

要查看段落文本是否与搜索短语匹配，首先必须将搜索短语本身作为 searchtext 元素的值获取。然后，我们可以通过在段落的 innerHTML 上调用 indexOf 方法，将其与每个段落进行匹配测试。请记住，innerHTML 是一个字符串，而 indexOf 方法返回一个字符串在另一个字符串中的索引位置（如果未找到则返回 -1）。因此，索引 >= 0 表示搜索短语包含在段落中。如果段落包含搜索短语，我们将使用段落的 className 属性将其 class 属性设置为 "highlighted"。示例 9.38 显示了页面的完整 JavaScript 代码。图 9.6 显示了在浏览器中搜索给定字符串后的结果外观。

```
window.onload = function() {
document.getElementById("searchbutton").onclick = searchClick;
};

// Called when the Search button is clicked.
// Looks for paragraphs matching a search string and highlights them.
function searchClick() {
var searchPhrase = document.getElementById("searchtext").value;

var main = document.getElementById("main");
var mainParas = main.getElementsByTagName("p");

for (var i = 0; i < mainParas.length; i++) {
if (mainParas[i].innerHTML.indexOf(searchPhrase) >= 0) {
mainParas[i].className = "highlighted"; // highlight
} else {
mainParas[i].className = null; // un-highlight
}
}
}
```

### 示例 9.38 可搜索粉丝网站完整 JavaScript 代码

菲尼克斯太阳队是一支位于亚利桑那州菲尼克斯的职业篮球队。他们是国家篮球协会（NBA）西部联盟太平洋赛区的成员。...

太阳队自1968年作为扩张球队开始参赛以来，成绩一直相当出色。在四十年的比赛中，他们取得了十七个五十胜赛季...

1968年1月22日，NBA将扩张特许权授予了来自菲尼克斯和密尔沃基的两个所有权集团...

- Richard L. Bloch，投资经纪人/房地产开发商，前图森居民；
- Karl Eller，户外广告公司老板，前亚利桑那州橄榄球运动员；
- Donald Pitt，图森律师；
- Don Diamond，图森房地产投资者。

页面由 Mary Stepp 制作。

部分（全部）信息摘自维基百科

![](img/b9238616310716971170a44e5b96fc70_383_0.png)

### 图 9.6 浏览器中可搜索粉丝网站的外观

按给定标签名处理所有节点的能力并不十分灵活。通常，我们希望以其他方式处理一组相关节点，例如具有某个 CSS 类的所有元素，或页面特定 div 内 ol 中的所有 li 项。

为了应对这类情况，HTML5 中的 DOM 添加了一些用于访问节点组的强大方法。querySelectorAll 方法已添加到 document 对象以及其他每个 DOM 对象中，它接受一个表示 CSS 选择器的字符串参数，并返回与该选择器匹配的所有元素的 DOM 对象数组。你传入的选择器是一个字符串，遵循与 CSS 选择器相同的语法。

请记住，选择器是 CSS 规则中位于 { 花括号之前的部分，用于描述样式应用于哪些标签。选择器可以很简单，例如“p”用于选择所有段落，也可以很复杂，例如“div#topmenu > img.banner”用于选择直接位于 id 为 topmenu 的 div 元素内部的所有具有 banner 类的 img 元素。

| 方法名称 | 描述 |
| :--- | :--- |
| querySelector(sel) | 返回与给定 CSS 选择器字符串匹配的第一个元素 |
| querySelectorAll(sel) | 返回与给定 CSS 选择器字符串匹配的所有元素数组，例如“div#sidebar > li” |

### 表 9.14 document 对象中的基于选择器的方法

例如，如果你想隐藏位于 id 为 news 的 div 内部的所有具有 announcement 类的段落，可以这样写：

```
var paragraphs = document.querySelectorAll("div#news p.announcement");
for (var i = 0; i < paragraphs.length; i++) {
    paragraphs[i].style.visibility = "hidden";
}
```

即使你的 CSS 文件没有为该组定义样式规则，也可以使用 document.querySelectorAll 选择一组元素。例如，即使你的 CSS 文件没有针对 p 标签的任何规则，选择所有段落也是可以的；或者，即使某个类没有附加任何特定样式，选择具有给定 class 属性的所有元素也是可以的。

document.querySelectorAll 有效地取代了其他多元素选择技术，使用起来也更简单、更愉悦。因此，它是我们推荐的访问节点组的方式，也是我们在其余示例中将使用的方式。

许多学生在首次使用 querySelectorAll 函数时会犯简单的错误。例如，很容易忘记在要选择的类前写句点（.），或在要选择的 id 前写井号（#）。示例 9.39 展示了使用该函数获取所有具有 control 类的元素的两次尝试。但第一次调用将返回一个空数组，因为没有名为 control 的标签元素。第二行显示了正确的调用。

### 常见错误
缺少 querySelectorAll

```
var gameButtons = document.querySelectorAll("control"); // incorrect
var gameButtons = document.querySelectorAll(".control"); // correct
```

### 示例 9.39 常见错误：使用 querySelectorAll 时忘记 . 或 #

另一个需要记住的重要事项是，document.querySelectorAll 返回一个元素数组（即使只有一个元素与给定查询匹配），而 document.getElementById 始终返回单个结果。如果你想对这些 DOM 对象执行某些操作，必须遍历结果并逐个处理。示例 9.40 中的第一行错误地尝试将具有 pacman 类的按钮设置为红色文本。随后的代码正确地遍历每个元素并将样式应用到它上面。

```
document.querySelectorAll(".pacman").style.color = "red"; // incorrect
```

```
var gameButtons = document.querySelectorAll(".pacman");
for (var i = 0; i < gameButtons.length; i++) {
  gameButtons[i].style.color = "red"; // correct
}
```

### 示例 9.40 常见错误：将 querySelectorAll 结果视为单个元素

即使你传入的选择器只匹配一个元素，结果仍然作为数组返回（仅包含一个元素的数组）。你必须遍历返回的元素（如果有很多元素），或者访问特定索引处的元素。如果你确定数组只包含一个元素，可以改为调用 document.querySelector，它仅返回与给定选择器匹配的第一个元素（如果不存在这样的元素，则返回 null），如示例 9.41 所示。

```
document.querySelector(".pacman").style.color = "red"; // set one element
```

### 示例 9.41 使用 document.querySelector 修改单个元素

在后面的章节中，我们将学习一些 JavaScript 库，它们可以使以复杂方式选择和操作节点组变得更加容易。

## 9.3.5 创建和删除节点

有时，在 JavaScript 代码中从页面添加和删除整个元素很有用。document 对象具有一个名为 createElement 的方法，它创建并返回表示给定类型元素的新空 DOM 节点。这个新节点对象的属性可以像任何其他 DOM 对象一样设置。示例 9.42 显示了创建新 h2 元素的代码。

