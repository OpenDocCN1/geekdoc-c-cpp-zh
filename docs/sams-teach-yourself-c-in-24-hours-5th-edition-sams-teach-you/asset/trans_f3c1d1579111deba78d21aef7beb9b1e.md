

## 表 4.2 关系运算符

| 名称 | 运算符 | 示例 | 求值结果 |
|---|---|---|---|
| 等于 | == | 100 == 50; | false |
| | | 50 == 50; | true |
| 不等于 | != | 100 != 50; | true |
| | | 50 != 50; | false |
| 大于 | > | 100 > 50; | true |
| | | 50 > 50; | false |
| 大于或等于 | >= | 100 >= 50; | true |
| | | 50 >= 50; | true |
| 小于 | < | 100 < 50; | false |
| | | 50 < 50; | false |
| 小于或等于 | <= | 100 <= 50; | false |
| | | 50 <= 50; | true |

如果你有名为 myAge 和 yourAge 的整型变量，表达式 myAge == yourAge 用于判断它们是否相等。下面的语句使用了这个表达式：

```
std::cout << (myAge == yourAge) << '\n';
```

如果相等，该语句显示 1；如果不相等，则显示 0。

许多初学 C++ 的程序员会将赋值运算符 = 与相等运算符 == 混淆，这可能会给程序引入难以发现的错误。当你在更适合使用相等运算符的场景中使用赋值运算符时，编译器可能会给出警告，但有时直到程序运行结果不符合预期时才会被发现。

## if-else 条件语句

迄今为止你创建的程序都按从上到下的顺序逐行执行。if 关键字使得仅在满足条件时才运行代码成为可能，例如判断两个变量是否相等、某个变量是否大于特定值，或者一个 bool 变量的值是否为 true。

下面的 if 语句仅当名为 zombies 的整型变量满足特定条件时才显示一条消息：

```
if (zombies == 0)
    std::cout << "No more zombies!\n";
```

如果 zombies 变量等于 0，这段代码会显示 "No more zombies!"。括号内的表达式是条件。如果表达式为 true，则执行 if 后面的语句；如果为 false，则跳过该语句。

例如，如果运行这段代码时 zombies 变量等于 25，则不会显示任何内容。

条件代码要被执行，表达式必须为 true。由于 bool 变量可以是 true 或 false，因此可以将其用作条件：

```
bool run = true;
if (run)
    std::cout << "Running\n";
```

仅当 bool 变量 run 等于 true 时，这段代码才会显示文本 "Running"。

### else 子句

如果 if 条件为 true，程序可以执行一条语句；如果为 false，则执行另一条语句。else 关键字用于标识条件为 false 时要执行的语句：

```
if (zombies == 0)
    std::cout << "No more zombies!\n";
else
    std::cout << "Beware the zombie apocalypse!\n";
```

清单 4.3 中的 Grader 程序演示了条件语句的用法。

### 清单 4.3 Grader.cpp 的完整文本

```cpp
#include <iostream>

int main()
{
    int grade;
    std::cout << "Enter a grade (1-100): ";
    std::cin >> grade;

    if (grade >= 70)
        std::cout << "\nPass\n";
    else
        std::cout << "\nFail\n";

    return 0;
}
```

该程序使用第 1 行指令所包含的输入-输出库的另一部分：std::cin 函数，用于获取一行用户输入。第 6 行向用户显示查询：“Enter a grade (1-100)。”第 7 行使用 std::cin 从用户处收集输入，并将其存储在整型变量 grade 中。

Grader 根据用户输入的成绩显示不同的输出。这种变化利用了第 9-12 行中的 if-else 条件语句。

以下是其输出示例：

```
Enter a grade (1-100): 68
Fail
```

### 复合 if 语句

复合语句可以用在代码中任何可以放置单条语句的地方。if 和 if-else 条件语句后面通常跟着复合语句：

```
if (zombies == 0)
{
    std::cout << "No more zombies!\n";
    score += 5000;
}
```

当 zombies 等于 0 时，这段代码会做两件事：显示 "No more zombies!"，并向变量 score 添加 5000。如果 zombies 不等于 0，则这两件事都不会发生。

任何语句都可以与 if 条件语句一起使用，包括另一个 if 条件语句、子句，甚至另一个 if 或 else 语句。

清单 4.4 中的 NewGrader 程序扩展了 Grader，为 A、B 和 C 成绩显示不同的消息。

### 清单 4.4 NewGrader.cpp 的完整文本

```cpp
#include <iostream>
using namespace std;

int main()
{
   int grade;
   std::cout << "Enter a grade (1-100): ";
   std::cin >> grade;

   if (grade >= 70)
   {
      if (grade >= 90)
      {
         std::cout << "\nPass with an A grade\n";
         return 0;
      }
      if (grade >= 80)
      {
         std::cout << "\nPass with a B grade\n";
         return 0;
      }
      std::cout << "\nPass with a C grade\n";
   }
   else
      std::cout << "\nFail\n";

   return 0;
}
```

NewGrader 程序有一个主 if-else 条件语句，用于处理用户输入的成绩是否大于或等于 70 的情况。

第 10-22 行处理 70 分或更高的成绩。两个 if 语句分别涵盖 90 分或更高以及 80 分或更高的成绩，并显示 "Pass with an A grade" 或 "Pass with a B grade"。显示消息后，`return 0` 语句会立即结束 main() 函数，从而结束程序。

如果程序在到达第 21 行时仍在运行，则会显示消息 "Pass with a C grade"。

else 条件语句与第 9 行的 if 配对。它涵盖低于 70 分的成绩，并显示消息 "Fail."。

以下是该程序的示例输出：

```
Enter a grade (1-100): 99
Pass with an A grade
```

NewGrader 程序仅在复合语句周围使用花括号。else 条件语句后面跟着一条单语句，因此不需要花括号。

有些程序员总是会在条件语句和其他代码块中使用花括号，即使不需要也一样：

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

编译器允许这样做，并且使 if 和 else 代码块在视觉上更加清晰。它还可以避免在将单条语句通过添加新行转换为复合语句时出现的错误，但程序员忘记将其括在花括号内。

> 请记住，空格和缩进对你作为程序员来说很有意义，但对编译器来说完全没有意义。它不关心 if 语句如何对齐。

## 逻辑运算符

迄今所使用的 if-else 条件语句都只有一个表达式作为条件。可以使用逻辑运算符 &&（也称为 AND）和 ||（OR）来测试多个条件。逻辑运算符 !（NOT）用于测试表达式是否为 false。这些运算符列于表 4.3 中。

| 运算符 | 符号 | 示例 |
| :--- | :--- | :--- |
| AND | && | grade >= 70 && grade < 80 |
| OR | || | grade > 100 || grade < 1 |
| NOT | ! | !grade >= 70 |

### AND 运算符

逻辑 AND 运算符对两个表达式求值。如果两个表达式都为 true，则逻辑 AND 表达式也为 true。请考虑以下语句：

```
if ((x == 5) && (y == 5))
```

如果 x 和 y 都等于 5，则表达式为 true。如果 x 或 y 中任何一个不等于 5，则表达式为 false。两边都必须为 true，整个表达式才为 true。

### OR 运算符

逻辑 OR 运算符对两个表达式求值，如果其中任何一个为 true，则表达式为 true：

```
if ( (x == 5) || (y == 5) )
```

如果 x 或 y 中任何一个等于 5，或者两者都等于 5，则表达式为 true。事实上，如果 x 等于 5，编译器根本不会检查 y。

### NOT 运算符

逻辑 NOT 语句会反转一个普通表达式，如果表达式为 false 则返回 true，如果表达式为 true 则返回 false。下面是一个使用 NOT 的语句示例：

```
if ( !(grade < 70) )
```

如果 grade 大于或等于 70，则该表达式为 true，否则为 false。Grader 和 NewGrader 程序使用表达式 grade >= 70 来检查及格成绩。这个 NOT 表达式通过查找不小于 70 的成绩来完成相同的操作。

### 关系运算符优先级

关系运算符和逻辑运算符（与其他运算符一样）返回 true 或 false 值，并具有确定先求值哪些关系的优先级顺序。在确定如下语句的值时，这一点很重要：

```
if ( x > 5 && y > 5 || z > 5 )
```

逻辑 AND 和 OR 运算符具有相同的优先级，因此按从左到右的顺序求值。要使该表达式为 true，x 和 y 必须都大于 5，或者 z 必须大于 5。

可以使用括号来强制不同的顺序：

```
if ( x > 5 && ( y > 5 || z > 5 ) )
```

