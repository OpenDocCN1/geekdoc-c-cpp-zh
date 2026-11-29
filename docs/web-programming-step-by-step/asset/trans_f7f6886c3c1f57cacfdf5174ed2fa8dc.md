

| 运算符 | 含义 | 描述 |
|---|---|---|
| value1 && value2 | 与（AND） | 当两个值均为 "truthy" 时为 true |
| value1 \|\| value2 | 或（OR） | 当任一值（或两个值）为 "truthy" 时为 true |
| !value | 非（NOT，取反） | 当值为 "falsey" 时为 true |

### 表 8.18 逻辑运算符

当这些运算符的操作数为布尔值时，它们的工作方式与 Java 和 C 中相同。JavaScript 对 && 和 \|\| 运算符执行短路求值，如同其他语言中所见。换句话说，如果 && 的左操作数求值为 false，或 \|\| 的左操作数求值为 true，则整个测试的结果已经确定，因此不会对右操作数求值。

与其他编程语言不同，JavaScript 的 && 和 \|\| 在操作数为非布尔值时可以产生非布尔结果。当 && 与非布尔值一起使用时，如果左操作数可以转换为 false，则返回左操作数，否则返回右操作数。

```javascript
var a = 15 && 30;      // a is 30
var b = "Tea" && "Coffee"; // b is "Coffee"
var c = null && "Coffee";    // c is null
var d = "Coffee" && "";      // d is ""
```

### 示例 8.37 && 运算符

当 \|\| 与非布尔值一起使用时，如果左操作数可以转换为 true，则返回左操作数，否则返回右操作数的值。由于这种行为，\|\| 运算符也被称为“默认运算符”。我们可以在以下情况使用 \|\|：只有当变量的值有效（非 null、undefined 或其他 falsey 值）时才为其赋值，否则赋予默认值。示例 8.38 展示了 \|\| 的一些示例。

```javascript
var s = "Espresso";
var n = null;
var e = s || "Coffee"; // e is "Espresso"
var f = n || "Coffee"; // f is "Coffee"
var g = n || s;        // g is "Espresso"
var h = 0 || n;        // h is null
```

### 示例 8.38 \|\| 运算符

使用此“默认运算符”概念的一个巧妙方法是在失败时提供默认值。例如，示例 8.39 中的代码会导致程序在用户向捐赠金额文本框输入空值或无效值时，使用 5.00 美元的捐赠金额。

```javascript
var textField = document.getElementById("donationamount");
var donation = textField.value || 5.00;
```

### 示例 8.39 使用 \|\| 运算符提供默认值

! 运算符始终产生布尔值。如果其单个操作数为 truthy，则求值为 false；否则求值为 true。

逻辑运算符的优先级非常低，但高于赋值运算符。此外，&& 的优先级高于 \|\|。既然我们已经讨论了许多基本 JavaScript 运算符，可以列出所有常用运算符的完整优先级表。表 8.19 按降序列出了它们。

| 类别 | 运算符 |
|---|---|
| 成员 | . [ ] |
| 调用/创建实例 | () new |
| 取反和自增/自减 | ! - ++ -- |
| 乘除 | * / % |
| 加减 | + - |
| 关系 | < <= > >= |
| 相等 | == != === !== |
| 逻辑与 | && |
| 逻辑或 | \|\| |
| 赋值 | = += -= *= /= %= |

### 表 8.19 运算符优先级（降序）

## 8.3.5 while 循环

while 循环是另一种用于实现重复的语句，类似于 for 循环。与 for 循环不同，while 循环最常用于所谓的不定重复，即重复次数事先未知。JavaScript 中 while 循环的语法和行为与 Java、C 或 C++ 中的相同，如示例 8.40 所示。

```javascript
while (test) {
 statements;
 }
```

### 示例 8.40 while 循环语法模板

例如，示例 8.41 使用 while 循环查找用户输入的年份之后的下一个 10 个闰年。回顾一下，闰年是能被 4 整除的年份，但整百年份必须能被 400 整除（例如 1900 和 2100 不是闰年）。使用 while 循环解决此问题很合适，因为我们必须检查用户输入年份之后的每一年，并且不知道在找到第 10 个闰年之前需要测试多少年。

```html
<h1>Leap Years</h1>
<p>Type a year:</p>
<div>
<input id="year" type="text" size="24" />
<button onclick="leapYears();">Compute Leap Years</button> <br />
<span id="output"></span>
</div>
```

```javascript
// Displays the next 10 leap years after a given year.
function leapYears() {
 var input = document.getElementById("year");
 var year = parseInt(input.value);
 var output = document.getElementById("output");
 output.innerHTML = "Next 10 leap years after " + year + ": ";
 var count = 0;
 while (count < 10) {
 if (year % 400 == 0 || (year % 100 != 0 && year % 4 == 0)) {
 count++;
 output.innerHTML += " " + year;
 }
 year++;
 }
}
```

### 闰年

输入年份。

![](img/b9238616310716971170a44e5b96fc70_329_0.png)

### 示例 8.41 while 循环

JavaScript 还具有 do/while 循环，使用与 C 和 Java 相同的语法和行为。do/while 循环在每次循环结束时进行测试，而不是在开始时，因此保证至少执行一次循环体。语法如示例 8.42 所示，但我们不会详细介绍 do/while。

```javascript
do {
 statements;
 while (test);
}
```

### 示例 8.42 do/while 循环语法模板

### 自测

- 14. 为什么 JavaScript 同时有 == 和 === 运算符？它们有什么区别？

- 15. 下列每个表达式是“truthy”还是“falsey”？
  - 0.000
  - "no"
  - null
  - ""
  - "false"
  - parseInt(0.97)
  - 42 / "ten"

- 16. 下列每个表达式中，每个变量存储什么值？
  - var a = 2 || 3;
  - var b = 0 || 42;
  - var c = 0 && 42;
  - var d = "you" && "me";
  - var e = "ok" && null;
  - var f = "" && "0" || "1";
  - var g = null || 1 || null || 2;

- 17. 编写以下代码的更好版本，使用更简洁的 if 测试：

```javascript
if (amount == null || amount == undefined) {
 var warning = document.getElementById("warningarea");
 warning.innerHTML = "You did not type an amount! Try again.");
}
```

## 8.4 高级 JavaScript 语法

在本节中，我们将介绍 JavaScript 的一些更高级语法，例如变量作用域的细微差别、用于存储数据列表的数组、使用参数和返回值的函数，以及用于用户输入的对话框。

## 8.4.1 作用域和全局变量

- **局部变量**：仅在特定函数内存在的变量。
- **全局变量**：页面上任何 JavaScript 代码都可以看到和修改的变量。

在 JavaScript 中，有两种变量作用域：局部和全局。局部变量是在函数内使用 var 关键字声明的变量。局部变量仅在声明它的函数内可用。全局变量是在函数外声明的变量，或隐式声明的变量。即使在函数内隐式声明的变量也被视为全局变量。全局变量通常在 JavaScript 文件顶部声明，以便易于查找和注意。由于隐式声明的变量始终是全局的，我们强烈建议您始终使用 var 声明变量。使用 var 声明变量（尤其是函数内的变量），可以防止令人困惑的错误：程序员意图在两个独立的函数中拥有同名的两个局部变量，但由于使用了隐式声明，结果却得到一个常用名的全局变量。示例 8.43 展示了全局变量和局部变量的混合以及各自的行为。

```javascript
var a = 2;              // global variable

// out here, a = 2, b = undefined, c = undefined

function scopeTest() {
  a = 2 * 2;
  b = 3;              // implicitly declared (global) by assignment
  var c = 8;          // local variable
} // in here, a = 4, b = 3, c = 8

scopeTest();

// out here, a = 4, b = 3, c = undefined
```

### 示例 8.43 全局变量和局部变量

应当注意的是，在大多数语言中，全局变量被视为不良风格，在 JavaScript 中我们尽量减少其使用。有时，全局变量是存储我们希望在任何特定函数之外存在的长期数据的最佳方式，但包含大量全局变量的程序通常显示出对在函数之间正确共享数据的方式（例如参数和返回值，我们将在本节后面讨论）缺乏理解。

## 8.4.2 数组

JavaScript 提供 Array 类型；数组存储一个索引值列表。创建数组的语法如示例 8.44 所示。

