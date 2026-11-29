

```cpp
template<typename T>
void copy(T* p, const T* q, int n)
{
    if (std::is_pod<T>::value)
        memcpy(p, q, n);        // use optimized memory copy
    else
        for (int i = 0; i != n; ++i)
            p[i] = q[i];      // copy individual values
}
```

这里，当我们可以将对象视为“老派平庸数据”（POD；§8.2.6）时，我们尝试通过使用标准库函数`memcpy()`（据称是最优的）来优化复制。否则，我们逐个复制对象（可能使用它们的复制构造函数）。我们通过标准库类型谓词`is_pod`来确定模板参数类型是否为POD。结果由成员`value`呈现。这个标准库惯例与类型函数将其结果作为成员类型呈现的方式相似。

`std::is_pod`谓词是标准库提供的众多谓词之一（§35.4.1）。由于成为POD的规则很棘手，`is_pod`很可能是编译器内置，而不是作为C++代码在库中实现。

与`:type`惯例一样，`:value`值会导致冗长，并且偏离了让实现细节显露出来的常规记法：返回`bool`的函数应使用`()`来调用：

```cpp
template<typename T>
void copy(T* p, const T* q, int n)
{
    if (is_pod<T>())
        ...
}
```

幸运的是，标准为所有标准库类型谓词都支持这一点。不幸的是，出于语言技术原因，这种解析在模板参数上下文中不可用。例如：

```cpp
template<typename T>
void do_something()
{
    Conditional<is_pod<T>(), On_heap<T>, Scoped<Y>> x; // error: is_pod<T>() is a type
    ...
}
```

特别是，`is_pod<T>`被解释为不带参数并返回`is_pod<T>`的函数的类型（§iso.14.3[2]）。

我的解决方案是添加函数，以在所有上下文中提供常规记法：

```cpp
template<typename T>
constexpr bool is_pod()
{
    return std::is_pod<T>::value;
}
```

我将这些类型函数的名称大写，以避免与标准库版本混淆。此外，我将它们放在一个单独的命名空间（Estd）中。

我们可以定义自己的类型谓词。例如：

```cpp
template<typename T>
constexpr bool is_big()
{
    return 100 < sizeof(T);
}
```

我们可以像这样使用这个（相当粗糙的）“大”概念：

```cpp
template<typename T>
using Obj_holder = Conditional<is_big<T>(), Scoped<T>, On_heap<T>>;
```

定义直接反映类型基本属性的谓词很少有必要，因为标准库提供了许多这样的谓词。示例包括is_integral、is_pointer、is_empty、is_polymorphic和is_move_assignable（§35.4.1）。当我们必须定义此类谓词时，我们有相当强大的技术可用。例如，我们可以定义一个类型函数来确定类是否具有给定名称和适当类型的成员（§28.4.4）。

自然，带有多个参数的类型谓词也很有用。特别是，这就是我们表示两种类型之间关系的方式，例如is_same、is_base_of和is_convertible。这些也来自标准库。

我使用constexpr is_函数来支持所有这些is_函数的常规()调用语法。

### 28.2.3 选择函数

函数对象是某种类型的对象，因此选择类型和值的技术可以用于选择函数。例如：

```cpp
struct X { // if write X
    void operator()(int x) { cout << "X" << x << " "; }
    // ...
};
```

```cpp
struct Y { // if write Y
    void operator()(int y) { cout << "Y" << y << " "; }
    // ...
};
```

```cpp
void f()
{
    Conditional<(sizeof(int) > 4), X, Y>{}(7); // make an X or a Y and call it
    using Z = Conditional<is_polymorphic<X>(), X, Y>;
    Z zz; // make an X or a Y
    zz(7); // call an X or a Y
}
```

如所示，所选函数对象类型可以立即使用，或“记住”以供以后使用。

带有计算某个值的成员函数的类是模板元编程中计算最通用、最灵活的机制。

**条件**是编译时编程的一种机制。特别是，这意味着条件必须是常量表达式。注意`sizeof(int) > 4`周围的括号；如果没有这些括号，我们就会遇到语法错误，因为编译器会将`>`解释为模板参数列表的结束。出于这个原因（以及其他原因），我更喜欢使用`<`（小于）而不是`>`（大于）。此外，我有时会在条件周围使用括号以提高可读性。

### 28.2.4 特性

标准库大量依赖**特性**。特性用于将属性与类型关联。例如，迭代器的属性由其**迭代器特性**定义（§33.1.3）：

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

你可以将特性视为具有多个结果的类型函数，或视为一组类型函数。

标准库提供**分配器特性**（§34.4.2）、**字符特性**（§36.2.2）、**迭代器特性**（§33.1.3）、**正则表达式特性**（§37.5）、**指针特性**（§34.4.3）。此外，它还提供**时间特性**（§35.2.4）和**类型特性**（§35.4.1），令人困惑的是，它们是简单的类型函数。

给定指针的迭代器特性，我们可以讨论指针的**值类型**和**差值类型**，尽管指针没有成员：

```cpp
template<typename Iter>
struct search_iter<Iter, Iter, typename iterator_traits<Iter>::value_type>
{
    typename iterator_traits<Iter>::difference_type m = q - p;
    // ...
};
```

这是一种非常有用且强大的技术，但是：

- 它很冗长。
- 它经常将原本关系松散的类型函数捆绑在一起。
- 它将实现细节暴露给用户。

此外，人们有时会随手加入类型别名：“以防万一”，导致不必要的复杂性。因此，我更喜欢使用简单的类型函数。

```cpp
template<typename T>
using Value_type = typename std::iterator_traits<T>::value_type;
```

```cpp
template<typename T>
using Difference_type = typename std::iterator_traits<T>::difference_type;
```

```cpp
template<typename T>
using iterator_category = typename std::iterator_traits<T>::iterator_category;
```

示例变得整洁明了：

```cpp
template<typename Iter>
iter_search(Iter p, Iter q, Value_type<Iter> val)
{
    Difference_type<Iter> m = q - p;
    ...
}
```

我怀疑特性目前被过度使用了。考虑如何在不提及特性或其他类型函数的情况下编写前一个示例：

```cpp
template<typename Iter, typename Val>
iter_search(Iter p, Iter q, Val val)
{
    auto x = *p; // if we don't need to name 'p's type
    auto m = q - p; // if we don't need to name q-p's type
    using value_type = decltype(*p); // if we want to name 'p's type
    using difference_type = decltype(q - p); // if we want to name q-p's type
    ...
}
```

当然，decltype()是一个类型函数，所以我所做的只是消除用户定义和标准库类型函数。此外，auto和decltype是C++11中的新特性，因此旧代码无法以这种方式编写。

我们需要一个特性（或等价物，例如decltype()）来将一种类型与另一种类型关联，例如将值类型与T*关联。为此，特性（或等价物）对于以非侵入式方式添加泛型编程或元编程所需的类型名称是不可或缺的。当特性仅用于为已经有很好名称的事物提供名称时，例如为value_type提供pointer、为value_type&提供reference，其效用就不那么明确，混淆的可能性也更大。不要盲目地为每件事都定义特性“以防万一。”

## 28.3 控制结构

要在编译时进行一般计算，我们需要选择和递归。

### 28.3.1 选择

除了使用普通常量表达式（§10.4）可以轻松完成的操作之外，我还使用：

- **条件**：在两种类型之间进行选择的一种方法（std::conditional的别名）
- **选择**：在多种类型之间进行选择的一种方法（在§28.3.1.3中定义）

这些类型函数返回类型。如果你想在值之间进行选择，?就足够了；条件

