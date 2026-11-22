

## 4.17 编写以下程序的输出：

```cpp
(a) int main(void)
{
 int a = 4, b = 6, c = 7, d;
 d = a + b * c;
 cout << d;
 return 0;
}
```

```cpp
(b) int main(void)
{
 int a = 4, b = 5, c = 7, d;
 d = (a - b) / c;
 cout << d;
 return 0;
}
```

```cpp
(c) int main(void)
{
 int a = 4, b = 5, c;
 c = a < b + 10;
 cout << c;
 return 0;
}
```

```cpp
(d) int main(void)
{
 int a;
 a = 4 > 5 && 5 > 3;
 cout << a;
 return 0;
}
```

```cpp
(e) int main(void)
{
 int a = 10, b = 6, c;
 c = a++ + b;
 cout << c;
 c = ++a + b;
 cout << c;
 return 0;
}
```

```cpp
(f) int main(void)
{
 int a = 10, b = 6, c;
 c = a++ + b + a++;
 cout << c;
 c = ++a + b + ++a;
 cout << a;
 return 0;
}
```

```cpp
(g) int main(void)
{
   int a = 5;
   cout << a++ << a++ << a++;
   cout << a << a++ << ++a;
   return 0;
}
```

```cpp
(h) int main(void)
{
   int a = 5;
   cout << ++a << ++a << ++a;
   return 0;
}
```

## 编程练习

- 4.1 编写一个程序，接受秒数并显示其等效的小时数、分钟数和秒数。（提示：使用 / 和 % 运算符。）
- 4.2 编写一个程序，计算给定半径 r 的圆的面积和周长。
  - 面积 = 3.14 * r ^ 2 周长 = 2 * 3.14 * r
- 4.3 编写一个程序，接受矩形的长和宽，并显示其面积和周长。面积由长和宽的乘积给出，周长是长和宽之和的两倍。
- 4.4 如果 a 和 b 是两个数，求出 (a + b)^2 和 a^2 + b^2 + 2ab 的值。
- 4.5 如果 a 和 b 是两个数，求出 (a - b)^2 和 a^2 + b^2 - 2ab 的值。
- 4.6 编写一个程序，求出物体行进的距离 s 的值。
  - s = u * t + 0.5 * a * r^2
  - 其中 u 是初速度，r 是所用时间，a 是加速度。
- 4.7 编写一个程序，求出最终速度 v 的值。
  - v^2 = u^2 - 2 * a * s
- 4.8 编写一个程序，计算员工的净工资，已知其基本工资。
  - 津贴
    - DA 45%
    - HRA 14%
    - CCA 10%
  - 扣除项
    - PF 12%
    - LIC 15%
  - 所有津贴均基于基本工资。
  - 总工资 = 基本工资 + 津贴
  - 净工资 = 总工资 - 扣除项
- 4.9 编写一个程序，使用条件运算符找出三个数中的最大值。

## 第 5 章 选择

### 5.1 简介

迄今为止编写的所有程序共有的一点是，在每个程序中，从第一条语句到最后一条语句都会不折不扣地按串行方式执行。也就是说，一条接一条。这种在程序中按顺序执行语句的方式称为顺序执行。

随着我们迈向真正的编程世界，我们确实意识到，仅使用顺序执行无法实现的情况有很多。这些编程情况要求：如果满足某个条件，则选择某些语句执行；如果条件不满足，则跳过语句块。从而导致语句执行顺序的改变。准确地说，选择哪些语句执行取决于条件是真还是假。这种语句执行方式称为条件执行或选择。

例如，假设我们要编写一个程序来判断数字 n 是否能被 5 整除。为此编写的程序将包含语句 r = n % 5。我们知道 % 是用于获取一个数除以另一个数后的余数。在这里，r 的值决定了 n 是否能被 5 整除。因此程序应检查 r 的值。如果发现 r 为 0，则应显示 n 能被 5 整除。如果 r 取非零值，程序应显示该数不能被 5 整除。由此可见，程序中涉及决策。

C++ 提供了内置的决策结构，以 if 语句及其变体、switch 语句和条件运算符的形式实现条件执行。让我们现在尝试了解每种结构的语法，并通过示例程序说明每种结构。

### 5.2 简单 if 语句

if 语句最简单形式的语法如下：

```
if (test-expression)
{
    statements;
}
```

这称为简单 if 语句。test-expression 可以是关系表达式、逻辑表达式或任何其他计算结果为非零（真）值或零（假）的表达式。当 test-expression 计算结果为真时，花括号内的语句将被执行。否则，它们将被简单地跳过。控制权将转移到 if 语句右花括号之后的语句。

if 语句左花括号和右花括号内的语句集称为 if 块。如果当 if 语句的测试表达式计算结果为真时只需执行一条语句，则将其括在左花括号和右花括号内是可选的。

单条语句称为简单语句。一对左花括号和右花括号内的语句集称为复合语句。

### 示例 1

```
if (a == b)
    cout << " a and b are equal";
```

如果变量 a 和 b 的值相同，则只有 cout 语句会被执行。否则，它会被跳过。

### 示例 2

```
if ((a > b) && (a > c))
    cout << " a is the largest";
```

如果变量 a 的值大于 b 和 c 的值，则只有 cout 会被执行。否则，该语句会被跳过。

### 示例 3

```
if (n % 2)
    cout <<"n is odd";
```

如果变量 n 的值不能被 2 整除，即 n 除以 2 后的余数为 1，则只有 cout 语句会被执行。否则，cout 语句会被执行。

### 示例 4

```
if ( a > b)
    {
    t = a;
    a = b;
    b = t;
    }
```

如果 a 的值大于 b 的值，则只有花括号对内的语句会被执行。否则，这些语句会被跳过。

### 判断数字是奇数还是偶数：

输入：一个数字 n
输出：n 是奇数还是偶数。

如果 n 能被 2 整除，则它是偶数。如果 n 不能被 2 整除，则它是奇数。

### 程序 5.1 判断数字是否为奇数或偶数

```
#include <iostream.h>
int main(void)
{
	int number, rem;
	cout << "Enter a number" << endl;
	cin >> number;
	rem = number % 2;
	if (rem == 0)
	cout << number << " is even" << endl;
	if (rem != 0)
	cout << number << " is odd" << endl;
	return 0;
}
```

输入-输出：
输入一个数字
5
5 是奇数

### 解释

在程序 5.1 中，number 和 rem 被声明为 int 类型的变量。number 用于收集一个数字（输入）。rem 用于收集 number 除以 2 后的余数。

如果关系表达式 (rem == 0) 计算结果为真，即 number 能被 2 整除，则显示 number 是偶数。如果关系表达式 (rem != 0) 计算结果为真，即 number 不能被 2 整除，则显示 number 是奇数。

### 找出三个数中的最大值：

输入：三个数字 a、b、c
输出：a、b 和 c 中的最大值

### 程序 5.2 找出三个数中的最大值

```
#include <iostream.h>
int main(void)
{
	int a, b, c, largest;
	cout << "Enter three numbers" << endl;
	cin >> a >> b >> c;
	// Finding the largest begins
	largest = a;
	if (b > largest)
	largest = b;
	if (c > largest)
    largest = c;
// Finding the largest ends
cout << "a = " << c << a << "b = " << b << "c = " << c << endl;
cout << "Largest = " << largest;
return 0;
}
```

输入-输出：
输入三个数字
7
5
8
a = 5 b = 7 c = 8
最大值 = 8

### 解释

在程序 5.2 中，a、b、c 和 largest 被声明为 int 类型的变量。变量 a、b 和 c 用于收集三个数字（输入）。变量 largest 用于收集三个数字中的最大值（输出）。

我们将三个数字的值接受到变量 a、b 和 c 中。在找出 a、b 和 c 中最大值的过程中，我们首先假设 a 是最大值，并将其赋给变量 largest。然后我们检查 c 是否大于 largest。然后我们再次检查 c 是否大于 largest。如果是，我们将 b 赋给 largest。然后我们再次检查 c 是否大于 largest。如果是，我们将 c 赋给 largest。最终，largest 收集 a、b 和 c 中的最大值。

### if 语句的变体：

很明显，简单 if 语句不足以实现涉及复杂条件的选择。在这种情况下，可以使用以下 if 语句的变体：

- 1. if-else 语句
- 2. 嵌套 if-else 语句
- 3. else-if 阶梯

我们将现在讨论这些变体的语法，并通过合适的编程示例说明每种变体。

### 5.3 if-else 语句

if-else 语句的语法如下：

```
if (test-expression)
{
   statements-1;
}
else
{
   statements-2;
}
```

