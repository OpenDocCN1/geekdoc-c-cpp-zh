

{ diameter = right.diameter;
centerX = right.centerX;
centerY = right.centerY; }
... Other member functions follow ...
};

```cpp
C) class Point
{
private:
int xCoord;
int yCoord;
public:
Point (int x, int y)
{ xCoord = x; yCoord = y; }
// Overloaded + operator
void operator+(const Point &Right)
{ xCoord += Right.xCoord;
yCoord += Right.yCoord;
}
... Other member functions follow ...
};
```

```cpp
D) class Box
{
private:
double width;
double length;
double height;
public:
Box(double w = 1, double l, double h)
{ width = w; length = l; height = h; }
// Overloaded prefix ++ operator
void operator++()
{ ++width; ++length; }
// Overloaded postfix ++ operator
void operator++(int)
{width++; length++; }
... Other member functions follow ...
};
```

```cpp
E) class Yard
{
private:
double length;
public:
Yard(double l)
{ length = l; }
// double conversion function
operator double()
{ return length; }
... Other member functions follow ...
};
```

## 填空题

31. 派生类继承其基类的______。

32. 以下代码行中指定的基类是______。
class Pet : public Dog

33. 以下代码行中指定的派生类是______。
class Pet : public Dog

34. 在以下代码行中，基类的类访问说明符是______。
class Pet : public Dog

35. 在以下代码行中，基类的类访问说明符是______。
class Pet : Fish

36. 基类的受保护成员类似于______成员，但可以被派生类访问。

37. 在右侧列中填入 private、protected、public 或 inaccessible 以完成以下表格：

| 在私有基类中，此基类成员的访问说明符…… | ……在派生类中变为此访问说明符。 |
|---|---|
| private | |
| protected | |
| public | |

38. 在右侧列中填入 private、protected、public 或 inaccessible 以完成以下表格：

| 在受保护基类中，此基类成员的访问说明符…… | ……在派生类中变为此访问说明符。 |
|---|---|
| private | |
| protected | |
| public | |

39. 在右侧列中填入 private、protected、public 或 inaccessible 以完成以下表格：

| 在公有基类中，此基类成员的访问说明符…… | ……在派生类中变为此访问说明符。 |
|---|---|
| private | |
| protected | |
| public | |

## 找出错误

40. 当基类和派生类都有构造函数时，基类的构造函数会被______（先/后）调用。

41. 当基类和派生类都有析构函数时，基类的析构函数会被（先/后）调用。

42. 被重写的基类函数可以通过使用______运算符，在派生类的函数中被调用。

43. 以下每个类声明和/或成员函数定义都有错误。请尽可能找出所有错误。

A) class Car : public Vehicle
{
public:
Car();
~Car();
protected:
int passengers;
};

B) class Truck : public Vehicle
{
private:
double cargoWeight;
public:
Truck();
~Truck();
};

## 软技能

44. 贵公司的软件是市场领导者，但由于未使用面向对象概念而用 C 语言编写，证明难以维护。客户已指出必须立即修复的软件问题，并列出了竞争对手产品中他们希望你支持的功能。最佳方案将需要进行完整的 OOP 重新设计及随后的实现，但将耗时三年。请向公司管理层撰写一份备忘录，阐述你对公司应采取行动方案的建议。

## 编程挑战

### 1. 支票书写

设计一个名为 Numbers 的类，用于将 0 到 9999 范围内的整数美元金额翻译成数字的英文描述。例如，数字 713 将被翻译为字符串 seven hundred thirteen，而 8203 将被翻译为 eight thousand two hundred three。

该类应具有一个整数成员变量

```cpp
int number;
```

以及一组静态字符串成员，用于指定如何将关键美元金额翻译成所需格式。例如，你可以使用诸如下面的静态字符串：

```cpp
string lessThan20[] =
{"zero", "one", ..., "eighteen", "nineteen" };
string hundred = "hundred";
string thousand = "thousand";
```

该类应具有一个构造函数，接受非负整数并用其初始化 Numbers 对象。它应具有一个名为 print() 的成员函数，用于打印 Numbers 对象的英文描述。通过编写一个主程序来演示该类，该程序提示用户输入适当范围内的数字，然后打印出其英文描述。

### 2. 一年中的天数

假设一年有 365 天，编写一个名为 DayOfYear 的类，它接受表示一年中的天数的整数，并将其翻译为由月份和日期组成的字符串。例如，

- 第 2 天是 1 月 2 日
- 第 32 天是 2 月 1 日
- 第 365 天是 12 月 31 日。

该类的构造函数应接受表示一年中的天数的整数作为参数，并且该类应具有一个名为 print() 的成员函数，用以按月-日格式打印日期。该类应具有一个整数成员变量来表示天数，并应具备类型为 string 的静态成员变量，以协助从整数格式翻译为月-日格式。

通过输入各种表示天数的整数并打印其月-日格式表示来测试你的类。

### 3. 一年中的天数修改

修改在先前编程挑战中编写的 DayOfYear 类，添加一个构造函数，该构造函数接受两个参数：一个表示月份的字符串和一个表示日期的整数（范围为 0 到 31）。构造函数随后应初始化类的整数成员，以表示由月份和日期参数指定的日期。如果输入的日期超出给定月份的天数范围，构造函数应显示适当的错误消息并终止程序。

添加以下重载运算符：

- ++ 前缀和后缀递增运算符。这些运算符应修改 DayOfYear 对象，使其表示下一天。如果日期已经是年底，则对象的新值将表示一年的第一天。
- -- 前缀和后缀递减运算符。这些运算符应修改 DayOfYear 对象，使其表示前一天。如果日期已经是年初，则对象的新值将表示一年的最后一天。

### 4. 工作天数

设计一个名为 NumDays 的类。该类的目的是存储表示工作小时数的值，并将其转换为天数。例如，8 小时将转换为 1 天，12 小时将转换为 1.5 天，18 小时将转换为 2.25 天。该类应具有一个接受小时数的构造函数，以及用于存储和获取小时数和天数的成员函数。该类还应具有以下重载运算符：

- 加法运算符 +。两个对象之和中的小时数是各个对象的小时数之和。
- 减法运算符 -。两个对象 X 和 Y 之差中的小时数是 X 的小时数减去 Y 的小时数。
- 前缀和后缀递增运算符 ++。对象中的小时数增加 1。
- 前缀和后缀递减运算符 --。对象中的小时数减少 1。

### 5. 回文测试

回文是指前后读起来相同的字符串。例如，单词 mom、dad、madam 和 radar 均为回文。编写一个从 STL string 类派生的 Pstring 类。Pstring 类添加了一个成员函数

```cpp
bool isPalindrome() {
```

该函数用于判断字符串是否为回文。包含一个构造函数，接受一个 STL string 对象作为参数并将其传递给 string 基类构造函数。通过让主程序提示用户输入字符串来测试你的类。程序使用该字符串初始化一个 Pstring 对象，然后调用 isPalindrome() 来确定输入的字符串是否为回文。

你可能会发现使用 string 类的下标运算符 [] 很有用：如果 str 是一个 string 对象且 k 是一个整数，则 str[k] 返回字符串中位置 k 处的字符。

### 6. 字符串加密

编写一个从 STL string 类派生的 EncryptableString 类。EncryptableString 类添加了一个成员函数

```cpp
void encrypt() {
```

该函数通过将每个字母替换为 ASCII 顺序中的后继字符来加密对象中包含的字符串。例如，字符串 baa 将被加密为 cbb。假设 EncryptableString 对象中的所有字符都是字母 a 到 z 和 A 到 Z，且 z 的后继字符是 a，Z 的后继字符是 A。使用提示用户输入字符串、然后对其加密并打印的程序来测试你的类。

### 7. 企业销售

一家公司有六个分部，各负责不同地理位置的销售。设计一个 DivSales 类，用于保存一个分部的销售数据，包含以下成员：

- 一个包含四个元素的数组，用于保存该分部四个季度的销售数据
- 一个私有静态变量，用于保存所有分部全年的总企业销售额。

