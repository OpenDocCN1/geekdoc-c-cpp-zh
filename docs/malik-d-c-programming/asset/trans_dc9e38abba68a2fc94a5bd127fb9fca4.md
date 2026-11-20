

- 44. 如果形参需要改变实参的值，在函数头中，必须将此形参声明为引用参数。

- 45. 标识符的作用域是指程序中可以访问该标识符的那些部分。

- 46. 在函数（或块）内部声明的变量称为局部变量。

- 47. 在每个函数定义（和块）之外声明的变量称为全局变量。

- 48. 函数名的作用域与在任何块之外声明的标识符的作用域相同。

- 49. 请参阅本章中关于作用域规则的内容（节，标识符的作用域）。

- 50. C++ 不允许函数定义的嵌套。

- 51. 自动变量是在进入函数（或块）时分配内存、在退出函数（或块）时释放内存的变量。

- 52. 静态变量是在程序整个执行期间内存始终保持分配的变量。

- 53. 默认情况下，全局变量是静态变量。

- 54. 在 C++ 中，函数可以被重载。

- 55. 如果两个函数具有以下情况之一，则称它们具有不同的形式参数列表：
  - 形式参数的数量不同，或
  - 形式参数的数量相同，且按列出顺序排列的形式参数的数据类型在至少一个位置上不同。

- 56. 函数签名由函数名及其形式参数列表组成。如果两个函数名称不同或形式参数列表不同，则它们具有不同的签名。

- 57. 如果函数被重载，则在调用该函数时，函数的形式参数列表决定执行哪个函数。

- 58. C++ 允许函数具有默认参数。

- 59. 如果未指定默认参数的值，则对该参数使用默认值。

- 60. 所有默认参数都必须是函数的最右侧参数。

- 61. 假设函数有多个默认参数。在函数调用中，如果未指定某个默认参数的值，则必须省略其右侧的所有参数。

- 62. 默认值可以是常量、全局变量或函数调用。

- 63. 调用函数可以为任何默认参数指定非默认值。

- 64. 不能将常量值作为默认值赋给引用参数。

## 练习

练习末尾括号中的数字指的是章节开头列出的学习目标。

- 1. 将以下语句标记为真或假：
  - a. 在程序中使用预定义函数，只需知道函数名及其用法即可。(1)
  - b. 带返回值的函数只返回一个值。(2, 3)
  - c. 参数允许你在每次调用函数时使用不同的值。(2, 7, 9)
  - d. 当用户定义函数中执行 return 语句时，函数立即退出。(3, 4)
  - e. 带返回值的函数只返回整数值。(4)
  - f. 变量名不能传递给值参数。(3, 6)
  - g. 如果 C++ 函数不使用参数，空参数列表周围的括号仍然是必需的。(2, 3, 6)
  - h. 在 C++ 中，对应的形参和实参的名称必须相同。(3, 4, 6)
  - i. 改变引用参数值的函数也会改变实参的值。(7)
  - j. 只要引用参数的值发生变化，实参的值就会发生变化。(7)
  - k. 在 C++ 中，函数定义可以嵌套；也就是说，一个函数的定义可以包含在另一个函数的函数体中。(9)
  - l. 在程序中使用全局变量比使用局部变量是更好的编程风格，因为可以避免额外的变量。(10)
  - m. 在程序中，全局常量和全局变量一样危险。(10)
  - n. 静态变量的内存在函数调用之间保持分配。(11)

- 2. 确定以下每个表达式的值：(1)
  - a. static_cast<char>(toupper('7'))
  - b. static_cast<char>(toupper('8'))
  - c. static_cast<char>(toupper('s'))
  - d. static_cast<char>(toupper('J'))
  - e. static_cast<char>(tolower('*'))
  - f. static_cast<char>(tolower(';'))
  - g. static_cast<char>(tolower('w'))
  - h. static_cast<char>(tolower('1'))

- 3. 确定以下每个表达式的值。（对于小数，将答案保留两位小数。）(1)
  - a. abs(-25)
  - b. fabs(-56.38)
  - c. fabs(13.00)
  - d. pow(3.0, 2)
  - e. pow(6.2, 1.5)
  - f. sqrt(34.56)
  - g. sqrt(144.0)
  - h. sqrt(49.00) * pow(6.0, 3.0) / abs(-3)
  - i. floor(13.45)
  - j. ceil(6.5)
  - k. floor(5.89) + ceil(5.89)
  - l. floor(-5.89) + ceil(-2.31)
  - m. floor(-2.3) - ceil(81.2)
  - n. pow(-3.0, 5.0)
  - o. pow(3.0, -5.0)
  - p. pow(4.2, 1/5.0)

- 4. 使用表 6-1 中描述的函数，将以下各项写为 C++ 表达式。（(e) 中的表达式表示 x + 2y - 3 的绝对值。）(1)
  - a. 8.50^{-3/2}
  - b. \sqrt{3x^2 - y}
  - c. (w+u)^{z*x}
  - d. \frac{-b + \sqrt{b^2 - 4ac}}{2a}
  - e. |x + 2y - 3|

- 5. 考虑以下函数定义：

```cpp
int func(int x, double y, char u, string name)
{
   //function body
}
```

以下哪些是函数 func 的正确函数原型？(4, 6)

  - a. int func(x, y, u, name);
  - b. int func(int s, double k, char ch, string name);
  - c. int func(int, double, char, string);
  - d. func(int, double, char, string)

- 6. 考虑以下程序：(1)

```cpp
#include <iostream>
#include <cmath>
#include <iomanip>
using namespace std;
int main()
{
   int num1;
   int num2;
   cout << fixed << showpoint << setprecision(2);
   cout << "Enter two integers: ";
   cin >> num1 >> num2;
   cout << endl;
   if (num1 != 0 && num2 != 0)
       cout << sqrt(abs(num1 + num2) + 0.5) << endl;
   else if (num1 == 0)
       cout << floor(num1 + 0.5) << endl;
   else if (num2 == 0)
       cout << ceil(num2 + 0.5) << endl;
   else
       cout << 0 << endl;

   return 0;
}
```

- a. 如果输入是 -23 8，输出是什么？
- b. 如果输入是 12 32，输出是什么？
- c. 如果输入是 15 0，输出是什么？
- d. 如果输入是 0 -36，输出是什么？
- e. 如果输入是 0 0，输出是什么？

- 7. 考虑以下语句：

```cpp
int num1, num2, num3;
double length, width, height;
double volume;
num1 = 6; num2 = 7; num3 = 4;
length = 6.2; width = 2.3; height = 3.4;
```

以及函数原型：

```cpp
double box(double, double, double);
```

以下哪些语句是有效的？如果无效，请说明原因。(4)

  - a. volume = box(length, width, height);
  - b. volume = box(length, 3.8, height);
  - c. cout << box(num1, num3, num2) << endl;
  - d. cout << box(length, width, 7.0) << endl;
  - e. volume = box(length, width, height);
  - f. cout << box(6.2, , height) << endl;
  - g. volume = box(length + width, height);
  - h. volume = box(num1, num2 + num3);

- 8. 考虑以下函数：(4)

```cpp
int find(int num1, int num2)
{
    int first, second;

    first = num1 * num2;
    second = first - num1 + num2;
    if (second > 50)
        num1 = first / 10;
    else
        num2 = second / 20;
}
return num1 + num2;

int discover(int one, int two)
{
    int secret = 1;
    for (int i = one; i < two; i++)
        secret = secret * i;

    return secret;
}
```

以下每个程序段的输出是什么？

- a. cout << find(15, 25) << endl;
- b. cout << discover(3, 9) << endl;
- c. cout << find(10, 10) << " " << discover(10, find(10, 10)) << endl;
- d. x = 20; y = 10;
   cout << discover(x, y) << endl;

- 9. 考虑以下函数原型：

```cpp
int func1(int, double);
double func2(string, int, int, double);
char func3(int, int, double, char);
string join(string, string);
```

回答以下问题：(3, 4)

- a. 函数 func1 有多少个参数？函数 func1 的类型是什么？
- b. 函数 func2 有多少个参数？函数 func2 的类型是什么？
- c. 函数 func3 有多少个参数？函数 func3 的类型是什么？
- d. 函数 join 有多少个参数？函数 join 的类型是什么？
- e. 调用函数 func1 需要多少个实参？每个实参的类型是什么，在调用函数 func1 时应按什么顺序使用这些参数？
- f. 编写一条 C++ 语句，使用实参 3 和 8.5 打印函数 func1 返回的值。

