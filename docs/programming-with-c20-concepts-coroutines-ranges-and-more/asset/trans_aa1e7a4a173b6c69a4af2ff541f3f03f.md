

嗯，第306页的清单12.6无法编译。Log必须是constexpr，但如果Log包含对printf的调用，这是不可能的。所以让我向你介绍std::is_constant_evaluated。这个新的类型特性告诉我们你或你的函数处于哪个求值上下文中。有了这个新工具，我们可以编写一个包装器或准备Log，如清单12.7所示，将非constexpr调用包装在检查上下文的if中。

```
template<typename... Args>
constexpr void Log(std::string_view fmt, const Args&... args)
{
    if(not std::is_constant_evaluated()) {
        printf(fmt.data(), args...);
    }
}
```

清单12.7中的代码现在允许我们在两种上下文中调用Log。在编译时Log什么也不做，在运行时该函数执行其常规日志工作。这个改变可能不大，但它允许更多函数成为constexpr，只要你能接受有些函数在编译时什么也不做的事实。

## 12.2.1 编译时和运行时的不同事项

借助第270页§10.2中第271页的清单10.3，我们已经讨论过字节交换。如第271页清单10.3所示的解决方案做了三件事：

- 允许将字符传递给ByteSwap以保持一致性。对它们什么都不发生；
- 在大端机器上什么都不做；
- ByteSwap是constexpr。

借助当时讨论过的特性，这是我们所能做到的最好的了，而且我认为泛型ReverseBytes非常棒，但我喜欢模板和lambda。实际上，尽管第271页清单10.3中的ByteSwap很出色，但该解决方案有一个缺陷：代码在运行时的性能可能不如直接使用htonl等函数。原因是编译器有用于字节交换的特殊内置函数。例如，LLVM提供__builtin_bswap32。手动实现这个内置函数存在编译器可能不再理解我们在做什么的风险。让我们在这里做得更好。htonl等函数在运行时一直足够好，所以为什么要移除它们？std::is_constant_evaluated正是为此而来。有了这个设施，我们可以为编译时和运行时调用不同的函数，如清单12.8所示。

```
template<std::integral T>
constexpr T ByteSwap(T value)
{
    if constexpr(std::endian::native == std::endian::big ||
        sizeof(value) == 1) {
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

清单12.8中的代码与第271页清单10.3中的代码略有不同。原因是，因为类型需要多次使用，函数模板比简化的函数模板更好。除此之外，唯一的改变是使用std::is_constant_evaluated来决定是否应使用ReverseBytes，或者htons及其家族。这样你可以确保始终获得最佳性能。

顺便说一句，在我的测试中，Clang和GCC都能够在-O1下将ReverseBytes优化为bswap指令。现代编译器非常出色。

## 12.2.2 `is_constant_evaluated` 是一个运行时值

虽然我可能已经向你介绍了`std::is_constant_evaluated`，但有一个重要的事情需要理解：这个函数根据某事是否在常量求值中生成值，但在编译时这总是为真。让我使用之前展示的Log实现来给你一个例子。某个聪明人可能会站出来说，为什么不使用`constexpr` if来求值`is_constant_evaluated`。这种方法在清单12.9中展示。

```
template<typename... Args>
constexpr void Log(std::string_view fmt, const Args&... args)
{
    if constexpr(not std::is_constant_evaluated()) {
        printf(fmt.data(), args...);
    }
}
```

编写这样的代码可能很诱人。但仔细想一想，你可能会意识到，在`始终`常量求值的上下文中询问求值是否为常量并不是正确的做法。在`constexpr` if中，`std::is_constant_evaluated`将始终返回`true`，因为该函数始终在编译时求值。由于这个`constexpr` if在编译时始终失败，`if`块内的代码甚至不会被编译，因此你永远看不到日志输出，甚至在运行时也看不到。

## 12.3 限制较少的`constexpr`函数要求

与之前的现代C++标准一样，C++20取消了对`constexpr`函数的几项限制，如第303页的表12.1所示。其中包括一些常见的候选项，例如在`constexpr`函数中使用内联汇编，以及允许try-catch块。所有这些仅在运行时路径中允许，因此在编译时实际上没有影响。

在`constexpr`函数中允许动态分配，我们面临着一项全新的能力，这为各种新应用打开了大门。

### 12.3.1 new / delete：编译时的动态分配

对constexpr潜在最大的变化是允许在这些函数中进行动态分配。不仅在运行时路径中，不，我们也可以在编译时使用它们！通常constexpr允许越来越多的语句，但仅限于运行时路径。在你过于兴奋之前，让我们看看这些动态分配是如何工作的。

规则是，在编译时分配的所有内存也必须在编译时释放。这对这类动态分配的使用方式是一个巨大的约束。理由是，在编译时分配的动态内存在运行时会到哪里去呢？一个答案是，编译时动态内存可以转换为栈上的内存。这样的对象则必须是不可变的，这样没有人能释放这块内存。虽然在标准化过程中讨论过这一点，但该方法被放弃了，相反，我们将从只能在两个世界中恰好一个中生存的分配开始。

以下动态分配元素在constexpr函数中是允许的：

- new表达式；
- delete表达式；
- 对std::allocator<T>::allocate实例的调用；
- 对std::allocator<T>::deallocate实例的调用；
- construct_at；
- destroy_at。

请注意，目前不允许使用定位new。你也不能在类中使用重载的new运算符。只允许使用全局new。

### 12.3.2 一个constexpr std::vector

在编译时使用动态分配的选项带来了全新的应用。在C++20中，这一解除的限制为我们带来了constexpr std::vector，以及constexpr std::string。两者都因为动态分配而成为可能。还有constexpr函数内的try-catch块。要完成所有这些技巧，std::is_constant_evaluated也是必需的。

## 12.4 利用新的编译时世界：绘制赛车游戏草图

现在我们已经看到了各种constexpr改进，让我们探索一下可以用它们做什么。为此，假设我们正在创建一个赛车游戏。嗯，只是一个草图。

```
struct Car { // Base class for all cars
    virtual ~Car() = default;
    virtual int speed() const = 0;
};

// Various concrete cars with individual speed
struct Mercedes : Car {
    int speed() const override { return 5; }
};
struct Toyota : Car {
    int speed() const override { return 6; }
};
struct Tesla : Car {
    int speed() const override { return 9; }
};

// A factory function to create a car
Car* CreateCar(int i)
{
    switch(i) {
    case 0: return new Mercedes{};
    case 1: return new Toyota{};
    case 2: return new Tesla{};
    }
    return nullptr;
}
```

我们赛车游戏中的所有汽车都从➊中的基类汽车派生。每个具体汽车都必须重写speed，这是基类Car中的一个纯虚函数。在➋中你

