

```
document.body.appendChild(console);

}
console.innerHTML += "<p>" + message + "</p>";

}
```

在这个新版本的 log() 中，代码首先检查调试元素是否已存在。如果不存在，则创建一个新的 <div> 元素并分配样式信息，以将其与页面的其余部分分开。之后，使用 innerHTML 将消息写入 <div>。结果是一个在页面上显示日志信息的小区域。这种方法在 Internet Explorer 7 及更早版本或其他不支持 JavaScript 控制台的浏览器中调试代码时可能很有用。

> 与控制台日志记录一样，页面日志记录代码应在代码用于生产环境之前删除。

## 抛出错误

如前所述，抛出错误是调试代码的绝佳方式。如果错误消息足够具体，仅仅看到报告的错误可能就足以确定错误的来源。良好错误消息的关键在于提供关于错误原因的精确细节，以便进一步调试尽可能少。请考虑以下函数：

```
function divide(num1, num2){
    return num1 / num2;
}
```

这个简单的函数用于除以两个数字，但如果两个参数中有任何一个不是数字，则会返回 NaN。简单计算在 Web 应用程序中意外返回 NaN 时经常会导致问题。在这种情况下，您可以在尝试计算之前检查每个参数的类型是否为数字。请考虑以下示例：

```
function divide(num1, num2){
    if (typeof num1 !== "number" || typeof num2 !== "number"){
        throw new Error("divide(): Both arguments must be numbers.");
    }
    return num1 / num2;
}
```

在这里，如果两个参数中有任何一个不是数字，则会抛出错误。错误消息提供了函数名称和错误的精确原因。当浏览器报告此错误消息时，它会立即为您提供一个开始查找问题的位置以及问题的基本摘要。这比处理不明确的浏览器错误消息要容易得多。

在大型应用程序中，通常使用 `assert()` 函数抛出自定义错误。此类函数接受一个应为真的条件，如果条件为假，则抛出错误。以下是一个非常基本的 `assert()` 函数：

![](img/aa3758c8bb399783ef1ddf650540c2c3_676_0.png)

```
function assert(condition, message) {
  if (!condition())
    throw new Error(message);
}
```

`assert()` 函数可以替代函数中的多个 `if` 语句，并且可以是错误日志记录的良好位置。此函数的用法如下：

```
function divide(num1, num2){
  assert(typeof num1 == "number" && typeof num2 == "number",
    "Divide(): Both arguments must be numbers.");
  return num1 / num2;
}
```

使用 `assert()` 函数可以减少抛出自定义错误所需的代码量，并与前一个示例相比使代码更易读。

## 常见 Internet Explorer 错误

Internet Explorer 传统上一直是调试 JavaScript 错误最困难的浏览器之一。该浏览器的错误消息通常简短且令人困惑，几乎没有或没有上下文。由于 Internet Explorer 是最流行的 Web 浏览器，其错误往往会得到最多关注。以下部分提供了可能发生的常见且难以调试的 JavaScript 错误列表。

## 操作中止

Internet Explorer 8 之前的版本可能拥有所有浏览器中最令人困惑、烦人且难以调试的错误之一：操作中止错误。当页面尚未完全加载的部分被修改时，就会发生操作中止错误。结果是一个显示“操作中止”的模态对话框。单击确定按钮时，整个网页会被卸载并替换为空白屏幕，使调试变得非常困难。以下示例页面会导致操作中止错误：

```
<!DOCTYPE html>
<html>
<head>
<title>Operation Aborted Example</title>
</head>
<body>
<p>The following code should cause an Operation Aborted error in IE versions
prior to 8.</p>
<div>
<script type="text/javascript">
document.body.appendChild(document.createElement('div'));
</script>
</div>
</body>
</html>
```

此示例中的问题是，JavaScript 代码试图在 `document.body` 完全加载之前对其进行修改，且 `<script>` 元素不是 `<body>` 元素的直接子元素。更具体地说，每当 `<script>` 节点包含在某个元素中，并且 JavaScript 代码尝试使用 `appendChild()`、`innerHTML` 或任何其他假设元素已完全加载的 DOM 方法来修改该元素的父元素或祖先元素时，都会发生此错误。

您可以通过在尝试操作元素之前等待其完全加载，或者使用不同的操作方法来绕过此问题。例如，将覆盖层添加到 `document.body` 以使其在页面上绝对定位是非常常见的。这些额外元素通常通过 `appendChild()` 添加，但可以轻松更改为使用 `insertBefore()`。前一个示例可以通过更改一行来重写，以避免操作中止错误，如下所示：

![](img/aa3758c8bb399783ef1ddf650540c2c3_677_0.png)

```
<!DOCTYPE html>
<html>
<head>
<title>Operation Aborted Example</title>
</head>
<body>
<p>The following code should not cause an Operation Aborted error in IE
versions prior to 8.</p>
<div>
<script type="text/javascript">
document.body.insertBefore(document.createElement('div'),
document.body.firstChild);
</script>
</div>
</body>
</html>
```

在此示例中，新的 `<div>` 元素被添加到 `document.body` 的开头而不是末尾。这不会导致错误，因为在脚本运行时，完成操作所需的所有信息都可用。

另一种选择是将 `<script>` 元素移动为 `<body>` 的直接子元素。请考虑以下示例：

![](img/aa3758c8bb399783ef1ddf650540c2c3_678_0.png)

```
<!DOCTYPE html>
<html>
<head>
<title>Operation Aborted Example</title>
</head>
<body>
<!--The following code should not cause an Operation Aborted error in IE
versions prior to 8.</p>-->
</div>
<script type="text/javascript">
    document.body.appendChild(document.createElement("div"));
</script>
</body>
</html>
```

OperationAbortedExample03.htm

在这里，操作中止错误不会发生，因为脚本修改的是其直接父元素而不是祖先元素。

Internet Explorer 8 及更高版本不再抛出操作中止错误，而是抛出带有以下消息的常规 JavaScript 错误：

> HTML 分析错误：在子元素关闭之前无法修改父容器元素 (KB927917)。

尽管浏览器的反应不同，但问题的解决方案是相同的。

## 无效字符

JavaScript 文件的语法必须由特定字符组成。当在 JavaScript 文件中检测到无效字符时，IE 会抛出“无效字符”错误。无效字符是指未定义为 JavaScript 语法一部分的任何字符。例如，有一个字符看起来像减号，但由 Unicode 值 8211 (\u2013) 表示。此字符不能用作常规减号（ASCII 代码 45）的替代，因为它不是 JavaScript 语法的一部分。此特殊字符通常会自动插入 Microsoft Word 文档中，因此如果您将在 Word 中编写的代码复制到文本编辑器，然后在 Internet Explorer 中运行，将会收到非法字符错误。其他浏览器的反应类似。Firefox 抛出“非法字符”错误，Safari 报告语法错误，Opera 报告 ReferenceError，因为它将该字符解释为未定义的标识符。

## 成员未找到

如前所述，Internet Explorer 中的所有 DOM 对象都实现为 COM 对象，而不是原生 JavaScript。这在涉及

