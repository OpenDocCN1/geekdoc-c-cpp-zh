

## fromCharCode() 方法

String 构造函数上有一个方法：fromCharCode()。这个方法的作用是接受一个或多个字符编码，并将它们转换为字符串。本质上，这是 charCodeAt() 实例方法的逆操作。请看这个示例：

![](img/aa3758c8bb399783ef1ddf650540c2c3_202_0.png)

```
alert(String.fromCharCode(104, 101, 108, 108, 111)); //"hello"
```

StringTypeFromCharCodeExample01.htm

在这段代码中，fromCharCode() 是对单词 "hello" 中字母的一系列字符编码进行调用的。

## HTML 方法

Web 浏览器厂商很早就认识到需要使用 JavaScript 动态格式化 HTML。因此，他们扩展了规范，包含几个专门用于辅助常见 HTML 格式化任务的方法。下表列出了这些 HTML 方法。但是请注意，通常这些方法不会被使用，因为它们倾向于创建非语义化的标记。

| 方法 | 输出 |
| :--- | :--- |
| anchor(name) | <a name="*name*">string</a> |
| big() | <big>string</big> |
| bold() | <b>string</b> |
| fixed() | <tt>string</tt> |
| fontcolor(color) | <font color="*color*">string</font> |
| fontsize(size) | <font size="*size*">string</font> |
| italics() | <i>string</i> |
| link(url) | <a href="*url*">string</a> |
| small() | <small>string</small> |
| strike() | <strike>string</strike> |
| sub() | <sub>string</sub> |
| sup() | <sup>string</sup> |

## 单例内置对象

ECMA-262 将内置对象定义为“由 ECMAScript 实现提供、独立于主机环境、在 ECMAScript 程序执行开始时即存在的任何对象”。这意味着开发者不需要显式实例化内置对象；它已经被实例化了。你已经了解了大多数内置对象，例如 Object、Array 和 String。ECMA-262 定义了两个单例内置对象：Global 和 Math。

### 全局对象

全局对象在 ECMAScript 中是最独特的，因为它不能显式访问。ECMA-262 将全局对象指定为一种“兜底”对象，用于容纳那些没有所属对象的属性和方法。事实上，并不存在全局变量或全局函数这一说法；所有在全局定义的变量和函数都会成为全局对象的属性。本书前面介绍过的函数，例如 isNaN()、isFinite()、parseInt() 和 parseFloat()，实际上都是全局对象的方法。除此之外，全局对象上还有其他几个可用方法。

### URI 编码方法

encodeURI() 和 encodeURIComponent() 方法用于对将要传递给浏览器的 URI（统一资源标识符）进行编码。为了有效，URI 不能包含某些字符，例如空格。URI 编码方法对 URI 进行编码，以便浏览器仍能接受和理解它们，并用特殊的 UTF-8 编码替换所有无效字符。

encodeURI() 方法旨在对整个 URI 进行操作（例如 www.wrox.com/illegal value.htm），而 encodeURIComponent() 方法旨在仅对 URI 的一个片段进行操作（例如前面 URI 中的 illegal value.htm）。这两个方法的主要区别在于，encodeURI() 不会对作为 URI 一部分的特殊字符进行编码，例如冒号、正斜杠、问号和井号，而 encodeURIComponent() 会对其发现的每个非标准字符进行编码。请看这个示例：

```
var uri = "http://www.wrox.com/illegal value.htm#start";
/* "http://www.wrox.com/illegal%20value.htm#start"
alert(encodeURI(uri));
//"http%3A%2F%2Fwww.wrox.com%2Fillegal%20value.htm%23start"
alert(encodeURIComponent(uri));
```

GlobalObjectURIEncodingExample01.htm

在这里，使用 encodeURI() 除了将空格替换为 %20 之外，保持了值的完整性。encodeURIComponent() 方法将所有非字母数字字符替换为其编码等价物。这就是为什么 encodeURI() 可以用于完整的 URI，而 encodeURIComponent() 只能用于附加到现有 URI 末尾的字符串。

> 通常情况下，你会比 encodeURI() 更频繁地使用 encodeURIComponent()，因为将查询字符串参数与基础 URI 分开编码更为常见。

encodeURI() 和 encodeURIComponent() 的两个对应方法是 decodeURI() 和 decodeURIComponent()。decodeURI() 方法仅解码由 encodeURI() 替换的字符。例如，%20 会被替换为空格，但 %23 不会被替换，因为它代表井号（#），而 encodeURI() 不会替换它。同样，decodeURIComponent() 解码由 encodeURIComponent() 编码的所有字符，基本上意味着它解码所有特殊值。请看这个示例：

```
var uri = "http%3A%2F%2Fwww.wrox.com%2Fillegal%20value.htm%23start";
//http%3A%2F%2Fwww.wrox.com%2Fillegal value.htm%23start
alert(decodeURI(uri));
//http://www.wrox.com/illegal value.htm#start
alert(decodeURIComponent(uri));
```

在这里，uri 变量包含一个使用 encodeURIComponent() 编码的字符串。第一个输出值是 decodeURI() 的结果，它仅将 %20 替换为空格。第二个值是 decodeURIComponent() 的输出，它替换所有特殊字符并输出一个没有转义的字符串。（这个字符串不是一个有效的 URL。）

> URI 方法 encodeURI()、encodeURIComponent()、decodeURI() 和 decodeURIComponent() 取代了 escape() 和 unescape() 方法，后两者在 ECMA-262 第三版中已被弃用。URI 方法始终更可取，因为它们对所有 Unicode 字符进行编码，而原始方法只能正确编码 ASCII 字符。在生产代码中避免使用 escape() 和 unescape()。

### eval() 方法

最后一个方法或许是整个 ECMAScript 语言中最强大的：eval() 方法。这个方法的工作方式类似于一个完整的 ECMAScript 解释器，接受一个参数，即要执行的 ECMAScript（或 JavaScript）字符串。请看示例：

```
eval("alert('hi')");
```

这一行在功能上等同于以下内容：

```
alert("hi");
```

当解释器发现 eval() 调用时，它会将参数解释为实际的 ECMAScript 语句，然后将其插入到位置。由 eval() 执行的代码被视为调用所在的执行上下文的一部分，并且执行的代码与该上下文具有相同的作用域链。这意味着在包含上下文中定义的变量可以在 eval() 调用内部引用，例如在这个示例中：

```
var msg = "hello world";
eval("alert(msg)");    //"hello world"
```

在这里，变量 msg 在 eval() 调用的上下文之外定义，但对 alert() 的调用仍然显示文本 "hello world"，因为第二行被替换为一行真实的代码。同样，你可以在 eval() 调用内部定义函数或变量，以便外部代码引用，如下所示：

```
eval("function sayHi() { alert('hi'); }");
sayHi();
```

在这里，sayHi() 函数在 eval() 调用内部定义。因为该调用被替换为实际函数，所以可以在下一行调用 sayHi()。变量也是同样的原理：

```
eval("var msg = 'hello world';");
alert(msg); //"hello world"
```

在 eval() 内部创建的任何变量或函数都不会被提升，因为在解析代码时它们包含在字符串中。它们仅在 eval() 执行时创建。

在严格模式下，在 eval() 内部创建的变量和函数在外部不可访问，因此最后两个示例会导致错误。此外，在严格模式下，给 eval 赋值会导致错误：

```
"use strict";
eval = "hi"; //causes error
```

> 解释代码字符串的能力非常强大，但也非常危险。使用 eval() 时要格外小心，尤其是在将用户输入的数据传递给它时。恶意用户可能会插入可能危及你网站或应用程序安全的值。（这被称为代码注入。）

### 全局对象属性

全局对象有许多属性，其中一些在本书中已经提到过。特殊值 undefined、NaN 和 Infinity 都是全局对象的属性。此外，所有原生引用类型构造函数，例如 Object 和 Function，都是全局对象的属性。下表列出了所有属性。

| 属性 | 描述 |
| :--- | :--- |
| undefined | 特殊值 undefined |
| NaN | 特殊值 NaN |
| Infinity | 特殊值 Infinity |

