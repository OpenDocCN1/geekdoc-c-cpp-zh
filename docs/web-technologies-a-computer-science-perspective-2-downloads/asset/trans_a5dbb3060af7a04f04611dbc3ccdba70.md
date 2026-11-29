

最后，测试 DOM 特性的一种常见方法是尝试识别运行你 JavaScript 代码的浏览器。其思路是，如果你知道运行你代码的是哪个浏览器，并且知道哪些浏览器支持哪些 DOM 特性，那么这一个测试就可以用来替代其他地方的多个单独测试。实现这种形式特性测试的代码可能如下所示

```
var ie =
    // Code recognizing Internet Explorer browsers...
    // Other code ...
    if (ie) {
        element.style.setProperty("background-color", "gray", "");
    } else {
        element.style.backgroundColor = "gray";
    }
}
```

尽管这种方法被广泛使用，但我建议避免使用它。即使你的代码能成功识别当前市场上的所有浏览器（而且很可能做不到），即使你精确知道每个浏览器支持的特性，明天或后天也会出现新的浏览器，你的代码可能无法正确识别它们，或者其特性信息可能不正确。因此，这类代码不会经得起时间的考验。更何况，没有绝对可靠的方法来检测正在执行你代码的浏览器。例如，第 5.8 节中提到的宿主对象 navigator 的 appName 属性，是一种常用的检测浏览器类型的方法。但有些浏览器允许用户设置该属性的值，因此不能依赖它。同样，随着新浏览器的推出，该属性的值也会发生变化，可能以意想不到的方式变化。

在探讨了一些检测浏览器是否提供某个宿主对象的一般技术之后，让我们专门关注 IE6 中缺失的一些 DOM 对象，以及模拟这些特性的一些方法。

### 5.7.2 IE6 详情

我们之前已经看到，IE6 未完全实现 DOM2 的一个小方面是：它不提供 Node 对象，因此某些命名常量（例如 Node.ELEMENT_NODE）在 IE6 中不可用。之前的代码展示了如何仅通过使用条件表达式来绕过此问题。IE6 也不支持 style 对象的 setProperty() 或 getPropertyValue() 方法，但大部分情况下（除了为属性分配权重之外），可以通过使用背景颜色等样式属性（如第 5.4 节中所述的 backgroundColor）来规避。同样，在我的 IE6 版本中，以字符串 class 作为第一个参数调用 setAttribute() 或 getAttribute() 的行为不符合预期（可以改用 className 便捷属性）。另一个问题是，IE6 似乎强制将空 div 或 span 的高度至少设为字符高度，即使元素的 height 属性设置为更低的值。这通常不是问题，但在专用文档中（如前面的 MouseTrail 应用程序）可能会出现。

在本章涵盖的 DOM 特性中，IE6 与 DOM 不同的剩余领域是事件监听器方面。这里的差异很大。我在此只介绍 IE6 事件模型的一些基础知识；有关详细信息，请参阅[微软开发者网络网站](http://msdn.microsoft.com/workshop/author/event/model.asp)（撰写本文时，http://msdn.microsoft.com/workshop/author/event/model.asp 是一个不错的起点）。

首先，IE6 不支持在单个元素上为单个事件类型关联多个 JavaScript 事件监听器的一般概念。这意味着 addEventListener() 方法不可用。因此，内在事件模型是运行在 IE6 中的程序可用的唯一模型。

Furthermore, recall that in an earlier DOM example we used the following code to specify a value for an HTML intrinsic event attribute:

```
button.setAttribute("onclick",
    "toggleVisibility(this, '" + elementId + "');");
```

这段特定代码为名为 button 的 Element 对象指定了 onclick 属性的值。指定的值是一个字符串，表示对名为 toggleVisibility() 的 JavaScript 函数的调用。此函数调用包含两个参数：关键字 this 和表示元素 id 值的字符串。

To set a value for an onclick attribute in IE6 from within a JavaScript program, code such as the following must instead be used:

```
button.onclick = toggleVisibility;
```

此代码与 setAttribute() 方法调用之间存在两个关键区别。首先，setAttribute() 赋予的值始终是 String 类型，但赋予 onclick 属性的标识符 toggleVisibility 将求值为表示函数的 Object。简而言之，IE6 代码向 onclick 属性赋予的是一个 Object，而不是表示函数调用的 String。这引出了第二个区别，即使用 IE6 方法无法向 onclick 函数传递参数。相反，当发生单击事件时，IE6 浏览器会在不传递任何参数的情况下调用指定函数。不过，它确实在全局（window）对象中定义了一个名为 event 的对象，该对象提供了许多与传递给 DOM 事件监听器的 Event 对象相同的属性。本小节稍后将详细介绍。

We can detect the IE6 approach to event processing by testing the onclick property of an object, which is initially null in IE6 but should not have this value in a DOM-compliant browser (because in the DOM it is String-valued, and null is not a String value in JavaScript). In particular, code such as the following should work both in IE6 and in DOM-compliant browsers:

```
if (button.onclick === null) { // e.g., in IE
    button.onclick = toggleVisibility;
} else {
    button.setAttribute("onclick",
        "toggleVisibility(this, '" + elementId + "');");
}
```

仍然存在 toggleVisibility() 函数被调用时参数数量不同的问题。这也可以不费太多周折地解决。首先，请注意，在 IE6 中，函数 toggleVisibility() 实际上是 button 对象的一个方法。而且，IE6 实际上是将此函数作为方法来调用，这意味着在 IE6 中，toggleVisibility() 内部的关键字 this 的值将是对 button 的引用。但这正是 DOM 方法中作为参数传递给 toggleVisibility 的 this 值。因此，在 IE6 中我们不需要传递此参数。此外，我们可以将任何其他参数值（示例中 elementId 的值）作为属性存储在 button 对象上，而不是将它们作为参数传递。例如，我们可以通过添加以下行来修改代码

```
button.elementId = elementId;
```

to the "then" part of the if statement. This stores the value that would have been the second argument to toggleVisibility() in a property of the button object. Once this is done, the beginning of the toggleVisibility() function can be rewritten as follows:

```
// BlockCollapseIE.js (part 2)
function toggleVisibility(inButton, elementId) {
    // Local variables whose values will be defined
    // based on the event model supported.
    var button, element;

    // If DOM browser, inButton is an object and
    // elementId is a non-empty, non-Number String,
    // so this condition is true.
    if (inButton && elementId) {
        button = inButton;
        element = window.document.getElementById(elementId);
    }
    // Otherwise, if window.event exists assume this
    // is IE6
    else if (window.event) {
        button = this;
        if (button) {
            element = window.document.getElementById(button.elementId);
        }
    }
    if (element) { // remainder as in BlockCollapse.js
```

刚刚演示的技术通常适用于内在事件属性。但如果我们编写了一个更通用的 DOM 事件监听器，期望接收一个 Event 实例，该怎么办？例如，回顾前面 MouseTrail 示例中使用的 updatedD() 事件监听器。该函数使用了其 Event 实例对象的许多属性。IE6 提供了类似的属性，但大多数属性名称不同，有些属性的语义也不同。编写代码以考虑所有这些差异似乎是有问题的。

