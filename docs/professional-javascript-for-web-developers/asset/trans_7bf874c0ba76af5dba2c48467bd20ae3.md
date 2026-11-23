

传入进制可以极大地改变转换的结果。请参考以下内容：

```
var num1 = parseInt("10", 2);    //2 - parsed as binary
var num2 = parseInt("10", 8);    //8 - parsed as octal
var num3 = parseInt("10", 10);   //10 - parsed as decimal
var num4 = parseInt("10", 16);   //16 - parsed as hexadecimal
```

因为省略进制会让 parseInt() 自行决定如何解释输入，因此建议始终包含进制以避免错误。

> 大多数情况下你会解析十进制数字，因此最好始终将 10 作为第二个参数。

parseFloat() 函数的工作方式与 parseInt() 类似，从位置 0 开始逐个字符检查。它还会继续解析字符串，直到到达字符串末尾或遇到浮点数中无效的字符。这意味着小数点第一次出现时是有效的，但第二个小数点无效，其余字符串将被忽略，导致 "22.34.5" 被转换为 22.34。

parseFloat() 的另一个区别是，初始零始终被忽略。此函数将识别前面讨论过的任何浮点格式，以及十进制格式（前导零始终被忽略）。十六进制数始终变为 0。因为 parseFloat() 仅解析十进制值，所以没有进制模式。最后注意：如果字符串表示整数（没有小数点或小数点后只有零），parseFloat() 返回整数。以下是一些示例：

```
var num1 = parseFloat("1234blue");   //1234 - integer
var num2 = parseFloat("0xA");        //0
var num3 = parseFloat("22.5");       //22.5
var num4 = parseFloat("22.34.5");    //22.34
var num5 = parseFloat("0908.5");     //908.5
var num6 = parseFloat("3.125e7");    //31250000
```

## 字符串类型

String 数据类型表示零个或多个 16 位 Unicode 字符的序列。字符串可以用双引号 (") 或单引号 (') 分隔，因此以下两种写法都是合法的：

```
var firstName = "Nicholas";
var lastName = 'Zakas';
```

与 PHP 不同（在 PHP 中，使用双引号或单引号会改变字符串的解释方式），ECMAScript 中这两种语法没有区别。使用双引号的字符串与使用单引号的字符串完全相同。但是请注意，以双引号开头的字符串必须以双引号结尾，以单引号开头的字符串必须以单引号结尾。例如，以下内容会导致语法错误：

```
var firstName = 'Nicholas'; //syntax error - quotes must match
```

## 字符常量

String 数据类型包含多个字符常量，用于表示不可打印或其他有用的字符，如下表所示：

| 字符常量 | 含义 |
| :--- | :--- |
| \n | 换行 |
| \t | 制表符 |
| \b | 退格 |
| \r | 回车 |
| \f | 换页 |
| \\ | 反斜杠 (\) |
| \' | 单引号 (') — 当字符串由单引号分隔时使用。示例：'He said, \'hey.\'.' |
| \" | 双引号 (") — 当字符串由双引号分隔时使用。示例："He said, \"hey.\"." |
| \xnn | 由十六进制代码 nn 表示的字符（其中 n 是十六进制数字 0-F）。示例：\x41 等效于 "A"。 |
| \unnnn | 由十六进制代码 nnnn 表示的 Unicode 字符（其中 n 是十六进制数字 0-F）。示例：\u03a3 等效于希腊字符 Σ。 |

这些字符常量可以包含在字符串的任何位置，并会被解释为单个字符，如下所示：

```
var text = "This is the letter sigma: \u03a3";
```

在此示例中，变量 text 的长度为 28 个字符，尽管转义序列长 6 个字符。整个转义序列表示一个字符，因此按此计算。

可以使用 length 属性返回任何字符串的长度，如下所示：

```
alert(text.length); //outputs 28
```

此属性返回字符串中 16 位字符的数量。如果字符串包含双字节字符，length 属性可能无法准确返回字符串中的字符数量。

## 字符串的特性

在 ECMAScript 中，字符串是不可变的，这意味着一旦创建，其值就无法更改。要更改变量中保存的字符串，必须销毁原始字符串，并用包含新值的另一个字符串填充该变量，如下所示：

```
var lang = "Java";
lang = lang + "Script";
```

此处，变量 lang 被定义为包含字符串 "Java"。在下一行，lang 被重新定义为将 "Java" 与 "Script" 组合，使其值变为 "JavaScript"。此过程通过创建一个足够容纳 10 个字符的新字符串，然后用 "Java" 和 "Script" 填充该字符串来实现。该过程的最后一步是销毁原始字符串 "Java" 和字符串 "Script"，因为它们已不再需要。所有这些都在幕后发生，这就是为什么旧版浏览器（例如 Firefox 1.0 之前的版本和 Internet Explorer 6.0）的字符串连接非常缓慢。这些低效问题已在这些浏览器的后续版本中得到解决。

## 转换为字符串

将值转换为字符串有两种方法。第一种是使用几乎每个值都具有的 toString() 方法。（此方法的特性在第 5 章中讨论。）此方法的唯一任务是返回值的字符串等效项。请参考此示例：

![](img/aa3758c8bb399783ef1ddf650540c2c3_84_0.png)

```
var age = 11;
var ageAsString = age.toString(); // the string "11"
var found = true;
var foundAsString = found.toString(); // the string "true"
```

toString() 方法可用于数字、布尔值、对象和字符串值。（是的，每个字符串都有一个 toString() 方法，它只返回其自身的副本。）如果值为 null 或 undefined，则此方法不可用。

在大多数情况下，toString() 没有任何参数。但是，当用于数字值时，toString() 实际上接受一个参数：用于输出数字的进制。默认情况下，toString() 始终返回表示十进制数字的字符串，但通过传入进制，toString() 可以将值输出为二进制、八进制、十六进制或任何其他有效进制，如本示例所示：

```
var num = 10;
alert(num.toString()); // "10"
alert(num.toString(2)); // "1010"
alert(num.toString(8)); // "12"
alert(num.toString(10)); // "10"
alert(num.toString(16)); // "a"
```

此示例显示在提供进制时，toString() 对数字的输出如何变化。值 10 可以输出为多种数字格式。请注意，默认情况（无参数）与提供进制 10 相同。

如果不确定值是否不是 null 或 undefined，可以使用 String() 强制转换函数，它始终返回字符串，无论值的类型如何。String() 函数遵循以下规则：

- 如果值具有 toString() 方法，则将其调用（无参数）并返回结果。
- 如果值为 null，则返回 "null"。
- 如果值为 undefined，则返回 "undefined"。

请参考以下内容：

![](img/aa3758c8bb399783ef1ddf650540c2c3_85_0.png)

```
var value1 = 10;
var value2 = true;
var value3 = null;
var value4;

alert(String(value1)); //"10"
alert(String(value2)); //"true"
alert(String(value3)); //"null"
alert(String(value4)); //"undefined"
```

此处，四个值被转换为字符串：一个数字、一个布尔值、null 和 undefined。数字和布尔值的结果与调用 toString() 相同。因为 "null" 和 "undefined" 上不可用 toString()，String() 方法只是为这些值返回文本。

> 你也可以通过使用加号运算符（在本章后面的“运算符”部分讨论）向该值添加空字符串 ("") 来将值转换为字符串。

## 对象类型

ECMAScript 中的对象最初是数据和功能的非特定组。对象通过使用 new 运算符后跟要创建的对象类型名称来创建。开发人员通过创建 Object 类型的实例并向其添加属性和/或方法来创建自己的对象，如下所示：

```
var o = new Object();
```

