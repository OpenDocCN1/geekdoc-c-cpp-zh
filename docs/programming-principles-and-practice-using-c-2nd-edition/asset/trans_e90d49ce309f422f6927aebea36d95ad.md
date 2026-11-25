

当程序员明确坚持时，这显得很傻：毕竟，程序员可能实际上更清楚。请注意，你不能使用 Month(9999) 表示法，因为那只允许可用于 Month 初始化的值，而 int 则不行。

```
Month int_to_month(int x)
{
    if (x<int(Month::jan) || int(Month::dec)<x) error("bad month");
    return Month(x);
}
```

我们使用 int(Month::jan) 表示法来获取 Month::jan 的 int 表示。基于此，我们可以写

```
void f(int m)
{
    Month mm = int_to_month(m);
    // ...
}
```

我们使用枚举来做什么？基本上，每当我们需要一组相关的命名整数常量时，枚举都很有用。当我们试图表示一组备选项（上、下；是、否、也许；开、关；n、ne、e、se、s、sw、w、nw）或独特值（红、蓝、绿、黄、栗红、深红、黑）时，这种情况经常发生。

### 9.5.1 “普通”枚举

除了枚举类（也称为作用域枚举）之外，还有“普通”枚举，它们与作用域枚举的区别在于会隐式地将枚举器“导出”到枚举的作用域中，并允许隐式转换为 int。例如：

```
enum Month { // note: no “class”
    jan=1, feb, mar, apr, may, jun, jul, aug, sep, oct, nov, dec
};
```

```
Month m = feb; // OK: feb in scope
Month m2 = Month::feb; // also OK
m = 7; // error: can't assign an int to a Month
```

```
int n = m; // OK: we can assign a Month to an int
Month mm = Month(7); // convert int to Month (unchecked)
```

显然，“普通”枚举比枚举类宽松。它们的枚举器可能会“污染”定义枚举器的作用域。这有时很方便，但偶尔会导致意外。例如，如果你尝试将这个 Month 与 iostream 格式化机制（§11.2.1）一起使用，你会发现 12 月的 dec 与十进制的 dec 冲突。

同样，让枚举值转换为 int 有时很方便（当我们需要转换为 int 时，它省去了显式转换的麻烦），但偶尔也会导致意外。例如：

```
void my_code(Month m)
{
    if (m==17) do_something(); // huh: 17th month?
    if (m==monday) do_something_else(); // huh: compare month to
} // Monday?
```

如果 Month 是枚举类，那么这两个条件都无法编译。如果 monday 是“普通”枚举（而非枚举类）的枚举器，那么将月份与星期一进行比较将会成功，但很可能会产生不希望的结果。

优先使用更简单、更安全的枚举类，而不是“普通”枚举，但要预期在旧代码中会发现“普通”枚举：枚举类是 C++11 中的新特性。

## 9.6 运算符重载

你可以为类或枚举操作数定义几乎所有 C++ 运算符。这通常被称为运算符重载。当我们想要为自己设计的类型提供常规表示法时，我们会使用它。例如：

```
enum class Month {
    Jan=1, Feb, Mar, Apr, May, Jun, Jul, Aug, Sep, Oct, Nov, Dec
};
```

```
Month operator++(Month& m) // prefix increment operator
{
    m = (m==Month::Dec) ? Month::Jan : Month(int(m)+1); // “wrap around”
    return m;
}
```

? : 结构是一种“算术 if”：如果 m==Dec，m 变为 Jan，否则变为 Month(int(m)+1)。这是一种相当优雅的方式，用来表达月份在 12 月后“循环”的事实。现在可以这样使用 Month 类型：

```
Month m = Month::Sep;
++m;        // m becomes Oct
++m;        // m becomes Nov
++m;        // m becomes Dec
++m;        // m becomes Jan ("wrap around")
```

你可能认为递增 Month 不够常见，不值得定义特殊运算符。也许是吧，但输出运算符呢？我们可以这样定义一个：

```
vector<string> month_tbl;

ostream& operator<<(ostream& os, Month m)
{
    return os << month_tbl[int(m)];
}
```

这假设 month_tbl 已在某处初始化，以便（例如）month_tbl[int(Month::Mar)] 是“March”或该月份的其他合适名称；参见 §10.11.3。

你可以为自己的类型定义 C++ 提供的几乎任何运算符，但只能是现有的运算符，例如 +、-、*、/、%、[]、()、^、&、|、~、!、<、<=、>、>= 和 ->。你不能定义自己的运算符：你可能希望在程序中拥有 ** 或 ->* 作为运算符，但 C++ 不允许。你只能使用运算符常规的操作数数量来定义运算符：例如，你可以定义一元 –，但不能定义一元 <=（小于等于），也可以定义二元 +，但不能定义二元 !（非）。基本上，语言允许你为自己定义的类型使用现有语法，但不允许扩展该语法。

重载运算符必须至少有一个用户定义的类型作为操作数：

```
int operator+(int,int);        // error: you can’t overload built-in +
Vector operator+(const Vector&, const Vector&);    // OK
Vector operator+=(const Vector&, int);    // OK
```

一般来说，除非你确定这对代码有重大积极改变，否则最好不要为类型定义运算符。此外，只应使用运算符的常规含义来定义运算符：+ 应该是加法，二元 * 是乘法，[] 是访问，() 是调用，等等。这只是建议，不是语言规则，但这是好建议：运算符的常规用法，例如 + 表示加法，可以显著帮助我们理解程序。毕竟，这种用法是数学表示法几百年经验的结果。相反，晦涩的运算符和运算符的非常规用法可能会成为重大干扰和错误的来源。我们不会详细阐述这一点。相反，在接下来的章节中，我们将仅在我们认为合适的少数几个地方使用运算符重载。

请注意，最有趣的重载运算符并非人们常认为的 +、-、* 和 /，而是 =、==、!=、<、[]（下标）和 ()（调用）。

## 9.7 类接口

我们一直主张，类的公共接口和实现部分应该分开。只要我们保留为“纯旧数据”类型使用 struct 的可能性，很少有专业人士会不同意。但是，我们如何设计一个好的接口？什么区分了良好的公共接口和一团糟？这个问题的一部分答案只能通过示例来给出，但有一些一般原则我们可以列出，并且在 C++ 中得到了一定的支持：

- 保持接口完整。
- 保持接口最小化。
- 提供构造函数。
- 支持拷贝（或禁止它）（参见 §14.2.4）。
- 使用类型来提供良好的参数检查。
- 识别非修改成员函数（参见 §9.7.4）。
- 在析构函数中释放所有资源（参见 §17.5）。

另请参见 §5.5（如何检测和报告运行时错误）。

前两项原则可以概括为“保持接口尽可能小，但不要过小”。我们希望接口小，因为小的接口易于学习和记忆，实现者不会花大量时间实现不必要且很少使用的功能。小的接口也意味着当出问题时，只需检查少数几个函数就能找到问题。平均而言，公共成员函数越多，找到 bug 就越困难——请不要让我们谈论调试带有公共数据的类的复杂性。但当然，我们希望接口完整；否则，它将毫无用处。我们无法使用一个不允许我们做真正需要的一切的接口。

让我们来看看其他——不那么抽象且更直接支持的——理想。

### 9.7.1 参数类型

在 §9.4.3 中定义 Date 的构造函数时，我们使用了三个 int 作为参数。这引起了一些问题：

```
Date d1 (4,5,2005);        // oops: year 4, day 2005
Date d2 (2005,4,5);        // April 5 or May 4?
```

第一个问题（月份中的非法日期）可以通过构造函数中的测试轻松解决。然而，第二个问题（月份与月内日期的混淆）无法通过用户编写的代码捕获。第二个问题仅仅是书写月份和月内日期的惯例不同；例如，在美国 4/5 是 4 月 5 日，在英格兰是 5 月 4 日。既然我们无法通过计算解决这个问题，就必须采取其他措施。显而易见的解决方案是使用 Month 类型：

```
enum class Month {
    jan=1, feb, mar, apr, may, jun, jul, aug, sep, oct, nov, dec
};

// simple Date (use Month type)
class Date {
public:
    Date(int y, Month m, int d);    // check for valid date and initialize
    ...
private:
    int y;                          // year
    Month m;
    int d;                          // day
};
```

当我们使用 Month 类型时，如果交换了月份和日期，编译器会捕获我们，并且将枚举用作 Month 类型还为我们提供了可用的符号名称。通常，读写符号名称比玩弄数字更容易，因此也更不容易出错：

```
Date dx1 (1998, 4, 3);              // error: 2nd argument not a Month
Date dx2 (1998, 4, Month::mar);     // error: 2nd argument not a Month
Date dx3 (4, Month::mar, 1998);     // oops: run-time error: day 1998
Date dx4 (Month::mar, 4, 1998);     // error: 2nd argument not a Month
Date dx5 (1998, Month::mar, 30);    // OK
```

这解决了大多数“意外”。请注意，将枚举器 mar 与枚举名称一起限定：Month::mar。我们不说 mar。

