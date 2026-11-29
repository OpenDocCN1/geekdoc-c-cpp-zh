
## 第18章 运算符重载

### 18.3.1 成员运算符与非成员运算符

complex 类是一个具体类型，因此其设计遵循 §16.3 中的指导原则。此外，复数算术的使用者高度依赖运算符，因此 complex 的定义会牵涉到运算符重载的大多数基本规则。

本节开发的 complex 类型使用 double 作为其标量，并且大致等价于标准库中的 complex<double>（§40.4）。

我倾向于尽量减少直接操作对象表示的函数数量。这可以通过仅在类中定义那些本质上会修改其第一个参数值的运算符（例如 +=）来实现。那些仅根据参数值产生新值的运算符（例如 +）则在类外定义，并在其实现中使用这些基本运算符：

```
class complex {
double re, im;
public:
complex& operator+=(complex a); // needs access to representation
// ...
};
complex operator+(complex a, complex b)
{
return a += b; // access representation through +=
}
```

这个 **operator+()** 的参数是按值传递的，因此 **a+b** 不会修改其操作数。

给定这些声明，我们可以编写：

```
void f(complex x, complex y, complex z)
{
complex r1 {x+y+z}; // r1 = operator+(operator+(x,y),z)
complex r2 {x}; // r2 = x
r2 += y;
// r2.operator+=(y)
r2 += z;
// r2.operator+=(z)
}
```

除了可能的效率差异外，**r1** 和 **r2** 的计算是等价的。

复合赋值运算符（如 += 和 *=）通常比其“简单”对应运算符 + 和 * 更容易定义。这起初会让大多数人感到惊讶，但这源于这样一个事实：+ 操作涉及三个对象（两个操作数和结果），而 += 操作只涉及两个对象。在后一种情况下，通过消除对临时变量的需求，运行时效率得到提高。例如：

```
inline complex& complex::operator+=(complex a)
{
re += a.re;
im += a.im;
return *this;
}
```

这不需要临时变量来保存加法结果，并且编译器可以完美地内联它。

一个好的优化器也会为普通 + 运算符的使用生成接近最优的代码。

然而，我们并不总是拥有好的优化器，而且并非所有类型都像 *complex* 那样简单，因此 §19.4 讨论了定义可直接访问类表示的运算符的方法。

### 18.3.2 混合模式算术

为了处理 2+z（其中 z 是一个 *complex*），我们需要定义 operator + 来接受不同类型的操作数。用 Fortran 的术语来说，我们需要 *混合模式算术*。我们可以通过添加运算符的适当版本来简单实现这一点：

```
class complex {
double re, im;
public:
complex& operator+=(complex a)
{
re += a.re;
im += a.im;
return *this;
}

complex& operator+=(double a)
{
re += a;
return *this;
}

// ...

};
```

operator+() 的三个变体可以在 complex 外部定义：

```
complex operator+(complex a, complex b)
{
return a += b; // calls complex::operator+=(complex)
}

complex operator+(complex a, double b)
{
return {a.real()+b, a.imag()};
}

complex operator+(double a, complex b)
{
return {a+b.real(),b.imag()};
}
```

访问函数 real() 和 imag() 在 §18.3.6 中定义。

给定这些 + 的声明，我们可以编写：

```
void f(complex x, complex y)
{
auto r1 = x+y; // calls operator+(complex,complex)
auto r2 = x+2; // calls operator+(complex,double)
auto r3 = 2+x; // calls operator+(double,complex)
auto r4 = 2+3; // built-in integer addition
}
```

为了完整起见，我添加了整数加法。

### 18.3.3 转换

为了处理使用标量对 complex 变量进行赋值和初始化，我们需要将标量（整数或浮点数）转换为 complex。例如：complex b {3}; // 应该表示 b.re=3，b.im=0

```
void comp(complex x)
{
x = 4;
// should mean x.re=4, x.im=0
// ...
}
```

我们可以通过提供一个接受单个参数的构造函数来实现这一点。接受单个参数的构造函数指定从其参数类型到构造函数类型的转换。例如：

```
class complex {
double re, im;
public:
complex(double r) : re{r}, im{0} { }
// build a complex from a double
// ...
};
```

该构造函数指定了实数轴在复平面中的传统嵌入。

构造函数是创建给定类型值的规则。当需要某个类型的值，并且该值可以通过构造函数从作为初始化值或赋值提供的值创建时，就会使用构造函数。因此，需要单个参数的构造函数不必显式调用。例如：

```
complex b {3};
```

意思是

```
complex b {3,0};
```

用户定义的转换只有在唯一时才会被隐式应用（§12.3）。如果你不希望构造函数被隐式使用，请将其声明为 **explicit**（§16.2.6）。

当然，我们仍然需要接受两个 **doubles** 的构造函数，并且将 **complex** 初始化为 {0,0} 的默认构造函数也很有用：

```
class complex {
double re, im;
public:
complex() : re{0}, im{0} { }
complex(double r) : re{r}, im{0} { }
complex(double r, double i) : re{r}, im{i} { }
// ...
};
```

使用默认参数，我们可以简写为：

```
class complex {
double re, im;
public:
complex(double r = 0, double i = 0) : re{r}, im{i} { }
// ...
};
```

默认情况下，复制 complex 值被定义为复制实部和虚部（§16.2.2）。

例如：

```
void f()
{
complex z;
complex x {1,2};
complex y {x}; // y also has the value {1,2}
z = x;
// z also has the value {1,2}
}
```

### 18.3.3.1 操作数的转换

我们为四个标准算术运算符中的每一个定义了三个版本：

```
complex operator+(complex,complex);
complex operator+(complex,double);
complex operator+(double,complex);
// ...
```

这可能会变得繁琐，而繁琐的事情很容易出错。如果每个函数的每个参数类型都有三种备选方案，那该怎么办？我们将需要每个单参数函数的三个版本、每个双参数函数的九个版本、每个三参数函数的 27 个版本，等等。这些变体通常非常相似。事实上，几乎所有变体都涉及将参数简单转换为公共类型，然后执行标准算法。

为每种参数组合提供不同函数版本的替代方案是依赖转换。例如，我们的 complex 类提供了一个将 double 转换为 complex 的构造函数。因此，我们可以只为 complex 声明一个相等运算符版本：

```
bool operator==(complex,complex);
void f(complex x, complex y)
{
x==y; // means operator==(x,y)
x==3; // means operator==(x,complex(3))
3==y; // means operator==(complex(3),y)
}
```

可能有一些理由更倾向于定义单独的函数。例如，在某些情况下，转换可能带来开销，而在其他情况下，可以为特定参数类型使用更简单的算法。在这些问题不显著的地方，依赖转换并仅提供函数的最通用变体——可能再加上少数几个关键变体——可以控制混合模式算术可能产生的变体组合爆炸。

当函数或运算符存在多个变体时，编译器必须根据参数类型和可用的（标准和用户定义的）转换来选择“正确”的变体。除非存在最佳匹配，否则表达式是有歧义的，并且是错误的（参见 §12.3）。

在表达式中通过显式或隐式使用构造函数构造的对象是自动的，并将在最早的时机被销毁（参见 §10.3.4）。

不会对 .（或 ->）的左侧应用隐式用户定义转换。即使 . 是隐式的，情况也是如此。例如：

```
void g(complex z)
{
3+z; // OK: complex(3)+z
3.operator+=(z); // error: 3 is not a class object
3+=z; // error: 3 is not a class object
}
```

