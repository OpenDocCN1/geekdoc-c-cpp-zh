

static_assert(GCD<48, 18>::value == 6, "GCD of 48 and 18 should be 6");

在此模式中，一般情况会递归实例化 GCD，直到 B 变为零，此时完全特化的模板 GCD<A,0> 提供终止值。这种方法不仅在编译时解决了递归，还通过将 A 和 B 约束为积分常量表达式来确保类型安全。

复杂的类层次结构通常利用偏特化来管理嵌套类型并创建更易读、分层的抽象。例如，将元组类型转换为特定实例化模式的元函数可能需要区分空元组和非空元组。以下代码使用偏特化来实现这一点：

```
template<typename Tuple>
struct TupleProcessor;
```

// Specialization for non-empty tuples.
```
template<typename Head, typename... Tail>
struct TupleProcessor<std::tuple<Head, Tail...>> {
    static void process(const std::tuple<Head, Tail...>& tup) {
        // Process first element.
        apply(std::get<0>(tup));
        // Recurse on the rest of the tuple.
        TupleProcessor<std::tuple<Tail...>>::process(slice(tup));
    }
}
```

private:

// Hypothetical function to extract the tail of the tuple.
```
template<typename... Ts>
static std::tuple<Ts...> slice(const std::tuple<Head, Ts...>& tup);

static void apply(const Head& elem) {
    // Process a single element.
}
};
```

// Specialization for empty tuples.
```
template<>
struct TupleProcessor<std::tuple<>> {
    static void process(const std::tuple<>&) { }
};
```

在此设计中，非空元组偏特化处理元组的第一个元素，然后对包含剩余元素的“切片”元组进行递归。空元组偏特化充当递归的终止器。虽然此片段中未定义切片函数，但其加入强调了在对表示异构集合的参数包进行递归操作时，仔细设计的必要性。

此外，当偏特化与类型特征结合以生成优化代码路径时，其威力进一步体现。一种高级技术是根据类型是否为数组来重载行为。在此场景中，模板可能针对数组类型进行偏特化，并为非数组类型选择不同的路径：

```cpp
template<typename T>
struct ArrayHandler {
    static void handle(const T& value) {
        // General handling for non-array types.
    }
};
```

```cpp
template<typename T, std::size_t N>
struct ArrayHandler<T[N]> {
    static void handle(const T(&arr)[N]) {
        for (std::size_t i = 0; i < N; ++i) {
            // Process each element of the array.
        }
    }
};
```

```cpp
int main() {
    int scalar = 10;
    int arr[5] = {0, 1, 2, 3, 4};
    ArrayHandler<int>::handle(scalar);
    ArrayHandler<int[5]>::handle(arr);
    return 0;
}
```

偏特化 ArrayHandler<T[N]> 将数组类型与标量值区分开来，确保数组被遍历而不是作为单个实体处理。根据传入类型的结构对模板进行特化的方法，在需要处理各种数据结构的通用编程库中尤其有效。

当存在针对相似类型的多个特化时，特化的顺序和特异性变得至关重要。编译器会选择与提供的参数匹配的最特化模板。为了控制此选择过程，开发人员必须使用非重叠条件设计其偏特化，或采用额外的标记分派技术。例如，在指针和引用类型都需要不同处理的场景中，可以定义显式偏特化：

```
template<typename T>
struct Handler {
    static void process(const T& value) {
        // Generic handling.
    }
};
```

```
template<typename T>
struct Handler<T*> {
    static void process(T* ptr) {
        // Handling for pointer types.
    }
};
```

```
template<typename T>
struct Handler<T&> {
    static void process(T& ref) {
        // Handling for reference types.
    }
};
```

```
int value = 42;
int* ptr = &value;
Handler<int>::process(value);
Handler<int*>::process(ptr);
Handler<int&>::process(value);
```

这一组特化确保为标量类型、指针和引用调用适当的函数，每个都针对底层类型的独特特性和操作语义进行了定制。

模板特化和偏特化是现代 C++ 中创建高性能、类型安全库的核心。通过仔细应用，可以大大提升基于模板代码的可读性和效率。这些技术使高级程序员能够构建适应广泛用例的接口，同时强制执行编译时约束和优化。随着通用编程复杂性的增加，对特化原则的微妙应用成为构建强大且可维护代码库的不可或缺的技能。

## 6.6 类型特征与元函数

类型特征和元函数通过实现类型的编译时自省和转换，构成了现代模板元编程的支柱。本节深入探讨查询、操作和组合类型信息的高级技术。通过战略性地使用类型特征，可以强制执行编译时不变量，自动调整算法行为，并构建高度可重用的通用组件。

该领域的核心概念是使用 std::integral_constant 及其衍生物（如 std::true_type 和 std::false_type）。这些构造将常量值封装到类型中，从而弥合了类型级计算与值级语义之间的差距。请考虑以下经典定义，它概括了积分常量的本质：

```
template<typename T, T v>
struct IntegralConstant {
    static constexpr T value = v;
    using value_type = T;
    using type = IntegralConstant<T, v>;
    constexpr operator value_type() const noexcept { return value; }
};
```

```
using TrueType = IntegralConstant<bool, true>;
using FalseType = IntegralConstant<bool, false>;
```

核心思想是以模板友好的方式计算和传播常量值。此模式在标准库类型特征和用户定义的元函数中反复使用。

类型特征提供查询类型属性的机制，例如 const 限定、平凡析构或算术可转换性。例如，std::is_const、std::is_volatile 和 std::is_arithmetic 等特征允许开发人员特化模板行为。高级程序员可能会定义一个复合特征，使用逻辑运算符和合取来封装多个类型属性。其中一个示例是检查类型是否为非引用、非指针算术类型的特征：

```
#include <type_traits>

template<typename T>
struct IsPlainArithmetic :
    std::integral_constant<bool,
```

```
std::is_arithmetic_v<std::remove_cv_t<std::remove_reference_t<T>>> && !std::is_pointer_v<T>> {};
```

```
static_assert(IsPlainArithmetic<int>::value, "int must be plain arithmetic");
static_assert(!IsPlainArithmetic<int*>::value, "int* is not plain arithmetic"
```

在此片段中，多个标准类型特征与类型转换（std::remove_cv 和 std::remove_reference）相结合，以确保对类型的精确描述。在设计必须在编译时强制执行严格类型要求的函数重载和类模板时，这种组合非常宝贵。

元函数是在类型级别定义的函数。它们不以常规方式计算值，而是产生类型作为结果。元函数的常见结构是使用主模板（可能带有一个或多个特化），将一种类型或一组类型映射到另一种类型。例如，考虑一个剥离指针和引用限定符以产生底层原始类型的元函数：

```
template<typename T>
struct RemoveAll {
    using type = std::remove_cv_t<T>;
};
```

```
template<typename T>
struct RemoveAll<T*> {
    using type = typename RemoveAll<T>::type;
};
```

```
template<typename T>
struct RemoveAll<T&> {
    using type = typename RemoveAll<T>::type;
};
```

```
template<typename T>
struct RemoveAll<T&&> {
    using type = typename RemoveAll<T>::type;
};
```

```
static_assert(std::is_same_v<RemoveAll<int* const>::type, int>, "RemoveAll di
```

此元函数递归剥离指针和引用层，并在基本情况下移除 cv 限定符。该递归展示了偏特化在管理类型迭代转换方面的实用性。

