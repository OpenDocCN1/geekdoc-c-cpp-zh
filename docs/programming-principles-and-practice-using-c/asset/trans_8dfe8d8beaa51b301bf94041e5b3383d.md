

非成员函数) 应该在类之外实现。这样一来，该函数中的错误就不能直接损坏类对象中的数据。不访问表示（representation）很重要，因为常见的调试技术是“找出常见嫌疑人”；也就是说，当类出问题时，我们首先查看直接访问表示的函数：其中一个几乎肯定是罪魁祸首。如果有十几个这样的函数，我们会比有50个时高兴得多。

一个 Date 类就有五十个函数！你一定会怀疑我们是在开玩笑。我们不是：几年前我调查过一些商用的 Date 库，发现它们充满了 next_Sunday()、next_weekday() 等等这样的函数。对于一个为用户便利而非为了易于理解、实现和维护而设计的类来说，五十个并非不合理的数量。

还要注意，如果表示（representation）发生变化，只有直接访问表示的函数才需要重写。这是保持接口最小化的另一个强有力的实际理由。在我们的 Date 示例中，我们可能会决定，一个表示自 1900 年 1 月 1 日以来天数的整数，比 (year,month,day) 更适合我们的用途。只有成员函数需要更改。

以下是一些辅助函数的示例：

```cpp
Date next_Sunday(const Date& d)
{
    // access d using d.day(), d.month(), and d.year()
    // make new Date to return
}

Date next_weekday(const Date& d) { /* ... */ }

bool leapyear(int y) { /* ... */ }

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
```

辅助函数也被称为便利函数、辅助函数和许多其他名称。这些函数与其他非成员函数的区别是逻辑上的；也就是说，“辅助函数”是一个设计概念，而非编程语言概念。辅助函数通常接受它们所辅助的类作为参数。不过也有例外：请注意 leapyear()。通常，我们使用命名空间来标识一组辅助函数；参见 §8.7：

```cpp
namespace Chrono {
    class Date { /* ... */ };
    bool is_date(int y, Month m, int d); // true for valid date
    Date next_Sunday(const Date& d) { /* ... */ }
    Date next_weekday(const Date& d) { /* ... */ }
    bool leap_year(int y) { /* ... */ } // see exercise 10
    bool operator==(const Date& a, const Date& b) { /* ... */ }
    // ...
}
```

请注意 == 和 != 函数。它们是典型的辅助函数。对于许多类，== 和 != 显然有意义，但由于它们并非对所有类都有意义，编译器无法像编写拷贝构造函数和拷贝赋值运算符那样为你生成它们。

还要注意，我们引入了一个辅助函数 is_date()。该函数取代了 Date::check()，因为检查日期是否有效在很大程度上与 Date 的表示无关。例如，我们不需要知道 Date 对象是如何表示的，就能知道 2008年1月30日 是有效日期，而 2008年2月30日 不是。日期的某些方面仍可能依赖于表示（例如，我们可以表示 1066年1月30日），但（如有必要）Date 的构造函数可以处理这个问题。

## 9.8 Date 类

那么，让我们把所有内容整合在一起，看看当我们结合所有想法/关注点时，这个 Date 类可能是什么样子。当函数体只是一个 ... 注释时，实际实现是棘手的（暂时请不要尝试编写这些）。首先，我们将声明放在头文件 Chrono.h 中：

```cpp
// file Chrono.h

namespace Chrono {

class Date {
public:
    enum Month {
    jan=1, feb, mar, apr, may, jun, jul, aug, sep, oct, nov, dec
    };

    class Invalid { };    // to throw as exception

    Date(int y, Month m, int d);    // check for valid date and initialize
    Date();                         // default constructor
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

    bool is_date(int y, Date::Month m, int d);    // true for valid date

    bool leapyear(int y);    // true if y is a leap year

    bool operator==(const Date& a, const Date& b);
    bool operator!=(const Date& a, const Date& b);

    ostream& operator<<(ostream& os, const Date& d);

    istream& operator>>(istream& is, Date& dd);

} // Chrono
```

定义放入 Chrono.cpp 中：

```cpp
// Chrono.cpp

namespace Chrono {

// member function definitions:

Date::Date(int yy, Month mm, int dd)
    : y(yy), m(mm), d(dd)
{
    if (!is_date(yy,mm,dd)) throw Invalid();
}

Date& default_date()
{
    static Date dd(2001,Date::jan,1); // start of 21st century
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
    // ...
}

void Date::add_year(int n)
{
    if (m==feb && d==29 && !leapyear(y+n)) { // beware of leap years!
        m = mar;         // use March 1 instead of February 29
        d = 1;
    }
    y+=n;
}

// helper functions:

bool is_date(int y, Date::Month m, int d)
{
    // assume that y is valid

    if (d<=0) return false;     // d must be positive

    int days_in_month = 31;     // most months have 31 days

    switch (m) {
    case Date::feb:             // the length of February varies
        days_in_month = (leapyear(y) ? 29 : 28);
        break;
    case Date::apr: case Date::jun: case Date::sep: case Date::nov:
        days_in_month = 30;     // the rest have 30 days
        break;
    }

    if (days_in_month<d) return false;

    return true;
}

bool leapyear(int y)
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
    return os << '<' << d.year()
        << '<' << d.month()
        << '<' << d.day() << '>';
}

istream& operator>>(istream& is, Date& dd)
{
    int y, m, d;
    char ch1, ch2, ch3, ch4;
    is >> ch1 >> y >> ch2 >> m >> ch3 >> d >> ch4;
    if (!is) return is;
    if (ch1!='(' || ch2!=';' || ch3!=';' || ch4!=')') { // oops: format error
        is.clear(ios_base::failbit); // set the fail bit
        return is;
    }
    return is;
}

enum Day {
    sunday, monday, tuesday, wednesday, thursday, friday, saturday
};

Day day_of_week(const Date& d)
{
    // ...
}

Date next_Sunday(const Date& d)
{
    // ...
}

Date next_weekday(const Date& d)
{
    // ...
}

} // Chrono
```

实现 Date 的 >> 和 << 的函数将在 §10.7 和 10.8 中详细说明。

## 练习

这个练习只是让一系列 Date 版本能够运行。对于每个版本，定义一个名为 today 的 Date，初始化为 1978年6月25日。然后，定义一个名为 tomorrow 的 Date，通过将 today 复制给它并使用 add_day() 将其天数增加一天来赋值。最后，使用 §9.8 中定义的 << 输出 today 和 tomorrow。

你对有效日期的检查可以非常简单。但是，不要接受不在 [1,12] 范围内的月份或不在 [1,31] 范围内的日期。用至少一个无效日期（例如，2004, 13, -5）测试每个版本。

- 1. §9.4.1 的版本
- 2. §9.4.2 的版本
- 3. §9.4.3 的版本
- 4. §9.7.1 的版本
- 5. §9.7.4 的版本

## 复习

- 1. 章节中描述的类的两个部分是什么？
- 2. 类中的接口和实现有什么区别？
- 3. 章节中创建的原始 Date 结构体有哪些局限性和问题？
- 4. 为什么为 Date 类型使用构造函数而不是 init_day() 函数？
- 5. 什么是不变量？举个例子。
- 6. 什么时候应该将函数放在类定义中，什么时候应该在类外定义？为什么？
- 7. 程序中什么时候应该使用运算符重载？列出你可能想要重载的一组运算符（每个都附带理由）。
- 8. 为什么类的公共接口应该尽可能小？
- 9. 向成员函数添加 const 有什么作用？
- 10. 为什么“辅助函数”最好放在类定义之外？

## Terms

| 内置类型 | 枚举 | 不变量 |
| 类 | 枚举值 | 表示 |
| const | 辅助函数 | 结构体 |
| 构造函数 | 实现 | 结构 |
| 析构函数 | 内联 | 用户定义类型 |
| enum | 接口 | 有效状态 |

