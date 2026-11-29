
能够用鼠标拖动方块。相关的 HTML 代码如示例 11.7 所示，基本未做修改，仅增加了几个关于能够拖动方块的新词句。

```
<div id="squarearea"></div>
<div>
<button id="add">Add Square</button>
<button id="colors">Change Colors</button>
</div>
<p>Click a square to move it to the front, or drag it around.</p>
```

### 示例 11.7 彩色方块 HTML 代码

如果我们希望方块可以拖动，就需要检测多个事件：在方块上按下鼠标按钮（mousedown）、按住按钮移动鼠标（mousemove）以及释放按钮（mouseup）。我们之前编写了一个 addSquare 函数来创建随机方块，并为每个方块附加一个 onclick 处理程序。让我们修改此代码，以同时附加这三个事件处理程序。顺便，我们还会修改现有代码，使用 Prototype 的 observe 方法来附加 click 处理程序。接下来我们将编写新事件处理函数的代码。

```
// Creates and adds a new square div to the page.
function addSquare() {
  var square = document.createElement("div");
  $("squarearea").appendChild(square);
  ...
  square.observe("click", squareClick);
  square.observe("mousedown", squareMouseDown);
  square.observe("mousemove", squareMouseMove);
  square.observe("mouseup", squareMouseUp);
}
```

### 示例 11.8 将鼠标事件处理程序附加到方块

如果我们希望兼容多种浏览器，还应添加一行代码。在 Internet Explorer 中，当我们使用 document.createElement 创建新元素时，这些元素不会被正确地用 Prototype 的功能增强。这意味着它们没有 observe 方法，因此我们附加事件监听器的代码将失败。但我们可以通过调用 $ 函数并将其传递给我们正在创建的新元素来修复这个问题。$ 会自动增强 DOM 对象，使其正常工作：

```
var square = $(document.createElement("div"));
...
```

现在让我们尝试实现方块拖动功能。很容易写错这段代码，导致错误的方块移动、方块在页面上到处飞、方块完全消失等等。解决这个问题的关键在于跟踪每次 mousemove 事件之间 x 和 y 的变化量。例如，如果用户将鼠标移到方块上并开始拖动它，如果光标向左移动了 5px，我们就必须将方块的 x 坐标向左移动 5px。

为了了解鼠标光标在每次事件之间移动的距离，我们将声明名为 oldX 和 oldY 的全局变量，以记住鼠标光标在上一次事件中的位置。每次发生事件时，我们都会将鼠标的新位置与旧位置进行比较，并将旧位置更新为当前位置。示例 11.9 显示了代码。

```
var oldX = null;    // x/y position of last mousemove event
var oldY = null;

// Called when the user moves the mouse.  Drags a square.
function squareMouseMove(event) {
  if (oldX !== null && oldY !== null) {
    var dx = event.pointerX() - oldX;
    var dy = event.pointerY() - oldY;
    this.style.left = parseInt(this.style.left) + dx + "px";
    this.style.top  = parseInt(this.style.top)  + dy + "px";
  }
  oldX = event.pointerX();  // update old x/y to current position
  oldY = event.pointerY();
}
```

### 示例 11.9 彩色方块鼠标移动代码

测试这段代码时，方块确实会在页面上移动。但它没有注意鼠标按钮；它会移动鼠标移到的任何方块。这并不是我们想要的。

为了正确实现该行为，实际上需要考虑三个事件：按下按钮、移动光标和释放按钮。当用户在方块上按下按钮时，那就是我们现在应该允许拖动的唯一方块。因此，我们将发生事件的元素存储在名为 moving 的变量中，以便在未来的 mousemove 事件发生时，我们知道应该移动哪个方块。当用户释放鼠标按钮时，我们将清除对移动方块的记忆，使其不再拖动。我们还将修改鼠标移动代码，以便只有在方块是被点击并正在移动的方块时才移动它。示例 11.10 显示了新代码，该代码现在表现符合预期，以及拖动前后在浏览器中的外观。

```
var moving = null; // square that is moving, if any

// Called when the user presses down the mouse button.
// Moves the clicked square to the top and starts moving it.
function squareMouseDown(event) {
  this.style.zIndex = (++maxZ); // move clicked square to top
  moving = this;
  oldX = event.pointerX(); // remember this square for
  oldY = event.pointerY(); // future mousemove events
}

// Called when the user lifts the mouse button. Stops dragging.
function squareMouseUp(event) {
  moving = null;
}

// Called when the user moves the mouse. Drags a square if
// the mouse button is being held down.
function squareMouseMove(event) {
  if (this === moving && oldX !== null && oldY !== null) {
    ...
  }
}
```

![](img/b9238616310716971170a44e5b96fc70_435_0.png)

![](img/b9238616310716971170a44e5b96fc70_435_1.png)

点击方块将其移到最前面，或将其拖来拖去。

点击方块将其移到最前面，或将其拖来拖去。

### 示例 11.10 彩色方块鼠标按下/弹起代码

## 11.1.3 键盘和文本事件

JavaScript 有几个与页面上的文本和键盘按键相关的事件，如表 11.7 所示。你在代码中可以处理的三个主要键盘事件是：keydown（用户按下按键时）、keyup（用户释放按键时）和 keypress（输入按键字符时）。如果用户按住某个按键且键盘开始自动重复该按键，则会发生多个 keydown 和 keypress 事件。这三个按键事件与处理鼠标时的 mousedown、mouseup 和 click 事件类似。

### 表 11.7 键盘和文本事件

| 事件名称 | 发生时机... |
| :--- | :--- |
| blur | 此元素失去键盘焦点 |
| focus | 此元素获得键盘焦点 |
| keydown | 用户在该元素拥有键盘焦点时按下按键 |
| keypress | 用户在该元素拥有键盘焦点时按下并释放按键（跨浏览器标准化程度不高） |
| keyup | 用户在该元素拥有键盘焦点时释放按键 |
| select | 用户在元素中选择文本 |

keydown 和 keypress 之间的区别，类似于 mousedown 和 click 之间的区别。只有当输入的字符会显示在页面上时（例如字母或数字），keypress 事件才会发生；例如，如果用户按下方向键或 Enter 键，则不会发生。键盘和 keypress 在各种浏览器和操作系统上的工作方式存在一些不一致之处。在我们自己的测试中，发现 keydown 事件更可靠，因此建议使用它并忽略 keypress。

处理按键事件时另一个重要概念是键盘焦点。如果按键光标位于某个元素上且用户当前能够向其中输入文本，则该元素拥有键盘焦点。例如，页面上可能有多个文本框，但同一时间只有一个（用户点击的那个）会接收按键光标和焦点。与键盘焦点相关的有两个事件：focus（获得焦点时）和 blur（失去焦点时）。

**focus** 如果按键光标位于某个元素上且用户可以向其中输入文本，则该元素拥有键盘焦点。

当用户在元素中选择文本时，还会触发 select 事件。如果你正在实现文本高亮器等冷门功能，这会很有用。

每个键盘事件对象都有一些其他属性，如表 11.8 所示。最重要的是 keyCode 属性，它会给出用户按下按键的 ASCII 值。例如，如果用户按下 "a" 键，则事件的 keyCode 将为 65。你不需要记住任何 ASCII 值；String.fromCharCode 方法接受整数 ASCII 码作为参数，并返回相应的字符串字符。

### 表 11.8 按键事件属性

| 属性名称 | 类型 | 描述 |
| :--- | :--- | :--- |
| keyCode | integer | 按下字符的 ASCII 值（使用 String.fromCharCode 转换为字符） |
| charCode | string | 输入的字符（非标准；不要使用） |
| altKey, ctrlKey, shiftKey | boolean | 如果分别按住 Alt、Ctrl 或 Shift，则为 true |

例如，假设你的页面有一个 id 为 words 的文本框，并且你希望每当用户输入字符 "c" 时页面都弹出一个警告框。示例 11.11 演示了如何测试此字符。大小写敏感可能是一个问题；你收到的事件的 keyCode 将始终
