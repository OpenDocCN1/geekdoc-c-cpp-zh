
## 28.4.2 实现 `Enable_if`

`Enable_if` 的实现几乎微不足道：

```cpp
template<bool B, typename T = void>
struct std::enable_if {
    typedef T type;
};

template<typename T>
struct std::enable_if<false, T> {}; // no ::type if B==false

template<bool B, typename T = void>
using Enable_if = typename std::enable_if<B,T>::type;
```

注意，我们可以省略类型实参，默认得到 `void`。

关于这些简单声明如何成为基础构造的语言技术解释，请参见 §23.5.3.2。

## 28.4.3 `Enable_if` 与概念

我们可以将 `Enable_if` 用于各种各样的谓词，包括许多类型属性测试（§28.3.1.1）。概念是我们拥有的最通用、最有用的谓词之一。理想情况下，我们希望基于概念进行重载，但由于缺少语言对概念的支持，我们最多只能用 `Enable_if` 根据约束进行选择。例如：

```cpp
template<typename T>
Enable_if<cOrdered<T>> fct(T*,T*); // optimized implementation

template<typename T>
Enable_if<!cOrdered<T>> fct(T*,T*); // nonoptimized implementation
```

注意，`Enable_if` 默认为 `void`，因此 `fct()` 是一个 `void` 函数。我不确定使用这个默认值是否能提高可读性，但我们可以这样使用 `fct()`：

```cpp
void f(vector<int>& vi, vector<int>& vc)
{
    if (vi.size()==0 || vc.size()==0) throw runtime_error("bad fct arg");
    fct(&vi.front(),&vi.back()); // call optimized
    fct(&vc.front(),&vc.back()); // call nonoptimized
}
```

这些调用会按上述方式解析，因为我们可以对 `int` 使用 `<`，但不能对 `complex<int>` 使用 `<`。如果我们不提供类型实参，`Enable_if` 会解析为 `void`。

## 28.4.4 更多 `Enable_if` 示例

使用 `Enable_if` 时，我们迟早会想询问一个类是否具有特定名称和适当类型的成员。对于许多标准操作，例如构造函数和赋值，标准库提供了类型属性谓词，例如 `is_copy_assignable` 和 `is_default_constructible`（§35.4.1）。不过，我们可以构建自己的谓词。考虑这个问题：“如果 x 的类型是 X，我们能调用 f(x) 吗？”定义 has_f 来回答这个问题，可以借此演示一些所用技术，以及许多模板元编程库（包括标准库的一部分）内部提供的部分脚手架/样板代码。首先，定义通常的类加特化来表示一种替代方案：

```cpp
struct substitution_failure { }; // represent a failure to declare something

template<typename T>
struct substitution_succeeded : std::true_type
{ };

template<>
struct substitution_succeeded<substitution_failure> : std::false_type
{ };
```

这里，substitution_failure 用于表示替换失败（§23.5.3.2）。除非实参类型是 substitution_failure，否则我们派生自 std::true_type。显然，std::true_type 和 std::false_type 分别表示值 true 和 false 的类型：

```cpp
std::true_type::value == true
std::false_type::value == false
```

我们使用 substitution_succeeded 来定义我们真正想要的类型函数。例如，我们可能正在寻找一个可以像 f(x) 这样调用的函数 f。为此，我们可以定义 has_f：

```cpp
template<typename T>
struct has_f : substitution_succeeded<typename get_f_result<T>::type>
{ };
```

因此，如果 get_f_result<T> 产生一个合适的类型（大概是调用 f 的返回类型），那么 has_f::value 就是 true_type::value，即 true。如果 get_f_result<T> 无法编译，它会返回 substitution_failure，并且 has_f::value 为 false。

到目前为止一切顺利，但如果对于类型为 X 的值 x，f(x) 由于某种原因无法编译，我们如何让 get_f_result<T> 成为 substitution_failure 呢？`get_f_result` 的定义实现了这一点；它看起来足够无害：

```cpp
template<typename T>
struct get_f_result {
private:
    template<typename X>
    static auto check(X const& x) -> decltype(f(x)); // If can call f(x)
    static substitution_failure check(...);           // If cannot call f(x)
public:
    using type = decltype(check(std::declval<T>()));
};
```

我们只需声明一个函数 check，使得 check(x) 具有与 f(x) 相同的返回类型。显然，除非我们能调用 f(x)，否则这无法编译。因此，如果我们不能调用 f(x)，check 的那个声明就会失败。在这种情况下，我们使用替换失败而不是错误（SFNAE；§23.5.3.2），并得到 check() 的第二个定义，其返回类型为 substitution_failure。而且，是的，如果我们的函数 f 被声明为返回 substitution_failure，这个精心设计的技巧也会失败。

注意，decltype() 不会对其操作数求值。

我们成功地将看似类型错误的东西转换成了值 false。如果语言提供了用于执行该转换的原语（内建）操作，事情会更简单；例如：

```cpp
is_valid<T>(); // can f(x) be compiled?
```

然而，一种语言不可能把一切都作为语言原语提供。有了脚手架代码，我们只需提供常规语法：

```cpp
template<typename T>
constexpr bool Has_f()
{
    return has_f<T>::value;
}
```

现在，我们可以编写：

```cpp
template<typename T>
class X {
    ...
    Enable_if<Has_f<T>()> use_if(const T& t)
    {
        ...
        f(t);
        ...
    }
    ...
};
```

当且仅当对于值 t 可以调用 f(t) 时，X<T> 才具有成员 use_if()。

注意，我们不能简单地写成：

```cpp
if (Has_f<decltype(f(t))>())
```

即使 `Has_f<decltype(f(t))>()` 返回 false，调用 f(t) 仍会进行类型检查（并且会类型检查失败）。

鉴于定义 Has_f 所用的技术，我们可以为我们能想到的任何操作或成员 foo 定义 Has_foo。每个 foo 的脚手架是 14 行代码。这可能会变得重复，但并不困难。

这意味着 `Enable_if<>` 允许我们根据几乎任何关于实参类型的逻辑准则，在重载模板之间进行选择。例如，我们可以定义一个 Has_not_equals() 类型函数来检查 != 是否可用，并像这样使用它：

```cpp
template<typename Iter, typename Val>
Enable_if<Has_not_equals<Iter>(), Iter> find(Iter first, Iter last, Val v)
{
    while (first!=last && *first!=v)
        ++first;
    return first;
}

template<typename Iter, typename Val>
Enable_if<!Has_not_equals<Iter>(), Iter> find(Iter first, Iter last, Val v)
{
    while (first!=last && !(*first==v))
        ++first;
    return first;
}
```

这种临时拼凑的重载很容易变得混乱且难以管理。例如，在可能的情况下，尝试添加使用 `==` 进行值比较的版本（即 `*first==v`，而不是 `!(*first==v)`）。因此，在有选择时，我建议依赖更结构化的标准重载规则（12.3.1）和特化规则（25.3）。例如：

```cpp
template<typename T>
auto operator!=(const T& a, const T& b) -> decltype(!(a==b))
{
    return !(a==b);
}
```

这些规则确保，如果已经为类型 T 定义了特定的 `!=`（作为模板或非模板函数），那么这个定义将不会被实例化。我使用 `decltype()` 部分是为了展示一般情况下如何从先前定义的操作符推导返回类型，部分是为了处理 `!` 返回不同于 `bool` 的罕见情况。

类似地，给定一个 `<`，我们可以有条件地定义 `>`、`<`、`>=`、`<=`。

## 28.5 编译期列表：Tuple

这里，我将在一个简单但现实的示例中演示基本的模板元编程技术。我将定义一个 Tuple，并带有关联的访问操作和输出操作。像这样定义的 Tuple 已在工业界使用了十多年。更优雅、更通用的 `std::tuple` 在 28.6.4 和 34.2.4.2 中介绍。

其思想是允许如下代码：

```cpp
Tuple<double, int, char> x {1.1, 42, 'a'};
cout << x << "\n";
cout << get<1>(x) << "\n";
```

生成的输出为：

```text
{ 1.1, 42, 'a' }
42
```

Tuple 的定义在根本上很简单：

```cpp
template<typename T1=Nil, typename T2=Nil, typename T3=Nil, typename T4=Nil>
struct Tuple : Tuple<T2, T3, T4> {  // layout: {T2, T3, T4} before T1
    T1 x;
};

using Base = Tuple<T2, T3, T4>;
```
