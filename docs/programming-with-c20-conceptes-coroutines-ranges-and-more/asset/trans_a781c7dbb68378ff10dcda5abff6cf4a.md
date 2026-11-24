

为了实现这一点而设置条件。这样，如果基类删除了它们，可选类的复制操作就会被编译器删除。否则，它们会被默认生成。

```
struct copyable {};
struct notCopyable {
notCopyable(const notCopyable&) = delete;
notCopyable operator=(const notCopyable&) = delete;
};

template<typename T>
class optional
: public std::conditional_t<std::is_copy_constructible_v<T>,
copyable,
notCopyable> {
public:
optional() = default;
};
```

把这个教给 C++ 新手。我们又为一个简单的任务写了大量代码。在 C++20 中这看起来怎么样？好多了。这是后置 requires 子句展现其威力的一个案例。在 C++20 中，我们可以像往常一样直接编写一个复制构造函数。不需要模板。类本身已经是一个模板了。但我们可以将后置 requires 应用于甚至非模板方法。这对我们有帮助，因为后置 requires 子句不会让复制构造函数变成别的什么。这个方法仍然是一个复制构造函数。这更好。我们可以直接将要求，以类型特征 std::is_copy_constructible_v<T> 的形式，放在后置 requires 子句中。绝对优美，比任何之前的方法都易读得多。另一个加分项是，这不需要任何额外代码，而这些代码通常看起来无关，可以被同事使用，并且需要维护。

```
template<typename T>
class optional {
public:
optional() = default;
optional(const optional&) requires std::is_copy_constructible_v<T>;
};
```

## 1.4 C++17: std::optional

使用 std::optional，我们来看一个具有两种状态的类型。它可以包含一个值，也可以不包含。在无法在函数返回值中预留一个专用值来表示值无法计算的情况下，这是一个巨大的胜利。各种访问函数，如 value_or 或 has_value，使其使用干净且简单。每当你有一个函数可能并不总是返回有效结果时，例如，外围设备不可用，std::optional 就是首选。

## 1.12.3 条件析构函数

optional 的第二个要求是析构函数。为了尽可能高效，只有当类型不是平凡可析构的时，析构函数才应存在。否则，析构函数应被默认生成，使这个 optional 实例保持平凡可析构。这只是复制包装类型行为的另一种变体。总的来说，条件析构函数很像我们之前讨论过的条件复制操作。有一个重要的区别。编译器一开始就不允许我们创建模板化的析构函数。这使我们免于犯之前那样的错误，即通过将复制构造函数设为模板而未能禁用它。无论如何，C++17 版本看起来很像条件复制操作，但伴随着大量额外代码。

好消息是，我们也可以将后置 requires 子句放在析构函数上。虽然这个消息很好，但条件析构函数，如 optional 的情况，略有不同。对于复制操作，启用或禁用它们就足够了。析构函数的情况则不同。在这里，如果包装类型是平凡可析构的，析构函数应被默认生成，但在 T 不是平凡可析构的情况下，我们需要一个析构函数来为 optional 的内部存储调用 T 的析构函数。

```
template<typename T>
class optional {
public:
optional() = default;
// The real constructor is omitted here because it
// doesn't matter

~optional() requires(not std::is_trivially_destructible_v<T>)
{
    if(has_value) { value.as()->~T(); }
}

~optional() = default;

optional(const optional&) requires std::is_copy_constructible_v<T> = default;

private:
storage_t<T> value;
bool has_value{};
};
```

## 1.12.4 条件方法

我们迄今看到的针对复制操作和析构函数的方法适用于所有方法，包括默认构造函数等特殊成员，只要我们有一个类模板。

## 1.13 概念排序

不时，我们会遇到需要知道编译器选择哪个函数或方法的情况，而编译器需要一种方式来做出这个决定。我们在上一个代码清单中已经见过一个案例。在最终解决方案中，两个析构函数中只有一个受到约束，即对非平凡可析构类型生效的那个。默认生成的析构函数不受约束。那么编译器如何决定选择哪一个呢？规则是，重载集中的匹配查找从最受约束的函数开始，逐步走向最不受约束的函数。没有约束的函数也算作最不受约束。在 optional 示例中，我们也可以给默认生成的析构函数添加一个限制，要求它仅对平凡可析构类型生效。我的建议是避免这样做。不要使用反向的 requires 子句！应用最小约束原则。

在当前的 optional 示例中，对我们和编译器来说，确定最不受约束和最受约束的析构函数非常容易。如果事情变得更复杂怎么办？例如，有时，我们有类型在析构函数中不释放其数据，因为它们是共享的。一个例子是 Microsoft Windows 中的 COM 类对象。这样的类的粗略草图可能是这样的：

```
struct COMlike {
  ~COMlike() {       // Make it not default destructible
    void Release();  // Release all data
  }

  // Some data fields
};
```

现在，我们假设 optional 应该对带有 Release 方法的类型表现不同。在析构函数中，如果类型有这样的方法，optional 应该始终调用 Release。对于没有 Release 方法的类型，之前的行为适用。如果 optional 中的类型不是平凡可析构的，则在 optional 的析构函数中调用该类型的析构函数。否则，提供默认生成的默认析构函数。

使用我们当前的知识，快速编写检测类型是否具有 Release 方法的概念 HasRelease ：

```
template<typename T>
concept HasRelease = requires(T t)
{
    t.Release();
};
```

接下来，我们向 optional 添加一个新的析构函数，其 requires 子句使用新的 HasRelease 概念，加上将析构函数限制为非平凡可析构类型的检查。在这个析构函数中，如果 optional 在销毁时包含一个值，我们调用 Release。

```
// Only if not trivially destructible
~optional() requires(not std::is_trivially_destructible_v<T>)
{
    if(has_value()) { value.as()->~T(); }
}

// If not trivially destructible and has Release method
~optional() requires(not std::is_trivially_destructible_v<T> and
            HasRelease<T>)
{
    if(has_value()) {
        value.as()->Release();
        value.as()->~T();
    }
}

~optional() = default;
```

不幸的是，这无法编译。编译器最终找到了两个析构函数 4 和 5。原因是两个 requires 子句都返回 true，且两个析构函数都受到约束。之前，我们有一个受约束和一个不受约束的情况。处理此问题的一种方法是编写互斥的 requires 子句。我们在析构函数 4 的 requires 子句中添加 not HasRelease<T>。对于这个示例，这可能是一种可行的方法，因为约束的数量仍然较少。对于更复杂的示例，这肯定会失控。

但是有这个最受约束和最不受约束的概念，所以让我们深入了解一下。对于约束求值，一个约束可以涵盖另一个约束。考虑概念 $a$ 和 $b$，以及它们的最不受约束和最受约束的组合。使用布尔代数，我们可以制定如下内容：

$a \land (a \lor b) = a \lor b \quad (1.1)$

$a \lor (a \land b) = a \quad (1.2)$

在等式 (1.1) 中，$a \lor b$ 涵盖 $a$，而在等式 (1.2) 中，$a$ 涵盖 $a \land b$。约束涵盖仅适用于概念。这是定义命名概念而不是应用 requires 子句的有力理由。为了解决析构函数的情况，我们需要定义第二个概念 NotDefaultDestructible，并用它替换析构函数 requires 子句中的类型特征。现在我们在 requires 子句中有了概念，这使编译器能够进行约束涵盖。如果编译器现在接近两个析构函数（下面的 ① 和 ②），它会遇到以下内容：

NotTriviallyDestructible<T> \quad (1.3)

NotTriviallyDestructible<T> \land HasRelease<T> \quad (1.4)

现在约束规则适用，因为两个析构函数的约束仅包含概念。现在编译器看到两个子句都包含 NotTriviallyDestructible，但等式 (1.4) 还额外包含 HasRelease。这导致等式 (1.4) 涵盖等式 (1.3)，为我们提供了此类型的最终析构函数。即左边的那个。默认生成的默认析构函数不受约束，使其成为最不受约束的方法。

```
1 ① Only if not trivially destructible
2 ~optional() requires NotTriviallyDestructible<T>;
3
4 ② If not trivially destructible and has Release method
5 ~optional() requires NotTriviallyDestructible<T> and
6 HasRelease<T>;
7
```

