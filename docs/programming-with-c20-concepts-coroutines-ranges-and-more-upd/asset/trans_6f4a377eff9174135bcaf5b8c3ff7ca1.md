

总而言之，我们可以在概念或嵌套要求中调用并使用 constexpr 函数的结果。但是，我们不能将参数从 requires 表达式传递给 constexpr 函数。

## 1.11 概念与受约束的 auto 类型

多年来，至少我们中的一些人一直为形式为 auto x = something; 的占位符变量而苦恼。我经常听到反对使用 auto 而非具体类型的一个论点是，使用这种语法，如果没有合适的集成开发环境（IDE），很难知道变量的类型。我同意这一观点。此时，有些人会告诉我和其他人使用合适的 IDE。问题解决了。然而，根据我的经验，这并不能完全解决问题。例如，考虑代码审查。它们通常发生在显示差异的浏览器或另一个差异工具中，往往不提供上下文。话虽如此，使用 auto 变量也有一个很好的机会。它们帮助我们获得正确的类型，防止隐式转换或精度丢失。多年前，Herb Sutter 表明 [1]，在许多情况下，我们可以将类型放在右边，从而留下线索。让我们看一个示例，其中 auto 使我们的代码正确。

### 1.11.1 受约束的 auto 变量

假设我们有一个填充了几个元素的 std::vector v。在某个时刻，我们需要知道这个向量中有多少个元素。获取此信息很容易。我们在 v 上调用 size()。通常，生成的代码如下所示。

```
auto v = std::vector<int>{3, 4, 5};
const int size = v.size(); // int is the wrong type
```

此示例使用 int 来存储大小。代码可以编译，在大多数情况下可以运行。尽管如此，代码是不正确的。std::vector 的 size 函数不返回 int。size 函数通常返回 size_t，但这并不保证。正因为如此，向量中有一个 size_type 定义，告诉我们正确的类型。这些小细节很重要，尤其是当您的代码在使用不同编译器和标准库的不同目标上运行时。代码的正确版本是使用 size_type 而不是 int。要访问它，我们需要拼写出向量，包括其参数，使语句变长且可能不适合初学者。

```
auto v = std::vector<int>{3, 4, 5};

// Using the correct type
const std::vector<int>::size_type size = v.size();
```

目前为止的替代方案是使用 auto，如下所示，从而让编译器推断类型并保持编写和阅读代码的简洁。现在，代码在做什么方面更易读，但知道类型却更加困难。很可能，推断的类型不是浮点类型，但只有了解 STL，你才能说出这一点。

```
auto v = std::vector<int>{3, 4, 5};
const auto size = v.size(); // Let the compiler deduce the type
```

Concepts 正是可以帮助我们兼得两者之长的地方。想想我们通常在这些地方需要知道什么。不一定是精确的类型，而是该类型提供的接口。我们期望，并且以下代码可能要求，该类型是某种整型。你还记得缩写函数模板语法吗？在那里，我们可以用概念作为前缀修饰 auto 来约束参数类型。我们可以在 C++20 中对 auto 变量做完全相同的事情。

```
auto v = std::vector<int>{3, 4, 5};
const std::integral auto size = v.size(); // Limit the type's properties
```

受约束的占位符类型允许我们限制类型及其属性，而无需指定确切类型。

### 1.11.2 受约束的 auto 返回类型

我们可以使用 Concepts 不仅仅是约束占位符变量。这种语法也适用于返回类型。标注 auto 返回类型与 auto 变量具有相同的好处，或者，用户可以查看或查找接口定义，而不必使用 typename。

## 1.12 Concepts 的威力：使用 requires 而非 enable_if

Concepts 不仅仅是 SFINAE 的替代品和 enable_if 的更友好语法。虽然这两个元素多年来让我们能够编写良好的泛型代码，但 Concepts 扩大了应用领域。我们可以在比 enable_if 更多的地方使用 Concepts。

### 1.12.1 基于 requires 调用方法

使用 Concepts 可以轻松实现的一件事是检查对象是否具有某个函数。结合 constexpr if，可以在函数存在时有条件地调用它。一个示例是通过网络发送数据的函数模板。某些对象可能具有用于一致性检查的验证函数。其他对象，可能是更简单的类型，不需要这样的函数，因此不提供它。在 Concepts 出现之前，它们可能会提供一个虚拟实现。就运行时效率和二进制大小而言，这无关紧要，多亏了先进的优化器。然而，对我们开发者来说，这意味着要编写和阅读这个无意义的函数。多年来，我们一直在维护这些函数，只是为了……什么也不做。解决方案是使用 C++11、在后置返回类型中使用 decltype，并使用逗号运算符来测试方法的存在。问题是，编写这些需要大量样板代码，并且需要深入理解所有这些元素及其组合。使用 C++20，我们可以定义一个带有包含简单要求的 requires 表达式的概念，名为 SupportsValidation，然后就完成了。

```
template<typename T>
concept SupportsValidation = requires(T t)
{
    t.validate();
};
```

### 1.3 C++17: constexpr if

这种 if 语句在编译时求值。只有一个分支保留。另一个分支在编译时根据条件被丢弃。例如，条件需要来自类型特征或 constexpr 函数的编译时常量。

与其将概念作为 requires 子句、后置 requires 或类型约束应用于类型，不如在函数模板内部将 SupportsValidation 与 constexpr if 一起使用，仅在方法存在时对 T 调用 validate。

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

这样我们就可以提供没有虚拟函数和代码的类型。这样它们会更加整洁和可移植。

### 1.12.2 有条件的复制操作

当我们创建任何包装器时，类似于 C++17 中的 std::optional（第 44 页的 Std-Box 1.4），该包装器应表现得像 std::optional 中包装的对象一样。wrapper<T> 应表现得像 T。标准规定，如果 T 可复制构造，则 std::optional 应具有复制构造函数，并且如果 T 平凡可析构，则它应具有平凡析构函数。这很合理。如果 T 不可复制，像 optional 这样的包装器如何复制其内容？即使你找到了方法，问题是，这样的包装器为什么应该表现不同？让我们只考虑第一个要求，并尝试使用 C++17 实现这一点，optional 当且仅当 T 可复制构造时才具有复制构造函数。这个任务相当容易。甚至还有类型特征 std::is_copy_constructible 和 std::is_default_constructible 来完成这项工作。

我们创建一个带有单个模板参数 T 的类模板，用于 optional 包装的类型。存储值的一种方法是在对齐缓冲区中使用定位 new。由于这不应该是 optional 的完整实现，让我们忽略存储 T 的值。optional 无论其包装类型的属性如何，都是默认可构造的。否则，optional 就不是 optional 了，因为它总是需要一个值。对于受约束的复制构造函数，我们需要应用 enable_if 并检查 T 是否可复制构造，以及传递给复制构造函数的参数是否为 optional 类型。由于此方法的模板版本，我们必须进行这个额外检查。生成的代码比解释所需的文本更短。

```
template<typename T>
class optional {
public:

    optional() = default;

    template<
        typename U,
        typename = std::enable_if_t<std::is_same_v<U, optional> and
                                    std::is_copy_constructible_v<T>>
    >
    optional(const U&);

private:
    storage_t<T> value;
};
```

之后，我们可以试用我们光鲜亮丽（诚然是精简的）实现。我们创建一个名为 NotCopyable 的结构体。在该结构体中，我们将复制构造函数和复制赋值运算符都设置为删除。到目前为止，我们只看了复制构造函数，但这没关系。复制赋值运算符的行为相同。使用 NotCopyable，我们可以测试我们的实现。一个快速的测试是创建

