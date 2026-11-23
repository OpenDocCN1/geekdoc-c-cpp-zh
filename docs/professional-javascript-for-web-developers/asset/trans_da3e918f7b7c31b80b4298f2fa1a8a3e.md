

在本示例中，当单击按钮时，this 和 currentTarget 均等于 document.body，因为事件处理程序就是在此处注册的。然而，target 属性等于按钮元素本身，因为那是单击事件的真正目标。由于按钮本身没有分配事件处理程序，单击事件会冒泡到 document.body，在那里处理该事件。

当您希望分配单个函数来处理多个事件时，type 属性非常有用。示例如下：

```
var btn = document.getElementById("myBtn");
var handler = function(event){
    switch(event.type){
    case "click":
        alert("Clicked!");
        break;
    case "mouseover":
        event.target.style.backgroundColor = "red";
        break;
    case "mouseout":
        event.target.style.backgroundColor = "";
        break;
    }
}
btn.onclick = handler;
btn.onmouseover = handler;
btn.onmouseout = handler;
```

在本示例中，定义了一个名为 handler 的单个函数来处理三个不同的事件：click、mouseover 和 mouseout。当单击按钮时，应弹出警告框，如之前的示例所示。当鼠标移到按钮上方时，背景色应变为红色；当鼠标移开按钮时，背景色应恢复默认。通过使用 event.type 属性，按钮能够确定发生了哪个事件，并作出相应反应。

preventDefault() 方法用于阻止特定事件的默认操作。例如，链接的默认行为是在单击时导航到其 href 属性中指定的 URL。如果要阻止该导航发生，onclick 事件处理程序可以取消该行为，如下例所示：

```
var link = document.getElementById("myLink");
link.onclick = function(event){
    event.preventDefault();
};
```

任何可以使用 preventDefault() 取消的事件，其 cancelable 属性都会设置为 true。

stopPropagation() 方法会立即停止事件在 DOM 结构中的传播，在事件发生前取消任何进一步的事件捕获或冒泡。例如，直接添加到按钮上的事件处理程序可以调用 stopPropagation()，以阻止 document.body 上的事件处理程序被触发，如下例所示：

```javascript
var btn = document.getElementById("myBtn");
btn.onclick = function(event) {
    alert("clicked");
    event.stopPropagation();
};
```

```javascript
document.body.onclick = function(event) {
    alert("Body clicked");
};
```

DOMEventObjectExample05.htm

在本示例中，如果不调用 stopPropagation()，单击按钮时会显示两个警告框。但是，单击事件永远不会到达 document.body，因此 onclick 事件处理程序永远不会被执行。

eventPhase 属性有助于确定当前处于事件流的哪个阶段。如果在捕获阶段调用事件处理程序，则 eventPhase 为 1；如果事件处理程序位于目标上，则 eventPhase 为 2；如果事件处理程序处于冒泡阶段，则 eventPhase 为 3。请注意，尽管“在目标上”发生在冒泡阶段，但 eventPhase 始终为 2。示例如下：

```javascript
var btn = document.getElementById("myBtn");
btn.onclick = function(event) {
    alert(event.eventPhase); // 2
};
```

```javascript
document.body.addEventListener("click", function(event) {
    alert(event.eventPhase); // 1
}, true);
```

```javascript
document.body.onclick = function(event) {
    alert(event.eventPhase); // 3
};
```

DOMEventObjectExample06.htm

在本示例中，单击按钮时，首先触发的是捕获阶段中 document.body 上的事件处理程序，它会弹出一个显示 eventPhase 为 1 的警告框。接下来，按钮本身上的事件处理程序被触发，此时 eventPhase 为 2。最后触发的事件目标是在冒泡阶段的 document.body 上，此时 eventPhase 为 3。每当 eventPhase 为 2 时，this、target 和 currentTarget 始终相等。

> 事件对象仅在事件处理程序仍在执行期间存在；一旦所有事件处理程序都已执行完毕，事件对象就会被销毁。

## Internet Explorer 事件对象

与 DOM 事件对象不同，Internet Explorer 事件对象的访问方式取决于事件处理程序的分配方式。当使用 DOM Level 0 方式分配事件处理程序时，事件对象仅作为 window 对象的属性存在。示例如下：

```
var btn = document.getElementById("myBtn");
btn.onclick = function() {
    var event = window.event;
    alert(event.type); //"click"
};
```

在此处，事件对象从 window.event 获取，然后用于确定触发了哪种事件类型（Internet Explorer 的 type 属性与 DOM 版本相同）。但是，如果使用 attachEvent() 分配事件处理程序，则事件对象作为唯一参数传递给函数，如下所示：

```
var btn = document.getElementById("myBtn");
btn.attachEvent("onclick", function(event) {
    alert(event.type); //"click"
});
```

使用 attachEvent() 时，事件对象也可在 window 对象上使用，与 DOM Level 0 方式相同。它还作为参数传递，以方便使用。

如果通过 HTML 属性分配事件处理程序，则事件对象作为名为 event 的变量可用（与 DOM 模型相同）。示例如下：

```
<input type="button" value="Click Me" onclick="alert(event.type)">
```

Internet Explorer 事件对象还包含与导致其创建的特定事件相关的属性和方法。其中许多属性和方法直接映射到或与 DOM 属性或方法相关。与 DOM 事件对象一样，可用的属性和方法因触发的事件类型而异，但所有事件都使用下表中定义的属性和方法。

| PROPERTY/METHOD | TYPE | READ/WRITE | DESCRIPTION |
|---|---|---|---|
| cancelBubble | Boolean | Read/Write | 默认为 False，但可以设置为 true 以取消事件冒泡（与 DOM stopPropagation() 方法相同）。 |
| returnValue | Boolean | Read/Write | 默认为 True，但可以设置为 false 以取消事件的默认行为（与 DOM preventDefault() 方法相同）。 |
| srcElement | Element | Read only | 事件的目标（与 DOM target 属性相同）。 |
| type | String | Read only | 触发的事件类型。 |

由于事件处理程序的作用域由其分配方式决定，this 的值不一定总是等于事件目标，因此最好始终使用 event.srcElement。示例如下：

![](img/aa3758c8bb399783ef1ddf650540c2c3_489_0.png)

```
var btn = document.getElementById("myBtn");
btn.onclick = function(){
    alert(window.event.srcElement === this); //true
};

btn.attachEvent("onclick", function(event){
    alert(event.srcElement === this); //false
});
```

IEventObjectExample01.htm

在第一个使用 DOM Level 0 方式分配的事件处理程序中，srcElement 属性等于 this，但在第二个事件处理程序中，这两个值不同。

returnValue 属性相当于 DOM preventDefault() 方法，因为它会取消给定事件的默认行为。只需将 returnValue 设置为 false 即可阻止默认操作。请参考以下示例：

```
var link = document.getElementById("myLink");
link.onclick = function(){
    window.event.returnValue = false;
};
```

IEventObjectExample02.htm

在本示例中，在 onclick 事件处理程序中使用 returnValue 会阻止链接的默认操作。与 DOM 不同，无法使用 JavaScript 确定事件是否可取消。

cancelBubble 属性执行与 DOM stopPropagation() 方法相同的操作：它停止事件冒泡。由于 Internet Explorer 8 及更早版本不支持捕获阶段，因此仅取消冒泡，而 stopPropagation() 会同时停止捕获和冒泡。示例如下：

```
var btn = document.getElementById("myBtn");
btn.onclick = function(){
    alert("Clicked!");
    window.event.cancelBubble = true;
};

document.body.onclick = function(){
    alert("Body clicked!");
};
```

IEventObjectExample03.htm

