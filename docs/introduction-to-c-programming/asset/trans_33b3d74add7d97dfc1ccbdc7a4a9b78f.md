

## 变量赋值回顾

在我们学习 C 语言的迄今为止，我们已经见过三种给变量赋值的不同方式。作为本节笔记结束时的提醒，我们再次呈现这三种方式：

### 当声明变量时

当你首次声明变量时，可以选择在此时立即为变量赋值。以下是一些示例：

```
int num = 5;

float total = 0.0F;

string name = "Fred Farkle";

char grade = 'A';
```

请记住，如果你在声明变量时没有为其赋初始值，那么在使用其他方法之一为其赋值之前，其值都是未知的。你不应该在先为变量赋值之前引用一个从未被赋值的变量；否则，使用该变量进行的任何计算结果都将不可预测。

### 使用赋值运算符为变量赋值时

为变量赋值最常用的命令是赋值语句。该语句使用赋值运算符（=）。你可以将常量值、另一个变量的值或数学表达式的结果赋给变量。

以下是使用赋值运算符进行变量赋值的几个示例：

```
x = 5;
name = "Sally Smith";
a = x;
total = sum + value - 3;
```

请务必记住，先计算赋值运算符右侧的值，然后将结果赋给运算符左侧的变量。

### 从用户输入中读取变量时

为变量赋值的第三种方法是使用 cin 语句。它从输入中读取一个值，并将其赋给语句中指示的变量。以下是几个示例：

```
cin >> data;
cin >> num1;
cin >> x;
```

## 第 3 节 - 条件语句

### if 条件语句

### 比较运算

if 条件语句使我们能够在程序中提出问题（例如：“变量 x 是否等于变量 y？”），并根据比较结果执行不同的任务。这种逻辑比较能力是计算机区别于普通电子计算器的关键要素之一。

```
if Conditional Syntax:

if (expression) statement;

if Conditional Semantics:

"If the expression is true, then execute statement, else continue to next instruction "
```

表达式通常涉及两个或多个值的逻辑比较，例如：

```
discount < 10.0
```

表达式始终被解释为真/假结果。

C 甚至可以将标准数学表达式解释为逻辑表达式。C 认为任何非零值都为真，而任何计算结果为 0 的值都被视为假。

### 比较运算符

进行比较时，通常涉及程序中两个或多个值的比较问题。C 语言支持多种比较运算符，其中大多数你从数学背景中应该已经熟悉：

| 运算符 | 含义 |
|---|---|
| < | 小于 |
| <= | 小于或等于 |
| > | 大于 |
| >= | 大于或等于 |
| == | 等于 |
| != | 不等于 |
| && | 与 |
| || | 或（两个竖线） |
| ! | 非 |

### C if 条件语句示例：

```
if (result > 200) total = result + 5;

if (discount < 10.0)
    cout << "Low discount" << endl;

// a "compound" comparison that uses && (and)
if (num < 10 && total <= 5) x = 7;

// a "compound" comparison that uses || (or)
if (interest == 5.5 || debt < 10000.0)
    cout << interest << " " << debt << endl;
```

```
// Example without using a comparison operator:
// "if the difference between total and value1
// is non zero, display total."
if (total - value1) cout << total << endl;
```

```
// The hard way to do more than one thing
// as a result of a conditional
if (sum > 50) total = sum * sum;
if (sum > 50) cout << total << endl;
```

每当需要执行等值比较时，你都应非常谨慎。这需要使用双等号（==）运算符：

```
if (total == 12.5) cout << total;
```

意外使用单等号（=）：

这可不一样！请记住，单等号是赋值运算符，它的意思是取等号右侧的值并将其赋给左侧的变量。它不表示比较。这是 C 语言编程中最常见的错误之一。

## if 条件语句代码示例

ifExample1.cpp

```
// if Conditional Example 1

#include <iostream>

int main() {
    int counter;

    cout << "if Conditional Example 1" << endl << endl;

    cout << "Enter a number: ";
    cin >> counter;

    if (counter > 100)
        cout << "The number is > 100." << endl;

    return 0;
}
```

```
// if Conditional Example 2
// Determine if the value entered is negative,
// positive, or zero

#include <iostream>

int main() {
double counter;

cout << "If Conditional Example 2" << endl << endl;

cout << "Enter a number: ";
cin >> counter;

if (counter < 0.0)
cout << "The value entered is negative." << endl;

if (counter == 0.0)
cout << "The value entered is 0." << endl;

if (counter > 0.0)
cout << "The value entered is positive." << endl;

return 0;
}
```

## C 语言代码块

语句可以通过用花括号括起来分组为代码块：
{ }

代码块对于 if 条件语句至关重要，用于处理当条件为真时希望执行两条或多条指令的情况。

涉及 if 条件语句中代码块的 C 语言代码示例：

```
// Without a block
if (a > b) sum = sum + total;
if (a > b)
cout << "The sum is " << sum << endl;
```

```
// With a block
if (a > b) {
sum = sum + total;
cout << "The sum is " << sum << endl;
}
```

```
if (numValues > 0 && test <= 5) {
cout << "Enter new value: ";
cin >> value;
numValues = numValues + 1;
if (x == y) value = value - numValues;
}
```

```
if (interest_rate > 10.0F) {
cout << "High interest rate." << endl;
if (mortgage > 100000.00F) {
total = total + 1;
finance = mortgage * 0.004F;
}
}
```

请注意前面代码示例中**缩进**的使用。使用缩进对于显示程序的嵌套逻辑非常重要。

当程序中存在多个代码块时，它们相互嵌套，每个块完全包含在另一个块内，类似于套娃，或者**俄罗斯套娃**。

程序员需要始终意识到的一个目标是，他们的源代码格式应便于其他程序员（以及他们的老师！）阅读。如果没有缩进，代码块可能会难以理解得多：

```
if (interest_rate > 10.0F) {
    cout << "High interest rate." << endl;
    if (mortgage > 100000.0F) {
        total = total + 1;
        finance = mortgage * 0.004F;
    }
}
```

这些指令的执行顺序是什么？是简单的顺序吗？缩进当然暗示了这一点。第二个执行什么？第三个？等等。如果没有使用缩进来帮助澄清执行顺序，这并不明显。

术语提醒：

### 复合 if：

当复合比较运算符 && 或 || 用于 if 语句中时：

```
if (n > 5 && a == 10)
    cout << "message" << endl;
```

### 嵌套 if：

当一个 if 位于另一个 if 语句的主体内时：

```
if (n > 5) {
    if (a == 10)
        cout << "message" << endl;
}
```

## if-else 条件语句

在进行比较时，有时你希望根据比较结果为真或假执行两种截然不同的操作。如果使用已经讨论过的基本 if 条件语句，这将需要两个独立的 if 语句来产生两个结果：

```
if (value >= 7.2)
    cout << "Display one thing." << endl;

if (value < 7.2)
    cout << "Display something else." << endl;
```

if-else 条件语句是为了简化这种比较形式而创建的：

if-else 条件语句语法：

```
if (expression) statement1;
else statement2;
```

if-else 条件语句语义：

> "如果表达式为真（非 0），则执行语句 1，否则执行语句 2。"

if-else 条件语句示例：

```
// find the largest of a and b;
// save in z
if (a > b) z = a;
else z = b;
```

```
if (value >= 7.2)
    cout << "Display one thing." << endl;
else
    cout << "Display something else." << endl;
```

