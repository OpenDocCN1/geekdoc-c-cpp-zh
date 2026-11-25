

表示形式（例如，我们能表示“1066年1月30日”吗？），但（如果需要）Date 的构造函数可以处理这个问题。

## 9.8 Date 类

那么，让我们把所有内容整合在一起，看看当我们结合所有想法/关注点时，Date 类可能是什么样子。当函数体仅仅是一个……注释时，实际实现是棘手的（请暂时不要尝试编写这些）。首先，我们将声明放在头文件 Chrono.h 中：

```cpp
// file Chrono.h

namespace Chrono {

enum class Month {
    jan=1, feb, mar, apr, may, jun, jul, aug, sep, oct, nov, dec
};

class Date {
public:
    class Invalid {};    // to throw as exception

    Date(int y, Month m, int d);    // check for valid date and initialize
    Date();    // default constructor
    // the default copy operations are fine

    // nonmodifying operations:
    int day() const { return d; }
    Month month() const { return m; }
    int year() const { return y; }

    // modifying operations:
    void add_day(int n);
    void add_month(int n);
    void add_year(int n);

private:
    int y;
    Month m;
    int d;
};

bool is_date(int y, Month m, int d);    // true for valid date
bool leap_year(int y); // true if y is a leap year

bool operator==(const Date& a, const Date& b);
bool operator!=(const Date& a, const Date& b);

ostream& operator<<(ostream& os, const Date& d);
istream& operator>>(istream& is, Date& dd);

Day day_of_week(const Date& d); // day of week of d
Date next_Sunday(const Date& d); // next Sunday after d
Date next_weekday(const Date& d); // next weekday after d
} // Chrono
```

定义放入文件 Chrono.cpp 中：

```cpp
// Chrono.cpp

#include "Chrono.h"

namespace Chrono {
// member function definitions:

Date::Date(int yy, Month mm, int dd)
    : y(yy), m(mm), d(dd)
{
    if (!is_date(yy,mm,dd)) throw Invalid();
}

const Date& default_date()
{
    static Date dd(2001,Month::jan,1); // start of 21st century
    return dd;
}

Date::Date()
    :y(default_date().year()),
    m(default_date().month()),
    d(default_date().day())
{
}

void Date::add_day(int n)
{
    // ...
}

void Date::add_month(int n)
{
}

void Date::add_year(int n)
{
    if (m==Month::feb && d==29 && !leap_year(y)) { // February has leap years!
        m = Month::mar;    // Use March 1 instead of February 29
        d = 1;
    }
    y+=n;
}

// helper functions:

bool is_date(int y, Month m, int d)
{
    // assume that y is valid

    if (d<=0) return false;        // d must be positive
    if (m<Month::jan || Month::dec<m) return false;

    int days_in_month = 31;        // most months have 31 days

    switch (m) {
    case Month::feb:               // the length of February varies
        days_in_month = (leap_year(y))?29:28;
        break;
    case Month::apr: case Month::jun: case Month::sep: case Month::nov:
        days_in_month = 30;        // the rest have 30 days
        break;
    }

    if (days_in_month<d) return false;

    return true;
}

bool leap_year(int y)
{
    // see exercise 10

}

bool operator==(const Date& a, const Date& b)
{
    return a.year()==b.year()
        && a.month()==b.month()
        && a.day()==b.day();
}

bool operator!=(const Date& a, const Date& b)
{
    return !(a==b);
}

ostream& operator<<(ostream& os, const Date& d)
{
    return os << '(' << d.year()
        << ',' << d.month()
        << ',' << d.day() << ')';
}

istream& operator>>(istream& is, Date& dd)
{
    int y, m, d;
    char ch1, ch2, ch3, ch4;
    is >> ch1 >> y >> ch2 >> m >> ch3 >> d >> ch4;
    if (!is) return is;
    if (ch1!='(' || ch2!=',' || ch3!=',' || ch4!=')') { // oops: format error
        is.clear(ios_base::failbit); // set the fail bit
        return is;
    }
    dd = Date(y, Month(m), d); // update dd
    return is;
}

enum class Day {
    sunday, monday, tuesday, wednesday, thursday, friday, saturday
};

Day day_of_week(const Date& d)
{
    //
}

Date next_Sunday(const Date& d)
{
//
}

Date next_weekday(const Date& d)
{
//
}

} // Chrono
```

Date 的 >> 和 << 运算符的实现函数将在 §10.8 和 §10.9 中详细说明。

## 练习

这个练习只是让一系列 Date 版本能够工作。对于每个版本，定义一个名为 today 的 Date，初始化为 1978 年 6 月 25 日。然后，定义一个名为 tomorrow 的 Date，通过将 today 复制给它并使用 add_day() 将其日期增加一天来赋值。最后，使用如 §9.8 中定义的 << 输出 today 和 tomorrow。

你对有效日期的检查可以非常简单。可以随意忽略闰年。但是，不要接受不在 [1,12] 范围内的月份或不在 [1,31] 范围内的日期。用至少一个无效日期（例如，2004. 13. -5）测试每个版本。

- 1. §9.4.1 中的版本
- 2. §9.4.2 中的版本
- 3. §9.4.3 中的版本
- 4. §9.7.1 中的版本
- 5. §9.74 中的版本

## 复习

- 1. 如本章所述，类的两个部分是什么？
- 2. 类中的接口和实现有什么区别？
- 3. 本章中创建的原始 Date 结构体有哪些局限性和问题？
- 4. 为什么为 Date 类型使用构造函数而不是 init_day() 函数？
- 5. 什么是不变式？给出示例。
- 6. 函数何时应放在类定义中，何时应定义在类外部？为什么？
- 7. 程序中何时应使用运算符重载？列出你可能想要重载的运算符（每个都附带理由）。
- 8. 为什么类的公共接口应尽可能小？
- 9. 向成员函数添加 const 有什么作用？
- 10. 为什么“辅助函数”最好放在类定义之外？

## 术语

内置类型 枚举值 表示  
类 辅助函数 结构体  
const 实现 结构  
构造函数 类内初始化器 用户定义类型  
析构函数 内联 有效状态  
枚举 接口  
不变式  

## 练习

- 1. 列出 §9.1 中现实世界对象示例（如烤面包机）的一组合理操作。
- 2. 设计并实现一个 Name_pairs 类，用于保存 (name, age) 对，其中 name 是字符串，age 是双精度浮点数。将其表示为名为 name 的 vector<string> 成员和名为 age 的 vector<double> 成员。提供一个读取一系列名称的输入操作 read_names()。提供一个 read_ages() 操作，提示用户为每个名称输入年龄。提供一个 print() 操作，按 name 向量确定的顺序打印 (name[i], age[i]) 对（每行一对）。提供一个 sort() 操作，按字母顺序对 name 向量进行排序，并重新组织 age 向量以匹配。将所有“操作”实现为成员函数。测试该类（当然：尽早且经常测试）。
- 3. 用（全局）运算符 << 替换 Name_pairs::print()，并为 Name_pairs 定义 == 和 !=。
- 4. 查看 §8.4 中令人头疼的最后一个示例。正确缩进它并解释每个构造的含义。注意该示例没有做任何有意义的事情；它是纯粹的混淆。
- 5. 本练习及接下来的几个练习要求你设计并实现一个 Book 类，例如你可以想象它作为图书馆软件的一部分。Book 类应具有 ISBN、标题、作者和版权日期的成员。还应存储图书是否被借出的数据。创建返回这些数据值的函数。创建借出和归还图书的函数。对输入到 Book 中的数据进行简单验证；例如，仅接受形式为 n-m-n 的 ISBN，其中 n 是整数，x 是数字或字母。将 ISBN 存储为字符串。
- 6. 为 Book 类添加运算符。让 == 运算符检查两本书的 ISBN 号是否相同。让 != 也比较 ISBN 号。让 << 在单独的行上打印标题、作者和 ISBN。
- 7. 为 Book 类创建一个名为 Genre 的枚举类型。类型应为 fiction、nonfiction、periodical、biography 和 children。为每本书赋予一个 Genre，并对 Book 构造函数和成员函数做相应更改。
- 8. 为图书馆创建一个 Patron 类。该类将具有用户姓名、图书馆卡号和图书馆费用（如有欠费）。具有访问这些数据的函数，以及设置用户费用的函数。有一个辅助函数，根据用户是否欠费返回布尔值（bool）。
- 9. 创建一个 Library 类。包含 Books 和 Patrons 的向量。包含一个名为 Transaction 的结构体。使其包含一本书、一位 Patron 和本章中的一个 Date。创建一个 Transactions 向量。创建向图书馆添加书籍、向图书馆添加读者和借出书籍的函数。每当用户借出一本书时，让图书馆确保用户和书都在图书馆中。如果不在，报告错误。然后检查以确保用户没有欠费。如果用户有欠费，报告错误。如果没有，创建一个 Transaction，并将其放入 Transactions 向量中。还要编写一个函数，返回一个包含所有欠费 Patron 姓名的向量。
- 10. 实现 §9.8 中的 leapyear()。
- 11. 为 Date 类设计并实现一组有用的辅助函数，例如 next_workday()（假设任何不是星期六或星期日的一天都是工作日）和 week_of_year()（假设第 1 周是包含 1 月 1 日的那一周，且一周的第一天是星期日）。
- 12. 将 Date 的表示形式更改为自 1970 年 1 月 1 日（称为第 0 天）以来的天数，表示为 long int，并重新实现 §9.8 中的函数。确保拒绝我们无法以这种方式表示范围之外的日期（可以随意拒绝第 0 天之前的日期，即没有负天数）。
- 13. 设计并实现一个有理数类 Rational。有理数有两部分：分子和分母，例如 5/6。

