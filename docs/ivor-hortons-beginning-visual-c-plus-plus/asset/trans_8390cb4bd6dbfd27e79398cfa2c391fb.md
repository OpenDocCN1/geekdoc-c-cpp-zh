
并以以下内容结束：

```
...
(137) normal block at 0x000335F0, 8 bytes long.
 Data: <Dickens> 44 69 63 6B 65 6E 73 00
(136) normal block at 0x000335B8, 8 bytes long.
 Data: <Charles> 43 68 61 72 6C 65 73 00
(115) normal block at 0x000334C8, 12 bytes long.
 Data: <Invariants> 49 6E 76 61 72 69 61 6E 74 73 72 6E
(133) normal block at 0x0029FEC8, 7 bytes long.
 Data: <Horton> 48 68 74 72 6F 6E E0 00
(132) normal block at 0x000314B8, 5 bytes long.
 Data: <Ivtor > 49 76 74 6F 72 20
Object dump complete.
```

报告留在自由存储区中的对象，按最近分配的优先，最早分配的排在最后。从输出中很明显，Name 类正在为其数据成员分配内存，但从未释放。输出中最后三个对象对应 main() 中分配的 pName 数组，以及 myName 对象的数据成员。完整名称的内存块是在 main() 中分配的，它们也被丢弃在内存中。我们的类存在的问题是，我们忘记了关于动态分配内存的类的基本规则；这类类应始终定义析构函数、拷贝构造函数和赋值运算符。该类应声明为：

```
class Name
{
public:
    Name(); // Default constructor
    Name(const char* pFirst, const char* pSecond); // Constructor
    Name(const Name& rName); // Copy constructor

    ~Name(); // Destructor

    char* getName(char* pName) const; // Get the complete name
    size_t getNameLength() const; // Get the complete name length

    // Comparison operators for names
    bool operator<(const Name& name) const;
    bool operator==(const Name& name) const;
    bool operator>(const Name& name) const;

    Name& operator=(const Name& rName); // Assignment operator

private:
    char* pFirstname;
    char* pSurname;
};
```

你可以这样定义拷贝构造函数：

```
Name::Name(const Name& rName)
{
    pFirstname = new char[strlen(rName.pFirstname)+1];// Allocate space for 1st name
    strcpy(pFirstname, rName.pFirstname);       // and copy it.
    pSurname = new char[strlen(rName.pSurname)+1]; // Same for the surname...
    strcpy(pSurname, rName.pSurname);
}
```

析构函数只需释放两个数据成员的内存：

```
Name::~Name()
{
    delete[] pFirstname;
    delete[] pSurname;
}
```

在赋值运算符中，你必须像往常一样处理左侧和右侧相同的情况：

```
Name& Name::operator=(const Name& rName)
{
    if (this == &rName)       // If lhs equals rhs
        return *this;         // just return the object

    delete[] pFirstname;
    pFirstname = new char[strlen(rName.pFirstname)+1]; // Allocate space for 1st name
    strcpy(pFirstname, rName.pFirstname);              // and copy it.
    delete[] pSurname;
    pSurname = new char[strlen(rName.pSurname)+1];     // Same for the surname...
    strcpy(pSurname, rName.pSurname);
    return *this;
}
```

你还应该让默认构造函数正常工作。如果默认构造函数不在自由存储区分配内存，那么析构函数可能会错误地尝试删除未在自由存储区分配的内存。你需要将其修改为：

```
Name::Name()
{
#ifdef CONSTRUCTOR_TRACE
    // Trace constructor calls
    cout << "\nDefault Name constructor called.";
#endif

    // Allocate array of 1 for empty strings
    pFirstname = new char[1];
    pSurname = new char[1];

    pFirstname[0] = pSurname[0] = '\0';      // Store null character
}
```

如果你在 main() 中添加语句来删除在那里动态分配的内存，程序应该可以运行而不会出现任何与内存泄漏相关的消息。在 main() 中，你需要在由 j 控制的内层循环末尾添加以下语句：

```
delete[] jName;
```

你还需要在由 i 控制的外层循环末尾添加以下语句：

```
delete[] iName;
```

最后，你仍然需要在 main() 的循环之后释放 pName 的内存：

```
delete[] pName;
```

## 调试 C++/CLI 程序

使用 C++/CLI 编程，生活会更简单。面向 CLR 编写的程序不会出现指针损坏或内存泄漏等复杂问题，因此与原生 C++ 相比，调试问题大大减少。你在 CLR 程序中设置断点和跟踪点的方式，与原生 C++ 代码完全相同。有一个特定选项适用于 C++/CLI 代码，用于防止调试器逐过程进入库代码。如果你选择“工具”➤“选项”菜单项，将显示一个对话框；如果你选择“调试/常规”选项集，对话框如图 11-17 所示。

![](img/285328c3dc38864544b261ce1963585c_834_0.png)

图 11-17

选中图 11-17 中突出显示的选项，可确保调试器仅逐过程执行你的源语句，并正常执行库代码。

## 使用 Debug 和 Trace 类

System::Diagnostics 命名空间中的 Debug 和 Trace 类用于跟踪程序执行以进行调试。Debug 和 Trace 类提供的功能相同；它们之间的区别在于，Trace 函数会编译到发布版本中，而 Debug 函数不会。因此，在调试代码时可以使用 Debug 类函数，而在发布版本的代码中需要获取跟踪信息（用于性能监控或诊断及维护目的）时，则使用 Trace 类函数。你还可以控制编译是否在程序中包含跟踪代码。

由于 Debug 和 Trace 类中的函数和其他成员相同，我将仅以 Debug 类为例来描述其功能。

## 生成输出

你可以使用 Debug::WriteLine() 和 Debug::Write() 函数将消息写入输出目标；这两个函数的区别在于，WriteLine() 函数在输出后写入换行符，而 Write() 函数不写入。它们都有四个重载版本；我将以 Write() 函数为例，但 WriteLine() 版本具有相同的参数列表：

| 函数 | 说明 |
|---|---|
| Debug::Write( String^ message) | 将消息写入输出目标。 |
| Debug::Write( String^ message, String^ category) | 将类别和消息写入输出目标。类别名称用于组织输出。 |
| Debug::Write( Object^ value) | 将 value->ToString() 返回的字符串写入输出目标。 |
| Debug::Write( Object^ value, String^ category) | 将类别和 value->ToString() 返回的字符串写入输出目标。 |

WriteIf() 和 WriteLineIf() 是 Debug 类中 Write() 和 WriteLine() 函数的条件版本：

| 函数 | 说明 |
|---|---|
| Debug::WriteIf( bool condition, String^ message) | 如果 condition 为 true，则将消息写入输出目标；否则不产生输出。 |
| Debug::WriteIf( bool condition, String^ message, String^ category) | 如果 condition 为 true，则将类别和消息写入输出目标；否则不产生输出。 |
| Debug::WriteIf( bool condition, Object^ value) | 如果 condition 为 true，则将 value->ToString() 返回的字符串写入输出目标；否则不产生输出。 |
| Debug::WriteLineIf( bool condition, Object^ value, String^ category) | 如果 condition 为 true，则将类别和 value->ToString() 返回的字符串写入输出目标；否则不产生输出。 |

如你所见，WriteIf() 和 WriteLineIf() 函数在参数列表开头有一个额外的 bool 类型参数，对应于相应的 Write() 或 WriteLine() 函数，该参数的值决定是否发生输出。

你还可以使用 Debug::Print() 函数写入输出，该函数有两个重载版本：

| 函数 | 说明 |
|---|---|
| Print( String^ message) | 将消息写入输出目标，后跟一个换行符。 |
| Print( String^ format, ...array<Object^>^ args) | 其工作方式与 Console::WriteLine() 函数的格式化输出相同。格式字符串决定了其后的参数在输出中的呈现方式。 |

## 设置输出目标

默认情况下，输出消息会发送到 IDE 的“输出”窗口，但你可以通过使用侦听器来更改这一点。侦听器是一个对象，用于将调试和跟踪输出定向到一个或多个目标。以下是如何创建侦听器并将调试输出定向到标准输出流：

```
TextWriterTraceListener^ listener = gcnew TextWriterTraceListener( Console::Out);
Debug::Listeners->Add(listener);
```

第一条语句创建一个 TextWriterTraceListener 对象，将输出定向到标准输出流，该流由 Console 类的静态属性 Out 返回。（Console 类的 In 和 Error 属性分别返回标准输入流和标准错误流。）Debug 类的 Listeners 属性返回调试输出的侦听器集合，因此该语句将侦听器对象添加到该集合中。
