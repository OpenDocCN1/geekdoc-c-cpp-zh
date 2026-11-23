

但是，你不应该将这些跟踪写入错误日志，原因有二。首先，写入持久存储速度很慢。即使在异步写入日志的系统上，记录那么多信息也会拖慢你的程序。其次，也是最重要的是，你放入跟踪中的大部分信息不适合最终用户查看。这只会让用户困惑，导致不必要的服务呼叫。话虽如此，在正确的情况下，跟踪是一种重要的调试技术，如下一节所述。

以下是你的程序应该记录的错误类型的一些具体准则：

- 无法恢复的错误，例如无法分配内存或系统调用意外失败。
- 管理员可以采取措施的错误，例如内存不足、数据文件格式不正确、无法写入磁盘或网络连接中断。
- 意外错误，例如你从未预料到会走的代码路径或值不符合预期的变量。请注意，你的代码应该“预期”用户会输入无效数据，并适当处理。意外错误会代表你程序中的一个 bug。
- 潜在的安全漏洞，例如从未授权地址尝试网络连接，或尝试过多网络连接（拒绝服务）。

此外，大多数 API 允许你指定日志级别或错误级别。你可以在比“错误”严重程度低的日志级别下记录非错误条件。例如，你可能不想记录应用程序中的重大状态更改，或程序的启动和关闭。你还可以考虑让用户在运行时调整程序的日志级别，以便他们可以自定义日志记录的数量。

## 调试跟踪

调试复杂问题时，公共错误消息通常不包含足够的信息。你通常需要完整的代码路径跟踪，或 bug 出现前的变量值。除了基本消息外，有时在调试跟踪中包含以下信息也很有帮助：

- 线程 ID，如果是多线程程序
- 生成跟踪的函数名称
- 包含生成跟踪的代码的源文件名称

你可以通过特殊的调试模式或环形缓冲区将此跟踪添加到你的程序中。这两种方法将在下一节中详细说明。

## 调试模式

添加调试跟踪的第一种技术是为你的程序提供调试模式。在调试模式下，程序将跟踪输出写入标准错误或文件，并在执行期间可能进行额外检查。有几种方法可以为你的程序添加调试模式。

## 编译时调试模式

你可以使用预处理器 #ifdef 选择性地将调试代码编译到你的程序中。这种方法的优点是你的调试代码不会编译到“发布”二进制文件中，因此不会增加其大小。缺点是无法在客户现场启用调试以进行测试或在发现 bug 后进行调试。

本节其余部分展示了一个带有编译时调试模式的简单程序示例。这个程序没有任何实际用途：它仅用于演示该技术。

要生成此程序的调试版本，应在定义符号 DEBUG_MODE 的情况下进行编译。你的编译器应该允许你在编译期间定义符号；有关详细信息，请查阅编译器的文档。例如，GCC 允许你通过命令行指定 -Dsymbol；而 Microsoft VC++ 允许你通过 Visual Studio IDE 指定符号，或者如果你使用 VC++ 命令行，则使用 /D symbol。

此示例使用 C++11 可变参数函数模板特性，该特性在第 20 章中讨论。它还使用由 C++ 标准定义的 __func__，这是一个函数局部预定义变量，定义类似于：

```
static const char __func__[] = "function-name";
```

如果你的编译器尚不支持此标准 __func__，则应查阅其文档。也许它支持 __FUNCTION__ 或类似的东西。

代码首先定义了一个带有静态公共 log() 方法的 Logger 类。仅在定义 DEBUG_MODE 符号时才定义此类。它还定义了一个辅助宏，以便轻松记录内容。在本程序中，记录内容应使用此宏，因为当未定义 DEBUG_MODE 时，它会自动删除所有日志记录代码。宏的具体工作原理将在代码后面说明。

每次调用 log() 时都会打开、刷新并关闭日志文件。这可能会稍微降低性能；但是，它确实保证了正确的日志记录，这一点更重要。

![](img/54b594caaf7430c479dc1b5dd490a4e6_962_0.png)

```
#ifdef DEBUG_MODE
class Logger
{
    public:
    template<typename... Args>
    static void log(const Args&... args)
    {
        ofstream ofs(msDebugFileName, ios_base::app);
        if (ofs.fail())
        {
            cerr << "Unable to open debug file! " << endl;
            return;
        }
        logHelper(ofs, args...);
        ofs << endl;
    }
protected:
template<typename T1>
static void logHelper(ofstream& ofs, const T1& t1)
{
    ofs << t1;
}
template<typename T1, typename... Tn>
static void logHelper(ofstream& ofs, const T1& t1, const Tn&... args)
{
    ofs << t1;
    logHelper(ofs, args...);
}

static const char* msDebugFileName;
const char* Logger::msDebugFileName = "debugfile.out";

#define log(...) Logger::log(__func__, " : ", __VA_ARGS__)
#else
#define log(...)
#endif

class ComplicatedClass
{
public:
    ComplicatedClass() {}
};

class UserCommand
{
public:
    UserCommand() {}
};

ostream& operator<<(ostream& ostr, const ComplicatedClass& src);
ostream& operator<<(ostream& ostr, const UserCommand& src);
UserCommand getNextCommand(ComplicatedClass* obj);
void processUserCommand(UserCommand& cmd);
void trickyFunction(ComplicatedClass* obj) throw(exception);

int main(int argc, char* argv[])
{
#ifdef DEBUG_MODE
    // Print the command-line arguments to the trace
    for (int i = 0; i < argc; i++) {
        log(argv[i]);
    }
#endif

    ComplicatedClass obj;
    trickyFunction(obj);
    // Rest of function not shown
    return 0;
}

ostream& operator<<(ostream& ostr, const ComplicatedClass& src)
{
    ostr << "ComplicatedClass";
    return ostr;
}

ostream& operator<<(ostream& ostr, const UserCommand& src)
{
    ostr << "UserCommand";
    return ostr;
}
UserCommand getNextCommand(ComplicatedClass* obj)
{
    UserCommand cmd;
    return cmd;
}
void processUserCommand(UserCommand& cmd)
{
    // details omitted for brevity
}
void trickyFunction(ComplicatedClass* obj) throw(exception)
{
    log("given argument: ", *obj);
    for (size_t i = 0; i < 100; ++i) {
        UserCommand cmd = getNextCommand(obj);
        log("retrieved cmd: ", i, ":", cmd);
        try {
            processUserCommand(cmd);
        } catch (const exception& e) {
            log("received exception from processUserCommand(): ", e.what());
            throw;
        }
    }
}
```

来自 CompileTimeDebugModeCTDebug.cpp 的代码片段

此实现使用以下宏：

```
#ifdef DEBUG_MODE
#define log(...) Logger::log(__func__, " : ", __VA_ARGS__)
#else
#define log(...)
#endif
```

在调试模式下，你代码中对 log() 的每次调用都将被替换为对 Logger::log() 方法的调用。该宏会自动将函数名 __func__ 作为第一个参数包含在传递给 Logger::log() 方法的参数中。

当未定义 DEBUG_MODE 符号时，log() 被定义为空，这基本上会删除你代码中所有 log() 调用。例如，请看以下行：

```
log("given argument: ", *obj);
```

如果定义了 DEBUG_MODE，该宏会将其替换为：

```
Logger::log(__func__, " : ", "given argument: ", *obj);
```

