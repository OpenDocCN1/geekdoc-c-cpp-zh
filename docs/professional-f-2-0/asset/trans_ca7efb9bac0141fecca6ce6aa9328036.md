

定义新的度量单位需要一个简单的声明，指定该度量单位将使用的名称，并由编译器识别的 Measure 特性进行标注。（特性在第 12 章中有更详细的描述。）声明后，此度量单位可用于“标注”原始类型的值或变量（通常为 float、float32 或 decimal 类型，尽管有符号整数类型也可接受），并提供额外的类型检查，以确保度量单位不会以非法方式组合。因此，给定以下声明：

```
[<Measure>] type usd
[<Measure>] type euro
```

编译器识别出两个要定义的新度量单位类型，一个代表（presumably）美元，另一个代表欧元。

因此，以下函数定义了 usd 到 euro 的转换，编译器将度量单位转换视为函数签名的一部分：

```
let usdRoyaltyCheck = 1500000.00<usd>
let usdToEuro (dollars : float<usd>) =
dollars * 1.5<euro/usd>
```

在编译器的 Intellisense 窗口中描述时，它清楚地表明 usdToEuro 函数以类型为 float<usd> 的单个参数作为输入，并返回类型为 float<euro> 的值作为函数结果。它之所以知道这一点，是因为转换常量被定义为度量单位，就像所有转换常量一样，表示为 <euro> 与 <usd> 的比率，在此例中为 1.5 <euro> 对应 <usd>。

请注意，这并不意味着 F# 编译器内置了物理、会计、数学或任何其他领域的知识——单位只是按原样解析和比较，从而让 F# 开发人员可以根据需要或意愿自由创建自己的单位和单位系统。单位可以由任何合法标识符调用，其名称不假设任何特定关系，因此 <> 和 <> 并非内在理解——寻求将 <> 转换为 <> 的程序员必须显式编写该函数。

### LITERAL VALUES

### 字面量值

需要注意的是，F# 编译器费尽心机向开发人员隐藏映射到底层 CLR 的一些物理特性。

例如，请考虑以下 F# 代码：

```
let s = "Hello world!"
```

这与 C# 或 Visual Basic 开发人员所假设的相反，它不创建常量值，而是创建一个属性，其内容预先初始化为先前定义的值。

通常，这不是问题；这可以说是一件好事——C# 和 Visual Basic 开发人员花费太多时间思考其代码的物理布局特性，显式地将字段和属性声明为独立实体，而 95% 的时间两者将以一对一的方式映射。即使考虑到 C# 3.0 中自动生成属性的存在，开发人员仍必须显式思考物理布局——例如，旨在产生常量值的名称应该是属性、字段还是方法？它是否应通过静态方法产生单例对象？等等。通过从语言语法中移除其中一些“低级”问题，F# 设法避免了围绕这些决策的许多不必要的争论。

存在少数几种情况，最显著的是在 C#/F# 互操作（参见第 18 章）和模式匹配（参见第 6 章）中，确保名称/值绑定定义为常量字段值是必要的；为此，使用 Literal 特性标注名称：

```
[<Literal>]
let S2 = "Hello world again!"
```

这现在强制 F# 编译器将 s2 编译为为 F# 文件创建的类中的常量静态字段。

### SUMMARY

### 摘要

F# 具有一组与其他基于 CLR 的语言类似的基本类型，在语法和语义上有一些细微差别，并有一些传统 CLR 语言（C#、Visual Basic）不直接拥有的扩展类型。其中许多附加类型最初是为了支持 F# 作为“数学/科学”语言的原始研究角色而创建的，但结果证明在通用编程领域也很有用，例如，bigint 在会计应用中很有用，而 decimal 和 bignum 都将特别应用于货币计算和高精度数学。

F# 开发人员还可以发现，在任何进行现实世界计算的地方，语言中的度量单位功能都很有帮助——显然，物理学中常规进行的数学计算（无论是模拟器还是指导控制软件）可以发现度量单位很有用，会计程序也是如此，特别是那些处理已知货币集合或涉及时间计算的程序。

## Control Flow

## 控制流

### WHAT'S IN THIS CHAPTER?

### 本章内容？

- Branching with if/else
- Looping with while/do
- Looping with for
- Handling exceptions

- 使用 if/else 进行分支
- 使用 while/do 进行循环
- 使用 for 进行循环
- 处理异常

Much, if not all, of the power of a programming language derives from its capability to branch based according to particular criteria and values in various ways, also known as control flow expressions. Like its sister languages on the .NET platform, F# has a wide range of powerful control flow constructs, including one whose power is such that it merits its own chapter, pattern-matching, discussed in Chapter 6.

编程语言的很大（如果不是全部）力量源于其根据特定条件和值以各种方式进行分支的能力，也称为控制流表达式。与 .NET 平台上的其姐妹语言一样，F# 拥有广泛的强大控制流结构，包括一种功能强大到值得单独成章的结构，即模式匹配，将在第 6 章中讨论。

### BASIC DECISIONS: IF

### 基本决策：IF

The simplest control flow construct to understand and come to know, of course, is the simple branching construct based on a single Boolean decision criteria: the if construct:

当然，最容易理解和掌握的控制流结构是基于单个布尔决策条件的简单分支结构：if 结构：

```
let x = 12
if x = 12 then
    System.Console.WriteLine("Yes, x is 12")
```

The then keyword is mandatory, indicating the end of the criteria test and the start of the body of the code to execute in the case when the test passes true. For this reason, parentheses are unnecessary around the criteria test.

then 关键字是强制性的，表示条件测试的结束以及在测试通过为 true 时要执行的代码体的开始。因此，条件测试周围不需要括号。

Also, similar to C# refuses to allow anything other than a Boolean expression to be used in the comparison clause of its if statement, F# refuses to automatically convert non-bool values into bool values, so the following refuses to compile:

此外，类似于 C# 拒绝允许除布尔表达式以外的任何内容用于其 if 语句的比较子句，F# 拒绝自动将非布尔值转换为布尔值，因此以下代码拒绝编译：

```
let x = 12
if x then
    System.Console.WriteLine("Yep, x")
```

The issue here isn't one of trying to prevent programmers from accidentally performing an assignment (as was the case in C/C++ years ago), but that the F# language refuses to perform implicit primitive type conversions. The solution, therefore, is to always make sure the test criterion is a Boolean one, by adding a <= null or <> 0 as the case requires.

这里的问题不是试图防止程序员意外执行赋值（多年前 C/C++ 中的情况），而是 F# 语言拒绝执行隐式原始类型转换。因此，解决方案是始终确保测试条件是布尔条件，根据需要添加 <= null 或 <> 0。

Also, F# uses the mathematical (= single-equals) operator to do relational/equality comparisons, and <> to do inequality comparisons, as opposed to the C-family traditional == and !=. This is common practice in functional languages, largely because functional languages (including F#) don't use = for assignment.

此外，F# 使用数学（= 单等号）运算符进行关系/相等比较，并使用 <> 进行不等式比较，而不是 C 系列语言传统的 == 和 !=。这是函数式语言中的常见做法，很大程度上是因为函数式语言（包括 F#）不使用 = 进行赋值。

For those cases where either/or kinds of decision making needs to be done, if/then also supports an else clause, like this:

对于需要进行非此即彼决策的情况，if/then 还支持 else 子句，如下所示：

```
let x = 12
if x = 12 then
    System.Console.WriteLine("Yes, x is 12")
else
    System.Console.WriteLine("Nope, it's not 12")
```

Again, as discussed in Chapter 2, the code blocks corresponding to the if/then and else clauses are defined by their indentation from the previous lines, regardless of the actual number of spaces from the left margin. As a result, else must always appear on a separate line from the end of the if/then code block in front of it. But, this also means that there is no dangling else problem as seen in other languages — the else block is associated with the if/then block that starts at the same level of indentation.

同样，如第 2 章中所讨论，if/then 和 else 子句对应的代码块由其从前一行的缩进定义，无论左边距的实际空格数量如何。因此，else 必须始终出现在其前面的 if/then 代码块末尾的单独行上。但这也意味着没有其他语言中常见的悬空 else 问题——else 块与起始缩进级别相同的 if/then 块相关联。

In some scenarios, a particular decision may not be binary in nature, but trinary or quadrinary, testing multiple conditions before ultimately yielding a final value; in F#, these can be made all part of one if/then construct by using the elif keyword to perform another conditional test and (possible) block of code to execute:

在某些场景中，特定决策可能不是二元性质的，而是三元或四元，在最终产生最终值之前测试多个条件；在 F# 中，可以使用 elif 关键字将这些全部作为一个 if/then 结构的一部分，以执行另一个条件测试和（可能的）要执行的代码块：

```
let x = 12
if x = 12 then
    System.Console.WriteLine("Yes, x is 12")
elif x = 24 then
    System.Console.WriteLine("Well, now x is 24")
else
    System.Console.WriteLine("I have no clue what x is")
```

Any number of elif clauses can be defined, and the else clause is not required, regardless of however many elif clauses there might be.

可以定义任意数量的 elif 子句，无论可能有多少个 elif 子句，else 子句都不是必需的。

As discussed in Chapter 1, as with most functional languages, in F# most language constructs are not statements but expressions, which yield values, and this is true of the if/then as well. This means that the preceding could be rewritten to the arguably more readable form:

如第 1 章所讨论，与大多数函数式语言一样，在 F# 中大多数语言结构不是语句而是表达式，它们产生值，if/then 也是如此。这意味着前面的内容可以重写为可以说更易读的形式：

```
let x = 12
let msg = if x = 12 then "Yes, x is 12" else "Nope, not 12"
System.Console.WriteLine(msg)
```

In this respect, C# developers will recognize that if/then/else is actually more like the ternary operator from C# (the so-called ?: operator) than the traditional if/else from that language. In the preceding example, the expression result from the then clause is used as the value for the entire if/then/else expression if x is 12; and if not, then the expression result from the else

在这方面，C# 开发人员会认识到 if/then/else 实际上更像 C# 中的三元运算符（所谓的 ?: 运算符），而不是该语言中的传统 if/else。在前面的示例中，如果 x 为 12，则 then 子句的表达式结果用作整个 if/then/else 表达式的值；如果不是，则来自 else 的表达式结果

