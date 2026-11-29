

{1,2,3,14} 被解释为一个临时构造并像这样使用：

```
const double temp[] = {double(1), double(2), 3.14} ;
const initializer_list<double> tmp(temp,sizeof(temp)/sizeof(double));
vector<double> v(tmp);
```

也就是说，编译器构造一个包含已转换为所需类型（这里是 double）的初始化器的数组。这个数组作为 initializer_list 传递给 vector 的初始化列表构造函数。然后，初始化列表构造函数将数组中的值复制到其自身的元素数据结构中。请注意，initializer_list 是一个小对象（可能是两个字长），因此按值传递是合理的。

底层数组是不可变的，因此在标准规则范围内，{} 列表的含义在两次使用之间不会改变。考虑：

```
void f()
{
    initializer_list<int> lst {1,2,3};
    cout << *lst.begin() << '\n';
    *lst.begin() = 2; // Error: lst is immutable
    cout << *lst.begin() << '\n';
}
```

特别是，{} 列表不可变意味着，从中获取元素的容器必须使用复制操作，而不是移动操作。

{} 列表（及其底层数组）的生存期由其使用所在的作用域决定（§6.4.2）。当用于初始化类型为 initializer_list<T> 的变量时，列表的生存期与变量相同。当用于表达式中（包括作为其他类型变量（如 vector<T>）的初始化器）时，列表在其完整表达式结束时被销毁。

## 11.3.2 限定列表

将初始化列表作为表达式的基本思想是：如果你可以使用如下表示法初始化变量 x：

```
T x (v);
```

那么你可以使用 T(v) 或 new T(v) 作为表达式创建一个具有相同值的对象。使用 new 将对象放置在自由存储区并返回指向它的指针，而“普通 T(v)”则在局部作用域中创建一个临时对象（§6.4.2）。例如：

```
struct S { int a, b; };
```

```
void f()
{
    S v {7,8}; // direct initialization of a variable
    v = S{7,8}; // assign using qualified list
    S p = new S{7,8}; // construct on free store using qualified list
}
```

使用限定列表构造对象的规则与直接初始化的规则相同（§16.2.6）。

看待带有一个元素的限定初始化列表的一种方法是将其视为一种类型转换。例如：

```
template<class T>
T square(T x)
{
    return x*x;
}

void f(int i)
{
    double d = square(double(i));
    complex<double> z = square(complex<double>(i));
}
```

这一思想将在 §11.5.1 中进一步探讨。

## 11.3.3 非限定列表

非限定列表用于预期类型明确已知的场合。它只能作为以下表达式使用：

- 函数参数
- 返回值
- 赋值运算符（=、+=、-= 等）的右操作数
- 下标

例如：

```
int f(double d, Matrix& m)
{
    int v{7};          // initializer (direct initialization)
    int v2 = {7};      // initializer (copy initialization)
    int v3 = m[{2,3}]; // assume m takes value pairs as subscripts

    v = {9};           // right-hand operand of assignment
    v += {68};         // right-hand operand of assignment
    (v) = 9;           // error: not left-hand operand of assignment
    v = 7+{10};        // error: not an operand of a non-assignment operator
    f({10,0});         // function argument
    return {11};       // return value
}
```

不允许非限定列表出现在赋值左侧的主要原因是：C++ 语法允许在该位置使用 { 来表示复合语句（块），这会导致人类可读性成为问题，并且编译器的歧义解析会变得棘手。这并非无法克服的问题，但决定不朝这个方向扩展 C++。

当作为没有使用 = 的命名对象的初始化器（如上面的 v）时，非限定 {} 列表执行直接初始化（§16.2.6）。在所有其他情况下，它执行复制初始化（§16.2.6）。特别是，初始化器中原本多余的 = 限制了给定 {} 列表可以执行的初始化集合。

标准库类型 initializer_list<T> 用于处理可变长度的 {} 列表（§12.2.3）。其最明显的用途是允许用户定义容器的初始化列表（§3.2.1.3），但也可以直接使用；例如：

```
int high_value(initializer_list<int> val)
{
    int high = numeric_traits<int>::lowest();
    if (val.size()==0) return high;
    for (auto x : val)
        if (x>high) high = x;
    return high;
}
```

{} 列表是处理不同长度的同类列表的最简单方式。但是，要注意零元素可能是一种特殊情况。如果是，该情况应由默认构造函数处理（§17.3.3）。

{} 列表的类型只能在所有元素类型相同时才能推导。例如：

```
auto x = {}; // error: no element type
auto x1 = {1}; // initializer_list<int>
auto x2 = {1,2}; // initializer_list<int>
auto x3 = {1,2,3}; // initializer_list<int>
auto x4 = {1,2.0}; // error: nonhomogeneous list
```

不幸的是，我们不会为普通模板参数推导非限定列表的类型。例如：

```
template<typename T>
void f(T);

f({}); // error: type of initializer is unknown
f({1}); // error: an unqualified list does not match 'plain T'
f({1,2}); // error: an unqualified list does not match 'plain T'
f({1,2,3}); // error: an unqualified list does not match 'plain T'
```

我之所以说“不幸的是”，因为这是一种语言限制，而不是基本规则。从技术上讲，可以将这些 {} 列表的类型推导为 initializer_list<T>，就像我们对 auto 初始化器所做的那样。

同样，我们不会推导表示为模板的容器的元素类型。例如：

```
template<class T>
void f2(const vector<T>&s);

f2({1,2,3}); // error: cannot deduce T
f2({"Koma" "Sidney"}); // error: cannot deduce T
```

这也很不幸，但从语言技术角度来看稍微容易理解一些：在这些调用中，没有任何地方提到 vector。要推导 T，编译器首先必须决定用户确实想要一个 vector，然后查看 vector 的定义，看它是否有一个接受 (1,2,3) 的构造函数。一般来说，这需要实例化 vector（§26.2）。可以处理这种情况，但可能会增加编译时间，并且如果 f2() 有许多重载版本，会产生歧义和混淆的机会，因此需要谨慎。要调用 f2()，请更具体：

```
f2(vector<int>{1,2,3}); // OK
f2(vector<string>{"Kona","Sidney"}); // OK
```

## 11.4 Lambda 表达式

Lambda 表达式，有时也称为 Lambda 函数或（严格来说不正确，但口语中）Lambda，是定义和使用匿名函数对象的简化表示法。与其定义一个带有 operator() 的命名类，然后创建该类的对象，最后调用它，不如使用简写。当我们想要将一个操作作为参数传递给算法时，这特别有用。在图形用户界面（以及其他场景）的上下文中，此类操作通常称为回调。本节侧重于 Lambda 的技术方面；Lambda 的使用示例和技术可以在其他地方找到（§3.4.3、§3.24、§33.5.2）。

Lambda 表达式由一系列部分组成：

- 一个可能为空的捕获列表，指定定义环境中的哪些名称可以在表达式体中使用，以及这些名称是按值复制还是按引用访问。捕获列表由 [] 分隔（§11.4.3）。
- 一个可选的参数列表，指定 Lambda 表达式需要哪些参数。参数列表由 () 分隔（§11.4.4）。
- 一个可选的 mutable 说明符，指示 Lambda 表达式的体可以修改 Lambda 的状态（即，更改 Lambda 按值捕获的变量的副本）（§11.4.3.4）。
- 一个可选的 noexcept 说明符。
- 一个可选的返回类型说明符，形式为 -> type（§11.4.4）。
- 一个体，指定要执行的代码。体由 {} 分隔（§11.4.3）。

传递参数、返回结果和指定体的细节与函数相同，并在第 12 章中介绍。函数不提供对局部变量的“捕获”概念。这意味着 Lambda 可以充当局部函数，尽管函数不能。

### 11.4.1 实现模型

Lambda 表达式可以以多种方式实现，并且有一些相当有效的优化方法。然而，我认为将 Lambda 视为定义和使用函数对象的简写，有助于理解其语义。考虑一个相对简单的示例：

