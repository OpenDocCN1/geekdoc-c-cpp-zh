

```cpp
constexpr bool Fun(bool b)
{
    if(b) { throw int{42}; }

    return true;
}

static_assert(Fun(false)); // OK
static_assert(Fun(true));  // Note: Leads to compile error due to throw
```

清单 12.5 演示了一个包含 throw 的非常简单的函数。根据参数 b，Fun 要么抛出异常，要么不抛出。一旦函数抛出异常，编译时求值就会失败。

实际上，像清单 12.5 这样的情况有很多，而且一切都很好。对 constexpr 的各种放宽允许 constexpr 函数中包含越来越多的元素。但是，有时我们需要知道这种区别来做各种事情。

考虑清单 12.6，它展示了另一个 constexpr 函数。区别在于，这次 Fun 包含对函数 Log 的调用。请将此代码视为我们在第 169 页的清单 5.29 中看到的内容的非常松散的基础。在底层，Log 可能使用 std::format、printf 或 std::clog，其中并非全部在 C++20 中都是 constexpr。当然，在编译时打印或日志记录引发了值最终去向的问题。但是，如果我不关心编译时的日志输出，而是希望在运行时获得输出，该怎么办？就像清单 12.6 中那样？

```cpp
constexpr bool Fun()
{
    Log("%s\n", "hello");

    return true;
}
```

嗯，清单 12.6 无法编译。Log 必须是 constexpr，但如果 Log 包含对 printf 的调用，这是不可能的。那么，让我向您介绍 std::is_constant_evaluated。这个新的类型特性会告诉您您或您的函数处于哪种求值上下文中。有了这个新工具，我们可以编写一个包装器

1 有很大机会 std::format 将在 C++23 中成为 constexpr，参见 [5]

或者按照清单 12.7 所示准备 Log，在检查上下文的 if 中包装非 constexpr 调用。

```cpp
template<typename... Args>
constexpr void Log(std::string_view fmt, const Args&... args)
{
    if(not std::is_constant_evaluated()) {
        printf(fmt.data(), args...);
    }
}
```

清单 12.7 中的代码现在允许我们在两种上下文中调用 Log。在编译时，Log 不执行任何操作。在运行时，该函数执行其常规的日志记录工作。这个改动可能不大，但它允许更多函数成为 constexpr，只要您能接受有些函数在编译时不执行任何操作这一事实。

### 12.2.1 编译时与运行时的不同操作

我们已经在第 268 页的 §10.2 中，配合第 269 页的清单 10.3 讨论了字节交换。清单 10.3（第 269 页）中展示的解决方案做了三件事：

- 允许将 char 传递给 ByteSwap 以保持一致性。对它们不执行任何操作；
- 在大端机器上不执行任何操作；
- ByteSwap 是 constexpr。

当时我们讨论的功能，这就是我们所能做到的最好方案，而且我认为通用的 ReverseBytes 简直太棒了，但我喜欢模板和 lambda。实际上，尽管第 269 页清单 10.3 中的 ByteSwap 非常出色，但该解决方案有一个缺陷：代码在运行时的性能可能不如直接使用 htonl 等函数。原因是编译器针对字节交换有特殊的内置函数。例如，LLVM 提供 __builtin_bswap32。手动实现这个内置函数存在编译器可能不再理解我们在做什么的风险。让我们在这里做得更好。htonl 等函数在运行时一直足够好，所以为什么要移除它们呢？std::is_constant_evaluated 就派上用场了。有了这个设施，我们可以为编译时和运行时调用不同的函数，就像第 308 页的清单 12.8 所示。

```cpp
template<std::integral T>
constexpr T ByteSwap(T value)
{
    if constexpr(std::endian::native == std::endian::big ||
        (sizeof(value) == 1)) {
        return value;
    } else {
        if(std::is_constant_evaluated()) {
            return ReverseBytes(value);
        } else {
            if constexpr(std::same_as<T, uint64_t>) {
                return htonl(value >> 32) |
                    (static_cast<uint64_t>(htonl(value)) << 32);
            } else if constexpr(std::same_as<T, uint32_t>) {
                return htonl(value);
            } else if constexpr(std::same_as<T, uint16_t>) {
                return htons(value);
            }
        }
    }
}
```

清单 12.8 中的代码与第 269 页清单 10.3 中的代码略有不同。原因是由于类型需要多次使用，函数模板比简化的函数模板更好。除此之外，唯一的变化是使用 std::is_constant_evaluated 来决定是使用 ReverseBytes 还是 htons 及其相关函数。这样，您可以确保始终获得最佳性能。

顺便说一句，在我的测试中，Clang 和 GCC 都能够在 -O1 下将 ReverseBytes 优化为 bswap 指令。当今的编译器非常出色。

### 12.2.2 is_constant_evaluated 是运行时值

虽然我可能已经让您对 std::is_constant_evaluated 产生了兴趣，但有一点很重要需要理解：这个函数根据某事是否在编译时求值来生成值，但在编译时这始终为真。让我用之前展示的 Log 实现来举个例子。

聪明的人可能会站出来说，为什么不使用 constexpr if 来求值 is_constant_evaluated。这种方法在清单 12.9 中展示。

```cpp
template<typename... Args>
constexpr void Log(std::string_view fmt, const Args&... args)
{
    if constexpr(not std::is_constant_evaluated()) {
        print(fmt.data(), args...);
    }
}
```

编写这样的代码可能很诱人。但仔细想想，您可能会意识到，在始终处于编译时求值上下文中询问求值是否为编译时，并不是正确的做法。在 constexpr if 中，std::is_constant_evaluated 始终返回 true，因为该函数始终在编译时求值。由于这个 constexpr if 在编译时始终失败，if 块中的代码甚至不会被编译，因此您永远看不到日志输出，甚至在运行时也看不到。

## 12.3 constexpr 函数要求的限制放宽

与之前的现代 C++ 标准一样，C++20 放宽了对 constexpr 函数的几项限制，如第 303 页的表 12.1 所示。其中包括一些常见的候选项，例如 constexpr 函数中的内联汇编，以及允许 try-catch 块。所有这些仅在运行时路径中允许，因此在编译时实际上没有影响。

允许 constexpr 函数中进行动态分配，我们面临着一种全新的能力，这为各种新应用打开了大门。

### 12.3.1 new / delete：编译时动态分配

可能，对 constexpr 最重大的变化是允许在这些函数中进行动态分配。不仅限于运行时路径，不，我们还可以在编译时使用它们！通常，constexpr 允许越来越多的语句，但仅限于运行时路径。在您过于兴奋之前，让我们看看这些动态分配是如何工作的。

规则是，编译时分配的所有内存也必须在编译时释放。这对这种动态分配的使用方式是一个重大约束。理由是，编译时分配的动态内存在运行时会去哪里？一个答案是，编译时动态内存可以转换为栈上的内存。这样的对象必须是不可变的，这样没有人可以释放此内存。虽然在标准化过程中讨论过这一点，但这种方法被放弃了。相反，我们将从只能在两个世界中恰好一个中生存的分配开始。

在 constexpr 函数中允许以下动态分配元素：

- new 表达式；
- delete 表达式；
- 对 `std::allocator<T>::allocate` 实例的调用；
- 对 `std::allocator<T>::deallocate` 实例的调用；
- `construct_at`；
- `destroy_at`。

请注意，目前不允许使用定位 new。您也不能在类中使用重载的 new 运算符。只允许使用全局 new。

### 12.3.2 constexpr std::vector

允许在编译时使用动态分配带来了全新的应用。在 C++20 中，这一放宽的限制为我们带来了 `constexpr std::vector` 和 `constexpr std::string`。两者都因动态分配而成为可能。但也因为 constexpr 函数内的 try-catch 块。要实现所有这些技巧，`std::is_constant_evaluated` 也是必需的。

