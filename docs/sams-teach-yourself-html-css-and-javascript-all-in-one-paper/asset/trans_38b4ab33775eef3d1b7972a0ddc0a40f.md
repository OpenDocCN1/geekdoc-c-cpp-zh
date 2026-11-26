

首先，你定义 addhead() 函数，它将作为新的字符串方法。它接受一个数字来指定标题级别。start 和 stop 值用于存储 HTML“开始标题”和“结束标题”标签，例如 <h1> 和 </h1>。

函数定义完成后，使用 prototype 关键字将其添加为 String 对象的方法。然后你可以在任何 String 对象上，实际上任何 JavaScript 字符串上使用此方法。最后三条语句演示了这一点，它们将带引号的文本字符串显示为 1 级、2 级和 3 级标题。

现在你已创建一个用于存储名片的新对象以及一个用于打印它们的方法。作为对象、属性、函数和方法的最终演示，你将在网页中使用此对象来显示多张名片的数据。你的脚本需要包含 PrintCard 的函数定义，以及 Card 对象的函数定义。然后你将创建三张名片并在文档正文中打印它们。本示例将使用分离的 HTML 和 JavaScript 文件。清单 17.5 显示了完整的脚本。

### 清单 17.5 使用 Card 对象的示例脚本

```javascript
// define the functions
function PrintCard() {
line1 = "<strong>Name: </strong>" + this.name + "<br/>\n";
line2 = "<strong>Address: </strong>" + this.address + "<br/>\n";
line3 = "<strong>Work Phone: </strong>" + this.workphone + "<br/>\n";
line4 = "<strong>Home Phone: </strong>" + this.homephone + "<br/>\n";
document.write(line1, line2, line3, line4);
}
function Card(name, address, work, home) {
this.name = name;
this.address = address;
this.workphone = work;
this.homephone = home;
this.PrintCard = PrintCard;
}
// Create the objects
sue = new Card("Sue Suthers", "123 Elm Street", "555-1234", "555-9876");
phred = new Card("Phred Madsen", "233 Oak Lane", "555-2222", "555-4444");
henry = new Card("Henry Tillman", "233 Walnut Circle", "555-1299",
"555-1344");
// And print them
sue.PrintCard();
phred.PrintCard();
henry.PrintCard();
```

请注意，PrintCard() 函数已稍作修改，以便配合粗体标题显示效果更佳。要使用此脚本，请将其保存为 cardtest.js。接下来，你需要将脚本包含在一个简单的 HTML 文档中。清单 17.6 显示了本示例的 HTML 文档。

### 清单 17.6 Card 对象示例的 HTML 文件

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
 "http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">

<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>JavaScript Business Cards</title>
</head>
<body>
<h1>JavaScript Business Cards</h1>
<p><script begins here.</p>
<script type="text/javascript" src="cardtest.js"></script>
<p>End of script.</p>
</body>
</html>
```

要测试脚本，请将 HTML 文档保存与你之前创建的 cardtest.js 文件在同一目录中，然后在浏览器中加载该 HTML 文档。本示例在浏览器中的显示如图 17.2 所示。

![](img/3870a92c21cd6c467f898ec70773caaf_367_0.png)

## 在对象中存储数据（续）

### 图 17.2 显示名片示例的输出。

### 注意

> 此示例并非非常复杂的数据库，因为你必须在 HTML 文档中包含每个人的数据。但是，这样的对象可以用于存储从数据库服务器检索到的包含数千条记录的数据库记录。

## 使用 Math 对象

Math 对象是一个内置的 JavaScript 对象，包含数学常量和函数。你不需要创建 Math 对象；它在任何 JavaScript 程序中都会自动存在。Math 对象的属性代表数学常量，其方法是数学函数。

### 四舍五入和截断

Math 对象中最有用的三种方法可让你向上或向下舍入小数值：

- Math.ceil() 将数字向上舍入到下一个整数。
- Math.floor() 将数字向下舍入到下一个整数。
- Math.round() 将数字四舍五入到最接近的整数。

这些方法都将要舍入的数字作为其唯一参数。你可能会注意到缺少一件事：舍入到小数位的功能，例如美元金额。幸运的是，你可以轻松模拟此功能。以下是一个将数字舍入到两位小数的简单函数：

```javascript
function round(num) {
return Math.round(num * 100) / 100;
}
```

此函数将值乘以 100 以移动小数点，然后将数字四舍五入到最接近的整数。最后，将值除以 100 以将小数点恢复到其原始位置。

### 生成随机数

Math 对象中最常用的方法之一是 Math.random() 方法，它生成一个随机数。此方法不需要任何参数。它返回的数字是零和一之间的随机小数。

你通常需要一个介于 1 和某个值之间的随机数。你可以使用通用随机数函数来实现这一点。以下是一个生成介于 1 和你传入的参数之间随机数的函数：

```javascript
function rand(num) {
return Math.floor(Math.random() * num) + 1;
}
```

此函数将随机数乘以 num 参数中指定的值，然后使用 Math.floor() 方法将其转换为介于 1 和该数字之间的整数。

### 其他 Math 函数

Math 对象包含除你在此处查看的函数之外的许多函数。例如，Math.sin() 和 Math.cos() 计算正弦和余弦。Math 对象还包含各种数学常量的属性，例如 Math.PI。

### 使用 Math 函数

Math.random 方法生成 0 到 1 之间的随机数。然而，计算机很难生成真正的随机数。（人类也很难做到这一点——这就是为什么发明了骰子。）

当今的计算机在生成随机数方面表现相当不错，但 JavaScript 的 Math.random() 函数究竟有多好？测试它的一种方法是生成许多随机数并计算它们的平均值。

理论上，平均值应该接近 0.5，即 0 和 1 之间的中点。你生成的随机值越多，平均值应该越接近这个中间值。

作为使用 Math 对象方法的示例，你可以创建一个脚本来测试 JavaScript 的随机数函数。为此，你将生成 5,000 个随机数并计算它们的平均值。

此示例将使用循环，你将在下一章中了解更多有关循环的内容。但这是一个足够简单的示例，你应该能够跟上。在此示例中，循环将生成随机数。你会对 JavaScript 执行此操作的速度感到惊讶。

要开始你的脚本，你将初始化一个名为 total 的变量。此变量将存储所有随机值的运行总计，因此它必须从 0 开始很重要：

```javascript
total = 0;
```

接下来，开始一个将执行 5,000 次的循环。使用 for 循环，因为你希望它执行固定次数：

```javascript
for (i=1; i<=5000; i++) {
```

在循环中，你需要创建一个随机数并将其值添加到 total。以下是执行此操作并继续下一次迭代的语句：

### 注意

前面代码中的 % 符号是取模运算符，它给出一个数除以另一个数后的余数。此处用于查找 1,000 的整数倍。

```javascript
num = Math.random();
total += num;
}
```

取决于你计算机的速度，生成这 5,000 个随机数可能需要几秒钟。为了确保有事情在发生，脚本将在每 1,000 个数字后显示一条状态消息：

```javascript
if (i % 1000 == 0) {
document.write("Generated " + i + " numbers...<br/>");
}
```

脚本的最后部分将通过将 total 除以 5,000 来计算平均值。你的脚本还可以将平均值舍入到三位小数：

```javascript
average = total / 5000;
average = Math.round(average * 1000) / 1000;
document.write("<h2>Average of 5000 numbers: " + average + "</h2>");
```

要测试此脚本并查看这些数字有多随机，请将完整脚本与 HTML 文档和 <script> 标签结合起来。清单 17.7 显示了完整的随机数测试脚本。

### 清单 17.7 测试 JavaScript 随机数函数的脚本

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Math Example</title>
</head>
<body>
<h1>Math Example</h1>
<p>How random are JavaScript's random numbers?
Let's generate 5000 of them and find out.</p>
<script type="text/javascript">
total = 0;
for (i=1; i<=5000; i++) {
    num = Math.random();
    total += num;
    if (i % 1000 == 0) {
    document.write("Generated " + i + " numbers...<br/>");
    }
}
average = total / 5000;
average = Math.round(average * 1000) / 1000;
document.write("<h2>Average of 5000 numbers: " + average + "</h2>");
</script>
</body>
</html>
```

