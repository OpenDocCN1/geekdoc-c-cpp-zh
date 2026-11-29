

## 自我检查

- 6. JavaScript 中哪种类型等同于 Java 的 int（整数）？double（实数）呢？
- 7. 写一行代码，声明一个名为 gpa、值为 2.7 的数值变量。
- 8. 如果在未先声明变量的情况下给变量赋值，会发生什么？
- 9. 当你的程序无法运行且没有任何输出时，可以做哪三件事？

- 10. 不使用计算机，计算以下每个数值表达式的结果：
  - 12 - 2 - 3
  - 12 - (2 - 3)
  - 22 + 4 * 2
  - 3 * 4 + 2 * 3
  - 4 * 3 / 8 + 2.5 * 2
  - 26 % 10 % 4 * 3
  - "2 + 2 " + 3 + 4
  - 3 + 4 + " + 2 + 2"
  - 10.0 / 2 / 4
  - 23 % 8 % 3
  - 17 % 8 / 4
  - (2.5 + 3.5) / 2
  - 9/4 * 2.8 - 5/4
  - "$" + 9.0 / 4.0 + 1

- 11. 计算以下每个 Math 表达式的结果：
  - Math.abs(-1.6)
  - Math.abs(2 + -4)
  - Math.pow(6, 2)
  - Math.ceil(9.2)
  - Math.max(4, 7)
  - Math.min(-2, -5)
  - Math.sqrt(64)
  - 100 + Math.floor(41.1 + 1.7)
  - Math.sqrt(16) * Math.max(Math.abs(5), Math.abs(3))
  - 7 - 2 + Math.log(Math.pow(Math.E, 5))

给定以下变量声明：

```
var str1 = "Q.E.D.";
var str2 = "Arcturan Megadonkey";
var str3 = "Sirius Cybernetics Corporation";
```

计算以下每个字符串表达式的结果：

- str1.length
- str1.toLowerCase()
- str2.substring(10, 14)
- str1.indexOf(".")
- str2.indexOf("donkey")
- str3.indexOf("X")
- str2 + str3.charAt(17)
- str3.substring(7, 12)
- str3.substring(9, str3.indexOf("e"))
- str2.toLowerCase().substring(9, 13)

- 13. 为什么 JavaScript 既有 null 值又有 undefined 值？它们有什么区别？

## 8.3 程序逻辑

在本节中，我们将讨论布尔逻辑以及如何使用 if/else 条件语句。最后，我们将讨论用于无限重复的 while 循环。条件语句也可以使用 JavaScript 的 switch 语句编写，但本书不涉及。

### 8.3.1 比较运算符

比较运算符（也称为关系运算符）检查一对操作数并产生布尔结果。如果两个操作数不是同一类型，JavaScript 会自动尝试将它们转换为相同类型。表 8.15 总结了常见的比较运算符。

| 运算符 | 描述 |
|---|---|
| > | 大于 |
| >= | 大于或等于 |
| < | 小于 |
| <= | 小于或等于 |
| == | 相等（测试值是否匹配，忽略类型） |
| === | 严格相等（测试值和类型是否都匹配） |
| != | 不相等（测试值是否不同，忽略类型） |
| !== | 严格不相等（测试值或类型是否不匹配） |

表 8.15 比较运算符

如果你读过关于 PHP 的章节，所有这些运算符都很熟悉。如果没有，=== 和 !== 运算符可能是唯一不熟悉的。由于 JavaScript 尝试自动将两个不同类型的操作数转换为可比较的两个操作数，因此存在你希望实际同时测试值和类型的情况。=== 和 !== 会同时测试值和类型，而 == 和 != 运算符只测试值。表 8.16 演示了几种测试。

| 表达式 | 结果 |
|---|---|
| 5 < 10.0 | true |
| 7 == "7" | true |
| 7 === "7" | false |
| 7 != "7.0" | false |
| 7 !== "7.0" | true |
| 42 < "hello" | false |
| 42 >= "hello" | false |
| 10 > "3 french hens" | false |

表 8.16 逻辑测试

虽然 JavaScript 在混合类型时会尽力做正确的事情，但有时测试中包含的值根本无法比较。在这种情况下，测试结果始终为 false。例如，字符串 "hello" 没有数值，因此测试 "hello" < 42 将为 false。

许多程序员建议始终使用 === 和 !== 运算符，而不是 == 和 !=，因为后者这些宽松运算符会出现一些不寻常的情况。宽松运算符有不寻常的转换和相等规则，并不总是直观。例如：

- `"" == "0"` 是 false
- `0 == ""` 是 true
- `null == undefined` 是 true
- `"\t" == 0` 是 true

上述所有测试在使用 === 时都会产生 false。JavaScript 大师 Douglas Crockford 在他的书《JavaScript: The Good Parts》中将 == 和 != 称为 === 和 !== 的“邪恶双胞胎”。

关系运算符的优先级与许多其他语言相同。关系运算符（<、<=、>、>=）的优先级低于加法和减法，而相等运算符（==, !=, ===, !==）的优先级就低于此。本节末尾给出了详细说明 JavaScript 运算符优先级的完整表格。可以使用括号强制任何所需的求值顺序。

### 8.3.2 条件语句：if/else

JavaScript 的 if 和 if/else 语句的语法与其他语言几乎完全相同。

```
if (test) {
statements;
}
```

```
if (test) {
statements;
} else if (test) {
statements;
} else {
statements;
}
```

### 示例 8.32 if 和 if/else 语句的语法模板

示例 8.33 使用 if/else 语句将字符串中每隔一个字母大写。这是通过遍历每个字符完成的。如果其索引是偶数，我们将其大写，否则将其小写。名为 newName 的字符串在循环结束时会增长到包含完整的重新大写的名称。

```
<h1>Name Capitalizer</h1>
<p>Type your name:</p>
<div>
<input id="name" type="text" size="24" />
<button onclick="capitalize();">Capitalize it!</button>
</div>

// Capitalizes every other letter of a given name.
function capitalize() {
var input = document.getElementById("name");
var name = input.value;
var newName = "";
for (var i = 0; i < name.length; i++) {
if (i % 2 == 0) {
newName += name.charAt(i).toUpperCase();
} else {
newName += name.charAt(i).toLowerCase();
}
}
input.value = newName;
}
```

### 示例 8.33 if/else 语句

### 8.3.3 布尔值

**真值**
在逻辑表达式中被解释为 true。

**假值**
在逻辑表达式中被解释为 false。

JavaScript 与 C 或 Java 之间的另一个区别在于 JavaScript 将任何原始值评估为布尔值的方式。JavaScript 中只有两个布尔字面量，true 和 false，但任何其他原始值（即 Number、String、null 和 undefined 类型的值）也可以作为布尔值进行评估。被视为 false 但不是 false 字面量的值称为假值。同样，评估为 true 但不是 true 字面量的值称为真值。

- 以下值被视为假值：
  - 0
  - NaN
  - "", 空字符串
  - null
  - undefined

所有其他值都被视为真值。表 8.17 显示了真值和假值的示例。在示例 8.34 中，第一个 alert 会显示，因为字符串是真值。（贴切地说，“Stephen Colbert”在 JavaScript 中具有 truthiness）。第二个不会显示，因为 0 和 null 都是假值。表 8.17 列出了一些其他值以及它们是真值还是假值。

```
var msg = "Stephen Colbert";
if (msg) {
  alert("And that's The Word."); // this message will show
}
var x = 0;
var y = null;
if (x || y) {
  alert("This message is not going to show.");
}
```

### 示例 8.34 使用真值和假值

| 真值 | 假值 |
|---|---|
| 314, 811, -52, 2.14 | 0, 0.0, 0, -000, NaN |
| "Hello!", 'Hasta Luego.' | "", '' |
| "0", "0.0", "null", "undefined" | null, undefined |

表 8.17 真值和假值

在使用变量之前检查变量是否有值通常很重要。许多新 JavaScript 程序员忘记这样做。除此之外，他们还忘记必须检查变量是否为 undefined。如果你将编写他人将使用的函数，检查 null 和 undefined 值尤其重要。你不希望他人的错误值破坏你的代码。示例 8.35 测试变量是否已定义且有值，但其样式不佳。

![](img/b9238616310716971170a44e5b96fc70_326_0.png)

```
if (myVariable != null && myVariable != undefined) {
  ...
}
```

### 示例 8.35 测试 null/undefined 值的新手方式

由于 null 和 undefined 都是假值，我们可以使用示例 8.36 中所示的更简洁的 if 语句更轻松地检查变量是否有值。

```
if (myVariable) {
  ...
}
```

### 示例 8.36 测试 null/undefined 值的绝地方式

### 8.3.4 逻辑运算符

就像在 Java、C 和 C++ 中一样，你可以使用逻辑运算符 &&（AND）、||（OR）和 !（NOT）形成更复杂的布尔表达式。表 8.18 列出了这些运算符。

