

使用 __func__，这是一个由 C++ 标准预定义的变量，包含当前函数的名称。

```cpp
#define LOG(...) Logger::log(__func__, "()", "", __VA_ARGS__)
```

此宏将代码中对 LOG() 的每次调用替换为对 Logger::log() 的调用。该宏会自动将函数名作为第一个参数包含在传递给 Logger::log() 的调用中。例如，假设您按如下方式调用该宏：

```cpp
LOG("The value is: ", value);
```

LOG() 宏将此替换为以下内容：

```cpp
Logger::log(__func__, "()", "", "The value is: ", value);
```

启动时调试模式需要解析命令行参数，以确定是否应启用调试模式。不幸的是，C++ 中没有用于解析命令行参数的标准功能。此程序使用一个简单的 isDebugSet() 函数来检查所有命令行参数中的调试标志，但解析所有命令行参数的函数需要更复杂。

```cpp
bool isDebugSet(int argc, char** argv) {
    auto parameters = {views::counted(argv, argc)};
    return ranges::contains(parameters, string_view { "-d" });
}
```

本示例中使用了一些任意测试代码来演练调试模式。定义了两个类，ComplicatedClass 和 UserCommand。两个类都定义了 operator<< 以将其实例写入流。Logger 类使用此运算符将对象转储到日志文件。

```cpp
class ComplicatedClass { /* ... */ };
ostream& operator<<(ostream& outStream, const ComplicatedClass& src)
{
    outStream << "ComplicatedClass";
    return outStream;
}
```

```cpp
class UserCommand { /* ... */ };
ostream& operator<<(ostream& outStream, const UserCommand& src)
{
    outStream << "UserCommand";
    return outStream;
}
```

以下是带有多个日志调用的测试代码：

```cpp
UserCommand getNextCommand(ComplicatedClass* obj)
{
    UserCommand cmd;
    return cmd;
}
```

```cpp
void processUserCommand(const UserCommand& cmd)
{
  // Details omitted for brevity.
}
```

```cpp
void trickyFunction(ComplicatedClass* obj)
{
  LOG("given argument: ", *obj);
  for (size_t i { 0 }; i < 100; ++i) {
    UserCommand cmd { getNextCommand(obj) };
    LOG("retrieved cmd # ", i, ": ", cmd);
  }
  try {
    processUserCommand(cmd);
  } catch (const exception& e) {
    LOG("exception from processUserCommand: ", e.what());
  }
}
```

```cpp
int main(int argc, char** argv)
{
  Logger::enableLogging(isDebugSet(argc, argv));
  if (Logger::isLoggingEnabled()) {
    // Print the command-line arguments to the trace.
    for (size_t i { 0 }; i < argc; ++i) {
      LOG("Argument: ", argv[i]);
    }
  }
  ComplicatedClass obj;
  trickyFunction(&obj);
  // Rest of the function not shown.
}
```

运行此应用程序有两种方式：

- STDebug
- STDebug -d

仅在命令行中指定 -d 参数时才会激活调试模式。

> 警告：C++ 中的宏应尽可能避免使用，因为它们可能难以调试。但是，对于日志记录目的，使用简单的宏是可以接受的，并且它使使用日志代码更加容易。即便如此，借助第 14 章中讨论的 std::source_location，可以修改示例以避免使用宏。这是本章末尾练习的主题之一。

## 编译时调试模式

与其通过命令行参数启用或禁用调试模式，不如也可以使用 `DEBUG_MODE` 等预处理器符号和 `#ifdef` 来有选择地将调试代码编译到程序中。要生成此程序的调试版本，需要在定义了符号 `DEBUG_MODE` 的情况下对其进行编译。编译器允许您在编译期间定义符号；有关详细信息，请查阅编译器文档。例如，GCC 允许您通过命令行指定 `-Ddebug`。Microsoft Visual C++ 允许您通过 Visual Studio IDE 指定符号，或者如果您使用 Visual C++ 命令行工具，则可以指定 `/D symbol`。与其使用自定义的 `DEBUG_MODE` 符号，您也可以使用 `NDEBUG` 符号，该符号由编译器为发布版本定义，而不为调试版本定义。

此技术的优点是调试代码不会编译到“发布”二进制文件中，因此不会增加其大小。缺点是无法在客户现场启用调试以进行测试或在发现 bug 后进行调试。

可下载源代码存档中的 CTDebug.cpp 给出了一个示例实现。关于此实现的一个重要说明是，它包含了 `LOG()` 宏的以下定义：

```cpp
#ifdef DEBUG_MODE
#define LOG(...) Logger::log(__func__, "() : ", __VA_ARGS__)
#else
#define LOG(...) (void)0
#endif
```

也就是说，如果未定义 `DEBUG_MODE`，则所有对 `LOG()` 的调用都将替换为空，称为 _空操作_。

> 警告。请小心不要将任何必须为正确程序运行而执行的代码放在 `LOG()` 调用中。例如，以下代码行可能会引起麻烦：
> LOG("Result: ", calculateResult());
> 如果未定义 `DEBUG_MODE`，预处理器会将所有 `LOG()` 调用替换为空操作，这意味着对 `calculateResult()` 的调用也会被删除！

如果未定义 `DEBUG_MODE`，则会删除日志代码，这可能意味着某些变量可能未被使用，从而触发编译器警告。使用 `[[maybe_unused]]` 属性（参见第 1 章，“C++ 和标准库速成课程”）可避免此类警告。例如：

```cpp
int main([[maybe_unused]] int argc, [[maybe_unused]] char** argv)
{
    #ifdef DEBUG_MODE
    // Print the command-line arguments to the trace.
    for (size_t i { 0 }; i < argc; ++i) { LOG("Argument: ", argv[i]); }
    #endif

    ComplicatedClass obj;
    trickyFunction(obj);
} // Rest of the function not shown.
```

## 运行时调试模式

提供调试模式最灵活的方式是允许在运行时启用或禁用它。提供此功能的一种方法是提供一个异步接口，用于实时控制调试模式。此接口可以是向应用程序发起进程间调用的异步命令（例如，使用套接字、信号或远程过程调用）。此接口也可以采用用户界面中菜单命令的形式。C++ 没有提供执行进程间通信或实现用户界面的标准方式，因此未展示此技术的示例。

## 环形缓冲区

调试模式对于调试可重现的问题和运行测试很有用。但是，bug 通常在程序以非调试模式运行时出现，而当您或客户启用调试模式时，为时已晚，无法获取有关 bug 的任何信息。解决此问题的一个方法是始终在程序中启用跟踪。调试程序时通常只需要最近的跟踪，因此应在程序执行的任何时间点仅存储最近的跟踪。实现此目的的一种方法是通过谨慎使用日志文件轮换。

但是，出于性能原因，最好不要将这些跟踪持续记录到磁盘。相反，应将它们存储在内存中，并在需要时提供一种机制，将所有跟踪消息转储到标准错误或日志文件。

一种常见的技术是使用环形缓冲区（或循环缓冲区）来存储固定数量的消息，或存储固定内存量中的消息。当缓冲区填满时，它会从缓冲区开头重新开始写入消息，覆盖较旧的消息。此循环可以无限重复。以下部分提供了环形缓冲区的实现，并展示了如何在程序中使用它。

## 环形缓冲区接口

以下 RingBuffer 类提供了一个用于存储消息的简单环形缓冲区。客户端在构造函数中指定条目数，并使用 addEntry() 成员函数添加消息。一旦条目数超过允许的数量，新条目就会覆盖缓冲区中最旧的条目。该类还提供在将条目添加到缓冲区时将其输出到流的选项。客户端可以在构造函数中指定输出流，并可以使用 setOutput() 成员函数将其重置。最后，operator<< 将整个缓冲区流式传输到输出流。此实现使用了第 26 章中讨论的可变模板成员函数。

```cpp
export class RingBuffer final
{
    public:
    // Constructs a ring buffer with space for numEntries.
    // Entries are written to *outStream as they are queued (optional).
    explicit RingBuffer(std::size_t numEntries = DefaultNumEntries,
                        std::ostream* outStream = nullptr);
}
```

