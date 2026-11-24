

嗯，至少模拟部分到此结束。有了这些，我们就拥有开始编写测试所需的一切，清单 1.13 展示了这一点。

```
1  Assert that mixed types are not allowed
2  static_assert(not Addable<int, double>);
3
4  Assert that Add is used with at least two parameters
5  static_assert(not Addable<int>());
6
7  Assert that type has operator+
8  static_assert(Addable<int, int>);
9  static_assert(Addable<ValidClass, ValidClass>);
10 static_assert(not Addable<NoAdd, NoAdd>);
11
12 Assert that operator+ is noexcept
13 static_assert(not Addable<NoNoexcept, NotNoexcept>);
14
15 Assert that operator+ returns the same type
16 static_assert(
17     not Addable<DifferentReturnType, DifferentReturnType>);
```

这里使用 static_assert 来测试 Addable 的所有有效和无效类型组合。太棒了，不是吗？全部使用我们最喜欢的语言，全部不使用宏，全部不使用任何外部测试框架。

## 1.9 将 auto 用作泛型参数的简化函数模板

我们已经看到在函数模板中可以使用概念来约束模板参数的三个位置。C++20 为泛型编程（GP）看起来更像常规编程打开了大门。我们可以在所谓的简化函数模板语法中使用概念。这种语法没有模板头，使得函数简洁。相反，我们声明一个看起来像常规函数的函数，将概念用作参数类型，并与 auto 一起使用。

### 1.9.1 这样的构造有什么作用？

在后台，编译器为我们创建一个函数模板。每个概念参数都成为一个独立的模板参数，相关的概念被应用为约束。这使得这种语法成为编写函数模板的简写形式。简化函数模板语法使函数模板不再那么令人生畏，并且看起来更像常规编程。此类函数签名中的 auto 是一个信号，表明我们正在查看一个模板。

简化函数模板语法可以更加简洁。约束概念是可选的。我们确实可以声明一个仅带有 auto 参数的函数。这样一来，C++20 允许我们以非常全面的方式创建函数模板。

### 1.9.2 示例用例：要求参数类型为可调用的

简化语法与概念结合，使我们能够编写更少但更精确的代码。假设一个系统，其中某些操作在执行操作之前需要获取锁。一个示例是文件系统操作，多个进程试图将数据写入文件系统。由于必须维护控制结构，一次只能有一个进程写入，因此此类写入操作通常由互斥量或自旋锁锁定。得益于 C++11 的 lambda 表达式，我们可以编写一个 DoLocked 函数模板，它将 lambda 作为参数。在其函数体中，DoLocked 首先获取全局互斥量 globalIoMutex，使用 std::lock_guard 在离开作用域后释放互斥量。然后在下一行，lambda 本身被执行，安全地加锁，而每个用户都不需要知道使用哪个互斥量。此外，作用域是有限的，并且得益于 std::lock_guard，互斥量会自动释放。死锁不再应该发生。

```
template<typename T>
void DoLocked(T&& f)
{
    std::lock_guard lck(globalIoMutex);
    f();
}
```

![](img/803936c2944ddb5f3b4ce388d7d44814_35_0.png)

我在许多地方以不同变体使用过这种模式，但总有一点是我一直不喜欢的。你能猜到是什么吗？没错，typename T。对于用户来说，DoLocked 需要某种可调用对象（如 lambda、函数对象或函数）并不明显。此外，出于某种原因，在这种情况下，模板头添加了一些我不喜欢的样板代码。

结合 C++20 的新特性——概念和简化函数模板，我们可以摆脱整个模板头。作为此函数的参数，我们将简化语法与概念 std::invocable 一起使用。现在函数的要求清晰可见。

```
void DoLocked(std::invocable auto&& f)
{
    std::lock_guard lk{globalMutex};
    f();
}
```

这只是一个示例，展示了简化模板如何将代码减少到必要部分。得益于概念，类型被必要地限制。我经常声称，尤其是对于初学者来说，这比之前的版本更容易理解。考虑到更复杂示例的更大图景，这种语法对专家也很有用。清晰度是关键。

> **更加简洁**
>
> 在概念特性的早期提案中，简化函数模板语法甚至更加简洁，没有 auto，仅使用概念作为类型。然而，有些人声称新特性必须具有表达力且类型密集，然后用户才会抱怨他们必须输入的所有开销。也许，在未来的标准中，我们将能够编写不带 auto 的简洁语法。

## 1.10 在概念中使用 constexpr 函数

说到概念的要求，constexpr 函数会浮现在脑海中，问题是：我们可以使用它们，或者更好的是，使用它们的结果作为概念中要求的一部分吗？答案是肯定的，但前提是函数不使用在 requires 表达式中创建的参数，或者我们使用一些技巧。听起来很复杂，对吧？确实如此。清单 1.16 提供了一个示例。

```
// A helper function with a default parameter
constexpr auto GetSize(const auto& t = {})
{
    return t.size(); // Call the size function of the container
}

// A concept which uses T.size
template<typename T, size_t N>
concept SizeCheck = (GetSize<T>() == N);

// A function that uses SizeCheck
void SendOnePing(const SizeCheck<1> auto& cont);
```

在 4 中，我们看到一个 constexpr 函数模板，或者更准确地说，是一个简化函数模板。它接受一个参数，并假设其背后的类型是可默认构造的。在其函数体中，GetSize 调用 t.size() 5。默认参数在这里是关键。但让我们先看看全貌。

在 6 中，SizeCheck 是一个使用 GetSize 并将其返回值与 N 比较的概念。在那里，我们看到两个有趣的地方。首先，SizeCheck 是一个接受类型和 NTTP 的概念。顺序也很重要，稍后我们会看到。在其要求中，SizeCheck 调用 GetSize，并显式使用 T（概念的类型参数）实例化它。结果与 N（SizeCheck 的 NTTP）进行比较。

7 说明了一个示例用法。函数 SendOnePing 将 1 作为 NTTP 使用 SizeCheck，以确保传入的任何容器的大小都正好为 1。我希望 SendOnePing 是简化函数模板这一点不是这里最有趣的部分，而是 SizeCheck 的调用方式。编译器足够智能，可以推断函数参数的类型，并将其作为第一个参数传递给概念 SizeCheck。第二个参数由我们显式指定。酷，对吧？

清单 1.17 在第 38 页显示，SendOnePing 可以使用大小为一的 std::array<int> 调用。概念不允许其他大小。

```
std::array<int, 1> a{};

SendOnePing(a);
```

我们必须使用的技巧是，将概念中的 T 作为概念内部 constexpr 函数的一部分。我们不能使用 `requires (T t) { requires t.size() == N; };`，因为 t 被求值，而 requires 表达式的参数必须是未求值的。因此，需要使用带默认函数参数的跳板跳转。

总结一下，我们可以在概念或嵌套要求中调用并使用 constexpr 函数的结果，但不能将 requires 表达式中的参数传递给 constexpr 函数。

## 1.11 概念与受约束的 auto 类型

多年来，至少我们中的一些人一直为形式为 `auto x = something;` 的占位符变量而苦恼。我经常听到反对使用 auto 而非具体类型的一个论点是，使用这种语法，如果没有合适的集成开发环境（IDE），很难知道变量的类型。我同意这个观点。此时，有些人告诉我和其他人使用合适的 IDE，问题就解决了。但是，根据我的经验，这并不能完全解决问题。例如，考虑代码审查。它们通常在显示差异的浏览器或另一个差异工具中进行，往往不提供上下文。说了这么多，使用 auto 变量也有一个很好的论点。它们帮助我们正确获取类型，防止隐式转换或精度损失。多年前，Herb Sutter 展示 [1]，在很多情况下，我们可以将类型放在右边，从而留下线索。让我们看一个示例，其中 auto 使我们的代码正确。

### 1.11.1 受约束的 auto 变量

假设我们有一个 `std::vector v`，其中填充了几个元素。在某个时刻，我们需要知道这个向量中有多少个元素。获取此信息很容易。我们在 v 上调用 `size()`。通常，生成的代码如下所示。

