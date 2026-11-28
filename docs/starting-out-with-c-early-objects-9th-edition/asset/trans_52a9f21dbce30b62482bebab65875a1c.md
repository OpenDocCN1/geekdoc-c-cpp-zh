

## 程序 4-16（续）

```cpp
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

### 带有示例输入（以粗体显示）的程序输出

Enter your numeric test score and I will
tell you the letter grade you earned: -1[Enter]

That is an invalid score. Run the program
again and enter a value in the range of
0 到 100.

### 带有不同示例输入（以粗体显示）的程序输出

Enter your numeric test score and I will
tell you the letter grade you earned: 81[Enter]
Your grade is B.

在第 5 章中，你将学习一种更好的方法来验证输入数据。

## 4.9 关于块和作用域的更多内容

> 概念：变量的作用域仅限于定义它的块。

C++ 允许你在程序中几乎任何位置创建变量。一种常见的做法是在函数体开始处的左花括号后立即定义函数的所有变量。然而，尤其是在较长的程序中，变量有时会定义在程序中使用它们的附近。只要在使用之前定义它们，这是被允许的。

本章前面你学到过，用花括号括起来的一条或多条编程语句定义了一个代码块。函数 main 的函数体必须用花括号括起来，是一个代码块。if/else 语句中与 if 或 else 关联的一组语句也是如此。只要变量是在块内定义的（你可以在任何块内定义变量），其作用域就是从定义处到块的右花括号之间的程序部分。因此，在函数顶部定义的变量的作用域基本上是整个函数，而在内部块中定义的变量，其作用域仅限于该块。

程序 4-17 在后面定义其变量。

## 程序 4-17

```cpp
1 // This program determines whether or not an applicant qualifies
2 // for a loan. It demonstrates late variable declaration, and
3 // even has a variable defined in an inner block.
4 #include <iostream>
5 using namespace std;
6
7 int main()
8 {
9 // Constants for minimum income and years
10 const double MIN_INCOME = 35000.0;
11 const int MIN_YEARS = 5;
12
13 // Get the annual income
14 cout << "What is your annual income? ";
15
16 double income; // Variable definition
17 cin >> income;
18
19 if (income >= MIN_INCOME)
20 {
21 // Income is high enough, so get years at current job
22 cout << "How many years have you worked at your current job? ";
23
24 int years; // Variable defined inside the if block
25 cin >> years;
26
27 if (years > MIN_YEARS)
28 cout << "\nYou qualify.\n";
29 else
30 cout << "\nYou must have been employed for more than "
31 << MIN_YEARS << " years to qualify.\n";
32 }
33 else // Income is too low
34 {
35 cout << "\nYou must earn at least $" << MIN_INCOME
36 << " to qualify.\n";
37 }
38 return 0;
39 }
```

在程序 4-17 中，income 变量在第 16 行定义，位于标记构成 main 函数函数体的代码块的花括号内。因此，其作用域（即可以使用它的程序部分）包括第 16 行到第 38 行。这些行是从定义处到关闭 main 函数的花括号之间的行。years 变量在第 24 行定义，位于标记由 if 语句有条件执行的代码块的花括号内。因此，其作用域仅包括第 24 行到第 31 行。这些行是从定义处到关闭 if 块的花括号之间的行。像这样在一组花括号内定义的变量，被认为具有局部作用域或块作用域。它们在定义之前或在其定义所在的块的右花括号之后都不可见，也无法使用。

> 注意：当程序运行并进入构成变量作用域的代码部分时，可以说该变量 *进入作用域*。这仅仅意味着变量现在可见，程序可以引用它。同样，当变量 *离开作用域* 时，它就不再可以使用。

## 同名变量

当一个块嵌套在另一个块内部时，内部块中定义的变量可能与外部块中定义的变量同名。这通常不被认为是个好主意，因为它可能导致混淆。但是，这是被允许的。当内部块中的变量进入作用域时，外部块中的变量会变成“隐藏”状态，无法使用。程序 4-18 说明了这一点。

```cpp
// This program uses two variables with the same name.
#include <iostream>
using namespace std;

int main()
{
   int number;       // Define a variable named number

   cout << "Enter a number greater than 0: ";
   cin >> number;

   if (number > 0)
   {
      int number;   // Define another variable named number

      cout << "Now enter another number: ";
      cin >> number;
      cout << "The second number you entered was ";
      cout << number << endl;
   }
   cout << "Your first number was " << number << endl;
   return 0;
}
```

### 带有示例输入（以粗体显示）的程序输出

Enter a number greater than 0: 2[Enter]
Now enter another number: 7[Enter]
The second number you entered was 7
Your first number was 2

程序 4-18 有两个名为 number 的独立变量。一个在第 7 行在外部块中定义。另一个在第 13 行在内部块中定义。内部块（属于 if 语句）中的 cin 和 cout 语句只能处理在该块中定义的 number 变量。一旦程序离开该块，内部 number 就会离开作用域，外部 number 变量又会重新显现。

> 警告！虽然在嵌套块内定义变量是完全可以接受的，但你应该避免给它们起与外部块中变量相同的名字。很容易把一个变量和另一个搞混。

## 检查点

- 4.27 编写一个 if 语句，如果变量 speed 在 0 到 200 的范围内，则打印消息“The number is valid.”。
- 4.28 编写一个 if 语句，如果变量 speed 在 0 到 200 的范围之外，则打印消息“The number is not valid.”。
- 4.29 找出并修复以下代码段中的错误。

```cpp
cout << "This program calculates the area of a "
     << "rectangle. Enter the length: ";
cin >> length;
cin >> width;
int length, width, area;
area = length * width;
cout << "The area is " << area << endl;
```

## 4.10 关于字符和字符串的更多内容

概念：关系运算符也可用于比较字符和字符串对象。

本章前面你学习过使用关系运算符来比较数值。它们也可以用于比较字符和字符串对象。

### 比较字符

如你在第 3 章中所学，字符在内存中实际上是作为整数存储的。在大多数系统上，这个整数是字符的 ASCII 值。例如，字母 ‘A’ 由数字 65 表示，字母 ‘B’ 由数字 66 表示，以此类推。表 4-11 显示了与一些常用字符对应的 ASCII 数字。

| 字符 | ASCII 值 |
|---|---|
| '0'-'9' | 48-57 |
| 'A'-'Z' | 65-90 |
| 'a'-'z' | 97-122 |
| 空格 | 32 |
| 句号 | 46 |

每个字符，甚至空格，都有一个与之关联的 ASCII 码。请注意，大写字母 ‘A’-‘Z’ 的代码与小写字母 ‘a’-‘z’ 不同。请还注意，代表数字的字符（如 ‘1’ 或 ‘2’）的 ASCII 码与数字本身的值不同。有关所有字符 ASCII 值的完整表格可在附录 A 中找到。

比较两个字符时，实际上比较的是它们的 ASCII 值。‘A’ < ‘B’ 因为 ‘A’ 的 ASCII 值（65）小于 ‘B’ 的 ASCII 值（66）。同样，‘1’ < ‘2’ 因为 ‘1’ 的 ASCII 值（49）小于 ‘2’ 的 ASCII 值（50）。然而，如表 4-11 所示，小写字母的数字比大写字母大，因此 ‘a’ > ‘Z’。程序 4-19 展示了如何使用关系运算符比较字符。

## 程序 4-19

```cpp
// This program demonstrates how characters can
// be compared with the relational operators.
#include <iostream>
using namespace std;

int main()
{
   char ch;

   // Get a character from the user
   cout << "Enter a digit or a letter: ";
   ch = cin.get();

   // Determine what the user entered
   if (ch >= '0' && ch <= '9')
      cout << "You entered a digit.\n";
   else if (ch >= 'A' && ch <= 'Z')
      cout << "You entered an uppercase letter.\n";
   else if (ch >= 'a' && ch <= 'z')
      cout << "You entered a lowercase letter.\n";
   else
      cout << "That is not a digit or a letter.\n";
   return 0;
}
```

### 带有示例输入（以粗体显示）的程序输出

Enter a digit or a letter: **t**[Enter]
You entered a lowercase letter.

### 带有不同示例输入（以粗体显示）的程序输出

Enter a digit or a letter: **V**[Enter]
You entered an uppercase letter.

