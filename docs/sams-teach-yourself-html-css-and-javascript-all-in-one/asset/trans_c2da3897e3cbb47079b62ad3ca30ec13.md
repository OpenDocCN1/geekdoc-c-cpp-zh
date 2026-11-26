

## 移动和调整窗口大小

DOM 还允许你移动或调整窗口大小。你可以使用以下方法对任何窗口对象执行此操作：

- window.moveTo() 将窗口移动到新位置。参数指定 x（列）和 y（行）位置。
- window.moveBy() 相对于当前位置移动窗口。x 和 y 参数可以是正数或负数，并将其添加到当前值以达到新位置。
- window.resizeTo() 将窗口调整为参数指定的宽度和高度。
- window.resizeBy() 相对于当前大小调整窗口大小。参数用于修改当前宽度和高度。

例如，清单 20.2 显示了一个带有简单脚本的 HTML 文档，该脚本允许你根据表单中输入的值调整和移动主窗口。

## 清单 20.2 移动和调整当前窗口大小

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE HTML PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Moving and Resizing Windows</title>
<script type="text/javascript">
function doit() {
if (document.form1.w.value && document.form1.h.value) {
self.resizeTo(document.form1.w.value, document.form1.h.value);
}
if (document.form1.x.value && document.form1.y.value) {
self.moveTo(document.form1.x.value, document.form1.y.value);
}
}
</script>
</head>
<body>
<h1>Moving and Resizing Windows</h1>
<form name="form1">
<p><strong>Resize to:</strong></p>
<p><input size="5" type="text" name="w" /> pixels wide and <br/>
<input size="5" type="text" name="h" /> pixels high </p>
<p><strong>Move to:</strong> <br/>
<p><strong>move to:</strong> <br/>
```

## 清单 20.2 续

```
X-position: <input size="5" type="text" name="x" />
Y-position: <input size="5" type="text" name="y" /></p>
<div><input type="button" value="Change Window"
onclick="doIt();" /></div>
</body>
</html>
```

> 移动或调整窗口大小是一项 JavaScript 功能，在使用前应三思而后行。这些方法最适合用于调整或移动脚本生成的弹出窗口——而不是强制用户使用你偏好的窗口大小，大多数用户会觉得这非常烦人。由于浏览器设置可能被配置为禁止调整或移动窗口，请确保即使不调整大小，你的脚本仍然可以工作。

在此示例中，当你单击“Change Window”按钮时，doIt 函数作为事件处理程序被调用。该函数检查你是否指定了宽度和高度值。如果指定了，它会使用 self.resizeTo() 方法调整当前窗口大小。同样，如果你指定了 x 和 y 值，它会使用 self.moveTo() 移动窗口。如果你同时设置了两组值，脚本将同时调整和移动你的窗口。

根据浏览器设置，某些浏览器可能不允许你的脚本调整或移动主窗口。特别是，Firefox 无法配置为禁止此操作。你可以通过从菜单中选择“Options”来启用它。选择“Content”选项卡，单击“Enable JavaScript”选项旁边的“Advanced”按钮，然后启用或禁用“Move or Resize Existing Windows”选项。其他浏览器可能在“Options”或“Preferences”菜单中提供类似选项。

> 超时并不会真正使浏览器停止当前操作。虽然你在 setTimeout 方法中指定的语句要等到延迟过去后才会执行，但浏览器在等待期间会继续做其他事情（例如，处理事件处理程序）。

## 使用超时

有时，让脚本做的最难的事情就是什么都不做——持续一段时间。幸运的是，JavaScript 包含一个内置函数来完成此操作。window.setTimeout 方法允许你指定一个时间延迟和一个在延迟过去后执行的命令。

你通过调用 setTimeout() 方法来启动超时，该方法有两个参数。第一个是用引号括起来的 JavaScript 语句或语句组。第二个参数是以毫秒（秒的千分之一）为单位的等待时间。例如，以下语句在 10 秒后显示一个警告对话框：

```
ident=window.setTimeout("alert('Time's up!')",10000);
```

一个变量（本示例中的 ident）存储超时的标识符。这样你可以设置多个超时，每个都有自己的标识符。在超时过去之前，你可以使用 clearTimeout() 方法停止它，指定要停止的超时的标识符：

```
window.clearTimeout(ident);
```

通常，超时只发生一次，因为你在 setTimeout 语句中指定的语句只执行一次。但通常，你希望你的语句反复执行。例如，你的脚本可能正在更新时钟或倒计时，并且需要每秒执行一次。

你可以通过在超时调用的函数中再次发出 setTimeout() 方法调用来使超时重复。清单 20.3 显示了一个演示重复超时的 HTML 文档。

## 清单 20.3 使用超时每两秒更新一次页面

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE HTML PUBLIC "-//W3C//DTD XHTML 1.1//EN"
    "http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Timeout Example</title>
<script type="text/javascript">
var counter = 0;
// call Update function 2 seconds after first load
ID=window.setTimeout("Update()",2000);
function Update() {
    counter++;
    textField = document.getElementById("showText");
    textField.innerHTML = "The counter is now at " + counter;
    // set another timeout for the next count
    ID=window.setTimeout("Update()",2000);
}
</script>
</head>
<body>
<h1>Timeout Example</h1>
<p>The counter will update every two seconds.</p>
<p>Press RESET or STOP to restart or stop the count.</p>
<hr />
<form name="form1">
<p id="showText"></p>
<div><input type="button" value="RESET"
    onclick="counter = 0;" />
    <input type="button" value="STOP"
    onclick="window.clearTimeout(ID);" />
</div>
</form>
</body>
</html>
```

> 注意 与事件处理程序一样，超时在引号内使用 JavaScript 语句。确保在语句中的每个字符串两侧都使用单引号（撇号），如前面的示例所示。

此程序每两秒在一个特殊命名的 <p> 标签内显示一条消息，其中包含每次递增的计数器。<p> 标签被赋予 id 值 "showText"，Update() 函数包含两行代码，告诉脚本文本应放置在这两个标签之间：

```
textField = document.getElementById("showText");
textField.innerHTML = "The counter is now at " + counter;
```

第一行创建一个名为 textField 的变量，保存 id 值为 "showText" 的元素的值。第二行表示，给定该值，关于计数器的文本和计数器数字应放置在 id 值为 "showText" 的元素的起始和结束标签内——这就是 innerHTML 方法的目的。

脚本加载并开始计数后，你可以使用“重置”按钮重新开始计数，并使用“停止”按钮停止计数。

此脚本在页面加载时以及每次更新时调用 setTimeout() 方法。Update() 函数执行更新，给计数器加一并设置下一个超时。“重置”按钮将计数器设置为零，“停止”按钮演示了 clearTimeout() 方法。

## 图 20.2

超时示例的输出。

![](img/dc3540d1870e97001a88e6a215b15714_424_0.png)

## 显示对话框

window 对象包含三个用于显示消息和与用户交互的方法。你在某些脚本中已经使用过这些方法。以下是摘要：

- window.alert(message) 显示一个警告对话框。此对话框只是向用户提供一条消息。
- window.confirm(message) 显示一个确认对话框。这将显示一条消息并包含“确定”和“取消”按钮。如果单击“确定”，此方法返回 true；如果单击“取消”，则返回 false。
- window.prompt(message, default) 显示一条消息并提示用户输入。它返回用户输入的文本。如果用户没有输入任何内容，则使用默认值。

要使用 confirm 和 prompt 方法，请使用变量来接收用户的响应。例如，此语句显示一个提示，并将用户输入的文本存储在 text 变量中：

```
text = window.prompt("Enter some text","Default value");
```

作为这些类型对话框的进一步示例，清单 20.4 显示了一个使用按钮和事件处理程序的 HTML 文档，使你能够测试对话框。

## 清单 20.4 使用 JavaScript 显示警告、确认和提示的 HTML 文档

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE HTML PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Alerts, Confirmations, and Prompts</title>
</head>
<body>
<h1>Alerts, Confirmations, and Prompts</h1>
<p>Use the buttons below to test dialogs in JavaScript.</p>
<form name="winform">
<div>
<input type="button" value="Display an Alert"
onclick="window.alert("This is a test alert.")" />
<input type="button" value="Display a Confirmation"
onclick="window.confirm("Would you like to confirm?");" />
<input type="button" value="Display a Prompt"
onclick="window.prompt("Enter Text:",
```

> 提示
> 引用这些方法时，通常可以省略 window 对象，因为它是脚本的默认上下文（例如，alert("text")）。

