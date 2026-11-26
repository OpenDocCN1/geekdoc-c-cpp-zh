

```
function DisplayKey(e) {
  // which key was pressed?
  if (e.keyCode) keycode=e.keyCode;
  else keycode=e.which;
  character=String.fromCharCode(keycode);
  // find the object for the destination paragraph
  k = document.getElementById("keys");
  // add the character to the paragraph
  k.innerHTML += character;
}
```

> 注意
> DisplayKey 函数的最后几行使用 getElementById 函数和 innerHTML 属性，在页面上的段落中显示你输入的键。

DisplayKey 函数从事件处理程序接收事件对象，并将其存储在变量 e 中。它检查 e.keyCode 属性是否存在，如果存在，则将其存储在 keycode 变量中。否则，它假设浏览器不是 Internet Explorer，并将 keycode 分配给 e.which 属性。

函数的其余行将键码转换为字符，并将其添加到文档中 id 属性为 keys 的段落中。清单 19.3 展示了使用此函数的完整示例。

## 清单 19.3 显示输入的字符

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Displaying JavaScript Characters</title>
<script type="text/javascript">
function DisplayKey(e) {
  // which key was pressed?
  if (e.keyCode) keycode=e.keyCode;
  else keycode=e.which;
  character=String.fromCharCode(keycode);
  // find the object for the destination paragraph
  k = document.getElementById("keys");
  // add the character to the paragraph
  k.innerHTML += character;
}
</script>
</head>
<body onkeypress="DisplayKey(event)">
<h1>Displaying Typed Characters</h1>
<p>This document includes a simple script that displays
the keys you type in the paragraph below. Type a few keys
to try it. </p>
<p id="keys"> </p>
</body>
</html>
```

加载此示例时，请观察你输入的字符出现在文档的段落中。图 19.2 展示了此示例的实际效果。

![](img/dc3540d1870e97001a88e6a215b15714_407_0.png)

图 19.2
显示按下的键。

## 使用 onLoad 和 onUnload 事件

你可能经常使用的另一个事件是 onLoad。当当前页面（包括其所有图像）从服务器加载完成时，会发生此事件。

onLoad 事件与 window 对象相关，要定义它，你在 <body> 标签中使用事件处理程序。例如，以下是一个 <body> 标签，它使用简单的事件处理程序在页面加载完成时显示警告：

```
`<body onload='alert( 'Loading complete.' );'>`
```

图像也可以有 onload 事件处理程序。当你为  标签定义 onload 事件处理程序时，一旦指定的图像完全加载，它就会被触发。

要使用 JavaScript 设置 onload 事件，请将函数分配给 window 对象的 onload 属性：

```
`window.onload = MyFunction;`
```

> > **注意**
> > 因为 onload 事件在 HTML 文档加载和显示完成后才发生，你不能在 onload 事件处理程序中使用 document.write 或 document.open 语句。这将覆盖当前文档。

你也可以为 <body> 标签指定 onUnload 事件。每当浏览器卸载当前文档时，都会触发此事件——这发生在加载另一个页面或关闭浏览器窗口时。

在下一节中，你将在开发自己的网站时可能遇到的功能上下文中，看到事件处理程序的实际应用。

## 使用 onclick 更改 <div> 外观

如你所见，onclick 事件可用于调用各种操作；你可能会认为鼠标单击是通过单击按钮来提交表单的一种方式，但你也可以捕获此事件并用它在页面中提供交互性。在此示例中，你将看到如何使用 onclick 事件来显示或隐藏 <div> 中包含的信息。在此情况下，你通过允许用户单击一段文本来显示先前隐藏的信息，从而为页面添加交互性。之所以称其为一段文本，是因为严格来说，该文本不是链接。也就是说，它看起来像链接且表现得像链接，但不会在 <a> 标签中标记。

## 清单 19.4. 使用 onclick 显示或隐藏内容

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">

<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Steptoe Butte</title>
<style type="text/css">
a {
text-decoration: none;
font-weight: bold;
color: #7a7abf;
}
#hide_e {
display: none;
}
#elevation {
display: none;
}
#hide_p {
display: none;
```

### 清单 19.4 续

```
#photos {
  display: none;
}
#show_e {
  display: block;
}
#show_p {
  display: block;
}
.fakelink {
  cursor:pointer;
  text-decoration: none;
  font-weight: bold;
  color: #E8BA2E;
}
</style>
</head>
<body>
<h1>Steptoe Butte</h1>
<p><img src="steptoe-butte.jpg" alt="View from Steptoe Butte"
style="float:left;margin-right:10px;margin-bottom:6px;border:1px
solid #000" />Steptoe Butte is a quartzite island jutting out of the
Palouse Hills near the <a class="tip"
href="http://en.wikipedia.org/wiki/Palouse">Palouse</a> <span>learn more
about the Palouse</span>/<a>hills in Whitman County, Washington.
The rock that forms the Butte is over 400 million years old, in
contrast with the 15-7 million year old
<a href="http://en.wikipedia.org/wiki/Columbia_River">Columbia
River</a>/<a>basalts that underlie the rest of the Palouse (such
"islands" of ancient rock have come to be called buttes, a
butte being defined as a small hill with a flat top, whose width at
the top is less than its height).</p>
<p>A hotel built by Cashup Davis stood atop Steptoe Butte from
1888 to 1908, burning down several years after it closed. In 1946,
Virgil McCroskey donated 120 acres (0.49 km2) of land to form
Steptoe Butte State Park, which was later increased to over 150
acres (0.61 km2). Steptoe Butte is currently recognized as a
National Natural Landmark because of its unique geological
value. It is named in honor of <a
class="edward">Colonel Edward Steptoe</a>
Colonel Edward Steptoe</p>
<div class="fakelink"
id="show_e"
onclick="this.style.display='none';
document.getElementById('hide_e').style.display='block';
document.getElementById('elevation').style.display='inline';">&raquo; Show Elevation</div>
<div class="fakelink"
id="hide_e"
onclick="this.style.display='none';
```

### 清单 19.4 续

```
document.getElementById("show_e").style.display='block';
document.getElementById("elevation").style.display='none';
"&raquo; Hide Elevation</div>

<div id="elevation">3,612 feet (1,101 m), approximately 1,000
feet (300 m) above the surrounding countryside.</div>

<div class="fakelink"
    id="show_p"
    onclick="this.style.display='none';
    document.getElementById('hide_p').style.display='block';
    document.getElementById('photos').style.display='inline';"
    "&raquo; Show Photos from the Top of Steptoe Butte</div>

<div class="fakelink"
    id="hide_p"
    onclick="this.style.display='none';
    document.getElementById('show_p').style.display='block';
    document.getElementById('photos').style.display='none';"
    "&raquo; Hide Photos from the Top of Steptoe Butte</div>

<div id="photos"><img src="steptoe_sm1.jpg" alt="View
from Steptoe Butte" style="margin-right: 12px; border: 1px
solid #000" /><img src="steptoe_sm2.jpg" alt="View from
Steptoe Butte" style="margin-right: 12px; border: 1px solid
#000" /><img src="steptoe_sm3.jpg" alt="View from Steptoe
Butte" style="margin-right: 12px; border: 1px solid #000" /></div>

<p><em>Text from
<a href="http://en.wikipedia.org/wiki/Steptoe_Butte">
Wikipedia</a>, photos
by the author.</em></p>
</html>
```

首先，查看样式表中的六个条目。第一个条目仅为被 <a> 标签包围的链接设置样式；这些链接显示为无下划线、粗体、蓝色的链接。你可以在图 19.3 的两段文本中（以及页面底部的一行中）看到这些常规链接。

接下来的四个条目针对特定 ID，这些 ID 在页面初次加载时均设置为不可见（display: none）。随后的两个 ID 在页面初次加载时设置为显示为块元素。同样，严格来说，这两个 ID 不必这样定义，因为这是默认显示。样式表包含这些条目是为了说明差异。如果你计算清单 19.4 中 <div> 元素的数量，会发现有六个：四个不可见，两个在页面加载时可见。

