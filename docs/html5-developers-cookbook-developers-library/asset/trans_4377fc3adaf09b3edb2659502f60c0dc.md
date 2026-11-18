

## 初学者配方：页面加载时跳转到表单元素

autofocus 属性让你在页面加载时有机会聚焦表单控件。如果它聚焦在 input 或 textarea 上，用户在页面加载后就可以立即开始输入。如果你自动聚焦的字段包含占位符文本，那么该文本会被清空，因为文本光标位于该字段中。以前，你不得不使用 JavaScript 来执行自动聚焦任务。autofocus 属性是一个布尔属性，因此它要么开启，要么关闭。图 5.20 显示了一个示例。

### 表 5.15 autofocus 属性的设备和浏览器支持

| Android | - |
| --- | --- |
| Chrome | 9.0+ |
| Firefox | 4.0+ |
| Internet Explorer | - |
| iOS Safari | - |
| Opera | 10.0+ |
| Safari | 5.0+ |

应谨慎使用 autofocus 属性。自动使页面跳转/滚动到内容并不是最佳的可用性实践，因为使用移动设备、屏幕阅读器或低分辨率屏幕的用户可能会错过其上方（或许相关）的内容。建议在表单元素是主要内容的页面上使用 autofocus，例如联系页面，或如图 5.17 所示的搜索网站（如 Google.com 上的表单，它实际上确实有 autofocus，但通过 JavaScript 实现）。清单 5.10 显示了用于生成图 5.17 的代码。

### 清单 5.10 搜索输入类型上的 autofocus

```html
<label for="autofocus">Search the site</label>
<input autofocus required type="search" id="autofocus" name="autofocus" />
```

![](img/cb29a75fb3c38f9caf4e6aa4d9216b2c_144_0.png)

图 5.20 Safari 中文本字段上的 autofocus 属性

autofocus 每个页面应仅使用一次。有趣的是，如果页面上有多个字段都带有 autofocus，Opera、Chrome 和 Safari 会将 autofocus 放在最后一个字段中，而 Firefox 使用第一个。

## 初学者配方：允许多个条目

multiple 属性允许用户在特定字段中输入多个值。它可以用于任何输入类型，因此可以用于创建“发送给朋友”表单或电子邮件应用，允许用户在 To、Cc 和 Bcc 字段中输入多个电子邮件地址。

### 表 5.16 multiple 属性的设备和浏览器支持

| Android | - |
|---|---|
| Chrome | 10.0+ |
| Firefox | 4.0+ |
| Internet Explorer | - |
| iOS Safari | - |
| Opera | 11.0+ |
| Safari | 5.0+ |

上传多个文件是另一个示例。以前，这需要 JavaScript 或服务器端代码来检测文件何时被选择，然后显示另一个上传选项。但使用清单 5.11 中的代码，现在你可以在 HTML5 中完成。

### 清单 5.11 允许多文件上传

```html
<label for="upload">Upload some files</label>
<input multiple="multiple" type="file" id="upload" name="upload" />
```

目前，只有 Firefox 4、Safari 和 Chrome 支持这个新属性。Safari 和 Chrome 会显示所选文件的数量。如图 5.21 所示的示例中，已选择三个文件。Firefox 4 不会自动显示已选择多少文件；相反，它在文本框中列出完整的文件路径，用逗号分隔，类似于“C:\fileone.doc, C:\filetwo.pdf”。

![](img/cb29a75fb3c38f9caf4e6aa4d9216b2c_146_0.png)

图 5.21 Safari 中文件输入上的 multiple 属性

## 初学者配方：使用 required 属性进行基本验证

required 属性在本章的许多示例中都有使用。如果使用了该属性，当必填字段为空时，浏览器不会尝试提交表单。在支持该属性的浏览器中，如果必填字段为空，将显示错误，如图 5.22 所示。

### 表 5.17 required 属性的设备和浏览器支持

| 设备 | 支持 |
|---|---|
| Android | - |
| Chrome | 10.0+ |
| Firefox | 4.0+ |
| Internet Explorer | - |
| iOS Safari | - |
| Opera | 11.0+ |
| Safari | 5.0+ |

> **提示** 除了 required 属性外，你还可以按如下方式添加 aria-required="true"，这将改善表单元素的可访问性。你可能感兴趣的是，WordPress 默认对其评论表单使用此属性。

```html
<input aria-required="true" required type="text" id="name" name="name" />
```

![](img/cb29a75fb3c38f9caf4e6aa4d9216b2c_146_1.png)

图 5.22 Opera 11 中未完成必填字段的错误消息

## 中级配方：编写自己的验证规则

尽管 HTML5 具有内置验证，但你可以使用 pattern 属性和正则表达式设置自己的规则。

### 表 5.18 pattern 属性的设备和浏览器支持

| | |
|---|---|
| Android | - |
| Chrome | 10.0+ |
| Firefox | 4.0+ |
| Internet Explorer | - |
| iOS Safari | - |
| Opera | 11.0+ |
| Safari | - |

举例来说，你已经看到 url 输入类型接受各种类型的 URL。你可能希望阻止这种情况，并强制用户以 http:// 开头。你可以使用自定义正则表达式来实现这一点。

清单 5.12 中使用的正则表达式仅验证以 http:// 或 https:// 开头的 URL。它还接受子域和查询字符串，因此 http://you.site.com/search.aspx?test 是有效内容，但 mailto: 地址不是。

### 清单 5.12 带正则表达式的 pattern 属性

```html
<input required pattern="[http|https]://{[\w-]+(\.[\w-]+)+(/[\w- ./?%&=]*)?" type="text" id="url" name="url" />
```

正则表达式可能很棘手，并且会迅速变得复杂，因此取决于你的自信程度，最好将它们保持尽可能简单。如果你卡住了，互联网上有无数答案。

## 初学者配方：限制用户输入

HTML5 中的表单条目现在可以通过各种属性在适用时进行限制。

### step

step 属性可用于 number、range 和 time 输入类型。它指定输入可采用的数字的增量步骤。有关示例，请参见本章前面的清单 5.10（使用 number 输入类型）。

| | |
|---|---|
| Android | - |
| Chrome | 10.0+ |
| Firefox | - |
| Internet Explorer | - |
| iOS Safari | - |
| Opera | 11.0+ |
| Safari | 5.1 |

### min, max

min 和 max 属性出现在 meter 元素以及 number 和 range 输入类型上，用于设置元素允许的值范围。这些不是必需属性，你可以只使用 min 或 max，或两者都使用。这些设置验证规则，如果 min 或 max 值不在范围内，表单将不会提交。这些可以用于 date 和 time 输入类型，以限制用户选择某个值，例如在事件日历或在日期之间搜索时。

| | |
|---|---|
| Android | - |
| Chrome | 10.0+ |
| Firefox | - |
| Internet Explorer | - |
| iOS Safari | - |
| Opera | 11.0+ |
| Safari | 5.1 |

### formnovalidate, novalidate

如果你有一个表单但不想使用浏览器验证，则可以使用 formnovalidate 或 novalidate 属性。如果你想保存表单的当前状态而不是提交，使用其中一个可能特别有用，例如，如果网站有一个大表单，或者在当前流程阶段你不关心验证数据，因为用户在最终提交前还有其他阶段要完成。

### 表 5.21 formnovalidate, novalidate 属性的设备和浏览器支持

| Android | - |
| Chrome | 10.0+ |
| Firefox | 5.0+ |
| Internet Explorer | - |
| iOS Safari | - |
| Opera | 11.0+ |
| Safari | - |

你可以在 form 元素上放置 novalidate，当表单提交时，表单将忽略任何错误格式或空字段：

```html
<form novalidate>
```

你也可以在任何单个表单元素上放置 formnovalidate 属性。例如，你可以将其放在 url 输入类型上，浏览器将忽略该元素的验证（尽管费劲地使用 url 输入类型然后忽略验证的理由值得商榷）。

## 中级配方：自定义和样式化表单

设计师首先问的问题之一是：“我可以样式化新元素吗？”嗯，有点可以。虽然你无法更改日期选择器的外观，因为它是由浏览器生成的（未来可能会改变），但你可以样式化输入框的外观，例如边框、字体和背景颜色，因为有 CSS3 技巧可用于样式化 HTML5 字段的不同状态。

清单 5.13 中的代码生成了图 5.23 中显示的内容：注意不同的字段状态。由于字段是必填的，它们最初是带有星号图像的橙色。

