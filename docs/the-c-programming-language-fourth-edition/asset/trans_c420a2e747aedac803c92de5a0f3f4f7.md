

```cpp
// cannot call f(x)

public:

using type = decltype(check(std::declval<T>()));
};
```

我们只需声明一个函数 `check`，使得 `check(x)` 具有与 `f(x)` 相同的返回类型。显然，如果我们无法调用 `f(x)`，那么代码将无法编译。因此，如果无法调用 `f(x)`，对 `check` 的声明就会失败。在这种情况下，由于替换失败并非错误（SFINAE；§23.5.3.2），我们将获得 `check()` 的第二个定义，其返回类型为 `substitution_failure`。没错，如果函数 `f` 被声明为返回 `substitution_failure`，这种精巧的技巧也会失效。

### 第 28.4.4 节 更多 Enable_if 示例

请注意，`decltype()` 并不会求值其操作数。

我们成功地将看似类型错误的情况转化为了值 `false`。如果语言提供原生的（内置的）操作来执行这种转换，情况会更简单；例如：

```cpp
is_valid(); // f(x) 能否编译通过？
```

然而，语言无法将一切都作为原生语言特性提供。在已有的脚手架代码基础上，我们只需要提供惯用的语法：

```cpp
template<typename T>
constexpr bool Has_f()
{
    return has_f<T>::value;
}
```

现在，我们可以这样写：

```cpp
template<typename T>
class X {
    // ...
    Enable_if<Has_f<T>()> use_f(const T&)
    {
        // ...
        f(t);
        // ...
    }
    // ...
};
```

当且仅当对于 T 类型的值 t 可以调用 f(t) 时，X<T> 才拥有成员 use_f()。

请注意，我们不能简单地写成：

```cpp
if (Has_f<decltype(t)>()) f(t);
```

即使 `Has_f<decltype(t)>()` 返回 `false`，调用 `f(t)` 仍然会进行类型检查（并导致类型检查失败）。

基于定义 `Has_f` 所用的技术，我们可以为任何我们能想到的操作或成员 `foo` 定义 `Has_foo`。每个 `foo` 的脚手架代码为 14 行。虽然这可能变得重复，但并不困难。

这意味着 `Enable_if<>` 允许我们基于关于参数类型的几乎任何逻辑标准，在重载模板之间进行选择。例如，我们可以定义一个 `Has_not_equals()` 类型函数来检查 `!=` 是否可用，并像这样使用它：

```cpp
template<typename Iter, typename Val>
Enable_if<Has_not_equals<Iter>(),Iter> find(Iter first, Iter last, Val v)
{
    while (first!=last && !(*first==v))
        ++first;
    return first;
}
```

```cpp
template<typename Iter, typename Val>
Enable_if<!Has_not_equals<Iter>(),Iter> find(Iter first, Iter last, Val v)
{
    while (!(first==last) && !(*first==v))
        ++first;
    return first;
}
```

这种临时的重载很容易变得杂乱且难以管理。例如，尝试添加使用 `!=` 进行值比较的版本（即使用 `*first!=v` 而不是 `!(*first==v)`，在可能的情况下）。因此，我建议当有选择时，依赖更结构化的标准重载规则（§12.3.1）和特化规则（§25.3）。例如：

```cpp
template<typename T>
auto operator!=(const T& a, const T& b) -> decltype(!(a==b))
{
    return !(a==b);
}
```

这些规则确保如果类型为 T 已经定义了具体的 `!=`（无论是作为模板还是非模板函数），此定义将不会被实例化。我使用 `decltype()` 部分是为了展示如何通常从先前定义的操作符推导返回类型，部分是为了处理 `!=` 返回非 `bool` 类型的罕见情况。

类似地，给定 `<`，我们可以有条件地定义 `>`、`<`、`>=` 等。

### 28.5 编译时列表：Tuple

在这里，我将在一个简单但真实的示例中展示基本的模板元编程技术。我将定义一个带有关联访问操作和输出操作的 `Tuple`。

像这样定义的 `Tuple` 已在工业界使用了十多年。更优雅且更通用的 `std::tuple` 将在 §28.6.4 和 §34.2.4.2 中介绍。

其思想是允许这样的代码：

```cpp
Tuple<double, int, char> x {1.1, 42, 'a'};
cout << x << "\n";
cout << get<1>(x) << "\n";
```

产生的输出是：

```text
{ 1.1, 42, 'a'}
42
```

`Tuple` 的定义从根本上很简单：

```cpp
template<typename T1=Nil, typename T2=Nil, typename T3=Nil,
         typename T4=Nil> struct Tuple : Tuple<T2, T3, T4> {
    // 布局：{T2,T3,T4} 在 T1 之前
    T1 x;
    using Base = Tuple<T2, T3, T4>;
    Base* base() { return static_cast<Base*>(this); }
    const Base* base() const { return static_cast<const Base*>(this); }
    Tuple(const T1& t1, const T2& t2, const T3& t3, const T4& t4)
        : Base{t2, t3, t4}, x{t1} { }
};
```

因此，一个包含四个元素的 **Tuple**（通常称为 4-元组）是一个包含三个元素的 **Tuple**（3-元组）加上一个第四个元素。

我们通过一个接受四个值（可能具有四种不同类型）的构造函数来构建包含四个元素的 **Tuple**。它使用其最后三个元素（其尾部）来初始化其基础 3-元组，并使用第一个元素（其头部）来初始化其成员 `x`。

操作 **Tuple** 的尾部——即 **Tuple** 的基类——在 **Tuple** 的实现中非常重要且常见。因此，我提供了一个别名 **Base** 和一对成员函数 **base()** 以简化基类/尾部的操作。

显然，这个定义仅处理真正具有四个元素的元组。此外，它将许多工作留给 3-元组。少于四个元素的元组被定义为特化：

```cpp
template<>
struct Tuple<> { Tuple() {} }; // 0-元组
```

```cpp
template<typename T1>
struct Tuple<T1> : Tuple<> {
    // 1-元组
    T1 x;
    using Base = Tuple<>;
    Base* base() { return static_cast<Base*>(this); }
    const Base* base() const { return static_cast<const Base*>(this); }
    Tuple(const T1& t1) : Base{}, x{t1} {}
};
```

```cpp
template<typename T1, typename T2>
struct Tuple<T1, T2> : Tuple<T2> {
    // 2-元组，布局：T2 在 T1 之前
    T1 x;
    using Base = Tuple<T2>;
    Base* base() { return static_cast<Base*>(this); }
    const Base* base() const { return static_cast<const Base*>(this); }
    Tuple(const T1& t1, const T2& t2) : Base{t2}, x{t1} { }
};
```

```cpp
template<typename T1, typename T2, typename T3>
struct Tuple<T1, T2, T3> : Tuple<T2, T3> {
    // 3-元组，布局：{T2,T3} 在 T1 之前
    T1 x;
    using Base = Tuple<T2, T3>;
    Base* base() { return static_cast<Base*>(this); }
    const Base* base() const { return static_cast<const Base*>(this); }
    Tuple(const T1& t1, const T2& t2, const T3& t3) : Base{t2, t3}, x{t1} { }
};
```

这些声明相当重复，并遵循第一个 `Tuple`（4-元组）的简单模式。

4-元组 `Tuple` 的定义是主模板，并提供了所有大小（0、1、2、3 和 4）的 `Tuple` 的接口。这就是为什么我必须提供这些 `Nil` 默认模板参数。事实上，它们将永远不会被使用。特化会选择更简单的 `Tuple` 而不是使用 `Nil`。

我定义 `Tuple` 作为派生类“堆栈”的方式是相当惯例的（例如，`std::tuple` 类似地定义；§28.5）。它有一个奇特的效果，即 `Tuple` 的第一个元素（在通常的实现技术下）将获得最高的地址，而最后一个元素将与整个 `Tuple` 具有相同的地址。例如：

```cpp
Tuple<double,string,int,char>{3.14,string{"Bob"},127,'c'}
```

可以形象地表示为：

- char
- int
- string
- double
- 'c'
- 127
- "Bob"
- 3.14

这开启了一些有趣的优化可能性。考虑：

```cpp
class FO { /* 没有数据成员的函数对象 */ };
typedef Tuple<int*, int*> T0;
typedef Tuple<int*, FO> T1;
typedef Tuple<int*, FO, FO> T2;
```

在我的实现中，由于编译器优化掉了空基类，我得到了 `sizeof(T0)==8`、`sizeof(T1)==4` 和 `sizeof(T2)==4`。这被称为空基类优化，并由语言保证（§27.4.1）。

### 28.5.1 一个简单的输出函数

`Tuple` 的定义具有漂亮的规则递归结构，我们可以利用它来定义一个显示元素列表的函数。例如：

```cpp
template<typename T1, typename T2, typename T3, typename T4>
void print_elements(ostream& os, const Tuple<T1,T2,T3,T4>& t)
{
    os << t.x << ", "; // t 的 x
    print_elements(os, *t.base());
}
```

