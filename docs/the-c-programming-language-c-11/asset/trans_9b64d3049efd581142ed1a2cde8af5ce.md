

void f(const List<int>& ii, const List<Rec>& ir)
{
    ii.print_all();
    ir.print_all();
}

ii.print_all() 检查正常，但 ir.print_all() 会产生类型错误，因为没有为 Rec 定义 << 输出运算符。与模板参数相关的错误最早可在针对特定模板实参首次使用模板时检测到。该点称为首次实例化点（§26.3.3）。实现可以将基本上所有检查推迟到程序链接时，对于某些错误，链接时间也是可能进行完整检查的最早时间。无论何时进行检查，检查的规则集是相同的。自然，用户更倾向于早期检查。

## 23.4 类模板成员

与类完全相同，模板类可以拥有多种类型的成员：

- 数据成员（变量和常量）；§23.4.1
- 成员函数；§23.4.2
- 成员类型别名；§23.6
- 静态成员（函数和数据）；§23.4.4
- 成员类型（例如，成员类）；§23.4.5
- 成员模板（例如，成员类模板）；§23.4.6.3

此外，类模板可以声明友元；就像“普通类”可以一样；§23.4.7。

类模板成员的规则即其生成类的规则。也就是说，如果你想了解模板成员的作用，只需查找普通类成员的规则（第 16 章、第 17 章和第 20 章）；这将回答大多数问题。

### 23.4.1 数据成员

与“普通类”一样，类模板可以拥有任何类型的数据成员。非静态数据成员可以在其定义中（§17.4.4）或在构造函数中（§16.2.5）初始化。例如：

```
template<typename T>
struct X {
    int m1 = 7;
    T m2;
    X(const T& x) :m2(x) { }
};
```

```
X<int> xi(9);
X<string> xs ("Rapperswill");
```

非静态数据成员可以是 const，但不幸的是不能是 constexpr。

### 23.4.2 成员函数

与“普通类”一样，类模板的非静态成员函数可以在类内或类外定义。例如：

```
template<typename T>
struct X {
    void mf1() { /* ... */ }     // defined in-class
    void mf2();
};

template<typename T>
void X<T>::mf2() { /* ... */ }   // defined out of class
```

同样，模板的成员函数可以是虚函数，也可以不是。但是，虚成员函数不能同时是成员函数模板（§23.4.6.2）。

### 23.4.3 成员类型别名

成员类型别名（无论是使用 using 还是 typedef 引入，§6.5）在类模板设计中起着重要作用。它们以易于从类外部访问的方式定义类的相关类型。例如，我们将容器的迭代器类型和元素类型指定为别名：

```
template<typename T>
class Vector {
public:
    using value_type = T;
    using iterator = Vector_iter<T>;   // Vector_iter is defined elsewhere
    // ...
};
```

模板实参名 T 仅对模板本身可访问，因此其他代码若要引用元素类型，必须提供一个别名。

类型别名在泛型编程中起着重要作用，它允许类设计者为具有共同语义的不同类（和类模板）中的类型提供通用名称。作为成员别名的类型名称通常称为关联类型。value_type 和 iterator 名称借用自标准库的容器设计（§33.1.3）。如果类缺少所需的成员别名，可以使用特征（trait）来补偿（§28.2.4）。

### 23.4.4 静态成员

未在类内定义的静态数据或函数成员必须在程序中有唯一定义。例如：

```
template<typename T>
struct X {
    static constexpr Point p (100,250);   // Point must be a literal type (§10.4.3)
    static const int m1 = 7;
    static int m2 = 8;                    // error: not const
    static int m3;
    static void f1() { /* ... */ }
    static void f2();
};
```

```
template<typename T> int X<T>::m1 = 88;
template<typename T> int X<T>::m3 = 99; // error: two initializers
```

```
template<typename T> void X<T>::f2() { /* ... */ }
```

与非模板类一样，字面量类型的 const 或 constexpr 静态数据成员可以在类内初始化，且无需在类外定义（§17.4.5，§iso.9.2）。

静态成员仅在被使用时才需要定义（§iso.3.2，§iso.9.4.2，§16.2.12）。例如：

```
template<typename T>
struct X {
    static int a;
    static int b;
};
```

```
int* p = &X<int>::a;
```

如果这是程序中对 X<int> 的全部引用，我们将对 X<int>::a 得到“未定义”错误，但不会对 X<int>::b 得到该错误。

### 23.4.5 成员类型

与“普通类”一样，我们可以将类型定义为成员。通常，这种类型可以是类或枚举。例如：

```
template<typename T>
struct X {
    enum E1 { a, b };
    enum E2; // error: underlying type not known
    enum class E3;
    enum E4 : char;
    struct C1 { /* ... */ };
    struct C2;
};
```

```
template<typename T>
enum class X<T>::E3 { a, b }; // needed
```

```
template<typename T>
enum class X<T>::E4 : char { x, y }; // needed
```

```
template<typename T>
struct X<T>::C2 { /* ... */ }; // needed
```

成员枚举的类外定义仅允许用于我们知道其底层类型的枚举（§8.4）。

通常，非类枚举的枚举常量被放置在枚举的作用域中；也就是说，对于成员枚举，枚举常量位于其类的作用域中。

### 23.4.6 成员模板

类或类模板可以拥有本身就是模板的成员。这使我们能以令人满意的控制力和灵活性来表示相关类型。例如，复数最好表示为某个标量类型的值对：

```
template<typename Scalar>
class complex {
    Scalar re, im;
public:
    complex() : re(), im() {} // default constructor
    template<typename T>
    complex(T rr, T ii = 0):re(rr), im(ii) { }
    complex(const complex&) = default; // copy constructor
    template<typename T>
    complex(const complex<T>& c) :re(c.real()), im(c.imag()) { }
    // ...
};
```

这允许复数类型之间在数学上有意义的转换，同时禁止不希望的窄化转换（§10.5.2.6）：

```
complex<float> cf; // default value
complex<double> cd (cf); // OK: uses float to double conversion
complex<float> cf2 (cd); // error: no implicit double->float conversion

complex<float> cf3 (2.0,3.0); // error: no implicit double->float conversion
complex<double> cd2 (2.0f,3.0f); // OK: uses float to double conversion

class Quad { // no conversion to int
};

complex<Quad> cq; // error: no Quad to int conversion
complex<int> ci (cq); // error: no Quad to int conversion
```

鉴于 complex 的此定义，我们可以从 complex<T2> 或一对 T2 值构造 complex<T1，当且仅当我们可以从 T2 构造 T1。这似乎是合理的。

请注意，complex<double> 到 complex<float> 情况下的窄化错误将不会被捕获，直到实例化 complex<float> 的模板构造函数，并且仅是因为我在构造函数的成员初始化器中使用了 {} 初始化语法（§6.3.5）。该语法不允许窄化。

使用（旧的）() 语法会使我们面临窄化错误的风险。例如：

```
template<typename Scalar>
class complex {
    Scalar re, im; // old style
public:
    complex() :re(0), im(0) { }
    template<typename T>
    complex(T rr, T ii) :re(rr), im(ii) { }
    // ...
    complex(const complex&) = default; // copy constructor
    template<typename T>
    complex(const complex<T>& c) :re(c.real()), im(c.imag()) { }
    // ...
};

complex<float> cf4 (2.1,2.9); // ouch! narrows
complex<float> cf5 (cd); // ouch! narrows
```

我认为这是在初始化中始终使用 {} 表示法的又一个理由。

### 23.4.6.1 模板和构造函数

为了尽量减少混淆的可能性，我显式添加了一个默认拷贝构造函数。省略它不会改变定义的含义：complex 仍然会获得一个默认拷贝构造函数。出于技术原因，模板构造函数永远不会用于生成拷贝构造函数，因此如果没有显式声明的拷贝构造函数，将生成一个默认拷贝构造函数。同样，拷贝赋值、移动构造函数和移动赋值（§17.5.1，§17.3.1）必须定义为非模板运算符，否则将生成默认版本。

### 23.4.6.2 模板和虚函数

成员模板不能是虚函数。例如：

```
class Shape {
    // ...
    template<typename T>
    virtual bool intersect(const T&) const =0; // error: virtual template
};
```

这必须是非法的。如果允许，则无法使用实现虚函数的传统虚函数表技术（§3.2.3）。链接器每次有人使用新参数类型调用 intersect() 时，都必须为类 Shape 的虚表添加一个新条目。以这种方式使链接器实现复杂化被认为是不可接受的。特别是，处理动态链接将需要与最常用的技术相当不同的实现技术。

