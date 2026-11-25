

## 8.6 运算符重载

你可以为类或枚举操作数定义几乎所有 C++ 运算符。这通常被称为 *运算符重载*。当我们希望为自己设计的类型提供常规表示法时，我们会使用它。例如，我们可以为我们的 *Month* 类型提供一个递增运算符：

```
enum class Month {
jan=1, feb, mar, apr, may, jun, jul, aug, sep, oct, nov, dec
};
```

```
Month operator++(Month& m) // prefix increment operator
{
m = (m==Month::dec) ? Month::jan : Month(to_int(m)+1); // "wrap around"
return m;
}
```

`? :` 构造是一种“算术 if”：如果 `m==Dec`，则 `m` 变为 Jan，否则为 `Month(to_int(m)+1)`。这是一种相当优雅的方式，用来表达月份在 12 月之后会“循环”的事实。现在可以这样使用 Month 类型：

- Month m = Month::oct;
- ++m; // m 变为 nov
- ++m; // m 变为 dec
- +++m; // m 变为 jan（“循环”）

你可能不认为递增 Month 足够常见，值得定义一个特殊运算符。也许确实如此，但输出运算符呢？我们可以这样定义一个：

```
vector<string> month_tbl = {"Not a month", "January", "February", "March", /* ... */ };
```

```
ostream& operator<<(ostream& os, Month m)
{
return os << month_tbl[to_int(m)];
}
```

我们给 Month::jan 赋予了常规整数值 1，因此 month_tbl[0] 不代表一个月份。现在，我们可以通过更改 month_tbl 来控制月份在输出时的显示方式。例如，我们可以将 month_tbl[to_int(Month::mar)] 设置为 "marzo" 或该月份的其他合适名称；参见 §9.9.3。

我们可以为自己的类型定义 C++ 提供的几乎任何运算符，但只能是现有的运算符，例如 +、-、/、%、[]、()、->、&、<、<=、> 和 >=。我们不能定义自己的运算符；我们可能希望在程序中使用 ** 或 @ 作为运算符，但 C++ 不允许。我们只能使用运算符的常规操作数个数来定义运算符。例如，我们可以定义一元 -，但不能定义一元 <=（小于等于），也可以定义二元 +，但不能定义二元 !（非）。基本上，该语言允许我们为自己定义的类型使用现有语法，但不允许扩展该语法。

重载运算符必须至少有一个用户定义的类型作为操作数：

```
int operator+(int,int); // error: you can’t overload built-in +
Vector operator+(const Vector&, const Vector&); // OK
Vector operator+=(const Vector&, int); // OK
```

一般来说，除非你确定为某个类型定义运算符能对代码产生重大积极影响，否则最好不要这样做。此外，只应使用运算符的常规含义来定义运算符：+ 应该表示加法，二元 * 表示乘法，[] 表示访问，() 表示调用，等等。这只是建议，而不是语言规则，但这是很好的建议：运算符的常规用法，例如 + 表示加法，可以显著帮助我们理解程序。毕竟，这种用法是数百年来数学符号经验的结果。相反，晦涩的运算符和运算符的非常规用法可能会造成显著的干扰，并成为错误的来源。我们不会详细阐述这一点。相反，在接下来的章节中，我们将仅在我们认为合适的少数几个地方使用运算符重载。

请注意，最有趣的重载运算符并不是人们常认为的 +、-、* 和 /，而是 =（赋值）、==（相等）、<（小于）、->（解引用）、[]（下标）和 ()（调用）。

```
TRY THIS
Write, compile, and run a small example using ++ and << for Month.
```

## 8.7 类接口

我们一直主张，类的公共接口和实现部分应该分开。只要我们为仅仅是数据集合的类型保留使用 struct 的可能性，很少有专业人士会不同意。但是，我们如何设计一个好的接口？什么区分了良好的公共接口和一团糟？这个问题的一部分答案只能通过示例来给出，但有一些我们可以列出的一般原则，并且在 C++ 中得到了一定的支持：

- 保持接口完整。
- 保持接口最小。
- 提供构造函数。
- 支持复制（或禁止它）（参见 §12.4.1）。
- 使用类型提供良好的参数检查。
- 识别非修改成员函数（参见 §8.7.4）。
- 在析构函数中释放所有资源（参见 §15.5）。

另请参见 §4.5（如何检测和报告运行时错误）。

前两个原则可以合并为

- 保持接口尽可能小，但不能更小。

我们希望接口尽可能小，因为小的接口易于学习和记忆，实现者也不会浪费大量时间去实现不必要且很少使用的功能。小的接口还意味着，当出现问题时，只需检查少数几个函数就能找到问题。平均而言，类的公共成员函数越多，找到 bug 就越困难。但当然，我们希望接口是完整的；否则，它将毫无用处。我们无法使用一个不允许我们完成所有真正需要的操作的接口。对于最小集之外的操作，请使用“辅助函数”（§8.7.5）。

让我们来看看其他一些——不那么抽象且更直接支持的——理想。

### 8.7.1 参数类型

当我们在 §8.4.3 中为 `Date` 定义构造函数时，我们使用了三个 `int` 作为参数。这引起了一些问题：

```
Date d1 (4,5,2005); // oops: year 4, day 2005
Date d2 (2005,4,5); // April 5 or May 4?
```

第一个问题（月份中的非法日期）可以通过构造函数中的测试轻松解决。第二个问题仅仅是书写月份和月内日期的惯例不同；例如，4/5 在美国是 4 月 5 日，在英国是 5 月 4 日。我们无法通过计算来解决这个问题，因此必须采取其他措施。明显的解决方案是使用 `Month` 类型：

```
enum class Month {
    jan=1, feb, mar, apr, may, jun, jul, aug, sep, oct, nov, dec
};
```

```
// simple Date (use Month type)
class Date {
public:
    Date(int y, Month m, int d); // check for valid date and initialize
    // ...
private:
    int y; // year
    Month m;
    int d; // day
};
```

当我们使用 `Month` 类型时，如果交换了月份和日期，编译器会捕获我们。并且，将枚举用作 `Month` 类型还为我们提供了可用的符号名称。通常，读写符号名称比玩弄数字更容易，因此也更不容易出错：

```
Date d1 (1998, 4, 3); // error: 2nd argument not a Month
Date d2 (1998, 4, Month::mar); // error: 2nd argument not a Month
Date d3 (4, Month::mar, 1998); // oops: run-time error: day 1998
Date d4 (Month::mar, 4, 1998); // error: 2nd argument not a Month
Date d5 (1998, Month::mar, 30); // OK
```

这解决了大多数“意外”。请注意，使用枚举名称限定枚举项 `mar`：`Month::mar`。我们不说 `Month::mar` 是因为 `Month` 不是对象（它是类型），而 `mar` 不是数据成员（它是枚举项——一个符号常量）。在类、枚举或命名空间名称后使用 `::`（§7.6.1），在对象名称后使用 .（点）。

当我们有选择时，我们会在编译时而不是运行时捕获错误。我们更希望编译器找到错误，而不是让我们尝试弄清楚代码中问题出在哪里。重要的是，在编译时捕获的错误不需要我们编写测试和错误处理代码。在编译时捕获错误可以使代码更简单、更快。

这样想的话，我们也能捕获月内日期和年份的交换吗？可以，但解决方案不像 `Month` 那样简单或优雅：毕竟，曾经有过公元 4 年，你可能希望表示它。即使我们将自己限制在现代，相关年份可能也太多，无法全部列在枚举中。

可能我们能做的最好的（在不了解 `Date` 预期用途的情况下）是一个最小的 `Year` 类型：

```
struct Year {
    int y;
};
```

```
class Date {
public:
    Date(Year y, Month m, int d);     // check for valid date and initialize
    // ...
private:
    Year y;
    Month m;
    int d;    // day
};
```

现在我们得到

```
Date dx1 {Year{1998}, 4, 3};    // error: 2nd argument not a Month
Date dx2 {Year{1998}, 4, Month::mar};    // error: 2nd argument not a Month
Date dx3 {4, Month::mar, Year{1998}};    // error: 1st argument not a Month
Date ddc {Month::mar, 4, Year{1998}};    // error: 2nd argument not a Month
Date did {Year{1998}, Month::mar, 30};    // OK
Date ddd {Year{4}, Month::mar, 1998};    // run-time error: Year::Invalid
```

我们可以修改 `Year` 来检查不太可能的年份，但额外的工作值得吗？当然，这取决于你使用 `Date` 解决的问题类型所受的约束。

编程时，我们总是要问自己，对于给定的应用程序，什么是足够好的。我们通常没有奢侈地在已经找到一个足够好的解决方案后，永远地搜索完美的解决方案。再搜索下去，我们甚至可能会想出一些过于复杂、比简单的早期解决方案更糟糕的东西。这就是“最好是好的敌人”（伏尔泰）这句话的一个含义。

### 8.7.2 复制

我们总是需要创建对象；也就是说，我们必须始终考虑初始化和构造函数。可以说，它们是类中最重要的成员：编写它们时，你必须决定初始化对象需要什么，以及值有效意味着什么（不变量是什么？）。仅仅思考初始化就会帮助你避免错误。

接下来要考虑的通常是：我们可以复制对象吗？如果可以，如何复制它们？

对于 `Date` 或 `Month`，答案是我们显然希望复制该类型的对象，并且 `copy` 的含义是平凡的：只需复制所有成员。实际上，这是默认情况。因此，只要你不说其他内容，编译器就会正是这样做。例如，如果你将 `Date` 作为初始化器或赋值的右侧进行复制，则会复制其所有成员：

```
Date holiday {Year{1978}, Month::jul, 4};    // initialization
Date d2 = holiday;
Date d3 = Date{Year{1978}, Month::jul, 4};
```

