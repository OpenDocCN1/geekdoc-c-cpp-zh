

## 对象和事件

如您在第 15 章“使用文档对象模型 (DOM)”中所学，JavaScript 使用一组对象来存储关于网页各个部分的信息——按钮、链接、图像、窗口等等。事件通常可以在多个位置发生（例如，用户可以单击页面上的任何一个链接），因此每个事件都与一个对象相关联。

每个事件都有一个名称。例如，当鼠标指针移动到页面上的对象上时，会发生 onMouseOver 事件。当指针移动到某个特定链接上时，onMouseOver 事件会被发送到该链接的事件处理程序（如果有的话）。

要定义事件处理程序，请在事件名称的开头添加单词 on。例如，当鼠标移动到链接上时，会调用 onMouseOver 事件处理程序。要定义事件处理程序，请将其添加到该特定链接的 <a> HTML 标记中。

注意 onmouseover 关键字上的奇怪大小写。这是事件处理程序的标准写法。on 始终是小写，事件名称中的每个单词都大写。但是，要真正符合 XHTML 规范，在代码中使用这些事件处理程序时，必须全部写成小写。

## 创建事件处理程序

您不需要 <script> 标记来定义事件处理程序。相反，您可以向单个 HTML 标记添加事件处理程序属性。例如，这里是一个包含 onMouseOver 事件处理程序的链接：

```html
<a href="http://www.google.com/"
onmouseover="alert('You moved over the link.');">
This is a link.</a>
```

请注意，这仍然是一个 <a> 标记，尽管它被分成了多行。这指定了一条语句，用作链接的 onMouseOver 事件处理程序。当鼠标移动到链接上时，这条语句会显示一条警告消息。

注意 此处示例使用单引号来括起文本。之所以需要这样做，是因为在事件处理程序中，双引号用于括起事件处理程序本身。（您也可以使用单引号括起事件处理程序，在脚本语句中使用双引号。）

您可以在事件处理程序中使用类似前面的 JavaScript 语句，但如果需要多条语句，最好改用函数。只需在文档的头部定义函数，然后像这样将函数作为事件处理程序调用：

```html
<a href="#button" onmouseover="DoIt();">Move the mouse over this link.</a>
```

当用户将鼠标移动到链接上时，此示例会调用名为 DoIt() 的函数。使用函数很方便，因为您可以使用更长、更易读的 JavaScript 例程作为事件处理程序。

## 使用 JavaScript 定义事件处理程序

与其在 HTML 文档中指定事件处理程序，不如使用 JavaScript 将函数指定为事件处理程序。这样，您可以有条件地设置事件处理程序、打开和关闭它们，并动态更改处理事件的函数。

要以这种方式定义事件处理程序，首先定义一个函数，然后将该函数指定为事件处理程序。事件处理程序作为文档对象或其他可接收事件的对象的属性存储。例如，这些语句定义了一个名为 mousealert 的函数，然后将其指定为文档的 onmousedown 事件处理程序：

```javascript
function mousealert() {
 alert ('You clicked the mouse!');
}
document.onmousedown = mousealert;
```

您可以使用此技术为任何 HTML 元素设置事件处理程序，但需要额外的一步：您必须先找到与该元素对应的对象。为此，请使用 document.getElementById() 函数。首先，在 HTML 文档中定义一个元素并指定 id 属性：

```html
<a href="http://www.google.com/" id="link1">
```

接下来，在 JavaScript 代码中，找到对象并应用事件处理程序：

```javascript
obj = document.getElementById('link1');
obj.onclick = MyFunction;
```

只要您在 HTML 文件中使用唯一的 id 属性定义了对象，就可以对任何对象这样做。使用此技术，您可以轻松地将同一个函数分配给多个对象来处理事件，而无需在 HTML 代码中添加冗余内容。

> 提示
> 对于简单的事件处理程序，如果用分号分隔，可以使用两条语句。但是，在大多数情况下，使用函数来执行语句更容易。

> 提示
> 以这种方式设置事件处理程序也是一种良好的通用做法：它使您可以使用外部 JavaScript 文件来定义函数和设置事件，从而使 JavaScript 代码与 HTML 文件完全分离。

## 支持多个事件处理程序

如果您希望单击元素时发生多个操作，该怎么办？例如，假设您希望在单击按钮时，名为 update 和 display 的两个函数都执行。您不能将两个函数分配给 onclick 属性。一种解决方案是定义一个调用这两个函数的函数：

```javascript
function UpdateDisplay() {
 update();
 display();
}
```

这并不总是理想的做法。例如，如果您使用两个第三方脚本，并且它们都想向页面添加 onload 事件，那么应该有一种方法可以同时添加两者。W3C DOM 标准为此目的定义了一个名为 addEventListener 的函数。该函数为特定事件和对象定义一个监听器，您可以根据需要添加任意数量的监听器函数。

不幸的是，Internet Explorer 不支持 addEventListener，因此在该浏览器中必须使用另一个名为 attachEvent 的函数。请参见第 21 章“使用非侵入式 JavaScript”，了解一个结合这两个函数的跨浏览器事件添加脚本。

## 使用 event 对象

当事件发生时，您可能需要了解更多关于事件的信息——例如，对于键盘事件，您需要知道按下了哪个键。DOM 包含一个 event 对象，它提供这些信息。

要使用 event 对象，可以将其传递给事件处理程序函数。例如，此语句定义了一个 onKeyPress 事件，将 event 对象传递给一个函数：

```html
<body onkeypress="getkey(event);">
```

然后，您可以定义函数以接受 event 作为参数：

```javascript
function getkey(e) {
...
}
```

在 Firefox、Safari、Opera 和 Chrome 中，event 对象会自动传递给事件处理程序函数，因此即使使用 JavaScript 而不是 HTML 来定义事件处理程序，这也能正常工作。在 Internet Explorer 中，最近的事件存储在 window.event 对象中。前面的 HTML 示例将此对象传递给事件处理程序函数。如果使用 JavaScript 定义事件处理程序，则无法做到这一点，因此您需要使用一些代码来找到正确的对象：

```javascript
function getkey(e) {
  if (!e) e=window.event;
  ...
}
```

这会检查 e 变量是否已定义。如果没有，则获取 window.event 对象并将其存储在 e 中。这确保您在任何浏览器中都有一个有效的 event 对象。

不幸的是，尽管 Internet Explorer 和非 Internet Explorer 浏览器都支持 event 对象，但它们支持的属性不同。两种浏览器都支持的一个属性是 event.type，即事件类型。这只是事件的名称，例如 onMouseOver 事件的 mouseover 和 onKeyPress 事件的 keypress。以下各节列出了每种浏览器的一些其他有用属性。

## Internet Explorer 的 event 属性

以下是 Internet Explorer 中 event 对象的一些常用属性：

- event.button—按下的鼠标按钮。左键的值为 1，右键通常为 2。
- event.clientX—事件发生处的 x 坐标（列，以像素为单位）。
- event.clientY—事件发生处的 y 坐标（行，以像素为单位）。
- event.altKey—一个标志，指示事件期间是否按下了 Alt 键。
- event.ctrlKey—一个标志，指示是否按下了 Ctrl 键。
- event.shiftKey—一个标志，指示是否按下了 Shift 键。
- event.keyCode—按下的键的键码（Unicode）。
- event.srcElement—发生事件的对象。

## 非 Internet Explorer 的 event 属性

以下是非 Internet Explorer 的现代浏览器中 event 对象的一些常用属性：

- event.modifiers—指示事件期间按住了哪些修饰键（Shift、Ctrl、Alt 等）。此值是一个整数，组合了表示不同键的二进制值。
- event.pageX—事件在网页中的 x 坐标。
- event.pageY—事件在网页中的 y 坐标。
- event.which—键盘事件的键码（Unicode）或鼠标事件中按下的按钮（最好改用跨浏览器的 button 属性。）

