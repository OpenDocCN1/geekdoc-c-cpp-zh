

```
LISTING 17.1 Continued
<title>Functions</title>
<script type="text/javascript">
function Greet(who) {
    alert("Greetings, " + who);
}
</script>
</head>
<body>
<p>This is the body of the page.</p>
</body>
</html>
```

## 调用函数

你现在已经定义了一个函数，并将其放置在 HTML 文档中。但是，如果你将清单 17.1 加载到浏览器中，你会发现它完全没有任何反应。这是因为函数已被定义——准备好使用——但我们尚未使用它。

使用函数被称为调用函数。要调用函数，请在脚本中使用函数名作为语句。你需要包含括号以及函数参数的值。例如，下面是一条调用 Greet 函数的语句：

```
Greet('Fred');
```

这告诉 JavaScript 解释器将控制权转移到 Greet 函数中的第一条语句。它还将参数 "Fred" 传递给函数。这个值将被分配给函数内部的 who 变量。

## 清单 17.2 完整的函数示例

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Functions</title>
<script type="text/javascript">
function Greet(who) {
```

> 提示
> 函数可以有多个参数。要定义带有多个参数的函数，请为每个参数列出一个变量名，并用逗号分隔。要调用函数，请为每个参数指定用逗号分隔的值。

## 清单 17.2 续

```
alert("Greetings, " + who);
}
</script>
</head>
<body>
<h1>Function Example</h1>
<script type="text/javascript">
//Prepare to be greeted twice.
Greet("Fred");
Greet("Ethel");
</script>
</body>
</html>
```

此清单在页面主体中包含第二组 `<script>` 标签。第二个脚本包含对 Greet 函数的两个函数调用，每个调用使用不同的名称。

现在你有了一个实际能做点事情的脚本，尝试将其加载到浏览器中。你应该会看到类似图 17.1 的内容，该图显示了问候脚本在浏览器中初始加载时的情形。

图 17.1 问候示例的输出。

![](img/dc3540d1870e97001a88e6a215b15714_358_0.png)

> 注意
> 注意，直到你按下第一个警告框上的确定按钮后，第二个警告消息才会显示。这是因为在显示警告框期间，JavaScript 处理会暂停。

## 返回值

你刚刚创建的函数向用户显示一条消息，但函数也可以向调用它们的脚本返回一个值。这使你能够使用函数来计算值。例如，你可以创建一个对四个数字求平均值的函数。

你的函数应以 function 关键字、函数名以及它接受的参数开头。我们将使用变量名 a、b、c 和 d 来表示要平均的四个数字。以下是函数的第一行：

```
function Average(a,b,c,d) {
```

接下来，函数需要计算四个参数的平均值。你可以通过将它们相加，然后除以参数的数量（在此例中为 4）来计算。因此，以下是函数的下一行：

```
result = (a + b + c + d) / 4;
```

此语句创建一个名为 result 的变量，并通过将四个数字相加然后除以 4 来计算结果。（括号是必需的，用于告诉 JavaScript 在除法之前执行加法。）

要将此结果发送回调用函数的脚本，你使用 return 关键字。以下是函数的最后部分：

```
return result;
```

```
}
```

## 清单 17.3 HTML 文档中的 Average 函数

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Function Example: Average</title>
<script type="text/javascript">
function Average(a,b,c,d) {
result = (a + b + c + d) / 4;
return result;
}
</script>
</head>
```

> 注意
> 我将左花括号 ({) 放在函数的第一行。这是一种常见的样式，但你也可以将花括号放在下一行或单独一行。

## 清单 17.3 续

```
<body>
<h1>Function Example: Average</h1>
<p>The following is the result of the function call.</p>
<script type="text/javascript">
score = Average(3,4,5,6);
document.write('The average is: ' + score);
</script>
</body>
</html>
```

> 提示
> 你也可以直接在表达式中使用函数调用。例如，你可以使用 alert 语句来显示函数 `alert(Average(1,2,3,4))` 的结果。

你可以在函数调用中使用变量，如本清单所示。此语句对数字 3、4、5 和 6 求平均值，并将结果存储在名为 score 的变量中：
`score = Average(3,4,5,6);`

## 介绍对象

在上一章中，你学习了如何使用变量在 JavaScript 中表示不同种类的数据。JavaScript 还支持对象，这是一种更复杂的变量类型，可以存储多个数据项和函数。

虽然变量在同一时间只能有一个值，但对象可以包含多个值，以及用于处理这些值的函数。这使你能够将相关的数据项和处理它们的函数分组到单个对象中。

在本章中，你将学习如何定义和使用自己的对象。你已经使用过其中一些对象，包括

- DOM 对象——允许你的脚本与网页交互。你在第 15 章“使用文档对象模型 (DOM)”中了解了这些对象。
- 内置对象——包括字符串和数组，你在第 16 章“使用 JavaScript 变量、字符串和数组”中了解了这些对象。

处理所有三种类型的对象（DOM 对象、内置对象和自定义对象）的语法相同，因此即使你最终不创建自己的对象，也应该很好地理解 JavaScript 的对象术语和语法。

## 创建对象

在上一章中，当你创建数组时，你使用了以下 JavaScript 语句：

```
scores = new Array(4);
```

new 关键字告诉 JavaScript 解释器使用一个函数——在此例中，是内置的 Array 函数——来创建对象。你将在本章后面为自定义对象创建一个函数。

## 对象属性和值

每个对象具有一个或多个属性——本质上，将存储在对象中的变量。例如，在第 15 章中，你了解到 location.href 属性可为你提供当前文档的 URL。href 属性是 DOM 中 Location 对象的属性之一。

你还使用过 String 对象的 length 属性，如上一章中的以下示例所示：

```
test = "This is a test.";
document.write(test.length);
```

与变量一样，每个对象属性都有一个值。要读取属性的值，只需在任何表达式中包含对象名和属性名，并用句点分隔，如之前的 test.length。你可以使用 = 运算更改属性的值，就像变量一样。以下示例通过更改 location.href 属性将浏览器发送到新 URL：

```
location.href="http://www.google.com/";
```

> 注意
> 对象也可以是另一个对象的属性。这被称为子对象。

## 理解方法

除了属性之外，每个对象可以具有一个或多个方法。这些是用于处理对象数据的函数。例如，以下 JavaScript 语句重新加载当前文档，如你在第 15 章中所学：

```
location.reload();
```

当你使用 reload() 时，你正在使用 location 对象的方法。与普通函数一样，方法可以在括号中接受参数，并可以返回值。

