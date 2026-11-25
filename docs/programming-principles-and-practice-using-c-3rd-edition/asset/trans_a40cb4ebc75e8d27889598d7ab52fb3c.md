
我们现在可以尝试使用新定义的变量：

```
last.add_day(1);
add_day(2); // error: what date?
```

请注意，成员函数 `add_day()` 是针对特定 `Date` 使用点成员访问符号调用的。我们将在 §8.4.4 中展示如何定义成员函数。

在 C++98 中，人们使用圆括号来界定初始化列表，因此你会看到大量如下代码：

```
Date last(2000,12,31); // OK (old style)
```

我们更喜欢使用 `{}` 作为初始化列表，因为它清楚地表明何时进行初始化（构造），而且这种表示法也更加通用。从逻辑上讲，即使是内置类型也有构造函数，因此我们可以写：

```
int x {7}; // OK (initializer list style)
x = int(9);
```

当我们编写可用于内置类型和用户定义类型混合的函数时（第 18 章），使用统一表示法的能力就变得至关重要。

### 8.4.3 将细节保持私有

我们仍然有一个问题：如果有人忘记使用成员函数 `add_day()` 怎么办？如果有人决定直接修改月份怎么办？毕竟，我们“忘记”提供相应的功能：

```
Date birthday(1960,12,31); // December 31, 1960
birthday.d = 32; // ouch! Invalid date (birthday.d=32 makes birthday invalid)
```

```
Date today (1924,2,3);
today.m = 14; // ouch! Invalid date (today.m=14 makes today invalid)
```

只要我们让 `Date` 的表示对所有人都可访问，总会有人——无论是无意还是故意——把它搞乱；也就是说，有人会做出产生无效值的事情。在这些示例中，我们给 `Date` 赋予了与日历日期不符的值。这种无效对象是定时炸弹；迟早会有人天真地使用无效值，从而导致运行时错误，或者——通常更糟——产生错误的结果。

这些考虑使我们得出结论：`Date` 的表示应对用户不可访问，除非通过我们提供的公共成员函数。以下是初步版本：

```
// simple Date (control access)
class Date {
 int y, m, d; // year, month, day
 public:
 Date(int y, int m, int d); // check for valid date and initialize
 void add_day(int n); // increase the Date by n days
 int month() { return m; }
 int day() { return d; }
 int year() { return y; }
};
```

我们可以这样使用它：

```
Date birthday (1970, 12, 30);      // OK
birthday.m = 14;                   // error: Date::m is private
cout << birthday.month() << "\n";  // we provided a way to read m
```

“有效 Date”的概念是有效值这一思想的一个重要特例。我们努力设计类型，使得值保证是有效的；也就是说，我们隐藏表示，提供只创建有效对象的构造函数，并设计所有成员函数，使其期望有效值，并在返回时只留下有效值。对象的值通常称为其 _状态_，因此有效值的概念通常被称为对象的有效 _状态_。

另一种选择是每次使用对象时都检查其有效性，或者只是希望没有人留下无效值。经验表明，“希望”可能会导致“相当不错”的程序。然而，作为专业人士，生产那些偶尔产生错误结果并偶尔崩溃的“相当不错”的程序，绝非赢得朋友和尊重的方式。我们更喜欢编写可以证明是正确的代码。

定义什么是有效值的规则称为 _不变量_。Date 的不变量（“Date 必须表示过去、现在或未来的某一天”）异常难以精确表述：要记住闰年、公历、时区等。然而，对于 Date 的简单实际用途，我们可以做到。例如，如果我们在分析互联网日志，就不必受公历、儒略历或玛雅历的困扰。如果想不出好的不变量，我们可能只是在处理普通数据。如果是这样，请使用 struct。

### 8.4.4 定义成员函数

到目前为止，我们一直从接口设计者和用户的角度来看 Date。但迟早，我们必须实现这些成员函数。首先，这里是 Date 的一个子集，重新组织以符合先提供公共接口的常见风格：

```
// simple Date (many people prefer implementation details last)
class Date {
public:
    Date(int y, int m, int d);   // constructor: check for valid date and initialize
    void add_day(int n);         // increase the Date by n days
    int month();                 // ...
private:
    int y, m, d;                 // year, month, day
};
```

许多人将公共接口放在前面，因为大多数人关心的是接口。原则上，用户无需查看实现细节。在现实中，我们通常出于好奇，会快速浏览一下，看看实现是否合理，以及实现者是否使用了我们可以学习的技术。然而，除非我们是实现者，否则我们确实倾向于花更多时间在公共接口上。编译器不关心类函数和数据成员的顺序；它会按你喜欢的任何顺序接受声明。

当在类外部定义成员时，我们需要说明它属于哪个类。我们使用 _类名_::_成员名_ 表示法来实现这一点：

```
Date::Date(int yy, int mm, int dd) // constructor
    :y(yy), m(mm), d(dd) // note: member initializers
{
}

void Date::add_day(int n)
{
    // ...
}

int month() // oops: we forgot Date::
{
    return m; // not the member function, can't access m
}
```

y(yy)、m(mm)、d(dd) 表示法称为（成员）初始化列表。我们使用此类列表来显式初始化成员。我们本可以写

```
Date::Date(int yy, int mm, int dd) // constructor
{
    y = yy;
    m = mm;
    d = dd;
}
```

然而，原则上，我们会先对成员进行默认初始化，然后再给它们赋值。这样还会打开在成员被初始化之前意外使用它的可能性。y(yy)、m(mm)、d(dd) 表示法更直接地表达了我们的意图。这种区别与以下两者之间的区别完全相同：

```
int x; // first define the variable x
    // ...

    x = 2; // later assign to x

and

int x = 2; // define and immediately initialize with 2
```

我们也可以直接在类定义中定义成员函数：

```
class Date {
public:
    Date(int yy, int mm, int dd)
        :y(yy), m(mm), d(dd)
    {
    }

    void add_day(int n)
    {
        // ...
    }
}
```

```
int month() { return m; }

// ...
private:
int y, m, d; // year, month, day
};
```

我们首先注意到，类声明变得更大且“更混乱”。在这个示例中，构造函数和 `add_day()` 的代码各可能有十几行。这使得类声明大了好几倍，并且在实现细节中更难找到接口。因此，我们不在类声明中定义大型函数。

不过，请看 `month()` 的定义。它很简单，比将 `Date::month()` 放在类声明外的版本更短。对于这种简短、简单的函数，我们可以考虑直接在类声明中编写定义。

请注意，`month()` 可以引用 `m`，尽管 `m` 定义在 `month()` 之后（下方）。成员可以引用其类的函数或数据成员，而与该其他成员在类中的声明位置无关。在类的有限作用域内，名称必须在使用之前声明这一规则被放宽了。

在类定义中编写成员函数定义有三个效果：

- 该函数将是 `inline`；也就是说，编译器会尝试在每个调用点为函数生成代码，而不是使用函数调用指令来调用公共代码。对于几乎不做任何事情但使用频繁的函数（如 `month()`），这可能是一个显著的性能优势。
- 每当我们修改内联函数的函数体时，该类的所有使用都必须重新编译。如果函数体在类声明之外，只有在类声明本身更改时才需要重新编译用户。函数体更改时不重新编译，在大型程序中这是一个巨大的优势。
- 类定义变得更大。因此，在成员函数定义中查找成员可能更困难。

显而易见的经验法则是：除非你知道需要通过内联微小函数来获得性能提升，否则不要将成员函数体放在类声明中。大型函数（例如五行或更多代码）不受内联的好处，并使类声明更难阅读。我们很少内联包含一两个以上表达式的函数。

**试试这个**

运行目前为止 `Date` 版本的一些示例用例。为此，我们需要 `Date` 的输出运算符。`PPP_support` 中有一个，但目前请使用：

```cpp
ostream& operator<<(ostream& os, Date d)
{
    return os << d.year() << '<' << d.month() << '<' << d.day();
}
```

第 9 章解释了它为什么以及如何工作。
