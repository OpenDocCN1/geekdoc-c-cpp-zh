

对它进行求值。可喜的结果是，我们可以摆脱变量上的 constexpr，这使我们以后能够修改 value2，因为该变量不再是隐式 const 的。

as_constant 有一个注意事项。这个辅助函数不仅要求构造函数是 constexpr，析构函数也必须是。

## 12.5.2 强制编译时求值以进行编译时检查

虽然 as_constant 辅助函数有其好处，但我想进一步探讨使用 consteval 可以改进代码的哪些方面。假设我们想要构建一个字符串格式化函数 format，如清单 12.18 所示。

```cpp
template<class... Args>
string format(std::string_view fmt, const Args&... args);
```

format 函数是一个典型的可变参数模板，帮助我们保持类型安全。我们面临的一个问题是：如何确保格式字符串与参数匹配？对于 printf 等标准化元素，编译器会在编译时进行此类检查，并在发现格式说明符与类型不匹配时发出警告。问题在于，编译器只能对它们已知的函数和类型这样做。对于我们的自定义 format 函数，它们无法做到，因为它们无法知道这里的 std::string_view（第 117 页的 Std-Box 3.1）是否真的表示格式字符串。此外，当我们添加自定义格式说明符时，这些说明符也会丢失。我们可以使用各种编译器特定的属性来教会编译器这一点。这种方法需要额外的知识，并使代码依赖于编译器。更关键的是，我们必须记住这一步！难道不应该告诉编译器进行这样的检查吗？没有人会注意到。

能够在编写其余代码所使用的语言中编写这样的检查是有益的，共享代码也是如此。如果我们仍然需要运行时检查，何必费心编写编译时检查呢？让我们通过稍微修改 format 的签名，或者更准确地说是修改格式字符串来解决这个问题，如清单 12.19 所示。

```cpp
template<class... Args>
string format(format_string<Args...> fmt, const Args&... args);
```

没错，改动不大。我们所做的只是将 `std::string_view` 改为名为 `format_string` 的类型。`format` 的参数包 `Args` 被转发给 `format_string`，但只转发类型，不转发值。这看起来可能是一个小改动，但正是这个改动使其余机制得以实现。现在，`format_string` 知道格式字符串和类型。请记住，此时我们不需要关心实际值。检查仅关乎格式说明符是否与给定类型匹配。`format_string` 背后是什么？请自行查看清单 12.20。

```cpp
template<class... Args>
struct basic_format_string {
    std::string_view str; // A Holds the actual format string
};

template<class T>
requires std::is_convertible_v<const T&, std::string_view>
constexpr basic_format_string(
    const T& s) // B A consteval constructor
: str(s)
{
    string out{};
    // C Use the regular format function
    Formatter(out, str, Args{...});
};

// D Make constructor working without arguments
template<class... Args>
using format_string =
    basic_format_string<type_identity_t<Args>...>;
```

你可以看到，`format_string` 是一个存储 `std::string_view` 的结构体模板。这个 `std::string_view` 之前在 `format` 的签名中被暴露出来。`basic_format_string` 额外拥有的只是一个 consteval 构造函数。但这正是关键。得益于其他放宽限制，即 `constexpr` 函数中的动态分配，我们可以将 `std::string` 与常规 `Formatter` 函数一起使用。在运行时执行实际格式化的代码与利用格式化错误时触发的抛出的编译时代码共享，这会产生编译时错误。

这是各种看似独立的特性如何结合在一起的一个例子。constexpr 的强大之处在于帮助我们将构造函数强制在编译时执行。然后，编译时的动态分配允许 constexpr std::string。这样的编译时 std::string 使我们能够在编译时共享格式化器代码。完全不需要专门的检查函数。

我要指出的一个注意事项在于 C 部分。整个机制仅适用于默认可构造的类型。仔细观察会发现，在 C 中我使用 Args 通过花括号初始化来创建所有必要的参数。

## 12.5.3 is_constant_evaluated 并不使其成为编译时

从上一节我们学到，应仅在常规 if 中使用 std::is_constant_evaluated。这带来了另一个注意事项。我们不能在 std::is_constant_evaluated 路径中调用 consteval 函数。请参考清单 12.21 中的示例。

```cpp
consteval int CompileTime(int i)
{
    return i;
}

constexpr int Dual(int i)
{
    if(std::is_constant_evaluated()) {
        return CompileTime(i) + 1;
    } else {
        return 42;
    }
}
```

我们有一个 constexpr 函数 Dual。在这个函数内部，使用 std::is_constant_evaluated() 来确定模式。我们希望在编译时调用 CompileTime。这是一个 consteval 函数，因此必须在编译时执行。乍一看代码似乎合理，但如果将其交给编译器，编译器会拒绝这段代码。问题在于机制的内部工作原理，特别是针对运行时。`std::is_constant_evaluated()` 用于运行时 if。正如我们在 §12.2.2（第 309 页）中学到的那样，必须如此。对于运行时路径，`std::is_constant_evaluated()` 返回 `false`，使代码看起来像这样：

```cpp
constexpr int Dual(int i)
{
    if(false) {
        return CompileTime(i) + 1;
    } else {
        return 42;
    }
}
```

现在，if 始终为 false，但其函数体仍在。优化器或编译器会在某个时刻移除该函数体，因为他们明白那里的代码对运行时来说是死代码。然而，这发生在 `if` 函数体被求值之后。但这次求值会触发对 `CompileTime`（我们的 `consteval` 函数）的调用。调用此函数需要传递参数 `i`，而 `i` 现在是一个运行时值。这是一个运行时值，这使得在编译时上下文之外对 `CompileTime` 进行求值变得不可能，从而导致编译器错误。

## 12.6 constinit：在编译时初始化非 const 对象

本节讨论的新关键字 `constinit` 与 `constexpr` 或 `consteval` 有所不同。虽然 `constexpr` 和 `consteval` 都直接导致变化，但 `constinit` 是一种断言，用于断言变量是通过常量初始化来初始化的。

因此，`constinit` 的作用域仅限于具有静态存储期的变量，例如全局变量或 `static` 变量。第 322 页的表 12.2 提供了不同编译时关键字及其应用领域的概述。

## 表 12.2：constexpr、consteval 和 constinit 的应用领域。

| 关键字 | 功能 | 局部变量 | 全局变量 | 局部静态变量 |
|---|---|---|---|---|
| constexpr | ✓ | ✓ | ✓ | ✓ |
| consteval | ✓ | | | |
| constinit | | | ✓ | ✓ |

## 12.6.1 静态初始化顺序问题

断言变量在编译时初始化在你与所谓的静态初始化问题作斗争时非常有价值。请参考清单 12.23 中的代码。

```cpp
struct Air {
Air(int amount)
: _amount{amount}
{
}

void Consume(int v) { _amount -= v; }
int Available() const { return _amount; }

private:
int _amount;
};

struct Human {
Human(int breath);
};

Air air(9); // Create global air object
Human human(5); // Create global human object

Human::Human(int breath)
{
air.Consume(breath); // Depends on air
}
```

这里有两个数据结构，Air 和 Human。每当创建 Human 对象时，该对象就会消耗空气。因此，在 Human 的构造函数中会调用 air.Consume。当然，处理全局变量时无论如何都应该小心这一点，但有时这就是我们（不得不）编写的代码。

我首先要指出的是，Air 在声明中完全实现。它也可能是那种仅头文件的类型。现在，出于某种原因，Human 只声明了其构造函数，但实现是在类外的。想象它位于一个 cpp 文件中。

第二点是，在 A 和 B 中，每种数据类型都创建了两个对象。Air 对象最初包含足够供单个 Human 对象使用的空气。

现在的问题是，如果我们（例如在 main 中）检查 air.Available，返回的数字是多少？好吧，计算很简单，9 - 5 = 4。我们是否同意 4 是我们的预期？就所呈现的代码而言，这个预期是正确的。

现在，如果代码稍作更改，如清单 12.24 所示，会怎样？

```cpp
1 Human human(5);   B Create global human object
2 Air air(9);       A Create global air object
```

这里的区别在于，Human 对象在 Air 对象之前被创建。你仍然认为 air.Available 的结果是 4 吗？如果不是，结果是什么？

答案是 9。因为在构造 human 时，air 尚未被构造。这就是所谓的静态初始化问题。代码可能会运行一段时间，直到某次重构移动了这两个变量的位置。也许它们位于两个不同的翻译单元，而新的构建系统选择了不同的编译顺序。砰，我们的程序就毫无明显原因地开始表现不同了。

将 Air 的构造函数设为 constexpr 是解决这种情况的一种方法。清单 12.25 中所示的代码可以正常工作，无论 air 和 human 两个对象的声明顺序如何。

```cpp
struct Air {
constexpr Air(int amount)
: _amount(amount)
```

