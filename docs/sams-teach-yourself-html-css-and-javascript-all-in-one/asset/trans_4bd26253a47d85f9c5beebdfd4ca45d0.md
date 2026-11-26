

## 远程脚本 (AJAX)

很长一段时间里，JavaScript 最大的局限是它无法与 Web 服务器通信。例如，你可以用它来验证电话号码的位数是否正确，但无法根据号码在数据库中查询用户的位置。

如今，JavaScript 的一些高级功能已被大多数浏览器支持，情况不再如此。你的脚本可以在不加载页面的情况下从服务器获取数据，或将数据发送回去保存。这些功能统称为 AJAX（异步 JavaScript 和 XML），即远程脚本。你将在第 24 章“AJAX：远程脚本”中学习如何开发 AJAX 脚本。

如果你使用过 Google 的 Gmail 应用程序，或 Yahoo! Mail 或 Microsoft Hotmail 的较新版本，就已经见识过 AJAX 的实际应用。所有这些都使用远程脚本来呈现一个响应式用户界面，该界面在后台与服务器协作。

## 使用 JavaScript 显示时间

JavaScript 一个常见且简单的用途是显示日期和时间。由于 JavaScript 在浏览器中运行，它显示的时间将处于用户当前的时区。不过，你也可以使用 JavaScript 计算“通用”（UTC）时间。

作为 JavaScript 的基础入门，你现在将创建一个简单的脚本，在网页中显示当前时间和 UTC 时间，从下一节开始。

> **NOTE** UTC 代表协调世界时，是基于旧的格林威治标准时间（GMT）标准的原子时间标准。这是本初子午线上的时间，该子午线穿过英格兰伦敦格林威治。

## 开始编写脚本

你的脚本（如同大多数 JavaScript 程序一样）以 HTML `<script>` 标签开始。如前面在本章中所学，你使用 `<script>` 和 `</script>` 标签在 HTML 文档中包含脚本。

要开始创建脚本，请打开你喜欢的文本编辑器，输入如所示的开始和结束 `<script>` 标签。

```
<script type="text/javascript"></script>
```

> **CAUTION** 请记住，仅在开始和结束 `<script>` 标签之间包含有效的 JavaScript 语句。如果浏览器在 `<script>` 标签内发现除了有效 JavaScript 语句之外的任何内容，它将显示 JavaScript 错误消息。

### 添加 JavaScript 语句

你的脚本现在需要确定本地时间和 UTC 时间，然后将其显示到浏览器。幸运的是，所有困难的部分（例如在日期格式之间转换）都已内置于 JavaScript 解释器中。

### 将数据存储在变量中

要开始编写脚本，你将使用变量来存储当前日期。你将在第 16 章“使用 JavaScript 变量、字符串和数组”中了解更多关于变量的内容。变量是一个可以保存值（数字、文本，或在此例中为日期）的容器。

要开始编写脚本，请在第一个 `<script>` 标签后添加以下行。请务必在你的版本中使用相同的大小写字母组合，因为 JavaScript 命令和变量名区分大小写。

```
now = new Date();
```

此语句创建一个名为 now 的变量，并将当前日期和时间存储在其中。此语句以及你将在本脚本中使用的其他语句使用 JavaScript 的内置 Date 对象，它使你能够方便地处理日期和时间。你将在第 17 章“使用 JavaScript 函数和对象”中了解更多关于处理日期的内容。

### 计算结果

在内部，JavaScript 将日期存储为自 1970 年 1 月 1 日以来的毫秒数。幸运的是，JavaScript 包含多种函数，可以以各种方式转换日期和时间，因此你不必弄清楚如何将毫秒转换为天、日期和时间。

要继续编写脚本，请在最终 `</script>` 标签之前添加以下两条语句：

```
localtime = now.toString();
utctime = now.toGMTString();
```

这些语句创建两个新变量：localtime（包含当前时间和日期，采用易读格式）和 utctime（包含 UTC 等效值）。

> **NOTE**
> 请注意上一条语句末尾的分号。这告诉浏览器已到达语句的末尾。分号是可选的，但使用它们可以帮助你避免一些常见错误。我们将在本书中始终使用它们以提高清晰度。

> **NOTE**
> localtime 和 utctime 变量存储一段文本，例如 January 1, 2001 12:00 PM。在编程术语中，一段文本称为字符串。

### 创建输出

你现在有两个变量——localtime 和 utctime——它们包含脚本想要的结果。当然，除非我们能看到它们，否则这些变量没多大用处。JavaScript 包含多种显示信息的方式，其中最简单的一种是 document.write 语句。

document.write 语句显示文本字符串、数字或你传给它的任何其他内容。由于你的 JavaScript 程序将在网页中使用，输出将作为页面的一部分显示。要显示结果，请在最终 </script> 标签之前添加这些语句：

```
document.write("<strong>Local time:</strong>" + localtime + "<br/>");
document.write("<strong>UTC time:</strong>" + utctime);
```

这些语句告诉浏览器向包含脚本的网页添加一些文本。输出将包括一些简短的字符串，用于介绍结果以及 localtime 和 utctime 变量的内容。

请注意引号内的 HTML 标签，例如 <strong>——因为 JavaScript 的输出出现在网页中，因此需要使用 HTML 进行格式化。第一行中的 <br/> 标签确保两个时间将显示在单独的行上。

> **NOTE**
> 请注意清单 4.3 中使用的加号（+）。在此情况下，它告诉浏览器将值合并为一个文本字符串。如果你在两个数字之间使用加号，它们会相加。

### 将脚本添加到网页中

你现在应该有一个完整的脚本，用于计算结果并显示它。你的清单应与清单 4.3 匹配。

清单 4.3 完整的日期和时间脚本

```
<script type="text/javascript">
now = new Date();
localtime = now.toString();
utctime = now.toGMTString();
document.write("<strong>Local time:</strong>" + localtime + "<br/>");
document.write("<strong>UTC time:</strong>" + utctime);
</script>
```

要使用你的脚本，需要将其添加到 HTML 文档中。如果你使用迄今在章节中看到的通用模板，你最终会得到类似清单 4.4 的内容。

> **NOTE**
记事本和其他 Windows 文本编辑器可能会试图“贴心”地为你的脚本添加 .txt 扩展名。请确保保存的文件具有正确的扩展名。

清单 4.4 HTML 文档中的日期和时间脚本

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE HTML PUBLIC "-//W3C//DTD XHTML 1.1//EN"
 "http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Displaying Times and Dates</title>
</head>
<body>
<h1>Current Date and Time</h1>
<script type="text/javascript">
now = new Date();
localTime = now.toString();
utcTime = now.toUTCString();
document.write("<strong>Local time:</strong> " +
 localTime + "<br>");
document.write("<strong>UTC time:</strong> " + utcTime);
</script>
</body>
</html>
```

既然你有了完整的 HTML 文档，请使用 .htm 或 .html 扩展名保存它。

### 测试脚本

要测试你的脚本，只需在 Web 浏览器中加载你创建的 HTML 文档即可。如果你正确输入了脚本，浏览器应显示脚本的结果，如图 4.2 所示。（当然，你的结果不会和我的一样，但应该与你计算机时钟的设置相同。）

关于 Internet Explorer 6.0 及更高版本的说明：取决于你的安全设置，脚本可能不会执行，浏览器顶部的黄色高亮条可能会显示安全警告。在这种情况下，单击黄色条并选择“允许阻止的内容”以允许脚本运行。（这是因为默认安全设置允许在线文档中的 JavaScript，但不允许本地文件中的 JavaScript。）

### 修改脚本

虽然当前脚本确实显示当前日期和时间，但其显示效果远不如墙上或桌上的时钟吸引人。要解决这个问题，你可以使用一些额外的 JavaScript 功能和少量 HTML 来显示一个大时钟。

