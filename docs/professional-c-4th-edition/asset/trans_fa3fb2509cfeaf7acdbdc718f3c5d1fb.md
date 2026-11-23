

```
// Do something else.
} else {
// Do something else.
}
```

if 语句括号中的表达式必须是布尔值或求值为布尔值。值为 0 求值为 false，而任何非零值求值为 true。例如：if (0) 等效于 if(false)。稍后将介绍的逻辑求值运算符提供了对表达式求值以生成 true 或 false 布尔值的方法。

## if 语句的初始化器

C++17 允许你在 if 语句中使用以下语法包含一个初始化器：

```
if (<initializer> ; <conditional_expression>) { <body> }
```

在 <initializer> 中引入的任何变量仅在 <conditional_expression> 和 <body> 中可用。此类变量在 if 语句外不可用。

在本书中，现在介绍此功能的有用示例还为时过早，但其形式如下：

```
if (Employee employee = GetEmployee(); employee.salary > 1000) { ... }
```

在此示例中，初始化器获取一个员工，条件检索到的员工的薪水是否超过 1000。只有在这种情况下，才会执行 if 语句的主体。

本书后续将提供更具体的示例。

## switch 语句

switch 语句是根据表达式的值执行操作的替代语法。在 C++ 中，switch 语句的表达式必须是整型、可转换为整型的类型、枚举类型或强类型枚举，并且必须与常量进行比较。每个常量值代表一个“case”。如果表达式与 case 匹配，则会执行随后的代码行，直到遇到 break 语句。你还可以提供一个 default case，如果其他任何 case 都不匹配，则匹配它。以下伪代码展示了 switch 语句的常见用法：

```
switch (menuItem) {
case OpenMenuItem:
// Code to open a file
break;
case SaveMenuItem:
// Code to save a file
break;
default:
// Code to give an error message
break;
}
```

switch 语句始终可以转换为 if/else 语句。前面的 switch 语句可以转换如下：

```
if (menuItem == OpenMenuItem) {
// Code to open a file
} else if (menuItem == SaveMenuItem) {
    // Code to save a file
} else {
    // Code to give an error message
}
```

通常，当你希望根据表达式的多个特定值（而非对表达式的某些测试）来执行某些操作时，会使用 switch 语句。在这种情况下，switch 语句可以避免级联 if-else 语句。如果只需要检查 1 个值，则 if 或 if-else 语句即可。

一旦找到与 switch 条件匹配的 case 表达式，则会执行其后的所有语句，直到遇到 break 语句。即使遇到另一个 case 表达式，此执行也会继续，这称为 fallthrough。以下示例具有一组语句，该语句针对多个不同的 case 执行：

```
switch (backgroundColor) {
    case Color::DarkBlue:
    case Color::Black:
    // Code to execute for both a dark blue or black background color
    break;
    case Color::Red:
    // Code to execute for a red background color
    break;
}
```

fallthrough 可能是 bug 的来源，例如你不小心忘记了 break 语句。因此，如果在 switch 语句中检测到 fallthrough，编译器可能会发出警告，除非如上例所示 case 为空。从 C++17 开始，你可以使用 [[fallthrough]] 特性告诉编译器 fallthrough 是故意的，如下所示：

```
switch (backgroundColor) {
    case Color::DarkBlue:
    doSomethingForDarkBlue();
    [[fallthrough]];
    case Color::Black:
    // Code is executed for both a dark blue or black background color
    doSomethingForBlackOrDarkBlue();
    case Color::Red:
    case Color::Green:
    // Code to execute for a red or green background color
    break;
}
```

## switch 语句的初始化器

与 if 语句一样，C++17 为 switch 语句添加了对初始化器的支持。语法如下：

```
switch (<initializer> ; <expression>) { <body> }
```

在 <initializer> 中引入的任何变量仅在 <expression> 和 <body> 中可用。它们在 switch 语句外不可用。

### 条件运算符

C++ 有一个接受三个参数的运算符，称为三元运算符。它用作简写条件表达式，形式为“如果 [某事] 则 [执行操作]，否则 [执行其他操作]”。条件运算符由 ? 和 : 表示。以下代码在变量 i 大于 2 时输出“yes”，否则输出“no”：

```cpp
std::cout << ((i > 2) ? "yes" : "no");
```

i > 2 周围的括号是可选的，因此以下内容是等效的：

```cpp
std::cout << (i > 2 ? "yes" : "no");
```

条件运算符的优点是它可以出现在几乎任何上下文中。在前面的示例中，条件运算符用于执行输出的代码中。记住语法用法的一个便捷方法是将问号视为其前面的语句真的是一个问题。例如，“i 是否大于 2？如果是，结果为‘yes’；如果不是，结果为‘no’。”

与 if 语句或 switch 语句不同，条件运算符不根据结果执行代码块。相反，它用于代码 _内部_，如前面的示例所示。这样，它真的是一个运算符（如 + 和 -），而不是真正的条件语句（如 if 和 switch）。

### 逻辑求值运算符

你已经见过一个逻辑求值运算符，但没有正式定义。> 运算符比较两个值。如果左侧的值大于右侧的值，结果为“true”。所有逻辑求值运算符都遵循此模式——它们都会生成 true 或 false。

下表显示常见的逻辑求值运算符：

| 操作符 | 描述 | 用法 |
| :--- | :--- | :--- |
| < <= > >= | 确定左侧是否小于、小于或等于、大于或大于或等于右侧 | `if (i < 0) { std::cout << "i is negative"; }` |
| == | 确定左侧是否等于右侧。不要将其与 = (赋值) 运算符混淆！ | `if (i == 3) { std::cout << "i is 3"; }` |
| != | 不等于。如果左侧不等于右侧，语句的结果为 true。 | `if (i != 3) { std::cout << "i is not 3"; }` |
| ! | 逻辑 NOT。这会取反布尔表达式的 true/false 状态。这是一元运算符。 | `if (!someBoolean) { std::cout << "someBoolean is false"; }` |
| && | 逻辑 AND。如果表达式的两部分都为 true，结果为 true。 | `if (someBoolean && someOtherBoolean) { std::cout << "both are true"; }` |
| \|\| | 逻辑 OR。如果表达式的任一部分为 true，结果为 true。 | `if (someBoolean \|\| someOtherBoolean) { std::cout << "at least one is true"; }` |

C++ 在求值逻辑表达式时使用 _短路逻辑_。这意味着一旦最终结果确定，表达式的其余部分将不会被求值。例如，如以下代码所示，当对多个布尔表达式执行逻辑 OR 操作时，一旦其中一个表达式被发现为 true，结果即已知为 true。其余部分甚至不会被检查。

```
bool result = bool1 || bool2 || (i > 7) || (27 / 13 % i + 1) < 2;
```

在此示例中，如果 `bool1` 被发现为 true，则整个表达式必须为 true，因此不会对其他部分求值。这样一来，语言可以避免你的代码执行不必要的工作。但是，如果后续表达式以某种方式影响程序状态（例如，通过调用单独的函数），这可能成为难以查找的 bug 来源。以下代码展示了使用 `&&` 的语句，该语句在第二个术语后短路，因为 0 始终求值为 `false`：

```
bool result = bool1 && 0 && (i > 7) && !done;
```

短路对性能有益。你可以将更便宜的测试放在前面，以便在逻辑短路时不执行更昂贵的测试。在指针上下文中，它也很有用，可以避免在指针无效时执行表达式的部分内容。指针及指针短路将在本章后面讨论。

## 函数

对于任何规模较大的程序，将所有代码都放在 `main()` 内部是无法管理的。为了使程序易于理解，你需要将代码拆分或 _分解_ 为简洁的函数。

在 C++ 中，你首先声明函数以使其他代码可用。如果函数仅在特定文件中使用，则通常在源文件中声明和定义函数。如果函数供其他模块或文件使用，则通常将声明放在头文件中，将定义放在源文件中。

