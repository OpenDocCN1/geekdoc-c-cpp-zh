

```
1 auto v = std::vector<int>{3, 4, 5};
2 const int size = v.size(); // int is the wrong type
```

此示例使用 `int` 来存储大小。代码可以编译，在大多数情况下也能正常工作。尽管如此，代码是不正确的。`std::vector` 的 size 函数不会返回 `int`。size 函数通常返回 `size_t`，但这并不保证。正因为如此，vector 中有一个 `size_type` 定义，告诉我们正确的类型。特别是当你的代码在使用不同编译器和标准库的不同目标上运行时，这些小细节很重要。代码的正确版本是使用 `size_type` 而不是 `int`。要访问它，我们需要拼写出完整的 vector，包括其参数，这会使语句变得很长，可能对初学者不太友好。

```
1 auto v = std::vector<int>{3, 4, 5};
2 // Using the correct type
3 const std::vector<int>::size_type size = v.size();
```

目前为止的替代方案是使用 `auto`，如下所示，从而让编译器推导类型，并保持代码简短易写易读。现在代码在功能方面更易读，但更难知道类型是什么。很可能，推导出的类型不是浮点类型，但只有了解 STL 才能断言这一点。

```
1 auto v = std::vector<int>{3, 4, 5};
2 const auto size = v.size(); // Let the compiler deduce the type
```

Concepts 正好可以帮助我们兼得两者之长。想想我们通常在这些地方需要知道什么。未必是精确的类型，而是该类型提供的接口。我们期望，且下面的代码可能要求，该类型是某种整型。你还记得简化的函数模板语法吗？在那里，我们可以用一个概念作为前缀来约束参数的类型。我们可以对 C++20 中的 `auto` 变量做完全相同的事情。

```
auto v = std::vector<int>{3, 4, 5};
const std::integral auto size = v.size(); // Limit the type's properties
```

受限占位符类型允许我们限制类型及其属性，而无需指定确切类型。

## 1.11.2 受限的 auto 返回类型

使用 Concepts，我们不仅可以约束占位符变量，还可以对返回类型使用此语法。为 auto 返回类型添加注解，与为 auto 变量添加注解的好处相同；或者，用户可以查看或查找接口定义，而无需使用 typename。

## 1.12 Concepts 的威力：使用 requires 而非 enable_if

Concepts 不仅仅是 SFINAE 的替代品，也是 enable_if 的更优语法。虽然这两个元素多年来让我们能够编写优秀的泛型代码，但 Concepts 扩大了应用领域。我们可以在比 enable_if 更多的地方使用 Concepts。

### 1.12.1 基于 requires 调用方法

使用 Concepts，一件变得相当容易的事情是检查对象是否具有某个函数。结合 constexpr if，可以在函数存在时有条件地调用它。一个示例是通过网络发送数据的函数模板。某些对象可能具有用于一致性检查的验证函数。其他对象，可能是更简单的类型，不需要这样的函数，因此也不提供它。在 Concepts 出现之前，它们可能会提供一个虚拟实现。从运行时效率和二进制大小来看，这无关紧要，多亏了先进的优化器。然而，对我们开发者来说，这意味着要编写和阅读这个毫无意义的函数。多年来，我们一直在维护这些函数，只是为了……什么也不做。有使用 C++11、在尾返回类型中使用 decltype 以及使用逗号运算符来测试方法是否存在的解决方案。问题是，编写这些代码需要大量样板代码，并且需要深入理解所有这些元素及其组合。使用 C++20，我们可以定义一个包含简单要求的 requires-expression 的概念，命名为 SupportsValidation，然后就完成了。

```
template<typename T>
concept SupportsValidation = requires(T t)
{
    t.validate();
};
```

## 1.3 C++17：constexpr if

这种 if 语句在编译时求值。只有一个分支会保留。另一个分支会在编译时根据条件被丢弃。条件需要是编译时常量，例如来自类型萃取或 constexpr 函数。

与其将概念作为 requires 子句、尾随 requires 或类型约束应用于类型，不如在函数模板内部将 SupportsValidation 与 constexpr if 结合使用，仅在方法存在时对 T 调用 validate。

```
template<typename T>
void Send(const T& data)
{
    if constexpr(SupportsValidation<T>) { data.validate(); }
    // actual code sending the data
}
class ComplexType {
public:
    void validate() const;
};
class SimpleType {};
```

这样我们就可以提供没有虚拟函数和代码的类型。这样它们会更加整洁且可移植。

### 1.12.2 有条件的复制操作

当我们创建任何包装器时，就像 C++17 中的 std::optional（第 45 页的 Std-Box 1.4）一样，该包装器应该表现得像被 std::optional 包装的对象。wrapper<T> 应该表现得像 T。标准规定，如果 T 可复构造，std::optional 应当具有复制构造函数；如果 T 可平凡析构，它应当具有平凡析构函数。这很合理。如果 T 不可复制，像 optional 这样的包装器如何复制其内容？即使你找到了方法，问题是，这样的包装器为什么应该表现得不同？让我们只考虑第一个要求，并尝试使用 C++17 实现这一点：optional 只有在 T 可复构造时才具有复制构造函数。这个任务相当容易。甚至还有 std::is_copy_constructible 和 std::is_default_destructible 这样的类型萃取来完成这项工作。

我们创建一个带有单个模板参数 T 的类模板，T 为 optional 包装的类型。存储值的一种方法是在对齐缓冲区中使用定位 new。由于这不应该是 optional 的完整实现，让我们忽略存储 T 的值。无论其包装类型的属性如何，optional 都是可默认构造的。否则，optional 就不是 optional 了，因为它总是需要一个值。对于受限的复制构造函数，我们需要应用 enable_if 并检查 T 是否可复构造，以及传递给复制构造函数的参数是否为 optional 类型。由于这是该方法的模板版本，我们需要进行这个额外检查。生成的代码比解释所需的文本更短。

```
template<typename T>
class optional {
public:
    optional() = default;

template<
    typename U,
    typename = std::enable_if_t<std::is_same_v<U, optional> and
std::is_copy_constructible_v<T> >>
optional(const U&);

private:
storage_t<T> value;
};
```

之后，我们可以试用我们光鲜亮丽（诚然是精简）的实现。我们创建一个名为 NotCopyable 的结构体。在该结构体中，我们将复制构造函数和复制赋值运算符都设置为 deleted。到目前为止，我们只看了复制构造函数，但这没关系。复制赋值运算符的行为相同。使用 NotCopyable，我们可以测试我们的实现。一个快速测试是创建 optional<NotCopyable> 对象，并尝试用第一个对象作为参数来复制构造第二个对象。

```
// A struct with delete copy operations
struct NotCopyable {
    NotCopyable(const NotCopyable&) = delete;
    NotCopyable& operator=(const NotCopyable&) = delete;
};

optional<NotCopyable> a{};
optional<NotCopyable> b = a; // This should fail
```

太棒了！代码编译通过了！哦，等等，这不是预期的结果，是吗？我们犯了错误吗？是的，不幸的是，这是一个很容易犯的错误。标准具体规定了什么是复制构造函数以及它的样子。复制构造函数永远不是模板。它严格遵循 T(const T&) 的语法，就是这样。现在的问题是，我们做了什么，或者更具体地说，我们创建了什么？我们创建了一个转换构造函数。从另一个角度看代码，预期的复制构造函数接受一个 U。编译器无法知道，除了 optional<T> 之外，对每种类型实例化此构造函数都会失败。在 C++17 及之前，正确实现此功能的方法是让 optional 派生自具有 deleted 复制构造函数和复制赋值运算符的类，或者派生自两者都默认的类。我们可以使用 std::

