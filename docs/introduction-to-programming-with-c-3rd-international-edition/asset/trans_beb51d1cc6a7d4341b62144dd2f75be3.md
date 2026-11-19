

```
Rational r1(2, 3);
Rational r4 = r1++; // Postfix increment
cout << "r1 is " << r1.toString() << endl;
cout << "r4 is " << r4.toString() << endl;
```

![](img/ee1edca5e149dc7b6a059a942086b278_560_0.png)

C++如何区分前缀 `++` 或 `--` 函数运算符与后缀 `++` 或 `--` 函数运算符？C++使用特殊的 `int` 类型虚拟参数定义后缀 `++/--` 函数运算符，并定义无参数的前缀 `++` 函数运算符，如下所示：

```
Rational& operator++();
Rational operator++(int dummy)
```

请注意，前缀 `++` 和 `--` 运算符是左值运算符，但后缀 `++` 和 `--` 运算符不是。这些前缀和后缀 `++` 运算符函数可以按如下方式实现：

```
// Prefix increment
Rational& Rational::operator++()
{
    numerator += denominator;
    return *this;
}

// Postfix increment
Rational Rational::operator++(int dummy)
{
    Rational temp(numerator, denominator);
    numerator += denominator;
    return temp;
}
```

在前缀 `++` 函数中，第4行将分母加到分子上。这是向 `Rational` 对象加1后，调用对象的新分子。第5行返回调用对象。

在后缀 `++` 函数中，第11行创建一个临时 `Rational` 对象来存储原始调用对象。第12行递增调用对象。第13行返回原始调用对象。

14.11 前缀 ++ 运算符的函数签名应该是什么？后缀 ++ 运算符呢？

14.12 假设你按如下方式实现后缀 ++

```
Rational Rational::operator++(int dummy)
{
    Rational temp(*this);
    add(Rational(1, 0));
    return temp;
}
```

该实现正确吗？如果正确，请将其与文本中的实现进行比较；哪一个更好？

## 14.8 友元函数和友元类

![](img/ee1edca5e149dc7b6a059a942086b278_561_0.png)

C++允许你重载流插入运算符（<<）和流提取运算符（>>）。这些运算符必须作为友元非成员函数实现。本节介绍友元函数和友元类，为你重载这些运算符做准备。

类的私有成员不能从类外部访问。偶尔，允许某些受信任的函数和类访问类的私有成员会很方便。C++使你能够使用 friend 关键字定义友元函数和友元类，以便这些受信任的函数和类可以访问另一个类的私有成员。

清单14.4给出了一个定义友元类的示例。

友元类

### 清单14.4 Date.h

```
1 #ifndef DATE_H
2 #define DATE_H
3
4 class Date
5 {
6 public:
7 Date(int year, int month, int day)
8 {
9 this->year = year;
10 this->month = month;
11 this->day = day;
12 }
13
14 friend class AccessDate;
15
16 private:
17 int year;
18 int month;
19 int day;
20 };
21 #endif
```

AccessDate 类（第4行）被定义为友元类。因此，你可以直接从清单14.5中的 AccessDate 类访问私有数据字段 year、month 和 day。

### 清单14.5 FriendClass.cpp

```
1 #include <iostream>
2 #include "Date.h"
3
4 using namespace std;
5
6 class AccessDate
7 {
8 public:
9 static void p()
10 {
11 Date birthDate(2010, 3, 4);
12 birthDate.year = 2000;
13     cout << birthDate.year << endl;
14   }
15 }
16
17 int main()
18 {
19   AccessDate::p();
20 }
21
22 }
```

头文件 Date1.h

静态函数

创建一个 Date

修改私有数据

AccessDate 类在第5-14行定义。在该类中创建了一个 Date 对象。由于 AccessDate 是 Date 类的友元类，因此可以在 AccessDate 类中访问 Date 对象中的私有数据（第11-12行）。main 函数在第18行调用静态函数 AccessDate::p()。

清单14.6给出了如何使用友元函数的示例。该程序定义了带有友元函数 p 的 Date 类（第13行）。函数 p 不是 Date 类的成员，但可以访问 Date 中的私有数据。在函数 p 中，第23行创建一个 Date 对象，第24行修改私有字段 year，第25行检索该字段。

### 清单14.6 TestFriendFunction.cpp

```
1 #include <iostream>
2 using namespace std;
3
4 class Date
5 {
6 public:
7   Date(int year, int month, int day)
8   {
9     this->year = year;
10    this->month = month;
11    this->day = day;
12  }
13  friend void p();
14
15 private:
16   int year;
17   int month;
18   int day;
19 };
20
21 void p()
22 {
23   Date date(2010, 5, 9);
24   date.year = 2000;
25   cout << date.year << endl;
26 }
27
28 int main()
29 {
30   p();
31
32   return 0;
33 }
```

- 14.13 如何定义友元函数以访问类的私有成员？
- 14.14 如何定义友元类以访问类的私有成员？

## 14.9 重载 << 和 >> 运算符

![](img/ee1edca5e149dc7b6a059a942086b278_563_0.png)

流提取运算符（>>）和流插入运算符（<<）可以重载以执行输入和输出操作。

到目前为止，为了显示一个 Rational 对象，你调用 toString() 函数来返回 Rational 对象的字符串表示，然后显示该字符串。例如，要显示 Rational 对象 r，你编写

```
cout << r.toString();
```

能够使用类似以下的语法直接显示 Rational 对象，不是很好吗？

```
cout << r;
```

流插入运算符（<<）和流提取运算符（>>）就像 C++ 中的其他二元运算符一样。cout << r 实际上与 <<(cout, r) 或 operator<<(cout, r) 相同。

考虑以下语句：

```
r1 + r2;
```

运算符是 +，有两个操作数 r1 和 r2。两者都是 Rational 类的实例。因此，你可以将 + 运算符重载为带有 r2 作为参数的成员函数。但是，对于语句

```
cout << r;
```

运算符是 <<，有两个操作数 cout 和 r。第一个操作数是 ostream 类的实例，而不是 Rational 类。因此，你不能在 Rational 类中将 << 运算符重载为成员函数。但是，你可以在 Rational.h 头文件中将该函数定义为 Rational 类的友元函数：

> 为什么 << 需要非成员函数？

请注意，此函数返回 ostream 的引用，因为你可以在表达式链中使用 << 运算符。考虑以下语句：

> << 运算符的链式调用

这等同于

```
((cout << r1) << " followed by ") << r2;
```

为了使其工作，cout << r1 必须返回 ostream 的引用。因此，函数 << 可以按如下方式实现：

```
ostream& operator<<(ostream& out, const Rational& rational)
{
    out << rational.numerator << "/" << rational.denominator;
    return out;
}
```

同样，要重载 >> 运算符，请在 Rational.h 头文件中定义以下函数头：

```
friend istream& operator>>(istream& in, Rational& rational);
```

在 Rational.cpp 中按如下方式实现此函数：

```
istream& operator>>(istream& in, Rational& rational)
{
    cout << "Enter numerator: ";
    in >> rational.numerator;
    cout << "Enter denominator: ";
    in >> rational.denominator;
    return in;
}
```

以下代码给出了一个使用重载的 << 和 >> 运算符的测试程序。

```
1 Rational r1, r2;
2 cout << "Enter first rational number" << endl;
3 cin >> r1;
4
5 cout << "Enter second rational number" << endl;
6 cin >> r2;
7
8 cout << r1 << " + " << r2 << " = " << r1 + r2 << endl;
```

![](img/ee1edca5e149dc7b6a059a942086b278_564_0.png)

第3行从 cin 读取值到 rational 对象。在第8行，r1 + r2 被求值为一个新的 rational 数，然后发送到 cout。

## 检查点

- 14.15 << 运算符的函数签名应该是什么？>> 运算符呢？
- 14.16 为什么 << 和 >> 运算符应定义为非成员函数？
- 14.17 假设你按如下方式重载 << 运算符：

```
ostream& operator<<(ostream& stream, const Rational& rational)
{
    stream << rational.getNumerator() << " / "
           << rational.getDenominator();
    return stream;
}
```

你是否仍需要在 Rational 类中定义

```
friend ostream& operator<<(ostream& stream, Rational& rational)
```

