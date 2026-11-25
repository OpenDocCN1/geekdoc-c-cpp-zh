

我们必须选择一个默认日期。21世纪的第一天可能是一个合理的选择：

```
Date::Date()
:y(2001), m(Month::jan), d(1)
{
}
```

与其在构造函数中放置成员的默认值，不如将它们放在成员本身上：

```
class Date {
public:
    // ...
    Date();
    Date(int y, Month m, int d);      // default constructor
    Date(int y);                      // January 1 of year y
    // ...
private:
    int y (2001);
    Month m (Month::jan);
    int d (1);
};
```

这样，默认值对每个构造函数都可用。例如：

```
Date::Date(int y)    // January 1 of year y
    : y(y)
    {
        if (!is_valid()) throw Invalid();    // check for validity
    }
```

因为 Date(int) 没有显式初始化月份（m）或日期（d），所以指定的初始化器 [Month::jan 和 1] 会被隐式使用。作为成员声明一部分指定的类成员初始化器称为 *类内初始化器*。

如果我们不想将默认值直接写入构造函数代码，可以使用常量（或变量）。为了避免全局变量及其相关的初始化问题，我们使用 §8.6.2 中的技术：

```
const Date& default_date()
{
    static Date dd (2001,Month::jan,1);
    return dd;
}
```

我们使用 static 来获得一个只创建一次的变量（dd），而不是每次调用 default_date() 时都创建，并在首次调用 default_date() 时初始化。有了 default_date()，为 Date 定义默认构造函数就很简单了：

```
Date::Date()
    :y{default_date().year()},
     m{default_date().month()},
     d{default_date().day()}
    {
    }
```

请注意，默认构造函数不需要检查其值；default_date 的构造函数已经完成了检查。有了这个默认 Date 构造函数，我们现在可以定义非成员 Date 向量而无需列出元素值：

```
vector<Date> birthdays(10); // ten elements with the default Date value,
// Date{}
```

如果没有默认构造函数，我们就必须显式指定：

```
vector<Date> birthdays(10, default_date{}); // ten default Dates
vector<Date> birthdays2 = { // ten default Dates
    default_date{}, default_date{}, default_date{}, default_date{}, default_date{},
    default_date{}, default_date{}, default_date{}, default_date{}, default_date{}
};
```

在为向量指定元素计数时，我们使用圆括号 ()，而不是 {} 初始化列表表示法，以避免在 vector<int> 的情况下产生混淆（§18.2）。

## 9.7.4 const 成员函数

有些变量是用来修改的——这就是我们称它们为“变量”的原因——但有些则不是；也就是说，我们有代表不可变值的“变量”。那些通常被称为常量或简称 consts。请考虑：

```
void some_function(Date& d, const Date& start_of_term)
{
    int a = d.day(); // OK
    int b = start_of_term.day(); // should be OK (why?)

    d.add_day(3);    // fine
    start_of_term.add_day(3);  // error
}
```

在这里，我们打算让 d 是可变的，但 start_of_term 是不可变的；some_function() 不应该修改 start_of_term。编译器怎么知道呢？它知道是因为我们通过声明 start_of_term 为 const 告诉了它。到目前为止一切都好，但那么为什么使用 day() 读取 start_of_term 的日期是可以的呢？就目前 Date 的定义而言，start_of_term.day() 是一个错误，因为编译器不知道 day() 不会修改其 Date。我们从未告诉过它，因此编译器假设 day() 可能会修改其 Date 并报告错误。

我们可以通过将类上的操作分类为修改和非修改来解决这个问题。这是一个相当根本的区别，有助于我们理解类，但它也具有非常实际的重要性：不修改对象的操作可以对 const 对象调用。例如：

```
class Date {
public:
    // ...
    int day() const;    // const member: can't modify the object
    Month month() const; // const member: can't modify the object
    int year() const;    // const member: can't modify the object

    void add_day(int n);    // non-const member: can modify the object
    void add_month(int n);  // non-const member: can modify the object
    void add_year(int n);   // non-const member: can modify the object
private:
    int y;    // year
    Month m;
    int d;    // day of month
};
```

```
Date d (2000, Month::jan, 20);
const Date cd (2001, Month::feb, 21);

cout << d.day() << " " << cd.day() << '\n';    // OK
d.add_day(1);    // OK
cd.add_day(1);    // error: cd is a const
```

我们在成员函数声明的参数列表后立即使用 const 来指示该成员函数可以对 const 对象调用。一旦我们将成员函数声明为 const，编译器就会要求我们遵守不修改对象的承诺。例如：

```
int Date::day() const
{
    ++d;        // error: attempt to change object from const member function
    return d;
}
```

当然，我们通常不会尝试以这种方式“作弊”。编译器为类实现者提供的主要是防止意外的保护，这对于更复杂的代码尤其有用。

## 9.7.5 成员和“辅助函数”

当我们将接口设计为最小化（尽管完整）时，必须省略许多仅仅有用的操作。一个可以作为独立函数（即非成员函数）简单、优雅且高效实现的函数应该在类之外实现。这样，该函数中的错误就不能直接损坏类对象中的数据。不访问表示很重要，因为常见的调试技术是“抓住常见嫌疑人”；也就是说，当类出问题时，我们首先查看直接访问表示的函数：其中一个几乎肯定是罪魁祸首。如果有十几个这样的函数，我们会比有 50 个时高兴得多。

Date 类有五十个函数！你一定会怀疑我们是否在开玩笑。我们不是：几年前我调查了若干商业使用的 Date 库，发现它们充满了 next_Sunday()、next_workday() 等函数。对于为用户便利性而非易于理解、实现和维护而设计的类来说，五十个并非不合理的数量。

还要注意，如果表示发生变化，只有直接访问表示的函数需要重写。这是保持接口最小化的另一个强有力的实际原因。在我们的 Date 示例中，我们可能会决定，一个表示自 1900 年 1 月 1 日以来天数的整数，比 (year,month,day) 更适合我们的用途。只有成员函数需要更改。

以下是一些辅助函数的示例：

```
Date next_Sunday(const Date& d)
{
    // access d using d.day(), d.month(), and d.year()
    // make new Date to return
}
```

```
Date next_weekday(const Date& d) { /* ... */ }
```

```
bool leapyear(int y) { /* ... */ }
```

```
bool operator==(const Date& a, const Date& b)
{
    return a.year()==b.year()
        && a.month()==b.month()
        && a.day()==b.day();
}
```

```
bool operator!=(const Date& a, const Date& b)
{
    return !(a==b);
}
```

辅助函数也被称为 _便利函数_、_辅助函数_ 和许多其他名称。这些函数与其他非成员函数的区别是逻辑上的；也就是说，“辅助函数”是一个设计概念，而不是编程语言概念。辅助函数通常接受它们所辅助的类的参数。不过也有例外；请注意 leapyear()。通常，我们使用命名空间来标识一组辅助函数；参见 §8.7：

```
namespace Chrono {
    enum class Month { /* ... */ };
    class Date { /* ... */ };
    bool is_date(int y, Month m, int d); // true for valid date
    Date next_Sunday(const Date& d) { /* ... */ }
    Date next_weekday(const Date& d) { /* ... */ }
    bool leapyear(int y) { /* ... */ } // see exercise 10
    bool operator==(const Date& a, const Date& b) { /* ... */ }
}
```

请注意 == 和 != 函数。它们是典型的辅助函数。对于许多类，== 和 != 显然有意义，但由于它们并不适用于所有类，编译器无法像编写复制构造函数和复制赋值运算符那样为你编写它们。

还要注意，我们引入了一个辅助函数 is_date()。该函数取代了 Date::is_valid()，因为检查日期是否有效在很大程度上独立于 Date 的表示。例如，我们不需要知道 Date 对象是如何表示的，就知道“2008 年 1 月 30 日”是有效日期，而“2008 年 2 月 30 日”不是。日期的某些方面仍然可能取决于

