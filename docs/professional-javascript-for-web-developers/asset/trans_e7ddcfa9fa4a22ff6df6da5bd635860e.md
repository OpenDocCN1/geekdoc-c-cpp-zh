

在按钮的 onclick 事件处理程序中将 cancelBubble 设置为 true，可以防止事件冒泡到 document.body 事件处理程序。结果是，点击按钮时只显示一个警告。

## 跨浏览器事件对象

虽然 DOM 和 Internet Explorer 的事件对象不同，但它们之间有足够的相似之处，可以实现跨浏览器解决方案。Internet Explorer 事件对象的所有信息和功能都存在于 DOM 对象中，只是形式不同。这些相似之处使得在一个事件模型到另一个事件模型之间的映射变得容易。前面描述的 EventUtil 对象可以通过添加方法来消除这些差异：

![](img/aa3758c8bb399783ef1ddf650540c2c3_490_0.png)

```
var EventUtil = {
    addHandler: function(element, type, handler){
        //code removed for printing
    },
    getEvent: function(event){
        return event ? event : window.event;
    },
    getTarget: function(event){
        return event.target || event.srcElement;
    },
    preventDefault: function(event){
        if (event.preventDefault){
            event.preventDefault();
        } else {
            event.returnValue = false;
        }
    },
    removeHandler: function(element, type, handler){
        //code removed for printing
    },
    stopPropagation: function(event){
        if (event.stopPropagation){
            event.stopPropagation();
        } else {
            event.cancelBubble = true;
        }
    }
};
```

这段代码向 EventUtil 添加了四个新方法。第一个是 getEvent()，它返回对事件对象的引用。由于事件对象在 Internet Explorer 中的位置不同，无论使用哪种事件处理程序赋值方法，都可以使用此方法来检索事件对象。要使用此方法，必须假设事件对象被传递到事件处理程序，并将该变量传递给该方法。示例如下：

```
btn.onclick = function(event){
    event = EventUtil.getEvent(event);
};
```

CrossBrowserEventObjectExample01.htm

在符合 DOM 标准的浏览器中，event 变量会直接传递并返回。在 Internet Explorer 中，event 参数将是 undefined，因此会返回 window.event。将此行添加到事件处理程序的开头，可确保无论使用哪种浏览器，事件对象始终可用。

第二个方法是 getTarget()，它返回事件的目标。在方法内部，它会检查事件对象以查看 target 属性是否可用，如果可用则返回其值；否则，将使用 srcElement 属性。此方法的用法如下：

```
btn.onclick = function(event){
    event = EventUtil.getEvent(event);
    var target = EventUtil.getTarget(event);
};
```

CrossBrowserEventObjectExample01.htm

第三个方法是 preventDefault()，它用于阻止事件的默认行为。传入事件对象后，会检查 preventDefault() 方法是否可用，如果可用则调用它。如果 preventDefault() 不可用，该方法会将 returnValue 设置为 false。示例如下：

```
var link = document.getElementById("myLink");
link.onclick = function(event){
    event = EventUtil.getEvent(event);
    EventUtil.preventDefault(event);
};
```

CrossBrowserEventObjectExample02.htm

这段代码可在所有主要浏览器中阻止链接点击导航到另一个页面。首先使用 EventUtil.getEvent() 检索事件对象，然后将其传递给 EventUtil.preventDefault() 以阻止默认行为。

第四个方法 stopPropagation() 的工作方式类似。它首先尝试使用 DOM 方法停止事件流，如果有必要则使用 cancelBubble。示例如下：

```
var btn = document.getElementById("myBtn");
btn.onclick = function(event){
    alert("Clicked!");
    event = EventUtil.getEvent(event);
    EventUtil.stopPropagation(event);
};

document.body.onclick = function(event){
    alert("Body clicked!");
};
```

CrossBrowserEventObjectExample03.htm

在此示例中，使用 EventUtil.getEvent() 检索事件对象，然后将其传递给 EventUtil.stopPropagation()。请记住，此方法可能会停止事件冒泡，或者同时停止事件冒泡和捕获，具体取决于浏览器。

## 事件类型

Web 浏览器中可能发生许多类别的事件。如前所述，正在触发的事件类型决定了关于该事件的可用信息。DOM Level 3 Events 指定了以下事件组：

- 用户界面 (UI) 事件是常规浏览器事件，可能与 BOM 有一些交互。
- 焦点事件在元素获得或失去焦点时触发。
- 鼠标事件在使用鼠标在页面上执行操作时触发。
- 滚轮事件在使用鼠标滚轮（或类似设备）时触发。
- 文本事件在向文档输入文本时触发。
- 键盘事件在使用键盘在页面上执行操作时触发。
- 合成事件在为输入法编辑器 (IME) 输入字符时触发。
- 变化事件在底层 DOM 结构发生变化时触发。
- 变化名称事件在元素或属性名称更改时触发。这些事件已弃用，且未被任何浏览器实现，因此故意从本章中省略。

除了这些类别之外，HTML5 还定义了另一组事件，浏览器通常在 DOM 和 BOM 上都实现专有事件。这些专有事件通常由开发者需求而非规范驱动，因此在不同浏览器中的实现可能有所不同。

DOM Level 3 Events 重新定义了 DOM Level 2 Events 的事件分组，并添加了其他事件定义。所有主要浏览器都支持 DOM Level 2 Events，包括 Internet Explorer 9。Internet Explorer 9 也支持 DOM Level 3 Events。

### UI 事件

UI 事件是不一定与用户操作相关的事件。这些事件在 DOM 规范之前就以某种形式存在，并为保持向后兼容性而被保留。UI 事件如下：

- DOMActivate — 当元素通过某些用户操作（鼠标或键盘）被激活时触发（比 click 或 keydown 更通用）。此事件在 DOM Level 3 Events 中已弃用，并在 Firefox 2+ 和 Chrome 中受支持。由于跨浏览器实现差异，建议不要使用此事件。
- load — 当页面完全加载时在 window 上触发，当所有框架完全加载时在 frameset 上触发，当  元素完全加载时触发，或当 <object> 元素完全加载时触发。
- unload — 当页面完全卸载时在 window 上触发，当所有框架完全卸载时在 frameset 上触发，或当 <object> 元素完全卸载时触发。
- abort — 如果用户在下载过程停止前 <object> 元素未完全加载，则在该元素上触发。
- error — 当发生 JavaScript 错误时在 window 上触发，如果指定的图像无法加载则在  元素上触发，如果 <object> 元素无法加载则在该元素上触发，或如果一个或多个框架无法加载则在 frameset 上触发。本事件在第 17 章中讨论。
- select — 当用户在文本框（<input> 或 <textarea>）中选择一个或多个字符时触发。本事件在第 14 章中讨论。
- resize — 当 window 或 frame 调整大小时触发。
- scroll — 当用户滚动带有滚动条的任何元素时触发。<body> 元素包含已加载页面的滚动条。

大多数 HTML 事件与 window 对象或表单控件相关。

除了 DOMActivate 之外，这些事件在 DOM Level 2 中属于 HTML Events 组（DOMActivate 在 DOM Level 2 中仍属于 UI Events）。要确定浏览器是否根据 DOM Level 2 Events 支持 HTML 事件，可以使用以下代码：

```
var isSupported = document.implementation.hasFeature("HTMLEvents", "2.0");
```

请注意，只有当浏览器根据 DOM Level 2 Events 实现这些事件时，才应对此返回 true。浏览器可能以非标准方式支持这些事件，因此可能返回 false。要确定浏览器是否支持 DOM Level 3 Events 中定义的这些事件，请使用以下代码：

```
var isSupported = document.implementation.hasFeature("UIEvent", "3.0");
```

#### load 事件

load 事件可能是 JavaScript 中最常用的事件。对于 window 对象，当整个页面（包括所有外部资源，如图像）加载完成时，会触发 load 事件。

