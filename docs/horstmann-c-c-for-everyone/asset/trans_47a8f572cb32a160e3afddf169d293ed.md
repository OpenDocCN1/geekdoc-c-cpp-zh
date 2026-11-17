

| Function | Description |
| :--- | :--- |
| sin(x) | x 的正弦（x 以弧度为单位） |
| cos(x) | x 的余弦 |
| tan(x) | x 的正切 |
| log10(x) | （十进制对数）log10(x), x > 0 |
| abs(x) | 绝对值 \|x\| |

Table 6 shows additional functions that are declared in the <cmath> header. Inputs and outputs are floating-point numbers.

表 6 显示了在 <cmath> 头文件中声明的其他函数。输入和输出均为浮点数。

- 10. A bank account earns interest of p percent per year. In C++, how do you compute the interest earned in one year? Assume variables p and balance of type double have already been defined.

- 10. 银行账户每年获得 p 个百分点的利息。在 C++ 中，如何计算一年获得的利息？假设类型为 double 的变量 p 和 balance 已经定义。

- 11. In C++, how do you compute the side length of a square whose area is stored in the variable area?

- 11. 在 C++ 中，如何计算面积存储在变量 area 中的正方形的边长？

- 12. The volume of a sphere is given by \( V = \frac{4}{3}\pi r^3 \).
  If the radius is given by a variable radius of type double, write a C++ expression for the volume. You may assume that pi is defined by a constant PI.

- 12. 球体的体积由 \( V = \frac{4}{3}\pi r^3 \) 给出。
  如果半径由类型为 double 的变量 radius 给出，请编写体积的 C++ 表达式。你可以假设 pi 由常量 PI 定义。

- 13. What is the value of 1729 / 10 and 1729 % 10?

- 13. 1729 / 10 和 1729 % 10 的值是多少？

- 14. Suppose a punch recipe calls for a given amount of orange soda, measured in ounces.
  int amount = 32;
  We can compute the number of 12-ounce cans needed, assuming that the amount does not evenly divide into 12:
  int cans_needed = amount / 12 + 1;
  Use the % operator to determine how many ounces will be left over. For example, if 32 ounces are required, we need 3 cans and have 4 ounces left over.

- 14. 假设一份冲饮配方要求一定量的橙子汽水，单位为盎司。
  int amount = 32;
  我们可以计算需要的 12 盎司罐数，假设该量不能被 12 整除：
  int cans_needed = amount / 12 + 1;
  使用 % 运算符来确定将剩下多少盎司。例如，如果需要 32 盎司，则需要 3 罐，剩下 4 盎司。

![](img/a735f9b626e35f219906b2e4385b73b7_70_0.png)

Now you can try these exercises at the end of the chapter: R2.3, R2.5, P2.2.

现在你可以尝试本章末尾的这些练习：R2.3、R2.5、P2.2。

## Common Error 2.3 Unintended Integer Division

## 常见错误 2.3 非预期的整数除法

It is unfortunate that C++ uses the same symbol, namely /, for both integer and floating-point division. These are really quite different operations. It is a common error to use integer division by accident. Consider this segment that computes the average of three integers:

遗憾的是，C++ 对整数除法和浮点除法使用相同的符号，即 /。这两种操作实际上截然不同。意外使用整数除法是一个常见错误。请考虑计算三个整数平均值的这段代码：

```
cout << "Please enter your last three test scores: ";
int s1;
int s2;
int s3;
cin >> s1 >> s2 >> s3;
double average = (s1 + s2 + s3) / 3; // Error
cout << "Your average score is " << average << endl;
```

What could be wrong with that? Of course, the average of s1, s2, and s3 is

这可能有什么问题？当然，s1、s2 和 s3 的平均值是

![](img/a735f9b626e35f219906b2e4385b73b7_71_0.png)

Here, however, the / does not mean division in the mathematical sense. It denotes integer division because both s1 + s2 + s3 and 3 are integers. For example, if the scores add up to 14, the average is computed to be 4, the result of the integer division of 14 by 3. That integer 4 is then moved into the floating-point variable average. The remedy is to make the numerator or denominator into a floating-point number:

然而，这里的 / 并不表示数学意义上的除法。它表示整数除法，因为 s1 + s2 + s3 和 3 都是整数。例如，如果分数总和为 14，则平均值计算为 4，即 14 除以 3 的整数除法结果。然后将该整数 4 移入浮点变量 average。补救方法是将分子或分母转换为浮点数：

```
double total = s1 + s2 + s3;
double average = total / 3;

or

double average = (s1 + s2 + s3) / 3.0;
```

## Common Error 2.4 Unbalanced Parentheses

## 常见错误 2.4 括号不匹配

![](img/a735f9b626e35f219906b2e4385b73b7_71_1.png)

Consider the expression

请考虑表达式

```
(-(b * b - 4 * a * c) / (2 * a)
```

What is wrong with it? Count the parentheses. There are three ( and two ). The parentheses are unbalanced. This kind of typing error is very common with complicated expressions. Now consider this expression.

它有什么问题？数一下括号。有三个 ( 和两个 )。括号不匹配。这种输入错误在复杂表达式中非常常见。现在请考虑这个表达式。

```
(-(b * b - (4 * a * c)) / (2 * a)
```

This expression has three ( and three ), but it still is not correct. In the middle of the expression,

该表达式有三个 ( 和三个 )，但仍然不正确。在表达式中间，

```
-(b * b - (4 * a * c)) / (2 * a)
```

there are only two ( but three ), which is an error. In the middle of an expression, the count of ( must be greater than or equal to the count of ), and at the end of the expression the two counts must be the same.

这里只有两个 ( 但有三个 )，这是一个错误。在表达式中间，( 的计数必须大于或等于 ) 的计数，而在表达式末尾，两个计数必须相同。

Here is a simple trick to make the counting easier without using pencil and paper. It is difficult for the brain to keep two counts simultaneously. Keep only one count when scanning the expression. Start with 1 at the first opening parenthesis, add 1 whenever you see an opening parenthesis, and subtract one whenever you see a closing parenthesis. Say the numbers aloud as you scan the expression. If the count ever drops below zero, or is not zero at the end, the parentheses are unbalanced. For example, when scanning the previous expression, you would mutter

这里有一个简单的技巧，可以在不使用铅笔和纸的情况下使计数更容易。大脑很难同时保持两个计数。扫描表达式时只保留一个计数。从第一个左括号开始设为 1，每看到一个左括号就加 1，每看到一个右括号就减 1。扫描表达式时大声说出数字。如果计数在任何时候低于零，或者在末尾不为零，则括号不匹配。例如，扫描前一个表达式时，你会咕哝

```
-(b * b - (4 * a * c)) / (2 * a
 1   2     1 0 1 0 -1
```

and you would find the error.

你就会发现这个错误。

## Forgetting Header Files

## 忘记包含头文件

Every program that carries out input or output needs the <iostream> header. If you use mathematical functions such as sqrt, you need to include <cmath>. If you forget to include the appropriate header file, the compiler will not know symbols such as cos or sqrt. If the compiler complains about an undefined function or symbol, check your header files.

每个执行输入或输出的程序都需要 <iostream> 头文件。如果使用 sqrt 等数学函数，则需要包含 <cmath>。如果忘记包含适当的头文件，编译器将不知道 cos 或 sqrt 等符号。如果编译器报告未定义的函数或符号，请检查头文件。

Sometimes you may not know which header file to include. Suppose you want to compute the absolute value of an integer using the abs function. As it happens, this version of abs is not defined in the <cmath> header but in <cstdlib>. How can you find the correct header file? You need to locate the documentation of the abs function, preferably using the online help of your development environment or a reference site on the Internet such as http://www.cplusplus.com (see Figure 3). The documentation includes a short description of the function and the name of the header file that you must include.

有时你可能不知道应该包含哪个头文件。假设你想使用 abs 函数计算整数的绝对值。碰巧，这个版本的 abs 未定义在 <cmath> 头文件中，而是定义在 <cstdlib> 中。你如何找到正确的头文件？你需要查找 abs 函数的文档，最好使用开发环境的在线帮助或互联网上的参考网站，例如 http://www.cplusplus.com（参见图 3）。文档包括函数的简短描述以及必须包含的头文件名称。

![](img/a735f9b626e35f219906b2e4385b73b7_72_0.png)

Figure 3 Online Documentation

图 3 在线文档

## Roundoff Errors

## 舍入误差

Roundoff errors are a fact of life when calculating with floating-point numbers. You probably have encountered that phenomenon yourself with manual calculations. If you calculate 1/3 to two decimal places, you get 0.33. Multiplying again by 3, you obtain 0.99, not 1.00.

使用浮点数进行计算时，舍入误差是常态。你可能自己在手动计算中也遇到过这种现象。如果将 1/3 计算到两位小数，你会得到 0.33。再乘以 3，你会得到 0.99，而不是 1.00。

In the processor hardware, numbers are represented in the binary number system, not in decimal. You still get roundoff errors when binary digits are lost. They just may crop up at different places than you might expect. Here is an example.

在处理器硬件中，数字以二进制数系统表示，而不是十进制。当丢失二进制位时，你仍然会得到舍入误差。它们只是可能出现在你意想不到的地方。下面是一个示例。

```cpp
#include <iostream>
using namespace std;

int main()
{
    double price = 4.35;
    int cents = 100 * price; // Should be 100 * 4.35 = 435
    cout << cents << endl; // Prints 434!
    return 0;
}
```

Of course, one hundred times 4.35 is 435, but the program prints 434.

当然，100 乘以 4.35 等于 435，但程序打印出 434。

Most computers represent numbers in the binary system. In the binary system, there is no exact representation for 4.35, just as there is no exact representation for 1/3 in the decimal system. The representation used by the computer is just a little less than 4.35, so 100 times that value is just a little less than 435. When a floating-point value is converted to an integer, the entire fractional part, which is almost 1, is thrown away, and the integer 434 is stored in cents. The remedy is to add 0.5 in order to round to the nearest integer:

大多数计算机在二进制系统中表示数字。在二进制系统中，4.35 没有精确表示，就像十进制系统中 1/3 没有精确表示一样。计算机使用的表示略小于 4.35，因此该值的 100 倍略小于 435。当将浮点值转换为整数时，整个小数部分（几乎为 1）会被丢弃，整数 434 存储在 cents 中。补救方法是加上 0.5 以四舍五入到最接近的整数：

```
int cents = 100 * price + 0.5;
```

## Programming Tip 2.3 Spaces in Expressions

## 编程技巧 2.3 表达式中的空格

![](img/a735f9b626e35f219906b2e4385b73b7_73_0.png)

It is easier to read

阅读下面的表达式更容易：

```
x1 = (-b + sqrt(b * b - 4 * a * c)) / (2 * a);
```

than

比

```
x1=(-b+sqrt(b*b-4*a*c))/(2*a);
```

Simply put spaces around all operators + - * / %. However, don't put a space after a unary minus -a used to negate a single quantity, such as -b. That way, it can be easily distinguished from a binary minus, as in a - b.

只需在所有运算符 + - * / % 周围加上空格。但是，不要在用于对单个量求负的单元减号 -a（例如 -b）后面加空格。这样，它可以轻松与二元减号（如 a - b）区分开来。

It is customary not to put a space after a function name. That is, write sqrt(x) and not sqrt (x).

通常不在函数名后加空格。也就是说，写 sqrt(x) 而不是 sqrt (x)。

## Special Topic 2.3 Casts

## 专题 2.3 强制类型转换

![](img/a735f9b626e35f219906b2e4385b73b7_73_1.png)

Occasionally, you need to store a value into a variable of a different type. Whenever there is the risk of information loss, the compiler issues a warning. For example, if you store a double value into an int variable, you can lose information in two ways:

偶尔，你需要将值存储到不同类型的变量中。每当存在信息丢失的风险时，编译器都会发出警告。例如，如果将 double 值存储到 int 变量中，可能会以两种方式丢失信息：

- The fractional part is lost.
- 小数部分会丢失。
- The magnitude may be too large.
- 数值可能过大。

For example,

例如，

```
int n = 1.0E100; // NO
```

is not likely to work, because 10^100 is larger than the largest representable integer.

不太可能工作，因为 10^100 大于最大可表示的整数。

Nevertheless, sometimes you do want to convert a floating-point value into an integer value. If you are prepared to lose the fractional part and you know that this particular floating-point number is not larger than the largest possible integer, then you can turn off the warning by using a cast. A cast is a conversion from one type (such as double) to another type (such as int) that is not safe in general, but that you know to be safe in a particular circumstance. You express a cast in C++ as follows:

尽管如此，有时你确实想将浮点值转换为整数值。如果你准备好丢失小数部分，并且知道这个特定的浮点数不大于最大可能的整数，那么可以通过使用强制类型转换来关闭警告。强制类型转换是从一种类型（如 double）转换为另一种类型（如 int）的操作，这种转换通常不安全，但你知道在特定情况下是安全的。在 C++ 中，你可以这样表达强制类型转换：

```
int cents = static_cast<int>(100 * price + 0.5);
```

