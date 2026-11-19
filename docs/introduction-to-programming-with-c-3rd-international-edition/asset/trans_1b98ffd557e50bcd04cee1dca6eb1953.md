

```
<< r1.multiply(r2).toString() << endl;
cout << r1.toString() << " / " << r2.toString() << " = "
<< r1.divide(r2).toString() << endl;

// Test intValue and double
cout << "r2.intValue() is " << r2.intValue() << endl;
cout << "r2.doubleValue() is " << r2.doubleValue() << endl;

// Test compareTo and equal
cout << "r1.compareTo(r2) is " << r1.compareTo(r2) << endl;
cout << "r2.compareTo(r1) is " << r2.compareTo(r1) << endl;
cout << "r1.compareTo(r1) is " << r1.compareTo(r1) << endl;
cout << "r1.equals(r1) is "
<< (r1.equals(r1) ? "true" : "false") << endl;
cout << "r1.equals(r2) is "
<< (r1.equals(r2) ? "true" : "false") << endl;

return 0;
}
```

![](img/ee1edca5e149dc7b6a059a942086b278_551_0.png)

```
2 + 2/3 = 8/3
2 - 2/3 = 4/3
2 * 2/3 = 4/3
2 / 2/3 = 3
r2.intValue() is 0
r2.doubleValue() is 0.666667
r1.compareTo(r2) is 1
r2.compareTo(r1) is -1
r1.compareTo(r1) is 0
r1.equals(r1) is true
r1.equals(r2) is false
```

主函数创建两个有理数，r1 和 r2（第 8–9 行），并显示 r1 + r2、r1 – r2、r1 × r2 和 r1 / r2 的结果（第 12–19 行）。要执行 r1 + r2，调用 r1.add(r2) 以返回一个新的 Rational 对象。同样，r1.subtract(r2) 为 r1 – r2 返回一个新的 Rational 对象，r1.multiply(r2) 用于 r1 × r2，r1.divide(r2) 用于 r1 / r2。

intValue() 函数显示 r2 的 int 值（第 22 行）。doubleValue() 函数显示 r2 的 double 值（第 23 行）。

调用 r1.compareTo(r2)（第 26 行）返回 1，因为 r1 大于 r2。调用 r2.compareTo(r1)（第 27 行）返回 -1，因为 r2 小于 r1。调用 r1.compareTo(r1)（第 28 行）返回 0，因为 r1 等于 r1。调用 r1.equals(r1)（第 29 行）返回 true，因为 r1 等于 r1。调用 r1.equals(r2)（第 30 行）返回 false，因为 r1 和 r2 不相等。

Rational 类在清单 14.3 中实现。

## 清单 14.3 Rational.cpp

```cpp
#include "Rational.h"
#include <sstream> // Used in toString to convert numbers to strings
#include <cstdlib> // For the abs function
Rational::Rational() {
  numerator = 0;
  denominator = 1;
}
8 }
9
10 Rational::Rational(int numerator, int denominator)
11 {
12 int factor = gcd(numerator, denominator);
13 this->numerator = ((denominator > 0) ? 1 : -1) * numerator / factor;
14 this->denominator = abs(denominator) / factor;
15 }
16
17 int Rational::getNumerator() const
18 {
19 return numerator;
20 }
21
22 int Rational::getDenominator() const
23 {
24 return denominator;
25 }
26
27 // Find GCD of two numbers
28 int Rational::gcd(int n, int d)
29 {
30 int n1 = abs(n);
31 int n2 = abs(d);
32 int gcd = 1;
33
34 for (int k = 1; k <= n1 && k <= n2; k++)
35 {
36 if (n1 % k == 0 && n2 % k == 0)
37 gcd = k;
38 }
39
40 return gcd;
41 }
42
43 Rational Rational::add(const Rational& secondRational) const
44 {
45 int n = numerator * secondRational.getDenominator() +
46 denominator * secondRational.getNumerator();
47 int d = denominator * secondRational.getDenominator();
48 return Rational(n, d);
49 }
50
51 Rational Rational::subtract(const Rational& secondRational) const
52 {
53 int n = numerator * secondRational.getDenominator() -
54 denominator * secondRational.getNumerator();
55 int d = denominator * secondRational.getDenominator();
56 return Rational(n, d);
57 }
58
59 Rational Rational::multiply(const Rational& secondRational) const
60 {
61 int n = numerator * secondRational.getNumerator();
62 int d = denominator * secondRational.getDenominator();
63 return Rational(n, d);
64 }
65
66 Rational Rational::divide(const Rational& secondRational) const
{
   int n = numerator * secondRational.getDenominator();
   int d = denominator * secondRational.getNumerator();
   return Rational(n, d);
}

int Rational::compareTo(const Rational& secondRational) const
{
   Rational temp = subtract(secondRational);

   if (temp.getNumerator() < 0)
      return -1;
   else if (temp.getNumerator() == 0)
      return 0;
   else
      return 1;
}

bool Rational::equals(const Rational& secondRational) const
{
   if (compareTo(secondRational) == 0)
      return true;
   else
      return false;
}

int Rational::intValue() const
{
   return getNumerator() / getDenominator();
}

double Rational::doubleValue() const
{
   return 1.0 * getNumerator() / getDenominator();
}

string Rational::toString() const
{
   stringstream ss;

   ss << numerator;

   if (denominator > 1)
      ss << "/" << denominator;

   return ss.str();
}
```

有理数被封装在 Rational 对象中。在内部，有理数以最简形式表示（第 13–14 行），分子决定其符号（第 13 行）。分母始终为正（第 14 行）。

gcd() 函数（第 28–41 行）是私有的；它不打算供客户端使用。gcd() 函数仅供 Rational 类内部使用。gcd() 函数也是静态的，因为它不依赖于任何特定的 Rational 对象。

abs(x) 函数（第 30–31 行）在标准 C++ 库中定义，用于返回 x 的绝对值。

两个 Rational 对象可以执行加、减、乘、除运算。这些函数返回一个新的 Rational 对象（第 43–71 行）。

compareTo(const Rational& secondRational) 函数（第 73–82 行）将此有理数与另一个有理数进行比较。它首先用此有理数减去第二个有理数，并将结果保存在 temp 中（第 75 行）。如果 temp 的分子小于、等于或大于 0，则返回 -1、0 或 1。

equals(const Rational& secondRational) 函数（第 84–90 行）利用 compareTo 函数将此有理数与另一个有理数进行比较。如果该函数返回 0，则 equals 函数返回 true，否则返回 false。

intValue 和 doubleValue 函数分别返回此有理数的 int 值和 double 值（第 92–100 行）。

toString() 函数（第 102–111 行）以 numerator/denominator 的形式返回 Rational 对象的字符串表示，如果分母为 1，则仅返回分子。这里使用字符串流将数字转换为字符串，这在第 10.2.1 节“将数字转换为字符串”中介绍过。

提示 分子和分母使用两个变量表示。也可以使用两个整数的数组来表示它们。参见编程练习 14.2。Rational 类中公共函数的签名未更改，尽管有理数的内部表示已更改。这很好地说明了类的数据字段应保持私有，以便将类的实现与类的使用封装起来。

## 14.3 运算符函数

C++ 中的大多数运算符都可以定义为函数，以执行所需的操作。

使用类似 string1 < string2 的直观语法比较两个字符串对象非常方便。

你可以使用类似的语法比较两个 Rational 对象吗？例如 r1 < r2

是的。你可以在类中定义一种称为运算符函数的特殊函数。运算符函数与普通函数类似，只是它必须用关键字 operator 后跟实际运算符来命名。例如，以下函数头 bool operator<(const Rational& secondRational) const 定义了 < 运算符函数，如果此 Rational 对象小于 secondRational，则返回 true。你可以使用 r1.operator<(r2) 调用该函数

或者简单地使用 r1 < r2

要使用此运算符，必须在清单 14.1 Rational.h 的 public 部分添加 operator< 的函数头，并在清单 14.3 的 Rational.cpp 中按如下方式实现该函数：

```cpp
bool Rational::operator<(const Rational& secondRational) const
{ // compareTo is already defined Rational.h
  if (compareTo(secondRational) < 0)
     return true;
  else
     return false;
}
```

以下代码

```cpp
Rational r1(4, 2);
Rational r2(2, 3);
cout << "r1 < r2 is " << (r1.operator<(r2) ? "true" : "false");
cout << "\nr1 < r2 is " << ((r1 < r2) ? "true" : "false");
cout << "\nr2 < r1 is " << (r2.operator<(r1) ? "true" : "false");
```

显示

```
r1 < r2 is false
r1 < r2 is false
r2 < r1 is true
```

请注意，r1.operator<(r2) 与 r1 < r2 相同。后者更简单，因此更受推荐。

C++ 允许你重载表 14.1 中列出的运算符。表 14.2 显示了四个无法重载的运算符。C++ 不允许你创建新运算符。

| + | - | * | / | % | ^ | & | | ~ | ! | = |
|---|---|---|---|---|---|---|---|---|---|---|
| < | > | += | -= | %= | /= | %= | ^= | &= | |= | << |
| >> | >>= | <= | == | != | <= | >= | && | || | ++ | -- |
| ->* | , | -> | [] | () | new | delete | | | | |

| ?: | . | .* | :: |
|---|---|---|---|

C++ 定义了运算符优先级和结合性（参见第 3.15 节“运算符优先级和结合性”）。你不能通过重载更改运算符优先级和结合性。

大多数运算符是二元运算符。有些是一元运算符。你不能通过重载更改操作数的数量。例如，/ 除运算符是二元的，而 ++ 是一元的。

这里是另一个示例，用于重载 Rational 类中的二元 + 运算符。在清单 14.1 的 Rational.h 中添加以下函数头：

```cpp
1 Rational Rational::operator+(const Rational& secondRational) const
2 {
3     // add is already defined Rational.h
4     return add(secondRational);
5 }
```

