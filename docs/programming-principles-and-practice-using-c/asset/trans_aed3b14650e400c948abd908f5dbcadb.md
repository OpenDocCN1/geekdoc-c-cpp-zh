

class X {
private:
    int mf(int);
    // ...
};
```

so that

```
X x;        // variable x of type X
int y = x.mf();  // error: mf is private (i.e., inaccessible)
```

用户不能直接引用私有成员。相反，我们必须通过一个可以使用它的公共函数。例如：

```
class X {
    int m;
    int mf(int);
public:
    int f(int i) { m=i; return mf(i); }
};
```

```
X x;
int y = x.f(2);
```

我们使用 private 和 public 的区别来表示接口（用户对类的视图）与实现细节（实现者对类的视图）之间的重要区别。我们在讲解过程中会给出大量示例。这里我们只提到，对于仅仅是数据的东西，这种区别没有意义。因此，对于没有私有实现细节的类，有一种有用的简化表示法。struct 是默认成员为 public 的类：

```
struct X {
    int m;
    // ...
};
```

意味着

```
class X {
public:
    int m;
    // ...
};
```

struct 主要用于成员可以取任意值的数据结构；也就是说，我们无法定义任何有意义的不变式（§9.4.3）。

## 9.4 类的演进

让我们通过展示如何——以及为什么——将一个简单的数据结构演变为带有私有实现细节和支持操作的类，来说明支持类的语言设施及其基本使用技巧。我们使用一个看似平凡的问题：如何在程序中表示日期（例如 1954 年 8 月 14 日）。许多程序中对日期的需求显而易见（商业交易、天气数据、日历程序、工作记录、库存管理等）。唯一的问题是我们如何表示它们。

### 9.4.1 struct 和函数

我们如何表示日期？当被问及时，大多数人会回答：“嗯，年份、月份和日期怎么样？”这不是唯一的答案，也不总是最好的答案，但对于我们的用途来说已经足够了，所以我们就这么做。我们的第一个尝试是一个简单的 struct：

```cpp
// simple Date (too simple?)
struct Date {
    int y; // year
    int m; // month in year
    int d; // day of month
};
```

Date today; // 一个 Date 变量（一个命名对象）

一个 Date 对象，例如 today，将只是三个 int：

| Date: |
|---|
| y: 2005 |
| m: 12 |
| d: 24 |

与 Date 相关的任何地方都不依赖于隐藏数据结构的“魔法”——本章中每个版本的 Date 都是如此。

那么，我们现在有了 Date；我们能对它们做什么呢？从某种意义上说，我们可以做一切，因为我们可以访问 today（以及任何其他 Date）的成员，并随心所欲地读写它们。问题是，没有什么真正方便。几乎我们想对 Date 做的任何事情，都必须用对这些成员的读写来表达。例如：

```
// set today to December 24, 2005
today.y = 2005;
today.m = 24;
today.d = 12;
```

这既乏味又容易出错。你发现错误了吗？凡是乏味的事情都容易出错！例如，这说得通吗？

```
Date x;
x.y = -3;
x.m = 13;
x.d = 32;
```

大概不行，没人会这样写——或者会吗？那这样呢：

```
Date y;
y.y = 2000;
y.m = 2;
y.d = 29;
```

2000 年是闰年吗？你确定吗？

我们接下来要做的是提供一些辅助函数来为我们完成最常见的操作。这样，我们就不必一遍又一遍地重复相同的代码，也不会一遍又一遍地犯同样的错误、发现同样的错误并修复同样的错误。对于几乎每种类型，初始化和赋值都是最常见的操作之一。对于 Date，增加 Date 的值是另一个常见操作，因此我们编写：

```
// helper functions:
```

```
void init_day(Date& dd, int y, int m, int d)
{
 // check that (y,m,d) is a valid date
 // if it is, use it to initialize dd
}
```

```
void add_day(Date& dd, int n)
{
 // increase dd by n days
}
```

我们现在可以尝试使用 Date：

```
void f()
{
    Date today;
    init_day(today, 12, 24, 2005); // oops! (no day 2005 in year 12)
    add_day(today,1);
}
```

首先，我们注意到这种“操作”的有用性——这里作为辅助函数实现。检查日期是否有效足够困难且乏味，以至于如果我们不一次性编写一个检查函数，我们就会偶尔跳过检查，从而得到有 bug 的程序。每当我们定义一个类型，我们都希望为它提供一些操作。我们想要多少操作以及什么样的操作会有所不同。我们如何提供它们（作为函数、成员函数或运算符）也会有所不同，但每当我们决定提供一个类型时，我们都会问自己：“我们希望为这个类型提供哪些操作？”

## 9.4.2 成员函数和构造函数

我们为 Date 提供了一个初始化函数，它对 Date 的有效性进行了重要检查。但是，如果我们不使用检查函数，它们就没什么用。例如，假设我们已经为 Date 定义了输出运算符 <<（§9.8）：

```
void f()
{
    Date today;
    // ...
    cout << today << '\n'; // use today
    // ...
    init_day(today,2008,3,30);
    // ...
    Date tomorrow;
    tomorrow.y = today.y;
    tomorrow.m = today.m;
    tomorrow.d = today.d+1; // add 1 to today
    cout << tomorrow << '\n'; // use tomorrow
}
```

在这里，我们“忘记”了立即初始化 today，而“某人”在我们调用 init_day() 之前就使用了它。“另一个人”决定调用 add_day() 是浪费时间——或者也许没听说过它——于是手动构造了 tomorrow。碰巧的是，这是糟糕的代码——非常糟糕的代码。有时，可能大多数时候，它能工作，但小的更改会导致严重错误。例如，输出未初始化的 Day 会产生乱码输出，而仅通过给成员 d 加 1 来递增日期是一个定时炸弹：当 today 是月份的最后一天时，递增会产生一个无效日期。这种“非常糟糕的代码”最糟糕的方面是它看起来并不糟糕。

这种思维导致对一种不可遗忘的初始化函数以及不易被忽略的操作的需求。实现这一点的基本工具是成员函数，即在类体内声明为类成员的函数。例如：

```
// simple Date
// guarantee initialization with constructor
// provide some notational convenience
struct Date {
    int y, m, d;        // year, month, day
    Date(int y, int m, int d);    // check for valid date and initialize
    void add_day(int n);    // increase the Date by n days
};
```

与类同名的成员函数是特殊的。它被称为构造函数，用于类对象的初始化（“构造”）。忘记初始化带有需要参数的构造函数的类是一个错误——会被编译器捕获——并且有一种特殊的便捷语法来进行此类初始化：

```
Date my_birthday;        // error: my_birthday not initialized
Date today(12,24,2007);    // oops! run-time error
Date last(2000, 12, 31);    // OK (colloquial style)
Date christmas = Date(1976,12,24); // also OK (verbose style)
```

声明 my_birthday 的尝试失败，因为我们没有指定所需的初始值。声明 today 的尝试会通过编译器，但构造函数中的检查代码会在运行时捕获非法日期（12/24/2007——第 12 年的第 24 个月没有第 2007 天）。

last 的定义在变量名后紧跟括号提供初始值——即 Date 构造函数所需的参数。这是为带有需要参数的构造函数的类初始化变量的最常见风格。我们也可以使用更冗长的风格，即显式创建一个对象（这里是 Date(1976,12,24)），然后使用 = 初始化语法用它来初始化变量。除非你真的喜欢打字，否则你很快就会厌倦那种做法。

我们现在可以尝试使用我们新定义的变量：

```
last.add_day(1);
add_day(2);        // error: what date?
```

