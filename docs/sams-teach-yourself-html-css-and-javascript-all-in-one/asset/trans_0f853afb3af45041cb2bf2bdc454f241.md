

```html
<script type="text/javascript">
window.location="JavaScript.html";
</script>
```

此脚本会将用户重定向到另一个页面。如果浏览器不支持 JavaScript，当然脚本不会被执行，页面的其余部分可以显示一条警告消息来说明情况。

## 保持 JavaScript 可选

虽然你可以检测支持 JavaScript 的浏览器并向其余用户显示消息，但最好的选择是简单地让你的脚本不干扰式。使用 JavaScript 来增强功能，而不是作为必需功能；将 JavaScript 保存在单独的文件中，并在 JavaScript 文件中分配事件处理程序，而不是在 HTML 中。不支持 JavaScript 的浏览器会简单地忽略你的脚本。

在那些你绝对需要 JavaScript 的罕见情况下——例如，AJAX 应用程序或 JavaScript 游戏——你可以警告用户需要 JavaScript。但是，提供一种无需 JavaScript 的替代方式来使用你的网站是个好主意，尤其是当它是你业务依赖的电子商务或商业网站时。不要用懒惰的编程来拒绝客户。

> **注意**
> 
> Google 的 Gmail 应用程序（http://mail.google.com），AJAX 最著名的用途之一，需要 JavaScript 来实现其优雅的界面。但是，Google 提供了一个无需 JavaScript 即可使用的基本 HTML 视图。这使得 Google 能够支持旧版浏览器和手机，同时不会影响使用现代浏览器的用户的体验。

你绝对 _不_ 应该在网站导航中要求 JavaScript。虽然你可以使用 JavaScript 创建下拉菜单和其他花哨的导航工具，但它们会阻止不支持 JavaScript 的浏览器用户查看你网站的所有页面。它们还会阻止搜索引擎查看整个网站，从而危及你获得搜索流量的机会。

## 避免错误

如果你已经确定 JavaScript 只是对网站的一种增强，而不是必需条件，那么无论出于何种原因，使用不支持 JavaScript 的浏览器的用户仍然能够浏览你的网站。最后还需要担心一件事：JavaScript 可能会导致错误，或者使这些浏览器混淆而错误地显示你的页面。

这对于部分支持 JavaScript 的浏览器（例如手机浏览器）来说尤其令人担忧。它们可能会解释 `<script>` 标签并启动脚本，但可能不支持完整的 JavaScript 语言或 DOM。以下是一些避免错误的准则：

- 为所有脚本使用单独的 JavaScript 文件。这是保证浏览器在不支持 JavaScript 时完全忽略你的脚本的最佳方式。
- 每当你的脚本尝试使用较新的 DOM 功能（例如 `document.getElementById()`）时，使用特性检测。
- 在关闭浏览器 JavaScript 支持的情况下测试你的页面。确保没有任何内容看起来奇怪，并确保你仍然可以浏览该网站。

**提示** Firefox 和 Internet Explorer 的开发者工具栏包含一种方便的方法来关闭 JavaScript 以进行测试。

## 亲自尝试 创建不干扰式脚本

作为不干扰式脚本的示例，你可以创建一个脚本，使用 JavaScript 为页面添加功能，同时不会影响其在旧版浏览器中的性能。在这个示例中，你将创建一个脚本，以常规复选框的替代方案创建图形复选框。

让我们从最终结果开始：图 21.3 显示了此示例在 Firefox 中的样子。第一个复选框是普通的 HTML 复选框，第二个是由 JavaScript 管理的图形复选框。

![](img/dc3540d1870e97001a88e6a215b15714_455_0.png)

**图 21.3** 图形复选框示例的实际效果，图形复选框处于选中状态。

图形复选框只是一个较大的图形，你可以点击它来显示图形的选中或未选中版本。虽然这可能只是一个简单的 JavaScript 模拟，表现得像复选框，但它更复杂一些。请查看此示例的 HTML，如清单 21.2 所示。

### 清单 21.2 图形复选框示例的 HTML 文件

```html
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Graphic Checkboxes</title>
</head>
<body>
<h1>Graphic Checkbox Example</h1>
<form name="form1" method="post" action="">
<p><input type="checkbox" name="check1" id="check1" />
An ordinary checkbox.</p>
<p><input type="checkbox" name="check2" id="check2" />
A graphic checkbox, created with unobtrusive JavaScript.</p>
<noscript>
<form style="display:none">
<input type="text/javascript" src="checkbox.js"></script>
</noscript>
</body>
</html>
```

如果你仔细查看 HTML，你会发现这两个复选框是使用标准 `<input>` 标签以完全相同的方式定义的。这个脚本不是替换复选框，而是实际上用图形复选框替换了常规复选框。此示例的脚本如清单 21.3 所示。

### 清单 21.3 图形复选框示例的 JavaScript 文件

```javascript
function graphicBox(box) {
// be unobtrusive
if (document.getElementById) return;
// find the object and its parent
obj = document.getElementById(box);
parent = obj.parentNode;
// hide the checkbox
obj.style.visibility = "hidden";
// create the image element and set its onclick event
img = document.createElement("img");
img.onclick = Toggle;
img.src = "unchecked.gif";
// save the checkbox id within the image ID
img.id = "img" + box;
// display the graphic checkbox
parent.insertBefore(img,obj);
}
function Toggle(e) {
if (e) var e=window.event;
// find the image ID
```

### 清单 21.3 续

```javascript
img = (e.target) ? e.target : e.srcElement;
// find the checkbox by removing "img" from the image ID
checkbox = img.id.substring(3);
checkbox = document.getElementById(checkbox);
// "click" the checkbox
checkbox.click();
// display the right image for the clicked or unclicked state
if (checkbox.checked) file = "checked.gif";
else file = "unchecked.gif";
img.src = file;
}
// replace the second checkbox with a graphic
graphicBox("check2");
```

此脚本有三个主要组件：

- graphicBox() 函数将常规复选框转换为图形复选框。它首先通过更改 style.visibility 属性来隐藏现有的复选框，然后创建一个包含 unchecked.gif 图形的新图像节点，并将其插入到原始复选框旁边的 DOM 中。它为图像提供一个包含文本 img 加上复选框 id 属性的 id 属性，以便以后更轻松地找到复选框。
- Toggle() 函数由 graphicBox() 指定为新图像 onclick 事件的事件处理程序。此函数从图像的 id 属性中删除 img 以找到真实复选框的 id。它在复选框上执行 click() 方法，切换其值。最后，它根据真实复选框的状态将图像更改为 unchecked.gif 或 checked.gif。
- 脚本文件的最后一行运行 graphicBox() 函数，将 id 属性为 check2 的第二个复选框替换为图形复选框。

使用此技术有三个重要优势。首先，它是一个不干扰式脚本。HTML 已保持简单，不支持 JavaScript 的浏览器将显示普通复选框。其次，因为真实的复选框仍然在页面上但被隐藏，因此当表单提交到服务器端脚本时，它将正确工作。最后但同样重要的是，你可以通过在 HTML 文件中定义常规复选框并添加对 graphicBox() 的调用来转换每个复选框，从而创建任意数量的图形复选框。

要尝试此示例，请将 JavaScript 文件另存为 checkbox.js，并确保 HTML 文件在同一文件夹中。你还需要两个大小相同的图形，即 unchecked.gif 和 checked.gif，放在同一文件夹中。

