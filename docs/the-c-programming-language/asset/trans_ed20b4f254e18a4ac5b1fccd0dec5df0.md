
从用户的角度来看，`string_rep` 不会改变其 `Date` 的状态，因此它显然应该是一个 `const` 成员函数。另一方面，为了使设计合理，`cache` 和 `cache_valid` 成员必须偶尔发生变化。

这类问题可以通过强制转换来粗暴解决，例如使用 `const_cast`（§11.5.2）。不过，也有一些相当优雅且不涉及破坏类型规则的解决方案。

### 16.2.9.3 mutable

我们可以将类的某个成员定义为 `mutable`，这意味着即使在 `const` 对象中也可以修改它：

```cpp
class Date {
public:
    // ...
    string string_rep() const;            // string representation
private:
    mutable bool cache_valid;
    mutable string cache;
    void compute_cache_value() const;     // fill (mutable) cache
    // ...
};
```

现在我们可以按显而易见的方式定义 `string_rep()`：

```cpp
string Date::string_rep() const
{
    if (!cache_valid) {
        compute_cache_value();
        cache_valid = true;
    }
    return cache;
}
```

现在我们可以将 `string_rep()` 用于 `const` 和 `non-const` 对象。例如：

```cpp
void f(Date d, const Date cd)
{
    string s1 = d.string_rep();            // OK!
    string s2 = cd.string_rep();           // OK!
    // ...
}
```

### 16.2.9.4 通过间接实现可变性

当只允许更改一个小对象的表示中的一小部分时，将成员声明为 `mutable` 最为合适。更复杂的情况通常更适合通过将可变数据放在单独的对象中并间接访问它来处理。如果使用这种技术，带缓存的字符串示例变为：

```cpp
struct cache {
    bool valid;
    string rep;
};

class Date {
public:
    // ...
    string string_rep() const;          // string representation
private:
    cache* c;                           // initialize in constructor
    void compute_cache_value() const;   // fill what cache refers to
    // ...
};

string Date::string_rep() const
{
    if (c->valid) {
        compute_cache_value();
        c->valid = true;
    }
    return c->rep;
}
```

支持缓存的编程技术可以推广到各种形式的惰性求值。

请注意，**const** 不会（传递性地）应用于通过指针或引用访问的对象。人类读者可能会将这样的对象视为“一种子对象”，但编译器并不知道这样的指针或引用与其他指针或引用有任何不同。也就是说，成员指针没有任何特殊语义将其与其他指针区分开来。

### 16.2.10 自引用

状态更新函数 `add_year()`、`add_month()` 和 `add_day()`（§16.2.3）被定义为不返回值。对于这样一组相关的更新函数，通常返回对已更新对象的引用会很有用，这样操作就可以链式调用。例如，我们希望编写：

```cpp
void f(Date& d)
{
    // ...
    d.add_day(1).add_month(1).add_year(1);
    // ...
}
```

以便向 `d` 添加一天、一个月和一年。为此，每个函数都必须声明为返回对 `Date` 的引用：

```cpp
class Date {
    // ...
    Date& add_year(int n); // add n years
    Date& add_month(int n); // add n months
    Date& add_day(int n); // add n days
};
```

每个（非 **static**）成员函数都知道它是针对哪个对象被调用的，并且可以显式地引用该对象。例如：

```cpp
Date& Date::add_year(int n)
{
    if (d==29 && m==2 && isleapyear(y+n)) { // Beware of February 29
        d = 1;
        m = 3;
    }
    y += n;
    return *this;
}
```

表达式 `*this` 指向调用成员函数的对象。

在非 **static** 成员函数中，关键字 **this** 是指向调用该函数的对象的指针。在类 X 的非 **const** 成员函数中，**this** 的类型是 X*。然而，**this** 被视为右值，因此无法对 **this** 取地址或向 **this** 赋值。在类 X 的 **const** 成员函数中，**this** 的类型是 **const X***，以防止修改对象本身（另见 §7.5）。

大多数对 **this** 的使用都是隐式的。特别地，在类内部每次引用非 **static** 成员都依赖于隐式使用 **this** 来获取相应对象的成员。例如，`add_year` 函数也可以等价地、但繁琐地定义如下：

```cpp
Date& Date::add_year(int n)
{
    if (this->d==29 && this->m==2 && isleapyear(this->y+n)) {
        this->d = 1;
        this->m = 3;
    }
    this->y += n;
    return *this;
}
```

**this** 的一个常见显式用法是在链表操作中。例如：

```cpp
struct Link {
    Link* pre;
    Link* suc;
    int data;

    Link* insert(int x) // insert x before this
    {
        return pre = new Link(pre, this, x);
    }

    void remove() { // remove and destroy this
        if (pre) pre->suc = suc;
        if (suc) suc->pre = pre;
        delete this;
    }
    // ...
};
```

对于从模板派生类访问基类成员，需要显式使用 **this**（§26.3.7）。

### 16.2.11 成员访问

类 **X** 的成员可以通过将 .（点）运算符应用于类 **X** 的对象来访问，或者通过将 ->（箭头）运算符应用于指向类 **X** 对象的指针来访问。例如：

```cpp
struct X {
    void f();
    int m;
};

void user(X x, X* px)
{
    m = 1;      // error: there is no m in scope
    x.m = 1;    // OK
    x->m = 1;   // error: x is not a pointer
    px->m = 1;  // OK
    px.m = 1;   // error: px is a pointer
}
```

显然，这里有一点冗余：编译器知道一个名称是指 **X** 还是 **X\***，因此单个运算符就足够了。然而，程序员可能会感到困惑，因此从 C 的早期开始，规则就是使用单独的运算符。

在类内部不需要任何运算符。例如：

```cpp
void X::f()
{
    m = 1;    // OK: "this->m = 1;" (§16.2.10)
}
```

也就是说，非限定成员名的行为就像前面加上了 **this->** 一样。请注意，成员函数可以在成员声明之前引用该成员的名称：

```cpp
struct X {
    int f() { return m; } // line: return this's m
    int m;
};
```

如果我们想一般地引用某个成员，而不是引用特定对象的成员，我们使用类名后跟 :: 来限定。例如：

```cpp
struct S {
  int m;
  int f();
  static int sm;
};

int S::f() { return m; }    // S's f
int S::sm = 7;             // S's static member sm (§16.2.12)
int (S::*) pmf() {&S::f};  // S's member f
```

最后一种构造（指向成员的指针）相当罕见且深奥；参见 §20.6。我在这里提到它只是为了强调 `::` 规则的通用性。

### 16.2.12 [static] 成员

为 `Dates` 提供默认值的便利是以一个重要的隐藏问题为代价换来的。我们的 `Date` 类变得依赖于全局变量 `today`。这个 `Date` 类只能在 `today` 被定义且被每段代码正确使用的上下文中使用。这类约束会导致一个类在其最初编写所处的上下文之外变得无用。用户在使用这种依赖上下文的类时会遇到太多令人不快的意外，维护也会变得混乱。也许“只是一个小的全局变量”并不是太难以管理，但这种风格会导致代码除了其原始程序员之外毫无用处。应该避免这种做法。

幸运的是，我们可以在不背负公开可访问全局变量负担的情况下获得这种便利。是类的一部分，*却*不是该类对象的一部分的变量，称为 **static** 成员。**static** 成员恰好只有一份副本，而不是像普通非 **static** 成员那样每个对象一份副本（§6.4.2）。类似地，需要访问类成员，*却*不需要针对特定对象调用的函数，称为 **static** 成员函数。

下面是一种重新设计，它保留了 `Date` 默认构造函数值的语义，同时避免了依赖全局变量所导致的问题：

```cpp
class Date {
  int d, m, y;
  static Date default_date;
public:
  Date(int dd =0, int mm =0, int yy =0);
  // ...
  static void set_default(int dd, int mm, int yy); // set default_date to Date(dd,mm,yy)
};
```

现在我们可以这样定义 `Date` 构造函数以使用 `default_date`：

```cpp
Date::Date(int dd, int mm, int yy)
{
  d = dd ? dd : default_date.d;
  m = mm ? mm : default_date.m;
  y = yy ? yy : default_date.y;

  // ... Check that the Date is valid ...
}
```
