

```cpp
11   else if (testscore > 90)
12       grade = 'B';
13   else if (testscore > 80)
14       grade = 'B'; // we get this far, testscore must be <= 90
15
16   else
17       grade = 'F';
18
19   // Display the letter grade
20   cout << "Your grade is " << grade << endl;
21
22   return 0;
23 }
```

程序输出，示例输入以粗体显示
输入你的数字测试分数，我会告诉你你获得的字母等级：88[回车]
你获得的字母等级：B

-2 是无效分数。
请输入 0 到 100 之间的分数。

输入你的数字测试分数，我会告诉你你获得的字母等级：61[回车]
你获得的字母等级：D

在第 5 章中，你将学习一种更好的方法来验证输入数据。

## 4.9 关于变量定义和作用域的更多内容

概念：变量的作用域限于定义它的块。

C++ 允许你在程序中几乎任何位置创建变量。将所有变量都定义在函数顶部是一种常见做法；然而，程序顶部的变量有时也会定义在程序中使用它们的附近。这使得变量的用途更加明显。程序 4-17 是程序 4-13 的修改版，用于确定用户是否符合贷款资格。请注意，变量 income 和 years 已被移至程序中较后的位置。

### 程序 4-17

```cpp
// This program determines whether or not an applicant qualifies
// for a loan. It demonstrates late variable declaration.
#include <iostream>
using namespace std;

int main()
{
    // Get the annual income and years on the job.
    double income; // What is your annual income?
    int years; // How many years have you worked at
    // your current job?
    cout << "What is your annual income? ";
    cin >> income;
    cout << "How many years have you worked at your current job? ";
    cin >> years;
    // Determine if the applicant qualifies for a loan
    if ((income >= 35000 || years > 5))
    {
        cout << "You qualify.";
        cout << "You must earn at least $35,000 or have been";
        cout << "employed for more than 5 years.";
    }
    return 0;
}
```

回顾第 2 章的内容，变量的作用域定义为可以使用该变量的程序部分。在程序 4-17 中，income 变量的作用域是程序中第 10 行到第 25 行的部分。years 变量的作用域是程序中第 15 行到第 25 行的部分。

变量 income 和 years 是在函数 main 的花括号内定义的。在一组花括号内定义的变量据说具有局部作用域或块作用域。它们只能在从定义处到块的结束花括号之间的程序部分中使用。

你可以在任何块内定义变量。例如，请看程序 4-18。这个贷款程序的版本在内部块中定义了变量 years

### 程序 4-18

```cpp
// This program determines whether or not an applicant qualifies
// for a loan. It demonstrates a variable defined in an inner block.
//
#include <iostream>
using namespace std;

int main()
{
   // Get annual income
   double income;      // Variable defined in main
   cout << "What is your annual income? ";
   cin >> income;

   if (income >= 35000)
   {
      // Get years employed at current job.
      cout << "How many years have you worked at "
           << "your current job? ";
      int years;        // Variable defined inside the if block
      cin >> years;

      if (years > 5)
         cout << "You qualify.\n";
      else
         cout << "You must have been employed for "
              << "more than 5 years to qualify.\n";
   }
   else
      cout << "You must earn at least $35,000 to qualify.\n";
   return 0;
}
```

years 的作用域是程序中从第 17 行到第 24 行的部分，从其定义点到其定义所在块的结束。在定义之前或在块的结束花括号之后，该变量都不可见。这对于在一组花括号内定义的任何变量都成立。

注意：当程序运行并进入构成变量作用域的代码部分时，据说该变量进入作用域。这仅仅意味着变量现在可见，程序可以引用它。同样，当变量离开作用域时，它将不再可用。

### 同名变量

当一个块嵌套在另一个块内部时，内部块中定义的变量可能与外部块中定义的变量具有相同的名称。然而，只要内部块中的变量可见，外部块中的变量就会被隐藏。程序 4-19 说明了这一点。

### 程序 4-19

```cpp
// This program uses two variables with the same name.
#include <iostream>
using namespace std;

int main()
{
   int number;      // Define a variable named number

   cout << "Enter a number greater than 0: ";
   cin >> number;

   if (number > 0)
   {
      int number;   // Define another variable named number

      cout << "Now enter another number: ";
      cin >> number;  // This uses the newly declared number
      cout << "The second number you entered was ";
      cout << number << endl;
   }
   cout << "Your first number was " << number << endl;
   return 0;
}
```

程序输出，示例输入以粗体显示
输入一个大于 0 的数字：[回车]
5 [回车]
你输入的第二个数字是
你输入的第一个数字是
你输入的第二个数字是

程序 4-19 有两个名为 number 的独立变量。内部块（属于 if 语句）中的 cin 和 cout 语句只能处理在该块中定义的 number 变量。一旦程序离开该块，内部 number 就会离开作用域，从而显露出外部 number 变量。

警告！虽然在嵌套块中定义变量是完全可以接受的，但你应该避免给它们起与外部块中变量相同的名称。很容易将一个变量与另一个混淆。

4.25 编写一个 if 语句，如果变量 speed 不在 0 到 200 的范围内，则打印消息“数字无效”。

4.26 以下程序骨架要求用户输入两个数字，然后将它们相乘。第一个应该是负数，第二个应该是正数。为两个数字编写输入验证代码。

```cpp
#include <iostream>
using namespace std;

int main()
{
    int first, second, result;

    cout << "Enter a negative integer: ";
    cin >> first;

    cout << "Enter a positive integer: ";
    cin >> second;

    // Write input validation code

    result = first * second;
    cout << first << " x " << second << " = " << result << endl;

    return 0;
}
```

4.27 找出并修复以下程序中的错误。

```cpp
#include <iostream>
using namespace std;

int main()
{
    cout << "This program calculates the area of a ";
    cout << "square. Enter the length of a ";
    cin >> side;
    area = side * side;
    cout << "Enter the width: ";
    cin >> length;
    cout << "The area is " << area << endl;
    return 0;
}
```

4.28 如果为 test1 输入 40，为 test2 输入 30，以下程序将打印什么？

```cpp
using namespace std;
int main()
{
    cout << "Enter your first test score: ";
    cin >> test1;
    cout << "Enter your second test score: ";
    cin >> test2;

    if (test1 > test2)
        cout << "test1\n";
    else if (test2 > test1)
        cout << "test2\n";
    else
        cout << "test1 == test2\n";
    }
    sum = test1 + test2;
    cout << "Sum: " << sum << endl;
    cout << "Avg: " << sum / 2 << endl;
    cout << "Min: " << min << endl;
    cout << "Max: " << max << endl;

    return 0;
}
```

## 4.10 比较字符和字符串

概念：关系运算符也可用于比较字符和字符串对象。

本章前面你学习了使用关系运算符比较数值。它们也可以用于比较字符和字符串对象。

### 比较字符

如你在第 3 章中所学，字符在内存中实际上是作为整数存储的。在大多数系统上，这个整数是字符的 ASCII 值。例如，字母 'A' 由数字 65 表示，字母 'B' 由数字 66 表示，依此类推。表 4-11 显示了一些常用字符对应的 ASCII 码。

表 4-11 常用字符的 ASCII 值

