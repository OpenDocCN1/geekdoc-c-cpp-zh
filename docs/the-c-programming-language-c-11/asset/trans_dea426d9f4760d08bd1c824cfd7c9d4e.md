

构造函数。问题是，我“忘记”告诉编译器 Iter 类型应该是一个迭代器。不过，这可以做到：

```cpp
template<typename T>
class vector<T> {
public:
    vector(size_t n, const T& val); // n elements of type T with value val

    template<typename Iter, typename = Enable_if<is_input_iterator<Iter>>, Iter>
    // vector(Iter b, Iter e); // initialize from [b,e)
    // ...
};
```

这个（未使用的）默认模板参数将被实例化，因为我们当然无法推断出那个未使用的模板参数。这意味着，除非 Iter 是输入迭代器（§24.4.4），否则 vector<Iter> 的声明将失败。

我将 Enable_if 引入为默认模板参数，因为这是最通用的解决方案。它可用于没有参数和/或没有返回类型的模板。不过，在这种情况下，我们也可以将其应用于构造函数参数类型：

```cpp
template<typename T>
class vector<T> {
public:
    vector(size_t n, const T& val); // n elements of type T with value val

    template<typename Iter>
    vector(Enable_if<is_input_iterator<Iter>>, Iter> b, Iter e); // initialize from [b,e)
    // ...
};
};
```

Enable_if 技术仅适用于模板函数（包括类模板的成员函数和特化版本）。Enable_if 的实现和使用依赖于函数模板重载规则中的一个细节（§23.5.3.2）。因此，它不能用于控制类、变量或非模板函数的声明。例如：

```cpp
Enable_if<version2_2_3<config>, M_struct> make_default()
{
    return new Mystruct();
}
```

```cpp
template<typename T>
void f(const T& x)
{
    Enable_if<!(20 < sizeof(T))> T tmp = x; // error: tmp is not a function
    Enable_if<!((20 < sizeof(T)), T)>& tmp = new T(x); // error: tmp is not a function
    // ...
}
```

就实现而言，使用 Holder（§28.2）几乎肯定会更清晰：如果你设法构造了那个自由存储对象，又该如何删除它呢？

## 28.4.2 实现 Enable_if

Enable_if 的实现几乎是平凡的：

```cpp
template<bool B, typename T = void>
struct std::enable_if {
    typedef T type;
};
```

```cpp
template<typename T>
struct std::enable_if<false, T> { };    // no ::type if B==false
```

```cpp
template<bool B, typename T = void>
using Enable_if = typename std::enable_if<B,T>::type;
```

请注意，我们可以省略类型参数，默认得到 void。

有关这些简单声明如何成为基本构造的语言技术解释，请参见 §23.5.3.2。

## 28.4.3 Enable_if 与 Concepts

我们可以将 Enable_if 用于各种谓词，包括许多类型属性测试（§28.3.1.1）。Concepts 是我们拥有的最通用、最有用的谓词之一。理想情况下，我们希望基于 Concepts 进行重载，但由于缺乏对 Concepts 的语言支持，我们所能做的最好办法是使用 Enable_if 根据约束进行选择。例如：

```cpp
template<typename T>
Enable_if<Ordered<T>()> fct(T*, T*);    // optimized implementation
```

```cpp
template<typename T>
Enable_if<!Ordered<T>()> fct(T*, T*);    // nonoptimized implementation
```

请注意，Enable_if 默认为 void，因此 fct() 是一个 void 函数。我不确定使用该默认值是否能提高可读性，但我们可以这样使用 fct()：

```cpp
void f(vector<int>& vi, vector<complex<int>>& vc)
{
    if (vi.size()==0 || vi.size()==0) throw runtime_error("bad fct arg");
    fct(&vi.front(),&vi.back());        // call optimized
    fct(&vc.front(),&vc.back());        // call nonoptimized
}
```

这些调用的解析方式如所述，因为我们可以对 int 使用 <，但不能对 complex<int> 使用。如果我们不提供类型参数，Enable_if 将解析为 void。

## 28.4.4 更多 Enable_if 示例

使用 Enable_if 时，迟早我们会想知道一个类是否具有特定名称和适当类型的成员。对于许多标准操作，例如构造函数和赋值，标准库提供了类型属性谓词，例如 is_copy_assignable 和 is_default_constructible（§35.4.1）。不过，我们可以构建自己的谓词。考虑这个问题：“如果 x 是 X 类型，我们能否调用 f(x)？” 定义 has_f 来回答这个问题，可以展示一些使用的技术以及许多模板元编程库（包括标准库的部分内容）内部提供的一些脚手架/样板代码。首先，定义通常的类及其特化版本来表示一种替代方案：

```cpp
struct substitution_failure { // to represent a failure to declare something
    template<typename T>
    struct substitution_succeeded : std::true_type
    {};
};
```

```cpp
template<>
struct substitution_succeeded<substitution_failure> : std::false_type
{};
```

在这里，substitution_failure 用于表示替换失败（§23.5.3.2）。除非参数类型是 substitution_failure，否则我们从 std::true_type 派生。显然，std::true_type 和 std::false_type 分别表示值 true 和 false 的类型：

```
std::true_type::value == true
std::false_type::value == false
```

我们使用 substitution_succeeded 来定义我们真正想要的类型函数。例如，我们可能在寻找一个可以作为 f(x) 调用的函数 f。为此，我们可以定义 has_f：

```cpp
template<typename T>
struct has_f
    : substitution_succeeded<typename get_f_result<T>::type>
{};
```

因此，如果 get_f_result<T> 产生一个合适的类型（大概是 f 调用的返回类型），has_f::value 就是 true_type::value，即 true。如果 get_f_result<T> 无法编译，它将返回 substitution_failure，而 has_f::value 为 false。

到目前为止，一切都好，但如果 f(x) 对于类型 X 的某个值 x 无法编译，我们如何让 get_f_result<T> 变成 substitution_failure 呢？实现这一点的定义看起来足够无害：

```cpp
template<typename T>
struct get_f_result {
    private:
        template<typename X>
        static auto check(X const& x) -> decltype(f(x)); // can call f(x)
        static substitution_failure check(...); // cannot call f(x)
    public:
        using type = decltype(check(std::declval<T>()));
};
```

我们只是声明一个函数 check，使得 check(x) 与 f(x) 具有相同的返回类型。显然，除非我们能调用 f(x)，否则这无法编译。因此，如果我们无法调用 f(x)，check 的声明就会失败。在这种情况下，因为替换失败不是错误（SFINAE；§23.5.3.2），我们得到了 check() 的第二个定义，其返回类型为 substitution_failure。是的，如果我们的函数 f 被声明为返回 substitution_failure，这个精巧的技巧就会失败。

请注意，decltype() 不会对其操作数求值。

我们设法将看起来像类型错误的东西转换成了 false 值。如果语言提供了一个用于进行该转换的原语（内置）操作，那会更简单；例如，

```
is_valid()); // can f(x) be compiled?
```

然而，语言不能将一切都作为语言原语提供。有了脚手架代码，我们只需提供常规语法：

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
    Enable_if<Has_f<T>()> use_if(const T&)
    {
        // ...
        f();
        // ...
    }
    // ...
};
```

当且仅当可以为值 t 调用 f(t) 时，X<T> 才具有成员 use_if()。

请注意，我们不能简单地写：

```
if (Has_f<decltype(D)>() && f(t));
```

即使 Has_f<decltype(D)>() 返回 false，调用 f(t) 仍会进行类型检查（并且类型检查会失败）。

鉴于定义 Has_f 所使用的技术，我们可以为能想到的任何操作或成员 foo 定义 Has_foo。每个 foo 的脚手架都是 14 行代码。这可能会变得重复，但并不困难。

这意味着 Enable_if<> 允许我们根据几乎任何关于参数类型的逻辑标准在重载模板之间进行选择。例如，我们可以定义一个 Has_not_equals() 类型函数来检查 != 是否可用，并像这样使用它：

```cpp
template<typename Iter, typename Val>
Enable_if<Has_not_equals<Iter>(), Iter> find(Iter first, Iter last, Val v)
{
    while (first != last && *first == v)
        ++first;
    return first;
}
```

