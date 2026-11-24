

发生错误的函数名和行号。那些不得不实现过此类日志函数的人都知道，获取这些额外信息（如行号等）需要一个技巧。

## 10.5.1 编写自定义 assert 函数

假设我们即将编写一个自定义 Assert 函数。这个 assert 应该显示触发 assert 时的函数名和行号，以及一条留下线索说明出了什么问题的消息。Assert 还有一个条件，即只有当该条件不为真时，才会发送 assert 消息。下面是一个可能的实现。

```cpp
// Assert function taking function, line, condition, and message
void Assert(bool condition,
            std::string_view msg,
            std::string_view function,
            int line)
{
    if(not condition) {
        std::clog << function << ':'
                << line << ' '  // followed by function and line
               << ": " << msg  // and the message
               << '\n';
    }
}
```

这个实现能完成任务。从易用性角度来看，代码并不理想。用户每次使用时都必须重复输入静态信息，例如函数名和行号。我们可以通过预定义的编译器宏 __FUNCTION__ 和 __LINE__ 获取这些信息。这些信息在每次调用 assert 时都需要重复。该实现还存在意外提供错误信息的风险。例如，可能会将硬编码的当前行号传递给 Assert。重构后，这会导致指向错误的位置。当我们查看 STL 和 C 标准库提供的 assert 时，这里并没有这两个参数。原因是 assert 是一个宏，它会为我们添加这些信息。我们可以为自己的 Assert 重建此功能：

```cpp
// Macro wrapper to call Assert
#define ASSERT(condition, msg)
Assert(condition,
       msg,
       __FUNCTION__,
       __LINE__)
```

此处需要宏的原因是，宏是我们能够使用 __FUNCTION__ 和 __LINE__ 来获取调用者值的唯一方式。宏在编译器看到源代码之前，就会被预处理器替换。经过这一预处理步骤后，ASSERT 宏会被替换为对 Assert 的调用，就像我们直接编写的那样。这是一种非常有用的技术。然而，这种技术也带来了一些缺点。例如，用户必须了解 ASSERT 宏。他们仍可能无意中使用 Assert 函数。宏不是类型安全的，因此可能出现各种难以检测的错误。STL 的 assert 宏利用了宏会被预处理的事实。如果未定义 NDEBUG，STL assert 可以在编译时被禁用。这样一来，整个表达式就会消失。如果你希望在发布模式下移除 assert 语句，这非常好。然而，在测试运行后移除代码并不总是可接受的。例如，移除会改变软件的时序。在某些项目中，assert 会永久保留，以确保时序保持不变，并且潜在的 bug 导致一致的行为。在这种情况下，宏消失的好处就变成了零。我们真正想要的只是 Assert 函数，但能自动插入函数名和行号。

使用默认参数似乎可以解决自动插入函数名和行号参数的问题。但这种方法有两个障碍。首先，__FUNCTION__ 仅在函数上下文中有效，不能作为默认参数。其次，将 __LINE__ 作为函数签名中的默认参数，会使用函数的定义行号，而不是调用函数的行号。因此，这种方法是死胡同。这就是为什么我们多年来不得不使用宏方法的原因。

## 10.5.2 使用 C++20 编写自定义 assert 函数

现在我们有了 C++20，它带来了一个新的头文件 <source_location>，定义了一个同名类型。

```cpp
// Assert function taking condition, message, and source location
void Assert(bool condition,
            std::string_view msg,
            std::source_location location =
                // current() is special
                std::source_location::current())
{
    if(not condition) {
        std::clog << location.function_name() << ":"
                  << location.line() << ": " << msg << '\n';
    }
}

void Use()
{
    // A call to Assert with information of Use
    Assert(1 != 2, "Not met");
}
```

乍一看，我们可以看到，在 C++20 中，不再需要用两个参数传递 __FUNCTION__ 和 __LINE__，而是可以使用 source_location，它同时提供这两者的信息。我们可以默认构造一个空的 source_location 对象，也可以使用构造方法 current()。这种方法在 C++ 世界中非常特殊，是首屈一指的。std::source_location::current 完成了我们以前需要宏才能做到的事情。这个函数从调用者处获取信息！假设我们像清单 10.13 所示那样为 Use 调用 Assert。location 携带的信息是函数名 Use 以及在 Use 中调用 Assert 的行号。这个新元素使我们能够在不使用宏的情况下构建 Assert 函数。额外的好处是，这样的 Assert 是类型安全的，并且信息包含在单个对象中。除了函数名和行号，source_location 还提供文件名。第 281 页的表 10.1 显示了所有成员及其与宏的关系。

### 表 10.1：std::source_location 的成员函数

| 方法 | 功能 | 宏 |
|---|---|---|
| current() | 一个静态成员，使用调用处的信息创建一个新的 source_location 对象。 | N/A |
| column() a | 创建对象时的列号。 | N/A |
| file_name() | 创建对象时的文件名。 | __FILE_NAME__ |
| function_name() | 创建对象时的函数名。 | __FUNCTION__ |
| line() | 创建对象时的行号。 | __LINE__ |

a 这是一个实现定义的值，无论实际列号如何，都可以是零 (0)。

## 10.5.3 使用 C++20 编写自定义日志函数

每当需要文件和行号信息时，std::source_location 都是一个绝佳工具，就像我们在上一节中看到的那样。我们如何在自定义日志函数中使用 std::source_location？目标与之前相同。我们希望在不需要宏的情况下编写这个日志函数。C++20 之前的尝试可能如下所示：

```cpp
void Log(LogLevel level,
         std::string_view functionName,
         int line,
         std::string_view fmt,
         const auto&... args)
{
    std::clog << std::format("{0}:{1}:{2} ",
                             static_cast<unsigned int>(level),
                             functionName,
                             line)
    << std::vformat(fmt, std::make_format_args(args...))
    << '\n';
}

B Macro wrapper to call Log
#define LOG(level, fmt, ...)
Log(level, __FUNCTION__, __LINE__, fmt, __VA_ARGS__)
```

我们可以看到，Log 接受日志级别以及以函数名和行号形式的源信息。这些参数后面跟着格式字符串和格式参数。std::format 用于格式化输出，std::clog 用于管理输出。我们与之前的 Assert 处于相同的情况：需要宏来获取源信息，或者用户必须手动填写这些信息。然而，这次我们看到的是一种略有不同的模式。请看一个可能的实现：

```cpp
A Log function taking function, line, and variadic arguments
void Log(LogLevel level,
         std::source_location location,
         std::string_view fmt,
         const auto&... args)
{
    std::clog << std::format("{}:{}:{} : ", static_cast<unsigned int>(level),
                             location.function_name(),
                             location.line())
    << std::vformat(fmt, std::make_format_args(args...))
    << '\n';
}

B Macro wrapper to call Log
#define LOG(level, fmt, ...)
Log(level, std::source_location::current(), fmt, __VA_ARGS__)
```

与 Assert 的区别在于，Log 期望可变数量的参数。因此，我们不能将 std::source_location 放在最后一个参数位置，并且

