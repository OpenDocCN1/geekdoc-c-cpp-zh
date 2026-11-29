
或者，我们可以引入一个 Delay 类型函数，将类型函数的求值延迟到使用它时再进行：

```cpp
Conditional<
is_integral<T>::value ,
Delay<Make_unsigned,T>,
Error<T>
>
```

实现一个完美的 Delay 函数并非易事，但对许多用途来说，这样写就足够了： ptg10564057

```cpp
template<template<typename...> class F, typename ... Args> using Delay = F<Args...>;
```

这使用了模板模板参数（§25.2.4）和可变参数模板（§28.6）。

无论我们选择哪种方案来避免不期望的实例化，这都是那种只有怀着几分忐忑才会涉足的专家领域。

## 28.2.2 类型谓词

谓词是返回布尔值的函数。如果你想编写以类型为参数的函数，那么很自然你会想询问这些参数的类型相关问题。

例如：这是一个有符号类型吗？这个类型是多态的吗（即，它是否至少有一个虚函数）？这个类型派生自那个类型吗？

许多此类问题的答案编译器是知道的，并通过一组标准库类型谓词（§35.4.1）暴露给程序员。例如：

## 第 28 章

```cpp
template<typename T>
void copy(T* p, const T* q, int n)
{
    if (std::is_pod<T>::value)
        memcpy(p, q, n); // use optimized memory copy
    else
        for (int i = 0; i != n; ++i)
            p[i] = q[i];
    // copy individual values
}
```

这里，当我们能把对象视为“普通旧数据”（POD；§8.2.6）时，我们尝试通过使用（据称最优的）标准库函数 memcpy() 来优化复制。如果不能，我们就逐个复制对象（可能使用它们的复制构造函数）。我们通过标准库类型谓词 is_pod 来确定模板参数类型是否为 POD。结果由成员 value 给出。这种标准库约定与类型函数将结果表示为成员类型的方式类似。

std::is_pod 谓词是标准库提供的众多谓词之一（§35.4.1）。由于成为 POD 的规则很棘手，is_pod 很可能是编译器内建特性，而不是在库中用 C++ 代码实现的。

与 ::type 约定一样，value ::value 会造成冗长，并且偏离了常规记法，使实现细节暴露出来：返回 bool 的函数应该使用 () 调用：

```cpp
template<typename T>
void copy(T* p, const T* q, int n)
{
    if (is_pod<T>())
    // ...
}
```

幸运的是，标准对所有标准库类型谓词都支持这一点。不幸的是，由于语言技术原因，这种解析在模板参数上下文中不可用。

ptg10564057

例如：

```cpp
template<typename T>
void do_something()
{
    Conditional<is_pod<T>(),On_heap<T>,Scoped<Y>> x;
    // error: is_pod<T>() is a type
    // ..
}
```

特别地，is_pod<T> 被解释为一种函数的类型，该函数不接受参数并返回一个 is_pod<T>（§iso.14.3[2]）。

我的解决方案是添加函数，以便在所有上下文中提供常规记法：

```cpp
template<typename T>
constexpr bool Is_pod()
{
    return std::is_pod<T>::value;
}
```

### 第 28.2.2 节

### 类型谓词

我将这些类型函数的名称首字母大写，以避免与标准库版本混淆。

此外，我将它们放在一个单独的命名空间（Estd）中。

我们可以定义自己的类型谓词。例如：

```cpp
template<typename T>
constexpr bool Is_big()
{
    return 100<sizeof(T);
}
```

我们可以这样使用这个（相当粗糙的）“大”的概念：

```cpp
template<typename T>
using Obj_holder = Conditional<(Is_big<T>()), Scoped<T>, On_heap<T>>;
```

很少需要定义直接反映类型基本属性的谓词，因为标准库已经提供了许多这样的谓词。例如 is_integral、is_pointer、is_empty、is_polymorphic 和 is_move_assignable（§35.4.1）。当我们不得不定义这样的谓词时，我们有相当强大的技术可用。例如，我们可以定义一个类型函数来确定某个类是否具有给定名称且类型适当的成员（§28.4.4）。

自然，具有多个参数的类型谓词也可能很有用。特别地，这就是我们表示两个类型之间关系的方式，例如 is_same、is_base_of 和 is_convertible。

这些也来自标准库。

我使用 Is_* constexpr 函数来为所有这些 is_* 函数支持通常的 () 调用语法。

## 28.2.3 选择函数

函数对象是某种类型的对象，因此用于选择类型和值的技术也可以用来选择函数。例如：

```cpp
struct X { // write X
    void operator()(int x) { cout << "X" << x << "!"; }
    // ...
};
```

```cpp
struct Y { // write Y
    void operator()(int y) { cout << "Y" << y << "!"; }
    // ...
};
```

```cpp
void f()
{
    Conditional<(sizeof(int)>4),X,Y>{(7);
    // make an X or a Y and call it
    using Z = Conditional<(Is_polymorphic<X>()),X,Y>;
    Z zz; // make an X or a Y
    zz(7); // call an X or a Y
}
```

如图所示，选中的函数对象类型可以立即使用，也可以“记住”以供稍后使用。

## 788 元编程

## 第 28 章

带有计算某个值的成员函数的类，是模板元编程中计算的最通用、最灵活的机制。

**Conditional** 是一种编译期编程机制。特别地，这意味着条件必须是常量表达式。注意 sizeof(int)>4 周围的括号；如果没有这些括号，我们会得到语法错误，因为编译器会把 > 解释为模板参数列表的结束。由于这个原因（以及其他原因），我更愿意使用 <（小于）而不是 >（大于）。此外，我有时会在条件周围使用括号以提高可读性。

## 28.2.4 特征

标准库大量依赖 *特征*。特征用于将属性与类型关联起来。例如，迭代器的属性由其 *iterator_traits* 定义（§33.1.3）：

```cpp
template<typename Iterator>
struct iterator_traits {
    using difference_type = typename Iterator::difference_type;
    using value_type = typename Iterator::value_type;
    using pointer = typename Iterator::pointer;
    using reference = typename Iterator::reference;
    using iterator_category = typename Iterator::iterator_category;
};
```

你可以把一个特征看作具有多个结果的类型函数，或者看作一组类型函数的集合。

标准库提供了 *allocator_traits*（§34.4.2）、*char_traits*（§36.2.2）、*iterator_traits*（§33.1.3）、*regex_traits*（§37.5）、*pointer_traits*（§34.4.3）。此外，它还提供了 *time_traits*（§35.2.4）和 *type_traits*（§35.4.1），令人困惑的是，它们是简单的类型函数。

给定指针的 *iterator_traits*，即使指针没有成员，我们也可以谈论指针的 *value_type* 和 *difference_type*：

```cpp
template<typename Iter>
Iter search(Iter p, Iter q, typename iterator_traits<Iter>::value_type val)
{
    typename iterator_traits<Iter>::difference_type m = q - p;
    // ...
}
```

这是一种非常有用的强大技术，但是：

-   它很冗长。
-   它经常把本来关联很弱的类型函数捆绑在一起。
-   它向用户暴露了实现细节。

此外，人们有时为了“以防万一”而加入类型别名，导致不必要的复杂性。

因此，我更倾向于使用简单的类型函数：

```cpp
template<typename T>
using Value_type = typename std::iterator_traits<T>::value_type;

template<typename T>
using Difference_type = typename std::iterator_traits<T>::difference_type;
```

### 第 28.2.4 节

### 特征

```cpp
template<typename T>
using Iterator_category = typename std::iterator_traits<T>::iterator_category;
```

这个例子整理得很干净：

```cpp
template<typename Iter>
Iter search(Iter p, Iter q, Value_type<Iter> val)
{
    Difference_type<Iter> m = q - p;
    // ...
}
```

我怀疑特征目前被过度使用了。考虑如何编写上一个例子，而不提及特征或其他类型函数：

```cpp
template<typename Iter, typename Val>
Iter search(Iter p, Iter q, Val val)
{
    auto x = *p; // if we don't need to name *p's type
    auto m = q - p;
    // if we don't need to name q-p's type
    using value_type = decltype(*p); // if we want to name *p's type
    using difference_type = decltype(q - p); // if we want to name q-p's type
    // ...
}
```

当然，decltype() 是一个类型函数，所以我所做的只是消除用户定义的和标准库的类型函数。此外，auto 和 decltype 是
