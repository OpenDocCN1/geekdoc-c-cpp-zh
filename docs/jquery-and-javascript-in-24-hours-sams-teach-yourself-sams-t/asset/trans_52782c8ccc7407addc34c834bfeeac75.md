

这段代码在 zombies 变量等于 0 时显示“No more zombies！”字样。括号内的表达式是条件。如果表达式为 true，则执行 if 后面的语句。如果为 false，则跳过该语句。

例如，如果运行这段代码时 zombies 变量等于 25，则不显示任何内容。

条件代码要被执行，表达式必须为 true。因为 bool 变量可以是 true 或 false，所以可以将其用作条件：

```
bool run = true;
if (run)
{
    std::cout << "Running\n";
}
```

只有当 bool 变量 run 等于 true 时，这段代码才会显示文本“Running”。

## else 子句

如果 if 条件为 true，程序可以执行一个语句；如果为 false，则执行另一个语句。else 关键字标识条件为 false 时要执行的语句：

```
if (zombies == 0)
{
    std::cout << "No more zombies!\n";
}
else
    std::cout << "Beware the zombie apocalypse!\n";
```

清单 4.3 中的 Grader 程序演示了条件语句的使用。

## 清单 4.3 Grader.cpp 的完整文本

```
1: #include <iostream>
2:
3: int main()
4: {
5:     int grade;
6:     std::cout << "Enter a grade (1-100) : ";
7:     std::cin >> grade;
8:
9:     if (grade >= 70)
10:         std::cout << "\nYou passed. Hooray!\n";
11:     else
12:         std::cout << "\nYou failed. Sigh.\n";
13:
14:     return 0;
15: }
```

迄今为止你编写的所有程序都使用了 `std::cout`，这是标准 C++ 库中的一个对象，用于向用户显示信息。第 1 行的指令使该对象在程序中可用。

Grader 程序使用输入输出库中的另一个对象：`std::cin`，用于从用户处收集信息。第 6 行向用户显示一个查询：“Enter a grade (1-100)。”第 7 行使用 `std::cin` 接收来自用户的键盘输入，并将其存储在整数变量 `grade` 中。

Grader 根据用户输入的成绩显示不同的输出。这种可变性使用了第 9–12 行中的 `if-else` 条件语句。

以下是其输出示例：

```
Enter a grade (1-100):
85
You passed. Hooray!
```

你得了 B 级。做得好，但我知道如果你认真学习，少花点时间在 Snapchat 上，成绩会更好。

## 复合 IF 语句

复合语句可以用在代码中任何可以放置单条语句的地方。`if` 和 `if-else` 条件语句后面通常跟随复合语句：

```
if (zombies == 0)
{
    std::cout << "No more zombies!\n";
    score += 5000;
}
```

当 `zombies` 等于 0 时，这段代码会做两件事：显示“No more zombies！”并向变量 `score` 添加 5,000。如果 `zombies` 不等于 0，则这两件事都不会发生。

任何语句都可以与 `if` 条件语句一起使用，甚至可以是另一个 `if` 或 `else` 语句。

清单 4.4 中的 NewGrader 程序扩展了 Grader，为 A、B、C 和 F 成绩显示不同的消息。

## 清单 4.4 NewGrader.cpp 的完整文本

```
1: #include <iostream>
2:
3: int main()
4: {
5:     int grade;
6: std::cout << "Enter a grade (1-100): ";
7: std::cin >> grade;
8:
9: if (grade >= 70)
10: {
11: if (grade >= 90)
12: {
13: std::cout << "\nYou got an A. Great job!\n";
14: return 0;
15: }
16: if (grade >= 80)
17: {
18: std::cout << "\nYou got a B. Good work!\n";
19: return 0;
20: }
21: std::cout << "\nYou got a C. Perfectly adequate\n";
22: }
23: else
24: std::cout << "\nYou got an F. I failed as a parent!\n";
25:
26: return 0;
27: }
```

NewGrader 程序有一个主 if-else 条件语句，用于处理用户输入的成绩是 70 或更高以及不是 70 或更高的情况。

70 或更高的成绩在第 10–22 行中处理。两个 if 语句分别涵盖 90 或更高以及 80 或更高的成绩，并为 A 级和 B 级学生显示消息。显示消息后，return 0 语句会立即结束 main() 函数，从而结束程序。

如果程序在到达第 21 行时仍在运行，则会显示一条针对 C 级学生的消息。

else 条件语句与第 9 行的 if 配对。它涵盖低于 70 的成绩，并显示一条沮丧的消息。

以下是该程序的示例输出：

```
Enter a grade (1-100): 93
You got an A. Great job!
```

凭借勤奋和专注，你提高了成绩。妈妈和我都非常为你骄傲。

NewGrader 程序仅在复合语句周围使用花括号。else 条件语句后面跟随一条单语句，因此不需要花括号。

有些程序员总是会在条件语句和其他代码块中使用花括号，即使在不需要时也是如此：

```
if (zombies == 0)
{
    std::cout << "No more zombies!\n";
}
else
{
    std::cout << "Beware the zombie apocalypse!\n";
}
```

编译器允许这样做，并且使 if 和 else 代码块在视觉上更加明显。它还可以避免此类错误：当单条语句通过添加新行变成复合语句，但程序员忘记将其括在花括号内时就会发生此类错误。

**NOTE** 请记住，空格和缩进对你作为程序员来说有意义，但对编译器来说完全没有意义。它不关心 if 语句如何对齐。

## 逻辑运算符

迄今所用的 if-else 条件语句都只有一个表达式作为条件。可以使用逻辑运算符 &&（也称为 AND）和 ||（OR）来测试多个条件。逻辑运算符 !（NOT）用于测试表达式是否为 false。

这些运算符列于表 4.3 中。

| 运算符 | 符号 | 示例 |
|---|---|---|
| AND | && | grade >= 70 && grade < 80 |
| OR | || | grade > 100 || grade < 1 |
| NOT | ! | !grade >= 70 |

### AND 运算符

逻辑 AND 运算符对两个表达式求值。如果两个表达式都为 true，则逻辑 AND 表达式也为 true。请考虑以下语句：

```
if ((x == 5) && (y == 5))
// do something here
```

如果 x 和 y 都等于 5，则表达式为 true。如果 x 或 y 中有任何一个不等于 5，则表达式为 false。两边都必须为 true，整个表达式才为 true，条件语句才会执行。

### OR 运算符

逻辑 OR 运算符对两个表达式求值，如果其中任何一个为 true，则表达式为 true：

```
if ( (x == 5) || (y == 5) )
// do something here
```

如果 x 或 y 中有任何一个等于 5，或者两者都等于 5，则表达式为 true。事实上，如果 x 等于 5，编译器根本不会检查 y。

### NOT 运算符

逻辑 NOT 语句会反转一个普通表达式，如果表达式为 false 则返回 true，如果表达式为 true 则返回 false。以下是使用该运算符的语句：

```
if ( !(grade < 70) )
```

如果 grade 大于或等于 70，则该表达式为 true，否则为 false。Grader 和 NewGrader 程序使用表达式 grade >= 70 来检查及格成绩。这个 NOT 表达式通过查找不小于 70 的成绩来完成同样的事情。

### 关系运算符优先级

关系运算符和逻辑运算符（与其他运算符一样）返回 true 或 false 值，并具有确定先求值哪些关系的优先级顺序。在确定如下语句的值时，这一点很重要：

```
if ( x > 5 && y > 5 || z > 5)
```

逻辑 AND 和 OR 运算符具有相同的优先级，因此按从左到右的顺序求值。要使该表达式为 true，x 和 y 必须都大于 5，或者 z 必须大于 5。

可以使用括号来强制不同的顺序：

```
if ( x > 5 && ( y > 5 || z > 5) )
```

要使该表达式为 true，x 必须大于 5，并且 y 或 z 中必须有一个大于 5。

**NOTE**

在复杂的逻辑表达式中使用额外的括号是个好主意，以澄清语句的作用。逻辑运算符的从左到右优先级对编译器来说易于理解，但对程序员来说并不总是清晰。目标始终应该是编写既能工作又易于理解的程序。

## 棘手的表达式值

表达式产生 true 或 false 值。在 C++ 中，值 0 也被视为 false，任何其他值都被视为 true。一些 C++ 程序员在 if 语句中利用这一特性：

```cpp
if (zombies)
    std::cout << "There are " << x << " zombies left\n";
```

当 zombies 等于 0 时，if 表达式为 false，不会显示僵尸数量。当 zombies 等于任何其他数字时，表达式为 true，会显示数量。这段代码与以下代码相同：

```cpp
if (zombies != 0)
    std::cout << "There are " << x << " zombies left\n";
```

这两种语句在 C++ 中都是允许的，但后者更清晰。良好的编程实践是将前一种方法保留用于真正的逻辑测试，而不是用于测试非零值。

以下两条语句也等价：

```cpp
if (!x)
if (x == 0)
```

当 x 等于 0 时，这两条语句都为 true。第二条语句稍微容易理解一些。

## 总结

在这一小时中，你学习了语句、表达式和运算符，这些是 C++ 程序的基本构建块。

语句是执行特定任务的单行代码。一个程序由数百、数千甚至数百万条语句组成。每条语句都以分号结尾。

表达式是产生值的语句或语句的一部分。该值可以使用赋值运算符 = 赋给变量。

