

if 语句中的表达式只有在 x 既大于等于 20 又小于等于 40 时才为真。x 的值必须在 20 到 40 的范围内，该表达式才为真。

要检查一个数字是否在范围之外，最好使用 || 运算符。以下语句用于判断 x 的值是否在 20 到 40 的范围之外：

```
if ((x < 20) || (x > 40))
cout << x << " is outside the acceptable range.\n";
```

重要的是不要混淆这些逻辑运算符的逻辑。例如，以下 if 语句永远不会测试为真：

```
if ((x < 20) && (x > 40))
cout << x << " is outside the acceptable range.\n";
```

显然，x 不可能同时小于 20 且大于 40。

> NOTE: C++ 不允许使用 5 < x < 20 这样的表达式来检查数值范围。相反，您必须使用逻辑运算符连接两个关系表达式，如前面所讨论的。

## 检查点

4.23 下面的真值表显示了由逻辑运算符连接的 true 和 false 值的各种组合。通过指示此类组合的结果是 true 还是 false 来完成表格。

| 逻辑表达式 | 结果（true 或 false） |
|---|---|
| true && true | |
| true && false | |
| false && false | |
| true || false | |
| true || true | |
| false || false | |
| !true | |
| !false | |

4.24 如果 a = 2，b = 4，c = 6，请指出以下每个条件是 true 还是 false：
A) (a == 4) || (b > 2)
B) (6 <= c) && (a > 3)
C) (1 != b) && (c != 3)
D) (a >= -1) || (a <= b)
E) !(a > 2)

4.25 如果 a = 2，b = 4，c = 6，以下表达式是 true 还是 false？
(b > a) || (b > c) && (c == 5)

4.26 使用 ! 运算符重写以下内容，使逻辑保持不变。
if (activeEmployee == false)

## 4.8 验证用户输入

CONCEPT：只要程序的用户输入错误数据，程序就会产生错误输出。程序应编写为过滤掉错误输入。

计算机界有一句名言：“垃圾进，垃圾出。”程序输出的完整性仅取决于其输入，因此您应努力确保垃圾数据不会进入您的程序。输入验证是检查用户提供给程序的信息并确定其是否有效的过程。一个好的程序应该给出关于可接受输入类型的明确说明，但仍不应假设用户已遵循这些说明。以下是程序执行的输入验证的几个示例：

- 检查数字以确保它们在可能值的范围内。例如，一周有 168 小时。一个人在一周内工作时间不可能超过 168 小时。
- 检查值的“合理性”。虽然一个人每周工作 168 小时在理论上可能，但不太可能。
- 检查从菜单或其他选项集中选择的项目，以确保它们是可用选项。
- 检查变量是否可能引起问题的值，例如除以零。

程序 4-16 是一个测试评分程序，它拒绝任何小于 0 或大于 100 的分数。

### 程序 4-16

```
// This test scoring program does not accept test
// scores that are less than 0 or greater than 100.
#include <iostream>
using namespace std;

int main()
{
   // Constants for grade thresholds
   const int A_SCORE = 90,
             B_SCORE = 80,
             C_SCORE = 70,
             D_SCORE = 60,
             MIN_SCORE = 0,   // Minimum valid score
             MAX_SCORE = 100; // Maximum valid score

   int testScore;   // Holds the user entered numeric test score

   // Get the numeric test score
   cout << "Enter your numeric test score and I will\n"
        << "tell you the letter grade you earned: ";
   cin >> testScore;
Program 4-16 (continued)
23 // Check if the input is valid
24 if (testScore >= MIN_SCORE && testScore <= MAX_SCORE)
25 {
26 // The score is valid, so determine the letter grade
27 if (testScore >= A_SCORE)
28 cout << "Your grade is A.\n";
29 else if (testScore >= B_SCORE)
30 cout << "Your grade is B.\n";
31 else if (testScore >= C_SCORE)
32 cout << "Your grade is C.\n";
33 else if (testScore >= D_SCORE)
34 cout << "Your grade is D.\n";
35 else
36 cout << "Your grade is F.\n";
37 }
38 else
39 {
40 // An invalid score was entered
41 cout << "That is an invalid score. Run the program\n"
42 << "again and enter a value in the range of\n"
43 << MIN_SCORE << " through " << MAX_SCORE << ".\n";
44 }
45 return 0;
46 }
```

**使用粗体显示的示例输入的程序输出**
输入您的数字测试分数，我将
告诉您您获得的字母等级： -1[Enter]
这是一个无效分数。运行程序
并输入范围内的值
0 到 100。

**使用粗体显示的不同示例输入的程序输出**
输入您的数字测试分数，我将
告诉您您获得的字母等级： 81[Enter]
您的等级是 B。

在第 5 章中，您将学习验证输入数据的更好方法。

## 4.9 关于块和作用域的更多内容

**CONCEPT：** 变量的作用域限于定义它的块。

C++ 允许您在程序中几乎任何位置创建变量。定义函数的所有变量在函数顶部（即标记函数体开始的左大括号之后）是一种常见做法。但是，尤其是在较长的程序中，变量有时会定义在使用它们的程序部分附近。只要在使用之前定义它们，这是被允许的。

您在本章前面已经学过，用花括号括起来的一个或多个编程语句定义了一个代码块。函数 main 的主体必须用花括号括起来，是一个代码块。与 if/else 语句关联的语句集也是如此。每当在块内定义变量时（您可以在任何块内定义变量），其作用域是从其定义到块的右大括号之间的程序部分。因此，在函数顶部定义的变量的作用域基本上是整个函数，而在内部块中定义的变量的作用域只是该块。

程序 4-17 在后面定义其变量。

### 程序 4-17

```
// This program determines whether or not an applicant qualifies
// for a loan. It demonstrates late variable declaration, and
// even has a variable defined in an inner block.
#include <iostream>
using namespace std;

int main()
{
   // Constants for minimum income and years
   const double MIN_INCOME = 35000.0;
   const int MIN_YEARS = 5;

   // Get the annual income
   cout << "What is your annual income? ";
   double income;       // Variable definition
   cin >> income;

   if (income >= MIN_INCOME)
   {
      // Income is high enough, so get years at current job
      cout << "How many years have you worked at your current job? ";
      int years;         // Variable defined inside the if block
      cin >> years;

      if (years > MIN_YEARS)
         cout << "\nYou qualify.\n";
      else
         cout << "\nYou must have been employed for more than "
              << MIN_YEARS << " years to qualify.\n";
   }
   else
   {   // Income is too low
      cout << "\nYou must earn at least $" << MIN_INCOME
           << " to qualify.\n";
   }
   return 0;
}
```

在程序 4-17 中，income 变量在第 16 行定义，位于标记构成 main 函数主体的代码块的花括号内。因此，其作用域（即可以使用它的程序部分）包括第 16 行到第 38 行。这些行是从定义点直到关闭 main 函数的右大括号。years 变量在第 24 行定义，位于标记由 if 语句有条件执行的代码块的花括号内。因此，其作用域仅包括第 24 行到第 31 行。这些行是从定义点直到关闭 if 块的右大括号。像这样在一组花括号内定义的变量被认为具有局部作用域或块作用域。它们在定义之前或在其定义所在块的右大括号之后不可见，也无法使用。

> NOTE：当程序运行并进入构成变量作用域的代码部分时，据说该变量进入作用域。这仅意味着变量现在可见，程序可以引用它。同样，当变量离开作用域时，它可能不再被使用。

### 同名变量

当一个块嵌套在另一个块内部时，内部块中定义的变量可能与外部块中定义的变量同名。这通常不被认为是个好主意，因为它可能导致混淆。但是，这是被允许的。当内部块中的变量进入作用域时，外部块中的变量会变为“隐藏”且无法使用。程序 4-18 说明了这一点。

```
Program 4-18

1 // This program uses two variables with the same name.
2 #include <iostream>
3 using namespace std;
4 
5 int main()
6 {
7    int number; // Define a variable named number
8 
9    cout << "Enter a number greater than 0: ";
10   cin >> number;
11 
12   if (number > 0)
13   {
14      int number; // Define another variable named number
15 
16      cout << "Now enter another number: ";
17      cin >> number;
18      cout << "The second number you entered was ";
19      cout << number << endl;
20   }
21   cout << "Your first number was " << number << endl;
22   return 0;
23 }
```
