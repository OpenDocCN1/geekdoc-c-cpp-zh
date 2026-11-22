

## 计算百分比折扣

另一种常见的计算是确定百分比折扣。例如，假设一家零售企业销售一件标价为 $59.95 的商品，并计划举行促销，该商品价格将降低 20%。你被要求编写一个程序来计算该商品的售价。

要确定售价，需执行两个计算：

- 首先，计算折扣金额，即商品原价的 20%。
- 其次，从商品原价中减去折扣金额，即可得到售价。

### 程序 23

```cpp
// This program calculates the sale price of an item
// that is regularly priced at $59.95, with a 20 percent
// discount subtracted.
#include <iostream>
using namespace std;

int main()
{
   // Variables to hold the regular price, the
   // amount of a discount, and the sale price.
   double regularPrice = 59.95, discount, salePrice;

   // Calculate the amount of a 20% discount.
   discount = regularPrice * 0.2;

   // Calculate the sale price by subtracting the
   // discount from the regular price.
   salePrice = regularPrice - discount;

   // Display the results.
   cout << "Regular price: $ " << regularPrice << endl;
   cout << "Discount amount: $ " << discount << endl;
   cout << "Sale price: $ " << salePrice << endl;
   return 0;
}
```

### 程序输出

原价：$59.95
折扣金额：$11.99
售价：$47.96

第 11 行定义了三个变量。regularPrice 变量保存商品的原价，并初始化为 59.95。discount 变量将在计算后保存折扣金额。salePrice 变量将保存商品的售价。

第 14 行通过将 regularPrice 乘以 0.2 来计算 20% 的折扣金额。结果存储在 discount 变量中。第 18 行通过从 regularPrice 中减去 discount 来计算售价。结果存储在 salePrice 变量中。第 21 至 23 行的 cout 语句显示商品的原价、折扣金额和售价。

## 聚光灯下：

### 使用取模运算符和整数除法

取模运算符（%）出奇地有用。例如，假设你需要提取一个数字的最右边一位。如果将一个数字除以 10，余数就是最右边的一位。例如，123 / 10 = 12，余数为 3。在计算机程序中，你会使用取模运算符来执行此操作。回顾一下，取模运算符用一个整数除以另一个整数，并给出余数。程序 24 演示了这一点。该程序提取数字 12345 的最右边一位。

### 程序 24

```cpp
// This program extracts the rightmost digit of a number.
#include <iostream>
using namespace std;

int main()
{
   int number = 12345;
   int rightmost = number % 10;

   cout << "The rightmost digit in "
        << number << " is "
        << rightmost << endl;

   return 0;
}
```

### 程序输出

12345 中的最右边一位是 5

有趣的是，表达式 number % 100 将给出 number 中的最右边两位数字，表达式 number % 1000 将给出 number 中的最右边三位数字，以此类推。

取模运算符（%）在许多其他情况下也很有用。例如，程序 25 将 125 秒转换为等效的分钟数和秒数。

### 程序 25

```cpp
// This program converts seconds to minutes and seconds.
#include <iostream>
using namespace std;

int main()
{
   // The total seconds is 125.
   int totalSeconds = 125;

   // Variables for the minutes and seconds
   int minutes, seconds;

   // Get the number of minutes.
   minutes = totalSeconds / 60;

   // Get the remaining seconds.
   seconds = totalSeconds % 60;

   // Display the results.
   cout << totalSeconds << " seconds is equivalent to\n";
   cout << "Minutes: " << minutes << endl;
   cout << "Seconds: " << seconds << endl;
   return 0;
}
```

### 程序输出

125 秒等效于：
分钟：2
秒：5

让我们仔细看看代码：

- 第 8 行定义一个名为 `totalSeconds` 的 `int` 变量，并初始化为 125。
- 第 11 行声明 `int` 变量 `minutes` 和 `seconds`。
- 第 14 行计算指定秒数中的分钟数。每分钟有 60 秒，因此该语句将 `totalSeconds` 除以 60。请注意，此语句中执行的是整数除法。`totalSeconds` 和数字字面量 60 都是整数，因此除法运算符将返回整数结果。这是有意为之，因为我们想要没有小数部分的分钟数。
- 第 17 行计算剩余的秒数。每分钟有 60 秒，因此该语句使用 `%` 运算符将 `totalSeconds` 除以 60，并得到除法的余数。结果是剩余的秒数。
- 第 20 至 22 行显示分钟数和秒数。

## 检查点

- 21 以下赋值语句是有效还是无效？如果无效，为什么？
  72 = amount;

- 22 你将如何将以下定义合并为一条语句？
  int x = 7;
  int y = 16;
  int z = 28;

- 23 以下程序有什么问题？你将如何更正它？
  ```cpp
  #include <iostream>
  using namespace std;
  int main()
  {
      number = 62.7;
      double number;
      cout << number << endl;
      return 0;
  }
  ```

- 24 以下是整数除法还是浮点除法的示例？portion 中将存储什么值？
  portion = 70 / 3;

## 15 注释

**概念：** 注释是对程序行或部分进行说明的笔记，用于记录程序。注释是程序的一部分，但编译器会忽略它们。它们面向可能阅读源代码的人。

可能会让你惊讶的是，程序中最重要的部分之一对程序的运行方式完全没有影响。事实上，编译器会忽略程序的这一部分。当然，我指的是注释。

作为初学者程序员，你可能会抗拒在程序中大量编写注释的想法。毕竟，编写真正能运行的代码似乎更有成效！然而，养成用描述性注释彻底标注代码的习惯至关重要。现在可能需要花更多时间，但这几乎肯定会在未来节省时间。

想象一下，你编写了一个中等复杂度的程序，包含大约 8000 到 10000 行 C++ 代码。当你编写完代码并成功调试后，你高兴地把它搁置一旁，转而进行下一个项目。十个月后，有人要求你修改该程序（或者更糟的是，追查并修复一个难以捉摸的 bug）。你打开包含源代码的文件，盯着成千上行如今完全看不懂的语句。要是你当初给自己留下一些解释程序代码的注释就好了。当然，现在为时已晚。剩下要做的就是决定哪项更省时：弄懂旧程序，还是完全重写它！

这个场景听起来可能很极端，但你肯定不希望它发生在你身上。现实世界中的程序庞大而复杂。文档齐全的代码会让你的生活更轻松，更不用说未来可能需要阅读你代码的其他程序员了。

### 单行注释

你已经看到在 C++ 程序中放置注释的一种方法。你只需在想要注释开始的地方放置两个正斜杠（//）。编译器会忽略从该点到行尾的所有内容。程序 26 显示注释可以随意放置在程序中。

### 程序 26

```cpp
// PROGRAM: PAYROLL.CPP
// Written by Herbert Dorfmann
// This program calculates company payroll
// Last modification: 8/20/2014
#include <iostream>
using namespace std;

int main()
{
   double payRate; // Holds the hourly pay rate
   double hours; // Holds the hours worked
   int employNumber; // Holds the employee number
(The remainder of this program is left out.)
```

除了说明谁编写了程序和描述变量的用途外，注释还可以用来解释代码中的复杂过程。

### 多行注释

C++ 中的第二种注释是多行注释。多行注释以 /*（正斜杠后跟星号）开始，以 */（星号后跟正斜杠）结束。这些标记之间的所有内容都会被忽略。程序 27 说明了如何使用多行注释。请注意，多行注释在第 1 行以 /* 符号开始，在第 6 行以 */ 符号结束。

### 程序 27

```
/*
   PROGRAM: PAYROLL.CPP
   Written by Herbert Dorfmann
   This program calculates company payroll
   Last modification: 8/20/2014
*/
#include <iostream>

