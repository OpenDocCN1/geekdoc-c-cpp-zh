

- 如果两个操作数都是 NaN，则返回 NaN。
- 如果两个操作数都是 undefined，则返回 undefined。

与逻辑 AND 运算符一样，逻辑 OR 运算符也是短路的。在这种情况下，如果第一个操作数的求值结果为 true，则不会对第二个操作数求值。请参考以下示例：

![](img/aa3758c8bb399783ef1ddf650540c2c3_100_0.png)

```
var found = true;
var result = (found || someUndeclaredVariable); // no error
alert(result); //works
```

LogicalOrExample01.htm

与前一个示例一样，变量 someUndefinedVariable 是 undefined。但是，因为变量 found 被设置为 true，变量 someUndefinedVariable 永远不会被求值，因此输出为“true”。如果将 found 的值更改为 false，则会发生错误，如下例所示：

```
var found = false;
var result = (found || someUndeclaredVariable); //error occurs here
alert(result); //this line never executes
```

LogicalOrExample02.htm

你还可以利用此行为来避免将 null 或 undefined 值赋给变量。请参考以下内容：

```
var myObject = preferredObject || backupObject;
```

在此示例中，变量 myObject 将被赋予两个值之一。变量 preferredObject 包含在可用时首选的值，而变量 backupObject 包含在首选值不可用时的备份值。如果 preferredObject 不是 null，则将其赋给 myObject；如果它是 null，则将 backupObject 赋给 myObject。此模式在 ECMAScript 中用于变量赋值的情况非常频繁，并且贯穿于本书之中。

## 乘法运算符

ECMAScript 中有三个乘法运算符：乘法、除法和取模。这些运算符的工作方式与 Java、C 和 Perl 等语言中的对应运算符类似，但在处理非数值时也包含一些自动类型转换。如果乘法操作中的任一操作数不是数字，则会在幕后使用 Number() 强制转换函数将其转换为数字。这意味着空字符串被视为 0，布尔值 true 被视为 1。

### 乘法

乘法运算符由星号 (*) 表示，用于（正如你可能猜到的）相乘两个数字。语法与 C 相同，如下所示：

```
var result = 34 * 56;
```

但是，乘法运算符在处理特殊值时还具有以下独特行为：

- 如果操作数是数字，则执行常规算术乘法，这意味着两个正数或两个负数的乘积为正数，而符号不同的操作数乘积为负数。如果结果无法由 ECMAScript 表示，则返回 `Infinity` 或 `-Infinity`。
- 如果任一操作数是 NaN，则结果为 NaN。
- 如果 Infinity 乘以 0，则结果为 NaN。
- 如果 Infinity 乘以 0 以外的任何有限数字，则结果为 `Infinity` 或 `-Infinity`，具体取决于第二个操作数的符号。
- 如果 Infinity 乘以 Infinity，则结果为 Infinity。
- 如果任一操作数不是数字，则会在幕后使用 `Number()` 将其转换为数字，然后应用其他规则。

### 除法

除法运算符由斜杠 (/) 表示，用于用第一个操作数除以第二个操作数，如下所示：

```
var result = 66 / 11;
```

除法运算符与乘法运算符一样，对特殊值具有特殊行为。它们如下：

- 如果操作数是数字，则执行常规算术除法，这意味着两个正数或两个负数的商为正数，而符号不同的操作数的商为负数。如果结果无法在 ECMAScript 中表示，则返回 `Infinity` 或 `-Infinity`。
- 如果任一操作数是 NaN，则结果为 NaN。
- 如果 Infinity 除以 Infinity，则结果为 NaN。
- 如果零除以零，则结果为 NaN。
- 如果非零有限数字除以零，则结果为 `Infinity` 或 `-Infinity`，具体取决于第一个操作数的符号。
- 如果 Infinity 除以任何数字，则结果为 `Infinity` 或 `-Infinity`，具体取决于第二个操作数的符号。
- 如果任一操作数不是数字，则会在幕后使用 `Number()` 将其转换为数字，然后应用其他规则。

### 取模

取模（余数）运算符由百分号 (%) 表示，用法如下：

```
var result = 26 % 5; //equal to 1
```

与其他乘法运算符一样，取模运算符对特殊值的行为也不同，如下所示：

- 如果操作数是数字，则执行常规算术除法，并返回该除法的余数。
- 如果被除数是无限数且除数是有限数字，则结果为 NaN。
- 如果被除数是有限数字且除数是 0，则结果为 NaN。
- 如果 Infinity 除以 Infinity，则结果为 NaN。
- 如果被除数是有限数字且除数是无限数字，则结果为被除数。
- 如果被除数是零且除数非零，则结果为零。
- 如果任一操作数不是数字，则会在幕后使用 Number() 将其转换为数字，然后应用其他规则。

## 加法运算符

加法运算符（加法和减法）通常是编程语言中最简单的数学运算符。然而，在 ECMAScript 中，每个运算符都关联着许多特殊行为。与乘法运算符一样，不同数据类型的转换会在幕后发生。然而，对于这些运算符，规则并不那么直接。

### 加法

加法运算符 (+) 的用法正如你所期望的，如下例所示：

```
var result = 1 + 2;
```

如果两个操作数都是数字，则执行算术加法并根据以下规则返回结果：

- 如果任一操作数是 NaN，则结果为 NaN。
- 如果 Infinity 加上 Infinity，则结果为 Infinity。
- 如果 -Infinity 加上 -Infinity，则结果为 -Infinity。
- 如果 Infinity 加上 -Infinity，则结果为 NaN。
- 如果 +0 加上 +0，则结果为 +0。
- 如果 -0 加上 +0，则结果为 +0。
- 如果 -0 加上 -0，则结果为 -0。

但是，如果任一操作数是字符串，则适用以下规则：

- 如果两个操作数都是字符串，则将第二个字符串连接到第一个字符串。
- 如果只有一个操作数是字符串，则将另一个操作数转换为字符串，结果是两个字符串的连接。

如果任一操作数是对象、数字或布尔值，则会调用其 toString() 方法来获取字符串值，然后应用之前关于字符串的规则。对于 undefined 和 null，会调用 String() 函数来分别检索值 "undefined" 和 "null"。

请参考以下内容：

```
var result1 = 5 + 5;    //two numbers
alert(result1);         //10
var result2 = 5 + "5";  //a number and a string
alert(result2);         //"55"
```

AddExample01.htm

这段代码说明了加法运算符两种模式之间的区别。通常，5 + 5 等于 10（数字值），如代码的前两行所示。但是，如果将任一操作数更改为字符串 "5"，则结果变为 "55"（这是一个原始字符串值），因为第一个操作数也会被转换为 "5"。

ECMAScript 中最常见的错误之一是不了解加法操作中涉及的数据类型。请参考以下内容：

```
var num1 = 5;
var num2 = 10;
var message = "The sum of 5 and 10 is " + num1 + num2;
alert(message);         //"The sum of 5 and 10 is 510"
```

AddExample02.htm

在此示例中，message 变量被填充为两个加法操作的结果字符串。人们可能期望最终字符串为 "The sum of 5 and 10 is 15"；但是，它实际上最终变为 "The sum of 5 and 10 is 510"。这是因为每个加法操作是分别执行的。第一个操作将字符串与数字（5）结合，结果为字符串。第二个操作将该结果（字符串）与数字（10）相加，结果也为字符串。要先执行算术计算，然后将其追加到字符串，只需添加一些括号，如下所示：

```
var num1 = 5;
var num2 = 10;
var message = "The sum of 5 and 10 is " + (num1 + num2);
alert(message);         //"The sum of 5 and 10 is 15"
```

AddExample03.htm

在这里，两个数字变量被括号包围，这指示解释器在将结果添加到字符串之前先计算其结果。结果字符串为 "The sum of 5 and 10 is 15"。

### 减法

减法运算符 (-) 是另一个使用频率很高的运算符。以下是示例：

```
var result = 2 - 1;
```

