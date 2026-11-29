

```cpp
// nonmodifying functions for examining the Date:
int day() const;
Month month() const;
int year() const;

string string_rep() const; // string representation
void char_rep(char s[], int max) const; // C-style string representation

// (modifying) functions for changing the Date:
Date& add_year(int n); // add n years
Date& add_month(int n); // add n months
Date& add_day(int n); // add n days

private:
bool is_valid(); // check if this Date represents a date
int d, m, y; // representation
};

bool is_date(int Day, Month m, int y); // true for valid date
bool is_leapyear(int y); // true if y is a leap year

bool operator==(const Date& a, const Date& b);
bool operator!=(const Date& a, const Date& b);

const Date& default_date(); // the default date

ostream& operator<<(ostream& os, const Date& d); // print d to os
istream& operator>>(istream& is, Date& d); // read Date from is into d
} // Chrono
```

这一组操作对于用户定义的类型来说相当典型：

- [1] 一个构造函数，指定该类型的对象/变量应如何初始化（§16.2.5）。
- [2] 一组允许用户检查 `Date` 的函数。这些函数标记为 `const`，以指示它们不会修改被调用对象/变量的状态。
- [3] 一组允许用户修改 `Date` 的函数，而无需实际了解表示的细节或纠结于语义的复杂性。
- [4] 隐式定义的操作，允许 `Date` 自由复制（§16.2.2）。
- [5] 一个名为 `Bad_date` 的类，用于作为异常报告错误。
- [6] 一组有用的辅助函数。辅助函数不是成员，且无法直接访问 `Date` 的表示，但通过使用命名空间 `Chrono` 将其标识为相关。

我定义了一个 `Month` 类型来解决记住月/日顺序的问题，例如，为了避免对6月7日是按（§6.7）（美式）还是（§7.6）（欧式）书写的混淆。

我考虑引入单独的 `Day` 和 `Year` 类型，以应对可能混淆 `Date`(1995,Month::jul,27) 和 `Date`(27,Month::jul,1995) 的情况。然而，这些类型不如 `Month` 类型有用。几乎所有此类错误都会在运行时被捕获——7月26日，第27年在我的工作中并不是常见日期。处理1800年左右之前的历史日期是一个棘手的问题，最好留给专业历史学家。此外，月份中的日期无法脱离其月份和年份单独进行正确检查。

为了让用户无需在上下文隐含年份和月份时也显式提及它们，我添加了一种提供默认值的机制。请注意，对于 `Month`，`{}` 给出（默认）值 0，就像整数一样，尽管它不是一个有效的 `Month`（§8.4）。然而，在这种情况下，这正是我们想要的：一个否则非法的值来表示“选择默认值”。提供默认值（例如，`Date` 对象的默认值）是一个棘手的设计问题。对于某些类型，存在惯例默认值（例如，整数的 0）；对于其他类型，没有默认值是合理的；最后，还有一些类型（例如 `Date`），是否提供默认值的问题并非微不足道。在这种情况下，最好——至少最初——不提供默认值。我为 `Date` 提供一个默认值，主要是为了能够讨论如何做到这一点。

我省略了 §16.2.9 中的缓存技术，因为对于这么简单的类型来说它是不必要的。如果需要，可以将其作为实现细节添加，而不会影响用户界面。

以下是一个小而——刻意的——示例，展示如何使用 `Date`：

```cpp
void f(Date& d)
{
    Date lbd_day (16,Month::dec,d.year());
    if (d.day()==29 && d.month()==Month::feb) {
        // ...
    }
    if (midnight()) d.add_day(1);
    cout << "day after: " << d+1 << '\n';
    Date dd; // initialized to the default date
    cin >> dd;
    if (dd==d) cout << "Hurry!\n";
}
```

这假设加法运算符 `+` 已为 `Date` 声明。我在 §16.3.3 中这样做。

请注意使用 `Month` 对 `dec` 和 `feb` 进行显式限定。我专门使用枚举类（§8.4.1），以便能够为月份使用短名称，同时也确保其使用不会晦涩或歧义。

为何要为像日期这样简单的东西定义特定类型是有价值的？毕竟，我们可以只定义一个简单的数据结构：

```cpp
struct Date {
    int day, month, year;
};
```

每个程序员都可以决定如何使用它。然而，如果我们这样做，每个用户都必须直接操作 `Date` 的组件，或提供单独的函数来做到这一点。实际上，日期的概念将散布在整个系统中，这将使其难以理解、文档化或更改。不可避免地，仅将一个概念作为简单结构提供，会给结构的每个用户带来额外工作。

另外，尽管 `Date` 类型看起来简单，但要做好也需要一些思考。例如，递增 `Date` 必须处理闰年、月份长度不同的事实等等。另外，日-月-年表示法对于许多应用来说相当糟糕。如果我们决定更改它，只需修改一组指定的函数。例如，要将 `Date` 表示为1970年1月1日之前或之后的天数，只需更改 `Date` 的成员函数。

为简化，我决定取消更改默认日期的概念。这样做消除了某些混淆机会以及多线程程序中竞态条件的可能性（§5.5.1）。我曾认真考虑彻底取消默认日期的概念。那将迫使用户始终显式初始化他们的 `Date`。然而，这可能不便且令人惊讶，更重要的是，泛型代码常用的接口要求默认构造（§17.3.3）。这意味着，作为 `Date` 的设计者，我必须选择默认日期。我选择了1970年1月1日，因为那是C和C++标准库时间例程的起点（§35.2，§43.6）。显然，取消 `set_default_date()` 导致 `Date` 的通用性有所丧失。然而，设计——包括类设计——关乎做出决策，而不仅仅是决定推迟决策或让所有选项对用户保持开放。

为保留未来改进的机会，我将 `default_date()` 声明为辅助函数：

```cpp
const Date& Chrono::default_date();
```

这并未说明默认日期实际是如何设置的。

### 16.3.1 成员函数

自然，必须在某处为每个成员函数提供实现。例如：

```cpp
Date::Date(int dd, Month mm, int yy)
    :d(dd), m(mm), y(yy)
{
    if (y == 0) y = default_date().year();
    if (m == Month()) m = default_date().month();
    if (d == 0) d = default_date().day();

    if (!is_valid()) throw Bad_date();
}
```

构造函数检查所提供的数据是否表示一个有效的 `Date`。如果不是，例如对于 {Month::feb,1994}，它会抛出异常（§2.4.3.1，第13章），表明出了问题。如果所提供的数据可接受，则进行明显的初始化。初始化是一个相对复杂的操作，因为它涉及数据验证。这相当典型。另一方面，一旦 `Date` 被创建，就可以在不再检查的情况下使用和复制。换句话说，构造函数为类建立了不变量（在此例中，即它表示一个有效日期）。其他成员函数可以依赖该不变量并必须维护它。这种设计技术可以极大地简化代码（参见 §2.4.3.2，§13.4）。

我使用 `Month()` 的值——它不代表月份且整数值为0——来表示“选择默认月份”。我本可以在 `Month` 中专门定义一个枚举值来表示这一点。但我决定，使用一个明显异常的值来表示“选择默认月份”比给人一年有13个月的印象更好。请注意，`Month(1)`（即0）可以使用，因为它在枚举 `Month` 保证的范围内（§8.4）。

我使用成员初始化器语法（§17.4）来初始化成员。之后，我检查0并根据需要修改值。这显然在（希望很少见的）错误情况下无法提供最佳性能，但使用成员初始化器使代码结构清晰。这使得风格比替代方案更不易出错且更易于维护。如果我追求最佳性能，我会使用三个单独的构造函数，而不是一个带有默认参数的构造函数。

我考虑将验证函数 `is_valid()` 设为公有。然而，我发现由此产生的用户代码比依赖捕获异常的代码更复杂且不够健壮：

```cpp
void fill(vector<Date>& aa)
{
    while (cin) {
        Date d;
        try {
            cin >> d;
        }
        catch (Date::Bad_date) {
            // ... my error handling ...
            continue;
        }
        aa.push_back(d); // see §4.4.2
    }
}
```

然而，检查一组 (d,m,y) 值是否为有效日期并非依赖于 `Date` 表示的计算，因此我通过辅助函数实现了 `is_valid()`：

```cpp
bool Date::is_valid()
{
    return is_date(d,m,y);
}
```

为什么既要有 `is_valid()` 又要有 `is_date()`？在这个简单的示例中，我们只需一个就能应付，但我可以想象有些系统，其中 `is_date()`（如这里所示）检查 (d,m,y) 元组是否表示有效日期，而 `is_valid()` 则对该日期是否可以合理表示进行额外检查。例如，`is_valid()` 可能会拒绝现代日历普遍使用之前的日期。

像这样简单的具体类型常见的情况是，`Date` 的成员函数定义在平凡和不太复杂之间变化。例如：

```cpp
inline int Date::day() const
{
    return d;
}
```

