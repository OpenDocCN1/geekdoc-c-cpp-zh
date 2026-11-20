
struct enable_if<true, C>
{
    typedef C type;
};

我们必须包含 <type_traits> 头文件才能使用 std::enable_if。

## 它是如何工作的？

请参考以下示例，了解如何在多种上下文中使用 std::enable_if 以实现不同目标：

- 仅当类模板参数符合给定条件时才激活类模板：

### 示例：

```
template <typename D,
    typename = typename
    std::enable_if<std::is_pod<D>::value,
    D>::type>
class pod_wrap
{
    D value;
};
struct point
{
    int a;
    int b;
};
pod_wrap<int>
pod_wrap<point>
pod_wrap<std::string>
```

- 仅当函数模板参数、函数参数或函数返回类型符合给定条件时才允许函数模板：

### 示例：

```
template<typename D,
typename = typename std::enable_if<
std::is_integral<D>::value, D>::type>
auto mul(D const x, D const y)
{
return x * y;
}
auto k1 = mul(2, 3);
auto k2 = mul(1, 2, 2, 4);
```

为减少使用 std::enable_if 时编写的冗余代码量，我们可以使用别名模板定义两个别名，EnableIf 和 DisabledIf：

```
template <typename Test, typename D = void>
using EnableIf = typename std::enable_if<Test::value, D>::type;
```

```
template <typename Test, typename D = void>
using DisabledIf = typename std::enable_if<!Test::value, D>::type;
```

基于这些别名模板，以下定义与上面所示的定义相同：

```
template <typename D, typename =
EnableIf<std::is_pod<D>>>
class pod_wrap
```

```
{
D value;
};
template<typename D, typename =
EnableIf<std::is_integral<D>::value>>
auto mul(D const x, D const y)
{
return x * y;
}
```

## 它是如何工作的？

编译器在进行重载解析时使用 SFINAE 规则，这也是 std::enable_if 能够工作的原因。在深入了解 std::enable_if 的工作原理之前，首先需要理解什么是 SFINAE。

当编译器看到函数调用时，必须创建潜在重载列表，并根据函数调用的参数为调用选择最佳匹配。在构建此重载集时，编译器还必须评估函数模板，并必须将给定或推断的类型替换到模板参数中。

根据 SFINAE，当替换失败时，编译器不应返回错误，而应简单地从重载列表中删除该函数模板并继续。

请考虑以下函数 func() 的两个重载。

第一个重载是一个带有单个 T::data_type 参数的函数模板，这意味着它只能用于具有 data_type 内部类型的类型进行实例化。

第二个重载是一个带有单个参数的 int 类型函数：

### 示例：

```
template <typename B>
void func(typename B::data_type const d)
{
    std::cout << "func" << std::endl;
}
void func(int const d)
{
    std::cout << "func" << std::endl;
}
template <typename D>
struct some_type
{
    using data_type = D;
};
```

如果遇到类似 func(42) 的调用，编译器必须查找可以接受 int 参数的重载。因为 int 没有 data_type 成员，所以在创建重载集并将模板参数替换为提供的模板实参时，替换 void func(int::data_type const) 是不正确的。编译器不会因为 SFINAE 而报错并停止；相反，它会忽略该重载并继续。然后它会查找 void func(int const)，这是它能找到的最佳匹配。

如果编译器找到类似 func<some_type<int>>(42) 的调用，它会创建包含 void func(some_type<int>::data_type const) 和 void func(int const) 的重载集，在这种情况下第一个重载是最佳匹配；未使用 SFINAE。

如果编译器找到类似 func("string"s) 的调用，它将再次依赖 SFINAE 来忽略函数模板，因为 std::basic_string 没有 value_type 成员。然而，这次重载集中不包含任何与字符串参数匹配的项；因此，程序格式不正确，编译器会发出错误并退出。

类模板 enable_if<bool, D> 没有成员，但其偏特化 enable_if<true, D> 确实包含一个内部命名类型，它是 D 的同义词。当作为 enable_if 第一个参数提供的编译时语句求值为 true 时，内部成员类型可用，否则不可用。

当编译器找到类似 mul(2, 3) 的调用时，它会尝试将 int 替换为模板参数 T；因为 int 是整型，std::is_integral 求值为 true，并创建一个定义名为 type 的内部类型的 enable_if 特化。结果，EnableIf 别名成为该类型的同义词，即 void（由于 typename D = void 表达式）。结果是一个 int mul<int, void>(int x, int y) 函数模板，可以使用提供的参数调用。

另一方面，当编译器找到类似 mul(1.2, 2.4) 的调用时，它会尝试将 double 替换为模板参数 D。因为这不是整型，std::enable_if 条件求值为 false，类模板未指定内部成员类型。这会导致替换错误，但根据 SFINAE，编译器不会生成错误并会继续。然而，因为未发现替代重载，因此无法调用 mul() 方法。结果，程序被视为格式不正确，编译器生成错误。

使用类模板 pod_wrap 时也会出现类似问题。它包含两个类型模板参数：第一个是被包装的 POD 类型，第二个是 enable_if 和 is_pod 替换的结果。如果类型是 POD 类型（如 pod_wrap），则来自 enable_if 的内部成员类型存在，并替换第二个模板类型参数。如果内部成员类型不是 POD 类型（如 pod_wrap<std::string>），替换会失败并出现类似 "too few template parameters" 的消息。

## C++ 中的属性

属性是现代 C++ 的基本元素，允许程序员向编译器提供额外信息，以便编译器可以强制执行约束（条件）、优化代码的某些部分或生成特定代码。简单来说，属性是向编译器提供的注释或标注，用于提供更多关于代码的信息，以便进行优化和强制执行特定约束。它们首次引入于 C++11，并一直是 C++ 的最佳特性之一，随着每个后续版本的演进。

### C++ 中属性的目的

- 强制执行代码约束：约束是函数参数必须满足才能执行函数的要求（前置条件）。

这是在 C++ 早期版本中编写指定限制代码的方式。

### 示例：

```
int d(int j)
{
    if (j > 0)
        return j;
    else
        return -1;
    // code
}
```

它提高了代码的可读性，并消除了方法内部参数检查代码造成的混乱。

### 示例：

```
int d(int j)[[expects:j > 0]]
{
    // code
}
```

- 为编译器提供优化所需的额外信息：编译器在优化方面非常擅长，但在某些领域仍不如人类，并可能建议低效的通用代码。这是因为人类面临的“问题”信息不足。为解决此问题，C++ 标准包含了几个额外特性，允许我们向编译器提供比代码语句更多的信息。“probable” 术语就是其中一个示例。

### 示例：

```
int d(int j)
{
    switch (j) {
    case 1:
        [[fallthrough]];
        [[likely]] case 2 : return 1;
    }
    return -1;
}
```

当语句前带有 likely 时，编译器会对该语句执行特定优化，提高代码的整体性能。

- 抑制代码中作者故意保留的特定警告和错误：很少情况下，程序员可能会故意编写错误代码，编译器会发现并将其报告为错误或警告。例如，出于特定原因保留的未使用变量，或者在某些情况下未插入 break 语句以导致贯穿情况的 switch 语句。C++ 具有 [[maybe_unused]] 和 [[fallthrough]] 等属性，可防止编译器在此类情况下发出警告或错误，从而避免问题和警告。
