

你也可以在定义变量时为其赋值。这称为 _初始化_。程序 2-18 展示了如何操作。

### 程序 2-18

```
// This program shows variable initialization.
#include <iostream>
using namespace std;

int main()
{
   int month = 2, days = 28;

   cout << "Month " << month << " has " << days << " days.\n";
   return 0;
}
```

### 程序输出

月份 2 有 28 天。

如你所见，这简化了程序并减少了程序员必须输入的语句数量。以下是执行初始化的其他定义语句示例。

```
double interestRate = 12.9;
char stockCode = 'D';
long customerNum = 459L;
```

当然，总是存在变体。C++ 允许你定义多个变量并仅初始化其中一些。以下是这样的定义示例：

```
int flightNum = 89, travelTime, departure = 10, distance;
```

变量 flightNum 被初始化为 89，departure 被初始化为 10。变量 travelTime 和 distance 保持未初始化状态。

## 2.12 作用域

> 概念：变量的作用域是程序中可以访问该变量的部分。

每个变量都有一个 _作用域_。变量的作用域是可以使用该变量的程序部分。定义变量作用域的规则很复杂，这里只向你介绍这个概念。在本书的其他部分，我们将重新讨论这个话题并进行展开。

你应该学习的作用域第一条规则是：变量不能在定义之前在程序的任何部分中使用。程序 2-19 说明了这一点。

### 程序 2-19

```
// This program can't find its variable.
#include <iostream>
using namespace std;

int main()
{
    cout << value; // ERROR! value not defined yet!
    int value = 100;
    return 0;
}
```

该程序无法工作，因为第 7 行尝试在变量定义之前将变量 value 的内容发送到 cout。编译器从上到下读取你的程序。如果它遇到在变量定义之前使用变量的语句，将会出错。要纠正程序，变量定义必须放在任何使用它的语句之前。

## 2.13 算术运算符

> 概念：有许多用于操作数值并执行算术运算的运算符。

C++ 提供了大量用于操作数据的运算符。通常，有三种类型的运算符：一元运算符、二元运算符和三元运算符。这些术语反映了运算符所需的操作数数量。

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_84_0.png)

一元运算符只需要一个操作数。例如，考虑以下表达式：
-5

当然，我们理解这表示负五的值。字面量 5 前面有减号。以这种方式使用时，减号称为取负运算符。由于它只需要一个操作数，它是一元运算符。

二元运算符使用两个操作数。赋值运算符属于此类。三元运算符，如你所料，需要三个操作数。C++ 只有一个三元运算符，将在第 4 章中讨论。

算术运算在编程中非常常见。表 2-9 显示了 C++ 中的常见算术运算符。

### 表 2-9 基本算术运算符

| 运算符 | 含义 | 类型 | 示例 |
|---|---|---|---|
| + | 加法 | 二元 | total = cost + tax; |
| - | 减法 | 二元 | cost = total - tax; |
| * | 乘法 | 二元 | tax = cost * rate; |
| / | 除法 | 二元 | salePrice = original / 2; |
| % | 取模 | 二元 | remainder = value % 3; |

这些运算符的工作方式可能与你预期的一样。加法运算符返回其两个操作数的和。在以下赋值语句中，变量 amount 将被赋值为 12：
amount = 4 + 8;

减法运算符返回其右操作数从左操作数减去的值。此语句将把 98 赋值给 temperature：
temperature = 112 - 14;

乘法运算符返回其两个操作数的乘积。在以下语句中，markup 被赋值为 3：
markup = 12 * 0.25;

除法运算符返回其左操作数除以右操作数的商。在下一条语句中，points 被赋值为 5：
points = 100 / 20;

警告！当除法语句的两个操作数都是整数时，该语句将执行整数除法。这意味着除法结果也将是整数。如果有余数，它将被丢弃。例如，在以下语句中，parts 被赋值为 5：
parts = 17 / 3;

这可能看起来是个麻烦，但实际上在某些程序中很有用。请记住，C++ 为你提供了解决几乎任何问题的工具！如果你想确保像上面所示的语句执行常规除法，请将其中一个数字表示为浮点数。以下是一个示例：
parts = 17.0 / 3;

在上述语句中，由于 17.0 被解释为浮点数，除法操作将返回一个浮点数。除法结果是 5.66667。

取模运算符仅适用于整数操作数，返回整数除法的余数。以下语句将 2 赋值给 leftOver：

```
leftOver = 17 % 3;
```

在第 3 章中，你将学习如何在更复杂的数学公式中使用这些运算符。目前我们将专注于它们的基本用法。例如，假设我们需要编写一个程序来计算并显示员工一周的总工资。工作周的正常工时为 40 小时，超过 40 小时的任何工时都被视为加班。员工正常工时每小时赚取 $18.25，加班工时每小时赚取 $27.78。该员工本周工作了 50 小时。以下伪代码算法显示了程序的逻辑。

```
Regular wages = base pay rate x regular hours
Overtime wages = overtime pay rate x overtime hours
Total wages = regular wages + overtime wages
Display the total wages
```

### 程序 2-20

```
// This program calculates hourly wages, including overtime.
#include <iostream>
using namespace std;

int main()
{
   double regularWages,
          basePayRate = 18.25,   // Base pay rate
          regularHours = 40.0,   // Hours worked less overtime
          overtimeWages,         // To hold overtime wages
          overtimePayRate = 27.78, // Overtime pay rate
          overtimeHours = 10,    // Overtime hours worked
          totalWages;            // To hold total wages

   // Calculate the regular wages.
   regularWages = basePayRate * regularHours;

   // Calculate the overtime wages.
   overtimeWages = overtimePayRate * overtimeHours;

   // Calculate the total wages.
   totalWages = regularWages + overtimeWages;

   // Display the total wages.
   cout << "Wages for this week are $" << totalWages << endl;
   return 0;
}
```

### 程序输出

本周工资为 $1007.8

让我们更仔细地查看该程序。正如注释中所述，有用于正常工资、基本工资率、正常工作工时、加班工资、加班工资率、加班工作工时和总工资的变量。

以下是第 16 行，它将 basePayRate 乘以 regularHours 并将结果存储在 regularWages 中：

```
regularWages = basePayRate * regularHours;
```

以下是第 19 行，它将 overtimePayRate 乘以 overtimeHours 并将结果存储在 overtimeWages 中：

```
overtimeWages = overtimePayRate * overtimeHours;
```

第 22 行将正常工资和加班工资相加并将结果存储在 totalWages 中：

```
totalWages = regularWages + overtimeWages;
```

第 25 行在屏幕上显示报告本周工资的消息。

## 聚焦：计算百分比和折扣

确定百分比是计算机编程中的常见计算。虽然 % 符号在一般数学中用于表示百分比，但大多数编程语言（包括 C++）不将 % 符号用于此目的。在程序中，你必须将百分比转换为浮点数，就像使用计算器一样。例如，50 百分比将写为 0.5，2 百分比将写为 0.02。

让我们看一个示例。假设你每月赚取 $6,000，并且你被允许将部分月总收入贡献给退休计划。你想确定如果你贡献毛工资的 5%、7% 或 10%，将有多少工资进入该计划。为了做出此确定，你编写了程序 2-21 中所示的程序。

### 程序 2-21

```
1 // This program calculates the amount of pay that
2 // will be contributed to a retirement plan if 5%,
3 // 7%, or 10% of monthly pay is withheld.
4 //#include <iostream>
5 using namespace std;
6
7 int main()
8 {
9 // Variables to hold the monthly pay and the
10 // amount of contribution.
11 double monthlyPay = 6000.0, contribution;
12
13 // Calculate and display a 5% contribution.
```

