

## 程序输出

```
( 3928)
(   91.5)
( John J. Smith)
```

程序 3-18 可用于说明以下要点：

- 浮点数的字段宽度包括小数点的位置。
- 字符串的字段宽度包括字符串中的所有字符，包括空格。
- 字段中打印的值默认右对齐。这意味着它们与打印字段的右侧对齐，任何必须用于填充的空格都插入在值前面。

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_140_0.png)

## setprecision 操作符

浮点数值可以四舍五入到一定数量的有效数字（即精度），精度是小数点前后出现的数字总数。你可以通过使用 setprecision 操作符来控制浮点数值显示的有效数字位数。程序 3-19 显示了除法运算结果以不同有效数字位数显示的情况。

## 程序 3-19

```
1 // This program demonstrates how setprecision rounds a
2 // floating point value.
3 #include <iostream>
4 #include <iomanip>
5 using namespace std;
6
7 int main()
8 {
9    double quotient, number1 = 132.364, number2 = 26.91;
10
11   quotient = number1 / number2;
12   cout << quotient << endl;
13   cout << setprecision(5) << quotient << endl;
14   cout << setprecision(4) << quotient << endl;
15   cout << setprecision(3) << quotient << endl;
16   cout << setprecision(2) << quotient << endl;
17   cout << setprecision(1) << quotient << endl;
18
19   return 0;
}
```

## 程序输出

```
4.91877
4.9188
4.919
4.92
4.9
5
```

第一个值在第 12 行显示时未使用 `setprecision` 操作符。（默认情况下，示例中的系统以 6 位有效数字显示浮点数值。）随后的 `cout` 语句打印相同的值，但分别四舍五入到 5、4、3、2 和 1 位有效数字。

如果数字的值以少于 `setprecision` 指定的精度位数表示，则该操作符无效。在以下语句中，dollars 的值只有四位精度，因此两个 `cout` 语句打印的数字都是 24.51。

```
double dollars = 24.51;
cout << dollars << endl; // Displays 24.51
cout << setprecision(5) << dollars << endl; // Displays 24.51
```

表 3-11 显示了 `setprecision` 如何影响各种值的显示方式。

| 数字 | 操作符 | 显示的值 |
|---|---|---|
| 28.92786 | `setprecision(3)` | 28.9 |
| 21 | `setprecision(5)` | 21 |
| 109.5 | `setprecision(4)` | 109.5 |
| 34.28596 | `setprecision(2)` | 34 |

与字段宽度不同，精度设置将保持有效，直到更改为其他值。与所有格式化操作符一样，必须包含头文件 `iomanip` 才能使用 `setprecision`。

程序 3-20 展示了如何结合 `setw` 和 `setprecision` 操作符来完全控制浮点数的显示方式。

## 程序 3-20

```
// This program asks for sales figures for 3 days. The total
// sales are calculated and displayed in a table.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   double day1, day2, day3, total;

   // Get the sales for each day.
   cout << "Enter the sales for day 1: ";
   cin >> day1;
   cout << "Enter the sales for day 2: ";
   cin >> day2;
   cout << "Enter the sales for day 3: ";
   cin >> day3;

   // Calculate the total sales.
   total = day1 + day2 + day3;
21 //
22 // Display the sales figures.
23 cout << "\nSales Figures\n";
24 cout << "----------------\n";
25 cout << setprecision(5);
26 cout << "Day 1: " << setw(8) << day1 << endl;
27 cout << "Day 2: " << setw(8) << day2 << endl;
28 cout << "Day 3: " << setw(8) << day3 << endl;
29 cout << "Total: " << setw(8) << total << endl;
30
31 return 0;
32 }
```

## 以粗体显示示例输入的程序输出

Enter the sales for day 1: **321.57** [回车]
Enter the sales for day 2: **269.62** [回车]
Enter the sales for day 3: **307.77** [回车]

销售数据
----------------
第 1 天：321.57
第 2 天：269.62
第 3 天：307.77
总计：898.96

## fixed 操作符

setprecision 操作符有时会以不希望的方式让你感到惊讶。当数字的精度设置为较低值时，数字往往会以科学计数法打印。例如，以下是程序 3-20 在输入较大数字时的输出：

## 程序 3-20

```
**Program Output with Example Input Shown in Bold**
Enter the sales for day 1: **145678.99** [Enter]
Enter the sales for day 2: **205614.85** [Enter]
Enter the sales for day 3: **198645.22** [Enter]

Sales Figures
----------------
Day 1: 1.4568e+005
Day 2: 2.0561e+005
Day 3: 1.9865e+005
Total: 5.4994e+005
```

另一个流操作符 fixed，强制 cout 以定点表示法（即小数）打印数字。程序 3-21 展示了如何使用 fixed 操作符。

## 程序 3-21

```
// This program asks for sales figures for 3 days. The total
// sales are calculated and displayed in a table.

#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
    double day1, day2, day3, total;

    // Get the sales for each day.
    cout << "Enter the sales for day 1: ";
    cin >> day1;
    cout << "Enter the sales for day 2: ";
    cin >> day2;
    cout << "Enter the sales for day 3: ";
    cin >> day3;

    // Calculate the total sales.
    total = day1 + day2 + day3;

    // Display the sales figures.
    cout << "\nSales Figures\n";
    cout << "---------------\n";
    cout << setprecision(2) << fixed;
    cout << "Day 1: " << setw(8) << day1 << endl;
    cout << "Day 2: " << setw(8) << day2 << endl;
    cout << "Day 3: " << setw(8) << day3 << endl;
    cout << "Total: " << setw(8) << total << endl;
    return 0;
}
```

## 以粗体显示示例输入的程序输出

Enter the sales for day 1: **1321.87 [回车]**
Enter the sales for day 2: **1869.26 [回车]**
Enter the sales for day 3: **1403.77 [回车]**

销售数据
-------------
第 1 天：1321.87
第 2 天：1869.26
第 3 天：1403.77
总计：4594.90

第 25 行的语句使用了 fixed 操作符：

```
cout << setprecision(2) << fixed;
```

当使用 fixed 操作符时，随后打印的所有浮点数都将以定点表示法显示，小数点右侧的数字位数由 setprecision 操作符指定。

当 fixed 和 setprecision 操作符一起使用时，setprecision 操作符指定的值将是小数点后出现的数字位数，而不是有效数字的位数。例如，请看以下代码。

```
double x = 123.4567;
cout << setprecision(2) << fixed << x << endl;
```

因为使用了 fixed 操作符，setprecision 操作符将导致数字显示为小数点后两位。该值将显示为 123.46。

## showpoint 操作符

默认情况下，浮点数不显示尾随零，没有小数部分的浮点数也不显示小数点。

例如，请看以下代码。

```
double x = 123.4, y = 456.0;
cout << setprecision(6) << x << endl;
cout << y << endl;
```

cout 语句将产生以下输出。

```
123.4
456
```

虽然两个数都指定了六位有效数字，但两个数都没有显示尾随零。如果我们想让数字用尾随零填充，必须使用 showpoint 操作符，如以下代码所示。

```
double x = 123.4, y = 456.0;
cout << setprecision(6) << showpoint << x << endl;
cout << y << endl;
```

这些 cout 语句将产生以下输出。

```
123.400
456.000
```

> 注意：在大多数编译器中，当一起使用 setprecision 和 fixed 操作符时，会显示尾随零。

## left 和 right 操作符

通常输出是右对齐的。例如，请看以下代码。

```
double x = 146.789, y = 24.2, z = 1.783;
cout << setw(10) << x << endl;
cout << setw(10) << y << endl;
cout << setw(10) << z << endl;
```

