

减少相关函数数量的方法是使用默认参数（§12.2.5）。对于 Date，每个参数都可以赋予一个默认值，其含义为“选择默认值：今天。”

```
class Date {
int d, m, y;
public:
Date(int dd =0, int mm =0, int yy =0);
... 
};
```

```
Date::Date(int dd, int mm, int yy)
{
d = dd ? dd : today.d;
m = mm ? mm : today.m;
y = yy ? yy : today.y;
// check that the Date is valid
}
```

当参数值用于表示“选择默认值”时，所选值必须超出该参数的可能取值范围。对于日和月，这显然成立，但对于年份，零可能不是一个明显的选择。幸运的是，欧洲日历中没有公元零年；IAD（year==1）紧随 IBC（year==–1）之后。或者，我们可以直接将默认值用作默认参数：

```
class Date {
int d, m, y;
public:
Date(int dd =today.d, int mm =today.m, int yy =today.y);
... 
};
Date::Date(int dd, int mm, int yy)
{
// check that the Date is valid
}
```

然而，我选择使用 0，以避免将实际值构建到 Date 的接口中。这样，我们日后就有改进默认值实现的选项。

请注意，通过保证对象的正确初始化，构造函数大大简化了成员函数的实现。有了构造函数，其他成员函数不再需要处理未初始化数据的可能性（§16.3.1）。

## 16.2.6 显式构造函数

默认情况下，由单个参数调用的构造函数会作为从其参数类型到其自身类型的隐式转换。例如：

```
complex<double> d {1}; // d=={1,0} (§5.6.2)
```

这种隐式转换非常有用。复数就是一个例子：如果我们省略虚部，就会得到实轴上的一个复数。这正是数学所要求的。然而，在许多情况下，这种转换可能是混淆和错误的重要根源。请考虑 Date：

```
void my_fct(Date d);

void f()
{
    Date d (15);        // plausible: d becomes (15,today.m,today.y)
    // ...
    my_fct(15);         // obscure
    d = 15;             // obscure
    // ...
}
```

最好的情况也是晦涩难懂。数字 15 与 Date 之间没有清晰的逻辑联系，除非涉及我们代码的细节。

幸运的是，我们可以指定构造函数不用作 *隐式* 转换。使用关键字 **显式** 声明的构造函数只能用于初始化和显式转换。例如：

```
class Date {
    int d, m, y;
public:
    explicit Date(int dd =0, int mm =0, int yy =0);
    // ...
};
```

```
Date d1 {15};           // OK: considered explicit
Date d2 = Date{15};     // OK: explicit
Date d3 = {15};         // error: = initialization does not do implicit conversions
Date d4 = 15;           // error: initialization does not do implicit conversions
```

```
void f()
{
    my_fct(15);         // error: argument passing does not do implicit conversions
    my_fct({15});       // error: argument passing does not do implicit conversions
    my_fct(Date{15});   // OK: explicit
    // ...
}
```

带有 = 的初始化被视为 *复制初始化*。原则上，初始化器的副本会被放入被初始化的对象中。然而，这样的副本可能会被优化掉（省略），如果初始化器是右值（§6.4.1），则可能会使用移动操作（§3.3.2，§17.5.2）。省略 = 会使初始化变为显式。显式初始化称为 *直接初始化*。

默认情况下，声明一个可以用单个参数调用的构造函数时应将其声明为 **显式**。除非有充分理由（如 `complex` 的情况），否则不应这样做。如果你定义了一个隐式构造函数，最好记录你的理由，否则维护者可能会怀疑你是疏忽了（或无知）。

如果构造函数在类中声明为 **显式** 并在类外定义，则不能重复该 **显式**：

```
class Date {
    int d, m, y;
public:
    explicit Date(int dd);
    // ...
};
```

```
Date::Date(int dd) { // ... }

explicit Date::Date(int dd) { // ... }
```

大多数 **显式** 重要的示例都涉及单个构造函数参数。然而，**显式** 对于零个或多个参数的构造函数也很有用。例如：

```
struct X {
    explicit X();
    explicit X(int, int);
};
```

```
X x1 = {};        // error: implicit
X x2 = {1,2};    // error: implicit
X x3 {};          // OK: explicit
X x4 {1,2};      // OK: explicit
```

```
int f(X);
```

```
int i1 = f({});      // error: implicit
int i2 = f({1,2});   // error: implicit

int i3 = f(X{});     // OK: explicit
int i4 = f(X{1,2});  // OK: explicit
```

直接初始化与复制初始化的区别在列表初始化（§17.3.4.3）中依然保持。

## 16.2.7 类内初始化器

当我们使用多个构造函数时，成员初始化可能会变得重复。例如：

```
class Date {
    int d, m, y;
public:
    Date(int, int, int);      // day, month, year
    Date(int, int);          // day, month, today's year
    Date(int);               // day, today's month and year
    Date();                  // default Date: today
    Date(const char*);       // date in string representation
    // ...
};
```

我们可以通过引入默认参数来减少构造函数的数量来解决这个问题（§16.2.5）。或者，我们可以向数据成员添加初始化器：

```
class Date {
    int d (today.d);
    int m (today.m);
    int y (today.y);

public:
    Date(int, int, int);    // day, month, year
    Date(int, int);         // day, month, today's year
    Date(int);              // day, today's month and year
    Date();                 // default Date: today
    Date(const char*);      // date in string representation
    // ...
};
```

现在，每个构造函数都会对 d、m 和 y 进行初始化，除非它自己执行初始化。例如：

```
Date::Date(int dd)
    :d(dd)
{
    // check that the Date is valid
}
```

这等价于：

```
Date::Date(int dd)
    :d(dd), m(today.m), y(today.y)
{
    // check that the Date is valid
}
```

## 16.2.8 类内函数定义

在类定义中定义（而不仅仅是声明）的成员函数被视为内联（§12.1.5）成员函数。也就是说，类内定义成员函数适用于小型、极少修改、频繁使用的函数。与它所属的类定义一样，类内定义的成员函数可以通过 #include 在多个翻译单元中复制。与类本身一样，该成员函数的含义在任何 #include 位置都必须相同（§15.2.3）。

成员可以引用其类的另一个成员，而与该成员定义的位置无关（§6.3.4）。请考虑：

```
class Date {
public:
    void add_month(int n) { m+=n; }    // increment the Date's m
    // ...
private:
    int d, m, y;
};
```

也就是说，函数和数据成员的声明与顺序无关。我同样可以这样写：

```
class Date {
public:
    void add_month(int n) { m+=n; } // increment the Date's m
    // ...
private:
    int d, m, y;
};

inline void Date::add_month(int n) // add n months
{
    m+=n; // increment the Date's m
}
```

后一种风格常被用来保持类定义简单易读。它还提供了类接口与实现的文本分离。

显然，我简化了 `Date::add_month` 的定义，只是简单地加上 `n` 并希望得到一个合适的日期，这并不天真（§16.3.1）。

## 16.2.9 可变性

我们可以将一个命名对象定义为常量或变量。换句话说，一个名称可以引用持有 *不可变* 或 *可变* 值的对象。由于精确的术语可能有点笨拙，我们最终将一些变量称为常量，或者更简洁地称为 `const` 变量。尽管这对以英语为母语的人来说可能听起来很奇怪，但该概念很有用，并且深深嵌入 C++ 类型系统中。系统地使用不可变对象可以使代码更易理解，使更多错误在早期被发现，有时还能提高性能。特别是，不可变性在多线程程序中是一个非常有用的属性（§5.5，第 41 章）。

要超越内置类型简单常量的定义而发挥作用，我们必须能够定义操作用户定义类型 `const` 对象的函数。对于独立函数，这意味着接受 `const T&` 参数的函数。对于类，这意味着我们必须能够定义作用于 `const` 对象的成员函数。

### 16.2.9.1 常量成员函数

迄今为止定义的 `Date` 提供了为 `Date` 赋值的成员函数。不幸的是，我们没有提供检查 `Date` 值的方法。这个问题可以通过添加读取日、月和年的函数来轻松解决：

```
class Date {
    int d, m, y;
public:
    int day() const { return d; }
    int month() const { return m; }
    int year() const;

    void add_year(int n); // add n years
    // ...
};
```

