
```cpp
int i = c1+c2;
// i = 64
ptg10564057
c1 = c1+c2;
// range error: c1 can't be 64
i = c3-64; // i = -4
c2 = c3-64;
// range error: c2 can't be -4
c3 = c4;
// no range check (not necessary)
}
```

转换函数在处理数据结构时似乎特别有用：当读取（由转换运算符实现）很简单时，赋值和初始化却明显要复杂得多。

istream 和 ostream 类型依赖转换函数来支持诸如 `while (cin>>x)` 这样的语句。

```cpp
cout<<x;
```

输入操作 `cin>>x` 返回一个 `istream&`。该值会被隐式转换为一个表示 `cin` 状态的值。随后，`while` 可以测试这个值（参见 §38.4.4）。不过，通常不建议以会在转换过程中丢失信息的方式，定义从一种类型到另一种类型的隐式转换。

## 18.4.1 转换运算符

一般来说，谨慎地使用转换运算符是明智的。使用过度会导致歧义。这类歧义会被编译器捕获，但解决起来可能很麻烦。也许最好的做法是先通过命名函数进行转换，例如 `X::make_int()`。如果这样的函数变得足够流行，以至于显式使用显得笨拙，就可以用转换运算符 `X::operator int()` 替换它。

如果同时定义了用户定义转换和用户定义运算符，就可能在用户定义运算符与内置运算符之间产生歧义。例如：

```cpp
int operator+(Tiny,Tiny);

void f(Tiny t, int i)
{
t+i; // error, ambiguous: "operator+(t,Tiny(i))" or "int(t)+i"?
}
```

因此，对于给定类型，通常最好只依赖用户定义转换或用户定义运算符之一，而不是两者都用。

### 18.4.2 explicit 转换运算符

转换运算符通常被定义为可以在任何地方使用。不过，也可以将转换运算符声明为 `explicit`，使其仅适用于直接初始化（§16.2.6），就像使用等价的显式构造函数那样。例如，标准库中的 `unique_ptr`（§5.2.1，§34.3.1）具有到 `bool` 的显式转换：

```cpp
template <typename T, typename D = default_delete<T>>
class unique_ptr {
public:
    // ...

    explicit operator bool() const noexcept;
    // does *this hold a pointer (that is not nullptr)?
    // ...
    
    ptg10564057
};
```

将这一转换运算符声明为 `explicit` 的原因，是避免它在令人意外的上下文中被使用。

考虑：

```cpp
void use(unique_ptr<Record> p, unique_ptr<int> q)
{
    if (!p)
    // OK: we want this use

    throw Inv alid_unique_ptr{};

    bool b = p;
    // error ; suspicious use

    int x = p+q;
    // error ; we definitely don't want this

}
```

如果 `unique_ptr` 到 `bool` 的转换不是 `explicit`，最后两个定义本可以编译通过。

`b` 的值将变为 `true`，而 `x` 的值将变为 1 或 2（取决于 `q` 是否有效）。

## 18.4.3 歧义

如果存在赋值运算符 `X::operator=(Z)`，使得 `V` 是 `Z`，或者存在从 `V` 到 `Z` 的唯一转换，那么将类型为 `V` 的值赋给类 `X` 的对象是合法的。初始化也按同样方式处理。

在某些情况下，可以通过重复使用构造函数或转换运算符来构造所需类型的值。这必须通过显式转换来处理；只允许一级用户定义隐式转换。在某些情况下，所需类型的值可以用多种方式构造；这类情况是非法的。例如：

```cpp
class X { /* ... */ X(int); X(const char*); };
class Y { /* ... */ Y(int); };
class Z { /* ... */ Z(X); };

X f(X);
Y f(Y);
Z g(Z);

void k1()
{
f(1); // error : ambiguous f(X(1)) or f(Y(1))?
f(X{1}); // OK
f(Y{1}); // OK
g("Mack"); // error : two user-defined conversions needed; not tried
g(Z{X{"Mack"}}); // OK
g(X{"Doc"}); // OK: g(Z{X{"Doc"}}))
g(Z{"Suzy"}); // OK: g(Z{X{"Suzy"}}))
}
```

只有在不使用用户定义转换（即仅使用内置转换）就无法解析调用时，才会考虑用户定义转换。例如：

```cpp
ptg10564057

class XX { /* ... */ XX(int); };
void h(double);
void h(XX);
void k2()
{
h(1); // h(double {1}) or h(XX {1})? h(double {1})!
}
```

调用 `h(1)` 意味着 `h(double(1))`，因为该备选方案只使用标准转换，而不是用户定义转换（§12.3）。

转换规则既不是最容易实现的，也不是最容易文档化的，也不是可以设计出的最通用的规则。不过，它们要安全得多，而且由此得到的解析结果通常比替代方案更不令人意外。手动解决歧义，远比查找由意外转换引起的错误容易。

坚持严格的从底向上分析意味着返回类型不会用于重载解析。例如：

```cpp
class Quad {
public:
    Quad(double);
    // ...
};

Quad operator+(Quad,Quad);

void f(double a1, double a2)
{
    Quad r1 = a1+a2;
    // double-precision floating-point add

    Quad r2 = Quad{a1}+a2; // force quad arithmetic
}
```

做出这一设计选择的部分原因是，严格的从底向上分析更易于理解；另一部分原因是，编译器不应负责决定程序员可能希望加法使用哪种精度。

一旦确定了初始化或赋值两侧的类型，就会使用这两个类型来解析该初始化或赋值。例如：

```cpp
class Real {
public:
operator double();
operator int();
// ...
};
void g(Real a)
{
double d = a;
// d = a.double();
ptg10564057
int i = a;
// i = a.int();
d = a;
// d = a.double();
i = a;
// i = a.int();
}
```

在这些情况下，类型分析仍然是自底向上的，任一时刻只考虑单个运算符及其参数类型。

## 18.5 建议

- [1] 定义运算符主要是为了模仿常规用法；§18.1.
- [2] 如果默认行为不适合某个类型，请重新定义或禁止复制；§18.2.2.
- [3] 对于大型操作数，使用 const 引用参数类型；§18.2.4.
- [4] 对于大型结果，使用移动构造函数；§18.2.4.
- [5] 对于需要访问表示形式的操作，优先使用成员函数而非非成员函数；§18.3.1.
- [6] 对于不需要访问表示形式的操作，优先使用非成员函数而非成员函数；§18.3.2.
- [7] 使用命名空间将辅助函数与“其”类关联起来；§18.2.5.
- [8] 对于对称运算符，使用非成员函数；§18.3.2.
- [9] 使用成员函数来表示需要左值为左操作数的运算符；§18.3.3.1.
- [10] 使用用户定义字面量来模仿常规表示法；§18.3.4.
- [11] 仅当类的基本语义需要时，才为数据成员提供“set() 和 get() 函数”；§18.3.5.
- [12] 谨慎引入隐式转换；§18.4.
- [13] 避免破坏值（“窄化”）转换；§18.4.1.
- [14] 不要将同一转换既定义为构造函数又定义为转换运算符；§18.4.3.

# 19 特殊运算符

> 我们都是特例。
> 
> – 阿尔贝·加缪

- 引言
- 特殊运算符

下标；函数调用；解引用；递增和递减；分配和释放；用户定义字面量

- 一个 String 类

基本操作；访问字符；表示形式；成员函数；辅助函数；使用我们的 String

- 友元

寻找友元；友元与成员

- 建议

## 19.1 引言

重载不仅用于算术和逻辑运算。事实上，运算符在容器（例如 `vector` 和 `map`；§4.4）、“智能指针”（例如 `unique_ptr` 和 `shared_ptr`；§5.2.1）、迭代器（§4.5）以及其他与资源管理相关的类的设计中至关重要。

## 19.2 特殊运算符

这些运算符

```
[] () -> ++ -- new
delete
```
