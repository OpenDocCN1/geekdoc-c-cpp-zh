

表 4.8 String 实例继承的一些方法

| 方法 | 描述 |
| :--- | :--- |
| charAt(Number) | 返回由该字符串中位置（从 0 开始）为 Number 的单个字符组成的字符串。 |
| concat(String) | 返回将此字符串与 String 参数连接后的结果。 |
| indexOf(String, Number) | 返回 String 在此字符串中从位置 Number 开始首次出现的位置，如果不存在则返回 -1。 |
| replace(String, String) | 返回将此字符串中第一个 String 出现替换为第二个 String 后得到的字符串。 |
| slice(Number, Number) | 返回此字符串的子字符串，起始位置由第一个 Number 指定，结束位置在第二个 Number 指定的位置之前一个字符。 |
| toLowerCase() | 返回将此字符串中每个具有 Unicode 标准小写等价字符的字符替换为该字符后的字符串。 |
| toUpperCase() | 返回将此字符串中每个具有 Unicode 标准大写等价字符的字符替换为该字符后的字符串。 |

将输出 5.63e+0。最后，

```
// WrappedNumber.js (part 5)
window.alert(wrappedNumber.toString(2));
```

输出 101.101，即 5.625 的二进制（基数 2）表示。此方法可用于以任何标准数基输出数字，包括基数 8（八进制）和基数 16（十六进制）。

Number 对象本身还提供属性 Number.MIN_VALUE 和 Number.MAX_VALUE，它们包含 JavaScript 中可表示的最小和最大（绝对值）数字。

每个 String 实例都有一个名为 length 的属性，它是一个 Number 值，表示内部字符串值中的字符数。此外，String 实例继承了许多方法，包括表 4.8 中所示的方法。请注意，这些方法都不会更改调用它们的 String 实例的值。相反，它们返回一个以实例的底层 String 值作为输入的值。

最后，JavaScript 的自动类型转换允许您直接将 String 和 Number 的继承方法应用于分别为 String 和 Number 类型的原始值。例如，以下是语法合法的 JavaScript，将输出 Str：

```
// slicestring.js
var primitiveString = "a String value";
window.alert(primitiveString.slice(2,5));
```

当脚本引擎遇到此代码时，它会自动将 primitiveString 中包含的 String 值包装在一个 String 对象实例中，因为 String 值被用在需要 Object 值的地方（在点之前）。因此，给定的代码是以下内容的简写：

```
// slicestring.js (part 2)
window.alert(new String(primitiveString).slice(2,5));
```

事实上，您甚至可以将字符串字面量作为调用 String 方法的“对象”：

```
// slicestring.js (part 3)
window.alert("A String value".slice(2,5));
```

## 4.12.3 Date

表达式

```
new Date()
```

返回表示宿主机器上当前日期和时间的内置 Date 对象的实例（当在浏览器中运行 JavaScript 时，即运行浏览器的机器）。Date 实例可用于多种目的。一种常见用途是生成表示用户时区中当前日期和时间的字符串；然后可以在浏览器中显示此字符串（使用第 5 章讨论的技术），使网页看起来新鲜。继承的 toLocaleString() 方法在 Date 实例上调用时，将根据用户位置（由浏览器设置确定）使用的惯例返回格式化的日期/时间字符串。或者，可以使用 toLocaleDateString() 和 toLocaleTimeString() 分别仅获取日期或时间。其他方法允许您提取年、月、月内或周内的日、时等。有关继承方法的完整列表，请参阅 ECMAScript 参考 [ECMA-262] 的第 15.9.5 节。

Date 实例的另一种用途是确定两个事件之间经过了多少时间。例如，请考虑以下 JavaScript 代码：

```
// ElapsedTime.js
var startTime = new Date();
// Perform processing
...
var endTime = new Date();
window.alert("Processing required " +
(endTime - startTime)/1000 +
" seconds.");
```

请回顾，当 JavaScript 尝试执行涉及 Object 值（例如 Date 实例）的算术运算时，它首先通过对每个对象调用 valueOf() 将对象转换为 Number 值。Date 实例继承的 valueOf() 方法返回一个整数，表示实例所表示的日期和时间与某个固定日期和时间（1970 年 1 月 1 日午夜通用协调时（UTC））之间经过的毫秒数。因此，两个 Date 实例的差值给出了从第一个实例所表示的日期和时间到第二个实例的日期和时间之间经过的毫秒数。将此差值除以 1000 即可得到以秒为单位的经过时间。

同样，如果 date1 和 date2 是 Date 实例，则以下代码仅在 date1 表示的日期和时间早于 date2 表示的日期和时间时，才会执行 if 语句控制的块语句：

```
if (date1 < date2) { ... }
```

鉴于前面的讨论，您应该明白这段代码为什么有效。值得注意的是，在 Java 中比较日期需要调用方法。因此，这段代码再次说明了由于使用了自动类型转换，JavaScript 代码可以多么直观。

## 4.12.4 Math

Math 对象类似于全局对象，您不从中构造实例，而是直接在其上调用方法。例如，要执行平方根运算，可以使用诸如下面的表达式：

```
Math.sqrt(15.3)
```

此对象的所有方法都列在表 4.9 中。除了这些方法之外，Math 还有几个 Number 类型的属性，包括 E 和 PI，它们分别表示自然对数的底数和圆周率（圆周长与直径之比）。

表 4.9 Math 内置对象的方法

| 方法 | 返回值 |
| :--- | :--- |
| abs(Number) | Number 的绝对值 |
| acos(Number) | Number 的反余弦（视为弧度） |
| asin(Number) | Number 的反正弦 |
| atan(Number) | Number 的反正切（范围 -Math.PI/2 到 Math.PI/2） |
| atan2(Number, Number) | 第一个 Number 除以第二个 Number 的反正切（范围 -Math.PI 到 Math.PI） |
| ceil(Number) | 不大于 Number 的最小整数 |
| cos(Number) | Number 的余弦（以弧度为单位） |
| exp(Number) | Math.E 的 Number 次幂 |
| floor(Number) | 不小于 Number 的最大整数 |
| log(Number) | Number 的自然对数 |
| max(Number, Number, ...) | 给定值中的最大值 |
| min(Number, Number, ...) | 给定值中的最小值 |
| pow(Number, Number) | 第一个 Number 的第二个 Number 次幂 |
| random() | 范围 0 到 1 之间的伪随机浮点数 |
| round(Number) | 最接近 Number 的整数值 |
| sin(Number) | Number 的正弦 |
| sqrt(Number) | Number 的平方根 |
| tan(Number) | Number 的正切 |

## 4.12.5 RegExp

JavaScript 通过内置 RegExp 对象的实例提供正则表达式功能。正则表达式是表示一组字符串的一种方式。正则表达式经常用于测试 HTML 表单中输入的字符串是否具有特定格式，或者，在正则表达式术语中，是否属于具有正确格式的字符串集合。

作为一个简单示例，由恰好三个数字组成的字符串集合（例如，可能表示电话号码中有效区号的集合）可以由 JavaScript 正则表达式表示：

```
\d\d\d
```

在 JavaScript 正则表达式中，字符串 \d 表示 0 到 9 的数字字符集合。如所示将此字符串与自身连接三次，表示所有可能的三个连续数字字符串的集合。

我们可以按如下方式使用此正则表达式来测试名为 areaCode 的变量中包含的 String 值是否由恰好三个数字组成：

```
var acTest = new RegExp("^\\d\\d\\d$");
if (!acTest.test(areaCode)) {
    window.alert(areaCode + " is not a valid area code.");
}
```

（我们很快就会明白为什么此正则表达式与前一个看起来不完全一样。）

RegExp 实例的 test() 方法在其 String 参数是实例正则表达式所表示的字符串集合的成员时返回 true，否则返回 false。在此示例中，如果 areaCode 不在有效区号集合中，我们希望输出一条消息，因此在 if 语句的条件中对 test() 返回的值取反。

传递给 RegExp() 构造函数的字符串参数与前面给出的正则表达式之间存在几个区别。首先，字符串中有更多的反斜杠字符（\\）。这是因为，在 String 字面量中，反斜杠字符通常用于开始转义码以表示某些 Unicode 字符（第 4.8 节）。但在正则表达式中，反斜杠用于表示，不是 Unicode 字符，而是较大正则表达式中的特殊子表达式。因此，当反斜杠作为正则表达式的一部分出现在 String 字面量中时，必须通过在其前面加上另一个反斜杠来对其进行转义。

另一个区别是传递给 RegExp() 的字符串参数以插入符号（^）开头并以美元符号（$）结尾。这是必要的，因为 JavaScript 解释传递给 RegExp() 的参数的方式。具体来说，虽然正则表达式 \d\d\d 表示由三个连续数字组成的字符串，但当它传递给 RegExp() 时，被视为表示包含三个连续数字的所有字符串。插入符号和美元符号字符可用于覆盖此 RegExp() 解释。

