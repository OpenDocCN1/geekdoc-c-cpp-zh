

直到控制变量 i 包含 -1 时才变为假，因此控制变量必须能够存储正数和负数。

```
for ( int i = 100; i >= 0; --i )
```

- c) 将控制变量从 7 变化到 77，步长为 7。

```
for ( unsigned int i = 7; i <= 77; i += 7 )
```

- d) 将控制变量从 20 递减到 2，步长为 2。

```
for ( unsigned int i = 20; i >= 2; i -= 2 )
```

- e) 将控制变量遍历以下值序列：2, 5, 8, 11, 14, 17。

```
for ( unsigned int i = 2; i <= 17; i += 3 )
```

- f) 将控制变量遍历以下值序列：99, 88, 77, 66, 55。

```
for ( unsigned int i = 99; i >= 55; i -= 11 )
```

> 常见编程错误 5.3
> 在倒计数循环的循环继续条件中未使用正确的关系运算符（例如，在倒计数到 1 的循环中错误地使用 i <= 1 而不是 i >= 1）是一个逻辑错误，程序运行时会产生错误结果。

> 常见编程错误 5.4
> 如果循环的控制变量每次递增或递减超过 1，请勿在循环继续条件中使用相等运算符（== 或 !=）。例如，考虑 for 语句头 for ( unsigned int counter = 1; counter <= 10; counter += 2 )。循环继续测试 counter <= 10 永远不会变为假（导致无限循环），因为 counter 在每次迭代后递增 2。

## 应用：求和 2 到 20 之间的偶数整数

图 5.5 的程序使用 for 语句求和 2 到 20 之间的偶数整数。循环的每次迭代（第 11–12 行）都将控制变量 number 的值加到变量 total 中。

```
1 // Fig. 5.5: fig05_05.cpp
2 // Summing integers with the for statement.
3 #include <iostream>
4 using namespace std;
5
6 int main()
7 {
8 unsigned int total = 0; // initialize total
9
10 // total even integers from 2 through 20
11 for ( unsigned int number = 2; number <= 20; number += 2 )
12 total += number; // update total
13
14 cout << "Sum is " << total << endl; // display results
15 } // end main
```

Sum is 110

图 5.5 | 使用 for 语句求和整数。（第 2 部分，共 2 部分）

图 5.5 中 for 语句的循环体实际上可以通过使用逗号运算符合并到 for 头部的增量部分，如下所示：

```
for ( unsigned int number = 2; // initialization
     number <= 20; // loop continuation condition
     total += number, number += 2 ) // total and increment
     ; // empty body
```

> 良好编程实践 5.3
> 虽然 for 语句前的语句和 for 循环体中的语句通常可以合并到 for 头部，但这样做会使程序更难以阅读、维护、修改和调试。

## 应用：复利计算

考虑以下问题描述：

> 某人将 1000.00 美元投资于年利率为 5% 的储蓄账户。假设所有利息都留在账户中，计算并打印 10 年末每年末账户中的资金数额。使用以下公式确定这些数额：
> a = p (1 + r)^n
> 其中
> p 是原始投资金额（即本金），
> r 是年利率，
> n 是年数，且
> a 是第 n 年末的存款金额。

for 语句（图 5.6，第 21–28 行）对资金存放的每个 10 年执行指示的计算，将控制变量从 1 变化到 10，增量为 1。C++ 不包含乘方运算符，因此我们使用标准库函数 pow（第 24 行）。函数 pow(x, y) 计算 x 的 y 次幂的值。在本示例中，代数表达式 (1 + r)^n 写为 pow(1.0 + rate, year)，其中变量 rate 表示 r，变量 year 表示 n。函数 pow 接受两个 double 类型的参数并返回一个 double 值。

```
// Fig. 5.6: fig05_06.cpp
// Compound interest calculations with for.
#include <iostream>
#include <iomanip>
#include <cmath> // standard math library
using namespace std;

int main()
{
double amount; // amount on deposit at end of each year
double principal = 1000.0; // initial amount before interest
double rate = .05; // annual interest rate

// display headers
cout << "Year" << setw( 21 ) << "Amount on deposit" << endl;

// set floating-point number format
cout << fixed << setprecision( 2 );

// calculate amount on deposit for each of ten years
for ( unsigned int year = 1; year <= 10; ++year ) {
   // calculate new amount for specified year
   amount = principal * pow( 1.0 + rate, year );

   // display the year and the amount
   cout << setw( 4 ) << year << setw( 21 ) << amount << endl;
} // end for

} // end main
```

| 年份 | 存款金额 |
|---|---|
| 1 | 1050.00 |
| 2 | 1102.50 |
| 3 | 1157.63 |
| 4 | 1215.51 |
| 5 | 1276.28 |
| 6 | 1340.10 |
| 7 | 1407.10 |
| 8 | 1477.46 |
| 9 | 1551.33 |
| 10 | 1628.89 |

图 5.6 | 使用 for 语句进行复利计算。（第 2 部分，共 2 部分）

如果不包含头文件 <cmath>（第 5 行），该程序将无法编译。函数 pow 需要两个 double 参数。变量 year 是整数。头文件 <cmath> 包含告诉编译器在调用函数之前将 year 的值转换为临时 double 表示的信息。此信息包含在 pow 的函数原型中。第 6 章总结了其他数学库函数。

> **常见编程错误 5.5**
> 在使用标准库函数之前忘记包含相应的头文件（例如，使用数学库函数的程序中的 <cmath>）是一个编译错误。

## 关于使用 float 或 double 类型表示货币金额的警告

第 10–12 行声明了 double 变量 amount、principal 和 rate。我们这样做是为了简单，因为我们处理的是美元的小数部分，并且需要一种允许其值中包含小数点的类型。不幸的是，这可能会引起问题。以下是使用 float 或 double 表示美元金额时可能出错的简单解释（假设打印时使用 setprecision(2) 指定两位精度）：机器中存储的两个美元金额可能是 14.234（打印为 14.23）和 18.673（打印为 18.67）。将这些金额相加，它们产生内部和 32.907，打印为 32.91。因此，您的打印输出可能显示为

```
14.23
+ 18.67
-------
32.91
```

但一个人将打印出的各个数字相加，会期望和为 32.90！你已被警告！在练习中，我们探讨使用整数进行货币计算。[注意：一些第三方供应商出售执行精确货币计算的 C++ 类库。]

## 使用流操作符格式化数值输出

for 循环前第 18 行的输出语句和 for 循环中第 27 行的输出语句结合起来，打印变量 year 和 amount 的值，格式由参数化流操作符 setprecision 和 setw 以及非参数化流操作符 fixed 指定。流操作符 setw(4) 指定下一个输出值应出现在宽度为 4 的字段中——即，cout 打印该值时至少占用 4 个字符位置。如果要输出的值宽度小于 4 个字符位置，则默认情况下该值在字段中右对齐。如果要输出的值宽度超过 4 个字符位置，则字段宽度会向右扩展以容纳整个值。要指示值应左对齐输出，只需输出非参数化流操作符 left（位于头文件 <iostream> 中）。右对齐可以通过输出非参数化流操作符 right 来恢复。

输出语句中的其他格式指示，变量 amount 作为带小数点的定点值打印（在第 18 行使用流操作符 fixed 指定），在 21 个字符位置的字段中右对齐（在第 27 行使用 setw(21) 指定），小数点右侧有两位精度（在第 18 行使用操作符 setprecision(2) 指定）。我们在 for 循环之前将流操作符 fixed 和 setprecision 应用于输出流（即 cout），因为这些格式设置保持有效直到被更改——此类设置称为粘性设置，不需要在循环的每次迭代中应用。但是，使用 setw 指定的字段宽度仅适用于下一个输出值。我们在第 13 章“流输入/输出：深入探讨”中讨论 C++ 强大的输入/输出格式化功能。

作为 pow 函数参数出现的计算 1.0 + rate 包含在 for 语句的循环体中。事实上，此计算在循环的每次迭代中都产生相同的结果，因此重复它是浪费的——它应该在循环前执行一次。

请务必尝试练习 5.29 中的 Peter Minuit 问题。这个问题展示了复利的奇妙之处。

![](img/0310f3cd20c160f0738f75124d000f05_202_0.png)

