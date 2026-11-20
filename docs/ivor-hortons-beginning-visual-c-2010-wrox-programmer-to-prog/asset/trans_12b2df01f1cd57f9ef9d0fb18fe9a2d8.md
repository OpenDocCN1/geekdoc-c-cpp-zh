

| _CRT_WARN | 各种类型的警告消息。检测到内存泄漏时的输出即为警告。 |
| :--- | :--- |
| _CRT_ERROR | 报告不可恢复问题的灾难性错误。 |
| _CRT_ASSERT | 断言输出（不是我之前讨论的 assert() 函数的输出）。 |

crtdbg.h 头文件定义了两个宏 _ASSERT 和 _ASSERTE，它们的工作方式与标准库中的 assert() 函数非常相似。这两个宏的区别在于，_ASSERTE 在发生失败时会报告断言表达式，而 _ASSERT 宏则不会。

通过组合以下标识符来指定报告模式：

| _CRTDBG_MODE_DEBUG | 这是默认模式，将输出发送到调试字符串，在调试器控制下运行时，你可以在调试窗口中看到该字符串。 |
| :--- | :--- |
| _CRTDBG_MODE_FILE | 输出将定向到输出流。 |
| _CRTDBG_MODE_WNDW | 输出以消息框的形式呈现。 |
| _CRTDBG_REPORT_MODE | 如果指定此标识符，_CrtSetReportMode() 函数将仅返回当前报告模式。 |

要指定多个目标，只需使用 `|` 运算符对标识符进行 OR 运算即可。为每种输出类型分别调用 _CrtSetReportMode() 函数来设置目标。要将检测到泄漏时的输出定向到文件流，可以使用以下语句设置报告模式：

```cpp
_CrtSetReportMode( _CRT_WARN, _CRTDBG_MODE_FILE );
```

这只是将目标泛型设置为文件流。你仍需调用 _CrtSetReportFile() 函数来指定目标。

_CrtSetReportFile() 函数的声明如下：

```cpp
_HFILE _CrtSetReportFile(int reportType, _HFILE reportFile);
```

这里的第二个参数可以是文件流指针（类型为 _HFILE），这里不再详细介绍，也可以是以下标识符之一：

| _CRTDBG_FILE_STDERR | 输出定向到标准错误流 stderr。 |
| :--- | :--- |
| _CRTDBG_FILE_STDOUT | 输出定向到标准输出流 stdout。 |
| _CRTDBG_REPORT_FILE | 如果指定此参数，_CrtSetReportFile() 函数将仅返回目标。 |

要将泄漏检测输出设置到标准输出流，可以编写：

```cpp
_CrtSetReportFile(_CRT_WARN, _CRTDBG_FILE_STDOUT);
```

调试输出可能非常庞大，因此你可能希望将输出流重定向到文件。可以使用 `cstdio` 头文件中定义的 `freopen_s()` 函数将标准流重定向到文件。其原型如下：

```cpp
errno_t freopen_s(FILE** pFile, const char* filepath, const char* mode, FILE* stream);
```

pFile 是指向文件指针的指针，函数将在其中存储文件地址。filepath 是要重定向到的文件的路径。mode 是文件允许的访问模式，可以是以下任意一种：

| 模式 | 效果 |
| :--- | :--- |
| "r" | 打开 filepath 指定的现有文件以供读取。如果文件不存在，函数将失败并返回非零错误代码。 |
| "w" | 打开 filepath 指定的文件以供写入。如果文件不存在，将创建该文件。 |
| "a" | 打开 filepath 指定的文件以在 EOF 标记后追加数据。如果文件不存在，将创建该文件。 |
| "r+" | 打开 filepath 指定的现有文件以供读取和写入。 |
| "w+" | 打开 filepath 指定的空文件以供读取和写入。如果文件存在，其内容将被覆盖。 |
| "a+" | 打开 filepath 指定的文件以供读取和追加数据，覆盖现有的 EOF 标记。如果文件不存在，将创建该文件。 |

stream 是要重定向到 filepath 标识的文件的流。

下面展示了如何将 stdout 重定向到名为 debug_out.txt 的文件：

```cpp
FILE *pOut = nullptr;
errno_t err = freopen_s(&pOut, "debug_out.txt", "w", stdout);
if (err)
    cout << "error on freopen" << endl;
else
    cout << "successfully reassigned" << endl;
```

如果第二个参数仅提供文件名，则使用当前默认文件路径，因此文件将在与源文件相同的文件夹中创建。

你现在已掌握足够的自由存储调试例程知识，可以在示例中尝试泄漏检测了。

## 试一试：内存泄漏检测

你可以创建一个名为 Ex11_02A 的新项目，它是 Ex11_02 的扩展。可以将源文件复制到新项目文件夹，然后对其进行更新。尽管示例将标准输出流定向到文件，但减少输出量是个好主意，因此请将 names 数组的大小减小到五个元素。以下是 Ex11_02A 的 main() 新版本，用于总体使用自由存储调试设施，特别是泄漏检测：

```cpp
int main(int argc, char* argv[])
{
    FILE *pout = nullptr;
    errno_t err = freopen_s(&pout, "debug_out.txt", "w", stdout);
    if (err)
    {
        cout << "error on fopen" << endl;
    }

    // Turn on free store debugging and leak-checking bits
    _CrtSetDbgFlag( _CRTDBG_LEAK_CHECK_DF | _CRTDBG_ALLOC_MEM_DF );

    // Direct warnings to stdout
    _CrtSetReportMode( _CRT_WARN, _CRTDBG_MODE_FILE );
    _CrtSetReportFile( _CRT_WARN, _CRTDBG_FILE_STDOUT );

    Name myName( "Ivor", "Horton" );       // Try a single object

    // Retrieve and store the name in a local char array
    char theName[12];
    cout << "\nThe name is " << myName.getName(theName);
    cout << "\nThe name in an array in the free store";
    char* pName = new char[myName.getNameLength()+1];
    cout << "\nThe name is " << myName.getName(pName);

    const int arraysize = 5;
    Name names[arraysize];                  // Try an array

    // Initialize names
    init( names, arraysize );

    // Try out comparisons
    char* phrase = nullptr;                 // Stores a comparison phrase
    char* iName = nullptr;                  // Stores a complete name
    char* jName = nullptr;                  // Stores a complete name

    for(int i = 0; i < arraysize ; i++)
    {
        iName = new char[names[i].getNameLength()+1]; // Array to hold first name
        for(int j = i+1 ; j<arraysize ; j++)
        {
            if(names[i] < names[j])
            {
                phrase = " less than ";
            }
            else if(names[i] > names[j])
            {
                phrase = " greater than ";
            }
            else if(names[i] == names[j]) // Superfluous - but it calls operator==()
            {
                phrase = " equal to ";
                jName = new char[names[j].getNameLength()+1]; // Array to hold second name
                cout << endl << names[i].getName(iName) << " is " << phrase
                     << names[j].getName(jName);
            }
        }
        cout << endl;
    }
    return 0;
}
```

代码片段 Ex11_02A.cpp

要启用堆调试函数，必须按所示顺序添加以下指令：

```cpp
#include <stdio.h>
#include <crtdbg.h>
```

还必须为 cstdio 添加 #include 指令，因为你使用 freopen_s() 函数将标准输出流重定向到文件。

要进一步减少输出，可以通过注释掉 DebugStuff.h 头文件中的控制符号来关闭跟踪输出：

```cpp
// DebugStuff.h - Debugging control
#pragma once

#ifdef _DEBUG

//#define CONSTRUCTOR_TRACE    // Output constructor call trace
//#define FUNCTION_TRACE       // Trace function calls

#endif
```

代码片段 DebugStuff.h

可以重新编译示例并再次运行。

### 工作原理

运行结果符合预期。你会得到一份报告，证实程序确实存在内存泄漏，并且会得到程序结束时自由存储中对象的列表。自由存储调试设施生成的输出以以下内容开头：

```
Detected memory leaks!
Dumping objects ->
(160) normal block at 0x00039C8B, 16 bytes long.
 Data: <          > CD CD CD CD CD CD CD CD CD CD CD CD CD CD CD CD
(159) normal block at 0x00039C78, 16 bytes long.
 Data: <Emily Steinbeck > 45 60 69 6c 79 20 53 74 65 69 6e 62 65 63 6b 00
(158) normal block at 0x00039C38, 13 bytes long.
...
```

