

与 querySelector() 类似，querySelectorAll() 方法可用于 Document、DocumentFragment 和 Element 类型。以下是一些示例：

![](img/aa3758c8bb399783ef1ddf650540c2c3_400_0.png)

```
//get all <em> elements in a <div> (similar to getElementsByTagName("em"))
var ems = document.getElementById("myDiv").querySelectorAll("*");
//get all elements with class of "selected"
var selecteds = document.querySelectorAll(".selected");
//get all <strong> elements inside of <p> elements
var strongs = document.querySelectorAll("p strong");
```

SelectorsAPIExample02.htm

生成的 NodeList 对象可以使用 item() 或括号表示法进行遍历，以检索单个元素。示例如下：

```
var i, len, strong;
for (i=0, len=strongs.length; i < len; i++){
    strong = strongs[i]; //or strongs.item(i)
    strong.className = "important";
}
```

与 querySelector() 类似，当浏览器不支持 CSS 选择器或选择器中存在语法错误时，querySelectorAll() 会抛出错误。

## matchesSelector() 方法

Selectors API Level 2 规范在 Element 类型上引入了另一个名为 matchesSelector() 的方法。该方法接受一个参数（CSS 选择器），如果给定元素与选择器匹配则返回 true，否则返回 false。例如：

```
if (document.body.matchesSelector("body#page1")) {
//true
}
```

使用此方法，在已有元素引用的情况下，可以轻松检查该元素是否会被 querySelector() 或 querySelectorAll() 返回。

截至 2011 年中期，没有浏览器支持 matchesSelector()；不过，一些浏览器支持其实验性实现。Internet Explorer 9+ 通过 msMatchesSelector() 支持该方法，Firefox 3.6+ 通过 mozMatchesSelector() 支持，Safari 5+ 和 Chrome 通过 webkitMatchesSelector() 支持。若要立即使用此方法，你可能需要创建一个包装函数，例如：

```
function matchesSelector(element, selector){
    if (element.matchesSelector){
        return element.matchesSelector(selector);
    } else if (element.msMatchesSelector){
        return element.msMatchesSelector(selector);
    } else if (element.mozMatchesSelector){
        return element.mozMatchesSelector(selector);
    } else if (element.webkitMatchesSelector) {
        return element.webkitMatchesSelector(selector);
    } else {
        throw new Error("Not supported.");
    }
}
if (matchesSelector(document.body, "body.page1")) {
    // do something
}
```

## 元素遍历

在 9.0 之前的版本中，Internet Explorer 不会返回元素之间空白处的文本节点，而其他所有浏览器都会。这导致在使用 childNodes 和 firstChild 等属性时出现行为差异。为了在保持符合 DOM 规范的同时消除这些差异，在元素遍历（Element Traversal，www.w3.org/TR/ElementTraversal/）中定义了一组新属性。

元素遍历 API 为 DOM 元素添加了五个新属性：

- childElementCount — 返回子元素的数量（不包括文本节点和注释）。
- firstElementChild — 指向第一个子元素。firstChild 的仅限元素版本。
- lastElementChild — 指向最后一个子元素。lastChild 的仅限元素版本。
- previousElementSibling — 指向前一个兄弟元素。previousSibling 的仅限元素版本。
- nextElementSibling — 指向下一个兄弟元素。nextSibling 的仅限元素版本。

支持这些属性的浏览器会将其添加到所有 DOM 元素上，以便更轻松地遍历 DOM 元素，而无需担心空白文本节点。

例如，以传统的跨浏览器方式遍历特定元素的所有子元素，代码如下：

```
var i,
    len,
    child = element.firstChild;
while (child != element.lastChild) {
    if (child.nodeType == 1) { //check for an element
        processChild(child);
    }
    child = child.nextSibling;
}
```

使用元素遍历属性可以简化代码：

```
var i,
    len,
    child = element.firstElementChild;
while (child != element.lastElementChild) {
    processChild(child); //already know it's an element
    child = child.nextElementSibling;
}
```

元素遍历已在 Internet Explorer 9+、Firefox 3.5+、Safari 4+、Chrome 和 Opera 10+ 中实现。

## HTML5

HTML5 与 HTML 传统有着根本性的不同。在所有之前的 HTML 规范中，描述都仅涉及语言的标记，而未描述任何 JavaScript 接口，而是将 JavaScript 绑定留给了 DOM 规范。

另一方面，HTML5 规范包含大量专为标记扩展设计的 JavaScript API。其中部分 API 与 DOM 重叠，并定义了浏览器应提供的 DOM 扩展。

> 由于 HTML5 的范围非常广泛，本节仅关注影响所有 DOM 节点的部分。HTML5 的其他部分将在书中相关主题中讨论。

## 与类相关的扩展

自 HTML4 采用以来，Web 开发中的一大变化是 class 属性被越来越多地用于指示元素的样式和语义信息。这导致了大量与 CSS 类的 JavaScript 交互，包括动态更改类以及查询文档以查找具有给定类或一组类的元素。为了适应开发者及其对 class 属性的新认可，HTML5 引入了一系列更改，以简化 CSS 类的使用。

## getElementsByClassName() 方法

HTML5 最受欢迎的扩展之一是 getElementsByClassName()，它可用于 document 对象和所有 HTML 元素。该方法源于使用现有 DOM 功能实现它的 JavaScript 库，并作为原生实现提供，出于性能考虑。

getElementsByClassName() 方法接受一个参数，即包含一个或多个类名的字符串，并返回一个 NodeList，其中包含应用了所有指定类的元素。如果指定了多个类名，则顺序被视为无关紧要。以下是一些示例：

```
//get all elements with a class containing "username" and "current", though it
//doesn't matter if one is declared before the other
var allCurrentUsernames = document.getElementsByClassName("username current");

//get all elements with a class of "selected" that exist in myDiv's subtree
var selected = document.getElementById("myDiv").getElementsByClassName("selected");
```

调用此方法时，它只会返回调用根元素子树中的元素。在 document 上调用 getElementsByClassName() 始终返回所有匹配类名的元素，而在元素上调用它则仅返回后代元素。

此方法适用于将事件附加到元素类，而非使用 ID 或标签名。请记住，由于返回值是 NodeList，因此存在与使用 getElementsByTagName() 及其他返回 NodeList 对象的 DOM 方法相同的性能问题。

getElementsByClassName() 方法已在 Internet Explorer 9+、Firefox 3+、Safari 3.1+、Chrome 和 Opera 9.5+ 中实现。

## classList 属性

在类名操作中，className 属性用于添加、删除和替换类名。由于 className 包含单个字符串，因此每次需要更改时都必须设置其值，即使字符串中有不应受影响的部分也是如此。例如，请考虑以下 HTML 代码：

```
<div class="bd user disabled">...</div>
```

这个 <div> 元素有三个类。要删除其中一个类，需要将 class 属性拆分为单独的类，删除不需要的类，然后创建一个包含剩余类的字符串。

示例如下：

```
//remove the "user" class

//first, get list of class names
var classNames = div.className.split(/\s+/);

//find the class name to remove
var pos = -1,
    i,
    len;
for (i=0, len=classNames.length; i < len; i++) {
    if (classNames[i] == "user") {
        pos = i;
    }
```

