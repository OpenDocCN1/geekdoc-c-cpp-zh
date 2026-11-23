

## 跨浏览器事件处理程序

为了以跨浏览器的方式处理事件，许多开发人员最终要么使用抽象掉浏览器差异的 JavaScript 库，要么编写自定义代码以使用最合适的事件处理方法。编写自己的代码相当简单，因为它依赖于功能检测（在第 9 章中介绍）。为了确保事件处理代码以尽可能兼容的方式工作，您需要它仅在冒泡阶段工作。

要创建的第一个方法称为 addHandler()，它的工作是根据可用性，使用 DOM Level 0 方法、DOM Level 2 方法或 Internet Explorer 方法来添加事件。此方法附加到一个名为 EventUtil 的对象，该对象将在本书中用于帮助处理跨浏览器差异。addHandler() 方法接受三个参数：要操作的元素、事件名称和事件处理程序函数。

addHandler() 的对应方法是 removeHandler()，它接受相同的三个参数。此方法的工作是使用任何可用的方式删除先前添加的事件处理程序，如果没有其他方法可用，则默认使用 DOM Level 0。

EventUtil 的完整代码如下：

![](img/aa3758c8bb399783ef1ddf650540c2c3_482_0.png)

```
var EventUtil = {
  addHandler: function(element, type, handler){
    if (element.addEventListener){
      element.addEventListener(type, handler, false);
    } else if (element.attachEvent){
      element.attachEvent("on" + type, handler);
    } else {
      element["on" + type] = handler;
    }
  },
  removeHandler: function(element, type, handler){
    if (element.removeEventListener){
      element.removeEventListener(type, handler, false);
    } else if (element.detachEvent){
      element.detachEvent("on" + type, handler);
    } else {
      element["on" + type] = null;
    }
  }
};
```

两种方法首先检查传入元素上是否存在 DOM Level 2 方法。如果存在 DOM Level 2 方法，则使用它，传入事件类型和事件处理程序函数，以及第三个参数 false（以指示冒泡阶段）。如果可用 Internet Explorer 方法，则将其用作第二个选项。请注意，事件类型必须加上“on”前缀，才能在 Internet Explorer 8 及更早版本中工作。最后的手段是使用 DOM Level 0 方法（在现代浏览器中，代码不应到达此处）。请注意使用括号表示法将属性名分配给事件处理程序或 null。

此实用对象可按以下方式使用：

![](img/aa3758c8bb399783ef1ddf650540c2c3_483_0.png)

```
var btn = document.getElementById("myBtn");
var handler = function() {
    alert("Clicked!");
};
EventUtil.addHandler(btn, "click", handler);
//other code here
EventUtil.removeHandler(btn, "click", handler);
```

CrossBrowserEventHandlerExample01.htm

addHandler() 和 removeHandler() 方法并不能在所有浏览器中统一功能，例如 Internet Explorer 作用域问题，但它确实允许无缝添加和删除事件处理程序。请记住，DOM Level 0 支持仅限于每个事件一个事件处理程序。幸运的是，DOM Level 0 浏览器不再广泛使用，因此这不应该影响您。

## 事件对象

当与 DOM 相关的事件触发时，所有相关信息都会被收集并存储在名为 event 的对象上。此对象包含基本信息，例如导致事件的元素、发生的事件类型以及与特定事件相关的任何其他数据。例如，由鼠标操作引起的事件会生成有关鼠标位置的信息，而由键盘操作引起的事件会生成有关按下的键的信息。所有浏览器都支持事件对象，但方式不同。

## DOM 事件对象

在符合 DOM 标准的浏览器中，事件对象作为唯一参数传递给事件处理程序。无论使用哪种方法分配事件处理程序（DOM Level 0 或 DOM Level 2），都会传入事件对象。以下是示例：

```
var btn = document.getElementById("myBtn");
btn.onclick = function(event){
    alert(event.type); //"click"
};
btn.addEventListener("click", function(event){
    alert(event.type); //"click"
}, false);
```

本示例中的两个事件处理程序都会使用 event.type 属性弹出警告，指示正在触发的事件类型。此属性始终包含触发的事件类型，例如“click”（这是您传递给 addEventListener() 和 removeEventListener() 的相同值）。

当使用 HTML 属性分配事件处理程序时，事件对象作为名为 event 的变量可用。以下是示例：

```
<input type="button" value="Click Me" onclick="alert(event.type)">
```

以这种方式提供事件对象，允许 HTML 属性事件处理程序像 JavaScript 函数一样执行。

事件对象包含与导致其创建的特定事件相关的属性和方法。可用的属性和方法因触发的事件类型而异，但所有事件都具有下表中列出的成员。

| 属性/方法 | 类型 | 读/写 | 说明 |
|---|---|---|---|
| bubbles | Boolean | 只读 | 指示事件是否冒泡。 |
| cancelable | Boolean | 只读 | 指示是否可以取消事件的默认行为。 |
| currentTarget | Element | 只读 | 当前正在处理事件的事件处理程序所属的元素。 |
| defaultPrevented | Boolean | 只读 | 为 true 时，表示已调用 preventDefault()（在 DOM Level 3 Events 中添加）。 |
| detail | Integer | 只读 | 与事件相关的附加信息。 |
| eventPhase | Integer | 只读 | 调用事件处理程序的阶段：1 表示捕获阶段，2 表示“在目标上”，3 表示冒泡。 |
| preventDefault() | Function | 只读 | 取消事件的默认行为。如果 cancelable 为 true，则可以使用此方法。 |
| stopImmediatePropagation() | Function | 只读 | 取消任何进一步的事件捕获或事件冒泡，并阻止调用任何其他事件处理程序。（在 DOM Level 3 Events 中添加。） |
| stopPropagation() | Function | 只读 | 取消任何进一步的事件捕获或事件冒泡。如果 bubbles 为 true，则可以使用此方法。 |
| target | Element | 只读 | 事件的目标。 |
| trusted | Boolean | 只读 | 为 true 时，表示事件是由浏览器生成的。为 false 时，表示事件是由开发人员使用 JavaScript 创建的。（在 DOM Level 3 Events 中添加。） |
| type | String | 只读 | 触发的事件类型。 |
| view | AbstractView | 只读 | 与事件关联的抽象视图。这等于事件发生所在的 window 对象。 |

在事件处理程序内，this 对象始终等于 currentTarget 的值，而 target 仅包含事件的实际目标。如果事件处理程序直接分配给预期目标，则 this、currentTarget 和 target 都具有相同的值。以下是示例：

```
var btn = document.getElementById("myBtn");
btn.onclick = function(event){
    alert(event.currentTarget == this); //true
    alert(event.target == this); //true
};
```

DOMEventObjectExample01.htm

此代码检查 currentTarget 和 target 相对于 this 的值。由于 click 事件的目标是按钮，因此三者相等。如果事件处理程序存在于按钮的父节点上（例如 document.body），则值会不同。请考虑以下示例：

```
document.body.onclick = function(event){
    alert(event.currentTarget == document.body); //true
    alert(this == document.body); //true
    alert(event.target == document.getElementById("myBtn")); //true
};
```

DOMEventObjectExample02.htm

