

一个自定义删除器，通过调用 freeHostHandle() 自动释放检索到的 HostHandle。有关将自定义删除器与 unique_ptr 一起使用的讨论，请参见第 7 章“内存管理”。以下是代码：

```cpp
export class HostRecord final
{
    public:
    // Looks up the host record for the given host.
    explicit HostRecord(const std::string& host)
    {
        m_hostHandle { lookupHostByName(host.c_str()), freeHostHandle }
    }
    // Returns the underlying handle.
    HostHandle* get() const noexcept { return m_hostHandle.get(); }
    private:
    std::unique_ptr<HostHandle, decltype(&freeHostHandle)> m_hostHandle;
};
```

接下来，实现了一个使用 HostRecord 类的 WebHost 类。WebHost 类创建到给定主机的连接并支持检索网页。它也是一个 RAII 类。当 WebHost 对象被销毁时，它会自动关闭到主机的连接。getPage() 成员函数调用 retrieveWebPage() 并立即将结果存储在带有自定义删除器 freeWebPage() 的 unique_ptr 中。以下是代码：

```cpp
export class WebHost final
{
    public:
    // Connects to the given host.
    explicit WebHost(const std::string& host);
    // Obtains the given page from this host.
    std::string getPage(const std::string& page);
    private:
    std::unique_ptr<Connection, decltype(&closeConnection)> m_connection
    { nullptr, closeConnection };
};
WebHost::WebHost(const std::string& host)
{
    HostRecord hostRecord { host };
    if (hostRecord.get())
    {
        m_connection = { connectToHost(hostRecord.get()), closeConnection };
    }
}
std::string WebHost::getPage(const std::string& page)
{
    std::string resultAsString;
    if (m_connection)
    {
        std::unique_ptr<char[], decltype(&freeWebPage)> result {
        retrieveWebPage(m_connection.get(), page.c_str()),
        freeWebPage };
        resultAsString = result.get();
    }
    return resultAsString;
}
```

WebHost 类有效地封装了主机的行为，并提供有用的功能，而无需不必要的调用和数据结构。WebHost 类的实现大量使用 networklib 库，而不向用户暴露其任何工作原理。WebHost 的构造函数为指定主机使用一个 HostRecord RAII 对象。生成的 HostRecord 用于设置到主机的连接，该连接存储在 m_connection 数据成员中以供后续使用。HostRecord RAII 对象在构造函数结束时自动销毁。WebHost 析构函数销毁 m_connection，从而关闭连接。getPage() 成员函数使用 retrieveWebPage() 检索网页，将其转换为 std::string，使用 freeWebPage() 释放内存，并将检索到的页面作为 std::string 返回。

WebHost 类为客户端程序员简化了常见情况。以下是一个示例：

```cpp
WebHost myHost ( "www.example.com" );
string result { myHost.getPage( "/index.html" ) };
print( "The result is \n" << result );
```

> **注意** 精通网络的读者可能会注意到，无限期地保持与主机的连接被视为不良做法，且不符合 HTTP 规范。在生产质量的代码中，你不应该这样做。但是，对于这个示例，我选择了优雅而非礼仪。

如你所见，WebHost 类为 C 风格库提供了一个面向对象的封装。通过提供抽象，你可以更改底层实现而不影响客户端代码，并且可以提供额外功能。这些功能可以包括连接引用计数、在特定时间后自动关闭连接以遵守 HTTP 规范、在下一次 getPage() 调用时自动重新打开连接，等等。

你将在本章末尾的一个练习中进一步探索编写封装。

## 与 C 代码链接

前面的示例假设你拥有可用的原始 C 代码。该示例利用了大多数 C 代码可以用 C++ 编译器成功编译的事实。如果你只有编译后的 C 代码，也许以库的形式存在，你仍然可以在 C++ 程序中使用它，但需要采取一些额外步骤。

在开始在 C++ 程序中使用编译后的 C 代码之前，你首先需要了解一个称为名称修饰的概念。为了实现函数重载，复杂的 C++ 命名空间会被“扁平化”。例如，如果你有一个 C++ 程序，编写以下代码是合法的：

```cpp
void myFunc( double );
void myFunc( int );
void myFunc( int , int );
```

然而，这意味着链接器会看到几个不同的函数，都叫做 `myFunc`，而不知道你想调用哪一个。因此，所有 C++ 编译器都会执行一个称为 *名称修饰* 的操作，其逻辑等效于生成以下名称：

```
myFunc_double
myFunc_int
myFunc_int_int
```

为了避免与你可能定义的其他名称冲突，编译器可能会生成作为标识符保留的名称，例如，以双下划线开头的名称或以下划线后跟大写字母开头的名称。或者，一些编译器生成的名称包含对链接器合法但对 C++ 源代码不合法的字符。例如，Microsoft VC++ 生成的名称如下：

```
?myFunc@@YAXXM@Z
?myFunc@@YAXXH@Z
?myFunc@@YAXXHH@Z
```

这种编码很复杂，并且通常特定于供应商。C++ 标准没有指定在给定平台上应如何实现函数重载，因此名称修饰算法没有标准。

在 C 中，不支持函数重载（编译器会对重复定义报错）。因此，C 编译器生成的名称非常简单，例如 `_myFunc`。

现在，如果你用 C++ 编译器编译一个简单的程序，即使 `myFunc` 名称只有一个实例，它仍然会生成链接到修饰名称的请求。但是，当你与 C 库链接时，它找不到所需的修饰名称，链接器会报错。因此，有必要告诉 C++ 编译器不要对该名称进行修饰。这可以通过在头文件中（以指示客户端代码创建与 C 兼容的名称）以及，如果你的库源代码是 C++，在定义位置（以指示库代码生成与 C 兼容的名称）同时使用 `extern "C"` 限定符来完成。

`extern "C"` 的语法如下：

```
extern "C" declaration1();
extern "C" declaration2();
```

或者：

```
extern "C" {
    declaration1();
    declaration2();
}
```

C++ 标准规定可以使用任何语言规范，因此原则上，编译器可能支持以下内容：

```
extern "C" void myFunc(int i);
extern "Fortran" Matrix matrixInvert(Matrix* M);
extern "Pascal" void someLegacySubroutine(int n);
extern "Ada" bool aimMissileDefense(double angle);
```

在实践中，许多编译器仅支持 "C"。每个编译器供应商会告知你它们支持哪些语言标识符。

例如，以下代码将 `cFunction()` 的函数原型指定为外部 C 函数：

```
extern "C" {
    void cFunction(int i);
}

int main()
{
    cFunction(8); // Calls the C function.
}
```

`cFunction()` 的实际定义在链接阶段附加的编译二进制文件中提供。`extern` 关键字告知编译器链接的代码是用 C 编译的。

使用 `extern` 的更常见模式是在头文件级别。例如，如果你使用的是用 C 编写的图形库，它可能附带了一个 .lib 文件供你包含。这个头文件的作者应该根据它是为 C 还是 C++ 编译而对其进行条件编译。如果你在为 C++ 编译，C++ 编译器会预定义符号 `__cplusplus`。C 编译不会定义该符号。可以使用此符号按以下方式对头文件进行条件编译：

```
#ifdef __cplusplus
    extern "C" {
#endif

drawCircle();
drawSquare();

#ifdef __cplusplus
    } // matches extern "C"
#endif
```

这意味着 `drawCircle()` 和 `drawSquare()` 是由 C 编译器编译的库中的函数。使用此技术，同一个头文件可以同时用于 C 和 C++ 客户端。

无论你是在 C++ 程序中包含 C 代码，还是与编译后的 C 库链接，请记住，尽管 C++ 几乎是 C 的超集，但它们是具有不同设计目标的不同语言。将 C 代码调整为在 C++ 中工作很常见，但在过程式 C 代码周围提供面向对象的 C++ 封装通常要好得多。

## 从 C# 调用 C++ 代码

尽管这是一本 C++ 书，但我不会假装不存在其他语言。一个例子是 C#。通过使用 C# 的 Interop 服务，在 C# 应用程序中调用 C++ 代码非常容易。一个示例场景可能是，你在 C# 中开发应用程序的某些部分（例如图形用户界面），但使用 C++ 实现某些性能关键或计算开销大的组件。为了使 Interop 工作，你需要用 C++ 编写一个可以从 C# 调用的库。在 Windows 上，该库将是一个 .dll 文件。以下 C++ 示例定义了一个编译到库中的 `functionInDLL()` 函数。该函数接受一个 Unicode 字符串并返回一个整数。实现将接收到的字符串写入控制台，并向调用者返回值 42：

```
import std;
using namespace std;
```

